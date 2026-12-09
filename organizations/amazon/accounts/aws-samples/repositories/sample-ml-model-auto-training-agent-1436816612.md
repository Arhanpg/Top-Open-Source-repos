# aws-samples/sample-ml-model-auto-training-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ml-model-auto-training-agent](https://github.com/aws-samples/sample-ml-model-auto-training-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ml-model-auto-training-agent/blob/main/README.md)
- README blob SHA: 143822d863c622437981fafa948db0286c79607f
- README bytes captured: 10022
- README truncated at capture limit: False
- Repository ID: 1436816612
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:39:16+00:00

### Short excerpt (up to 300 words)

> cd src python -m Browser (React SPA) │ cd src python -m Highlights: Least-privilege IAM per

### README headings

- ml-model-auto-training-agent
- Background
- Architecture
- Repository layout
- Deployment
- 1. Install dependencies
- 2. Review configuration in cdk.json
- - seedAccounts: login accounts. Empty by default, so no account exists and
- nobody can sign in until you supply one. Pass them at deploy time (step 3)
- instead of committing passwords to cdk.json.
- - enableXray, s3Lifecycle, apiLogRetentionDays, lambdaLogLevel: baseline, tunable
- - Optional security toggles (default OFF): enableApiWaf, enableVpcFlowLogs,
- dynamodbSecurity.{pointInTimeRecovery,cloudtrailDataEvents,configRules},
- enableAsyncFailureQueue, ecrImmutableTags (immutable image tags; recommended
- for production — then build each image under a new tag)
- - llm: the model that drives the training agent. Either Amazon Bedrock
- (uses the Batch job role, no API key):
- -c llm='{"provider":"bedrock","modelId":"us.anthropic.claude-sonnet-4-5-20250929-v1:0"}'
- or any OpenAI-compatible endpoint (default provider "openai"); put the
- API key into the Secrets Manager secret auto-training-agent-provider-api-key:
- -c llm='{"baseUrl":"https://<endpoint>/v1","modelId":"<model>"}'
- 3. Deploy (the region determines the branch automatically)
- 4. Build the first training image (from the web console, or start the
- CodeBuild project directly). China builds automatically use Aliyun
- PyPI/PyTorch mirrors and hf-mirror for the Chronos weights.
- 5. Frontend
- - Commercial: cd web && npm ci && npm run build; upload dist/ to the frontend
- bucket (runtime-config.js comes from stack outputs), served via CloudFront.
- - China: self-host dist/ on an internal server (e.g. Nginx); fill
- runtime-config.js with ApiBaseUrl / FrontendSignHost / FrontendSignRegion /

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install dependencies

> cd src python -m

### Architecture and design: Architecture

> Browser (React SPA) │

### Technology and requirements: 1. Install dependencies

> cd src python -m

### Limitations and security: Security

> Highlights: Least-privilege IAM per

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 652,874 |
| TypeScript | 215,116 |
| CSS | 18,464 |
| Dockerfile | 14,262 |
| JavaScript | 928 |
| Shell | 739 |
| HTML | 365 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- src/training_runtime/Dockerfile (capture: captured)
- src/training_runtime/requirements.txt (capture: captured) — dependency clues: autogluon, awscli, boto3, strands-agents, strands-agents-tools
- src/web/package.json (capture: captured) — dependency clues: @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/react, @types/react-dom, @vitejs/plugin-react, fast-check, jsdom, react, react-dom, typescript, vite, vitest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-11T03:25:43Z
- Last pushed: 2026-10-29T07:22:18Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ml-model-auto-training-agent)
- [README](https://github.com/aws-samples/sample-ml-model-auto-training-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ml-model-auto-training-agent/issues)
- [Releases](https://github.com/aws-samples/sample-ml-model-auto-training-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
