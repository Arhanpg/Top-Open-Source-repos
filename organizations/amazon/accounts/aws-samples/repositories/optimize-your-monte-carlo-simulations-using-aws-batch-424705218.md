# aws-samples/optimize-your-monte-carlo-simulations-using-aws-batch

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/optimize-your-monte-carlo-simulations-using-aws-batch](https://github.com/aws-samples/optimize-your-monte-carlo-simulations-using-aws-batch)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/optimize-your-monte-carlo-simulations-using-aws-batch/blob/main/README.md)
- README blob SHA: d5a5acb33151a9e72424160a3917fe7b75e69a62
- README bytes captured: 9107
- README truncated at capture limit: False
- Repository ID: 424705218
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository contains a demonstration of how AWS Batch can be used to run Monte Carlo simulations optimally and efficiently at scale .

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:03:05+00:00

### Short excerpt (up to 300 words)

> infra: contains CloudFormation template See CONTRIBUTING for more

### README headings

- Monte Carlo simulations for finance
- Architecture diagram
- Code Layout
- Description
- Solution overview
- Prerequistes
- How to get asset prices for input to the Monte Carlo simulations
- Note that if you're only generating data for a single asset, e.g., 'AMZN', do this instead:
- asset["AMZN"] = data['Close']
- Steps to create infrastructure, package code in docker images and launch AWS Batch jobs
- Steps to clean-up
- Procedure to run python scripts locally:
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Description

> infra: contains CloudFormation template

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 8,522 |
| Shell | 1,658 |
| Dockerfile | 343 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- coll/Dockerfile (capture: captured)
- coll/requirements.txt (capture: captured) — dependency clues: boto3, numpy, pandas
- sim/Dockerfile (capture: captured)
- sim/requirements.txt (capture: captured) — dependency clues: boto3, numpy, pandas, pandas-datareader, yfinance

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 2
- Last updated: 2025-11-26T06:46:43Z
- Last pushed: 2022-06-22T04:53:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/optimize-your-monte-carlo-simulations-using-aws-batch)
- [README](https://github.com/aws-samples/optimize-your-monte-carlo-simulations-using-aws-batch/blob/main/README.md)
- [Issues](https://github.com/aws-samples/optimize-your-monte-carlo-simulations-using-aws-batch/issues)
- [Releases](https://github.com/aws-samples/optimize-your-monte-carlo-simulations-using-aws-batch/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
