# Start here

For someone new to the organization: where things are, and how to make a first change.

## What you need

- Membership of the organization and of your project's team, for example `bookstore-team`.
- Git, Docker and the [GitHub CLI](https://cli.github.com), signed in with `gh auth login`.
- The portal at `backstage.<domain>`, where you sign in with GitHub. It lists every service with its owner, docs, CI runs and status.

You do not need access to AWS or `kubectl` to work on a service.

## Read first

1. [How a change reaches production](https://github.com/atkaridarshan-org#how-a-change-reaches-production), with a diagram.
2. [From idea to production](https://youtu.be/ASg3DiRJKv8), a 12-minute video that follows one new service through the platform.
3. The README of the service you will work on. It says how to run it on your computer.
4. [Logging](logging.md), before you add a log line.

## Make a first change

1. Clone the repo and create a branch.
2. Make the change and run the service locally, as its README describes.
3. Open a pull request. Its title becomes a line in the release notes, so write `type: what changed`, for example `fix: show an error when saving fails`. See [Contributing](https://github.com/atkaridarshan-org/.github/blob/main/CONTRIBUTING.md).
4. When CI passes and the pull request is merged, the new version reaches dev by itself. If the service has a public address, it is under `hostnames` in `apps/<project>/dev/<service>/values.yaml` in `platform-gitops`, for example `bookstore-dev.<domain>`.
5. To release, push a version tag:

   ```bash
   git tag v1.2.3 && git push origin v1.2.3
   ```

   It goes to staging by itself. For prod, Kargo opens a pull request in `platform-gitops`; merging it deploys.

## Where to go next

| You want to | Go to |
|---|---|
| Create a service, add it to staging or prod, or retire it | **Create** in the portal |
| Change a service's environment variables | **Change environment variables**, under **Links** on its page in the portal |
| See why a change has not arrived | `docs/how-it-works.md` in `platform-gitops` |
| Fix a broken service | The service's runbook, in its docs |
| Know why something is built this way | [Decision records](adr/README.md), and `docs/adr/` in each repo |
