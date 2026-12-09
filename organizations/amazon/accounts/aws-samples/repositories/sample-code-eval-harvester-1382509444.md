# aws-samples/sample-code-eval-harvester

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-eval-harvester](https://github.com/aws-samples/sample-code-eval-harvester)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-eval-harvester/blob/main/README.md)
- README blob SHA: 0493e54d17d6987e500f642850cbf6658cda6361
- README bytes captured: 12657
- README truncated at capture limit: False
- Repository ID: 1382509444
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Code eval datapoint harvester. Turn pull requests, issues, and other artifacts from code repos into eval datapoints running on AWS Compute

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:59:12+00:00

### Short excerpt (up to 300 words)

> eval-harvest is a sample The package is pure-stdlib Each dataset is built This is an experimental

### README headings

- eval-harvest
- What is eval-harvest
- Why it matters
- The use case
- How it works
- Current status
- Getting started
- Install
- run in place (no install)
- or install the console script onto your PATH
- Build a dataset
- 0. clone the repo you want to mine
- 1. scaffold the dataset (author rubric.md + risk-map.toml first — see init --help)
- 2. find harvestable PRs
- 3. capture one PR's mechanical facts into a candidate
- ... fill only the judgment slots in ./my-dataset/candidates/pr-13611.json ...
- Keep captured paths, revisions, and other mechanical facts unchanged; prefer annotate.
- 4. build a self-contained, verified Harbor task
- 5. re-check a task and its answer-absence scan standalone
- 6. assemble the manifest and report the risk/severity distribution
- Make coding tasks
- 1. one task per merged pull request (offline: the clone and the profile only)
- 2. calibrate it with Harbor's nop and oracle agents, on the workshop's AgentCore environment
- 3. run nop and oracle again (they must score 0 and 1), then the agents you are comparing
- Run the eval (optional)
- Documentation
- Security
- Disclaimer
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is eval-harvest

> eval-harvest is a sample

### Getting started and usage: Install

> The package is pure-stdlib

### Architecture and design: How it works

> Each dataset is built

### Limitations and security: Security

> This is an experimental

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,367,628 |
| HCL | 20,420 |
| Shell | 15,031 |
| Go Template | 4,107 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- harvest_env/pyproject.toml (capture: captured) — dependency clues: boto3, dockerfile-parse, harbor, microvms

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 10
- Forks at capture: 5
- Last updated: 2026-11-25T19:03:43Z
- Last pushed: 2026-11-26T03:31:32Z
- Topics: aws, coding-agent, coding-agents, coding-evaluation, evals

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-eval-harvester)
- [README](https://github.com/aws-samples/sample-code-eval-harvester/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-eval-harvester/issues)
- [Releases](https://github.com/aws-samples/sample-code-eval-harvester/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
