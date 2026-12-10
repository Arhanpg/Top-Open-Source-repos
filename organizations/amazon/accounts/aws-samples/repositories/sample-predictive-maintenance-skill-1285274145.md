# aws-samples/sample-predictive-maintenance-skill

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-predictive-maintenance-skill](https://github.com/aws-samples/sample-predictive-maintenance-skill)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-predictive-maintenance-skill/blob/main/README.md)
- README blob SHA: ba1722cd79d68de4967288340f6a2f2000c2f896
- README bytes captured: 13466
- README truncated at capture limit: False
- Repository ID: 1285274145
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Skill for end-to-end predictive maintenance: explores raw IoT telemetry in S3, engineers   features, trains AutoML models (RUL regression, failure classification, multi-label   classification, or survival analysis), and deploys as a real-time SageMaker endpoint or daily   batch inference job.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:23:50+00:00

### Short excerpt (up to 300 words)

> Give your AI Coding git clone git@github.com:aws-samples/sample-predictive-maintenance-skill.git ~/.kiro/skills/predictive-maintenance The three deployment modes **Python 3.12** (pinned in This skill follows the

### README headings

- Predictive Maintenance Skill
- What It Does
- Supported Formulations
- Deployment Options
- Edge Deployment (Phase 8C)
- Deploy infrastructure (EC2 + IoT Core + Greengrass)
- Build, publish, and deploy the Greengrass component
- Teardown when done
- Architecture
- Benchmark Results
- Installation
- Quick Install (git clone)
- Manual
- Optional: Knowledge Acquisition Skill
- Install
- What It Does During Experimentation
- Requirements
- Usage
- Project Structure
- The `pdm/` Library
- How It Works
- Compatibility
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> Give your AI Coding

### Getting started and usage: Quick Install (git clone)

> git clone git@github.com:aws-samples/sample-predictive-maintenance-skill.git ~/.kiro/skills/predictive-maintenance

### Architecture and design: Architecture

> The three deployment modes

### Technology and requirements: Requirements

> **Python 3.12** (pinned in

### Limitations and security: Compatibility

> This skill follows the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 799,139 |
| Shell | 22,093 |
| Dockerfile | 1,991 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: alibi-detect, autogluon.tabular, awsiotsdk, boto3, chronos-forecasting, fastai, flask, gunicorn, imbalanced-learn, joblib, lifelines, matplotlib, numpy, optuna, pandas, pdm-project, pyarrow, pyod, pytest, pytest-timeout
- sagemaker_container/Dockerfile (capture: captured)
- infrastructure/batch/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- infrastructure/edge/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 2
- Last updated: 2026-11-10T11:30:21Z
- Last pushed: 2026-12-01T10:15:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-predictive-maintenance-skill)
- [README](https://github.com/aws-samples/sample-predictive-maintenance-skill/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-predictive-maintenance-skill/issues)
- [Releases](https://github.com/aws-samples/sample-predictive-maintenance-skill/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
