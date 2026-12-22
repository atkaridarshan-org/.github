# 0003: One EKS cluster, with environments as namespaces

- Status: accepted
- Date: 2026-12-22

## Context

The platform needs somewhere to run dev, staging and prod for every project. A cluster per environment gives the strongest isolation, but multiplies the cost and the upgrade work. The cluster must also be easy to rebuild from Git.

## Decision

- One EKS cluster, with a namespace per project and environment (`bookstore-dev`, `bookstore-staging`, `bookstore-prod`).
- Pods access AWS through IAM Roles for Service Accounts (IRSA), with one narrowly scoped role per service account.
- Terraform in the private `infra-live` repo creates the AWS resources and installs Argo CD. Everything else in the cluster comes from `platform-gitops`.
- Cluster Autoscaler adds and removes nodes. It needs fewer IAM permissions than Karpenter.

## Consequences

- Environments share the control plane and nodes. They are separated by namespaces, network policies, quotas and Argo CD projects, not by cluster, so a cluster-wide mistake affects all of them.
- Cluster upgrades cannot be tried in dev first.
- Rebuilding is a Terraform apply followed by an Argo CD sync. Data in the cluster is not restored by either.

## When to split

One cluster is a choice for cost, not the target. AWS recommends [separating production from other workloads](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/design-principles-for-your-multi-account-strategy.html) at the account level, and the usual setup is two clusters: one for dev and staging, one for prod only, each in its own AWS account.

Move prod to its own cluster as soon as one of these is true:

- A project has real users, or prod holds real customer data.
- A project needs a cluster upgrade or a new add-on version to be proven before it reaches prod.
- People who may administer dev and staging must not be able to administer prod.

The promotion flow of [ADR 0006](0006-environment-promotion.md) stays the same: prod still changes only through a reviewed pull request. What changes is the cluster that prod is deployed to, and that shared add-ons are upgraded in the non-prod cluster first. The split gets its own ADR, which supersedes this one.
