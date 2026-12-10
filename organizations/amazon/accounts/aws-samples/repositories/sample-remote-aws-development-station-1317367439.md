# aws-samples/sample-remote-aws-development-station

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-remote-aws-development-station](https://github.com/aws-samples/sample-remote-aws-development-station)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-remote-aws-development-station/blob/main/README.md)
- README blob SHA: 6180b7dd5cb96be33c92f1bde8def33a19876dad
- README bytes captured: 21780
- README truncated at capture limit: False
- Repository ID: 1317367439
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample demonstrates self-service cloud development workstations on AWS, designed for AI-native and Physical AI development: per-developer Linux/Windows EC2 instances with Amazon DCV remote desktop, a browser-based IDE, and SSH over SSM port forwarding, preloaded with robotics toolchains (ROS 2, NVIDIA Isaac Sim) and AI coding agents.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:14:23+00:00

### Short excerpt (up to 300 words)

> Every tool below is A serverless management layer npm ci **The DCV Gateway is

### README headings

- RADS — Remote AWS Development Station
- Contents
- Why a cloud workstation?
- Preinstalled AI tools
- How zero-config works
- Managing tools and models
- Architecture
- Quick start
- 1. Install pinned dependencies
- 2. Bootstrap CDK (first time per account/region)
- 3. Deploy (builds the web app, generates config, creates the admin user)
- 4. Build the AMIs (the deploy defines the pipelines; the builds run on demand).
- Pass the stack name via RADS_STACK when env_name is set (e.g. env_name=dev -> DevStack).
- Deploy to a specific region (default: ap-northeast-1)
- Show an environment label in the portal header (handy with several environments);
- Claude Desktop shows the same label as its deployment name. Repeat it on EVERY deploy
- (CDK context is not persisted; omitting it reverts the label to "RADS"). At most 40
- characters, no quotes, backslashes or braces — synth rejects anything else.
- Alarm notifications, and a throwaway test env (data stores set to DESTROY)
- Set the Cognito domain prefix when env_name collides with an existing global domain
- Enable SSO (SAML 2.0 / IAM Identity Center)
- Software stacks
- Costs
- Cleanup
- Documentation
- Security considerations
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Preinstalled AI tools

> Every tool below is

### Architecture and design: Architecture

> A serverless management layer

### Technology and requirements: 1. Install pinned dependencies

> npm ci

### Limitations and security: Security considerations

> **The DCV Gateway is

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 371,332 |
| Shell | 262,222 |
| Python | 257,775 |
| PowerShell | 12,262 |
| Go Template | 6,973 |
| HTML | 2,143 |
| Lua | 974 |
| JavaScript | 601 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @cdklabs/deploy-time-build, @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript
- webapp/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @cloudscape-design/board-components, @cloudscape-design/chat-components, @cloudscape-design/code-view, @cloudscape-design/collection-hooks, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, amazon-cognito-identity-js, aws-amplify, react, react-dom, react-router, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 1
- Last updated: 2026-10-28T02:36:42Z
- Last pushed: 2026-09-09T02:57:43Z
- Topics: amazon-bedrock, amazon-dcv, aws, aws-cdk, claude-code, code-server, coding-agent, developer-tools, ec2, generative-ai, gpu, isaac-sim, physical-ai, remote-desktop, robotics, ros2

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-remote-aws-development-station)
- [README](https://github.com/aws-samples/sample-remote-aws-development-station/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-remote-aws-development-station/issues)
- [Releases](https://github.com/aws-samples/sample-remote-aws-development-station/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
