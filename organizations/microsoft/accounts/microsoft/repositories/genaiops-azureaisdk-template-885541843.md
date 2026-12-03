# microsoft/genaiops-azureaisdk-template

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/genaiops-azureaisdk-template](https://github.com/microsoft/genaiops-azureaisdk-template)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/genaiops-azureaisdk-template/blob/main/readme.MD)
- README blob SHA: d9517d9871ed72003010af80ad78e73afa55aeb2
- README bytes captured: 12725
- README truncated at capture limit: False
- Repository ID: 885541843
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Implement GenAIOps using Azure AI Foundry with ease and jumpstart

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T12:34:50+00:00

### Short excerpt (up to 300 words)

> The GenAIOps accelerator is Push your code to Before getting started, ensure

### README headings

- GenAIOps Accelerator using Azure AI Foundry
- Azure AI Foundry GenAIOps Features
- Inner Loop - Experimentation and Evaluation
- Outer Loop - Deployment and Inference
- Platform Capabilities
- Table of Contents
- 1. Introduction
- 2. Repository Structure
- 3. Prerequisites
- 4. Local Execution
- Step 1: Clone the Repository
- 5. GitHub Execution
- 5.1 PR Validation Workflow (math_coding_pr_workflow.yaml)
- 5.2 CI/CD Dev Workflow (math_coding_ci_dev_workflow.yaml)
- 5.3: Configure GitHub Secrets for each environment (pr, dev, test, prod etc):
- 5.4: Push Code to GitHub from feature branch
- Key features of the GitHub workflows:
- Reusable Workflows:
- Input Parameters:
- Triggers:
- Path Filtering:
- 6. Configuration Files
- experiment.yaml
- Name of the experiment. Must match use case folder name
- Description of what the experiment does
- Path to the flow definition file. Must match the folder structure
- Function to be called when flow starts. Must math the flow definition
- List of available connection configurations. Uses Environment Variables for secrets
- These secrets are defined in .env file and github secrets
- These connections are referred in experiments and evaluations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 1. Introduction

> The GenAIOps accelerator is

### Features and capabilities: 5.4: Push Code to GitHub from feature branch

> Push your code to

### Technology and requirements: 3. Prerequisites

> Before getting started, ensure

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 111,160 |
| Shell | 18,867 |
| HCL | 11,574 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- math_coding/requirements.txt (capture: captured) — dependency clues: azure-monitor-opentelemetry
- math_coding_agent/requirements.txt (capture: captured) — dependency clues: azure-monitor-opentelemetry
- math_coding_agent_semantic_kernel/requirements.txt (capture: captured) — dependency clues: azure-monitor-opentelemetry
- llmops/deployment/function_template/requirements.txt (capture: captured) — dependency clues: azure-ai-evaluation, azure-ai-inference, azure-ai-ml, azure-ai-projects, azure-functions, azure-identity, azure-monitor-opentelemetry, opentelemetry-instrumentation-fastapi, opentelemetry-instrumentation-openai-v2, opentelemetry-instrumentation-requests, opentelemetry-instrumentation-urllib, opentelemetry-instrumentation-urllib3, python-dotenv, semantic-kernel

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 27
- Forks at capture: 41
- Last updated: 2026-10-02T19:19:31Z
- Last pushed: 2026-07-10T12:55:51Z
- Topics: ai, azure, deployment, evaluation, experimentation, foundry, genaiops, llmops

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/genaiops-azureaisdk-template)
- [README](https://github.com/microsoft/genaiops-azureaisdk-template/blob/main/readme.MD)
- [Issues](https://github.com/microsoft/genaiops-azureaisdk-template/issues)
- [Releases](https://github.com/microsoft/genaiops-azureaisdk-template/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
