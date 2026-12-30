# Local LLM VRAM Calculator

Estimates the VRAM and RAM a local large language model needs from its parameters, GGUF quantization and context length (weights + KV cache + margin), and tells you whether it fits on your GPU.

**Live tool:** https://proarticleshub.com/local-llm-vram-calculator/

**Guide:** [How to Run an LLM Locally: VRAM, Quantization and Context Explained](https://proarticleshub.com/how-to-run-an-llm-locally/)

## Features

- Presets: Llama 3.1 8B/70B, Qwen2.5 7B, Mistral 7B v0.1, Gemma 2 2B/9B/27B, or a custom model (parameters, layers, KV heads, head size)
- GGUF quantizations Q2_K to F16 using the bits per weight llama.cpp measured on Llama 3.1 8B
- Context length 2K–128K, F16 or Q8_0 KV cache, adjustable safety margin
- Verdict for your GPU + RAM, and a table of every quantization against your card
- Share a setup with a link

## Usage

Open `index.html` in a browser. No build step and no server: everything runs locally in your browser.

## Sources

- The Llama 3 Herd of Models (Table 3)
- Qwen2.5 Technical Report (Table 1)
- Gemma 2 technical report (Tables 1–2)
- Mistral 7B paper (Table 1)
- llama.cpp tools/quantize README

## More free tools

Made by Kamran Liaquat Ali for [Pro Articles Hub](https://proarticleshub.com/).

## License

MIT
