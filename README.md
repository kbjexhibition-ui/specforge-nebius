# SpecForge AI — Multi-Agent Build, Audit & Nebius Cloud Studio

> **Nebius AI Builder Hackathon (Built on NVIDIA Accelerated Computing)**
> - **Live Studio:** https://kbjexhibition-ui.github.io/specforge-nebius/
> - **YouTube Live Demo (1080p):** https://youtu.be/Owd2y7D9Fto
> - **Hosting Provider & Endpoint:** **Nebius Token Factory** (`https://api.tokenfactory.nebius.com/v1/chat/completions`, direct runtime API, zero third-party routers)
> - **Featured NVIDIA Model:** **NVIDIA Nemotron 3.5 Super VL** (`nvidia/nemotron-3.5-super-vl-120b-a12b`) + `nvidia/nemotron-3-super-120b-a12b` + `nvidia/Nemotron-3_5-Lightning`

## What It Does
**SpecForge AI** transforms raw engineering specifications into verified, production-ready deliverables through a deterministic **4-Agent Verify-First DAG** powered directly by **Nebius Token Factory**:

1. **01 · Architect (`nvidia/nemotron-3.5-super-vl-120b-a12b` — NVIDIA Nemotron 3.5 Super VL)**
   - Interprets architectural requirements, locks hard invariants (e.g., double-entry conservation, idempotency, KV-cache hysteresis), and defines API & failure boundaries.
2. **02 · Builder (`moonshotai/Kimi-K2.7-Code` / `Qwen/Qwen3.5-397B-A17B`)**
   - Synthesizes production implementation code strictly satisfying the Architect's invariants.
3. **03 · Security & Invariant Auditor (`nvidia/nemotron-3-super-120b-a12b`)**
   - Runs an independent OWASP, atomicity, and edge-case verification gate with a `0–100` audit score before deployment.
4. **04 · Cloud Ops (`nvidia/Nemotron-3_5-Lightning`)**
   - Emits production **Nebius AI Cloud** Managed Kubernetes / H100 GPU deployment manifests and token-cost Pareto telemetry.

## Why Nemotron 3.5 Super VL on Nebius Token Factory
- **Model Version:** `nvidia/nemotron-3.5-super-vl-120b-a12b` (120B total / 12B active hybrid reasoning model) hosted on **Nebius Token Factory**.
- **Contribution:** Acts as the Lead Systems Architect node in our 4-agent pipeline, converting ambiguous specifications into formal hard-constraint contracts that prevent downstream code-generation hallucinations.
- **BYOK + Zero-Friction Replay:** Paste any Nebius Token Factory API key in the top bar for live direct inference, or run immediately in Interactive Replay Mode.

## Run Locally
```bash
python -m http.server 8080
```
Open `http://127.0.0.1:8080`.

## License
MIT
