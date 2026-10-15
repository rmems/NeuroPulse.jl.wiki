# Project Structure

Tree grounded in `main` @ `2c5c913`.

```text
NeuroPulse.jl/
├── Project.toml              # name = "NeuroPulse", version 0.1.0, julia ≥ 1.9
├── src/
│   ├── NeuroPulse.jl         # module entry, exports, legacy aliases
│   ├── activity_region.jl    # ActivityRegion, adapt_leak!
│   ├── region_router.jl      # RoutingConfig, RegionRouter, update_routing!, save/load
│   └── attention/            # NeuroPulse.Attention (ADR 0002)
│       ├── Attention.jl
│       ├── types.jl
│       ├── discrete.jl
│       ├── temporal.jl
│       ├── continuous.jl
│       └── normalization.jl
├── test/
│   ├── runtests.jl
│   ├── test_nero.jl
│   ├── attention.jl
│   ├── package_identity.jl
│   └── experiment_harness.jl
├── examples/
├── experiments/              # isolated characterization gallery
├── docs/                     # Documenter + interop / package-identity
└── README.md
```

`Project.toml` excerpt:

```toml
name = "NeuroPulse"
uuid = "b7e4c3f2-1d2e-4a5b-8c9d-0e1f2a3b4c5e"
version = "0.1.0"
```

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
