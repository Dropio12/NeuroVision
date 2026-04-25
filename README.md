# NeuroVision — Brain Response Analyzer for Short-Form Content

> **GitHub repo description (add this in your repository Settings → About):**
> *AI-powered web app that predicts how a brain responds to your Instagram Reels or YouTube Shorts — using Meta's TRIBE v2 brain encoding model, brain heatmaps, and an AI-generated cognitive engagement report.*

NeuroVision is a web app that helps **content creators** understand how their audience's brain responds to short-form videos, voiceovers, or scripts. It uses Meta's [TRIBE v2](https://github.com/facebookresearch/tribev2) neuroscience model to predict which brain regions activate when someone watches your content, then asks Claude AI to turn those predictions into plain-English recommendations you can actually act on.

> ⚠️ **Heads up:** All outputs are *model-based predictions*, not measurements from real brain scans. Think of them as a smart estimate, not medical data.

---

## What can I do with it?

Upload an Instagram Reel, YouTube Short, voiceover, or even just a written script, and NeuroVision will:

1. **Predict brain activity** — figure out which brain regions (attention, emotion, vision, language, etc.) are engaged, and when.
2. **Show you heatmaps** — visual snapshots of brain activity at key moments in your content.
3. **Identify peaks and drops** — pinpoint the exact moments where engagement spikes or falls off.
4. **Generate an AI report** — Claude reads the brain data and writes a friendly, actionable breakdown of what's working and what to improve.
5. **Export everything** — download your report as HTML, PDF, or a ZIP archive.

---

## How it works (simplified)

```
Your content (video / audio / script)
        ↓
   Split into 20-second chunks
        ↓
   TRIBE v2 predicts brain activity (~20,000 data points per second)
        ↓
   Activity grouped into 7 brain networks (attention, emotion, vision…)
        ↓
   Heatmaps + GIFs generated for each chunk
        ↓
   Claude AI reads the data and writes your report
        ↓
   Download HTML / PDF / ZIP
```

---

## Quick start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Log in to Hugging Face (to download model weights)

```bash
huggingface-cli login
```

You'll need to accept the [facebook/tribev2](https://huggingface.co/facebook/tribev2) license on Hugging Face first.

### 3. Run the app

```bash
python app.py
```

Open the link printed in your terminal (e.g. `http://localhost:7860`), paste your [OpenRouter](https://openrouter.ai/) API key in the UI, and pick a tab:

| Tab | What to upload |
|-----|----------------|
| **Script** | Paste your written script — analyzes language and narrative structure |
| **Voiceover** | Upload an audio file — analyzes tone, pacing, and vocal delivery |
| **Video** | Upload a video — full visual + audio brain analysis |
| **History** | Browse and reload any past analyses instantly |

---

## Requirements at a glance

| Requirement | Details |
|-------------|---------|
| **GPU** | Strongly recommended. Tested on ~48 GB VRAM (e.g. RTX 6000 Pro on RunPod). CPU will be very slow. |
| **Python** | 3.12 or newer |
| **CUDA** | 12.x (standard for modern PyTorch) |
| **ffmpeg** | For splitting video — usually pre-installed on ML cloud images |
| **Hugging Face account** | To download the TRIBE v2 model weights |
| **OpenRouter API key** | For the Claude AI report — enter it directly in the app UI, never stored in code |

> 💡 **Cloud GPU tip:** See [docs/RUNPOD_SETUP.md](docs/RUNPOD_SETUP.md) for a step-by-step guide to spinning up a GPU pod on RunPod with all dependencies pre-configured.

---

## Resumable analysis

All results are saved to `./results/` as they're produced. If the app crashes or you close it mid-way, **re-uploading the same file picks up exactly where it left off** — no wasted GPU time or API tokens. Content is matched by file hash, not filename.

Maximum supported media length: **2 minutes** (longer files are automatically trimmed).

---

## Project files

| File | What it does |
|------|--------------|
| `app.py` | The web UI — four tabs, orchestrates the full analysis pipeline |
| `brain.py` | Loads TRIBE v2, runs predictions, maps results to brain networks |
| `persistence.py` | Saves/loads results, handles checkpointing and deduplication |
| `networks.py` | Maps brain atlas regions to seven functional networks |
| `video.py` | Splits and trims video/audio using ffmpeg |
| `visuals.py` | Generates heatmap images, GIFs, and MP4 segment previews |
| `analysis.py` | Builds the structured JSON summary from all segments |
| `report.py` | Calls Claude via OpenRouter, exports HTML/PDF/ZIP |
| `setup.sh` | One-command setup script for RunPod cloud GPU environments |

---

## Documentation

- [docs/RUNPOD_SETUP.md](docs/RUNPOD_SETUP.md) — How to run this on a cloud GPU (RunPod), including port setup and estimated costs
- [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) — Fixes for common errors (CUDA, PyTorch, ffmpeg, Hugging Face, etc.)
- [docs/PLAN.md](docs/PLAN.md) — Architecture and design notes
- [facebookresearch/tribev2](https://github.com/facebookresearch/tribev2) — The upstream TRIBE v2 model, paper, and Colab demo

---

## License & third-party models

[**TRIBE v2**](https://github.com/facebookresearch/tribev2) is Meta's model, distributed under its own license. You must accept that license on Hugging Face before downloading the weights. This repository does not include or redistribute any model weights.
