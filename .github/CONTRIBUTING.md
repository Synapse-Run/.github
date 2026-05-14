# Contributing to Synapse-Run projects

This is the org-wide default. Individual projects (e.g. [`synapse-run/cell`](https://github.com/Synapse-Run/cell/blob/main/CONTRIBUTING.md)) may publish their own `CONTRIBUTING.md` with project-specific rules.

## The short version

1. Every project uses **[Conventional Commits](https://www.conventionalcommits.org/)**. Prefix your commit messages with `feat:`, `fix:`, `docs:`, `tests:`, `bench:`, `chore:`, `refactor:`, or `sdk:`.
2. Every change comes through a **Pull Request**. Direct pushes to `main` are blocked.
3. Run the **CI checks locally** before pushing — the workflow files in `.github/workflows/` document exactly what runs.
4. **Sign off** your commits with `git commit -s` if the project's `CONTRIBUTING.md` requires it (DCO).
5. **No live API keys** in code. Use environment variables; see each project's `.env.example`.

## Reporting issues

| Issue type | Where |
|------------|-------|
| Bug | Issue on the affected repo |
| Feature request | Issue on the affected repo (mark as `enhancement`) |
| Question / discussion | GitHub Discussions on the affected repo |
| Security vulnerability | **Private** vulnerability reporting; see [SECURITY.md](SECURITY.md). Do NOT file public issues. |
| Trademark / commercial license / sales | Email the addresses listed at [synapserun.dev](https://synapserun.dev) |

## License of contributions

By contributing to a Synapse-Run project, you agree your contribution is licensed under the project's stated license (typically Apache 2.0 for core and AGPL-3.0 for premium components). If a project requires a CLA, it will be linked from the project's `CONTRIBUTING.md`.

## Conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
