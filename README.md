# .github

[![CI](https://github.com/fmind/.github/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/fmind/.github/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-174EA6)](LICENSE)

Default community health files for public [fmind](https://github.com/fmind) repositories. A repository's own file takes precedence.

## Community health defaults

Public repositories under `fmind` inherit these files automatically:

- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Contributor Covenant 3.0.
- [CONTRIBUTING.md](CONTRIBUTING.md): Default contribution flow and Conventional Commits guide.
- [FUNDING.yml](FUNDING.yml): Sponsor button link.
- [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md): Default pull request checklist.
- [SECURITY.md](SECURITY.md): Private vulnerability reporting and supported versions policy.

## Development

```bash
mise run install  # install local Git hooks
mise run all      # lint workflows, check formatting, spelling, and links, scan secrets, validate tasks
mise run format   # format Markdown, JSON, TOML, and YAML
```

## License

[MIT](LICENSE), except [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) (licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)).
