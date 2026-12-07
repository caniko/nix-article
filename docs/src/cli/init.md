# `anx init` — Scaffold a new article project

## Usage

```bash
anx init [dir]
```

Creates a new nix-article project in `dir` (defaults to the current
directory).

## What it creates

```
dir/
├── article.toml          # Article metadata and build config
├── figures.toml          # Figure registry
└── figures/
    ├── layouts/          # TOML layout specs for FigureFit
    └── panels/           # Matplotlib panel scripts
```

## Defaults

Every config option is populated with a sensible default, except that the
current `anx init` scaffold writes `tex-main` and hyphenated sizing keys that
the `article.toml` parser ignores—replace them with the underscore spellings
(`tex_main`, `line_width_mm`, `text_height_mm`, etc.; see
[Configuration](../configuration.md)) before editing. Before running
`anx build compile`, add `manuscript.tex` (`build compile` does not need
Python); before running `anx build rebuild`, also configure a Python
environment with `anx_plot` as shown in
[Getting Started](../getting-started.md#quick-start), then edit `article.toml`
and `figures.toml` to match your content.

## Idempotency

`anx init` will **not** overwrite existing files. If `article.toml`
already exists, it is left untouched. Only missing files are created.

## Examples

Scaffold in the current directory:

```bash
anx init
```

Scaffold in a named directory:

```bash
anx init my-paper
```
