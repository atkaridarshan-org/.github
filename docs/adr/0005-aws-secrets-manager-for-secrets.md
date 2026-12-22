# 0005: AWS Secrets Manager for secrets

- Status: accepted
- Date: 2026-12-22

## Context

The blueprint ran HashiCorp Vault as a StatefulSet in the cluster and synced secrets into Kubernetes with the External Secrets Operator (ESO). On a cluster that is torn down and rebuilt to save cost, an in-cluster Vault loses its storage, needs unsealing, and becomes something the platform team has to operate and back up.

## Decision

AWS Secrets Manager is the source of truth for secrets. ESO stays as the bridge into Kubernetes:

- One `ClusterSecretStore` for Secrets Manager, authenticated through an IRSA role with the permissions boundary.
- Read access is scoped by secret name prefix (for example `bookstore/*`), so a team's ExternalSecrets can only read that team's secrets.
- Applications keep consuming ordinary Kubernetes Secrets, so no application code changes.

The in-cluster Vault is not carried over.

## Consequences

- Secrets survive cluster rebuilds.
- Secrets Manager is billed per secret per month, so related values are grouped into one JSON secret per service.
- Creating or rotating a secret happens in AWS (console, CLI or Terraform), not in Git. Git holds only the ExternalSecret references.
- Machine credentials for Argo CD, Kargo and Backstage (GitHub App keys) live in Secrets Manager too.
