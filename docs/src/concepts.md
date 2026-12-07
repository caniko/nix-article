# Concepts

The anx article pipeline has four stages:

```
sizing → layout → figures → compilation
```

## Project Configuration

Every article has a root `article.toml` declaring its name, LaTeX entry point,
figure paths, tool binaries, sizing constants, and plugin settings. The `anx`
CLI searches upward from the current directory to find it.

## Figure Registry (`figures.toml`)

Each table is keyed by figure slug and maps it to a composite number, Python
module, and layout spec:

```toml
[architecture]
number = 1
module = "my_figures.fig1_architecture"
layout = "CF01"
```

- **slug** — short figure identifier
- **number** — composite figure number (e.g. 1 → CF01)
- **module** — Python module path, importable from the project root
- **layout** — basename of the FigureFit spec in `figures/layouts/`

## Layout Solving with FigureFit

FigureFit uses dynamic programming and TOML layout specs to arrange panels
into publication-ready composites:

```toml
[page]
width_mm = 160          # linewidth (A4 minus margins)
max_height_mm = 216     # textheight minus caption reserve
panel_gap_mm = 2.0      # gap between panels within a group
group_gap_mm = 4.0      # gap between groups (visual separation)

[figure]
name = "CF04"

# Panels (flat, referenced by groups)

[[panel]]
id = "A"
aspect = 0.75           # width / height

[[panel]]
id = "B"
aspect = 1.5

[[panel]]
id = "C"
aspect = 1.2

# Groups (hierarchy, references panels by ID)

[[group]]
id = "root"
kind = "composite"
children = ["left", "right"]

[[group]]
id = "left"
kind = "atomic"
priority = 1
panels = ["A"]

[[group]]
id = "right"
kind = "atomic"
priority = 1
panels = ["B", "C"]
```

Run the solver:

```console
anx layout solve               # all layouts
anx layout solve CF04          # single figure
```

The solver writes `CF04_report.toml` beside the spec with panel positions as
fractions and dimensions in millimetres.

## Panel Generation (Python)

Each matplotlib panel is a `draw(ax: plt.Axes) -> None` function on pre-sized
axes. The canonical module entry point is `export_panels()`:

```python
# my_figures/fig1_architecture.py
from anx_plot.palette import BLUE, RED

def export_panels(output_dir, prefix="CF", **kwargs):
    panel_fns = {
        "A": _draw_overview,
        "B": _draw_detail,
    }
    return _export(panel_fns, output_dir, prefix=prefix)
```

`anx figure panels` is currently a placeholder: its Python handler only prints
the forwarded arguments and does not accept `--figure`, import registry
modules, or export files. Call `anx_plot.layout.export_panels` directly for
panel export.

### anx-plot Library

- **`sizing`** — `FIGWIDTH_IN`, font sizes, DPI, `generate_latex_fonts()`
- **`palette`** — Tol Bright colour scheme (colorblind-safe)
- **`helpers`** — `diagram_box()`, `diagram_arrow()`, `bottom_legend()`, label
  margin solvers
- **`layout`** — `export_panels()`, `read_solver_report()`, `apply_style()`
- **`standard`** — `finish_axes()`, `finish_exact_panel()`, `finish_heatmap()`,
  collision-aware annotation placement
- **`export`** — `export_fig()` with SVG/inkscape pipeline, boundary guard
- **`significance`** — p-value formatting, correction, brackets
- **`line_style`** — compact multi-series line chart helpers

## Composite Assembly

`anx figure composites` is likewise currently a placeholder whose Python
handler only prints arguments and does not assemble images or accept
`--figure`.

## TikZ Compilation

`anx figure tikz` compiles `.tex` files from the configured layouts directory
with `lualatex` (it does not convert the output to SVG): diagrams can use LaTeX
typesetting and the `synbox`/`synarr`/`synlbl` styles in `tikz/fonts.tex`.

## Size Synchronisation

Python’s `anx_plot.sizing` is the single source of truth for sizing constants.
Run `anx sizes sync` to regenerate:

- **`tikz/fonts.tex`** — `\synSmall`, `\synBase`, `\synLabel`, `\synTitle` macros
  and TikZ styles matching Python font sizes
- **`figure_sizes.tex`** — `\linewidth`, `\maxfigheight`, and `\setkeys{Gin}`
  defaults for native-resolution inclusion without scaling

## LaTeX Compilation

`anx build compile` runs `latexmk -lualatex` on the manuscript. `anx build
rebuild` runs the full pipeline: sync → solve → figures → compile.

## Plugin Architecture

[Plugins](plugins.md) are standalone `anx-plugin-<name>` binaries invoked
directly with `--plugin-context <json>` (the `anx` CLI does not yet invoke them
automatically; `[plugins].enabled` in `article.toml` is reserved).
