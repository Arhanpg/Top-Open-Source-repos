# aws-samples/sample-spec-distillation-for-legacy-code

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-spec-distillation-for-legacy-code](https://github.com/aws-samples/sample-spec-distillation-for-legacy-code)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-spec-distillation-for-legacy-code/blob/main/README.md)
- README blob SHA: f1c1e83b4e4864526ed31c4648462977f473c907
- README bytes captured: 20079
- README truncated at capture limit: False
- Repository ID: 1440096761
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:12:59+00:00

### Short excerpt (up to 300 words)

> cp -r samples/ap-invoices /tmp/ap-src cp -r samples/ap-invoices /tmp/ap-src flowchart LR SRC["Source tree<br/>(VB.NET, An **AWS account** you See CONTRIBUTING for more

### README headings

- Evaluated, cited business-spec extraction for legacy code on Amazon Bedrock
- Contents
- Architecture
- Prerequisites
- Quick start
- 1. One-time setup: venv, Python packages, embedding model, optional .NET parser build.
- 2. Verify everything, including one small Bedrock call (a fraction of a cent).
- 3. Run on the bundled synthetic sample (copied so its README is not part of the input).
- About 70 minutes and about USD 17 of Bedrock usage; the budget cap stops it at USD 20.
- 4. Check the run and its spend.
- 5. Open the viewer (local only). Chat and Validate call Bedrock; browsing does not.
- then browse to http://localhost:8080
- 6. Evaluate the spec against the hidden answer key.
- --no-llm is free; drop it to run the LLM judge (a few USD).
- Run it from the web UI (launcher)
- After the one-time setup above (setup.sh), with AWS credentials for Bedrock in this shell:
- then open http://127.0.0.1:8090/ in your browser
- Cost
- Teardown
- Evaluation
- Repository layout
- Hardening before you adapt it
- Third-party dependencies
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About 70 minutes and about USD 17 of Bedrock usage; the budget cap stops it at USD 20.

> cp -r samples/ap-invoices /tmp/ap-src

### Getting started and usage: About 70 minutes and about USD 17 of Bedrock usage; the budget cap stops it at USD 20.

> cp -r samples/ap-invoices /tmp/ap-src

### Architecture and design: Architecture

> flowchart LR SRC["Source tree<br/>(VB.NET,

### Technology and requirements: Prerequisites

> An **AWS account** you

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 3,518,144 |
| C# | 220,786 |
| Visual Basic .NET | 134,755 |
| Shell | 130,505 |
| HTML | 104,644 |
| TSQL | 71,427 |
| Java | 8,342 |
| JavaScript | 4,340 |
| Dockerfile | 1,530 |
| COBOL | 502 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- runtimes/mcp-server/requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, hnswlib, mcp, networkx, numpy, olefile, sentence-transformers, tree-sitter, tree-sitter-java, tree-sitter-javascript, tree-sitter-python, tree-sitter-typescript
- runtimes/pipeline/requirements.txt (capture: captured) — dependency clues: markdown
- eval/lean/structure/Dockerfile (capture: captured)
- eval/lean/structure/LeanStructure.csproj (capture: captured)
- runtimes/facts/structure/Dockerfile (capture: captured)
- runtimes/facts/structure/LeanStructure.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-02T20:42:04Z
- Last pushed: 2026-11-20T22:30:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-spec-distillation-for-legacy-code)
- [README](https://github.com/aws-samples/sample-spec-distillation-for-legacy-code/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-spec-distillation-for-legacy-code/issues)
- [Releases](https://github.com/aws-samples/sample-spec-distillation-for-legacy-code/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
