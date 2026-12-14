# amazon-science/llm-arbiter-cluster-management

- Company: Amazon
- GitHub account: [https://github.com/amazon-science](https://github.com/amazon-science)
- Mapping status: official-directory-listed
- Repository: [amazon-science/llm-arbiter-cluster-management](https://github.com/amazon-science/llm-arbiter-cluster-management)
- Default branch: main
- README: [Open upstream README](https://github.com/amazon-science/llm-arbiter-cluster-management/blob/main/README.md)
- README blob SHA: 766103cdfff28c96a7f75d0303dcf182f9fb6d99
- README bytes captured: 21807
- README truncated at capture limit: False
- Repository ID: 1490610117
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Replication package for "LLM-Guided Cluster Lifecycle Management" (arXiv:2611.17616), an LLM arbiter that decides when to split, merge, retire or create behavioral clusters.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-14T06:27:39+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt See CONTRIBUTING for more

### README headings

- LLM-Guided Cluster Lifecycle Management
- What the experiment does
- Layout
- Quick start
- LLM arbiter, EITHER (a) the paper's own decisions, no LLM calls: installs the shipped logs and
- checks that each one re-scores to the paper's per-seed metrics against your step-02 ground truth
- OR (b) new runs: 1,350 Claude Opus 4.8 calls for the full grid. Resumable; re-run to continue.
- --backend anthropic   with ANTHROPIC_API_KEY set
- Frozen inputs
- Verification we ran before release
- What to expect from the LLM runs
- Known differences and caveats
- Citation
- Contributing
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> pip install -r requirements.txt

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 342,153 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: anthropic, boto3, joblib, kagglehub, matplotlib, numpy, pandas, py7zr, pyarrow, scikit-learn, scipy, sentence-transformers, torch, transformers

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-10T17:55:03Z
- Last pushed: 2026-12-10T17:45:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/amazon-science/llm-arbiter-cluster-management)
- [README](https://github.com/amazon-science/llm-arbiter-cluster-management/blob/main/README.md)
- [Issues](https://github.com/amazon-science/llm-arbiter-cluster-management/issues)
- [Releases](https://github.com/amazon-science/llm-arbiter-cluster-management/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
