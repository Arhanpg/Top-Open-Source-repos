# aws-samples/sample-per-customer-invoice-management-with-amazon-eventbridge-scheduler

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-per-customer-invoice-management-with-amazon-eventbridge-scheduler](https://github.com/aws-samples/sample-per-customer-invoice-management-with-amazon-eventbridge-scheduler)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-per-customer-invoice-management-with-amazon-eventbridge-scheduler/blob/main/README.md)
- README blob SHA: 10bcf37816c84ff7b7a02592fb0e1fb037dc4471
- README bytes captured: 11664
- README truncated at capture limit: False
- Repository ID: 1371244115
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:06:37+00:00

### Short excerpt (up to 300 words)

> At signup, the app AWS SAM CLI Python IAM roles are scoped

### README headings

- Per-customer invoice management (generation and payment reminders) with Amazon EventBridge Scheduler
- Architecture
- Prerequisites
- Parameters
- Deploy
- Build
- First deploy (guided — sets stack name, Region, and parameters, then saves them)
- Subsequent deploys
- Test
- 0. Load names from stack outputs
- 1. Create a customer (creates the recurring billing schedule)
- 2. Verify the schedule was created
- 3. Manually invoke the invoice generator
- 4. Verify the three reminder schedules were created
- 5. Test idempotency: rerun the invoice generator
- 6. Record a payment (cancels outstanding reminders)
- 7. Verify the reminders were canceled
- 8. (Optional) Manually test the reminder sender
- 9. (Optional) Inspect the data
- Cleanup
- Delete schedules first (a group can't be deleted while it still contains schedules)
- Delete the stack
- Project structure
- Security
- Cost
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> At signup, the app

### Technology and requirements: Prerequisites

> AWS SAM CLI Python

### Limitations and security: Security

> IAM roles are scoped

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 13,221 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- layers/shared/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-12T10:33:07Z
- Last pushed: 2026-11-09T16:24:39Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-per-customer-invoice-management-with-amazon-eventbridge-scheduler)
- [README](https://github.com/aws-samples/sample-per-customer-invoice-management-with-amazon-eventbridge-scheduler/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-per-customer-invoice-management-with-amazon-eventbridge-scheduler/issues)
- [Releases](https://github.com/aws-samples/sample-per-customer-invoice-management-with-amazon-eventbridge-scheduler/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
