# NeuroPulse.jl

![A branching reservoir network passing distinct soft pulses through layered regions and a small attention field](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/NeuroPulse.jl?branch=main)

**Spike-driven relevance routing and coincidence attention for modular neural systems.**

NeuroPulse computes per-component relevance scores from spike activity and readout change, then emits normalized routing weights. It also ships an in-tree attention surface (`NeuroPulse.Attention`) imported from TemporalFocus.jl (ADR 0002). It is intentionally narrow — not a full SNN runtime, LLM integration layer, or hardware supervisor.

| | |
|--|--|
| **Package / module** | **`NeuroPulse`** `0.1.0` (UUID `b7e4c3f2-1d2e-4a5b-8c9d-0e1f2a3b4c5e`) |
| **Original overview revision** | [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) |
| **Julia** | ≥ 1.13 (CI tests latest stable) |
| **Deps** | `LinearAlgebra`, `Printf` only (attention is in-tree; no TemporalFocus package dep) |
| **License** | MIT OR Apache-2.0 |
| **Docs** | https://rmems.github.io/NeuroPulse.jl/dev |
| **Repo** | https://github.com/rmems/NeuroPulse.jl |

> [!IMPORTANT]
> **Wiki refreshed to main @ `2c5c913`.** The previous wiki still claimed the loadable module was `TemporalFocus`, that `RoutingConfig` was “not on main,” and pointed at tip `ac4aa2c` (not in this clone). **Code wins:** `Project.toml` / `using NeuroPulse`; `RoutingConfig` lives in `src/region_router.jl`; attention is under `src/attention/`.

## Pages

| Page | Purpose |
|------|---------|
| [Overview](Overview) | Mental model and page map |
| [Getting-Started](Getting-Started) | Install, examples, RoutingConfig |
| [Architecture](Architecture) | Ownership boundary + data flow |
| [Project-Structure](Project-Structure) | Tree |
| [API-Reference](API-Reference) | Public symbols |
| [Routing-Algorithm](Routing-Algorithm) | Scoring pipeline |
| [Interop-Contract](Interop-Contract) | Frozen shapes |
| [Checkpointing](Checkpointing) | `save_state` / `load_state!` |
| [Legacy-API](Legacy-API) | NERO aliases |
| [Testing](Testing) | Test suites |
| [CI-and-Quality](CI-and-Quality) | Workflows |
| [Ecosystem](Ecosystem) | Sibling repos |
| [Roadmap](Roadmap) | Status |
| [Glossary](Glossary) | Terms |

## Public API at a glance

```julia
using NeuroPulse

# Routing (preferred)
ActivityRegion, RegionRouter, RoutingConfig
update_routing!, routing_diagnostics, adapt_leak!
save_state, load_state!, load_state

# Attention (NeuroPulse.Attention, re-exported)
SpikeEvent, SpikeTrain, TemporalBuffer
spike_attention_discrete, spike_attention_temporal, spike_attention_continuous
prune!, temporal_weight, normalize_l1!, normalize_max!

# Legacy aliases
LobeState, NeroOrchestrator, update_relevance!, nero_diagnostics
```

## Scoring rule

```
score_i = α · density_i + β · surprise_i + γ · momentum_i
```

Defaults: α=0.50, β=0.35, γ=0.15 (overridable per router via `RoutingConfig`). Then lateral inhibition, floor, softmax-like normalize → weights sum ~1.

---

## Refresh references

- Wiki updates by Codex (OpenAI).
- [Source revision checked](https://github.com/rmems/NeuroPulse.jl/tree/9d0ac35d24808ced3fa755538e8c8a9d0d8d0df3).
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/NeuroPulse.jl?branch=main).
