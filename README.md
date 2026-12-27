# SpecForge AI — Multi-Agent Build, Audit & Nebius Cloud Studio

> **Nebius AI Builder Hackathon (Powered by NVIDIA Accelerated Computing)**
> Direct **Nebius Token Factory** multi-model orchestration featuring **NVIDIA Nemotron Ultra 253B** & **NVIDIA Nemotron Super 49B**.

## What It Does
**SpecForge AI** turns raw engineering specifications into verified, production-ready deliverables through a deterministic **4-Agent Verify-First DAG**:
1. **Architect (`nvidia/Llama-3_1-Nemotron-Ultra-253B-v1`)** — Locks hard system invariants, failure boundaries, and API contracts.
2. **Builder (`Qwen/Qwen2.5-Coder-32B-Instruct`)** — Synthesizes production code satisfying every invariant.
3. **Security & Invariant Auditor (`nvidia/Llama-3.3-Nemotron-Super-49B-v1`)** — Performs an independent OWASP, atomicity, and edge-case audit with a 0–100 verification gate.
4. **Cloud Ops (`meta-llama/Llama-3.3-70B-Instruct`)** — Generates Nebius AI Cloud Kubernetes/GPU deployment manifests and token-cost Pareto telemetry.

## Direct Nebius Token Factory Integration
- Calls `https://api.studio.nebius.com/v1/chat/completions` directly (zero third-party routers).
- Supports **BYOK (Bring Your Own Nebius API Key)** right in the browser, plus an **Interactive Replay Mode** for instant zero-setup evaluation.
- 100% static deployment compatible (GitHub Pages / Nebius Object Storage / any static host) with a 16:9 full-bleed Lull Liquid Neumorphism UI (Dark Obsidian & Soft Ceramic Light).

## Run Locally
```bash
python -m http.server 8080
```
Open `http://127.0.0.1:8080` in your browser.

## License
MIT
