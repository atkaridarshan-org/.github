# Contributing

This applies to every repository of the organization. A repo's README says how to run and test it. New here? Read [Start here](https://github.com/atkaridarshan-org/.github/blob/main/docs/start-here.md) first.

## Make a change

1. Create a branch from `main`. Nobody pushes to `main` directly.
2. Keep the pull request to one topic, so it can be reviewed and reverted on its own.
3. Run the repo's checks locally. CI runs the same ones and must pass.
4. Merge when CI passes and the owning team, listed in `CODEOWNERS`, agrees.

## Commit messages and titles

Use [Conventional Commits](https://www.conventionalcommits.org): `type(scope): what changed`, in lowercase and without a final period. The scope is optional.

| Type | For |
|---|---|
| `feat` | Something new for users |
| `fix` | A bug |
| `docs`, `test`, `ci`, `build`, `refactor`, `perf`, `style`, `chore` | Everything else |

Put `!` before the colon if users have to change something, for example `feat!: rename the port setting`, and say what in the description.

The titles of pull requests become the release notes, so write them for the people who use the result.

## Versions

Versions are `MAJOR.MINOR.PATCH`: a breaking change, a new feature, a fix. Nobody edits a version in the code of a service; pushing a tag such as `v1.2.3` builds the image and creates the release. Charts are the exception: raise the version in `Chart.yaml`, and the tag and release follow.

## Documentation

- Change the docs in the same pull request as the code they describe.
- The README says what the repo is, why it is built that way and how to use it. Longer guides and runbooks go in `docs/`.
- Record a decision that is hard to reverse, or that someone will question later, in `docs/adr/`. Decisions about the whole platform go in the `.github` repo.
- Never put secrets or personal data in a repo, or account details in a public one.
