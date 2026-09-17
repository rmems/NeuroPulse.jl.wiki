# Routing Algorithm

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Per-tick pipeline in `update_routing!` (`src/region_router.jl`, main @ `ac4aa2c`). Scoring knobs come from the router's `config::RoutingConfig` (defaults = module constants `ALPHA`…`EPSILON`).

## Scoring rule

For each region `i`:

```
score_i = α · density_i + β · surprise_i + γ · momentum_i
```

| Symbol | Default | Meaning |
|--------|---------|---------|
| α (`ALPHA`) | 0.50 | Normalized spike / activity rate |
| β (`BETA`) | 0.35 | Manifold surprise vs EMA |
| γ (`GAMMA`) | 0.15 | Routing-weight momentum |
| `EMA_DECAY` | 0.05 | EMA blend: 5% new estimate per tick |
| `MIN_SCORE` | 0.01 | Soft floor before/during normalization |
| `EPSILON` | 1e-6 | Stability floor |

## Stages

### 1. Spike density

```
spike_density[i] = regions[i].last_spike_rate
```

### 2. Readout EMA

```
ema[i,:] ← (1 − EMA_DECAY) · ema[i,:] + EMA_DECAY · regions[i].output
```

### 3. Manifold surprise

```
surprise[i] = ‖output − ema‖ / (‖ema‖ + ε)
```

High surprise ⇒ readout moved relative to recent history (regime / attractor change).

### 4. Momentum

```
momentum[i] = |routing_weights[i] − prev_routing_weights[i]|
```

Since LIM-230, the code **snapshots pre-update weights before the current tick overwrites them**:

```julia
copyto!(router.prev_routing_weights, router.routing_weights)  # pre-update snapshot
# … then write inhibited scores into routing_weights
```

so `prev_routing_weights` holds the *previous* tick's weights and γ is a true momentum term (|Δ weight|). (Before LIM-230 the snapshot happened after the update, which zeroed the term — do not interpret old diagnostics as if γ had effect.)

### 5. Cross-region inhibition

For each destination region `dst`:

```
inhibited[dst] = max(
  raw[dst] − Σ_src 1[adjacency[src,dst] > 0] · inhibition[src,dst] · raw[src],
  MIN_SCORE
)
```

`adjacency_matrix` is a binary-style **mask** in the hot path (magnitude not used as a continuous weight).

### 6. Softmax-like normalization

1. Subtract max for numerical stability  
2. `exp` and divide by `(sum + ε)`  
3. Clamp entries below `MIN_SCORE`, re-normalize  

Result: `routing_weights` length `n_regions`, sum ≈ 1.

## Inhibition defaults

| `n_regions` | Default matrix |
|-------------|----------------|
| ≤ 4 | Top-left slice of historical asymmetric `INHIBIT` (4×4 table) |
| > 4 | Zero diagonal; off-diagonal `0.08 / |i−j|` |

Override with `RegionRouter(; inhibition_matrix=M)`.

## Per-router scoring config

Scoring knobs are per-router via `config::RoutingConfig` (LIM-230 / GH#24); the module constants are just the defaults used by `RoutingConfig()`.

| Field | Contract |
|-------|----------|
| `alpha` / `beta` / `gamma` | Finite, ≥ 0 |
| `ema_decay` | Finite, ∈ `[0, 1]` |
| `min_score` | Finite, ≥ 0, and `min_score ≤ 1/n_regions` in Float32 (post-normalization floor feasibility) |
| `epsilon` | Finite, > 0 |

The constructor throws `ArgumentError` on non-finite/out-of-range values; assigning `router.config = cfg` re-validates the floor against that router's `n_regions`.

## Fail-fast validation

`update_routing!` throws `ArgumentError` on non-finite inputs — non-finite spike rate, non-finite readout value, non-finite surprise, non-finite raw score, or non-finite inhibition sums — before committing any EMA/weight mutation. EMA and weights are only committed after the inhibition finiteness check passes, so a caller can fix the matrix and retry.

## Design goals

- **In-place** updates on pre-allocated buffers
- **No heap alloc** on the hot path after construction
- **Float32** throughout
- Tick counter increments every call

## What is not configurable on main

Everything in the scoring pipeline is covered by `RoutingConfig` except the inhibition *matrices* (per-router via `inhibition_matrix=`) and the adjacency mask (binary edge mask).

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `ac4aa2c` (main, through PR #42)*
