# YouTube Shorts Generator — Specification

**Canal de origem:** [@el_ra_off](https://www.youtube.com/@el_ra_off)
**Stack:** no-code-architects-toolkit · OpenClaw · Ollama
**Versão da spec:** 1.0.0
**Data:** 2026-03-07

---

## 1. Visão Geral

Este sistema automatiza a geração de YouTube Shorts a partir de vídeos longos do canal **@el_ra_off**. O pipeline detecta os momentos mais engajantes de um vídeo longo, recorta, reformata para o formato vertical 9:16, adiciona legendas estilizadas e entrega os clipes prontos para publicação.

### Stack de componentes

| Componente | Papel |
|---|---|
| **no-code-architects-toolkit** | Motor de processamento de mídia: transcrição, corte, legendas, reformatação via FFmpeg |
| **OpenClaw** | Agente autônomo: orquestra o pipeline completo, recebe comandos via chat (Telegram/Discord), gerencia estado e notifica quando concluído |
| **Ollama** | LLM local: analisa a transcrição, pontua segmentos por potencial viral, gera títulos e descrições sem custo de API |

---

## 2. Arquitetura do Sistema

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USUÁRIO                                       │
│  (Telegram / Discord / WhatsApp)                                     │
│  "Gera shorts do vídeo: https://youtu.be/xxx"                       │
└───────────────────────────┬─────────────────────────────────────────┘
                            │ mensagem
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      OPENCLAW AGENT                                  │
│  • Recebe o comando via messaging platform                           │
│  • Orquestra etapas do pipeline                                      │
│  • Mantém estado e histórico de jobs                                 │
│  • Notifica progresso e resultado via chat                           │
│  • Abre YouTube Studio no browser e faz upload dos Shorts            │
└───────┬──────────────────┬──────────────────────────────────────────┘
        │                  │
        │ HTTP calls        │ HTTP calls (inferência local)
        ▼                  ▼
┌──────────────┐   ┌────────────────────┐
│  no-code-    │   │     OLLAMA         │
│  architects- │   │  (LLM local)       │
│  toolkit API │   │  modelo: llama3.1  │
│              │   │  ou mistral        │
│  endpoints:  │   │                    │
│  /transcribe │   │  tarefas:          │
│  /caption    │   │  • score viral     │
│  /ffmpeg     │   │  • gerar títulos   │
│  /concatenate│   │  • gerar desc.     │
└──────┬───────┘   └────────────────────┘
       │
       │ browser automation (Playwright)
       ▼
┌─────────────────────────────────────────────────────────────────────┐
│               YOUTUBE STUDIO (browser)                               │
│  Upload do .mp4 + título + descrição + hashtags → Short publicado   │
└─────────────────────────────────────────────────────────────────────┘
       │
       │ arquivos processados
       ▼
┌─────────────────────────────────────────────────────────────────────┐
│               CLOUD STORAGE (GCS ou S3)                              │
│  Armazena: vídeo original, transcrição, clipes, shorts finais       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Pipeline Detalhado

### Etapa 0 — Trigger

O usuário envia um comando ao agente OpenClaw via plataforma de mensagens:

```
/shorts https://www.youtube.com/watch?v=VIDEO_ID [--count 3] [--lang pt]
```

Parâmetros opcionais:
- `--count N`: número de Shorts a gerar (padrão: 3)
- `--lang`: idioma do vídeo para transcrição (padrão: auto-detect)
- `--style`: estilo de legenda — `classic | karaoke | highlight | word` (padrão: `highlight`)
- `--min-duration`: duração mínima do clipe em segundos (padrão: 15)
- `--max-duration`: duração máxima do clipe em segundos (padrão: 30)

---

### Etapa 1 — Download do Vídeo

**Responsável:** OpenClaw (executa via shell skill)
**Ferramenta:** `yt-dlp`

```bash
yt-dlp \
  -f "bestvideo[height<=1080][ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]" \
  --merge-output-format mp4 \
  -o "/tmp/source_%(id)s.mp4" \
  "https://www.youtube.com/watch?v=VIDEO_ID"
```

O arquivo baixado é carregado no Cloud Storage do toolkit para referência futura:
```
gs://BUCKET_NAME/el_ra_off/source/VIDEO_ID.mp4
```

---

### Etapa 2 — Transcrição com Timestamps

**Responsável:** no-code-architects-toolkit
**Endpoint:** `POST /v1/media/transcribe`

```json
{
  "url": "https://storage.googleapis.com/BUCKET/el_ra_off/source/VIDEO_ID.mp4",
  "language": "pt",
  "response_type": "segments",
  "word_timestamps": true,
  "webhook_url": "https://openclaw-gateway/webhook/transcribe-done"
}
```

**Resposta esperada:**
```json
{
  "segments": [
    {
      "start": 0.0,
      "end": 4.8,
      "text": "Hoje vou te mostrar algo que vai mudar...",
      "words": [
        { "word": "Hoje", "start": 0.0, "end": 0.4 },
        ...
      ]
    }
  ],
  "language": "pt",
  "duration": 1842.5
}
```

A transcrição completa (JSON de segmentos) é salva no Cloud Storage:
```
gs://BUCKET_NAME/el_ra_off/transcriptions/VIDEO_ID.json
```

---

### Etapa 3 — Análise de Segmentos com Ollama

**Responsável:** OpenClaw + Ollama
**Modelo recomendado:** `llama3.1:8b` ou `mistral:7b`
**Endpoint Ollama:** `POST http://localhost:11434/api/chat`

#### 3.1 — Prompt de Pontuação Viral

OpenClaw envia para o Ollama o texto da transcrição dividido em janelas deslizantes de 15–30 segundos, solicitando pontuação por segmento:

```python
PROMPT_SCORE_TEMPLATE = """
Você é um especialista em criação de conteúdo viral para YouTube Shorts.
Analise os segmentos de transcrição abaixo de um vídeo do canal @el_ra_off
e pontue cada um de 0 a 100 com base nos seguintes critérios:

CRITÉRIOS DE PONTUAÇÃO:
- Hook strength (0-30): O segmento começa com uma frase que prende atenção?
- Valor informativo (0-25): Contém insight, dica, ou informação útil autossuficiente?
- Completude narrativa (0-25): Faz sentido sem contexto externo?
- Emoção/energia (0-20): Tem variação emocional, humor, surpresa ou entusiasmo?

Transcrição (segmentos com timestamps):
{segments_json}

Responda SOMENTE em JSON com o seguinte formato:
{{
  "ranked_segments": [
    {{
      "start": 0.0,
      "end": 45.3,
      "score": 87,
      "hook": "primeira frase de gancho do segmento",
      "reason": "motivo da pontuação em 1 frase"
    }}
  ]
}}
"""
```

#### 3.2 — Seleção Final

OpenClaw seleciona os top-N segmentos (N = `--count`) com:
- Score ≥ 60
- Duração entre `--min-duration` e `--max-duration` segundos
- Sem sobreposição temporal
- Preferência por segmentos que começam com hook forte

#### 3.3 — Geração de Metadados

Para cada segmento selecionado, Ollama gera título e descrição:

```python
PROMPT_METADATA_TEMPLATE = """
Com base no segmento de vídeo abaixo do canal @el_ra_off, gere:
1. Um título para YouTube Shorts (máx 60 chars, com emoji, chamativo)
2. Uma descrição curta (máx 150 chars)
3. 5 hashtags relevantes (incluindo #Shorts)

Transcrição do segmento:
{segment_text}

Responda em JSON:
{{
  "title": "...",
  "description": "...",
  "hashtags": ["#Shorts", ...]
}}
"""
```

---

### Etapa 4 — Extração dos Clipes

**Responsável:** no-code-architects-toolkit
**Endpoint:** `POST /v1/ffmpeg/compose`

Para cada segmento selecionado, extrai o clipe com margem de 0.5s:

```json
{
  "inputs": [
    {
      "url": "https://storage.googleapis.com/BUCKET/el_ra_off/source/VIDEO_ID.mp4",
      "options": {
        "ss": "{{start_time}}",
        "to": "{{end_time}}"
      }
    }
  ],
  "outputs": [
    {
      "url": "gs://BUCKET_NAME/el_ra_off/clips/VIDEO_ID_clip_{{index}}.mp4",
      "options": {
        "c:v": "libx264",
        "c:a": "aac",
        "preset": "fast"
      }
    }
  ],
  "webhook_url": "https://openclaw-gateway/webhook/clip-done"
}
```

---

### Etapa 5 — Reformatação para 9:16 (Vertical)

**Responsável:** no-code-architects-toolkit
**Endpoint:** `POST /v1/ffmpeg/compose`

Converte o clipe horizontal (16:9) para vertical (9:16 = 1080×1920), centralizando o conteúdo e adicionando blur nas laterais:

```json
{
  "inputs": [
    {
      "url": "https://storage.googleapis.com/BUCKET/el_ra_off/clips/VIDEO_ID_clip_{{index}}.mp4"
    }
  ],
  "global_options": {
    "filter_complex": "[0:v]scale=1920:1080,boxblur=20:5[bg];[0:v]scale=-1:1080[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2,crop=1080:1920:(iw-1080)/2:(ih-1920)/2[v]",
    "map": ["[v]", "0:a"]
  },
  "outputs": [
    {
      "url": "gs://BUCKET_NAME/el_ra_off/vertical/VIDEO_ID_short_{{index}}.mp4",
      "options": {
        "c:v": "libx264",
        "c:a": "aac",
        "preset": "fast",
        "crf": "23",
        "r": "30"
      }
    }
  ],
  "webhook_url": "https://openclaw-gateway/webhook/vertical-done"
}
```

> **Nota:** Para vídeos que já são gravados em formato vertical (streams, celular), esta etapa detecta a orientação via `/v1/ffmpeg/compose` com `extract_metadata: true` e pula o boxing se `width < height`.

---

### Etapa 6 — Adição de Legendas Estilizadas

**Responsável:** no-code-architects-toolkit
**Endpoint:** `POST /v1/video/caption`

```json
{
  "video_url": "https://storage.googleapis.com/BUCKET/el_ra_off/vertical/VIDEO_ID_short_{{index}}.mp4",
  "captions": "{{srt_content_for_segment}}",
  "settings": {
    "font_family": "Montserrat",
    "font_size": 22,
    "bold": true,
    "italic": false,
    "style": "highlight",
    "position": "bottom-center",
    "color": "#FFFFFF",
    "outline_color": "#000000",
    "outline_width": 3,
    "word_color": "#FFD700",
    "all_caps": true,
    "max_words_per_line": 4
  },
  "output_url": "gs://BUCKET_NAME/el_ra_off/shorts/VIDEO_ID_short_{{index}}_captioned.mp4",
  "webhook_url": "https://openclaw-gateway/webhook/caption-done"
}
```

O SRT de cada segmento é gerado re-indexando os timestamps relativos ao início do clipe (subtraindo `start_time` de cada timestamp da transcrição original).

---

### Etapa 7 — Upload para o YouTube via OpenClaw Browser

**Responsável:** OpenClaw (browser automation skill)
**Ferramenta:** Playwright / browser skill nativo do OpenClaw

O OpenClaw abre o YouTube Studio no browser e faz o upload de cada Short automaticamente, usando a conta autenticada do canal @el_ra_off.

#### 7.1 — Fluxo de Upload (por Short)

```python
async def upload_short_to_youtube(short: dict, metadata: dict) -> str:
    """
    Usa o browser skill do OpenClaw para fazer upload de um Short
    diretamente no YouTube Studio via automação de browser.
    Retorna o URL do Short publicado.
    """
    browser = await openclaw.browser.launch(headless=True)
    page    = await browser.new_page()

    # 1. Abre o YouTube Studio já autenticado (cookies persistidos no perfil)
    await page.goto("https://studio.youtube.com")
    await page.wait_for_selector("#upload-icon", timeout=15000)

    # 2. Clica em "Criar" → "Fazer upload de vídeos"
    await page.click("#upload-icon")
    await page.wait_for_selector("input[type='file']")

    # 3. Seleciona o arquivo local do Short
    local_path = await download_from_cloud(short["final_url"])
    await page.set_input_files("input[type='file']", local_path)

    # 4. Aguarda o upload iniciar e preenche os metadados
    await page.wait_for_selector("#title-textarea", timeout=30000)
    await page.fill("#title-textarea", metadata["title"])
    await page.fill("#description-textarea",
                    metadata["description"] + "\n\n" + " ".join(metadata["hashtags"]))

    # 5. Marca como "Feito para crianças: Não"
    await page.click("tp-yt-paper-radio-button[name='VIDEO_MADE_FOR_KIDS_NOT']")

    # 6. Avança pelo wizard (3 etapas: Detalhes → Elementos → Verificações → Visibilidade)
    for _ in range(3):
        await page.click("#next-button")
        await page.wait_for_timeout(1500)

    # 7. Define visibilidade como "Público" e publica
    await page.click("tp-yt-paper-radio-button[name='PUBLIC']")
    await page.click("#done-button")

    # 8. Aguarda confirmação e extrai o URL do Short publicado
    await page.wait_for_selector(".video-url-fadeable", timeout=60000)
    short_url = await page.get_attribute(".video-url-fadeable a", "href")

    await browser.close()
    return short_url
```

#### 7.2 — Autenticação Persistida

O OpenClaw usa um perfil de browser com cookies persistidos para manter a sessão do canal autenticada entre execuções. O perfil é armazenado em volume Docker protegido:

```yaml
# docker-compose.yaml
openclaw:
  volumes:
    - openclaw_browser_profile:/app/browser-profile  # cookies da sessão YouTube
```

No primeiro uso, o OpenClaw abre o browser em modo **não-headless** para o usuário fazer login manual. Após o login, os cookies são salvos e reutilizados.

```python
# Primeiro uso: autenticação manual
async def authenticate_youtube_once():
    browser = await openclaw.browser.launch(headless=False)  # visível para login
    page    = await browser.new_page()
    await page.goto("https://studio.youtube.com")
    # Usuário faz login normalmente
    input("Pressione ENTER após concluir o login no browser...")
    await browser.close()
    # Cookies são salvos automaticamente no perfil persistido
```

#### 7.3 — Notificação Final

Após todos os uploads, OpenClaw envia ao usuário:

```
✅ 3 Shorts publicados no canal @el_ra_off!

📹 Short 1 (00:12–00:27) — Score: 91
   Título: "🔥 Como fazer X em 15 segundos"
   🔗 https://youtube.com/shorts/XXXXXXXXX

📹 Short 2 (05:10–05:28) — Score: 85
   Título: "😱 Esse truque ninguém te contou"
   🔗 https://youtube.com/shorts/XXXXXXXXX

📹 Short 3 (12:33–12:50) — Score: 78
   Título: "⚡ Resultado em 17 segundos"
   🔗 https://youtube.com/shorts/XXXXXXXXX

⏱ Tempo total: 9m 14s
```

---

## 4. OpenClaw Agent Skill

Arquivo: `openclaw-skills/youtube_shorts_skill.py`

```python
"""
OpenClaw Skill: YouTube Shorts Generator
Orquestra o pipeline completo de geração de Shorts.
"""

import httpx
import json
import subprocess
import asyncio
from pathlib import Path

TOOLKIT_BASE_URL = "http://localhost:8080"  # ou URL do toolkit deployado
TOOLKIT_API_KEY  = "YOUR_API_KEY"
OLLAMA_BASE_URL  = "http://localhost:11434"
OLLAMA_MODEL     = "llama3.1:8b"
CLOUD_BUCKET     = "gs://YOUR_BUCKET/el_ra_off"

HEADERS = {"X-API-Key": TOOLKIT_API_KEY, "Content-Type": "application/json"}


async def download_video(url: str, video_id: str) -> str:
    """Baixa o vídeo com yt-dlp e retorna o path local."""
    output_path = f"/tmp/source_{video_id}.mp4"
    subprocess.run([
        "yt-dlp", "-f",
        "bestvideo[height<=1080][ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]",
        "--merge-output-format", "mp4",
        "-o", output_path, url
    ], check=True)
    return output_path


async def transcribe_video(video_url: str, language: str = "pt") -> dict:
    """Chama o toolkit para transcrever o vídeo."""
    async with httpx.AsyncClient(timeout=300) as client:
        resp = await client.post(
            f"{TOOLKIT_BASE_URL}/v1/media/transcribe",
            headers=HEADERS,
            json={
                "url": video_url,
                "language": language,
                "response_type": "segments",
                "word_timestamps": True
            }
        )
        resp.raise_for_status()
        return resp.json()


async def score_segments_with_ollama(segments: list, max_duration: int = 30) -> list:
    """Usa Ollama para pontuar os segmentos por potencial viral."""
    # Agrupa segmentos em janelas de max_duration segundos
    windows = _create_windows(segments, max_duration)

    prompt = f"""Você é um especialista em YouTube Shorts. Pontue cada janela de 0-100.
Retorne JSON com: ranked_segments [{{"start", "end", "score", "hook", "reason"}}]

Segmentos:
{json.dumps(windows, ensure_ascii=False, indent=2)}"""

    async with httpx.AsyncClient(timeout=120) as client:
        resp = await client.post(
            f"{OLLAMA_BASE_URL}/api/chat",
            json={
                "model": OLLAMA_MODEL,
                "messages": [{"role": "user", "content": prompt}],
                "stream": False,
                "format": "json"
            }
        )
        resp.raise_for_status()
        content = resp.json()["message"]["content"]
        return json.loads(content)["ranked_segments"]


async def generate_metadata_with_ollama(segment_text: str) -> dict:
    """Gera título, descrição e hashtags para um Short."""
    prompt = f"""Gere metadados para YouTube Shorts para este segmento do canal @el_ra_off.
Retorne JSON: {{"title": str (max 60 chars), "description": str (max 150 chars), "hashtags": [str]}}

Segmento: {segment_text}"""

    async with httpx.AsyncClient(timeout=60) as client:
        resp = await client.post(
            f"{OLLAMA_BASE_URL}/api/chat",
            json={
                "model": OLLAMA_MODEL,
                "messages": [{"role": "user", "content": prompt}],
                "stream": False,
                "format": "json"
            }
        )
        resp.raise_for_status()
        content = resp.json()["message"]["content"]
        return json.loads(content)


async def extract_clip(source_url: str, start: float, end: float, output_url: str) -> str:
    """Extrai um clipe via toolkit FFmpeg."""
    async with httpx.AsyncClient(timeout=300) as client:
        resp = await client.post(
            f"{TOOLKIT_BASE_URL}/v1/ffmpeg/compose",
            headers=HEADERS,
            json={
                "inputs": [{"url": source_url, "options": {"ss": str(start), "to": str(end)}}],
                "outputs": [{"url": output_url, "options": {"c:v": "libx264", "c:a": "aac"}}]
            }
        )
        resp.raise_for_status()
        return resp.json().get("url", output_url)


async def reformat_vertical(clip_url: str, output_url: str) -> str:
    """Reformata o clipe para 9:16 com blur no fundo."""
    filter_complex = (
        "[0:v]scale=1920:1080,boxblur=20:5[bg];"
        "[0:v]scale=-1:1080[fg];"
        "[bg][fg]overlay=(W-w)/2:(H-h)/2,"
        "crop=1080:1920:(iw-1080)/2:(ih-1920)/2[v]"
    )
    async with httpx.AsyncClient(timeout=300) as client:
        resp = await client.post(
            f"{TOOLKIT_BASE_URL}/v1/ffmpeg/compose",
            headers=HEADERS,
            json={
                "inputs": [{"url": clip_url}],
                "global_options": {"filter_complex": filter_complex, "map": ["[v]", "0:a"]},
                "outputs": [{"url": output_url, "options": {"c:v": "libx264", "c:a": "aac", "r": "30"}}]
            }
        )
        resp.raise_for_status()
        return resp.json().get("url", output_url)


async def add_captions(video_url: str, srt: str, output_url: str, style: str = "highlight") -> str:
    """Adiciona legendas estilizadas ao Short."""
    async with httpx.AsyncClient(timeout=300) as client:
        resp = await client.post(
            f"{TOOLKIT_BASE_URL}/v1/video/caption",
            headers=HEADERS,
            json={
                "video_url": video_url,
                "captions": srt,
                "settings": {
                    "font_family": "Montserrat",
                    "font_size": 22,
                    "bold": True,
                    "style": style,
                    "position": "bottom-center",
                    "color": "#FFFFFF",
                    "outline_color": "#000000",
                    "outline_width": 3,
                    "word_color": "#FFD700",
                    "all_caps": True,
                    "max_words_per_line": 4
                },
                "output_url": output_url
            }
        )
        resp.raise_for_status()
        return resp.json().get("url", output_url)


def _create_windows(segments: list, max_duration: int) -> list:
    """Agrupa segmentos em janelas de tempo para análise."""
    windows, current, current_start = [], [], None
    for seg in segments:
        if current_start is None:
            current_start = seg["start"]
        current.append(seg)
        if seg["end"] - current_start >= max_duration:
            windows.append({
                "start": current_start,
                "end": seg["end"],
                "text": " ".join(s["text"] for s in current)
            })
            current, current_start = [], None
    return windows


def segments_to_srt(segments: list, offset: float = 0.0) -> str:
    """Converte segmentos para formato SRT, ajustando pelo offset."""
    def fmt(t):
        h, m, s = int(t//3600), int((t%3600)//60), t%60
        return f"{h:02d}:{m:02d}:{s:06.3f}".replace(".", ",")

    lines = []
    for i, seg in enumerate(segments, 1):
        start = max(0.0, seg["start"] - offset)
        end   = max(0.0, seg["end"]   - offset)
        lines.append(f"{i}\n{fmt(start)} --> {fmt(end)}\n{seg['text'].strip()}\n")
    return "\n".join(lines)


# ── Skill entry point (chamado pelo OpenClaw) ──────────────────────────────────

async def handle_shorts_command(youtube_url: str, count: int = 3, lang: str = "pt",
                                 style: str = "highlight", min_dur: int = 15,
                                 max_dur: int = 30) -> str:
    """
    Entry point principal da skill.
    Retorna mensagem de resultado para o usuário.
    """
    import re
    video_id = re.search(r"(?:v=|youtu\.be/)([A-Za-z0-9_-]{11})", youtube_url)
    if not video_id:
        return "❌ URL de vídeo inválida."
    video_id = video_id.group(1)

    yield f"⏳ Baixando vídeo `{video_id}`..."
    local_path = await download_video(youtube_url, video_id)
    source_url = f"{CLOUD_BUCKET}/source/{video_id}.mp4"

    yield "🎙️ Transcrevendo áudio..."
    transcription = await transcribe_video(source_url, lang)
    segments      = transcription["segments"]

    yield f"🧠 Analisando {len(segments)} segmentos com Ollama ({OLLAMA_MODEL})..."
    scored = await score_segments_with_ollama(segments, max_dur)
    scored = [s for s in scored if s["score"] >= 60 and min_dur <= (s["end"] - s["start"]) <= max_dur]
    scored.sort(key=lambda x: x["score"], reverse=True)
    selected = scored[:count]

    results = []
    for idx, seg in enumerate(selected, 1):
        yield f"✂️ Processando Short {idx}/{len(selected)} (score {seg['score']})..."

        clip_url  = f"{CLOUD_BUCKET}/clips/{video_id}_clip_{idx}.mp4"
        vert_url  = f"{CLOUD_BUCKET}/vertical/{video_id}_short_{idx}.mp4"
        final_url = f"{CLOUD_BUCKET}/shorts/{video_id}_short_{idx}_captioned.mp4"

        # Extrai segmentos da transcrição que pertencem a este clipe
        clip_segs = [s for s in segments if s["start"] >= seg["start"] and s["end"] <= seg["end"]]
        srt       = segments_to_srt(clip_segs, offset=seg["start"])
        metadata  = await generate_metadata_with_ollama(" ".join(s["text"] for s in clip_segs))

        await extract_clip(source_url, seg["start"], seg["end"], clip_url)
        await reformat_vertical(clip_url, vert_url)
        await add_captions(vert_url, srt, final_url, style)

        results.append({
            "index":    idx,
            "start":    seg["start"],
            "end":      seg["end"],
            "score":    seg["score"],
            "title":    metadata["title"],
            "url":      final_url
        })

        yield f"📤 Fazendo upload do Short {idx} para o YouTube..."
        youtube_url = await upload_short_to_youtube(
            local_path=await download_from_cloud(final_url),
            title=metadata["title"],
            description=metadata["description"] + "\n\n" + " ".join(metadata["hashtags"])
        )

        results.append({
            "index":       idx,
            "start":       seg["start"],
            "end":         seg["end"],
            "score":       seg["score"],
            "title":       metadata["title"],
            "storage_url": final_url,
            "youtube_url": youtube_url
        })

    lines = [f"✅ {len(results)} Short(s) publicados no canal @el_ra_off!\n"]
    for r in results:
        ts = f"{int(r['start']//60):02d}:{int(r['start']%60):02d}–{int(r['end']//60):02d}:{int(r['end']%60):02d}"
        lines.append(f"📹 Short {r['index']} ({ts}) — Score: {r['score']}")
        lines.append(f"   Título: {r['title']}")
        lines.append(f"   🔗 {r['youtube_url']}\n")
    return "\n".join(lines)


async def upload_short_to_youtube(local_path: str, title: str, description: str) -> str:
    """Usa o browser skill do OpenClaw para fazer upload no YouTube Studio."""
    browser = await openclaw.browser.launch(
        headless=True,
        user_data_dir="/app/browser-profile"  # perfil com cookies persistidos
    )
    page = await browser.new_page()

    await page.goto("https://studio.youtube.com")
    await page.wait_for_selector("#upload-icon", timeout=15000)
    await page.click("#upload-icon")
    await page.wait_for_selector("input[type='file']")
    await page.set_input_files("input[type='file']", local_path)

    await page.wait_for_selector("#title-textarea", timeout=30000)
    await page.fill("#title-textarea", title)
    await page.fill("#description-textarea", description)
    await page.click("tp-yt-paper-radio-button[name='VIDEO_MADE_FOR_KIDS_NOT']")

    for _ in range(3):  # Detalhes → Elementos → Verificações
        await page.click("#next-button")
        await page.wait_for_timeout(1500)

    await page.click("tp-yt-paper-radio-button[name='PUBLIC']")
    await page.click("#done-button")
    await page.wait_for_selector(".video-url-fadeable", timeout=120000)

    short_url = await page.get_attribute(".video-url-fadeable a", "href")
    await browser.close()
    return short_url


async def download_from_cloud(cloud_url: str) -> str:
    """Baixa arquivo do Cloud Storage para /tmp e retorna o path local."""
    import subprocess, os
    filename = cloud_url.split("/")[-1]
    local    = f"/tmp/{filename}"
    subprocess.run(["gsutil", "cp", cloud_url, local], check=True)
    return local
```

---

## 5. Configuração do OpenClaw

Arquivo: `openclaw-skills/config.yaml`

```yaml
agent:
  name: "ShortsMaker"
  description: "Gera YouTube Shorts a partir de vídeos longos do canal @el_ra_off"
  platform: telegram  # ou discord, slack

llm:
  provider: ollama
  base_url: "http://localhost:11434"
  model: "llama3.1:8b"
  context_window: 65536
  temperature: 0.3

skills:
  - name: youtube_shorts
    file: youtube_shorts_skill.py
    trigger: "/shorts"
    description: "Gera Shorts a partir de uma URL do YouTube"
    parameters:
      url:
        type: string
        required: true
        description: "URL do vídeo do YouTube"
      count:
        type: integer
        default: 3
        min: 1
        max: 5
      lang:
        type: string
        default: "pt"
      style:
        type: string
        default: "highlight"
        enum: [classic, karaoke, highlight, word]
      min_duration:
        type: integer
        default: 15
      max_duration:
        type: integer
        default: 30

toolkit:
  base_url: "http://localhost:8080"
  api_key: "${TOOLKIT_API_KEY}"
  timeout: 600
  cloud_bucket: "${GCS_BUCKET}"

browser:
  engine: playwright
  headless: true
  profile_dir: "/app/browser-profile"  # cookies persistidos da sessão YouTube
  allowed_domains:
    - studio.youtube.com
    - accounts.google.com

security:
  sandbox: docker
  allowed_commands:
    - yt-dlp
    - ffprobe
    - gsutil
```

---

## 6. Configuração do Ollama

### Instalação e modelo recomendado

```bash
# Instalar Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Baixar modelo (escolha um):
ollama pull llama3.1:8b      # Melhor custo/benefício (8B params)
ollama pull mistral:7b        # Alternativa leve
ollama pull qwen2.5:14b       # Mais preciso para análise de conteúdo

# Verificar que está rodando
ollama list
```

### Parâmetros recomendados para análise de conteúdo

```bash
ollama run llama3.1:8b --num-ctx 65536 --temperature 0.3
```

---

## 7. Configuração do no-code-architects-toolkit

### Variáveis de ambiente necessárias

```env
API_KEY=your_secret_api_key
GCP_SA_CREDENTIALS={"type":"service_account",...}
GCP_BUCKET_NAME=your_bucket_name
GUNICORN_WORKERS=4
GUNICORN_TIMEOUT=600
MAX_QUEUE_LENGTH=10
```

### Docker Compose completo

```yaml
version: "3.9"
services:

  toolkit:
    image: no-code-architects/toolkit:latest
    ports:
      - "8080:8080"
    environment:
      - API_KEY=${API_KEY}
      - GCP_SA_CREDENTIALS=${GCP_SA_CREDENTIALS}
      - GCP_BUCKET_NAME=${GCP_BUCKET_NAME}
      - GUNICORN_WORKERS=4
      - GUNICORN_TIMEOUT=600
    volumes:
      - toolkit_tmp:/tmp

  ollama:
    image: ollama/ollama:latest
    ports:
      - "11434:11434"
    volumes:
      - ollama_models:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]  # remova se não tiver GPU

  openclaw:
    image: openclaw/openclaw:latest
    depends_on:
      - toolkit
      - ollama
    environment:
      - TOOLKIT_API_KEY=${API_KEY}
      - GCS_BUCKET=${GCP_BUCKET_NAME}
    volumes:
      - ./openclaw-skills:/app/skills
      - ./openclaw-skills/config.yaml:/app/config.yaml
      - openclaw_data:/app/data
      - openclaw_browser:/app/browser-profile  # sessão YouTube autenticada

volumes:
  toolkit_tmp:
  ollama_models:
  openclaw_data:
  openclaw_browser:
```

---

## 8. Fluxo de Dados Completo

```
YouTube URL
    │
    ▼ yt-dlp (OpenClaw shell skill)
Vídeo MP4 (local /tmp → Cloud Storage)
    │
    ▼ /v1/media/transcribe (toolkit + Whisper)
Transcrição JSON (segmentos + timestamps por palavra)
    │
    ▼ Ollama llama3.1:8b (análise de virabilidade)
Segmentos ranqueados (top-N com score ≥ 60)
    │
    ├──── Para cada segmento selecionado:
    │
    ▼ /v1/ffmpeg/compose (toolkit — extração)
Clipe MP4 (duração: 15–30s)
    │
    ▼ /v1/ffmpeg/compose (toolkit — reformatação 9:16)
Clipe Vertical 1080×1920
    │
    ▼ Ollama (geração de título + descrição)
Metadados (título, descrição, hashtags)
    │
    ▼ /v1/video/caption (toolkit — legendas highlight)
Short Final com Legendas (.mp4)
    │
    ▼ /v1/video/caption (toolkit — legendas highlight)
Short Final com Legendas (.mp4)
    │
    ▼ OpenClaw browser automation (YouTube Studio)
Upload do Short → URL público do Short
    │
    ▼ OpenClaw (notificação via chat)
Mensagem com links do YouTube + metadados
```

---

## 9. Critérios de Qualidade dos Shorts

| Critério | Requisito |
|---|---|
| Duração | 15–30 segundos |
| Resolução | 1080×1920 (9:16) |
| Frame rate | 30 fps |
| Áudio | AAC, sem silêncios > 3s |
| Legendas | Presentes, highlight estilo, max 4 palavras/linha |
| Score mínimo | ≥ 60 (analisado por Ollama) |
| Hook inicial | Primeiros 3 segundos com frase de gancho |

---

## 10. Extensões Futuras

| Feature | Prioridade | Descrição |
|---|---|---|
| Agendamento via RSS | Alta | Detectar novos vídeos no canal via RSS feed e processar automaticamente |
| Thumbnail automática | Média | Extrair keyframe de maior energia visual e usá-lo como thumbnail no upload |
| A/B de títulos | Média | Gerar 3 variações de título e publicar para teste A/B |
| Tradução multilíngue | Baixa | Gerar versões legendadas em inglês e espanhol automaticamente |
| Dashboard web | Baixa | Interface para revisar e aprovar Shorts antes do upload |
