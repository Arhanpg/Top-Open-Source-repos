# Azure/IntelligentEdgeHOL

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/IntelligentEdgeHOL](https://github.com/Azure/IntelligentEdgeHOL)
- Default branch: master
- README: [Open upstream README](https://github.com/Azure/IntelligentEdgeHOL/blob/master/README.md)
- README blob SHA: a5ed4313b36f656adc24781c30f4fd7bd29bc041
- README bytes captured: 16854
- README truncated at capture limit: False
- Repository ID: 202200775
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

The IntelligentEdgeHOL walks through the process of deploying an Azure IoT Edge module to an Nvidia Jetson Nano device to allow for detection of objects in YouTube videos, RTSP streams, or an attached web cam 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-29T23:47:37+00:00

### Short excerpt (up to 300 words)

> page_type: sample languages: python This lab requires that sudo apt-get install iotedge

### README headings

- Introduction
- Demos
- Hands-On Lab Materials
- Getting Started
- Installing IoT Edge onto the Jetson Nano Device
- You can copy the entire text from this code block and
- paste in terminal. The comment lines will be ignored.
- Install the IoT Edge repository configuration
- Copy the generated list
- Install the Microsoft GPG public key
- Perform apt update
- Install IoT Edge and the Security Daemon
- Provisioning the IoT Edge Runtime on the Jetson Nano Device
- provisioning:
- source: "dps"
- global_endpoint: "https://global.azure-devices-provisioning.net"
- scope_id: "{scope_id}"
- registration_id: "{registration_id}"
- Configuring the YoloModule Video Source
- Deploy the YoloModule to the Jetson Nano device
- Verify the deployment results
- Monitor the GPU utilization stats
- Update the Video Source by modifying the Module Twin
- Controlling/Managing the Module
- Pushing Detected Object Data into Azure Time Series Insights
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> page_type: sample languages: python

### Getting started and usage: Getting Started

> This lab requires that

### Limitations and security: Install IoT Edge and the Security Daemon

> sudo apt-get install iotedge

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 42,823 |
| Dockerfile | 6,526 |
| HTML | 666 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- docker/jetson-nano-l4t-cuda-cudnn-opencv-darknet/Dockerfile (capture: captured)
- docker/jetson-nano-l4t-cuda-cudnn-opencv/Dockerfile (capture: captured)
- docker/jetson-nano-l4t-cuda-cudnn/Dockerfile (capture: captured)
- docker/jetson-nano-l4t-cuda/Dockerfile (capture: captured)
- docker/jetson-nano-l4t/Dockerfile (capture: captured)
- modules/YoloModule/build/requirements.txt (capture: captured) — dependency clues: requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 42
- Forks at capture: 8
- Last updated: 2026-06-11T21:11:19Z
- Last pushed: 2024-06-11T19:49:17Z
- Topics: azure-iot, iot-edge, jetson-nano-device, nvidia-jetson-device

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/IntelligentEdgeHOL)
- [README](https://github.com/Azure/IntelligentEdgeHOL/blob/master/README.md)
- [Issues](https://github.com/Azure/IntelligentEdgeHOL/issues)
- [Releases](https://github.com/Azure/IntelligentEdgeHOL/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
