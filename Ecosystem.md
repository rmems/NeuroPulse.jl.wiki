# Ecosystem

NeuroPulse.jl is the **relevance-routing + coincidence-attention** kernel in the rmems / Limen-Neural stack. Callers reduce state to compact region summaries (or spike trains for attention) and consume `routing_weights`.

| Package / repo | Role relative to NeuroPulse |
|----------------|------------------------------|
| **NeuroPulse.jl** (this) | Per-tick region relevance routing + attention |
| **TemporalFocus.jl** | Historical attention source (ADR 0002 import); separate package |
| **LiquidCortex.jl** | Sparse LSM reservoir; can feed compact readouts |
| **SpikeStream.jl** | Spike-event feature extraction (optional later peer) |
| **axon-encoder** | Stimulus → spikes (encoding truth) |
| **brainstem-daemon** | Headless SNN runtime (different layer) |

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
