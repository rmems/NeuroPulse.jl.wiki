# Glossary

- **NeuroPulse** — canonical package and loadable module name (`Project.toml` `name = "NeuroPulse"`).
- **TemporalFocus** — (1) historical package name before the rename; (2) sibling repo `rmems/TemporalFocus.jl`, source of the ADR 0002 attention import. Not a loadable alias of this package.
- **ActivityRegion** — compact per-region summary: `last_spike_rate::Float32` in `[0,1]`, `output::Vector{Float32}` length `n_out`. Alias: `LobeState`.
- **RegionRouter** — mutable routing state; primary output `routing_weights`. Alias: `NeroOrchestrator`.
- **RoutingConfig** — per-router α/β/γ, `ema_decay`, `min_score`, `epsilon` (on main).
- **update_routing!** — in-place per-tick update. Alias: `update_relevance!`.
- **Manifold surprise** — ‖output − EMA‖ / (‖EMA‖ + ε).
- **Momentum (γ)** — `|routing_weights − prev_routing_weights|` after LIM-230 pre-update snapshot.
- **Inhibition matrix** — lateral coefficients; adjacency is a binary mask in the hot path.
- **Attention** — `NeuroPulse.Attention` coincidence kernels over spike events/trains (in-tree copy from TemporalFocus @ `eb38c70`).
- **NERO** — legacy “Neuromorphic Evaluation of Relevance and Orchestration” naming; prefer generic region API.

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
