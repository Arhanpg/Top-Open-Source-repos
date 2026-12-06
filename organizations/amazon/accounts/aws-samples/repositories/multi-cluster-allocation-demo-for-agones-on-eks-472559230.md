# aws-samples/multi-cluster-allocation-demo-for-agones-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/multi-cluster-allocation-demo-for-agones-on-eks](https://github.com/aws-samples/multi-cluster-allocation-demo-for-agones-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/multi-cluster-allocation-demo-for-agones-on-eks/blob/main/README.md)
- README blob SHA: 5f12a6e7b244f91775a5fe9f49c1a866ddc1764c
- README bytes captured: 10437
- README truncated at capture limit: False
- Repository ID: 472559230
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Terraform code to deploy multi-cluster configuration Agones on Amazon EKS

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T22:57:20+00:00

### Short excerpt (up to 300 words)

> terraform init The architecture overview of You must install the See CONTRIBUTING for more

### README headings

- Multi-cluster allocation demo for Agones on EKS
- Architecture / How it works
- Steps to Deploy
- Prerequisites
- Check Terraform parameters
- Deploy
- Install required modules
- deploy to your account
- Usage
- Connect to a game server
- you will get a output like below
- get IP address and PORT number from the above output
- now you can send some message and see ACK is returned
- Allocate a game server
- Try to run above command several times
- You can see some DGS pods are allocated
- get certificates locally
- Using go example code for gRPC interface
- Using curl for REST interface
- Open Kubernetes Dashboard
- Now, open http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:https/proxy/#/login
- Retrieve access token by the below command:
- Monitor logs and metrics in CloudWatch
- Add more DGS clusters
- Add this
- Don't forget to edit also this variable
- Clean up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install required modules

> terraform init

### Architecture and design: Architecture / How it works

> The architecture overview of

### Technology and requirements: Prerequisites

> You must install the

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 40,795 |
| Go | 3,234 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- example/go.mod (capture: captured) — dependency clues: agones.dev/agones, github.com/golang/protobuf, github.com/grpc-ecosystem/grpc-gateway, github.com/pkg/errors, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto, google.golang.org/grpc, google.golang.org/protobuf

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 23
- Forks at capture: 4
- Last updated: 2026-07-13T10:12:10Z
- Last pushed: 2025-04-16T23:21:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/multi-cluster-allocation-demo-for-agones-on-eks)
- [README](https://github.com/aws-samples/multi-cluster-allocation-demo-for-agones-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/multi-cluster-allocation-demo-for-agones-on-eks/issues)
- [Releases](https://github.com/aws-samples/multi-cluster-allocation-demo-for-agones-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
