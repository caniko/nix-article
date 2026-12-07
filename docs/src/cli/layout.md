# `anx layout` — Figure layout solving and validation

## `anx layout solve [figure]`

Runs the FigureFit binary on the TOML layout specs under
`figures/layouts/`.

### Output

For each layout spec, FigureFit names outputs from `[figure].name` inside the
TOML:

- `<name>_report.toml` — solver results and panel dimensions
- `<name>_layout.tex` — TikZ code for the composite figure

Keep `[figure].name` aligned with the layout spec filename (and the `layout`
basename in `figures.toml`), because `anx layout check` looks up
`<basename>_report.toml` from the registry's `layout` field.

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

Validates the figure paths referenced in `figures.toml` (only registry-referenced
paths are checked; a missing or malformed `figures.toml` fails with a non-zero
exit).

### Checks performed

- Every figure referenced in `figures.toml` has a corresponding layout
  spec at its configured `layout` path.
- Every referenced layout spec has a matching `<basename>_report.toml` from a
  prior solve (aligned with `[figure].name`).

Reports missing layout specs and `_report.toml` files as warnings (exiting `0`).
