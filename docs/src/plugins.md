# Plugin System

## Convention

Anx finds `anx-plugin-<name>` executables on `$PATH`, passes a JSON context
object via `--plugin-context`, and reads the JSON result from stdout.

## Protocol

### Invocation

```console
anx-plugin-<name> --plugin-context '<json>'
```

### Input JSON

```json
{
  "action": "string",
  "paths": {},
  "metadata": {}
}
```

| Field      | Type     | Description                        |
| ---------- | -------- | ---------------------------------- |
| `action`   | `string` | Operation                          |
| `paths`    | `object` | Relevant file paths for this action |
| `metadata` | `object` | Arbitrary action-specific data     |

### Output JSON (stdout)

On success:

```json
{ "success": true, ... }
```

On failure:

```json
{ "success": false, "error": "message" }
```

Plugins exit 0 on success and non-zero on failure. Anx captures stderr
and reports it on failure.

## Discovery

If a name in `[plugins] enabled` has no matching executable, anx reports the
error and continues.

## Configuration

Enable plugins in `article.toml`:

```toml
[plugins]
enabled = ["zenodo", "pandoc"]
```

## Available Plugins

### zenodo

**Binary**: `anx-plugin-zenodo` (Rust)

Archive via the Zenodo API:

| Action             | Description                              |
| ------------------ | ---------------------------------------- |
| `oauth-login`      | OAuth 2.0 device flow (opens browser)    |
| `deposit-create`   | Create a draft deposition                |
| `reserve-doi`      | Reserve a DOI for the draft              |
| `upload-file`      | Upload a file to the deposition bucket   |
| `publish`          | Publish the completed deposition         |

Select production (`zenodo.org`) or sandbox (`sandbox.zenodo.org`) via the
`metadata.sandbox` flag.

### pandoc

**Binary**: `anx-plugin-pandoc` (Python)

`export-odt` converts a LaTeX manuscript to ODT with composite figure
injection and bibliography support.

Context fields:

| Field            | Default             | Description                       |
| ---------------- | ------------------- | --------------------------------- |
| `article_dir`    | —                   | Article root directory            |
| `tex_main`       | —                   | Main LaTeX file (relative)        |
| `output`         | —                   | Output ODT filename (relative)   |
| `pandoc_binary`  | `"pandoc"`          | Pandoc executable                 |
| `bibliography`   | `"references.bib"`  | BibTeX file (relative)            |
| `lua_filter`     | —                   | Lua filter for figure injection   |
| `reference_odt`  | —                   | Reference style ODT (relative)    |

## Writing a Plugin

Your executable must accept `--plugin-context <json>`, parse the JSON context,
perform the requested action, write the JSON result to stdout, and exit 0
on success or non-zero on failure.

Python example:

```python
#!/usr/bin/env python
import argparse, json, sys

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--plugin-context", required=True)
    args = parser.parse_args()
    ctx = json.loads(args.plugin_context)

    try:
        if ctx["action"] == "my-action":
            result = {"success": True, "message": "done"}
        else:
            result = {"success": False, "error": f"unknown action: {ctx['action']}"}
    except Exception as e:
        result = {"success": False, "error": str(e)}

    json.dump(result, sys.stdout)
    sys.exit(0 if result["success"] else 1)

if __name__ == "__main__":
    main()
```

Name the binary `anx-plugin-my-plugin`, place it on `$PATH`, and add
`"my-plugin"` to `[plugins] enabled`.

## Nix Packaging

Plugins are packaged as separate derivations and combined into the toolchain
with `symlinkJoin`:

```nix
pkgs.symlinkJoin {
  name = "anx-toolchain";
  paths = [ anx anx-plot figurefit anx-plugin-zenodo anx-plugin-pandoc ];
}
```
