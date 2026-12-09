# aws-samples/sample-granular-bedrock-cost-attribution

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-granular-bedrock-cost-attribution](https://github.com/aws-samples/sample-granular-bedrock-cost-attribution)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-granular-bedrock-cost-attribution/blob/main/README.md)
- README blob SHA: 831a2bd3e4fc87f543215a64689f918475783c4b
- README bytes captured: 11144
- README truncated at capture limit: False
- Repository ID: 1479674483
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:11:39+00:00

### Short excerpt (up to 300 words)

> AWS Cost and Usage **AWS account** with access

### README headings

- 💰 AIM3311 — Granular Cost Attribution for Amazon Bedrock
- 🧩 Key AWS Services Used
- 📁 Amazon Bedrock Projects
- 🧾 AWS Cost and Usage Report 2.0 (CUR)
- 📈 Amazon CloudWatch Logs & Metrics
- 🎬 Example Scenarios
- 🤖 Apps
- 🗂️ Layout
- 🚀 Get Started
- ✅ Prerequisites
- ⚙️ Update config
- 🛠️ Deploy
- 🚦 Generate some traffic
- UC1 — the summarizer runs on an hourly EventBridge schedule (no trigger needed).
- To force a run now:
- UC2 — per-user × per-agent × per-model
- The QA agent has no public endpoint; open a local port-forward first (separate terminal):
- Or drive sustained traffic (manages the port-forward for you):
- 🔍 See the live attribution
- Near real time, in-account: price the invocation logs and group by user / agent / model.
- Billed $ from the CUR (once the export populates, ~24h):
- 🧾 See billing attribution
- 🧹 Teardown
- ⚠️ Caveats

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 🧾 AWS Cost and Usage Report 2.0 (CUR)

> AWS Cost and Usage

### Technology and requirements: ✅ Prerequisites

> **AWS account** with access

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 130,858 |
| TypeScript | 74,677 |
| Shell | 6,932 |
| Dockerfile | 1,055 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, botocore, pandas, pyarrow, requests, strands-agents, strands-agents-tools
- infra/package.json (capture: captured) — dependency clues: @aws-cdk/lambda-layer-kubectl-v36, @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- agents/llm-summarizer/lambda/requirements.txt (capture: captured) — dependency clues: boto3
- agents/product_qa_agent/eks/Dockerfile (capture: captured)
- agents/product_qa_agent/eks/requirements.txt (capture: captured) — dependency clues: PyJWT, boto3, cryptography, fastapi, strands-agents, uvicorn
- agents/sre_agent/agentcore/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-01T19:27:45Z
- Last pushed: 2026-12-01T19:29:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-granular-bedrock-cost-attribution)
- [README](https://github.com/aws-samples/sample-granular-bedrock-cost-attribution/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-granular-bedrock-cost-attribution/issues)
- [Releases](https://github.com/aws-samples/sample-granular-bedrock-cost-attribution/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
