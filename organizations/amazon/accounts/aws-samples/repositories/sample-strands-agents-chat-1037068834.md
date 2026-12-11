# aws-samples/sample-strands-agents-chat

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-strands-agents-chat](https://github.com/aws-samples/sample-strands-agents-chat)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-strands-agents-chat/blob/main/README.md)
- README blob SHA: cc6e711320a56cccff99070384e74240b41cd218
- README bytes captured: 7934
- README truncated at capture limit: False
- Repository ID: 1037068834
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A full-stack AI chat application powered by Amazon Bedrock and Strands Agents

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:32:35+00:00

### Short excerpt (up to 300 words)

> This is a sample npm ci npm ci See CONTRIBUTING for more

### README headings

- 🤖 Strands Agents Chat
- 📸 Screenshots
- ✨ Features
- 🏛️ Architecture
- 🛠️ Built-in Tools
- 🚀 Deployment Guide
- Step 1: (Optional) Create Tavily API Key Secret
- Step 2: (Required) Configure Parameters
- Navigate to CDK directory
- Install dependencies
- Copy the parameter template
- Edit parameter.ts with your configuration
- Note: If tavilyApiKeySecretArn is null, web search tool will be disabled
- Step 3: (Required) Deploy with CDK
- Bootstrap CDK (run once per AWS account/region)
- Deploy all stacks
- 💻 Development
- Frontend Development
- Navigate to web directory
- Install dependencies
- Start development server
- Pre-commit Checks
- Run pre-commit checks
- ⚙️ Customization
- 🛡️ WAF Configuration (Access Restrictions)
- 🔐 Disable Cognito Signup
- 🏗️ Technology Stack
- 📁 Project Structure
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: ✨ Features

> This is a sample

### Getting started and usage: Install dependencies

> npm ci

### Technology and requirements: Install dependencies

> npm ci

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 173,176 |
| Python | 42,599 |
| CSS | 2,096 |
| JavaScript | 1,942 |
| Shell | 1,600 |
| Dockerfile | 688 |
| HTML | 360 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- api/Dockerfile (capture: captured)
- api/pyproject.toml (capture: captured) — dependency clues: awslabs.aws-documentation-mcp-server, awslabs.nova-canvas-mcp-server, boto3, fastapi, mcp, pydantic, requests, strands-agents, strands-agents-tools, uvicorn
- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-lambda-python-alpha, @eslint/js, @types/node, @types/uuid, aws-cdk, aws-cdk-lib, constructs, deploy-time-build, dotenv, esbuild, eslint, eslint-cdk-plugin, prettier, ts-node, typescript, typescript-eslint, uuid, zod
- web/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @eslint/js, @tailwindcss/vite, @types/node, @types/react, @types/react-dom, @types/react-syntax-highlighter, @types/uuid, @vitejs/plugin-react, aws-amplify, copy-to-clipboard, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, prettier, prettier-plugin-tailwindcss, react, react-dom, react-hot-toast
- cdk/edge/originRequest/package.json (capture: captured) — dependency clues: @types/aws-lambda, aws-jwt-verify

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 52
- Forks at capture: 10
- Last updated: 2026-12-04T18:43:31Z
- Last pushed: 2026-02-14T11:56:38Z
- Topics: a2a, agentcore, ai-agents, bedrock, mcp, multiagent, serverless, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-strands-agents-chat)
- [README](https://github.com/aws-samples/sample-strands-agents-chat/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-strands-agents-chat/issues)
- [Releases](https://github.com/aws-samples/sample-strands-agents-chat/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
