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

Every config option is populated with a sensible default, with two scaffold
naming mismatches in `article.toml`:

- `tex-main` is ignored by the parser (which falls back to `manuscript.tex`),
  so rename it to `tex_main` before editing if you use a different main `.tex`
  filename.
- The hyphenated `[sizing]` keys (`page-width-mm`, `page-height-mm`, etc.) are
  also ignored; their underscore spellings (`page_width_mm`, `page_height_mm`,
  etc.; see [Configuration](../configuration.md)) deserialize into config, but
  no `anx` CLI command currently uses `[sizing]`, so renaming those keys has no
  effect on CLI behavior.

Before running `anx build compile`, add `manuscript.tex` (`build compile` does
not need Python); before running `anx build rebuild`, also configure a Python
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
