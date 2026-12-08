# aws-samples/sample-aws-iot-pqc

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-iot-pqc](https://github.com/aws-samples/sample-aws-iot-pqc)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-iot-pqc/blob/main/README.md)
- README blob SHA: c6f5f75c36508439eed6bd40c573c6f81b47fe29
- README bytes captured: 51719
- README truncated at capture limit: False
- Repository ID: 1425634662
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:47:12+00:00

### Short excerpt (up to 300 words)

> An ESP32 device does The broker connection uses

### README headings

- ESP32 AWS IoT Core with post-quantum cryptography (PQC)
- Table of contents
- Why post-quantum cryptography?
- How it works
- Workshop architecture (containerized PQC broker)
- PQC key exchange: SecP256r1MLKEM768
- Certificate trust
- Why there is a broker: a gap in AWS IoT Core
- How the broker is built and started
- How a device reaches the broker: network path
- Workshop flow
- Project structure
- Supported hardware
- Deploying the workshop
- Code walkthrough
- Modules
- TLS: `WolfSSLClient`
- Tasks
- Commands (`cmd/<thing>/+`)
- MQTT best practices
- Topic structure
- Last will and testament (LWT)
- Lifecycle events
- Exponential backoff with jitter
- IoT policy
- PQC migration techniques
- The full migration journey
- How a migration is delivered
- Where the firmware comes from
- Why hybrid?

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it works

> An ESP32 device does

### Limitations and security: Network security

> The broker connection uses

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 324,142 |
| Shell | 228,793 |
| C++ | 168,330 |
| JavaScript | 41,877 |
| C | 27,754 |
| CSS | 21,151 |
| Dockerfile | 19,404 |
| HTML | 12,673 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- broker-container/docker/Dockerfile (capture: captured)
- raw_device_builder/builder-pi/pyproject.toml (capture: captured) — dependency clues: boto3, esptool, flask, moto, pyserial, pytest, requests
- raw_device_builder/codebuild/Dockerfile (capture: captured)
- shared/cert-issuer/Dockerfile (capture: captured)
- raw_device_builder/dashboard-v2/frontend/package.json (capture: captured) — dependency clues: @aws-sdk/client-cognito-identity, @aws-sdk/client-cognito-identity-provider, @vitejs/plugin-react, react, react-dom, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-12-04T23:09:56Z
- Last pushed: 2026-11-24T17:23:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-iot-pqc)
- [README](https://github.com/aws-samples/sample-aws-iot-pqc/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-iot-pqc/issues)
- [Releases](https://github.com/aws-samples/sample-aws-iot-pqc/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
