# aws-samples/sample-cfn-guard-security-analyzer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cfn-guard-security-analyzer](https://github.com/aws-samples/sample-cfn-guard-security-analyzer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cfn-guard-security-analyzer/blob/main/README.md)
- README blob SHA: 2f812b1027ed1b7e8d9feb137e1d18b9a4993c2d
- README bytes captured: 21788
- README truncated at capture limit: False
- Repository ID: 1184495698
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AI agent that scans CloudFormation docs and generates cfn-guard security rules. Powered by Amazon Bedrock AgentCore.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:32:00+00:00

### Short excerpt (up to 300 words)

> This tool complements the *Figure 1: CloudFormation Guard Before deploying, ensure the **Problem:** Organizations in regulated

### README headings

- CloudFormation Guard Security Analyzer
- Try it without deploying — run the analyzers in your AI IDE
- What It Does
- Architecture
- How It Works
- Demo
- Example Output
- Generated Guard Rule
- FAIL → non-compliant template blocked
- PASS → compliant template allowed
- Security Analysis (input to rule generation)
- Prerequisites
- Deploy
- Run Locally (development)
- Configuration
- Model Selection
- Multi-Environment
- Result Caching
- Equivalent direct API call:
- MCP Servers in Agents
- Environment Variables
- Project Structure
- API Reference
- Testing
- Troubleshooting
- Cleanup
- Destroy CDK stacks
- Destroy AgentCore agents
- Security Considerations
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> This tool complements the

### Architecture and design: Architecture

> *Figure 1: CloudFormation Guard

### Technology and requirements: Prerequisites

> Before deploying, ensure the

### Limitations and security: CloudFormation Guard Security Analyzer

> **Problem:** Organizations in regulated

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 345,770 |
| TypeScript | 177,843 |
| Shell | 22,116 |
| Dockerfile | 2,164 |
| HTML | 331 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-apigatewayv2-alpha, aws-cdk.aws-apigatewayv2-integrations-alpha, boto3, constructs
- agents/Dockerfile (capture: captured)
- agents/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, mcp, pydantic, strands-agents, strands-agents-tools
- frontend/package.json (capture: captured) — dependency clues: @cloudscape-design/components, @cloudscape-design/global-styles, @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, fast-check, jsdom, react, react-dom, typescript, vite, vitest
- lambda/requirements.txt (capture: captured) — dependency clues: boto3, reportlab

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 17
- Forks at capture: 12
- Last updated: 2026-08-24T15:22:25Z
- Last pushed: 2026-07-28T16:58:54Z
- Topics: aws, aws-bedrock-agentcore, cfn-guard, cloudformation

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cfn-guard-security-analyzer)
- [README](https://github.com/aws-samples/sample-cfn-guard-security-analyzer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cfn-guard-security-analyzer/issues)
- [Releases](https://github.com/aws-samples/sample-cfn-guard-security-analyzer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
