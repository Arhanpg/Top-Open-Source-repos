# Azure/AzurePolicyAgents

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AzurePolicyAgents
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:12:52+00:00

## Project purpose

A comprehensive toolkit for automated Azure Policy development, testing, and validation using GitHub Actions and Azure AI Foundry agents.

## Why this project is used

Agents for Azure Policy development, testing, and implementation

## Core features

- **🔄 Automated GitHub Workflows**: Deploy and test policies on PR creation with AI-powered analysis: **🔄 Automated GitHub Workflows**: Deploy and test policies on PR creation with AI-powered analysis
  - Evidence: README.md#✨ Key Features
- **🤖 AI-Powered Policy Analysis**: Generate intelligent test scenarios and validate policy behavior: **🤖 AI-Powered Policy Analysis**: Generate intelligent test scenarios and validate policy behavior
  - Evidence: README.md#✨ Key Features
- **🛠️ Development Tools**: Bicep templates, PowerShell utilities, and VS Code integration: **🛠️ Development Tools**: Bicep templates, PowerShell utilities, and VS Code integration
  - Evidence: README.md#✨ Key Features
- **📊 Detailed Reporting**: Comprehensive feedback on policy effectiveness and best practices: **📊 Detailed Reporting**: Comprehensive feedback on policy effectiveness and best practices
  - Evidence: README.md#✨ Key Features

## Technology stack

- Languages: PowerShell, Bicep, HCL, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/scripts/get-changed-files.sh

## Setup and usage

- 🚀 Quick Start: 1. **Use this repository as a template** to create your own Azure Policy Agents repository
- 🚀 Quick Start: 2. **Deploy the Azure AI infrastructure** using the provided Bicep templates
- 🚀 Quick Start: 3. **Configure GitHub authentication** with federated identity credentials
- 🚀 Quick Start: 4. **Add your policy definitions** to the policyDefinitions/ folder
- 🚀 Quick Start: 5. **Create pull requests** to automatically test your policies
- 🚀 Quick Start: **Prerequisites**: Azure subscription with Owner permissions, Azure CLI or PowerShell
- 🚀 Quick Start: 📖 **Complete Setup Guide** - Step-by-step instructions with commands and screenshots

## Limitations and caveats

- 🌟 Current Limitations: - Only supports JSON policy definition files in policyDefinitions/ folder
- 🌟 Current Limitations: - Requires manual setup of Azure AI Foundry infrastructure via Bicep deployment
- 🌟 Current Limitations: - AI-generated tests are simulated and may not cover all real-world scenarios
- 🌟 Current Limitations: - Limited to pull request and main branch workflow triggers
- 🌟 Current Limitations: - Requires federated identity configuration for each repository

## Evidence and provenance

- README: https://github.com/Azure/AzurePolicyAgents/blob/main/README.md
- README SHA: ae2e114c457f899df0e219bdac3528d6d9583541
- Manifests: .devcontainer/Dockerfile
- Sampled source files: .github/scripts/get-changed-files.sh
- Git tree state: captured
- Evidence fingerprint: eb8e130afdd843b7cc01cca835b4515f47fb2ced653c8ccadd7aca9bbdb81783

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
