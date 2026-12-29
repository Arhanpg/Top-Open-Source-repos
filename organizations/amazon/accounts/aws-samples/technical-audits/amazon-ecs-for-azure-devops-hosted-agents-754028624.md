# aws-samples/amazon-ecs-for-azure-devops-hosted-agents

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ecs-for-azure-devops-hosted-agents
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T09:57:32+00:00

## Project purpose

AWS offers various services to build and deploy applications, including AWS CodeBuild, AWS CodePipeline, and Amazon CodeCatalyst. If you’re using Microsoft’s Azure DevOps, you can also use Azure Pipelines to build and release applications on AWS. Azure Pipelines works with both the cloud-based Azure DevOps Services and the on-premises Azure DevOps Server.

## Why this project is used

AWS offers various services to build and deploy applications, including AWS CodeBuild, AWS CodePipeline, and Amazon CodeCatalyst. If you’re using Microsoft’s Azure DevOps, you can also use Azure Pipelines to build and release applications on AWS. Azure Pipelines works with both the cloud-based Azure DevOps Services and the on-premises Azure DevOps Server.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: modules/lambda/src/package/package.sh, ado_agent_repo/start.sh, lambda_src/ecs_create_task/lambda_function.py, lambda_src/ecs_get_task/lambda_function.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ecs-for-azure-devops-hosted-agents/blob/main/README.md
- README SHA: e6c19368965feec99e59c8f36442cedb978d84d3
- Manifests: ado_agent_repo/Dockerfile
- Sampled source files: modules/lambda/src/package/package.sh, ado_agent_repo/start.sh, lambda_src/ecs_create_task/lambda_function.py, lambda_src/ecs_get_task/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: f61f56758105409ae6b0cd23ae00aeb178de5447996e75651f6df148d7a31156

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
