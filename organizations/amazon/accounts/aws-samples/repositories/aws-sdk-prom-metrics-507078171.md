# aws-samples/aws-sdk-prom-metrics

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-sdk-prom-metrics](https://github.com/aws-samples/aws-sdk-prom-metrics)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-sdk-prom-metrics/blob/main/README.md)
- README blob SHA: b4d7dd73948c49f8f5bf735c895f22d8fc4e1f13
- README bytes captured: 21679
- README truncated at capture limit: False
- Repository ID: 507078171
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Enhance Operational Insight by Converting the Output of any AWS SDK Commands to Prometheus Metrics

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T12:31:02+00:00

### Short excerpt (up to 300 words)

> The AWS control plane All the required development See CONTRIBUTING for more

### README headings

- Summary
- Usage Types
- Container Only
- Deployment to an EKS Cluster
- Install the required Build Tools
- Baseline Tools
- Tools for Deployment to an EKS Cluster
- Setup our build environment
- Baseline Setup
- Deployment to an EKS Cluster Setup
- If you don't already have an EKS Cluster with Prometheus and Grafana
- Testing our configuration file
- HELP awscli_remaining_ips Remaining IP Addresses for Subnet # TYPE awscli_remaining_ips gauge awscli_remaining_ips{subnet_id="subnet-abcd1234",availability_zone="us-east-1f",availability_zone_id="use1-az5"} 8126 awscli_remaining_ips{subnet_id="subnet-efgh5678",availability_zone="us-east-1c",availability_zone_id="use1-az6"} 8187
- Build a container
- Deploy to EKS
- Push the container image to ECR
- Update your configuration file
- Deploy the role
- Deploy the Kubernetes Deployment!
- In Prometheus
- Expanding on the examples provided
- Identify the SDK Library
- Identify the SDK Client
- Identify the SDK Command to run
- Identify what values I want from the command
- Create a JSON pointer
- Putting it all together
- HELP awssdk_efs_provisioned_throughput Provisioned Throughput of our EFS Filesystems in MiB/s
- TYPE awssdk_efs_provisioned_throughput gauge
- Create a PR with your example configuration file describing your use-case!

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Summary

> The AWS control plane

### Getting started and usage: Install the required Build Tools

> All the required development

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 24,008 |
| JavaScript | 2,385 |
| Makefile | 2,282 |
| Dockerfile | 133 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- package.json (capture: captured) — dependency clues: @kubernetes/client-node, @types/express, @types/node, ajv, aws-cdk, aws-cdk-lib, constructs, express, json-schema-faker, json-stable-stringify, jsonpath-plus, prom-client, source-map-support, ts-json-schema-generator, ts-node, typescript, yaml
- executor/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 2
- Last updated: 2025-03-13T07:51:49Z
- Last pushed: 2026-07-24T03:23:39Z
- Topics: aws, aws-eks, aws-sdk, aws-sdk-javascript-v3, cdk, grafana, grafana-dashboard, nodejs, prometheus, prometheus-metrics

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-sdk-prom-metrics)
- [README](https://github.com/aws-samples/aws-sdk-prom-metrics/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-sdk-prom-metrics/issues)
- [Releases](https://github.com/aws-samples/aws-sdk-prom-metrics/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
