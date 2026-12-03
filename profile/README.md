# CloudGPU

On-demand GPU rentals (per-minute billing, stops when destroyed) and an OpenAI-compatible model API (`https://cloudgpu.app/v1`) on one prepaid balance — built for developers, ML engineers, and AI agents.

- **Rent a GPU**: [cloudgpu.app/rent-gpu](https://cloudgpu.app/rent-gpu?utm_source=github&utm_medium=github&utm_campaign=v4) · Live inventory on [/deploy](https://cloudgpu.app/deploy?utm_source=github&utm_medium=github&utm_campaign=v4) · Current rates on [/pricing](https://cloudgpu.app/pricing?utm_source=github&utm_medium=github&utm_campaign=v4)
- **OpenAI-Compatible Model API**: [cloudgpu.app/api](https://cloudgpu.app/api?utm_source=github&utm_medium=github&utm_campaign=v4)
- **MCP Server Docs**: [cloudgpu.app/docs/mcp](https://cloudgpu.app/docs/mcp?utm_source=github&utm_medium=github&utm_campaign=v4)
- **GPU VRAM Calculator (100 models, no signup)**: [cloudgpu.app/gpu-vram-calculator](https://cloudgpu.app/gpu-vram-calculator?utm_source=github&utm_medium=github&utm_campaign=v4) · [中文版显存计算器](https://cloudgpu.app/zh/gpu-vram-calculator?utm_source=github&utm_medium=github&utm_campaign=v4) (per-model pages e.g. [DeepSeek R1](https://cloudgpu.app/vram/deepseek-r1?utm_source=github&utm_medium=github&utm_campaign=v4), [Llama 3.3 70B](https://cloudgpu.app/vram/llama-3-3-70b?utm_source=github&utm_medium=github&utm_campaign=v4), [Qwen3 32B](https://cloudgpu.app/vram/qwen3-32b?utm_source=github&utm_medium=github&utm_campaign=v4))

## Starter Repositories & Templates

| Repository | Workload | Landing Page & Template |
|---|---|---|
| [`comfyui-flux-on-rented-gpu`](https://github.com/cloudgpu-app/comfyui-flux-on-rented-gpu) | ComfyUI + FLUX.1 image generation with VRAM preflight & API client | [ComfyUI GPUs](https://cloudgpu.app/rent-gpu-for-comfyui?utm_source=github&utm_medium=github&utm_campaign=v4) · [ComfyUI Template](https://cloudgpu.app/templates/comfyui?utm_source=github&utm_medium=github&utm_campaign=v4) |
| [`vllm-openai-server-on-rented-gpu`](https://github.com/cloudgpu-app/vllm-openai-server-on-rented-gpu) | Serve LLMs with vLLM (KV-cache estimator, streaming client, benchmark) | [vLLM GPUs](https://cloudgpu.app/rent-gpu-for-vllm?utm_source=github&utm_medium=github&utm_campaign=v4) · [vLLM Template](https://cloudgpu.app/templates/vllm?utm_source=github&utm_medium=github&utm_campaign=v4) |
| [`sglang-deepseek-qwen-on-rented-gpu`](https://github.com/cloudgpu-app/sglang-deepseek-qwen-on-rented-gpu) | Serve DeepSeek & Qwen with SGLang (VRAM preflight CLI, launcher, streaming client & benchmark) | [LLM Inference GPUs](https://cloudgpu.app/rent-gpu-for-llm-inference?utm_source=github&utm_medium=github&utm_campaign=v4) · [VRAM Calculator](https://cloudgpu.app/gpu-vram-calculator?utm_source=github&utm_medium=github&utm_campaign=v4) |
| [`lora-finetune-flux-sdxl-on-rented-gpu`](https://github.com/cloudgpu-app/lora-finetune-flux-sdxl-on-rented-gpu) | FLUX.1 & SDXL LoRA VRAM preflight CLI, dataset validator & 24/48 GB configs | [LoRA Fine-Tuning GPUs](https://cloudgpu.app/rent-gpu-for-lora-fine-tuning?utm_source=github&utm_medium=github&utm_campaign=v4) · [RTX 4090 48GB](https://cloudgpu.app/rent-rtx-4090-48gb?utm_source=github&utm_medium=github&utm_campaign=v4) |
| [`comfyui-wan2-video-api-on-rented-gpu`](https://github.com/cloudgpu-app/comfyui-wan2-video-api-on-rented-gpu) | Wan 2.1 / Wan 2.2 headless ComfyUI API client, 3D VAE Tiling VRAM preflight CLI & Linux CUDA setup | [ComfyUI GPUs](https://cloudgpu.app/rent-gpu-for-comfyui?utm_source=github&utm_medium=github&utm_campaign=v4) · [RTX 4090 48GB](https://cloudgpu.app/rent-rtx-4090-48gb?utm_source=github&utm_medium=github&utm_campaign=v4) · [L40S](https://cloudgpu.app/rent-l40s?utm_source=github&utm_medium=github&utm_campaign=v4) |
| [`whisper-diarization-batch-on-rented-gpu`](https://github.com/cloudgpu-app/whisper-diarization-batch-on-rented-gpu) | Batch `faster-whisper` + `pyannote` speaker diarization pipeline with VRAM preflight CLI & SRT/VTT/JSON export | [RTX 4090](https://cloudgpu.app/rent-rtx-4090?utm_source=github&utm_medium=github&utm_campaign=v4) · [L40S](https://cloudgpu.app/rent-l40s?utm_source=github&utm_medium=github&utm_campaign=v4) |
| [`ollama-openwebui-docker-on-rented-gpu`](https://github.com/cloudgpu-app/ollama-openwebui-docker-on-rented-gpu) | Docker Compose stack for Ollama + Open WebUI with GGUF/KV-cache VRAM preflight CLI & CPU-offload health check | [Ollama Template](https://cloudgpu.app/templates/ollama?utm_source=github&utm_medium=github&utm_campaign=v4) · [RTX 5090](https://cloudgpu.app/rent-rtx-5090?utm_source=github&utm_medium=github&utm_campaign=v4) · [VRAM Calculator](https://cloudgpu.app/gpu-vram-calculator?utm_source=github&utm_medium=github&utm_campaign=v4) |
| [`cloudgpu-notebooks`](https://github.com/cloudgpu-app/cloudgpu-notebooks) | Runnable Colab & Jupyter notebooks: Ollama + Open WebUI, Wan 2.1/2.2 Video, QLoRA, Whisper, LangChain | [LoRA Fine-Tuning GPUs](https://cloudgpu.app/rent-gpu-for-lora-fine-tuning?utm_source=github&utm_medium=github&utm_campaign=v4) · [LLM Inference GPUs](https://cloudgpu.app/rent-gpu-for-llm-inference?utm_source=github&utm_medium=github&utm_campaign=v4) |
| [`cloudgpu-mcp`](https://github.com/cloudgpu-app/cloudgpu-mcp) | Official MCP server (stdio & remote Streamable HTTP) with quote-first spending caps | [MCP Setup Docs](https://cloudgpu.app/docs/mcp?utm_source=github&utm_medium=github&utm_campaign=v4) |
| [`cloudgpu-examples`](https://github.com/cloudgpu-app/cloudgpu-examples) | Agent compute discovery, Ollama/vLLM tunnel examples, and SDK starters | [Ollama Template](https://cloudgpu.app/templates/ollama?utm_source=github&utm_medium=github&utm_campaign=v4) · [Model API](https://cloudgpu.app/api?utm_source=github&utm_medium=github&utm_campaign=v4) |
| [`cloudgpu-agent-skills`](https://github.com/cloudgpu-app/cloudgpu-agent-skills) | Reusable agent skills for GPU compute planning and model API usage | [MCP Setup Docs](https://cloudgpu.app/docs/mcp?utm_source=github&utm_medium=github&utm_campaign=v4) |

## Quick Launch in Google Colab

- **中文大模型显存选卡与 vLLM / Ollama 部署预检（DeepSeek-R1 / Qwen3-32B / Llama 3.3 70B）**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/zh-gpu-vram-selection-and-vllm-ollama-deploy.ipynb)
- **vLLM Speculative Decoding (Draft / EAGLE / N-gram) VRAM Pre-flight & A/B Harness**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/vllm-speculative-decoding-vram-preflight.ipynb)
- **FLUX.1 & SDXL LoRA OOM, `bitsandbytes`, `meta` Tensor & `bf16` Troubleshooting**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/flux-sdxl-lora-oom-and-cuda-troubleshooting.ipynb)
- **H100 / H200 / B200 × Llama 3.3 70B vLLM Serving VRAM Preflight (BF16/FP8/AWQ)**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/h200-b200-llama-3-3-70b-vllm-serving-preflight.ipynb)
- **Qwen3-32B: Ollama vs. vLLM Concurrency VRAM Preflight & Benchmark**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/qwen3-32b-ollama-vs-vllm-benchmark-preflight.ipynb)
- **H100 / H200 / B200 Full Fine-Tuning (FSDP / ZeRO-3) VRAM Preflight**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/b200-h200-fsdp-full-finetune-preflight.ipynb)
- **DeepSeek-R1 (671B MoE & Distill) VRAM Sizing & vLLM/SGLang Serving**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/deepseek-r1-vram-sizing-and-serving-on-rented-gpu.ipynb)
- **Multi-GPU PyTorch DDP / FSDP (`torchrun`) & NCCL Preflight**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/jupyter-pytorch-ddp-multi-gpu-on-rented-gpu.ipynb)
- **vLLM FP8 KV-Cache & CUDA Graph Tuning (RTX 5090 / 48GB / 80GB)**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/vllm-fp8-kv-cache-tuning-on-rented-gpu.ipynb)
- **ComfyUI SDXL + ControlNet Batch Rendering**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/comfyui-sdxl-controlnet-batch-on-rented-gpu.ipynb)
- **Ollama + Open WebUI VRAM & KV-Cache Preflight**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/ollama-openwebui-on-rented-gpu.ipynb)
- **Wan 2.1 / 2.2 Video in ComfyUI (VRAM & `VAEDecodeTiled`)**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/wan2-video-comfyui-on-rented-gpu.ipynb)
- **QLoRA Fine-Tuning (Qwen2.5 + PEFT/TRL)**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/lora-finetune-qwen-on-rented-gpu.ipynb)
- **Batch Audio Transcription (`faster-whisper`)**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/whisper-batch-transcribe-on-rented-gpu.ipynb)
- **Model API + LangChain (`https://cloudgpu.app/v1`)**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloudgpu-app/cloudgpu-notebooks/blob/main/cloudgpu-openai-api-langchain.ipynb)

## Connect via MCP

```bash
npx -y cloudgpu-mcp
```

Or connect any Streamable HTTP MCP client to `https://cloudgpu.app/mcp`. Full client instructions are at [cloudgpu.app/docs/mcp](https://cloudgpu.app/docs/mcp?utm_source=github&utm_medium=github&utm_campaign=v4).

---

Maintained by the CloudGPU team. Current GPU availability is shown on [/deploy](https://cloudgpu.app/deploy?utm_source=github&utm_medium=github&utm_campaign=v4) and current billing rates are published on [/pricing](https://cloudgpu.app/pricing?utm_source=github&utm_medium=github&utm_campaign=v4).
