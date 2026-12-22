# atkaridarshan-org

A small, realistic internal developer platform (IDP), built as a learning project from [cloudnative-devops-blueprint](https://github.com/atkaridarshan04/cloudnative-devops-blueprint). Services are built and signed by shared CI, deployed with GitOps to one EKS cluster, and presented to developers through a Backstage portal.

## How a change reaches production

```mermaid
flowchart LR
  dev[Developer] -->|PR + tag vX.Y.Z| app[service repo]
  app -->|calls| ci[ci-workflows]
  ci -->|signed image + SBOM| ghcr[(GHCR)]
  ghcr -->|new tag| kargo[Kargo]
  kargo -->|PR: bump values| gitops[platform-gitops]
  gitops -->|sync| argocd[Argo CD]
  argocd --> eks[(EKS: dev, staging, prod)]
  kyverno[Kyverno] -.->|admits only images signed by ci-workflows| eks
  backstage[Backstage] -.->|reads| app & gitops & argocd & eks
```

1. A developer merges a PR in a service repo and pushes a `vX.Y.Z` tag.
2. The service's CI calls the shared workflows in `ci-workflows`: build, scan, SBOM, keyless signature, push to GHCR.
3. Kargo sees the new tag and opens a promotion PR in `platform-gitops`, stage by stage (dev, staging, prod).
4. Argo CD syncs the merged change to the cluster. Kyverno rejects any image not signed by the platform pipeline.
5. Backstage shows the service, its owner, docs, CI runs, Argo CD status and pods in one place.

## Repositories

| Repo | Owner | Purpose |
|---|---|---|
| [bookstore-frontend](https://github.com/atkaridarshan-org/bookstore-frontend) | bookstore-team | React UI |
| [bookstore-backend](https://github.com/atkaridarshan-org/bookstore-backend) | bookstore-team | Express API |
| [ci-workflows](https://github.com/atkaridarshan-org/ci-workflows) | platform-team | Reusable build, scan, SBOM and signing workflows |
| [helm-charts](https://github.com/atkaridarshan-org/helm-charts) | platform-team | Generic service chart, published to GHCR as OCI |
| [backstage](https://github.com/atkaridarshan-org/backstage) | platform-team | Developer portal |
| [software-templates](https://github.com/atkaridarshan-org/software-templates) | platform-team | Golden-path templates for new services |
| platform-gitops (private) | platform-team | Argo CD, Kargo and cluster add-ons |
| infra-live (private) | platform-team | Terraform for the AWS account and the EKS cluster |
| [.github](https://github.com/atkaridarshan-org/.github) | platform-team | This page and platform-wide decision records |

## Teams and ownership

| Team | Owns |
|---|---|
| `platform-team` | Shared CI, the chart, GitOps, infrastructure and the portal |
| `bookstore-team` | The bookstore services and their deployment values |

The GitHub teams are the single source of truth for ownership. CODEOWNERS, Backstage ownership, Argo CD projects and Kubernetes namespace access are all derived from them. See [ADR 0002](https://github.com/atkaridarshan-org/.github/blob/main/docs/adr/0002-repository-topology-and-ownership.md).

## Documentation

- Each repo's README explains what it holds, why it is built that way and how to use it.
- Decisions that affect one repo are recorded in that repo's `docs/adr/`.
- Platform-wide decisions are in [docs/adr](https://github.com/atkaridarshan-org/.github/tree/main/docs/adr).
