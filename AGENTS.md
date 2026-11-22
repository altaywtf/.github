# GitHub defaults

Shared templates for altaywtf repositories. Keep them applicable to every
personal project.

- After a Renovate config edit, run
  `npx --yes --package renovate -- renovate-config-validator`.
- After a workflow edit, run `actionlint` and
  `zizmor --offline .github/workflows`.
- [uinaf/.github](https://github.com/uinaf/.github#renovate) owns the shared
  Renovate policy; `renovate-config.json` holds personal overrides.
- Automerge requires enforced required checks on the target repository.
