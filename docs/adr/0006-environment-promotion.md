# 0006: Environment promotion: dev follows main, staging and prod run pinned releases

- Status: accepted
- Date: 2026-12-22

## Context

Each service has two independently versioned artifacts: its container image (built by `ci-workflows`) and the chart that deploys it (`helm-charts`). Every environment needs a clear answer to "which image and which chart version is running, and who decided that?". The blueprint deployed from Git paths on `main` and moved image tags with Kargo, with Jenkins as an older alternative pipeline.

## Decision

| | dev | staging | prod |
|---|---|---|---|
| Image | newest `main-<short sha>` build, automatically | a release `X.Y.Z`, promoted by Kargo automatically when it is published | the same `X.Y.Z` digest that ran in staging, promoted by Kargo through a reviewed PR |
| Chart | pinned version, bumped first | pinned version | pinned version, bumped last |
| Who changes it | CI and Kargo | Kargo | Kargo PR, approved by the owning team |

- Images: a merge to `main` publishes `main-<short sha>`; a `vX.Y.Z` tag publishes `X.Y.Z`. Both are signed by the platform pipeline. Kargo watches two streams: `main-*` builds feed dev only, and semver releases feed staging and then prod. A `main-*` image can never reach staging or prod.
- Charts: each environment's Argo CD Application pins an exact chart release, a `service-X.Y.Z` tag in the public `helm-charts` repo, so reading it needs no credentials. A chart upgrade is a PR per environment, in order.
- Everything an environment runs is written in `platform-gitops`, so Git history answers what ran where and when.
- CI is GitHub Actions only; Jenkins is retired. Delivery to the cluster is GitOps (Argo CD and Kargo), not a pipeline step: CI never talks to the cluster.

## Consequences

- Dev shows every merged change within minutes, so integration problems surface before a release is cut.
- Releases are deliberate (a tag), and prod only receives what staging has already run.
- Rolling back is a revert in `platform-gitops` (or a Kargo promotion of the previous freight), not a rebuild.
- Two Kargo warehouses per project instead of one.
