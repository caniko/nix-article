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
[example]
number = 4
module = "my_figures.fig4_example"
layout = "CF04"
```

- **slug** — short figure identifier
- **number** — composite figure number (e.g. 4 → CF04)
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

Save the spec as `figures/layouts/CF04.toml` and run the solver for that figure
(avoid bare `anx layout solve` once `*_report.toml` files exist beside specs,
because the pinned solver rejects report TOMLs that lack `[page]`):

```console
anx layout solve CF04
```

The solver writes `CF04_report.toml` beside the spec with panel positions as
fractions and dimensions in millimetres.

## Panel Generation (Python)

Each matplotlib panel is a `draw(ax: plt.Axes) -> None` function on pre-sized
axes. Call `anx_plot.layout.export_panels()` directly with a prefix matching
the solved report (e.g. `CF04` for `CF04_report.toml`):

```python
# my_figures/fig4_example.py
from pathlib import Path
import matplotlib.pyplot as plt
from anx_plot.layout import export_panels as _export
from anx_plot.palette import BLUE, RED


def _draw_overview(ax: plt.Axes) -> None:
    ax.plot([0, 1, 2], [0, 1, 0.5], color=BLUE)


def _draw_detail(ax: plt.Axes) -> None:
    ax.bar(["a", "b"], [0.4, 0.8], color=RED)


def _draw_third(ax: plt.Axes) -> None:
    ax.scatter([0.2, 0.8], [0.3, 0.7], color=BLUE)


def export_panels(output_dir=Path("figures/panels"), prefix="CF04"):
    panel_fns = {
        "A": _draw_overview,
        "B": _draw_detail,
        "C": _draw_third,
    }
    return _export(
        panel_fns,
        output_dir,
        prefix=prefix,
        report=Path("figures/layouts/CF04_report.toml"),
    )


if __name__ == "__main__":
    export_panels()
```

Run it from the article root with the project Python interpreter:

```console
uv run python my_figures/fig4_example.py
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

`anx figure tikz` compiles `.tex` files from `[figures].layouts` into
`[figures].panels` with `lualatex` (without SVG conversion; unfiltered runs
attempt every `.tex` file including `*_layout.tex` fragments, nonzero LuaLaTeX
exits warn and return `0` without guaranteeing an up-to-date PDF, and failure
to launch `lualatex` is fatal): diagrams can use LaTeX typesetting and the
`synbox`/`synarr`/`synlbl` styles in `tikz/fonts.tex`.

## Size Synchronisation

Python’s `anx_plot.sizing` is the single source of truth for sizing constants.
Run `anx sizes sync` to regenerate:

- **`tikz/fonts.tex`** — `\synSmall`, `\synBase`, `\synLabel`, `\synTitle` macros
  and TikZ styles matching Python font sizes
- **`figure_sizes.tex`** — sets default `\setkeys{Gin}` graphics width to the
  existing `\linewidth`, preserves aspect ratio (`keepaspectratio`), and defines
  `\maxfigheight`

## LaTeX Compilation

`anx build compile` runs `latexmk -lualatex` on the manuscript. `anx build
rebuild` runs the full pipeline: sync → solve → figures → compile.

## Plugin Architecture

[Plugins](plugins.md) are standalone `anx-plugin-<name>` binaries invoked
directly with `--plugin-context <json>` (the `anx` CLI does not yet invoke them
automatically; `[plugins].enabled` in `article.toml` is reserved).
