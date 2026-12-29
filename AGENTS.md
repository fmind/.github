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
- **Full offline gate**: `mise run all` (runs locks, tasks, hooks, formatting, spelling, Vale, offline and inherited-link checks, `arbitre`, and `betterleaks`, listed in `mise.toml` or `mise tasks`)
- **Weekly online audit**: `mise run secure` (needs `GH_TOKEN` and `GITHUB_TOKEN`, automated in `.github/workflows/security.yml`)
- **Upgrade pins**: `mise run upgrade`

## Layout

- **`.github/workflows/`**: This repository's `ci.yml` and `security.yml`.
- **`.github/`**: Monthly cooldown-gated `github-actions` Dependabot config (`dependabot.yml`), strict `arbitre.yaml`, and default issue chooser (`ISSUE_TEMPLATE/config.yml`).
- **Root Markdown & config**: Inherited defaults (`CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `FUNDING.yml`, `PULL_REQUEST_TEMPLATE.md`, `SECURITY.md`, `SUPPORT.md`), user docs ([README.md](README.md)), `LICENSE`, and `mise.toml`.

## Gotchas

- **Inherited cross-repo links**: Keep absolute `github.com/fmind/.github` URLs in all inherited Markdown files (`CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `PULL_REQUEST_TEMPLATE.md`, `SECURITY.md`, `SUPPORT.md`) because GitHub renders them inside downstream repositories where relative paths 404 (`mise run check` rejects relative links in those files).
