# aws-samples/sample-devops-agent-security-triage

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-devops-agent-security-triage](https://github.com/aws-samples/sample-devops-agent-security-triage)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-devops-agent-security-triage/blob/main/README.md)
- README blob SHA: b0d6a0740448b15fd5b7396949007410ff0e5055
- README bytes captured: 13236
- README truncated at capture limit: False
- Repository ID: 1333208731
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Security triage lab for AWS DevOps Agent - three investigation scenarios with CloudFormation, seed scripts, and prompt templates

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:18:24+00:00

### Short excerpt (up to 300 words)

> A sandbox AWS account Companion code for the

### README headings

- Security triage lab for AWS DevOps Agent
- What the stack creates
- Prerequisites
- Deploy
- Grant the agent read access to the trail bucket
- Run the scenarios
- wait, then investigate
- wait, then investigate
- wait, then investigate
- Set up an Agent Space and enable the operator app
- 1. Create an Agent Space and keep the id it returns
- 2. Confirm the account association is healthy. This has to pass before any
- investigation can read CloudTrail or CloudWatch Logs.
- 3. Enable the operator app. authFlow is iam, idc or idp; iam is the least
- setup. operatorAppRoleArn is the role the web app assumes on your behalf,
- and it needs a trust policy allowing the DevOps Agent service to assume it.
- 4. Read back the URL. Use this rather than constructing it by hand.
- Start an investigation
- Before you push a change
- Security scanner findings
- Which code maps to which OWASP category
- Teardown
- Security notes
- Paused state, as of 2026-08-10
- Resume the lab
- Finish the teardown

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> A sandbox AWS account

### Limitations and security: Security triage lab for AWS DevOps Agent

> Companion code for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 23,140 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-15T21:58:28Z
- Last pushed: 2026-09-15T21:58:24Z
- Topics: aws-devops-agent-demo, cloudformation, cloudtrail, incident-response, security

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-devops-agent-security-triage)
- [README](https://github.com/aws-samples/sample-devops-agent-security-triage/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-devops-agent-security-triage/issues)
- [Releases](https://github.com/aws-samples/sample-devops-agent-security-triage/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
