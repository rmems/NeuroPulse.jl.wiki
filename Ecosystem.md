# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

TemporalFocus (repo **NeuroPulse.jl**) is the **relevance-routing** kernel in the Limen-Neural stack. Callers reduce their state to compact region summaries and consume `routing_weights`.

| Package / repo | Role relative to TemporalFocus |
|----------------|--------------------------------|
| **NeuroPulse.jl / TemporalFocus** (this) | Per-tick region relevance routing |
| **[SpikeStream.jl](https://github.com/Limen-Neural/SpikeStream.jl)** | Spike-train feature extraction (counts, ISI, bursts) — can help *derive* rates, not a dependency |
| **[kinetic-signals](https://github.com/Limen-Neural/kinetic-signals)** | Continuous/kinetic features (Rust): Hurst, Hawkes, GBM surprise, … |
| **[LiquidCortex.jl](https://github.com/Limen-Neural/LiquidCortex.jl)** | Larger cortical / ensemble experiments |
| **[hybrid-fusion](https://github.com/Limen-Neural/hybrid-fusion)** | ANN↔SNN orchestration patterns |
| **[limbic-critic](https://github.com/Limen-Neural/limbic-critic)** | Critic / evaluation signals |
| **[cortex-tensor](https://github.com/Limen-Neural/cortex-tensor)** | Tensor / layout helpers |
| **[corpus-ipc](https://github.com/Limen-Neural/corpus-ipc)** | IPC between components |
| **[brainstem-daemon](https://github.com/Limen-Neural/brainstem-daemon)** | Runtime daemon / orchestration host |
| **[metabolic-ledger](https://github.com/Limen-Neural/metabolic-ledger)** | Energy / budget accounting |
| **[silicon-bridge](https://github.com/Limen-Neural/silicon-bridge)** | SNN → FPGA export path |
| **[nir-rs](https://github.com/Limen-Neural/nir-rs)** | NIR graph IR |

No hard runtime dependency on the packages above — integration is at the **application** layer via the [Interop Contract](Interop-Contract).

## Documenter

https://limen-neural.github.io/NeuroPulse.jl/dev

## Related wiki pages

- [Architecture](Architecture)
- [Interop Contract](Interop-Contract)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `c9ff99c` (main)*
