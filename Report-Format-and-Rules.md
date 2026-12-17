# Report Format & Built-in Rules

## Built-in Deterministic Rules

| Rule ID | Severity | Confidence | Description |
|---|---|---|---|
| `CHANGE-001` | `info` | `high` | Summarizes changed files with normalized POSIX paths, Git status, and change source. |
| `IMPACT-001` | `medium` | `medium` | Identifies downstream JS/TS modules statically importing a modified or deleted file (configurable depth `1..3`). |
| `CONFIG-001` | `medium` | `high` | Flags edits to critical project/build/CI manifests (`package.json`, `tsconfig*.json`, `.github/workflows/*`, lockfiles, etc.). |
| `API-001` | `high` | `high` | Detects top-level exported symbols removed compared against the base Git revision. |
| `DOCS-001` | `info` | `low` | Suggests reviewing documentation when source files change without `README` or `docs/` edits. |

Every finding must carry concrete `evidence[]`; findings without evidence are suppressed.

---

## Canonical JSON Contract (`schemaVersion: "1.0"`)

All paths are normalized POSIX `/` repository-relative paths (no host paths, no drive letters, no volatile timestamps). Arrays are canonically sorted for byte-for-byte determinism:

- `schemaVersion`: `"1.0"` (major version validated by `devtrace report --input`; unsupported majors exit `5`)
- `tool`: `{ "name": "DevTrace", "version": "1.0.0" }`
- `analyzers`: `[{ "id": "typescript-javascript", "version": "1.0.0" }]`
- `project`: `{ "root": ".", "name": "<sanitized>", "gitRepository": true|false }`
- `scope`: effective `kind`, `base`, `target`, `include`, `exclude`, `maxFileSizeBytes`, `relationshipDepth`
- `summary`: `{ "changedFiles", "findings", "skippedFiles" }`
- `changes`, `findings`, `skippedFiles`, `warnings`, `limitations`

---

## Sanitized 10-Section Markdown Layout

`devtrace report --format markdown` renders sections in fixed order:
1. Title & generation metadata
2. Project & Scope
3. Executive Summary table (totals & per-severity counts)
4. Changed Files inventory
5. Findings grouped by severity (`HIGH` → `MEDIUM` → `LOW` → `INFO`)
6. Evidence & Affected Paths
7. Recommended Review Actions
8. Skipped Files & Warnings
9. Analysis Limitations
10. Tool & Analyzer Versions
