# aws-ia/terraform-hashicorp-cts-alb_listener-nia

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-hashicorp-cts-alb_listener-nia
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:38:25+00:00

## Project purpose

The Consul-Terraform-Sync (CTS) module creates a listener rule and target group for an Application Load Balancer. When the rule condition is met, traffic is forwarded to a Consul ingress gateway.

## Why this project is used

The Consul-Terraform-Sync (CTS) module creates a listener rule and target group for an Application Load Balancer. When the rule condition is met, traffic is forwarded to a Consul ingress gateway.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Usage: The module primarily uses Consul-Terraform-Sync user metadata
- Usage: to build the listener rule conditions to the Consul ingress gateway
- Usage: You can use this module in Consul-Terraform-Sync with a service
- Usage: configuration for the Consul ingress gateway, any of its services
- Usage: for routing, and a task definition.
- Usage: name = "ingress-gateway"
- Usage: description = "all instances of the service ingress-gateway in datacenter cloud"
- Usage: cts_user_defined_meta = {}

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-hashicorp-cts-alb_listener-nia/blob/main/README.md
- README SHA: 6d1b27350767056d9d7d3851482a35e153efa80d
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 1b8b1fde90c1740ce26b2d1286fea413d552397fed3b710624a588bce12b2159

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
