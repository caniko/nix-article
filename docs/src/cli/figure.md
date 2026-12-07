# `anx figure` — Figure generation and assembly

## `anx figure panels [figure]`

Currently a placeholder: its Python handler only prints the forwarded arguments,
rejects the forwarded figure filter (`--figure`), and does not import registry
modules or export files. Call `anx_plot.layout.export_panels()` directly to
export matplotlib panels.

## `anx figure tikz [figure]`

Compile standalone TikZ `.tex` files from `[figures].layouts` into
`[figures].panels` with LuaLaTeX (without SVG conversion). The optional
`figure` argument filters by filename substring; avoid passing a FigureFit
prefix whose `*_layout.tex` is an include fragment rather than a standalone
document. LuaLaTeX compilation failures emit a warning and still exit `0`
without producing a PDF.

## `anx figure composites [figure]`

Currently a placeholder: its Python handler only prints the forwarded arguments,
rejects the forwarded figure filter (`--figure`), and does not assemble
composite figures.

## `anx figure all [figure]`

Run the three figure steps in sequence:

1. `panels` — placeholder (does not export panels)
2. `tikz` — compile standalone TikZ `.tex` files from `[figures].layouts` into
   `[figures].panels` with LuaLaTeX (compilation failures only warn and exit `0`)
3. `composites` — placeholder (does not assemble composites)

### Optional figure argument

An optional `figure` filename substring is accepted by `anx figure tikz`;
`panels` and `composites` currently reject forwarded figure filters (so
`anx figure all` should be called without a figure filter).

```bash
# Run all figure steps
anx figure all

# Compile a single standalone TikZ panel (matches filename substring)
anx figure tikz diagram_panel
```
