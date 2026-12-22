# 0005: Secrets are created by hand now, and move to a secret manager later

- Status: accepted
- Date: 2026-12-22

## Context

Services and controllers need credentials: database passwords, GitHub App keys, registry tokens. Git must never hold them, not even in a private repo. The blueprint ran Vault inside the cluster, which has to be operated, unsealed and backed up.

## Decision

For now, an administrator creates Kubernetes Secrets with `kubectl`. Each repo's README lists the Secrets it needs, by name and key, without values. Workloads refer to them by name.

This is a starting point, not the recommended practice. The target is:

- AWS Secrets Manager as the source of truth, with the External Secrets Operator (ESO) copying values into Kubernetes Secrets.
- An IRSA role per namespace that can read only that project's and environment's secrets, so `bookstore-dev` cannot read `bookstore-prod`.
- `ExternalSecret` objects in `platform-gitops`: Git says which secret is needed, never its value.

Workloads read ordinary Kubernetes Secrets in both cases, so moving to ESO changes no application or chart.

## Consequences

- Hand-made Secrets are not in Git and are lost when the cluster is rebuilt. Whoever creates them must keep the values in a password manager.
- Rotation is manual, and there is no audit trail of who changed a value.
- Move to ESO before the platform holds real user data, or once a second person needs to manage secrets.
