# YouTube Shorts Generator — Especificação Local ARM

**Canal de origem:** [@el_ra_off](https://www.youtube.com/@el_ra_off)
**Stack:** no-code-architects-toolkit · OpenClaw · Ollama · DaVinci Resolve
**Arquitetura alvo:** ARM64 (Apple Silicon M1/M2/M3 ou Linux ARM64)
**Execução:** 100% local, sem cloud, sem custo de API
**Versão da spec:** 2.0.0
**Data:** 2026-03-07

---

## 1. Visão Geral

Pipeline totalmente local que detecta os melhores momentos de vídeos longos do canal **@el_ra_off**, recorta, reformata para 9:16, edita e renderiza via **DaVinci Resolve** com automação Python, e faz upload automático para o YouTube via browser — tudo rodando na sua máquina ARM sem depender de nenhum serviço externo pago.

### Stack e responsabilidades

| Componente | Papel | Execução |
|---|---|---|
| **yt-dlp** | Download do vídeo original | Native ARM binary |
| **no-code-architects-toolkit** | Transcrição Whisper com timestamps | Docker ARM64 |
| **Ollama** | LLM local: pontua segmentos, gera títulos/descrições | Native ARM binary |
| **DaVinci Resolve** | Edição: recorte, reframe 9:16, legendas, color grade, render | Native ARM app |
| **OpenClaw** | Agente orquestrador: recebe comando, executa pipeline, faz upload | Docker ARM64 |

### Armazenamento local

```
~/el_ra_off/
├── source/          # vídeos originais baixados
├── transcriptions/  # JSON com segmentos e timestamps
├── clips/           # clipes brutos recortados
├── projects/        # projetos DaVinci Resolve (.drp)
├── shorts/          # Shorts finais renderizados (.mp4)
└── logs/            # logs de execução por vídeo
```

---

## 2. Arquitetura do Sistema

```
┌──────────────────────────────────────────────────────────────────────┐
│                    MÁQUINA LOCAL (ARM64)                              │
│                                                                       │
│  Usuário (Telegram / Discord / Terminal)                             │
│  "/shorts https://youtu.be/xxx"                                      │
│           │                                                           │
│           ▼                                                           │
│  ┌─────────────────────────────────────────┐                        │
│  │         OPENCLAW AGENT (Docker ARM64)    │                        │
│  │  • Orquestra todo o pipeline             │                        │
│  │  • Executa shell commands locais         │                        │
│  │  • Controla DaVinci Resolve via Python   │                        │
│  │  • Abre YouTube Studio e faz upload      │                        │
│  └──────┬───────────┬───────────┬──────────┘                        │
│         │           │           │                                     │
│         ▼           ▼           ▼                                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────────────────────────┐ │
│  │  yt-dlp  │ │  Ollama  │ │   no-code-architects-toolkit          │ │
│  │ (ARM bin)│ │ (ARM bin)│ │   (Docker ARM64, porta 8080)          │ │
│  │          │ │          │ │   → apenas /v1/media/transcribe       │ │
│  │ download │ │ llama3.1 │ │     (Whisper base, word timestamps)   │ │
│  │ do video │ │ score +  │ │                                        │ │
│  │          │ │ metadata │ │                                        │ │
│  └──────────┘ └──────────┘ └──────────────────────────────────────┘ │
│                                                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │               DAVINCI RESOLVE (Native ARM app)                  │  │
│  │                                                                  │  │
│  │  Automatizado via Python Scripting API:                          │  │
│  │  1. Importa vídeo fonte e clipe recortado                        │  │
│  │  2. Cria timeline 1080×1920 (9:16) por Short                    │  │
│  │  3. Auto-Reframe ou crop manual para vertical                    │  │
│  │  4. Aplica LUT / color grade preset                              │  │
│  │  5. Importa .srt e adiciona trilha de legendas                  │  │
│  │  6. Enfileira render e aguarda conclusão                         │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │           YOUTUBE STUDIO (browser via OpenClaw Playwright)      │  │
│  │  Upload .mp4 → título → descrição → hashtags → Publicar        │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 3. Pré-requisitos e Instalação

### 3.1 — yt-dlp (ARM nativo)

```bash
# macOS Apple Silicon
brew install yt-dlp

# Linux ARM64
sudo curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp \
  -o /usr/local/bin/yt-dlp && sudo chmod +x /usr/local/bin/yt-dlp
```

### 3.2 — Ollama (ARM nativo)

```bash
# macOS Apple Silicon (usa Metal GPU acceleration)
brew install ollama
ollama serve &

# Baixar modelo recomendado para ARM (balanço velocidade/qualidade)
ollama pull llama3.1:8b

# Linux ARM64
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.1:8b
```

### 3.3 — Docker com ARM64

```bash
# macOS: Docker Desktop com suporte nativo Apple Silicon
# Linux ARM64:
sudo apt install docker.io docker-compose-plugin
sudo usermod -aG docker $USER

# Verificar arquitetura
docker info | grep Architecture   # deve mostrar aarch64
```

### 3.4 — DaVinci Resolve (ARM nativo)

1. Baixar em [blackmagicdesign.com/products/davinciresolve](https://www.blackmagicdesign.com/products/davinciresolve)
   - macOS: versão Apple Silicon (universal binary)
   - Linux ARM64: `.run` para ARM64
2. Instalar o módulo Python de scripting:

```bash
# macOS
pip3 install --user \
  /Library/Application\ Support/Blackmagic\ Design/DaVinci\ Resolve/Developer/Scripting/Modules/DaVinciResolveScript.py

# Ou adicionar ao PYTHONPATH
export RESOLVE_SCRIPT_API="/Library/Application Support/Blackmagic Design/DaVinci Resolve/Developer/Scripting"
export PYTHONPATH="$RESOLVE_SCRIPT_API/Modules:$PYTHONPATH"
```

3. Ativar scripting no Resolve: **Preferences → General → Enable scripting via local network**

---

## 4. Docker Compose Local (ARM64)

Arquivo: `docker-compose.yaml`

```yaml
version: "3.9"

services:

  toolkit:
    image: no-code-architects/toolkit:latest
    platform: linux/arm64
    ports:
      - "8080:8080"
    environment:
      - API_KEY=${TOOLKIT_API_KEY}
      # Sem cloud storage — outputs vão para volume local
      - STORAGE_PROVIDER=local
      - LOCAL_STORAGE_PATH=/app/output
      - GUNICORN_WORKERS=2          # ARM: conservar memória
      - GUNICORN_TIMEOUT=600
      - WHISPER_MODEL=base          # base roda bem em ARM sem GPU dedicada
    volumes:
      - ${HOME}/el_ra_off:/app/output
      - toolkit_tmp:/tmp

  openclaw:
    image: openclaw/openclaw:latest
    platform: linux/arm64
    depends_on:
      - toolkit
    environment:
      - TOOLKIT_API_KEY=${TOOLKIT_API_KEY}
      - TOOLKIT_URL=http://toolkit:8080
      - OLLAMA_URL=http://host.docker.internal:11434  # Ollama roda no host ARM
      - RESOLVE_HOST=host.docker.internal             # DaVinci Resolve no host
      - RESOLVE_PORT=9090
      - LOCAL_OUTPUT=${HOME}/el_ra_off
    volumes:
      - ./openclaw-skills:/app/skills
      - ./openclaw-skills/config.yaml:/app/config.yaml
      - openclaw_data:/app/data
      - openclaw_browser:/app/browser-profile
      - ${HOME}/el_ra_off:/data/el_ra_off  # acesso ao storage local
    extra_hosts:
      - "host.docker.internal:host-gateway"

volumes:
  toolkit_tmp:
  openclaw_data:
  openclaw_browser:
```

---

## 5. Pipeline Detalhado

### Etapa 0 — Trigger

```
/shorts https://www.youtube.com/watch?v=VIDEO_ID [--count 3] [--lang pt]
```

Parâmetros:
- `--count N`: número de Shorts (padrão: 3)
- `--lang`: idioma (padrão: auto-detect)
- `--style`: estilo de legenda — `classic | karaoke | highlight | word` (padrão: `highlight`)
- `--min-duration`: duração mínima em segundos (padrão: 15)
- `--max-duration`: duração máxima em segundos (padrão: 30)
- `--grade`: preset de color grade (padrão: `cinematic` — ver Seção 7.4)

---

### Etapa 1 — Download do Vídeo

**Executor:** OpenClaw shell skill → `yt-dlp`

```bash
yt-dlp \
  -f "bestvideo[height<=1080][ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]" \
  --merge-output-format mp4 \
  --concurrent-fragments 4 \
  -o "${HOME}/el_ra_off/source/%(id)s.mp4" \
  "https://www.youtube.com/watch?v=VIDEO_ID"
```

Saída: `~/el_ra_off/source/VIDEO_ID.mp4`

---

### Etapa 2 — Transcrição com Timestamps

**Executor:** no-code-architects-toolkit (Docker ARM64)
**Endpoint:** `POST http://localhost:8080/v1/media/transcribe`

```json
{
  "url": "file:///data/el_ra_off/source/VIDEO_ID.mp4",
  "language": "pt",
  "response_type": "segments",
  "word_timestamps": true
}
```

Saída salva em: `~/el_ra_off/transcriptions/VIDEO_ID.json`

> **Nota ARM:** O Whisper `base` roda em ~2–4x velocidade real num Apple M2 usando CPU. Para acelerar, use o modelo `small` com `compute_type=int8` (quantizado para ARM).

---

### Etapa 3 — Análise Viral com Ollama

**Executor:** OpenClaw → `POST http://localhost:11434/api/chat`
**Modelo:** `llama3.1:8b` (usa Metal GPU no Apple Silicon automaticamente)

#### 3.1 — Prompt de Pontuação

```python
PROMPT_SCORE = """
Você é um especialista em criação de conteúdo viral para YouTube Shorts.
Analise os segmentos de um vídeo do canal @el_ra_off (15–30 segundos cada)
e pontue de 0 a 100 com base em:

- Hook strength (0-30): frase de abertura que prende atenção imediatamente?
- Valor autossuficiente (0-25): faz sentido sem contexto externo?
- Completude narrativa (0-25): tem início, meio e fim?
- Emoção/energia (0-20): humor, surpresa, entusiasmo ou tensão?

Segmentos (JSON com start, end, text):
{segments_json}

Retorne SOMENTE JSON:
{{"ranked_segments": [{{"start": 0.0, "end": 25.3, "score": 87, "hook": "frase de abertura", "reason": "motivo"}}]}}
"""
```

#### 3.2 — Seleção

Filtra segmentos com `score ≥ 60`, duração entre 15–30s, sem sobreposição temporal, e seleciona os top-N.

#### 3.3 — Geração de Metadados

```python
PROMPT_METADATA = """
Segmento de vídeo do canal @el_ra_off. Gere metadados para YouTube Shorts:

Transcrição: {segment_text}

Retorne JSON:
{{
  "title": "título com emoji, máx 60 chars, chamativo",
  "description": "descrição, máx 150 chars",
  "hashtags": ["#Shorts", "#elraoff", ...]
}}
"""
```

---

### Etapa 4 — Edição e Renderização no DaVinci Resolve

**Executor:** OpenClaw → Python Scripting API do DaVinci Resolve (conexão via rede local)

O DaVinci Resolve deve estar aberto na máquina. OpenClaw conecta via `DaVinciResolveScript` e executa o pipeline completo de edição para cada Short.

#### 4.1 — Script de Automação Principal

Arquivo: `openclaw-skills/resolve_editor.py`

```python
"""
DaVinci Resolve Automation — YouTube Shorts Generator
Requer: DaVinci Resolve aberto com scripting habilitado.
Compatível: ARM64 (Apple Silicon / Linux ARM)
"""

import sys
import os
import json
import time

# Adiciona path do módulo Resolve (macOS Apple Silicon)
RESOLVE_SCRIPT_PATH = (
    "/Library/Application Support/Blackmagic Design/DaVinci Resolve"
    "/Developer/Scripting/Modules"
)
if RESOLVE_SCRIPT_PATH not in sys.path:
    sys.path.append(RESOLVE_SCRIPT_PATH)

import DaVinciResolveScript as dvr_script


def get_resolve():
    """Conecta ao DaVinci Resolve em execução."""
    resolve = dvr_script.scriptapp("Resolve")
    if resolve is None:
        raise RuntimeError(
            "DaVinci Resolve não encontrado. Certifique-se que está aberto "
            "e com scripting habilitado em Preferences → General."
        )
    return resolve


def create_short(
    source_path: str,
    start_sec: float,
    end_sec: float,
    srt_path: str,
    output_path: str,
    title: str,
    grade_preset: str = "cinematic",
    project_name: str = "el_ra_off_shorts",
) -> str:
    """
    Cria um Short completo no DaVinci Resolve:
    - Importa fonte
    - Cria timeline 1080×1920 (9:16)
    - Recorta o segmento (start → end)
    - Auto-Reframe ou crop vertical
    - Aplica color grade preset
    - Adiciona legendas do SRT
    - Renderiza para output_path
    Retorna o path do arquivo renderizado.
    """
    resolve  = get_resolve()
    pm       = resolve.GetProjectManager()

    # Abre ou cria o projeto de trabalho
    project = pm.LoadProject(project_name)
    if project is None:
        project = pm.CreateProject(project_name)
    pm.LoadProject(project_name)

    media_pool = project.GetMediaPool()
    root_bin   = media_pool.GetRootFolder()

    # ── 1. Importa o vídeo fonte no Media Pool ────────────────────────────
    imported = media_pool.ImportMedia([source_path])
    if not imported:
        raise RuntimeError(f"Falha ao importar {source_path}")
    clip = imported[0]

    # ── 2. Cria timeline 9:16 (1080×1920 @ 30fps) ────────────────────────
    timeline_name = f"short_{os.path.basename(output_path).replace('.mp4', '')}"
    project.SetSetting("timelineResolutionWidth",  "1080")
    project.SetSetting("timelineResolutionHeight", "1920")
    project.SetSetting("timelineFrameRate", "30")

    timeline = media_pool.CreateEmptyTimeline(timeline_name)
    if timeline is None:
        raise RuntimeError(f"Falha ao criar timeline {timeline_name}")
    project.SetCurrentTimeline(timeline)

    # ── 3. Adiciona o clipe recortado (start → end) ───────────────────────
    fps        = 30
    in_frame   = int(start_sec * fps)
    out_frame  = int(end_sec   * fps)

    media_pool.AppendToTimeline([{
        "mediaPoolItem": clip,
        "startFrame":    in_frame,
        "endFrame":      out_frame,
        "mediaType":     1,   # 1 = Video+Audio
    }])

    # ── 4. Auto-Reframe para 9:16 ─────────────────────────────────────────
    # Aplica Smart Reframe do Resolve (detecta sujeito e recorta)
    timeline_item = timeline.GetItemListInTrack("video", 1)[0]
    timeline_item.SetProperty("CropLeft",   0)
    timeline_item.SetProperty("CropRight",  0)
    timeline_item.SetProperty("CropTop",    0)
    timeline_item.SetProperty("CropBottom", 0)
    # Smart Reframe via Transform:
    # Escala para preencher altura e centraliza horizontalmente
    timeline_item.SetProperty("ZoomX", 1.778)   # 1920/1080 para preencher altura
    timeline_item.SetProperty("ZoomY", 1.778)
    timeline_item.SetProperty("Pan",   0.0)      # centralizado
    timeline_item.SetProperty("Tilt",  0.0)

    # ── 5. Aplica Color Grade preset ──────────────────────────────────────
    color_page = resolve.OpenPage("color")
    _apply_grade_preset(project, timeline_item, grade_preset)
    resolve.OpenPage("cut")

    # ── 6. Importa e adiciona legendas (SRT) ─────────────────────────────
    if os.path.exists(srt_path):
        subtitle_track = timeline.GetTrackCount("subtitle")
        if subtitle_track == 0:
            timeline.AddTrack("subtitle")
        # Importa SRT diretamente (Resolve 18.5+)
        timeline.ImportIntoTimeline(srt_path, {
            "startFramerate": "30",
            "destTrackIndex": 1,
            "importType":     "Subtitle",
        })

    # ── 7. Configura render e exporta ─────────────────────────────────────
    project.SetRenderSettings({
        "SelectAllFrames":      True,
        "ExportVideo":          True,
        "ExportAudio":          True,
        "FormatWidth":          1080,
        "FormatHeight":         1920,
        "FrameRate":            30.0,
        "VideoQuality":         0,        # 0 = automático (H.264 HW encoder no ARM)
        "VideoCodec":           "H.264",
        "AudioCodec":           "AAC",
        "AudioBitDepth":        16,
        "AudioSampleRate":      48000,
        "CustomName":           os.path.basename(output_path).replace(".mp4", ""),
        "TargetDir":            os.path.dirname(output_path),
    })

    render_job_id = project.AddRenderJob()
    project.StartRendering(render_job_id)

    # Aguarda conclusão do render
    while project.IsRenderingInProgress():
        status = project.GetRenderJobStatus(render_job_id)
        print(f"  Renderizando... {status.get('CompletionPercentage', 0):.0f}%")
        time.sleep(3)

    render_status = project.GetRenderJobStatus(render_job_id)
    if render_status["JobStatus"] != "Complete":
        raise RuntimeError(f"Render falhou: {render_status}")

    return output_path


def _apply_grade_preset(project, timeline_item, preset_name: str):
    """Aplica um preset de color grade ao item."""
    PRESETS = {
        "cinematic": {
            # Lift/Gamma/Gain para look cinemático frio
            "Lift":   {"R": -0.02, "G": -0.01, "B":  0.01},
            "Gamma":  {"R":  0.00, "G":  0.00, "B": -0.02},
            "Gain":   {"R":  1.02, "G":  1.00, "B":  0.98},
            "Contrast": 1.05,
            "Saturation": 0.95,
        },
        "warm": {
            "Lift":   {"R":  0.01, "G":  0.00, "B": -0.01},
            "Gamma":  {"R":  0.02, "G":  0.01, "B": -0.02},
            "Gain":   {"R":  1.03, "G":  1.01, "B":  0.97},
            "Contrast": 1.03,
            "Saturation": 1.05,
        },
        "vibrant": {
            "Lift":   {"R":  0.00, "G":  0.00, "B":  0.00},
            "Gamma":  {"R":  0.00, "G":  0.00, "B":  0.00},
            "Gain":   {"R":  1.00, "G":  1.00, "B":  1.00},
            "Contrast": 1.08,
            "Saturation": 1.20,
        },
        "none": None,
    }

    preset = PRESETS.get(preset_name)
    if preset is None:
        return

    color_info = timeline_item.GetColorInformation()
    if color_info is None:
        return

    # Aplica via NodeGraph do Color page (nó primário)
    node_graph = timeline_item.GetNodeGraph()
    if node_graph:
        primary_node = node_graph.GetNodeAtIndex(1)
        if primary_node:
            primary_node.SetProperty("Lift",       preset["Lift"])
            primary_node.SetProperty("Gamma",      preset["Gamma"])
            primary_node.SetProperty("Gain",       preset["Gain"])
            primary_node.SetProperty("Contrast",   preset["Contrast"])
            primary_node.SetProperty("Saturation", preset["Saturation"])


def batch_create_shorts(jobs: list) -> list:
    """
    Processa múltiplos Shorts em sequência no Resolve.
    jobs: lista de dicts com campos de create_short()
    Retorna lista de paths renderizados.
    """
    results = []
    for i, job in enumerate(jobs, 1):
        print(f"\n[{i}/{len(jobs)}] Editando Short: {job['title']}")
        try:
            path = create_short(**job)
            results.append({"success": True, "path": path, "title": job["title"]})
            print(f"  ✓ Renderizado: {path}")
        except Exception as e:
            results.append({"success": False, "error": str(e), "title": job["title"]})
            print(f"  ✗ Erro: {e}")
    return results


if __name__ == "__main__":
    # Chamado pelo OpenClaw com JSON via stdin
    jobs = json.load(sys.stdin)
    results = batch_create_shorts(jobs)
    json.dump(results, sys.stdout, ensure_ascii=False, indent=2)
```

#### 4.2 — Color Grade Presets Disponíveis

| Preset | Look | Indicado para |
|---|---|---|
| `cinematic` | Frio, contraste moderado | Vlogs, tutoriais |
| `warm` | Tons quentes, saturação leve | Lifestyle, viagens |
| `vibrant` | Alto contraste, cores vivas | Gaming, highlights |
| `none` | Sem grade (cor original) | Talking head sem edição |

---

### Etapa 5 — Upload para YouTube via OpenClaw Browser

**Executor:** OpenClaw browser automation (Playwright, headless)
**Sessão:** cookies persistidos em volume Docker

```python
async def upload_short_to_youtube(local_path: str, title: str, description: str) -> str:
    """Abre YouTube Studio e faz upload do Short via browser automation."""
    browser = await openclaw.browser.launch(
        headless=True,
        user_data_dir="/app/browser-profile"   # sessão autenticada persistida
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

    for _ in range(3):   # Detalhes → Elementos → Verificações
        await page.click("#next-button")
        await page.wait_for_timeout(1500)

    await page.click("tp-yt-paper-radio-button[name='PUBLIC']")
    await page.click("#done-button")
    await page.wait_for_selector(".video-url-fadeable", timeout=120000)

    short_url = await page.get_attribute(".video-url-fadeable a", "href")
    await browser.close()
    return short_url


async def authenticate_youtube_once():
    """Primeira execução: login manual para salvar cookies."""
    browser = await openclaw.browser.launch(
        headless=False,                          # visível para o usuário fazer login
        user_data_dir="/app/browser-profile"
    )
    page = await browser.new_page()
    await page.goto("https://studio.youtube.com")
    input("Faça login no YouTube Studio e pressione ENTER para continuar...")
    await browser.close()
    print("✓ Sessão salva. Próximas execuções serão automáticas (headless).")
```

---

### Etapa 6 — Notificação

OpenClaw envia ao usuário via chat:

```
✅ 3 Shorts publicados em @el_ra_off!

📹 Short 1 (00:12–00:27) — Score: 91 | Grade: cinematic
   Título: "🔥 Como fazer X em 15 segundos"
   🔗 https://youtube.com/shorts/XXXXXXXXX

📹 Short 2 (05:10–05:28) — Score: 85 | Grade: cinematic
   Título: "😱 Esse truque ninguém te contou"
   🔗 https://youtube.com/shorts/XXXXXXXXX

📹 Short 3 (12:33–12:50) — Score: 78 | Grade: cinematic
   Título: "⚡ Resultado em 17 segundos"
   🔗 https://youtube.com/shorts/XXXXXXXXX

⏱ Tempo total: 11m 20s
📁 Arquivos: ~/el_ra_off/shorts/
```

---

## 6. OpenClaw Skill Completa

Arquivo: `openclaw-skills/youtube_shorts_skill.py`

```python
"""
OpenClaw Skill: YouTube Shorts Generator — Local ARM Edition
Orquestra o pipeline completo: download → transcrição → análise viral
→ edição DaVinci Resolve → upload YouTube.
"""

import httpx
import json
import re
import subprocess
import asyncio
import os
from pathlib import Path

TOOLKIT_URL  = os.getenv("TOOLKIT_URL",  "http://toolkit:8080")
TOOLKIT_KEY  = os.getenv("TOOLKIT_API_KEY", "")
OLLAMA_URL   = os.getenv("OLLAMA_URL",   "http://host.docker.internal:11434")
OLLAMA_MODEL = "llama3.1:8b"
LOCAL_OUTPUT = os.getenv("LOCAL_OUTPUT", "/data/el_ra_off")
RESOLVE_HOST = os.getenv("RESOLVE_HOST", "host.docker.internal")

HEADERS = {"X-API-Key": TOOLKIT_KEY, "Content-Type": "application/json"}


def extract_video_id(url: str) -> str:
    m = re.search(r"(?:v=|youtu\.be/)([A-Za-z0-9_-]{11})", url)
    if not m:
        raise ValueError(f"URL inválida: {url}")
    return m.group(1)


async def step_download(url: str, video_id: str) -> str:
    output = f"{LOCAL_OUTPUT}/source/{video_id}.mp4"
    Path(output).parent.mkdir(parents=True, exist_ok=True)
    if Path(output).exists():
        return output   # já baixado anteriormente
    subprocess.run([
        "yt-dlp",
        "-f", "bestvideo[height<=1080][ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]",
        "--merge-output-format", "mp4",
        "--concurrent-fragments", "4",
        "-o", output, url
    ], check=True)
    return output


async def step_transcribe(source_path: str, lang: str) -> dict:
    async with httpx.AsyncClient(timeout=600) as client:
        resp = await client.post(
            f"{TOOLKIT_URL}/v1/media/transcribe",
            headers=HEADERS,
            json={
                "url": f"file://{source_path}",
                "language": lang,
                "response_type": "segments",
                "word_timestamps": True,
            }
        )
        resp.raise_for_status()
        return resp.json()


async def step_score(segments: list, max_dur: int) -> list:
    windows = _build_windows(segments, max_dur)
    prompt  = (
        "Você é especialista em YouTube Shorts virais do canal @el_ra_off. "
        "Pontue de 0-100 cada segmento. Retorne JSON: "
        '{{"ranked_segments":[{{"start":0,"end":0,"score":0,"hook":"","reason":""}}]}}\n\n'
        f"Segmentos:\n{json.dumps(windows, ensure_ascii=False)}"
    )
    async with httpx.AsyncClient(timeout=120) as client:
        resp = await client.post(
            f"{OLLAMA_URL}/api/chat",
            json={
                "model":   OLLAMA_MODEL,
                "messages": [{"role": "user", "content": prompt}],
                "stream":  False,
                "format":  "json",
            }
        )
        resp.raise_for_status()
        data = json.loads(resp.json()["message"]["content"])
        return data.get("ranked_segments", [])


async def step_metadata(segment_text: str) -> dict:
    prompt = (
        "Gere metadados para YouTube Shorts do canal @el_ra_off. "
        'Retorne JSON: {{"title":"(máx 60 chars com emoji)","description":"(máx 150 chars)","hashtags":["#Shorts"]}}\n\n'
        f"Segmento: {segment_text}"
    )
    async with httpx.AsyncClient(timeout=60) as client:
        resp = await client.post(
            f"{OLLAMA_URL}/api/chat",
            json={
                "model":   OLLAMA_MODEL,
                "messages": [{"role": "user", "content": prompt}],
                "stream":  False,
                "format":  "json",
            }
        )
        resp.raise_for_status()
        return json.loads(resp.json()["message"]["content"])


def step_build_resolve_jobs(selected: list, segments: list, video_id: str,
                             source_path: str, grade: str) -> list:
    """Prepara a lista de jobs para o script resolve_editor.py."""
    jobs = []
    for idx, seg in enumerate(selected, 1):
        clip_segs   = [s for s in segments if s["start"] >= seg["start"] and s["end"] <= seg["end"]]
        srt_content = _to_srt(clip_segs, offset=seg["start"])
        srt_path    = f"{LOCAL_OUTPUT}/clips/{video_id}_short_{idx}.srt"
        out_path    = f"{LOCAL_OUTPUT}/shorts/{video_id}_short_{idx}.mp4"

        Path(srt_path).parent.mkdir(parents=True, exist_ok=True)
        Path(out_path).parent.mkdir(parents=True, exist_ok=True)
        Path(srt_path).write_text(srt_content, encoding="utf-8")

        jobs.append({
            "source_path":  source_path,
            "start_sec":    seg["start"],
            "end_sec":      seg["end"],
            "srt_path":     srt_path,
            "output_path":  out_path,
            "title":        seg.get("title", f"Short {idx}"),
            "grade_preset": grade,
        })
    return jobs


async def step_resolve_render(jobs: list) -> list:
    """Executa o resolve_editor.py no host (fora do container)."""
    script = "/app/skills/resolve_editor.py"
    proc   = await asyncio.create_subprocess_exec(
        "python3", script,
        stdin=asyncio.subprocess.PIPE,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE,
    )
    stdout, stderr = await proc.communicate(
        input=json.dumps(jobs, ensure_ascii=False).encode()
    )
    if proc.returncode != 0:
        raise RuntimeError(f"resolve_editor.py falhou:\n{stderr.decode()}")
    return json.loads(stdout.decode())


async def step_upload(local_path: str, title: str, description: str) -> str:
    browser = await openclaw.browser.launch(
        headless=True, user_data_dir="/app/browser-profile"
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
    for _ in range(3):
        await page.click("#next-button")
        await page.wait_for_timeout(1500)
    await page.click("tp-yt-paper-radio-button[name='PUBLIC']")
    await page.click("#done-button")
    await page.wait_for_selector(".video-url-fadeable", timeout=120000)
    url = await page.get_attribute(".video-url-fadeable a", "href")
    await browser.close()
    return url


# ── Entry point ───────────────────────────────────────────────────────────────

async def handle_shorts_command(
    youtube_url: str, count: int = 3, lang: str = "pt",
    style: str = "highlight", min_dur: int = 15, max_dur: int = 30,
    grade: str = "cinematic"
):
    video_id = extract_video_id(youtube_url)

    yield f"⬇️  Baixando vídeo `{video_id}`..."
    source = await step_download(youtube_url, video_id)

    yield "🎙️  Transcrevendo com Whisper..."
    tx       = await step_transcribe(source, lang)
    segments = tx["segments"]

    yield f"🧠  Analisando {len(segments)} segmentos com Ollama ({OLLAMA_MODEL})..."
    scored   = await step_score(segments, max_dur)
    filtered = [s for s in scored if s["score"] >= 60
                and min_dur <= (s["end"] - s["start"]) <= max_dur]
    filtered.sort(key=lambda x: x["score"], reverse=True)
    selected = filtered[:count]

    if not selected:
        yield "⚠️  Nenhum segmento com score ≥ 60 encontrado. Tente com --min-duration menor."
        return

    yield f"📝  Gerando metadados para {len(selected)} Shorts..."
    for seg in selected:
        clip_text    = " ".join(s["text"] for s in segments
                                if s["start"] >= seg["start"] and s["end"] <= seg["end"])
        meta         = await step_metadata(clip_text)
        seg["title"] = meta["title"]
        seg["desc"]  = meta["description"] + "\n\n" + " ".join(meta["hashtags"])

    yield "🎬  Enviando para DaVinci Resolve (edição, grade, legendas, render)..."
    jobs    = step_build_resolve_jobs(selected, segments, video_id, source, grade)
    renders = await step_resolve_render(jobs)

    results = []
    for seg, job, render in zip(selected, jobs, renders):
        if not render["success"]:
            yield f"⚠️  Erro no render do Short '{job['title']}': {render['error']}"
            continue

        yield f"📤  Fazendo upload do Short '{job['title']}' para o YouTube..."
        yt_url = await step_upload(
            local_path=render["path"],
            title=seg["title"],
            description=seg["desc"]
        )
        results.append({**seg, "youtube_url": yt_url, "path": render["path"]})

    lines = [f"✅ {len(results)} Short(s) publicados em @el_ra_off!\n"]
    for i, r in enumerate(results, 1):
        s, e = r["start"], r["end"]
        ts   = f"{int(s//60):02d}:{int(s%60):02d}–{int(e//60):02d}:{int(e%60):02d}"
        lines += [
            f"📹 Short {i} ({ts}) — Score: {r['score']} | Grade: {grade}",
            f"   Título: {r['title']}",
            f"   🔗 {r['youtube_url']}\n"
        ]
    lines.append(f"📁 Arquivos locais: ~/el_ra_off/shorts/")
    yield "\n".join(lines)


# ── Helpers ───────────────────────────────────────────────────────────────────

def _build_windows(segments: list, max_dur: int) -> list:
    windows, cur, start = [], [], None
    for seg in segments:
        if start is None:
            start = seg["start"]
        cur.append(seg)
        if seg["end"] - start >= max_dur:
            windows.append({"start": start, "end": seg["end"],
                            "text": " ".join(s["text"] for s in cur)})
            cur, start = [], None
    if cur:
        windows.append({"start": start, "end": cur[-1]["end"],
                        "text": " ".join(s["text"] for s in cur)})
    return windows


def _to_srt(segments: list, offset: float = 0.0) -> str:
    def fmt(t):
        t = max(0.0, t - offset)
        h, m = int(t // 3600), int((t % 3600) // 60)
        s = t % 60
        return f"{h:02d}:{m:02d}:{s:06.3f}".replace(".", ",")
    return "\n".join(
        f"{i}\n{fmt(seg['start'])} --> {fmt(seg['end'])}\n{seg['text'].strip()}\n"
        for i, seg in enumerate(segments, 1)
    )
```

---

## 7. Configuração do OpenClaw

Arquivo: `openclaw-skills/config.yaml`

```yaml
agent:
  name: "ShortsMaker"
  description: "Gera e publica YouTube Shorts do canal @el_ra_off"
  platform: telegram

llm:
  provider: ollama
  base_url: "http://host.docker.internal:11434"
  model: "llama3.1:8b"
  context_window: 65536
  temperature: 0.3

skills:
  - name: youtube_shorts
    file: youtube_shorts_skill.py
    trigger: "/shorts"
    parameters:
      url:          { type: string,  required: true }
      count:        { type: integer, default: 3,           min: 1, max: 5 }
      lang:         { type: string,  default: "pt" }
      style:        { type: string,  default: "highlight", enum: [classic, karaoke, highlight, word] }
      min_duration: { type: integer, default: 15 }
      max_duration: { type: integer, default: 30 }
      grade:        { type: string,  default: "cinematic", enum: [cinematic, warm, vibrant, none] }

browser:
  engine: playwright
  headless: true
  profile_dir: "/app/browser-profile"
  allowed_domains:
    - studio.youtube.com
    - accounts.google.com

security:
  sandbox: docker
  allowed_commands: [yt-dlp, ffprobe, gsutil, python3]
  resolve_host: "host.docker.internal"
  resolve_port: 9090
```

---

## 8. Fluxo de Dados Completo

```
/shorts https://youtu.be/VIDEO_ID
    │
    ▼ yt-dlp (ARM nativo)
~/el_ra_off/source/VIDEO_ID.mp4
    │
    ▼ POST /v1/media/transcribe (toolkit Docker ARM64 + Whisper base)
~/el_ra_off/transcriptions/VIDEO_ID.json
    (segmentos com timestamps por palavra)
    │
    ▼ Ollama llama3.1:8b (Metal GPU — Apple Silicon)
Segmentos ranqueados (top-N, score ≥ 60, 15–30s)
    │
    ▼ Ollama llama3.1:8b (geração de título + descrição)
Metadados por Short (.json)
    │
    ├──── Para cada Short selecionado:
    │
    ▼ DaVinci Resolve Python API (native ARM app)
    │  • Importa vídeo fonte
    │  • Cria timeline 1080×1920 @ 30fps
    │  • Auto-Reframe / zoom para 9:16
    │  • Color grade (cinematic/warm/vibrant)
    │  • Importa SRT → trilha de legendas
    │  • Render H.264 hardware (VideoToolbox ARM)
    ▼
~/el_ra_off/shorts/VIDEO_ID_short_N.mp4
    │
    ▼ OpenClaw browser (Playwright headless)
    │  YouTube Studio → upload → título → descrição → Público → Publicar
    ▼
https://youtube.com/shorts/XXXXXXXXX
    │
    ▼ Notificação via chat (Telegram/Discord)
Links dos Shorts publicados
```

---

## 9. Otimizações ARM64

| Componente | Otimização |
|---|---|
| **Ollama** | Usa Metal GPU (Apple Silicon) automaticamente — sem configuração extra |
| **Whisper** | `compute_type=int8` reduz uso de RAM em 50% mantendo qualidade |
| **DaVinci Resolve** | VideoToolbox (H.264/H.265 hardware encode) — render rápido sem GPU dedicada |
| **yt-dlp** | `--concurrent-fragments 4` para download paralelo |
| **Docker** | `platform: linux/arm64` evita emulação x86 (Rosetta) |
| **Gunicorn** | 2 workers (conserva RAM; Whisper já é multi-thread internamente) |

---

## 10. Critérios de Qualidade

| Critério | Requisito |
|---|---|
| Duração | 15–30 segundos |
| Resolução | 1080×1920 (9:16) |
| Frame rate | 30 fps |
| Codec vídeo | H.264 (VideoToolbox hardware ARM) |
| Codec áudio | AAC 48kHz |
| Color grade | Preset aplicado via DaVinci Resolve |
| Legendas | Trilha SRT importada no Resolve, visível no player |
| Score mínimo | ≥ 60 (Ollama) |
| Hook inicial | Primeiros 3 segundos com frase de gancho |

---

## 11. Extensões Futuras

| Feature | Prioridade | Descrição |
|---|---|---|
| Agendamento via RSS | Alta | Detectar novos vídeos no canal via RSS feed e processar automaticamente |
| Thumbnail automática | Média | Extrair keyframe via DaVinci Resolve Fusion e usar como thumbnail no upload |
| A/B de títulos | Média | Gerar 3 variações de título e publicar para teste |
| Tradução multilíngue | Baixa | Gerar versões legendadas em inglês e espanhol |
| Dashboard web | Baixa | Interface local para revisar e aprovar Shorts antes do upload |
