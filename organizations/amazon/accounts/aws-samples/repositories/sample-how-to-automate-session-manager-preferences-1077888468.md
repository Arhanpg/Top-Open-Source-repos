# aws-samples/sample-how-to-automate-session-manager-preferences

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-how-to-automate-session-manager-preferences](https://github.com/aws-samples/sample-how-to-automate-session-manager-preferences)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-how-to-automate-session-manager-preferences/blob/main/README.md)
- README blob SHA: 4149385c58d69c2eb7687350ba38f7b1fc53d092
- README bytes captured: 13448
- README truncated at capture limit: False
- Repository ID: 1077888468
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:32:50+00:00

### Short excerpt (up to 300 words)

> This repository contains a The solution follows a

### README headings

- AWS Systems Manager Session Manager Configuration
- Overview
- Solution Architecture
- Component 1: Session Manager IAM Policy
- Template: [session_manager_policy.yaml](templates/session_manager_policy.yaml)
- Resources
- `AWS::IAM::ManagedPolicy` (SSMPolicy)
- Parameters
- Implementation Notes
- Component 2: AWS Config Rule with Remediation
- Template: [iam-ec2-role-has-accelerator-ssm-policy.yaml](templates/iam-ec2-role-has-accelerator-ssm-policy.yaml)
- Resources
- `AWS::Config::ConfigRule` (IAMRoleProfilePolicyRule)
- `AWS::SSM::Document` (ConfigRemediationDocument)
- `AWS::IAM::Role` (AutomationServiceRole)
- `AWS::IAM::Policy` (AutomationServiceRolePolicy)
- `AWS::Config::RemediationConfiguration` (ConfigRemediation)
- Parameters
- Implementation Notes
- Component 3: SSM Session Manager Preferences
- Template: [session_manager_preferences.yaml](templates/session_manager_preferences.yaml)
- Resources
- `AWS::Lambda::Function` (UpdateSessionManagerFunction)
- `AWS::IAM::Role` (LambdaExecutionRole)
- `AWS::KMS::Key` (SessionDataKMSKey)
- `AWS::KMS::Alias` (SessionDataKeyAlias)
- `AWS::SSM::Parameter` (SessionKeyID)
- `AWS::KMS::Key` (SessionLogsKMSKey)
- `AWS::KMS::Alias` (SessionLogsKeyAlias)
- `AWS::Logs::LogGroup` (SessionManagerLogGroup)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This repository contains a

### Architecture and design: Solution Architecture

> The solution follows a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 16,788 |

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
- Last updated: 2026-03-05T17:09:13Z
- Last pushed: 2026-03-05T17:09:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-how-to-automate-session-manager-preferences)
- [README](https://github.com/aws-samples/sample-how-to-automate-session-manager-preferences/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-how-to-automate-session-manager-preferences/issues)
- [Releases](https://github.com/aws-samples/sample-how-to-automate-session-manager-preferences/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
