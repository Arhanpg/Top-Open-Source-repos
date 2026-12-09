# aws-samples/sample-intelligent-tender-response-generator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-intelligent-tender-response-generator](https://github.com/aws-samples/sample-intelligent-tender-response-generator)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-intelligent-tender-response-generator/blob/main/README.md)
- README blob SHA: cb444262c1301db67fc92c614b96a66cb2d25958
- README bytes captured: 17368
- README truncated at capture limit: False
- Repository ID: 1274474550
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:02:51+00:00

### Short excerpt (up to 300 words)

> The diagram is organised An AWS account and This is sample/prototyping code.

### README headings

- Intelligent Tender Response Generator
- Table of contents
- Architecture
- User journey
- Repository layout
- Prerequisites
- Deploy
- (optional) pin the region explicitly for this shell
- 1. Set up the CDK Python environment
- 2. Bootstrap the account/region once (if you have not used CDK here before)
- 3. Deploy everything
- Trigger the first Amplify build
- Allow the Amplify domain in Cognito
- Create a login user
- 1. Get the user pool ID from the stack output (or copy it from the deploy output)
- 2. Create the user (email as username). --message-action SUPPRESS skips the
- Cognito invitation email; email_verified=true lets the user sign in directly.
- 3. Set a permanent password (so there is no forced "change password" prompt on first login)
- Using the application
- Local front-end development
- fill in .env.local with the six values below, then:
- The API key value (not exposed by CloudFormation):
- Configuration
- Cost
- Clean up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The diagram is organised

### Technology and requirements: Prerequisites

> An AWS account and

### Limitations and security: Security

> This is sample/prototyping code.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 311,872 |
| JavaScript | 103,075 |
| TypeScript | 5,328 |
| Dockerfile | 2,030 |
| HTML | 1,773 |
| CSS | 924 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- front-end/package.json (capture: captured) — dependency clues: @cloudscape-design/components, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, ajv, axios, lucide-react, oidc-client-ts, react, react-dom, react-markdown, react-oidc-context, react-router-dom, react-scripts, rehype-sanitize, remark-gfm, tailwindcss, typescript, web-vitals
- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-amplify-alpha, aws-cdk.aws-lambda-python-alpha, aws-durable-execution-sdk-python, aws-opentelemetry-distro, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, cdk-nag, constructs, fsspec, git-remote-codecommit, pydantic, pymupdf, pypdf, pypdfium2, sagemaker, strands-agents, strands-agents-tools
- infra/assets/agent_code/document_classifier/Dockerfile (capture: captured)
- infra/assets/agent_code/document_classifier/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, json-repair, pydantic, pymupdf, pypdf, strands-agents, strands-agents-tools
- infra/assets/agent_code/response_generator/Dockerfile (capture: captured)
- infra/assets/agent_code/response_generator/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-09-22T14:13:18Z
- Last pushed: 2026-12-05T05:47:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-intelligent-tender-response-generator)
- [README](https://github.com/aws-samples/sample-intelligent-tender-response-generator/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-intelligent-tender-response-generator/issues)
- [Releases](https://github.com/aws-samples/sample-intelligent-tender-response-generator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
