# aws-samples/sample-rfm-simulation-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rfm-simulation-on-aws](https://github.com/aws-samples/sample-rfm-simulation-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rfm-simulation-on-aws/blob/main/README.md)
- README blob SHA: 527dd85b256c0404fbdd3fc09bac64dfdaa4de59
- README bytes captured: 31903
- README truncated at capture limit: False
- Repository ID: 1217394347
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

1-click robot foundation model (VLA, world action model, LLM agent) simulation and evaluation on AWS GPU instances with AWS CDK

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:22:49+00:00

### Short excerpt (up to 300 words)

> Prerequisites: an AWS account vlasim.py deploy --vla <target> See CONTRIBUTING for more

### README headings

- RFM Simulation on AWS
- What's inside
- Quick Start
- 0. Get the code
- 1. See what's missing (read-only — safe to run anytime)
- 2. One-time setup: installs Python + CDK deps and fills simulator-config.yaml
- add --bootstrap to also run `cdk bootstrap` for your account/region
- 3. Deploy (runs doctor as a preflight first, then deploy.py)
- 4. Follow the run, then compare results (read-only)
- 5. Tear down the stack (asks: keep the results + video history, or delete all)
- Video history
- How it works
- Results
- Reproducing a comparison: publish protocol.yaml
- Which model for my task? `vlasim bench`
- Splitting one benchmark over many instances: `--shards`
- Supported targets
- Documentation
- Contributing
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> Prerequisites: an AWS account

### Architecture and design: How it works

> vlasim.py deploy --vla <target>

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,677,637 |
| Shell | 886,368 |
| TypeScript | 146,645 |
| Jinja | 21,245 |
| JavaScript | 2,358 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, jinja2, pre-commit, pytest, pyyaml, ruff
- requirements.txt (capture: captured) — dependency clues: boto3, jinja2, pyyaml
- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/js-yaml, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, js-yaml, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 5
- Last updated: 2026-11-12T10:28:37Z
- Last pushed: 2026-12-03T09:40:06Z
- Topics: amazon-ec2, aws-cdk, embodied-ai, gr00t, isaac-lab, lerobot, libero, mujoco, physical-ai, robocasa, robot-foundation-model, robotics, simulation, vision-language-action, vla, world-model

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rfm-simulation-on-aws)
- [README](https://github.com/aws-samples/sample-rfm-simulation-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rfm-simulation-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-rfm-simulation-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
