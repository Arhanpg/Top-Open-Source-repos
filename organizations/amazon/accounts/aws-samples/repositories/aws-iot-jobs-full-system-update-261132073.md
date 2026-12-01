# aws-samples/aws-iot-jobs-full-system-update

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-iot-jobs-full-system-update](https://github.com/aws-samples/aws-iot-jobs-full-system-update)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-iot-jobs-full-system-update/blob/master/README.md)
- README blob SHA: 98286ad69ca6fb580dd790513594e2be5ddfc5b3
- README bytes captured: 16203
- README truncated at capture limit: False
- Repository ID: 261132073
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample code showing how to use AWS IoT Jobs to manage full system updates on Linux systems

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T18:28:51+00:00

### Short excerpt (up to 300 words)

> sudo apt install -y The following diagram depict In order to build

### README headings

- AWS IoT Jobs and Mender integration demo
- Architecture
- Process
- Prerequisites
- Create an AWS Cloud9 instance
- Resize the EBS volume
- Specify the desired volume size in GiB as a command-line argument. If not specified, default to 20 GiB.
- Install the jq command-line JSON processor.
- Get the ID of the envrionment host Amazon EC2 instance.
- Get the ID of the Amazon EBS volume associated with the instance.
- Resize the EBS volume.
- Wait for the resize to finish.
- Rewrite the partition table so that the partition takes up all the space that it can.
- Expand the size of the file system.
- Build the image and the mender artifact
- Install mender-convert
- Obtaining and building the goagent
- Raspbian
- Modify the Wifi configuration
- Enable the connection to AWS IoT
- Transfer the certificates
- Update the goagent configuration file
- Build the SD card image
- Transfer the image
- Verify the system
- AWS IoT Jobs
- Create a Job Document
- Create an AWS IoT Job
- Monitoring the progress
- How does this work?

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install the jq command-line JSON processor.

> sudo apt install -y

### Architecture and design: Architecture

> The following diagram depict

### Technology and requirements: Prerequisites

> In order to build

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 29,290 |
| Perl | 753 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/eclipse/paho.mqtt.golang, github.com/stretchr/testify, golang.org/x/tools/gopls

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 15
- Forks at capture: 5
- Last updated: 2025-10-08T17:00:33Z
- Last pushed: 2025-12-02T17:43:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-iot-jobs-full-system-update)
- [README](https://github.com/aws-samples/aws-iot-jobs-full-system-update/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-iot-jobs-full-system-update/issues)
- [Releases](https://github.com/aws-samples/aws-iot-jobs-full-system-update/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
