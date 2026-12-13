# GitHub defaults

[Issue forms](.github/ISSUE_TEMPLATE/), [pull request template](PULL_REQUEST_TEMPLATE.md)
and [security policy](SECURITY.md) for altaywtf repositories.

## Dependency updates

To enable Renovate, add this `renovate.json` to the repository root:

```json
{
  "extends": ["github>altaywtf/.github:renovate-config"]
}
```

The [preset](renovate-config.json) inherits [uinaf’s policy](https://github.com/uinaf/.github#renovate).
Renovate skips forks and doesn’t open onboarding pull requests.
