# NeuroPulse.jl

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/NeuroPulse.jl?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Spike-driven relevance routing for modular neural systems.**

**Julia package:** `TemporalFocus` 0.1.0 | **Julia:** 1.9+ (CI: 1.12) | **License:** MIT OR Apache-2.0

The **public identity is NeuroPulse.jl** (repo: [rmems/NeuroPulse.jl](https://github.com/rmems/NeuroPulse.jl), restored in #42). The **loadable Julia module** in `Project.toml` is still **`TemporalFocus`** — a package-metadata lag, not the public name. Use `using TemporalFocus` in code until a follow-up rename.

TemporalFocus computes per-tick routing weights from:

- spike density (α = 0.50)
- manifold surprise via EMA readout deviation (β = 0.35)
- routing momentum (γ = 0.15)

It is intentionally narrow: relevance routing only — not an SNN runtime, trainer, or hardware supervisor.

## Public API (preferred)

| Symbol | Role |
|--------|------|
| `ActivityRegion` | Per-region summary: rate ∈ [0,1] + readout `Vector{Float32}` |
| `RegionRouter` | Pre-allocated mutable routing state (+ per-router `RoutingConfig`) |
| `RoutingConfig` | Per-router scoring knobs (α/β/γ, EMA decay, floors); validated on build |
| `update_routing!` | In-place per-tick weight update |
| `routing_diagnostics` | One-line log string |
| `adapt_leak!` | Optional stress → leak helper |
| `save_state` / `load_state!` | Checkpoint / restore router buffers |

Legacy aliases (`LobeState`, `NeroOrchestrator`, `update_relevance!`, `nero_diagnostics`) still resolve to the generic API.

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Mental model and package boundary |
| [Getting Started](Getting-Started) | Install, quick start, examples |
| [Project Structure](Project-Structure) | Layout and deps |
| [Architecture](Architecture) | Owns vs does not own |
| [API Reference](API-Reference) | Types and functions |
| [Interop Contract](Interop-Contract) | Frozen Float32 shapes (LIM-228) |
| [Routing Algorithm](Routing-Algorithm) | α/β/γ, EMA, inhibition, softmax |
| [Checkpointing](Checkpointing) | `save_state` / `load_state!` |
| [Legacy API](Legacy-API) | NERO aliases |
| [Testing](Testing) | Test suite |
| [CI and Quality](CI-and-Quality) | GHA, format, Documenter |
| [Ecosystem](Ecosystem) | Sibling packages |
| [Roadmap](Roadmap) | Status and cleanup targets |
| [Glossary](Glossary) | Terms |

## Quick Start

```julia
using TemporalFocus

router = RegionRouter(
    n_regions = 4,
    n_out = 8,
    region_names = ["sensor", "reservoir", "memory", "decoder"],
)

regions = [
    ActivityRegion(0.82f0, Float32[0.9, 0.7, 0.2, 0.1, 0.0, 0.1, 0.3, 0.5]),
    ActivityRegion(0.28f0, Float32[0.3, 0.2, 0.1, 0.0, 0.0, 0.0, 0.2, 0.2]),
    ActivityRegion(0.41f0, Float32[0.4, 0.6, 0.5, 0.2, 0.1, 0.1, 0.0, 0.1]),
    ActivityRegion(0.12f0, Float32[0.1, 0.1, 0.0, 0.0, 0.4, 0.6, 0.8, 0.9]),
]

update_routing!(router, regions)
println(router.routing_weights)
println(routing_diagnostics(router))
```

## Docs

- [Dev docs (Documenter)](https://rmems.github.io/NeuroPulse.jl/dev)
- Devin org wiki outline: [NeuroPulse.jl](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/NeuroPulse.jl?branch=main)

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `ac4aa2c` (main, through PR #42)*
