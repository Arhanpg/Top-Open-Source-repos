# aws-samples/sample-iac-compliance-validation-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-iac-compliance-validation-agent](https://github.com/aws-samples/sample-iac-compliance-validation-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-iac-compliance-validation-agent/blob/main/README.md)
- README blob SHA: 2ef2b4f5604a09cd20441989ec151d3cce7b066d
- README bytes captured: 22644
- README truncated at capture limit: False
- Repository ID: 1429566506
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Validate CloudFormation, CDK, and Terraform against HIPAA, PCI-DSS, FedRAMP, or custom control sets. Get per-control verdicts with file:line evidence and remediation tasks. Use it as a CLI or CI/CD gate, a Lambda/API Gateway API, or an MCP    tool for AI coding assistants. Deterministic by default; Amazon Bedrock reasoning is opt-in

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:37:39+00:00

### Short excerpt (up to 300 words)

> 1. **Parses** IaC — CVA can run standalone **No auto-PASS without proof:**

### README headings

- Compliance Validation Agent (CVA)
- What it does
- Architecture
- Agent flow — the self-correction loop
- Setup
- Supported artifact formats
- Usage
- CLI (developer / CI workflow)
- Validate templates against one or more frameworks (format auto-detected per file)
- Terraform (HCL) and synthesized CDK work the same way
- HTML / PDF report
- Enable Bedrock LLM reasoning for controls without deterministic rules
- List available frameworks
- Convert your organization's policy document (.pdf/.docx/.txt/.csv) into executable controls
- Lambda / API
- MCP (agentic coding assistants)
- Deploy (CDK)
- Control sets
- Security considerations
- AWS Well-Architected Agentic AI Lens alignment
- Business impact
- Scalability plan
- Repository layout
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> 1. **Parses** IaC —

### Architecture and design: Architecture

> CVA can run standalone

### Limitations and security: Security considerations

> **No auto-PASS without proof:**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 239,009 |
| Shell | 2,857 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, cfn-lint, click, defusedxml, mcp, opensearch-py, pypdf, pytest, pytest-cov, python-hcl2, pyyaml, rich, ruff
- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-27T05:47:23Z
- Last pushed: 2026-10-26T06:19:36Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-iac-compliance-validation-agent)
- [README](https://github.com/aws-samples/sample-iac-compliance-validation-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-iac-compliance-validation-agent/issues)
- [Releases](https://github.com/aws-samples/sample-iac-compliance-validation-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
