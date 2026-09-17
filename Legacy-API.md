# Legacy API (NERO)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Backward-compatible aliases remain exported so older call sites keep working.

## Type and function aliases

| Legacy | Preferred (same object) |
|--------|-------------------------|
| `LobeState` | `ActivityRegion` |
| `NeroOrchestrator` | `RegionRouter` |
| `update_relevance!` | `update_routing!` |
| `nero_diagnostics` | `routing_diagnostics` |

```julia
LobeState === ActivityRegion          # true
NeroOrchestrator === RegionRouter     # true
update_relevance! === update_routing! # true
nero_diagnostics === routing_diagnostics
```

Constructor keywords are the **generic** ones only (`n_regions`, `region_names`, `config`, …). There is **no** `n_lobes` / `lobe_names` keyword.

## Constant aliases

| Legacy | Preferred |
|--------|-----------|
| `NERO_ALPHA` … `NERO_EPSILON` | `ALPHA` … `EPSILON` (now the defaults of `RoutingConfig()`) |
| `NERO_DEFAULT_LOBE_NAMES` | `DEFAULT_REGION_NAMES` |
| `NERO_INHIBIT` | `INHIBIT` |

These live in `region_router.jl` / are available as `TemporalFocus.NERO_*` (module-level, not all re-exported).

## Identity history

| Old | Current |
|-----|---------|
| `Pkg.add("NeuroPulse")` / `SpikenautAttention` | `Pkg.add("TemporalFocus")` (registry) or git URL to `NeuroPulse.jl` |
| `using NeuroPulse` | `using TemporalFocus` |
| README titled `TemporalFocus.jl` (mid-2026) | **README restored as NeuroPulse.jl** (#42, 2026-09-05) |
| Repo path `Limen-Neural/NeuroPulse.jl` | **`rmems/NeuroPulse.jl`** |
| Docs path `limen-neural.github.io/NeuroPulse.jl` | **`rmems.github.io/NeuroPulse.jl`** |

Public identity is **NeuroPulse.jl**; the loadable module is still `TemporalFocus` (package-metadata lag). A sibling `TemporalFocus` line is consolidating into NeuroPulse — do not treat TemporalFocus as this repository's public name.

## Guidance

- **New code:** prefer generic names only.  
- **NERO** remains a historical algorithm label, not the package name.  
- Do not reintroduce `src/nero_orchestrator.jl` — routing is `region_router.jl`.

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `ac4aa2c` (main, through PR #42)*
