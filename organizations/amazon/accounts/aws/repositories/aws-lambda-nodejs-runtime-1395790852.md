# aws/aws-lambda-nodejs-runtime

- Company: Amazon
- GitHub account: [https://github.com/aws](https://github.com/aws)
- Mapping status: verified
- Repository: [aws/aws-lambda-nodejs-runtime](https://github.com/aws/aws-lambda-nodejs-runtime)
- Default branch: main
- README: [Open upstream README](https://github.com/aws/aws-lambda-nodejs-runtime/blob/main/README.md)
- README blob SHA: 2c388d152a8039a567b2691c43757c0318c0180d
- README bytes captured: 6331
- README truncated at capture limit: False
- Repository ID: 1395790852
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Source and build definition of the AWS Lambda Node.js runtime image

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T23:08:59+00:00

### Short excerpt (up to 300 words)

> Docker with buildx, using node test/run.mjs lambda-runtime/image:nodejs26.x-mainline-arm64 linux/arm64

### README headings

- AWS Lambda Node.js Runtime
- Supported runtimes
- Requirements
- Building an image
- Testing
- Smoke tests
- Security tests
- Repository layout
- Continuous integration
- Security
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Requirements

> Docker with buildx, using

### Limitations and security: Security tests

> node test/run.mjs lambda-runtime/image:nodejs26.x-mainline-arm64 linux/arm64

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 19,633 |
| Dockerfile | 17,048 |
| JavaScript | 13,079 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- test/Dockerfile (capture: captured)
- test/integration/Dockerfile (capture: captured)
- test/integration/package.json (capture: captured) — dependency clues: @aws-sdk/client-lambda
- runtimes/nodejs26.x/durable/package.json (capture: captured) — dependency clues: @aws/durable-execution-sdk-js
- runtimes/nodejs26.x/ric/package.json (capture: captured) — dependency clues: aws-lambda-ric

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 11
- Forks at capture: 0
- Last updated: 2026-12-05T05:46:04Z
- Last pushed: 2026-12-06T06:51:51Z
- Topics: aws, aws-lambda, container-image, lambda-runtime, nodejs

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws/aws-lambda-nodejs-runtime)
- [README](https://github.com/aws/aws-lambda-nodejs-runtime/blob/main/README.md)
- [Issues](https://github.com/aws/aws-lambda-nodejs-runtime/issues)
- [Releases](https://github.com/aws/aws-lambda-nodejs-runtime/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
