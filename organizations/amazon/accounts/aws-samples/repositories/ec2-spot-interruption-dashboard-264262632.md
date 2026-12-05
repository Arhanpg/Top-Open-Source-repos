# aws-samples/ec2-spot-interruption-dashboard

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/ec2-spot-interruption-dashboard](https://github.com/aws-samples/ec2-spot-interruption-dashboard)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/ec2-spot-interruption-dashboard/blob/master/README.md)
- README blob SHA: cee8c829a08b922c944b67bf847a00108214d879
- README bytes captured: 8750
- README truncated at capture limit: False
- Repository ID: 264262632
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This is a sample solution for logging EC2 Spot Instance Interruptions, storing them in CloudWatch and S3, and visualizing them with a CloudWatch Dashboard and Amazon Athena.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:14:37+00:00

### Short excerpt (up to 300 words)

> This solution captures 3 Note: For easiest deployment,

### README headings

- ec2-spot-interruption-dashboard
- Overview
- Architecture Diagram
- Example Dashboard
- Example Query
- Example Outputs
- Customizing
- Packaging and Deployment
- Deployment (Local)
- Requirements
- Deployment Steps
- Stack Parameters Explained

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture Diagram

> This solution captures 3

### Technology and requirements: Requirements

> Note: For easiest deployment,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 37,044 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- source/DataSinkTriggerFunction/requirements.txt (capture: captured) — dependency clues: dynamodb-json
- source/InstanceMetadataEnrichmentFunction/requirements.txt (capture: captured)
- source/SpotInterruptionTriggerFunction/requirements.txt (capture: captured)
- source/SpotLaunchTriggerFunction/requirements.txt (capture: captured)
- source/SpotRebalanceTriggerFunction/requirements.txt (capture: captured)
- source/StateChangeTriggerFunction/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 73
- Forks at capture: 19
- Last updated: 2026-10-11T14:28:50Z
- Last pushed: 2024-09-18T05:41:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/ec2-spot-interruption-dashboard)
- [README](https://github.com/aws-samples/ec2-spot-interruption-dashboard/blob/master/README.md)
- [Issues](https://github.com/aws-samples/ec2-spot-interruption-dashboard/issues)
- [Releases](https://github.com/aws-samples/ec2-spot-interruption-dashboard/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
