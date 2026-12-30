# AGENTS.md

`fmind/.github` provides default community health files for public `fmind/*` repositories.

It stays minimal so downstream repositories inherit consistent policies without duplicating boilerplate, while each repository's own file takes precedence.

## Principles

- **Full-SHA third-party pins**: Pin every external `uses:` in workflows to a 40-hex commit SHA with a `# vX.Y.Z` comment so `arbitre` passes.
- **Direct upstream actions**: Use `jdx/mise-action` directly instead of maintaining custom wrapper actions or reusable workflows, and serve defaults live from `main` without cutting new release tags.
- **Generic community health defaults**: Keep inherited files account-wide and concise. Repository-specific scope belongs in each repository's own override.
- **Public repo, zero secrets**: Never commit secrets, tokens, or private data. Working-tree and full-history `betterleaks` scans enforce this.
- **Regenerate locks only**: Never hand-edit `mise.lock`. Run `mise lock` after tool pin changes to keep multi-platform checksums in sync.
- **One owner for docs**: Keep [README.md](README.md) user-facing, `mise.toml` for tasks and pins, and root policy files like [SECURITY.md](SECURITY.md) as account-wide defaults.

## Commands

- **Full offline gate**: `mise run all` (runs `check`: locks, tasks, hooks, formatting, spelling, Vale, offline and inherited links, `arbitre`, and `betterleaks`). List tasks via `mise tasks`.
- **Format sources**: `mise run format` (formats JSON, Markdown, TOML, and YAML via `dprint`).
- **Install hooks**: `mise run install` (installs `lefthook` pre-commit and pre-push hooks).
- **Weekly online audit**: `mise run secure` (needs `GH_TOKEN` and `GITHUB_TOKEN`), automated in [.github/workflows/security.yml](.github/workflows/security.yml).
- **Upgrade pins**: `mise run upgrade` (updates GitHub Actions SHAs and `dprint` plugins).

## Layout

- **Inherited defaults**: Root Markdown files (`CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `PULL_REQUEST_TEMPLATE.md`, `SECURITY.md`, `SUPPORT.md`), `FUNDING.yml`, and `.github/ISSUE_TEMPLATE/config.yml`.
- **`.github/`**: Workflows (`workflows/ci.yml`, `workflows/security.yml`), monthly cooldown-gated `dependabot.yml`, and strict `arbitre.yaml`.
- **Docs & licensing**: User-facing [README.md](README.md) and [LICENSE](LICENSE) (MIT, except CC BY-SA 4.0 for `CODE_OF_CONDUCT.md`).
- **Tooling configs**: `mise.toml`, `mise.lock`, `lefthook.yml`, `dprint.jsonc`, `.vale.ini`, `.typos.toml`, and `.betterleaks.toml`.

## Gotchas

- **Inherited cross-repo links**: Keep absolute `github.com/fmind/.github` URLs in inherited community health files because GitHub renders them inside downstream repos where relative paths 404 (`mise run check` rejects relative links in the 5 root Markdown files).
