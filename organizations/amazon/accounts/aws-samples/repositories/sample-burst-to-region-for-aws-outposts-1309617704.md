# aws-samples/sample-burst-to-region-for-aws-outposts

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-burst-to-region-for-aws-outposts](https://github.com/aws-samples/sample-burst-to-region-for-aws-outposts)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-burst-to-region-for-aws-outposts/blob/main/README.md)
- README blob SHA: 9960c04efa7ca4f8728c257cd730a197dcbdab1f
- README bytes captured: 9232
- README truncated at capture limit: False
- Repository ID: 1309617704
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:17:36+00:00

### Short excerpt (up to 300 words)

> The pattern operates in An AWS account with See CONTRIBUTING for more

### README headings

- Burst to Region: Overflow AWS Outposts workloads to Amazon EC2
- Solution overview
- Prerequisites
- Deployment
- 1. Clone this repository
- 2. Gather your resource IDs
- Find your Outpost ID
- Find subnets on your Outpost
- Find Region subnets in the same VPC
- 3. Deploy the stack
- 4. Register your Outpost instances
- Get the target group ARN from stack outputs
- Register your Outpost instance IPs
- 5. Verify deployment
- Check ALB is active
- Check target health
- Testing
- Simulate a burst (without consuming real capacity)
- Force the alarm to ALARM state
- Verify the burst activated
- Check ASG scaled out
- Check ALB weights shifted
- Trigger recovery
- Return alarm to OK
- The EventBridge rule (every 5 min) will gradually step down weights and scale ASG to 0.
- To accelerate, invoke the recovery check manually:
- Parameters
- Resources created
- Monitoring
- Clean up

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution overview

> The pattern operates in

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Unknown | Not captured |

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
- Last updated: 2026-08-03T14:48:25Z
- Last pushed: 2026-08-03T14:44:52Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-burst-to-region-for-aws-outposts)
- [README](https://github.com/aws-samples/sample-burst-to-region-for-aws-outposts/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-burst-to-region-for-aws-outposts/issues)
- [Releases](https://github.com/aws-samples/sample-burst-to-region-for-aws-outposts/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
