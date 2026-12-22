# 0004: Gateway API on the AWS Load Balancer Controller for ingress

- Status: accepted
- Date: 2026-12-22

## Context

The blueprint exposed the app through Istio, then the Gateway API. On EKS, north-south traffic needs an AWS load balancer in any case. The AWS Load Balancer Controller is the standard way to create one, and its Gateway API support reached general availability in March 2026: HTTPRoute and GRPCRoute become an ALB, TCPRoute and UDPRoute an NLB.

Options considered:

- AWS Load Balancer Controller with the Gateway API: no proxy pods in the cluster; the ALB does the routing.
- Istio (sidecar or ambient) with its own gateway behind an NLB: mTLS and authorization policies between services, at the cost of running and upgrading a mesh.
- Envoy Gateway or another in-cluster proxy behind an NLB.

## Decision

AWS Load Balancer Controller in Gateway API mode.

- The platform owns one shared `Gateway` (one ALB) in a platform namespace.
- Application teams attach `HTTPRoute`s from their own namespaces; the Gateway's `allowedRoutes` decides which namespaces may attach.
- Every app gets a hostname under one platform domain (`<app>.<domain>`). A single wildcard certificate from AWS Certificate Manager, attached to the shared Gateway, covers them all.
- ExternalDNS creates the Route 53 records from the routes, and may only change names under the platform domain.

## Consequences

- One ALB is shared by all environments, which keeps cost down. Environments are separated by hostname.
- No service-to-service mTLS for now. If it is needed, Istio ambient can be added later without changing the HTTPRoutes.
- The controller creates AWS resources outside Terraform, so teardown must delete the Gateway first and wait for the ALB and its security groups to go.
- TLS ends at the load balancer; traffic from there to the pods is plain HTTP inside the VPC.
- The wildcard covers one level, so names are `bookstore-dev.<domain>`, not `dev.bookstore.<domain>`.
