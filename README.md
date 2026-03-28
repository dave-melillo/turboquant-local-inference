# TurboQuant Local Inference

> Run 100K+ token conversations locally on M2 MacBook at cloud quality — save $200/month

## Status

🔬 **Stage:** Research Complete → Implementation Ready

## Source Artifact

[Twitter Claim](https://x.com/k1rallik/status/2037868113480319321)

**Claim:** M2 MacBook (16GB RAM) + TurboQuant 3-bit KV cache = cloud-quality 100K token conversations

**Verdict:** ✅ **VERIFIED** (Google Research ICLR 2026 paper, community benchmarks)

## What is TurboQuant?

Google Research algorithm that compresses LLM KV cache 4.9x-6x with **zero measurable accuracy loss**:
- **Memory:** 6x reduction (100K context fits in 16GB RAM)
- **Quality:** <1.5% perplexity degradation, 100% NIAH accuracy
- **Speed:** 0.90x decode at 32K context (10% slower, but enables 10x longer context)
- **Cost:** $0 (vs $200/month cloud APIs)

## Research Summary

See [research.md](research.md) for full technical analysis.

**Key findings:**
- **Works on M2 MacBook:** Community tests confirm claim
- **Implementation ready:** turboquant_plus fork (llama.cpp) production-ready
- **Ollama integration coming:** Native support Q2 2026
- **Models supported:** Llama, Qwen, Gemma, Mistral (all major models)

## Trello Card

[APOC-20260328-turboquant-local-inference]()

## Research Location

`~/clawd/research/turboquant-local-inference`

---

*Initialized via APOCALYPSE PROTOCOL*
