# aws-samples/ros2-ota-firmware-updates

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/ros2-ota-firmware-updates](https://github.com/aws-samples/ros2-ota-firmware-updates)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/ros2-ota-firmware-updates/blob/main/README.md)
- README blob SHA: decbf162fa0c2d1b65194bdacfabbb4fd711d65c
- README bytes captured: 10412
- README truncated at capture limit: False
- Repository ID: 855474980
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Reference implementation for Over-The-Air (OTA) firmware updates for ROS2-based robotics fleets using AWS IoT Jobs, Greengrass v2, and Docker. Includes automated deployment tracking, rollback capabilities, and a web management interface built with AWS Amplify.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T14:20:24+00:00

### Short excerpt (up to 300 words)

> Deploying Over-The-Air (OTA) updates You must have the

### README headings

- OTA robotics firmware updates using Greengrass v2 and ROS2
- Introduction
- Deployment instructions
- Deployment prerequisites
- Create device thing
- Enable IoT events
- Launch docker containers
- Check if GG Role is exists and is associated
- Associate device thing to greengrass core for discovery
- Create firmware and deploy to registry
- CDK deployment
- Usage
- Create job
- List devices with firmware
- Web Application Interface
- Cleanup
- Conclusion and next steps
- Contributing
- Formatting

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Deploying Over-The-Air (OTA) updates

### Technology and requirements: Deployment prerequisites

> You must have the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 53,872 |
| Shell | 26,409 |
| JavaScript | 21,900 |
| TypeScript | 20,145 |
| Dockerfile | 3,264 |
| HTML | 892 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- amplify/package.json (capture: captured) — dependency clues: @aws-amplify/backend, @aws-amplify/backend-cli, @aws-amplify/ui-react, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @vitejs/plugin-react, aws-amplify, aws-cdk, aws-cdk-lib, constructs, esbuild, react, react-dom, react-router-dom, tsx, typescript, vite
- deploy/package.json (capture: captured) — dependency clues: @aws-cdk/aws-lambda-python-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- amplify/amplify/package.json (capture: captured)
- amplify/infrastructure/package.json (capture: captured) — dependency clues: @aws-cdk/aws-amplify-alpha, @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript
- containers/device/Dockerfile (capture: captured)
- containers/greengrass/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 5
- Forks at capture: 2
- Last updated: 2026-06-25T07:29:20Z
- Last pushed: 2026-10-17T11:15:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/ros2-ota-firmware-updates)
- [README](https://github.com/aws-samples/ros2-ota-firmware-updates/blob/main/README.md)
- [Issues](https://github.com/aws-samples/ros2-ota-firmware-updates/issues)
- [Releases](https://github.com/aws-samples/ros2-ota-firmware-updates/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
