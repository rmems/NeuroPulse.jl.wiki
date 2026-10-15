# Getting Started

## Installation

From GitHub (current practice; not yet a tagged General registry release):

```julia
using Pkg
Pkg.add(url="https://github.com/rmems/NeuroPulse.jl")
```

```julia
using NeuroPulse   # package and module name are both NeuroPulse
```

Local clone:

```bash
cd NeuroPulse.jl
julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. -e 'using Pkg; Pkg.test()'
```

> Do **not** `using TemporalFocus` for this package. That name does not resolve from this checkout (`test/package_identity.jl`). Migrate consumers to `using NeuroPulse` while keeping UUID `b7e4c3f2-…`.

## Minimal four-region example

```julia
using NeuroPulse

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

## Worked examples

| File | Focus |
|------|--------|
| `examples/three_region.jl` | Minimal 3-region layout |
| `examples/six_region.jl` | Larger layout + custom names |
| `examples/reservoir_integration.jl` | Feeding compact reservoir readouts |

```bash
julia --project=. examples/three_region.jl
```

## RoutingConfig

```julia
cfg = RoutingConfig(0.6f0, 0.3f0, 0.1f0, 0.05f0, 0.01f0, 1.0f-6)
router = RegionRouter(n_regions = 4, n_out = 8, config = cfg)
router.config = RoutingConfig()  # re-validates min_score vs 1/n_regions
```

## Attention (separate surface)

```julia
using NeuroPulse
# SpikeEvent / SpikeTrain / TemporalBuffer and spike_attention_* are exported
```

See README and `docs/interop.md`. Controlled synthetic experiments: `experiments/` (not evidence from a deployed Spikenaut trace).

## Checkpointing

```julia
snap = save_state(router)
load_state!(router, snap)
```

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
