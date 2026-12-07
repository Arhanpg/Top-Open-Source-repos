# aws-samples/sample-agentcore-deep-research

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-deep-research](https://github.com/aws-samples/sample-agentcore-deep-research)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-deep-research/blob/main/README.md)
- README blob SHA: 7b0a436ab84da00aa5d5f08ece8ac6609cf321c8
- README bytes captured: 29192
- README truncated at capture limit: False
- Repository ID: 1178129827
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

🔬 Agentic deep research application template on AWS

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:02:23+00:00

### Short excerpt (up to 300 words)

> 1. Open the application The architecture uses Amazon **Frontend**: React with TypeScript, Note: this asset represents

### README headings

- AgentCore Deep Research
- 📊 Benchmarks
- 🚀 Deployment
- ▶️ Usage
- ℹ️ Architecture
- Gateway Tools
- Tech Stack
- 💻 Local Development
- Set required environment variables (see below for how to find these)
- Start the full stack locally
- 🎓 SFT Distillation (Experimental)
- Why trajectories, not final reports
- How it works
- Hardware requirements
- Steps
- 1. Generate research questions (seeded, so this is reproducible)
- 2. Collect teacher trajectories. Resume-safe; ~550 trajectories/hour at
- --max-concurrent 45. AgentCore parallelises well; Bedrock is the limit.
- 3. Deploy training infra and build the training image
- 4. Train (LoRA). ~37h for 1,963 trajectories x 2 epochs on 4x L40S.
- --lora-alpha defaults to 2x rank; do not pin it independently.
- 5. Serve the merged checkpoint (must be in the agent's region)
- 6. Point the agent at it, then WAIT ~15 min (AgentCore does not hot-swap
- images mid-session; evaluating too early scores an empty runtime)
- 7. Evaluate against the frozen question set, and the base model for comparison
- 🧠 RL Fine-Tuning (Experimental)
- How it works
- Prerequisites
- Training data
- Generate 500 training + 100 eval questions across multiple domains

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: ▶️ Usage

> 1. Open the application

### Architecture and design: ℹ️ Architecture

> The architecture uses Amazon

### Technology and requirements: Tech Stack

> **Frontend**: React with TypeScript,

### Limitations and security: 🔒 Security

> Note: this asset represents

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 486,263 |
| TypeScript | 278,144 |
| Dockerfile | 6,420 |
| CSS | 5,038 |
| Shell | 3,182 |
| Ragel | 1,913 |
| JavaScript | 1,870 |
| Makefile | 1,146 |
| HTML | 822 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: PyYAML, agentcore-deep-research, agentcore-rl-toolkit, bedrock-agentcore, boto3, colorama, datasets, mcp, mypy, pillow, pytest, requests, ruff, sagemaker, strands-agents
- frontend/package.json (capture: captured) — dependency clues: @eslint/eslintrc, @radix-ui/react-alert-dialog, @radix-ui/react-dialog, @radix-ui/react-progress, @radix-ui/react-select, @radix-ui/react-slot, @shadcn/ui, @tailwindcss/postcss, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/node, @types/react, @types/react-dom, @types/react-syntax-highlighter, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, aws-amplify, class-variance-authority
- infra-cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-amplify-alpha, @aws-cdk/aws-bedrock-agentcore-alpha, @aws-cdk/aws-bedrock-alpha, @aws-cdk/aws-lambda-python-alpha, @aws-sdk/client-bedrock-agentcore, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript, yaml
- scripts/requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, colorama, requests
- test-scripts/requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, colorama, datasets, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 18
- Forks at capture: 5
- Last updated: 2026-11-06T16:18:38Z
- Last pushed: 2026-11-20T17:19:14Z
- Topics: agentic-ai, aws, deep-research, generative-ai

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-deep-research)
- [README](https://github.com/aws-samples/sample-agentcore-deep-research/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-deep-research/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-deep-research/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
