# PersonaPlex

> **Originally created: January 14, 2026** | Fork of [NVIDIA/personaplex](https://github.com/NVIDIA/personaplex)

**ARCHIVED** -- This is a personal mirror/fork preserved for reference.

---

## What is PersonaPlex?

PersonaPlex is a real-time, full-duplex speech-to-speech conversational AI model by NVIDIA Research. It enables **persona control** through text-based role prompts and **voice conditioning** through audio embeddings, producing natural low-latency spoken interactions with a consistent character voice.

Built on the [Moshi](https://arxiv.org/abs/2410.00037) architecture and weights, PersonaPlex supports:
- Real-time duplex conversation (talk while the model talks back)
- 18 pre-packaged voice embeddings (natural and varied, male and female)
- Text-based persona prompting (assistant, customer service, casual)
- WebSocket-based server with a React web UI client

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Model** | PersonaPlex-7B (Moshi/Helium backbone), PyTorch, SentencePiece |
| **Server** | Python, aiohttp, WebSocket, Opus codec (sphn) |
| **Client** | React 18, TypeScript, Vite, Tailwind CSS, DaisyUI |
| **Infra** | Docker (NVIDIA CUDA base), HuggingFace Hub for weights |

## Quick Start

```bash
# Install
pip install moshi/.

# Set HuggingFace token (model license must be accepted first)
export HF_TOKEN=<YOUR_TOKEN>

# Launch server
SSL_DIR=$(mktemp -d); python -m moshi.server --ssl "$SSL_DIR"
# Access at https://localhost:8998
```

Or with Docker:
```bash
# Create .env with HF_TOKEN=<your_token>
docker compose up --build
```

See the original [NVIDIA README](https://github.com/NVIDIA/personaplex) for full usage, voice options, and prompting guide.

## License

MIT (code) | NVIDIA Open Model License (weights)

## Citation

```bibtex
@article{roy2026personaplex,
  title={PersonaPlex: Voice and Role Control for Full Duplex Conversational Speech Models},
  author={Roy, Rajarshi and Raiman, Jonathan and Lee, Sang-gil and Ene, Teodor-Dumitru and Kirby, Robert and Kim, Sungwon and Kim, Jaehyeon and Catanzaro, Bryan},
  year={2026}
}
```
