# Platform

The shared platform that every project in `atkaridarshan-org` runs on. Owned by `platform-team`.

| Part | What it does |
|---|---|
| [terraform-aws-platform](https://github.com/atkaridarshan-org/terraform-aws-platform) | Terraform modules for the network, the cluster, the image repositories and Argo CD |
| [infra-live](https://github.com/atkaridarshan-org/infra-live) | Creates them in AWS, with this platform's settings |
| [platform-gitops](https://github.com/atkaridarshan-org/platform-gitops) | Holds what runs in the cluster |
| [helm-charts](https://github.com/atkaridarshan-org/helm-charts) | The chart every service is deployed with |
| [ci-workflows](https://github.com/atkaridarshan-org/ci-workflows) | Builds, scans and signs every image |
| [software-templates](https://github.com/atkaridarshan-org/software-templates) | Creates new services from the portal |
| [backstage](https://github.com/atkaridarshan-org/backstage) | The developer portal |
| [platform-gitops-template](https://github.com/atkaridarshan-org/platform-gitops-template) | A public copy of the setup in `platform-gitops`, to start your own platform from |

How a change travels from a merge to production is shown on the [organization page](https://github.com/atkaridarshan-org#how-a-change-reaches-production).

- [Start here](start-here.md): for someone new to the organization
- [Organization](organization.md): settings, teams, and adding or removing people
- [Logging](logging.md): how services write logs
- [Architecture decision records](adr/README.md): decisions that span the platform
