# .github

Default community health files and shared GitHub Actions for the repositories of [fmind](https://github.com/fmind). A repository's own community health file takes precedence.

## Reusable workflows and actions

Personal `fmind/*` repositories can call the SHA-pinned workflows and composite action hosted here instead of duplicating Actions YAML across repositories (replace `<sha>` with the latest verified commit on `main`):

- **Composite action**: `uses: fmind/.github/actions/setup-mise@<sha> # v1.1.0` (optional `version`, `tools`, and `cache` inputs).
- **CI gate**: `uses: fmind/.github/.github/workflows/mise-ci.yml@<sha> # v1.1.0` (runs `mise run install`, `mise run all`, and verifies a clean tree; optional `mise-version` override).
- **Weekly security scan**: `uses: fmind/.github/.github/workflows/mise-security.yml@<sha> # v1.1.0` (runs `check:leaks:full`, `check:network`, and `check:actions:online`; optional `mise-version` override).

Minimal caller example (`.github/workflows/ci.yml`):

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
permissions: {}
jobs:
  ci:
    permissions:
      contents: read
    uses: fmind/.github/.github/workflows/mise-ci.yml@<sha> # v1.1.0
```
