# Contributing

This default guide applies to every public repository of this account that has no `CONTRIBUTING.md` of its own. A repository's own README, AGENTS.md, and policy files take precedence.

These projects are maintained on a best-effort basis by one person, so small, focused changes are the easiest to review and merge. The maintainer decides scope, architecture, and releases.

## Before you start

- **Report a vulnerability privately**: follow the repository's **Security** tab (or the [default security policy](https://github.com/fmind/.github/blob/main/SECURITY.md)) and never open a public issue for it.
- **Search existing issues first** (where Issues are enabled), and include versions, steps to reproduce, and the observed and expected results when opening a new one.
- **Discuss larger changes before coding**: open an issue first for anything larger than a small fix, or open a draft pull request if Issues are disabled.

## Propose a change

1. Fork the repository and create a branch named `<type>/<slug>`, where `<type>` is a [Conventional Commits](https://www.conventionalcommits.org) type, such as `fix/broken-link`.
1. Follow the setup and checks documented in the repository's README or AGENTS.md, and make sure they pass locally.
1. Update the documentation and tests affected by your change.
1. Use a [Conventional Commits](https://www.conventionalcommits.org) pull request title (such as `feat:`, `fix:`, `docs:`, `chore:`) and commit messages.
1. Open a pull request against the default branch (`main`) that explains what changes and why. Pull requests are squash-merged using the pull request title and body.

Keep secrets, tokens, and personal data out of code, commits, issues, and logs.

## Code of conduct

Everyone taking part follows the repository's Code of Conduct, or the [default Code of Conduct](https://github.com/fmind/.github/blob/main/CODE_OF_CONDUCT.md).
