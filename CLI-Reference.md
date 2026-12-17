# CLI Reference

General syntax:

```text
devtrace <command> [path] [options]
```

## Global Flags

| Flag | Description |
|---|---|
| `-h, --help` | Show branded command help and exit `0` |
| `-V, --version` | Print `DevTrace 1.0.0` and exit `0` |
| `--no-color` | Disable ANSI colors (also respects `NO_COLOR` and non-TTY piping) |
| `--json` | Alias for `--format json` (rejected if combined with non-json `--format`) |
| `--quiet` | Suppress banner and informational stderr messages |
| `--verbose` | Emit sanitized diagnostic details to stderr |
| `--config <path>` | Load an explicit `devtrace.config.json` file |
| `--force` | Allow overwriting an existing `--output` file (never bypasses symlink/`.git/` guards) |

---

## `devtrace analyze [path]`

Analyzes working-tree changes against `HEAD` (or `--base <ref>`), or falls back to snapshot discovery in non-Git directories.

```bash
devtrace analyze .
devtrace analyze . --base main --fail-on high
devtrace analyze . --json --output ./analysis.json
devtrace analyze . --max-depth 2 --include "src/**/*.ts"
```

---

## `devtrace compare [path]`

Git-required comparison supporting ref-to-ref ranges, staged index changes, or working-tree changes (defaults to `HEAD` vs working tree).

```bash
devtrace compare
devtrace compare --staged
devtrace compare --base main --target HEAD
devtrace compare --base v1.0.0 --target feature/checkout --format markdown --output ./diff.md
```

> `--target`, `--working-tree`, and `--staged` are mutually exclusive (exit code `2`). Running on a non-Git directory or repo without a valid base commit returns exit code `3`.

---

## `devtrace report [path]`

Renders a deterministic `markdown` (default) or `json` report either from a fresh analysis or from a saved DevTrace JSON artifact (`--input`).

```bash
devtrace report . --format markdown --output ./report.md
devtrace report --input ./analysis.json --format markdown --title "Release Review"
devtrace report --input ./analysis.json --format json --output ./normalized.json --force
```

---

## Exit Codes

| Code | Meaning |
|---|---|
| `0` | Success; no `--fail-on` threshold met |
| `1` | Findings met or exceeded `--fail-on <low\|medium\|high>` |
| `2` | Invalid CLI arguments, mutually exclusive flags, or invalid config |
| `3` | Repository, path containment, or Git availability/ref error |
| `4` | Unexpected internal analysis error |
| `5` | Report `--input` validation error or `--output` file write failure |
| `130` | Interrupted by user (`SIGINT` / `SIGTERM`) |
