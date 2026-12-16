# Contributing

Thanks for helping to improve the Umbraco Slack Health Check Notification package.

## Development environment

The package multi-targets `net10.0` (Umbraco 17 and 18) and `net11.0` (Umbraco 19), so you need both the .NET 10 and .NET 11 SDKs installed. Package versions are managed centrally in `Directory.Packages.props`.

## Branching & Release Strategy

This project uses [semantic-release](https://semantic-release.gitbook.io/) for automated versioning and publishing based on conventional commits.

### Branch Structure

| Branch Pattern | Prerelease Tag | Version Example | Purpose |
|---------------|----------------|-----------------|---------|
| `release/v5` | None | `5.1.0` | Stable production releases |
| `beta/v5` | `beta` | `5.1.0-beta.1` | Beta testing releases |
| `develop/v5` | `alpha` | `5.1.0-alpha.1` | Integration branch for next release |
| `feature/v5/**` | `feature.alpha` | `5.1.0-feature.alpha.1` | New features in development |
| `hotfix/v5/**` | `hotfix.alpha` | `5.1.0-hotfix.alpha.1` | Bug fixes for next release |

### Commit Convention

Use [Conventional Commits](https://www.conventionalcommits.org/) format for all commits:

```
<type>: <description>

[optional body]

[optional footer]
```

**Common types:**
- `feat:` - New feature (triggers **minor** version bump)
- `fix:` - Bug fix (triggers **patch** version bump)
- `docs:` - Documentation only changes
- `refactor:` - Code refactoring without behavior changes
- `perf:` - Performance improvements
- `test:` - Adding or updating tests
- `ci:` - CI/CD pipeline changes
- `chore:` - Maintenance tasks

**Breaking changes:** Add `BREAKING CHANGE:` in the commit footer or `!` after type (triggers **major** version bump)

**Examples:**
```bash
feat: add support for multiple Slack workspaces
fix: ensure OAuth token is properly validated
docs: update README with branching strategy
feat!: change configuration schema (breaking change)
```
