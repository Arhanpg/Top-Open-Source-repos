# aws-samples/sample-fragile-to-resilient

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-fragile-to-resilient](https://github.com/aws-samples/sample-fragile-to-resilient)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-fragile-to-resilient/blob/main/README.md)
- README blob SHA: 072d45f206a6d8d65c10f5a3bccc327008e25efe
- README bytes captured: 4815
- README truncated at capture limit: False
- Repository ID: 1340846629
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:30:03+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt pip install -r requirements.txt See CONTRIBUTING for more

### README headings

- Student Starter Kit — From Fragile to Resilient
- What's in here
- Setup
- 1. Create and activate a virtual environment
- .venv\Scripts\Activate.ps1     # Windows (PowerShell)
- 2. Install the dependencies
- 3. Install this kit as an editable package. This is what creates the
- `summarize` command (the [project.scripts] entry point) and lets the
- tests and scripts import `fde` from anywhere.
- 4. Configure your AWS credentials and enable Bedrock model access in your
- account. Only needed for the commands marked "incurs cost" below.
- Run the extraction pipeline
- Clean document — succeeds on the first try (one model call):
- Rule-violating document — watch the repair loop fix an impossible age:
- No repair budget — see the pipeline fail loudly with a typed error:
- Run the resilience and concurrency demos
- Induced throttling — retries, backoff, and give-up. FREE, no AWS calls:
- Concurrency benchmark — serial vs. capped async. FREE, no AWS calls:
- Run the CLI
- Run the tests
- Reading order
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 2. Install the dependencies

> pip install -r requirements.txt

### Technology and requirements: 2. Install the dependencies

> pip install -r requirements.txt

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 28,217 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, boto3-stubs, pydantic, pytest, tenacity, typer
- requirements.txt (capture: captured) — dependency clues: boto3, pydantic, pytest, tenacity, typer

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-08-20T15:40:24Z
- Last pushed: 2026-08-20T15:38:15Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-fragile-to-resilient)
- [README](https://github.com/aws-samples/sample-fragile-to-resilient/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-fragile-to-resilient/issues)
- [Releases](https://github.com/aws-samples/sample-fragile-to-resilient/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
