# aws-samples/amazon-bedrock-agents-healthcare-lifesciences

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-bedrock-agents-healthcare-lifesciences
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:42:34+00:00

## Project purpose

A library of healthcare and life sciences domain capabilities — reference agents with best practices, reusable skills, and MCP-based tools — serving builders in their IDEs, researchers in Amazon Quick, and developers deploying to AWS.

## Why this project is used

A library of healthcare and life sciences domain capabilities — reference agents with best practices, reusable skills, and MCP-based tools — serving builders in their IDEs, researchers in Amazon Quick, and developers deploying to AWS.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, Shell, TypeScript, HTML, JavaScript, CSS, Dockerfile, Makefile, Nextflow
- Frameworks/libraries: Unknown / not established
- Dependency names: @astrojs/mdx, @astrojs/starlight, @aws-sdk/client-bedrock, @aws-sdk/client-bedrock-agent, @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-bedrock-runtime, @aws-sdk/credential-providers, @tailwindcss/postcss, @types/node, @types/react, @types/react-dom, PyJWT, PyYAML, astro, aws-cdk, aws-opentelemetry-distro, awscli, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, certifi, charset-normalizer, datasets, dotenv, fastmcp, framer-motion, idna, jmespath, matplotlib, mcp, mermaid, next, numpy, opensearch-py, pandas, pyarrow, pydantic, python-dateutil, react, react-dom, requests, retrying, rich, s3transfer, sharp, six, strands-agents, strands-agents-tools, streamlit, streamlit-cookies-controller, tailwindcss, termcolor, typescript, urllib3, uv
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: agents_catalog/34-sila2-lab-automation-agent/src/bridge/devices_generated/lab_devices/__main__.py, agents_catalog/34-sila2-lab-automation-agent/src/bridge/devices_generated/lab_devices/server.py, agents_catalog/34-sila2-lab-automation-agent/src/bridge/main.py, agents_catalog/34-sila2-lab-automation-agent/src/devices/server.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Platform Guides: Per-platform setup instructions to connect skills and MCP servers to your preferred AI tool.
- Platform Guides: | Claude Code | platforms/claude-code/ |
- Platform Guides: | Amazon Quick | platforms/amazon-quick/ |
- Platform Guides: | Kiro | platforms/kiro/ |
- 2. Follow platform-specific setup: cat platforms/claude-code/README.md # or platforms/kiro/
- 2. Follow platform-specific setup: Setup installs HCLS skills, connects MCP servers, and enables natural language queries like:
- 2. Follow platform-specific setup: > "Look up human insulin protein and give me the UniProt ID"
- 2. Follow platform-specific setup: > "What diseases are associated with EGFR?"

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-bedrock-agents-healthcare-lifesciences/blob/main/README.md
- README SHA: 9b6f016330e3a33c7eb5a7366080bed545db625b
- Manifests: docs/package.json, oncology-semantic-hub/requirements.txt, ui/Dockerfile, ui/package.json, agentcore_template/agent/requirements.txt, agents_catalog/00-Notebook-environment/requirements.txt
- Sampled source files: agents_catalog/34-sila2-lab-automation-agent/src/bridge/devices_generated/lab_devices/__main__.py, agents_catalog/34-sila2-lab-automation-agent/src/bridge/devices_generated/lab_devices/server.py, agents_catalog/34-sila2-lab-automation-agent/src/bridge/main.py, agents_catalog/34-sila2-lab-automation-agent/src/devices/server.py
- Git tree state: captured
- Evidence fingerprint: 44cee58ad26e203ba4f5ffd5b1e331be14e02b5754c0414ea8ef928754384e2c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
