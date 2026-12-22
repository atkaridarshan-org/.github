# Architecture decision records

An ADR records one significant decision: the situation, what was chosen, what was rejected and why, and what follows from it. ADRs are not rewritten when a decision changes; a new ADR supersedes the old one, so the history of reasoning stays readable.

This folder holds decisions that span the platform. Decisions that affect a single repo live in that repo's `docs/adr/`.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-backstage-as-the-developer-portal.md) | Backstage as the developer portal | accepted |
| [0002](0002-repository-topology-and-ownership.md) | Repository topology and ownership | accepted |
| [0003](0003-one-eks-cluster-in-the-research-account.md) | One EKS cluster in the research AWS account | accepted |
| [0004](0004-gateway-api-on-the-aws-load-balancer-controller.md) | Gateway API on the AWS Load Balancer Controller for ingress | accepted |
| [0005](0005-aws-secrets-manager-for-secrets.md) | AWS Secrets Manager for secrets | accepted |
| [0006](0006-environment-promotion.md) | Environment promotion: dev follows main, staging and prod run pinned releases | accepted |

## Writing one

Copy the shape of an existing ADR, use the next number, and open a PR. Keep it short:

- Status: proposed, accepted, or superseded by NNNN
- Context: the forces at play, in plain words
- Decision: what we do, and the options we did not pick with the reason
- Consequences: what becomes easier, what becomes harder, what we must now do
