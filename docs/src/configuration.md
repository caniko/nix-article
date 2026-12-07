# Configuration

Anx searches up from the current directory for the project manifest,
`article.toml`.

## `[article]` Section

```toml
[article]
name = "my-article"
tex_main = "manuscript.tex"
```

| Key        | Default            | Description                        |
| ---------- | ------------------ | ---------------------------------- |
| `name`     | `"article"`        | Project name                       |
| `tex_main` | `"manuscript.tex"` | Main LaTeX file path               |

## `[figures]` Section

```toml
[figures]
registry = "figures.toml"
layouts = "figures/layouts"
panels = "figures/panels"
composites = "figures/composites"
```

| Key          | Default               | Description                            |
| ------------ | --------------------- | -------------------------------------- |
| `registry`   | `"figures.toml"`      | Figure registry file                   |
| `layouts`    | `"figures/layouts"`   | FigureFit layout TOML directory       |
| `panels`     | `"figures/panels"`    | LuaLaTeX output directory for `anx figure tikz` (direct Python panel export takes its own output directory) |
| `composites` | `"figures/composites"`| Reserved; not used by current CLI commands                                                                  |

## `[tools]` Section

```toml
[tools]
figurefit = "figurefit"
python = "uv run python"
latexmk = "latexmk"
lualatex = "lualatex"
```

| Key         | Default             | Description                         |
| ----------- | ------------------- | ----------------------------------- |
| `figurefit` | `"figurefit"`       | FigureFit binary path or name       |
| `python`    | `"uv run python"`   | Python interpreter command          |
| `latexmk`   | `"latexmk"`         | latexmk command                     |
| `lualatex`  | `"lualatex"`        | lualatex command                    |

## `[sizing]` Section

```toml
[sizing]
page_width_mm = 210
page_height_mm = 297
margin_mm = 25
font_main = "Latin Modern Roman"
font_sans = "Latin Modern Sans"
font_mono = "Latin Modern Mono"
font_small = 7.0
font_base = 8.0
font_label_axis = 9.0
font_big = 10.0
font_panel = 14.0
```

| Key               | Default                | Description                      |
| ----------------- | ---------------------- | -------------------------------- |
| `page_width_mm`   | `210`                  | Page width (mm)                  |
| `page_height_mm`  | `297`                  | Page height (mm)                 |
| `margin_mm`       | `25`                   | Margin (mm)                      |
| `font_main`       | `"Latin Modern Roman"` | Serif font family                |
| `font_sans`       | `"Latin Modern Sans"`  | Sans-serif font family           |
| `font_mono`       | `"Latin Modern Mono"`  | Monospace font family            |
| `font_small`      | `7.0`                  | Small font size (pt)             |
| `font_base`       | `8.0`                  | Base font size (pt)              |
| `font_label_axis` | `9.0`                  | Axis label font size (pt)        |
| `font_big`        | `10.0`                 | Title/large font size (pt)       |
| `font_panel`      | `14.0`                 | Panel letter font size (pt)      |

These defaults mirror the canonical `anx_plot.sizing` constants. Although the
underscore-spelled `[sizing]` keys deserialize from `article.toml`, no `anx`
CLI command currently uses `[sizing]`: `anx sizes sync` reads the Python
`anx_plot.sizing` constants directly to regenerate `tikz/fonts.tex` and
`figure_sizes.tex`.

## `[plugins]` Section

```toml
[plugins]
enabled = ["zenodo", "pandoc"]
```

| Key       | Default | Description                                               |
| --------- | ------- | --------------------------------------------------------- |
| `enabled` | `[]`    | Reserved list of plugin names (not yet read by `anx` CLI) |

Each [plugin](plugins.md) is packaged as a standalone `anx-plugin-<name>`
binary invoked directly.

## Example

Minimal complete configuration:

```toml
[article]
name = "my-article"
tex_main = "manuscript.tex"

[figures]
registry = "figures.toml"
layouts = "figures/layouts"
panels = "figures/panels"
composites = "figures/composites"

[tools]
figurefit = "figurefit"
python = "uv run python"
latexmk = "latexmk"
lualatex = "lualatex"
```

All sections are optional; omitted values use the defaults above.
