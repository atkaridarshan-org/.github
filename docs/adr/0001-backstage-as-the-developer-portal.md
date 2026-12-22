# 0001: Backstage as the developer portal

- Status: accepted
- Date: 2026-12-22

## Context

The blueprint already has a full delivery platform: GitHub Actions with signing and SBOMs, a Helm chart, Argo CD, Kargo, Kyverno, External Secrets, observability and chaos experiments. What it lacks is a front door: one place where a developer finds what exists, who owns it, its docs and its deploy and runtime status, and creates a new service the supported way.

Options considered:

- **Backstage** (CNCF): a framework for building a portal. Software catalog, scaffolder templates, TechDocs, and plugins for Kubernetes, Argo CD and GitHub Actions. You build and run your own TypeScript app.
- **OpenRiti** (formerly OpenChoreo, CNCF Sandbox since January 2026): a complete opinionated platform with its own control, data, workflow and observability planes, a component model, Argo Workflows with buildpacks for CI, kgateway, OpenBao, and a bundled Backstage UI.
- **Port, Cortex** and similar SaaS portals: quick to set up, but hosted and closed, with little to learn about how a portal is built.

## Decision

Backstage, running on top of the platform that already exists.

OpenRiti would replace most of the existing stack (CI, gateway, secrets, the deployment model) rather than sit in front of it, so adopting it means either rebuilding the platform its way or running two overlapping platforms. Backstage is also what most companies run, so the skills transfer. OpenRiti's platform-orchestrator model is worth studying later on a separate throwaway cluster, as a comparison.

## Consequences

- We own a Backstage app: its upgrades, plugins, database and deployment are platform-team work.
- Every service must describe itself with `catalog-info.yaml`, and ownership must point at a real team.
- The portal shows the platform; it does not replace it. Argo CD, Kargo and CI keep working without it.
