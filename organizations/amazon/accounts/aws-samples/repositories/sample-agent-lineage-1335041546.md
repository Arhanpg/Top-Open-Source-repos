# aws-samples/sample-agent-lineage

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-lineage](https://github.com/aws-samples/sample-agent-lineage)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-lineage/blob/main/README.md)
- README blob SHA: e2db2d880dea74d7992ef0ad6cab51143ba1a9c8
- README bytes captured: 14732
- README truncated at capture limit: False
- Repository ID: 1335041546
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:41:50+00:00

### Short excerpt (up to 300 words)

> Users sign in through See CONTRIBUTING for more

### README headings

- Agent Lineage — The Map of Agents
- Demo
- Architecture
- Stack
- Local quick start
- Backend (http://localhost:8000, docs at /docs)
- Frontend (http://localhost:5173, proxies /api to the backend)
- Deploying to an AWS account
- 1. Confirm identity and target account
- 2a. Deploy creating a dedicated VPC
- 2b. Or reuse an existing VPC (two PUBLIC subnets in different AZs, IGW-routed)
- 3. Create your first user (self-signup is disabled by design)
- Assign a role (required): admin manages syncs, ingestion and access requests;
- viewer gets read-only access scoped to granted accounts
- Optional: set a permanent password directly
- Sync role and required permissions
- Roles and trust model
- Core concepts
- Key API endpoints
- Notes
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Users sign in through

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 197,175 |
| Python | 186,823 |
| CSS | 68,571 |
| Shell | 10,340 |
| Dockerfile | 920 |
| HTML | 798 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/Dockerfile (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: PyJWT, boto3, fastapi, pydantic, sqlalchemy, uvicorn
- frontend/package.json (capture: captured) — dependency clues: @dagrejs/dagre, @types/react, @types/react-dom, @vitejs/plugin-react, @xyflow/react, motion, react, react-dom, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-11-27T10:37:25Z
- Last pushed: 2026-11-03T05:32:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-lineage)
- [README](https://github.com/aws-samples/sample-agent-lineage/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-lineage/issues)
- [Releases](https://github.com/aws-samples/sample-agent-lineage/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
