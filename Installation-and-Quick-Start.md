# Installation & Quick Start

## Prerequisites

- **Node.js `>= 20` LTS** (verified on Node.js 20 and 22 across Linux, macOS, and Windows)
- **Git** (required for `devtrace compare`; optional for `devtrace analyze` which falls back cleanly to snapshot mode in non-Git folders)

---

## Install from GitHub Packages (`v1.0.0`)

1. Point the `@ardenpratamamaskuri404` scope to GitHub Packages:

```bash
echo "@ardenpratamamaskuri404:registry=https://npm.pkg.github.com" >> ~/.npmrc
```

2. Authenticate with a GitHub Personal Access Token (`read:packages`) if required by your environment, then install globally:

```bash
npm install -g @ardenpratamamaskuri404/devtrace@1.0.0
```

3. Verify the installation:

```bash
devtrace --version
# DevTrace 1.0.0
```

---

## Install from Source

```bash
git clone https://github.com/ardenpratamamaskuri404/DevTrace.git
cd DevTrace
npm ci --ignore-scripts
npm run build
npm link
```

---

## Configuration (`devtrace.config.json`)

DevTrace optionally loads a `version: 1` JSON configuration file from the target project root or via `--config <path>`:

```json
{
  "version": 1,
  "include": ["src/**/*.{js,jsx,ts,tsx}"],
  "exclude": ["node_modules/**", "dist/**", "coverage/**"],
  "maxFileSizeBytes": 1048576,
  "analysis": {
    "languages": ["javascript", "typescript"],
    "relationshipDepth": 1
  },
  "report": {
    "format": "terminal"
  }
}
```

### Configuration Precedence (Highest to Lowest)
1. Explicit CLI flags (`--include`, `--exclude`, `--max-file-size`, `--max-depth`, `--format`)
2. Explicit `--config <path>` file
3. Project-root `devtrace.config.json` (if present)
4. Built-in safe defaults

### Hard Security Ceilings
Configuration files are treated as untrusted input. Unknown keys, prototype-pollution keys (`__proto__`, `constructor`, `prototype`), `maxFileSizeBytes > 5242880` (5 MiB), and `relationshipDepth > 3` are rejected with exit code `2`.
