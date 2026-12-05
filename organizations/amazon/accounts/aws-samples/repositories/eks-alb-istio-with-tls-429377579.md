# aws-samples/eks-alb-istio-with-tls

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/eks-alb-istio-with-tls](https://github.com/aws-samples/eks-alb-istio-with-tls)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/eks-alb-istio-with-tls/blob/main/README.md)
- README blob SHA: 11a04540d2e6c4417604f6bf42803e9595cbdbb3
- README bytes captured: 11911
- README truncated at capture limit: False
- Repository ID: 429377579
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository demonstrate how to configure end-to-end encryption on EKS platform using TLS certificate from Amazon Certificate Manager, AWS Application LoadBalancer and Istio as service mesh.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:34:35+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/aws-samples/eks-alb-istio-with-tls cd See CONTRIBUTING for more

### README headings

- Secure end-to-end traffic on EKS using TLS certificate in ACM, ALB and Istio
- Assumptions and pre-requisites:
- Install yelb application
- *Figure 01: Current State of Application*
- *Figure 02: Target state of Application*
- Install and configure Istio
- label default namespace
- delete existing pods so that Istio can inject sidecar
- get list of pods
- Generate self-signed TLS certificates
- Configure Istio Gateway and Virtual Services
- install and configure Istio gateway
- install and configure external service
- install and configure Istio virtual services for yelb
- Configure ALB Ingress Resource
- Create DNS record in Route53
- *Figure 03: Create DNS record*
- *Figure 04: Secured application with TLS*
- ****Cleaning up****
- remove label from default namespace
- install and configure Istio gateway
- install and configure external service
- install and configure Istio virtual services for yelb
- uninstall yelb application
- uninstall istio
- delete istio namespace
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install yelb application

> git clone https://github.com/aws-samples/eks-alb-istio-with-tls cd

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Unknown | Not captured |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- helm/ALB-Istio-TLS/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 64
- Forks at capture: 30
- Last updated: 2026-05-19T14:51:19Z
- Last pushed: 2023-08-30T21:38:11Z
- Topics: acm, alb, aws, eks, encryption, end-to-end-encryption, https, istio, kubernetes, load-balancer, tls, tls-certificate

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/eks-alb-istio-with-tls)
- [README](https://github.com/aws-samples/eks-alb-istio-with-tls/blob/main/README.md)
- [Issues](https://github.com/aws-samples/eks-alb-istio-with-tls/issues)
- [Releases](https://github.com/aws-samples/eks-alb-istio-with-tls/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
