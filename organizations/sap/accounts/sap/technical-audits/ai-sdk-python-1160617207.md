# SAP/ai-sdk-python

- Company: SAP
- GitHub account: [SAP](https://github.com/SAP)
- Repository: https://github.com/SAP/ai-sdk-python
- Default branch inspected: main
- Repository ID: 1160617207
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary package/build manifests and selected implementation files inspected; no build, test, runtime, provider API call, deployment, benchmark or security run executed.
- Confidence: high for documented purpose/features; medium for dependency/runtime categorization.

## Project purpose

SAP Cloud SDK for AI (Python) is the official Python SDK for SAP AI Core, SAP Generative AI Hub and the Orchestration Service. The monorepo contains three packages: the base API client, the AI Core SDK and the Generative AI Hub SDK.

## Why this project is used

Python applications use the packages to authenticate to SAP AI Core, manage AI Core resources and invoke generative AI model/provider endpoints through a consistent client interface, with optional LangChain integrations and orchestration-service support.

## Core features

- **Three package layers:** The repository publishes `sap-ai-sdk-base`, `sap-ai-sdk-core` and `sap-ai-sdk-gen` as separate but related Python packages.
- **AI Core resource clients:** The base package includes typed resource clients/models for artifacts, configurations, deployments, executables, executions, execution schedules, health, metadata, metrics, resource groups, scenarios and versions.
- **Generative AI Hub model access:** The `sap-ai-sdk-gen` package provides the Generative AI Hub SDK and supports a default OpenAI integration plus optional Google and Amazon provider extras.
- **LangChain integration:** The generative package manifest declares LangChain core/classic/OpenAI packages and provider-specific LangChain integrations for selected extras.
- **AI Core command-line interface:** The core package exposes an `aicore` console script mapped to its CLI module.
- **SDK development and tests:** The monorepo provides uv workspace management, Make targets for install, formatting, linting, license checks, unit/integration tests and API documentation generation.
- **Sample-code server:** A sample-code workspace can be started locally with Uvicorn after configuring SAP AI Core service-key environment variables and the required model deployments.

## Technology stack

- Languages: Python, Makefile, Shell
- Frameworks/libraries: SAP AI Core SDK; SAP Generative AI Hub SDK; SAP Orchestration Service integration; LangChain integration; HTTPX
- Dependencies: sap-ai-sdk-base, sap-ai-sdk-core, sap-ai-sdk-gen, httpx, pydantic, requests, click, dacite, overloading, openai, langchain, langchain-classic, langchain-openai, google-genai (optional), boto3 / aiobotocore (optional)
- Build/package tools: uv workspace; Python pyproject.toml / setuptools; Make; Ruff; Pylint; pytest; Sphinx
- Runtimes: Python >=3.11 for the repository workspace; published package metadata declares >=3.9 for individual base/core/gen packages
- Databases/storage: Not established / not applicable
- Infrastructure: SAP AI Core service credentials and resource groups; SAP Generative AI Hub provider integrations; SAP Orchestration Service deployments
- Platforms: Python applications on Linux, macOS and Windows as shown in package classifiers

## Setup and usage

- Install the default Generative AI Hub client with `pip install sap-ai-sdk-gen`; install provider extras using forms such as `pip install "sap-ai-sdk-gen[google,amazon]"` or `[all]`.
- Configure SAP AI Core client ID, client secret, authentication URL and base URL; configure a resource group and deploy the required orchestration/model deployments for sample-code use.
- For development, the README documents `make install`, `make format`, `make lint`, `make test` and `make test-integration`; the repository uses uv workspaces.
- The base package provides typed resource clients, while the core package includes the `aicore` CLI and generative package provides model-provider integrations.
- README, root/package pyproject manifests and base resource-client file inventory were inspected; no SDK install, SAP service call, integration test or sample server was run.

## Limitations and caveats

- The SDK requires valid SAP AI Core credentials, configured resource groups and active model/orchestration deployments; the local sample server cannot operate from code alone.
- Provider-specific extras add dependencies and may require separate provider configuration/credentials.
- The repo workspace and published packages declare different Python minimums: workspace root requires Python >=3.11 while package metadata for base/core/gen declares >=3.9; use the published package metadata and current vendor guidance for a specific deployment.
- No network requests to SAP AI Core/Generative AI Hub, no model invocation and no integration test were executed.

## Evidence and provenance

- Upstream README: https://github.com/SAP/ai-sdk-python/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `621e8a82a910f228170d0d60525ee5daea877144`
- Manifest(s) inspected: pyproject.toml; packages/base/pyproject.toml; packages/core/pyproject.toml; packages/gen/pyproject.toml
- Selected implementation files inspected: packages/base/ai_api_client_sdk/resource_clients/*, packages/core and packages/gen
- Company/account mapping: verified in `config/company_accounts.csv`; where the upstream project itself identifies a different foundation/maintainer context, that distinction is stated above.
- This is a manual documentation/manifest and selected-source review, not an exhaustive code, build, test, security or performance audit.
