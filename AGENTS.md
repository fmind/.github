# AGENTS.md

`fmind/.github` provides default community health files for public `fmind/*` repositories.

It stays minimal so downstream repositories inherit consistent policies without duplicating boilerplate, while each repository's own file takes precedence.

## Principles

- **Direct upstream actions**: Use SHA-pinned `jdx/mise-action` directly instead of custom actions or reusable workflows, and serve defaults live from `main` without cutting release tags.
- **Generic community health defaults**: Keep inherited files account-wide and concise. Repository-specific scope belongs in each repository's own override.
- **One owner per surface**: Keep [README.md](README.md) user-facing, [mise.toml](mise.toml) for tasks and pins, and root policy files like [SECURITY.md](SECURITY.md) as account-wide defaults.

## Commands

Run `mise tasks` to list all tasks in [mise.toml](mise.toml).

- **Offline gate**: `mise run all` (runs `check`: locks, tasks, hooks, formatting, spelling, offline and inherited links, `arbitre`, and `betterleaks`).
- **Format & hooks**: `mise run format` formats Markdown, JSON, TOML, and YAML via `dprint`, and `mise run install` installs `lefthook` hooks.
- **Online audit & upgrades**: `mise run secure` audits workflows and links online (needs `GH_TOKEN` and `GITHUB_TOKEN`, weekly in [security.yml](.github/workflows/security.yml)), and `mise run upgrade` bumps `mise.lock`, GitHub Actions SHAs, and `dprint` plugins.

## Layout

- **Inherited defaults**: Root Markdown files (`CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `PULL_REQUEST_TEMPLATE.md`, `SECURITY.md`, `SUPPORT.md`), `FUNDING.yml`, and `.github/ISSUE_TEMPLATE/config.yml`.
- **`.github/`**: Workflows (`workflows/ci.yml`, `workflows/security.yml`) and strict `arbitre.yaml`.
- **Docs & licensing**: User-facing [README.md](README.md) and [LICENSE](LICENSE) (MIT, except CC BY-SA 4.0 for `CODE_OF_CONDUCT.md`).
- **Tooling configs**: `mise.toml`, `mise.lock`, `lefthook.yml`, `dprint.jsonc`, `lychee.toml`, `.typos.toml`, and `.betterleaks.toml`.

## Gotchas

- **Inherited cross-repo links**: Keep absolute `github.com/fmind/.github` URLs in all inherited files (including `.github/ISSUE_TEMPLATE/config.yml`) because GitHub renders them inside downstream repos where relative paths 404 (`mise run check` enforces this on the 5 root Markdown files).
- **Manual `mise` pin in security CI**: `mise run upgrade` does not bump the pinned `jdx/mise-action` `version:` input in [.github/workflows/security.yml](.github/workflows/security.yml), so update it manually alongside `mise.lock`.
