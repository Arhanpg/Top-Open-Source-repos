# aws-samples/sample-serverless-architecture-cimd-with-cognito

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-serverless-architecture-cimd-with-cognito](https://github.com/aws-samples/sample-serverless-architecture-cimd-with-cognito)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-serverless-architecture-cimd-with-cognito/blob/main/README.md)
- README blob SHA: d25cd68027a960ab1704dd92ef8f2f7047fc1bc7
- README bytes captured: 32130
- README truncated at capture limit: False
- Repository ID: 1370783049
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:19:36+00:00

### Short excerpt (up to 300 words)

> git clone <this repo> flowchart LR subgraph Client["MCP Some accounts require every This design needs two

### README headings

- Serverless CIMD authorization for MCP servers with Amazon Cognito as the token issuer
- 1. Why this repository
- 2. Architecture
- Components
- Authorization sequence
- `/.well-known/openid-configuration` is a discovery fallback, not an OIDC Provider document
- Rate limiting and WAF
- Vocabulary that the code uses everywhere
- Security properties in one place
- 3. Repository and documentation structure
- 4. Client compatibility
- 5. Prerequisites
- 6. Deploy
- 1. clone and install tooling
- 2. review config.ts — at minimum:
- cimd.allowedClients        REQUIRED: empty by default, so synth fails until you paste the client
- identifier URL(s) you intend to trust. The error lists the known candidates.
- For a first deploy you can leave it empty and set testClient.enabled = true
- instead: the built-in test client registers itself.
- project.region, project.stage
- iam.permissionsBoundaryArn (only if your account mandates one)
- testClient.enabled = true  (recommended for the first deployment so you can verify without claude.ai)
- 3. validate locally
- 4. bootstrap once, then deploy all four stacks in dependency order
- Environment-specific overrides without editing `config.ts`
- Create a user to sign in with
- 7. Verify
- 8. Operate
- 9. Configuration reference (most-used keys)
- 10. Testing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. clone and install tooling

> git clone <this repo>

### Architecture and design: Components

> flowchart LR subgraph Client["MCP

### Technology and requirements: 5. Prerequisites

> Some accounts require every

### Limitations and security: 4. Client compatibility

> This design needs two

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 198,312 |
| TypeScript | 75,861 |
| JavaScript | 148 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript
- pyproject.toml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 104
- Forks at capture: 5
- Last updated: 2026-11-02T20:38:44Z
- Last pushed: 2026-11-15T13:06:00Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-serverless-architecture-cimd-with-cognito)
- [README](https://github.com/aws-samples/sample-serverless-architecture-cimd-with-cognito/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-serverless-architecture-cimd-with-cognito/issues)
- [Releases](https://github.com/aws-samples/sample-serverless-architecture-cimd-with-cognito/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
