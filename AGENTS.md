# AGENTS.md

`fmind/.github` provides default community health files for public `fmind/*` repositories. It stays minimal so downstream repositories inherit consistent policies without duplicating boilerplate.

## Principles

- **Full-SHA third-party pins**: Pin every external `uses:` in workflows to a 40-hex commit SHA with a `# vX.Y.Z` comment so `arbitre` passes.
- **Direct upstream actions**: Use `jdx/mise-action` directly instead of maintaining custom wrapper actions or reusable workflows.
- **Generic community health defaults**: Keep root community health files account-wide and concise. Repo-specific scope belongs in each repository's own override.
- **Regenerate locks, never hand-edit**: Update `mise.lock` via `mise lock` after tool pin changes.

## Commands

- **Install hooks**: `mise run install`
- **Format**: `mise run format`
- **Full gate**: `mise run all` (runs `mise lock --check`, `mise tasks validate`, `lefthook validate`, `dprint check`, offline `lychee`, `arbitre`, and `betterleaks`. List all tasks via `mise tasks`)
- **Weekly online audits**: `arbitre --online=strict --strict-exit` (needs `GH_TOKEN`) and online `lychee` (needs `GITHUB_TOKEN`), automated in `.github/workflows/security.yml`.

## Layout

- **`.github/workflows/`**: This repository's `ci.yml` and `security.yml`.
- **`.github/`**: Monthly cooldown-gated `github-actions` Dependabot config (`dependabot.yml`) and strict `arbitre.yaml`.
- **Root Markdown & config**: Inherited defaults (`CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `FUNDING.yml`, `PULL_REQUEST_TEMPLATE.md`, `SECURITY.md`), user docs ([README.md](README.md)), `LICENSE`, and `mise.toml`.

## Gotchas

- **Inherited cross-repo links**: Keep absolute `github.com/fmind/.github` URLs in `CONTRIBUTING.md` because GitHub renders that file inside other repositories where relative paths 404.
