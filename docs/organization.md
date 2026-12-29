# Set up the organization and add people

The settings the platform relies on, and what to do when someone joins or leaves. Both need an organization owner.

## Settings

| Setting | Value | Why |
|---|---|---|
| Base permission for members | Read | Everyone can read everything; teams give write access |
| Members may create repositories | No | Services are created with the portal's templates, so none starts without CI and an owner |
| Members may create teams | No | A team whose name ends in `-team` may run the portal's templates |
| Two-factor authentication | Required | One stolen password must not give access to the code that deploys to production |
| Default permission of `GITHUB_TOKEN` | Read | A workflow has to ask for more |
| Ruleset `protect-main` on each public repo | Pull requests only, no force push, no deletion of `main` | See [ADR 0002](adr/0002-repository-topology-and-ownership.md), also for private repos and required reviews |
| Ruleset `protect-releases` on `helm-charts`, for tags matching `service-*` | No changes, no deletion | Argo CD deploys charts from these tags, so a released version must stay what it was. A bad release is fixed with a new version |
| Private vulnerability reporting on each public repo | On | [SECURITY.md](https://github.com/atkaridarshan-org/.github/blob/main/SECURITY.md) tells people to use it |

The shared CI reads three Actions variables. They are identifiers, not secrets, and must equal the values in `settings.tfvars` in `infra-live`:

```bash
gh variable set AWS_ACCOUNT_ID --org <org> --visibility all --body <account id>
gh variable set AWS_REGION --org <org> --visibility all --body <region>
gh variable set PLATFORM_NAME --org <org> --visibility all --body <name>
```

`--visibility all` matters: the default, `private`, leaves out public repos, and every public service fails to publish.

On GitHub's free plan, private repos cannot read organization variables at all. `platform-gitops` is private and its daily image scan needs all three, so set them on that repo too:

```bash
gh variable set AWS_ACCOUNT_ID --repo <org>/platform-gitops --body <account id>
gh variable set AWS_REGION --repo <org>/platform-gitops --body <region>
gh variable set PLATFORM_NAME --repo <org>/platform-gitops --body <name>
```

How to create the GitHub Apps of Argo CD, Kargo and the portal is described in `platform-gitops`, in `docs/github-apps.md`.

## Teams

| Team | Access |
|---|---|
| `platform-team` | Maintain on every repo |
| `<project>-team` | Maintain on its own repos, write on `platform-gitops`, where CODEOWNERS makes it responsible for `apps/<project>/` |
| Any other, for example `guests` | Reading only: whatever the base permission allows, plus read on repos given to the team |

The name decides what a team may do in the portal: only teams ending in `-team` can run templates. Do not name a team for visitors that way.

## Someone joins

1. Invite them to the organization and add them to their team.
2. They turn on two-factor authentication and accept the invitation.
3. Within 30 minutes they can sign in to the portal at `backstage.<domain>` with GitHub.
4. Send them [Start here](start-here.md).

Team membership gives access to GitHub and the portal only. Argo CD, Kargo and Grafana each have one `admin` account, and `kubectl` works only for whoever created the cluster. Those are for `platform-team`.

## Someone leaves

1. Remove them from the organization. That ends their access to the repos at once, and to the portal after its next refresh.
2. If they knew an `admin` password, change it. If they had the private key of a GitHub App, replace the key.
