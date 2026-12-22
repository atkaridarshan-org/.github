# 0003: One EKS cluster in the research AWS account

- Status: accepted
- Date: 2026-12-22

## Context

The platform runs in a shared research AWS account with guardrails:

- Every IAM role must carry the account's permissions boundary.
- The account's PassRole allow-list does not include `pods.eks.amazonaws.com`, so EKS Pod Identity cannot be used.
- Resource names follow a fixed prefix and a set of required tags.
- A CI role with enough rights to create clusters (`iam:*`, the EKS and EC2 lifecycle) cannot be created.

The account is billed by the hour for the EKS control plane, nodes and NAT gateway, so the cluster must be cheap to tear down and rebuild. A working cluster had already been built in this account, which proved the patterns below.

## Decision

- One EKS cluster, with environments as namespaces (`bookstore-dev`, `bookstore-staging`, `bookstore-prod`) rather than one cluster per environment.
- All pod access to AWS uses IAM Roles for Service Accounts (IRSA), and every role passes the permissions boundary.
- Terraform lives in the private `infra-live` repo. State is in S3 with native lock files (no DynamoDB). Terraform is applied from a workstation with short-lived SSO credentials, not from CI.
- Terraform creates only the cluster, its IAM and the Argo CD bootstrap. Everything inside the cluster after that comes from `platform-gitops`.
- Cluster Autoscaler instead of Karpenter, because Karpenter needs IAM permissions the boundary does not allow.
- A public, generic Terraform module is deferred until the account-specific stack is proven.

## Consequences

- Environments share nodes and control plane; isolation is by namespace, network policy, quotas and Argo CD projects, not by cluster.
- Rebuilding is `terraform apply` followed by Argo CD syncing everything else. Teardown must first delete the load balancers the controller created, or the VPC cannot be destroyed.
- Infrastructure changes are not automated in CI; plans are run and reviewed locally.
