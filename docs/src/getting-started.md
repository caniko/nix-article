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
cargo install anx
```

Cargo installs `anx`. `anx-plot` (Python), `figurefit`, `latexmk`, and
`lualatex` must be available separately.

### Python (anx-plot library only)

```console
uv add anx-plot
```

Installs `anx_plot`: drawing primitives, sizing, a colour palette, and export helpers.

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

Run the full pipeline:

```console
anx build rebuild
```

1. `anx sizes sync` — generate `fonts.tex` and `figure_sizes.tex` from
   Python sizing constants
2. `anx layout solve` — solve all layout TOMLs with FigureFit
3. `anx figure all` — export matplotlib panels, compile TikZ, assemble composites
4. `anx build compile` — compile the LaTeX manuscript

## Next Steps

- [Concepts](concepts.md): article lifecycle
- [Configuration](configuration.md): `article.toml` schema
- [anx CLI Reference](cli/anx.md): subcommands
