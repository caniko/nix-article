# Getting Started

## Installation

### Nix Flake (recommended)

```console
nix develop github:caniko/nix-article
```

One shell supplies `anx`, `anx-plot`, `figurefit`, `latexmk`, `inkscape`, and all
Python/LaTeX dependencies.

For an existing article’s `flake.nix`:

```nix
{
  inputs = {
    nix-article.url = "github:caniko/nix-article";
  };

  outputs = { nix-article, ... }: {
    devShells.x86_64-linux.default =
      nix-article.lib.x86_64-linux.mkArticleDevShell { };
  };
}
```

### Cargo

```console
cargo install --locked --path .
```

Installs `anx` from a local checkout (not yet published on crates.io).
`anx-plot` (Python), `figurefit`, `latexmk`, and `lualatex` must be available
separately.

### Python (anx-plot library only)

On platforms without a prebuilt `pycairo` wheel, install a C compiler,
`pkg-config`, and Cairo development headers first:

```console
uv add /path/to/nix-article
```

Adds `anx_plot` from a local source checkout to the consuming Python project (not yet
published on PyPI): drawing primitives, sizing, a colour palette, and export
helpers.

## Quick Start

Scaffold an article:

```console
anx init my-article
cd my-article
```

Generated tree:

```
my-article/
  article.toml         # Project configuration
  figures.toml         # Figure registry
  figures/
    layouts/            # FigureFit layout specs
    panels/             # Generated panel SVGs/PNGs
```

Before running a rebuild, create or copy `manuscript.tex` (not created by
`anx init`) and set up a Python environment that can import `anx_plot`. A fresh
`anx init` scaffold has no `pyproject.toml`, so either initialize one and add
`anx_plot` (on platforms without a prebuilt `pycairo` wheel, ensure a C
compiler, `pkg-config`, and Cairo development headers are installed first):

```console
uv init --bare --python 3.13
uv add /path/to/nix-article
```

and set `[tools].python` in `article.toml` (for example `python = ".venv/bin/python"`),
or point `[tools].python` directly at an interpreter that already imports `anx_plot`.

Run the full pipeline (on a report-free `[figures].layouts` directory—default
`figures/layouts/`—because `anx build rebuild` invokes the unfiltered
`anx layout solve`, so if `*_report.toml` files already exist from an earlier
solve, run the four stages below manually, replacing only step 2 with
`anx layout solve <name>` for each layout spec):

```console
anx build rebuild
```

1. `anx sizes sync` — generate `fonts.tex` and `figure_sizes.tex` from
   Python sizing constants
2. `anx layout solve` — solve all layout TOMLs with FigureFit
3. `anx figure all` — attempt every `.tex` file in `[figures].layouts`
   (including `*_layout.tex` fragments) into `[figures].panels` via LuaLaTeX
   (nonzero LuaLaTeX exits warn and exit `0` without guaranteeing an up-to-date
   PDF; failure to launch `lualatex` is fatal) and invoke the `panels` and
   `composites` steps (both `panels` and `composites` are currently
   placeholders; call `anx_plot.layout.export_panels` directly for panel export)
4. `anx build compile` — compile the LaTeX manuscript

## Next Steps

- [Concepts](concepts.md): article lifecycle
- [Configuration](configuration.md): `article.toml` schema
- [anx CLI Reference](cli/anx.md): subcommands
