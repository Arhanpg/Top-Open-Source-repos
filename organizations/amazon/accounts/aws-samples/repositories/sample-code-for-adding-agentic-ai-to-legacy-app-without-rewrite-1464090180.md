# aws-samples/sample-code-for-adding-agentic-ai-to-legacy-app-without-rewrite

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-for-adding-agentic-ai-to-legacy-app-without-rewrite](https://github.com/aws-samples/sample-code-for-adding-agentic-ai-to-legacy-app-without-rewrite)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-for-adding-agentic-ai-to-legacy-app-without-rewrite/blob/main/README.md)
- README blob SHA: 68f5968125df1899679f1e17bc03d3974e7c32fe
- README bytes captured: 27517
- README truncated at capture limit: False
- Repository ID: 1464090180
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:00:49+00:00

### Short excerpt (up to 300 words)

> An AWS account you See SECURITY.md for vulnerability-reporting

### README headings

- Adding agentic AI to your legacy app without a rewrite
- Architecture
- What it shows
- Supplemental resources
- Prerequisites
- Deploy
- The Python virtual environments (below) for the step scripts, the verify scripts and the tests
- Try it
- Clean up
- Cost
- Example monthly estimate: US West (Oregon)
- Hardening for production
- Configuration (account, Region, app name, model)
- Deploying to another account or Region
- 1. Point your credentials at the target account; the CDK CLI takes the account from them
- 2. Bootstrap that account and Region once
- 3. Deploy, choosing the Region (and optionally a distinct app name to run side by side). Pass the
- flags to the infra workspace: `npm run deploy -- -c …` at the root does not reach cdk.
- Running the verify and reset scripts elsewhere
- Local Python environments (venvs)
- The agent: services/agent tests, and everything under scripts/ (the step and re-arm scripts use it)
- The legacy application: services/legacy-app tests
- The infra Lambda functions: infra/lambdas and scripts/tests (mocked boto3)
- Repository layout
- Development
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> An AWS account you

### Limitations and security: Security

> See SECURITY.md for vulnerability-reporting

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 420,850 |
| TypeScript | 316,244 |
| Shell | 47,149 |
| CSS | 14,183 |
| JavaScript | 10,357 |
| Dockerfile | 5,010 |
| HTML | 1,844 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @eslint/js, eslint, eslint-config-prettier, eslint-plugin-react-hooks, eslint-plugin-security, globals, prettier, typescript-eslint
- pyproject.toml (capture: captured)
- infra/package.json (capture: captured) — dependency clues: @eslint/js, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, eslint, jest, ts-jest, ts-node, typescript, typescript-eslint
- scripts/requirements.txt (capture: captured) — dependency clues: boto3, httpx, mcp, websockets
- frontends/assist/package.json (capture: captured) — dependency clues: @eslint/js, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/react, @types/react-dom, @vitejs/plugin-react, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, jsdom, oidc-client-ts, react, react-dom, react-oidc-context, typescript, typescript-eslint, vite
- frontends/legacy-console/package.json (capture: captured) — dependency clues: @eslint/js, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/react, @types/react-dom, @vitejs/plugin-react, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, jsdom, react, react-dom, typescript, typescript-eslint, vite, vitest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 2
- Last updated: 2026-12-02T00:54:54Z
- Last pushed: 2026-11-30T00:25:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-for-adding-agentic-ai-to-legacy-app-without-rewrite)
- [README](https://github.com/aws-samples/sample-code-for-adding-agentic-ai-to-legacy-app-without-rewrite/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-for-adding-agentic-ai-to-legacy-app-without-rewrite/issues)
- [Releases](https://github.com/aws-samples/sample-code-for-adding-agentic-ai-to-legacy-app-without-rewrite/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
