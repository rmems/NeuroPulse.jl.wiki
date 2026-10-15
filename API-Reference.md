# API Reference

Grounded in `main` @ `2c5c913`. Frozen interop shapes: [Interop-Contract](Interop-Contract).

## Preferred exports

```julia
ActivityRegion, RegionRouter, RoutingConfig
update_routing!, routing_diagnostics, adapt_leak!
save_state, load_state!, load_state
SpikeEvent, SpikeTrain, TemporalBuffer
spike_attention_discrete, spike_attention_temporal, spike_attention_continuous
prune!, temporal_weight, normalize_l1!, normalize_max!
```

## `ActivityRegion`

```julia
struct ActivityRegion
    last_spike_rate::Float32
    output::Vector{Float32}
end
ActivityRegion(last_spike_rate::Float32, output::Vector{Float32})
ActivityRegion(n_out::Int)  # zero rate, zero readout
```

| Field | Contract |
|-------|----------|
| `last_spike_rate` | Normalized rate in **`[0, 1]`** (caller-normalized; `update_routing!` rejects finite rates outside) |
| `output` | Length **`n_out`** matching the router |

Immutable — rebuild each tick.

## `RoutingConfig`

```julia
struct RoutingConfig
    alpha::Float32
    beta::Float32
    gamma::Float32
    ema_decay::Float32
    min_score::Float32
    epsilon::Float32
end
RoutingConfig()  # ALPHA…EPSILON defaults
```

Validation: all finite; α/β/γ/`min_score` ≥ 0; `ema_decay ∈ [0,1]`; `epsilon > 0`. Assigning `router.config` re-checks `min_score ≤ 1/n_regions` (Float32 uniform).

## `RegionRouter`

```julia
RegionRouter(;
    n_regions = 4,
    n_out = 16,
    region_names = DEFAULT_REGION_NAMES,  # Region1..Region4
    inhibition_matrix = nothing,
    config = RoutingConfig(),
)
```

| Field | Notes |
|-------|--------|
| `routing_weights` | Primary output; sum ~1 |
| `readout_ema` | `n_regions × n_out` |
| `prev_routing_weights` | Pre-update snapshot for γ momentum |
| `adjacency_matrix` | Edge **mask** for inhibition |
| `inhibition_matrix` | Lateral coefficients |
| `config` | `RoutingConfig` |
| `tick_count` | `Int64` |

Default inhibition: `n ≤ 4` → top-left of historical `INHIBIT`; `n > 4` → zero diagonal, off-diag `0.08f0 / abs(i-j)`.

## Hot path

```julia
update_routing!(router::RegionRouter, regions::Vector{ActivityRegion})
routing_diagnostics(router::RegionRouter) -> String
```

Rejects: `length(regions) ≠ n_regions`, output length mismatch, spike rates outside `[0,1]` (`ArgumentError`).

## Helpers

```julia
adapt_leak!(leak_rate::Ref{Float32}, stress; min_leak=0.01f0, max_leak=0.25f0, stress_adapter=nothing)
save_state(router) -> NamedTuple
load_state!(router, snap)   # load_state is alias
```

Default stress adapter: percent-scale `[0,100]` → unit interval.

## Attention

See `src/attention/`. Discrete / temporal / continuous coincidence kernels; `temporal_weight(dt, τ) = exp(-abs(dt)/τ)` for positive τ; `normalize_l1!` / `normalize_max!`.

## Legacy aliases

`LobeState = ActivityRegion`, `NeroOrchestrator = RegionRouter`, `update_relevance! = update_routing!`, `nero_diagnostics = routing_diagnostics`.

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
