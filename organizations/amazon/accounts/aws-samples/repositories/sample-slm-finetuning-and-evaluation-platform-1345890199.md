# aws-samples/sample-slm-finetuning-and-evaluation-platform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-slm-finetuning-and-evaluation-platform](https://github.com/aws-samples/sample-slm-finetuning-and-evaluation-platform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-slm-finetuning-and-evaluation-platform/blob/main/README.md)
- README blob SHA: 7e6047587849f9355bb5d5b6e198cb461e85fc9a
- README bytes captured: 34906
- README truncated at capture limit: False
- Repository ID: 1345890199
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Race several fine-tuned small language models against each other: train candidates in parallel on your own dataset, score them all on one shared held-out split, and rank them against frontier Amazon Bedrock baselines on quality and measured cost. Two training engines on Amazon SageMaker AI. One cdk deploy.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:40:01+00:00

### Short excerpt (up to 300 words)

> A dataset goes in Also needed before the Report a suspected vulnerability

### README headings

- SLM fine-tuning and evaluation platform
- What it looks like
- Sample code disclaimer
- Architecture
- The fine-tuning race
- Model catalog and training methods
- AI agents
- Repository layout
- Prerequisites
- Deploy
- Create the first user
- Training images
- Optional: Docker Hub access token
- Create a Docker Hub personal access token (Public Repo Read-only is enough), then:
- the ecr-pullthroughcache/ name prefix is required by ECR, and the value must be
- JSON with username and accessToken keys.
- Optional: Hugging Face token
- Deploy the agent runtime
- Run locally
- Cost
- Anonymized data collection
- Opting out, and the conflict with forking
- Cleanup
- Dataset format
- UI pages
- Security
- Licenses
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> A dataset goes in

### Technology and requirements: Prerequisites

> Also needed before the

### Limitations and security: Security

> Report a suspected vulnerability

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,811,778 |
| TypeScript | 960,055 |
| Shell | 24,751 |
| Dockerfile | 7,589 |
| HTML | 422 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, strands-agents
- agent/requirements.txt (capture: captured) — dependency clues: annotated-types, anyio, attrs, bedrock-agentcore, boto3, botocore, certifi, cffi, click, colorama, cryptography, docstring-parser, exceptiongroup, h11, httpcore, httpx, httpx-sse, idna, jmespath, jsonschema
- backend/Dockerfile (capture: captured)
- backend/pyproject.toml (capture: captured) — dependency clues: boto3, fastapi, mangum, pydantic, python-multipart, pyyaml, sagemaker, uvicorn
- container/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @cloudscape-design/chat-components, @cloudscape-design/code-view, @cloudscape-design/collection-hooks, @cloudscape-design/components, @cloudscape-design/global-styles, @lobehub/icons, @types/react, @types/react-dom, @vitejs/plugin-react, react, react-dom, recharts, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-09-29T11:45:46Z
- Last pushed: 2026-11-24T09:32:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-slm-finetuning-and-evaluation-platform)
- [README](https://github.com/aws-samples/sample-slm-finetuning-and-evaluation-platform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-slm-finetuning-and-evaluation-platform/issues)
- [Releases](https://github.com/aws-samples/sample-slm-finetuning-and-evaluation-platform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
