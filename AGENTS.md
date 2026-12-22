# AGENTS.md

`fmind/.github` provides default community health files for public `fmind/*` repositories and shared GitHub Actions for `mise`-based CI and security scans. It stays minimal so downstream repositories inherit consistent policies and supply-chain defaults without duplicating boilerplate.

## Principles

- **Full-SHA third-party pins**: Pin every external `uses:` inside `actions/` and reusable workflows to a 40-hex commit SHA with a `# vX.Y.Z` comment so callers with `sha_pinning_required` and `arbitre` v3 both pass.
- **Single source for mise setup**: Keep `jdx/mise-action` pinning, `mise` floor/cooldown defaults, `MISE_LOCKED=1`, `--locked`, and cache-key/fail-closed rules exclusively in [actions/setup-mise/action.yml](actions/setup-mise/action.yml); workflows in this repository compose it via `$/actions/setup-mise`.
- **Immutable release tags**: Never re-point published `v*` tags; ship updates as a new SemVer tag and GitHub Release so downstream lockfiles and SHAs stay reproducible.
- **Generic community health defaults**: Keep root community health files account-wide and concise; repo-specific scope belongs in each repository's own override.
- **Regenerate locks, never hand-edit**: Update `mise.lock` via `mise lock` after tool pin changes.

## Commands

- **Install hooks**: `mise run install`
- **Format**: `mise run format`
- **Full gate**: `mise run all` (runs `arbitre`, `dprint check`, `betterleaks`, `mise tasks validate`, `mise lock --check`, and `lefthook validate`; list all via `mise tasks`)
- **Online audit**: `mise run check:actions:online` (needs `GH_TOKEN`; weekly in `security.yml`)

## Layout

- **`actions/setup-mise/`**: Shared composite action installing `mise` (floating on `min_version` + `minimum_release_age` unless overridden) and locked tools with lockfile-only cache keying.
- **`.github/workflows/`**: Reusable weekly security workflow (`mise-security.yml`) and this repository's self-dogfooding `ci.yml` and `security.yml`.
- **`.github/`**: Security-only Dependabot config (`dependabot.yml`) and strict `arbitre.yaml`.
- **Root Markdown & config**: Inherited defaults (`CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `FUNDING.yml`, `PULL_REQUEST_TEMPLATE.md`, `SECURITY.md`), user docs ([README.md](README.md)), `LICENSE`, and `mise.toml`.

## Gotchas

- **Cross-repo local paths**: Never replace `$/actions/setup-mise` with `./actions/setup-mise` inside reusable workflows; `./` resolves inside the caller's checkout and fails cross-repo.
- **Inherited cross-repo links**: Keep absolute `github.com/fmind/.github` URLs in `CONTRIBUTING.md` because GitHub renders that file inside other repositories where relative paths 404.
- **Dependabot composite coverage**: Disabling `dependabot-missing-actions-update` for security-only Dependabot also silences missing action paths, so keep `directories: ["/", "/actions/**/*"]` updated whenever adding actions.
