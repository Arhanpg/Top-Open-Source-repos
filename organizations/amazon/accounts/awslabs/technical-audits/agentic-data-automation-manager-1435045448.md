# awslabs/agentic-data-automation-manager

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/agentic-data-automation-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T16:01:24+00:00

## Project purpose

One MCP service, behind Amazon Bedrock AgentCore Gateway, that lets an agent search the schemas of every data source a user has connected and run statements against them as that user. The sample includes providers for Oracle (including Oracle Database@AWS), PostgreSQL and MySQL (Aurora or RDS), MariaDB, and Amazon Redshift. The sample documents Amazon Quick as the MCP client. API tools are also supported: ingest the schemas of your desired APIs and your users' agents can work with them, securely using the users' credentials (agents never see credentials or manage connections).

## Why this project is used

One MCP service, behind Amazon Bedrock AgentCore Gateway, that lets an agent search the schemas of every data source a user has connected and run statements against them as that user. The sample includes providers for Oracle (including Oracle Database@AWS), PostgreSQL and MySQL (Aurora or RDS), MariaDB, and Amazon Redshift. The sample documents Amazon Quick as the MCP client. API tools are also supported: ingest the schemas of your desired APIs and your users' agents can work with them, securely using the users' credentials (agents never see credentials or manage connections).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Shell, JavaScript, Dockerfile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @eslint/js, @mantine/core, @mantine/hooks, @mantine/notifications, @tabler/icons-react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, ag-grid-community, ag-grid-react, aws-amplify, aws-cdk-lib, aws-opentelemetry-distro, bedrock-agentcore, boto3, cdk-nag, constructs, cryptography, echarts, echarts-for-react, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, eslint-plugin-security, globals, postcss, postcss-preset-mantine, postcss-simple-vars, pyjwt, react, react-dom, react-markdown, strands-agents, typescript, typescript-eslint, vite
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: backend/app.py, frontend/app.py, backend/src/adam/__init__.py, backend/src/adam/agent_provider/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Lint and security scan: .pre-commit-config.yaml runs ruff and ESLint on commit, and Automated Security Helper (ASH) on push. ASH's configuration and its suppressions, each with a reason, are in .ash/.ash.yaml.
- Lint and security scan: pre-commit install --hook-type pre-commit --hook-type pre-push
- Lint and security scan: pre-commit run --all-files # ruff, ESLint
- Lint and security scan: pre-commit run ash-simple-scan --all-files --hook-stage pre-push
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/agentic-data-automation-manager/blob/main/README.md
- README SHA: cd83a407c0a5dcfcc00947038b437a31dfc19efd
- Manifests: backend/requirements.txt, frontend/requirements.txt, backend/src/pyproject.toml, frontend/src/adam_ui/package.json, backend/src/adam/agent_provider/agent_runtime/Dockerfile, backend/src/adam/agent_provider/agent_runtime/requirements.txt
- Sampled source files: backend/app.py, frontend/app.py
- Git tree state: captured
- Evidence fingerprint: af507215cd1db9cdcc4da308e33a1992f5d63af7c240d39c21800b9dafbf2738

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
