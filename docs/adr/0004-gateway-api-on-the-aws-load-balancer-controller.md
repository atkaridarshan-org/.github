# 0004: Gateway API on the AWS Load Balancer Controller for ingress

- Status: accepted
- Date: 2026-12-22

## Context

The blueprint exposed the app through Istio, then the Gateway API. On EKS, north-south traffic needs an AWS load balancer in any case. The AWS Load Balancer Controller already works in the research account with IRSA and the permissions boundary, and its Gateway API support reached general availability in March 2026: HTTPRoute and GRPCRoute become an ALB, TCPRoute and UDPRoute an NLB.

Options considered:

- AWS Load Balancer Controller with the Gateway API: no proxy pods in the cluster; the ALB does the routing.
- Istio (sidecar or ambient) with its own gateway behind an NLB: mTLS and authorization policies between services, at the cost of running and upgrading a mesh.
- Envoy Gateway or another in-cluster proxy behind an NLB.

## Decision

AWS Load Balancer Controller in Gateway API mode.

- The platform owns one shared `Gateway` (one ALB) in a platform namespace.
- Application teams attach `HTTPRoute`s from their own namespaces; the Gateway's `allowedRoutes` decides which namespaces may attach.
- Domain and TLS are out of scope for now. The app is reached over HTTP through the ALB's DNS name.

## Consequences

- One ALB is shared by all environments, which keeps cost down. Environments are separated by path or hostname on the routes.
- No service-to-service mTLS for now. If it is needed, Istio ambient can be added later without changing the HTTPRoutes.
- The controller creates AWS resources outside Terraform, so teardown must delete the Gateway first and wait for the ALB and its security groups to go.
- Adding TLS later needs a hosted zone or certificate setup that fits the account; that will be its own ADR.
