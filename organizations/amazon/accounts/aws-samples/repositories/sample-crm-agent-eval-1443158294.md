# aws-samples/sample-crm-agent-eval

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-crm-agent-eval](https://github.com/aws-samples/sample-crm-agent-eval)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-crm-agent-eval/blob/main/README.md)
- README blob SHA: 01667377da6cb4562d7d7ef3c813bb25ababb736
- README bytes captured: 40800
- README truncated at capture limit: False
- Repository ID: 1443158294
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A serverless CRM on AWS, a multi-agent assistant built on Strands Agents, and two MCP patterns on Amazon Bedrock AgentCore Gateway. Together they form a measurement instrument. The same agentic tasks run against Anthropic and OpenAI models on Amazon Bedrock. The harness records correctness, write safety, tool use and token counts for each.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:42:01+00:00

### Short excerpt (up to 300 words)

> python3.14 -m venv .venv **One enforcement boundary.** All To deploy, you also Not production-ready. No AWS

### README headings

- Agentic CRM, MCP Patterns, and Eval Framework
- Contents
- Architecture
- Prerequisites
- Install
- On a version mismatch this prints "wrong interpreter" and installs no Python packages.
- Try it offline
- Configure
- Deploy
- Deploying into a new account
- Deploying to another region
- Use
- Stub mode: free, against DynamoDB Local, no model call. Writes to results/stub/.
- Live mode: billable. Real models, the deployed tables and action Lambdas, a disposable tenant.
- Teardown
- Limitations
- Development
- Repository layout
- Documentation
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install

> python3.14 -m venv .venv

### Architecture and design: Architecture

> **One enforcement boundary.** All

### Technology and requirements: Prerequisites

> To deploy, you also

### Limitations and security: Limitations

> Not production-ready. No AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 14,442,024 |
| TypeScript | 2,002,083 |
| HCL | 463,303 |
| Shell | 312,761 |
| JavaScript | 37,212 |
| CSS | 19,361 |
| Makefile | 7,866 |
| HTML | 1,961 |
| Dockerfile | 1,955 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: PyJWT, PyYAML, anthropic, boto3, botocore, cryptography, defusedxml, httpx2, jsonschema, mcp, moto, mypy, openai, pytest, pytest-cov, pytest-xdist, ruff, starlette, strands-agents, types-PyYAML
- requirements.txt (capture: captured) — dependency clues: MarkupSafe, PyJWT, PyYAML, Pygments, Werkzeug, annotated-types, anthropic, anyio, ast_serialize, attrs, boto3, botocore, certifi, cffi, charset-normalizer, click, coverage, cryptography, defusedxml, docstring_parser
- frontend/package.json (capture: captured) — dependency clues: @eslint/js, @fontsource/ibm-plex-mono, @fontsource/ibm-plex-sans, @radix-ui/react-dialog, @radix-ui/react-popover, @radix-ui/react-select, @radix-ui/react-slot, @radix-ui/react-tabs, @radix-ui/react-toast, @radix-ui/react-tooltip, @tailwindcss/postcss, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jsdom, @types/node, @types/react, @types/react-dom, @typescript/native, @vitejs/plugin-react
- src/relay/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-ssm, @types/aws-lambda, @types/node, aws-jwt-verify, typescript, vitest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-12-05T02:37:29Z
- Last pushed: 2026-11-22T23:59:28Z
- Topics: agentcore-gateway, agentcore-runtime, agentic-ai, bedrock, bedrock-agentcore, cognito, crm, eval, eval-harness, evals, evaluation-framework, evaluation-harness, evaluations, genai, genai-models, genai-poc, genai-security, mcp, mcp-server, mcp-servers

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-crm-agent-eval)
- [README](https://github.com/aws-samples/sample-crm-agent-eval/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-crm-agent-eval/issues)
- [Releases](https://github.com/aws-samples/sample-crm-agent-eval/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
