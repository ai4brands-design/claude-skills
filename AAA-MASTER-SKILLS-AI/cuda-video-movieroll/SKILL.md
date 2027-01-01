---
name: cuda-video-movieroll
description: "Use for local AI video on an NVIDIA GPU: CUDA setup, VRAM choice, and how Tencent MovieRoll works, including its EU licence ban. Triggers: cuda, movieroll, lokální video model, 8 GB GPU, hunyuan."
---

# CUDA and local video models (MovieRoll)

Own summary of github.com/Tencent-Hunyuan/MovieRoll (993e5d3), its LICENSE, and NVIDIA's CUDA on WSL guide. Read 2027-01-01. Nothing here was test-run.

## 0. Licence gate (check before any download or run)
The Tencent Hunyuan Community License does not apply in the EU, United Kingdom or South Korea. Section 5(c) also forbids using, distributing or displaying the OUTPUT there.
- Rosta's company is Czech. Do not download weights, run MovieRoll, or deliver its videos for EU work. Generating elsewhere and showing the result in the EU is still banned.
- Only go on if the use and the audience are both fully outside those territories, or Tencent has given a written licence. State which one applies.
- Output may not be used to improve other AI models.
- Other Hunyuan models: read the LICENSE first, expect similar terms.
- Same check for every model: territory, commercial use, rights to output. Prefer Apache-2.0 or MIT.

## 1. Can this machine run CUDA?

```bash
uname -sm; nvidia-smi
```

| Machine | Result |
| --- | --- |
| Mac, any model | No. CUDA ended on macOS with toolkit 10.2. Use a remote GPU, or a model with an MPS/MLX version |
| Windows + NVIDIA | Yes, through WSL 2 |
| Linux + NVIDIA | Yes |
| Rented cloud GPU | Yes, the image usually has the driver. State the hourly price and get a yes before starting, shut it down after |

## 2. CUDA setup
Windows:
1. Install the current NVIDIA driver in Windows. It is the only driver needed.
2. `wsl --install`, then open Ubuntu. Never install a Linux display driver inside WSL.
3. Only to compile extensions: install the toolkit from NVIDIA's WSL-Ubuntu package, not the `cuda` or `cuda-drivers` packages, which pull in a Linux driver.

Linux: install the distribution's NVIDIA driver, reboot, run `nvidia-smi`.

Then PyTorch. Its wheels bring their own CUDA runtime, so a full toolkit is not needed just to run models:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128   # confirm the tag at pytorch.org/get-started
python -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

`False` means: CPU-only wheel, old driver, or no NVIDIA card. Check in that order.
Compiling needs CUDA toolkit at least 12.0 (RTX 30), 12.4 (RTX 40), 12.8 (RTX 50).

## 3. What MovieRoll is
Text-to-video and image-to-video, up to 1 minute, 864x480 at 24 fps, one prompt or a sequence of events. The distilled model takes 5 steps.

| VRAM | Mode | Peak for 1 minute |
| --- | --- | --- |
| 8 GB | `8gb`, INT8 weights | 7.13 GiB |
| 12-16 GB | `12gb` / `16gb` | about 10-15 GiB |
| 24 GB | `24gb` | about 18-22 GiB |
| 32 GB | `32gb` | about 18-25 GiB |

Also 32 GB of system RAM. The advertised 217 s per minute in `8gb` mode was measured on an RTX 5090 capped to 8 GB; a real 8 GB card will be slower.

## 4. Running it (only after gate 0 passes)
Needs Python 3.12 and PyTorch 2.10 or newer.

```bash
git clone --single-branch https://github.com/Tencent-Hunyuan/MovieRoll.git && cd MovieRoll
pip install -e .
python generate_movieroll.py \
  --model ckpts/movieroll/distilled/t2v-int8 --sp-size 1 \
  --prompt "..." --video-length 1441 --vram-mode auto \
  --attention-backend sparge --sparge-mode stable --vae-conv-mode auto \
  --output-dir ./outputs
```

- Weights are gated: the user accepts the terms personally. An agent never accepts them for him.
- `sparge` needs SageAttention and SpargeAttn compiled first; without them leave the backend on `auto`.
- Frame count must be 16n+1: 241 = 10 s, 721 = 30 s, 1441 = 60 s. Width and height are multiples of 16.
- Image-to-video: model `distilled/i2v-int8` plus `--input-image first.jpg`.
- Several events: `--prompt-list "..." "..."`.
- On 8 GB keep `--stream-playback` off.

## 5. Prompt rules for long generated video (useful with other models too)
1. One camera behaviour: static, or tracking the subject. No zooms or orbits.
2. Keep the subject centred.
3. Motion that can continue. Avoid "finally", "in the end", "comes to a stop".
4. Natural pace; do not stack speed words.
5. Keep place, clothing and light identical across events.

## 6. Instead, for EU client work
- Motion graphics, ads, captions: skill `video-agent-stack` (HyperFrames, ffmpeg-skill).
- Generated shots: a paid service whose terms allow commercial use in the EU. Check the current terms first.
- Own model: one with an Apache-2.0 or MIT licence on the WEIGHTS, not just the code.

## Output
Say: licence verdict, machine verdict, what was run or not, one next step.
