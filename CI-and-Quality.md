# CI and Quality

Workflows under `.github/workflows/` (tip `2c5c913`):

- **CI** — `julia-buildpkg` / tests on Julia 1.12 (`ubuntu-latest` only; no OS matrix)
- **Documentation** — Documenter build (`docs/make.jl`) → GitHub Pages `/dev`
- Formatting / Codacy as configured in-repo

Dependency bumps (e.g. `julia-actions/cache` 3.4.0) land as chores without changing the public API.

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`2c5c913`](https://github.com/rmems/NeuroPulse.jl/commit/2c5c91382d54e4ecf6a0c30a4034b53c9af24a11) (package `0.1.0`).* 
