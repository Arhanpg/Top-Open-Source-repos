# aws-samples/sample-multi-tenant-LoRA

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-tenant-LoRA](https://github.com/aws-samples/sample-multi-tenant-LoRA)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-tenant-LoRA/blob/main/README.md)
- README blob SHA: 179240b62078b92c7ae1eb7470ee7cf29b5ca169
- README bytes captured: 10049
- README truncated at capture limit: False
- Repository ID: 1310012409
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:02:13+00:00

### Short excerpt (up to 300 words)

> **For first-time setup, see ┌─────────────────────────────────────────────────────────────────┐ │ TRAINING LAYER See CONTRIBUTING for more

### README headings

- Multi-Tenant LoRA Fine-Tuning & Inference on Amazon SageMaker AI
- Why this exists
- What customers customize (one file)
- Quickstart
- One-time, after editing config.yaml
- Upload each tenant's data (one call per tenant+task)
- One command runs the whole pipeline: train → deploy → evaluate → alarm
- Test inference
- Tear down when done (stops GPU billing)
- Architecture
- Project layout
- CLI reference
- Tenant isolation — how it works
- Cost guardrails
- Testing
- Unit tests (uses moto to mock AWS)
- Migration to another AWS account
- Authors
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quickstart

> **For first-time setup, see

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────┐ │ TRAINING LAYER

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 288,457 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, click, pydantic, pyyaml, rich, sagemaker
- requirements.txt (capture: captured) — dependency clues: boto3, click, pydantic, pyyaml, rich, sagemaker
- src/scripts/requirements.txt (capture: captured) — dependency clues: accelerate, bitsandbytes, datasets, peft
- training/entry_point/requirements.txt (capture: captured) — dependency clues: peft

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-10-14T19:30:09Z
- Last pushed: 2026-10-14T19:30:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-tenant-LoRA)
- [README](https://github.com/aws-samples/sample-multi-tenant-LoRA/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-tenant-LoRA/issues)
- [Releases](https://github.com/aws-samples/sample-multi-tenant-LoRA/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
