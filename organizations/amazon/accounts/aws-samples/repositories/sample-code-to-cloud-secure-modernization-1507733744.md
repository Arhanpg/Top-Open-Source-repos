# aws-samples/sample-code-to-cloud-secure-modernization

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-to-cloud-secure-modernization](https://github.com/aws-samples/sample-code-to-cloud-secure-modernization)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-to-cloud-secure-modernization/blob/main/README.md)
- README blob SHA: b78568e72897dddcc95415b11ef1943ab8629728
- README bytes captured: 9553
- README truncated at capture limit: False
- Repository ID: 1507733744
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T21:17:14+00:00

### Short excerpt (up to 300 words)

> See SECURITY.md for how

### README headings

- Measuring what AWS Continuum and AWS Transform find in a legacy AWS sample application
- What is actually here
- The honest headline
- Running it
- 1. Approve your sandbox account. There is no default; an empty allowlist refuses everything.
- Edit ALLOWED_ACCOUNTS in infra/guard.sh and record what you verified about the account.
- 2. Acknowledge what you are deploying.
- 3. Check the guard refuses what it should before trusting it to allow what it should.
- 4. Deploy the sandbox through deploy.sh, which runs the guard and applies the TTL tags.
- NetworkExposure defaults to 'private' - no inbound path at all.
- Confirm the subscription email AWS sends to ALERT_EMAIL, or alarms and database events are dropped.
- 5. Fetch the application under test (not vendored here).
- 6. Wire the agent space to the stack's resources as environment context.
- 7. Watch the clock. This is a vulnerable application on a TTL.
- 8. When you are done.
- Act two: AWS Transform custom
- Five rules this repository follows
- Costs
- Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See SECURITY.md for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 50,467 |
| Shell | 40,284 |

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
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-22T21:14:07Z
- Last pushed: 2026-12-22T21:14:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-to-cloud-secure-modernization)
- [README](https://github.com/aws-samples/sample-code-to-cloud-secure-modernization/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-to-cloud-secure-modernization/issues)
- [Releases](https://github.com/aws-samples/sample-code-to-cloud-secure-modernization/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
