# `anx build` — LaTeX compilation

## `anx build compile`

Incremental LaTeX compilation via `latexmk`.

Runs `latexmk` with the project's primary `.tex` file, automatically
resolving bibliography, cross-references, and index passes. Only
recompiles what has changed since the last run.

## `anx build rebuild`

Reruns the four pipeline stages in order (does not clean existing outputs or
force LaTeX recompilation—step 4 runs the normal incremental `latexmk`
invocation; requires a report-free `[figures].layouts` directory, which
defaults to `figures/layouts/`, because step 2 invokes the unfiltered
`anx layout solve` which fails on existing `*_report.toml` files; if reports
already exist, run the four stages manually, replacing step 2 with
`anx layout solve <name>` for each layout spec):

1. **`anx sizes sync`** — regenerate font and figure-size TeX files
2. **`anx layout solve`** — solve all figure layouts
3. **`anx figure all`** — attempt every `.tex` file in `[figures].layouts` (including `*_layout.tex` fragments) into `[figures].panels` via LuaLaTeX (nonzero LuaLaTeX exits warn and exit `0` without guaranteeing an up-to-date PDF; failure to launch `lualatex` is fatal) and invoke the placeholder `panels` and `composites` steps
4. **`anx build compile`** — final LaTeX compilation

```bash
# Incremental compile
anx build compile

# Rerun the pipeline
anx build rebuild
```

Use `compile` during active writing and `rebuild` when layout or figure
definitions have changed.
