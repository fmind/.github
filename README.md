# .github

Default community health files for public [fmind](https://github.com/fmind) repositories. A repository's own community health file takes precedence.

## Community health defaults

Public repositories under `fmind` inherit these files automatically unless they provide a local override:

- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Contributor Covenant 3.0.
- [CONTRIBUTING.md](CONTRIBUTING.md): Default contribution flow and Conventional Commits guide.
- [FUNDING.yml](FUNDING.yml): Sponsor button link.
- [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md): Default pull request checklist.
- [SECURITY.md](SECURITY.md): Private vulnerability reporting and supported versions policy.

## CI workflows

The former `setup-mise` composite action and `mise-security.yml` reusable workflow have been retired in favor of calling upstream `jdx/mise-action` directly with explicit `min_version`, `minimum_release_age`, `install_args: --locked`, and cache settings in each repository.

## Development

```bash
mise run install  # install local Git hooks
mise run all      # lint workflows, check formatting, scan secrets, validate tasks
mise run format   # format Markdown, JSON, TOML, and YAML
```

## License

[MIT](LICENSE)
