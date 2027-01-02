# .github

[![CI](https://github.com/fmind/.github/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/fmind/.github/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-174EA6)](LICENSE)

Default community health files for public [fmind](https://github.com/fmind) repositories, served live from `main`.

A repository's own file takes precedence over these defaults.

## Community health defaults

Public repositories under `fmind` inherit these files automatically:

- [.github/ISSUE_TEMPLATE/config.yml](.github/ISSUE_TEMPLATE/config.yml): Default issue chooser adding a private security reporting link.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Contributor Covenant 3.0.
- [CONTRIBUTING.md](CONTRIBUTING.md): Default contribution flow and Conventional Commits guide.
- [FUNDING.yml](FUNDING.yml): Sponsor button link.
- [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md): Default pull request checklist.
- [SECURITY.md](SECURITY.md): Private vulnerability reporting and supported versions policy.
- [SUPPORT.md](SUPPORT.md): Default support guidance and issue scope.

## Development

Requires [mise](https://mise.jdx.dev).

| Task               | Purpose                                                              |
| :----------------- | :------------------------------------------------------------------- |
| `mise run install` | Install local Git hooks                                              |
| `mise run all`     | Run offline checks (workflows, formatting, spelling, links, secrets) |
| `mise run format`  | Format Markdown, JSON, TOML, and YAML                                |
| `mise run secure`  | Audit mise locks, workflows, and links online                        |
| `mise run upgrade` | Upgrade mise tools, GitHub Actions SHAs, and dprint plugins          |

## Security

Report vulnerabilities privately via the [security policy](https://github.com/fmind/.github/security/policy).

## License

[MIT](LICENSE) © Médéric Hurier (Fmind), except [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) (licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)).
