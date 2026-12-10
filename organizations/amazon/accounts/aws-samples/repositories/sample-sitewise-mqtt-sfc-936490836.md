# aws-samples/sample-sitewise-mqtt-sfc

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sitewise-mqtt-sfc](https://github.com/aws-samples/sample-sitewise-mqtt-sfc)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sitewise-mqtt-sfc/blob/main/README.md)
- README blob SHA: ac5e07e016dfe6e359331dee0ec6078d7e7ae141
- README bytes captured: 28168
- README truncated at capture limit: False
- Repository ID: 936490836
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample showing MQTT-enabled Sitewise gateway together with SFC

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:37:12+00:00

### Short excerpt (up to 300 words)

> sitewise-mqtt-sfc ================= Use an Choose the new integration

### README headings

- Overview of MQTT-enabled Sitewise Gateways
- MQTT-enabled Gateway - Message Format
- An Integration Example using SFC
- **Step 1: Definition of data model and data assets**
- **Data model:**
- **Alias mapping**
- **Step 2: Installation of sitewise edge with MQTT**
- **Step 3: Data destination definition and filtering**
- **Step 4: Run Modbus Sim, Install & Run SFC**
- Login to SW Gateway and clone Repo
- Run Modbus simulator
- python3 required...
- cd sample-sitewise-mqtt-sfc
- Install SFC
- Inspect the SFC config and Velocity Template
- Run SFC
- cd sfc
- export SFC_DEPLOYMENT_DIR=$(pwd)
- sfc-main/bin/sfc-main -config sfc-config.json -info
- (Optional) Subscribe to local MQTT broker
- Check Data in Sitewise Service
- Conclusion

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> sitewise-mqtt-sfc ================= Use an

### Getting started and usage: **Step 2: Installation of sitewise edge with MQTT**

> Choose the new integration

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,795 |
| Shell | 345 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- modbus/requirements.txt (capture: captured) — dependency clues: pymodbus

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-06-25T06:00:49Z
- Last pushed: 2025-03-07T08:53:53Z
- Topics: aws-iot-sitewise, industrial-iot, modbus-tcp, sfc, shopfloor

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sitewise-mqtt-sfc)
- [README](https://github.com/aws-samples/sample-sitewise-mqtt-sfc/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sitewise-mqtt-sfc/issues)
- [Releases](https://github.com/aws-samples/sample-sitewise-mqtt-sfc/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
