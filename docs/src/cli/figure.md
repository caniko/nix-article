# `anx figure` — Figure generation and assembly

<a id="anx-figure-panels-figure"></a>
## `anx figure panels`

Currently a placeholder: its Python handler only prints the forwarded arguments,
rejects the forwarded figure filter (`--figure`), and does not import registry
modules or export files. Call `anx_plot.layout.export_panels()` directly to
export matplotlib panels.

## `anx figure tikz [figure]`

Compile standalone TikZ `.tex` files from `[figures].layouts` into
`[figures].panels` with LuaLaTeX (without SVG conversion). Without a `figure`
filter, `anx figure tikz` (as well as `anx figure all` and `anx build rebuild`)
attempts **every** `.tex` file in `[figures].layouts`, including FigureFit
`*_layout.tex` include fragments. The optional `figure` argument filters by filename stem or substring **without
`.tex`** (the CLI appends `.tex` to the glob, so passing `diagram_panel.tex`
silently matches nothing; pass a unique stem or substring such as
`diagram_panel` rather than a FigureFit prefix whose `*_layout.tex` is not a
standalone document). A nonzero LuaLaTeX
exit emits a warning and still returns exit status `0`, so exit `0` does not
establish a successful compilation and any PDF in `[figures].panels` may be
missing, stale, or incomplete; failing to launch `lualatex` itself is fatal.

<a id="anx-figure-composites-figure"></a>
## `anx figure composites`

Currently a placeholder: its Python handler only prints the forwarded arguments,
rejects the forwarded figure filter (`--figure`), and does not assemble
composite figures.

<a id="anx-figure-all-figure"></a>
## `anx figure all`

Run the three figure steps in sequence:

1. `panels` — placeholder (does not export panels)
2. `tikz` — compile every `.tex` file in `[figures].layouts` (including
   `*_layout.tex` fragments) into `[figures].panels` with LuaLaTeX (nonzero
   LuaLaTeX exits only warn and return `0`, leaving PDFs potentially missing,
   stale, or incomplete; failing to launch `lualatex` is fatal)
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
