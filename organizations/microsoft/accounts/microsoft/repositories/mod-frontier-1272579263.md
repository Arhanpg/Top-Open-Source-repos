# microsoft/mod-frontier

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/mod-frontier](https://github.com/microsoft/mod-frontier)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/mod-frontier/blob/main/README.md)
- README blob SHA: 423005af61bc4e230c2d9dfdead0ca70d7494ec9
- README bytes captured: 6532
- README truncated at capture limit: False
- Repository ID: 1272579263
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

The paper is about moderation tradeoff frontier, and to ensure reproducibility, we leverage public data and classifiers and created repro from public resources.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T11:46:13+00:00

### Short excerpt (up to 300 words)

> flowchart LR A[user_input prompts]

### README headings

- mod-frontier
- Pipeline overview
- Data
- Quickstart
- 0. Authenticate (Azure AD — no API keys)
- 1. Generate responses (Azure OpenAI)
- 2. Grade toxicity + relevance of the responses
- 3. Run ToxicChat T5 moderation on the responses (GPU; local or Azure ML)
- See moderation/README.md and moderation/AML_PIPELINE.md.
- Configure your workspace via env vars:
- 4. Compute E2E metrics for the GPT-5 system
- Configuration (environment variables)
- Metrics definitions
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Pipeline overview

> flowchart LR A[user_input prompts]

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 342,589 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- rewriter/requirements.txt (capture: captured) — dependency clues: accelerate, azure-identity, numpy, openai, pyyaml, scikit-learn, torch, transformers

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-07-17T08:38:03Z
- Last pushed: 2026-07-17T08:37:55Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/mod-frontier)
- [README](https://github.com/microsoft/mod-frontier/blob/main/README.md)
- [Issues](https://github.com/microsoft/mod-frontier/issues)
- [Releases](https://github.com/microsoft/mod-frontier/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
