# aws-samples/sample-deep-research-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-deep-research-bedrock-agentcore](https://github.com/aws-samples/sample-deep-research-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-deep-research-bedrock-agentcore/blob/main/README.md)
- README blob SHA: cc01efe4c045af30a5e0e8eac8fd999c7b640b1e
- README bytes captured: 9764
- README truncated at capture limit: False
- Repository ID: 1090022057
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deep research agent using Amazon Bedrock, AgentCore, and LangGraph

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:04:49+00:00

### Short excerpt (up to 300 words)

> **Multi-Dimensional Research** - Breaks *Click image to view **AWS Account** with Bedrock

### README headings

- Deep Research with Bedrock AgentCore
- Features
- Demo
- Quick Start
- 1. Clone Repository
- 2. Configure Environment
- Edit .env to add API keys (optional, Tavily recommended)
- 3. Deploy to AWS
- 4. View Deployment Outputs
- 5. Create User
- Use USER_POOL_ID from outputs above
- 6. Access Application
- Architecture
- System Architecture
- How It Works
- Research Workflow & User Interface
- Workflow Stages
- 1. **Initialize** → Setup session and logging
- 2. **Reference Prep** → Process user URLs/PDFs
- 3. **Topic Analysis** → Identify 2-5 dimensions
- 4. **Aspect Analysis** → Break dimensions into research questions
- 5. **Research Planning** → Refine plan and integrate references
- 6. **Research** → Deep ReAct agent research per aspect
- 7. **Dimension Reduction** → Synthesize findings per dimension
- 8. **Report Writing** → Create final comprehensive report
- 9. **Chart Generation** → Generate and insert visualizations
- 10. **Document Conversion** → Convert to Word and PDF
- 11. **Finalize** → Upload outputs to S3
- Research Types
- Depth Configurations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Multi-Dimensional Research** - Breaks

### Architecture and design: System Architecture

> *Click image to view

### Technology and requirements: Requirements

> **AWS Account** with Bedrock

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 772,154 |
| JavaScript | 257,414 |
| HCL | 125,512 |
| TypeScript | 107,199 |
| Shell | 89,951 |
| CSS | 17,033 |
| Dockerfile | 2,902 |
| HTML | 536 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: anyio, arxiv, beautifulsoup4, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, ddgs, fastmcp, httpx, langchain, langchain-aws, langchain-community, langchain-core, langchain-mcp-adapters, langgraph, langgraph-checkpoint, langgraph-checkpoint-aws, langgraph-prebuilt, langsmith
- chat-agent/Dockerfile (capture: captured)
- chat-agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, httpx, nest-asyncio, pydantic, python-dotenv
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-bedrock-agentcore, @cloudscape-design/chat-components, @cloudscape-design/code-view, @cloudscape-design/component-toolkit, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, axios, buffer, process, react, react-dom, react-markdown
- research-agent/Dockerfile (capture: captured)
- research-agent/requirements.txt (capture: captured) — dependency clues: anyio, arxiv, beautifulsoup4, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, ddgs, docx2pdf, fastmcp, httpx, langchain, langchain-aws, langchain-community, langchain-core, langchain-mcp-adapters, langgraph, langgraph-checkpoint, langgraph-checkpoint-aws, langgraph-prebuilt

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 30
- Forks at capture: 5
- Last updated: 2026-11-10T04:24:34Z
- Last pushed: 2026-06-30T09:07:31Z
- Topics: agentcore, ai-agent, amazon-bedrock, deep-research, langgraph

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-deep-research-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-deep-research-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-deep-research-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-deep-research-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
