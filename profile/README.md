<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.svg">
  <img src="images/banner-light.svg" alt="atkaridarshan-org: platform engineering and DevOps on AWS and Kubernetes" width="100%">
</picture>

A complete delivery platform on Amazon EKS, and the services that run on it. Terraform builds the infrastructure, one shared pipeline builds, scans and signs every image, and Git decides what runs in dev, staging and prod.

**[Start here](https://github.com/atkaridarshan-org/.github/blob/main/docs/start-here.md)** · [Contributing](https://github.com/atkaridarshan-org/.github/blob/main/CONTRIBUTING.md) · [Decision records](https://github.com/atkaridarshan-org/.github/tree/main/docs/adr)

## What it covers

| Area | What is in place | Code |
|---|---|---|
| **Infrastructure** | Network, EKS cluster, image repositories and IAM roles, as Terraform modules | [terraform-aws-platform](https://github.com/atkaridarshan-org/terraform-aws-platform)<br>[![CI](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/terraform-aws-platform/ci.yml?branch=main&label=CI)](https://github.com/atkaridarshan-org/terraform-aws-platform/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/terraform-aws-platform)](https://github.com/atkaridarshan-org/terraform-aws-platform/releases/latest) |
| **CI/CD** | Reusable GitHub Actions workflows that sign in to AWS without stored keys | [ci-workflows](https://github.com/atkaridarshan-org/ci-workflows)<br>[![Lint](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/ci-workflows/lint.yml?branch=main&label=lint)](https://github.com/atkaridarshan-org/ci-workflows/actions/workflows/lint.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/ci-workflows)](https://github.com/atkaridarshan-org/ci-workflows/releases/latest) |
| **GitOps and releases** | Argo CD deploys from Git, Kargo moves versions between environments, and prod waits for an approval | [platform-gitops-template](https://github.com/atkaridarshan-org/platform-gitops-template)<br>[![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/platform-gitops-template)](https://github.com/atkaridarshan-org/platform-gitops-template/releases/latest) |
| **Kubernetes** | One Helm chart for every service, with autoscaling, disruption budgets and canary releases | [helm-charts](https://github.com/atkaridarshan-org/helm-charts)<br>[![CI](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/helm-charts/charts.yml?branch=main&label=CI)](https://github.com/atkaridarshan-org/helm-charts/actions/workflows/charts.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/helm-charts)](https://github.com/atkaridarshan-org/helm-charts/releases/latest) |
| **Security** | Vulnerability scans, signed images with an SBOM, and Kyverno, which blocks unsigned ones | [ci-workflows](https://github.com/atkaridarshan-org/ci-workflows), [platform-gitops-template](https://github.com/atkaridarshan-org/platform-gitops-template) |
| **Monitoring and operations** | Prometheus, Grafana and Loki, with alerts, runbooks and database backups | [platform-gitops-template](https://github.com/atkaridarshan-org/platform-gitops-template) |
| **Developer experience** | A Backstage portal and templates to create, extend and retire services | [backstage](https://github.com/atkaridarshan-org/backstage)<br>[![CI](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/backstage/ci.yml?branch=main&label=CI)](https://github.com/atkaridarshan-org/backstage/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/backstage)](https://github.com/atkaridarshan-org/backstage/releases/latest)<br>[software-templates](https://github.com/atkaridarshan-org/software-templates) |

`platform-team` owns all of it, and every project uses it. Two more repos are private: `platform-gitops`, with what runs in this cluster, and `infra-live`, with this platform's own AWS setup. `platform-gitops-template` is a public version of the first, to start your own platform from.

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

## See it run

<table>
  <tr>
    <td width="50%" valign="top"><a href="https://youtu.be/ASg3DiRJKv8"><img src="images/video.webp" alt="Play the video: Idea to production, with the screens of Backstage, Kargo and Argo CD"></a><br><b><a href="https://youtu.be/ASg3DiRJKv8">Watch the real platform</a></b> (12 minutes, with captions)<br>One new service, from a form in Backstage to production, until it is retired.</td>
    <td width="50%" valign="top"><a href="https://atkaridarshan-org.github.io/platform-world/"><img src="images/platform-world.webp" alt="A 3D office at night: five desks, for Developers, Build, Security, Release and Operations, around a cluster with dev, staging and prod"></a><br><b><a href="https://atkaridarshan-org.github.io/platform-world/">Try it in 3D</a></b> (in the browser, with simulated data)<br>Ship a change, release it, break it, or try to skip the pipeline. <a href="https://github.com/atkaridarshan-org/platform-world">Code</a></td>
  </tr>
</table>

## A look inside

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/argocd.webp" alt="Argo CD overview: one tile per application with its version, all healthy and synced"><br><b>Argo CD</b> keeps the cluster equal to Git.</td>
    <td width="50%" valign="top"><img src="https://raw.githubusercontent.com/atkaridarshan-org/.github/main/docs/images/kargo/pipeline.jpg" alt="Kargo pipeline of Bookstore: charts and builds feed dev, dev's charts and the releases feed staging, and staging feeds prod"><br><b>Kargo</b> moves versions from dev to staging to prod.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/grafana.webp" alt="Grafana dashboard of the Bookstore backend in prod: ready pods, requests, failed requests, error logs, response time, CPU and memory"><br><b>Grafana</b> shows traffic, load and logs.</td>
    <td width="50%" valign="top"><img src="images/backstage.webp" alt="Backstage page of bookstore-backend: recent CI runs, owner and description, and links to metrics, logs and the delivery pipeline"><br><b>Backstage</b> lists every service with its owner, builds and docs.</td>
  </tr>
</table>

## Projects

**Bookstore** is a web shop for managing a book catalog, owned by `bookstore-team`.

| Repository | Holds | Status |
|---|---|---|
| [bookstore-frontend](https://github.com/atkaridarshan-org/bookstore-frontend) | React web UI | [![CI](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/bookstore-frontend/ci.yml?branch=main&label=CI)](https://github.com/atkaridarshan-org/bookstore-frontend/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/bookstore-frontend)](https://github.com/atkaridarshan-org/bookstore-frontend/releases/latest) |
| [bookstore-backend](https://github.com/atkaridarshan-org/bookstore-backend) | Express API | [![CI](https://img.shields.io/github/actions/workflow/status/atkaridarshan-org/bookstore-backend/ci.yml?branch=main&label=CI)](https://github.com/atkaridarshan-org/bookstore-backend/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/atkaridarshan-org/bookstore-backend)](https://github.com/atkaridarshan-org/bookstore-backend/releases/latest) |

Project repositories are named `<project>-<component>`. `platform-team` sets up a new project once; its services then come from the golden-path templates in `software-templates`.

## Documentation

- [Who owns what](https://github.com/atkaridarshan-org/.github/blob/main/docs/adr/0002-repository-topology-and-ownership.md): repositories, teams and CODEOWNERS
- [Logging](https://github.com/atkaridarshan-org/.github/blob/main/docs/logging.md): how services write logs
- [Organization](https://github.com/atkaridarshan-org/.github/blob/main/docs/organization.md): settings, teams, and adding or removing people
- [Alert runbooks](https://github.com/atkaridarshan-org/platform-gitops-template/blob/main/docs/alert-runbooks.md) and [restoring a database](https://github.com/atkaridarshan-org/platform-gitops-template/blob/main/docs/restore-database.md)
