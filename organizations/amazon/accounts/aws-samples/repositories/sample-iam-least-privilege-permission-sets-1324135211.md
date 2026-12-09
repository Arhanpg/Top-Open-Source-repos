# aws-samples/sample-iam-least-privilege-permission-sets

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-iam-least-privilege-permission-sets](https://github.com/aws-samples/sample-iam-least-privilege-permission-sets)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-iam-least-privilege-permission-sets/blob/main/README.md)
- README blob SHA: b020eabb6785e28784f9a290eb67f730b5743554
- README bytes captured: 8162
- README truncated at capture limit: False
- Repository ID: 1324135211
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:39:39+00:00

### Short excerpt (up to 300 words)

> config/<name>.yaml │ ▼ ┌───────────┐ infra/scripts/deploy-all.sh config/myenv.yaml # redeploy config/<name>.yaml │ ▼ ┌───────────┐ The only data stored

### README headings

- LP2PS — IAM Least-Privilege → Permission Set Generator
- Layout
- Architecture (overview)
- Data handling / security
- Prerequisite data sources
- Quick start (local validation)
- Engine (read-only enforcement, normalization, deterministic tests)
- Frontend (mock-data UI)
- Deployment
- Prereqs: aws sso login; cd infra && npm install; engine venv + pip install
- Cost
- Teardown
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture (overview)

> config/<name>.yaml │ ▼ ┌───────────┐

### Getting started and usage: Prereqs: aws sso login; cd infra && npm install; engine venv + pip install

> infra/scripts/deploy-all.sh config/myenv.yaml # redeploy

### Architecture and design: Architecture (overview)

> config/<name>.yaml │ ▼ ┌───────────┐

### Limitations and security: Data handling / security

> The only data stored

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 990,760 |
| TypeScript | 502,737 |
| Shell | 12,329 |
| Jinja | 2,804 |
| HTML | 332 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/pyproject.toml (capture: captured) — dependency clues: bandit, boto3, fastapi, httpx, mangum, moto, pip-audit, pydantic, pytest
- engine/pyproject.toml (capture: captured) — dependency clues: bandit, boto3, botocore, jinja2, moto, pip-audit, pyarrow, pydantic, pytest, python-hcl2, pyyaml
- frontend/package.json (capture: captured) — dependency clues: @cloudscape-design/components, @cloudscape-design/global-styles, @types/react, @types/react-dom, @vitejs/plugin-react, amazon-cognito-identity-js, react, react-dom, react-router-dom, typescript, vite
- infra/package.json (capture: captured) — dependency clues: @types/js-yaml, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, js-yaml, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-13T17:09:48Z
- Last pushed: 2026-12-01T08:39:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-iam-least-privilege-permission-sets)
- [README](https://github.com/aws-samples/sample-iam-least-privilege-permission-sets/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-iam-least-privilege-permission-sets/issues)
- [Releases](https://github.com/aws-samples/sample-iam-least-privilege-permission-sets/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
