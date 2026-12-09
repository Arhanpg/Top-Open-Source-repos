# aws-samples/sample-greengrassv2-opcua-simulator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-greengrassv2-opcua-simulator](https://github.com/aws-samples/sample-greengrassv2-opcua-simulator)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-greengrassv2-opcua-simulator/blob/main/README.md)
- README blob SHA: b86b80acb3ce15a7c15234ad851e868fd6827b8d
- README bytes captured: 33315
- README truncated at capture limit: False
- Repository ID: 1417795429
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

OPC UA server that simulates industrial sensor data, deployed as an AWS IoT Greengrass V2 component (Docker). Ships with one motor (temperature, current, vibration, running). Add or change simulated equipment such as motors and pumps with one command. Designed for AWS IoT SiteWise Edge PoC.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:16:27+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/aws-samples/sample-greengrassv2-opcua-simulator.git cd The **com.amazon.samples.OpcUaDataSim** component is Your core device must **Unauthenticated OPC UA endpoint,

### README headings

- OPC UA Simulator for AWS IoT Greengrass V2
- Table of Contents
- Architecture
- Deployment topologies
- Co-located (default)
- Separate cores
- Prerequisites
- Greengrass core device
- Platform
- Edge runtime
- Docker requirements
- Developer machine
- Deploy the simulator
- 1. Clone the repository and install dependencies
- 2. Build and push the Docker image
- 3. Publish the component
- 4. Update the core device role
- 5. Deploy
- 6. Verify
- Test end to end with SiteWise Edge
- Same core
- Different core
- SiteWise permissions
- Cost
- Security
- Cleanup
- Next steps
- Contributing and license

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Clone the repository and install dependencies

> git clone https://github.com/aws-samples/sample-greengrassv2-opcua-simulator.git cd

### Architecture and design: Architecture

> The **com.amazon.samples.OpcUaDataSim** component is

### Technology and requirements: Docker requirements

> Your core device must

### Limitations and security: Security

> **Unauthenticated OPC UA endpoint,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 230,401 |
| Shell | 3,604 |
| Dockerfile | 2,110 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured)
- docker/Dockerfile (capture: captured)
- docker/requirements.txt (capture: captured) — dependency clues: aiosqlite, anyio, asyncua, awscrt, awsiotsdk, cffi, cryptography, exceptiongroup, idna, pycparser, python-dateutil, pytz, six, sortedcontainers, typing-extensions, wait-for2

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-18T01:09:45Z
- Last pushed: 2026-11-25T03:08:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-greengrassv2-opcua-simulator)
- [README](https://github.com/aws-samples/sample-greengrassv2-opcua-simulator/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-greengrassv2-opcua-simulator/issues)
- [Releases](https://github.com/aws-samples/sample-greengrassv2-opcua-simulator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
