# Testing

```bash
julia --project=. -e 'using Pkg; Pkg.test()'
```

`test/runtests.jl` includes:

| File | Coverage |
|------|----------|
| `test_nero.jl` | ActivityRegion, RegionRouter, RoutingConfig, update_routing!, inhibition, checkpointing, adapt_leak!, aliases |
| `attention.jl` | Discrete / temporal / continuous kernels, normalization, buffers |
| `package_identity.jl` | `NeuroPulse` UUID; `TemporalFocus` not exposed |
| `experiment_harness.jl` | Isolated experiments harness paths |

CI runs Julia 1.12 on `ubuntu-latest` (see workflows).

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
