# Legacy API (NERO)

Backward-compatible aliases in `src/NeuroPulse.jl`:

| Legacy | Preferred |
|--------|-----------|
| `LobeState` | `ActivityRegion` |
| `NeroOrchestrator` | `RegionRouter` |
| `update_relevance!` | `update_routing!` |
| `nero_diagnostics` | `routing_diagnostics` |
| `NERO_ALPHA` … `NERO_EPSILON` | `ALPHA` … `EPSILON` (defaults of `RoutingConfig()`) |

## Identity migration

| Do | Don't |
|----|-------|
| `Pkg.add(url="https://github.com/rmems/NeuroPulse.jl")` | Treat `TemporalFocus` as this package's loadable name |
| `using NeuroPulse` | `using TemporalFocus` for this UUID |
| Keep UUID `b7e4c3f2-…` | Confuse with sibling TemporalFocus UUID `7f3c9f2a-…` |

Public identity and loadable module are both **NeuroPulse** (ADR 0002 / package-identity docs). Sibling TemporalFocus.jl remains the historical attention source.

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
