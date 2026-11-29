# CI and Quality

Workflows under `.github/workflows/` (tip `2c5c913`):

- **CI** — `julia-buildpkg` / tests on the latest stable Julia 1.x (`ubuntu-latest` only; no OS matrix)
- **Documentation** — Documenter build (`docs/make.jl`) → GitHub Pages `/dev`
- Formatting / Codacy as configured in-repo

Dependency bumps (e.g. `julia-actions/cache` 3.4.0) land as chores without changing the public API.

---

## Julia compatibility and CI

`Project.toml` sets the Julia compatibility floor to 1.13. GitHub Actions selects Julia with `version: '1'` for the latest stable 1.x release on Ubuntu. Local use should satisfy the compatibility floor. CI uses a single latest-stable job.

[Package manifest](https://github.com/rmems/NeuroPulse.jl/blob/9d0ac35d24808ced3fa755538e8c8a9d0d8d0df3/Project.toml) | [CI configuration](https://github.com/rmems/NeuroPulse.jl/blob/9d0ac35d24808ced3fa755538e8c8a9d0d8d0df3/.github/workflows/ci.yml)
