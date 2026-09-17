# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Run

```bash
julia --project=. -e 'using Pkg; Pkg.instantiate(); Pkg.test()'
```

Agent / CI convention: **Julia 1.12**.

## Layout

| File | Role |
|------|------|
| `test/runtests.jl` | Entry |
| `test/test_nero.jl` | Full suite (~650+ lines) |

## Coverage themes (main)

- **Generic API** — `ActivityRegion` / `RegionRouter` construction, weight sum ≈ 1, diagnostics non-empty, active region gains weight, custom region counts  
- **Legacy aliases** — identity of NERO shims  
- **Inhibition (LIM-229)** — default 4×4 `INHIBIT`, n=3 slice, n=6 scaled matrix, custom matrix, wrong size errors, non-zero vs zero matrix behavior  
- **Checkpointing (LIM-234)** — `save_state` / `load_state!` round-trip, dimension and structural mismatch rejection, `load_state` alias  
- **`adapt_leak!` (LIM-233)** — default percent-scale adapter, custom adapter, finite checks  

## Examples as smoke tests

Not part of `Pkg.test`, but useful locally:

```bash
julia --project=. examples/three_region.jl
julia --project=. examples/six_region.jl
julia --project=. examples/reservoir_integration.jl
```

## Related

- [CI and Quality](CI-and-Quality)
- [Checkpointing](Checkpointing)

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `ac4aa2c` (main, through PR #42)*
