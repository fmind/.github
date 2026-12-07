# Contributing

This default guide applies to every public repository of this account that has no `CONTRIBUTING.md` of its own. A repository's own README, AGENTS.md, and contributing guide take precedence.

These projects are maintained on a best-effort basis by one person, so small, focused changes are the easiest to review and merge. The maintainer decides scope, architecture, and releases.

## Before you start

- **Report a vulnerability privately**: follow the [security policy](https://github.com/fmind/.github/blob/main/SECURITY.md); never open a public issue for it.
- **Open an issue first** for anything larger than a small fix, so we can agree on the approach before you spend time on it.
- **Search existing issues** before opening a new one, and include versions, steps to reproduce, and the observed and expected results.

## Propose a change

1. Fork the repository and create a branch named `<type>/<slug>`, where `<type>` is a [Conventional Commits](https://www.conventionalcommits.org) type, such as `fix/broken-link`.
1. Follow the setup and checks documented in the repository's README or AGENTS.md, and make sure they pass locally.
1. Update the documentation and tests affected by your change.
1. Write Conventional Commit messages (`feat:`, `fix:`, `docs:`, `chore:`).
1. Open a pull request against `main` that explains what changes and why. Pull requests are squash-merged.

Keep secrets, tokens, and personal data out of code, commits, issues, and logs.

## Code of conduct

Everyone taking part follows the [Code of Conduct](https://github.com/fmind/.github/blob/main/CODE_OF_CONDUCT.md).
