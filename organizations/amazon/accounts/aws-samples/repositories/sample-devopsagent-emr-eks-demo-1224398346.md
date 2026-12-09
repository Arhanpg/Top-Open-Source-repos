# aws-samples/sample-devopsagent-emr-eks-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-devopsagent-emr-eks-demo](https://github.com/aws-samples/sample-devopsagent-emr-eks-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-devopsagent-emr-eks-demo/blob/main/README.md)
- README blob SHA: 6b4ea802e7b9fd7b8555311cb0d0bb4fe0486fd4
- README bytes captured: 27762
- README truncated at capture limit: False
- Repository ID: 1224398346
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:21:36+00:00

### Short excerpt (up to 300 words)

> Configure AWS credentials: aws See docs/SECURITY_CONSIDERATIONS.md for the

### README headings

- AWS DevOps Agent: Investigate Amazon EMR on Amazon EKS Spark Job Failures
- Table of Contents
- Walkthrough
- What You'll Learn
- Solution Architecture
- Private Connection — SHS MCP Flow
- MCP Server Connectivity Options
- Runbook MCP: Exposed via Amazon Bedrock AgentCore Runtime (OAuth)
- SHS MCP: Exposed via EKS.
- Getting Started
- Prerequisites
- Step 0: Amazon EMR on EKS Cluster
- For a different region: terraform apply -auto-approve -var region=us-east-1
- Step 1: One-Click Deployment
- Edit config.env and set: EKS_CLUSTER_NAME, EMR_VIRTUAL_CLUSTER_ID,
- JOB_EXECUTION_ROLE_ARN, AWS_REGION (follow the commands in config.env)
- Step 2: Verify Deployment
- Expected: spark-history-server (1/1) and shs-mcp-... (2/2)
- Should complete in ~50-90 seconds
- Open http://localhost:18080 in your browser (Ctrl+C to stop)
- AWS DevOps Agent Configuration
- Fault Injection Labs
- Setup
- Labs at a Glance
- Investigation Flow
- Lab 1: Spark OOM Failure
- Job fails in ~2-4 minutes
- Lab 2: Bad Column Reference
- Job fails in ~60 seconds
- Lab 3: Data Skew

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> Configure AWS credentials: aws

### Limitations and security: Security Considerations

> See docs/SECURITY_CONSIDERATIONS.md for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 88,853 |
| Python | 29,564 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- mcp_server/requirements.txt (capture: captured) — dependency clues: boto3, mcp, pydantic, pyyaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-09-11T16:22:14Z
- Last pushed: 2026-07-22T07:55:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-devopsagent-emr-eks-demo)
- [README](https://github.com/aws-samples/sample-devopsagent-emr-eks-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-devopsagent-emr-eks-demo/issues)
- [Releases](https://github.com/aws-samples/sample-devopsagent-emr-eks-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
