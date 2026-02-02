# TRP1 Submission Report

## 1. Environment Setup Documentation

**Workspace:**
C:\Users\comp\Documents\TRP1_AI_Content\trp1-ai-artist

**Setup Steps:**

1. Installed `uv` CLI and Python virtual environment.
2. Synchronized CLI:

```powershell
uv sync
uv run ai-content --help
uv run ai-content list-providers
uv run ai-content list-presets
```

3. Installed/updated packages:

```powershell
uv pip install -U google-genai
```

**APIs Configured:**

- **Lyria (Google Gemini)** – Instrumental music
- **MiniMax (AIMLAPI)** – Vocals + instrumental (requires verified account)
- **Veo (Google Gemini)** – Video generation
- **Kling** – Video generation (alternative)

**Issues Encountered & Resolutions:**

| Issue | Resolution / Workaround |
| --- | --- |
| MiniMax returned `403 Forbidden` due to unverified card | Could not generate vocals; documented error with screenshot |
| Veo failed: `GenerateVideoConfig` / `generate_video` missing | Updated code: `GenerateVideoConfig → GenerateVideosConfig`, `generate_video() → generate_videos()`, camelCase params, removed unsupported fields |
| Veo request failed: `429 RESOURCE_EXHAUSTED` | Documented quota issue; suggested retry with higher quota |
| Lyria WAV audio did not play in some players | Re-encoded using FFmpeg to standard WAV: `-ar 44100 -ac 2` |
| WAV → MP3 conversion via cloudconvert.com failed | Documented; used FFmpeg locally |

---

## 2. Codebase Understanding

**Package Structure (`src/ai_content/`)**

- `cli` → Command-line interface entry point (`main.py`)
- `config` → Configuration files
- `core` → Core logic
- `integrations` → External service connectors
- `pipelines` → Orchestrates prompt → provider → output
  - `music.py`, `video.py`
- `presets` → Predefined styles and options for music/video
- `providers` → Implementation per provider
  - Lyria, MiniMax, Veo, Kling
- `utils` → Utility functions

**Provider Capabilities:**

| Provider | Type | Vocals | Max Duration | Notes |
| --- | --- | --- | --- | --- |
| Lyria | Music | ❌ | N/A | Instrumental only, realtime |
| MiniMax | Music | ✅ | N/A | Requires verified AIMLAPI account |
| Veo | Video | ❌ | 8 sec | Image-to-video |
| Kling | Video | ❌ | 10 sec | Image-to-video |

**Presets:**

- **Music**: jazz 95 nostalgic, blues 72 soulful, ethiopian-jazz 85 mystical, cinematic 100 epic, electronic 128 euphoric, ambient 60 peaceful, lofi 85 relaxed, rnb 90 sultry, salsa 180 fiery, bachata 130 romantic, kizomba 95 sensual
- **Video**: nature 16:9, urban 21:9, space 16:9, abstract 1:1, ocean 16:9, fantasy 21:9, portrait 9:16

**Adding a new preset:** Add a `MusicPreset` or `VideoPreset` in `src/ai_content/presets` and register it in `MUSIC_PRESETS` or `VIDEO_PRESETS`.

**CLI Commands & Options:**

- `music`: `--style`, `--prompt`, `--provider`, `--duration`, `--bpm`, `--lyrics`
- `video`: `--style`, `--prompt`, `--provider`, `--duration`, `--aspect`, `--image`
- Utility: `list-providers`, `list-presets`, `music-status`, `jobs`, `jobs-stats`, `jobs-sync`

**Pipeline Insights:**

- User CLI command → parses prompt/options → calls respective provider → provider returns content → content saved to `exports/`.
- Presets simplify configuration by pre-defining style, BPM, aspect ratios, etc.
- Providers encapsulate API-specific logic; pipelines abstract orchestration.

**Architecture Diagram (optional):**

```
[CLI] --> [Pipeline] --> [Provider API] --> [Output files]
```

---

## 3. Generation Log

### A. Instrumental Music (Lyria)

```powershell
uv run ai-content music --style jazz --provider lyria --duration 30 --prompt "Jazz quartet, soft piano, brushed drums, mellow sax, intimate lounge feel"
```

- **Result:** `exports/lyria_20260202_130144.wav`
- **Issue:** Original WAV did not play → fixed with FFmpeg:

```powershell
ffmpeg -i exports/lyria_20260202_130144.wav -ar 44100 -ac 2 exports/lyria_fixed.wav
```

### B. Music with Vocals (MiniMax)

```powershell
uv run ai-content music --prompt "Chill sunset vibe, soft piano" --provider minimax --lyrics lyrics.txt
```

- **Result:** ❌ Failed due to `403 Forbidden (err_unverified_card)`
- **Resolution:** Could not proceed due to verification requirement.
- **Notes:** Lyria cannot generate vocals; only MiniMax supports it.

### C. Video Generation (Veo)

```powershell
uv run ai-content video --style nature --provider veo --duration 5 --prompt "Majestic nature scene, golden hour light, gentle camera movement"
```

- **Initial Issues:** `GenerateVideoConfig` missing → patched code to `GenerateVideosConfig`, `generate_videos()`, camelCase parameters.
- **Final Result:** ❌ Failed due to quota limit `429 RESOURCE_EXHAUSTED`
- **Workarounds:** Could use `kling` or stock video APIs for free video generation.

### D. Bonus: Merge Music + Video

```powershell
ffmpeg -i video.mp4 -i music.wav -c:v copy -c:a aac -shortest output.mp4
```

- **Status:** Could not merge; video generation failed → no MP4 file available
- **Installed FFmpeg:** `winget install --id Gyan.FFmpeg -e --accept-package-agreements --accept-source-agreements`

---

## 4. Challenges & Solutions

| Challenge | Attempted Fix / Workaround |
| --- | --- |
| Lyria WAV not playing | Re-encoded with FFmpeg, fixed sample rate & channels |
| MiniMax 403 Forbidden | Documented issue; requires verified card → could not generate vocals |
| Veo `GenerateVideoConfig` missing | Patched code to `GenerateVideosConfig` and updated API calls |
| Veo `generate_video` missing | Replaced with `generate_videos()` |
| Veo image/video params mismatch | Wrapped images in `GenerateVideosSource`, removed unsupported `personGeneration` |
| Veo quota 429 | Documented, suggested retry or alternative provider |
| WAV → MP3 conversion via cloudconvert.com failed | Local FFmpeg used as alternative |

---

## 5. Insights & Learnings

- The codebase is modular; pipelines abstract provider details, making it easy to swap APIs.
- Presets simplify user interaction and standardize content generation.
- Google Gemini APIs require careful versioning; method names may change across releases.
- Free APIs like Pexels or Leonardo AI can be used as temporary workarounds for video when quota is limited.
- Learned to debug CLI → provider → API flow, patch deprecated methods, and handle audio/video encoding issues.
- Future improvements: Add robust error handling for quota limits and auto-fallback to free alternatives.

---
