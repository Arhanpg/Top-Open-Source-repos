# aws-samples/apigateway-vpcendpoints

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/apigateway-vpcendpoints](https://github.com/aws-samples/apigateway-vpcendpoints)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/apigateway-vpcendpoints/blob/main/README.md)
- README blob SHA: 354d86f808d7a92d5753212aa9ce4f57a14fe712
- README bytes captured: 5877
- README truncated at capture limit: False
- Repository ID: 366089727
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository demonstrates an approach to set up a central API Gateway with integrations to multiple APIs in different AWS accounts, using VPC Endpoints. All of the network traffic from the Central HTTP ApiGateway is private, using PrivateLink via the VPC Endpoints and VPC Endpoint Services which are created in the providing accounts.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T20:05:08+00:00

### Short excerpt (up to 300 words)

> This repository demonstates an If you already have This project uses the See CONTRIBUTING for more

### README headings

- Private cross-account APIs with Amazon API Gateway and AWS PrivateLink
- Security
- License
- Introduction
- Requirements
- Quickstart
- Setup
- Directory layout
- Useful commands

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> This repository demonstates an

### Getting started and usage: Quickstart

> If you already have

### Technology and requirements: Requirements

> This project uses the

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 27,853 |
| Go | 6,427 |
| Shell | 3,320 |
| Batchfile | 1,311 |
| Makefile | 998 |
| Dockerfile | 649 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: flake8, mypy, yapf
- apigw-vpce-helpers/setup.py (capture: captured)
- ec2-provider/Makefile (capture: captured)
- ec2-provider/requirements.txt (capture: captured)
- ec2-provider/setup.py (capture: captured)
- ecs-provider/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 23
- Forks at capture: 6
- Last updated: 2026-03-02T23:40:47Z
- Last pushed: 2021-05-19T21:52:44Z
- Topics: api-gateway, cdk, privatelink, vpc-endpoints

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/apigateway-vpcendpoints)
- [README](https://github.com/aws-samples/apigateway-vpcendpoints/blob/main/README.md)
- [Issues](https://github.com/aws-samples/apigateway-vpcendpoints/issues)
- [Releases](https://github.com/aws-samples/apigateway-vpcendpoints/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
