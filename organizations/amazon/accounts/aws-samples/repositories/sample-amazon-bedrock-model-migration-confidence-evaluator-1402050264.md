# aws-samples/sample-amazon-bedrock-model-migration-confidence-evaluator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-bedrock-model-migration-confidence-evaluator](https://github.com/aws-samples/sample-amazon-bedrock-model-migration-confidence-evaluator)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-bedrock-model-migration-confidence-evaluator/blob/main/README.md)
- README blob SHA: 9519aec96e6263b02307de70e079365e932a95aa
- README bytes captured: 14174
- README truncated at capture limit: False
- Repository ID: 1402050264
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

ModelShift takes your existing inference logs, replays each captured request against newer candidate models on Amazon Bedrock, and scores how closely the new answers match the ones your current model gave. The result is a recommendation backed by your own traffic: which model can replace the one you use today, with its confidence, cost and latency.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:43:29+00:00

### Short excerpt (up to 300 words)

> 1. **Load logs — web/ (SPA) ──REST/SSE──▶ FastAPI A newer model that

### README headings

- amazon-bedrock-model-migration-confidence-evaluator
- Demo
- Why compatibility, not quality
- What it does
- Tune the judge to your use case (Skills / steering docs)
- Reading the results
- Architecture
- Module map
- Setup
- Run
- open http://127.0.0.1:8971
- Bedrock direct:
- via LiteLLM proxy:
- Test

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> 1. **Load logs —

### Architecture and design: Architecture

> web/ (SPA) ──REST/SSE──▶ FastAPI

### Limitations and security: Why compatibility, not quality

> A newer model that

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 669,686 |
| JavaScript | 211,827 |
| CSS | 43,208 |
| Shell | 2,302 |
| Batchfile | 1,683 |
| HTML | 1,038 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: PyYAML, boto3, fastapi, flake8, httpx, pydantic, pytest, pytest-asyncio, python-multipart, reportlab, uvicorn
- requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, fastapi, httpx, pydantic, python-multipart, reportlab, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-20T05:40:50Z
- Last pushed: 2026-11-19T21:14:44Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-bedrock-model-migration-confidence-evaluator)
- [README](https://github.com/aws-samples/sample-amazon-bedrock-model-migration-confidence-evaluator/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-bedrock-model-migration-confidence-evaluator/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-bedrock-model-migration-confidence-evaluator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
