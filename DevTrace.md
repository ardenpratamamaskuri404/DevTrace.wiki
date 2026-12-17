<p align="center">
  <img src="https://raw.githubusercontent.com/ardenpratamamaskuri404/DevTrace/main/assets/DevTrace-logo.png" alt="DevTrace — Understand Changes. Predict Impact." width="460" />
</p>

# DevTrace (`v1.0.0` Stable)

**Understand Changes. Predict Impact.**

**DevTrace** is an open-source, **local-first**, **offline-by-default**, **read-only** CLI tool for JavaScript and TypeScript repositories. It inspects Git changes, traces static module dependencies, evaluates deterministic evidence-backed rules, and generates sanitized terminal, JSON (`schemaVersion: "1.0"`), and 10-section Markdown review reports.

> **Latest Stable Release:** [`v1.0.0`](https://github.com/ardenpratamamaskuri404/DevTrace/releases/tag/v1.0.0) · **Package:** [`@ardenpratamamaskuri404/devtrace`](https://github.com/ardenpratamamaskuri404/DevTrace/pkgs/npm/devtrace) · **Runtime:** Node.js `>= 20` LTS

---

## Core Design Principles

1. **Security First:** Zero outbound network calls, zero execution of target repository scripts or Git hooks, non-overridable `.env`/key/certificate denylist, symlink/junction containment, and atomic safe file writes.
2. **Deterministic Output:** Identical inputs produce byte-for-byte identical JSON and Markdown across Windows, macOS, and Linux.
3. **Evidence-Backed & Conservative:** Every finding cites concrete file paths, line numbers, symbols, and rule IDs—and transparently documents static analysis limitations instead of claiming runtime certainty.
4. **Read-Only by Default:** Never mutates repository source files, `.git/`, or staging areas.

---

## Quick Start

```bash
# Install from GitHub Packages
echo "@ardenpratamamaskuri404:registry=https://npm.pkg.github.com" >> ~/.npmrc
npm install -g @ardenpratamamaskuri404/devtrace@1.0.0

# Verify version
devtrace --version

# Inspect working-tree changes in the current project
devtrace analyze .

# Compare two Git references and enforce CI threshold
devtrace compare --base main --target HEAD --fail-on high

# Generate a sanitized 10-section Markdown report
devtrace report . --format markdown --output ./devtrace-report.md
```

---

## Wiki Navigation

- **[Home](Home)** — Wiki overview and release links
- **[Installation & Quick Start](Installation-and-Quick-Start)** — Installing via GitHub Packages, tarball, or source + `devtrace.config.json` setup
- **[CLI Reference](CLI-Reference)** — Complete flags, examples, and exit codes for `analyze`, `compare`, and `report`
- **[Report Format & Rules](Report-Format-and-Rules)** — `schemaVersion: "1.0"` JSON contract, 10-section Markdown layout, and built-in rules (`CHANGE-001`..`DOCS-001`)
- **[Security & Privacy](Security-and-Privacy)** — Threat model, Git/filesystem/parser safeguards, secret redaction, and offline guarantees

---

## Repository Specifications

- [CLI Specification](https://github.com/ardenpratamamaskuri404/DevTrace/blob/main/docs/specs/CLI-SPECIFICATION.md)
- [Report Format Specification](https://github.com/ardenpratamamaskuri404/DevTrace/blob/main/docs/specs/REPORT-FORMAT.md)
- [Supported JS/TS Syntax & Limitations](https://github.com/ardenpratamamaskuri404/DevTrace/blob/main/docs/specs/SUPPORTED-SYNTAX.md)
- [Architecture Overview](https://github.com/ardenpratamamaskuri404/DevTrace/blob/main/docs/architecture/ARCHITECTURE.md)
- [Roadmap](https://github.com/ardenpratamamaskuri404/DevTrace/blob/main/docs/product/ROADMAP.md) · [Changelog](https://github.com/ardenpratamamaskuri404/DevTrace/blob/main/CHANGELOG.md)
