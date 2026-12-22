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
- Cluster upgrades cannot be tried in dev first. With stricter requirements, prod would move to its own cluster, ideally in its own AWS account.
- Rebuilding is a Terraform apply followed by an Argo CD sync. Data in the cluster is not restored by either.
