# .github

Default community health files and shared GitHub Actions for [fmind](https://github.com/fmind) repositories. A repository's own community health file takes precedence.

## Community health defaults

Public repositories under `fmind` inherit these files automatically unless they provide a local override:

- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Contributor Covenant 3.0.
- [CONTRIBUTING.md](CONTRIBUTING.md): Default contribution flow and Conventional Commits guide.
- [FUNDING.yml](FUNDING.yml): Sponsor button link.
- [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md): Default pull request checklist.
- [SECURITY.md](SECURITY.md): Private vulnerability reporting and supported versions policy.

## Shared action and reusable workflow

Personal `fmind/*` repositories can reference the composite action and reusable security workflow hosted here instead of duplicating Actions YAML. Pin either by full commit SHA (`@<sha> # vX.Y.Z`) or by exact SemVer tag (`@vX.Y.Z`) when locked in `.github/workflows/actions.lock` via `gh-actions-lock`, using the latest published release tag and its commit SHA:

| Target                                              | Purpose                                                      | Optional inputs                                                                                                                                                       |
| --------------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fmind/.github/actions/setup-mise`                  | Install pinned `mise` and locked tools for one job           | `version` (`2026.12.6`), `tools` (`""`), `cache` (`"true"`, disabled on tags/releases/deployments)                                                                    |
| `fmind/.github/.github/workflows/mise-security.yml` | Run full-history leak, dependency, and online workflow scans | `runs-on`, `mise-version` (inherits `setup-mise`), `timeout-minutes` (`30`), `cache` (`false`), `tools` (`""`), `run-network` (`true`), `run-actions-online` (`true`) |

Minimal CI caller example (`.github/workflows/ci.yml`):

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
permissions: {}
defaults:
  run:
    shell: bash
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}
env:
  UV_LOCKED: "1"
jobs:
  ci:
    name: Validate repository
    runs-on: ubuntu-26.04
    timeout-minutes: 20
    permissions:
      contents: read
    steps:
      - name: Checkout repository
        uses: actions/checkout@<sha> # v7.0.1
        with:
          persist-credentials: false
      - name: Set up mise
        uses: fmind/.github/actions/setup-mise@<sha> # vX.Y.Z
      - name: Run canonical gate
        run: mise run all
      - name: Verify clean tree
        run: git status --short && [ -z "$(git status --porcelain)" ]
```

Minimal weekly security caller example (`.github/workflows/security.yml`):

```yaml
name: Security
on:
  schedule:
    - cron: "17 3 * * 1"
  workflow_dispatch:
permissions: {}
concurrency:
  group: security
  cancel-in-progress: true
jobs:
  scan:
    permissions:
      contents: read
    uses: fmind/.github/.github/workflows/mise-security.yml@<sha> # vX.Y.Z
```

## Development

```bash
mise run install  # install local Git hooks
mise run all      # lint workflows/actions, check formatting, scan secrets, validate tasks
mise run format   # format Markdown, JSON, TOML, and YAML
```

## License

[MIT](LICENSE)
