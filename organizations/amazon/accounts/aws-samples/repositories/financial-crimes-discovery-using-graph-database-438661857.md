# aws-samples/financial-crimes-discovery-using-graph-database

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/financial-crimes-discovery-using-graph-database](https://github.com/aws-samples/financial-crimes-discovery-using-graph-database)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/financial-crimes-discovery-using-graph-database/blob/main/README.md)
- README blob SHA: d9f87cc0bf152affc859312088f1fd008a07031f
- README bytes captured: 22208
- README truncated at capture limit: False
- Repository ID: 438661857
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T01:55:53+00:00

### Short excerpt (up to 300 words)

> The solution is a The solution comprises three See CONTRIBUTING for more

### README headings

- AWS graphreasoning-pipeline
- Security
- License
- Important note and pre requistes
- RDFox licensing
- Test Data
- Solution overview
- Ingestion module
- Reasoning module
- Persistence module
- Load status and notification module
- Infrastructure Architecture
- Kubernetes Job Pod Architecture
- Container functionality
- Container parameters and Environment variables
- Deploying / Getting started
- 0. Pre-requisites
- 1. Deploy Terraform backend
- 2. Infrastructure pre-deployment steps
- 3. Infrastructure deployment steps
- 4. Infrastructure post-deployment steps
- Test your deployment
- 1. Push container scripts into ECR repositories
- 2. Generate some test data (optional)
- 1. Build and push the data generator image.
- 3. Copy triples into source bucket
- 4. Run a test job
- Additional notes

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution overview

> The solution is a

### Features and capabilities: Container functionality

> The solution comprises three

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 247,758 |
| HCL | 83,099 |
| Shell | 7,717 |
| Makefile | 3,321 |
| Dockerfile | 2,323 |
| Smarty | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- neptune_load/pyproject.toml (capture: captured) — dependency clues: boto3, isort, pyexpect, pytest, pytest-watch, requests, unittest
- pipeline_control/Makefile (capture: captured)
- pipeline_control/pyproject.toml (capture: captured) — dependency clues: autoflake, awscli, bandit, black, boto3, environ-config, flake8, freezegun, hikaru, isort, kubernetes, mock, moto, pyexpect, pynamodb, pytest, pytest-cov, pytest-watch, ssm-parameter-store, typed-ast
- container_scripts/data_generator/Dockerfile (capture: captured)
- container_scripts/post_rdfox/Dockerfile (capture: captured)
- container_scripts/pre_rdfox/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 2
- Last updated: 2025-12-18T09:57:12Z
- Last pushed: 2024-06-18T15:14:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/financial-crimes-discovery-using-graph-database)
- [README](https://github.com/aws-samples/financial-crimes-discovery-using-graph-database/blob/main/README.md)
- [Issues](https://github.com/aws-samples/financial-crimes-discovery-using-graph-database/issues)
- [Releases](https://github.com/aws-samples/financial-crimes-discovery-using-graph-database/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
