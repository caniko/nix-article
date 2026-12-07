# `anx figure` — Figure generation and assembly

## `anx figure panels [figure]`

Currently a placeholder: its Python handler only prints the forwarded arguments,
rejects the forwarded figure filter (`--figure`), and does not import registry
modules or export files. Call `anx_plot.layout.export_panels()` directly to
export matplotlib panels.

## `anx figure tikz [figure]`

Compile TikZ `.tex` files with LuaLaTeX (without SVG conversion).

## `anx figure composites [figure]`

Currently a placeholder: its Python handler only prints the forwarded arguments,
rejects the forwarded figure filter (`--figure`), and does not assemble
composite figures.

## `anx figure all [figure]`

Run the three figure steps in sequence:

1. `panels` — placeholder (does not export panels)
2. `tikz` — compile TikZ `.tex` files with LuaLaTeX
3. `composites` — placeholder (does not assemble composites)

### Optional figure argument

An optional `figure` name is accepted by `anx figure tikz`; `panels` and
`composites` currently reject forwarded figure filters (so `anx figure all`
should be called without a figure filter).

```bash
# Run all figure steps
anx figure all

# Compile TikZ for a single figure
anx figure tikz CF04
```
