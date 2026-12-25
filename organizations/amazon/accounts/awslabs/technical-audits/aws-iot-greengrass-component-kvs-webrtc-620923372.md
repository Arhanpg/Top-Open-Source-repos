# awslabs/aws-iot-greengrass-component-kvs-webrtc

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iot-greengrass-component-kvs-webrtc
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:06:03+00:00

## Project purpose

Using this project, you can create an AWS IoT Greengrass V2 (GGv2) Component that will acquire video from a Video for Linux (v4l) device, open an Amazon Kinesis Video Streams (KVS) with WebRTC signaling channel as 'Master', and when a 'Viewer' connects to that signaling channel, publish the acquired video. This project uses GStreamer to acquire, process, and encode video. The 'pipeline' and source can easily be changed or customized to suit different video sources, processing, or formats.

## Why this project is used

Using this project, you can create an AWS IoT Greengrass V2 (GGv2) Component that will acquire video from a Video for Linux (v4l) device, open an Amazon Kinesis Video Streams (KVS) with WebRTC signaling channel as 'Master', and when a 'Viewer' connects to that signaling channel, publish the acquired video. This project uses GStreamer to acquire, process, and encode video. The 'pipeline' and source can easily be changed or customized to suit different video sources, processing, or formats.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- modify the user if your GGv2 installation has a different user account: sudo usermod -aG docker ggc_user

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iot-greengrass-component-kvs-webrtc/blob/main/README.md
- README SHA: 80580c9fe2f342861a7400c905672184e49c4b1d
- Manifests: Dockerfile
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 0326cf844bcd2449a2430897c333dadb03147848dfee42291ceb3ea2137f4211

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
