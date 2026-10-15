# Architecture

NeuroPulse owns **spike-driven relevance routing** and **coincidence attention**. Callers bring their own dynamics and feed compact summaries (or spike trains for attention).

## Ownership

| Owns | Does not own |
|------|----------------|
| `ActivityRegion`, `RegionRouter`, `RoutingConfig`, `update_routing!` | Full neuron / reservoir simulation |
| `routing_diagnostics`, `adapt_leak!`, `save_state` / `load_state!` | Training / plasticity pipelines |
| `NeuroPulse.Attention` (`SpikeEvent`, trains, buffers, `spike_attention_*`) | Token embeddings / transformers |
| | Hardware telemetry ingestion |
| | Deployment supervision / HFT semantics |

`RegionRouter` consumes compact rates and readouts — **not** spike trains. Spike trains are a separate public surface.

## Data flow (routing)

```mermaid
flowchart TB
    CALLER["Caller SNN / hybrid / reservoir"] -->|"reduce to compact summaries"| AR["Vector{ActivityRegion}<br/>rate ∈ [0,1], output length n_out"]
    AR --> UR["update_routing!(router, regions)"]
    UR --> CFG["RoutingConfig α/β/γ · EMA · floor"]
    UR --> INH["inhibition_matrix + adjacency mask"]
    UR --> OUT["router.routing_weights<br/>length n_regions, sum ~1"]
    OUT --> USE["Caller prioritizes modules / budget / decode"]
    UR --> DIAG["routing_diagnostics(router)"]
```

## Package layout

```text
src/
  NeuroPulse.jl          # module entry, exports, legacy aliases
  activity_region.jl     # ActivityRegion, adapt_leak!
  region_router.jl       # RoutingConfig, RegionRouter, update_routing!, save/load
  attention/             # ADR 0002 import from TemporalFocus @ eb38c70
    Attention.jl         # submodule NeuroPulse.Attention
    types.jl / discrete.jl / temporal.jl / continuous.jl / normalization.jl
```

## Design notes

- **Narrow boundary** — callers bring dynamics; NeuroPulse reweights.
- **Generic names preferred** — `ActivityRegion` / `RegionRouter`; NERO names are aliases.
- **`RoutingConfig` is on main** — per-router α/β/γ, `ema_decay`, `min_score`, `epsilon` (defaults = module constants `ALPHA`…`EPSILON`).
- **Configurable inhibition** — `RegionRouter(; inhibition_matrix=…)`; `n ≤ 4` uses historical `INHIBIT` slice; `n > 4` scaled lateral matrix.
- **Adjacency is a mask** — hot path treats `adjacency_matrix[src,dst] > 0` as “apply inhibition,” not a continuous weight.
- **Identity** — loadable name is `NeuroPulse` (not `TemporalFocus`). Sibling TemporalFocus.jl remains the historical attention source; this package does not depend on it.

## Related

- [Interop-Contract](Interop-Contract) · [Routing-Algorithm](Routing-Algorithm) · [API-Reference](API-Reference)

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
