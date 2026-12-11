# Edge LLM Quantization & Pruning (`Gemma 4 E2B` & Mobile Models)

Tools, experiments, and reproducible pipelines for shrinking multimodal/edge models into lightweight, **text-only** variants that run smoothly on **low tier mobile devices**.

## Goals
- **Multimodal pruning:** Strip unused vision/audio encoder weights and projection layers from models like Gemma 4 E2B to significantly reduce memory footprint and startup latency.
- **Quantization:** Evaluate 4-bit / sub-4-bit quantization schemes (GGUF / LiteRT / ONNX / ExecuTorch) to balance perplexity and on-device RAM usage.
- **Mobile-first benchmarks:** Measure peak RAM, tokens/sec, and thermal/battery impact on constrained 3 GB RAM phones.
- **Open distribution:** Publish reproducible scripts here on GitHub and release quantized model variants on Hugging Face (in compliance with each base model's license).

## Planned Structure
- `scripts/` – Multimodal layer pruning and quantization pipelines
- `benchmarks/` – On-device memory & latency evaluation scripts
- `docs/` – Notes on model architecture, memory budgets, and deployment

## Status
🚧 **Work in progress** — setting up initial pruning and quantization pipelines.

## License
Code in this repository is licensed under the MIT License (see `LICENSE`). Any released model weights remain subject to their respective upstream model licenses.
