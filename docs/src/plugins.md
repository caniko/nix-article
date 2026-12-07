# Plugin System

<a id="protocol"></a>
<a id="invocation"></a>
<a id="input-json"></a>
<a id="output-json-stdout"></a>

## Convention

Plugins are standalone `anx-plugin-<name>` executables invoked directly with
`--plugin-context '<json>'`, writing a JSON result to stdout and exiting `0` on
success or non-zero on failure. There is no single shared JSON schema enforced
by `anx`, and the `anx` CLI does not yet invoke plugins automatically.

```console
anx-plugin-<name> --plugin-context '<json>'
```

<a id="discovery"></a>

## Configuration

`article.toml` accepts a `[plugins]` section, but `[plugins].enabled` is
currently reserved and not read by the `anx` CLI to activate or dispatch
plugins:

```toml
[plugins]
enabled = ["zenodo", "pandoc"]
```

## Available Plugins

### zenodo

**Binary**: `anx-plugin-zenodo` (Rust)

Archive via the Zenodo API. Input JSON uses `action`, `paths`, and `metadata`:

```json
{
  "action": "string",
  "paths": {},
  "metadata": {}
}
```

Output JSON on stdout reports `{"success": true, ...}` on success and
`{"success": false, "error": "message"}` on failure. For `oauth-login`, parse
only the **last stdout line** as JSON, because progress messages are printed to
stdout before the final JSON result.

| Action             | Description                                                                   |
| ------------------ | ----------------------------------------------------------------------------- |
| `oauth-login`      | OAuth 2.0 authorization-code flow with local browser callback (prints progress to stdout) |
| `deposit-create`   | Create a draft deposition                                                     |
| `reserve-doi`      | Reserve a DOI for the draft                                                   |
| `upload-file`      | Upload a file to the deposition bucket                                        |
| `publish`          | Publish the completed deposition                                              |

Select production (`zenodo.org`) or sandbox (`sandbox.zenodo.org`) via the
`metadata.sandbox` flag.

### pandoc

**Binary**: `anx-plugin-pandoc` (Python)

`export-odt` converts a LaTeX manuscript to ODT, with optional composite figure
injection (`lua_filter`) and bibliography (`bibliography`) inputs. Input JSON
passes top-level fields (rather than `paths`/`metadata`), and stdout JSON
reports `{"status": "ok", ...}` on success or `{"status": "error", ...}` on
failure.

Context fields:

| Field            | Default             | Description                       |
| ---------------- | ------------------- | --------------------------------- |
| `action`         | —                   | Required; `"export-odt"`          |
| `article_dir`    | —                   | Article root directory            |
| `tex_main`       | —                   | Main LaTeX file (relative)        |
| `output`         | —                   | Output ODT filename (relative)   |
| `pandoc_binary`  | `"pandoc"`          | Pandoc executable                 |
| `bibliography`   | `"references.bib"`  | BibTeX file (relative, optional)  |
| `lua_filter`     | —                   | Lua filter for figure injection (optional) |
| `reference_odt`  | —                   | Reference style ODT (relative)    |

## Writing a Plugin

Invoke your executable directly with `--plugin-context <json>`, parse the JSON
context, perform the requested action, write the JSON result to stdout, and
exit 0 on success or non-zero on failure.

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

Name the binary `anx-plugin-my-plugin`, place it on `$PATH`, and invoke it
directly with `--plugin-context '<json>'`.

## Nix Packaging

Plugins are packaged as separate flake outputs (the default bundle excludes
both plugins). To build an optional custom bundle that includes them, combine
the outputs with `symlinkJoin`:

```nix
pkgs.symlinkJoin {
  name = "anx-toolchain";
  paths = [ anx anx-plot figurefit anx-plugin-zenodo anx-plugin-pandoc ];
}
```
