# aws-samples/amazon-connect-chat-ui

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-chat-ui
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:09:56+00:00

## Project purpose

This package contains three tools: 1. An Amazon Connect client based on amazon-connect-chatjs that simplifies connect to a chat instance for use in React components 2. A React component library with flexible React components that can be used to build a custom Amazon Connect chat experience 3. A React-based sample widget

## Why this project is used

These tools will allow for the building of a fully customized and expandable customer experience for use with any Amazon Connect chat instance. All of the tools are built using Typescript, the client uses the AWS SDK for Javascript to connect to the instance, the component library builds upon Material UI components and uses React framework, and the sample widget is built using React. The components are styled using node-sass.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, SCSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @emotion/react, @emotion/styled, @mui/icons-material, @mui/lab, @mui/material, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jest, @types/node, @types/react, @types/react-dom, amazon-connect-chatjs, amazon-connect-streams, aws-sdk, moment, node-sass, react, react-dom, react-scripts, typescript, util, uuid
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/client/events/index.ts, src/client/index.ts, src/client/session/index.ts, src/client/client.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: There are two sides to the Amazon Connect chat experience: the customer side and the agent side. These tools are configured specifically for the customer side and need some further configuration in order to be used with the agent experience.
- Limitations: Also, the components are built with a focus on showing how Connect-enabled components can be customized, and some chat features would need to be further configured in order to be used.
- Limitations: Amazon Connect also has service quotas for chat that will affect testing and use.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-chat-ui/blob/main/README.md
- README SHA: 184a9346c9a9d15edeebf2785f2b0b82ef565ab9
- Manifests: package.json
- Sampled source files: src/client/events/index.ts, src/client/index.ts, src/client/session/index.ts, src/client/client.ts
- Git tree state: captured
- Evidence fingerprint: 361f222a22e0c832b7a1a6b7c06cb409c01a9b0a43efea0516f29a1e846210b6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
