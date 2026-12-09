# aws-samples/sample-cart-abandonment-with-eventbridge-scheduler

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cart-abandonment-with-eventbridge-scheduler](https://github.com/aws-samples/sample-cart-abandonment-with-eventbridge-scheduler)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cart-abandonment-with-eventbridge-scheduler/blob/main/README.md)
- README blob SHA: 3ac6a0fff7281ff91b704a5983c356c114b76ea7
- README bytes captured: 11564
- README truncated at capture limit: False
- Repository ID: 1357197559
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:23:12+00:00

### Short excerpt (up to 300 words)

> Your application detects cart An AWS account AWS This is illustrative sample

### README headings

- Personalized cart re-engagement with Amazon EventBridge Scheduler
- The problem
- The solution
- Architecture
- Repository layout
- Prerequisites
- Deploy the infrastructure with AWS SAM
- How the trigger works: groups vs. schedules
- Validate the deployment
- 1. Subscribe an endpoint to receive the notification (confirm the email link).
- 2. Seed an abandoned cart in DynamoDB.
- 3. Create a follow-up ~2 minutes out (macOS date; Linux: date -u -d '+2 minutes' +%Y-%m-%dT%H:%M:%S)
- 4. After the fire time (+ up to ~5 min flexible window), check the logs / your inbox.
- Expect: CART FOLLOW-UP FIRED ... and "Published re-engagement for cart ... to SNS"
- What to do after deploying
- Running the tests
- Clean up
- 1. Delete any remaining schedules in the group (operator-run utility)
- 2. Delete the SAM stack (removes the Lambda, IAM role, group, table, and topic)
- Security and compliance
- Conclusion

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Your application detects cart

### Technology and requirements: Prerequisites

> An AWS account AWS

### Limitations and security: Security and compliance

> This is illustrative sample

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 28,860 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3
- functions/reengagement_target/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-17T13:37:13Z
- Last pushed: 2026-09-17T13:37:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cart-abandonment-with-eventbridge-scheduler)
- [README](https://github.com/aws-samples/sample-cart-abandonment-with-eventbridge-scheduler/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cart-abandonment-with-eventbridge-scheduler/issues)
- [Releases](https://github.com/aws-samples/sample-cart-abandonment-with-eventbridge-scheduler/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
