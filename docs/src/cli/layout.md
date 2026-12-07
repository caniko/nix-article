# `anx layout` — Figure layout solving and validation

## `anx layout solve [figure]`

Runs the FigureFit binary on the TOML layout specs under
`figures/layouts/`.

### Output

For each layout spec, FigureFit names outputs from `[figure].name` inside the
TOML (falling back to the layout filename stem when `[figure].name` is unset):

- `<name>_report.toml` — solver results and panel dimensions
- `<name>_layout.tex` — TikZ code for the composite figure

Keep `[figure].name` (when set) aligned with the layout spec filename and the
`layout` value in `figures.toml`, because `anx layout check` looks up
`<layout>_report.toml` under `[figures].layouts`.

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

Reads `[figures].registry` (by default `figures.toml`) and checks file existence
(not contents) for each figure's `layout` value under `[figures].layouts`. A
missing or malformed registry fails with a non-zero exit.

### Checks performed

- `<layouts>/<layout>.toml` exists for every figure entry in the registry.
- `<layouts>/<layout>_report.toml` exists from a prior solve (matching
  `[figure].name` or the filename stem).

Reports missing layout specs and `_report.toml` files as warnings (exiting `0`).
