# aws-samples/sample-automate-planned-lifecycle-upgrades-with-aws-devops-agent-and-kiro

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-automate-planned-lifecycle-upgrades-with-aws-devops-agent-and-kiro](https://github.com/aws-samples/sample-automate-planned-lifecycle-upgrades-with-aws-devops-agent-and-kiro)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-automate-planned-lifecycle-upgrades-with-aws-devops-agent-and-kiro/blob/main/README.md)
- README blob SHA: aecbb1b8de23ae9696e7399c9952008ab0719fa3
- README bytes captured: 59258
- README truncated at capture limit: False
- Repository ID: 1303179792
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:01:59+00:00

### Short excerpt (up to 300 words)

> AWS Health → EventBridge AWS account with CDK This is a proof

### README headings

- Automate Planned Lifecycle Upgrades with AWS DevOps Agent and Kiro
- Architecture at a glance
- Known limitations
- Repo layout
- Zero-to-complete setup
- Prerequisites
- Step 1: Clone your fork
- Step 2: Run the bootstrap script
- Deploying multiple copies in the same account/region
- Step 3: Generate and configure the AWS DevOps Agent webhook
- Step 4: Create and store the GitHub PAT
- Step 5: Subscribe to the mitigation notification SNS topic (optional but recommended)
- Step 6: Create and add the Kiro API key to GitHub
- Step 7: Upload skills and configure instructions
- Step 7a: Configure Global Instructions
- Step 7b: Configure Incident Mitigation instructions
- Step 7c: Upload skills
- Step 8: Test the pipeline
- Step 9: Run the post-merge deploy workflow
- Find the merged PR number
- Trigger the deploy (replace 42 with your PR number)
- Watch it
- Step 10: Test the failure → mitigation path (optional)
- From a branch with an intentionally bad CDK change (e.g., downgrade from 1.31 to 1.30):
- Check Trigger Lambda saw 'incomplete' and called UpdateBacklogTask:
- Confirm the ownership guard let this deployment through (and check the
- other deployments' log groups to confirm they dropped the same event):
- Confirm the mitigation payload was the structured spec, not a truncated
- transcript. Prefer 'source=agent-ready spec (write_mitigation_code_spec)';
- any 'truncation dropped the only copy' warning explains a later

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture at a glance

> AWS Health → EventBridge

### Technology and requirements: Prerequisites

> AWS account with CDK

### Limitations and security: Known limitations

> This is a proof

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 18,452 |
| Shell | 18,111 |
| JavaScript | 184 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/lambda-layer-kubectl-v30, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-09-14T22:45:11Z
- Last pushed: 2026-10-17T13:28:03Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-automate-planned-lifecycle-upgrades-with-aws-devops-agent-and-kiro)
- [README](https://github.com/aws-samples/sample-automate-planned-lifecycle-upgrades-with-aws-devops-agent-and-kiro/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-automate-planned-lifecycle-upgrades-with-aws-devops-agent-and-kiro/issues)
- [Releases](https://github.com/aws-samples/sample-automate-planned-lifecycle-upgrades-with-aws-devops-agent-and-kiro/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
