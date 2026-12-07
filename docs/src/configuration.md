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
| `panels`     | `"figures/panels"`    | Generated panel output directory     |
| `composites` | `"figures/composites"`| Composite output directory           |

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
page-width-mm = 210
page-height-mm = 297
margin-mm = 25
font-main = "Latin Modern Roman"
font-sans = "Latin Modern Sans"
font-mono = "Latin Modern Mono"
font-small = 7.0
font-base = 8.0
font-label-axis = 9.0
font-big = 10.0
font-panel = 14.0
```

| Key               | Default                | Description                      |
| ----------------- | ---------------------- | -------------------------------- |
| `page-width-mm`   | `210`                  | Page width (mm)                  |
| `page-height-mm`  | `297`                  | Page height (mm)                 |
| `margin-mm`       | `25`                   | Margin (mm)                      |
| `font-main`       | `"Latin Modern Roman"` | Serif font family                |
| `font-sans`       | `"Latin Modern Sans"`  | Sans-serif font family           |
| `font-mono`       | `"Latin Modern Mono"`  | Monospace font family            |
| `font-small`      | `7.0`                  | Small font size (pt)             |
| `font-base`       | `8.0`                  | Base font size (pt)              |
| `font-label-axis` | `9.0`                  | Axis label font size (pt)        |
| `font-big`        | `10.0`                 | Title/large font size (pt)       |
| `font-panel`      | `14.0`                 | Panel letter font size (pt)      |

These defaults mirror the canonical `anx_plot.sizing` constants. `[sizing]` is
not used by `anx sizes sync`; that command reads the Python `anx_plot.sizing`
constants directly to regenerate `tikz/fonts.tex` and `figure_sizes.tex`.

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
