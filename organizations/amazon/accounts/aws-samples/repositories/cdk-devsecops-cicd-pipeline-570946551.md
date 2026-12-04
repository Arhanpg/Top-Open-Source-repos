# aws-samples/cdk-devsecops-cicd-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/cdk-devsecops-cicd-pipeline](https://github.com/aws-samples/cdk-devsecops-cicd-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/cdk-devsecops-cicd-pipeline/blob/main/README.md)
- README blob SHA: 1995f755d0f48ef6dc813290b089590944890367
- README bytes captured: 6234
- README truncated at capture limit: False
- Repository ID: 570946551
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T10:31:21+00:00

### Short excerpt (up to 300 words)

> python3.7 -m venv .venv cdk deploy SharedInfraStack python3.7 -m venv .venv cdk deploy SecToolsStack After

### README headings

- AWS CI/CD Pipeline for DevSecOps
- Project structure
- Create development environment
- Clone the code
- Create Python virtual environment and install the dependencies
- Deploy to a sandbox environment
- Push the code to AWS CodeCommit
- Bootstrap CDK
- Deploy shared components
- Deploy security tools
- Deploy CI/CD pipeline
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Create Python virtual environment and install the dependencies

> python3.7 -m venv .venv

### Architecture and design: Deploy shared components

> cdk deploy SharedInfraStack

### Technology and requirements: Create Python virtual environment and install the dependencies

> python3.7 -m venv .venv

### Limitations and security: Deploy security tools

> cdk deploy SecToolsStack After

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 26,519 |
| Shell | 3,058 |
| Dockerfile | 341 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: aws-cdk, requirements
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- backend/runtime/Dockerfile (capture: captured)
- backend/runtime/requirements.txt (capture: captured) — dependency clues: Flask, Jinja2, MarkupSafe, Werkzeug, click, importlib-metadata, itsdangerous, typing_extensions, zipp

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 15
- Forks at capture: 4
- Last updated: 2025-10-06T09:16:49Z
- Last pushed: 2024-01-11T20:15:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/cdk-devsecops-cicd-pipeline)
- [README](https://github.com/aws-samples/cdk-devsecops-cicd-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/cdk-devsecops-cicd-pipeline/issues)
- [Releases](https://github.com/aws-samples/cdk-devsecops-cicd-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
