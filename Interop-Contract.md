# Interop Contract

**Status:** frozen docs/contract (RM-460 / LIM-228 / GH#14), aligned with code @ `2c5c913`.  
**Scope:** common data shapes at the package boundary — not new SNN types, not routing math.

Prefer generic names. Legacy aliases remain for compatibility only.

## Owns

| Symbol | Role |
|--------|------|
| `ActivityRegion` | Compact per-region summary |
| `RegionRouter` | Mutable routing state |
| `RoutingConfig` | Per-router scoring knobs (α/β/γ, EMA, floor, ε) — **on main** |
| `update_routing!` | In-place tick update |
| `routing_diagnostics` | Log string |
| `adapt_leak!` | Optional stress → leak |
| Attention types / `spike_attention_*` | Separate spike-event surface |

## Does not own

Neuron/synapse state, reservoir simulation, training, embeddings, hardware telemetry ingestion, finance/HFT semantics.

## Core shapes

### `ActivityRegion`

- `last_spike_rate::Float32` in `[0,1]`
- `output::Vector{Float32}` length `n_out`

### `RegionRouter` outputs

- `routing_weights::Vector{Float32}` length `n_regions`, sum ~1 after each tick
- Adjacency is a **mask**; inhibition matrix holds coefficients

Executable shape checks: `test/test_nero.jl` interop cases (GH#14).

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
