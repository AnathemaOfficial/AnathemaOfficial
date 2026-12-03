# Technologies CoreXalt Inc. (`AnathemaOfficial`)

Deterministic infrastructure for AI agents: **cryptographic memory** and
**actuation-point boundary enforcement**, decoupled from LLM providers.

- **Live cryptographic verification demo**: [corexalt.com/wmw](https://www.corexalt.com/wmw)

---

## Core Architecture

Probabilistic models should reason; **deterministic software should govern
memory provenance and action boundaries.**

- **WMW / WAX (Deterministic Memory)** — Append-only Ed25519-signed, SHA-256-chained memory engine with deterministic lexical resonance (zero GPU, zero embeddings, bounded `O(1)` context frames, MCP multi-agent support).
- **SLIME (Actuation-Point Membrane)** — Deterministic execution boundary that renders out-of-policy actions structurally `IMPOSSIBLE` with verifiable cryptographic receipts.

---

## Public Engine Lineage

```text
SYF-Core -> SYF-Gate -> SYF-Shield -> Anathema-Breaker -> SLIME-Core
```

- [SYF-Core](https://github.com/AnathemaOfficial/SYF-Core) — Foundational design invariants and continuity specification (thermodynamics-inspired)
- [SYF-Gate](https://github.com/AnathemaOfficial/SYF-Gate) — Deterministic authorization-boundary primitive (`Identity != Capacity`, fail-closed)
- [SYF-Shield](https://github.com/AnathemaOfficial/SYF-Shield) — Deterministic capacity and irreversibility accounting primitive (Rust `no_std`)
- [Anathema-Breaker](https://github.com/AnathemaOfficial/Anathema-Breaker) — Deterministic Rust `no_std` typestate core combining Gate + Shield
- [SLIME-Core](https://github.com/AnathemaOfficial/SLIME-Core) — Actuation-point membrane specification and reference runner
- [SAFA](https://github.com/AnathemaOfficial/SAFA) — Standalone policy evaluation adapter for autonomous agents

---

## Design Principles

- **Fail-Closed** — Ambiguity or missing proof resolves to denial.
- **Deterministic & Verifiable** — Bit-exact replay, frozen test vectors, reproducible benchmarks.
- **Model-Agnostic** — Works across LLM providers and coding agents without provider lock-in.
