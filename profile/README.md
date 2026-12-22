# atkaridarshan-org

Projects and the shared platform they run on. Each project owns its own repositories; the platform team provides what every project uses: CI that builds, scans and signs images, a deployment chart, GitOps delivery to EKS, and a Backstage developer portal.

## Projects

| Project | Repositories | Team |
|---|---|---|
| **Bookstore**: a web shop for managing a book catalog | [bookstore-frontend](https://github.com/atkaridarshan-org/bookstore-frontend), [bookstore-backend](https://github.com/atkaridarshan-org/bookstore-backend) | `bookstore-team` |

Project repositories are named `<project>-<component>`. `platform-team` sets up a new project once; its services then come from the golden-path templates in `software-templates`.

## How a change reaches production

```mermaid
flowchart LR
  dev[Developer] -->|merge to main / tag vX.Y.Z| app[service repo]
  app -->|calls| ci[ci-workflows]
  ci -->|signed image + SBOM| ecr[(Amazon ECR)]
  ecr -->|new tag| kargo[Kargo]
  kargo -->|commit or PR: bump values| gitops[platform-gitops]
  gitops -->|sync| argocd[Argo CD]
  argocd --> eks[(EKS: dev, staging, prod)]
  kyverno[Kyverno] -.->|admits only images signed by ci-workflows| eks
  backstage[Backstage] -.->|reads| app & gitops & argocd & eks
```

1. A developer merges a PR to `main` in a service repo. The service's CI calls the shared workflows in `ci-workflows`, which build, scan, describe (SBOM) and sign the image and push it to Amazon ECR as `main-<short sha>`. The dev environment follows these builds automatically.
2. To release, the team pushes a `vX.Y.Z` tag, which publishes a signed `X.Y.Z` image.
3. Kargo promotes releases through `platform-gitops`: to staging, then to prod through a reviewed promotion PR. Staging and prod only ever run `X.Y.Z` images, and prod runs the exact digest that staging ran.
4. Argo CD syncs the merged change to the cluster. Kyverno rejects any image not signed by the platform pipeline.
5. Backstage shows each service, its owner, docs, CI runs, Argo CD status and pods in one place.

Step 3 in Kargo. The top row holds the versions it found, and the diagram shows how they move from dev to prod:

![Kargo pipeline of Bookstore: charts and builds feed dev, dev's charts and the releases feed staging, and staging feeds prod](https://raw.githubusercontent.com/atkaridarshan-org/.github/main/docs/images/kargo/pipeline.jpg)

## Platform repositories

Owned by `platform-team` and shared by every project.

| Repo | Owner | Purpose |
|---|---|---|
| [ci-workflows](https://github.com/atkaridarshan-org/ci-workflows) | platform-team | Reusable build, scan, SBOM and signing workflows |
| [helm-charts](https://github.com/atkaridarshan-org/helm-charts) | platform-team | Generic service chart, released as a Git tag and as an OCI package |
| [backstage](https://github.com/atkaridarshan-org/backstage) | platform-team | Developer portal |
| [software-templates](https://github.com/atkaridarshan-org/software-templates) | platform-team | Golden-path templates for new services |
| platform-gitops (private) | platform-team | Argo CD, Kargo and cluster add-ons |
| infra-live (private) | platform-team | Terraform for the AWS resources and the EKS cluster |
| [.github](https://github.com/atkaridarshan-org/.github) | platform-team | This page and platform-wide decision records |

## Teams and ownership

| Team | Owns |
|---|---|
| `platform-team` | Shared CI, the chart, GitOps, infrastructure and the portal |
| `<project>-team` (e.g. `bookstore-team`) | The project's repositories and its deployment values in `platform-gitops` |

The GitHub teams are the single source of truth for ownership. CODEOWNERS and ownership in Backstage use them directly, and each project has its own Argo CD project and namespaces, named after it. See [ADR 0002](https://github.com/atkaridarshan-org/.github/blob/main/docs/adr/0002-repository-topology-and-ownership.md).

## Documentation

- New here? Read [Start here](https://github.com/atkaridarshan-org/.github/blob/main/docs/start-here.md).
- How to propose a change, name it and release it: [CONTRIBUTING.md](https://github.com/atkaridarshan-org/.github/blob/main/CONTRIBUTING.md).
- Organization settings, and adding or removing people: [docs/organization.md](https://github.com/atkaridarshan-org/.github/blob/main/docs/organization.md).
- Each repo's README explains what it holds, why it is built that way and how to use it.
- Decisions that affect one repo are recorded in that repo's `docs/adr/`.
- How services write logs is described in [docs/logging.md](https://github.com/atkaridarshan-org/.github/blob/main/docs/logging.md).
- Platform-wide decisions are in [docs/adr](https://github.com/atkaridarshan-org/.github/tree/main/docs/adr).
