# GitHub defaults

Shared issue forms, pull request template, and security policy for altaywtf repositories.

## Dependency updates

Repositories opt in with `renovate.json`:

```json
{
  "extends": ["github>altaywtf/.github:renovate-config"]
}
```

The [personal preset](renovate-config.json) extends
[uinaf's policy](https://github.com/uinaf/.github#renovate) and holds personal
overrides. A repository gets updates only after it adds `renovate.json`: the
Renovate app opens no onboarding pull requests. Forks are skipped.
