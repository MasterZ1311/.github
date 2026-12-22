# Contributing

Thanks for taking the time to contribute. Every bug report, documentation fix, and pull request helps make these projects stronger.

## Code of Conduct

By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Getting Started (Local Setup)

1. **Fork and clone** the target repository:
   ```bash
   git clone https://github.com/<your-username>/<repo>.git
   cd <repo>
   git remote add upstream https://github.com/MasterZ1311/<repo>.git
   ```
2. **Check the repo's `README.md`** for runtime versions, environment variables (copy `.env.example` to `.env` if provided — never commit real secrets), and dependency installation commands.
3. **Verify baseline tests/builds pass** before making edits so you know what already works locally.

## Branch & PR Workflow

1. Create a branch from the default branch (`main` or the repo's configured default):
   ```bash
   git checkout -b feat/short-description
   ```
   Use prefixes that match your change type: `feat/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/`.
2. Keep changes focused and atomic — one logical change per pull request.
3. Write or update tests for behavior changes and update documentation when public APIs, CLI flags, or setup steps change.
4. Run the project's linters, type-checkers, and test suite locally before pushing.
5. Open a Pull Request using the PR template and link any related issue (e.g. `Closes #12`).
6. Keep your branch up to date with upstream (`git fetch upstream && git rebase upstream/main`) and address review feedback cleanly.

## Commit Messages (Conventional Commits)

Follow [Conventional Commits v1.0.0](https://www.conventionalcommits.org/):

```text
<type>(<optional-scope>): <short imperative summary>
```

Common types:
- `feat`: new feature or capability
- `fix`: bug fix
- `docs`: documentation-only changes
- `refactor`: code change that neither fixes a bug nor adds a feature
- `perf`: performance improvement
- `test`: adding or updating tests
- `chore`: build, tooling, dependencies, or CI maintenance
- `security`: security hardening or vulnerability fix

Examples:
- `feat(auth): support OIDC token refresh`
- `fix(cli): handle missing config file gracefully`
- `docs: clarify local setup steps in README`

## Security Issues

Please **do not** open public issues or PRs for security vulnerabilities. Follow [SECURITY.md](SECURITY.md) instead.
