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

CI runs the latest stable Julia 1.x on `ubuntu-latest`. The compatibility floor is Julia 1.13.

---
