# aws-samples/sample-avp-iot-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-avp-iot-demo](https://github.com/aws-samples/sample-avp-iot-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-avp-iot-demo/blob/main/README.md)
- README blob SHA: 47ca43f34726356e07cfbcd8564723f3da240310
- README bytes captured: 23257
- README truncated at capture limit: False
- Repository ID: 978099218
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This application demonstrates a secure IoT device management solution using fine-grained access  control. It enables role-based access to IoT devices through a local web interface, where users with  different roles (managers and operators) can perform actions based on their permissions.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:18:24+00:00

### Short excerpt (up to 300 words)

> Cedar is the policy Figure 1: IoT device Before getting started with

### README headings

- Secure IoT device management with fine-grained access control using Amazon Verified Permissions
- Why Verified Permissions for IoT applications?
- Cedar policy language overview
- Basic Cedar policy structure
- Example Cedar policies for IoT
- Prerequisites
- Solution architecture
- Solution walkthrough
- User personas: Administrators and operators
- User authentication flow
- Permission boundary resolution
- Edge device command execution
- Key implementation considerations:
- Deploy the solution
- Clone the repository
- Deploy the CDK stacks
- Set up the user permission on AWS Console
- Important notes:
- IoT device testing (for manager role)
- Test the solution
- Best practices
- Next steps
- Conclusion
- Author bios

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Cedar policy language overview

> Cedar is the policy

### Architecture and design: Solution architecture

> Figure 1: IoT device

### Technology and requirements: Prerequisites

> Before getting started with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 73,951 |
| TypeScript | 10,061 |
| CSS | 6,548 |
| JavaScript | 92 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs, pytest, pyyaml
- web_app/package.json (capture: captured) — dependency clues: @aws-amplify/backend, @aws-amplify/backend-cli, @aws-amplify/ui-react, @types/node, @types/react, @types/react-dom, aws-amplify, aws-cdk, aws-cdk-lib, constructs, esbuild, next, react, react-dom, tsx, typescript
- iot_stack/device_code/requirements.txt (capture: captured) — dependency clues: awscrt, awsiotsdk, boto3
- web_app/amplify/package.json (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-04-14T01:18:34Z
- Last pushed: 2026-04-13T21:59:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-avp-iot-demo)
- [README](https://github.com/aws-samples/sample-avp-iot-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-avp-iot-demo/issues)
- [Releases](https://github.com/aws-samples/sample-avp-iot-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
