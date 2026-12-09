# aws-samples/sample-code-for-government-data-platform-with-ai-agents-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-for-government-data-platform-with-ai-agents-on-aws](https://github.com/aws-samples/sample-code-for-government-data-platform-with-ai-agents-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-for-government-data-platform-with-ai-agents-on-aws/blob/main/README.md)
- README blob SHA: 9fdce97dd6af73b2bd42f66104c113ea6648bd2a
- README bytes captured: 15527
- README truncated at capture limit: False
- Repository ID: 1405581108
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Agentic data platform for UK government data on AWS. Bedrock AgentCore agents (Strands) turn natural language into SQL over a medallion lakehouse: Amazon S3, AWS Glue, S3 Tables (Iceberg) and Redshift Serverless. MCP gateway, GOV.UK web app on ECS Fargate, deployed with Terraform and CodePipeline.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:06:01+00:00

### Short excerpt (up to 300 words)

> Terraform 1.14+ AWS CLI See CONTRIBUTING for more

### README headings

- Government Data Platform with AI Agents
- Prerequisites
- Deployment
- Configuration
- bootstrap/terraform.tfvars
- deploy/terraform-live/terraform.tfvars
- 1. Clone and set credentials
- 2. Set the region and models
- 3. Set the prefix and region for bootstrap
- 4. Run bootstrap
- 5. Watch the pipeline
- 6. Create a sign-in
- 7. Load the data
- 8. Make changes
- Project structure
- Using Kiro
- Documentation
- Clean up
- Data sources and licences
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> Terraform 1.14+ AWS CLI

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 379,440 |
| HCL | 277,674 |
| HTML | 97,497 |
| JavaScript | 66,455 |
| Dockerfile | 2,773 |
| SCSS | 468 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- deploy/agent-geospatial/Dockerfile (capture: captured)
- deploy/agent-geospatial/requirements.txt (capture: captured) — dependency clues: ag-ui-protocol, ag-ui-strands, aws-opentelemetry-distro, bedrock-agentcore, boto3, numpy, rasterio, starlette, strands-agents
- deploy/agent-main/Dockerfile (capture: captured)
- deploy/agent-main/requirements.txt (capture: captured) — dependency clues: ag-ui-protocol, ag-ui-strands, aws-opentelemetry-distro, bedrock-agentcore, boto3, starlette, strands-agents
- deploy/agent-walkthrough/Dockerfile (capture: captured)
- deploy/agent-walkthrough/requirements.txt (capture: captured) — dependency clues: ag-ui-protocol, ag-ui-strands, aws-opentelemetry-distro, bedrock-agentcore, boto3, starlette, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 11
- Forks at capture: 1
- Last updated: 2026-12-06T07:40:06Z
- Last pushed: 2026-12-06T05:00:35Z
- Topics: ai-agents, amazon-bedrock, amazon-redshift, apache-iceberg, aws-glue, bedrock-agentcore, govuk, lakehouse, public-sector, s3-tables, strands-agents, terraform, uk-government

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-for-government-data-platform-with-ai-agents-on-aws)
- [README](https://github.com/aws-samples/sample-code-for-government-data-platform-with-ai-agents-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-for-government-data-platform-with-ai-agents-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-code-for-government-data-platform-with-ai-agents-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
