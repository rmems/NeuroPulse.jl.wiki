# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Installation

Registry (when published):

```julia
using Pkg
Pkg.add("TemporalFocus")
```

From the GitHub repo (current practice for unreleased work):

```julia
using Pkg
Pkg.add(url="https://github.com/rmems/NeuroPulse.jl")
```

Then `using TemporalFocus` — the public identity is **NeuroPulse.jl**, but the loadable module is still `TemporalFocus` until a follow-up rename (see the [Historical note](#historical-note) below).

From a local clone:

```bash
cd NeuroPulse.jl
julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. -e 'using Pkg; Pkg.test()'
```

> **Do not** `Pkg.add("NeuroPulse")` or `using NeuroPulse` for new code. The package name is **TemporalFocus**.

## Minimal four-region example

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
@show router.routing_weights
@show routing_diagnostics(router)
```

`ActivityRegion` is an immutable struct — construct each tick with concrete rates and readouts (or replace vector entries wholesale). Field mutation after construction is not supported.

## Worked examples (repo)

| File | Focus |
|------|--------|
| `examples/three_region.jl` | Minimal 3-region layout |
| `examples/six_region.jl` | Larger layout + custom names |
| `examples/reservoir_integration.jl` | Feeding compact reservoir readouts |

```bash
julia --project=. examples/three_region.jl
julia --project=. examples/six_region.jl
julia --project=. examples/reservoir_integration.jl
```

## Optional helpers

```julia
# Stress-aware leak (not required for routing)
leak = Ref(0.05f0)
adapt_leak!(leak, 40.0)                    # default: percent-scale [0, 100]
adapt_leak!(leak, 0.4; stress_adapter = x -> Float32(x))  # unit adapter

# Checkpoint
snap = save_state(router)
load_state!(router, snap)
```

## Per-router scoring tuning

Each `RegionRouter` carries its own `RoutingConfig` (LIM-230 / GH#24); the module constants (`ALPHA`, …) are just the defaults:

```julia
cfg = RoutingConfig(0.6f0, 0.3f0, 0.1f0, 0.05f0, 0.01f0, 1.0f-6)  # α, β, γ, ema_decay, min_score, epsilon
router = RegionRouter(n_regions = 4, n_out = 8, config = cfg)

router.config = RoutingConfig()  # validated on assignment (min_score must fit 1/n_regions)
```

All six fields must be finite; α/β/γ/`min_score` ≥ 0, `ema_decay ∈ [0, 1]`, `epsilon > 0`. See [API Reference](API-Reference) and [Routing Algorithm](Routing-Algorithm).

## Documenter (local)

```bash
julia --project=docs -e 'using Pkg; Pkg.develop(path="."); Pkg.instantiate()'
julia --project=docs docs/make.jl
```

Published: [rmems.github.io/NeuroPulse.jl/dev](https://rmems.github.io/NeuroPulse.jl/dev)

## Historical note

The public identity is **NeuroPulse.jl** (repo `rmems/NeuroPulse.jl`, restored in #42). The Julia module in `Project.toml` still says `TemporalFocus` temporarily — a package-metadata lag, not the public name. A sibling `TemporalFocus` line is consolidating **into** NeuroPulse; do not treat TemporalFocus as this repository's public name. Earlier names (`SpikenautAttention` / `SpikenautNero`) are historical only.

## Next

- [API Reference](API-Reference)
- [Interop Contract](Interop-Contract)
- [Routing Algorithm](Routing-Algorithm)
- [Architecture](Architecture)

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `ac4aa2c` (main, through PR #42)*
