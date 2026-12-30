<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.svg">
  <img src="images/banner-light.svg" alt="atkaridarshan-org: projects, and the shared platform they run on" width="100%">
</picture>

Each project owns its repositories. The platform team provides what every project uses: CI that builds, scans and signs images, a deployment chart, GitOps delivery to Amazon EKS, and a Backstage developer portal.

**[Start here](https://github.com/atkaridarshan-org/.github/blob/main/docs/start-here.md)** · [Contributing](https://github.com/atkaridarshan-org/.github/blob/main/CONTRIBUTING.md) · [Decision records](https://github.com/atkaridarshan-org/.github/tree/main/docs/adr)

## Walk through the platform

<a href="https://atkaridarshan-org.github.io/platform-world/"><img src="images/platform-world.webp" alt="A 3D office at night: five desks, for Developers, Build, Security, Release and Operations, around a cluster with dev, staging and prod" width="100%"></a>

**[Open the office](https://atkaridarshan-org.github.io/platform-world/)** and follow a change from desk to desk: ship it, release it, break it, or try to skip the pipeline. It runs in the browser with simulated data. The code is in [platform-world](https://github.com/atkaridarshan-org/platform-world).

## Watch it on the real platform

<table>
  <tr>
    <td width="50%"><a href="https://youtu.be/ASg3DiRJKv8"><img src="images/video.webp" alt="Play the video: Idea to production, with the screens of Backstage, Kargo and Argo CD"></a></td>
    <td width="50%"><b><a href="https://youtu.be/ASg3DiRJKv8">From idea to production</a></b> (12 minutes, with captions)<br><br>One new service, from a form in Backstage to dev, staging and prod, until it is retired. You see the real screens of Backstage, GitHub, Argo CD, Kargo and Grafana.</td>
  </tr>
</table>

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/architecture-dark.svg">
  <img src="images/architecture-light.svg" alt="A merge or a version tag in a service repo starts the shared CI, which builds, scans and signs the image and stores it in Amazon ECR. Kargo writes the new version to the GitOps repo, for prod through a pull request. Argo CD deploys it to one EKS cluster, where Kyverno checks the signature before it runs in dev, staging or prod." width="100%">
</picture>

All environments share [one EKS cluster](https://github.com/atkaridarshan-org/.github/blob/main/docs/adr/0003-one-eks-cluster.md), each in its own namespace. [Open the diagram in full size](https://github.com/atkaridarshan-org/.github/blob/main/profile/images/architecture.png).

## How a change reaches production

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/journey-dark.svg">
  <img src="images/journey-light.svg" align="right" width="400" alt="Map with two lines. Both run through CI, Amazon ECR and Kargo. The line that starts with a merge to main ends in dev. The line that starts with a version tag goes to staging, stops at a pull request, and ends in prod.">
</picture>

A merge goes to dev. A version tag goes to staging, and to prod once a person agrees.

1. **Merge.** A pull request is merged to `main` in a service repo. Its CI calls the shared workflows in [ci-workflows](https://github.com/atkaridarshan-org/ci-workflows).
2. **Build, scan, sign.** They build the image, push it to Amazon ECR, scan it, sign it and attach a list of its contents (SBOM) and a record of how it was built (provenance). A critical vulnerability with a fix stops the release. The image gets its version, `main-<short sha>`, last, so a version always stands for a signed image.
3. **dev.** Kargo writes the new version to `platform-gitops`, and Argo CD deploys it. Nobody has to do anything.
4. **Release.** The team pushes a `vX.Y.Z` tag. The same steps publish a signed `X.Y.Z` image.
5. **staging.** Kargo brings the release here by itself. Staging and prod only run releases.
6. **prod.** Kargo opens a pull request with the versions that ran in staging. Merging it is the approval, and Argo CD deploys. A service can be released as a canary: the new version runs on a few pods first, and the old one comes back by itself if it fails there.

In project namespaces, Kyverno refuses any image from the platform's registry that the shared workflows did not sign, or that has no signed SBOM. The deployed images are scanned again every day, because new vulnerabilities appear after a release.

<br clear="both">

## A look inside

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/backstage.webp" alt="Backstage page of bookstore-backend: recent CI runs, owner and description, and links to metrics, logs and the delivery pipeline"><br><b>Backstage</b> is where a team starts: every service in one place.</td>
    <td width="50%" valign="top"><img src="https://raw.githubusercontent.com/atkaridarshan-org/.github/main/docs/images/kargo/pipeline.jpg" alt="Kargo pipeline of Bookstore: charts and builds feed dev, dev's charts and the releases feed staging, and staging feeds prod"><br><b>Kargo</b> moves versions from dev to staging to prod.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/argocd.webp" alt="Argo CD overview: one tile per application with its version, all healthy and synced"><br><b>Argo CD</b> keeps the cluster equal to Git.</td>
    <td width="50%" valign="top"><img src="images/grafana.webp" alt="Grafana dashboard of the Bookstore backend in prod: ready pods, requests, failed requests, error logs, response time, CPU and memory"><br><b>Grafana</b> shows traffic, load and logs.</td>
  </tr>
</table>

## Projects

**Bookstore** is a web shop for managing a book catalog, owned by `bookstore-team`.

| Repository | Holds | Status |
|---|---|---|
| [bookstore-frontend](https://github.com/atkaridarshan-org/bookstore-frontend) | React web UI | [![CI](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/bookstore-frontend/ci.yml?branch=main&label=CI)](https://github.com/atkaridarshan-org/bookstore-frontend/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/bookstore-frontend)](https://github.com/atkaridarshan-org/bookstore-frontend/releases/latest) |
| [bookstore-backend](https://github.com/atkaridarshan-org/bookstore-backend) | Express API | [![CI](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/bookstore-backend/ci.yml?branch=main&label=CI)](https://github.com/atkaridarshan-org/bookstore-backend/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/bookstore-backend)](https://github.com/atkaridarshan-org/bookstore-backend/releases/latest) |

Project repositories are named `<project>-<component>`. `platform-team` sets up a new project once; its services then come from the golden-path templates in `software-templates`.

## The shared platform

Owned by `platform-team` and used by every project.

| Repository | Holds | Status |
|---|---|---|
| [ci-workflows](https://github.com/atkaridarshan-org/ci-workflows) | Reusable build, scan, SBOM and signing workflows | [![Lint](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/ci-workflows/lint.yml?branch=main&label=lint)](https://github.com/atkaridarshan-org/ci-workflows/actions/workflows/lint.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/ci-workflows)](https://github.com/atkaridarshan-org/ci-workflows/releases/latest) |
| [helm-charts](https://github.com/atkaridarshan-org/helm-charts) | The chart every service is deployed with, released as a Git tag and as an OCI package | [![CI](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/helm-charts/charts.yml?branch=main&label=CI)](https://github.com/atkaridarshan-org/helm-charts/actions/workflows/charts.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/helm-charts)](https://github.com/atkaridarshan-org/helm-charts/releases/latest) |
| [terraform-aws-platform](https://github.com/atkaridarshan-org/terraform-aws-platform) | Terraform modules for the platform on AWS, with an example to copy | [![CI](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/terraform-aws-platform/ci.yml?branch=main&label=CI)](https://github.com/atkaridarshan-org/terraform-aws-platform/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/terraform-aws-platform)](https://github.com/atkaridarshan-org/terraform-aws-platform/releases/latest) |
| [backstage](https://github.com/atkaridarshan-org/backstage) | The developer portal: every service with its owner, docs, CI runs, Argo CD status and pods | [![CI](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/backstage/ci.yml?branch=main&label=CI)](https://github.com/atkaridarshan-org/backstage/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/backstage)](https://github.com/atkaridarshan-org/backstage/releases/latest) |
| [software-templates](https://github.com/atkaridarshan-org/software-templates) | Golden-path templates to create, extend and retire services | |
| [.github](https://github.com/atkaridarshan-org/.github) | This page and platform-wide decision records | |
| [platform-gitops-template](https://github.com/atkaridarshan-org/platform-gitops-template) | A GitOps repo to copy, for running such a platform on your own clusters | [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/platform-gitops-template)](https://github.com/atkaridarshan-org/platform-gitops-template/releases/latest) |
| platform-gitops (private) | What runs in this platform's cluster: Argo CD, Kargo and add-ons | |
| infra-live (private) | This platform's own AWS setup, built from those modules | |

## Teams and ownership

| Team | Owns |
|---|---|
| `platform-team` | Shared CI, the chart, the Terraform modules, GitOps, infrastructure and the portal |
| `<project>-team`, for example `bookstore-team` | The project's repositories and its deployment values in `platform-gitops` |

The GitHub teams are the single source of truth for ownership. CODEOWNERS and ownership in Backstage use them directly, and each project has its own Argo CD project and namespaces, named after it. See [ADR 0002](https://github.com/atkaridarshan-org/.github/blob/main/docs/adr/0002-repository-topology-and-ownership.md).

## Documentation

- New here? Read [Start here](https://github.com/atkaridarshan-org/.github/blob/main/docs/start-here.md).
- How to propose a change, name it and release it: [CONTRIBUTING.md](https://github.com/atkaridarshan-org/.github/blob/main/CONTRIBUTING.md).
- Organization settings, and adding or removing people: [docs/organization.md](https://github.com/atkaridarshan-org/.github/blob/main/docs/organization.md).
- How services write logs: [docs/logging.md](https://github.com/atkaridarshan-org/.github/blob/main/docs/logging.md).
- Platform-wide decisions are in [docs/adr](https://github.com/atkaridarshan-org/.github/tree/main/docs/adr). Decisions that affect one repo are in that repo's `docs/adr/`.
- Each repo's README explains what it holds, why it is built that way and how to use it.
