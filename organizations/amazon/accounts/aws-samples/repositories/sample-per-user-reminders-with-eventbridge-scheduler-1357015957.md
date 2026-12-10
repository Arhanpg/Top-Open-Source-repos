# aws-samples/sample-per-user-reminders-with-eventbridge-scheduler

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-per-user-reminders-with-eventbridge-scheduler](https://github.com/aws-samples/sample-per-user-reminders-with-eventbridge-scheduler)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-per-user-reminders-with-eventbridge-scheduler/blob/main/README.md)
- README blob SHA: 6479f41b7275f2f5d7f97032e5da6184a8b3c94d
- README bytes captured: 13512
- README truncated at capture limit: False
- Repository ID: 1357015957
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:08:13+00:00

### Short excerpt (up to 300 words)

> Your application API creates, An AWS account AWS This is illustrative sample

### README headings

- Per-user reminders with Amazon EventBridge Scheduler
- The problem
- The solution
- Architecture
- Repository layout
- Prerequisites
- Deploy the infrastructure with AWS SAM
- then confirm via the email that SNS sends you
- How the trigger works: groups vs. schedules
- Validate the deployment
- 1. A one-time schedule ~2 minutes out (macOS date syntax; on Linux use
- date -u -d '+2 minutes' +%Y-%m-%dT%H:%M:%S)
- 2. After the fire time (+ up to ~1 min dispatch), check the Lambda logs.
- The function name is auto-generated; read it from the stack output.
- Expect: REMINDER FIRED: {...}  and  "Published reminder for task validate-1 to SNS"
- If you subscribed an endpoint to the topic, you also receive the reminder.
- 3. Confirm the one-time schedule auto-deleted (ActionAfterCompletion: DELETE)
- Expect: ResourceNotFoundException
- What to do after deploying
- What this sample includes vs. what you add
- Running the tests
- Clean up
- Security and compliance
- Conclusion

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Your application API creates,

### Technology and requirements: Prerequisites

> An AWS account AWS

### Limitations and security: Security and compliance

> This is illustrative sample

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 32,847 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3
- functions/reminder_target/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-17T12:38:26Z
- Last pushed: 2026-09-17T12:38:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-per-user-reminders-with-eventbridge-scheduler)
- [README](https://github.com/aws-samples/sample-per-user-reminders-with-eventbridge-scheduler/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-per-user-reminders-with-eventbridge-scheduler/issues)
- [Releases](https://github.com/aws-samples/sample-per-user-reminders-with-eventbridge-scheduler/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
