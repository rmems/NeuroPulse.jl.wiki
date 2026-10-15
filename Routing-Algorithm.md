# Routing Algorithm

Per-tick pipeline in `update_routing!` (`src/region_router.jl`, main @ `2c5c913`). Scoring knobs from `router.config::RoutingConfig` (defaults = `ALPHA`…`EPSILON`).

## Scoring rule

```
score_i = α · density_i + β · surprise_i + γ · momentum_i
```

| Symbol | Default | Meaning |
|--------|---------|---------|
| α | 0.50 | Spike / activity rate |
| β | 0.35 | Manifold surprise vs EMA |
| γ | 0.15 | Routing-weight momentum |
| `ema_decay` | 0.05 | EMA blend |
| `min_score` | 0.01 | Soft floor |
| `epsilon` | 1e-6 | Stability floor |

## Stages

1. **Spike density** — `spike_density[i] = regions[i].last_spike_rate`
2. **Readout EMA** — `ema ← (1−d)·ema + d·output`
3. **Surprise** — `‖output − ema‖ / (‖ema‖ + ε)`
4. **Momentum** — snapshot `prev_routing_weights ← routing_weights` **before** overwrite (LIM-230), then `|w − prev|`
5. **Inhibition** — for pairs with adjacency mask > 0, subtract lateral terms
6. **Floor + softmax-like normalize** — clamp with `min_score`, normalize with `epsilon`, floor again, rescale to sum 1

```mermaid
flowchart LR
    R["regions"] --> D["density"]
    R --> E["EMA update"]
    E --> S["surprise"]
    W0["prev weights"] --> M["momentum"]
    D --> RAW["raw scores"]
    S --> RAW
    M --> RAW
    RAW --> I["inhibit + floor"]
    I --> SM["softmax-like"]
    SM --> W1["routing_weights"]
```

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
