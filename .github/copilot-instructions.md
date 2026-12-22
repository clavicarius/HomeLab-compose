# Git branch naming

Every container service added or changed in a Compose stack must define an enabled, working `healthcheck`. Do not disable health checks; stack CI enforces this requirement.

When creating a branch for a pull request targeting `main` or `develop`, use one of these prefixes:
`feature/`, `enhancement/`, `bugfix/`, `hotfix/`, `release/`, `chore/`, or `copilot/` (the latter is reserved for branches created automatically by the Copilot agent).
Use only lowercase letters, numbers, dots, underscores, and hyphens after the prefix
(for example, `feature/add-login-page`). The branch must match:
`^(feature|enhancement|bugfix|hotfix|release|chore|copilot)/[a-z0-9._-]+$`.

Keep this instruction consistent with the shared [`AGENTS.md`](../AGENTS.md).
