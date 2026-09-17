# Overview

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Wiki map for **rmems/NeuroPulse.jl** (public identity **NeuroPulse.jl**; loadable Julia module still `TemporalFocus`), grounded in package `main` @ `ac4aa2c`.

Devin org wiki (structure reference):
https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/NeuroPulse.jl?branch=main

## What it does

Given compact per-region summaries for the current tick, TemporalFocus produces a normalized **routing weight** vector that callers can use to prioritize components (attention budget, decode path, reservoir readout, etc.).

## Mental model

Each region contributes:

1. **Activity now** — normalized spike/firing rate this tick  
2. **Change now** — readout deviation from a per-region EMA (surprise)  
3. **Momentum** — change in routing weight relative to the previous tick buffer  

Raw scores are reduced by lateral inhibition, floored, and softmax-normalized so weights sum ~1.

## Identity split (important)

| Surface | Name |
|---------|------|
| GitHub repo | `rmems/NeuroPulse.jl` |
| GitHub Pages | `https://rmems.github.io/NeuroPulse.jl/...` |
| Public identity | **NeuroPulse.jl** (restored in #42) |
| `Project.toml` / `using` | **`TemporalFocus`** (package-metadata lag) |
| Historical names | SpikenautAttention, SpikenautNero (do not use for new installs) |

## Page Map

| Page | Purpose |
|------|---------|
| [Home](Home) | Intro and API table |
| [Getting Started](Getting-Started) | Install / examples |
| [Project Structure](Project-Structure) | Tree |
| [Architecture](Architecture) | Package boundary |
| [API Reference](API-Reference) | Symbols |
| [Interop Contract](Interop-Contract) | Frozen data shapes |
| [Routing Algorithm](Routing-Algorithm) | Scoring pipeline |
| [Checkpointing](Checkpointing) | Snapshots |
| [Legacy API](Legacy-API) | NERO aliases |
| [Testing](Testing) | Tests |
| [CI and Quality](CI-and-Quality) | CI |
| [Ecosystem](Ecosystem) | Siblings |
| [Roadmap](Roadmap) | Status |
| [Glossary](Glossary) | Terms |

## Status

Early-stage extracted library: small, useful API; historical defaults and NERO aliases remain. Treat as an evolving routing kernel, not a finished platform. See [Roadmap](Roadmap).

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `ac4aa2c` (main, through PR #42)*
