# 0002: Repository topology and ownership

- Status: accepted
- Date: 2026-12-22

## Context

The blueprint is a single repo holding application code, CI, Helm, Kustomize, raw manifests, Argo CD, Kargo, policies and Terraform. In a real organization these have different owners, different change rates and different audiences: an application developer should not need write access to cluster policy to ship a feature, and an infrastructure change should not run application CI.

## Decision

One GitHub organization holding projects and a shared platform. Each project (Bookstore is the first) has its own repositories, named `<project>-<component>`, and its own team, `<project>-team`. Platform repositories have no project prefix and are owned by `platform-team`. One repo per concern:

| Repo | Visibility | Owner |
|---|---|---|
| `bookstore-frontend`, `bookstore-backend` | public | bookstore-team |
| `ci-workflows`, `helm-charts`, `terraform-aws-platform`, `platform-gitops-template`, `backstage`, `software-templates`, `.github` | public | platform-team |
| `platform-gitops` | private | platform-team; bookstore-team co-owns `apps/bookstore/` |
| `infra-live` | private | platform-team |

Source code is separate from deployment configuration (GitOps). A release of an app is an image tag; whether and where that tag runs is decided in `platform-gitops`. The two private repos describe the running infrastructure (role ARNs, hostnames).

GitHub teams are the single source of truth for ownership:

- GitHub: team repo permissions and CODEOWNERS. The org default permission is read, only owners create repos, and `GITHUB_TOKEN` is read-only unless a workflow asks for more.
- Backstage: groups are ingested from the GitHub teams, and every catalog entity's owner is a team.
- Argo CD: one AppProject per project, restricted to the project's namespaces.
- Kubernetes: one namespace per project and environment. Teams have no `kubectl` access; if they need it, it is granted per team, for its own namespaces only.

`main` is protected in every public repo by a ruleset: changes go through pull requests, with no force pushes or deletion. While the org has a single member, no approving review is required (GitHub does not allow approving your own PR). Once a second person joins, require one approval and code-owner review. Rulesets on private repos need a paid plan, so `platform-gitops` and `infra-live` follow the PR-only rule by convention.

## Consequences

- A change that spans repos (for example a new chart value used by an app) needs ordered PRs: chart release first, then the values change.
- Shared CI, the chart and the Terraform modules are versioned products with their own releases.
- The blueprint repo stays as the reference and is not modified by this work.
