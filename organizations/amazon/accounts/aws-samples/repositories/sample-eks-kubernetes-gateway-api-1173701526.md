# aws-samples/sample-eks-kubernetes-gateway-api

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-kubernetes-gateway-api](https://github.com/aws-samples/sample-eks-kubernetes-gateway-api)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-kubernetes-gateway-api/blob/main/README.md)
- README blob SHA: 70337a5308fd67aa27ba959d1475ddf9d3f96808
- README bytes captured: 16330
- README truncated at capture limit: False
- Repository ID: 1173701526
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:05:37+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- Streamline Amazon EKS Application Networking with Gateway API
- What this sample shows
- Architecture
- Prerequisites
- Tools
- AWS Account
- Required Configuration
- Quick deploy
- 1. Configure
- 2. Deploy
- 3. Tear down
- Recommended Deployment
- Step 1: Infrastructure, clusters, and application services
- Edge cluster
- Backend A cluster
- Backend B cluster
- Step 2: Create the ALB (north-south)
- Wait for PROGRAMMED = True and an ADDRESS to appear
- Step 3: Create the VPC Lattice services (east-west)
- Wait for the application-networking.k8s.aws/lattice-service-arn annotation to appear
- Backend B: Cart service
- Edge: Payments service
- VPC Lattice CNAMEs in the private hosted zone
- Deep dives
- Repository Structure
- Related Resources
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 54,193 |
| Shell | 49,512 |
| TypeScript | 42,863 |
| Python | 20,557 |
| Dockerfile | 1,954 |
| HTML | 375 |
| CSS | 180 |
| JavaScript | 81 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- app/bff/Dockerfile (capture: captured)
- app/bff/requirements.txt (capture: captured) — dependency clues: botocore, fastapi, httpx, uvicorn
- app/cart/Dockerfile (capture: captured)
- app/cart/requirements.txt (capture: captured) — dependency clues: botocore, fastapi, httpx, uvicorn
- app/catalog/Dockerfile (capture: captured)
- app/catalog/requirements.txt (capture: captured) — dependency clues: fastapi, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 1
- Last updated: 2026-11-01T18:28:54Z
- Last pushed: 2026-11-01T18:28:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-kubernetes-gateway-api)
- [README](https://github.com/aws-samples/sample-eks-kubernetes-gateway-api/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-kubernetes-gateway-api/issues)
- [Releases](https://github.com/aws-samples/sample-eks-kubernetes-gateway-api/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
