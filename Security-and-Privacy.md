# Security & Privacy Model

Security is **Priority #1** in DevTrace `v1.0.0`.

## 1. Offline & Read-Only Core
- Zero network imports (`node:http`, `node:https`, `node:net`, `node:tls`, `node:dns`, `fetch`) anywhere in `src/`.
- Never executes target repository code, `package.json` lifecycle scripts, or JavaScript configuration files.
- Never mutates repository working tree, staging index, or `.git/`.

## 2. Hardened Git Execution
- Invokes `git` strictly via `spawn` with argument arrays and `shell: false`.
- Validates Git refs against flag injection (rejects `-`-prefixed refs and control chars) and separates arguments with `--end-of-options` and `--`.
- Neutralizes untrusted repository hooks/drivers via `--no-ext-diff`, `--no-textconv`, `-c core.fsmonitor=false`, `-c diff.external=`, `-c protocol.ext.allow=never`, `GIT_TERMINAL_PROMPT=0`, and `GIT_OPTIONAL_LOCKS=0`.
- Enforces timeouts, output `maxBuffer` limits, and `AbortSignal` termination.

## 3. Filesystem Containment & Hard Secret Denylist
- Canonicalizes project root (`realpath`) and verifies `lstat` before every read to block symlink and Windows junction escapes.
- Blocks Windows OS-reserved device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1–COM9`, `LPT1–LPT9`).
- **Non-overridable secret denylist:** Never reads contents of `.env`, `.env.*`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.jks`, `id_rsa*`, `id_ed25519*`, `id_ecdsa*`, `.npmrc`, `.pypirc`, `.netrc`, `credentials*.json`, or `*secret*.json`—even if matched by `--include` or `devtrace.config.json`.

## 4. Untrusted Input, Sanitization & Safe Writes
- Parses JSON (`devtrace.config.json` and `report --input`) iteratively with byte-size and nesting-depth caps, rejecting `__proto__`, `constructor`, and `prototype`.
- Strips ANSI/control escapes **before** redacting tokens, JWTs, `Bearer` headers, PEM key blocks, and `user:pass@` URLs so escape sequences cannot bypass secret detection.
- Escapes HTML and Markdown payloads in all Markdown report fields.
- Writes `--output` files atomically (`wx` / temp file + `rename`), requires `--force` to overwrite, and refuses writing through symlinks/junctions or inside `.git/` even when `--force` is passed.
