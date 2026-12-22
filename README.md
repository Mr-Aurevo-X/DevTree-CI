# DevTree-CI

**Reusable** GitHub Actions workflows (`workflow_call`) for the Windows apps of the Mr-Aurevo-X account.
They only **verify**: no installer build, no release, no secret.
Releases are still built locally.

This repository must stay **public**: a public repository cannot call a workflow from a private one.

## Workflows

| File | For | Steps |
|---|---|---|
| `.github/workflows/python.yml` | PyInstaller + Inno apps (Hubs, AchievoX, Dashboard…) | gitleaks · ruff · PyInstaller spec (syntax + hard-coded paths) or `.ps1` build script (syntax) · pytest if `tests/test_*.py` |
| `.github/workflows/rust.yml` | Tauri v2 and Rust apps (PixClean, LocalDock, VoidBlob…) | gitleaks · `cargo fmt --check` · `clippy -D warnings` · `cargo test --locked` · `npm test` if present · optional extra pytest |
| `.github/workflows/secrets.yml` | Everything else (PowerShell, Node, Android, web), next to the repository's own job | gitleaks |
| `.github/workflows/syntax.yml` | Repositories of scripts, styles and texts without a test suite | every PowerShell (5.1), Python, JavaScript, shell and JSON file parses |

On Windows, pytest runs under a **standard** account created for the run (`standard-user: true`, the default),
with its own profile (TEMP, APPDATA): the GitHub runner is the built-in Administrator, which skews
the Hubs' ACL and ownership tests.

Rust is pinned to the build machine's version (`rust-toolchain`, 1.96.1): bump it here
after a `rustup update`, otherwise a new clippy lint can break all the apps at once.

The gitleaks job runs on Ubuntu (official binary, SHA-256 verified) and scans the whole history.
The other jobs run on `windows-latest` (free and unlimited for a public repository;
counts double on a private repository).

## Hooking up an app

`.github/workflows/ci.yml` in the app:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
permissions:
  contents: read
jobs:
  ci:
    uses: Mr-Aurevo-X/DevTree-CI/.github/workflows/python.yml@main
    with:
      spec: MonApp.spec            # or build-script: scripts/build.ps1
```

Inputs: see the `workflow_call.inputs` block at the top of each workflow.

Private repository: keep only `workflow_dispatch` (manual launch) to spare the free quota.

## Updating

Apps follow `@main`: a commit here changes the CI of all apps at the next run.
Third-party actions are pinned by SHA; gitleaks by version + SHA-256.
