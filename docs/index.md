# Platform

The shared platform that every project in `atkaridarshan-org` runs on. Owned by `platform-team`.

| Part | What it does |
|---|---|
| [infra-live](https://github.com/atkaridarshan-org/infra-live) | Creates the network, the cluster and the image repositories in AWS |
| [platform-gitops](https://github.com/atkaridarshan-org/platform-gitops) | Holds what runs in the cluster |
| [helm-charts](https://github.com/atkaridarshan-org/helm-charts) | The chart every service is deployed with |
| [ci-workflows](https://github.com/atkaridarshan-org/ci-workflows) | Builds, scans and signs every image |
| [software-templates](https://github.com/atkaridarshan-org/software-templates) | Creates new services from the portal |
| [backstage](https://github.com/atkaridarshan-org/backstage) | The developer portal |

Decisions that span the platform are listed under [architecture decision records](adr/README.md).
