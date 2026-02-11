# FFmpeg Usage Analysis

Comprehensive analysis of how FFmpeg is used throughout the No-Code Architects Toolkit codebase.

---

## Table of Contents

1. [Overview](#overview)
2. [Execution Methods](#execution-methods)
3. [Operations Catalog](#operations-catalog)
4. [FFprobe Usage](#ffprobe-usage)
5. [Error Handling Patterns](#error-handling-patterns)
6. [File & Configuration Reference](#file--configuration-reference)
7. [Architecture Diagram](#architecture-diagram)

---

## Overview

The application is a **Flask-based REST API** that wraps FFmpeg into cloud-accessible media processing endpoints. Every operation follows the same lifecycle:

1. Client sends a JSON POST request with a media URL
2. The server downloads the file to `/tmp/`
3. FFmpeg processes the media
4. The output is uploaded to cloud storage (GCP, S3, Google Drive, Dropbox)
5. Temporary files are cleaned up

FFmpeg is invoked through **two distinct methods** depending on the operation.

---

## Execution Methods

### Method 1: `ffmpeg-python` Library

Used by the majority of operations. Provides a fluent Python API that builds and runs FFmpeg commands.

**Dependency:** `ffmpeg-python` (in `requirements.txt`)

```python
import ffmpeg

# Basic pattern
ffmpeg.input(input_path).output(output_path, **options).run()

# With overwrite and capture
ffmpeg.input(input_path) \
    .output(output_path, acodec='libmp3lame', audio_bitrate='128k') \
    .overwrite_output() \
    .run(capture_stdout=True, capture_stderr=True)
```

**Files using this method:**
| File | Operation |
|------|-----------|
| `services/ffmpeg_toolkit.py:17-23` | MP3 conversion |
| `services/ffmpeg_toolkit.py:58-62` | Video concatenation |
| `services/caption_video.py:190-194` | Subtitle embedding |
| `services/v1/video/caption_video.py:740-744` | V1 subtitle embedding |
| `services/v1/video/concatenate.py:31-34` | V1 video concatenation |
| `services/v1/media/transform/media_to_mp3.py:16-23` | V1 MP3 conversion |

### Method 2: Direct `subprocess.run()`

Used when the `ffmpeg-python` API is insufficient (complex filters, audio mixing, custom options).

```python
import subprocess

cmd = ['ffmpeg', '-y', '-i', input_path, ...]
subprocess.run(cmd, check=True, capture_output=True, text=True)
```

**Files using this method:**
| File | Operation |
|------|-----------|
| `services/v1/ffmpeg/ffmpeg_compose.py:83-128` | Flexible JSON-driven composition |
| `services/audio_mixing.py:24-60` | Audio/video mixing |
| `services/extract_keyframes.py:13-23` | Keyframe extraction |
| `services/image_to_video.py:41-53` | Image-to-video with zoom-pan |
| `services/v1/ffmpeg/ffmpeg_compose.py:35-43` | Thumbnail generation |

---

## Operations Catalog

### 1. Media to MP3 Conversion

**Files:** `services/ffmpeg_toolkit.py:9-35`, `services/v1/media/transform/media_to_mp3.py:9-35`

**FFmpeg command equivalent:**
```
ffmpeg -i <input> -acodec libmp3lame -b:a 128k <output>.mp3
```

**Configurable parameters:**
- `bitrate` — Audio bitrate (validated pattern: `^[0-9]+k$`, default: `128k`)

**Codecs:** `libmp3lame` (output)

---

### 2. Video Concatenation

**Files:** `services/ffmpeg_toolkit.py:37-79`, `services/v1/video/concatenate.py:9-51`

**FFmpeg command equivalent:**
```
ffmpeg -f concat -safe 0 -i concat_list.txt -c copy <output>.mp4
```

**How it works:**
1. Downloads all video URLs to `/tmp/`
2. Writes a concat list file with absolute paths: `file '/tmp/job_input_0'`
3. Uses FFmpeg's concat demuxer with stream copy (lossless, no re-encode)

**Codecs:** Stream copy (`c='copy'`) — no transcoding

---

### 3. Audio/Video Mixing

**File:** `services/audio_mixing.py:12-66`

**FFmpeg command equivalent:**
```
ffmpeg -y -i <video> -i <audio> \
  -filter_complex "[1:a]volume=0.5,atrim=duration=30[a]" \
  -map 0:v -map [a] -c:v copy -c:a aac -t 30 <output>.mp4
```

**Configurable parameters:**
- `video_vol` — Video volume (0-100, scaled to 0.0-1.0)
- `audio_vol` — Audio volume (0-100, scaled to 0.0-1.0)
- `output_length` — `"video"` or `"audio"` (determines which track's duration to use)

**Behavior logic:**
- If `output_length == "audio"` and audio is longer than video: loops video with `-stream_loop -1` and re-encodes with `libx264`
- Otherwise: copies video stream (`-c:v copy`)
- Audio is always re-encoded to AAC (`-c:a aac`)
- Uses `ffprobe` to get durations of both inputs before processing

**Codecs:** `libx264` (video, only when looping), `aac` (audio output)

---

### 4. Video Captioning (Legacy)

**File:** `services/caption_video.py:89-215`

**FFmpeg command equivalent:**
```
ffmpeg -i <video> -vf "subtitles='<subtitle_file>':force_style='FontName=Arial,FontSize=24,...'" \
  -acodec copy <output>.mp4
```

**Subtitle formats supported:** `.srt`, `.vtt`, `.ass`

**Configurable parameters:**
- `font_name`, `font_size`, `primary_color`, `secondary_color`, `outline_color`, `back_color`
- `bold`, `italic`, `underline`, `strikeout`
- `alignment` (1-9, ASS alignment grid), `margin_v`, `margin_l`, `margin_r`
- `outline`, `shadow`, `blur`, `border_style`, `encoding`, `spacing`, `angle`

**Font handling:**
- Fonts loaded from `/usr/share/fonts/custom/*.ttf` at module init
- Validated against `fontconfig` via `fc-list`
- ASS subtitles use embedded style lines; SRT subtitles use `force_style`

**Codecs:** Video re-encoded (subtitle burn-in), audio copied (`acodec='copy'`)

---

### 5. Video Captioning V1 (Advanced)

**File:** `services/v1/video/caption_video.py:615-755`

**Five subtitle styles:**

| Style | Handler | Behavior |
|-------|---------|----------|
| `classic` | `handle_classic()` (line 297) | Standard positioned text per segment |
| `karaoke` | `handle_karaoke()` (line 331) | Words highlighted with `\k` timing tags |
| `highlight` | `handle_highlight()` (line 393) | Active word colored differently from line |
| `underline` | `handle_underline()` (line 453) | Active word underlined with `\u1` |
| `word_by_word` | `handle_word_by_word()` (line 511) | One word displayed at a time |

**Additional features over legacy:**
- Auto-transcription via Whisper (`whisper.load_model("base")`) when no captions provided
- Word-level timestamps from Whisper for karaoke/highlight/underline/word-by-word
- 9-point position grid (`top_left` through `bottom_right`) + custom `x,y` coordinates
- Text replacement dictionary (`replace` parameter)
- `all_caps` and `max_words_per_line` options
- Font validation via `matplotlib.font_manager`

**ASS generation pipeline:**
1. `generate_ass_header()` — Script info + style definition
2. Style handler — Generates `Dialogue:` event lines with positioning tags
3. Combined ASS written to file
4. FFmpeg burns subtitles: `ffmpeg.input().output(vf="subtitles='file.ass'", acodec='copy').run()`

---

### 6. Keyframe Extraction

**File:** `services/extract_keyframes.py:8-35`

**FFmpeg command equivalent:**
```
ffmpeg -i <video> -vf "select='eq(pict_type,I)',scale=iw*sar:ih,setsar=1" \
  -vsync vfr <job_id>_%03d.jpg
```

**How it works:**
- Selects only I-frames (keyframes) using `select='eq(pict_type,I)'`
- Corrects pixel aspect ratio with `scale=iw*sar:ih,setsar=1`
- Uses variable frame rate (`-vsync vfr`) to avoid duplicate frames
- Outputs numbered JPEG files

**Output:** Multiple JPEG files (`{job_id}_001.jpg`, `{job_id}_002.jpg`, ...)

---

### 7. Image to Video

**File:** `services/image_to_video.py:10-63`

**FFmpeg command equivalent:**
```
ffmpeg -framerate 30 -loop 1 -i <image> \
  -vf "scale=7680:4320,zoompan=z='min(1+(0.04*10)*on/300,1.4)':d=300:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1920x1080" \
  -c:v libx264 -t 10 -pix_fmt yuv420p <output>.mp4
```

**Configurable parameters:**
- `length` — Video duration (1-60 seconds)
- `frame_rate` — FPS (15-60)
- `zoom_speed` — Zoom rate (0-100, controls Ken Burns effect intensity)

**Resolution handling:**
- Landscape images: upscale to 7680x4320, output at 1920x1080
- Portrait images: upscale to 4320x7680, output at 1080x1920
- Uses Pillow (`PIL`) to detect image dimensions

**Codecs:** `libx264`, pixel format `yuv420p`

---

### 8. FFmpeg Compose (Flexible)

**File:** `services/v1/ffmpeg/ffmpeg_compose.py:79-142`

This is the most powerful endpoint — it allows arbitrary FFmpeg command construction via JSON.

**JSON input structure:**
```json
{
  "inputs": [
    {
      "file_url": "https://...",
      "options": [{"option": "-ss", "argument": "10"}]
    }
  ],
  "global_options": [
    {"option": "-y"}
  ],
  "filters": [
    {"filter": "[0:v]scale=1280:720[v]"}
  ],
  "outputs": [
    {
      "options": [
        {"option": "-c:v", "argument": "libx264"},
        {"option": "-f", "argument": "mp4"}
      ]
    }
  ],
  "metadata": {
    "duration": true,
    "bitrate": true,
    "encoder": true,
    "thumbnail": true,
    "filesize": true
  }
}
```

**Command construction flow:**
1. Start with `["ffmpeg"]`
2. Append global options
3. For each input: append per-input options, download file, append `-i <path>`
4. If filters present: join with `;` and append as `-filter_complex`
5. For each output: detect format from `-f` option, determine extension, append options and output path
6. Execute via `subprocess.run(command, check=True)`

**Supported output formats:** mp4, mov, avi, mkv, webm, gif, apng, jpg, png, mp3, wav, aac, flac, ogg

---

## FFprobe Usage

FFprobe is used for media analysis in three contexts:

### Duration Detection

**File:** `services/audio_mixing.py:7-10`

```python
cmd = ['ffprobe', '-v', 'error', '-show_entries', 'format=duration',
       '-of', 'default=noprint_wrappers=1:nokey=1', file_path]
result = subprocess.run(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
duration = float(result.stdout)
```

### Video Resolution Detection

**File:** `services/v1/video/caption_video.py:64-78`

```python
probe = ffmpeg.probe(video_path)  # uses ffmpeg-python's probe wrapper
video_streams = [s for s in probe['streams'] if s['codec_type'] == 'video']
width = int(video_streams[0]['width'])
height = int(video_streams[0]['height'])
```

### Comprehensive Metadata Extraction

**File:** `services/v1/ffmpeg/ffmpeg_compose.py:31-77`

```python
ffprobe_command = [
    'ffprobe', '-v', 'quiet', '-print_format', 'json',
    '-show_format', '-show_streams', filename
]
```

Extracts: `duration`, `bitrate`, `codec_name` (video & audio), `filesize`, and generates thumbnails.

---

## Error Handling Patterns

### Layer 1: FFmpeg Library Exceptions

```python
# services/caption_video.py:196-203
except ffmpeg.Error as e:
    error_message = e.stderr.decode('utf8') if e.stderr else 'Unknown FFmpeg error'
    logger.error(f"Job {job_id}: FFmpeg error: {error_message}")
    raise
```

### Layer 2: Subprocess CalledProcessError

```python
# services/v1/ffmpeg/ffmpeg_compose.py:127-128
except subprocess.CalledProcessError as e:
    raise Exception(f"FFmpeg command failed: {e.stderr}")
```

### Layer 3: Manual Return Code Checking

```python
# services/image_to_video.py:50-53
result = subprocess.run(cmd, capture_output=True, text=True)
if result.returncode != 0:
    raise subprocess.CalledProcessError(result.returncode, cmd, result.stdout, result.stderr)
```

### Layer 4: Output File Validation

```python
# services/ffmpeg_toolkit.py:28-29
if not os.path.exists(output_path):
    raise FileNotFoundError(f"Output file {output_path} does not exist after conversion.")
```

### Layer 5: Route-Level Error Handling

All route handlers wrap service calls in try/except, log with `job_id`, and return appropriate HTTP error responses with error details.

---

## File & Configuration Reference

### Service Files (FFmpeg Logic)

| File | Functions | FFmpeg Method |
|------|-----------|---------------|
| `services/ffmpeg_toolkit.py` | `process_conversion()`, `process_video_combination()` | ffmpeg-python |
| `services/audio_mixing.py` | `get_duration()`, `process_audio_mixing()` | subprocess |
| `services/caption_video.py` | `process_captioning()` | ffmpeg-python |
| `services/extract_keyframes.py` | `process_keyframe_extraction()` | subprocess |
| `services/image_to_video.py` | `process_image_to_video()` | subprocess |
| `services/v1/ffmpeg/ffmpeg_compose.py` | `process_ffmpeg_compose()`, `get_metadata()` | subprocess |
| `services/v1/video/caption_video.py` | `process_captioning_v1()`, `get_video_resolution()` | ffmpeg-python |
| `services/v1/video/concatenate.py` | `process_video_concatenate()` | ffmpeg-python |
| `services/v1/media/transform/media_to_mp3.py` | `process_media_to_mp3()`, `process_video_combination()` | ffmpeg-python |

### Codec Usage Summary

| Codec | Purpose | Used In |
|-------|---------|---------|
| `libmp3lame` | MP3 audio encoding | MP3 conversion |
| `libx264` | H.264 video encoding | Image-to-video, audio mixing (loop mode), compose |
| `aac` | AAC audio encoding | Audio mixing |
| `copy` | Stream copy (no transcode) | Concatenation, captioning (audio track) |

### Key Constants

| Constant | Value | Used In |
|----------|-------|---------|
| `STORAGE_PATH` | `"/tmp/"` | All services |
| `FONTS_DIR` | `"/usr/share/fonts/custom"` | Legacy captioning |
| Default bitrate | `"128k"` | MP3 conversion |
| Default pixel format | `yuv420p` | Image-to-video |

---

## Architecture Diagram

```
                    ┌──────────────────────────┐
                    │   Client (JSON POST)     │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼─────────────┐
                    │   Flask Route Layer       │
                    │   (routes/*.py)           │
                    │   - Auth & validation     │
                    │   - Job ID generation     │
                    │   - Queue management      │
                    └────────────┬─────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                   │
    ┌─────────▼────────┐ ┌──────▼───────┐ ┌────────▼────────┐
    │ ffmpeg-python    │ │ subprocess   │ │ ffprobe         │
    │                  │ │              │ │                 │
    │ - MP3 convert   │ │ - Compose    │ │ - Duration      │
    │ - Concatenate   │ │ - Mix audio  │ │ - Resolution    │
    │ - Caption embed │ │ - Keyframes  │ │ - Codec info    │
    │ - Resolution    │ │ - Img→Video  │ │ - Bitrate       │
    └────────┬─────────┘ └──────┬───────┘ └────────┬────────┘
             │                  │                   │
             └──────────────────┼───────────────────┘
                                │
                    ┌───────────▼──────────────┐
                    │   /tmp/ (local files)    │
                    └───────────┬──────────────┘
                                │
                    ┌───────────▼──────────────┐
                    │   Cloud Storage Upload   │
                    │   (GCP, S3, Drive, etc.) │
                    └──────────────────────────┘
```
