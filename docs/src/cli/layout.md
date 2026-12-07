# `anx layout` — Figure layout solving and validation

## `anx layout solve [figure]`

Runs the FigureFit binary on the TOML layout specs under
`figures/layouts/`.

### Output

For each layout spec `<prefix>.toml`, generates:

- `<prefix>_report.toml` — solver results and panel dimensions
- `<prefix>_layout.tex` — TikZ code for the composite figure

### Optional figure argument

If a `figure` name is given, only the layout spec matching that figure is
solved. When omitted, `anx layout solve` passes every `.toml` in
`figures/layouts/` to FigureFit—including previously generated `*_report.toml`
files, which FigureFit rejects. If `*_report.toml` files already exist, either
remove them first or pass a named layout spec such as `anx layout solve CF04`.

```bash
# Solve all layout specs (requires a report-free figures/layouts/ directory)
anx layout solve

# Solve a single named layout spec (safe when *_report.toml files already exist)
anx layout solve CF04
```

## `anx layout check`

Validates the figure registry in `figures.toml`.

### Checks performed

- Every figure referenced in `figures.toml` has a corresponding layout
  spec in `figures/layouts/`.
- Every layout spec has a generated `_report.toml` from a prior solve.

Reports missing layout specs and `_report.toml` files as warnings (exiting `0`).
