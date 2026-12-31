# aws-samples/amazon-eks-with-f5lb-for-cnf

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-with-f5lb-for-cnf
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:57:36+00:00

## Project purpose

When a specific EKS application such as telecom network function (container-based network function: CNF) requires Layer4 load balancer in the Outposts environment or requires to support SCTP like protocols (which are not supported by AWS NLB), then F5 BIGIP load balacner can be an option to be used in EKS environment along with F5 CIS (Container Ingress Service) and FIC (F5 IP address management) modules. This repository is to provide some examples of deployment for F5 BIGIP VE LB on AWS environment, especially with being integrated to Amazon EKS to expose a service through Load Balacner to the outside of EKS clsuter.

## Why this project is used

When a specific EKS application such as telecom network function (container-based network function: CNF) requires Layer4 load balancer in the Outposts environment or requires to support SCTP like protocols (which are not supported by AWS NLB), then F5 BIGIP load balacner can be an option to be used in EKS environment along with F5 CIS (Container Ingress Service) and FIC (F5 IP address management) modules. This repository is to provide some examples of deployment for F5 BIGIP VE LB on AWS environment, especially with being integrated to Amazon EKS to expose a service through Load Balacner to the outside of EKS clsuter.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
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

- Installation Steps: * Please refer to AWS blog (link TBD) for detail.
- Installation Steps: * Rune the CloudFormation for BIGIP instantiation.
- Installation Steps: * Configuring CFE for high-availability according to the environment.
- Installation Steps: * Deploy CIS and FIC (kubectl).
- Installation Steps: * Service type=loadbalancer or TransportServer creation for EKS cluster.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-with-f5lb-for-cnf/blob/main/README.md
- README SHA: 26a42d1cdfe08abac0779c6f35ce0d835ac15c55
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: a29295be7302e16d881befd34d5feee5903d393b57e9e9576698d4357f4c6075

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
