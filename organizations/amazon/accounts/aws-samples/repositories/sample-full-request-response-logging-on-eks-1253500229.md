# aws-samples/sample-full-request-response-logging-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-full-request-response-logging-on-eks](https://github.com/aws-samples/sample-full-request-response-logging-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-full-request-response-logging-on-eks/blob/main/README.md)
- README blob SHA: 481221796b39073143725fb678093bc7da6f4712
- README bytes captured: 15212
- README truncated at capture limit: False
- Repository ID: 1253500229
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:40:27+00:00

### Short excerpt (up to 300 words)

> These are done manually Client --> NLB --> AWS CLI configured with The Quick Start above

### README headings

- Envoy External Processor (ext_proc) for Istio
- Architecture
- Project Structure
- Prerequisites
- Quick Start
- 1. Deploy Infrastructure with Terraform
- 2. Configure kubectl
- 3. Install Istio Ingress Gateway and Enable Sidecar Injection
- Create the istio-ingress namespace
- Install the Istio ingress gateway via Helm
- Enable sidecar injection on the default namespace
- 4. Deploy the ext_proc Server and EnvoyFilter
- Render and apply (no in-place edits to the manifest)
- 5. Deploy a Test Backend and Routing
- 6. Test the Setup
- Terraform Variables
- Configuration
- ext_proc Server
- EnvoyFilter Settings (kubernetes/envoy-filter.yaml)
- Troubleshooting
- Gateway selector mismatch
- Check the pod label
- Check the Gateway selector
- NLB targets unhealthy
- NLB connection timeout (targets healthy)
- ext_proc pod is not receiving traffic
- Requests failing with 503
- DNS issue — the buildx container can't resolve any external hosts.
- Security Considerations
- TLS termination

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 3. Install Istio Ingress Gateway and Enable Sidecar Injection

> These are done manually

### Architecture and design: Architecture

> Client --> NLB -->

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security Considerations

> The Quick Start above

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 9,168 |
| HCL | 8,531 |
| Dockerfile | 585 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- app/Dockerfile (capture: captured)
- app/go.mod (capture: captured) — dependency clues: github.com/cncf/xds/go, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/planetscale/vtprotobuf, go.opentelemetry.io/otel, go.opentelemetry.io/otel/sdk/metric, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-16T14:45:32Z
- Last pushed: 2026-09-26T03:52:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-full-request-response-logging-on-eks)
- [README](https://github.com/aws-samples/sample-full-request-response-logging-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-full-request-response-logging-on-eks/issues)
- [Releases](https://github.com/aws-samples/sample-full-request-response-logging-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
