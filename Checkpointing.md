# Checkpointing

`save_state` / `load_state!` (`load_state` alias) round-trip mutable `RegionRouter` state (`src/region_router.jl`, #28).

```julia
snap = save_state(router)
load_state!(router, snap)
```

Snapshot includes routing weights, EMA, densities, surprise, tick count, `config::RoutingConfig`, and structural matrices. `load_state!` rejects dimension or structural mismatches (region count, names, inhibition matrix, missing fields).

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
