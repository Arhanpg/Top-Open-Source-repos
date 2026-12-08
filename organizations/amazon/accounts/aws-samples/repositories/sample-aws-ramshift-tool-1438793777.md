# aws-samples/sample-aws-ramshift-tool

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-ramshift-tool](https://github.com/aws-samples/sample-aws-ramshift-tool)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-ramshift-tool/blob/main/README.md)
- README blob SHA: 00ec3aa8c8fb844ed4895438b5791eb7a341023e
- README bytes captured: 5438
- README truncated at capture limit: False
- Repository ID: 1438793777
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:03:59+00:00

### Short excerpt (up to 300 words)

> python3 -m venv .venv Python 3.11 or later See CONTRIBUTING for more

### README headings

- RAMShift: keep AWS RAM shared-resource access while accounts move between AWS Organizations
- Requirements
- Install
- Quick start
- accounts.json maps each account ID to the AWS CLI profile that reaches it, for example
- {"111111111111": "network-hub", "222222222222": "app-account"}
- 1. Plan (read-only): what the moving accounts need, written to a migration record
- 2. If plan proposes owners you did not list, approve them; if it reports blockers you
- decide to accept, accept them (each consequence is shown and recorded). Then plan again.
- 3. Apply (before moving anything): create the temporary shares; type APPLY wave1
- 4. Verify: expect SHARING_READY and PENDING_MIGRATION
- 5. Move the accounts (outside RAMShift). After each step, see what changed:
- 6. After the move, verify again (expect MIGRATION_VALIDATED), then set up permanent
- sharing for the new organization (outside RAMShift).
- 7. Retire the temporary access, per account or for all; type COMPLETE wave1
- Exit codes
- Documentation
- Tests
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install

> python3 -m venv .venv

### Technology and requirements: Requirements

> Python 3.11 or later

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,374,484 |
| Shell | 2,825 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: PyYAML, boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-30T12:58:25Z
- Last pushed: 2026-10-29T19:13:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-ramshift-tool)
- [README](https://github.com/aws-samples/sample-aws-ramshift-tool/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-ramshift-tool/issues)
- [Releases](https://github.com/aws-samples/sample-aws-ramshift-tool/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
