# aws-samples/sample-grpc-alb-jwt-vpc-lattice

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-grpc-alb-jwt-vpc-lattice](https://github.com/aws-samples/sample-grpc-alb-jwt-vpc-lattice)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-grpc-alb-jwt-vpc-lattice/blob/main/README.md)
- README blob SHA: 9bdf075c449ae6038ea7bf11f81ffe3301b3eebb
- README bytes captured: 34748
- README truncated at capture limit: False
- Repository ID: 1447699368
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Authenticate external gRPC clients with ALB JWT verification and authorize them with Amazon VPC Lattice SigV4 and IAM auth policies

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:17:39+00:00

### Short excerpt (up to 300 words)

> ┌─────────────────── Ingress VPC ───────────────────┐ See CONTRIBUTING for more

### README headings

- Authenticate and authorize external gRPC clients with ALB JWT verification and Amazon VPC Lattice
- Architecture
- Request flow
- Two SigV4 signing approaches
- Option 1 — Native AWS SDK signing (`proxy-sdk/`)
- Option 2 — Envoy signing filter (`proxy-envoy/`)
- Why not `aws-sigv4-proxy`?
- TLS between the ALB and the proxies
- How each proxy creates its certificate
- When the certificate is created
- How the private key stays out of storage
- Why a self-signed certificate is acceptable here
- For production
- Prerequisites
- AWS
- Local tooling
- A Docker Hub account and a read-only access token
- Deploy
- 1. Build and push the images
- Why `proxy-envoy/Dockerfile` is rendered rather than edited
- Useful flags
- 2. Deploy the stack
- 3. Verify end to end
- The 1:1 authorization mapping
- Repository layout
- Configuration
- Container environment variables
- Costs
- Clean up
- the cached Envoy image

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> ┌─────────────────── Ingress VPC ───────────────────┐

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 35,496 |
| Shell | 32,630 |
| Dockerfile | 9,460 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/Dockerfile (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: cryptography, grpcio, grpcio-health-checking, grpcio-reflection, protobuf
- proxy-envoy/Dockerfile (capture: captured)
- proxy-sdk/Dockerfile (capture: captured)
- proxy-sdk/requirements.txt (capture: captured) — dependency clues: botocore, certifi, cryptography, grpcio, grpcio-health-checking, grpcio-reflection, h11, h2, hpack, httpcore, httpx, hyperframe, idna, protobuf, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-10T22:02:51Z
- Last pushed: 2026-11-10T20:38:49Z
- Topics: amazon-ecs, application-load-balancer, application-loadbalancer, aws, envoy, envoyproxy, grpc, jwt, jwt-authentication, sigv4, vpc-lattice

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-grpc-alb-jwt-vpc-lattice)
- [README](https://github.com/aws-samples/sample-grpc-alb-jwt-vpc-lattice/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-grpc-alb-jwt-vpc-lattice/issues)
- [Releases](https://github.com/aws-samples/sample-grpc-alb-jwt-vpc-lattice/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
