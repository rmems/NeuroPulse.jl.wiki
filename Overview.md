# Overview

Wiki map for **rmems/NeuroPulse.jl** — loadable Julia module **`NeuroPulse`**, package `0.1.0`, tip [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11).

DeepWiki (structure reference): https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/NeuroPulse.jl?branch=main

## What it does

Given compact per-region summaries for the current tick, NeuroPulse produces a normalized **routing weight** vector. Separately, `NeuroPulse.Attention` provides coincidence attention over spike events and trains.

## Mental model

Each region contributes:

1. **Activity now** — normalized spike/firing rate  
2. **Change now** — readout deviation from a per-region EMA (surprise)  
3. **Momentum** — change in routing weight vs the previous tick  

Raw scores → lateral inhibition → floor → softmax-like normalize (sum ~1).

## Identity

| Surface | Name |
|---------|------|
| GitHub repo | `rmems/NeuroPulse.jl` |
| `Project.toml` / `using` | **`NeuroPulse`** |
| UUID | `b7e4c3f2-1d2e-4a5b-8c9d-0e1f2a3b4c5e` |
| Attention import source | `rmems/TemporalFocus.jl` @ `eb38c70` (ADR 0002) — in-tree copy |
| Legacy aliases | `LobeState`, `NeroOrchestrator`, … |

## Page map

See [Home](Home) for the full table. Start with [Getting-Started](Getting-Started) and [Architecture](Architecture).

## Status

Early-stage extracted library: small focused API; historical defaults and NERO aliases remain. Treat as an evolving routing (+ attention) kernel, not a finished platform.

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
