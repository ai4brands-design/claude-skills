---
name: personaplex
description: Use when setting up, running or evaluating NVIDIA PersonaPlex, a real-time full-duplex speech-to-speech model with text role prompts and voice conditioning. Triggers on "personaplex", "full duplex voice agent", "hlasovy agent na vlastnim GPU", "Moshi".
---

# PersonaPlex (NVIDIA)

A model plus inference server, not an agent skill. Source read: github.com/NVIDIA/personaplex at commit 5eaf657 (2026-11-29), and the Hugging Face model card (stored copy, 2026-12-21).

## Check first
- **English only** (speech in and out). Not usable for Czech or Slovak callers.
- Needs Linux and an NVIDIA GPU. The card lists A100 and H100, tested on A100 80 GB. No minimum VRAM is published.
- Code is MIT. Weights are under the NVIDIA Open Model License (card says ready for commercial use, and also cites CC-BY-4.0 for the Moshi base). Read both before selling a product.
- Conversation memory is a sliding window of about 2.5 minutes. The system prompt stays pinned.
- No tool calling or external data lookup is documented. Facts go into the text prompt.

## Setup
1. `sudo apt install libopus-dev` (Fedora: `opus-devel`)
2. In a venv, from the repo root: `pip install moshi/.` (Python >= 3.10, torch >= 2.2, < 2.5)
3. Blackwell GPUs: `pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu130`
4. Accept the license at huggingface.co/nvidia/personaplex-7b-v1
5. `export HF_TOKEN=...` (environment only, never commit it)

Docker alternative: `docker compose up --build` with `.env` holding `HF_TOKEN` and the NVIDIA Container Toolkit installed.

## Run
Live server, web UI on port 8998:
```bash
SSL_DIR=$(mktemp -d); python -m moshi.server --ssl "$SSL_DIR"
```
Low GPU memory: `pip install accelerate`, then add `--cpu-offload`.

Offline test (output has the same length as the input):
```bash
python -m moshi.offline --voice-prompt NATF2.pt \
  --input-wav assets/test/input_assistant.wav \
  --output-wav output.wav --output-text output.json --seed 42424242
```

Useful flags: `--text-prompt`, `--voice-prompt-dir`, `--temp-audio` (0.8), `--temp-text` (0.7), `--max-pinned-frames` (512; 12.5 frames per second of voice prompt, plus one per text token, plus 11).

Voices: NATF0-3, NATM0-3, VARF0-4, VARM0-4.

## Prompts
- Assistant: `You are a wise and friendly teacher. Answer questions or provide advice in a clear and engaging way.`
- Service: `You work for <company> which is a <business> and your name is <name>. Information: <facts, prices, hours>.`
- Casual: `You enjoy having a good conversation.`

## Pitfalls
- The server code has no authentication and handles one conversation at a time (global lock). Keep it on localhost or behind an authenticating proxy. `--gradio-tunnel` makes it reachable from the internet.
- `.pt` voice files are loaded with `torch.load`, which can execute code on the pinned torch versions. Use only the official pack or files you made.
- Voice conditioning can imitate a person. Use a real person's voice only with their written consent, and tell callers they are talking to AI.
- For high concurrency see `examples/vllm-omni_high-concurrency`: its profile targets 96 sessions on RTX Pro 6000 and reserves 71 GiB for KV cache.

## Not verified
Nothing was installed or run. Not read: the paper (arXiv 2602.06053), most of the model code, the web client, the license texts.

## Output format
Answer in Czech: fit (yes/no and why), required hardware, exact commands, open risks.
