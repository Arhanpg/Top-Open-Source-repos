# aws-samples/sample-aws-autoresearch

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-autoresearch](https://github.com/aws-samples/sample-aws-autoresearch)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-autoresearch/blob/main/README.md)
- README blob SHA: b5e0669c0fc93ed62822176c02494247436970de
- README bytes captured: 20624
- README truncated at capture limit: False
- Repository ID: 1439764660
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Autonomous AI Researcher on AWS: give it a research problem and it loops hypothesize → run experiment on GPU → learn → repeat, using Claude Code on   Amazon Bedrock, with a compounding LLM Wiki and a web dashboard. Deployed with AWS CDK.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:22:48+00:00

### Short excerpt (up to 300 words)

> **Tooling (local):** AWS CLI See CONTRIBUTING for more

### README headings

- AI Researcher
- Demo Video
- When does the AI Researcher fit a problem?
- Defining a project: the bootstrap-directory convention
- Layout
- `auto-research.json` — the machine-readable spec
- The result contract (`metrics.json`)
- `README.md` — the researcher's brief
- Rules of thumb
- How it runs (once a project is created)
- Deployment
- 0. Prerequisites
- 1. Deploy the control plane
- 2. Create a dashboard user
- 3. Deploy the web app
- 4. Run a project
- Domain extensions (optional)
- in the robots-sim repository (deployed in the same account and region):
- here:
- 5. Teardown
- Troubleshooting
- Repository layout
- Cost & safety
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: 0. Prerequisites

> **Tooling (local):** AWS CLI

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 572,595 |
| TeX | 284,788 |
| TypeScript | 174,702 |
| BibTeX Style | 57,748 |
| Shell | 24,418 |
| HTML | 300 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- researcher/pyproject.toml (capture: captured) — dependency clues: boto3, moto, pydantic, pytest, pytest-mock, tenacity, typer
- user-interface/package.json (capture: captured) — dependency clues: @cloudscape-design/components, @cloudscape-design/global-styles, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, prism-react-renderer, react, react-complex-tree, react-dom, react-force-graph-2d, react-markdown, react-router-dom, remark-gfm, typescript, vite
- demos/bin-packing/src/pyproject.toml (capture: captured) — dependency clues: numpy
- demos/california-housing/src/pyproject.toml (capture: captured) — dependency clues: numpy, pandas, scikit-learn
- demos/circle-packing/src/pyproject.toml (capture: captured) — dependency clues: numpy

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-11-12T16:13:20Z
- Last pushed: 2026-12-04T17:53:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-autoresearch)
- [README](https://github.com/aws-samples/sample-aws-autoresearch/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-autoresearch/issues)
- [Releases](https://github.com/aws-samples/sample-aws-autoresearch/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
