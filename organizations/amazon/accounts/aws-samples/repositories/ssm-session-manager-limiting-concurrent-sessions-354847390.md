# aws-samples/ssm-session-manager-limiting-concurrent-sessions

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/ssm-session-manager-limiting-concurrent-sessions](https://github.com/aws-samples/ssm-session-manager-limiting-concurrent-sessions)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/ssm-session-manager-limiting-concurrent-sessions/blob/main/README.md)
- README blob SHA: 325dcfcda6cd9884055785c37867b038e231f7e9
- README bytes captured: 5050
- README truncated at capture limit: False
- Repository ID: 354847390
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

The purpose of this project is to allow System Administrators to limit active concurrent Session Manager (SSM) sessions. This application uses TypeScript to configure the iAM Policy and Session Manager Preferences; The SSM Preferences include Windows and Linux Shell Profiles which run on the EC2 instance every time a new SSM session is started. Once these scripts execute, they check if concurrent session have been exceeded and terminates the oldest session.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:45:47+00:00

### Short excerpt (up to 300 words)

> AWS SDK Node.js/NPM Linux See CONTRIBUTING for more

### README headings

- Systems Manager Session Manager - Limiting Concurrent Sessions
- Requirements
- Configuring the application
- Building the application
- Deploying the application
- Required Manual Setup
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Requirements

> AWS SDK Node.js/NPM Linux

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 5,538 |
| Shell | 4,872 |
| PowerShell | 4,372 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, aws-sdk, cash-rm, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 2
- Last updated: 2026-02-04T23:09:19Z
- Last pushed: 2023-04-10T21:34:51Z
- Topics: bash-script, compliance-automation, powershell-script, sdk, sdk-typescript, session-manager, systems-manager, typescript

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/ssm-session-manager-limiting-concurrent-sessions)
- [README](https://github.com/aws-samples/ssm-session-manager-limiting-concurrent-sessions/blob/main/README.md)
- [Issues](https://github.com/aws-samples/ssm-session-manager-limiting-concurrent-sessions/issues)
- [Releases](https://github.com/aws-samples/ssm-session-manager-limiting-concurrent-sessions/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
