# awslabs/amazon-kinesis-video-streams-producer-sdk-cpp

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-kinesis-video-streams-producer-sdk-cpp
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:14:43+00:00

## Project purpose

Amazon Kinesis Video Streams C++ Producer, kvssink GStreamer Plugin, and Java Native Interface

## Why this project is used

Amazon Kinesis Video Streams Producer SDK for C++ is for developers to install and customize for their connected camera and other devices to securely stream video, audio, and time-encoded data to Kinesis Video Streams.

## Core features

- C++ SDK with sample programs: C++ SDK with sample programs
  - Evidence: README.md#Key Features
- GStreamer plugin (kvssink) and samples: GStreamer plugin (kvssink) and samples
  - Evidence: README.md#Key Features

## Technology stack

- Languages: C++, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: tst/main.cpp, src/Auth.cpp, src/Auth.h, src/CachingEndpointOnlyCallbackProvider.cpp

## Setup and usage

- Quick Start: The following instructions describe the SDK and samples setup for Mac, Linux, and Windows platforms. For dedicated Raspberry Pi instructions, see Use the C++ producer SDK on Raspberry Pi and Raspberry Pi setup guide.
- Verify GStreamer Installation: Run the following command to display the GStreamer version to confirm the installation was successful:
- Verify GStreamer Installation: gst-launch-1.0 --gst-version
- Verify GStreamer Installation: GStreamer Core Library version 1.24.9

## Limitations and caveats

- Additional Platform-Specific Instructions: We have FAQs and platform specific instructions for Windows, MacOS and Linux.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-kinesis-video-streams-producer-sdk-cpp/blob/master/README.md
- README SHA: e540df084dfa93c26a2ca6113366ec530511d7eb
- Manifests: CMakeLists.txt, src/CMakeLists.txt, tst/CMakeLists.txt
- Sampled source files: tst/main.cpp, src/Auth.cpp, src/Auth.h, src/CachingEndpointOnlyCallbackProvider.cpp
- Git tree state: captured
- Evidence fingerprint: ff28cd514e227aebb90495f78853f72324d90cb0100f06e176a3f09869964bc7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
