# Azure/ai-infrastructure-on-azure

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/ai-infrastructure-on-azure
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:46:17+00:00

## Project purpose

1. Overview 2. Infrastructure References Catalog 3. Storage References Catalog 4. AI Training Example Catalog 5. Infrastructure Validation Catalog 6. Scheduling and Workload Management 7. Utilities Catalog 8. AI Infrastructure MCP Server 9. Contributing 10. Trademarks 11. Contributors

## Why this project is used

This repositories contains examples and best practices for AI workloads on Azure

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Python, Bicep, Go Template, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: fastmcp, paramiko, pytest
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: tools/ai-infrastructure-mcp/ai_infrastructure_mcp/server.py, infrastructure_references/aks/scripts/deploy-aks.sh, infrastructure_references/azure_cyclecloud_workspace_for_slurm/scripts/deploy-ccws.sh, infrastructure_validations/aks/NHC/docker/aznhc_entrypoint.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/ai-infrastructure-on-azure/blob/main/README.md
- README SHA: 7c3fa309e3805fe45393e592f356c3d017216903
- Manifests: tools/ai-infrastructure-mcp/requirements.txt, examples/llm-foundry/docker/Dockerfile, examples/megatron-lm/GPT3-175B/docker/Dockerfile, infrastructure_validations/aks/NCCL/docker/Dockerfile, infrastructure_validations/aks/NHC/docker/Dockerfile
- Sampled source files: tools/ai-infrastructure-mcp/ai_infrastructure_mcp/server.py, infrastructure_references/aks/scripts/deploy-aks.sh, infrastructure_references/azure_cyclecloud_workspace_for_slurm/scripts/deploy-ccws.sh, infrastructure_validations/aks/NHC/docker/aznhc_entrypoint.sh
- Git tree state: captured
- Evidence fingerprint: 4b466a84bf24c4762763bb14a9dbf78fa53d92daf897d2145177ce65f9811ea5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
