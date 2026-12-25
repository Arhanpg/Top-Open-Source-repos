# Azure/IntelligentEdgeHOL

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/IntelligentEdgeHOL
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:34:26+00:00

## Project purpose

--- page_type: sample languages: products: description: "The IntelligentEdgeHOL walks through the process of deploying an IoT Edge module to an Nvidia Jetson Nano device to allow for detection of objects in YouTube videos, RTSP streams, or an attached web cam " urlFragment: "https://github.com/Azure/IntelligentEdgeHOL" ---

## Why this project is used

The IntelligentEdgeHOL walks through the process of deploying an Azure IoT Edge module to an Nvidia Jetson Nano device to allow for detection of objects in YouTube videos, RTSP streams, or an attached web cam

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: requests
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: modules/YoloModule/app/main.py, modules/YoloModule/app/AppState.py, modules/YoloModule/app/darknet/darknet.py, modules/YoloModule/app/ImageServer.py

## Setup and usage

- Getting Started: This lab requires that you have the following:
- Getting Started: * Nvidia Jetson Nano Device
- Getting Started: * A cooling fan installed on or pointed at the Nvidia Jetson Nano device
- Getting Started: * USB Webcam (Optional)
- Getting Started: - Note: The power consumption will require that your device is configured to use a 5V/4A barrel adapter as mentioned here with an Open-CV compatible camera.
- Getting Started: Development Environment:
- Getting Started: - Visual Studio Code (VSCode)
- Getting Started: - Azure Account Extension

## Limitations and caveats

- Install IoT Edge and the Security Daemon: sudo apt-get install iotedge

## Evidence and provenance

- README: https://github.com/Azure/IntelligentEdgeHOL/blob/master/README.md
- README SHA: a5ed4313b36f656adc24781c30f4fd7bd29bc041
- Manifests: docker/jetson-nano-l4t-cuda-cudnn-opencv-darknet/Dockerfile, docker/jetson-nano-l4t-cuda-cudnn-opencv/Dockerfile, docker/jetson-nano-l4t-cuda-cudnn/Dockerfile, docker/jetson-nano-l4t-cuda/Dockerfile, docker/jetson-nano-l4t/Dockerfile, modules/YoloModule/build/requirements.txt
- Sampled source files: modules/YoloModule/app/main.py, modules/YoloModule/app/AppState.py, modules/YoloModule/app/darknet/darknet.py, modules/YoloModule/app/ImageServer.py
- Git tree state: captured
- Evidence fingerprint: a044a956675cdf6e80c4be0d23bc238e9bb8ddac09e1e3e30ce1b2ceb746c802

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
