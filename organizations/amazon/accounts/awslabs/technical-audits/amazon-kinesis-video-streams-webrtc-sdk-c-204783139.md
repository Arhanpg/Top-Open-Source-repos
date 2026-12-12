# awslabs/amazon-kinesis-video-streams-webrtc-sdk-c

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:46:20+00:00

## Project purpose

Amazon Kinesis Video Streams C WebRTC SDK

## Why this project is used

Amazon Kinesis Video Streams Webrtc SDK is for developers to install and customize realtime communication between devices and enable secure streaming of video, audio to Kinesis Video Streams.

## Core features

- Audio/Video Support: Audio/Video Support
  - Evidence: README.md#Key Features
- G.711 PCM (A-law): G.711 PCM (A-law)
  - Evidence: README.md#Key Features
- G.711 PCM (µ-law): G.711 PCM (µ-law)
  - Evidence: README.md#Key Features
- Developer Controlled Media Pipeline: Developer Controlled Media Pipeline
  - Evidence: README.md#Key Features
- Raw Media for Input/Output: Raw Media for Input/Output
  - Evidence: README.md#Key Features
- Callbacks for Congestion Control, FIR and PLI (set on RtcRtpTransceiver): Callbacks for Congestion Control, FIR and PLI (set on RtcRtpTransceiver)
  - Evidence: README.md#Key Features
- STUN/TURN Support: STUN/TURN Support
  - Evidence: README.md#Key Features
- Signaling Client Included: Signaling Client Included
  - Evidence: README.md#Key Features
- KVS Provides STUN/TURN and Signaling Backend: KVS Provides STUN/TURN and Signaling Backend
  - Evidence: README.md#Key Features
- Connect with Android/iOS/Web using pre-made samples: Connect with Android/iOS/Web using pre-made samples
  - Evidence: README.md#Key Features
- Storage for WebRTC [NEW]: Storage for WebRTC [NEW]
  - Evidence: README.md#Key Features
- Ingest media into a Kinesis Video Stream.: Ingest media into a Kinesis Video Stream.
  - Evidence: README.md#Key Features
- Tested on Linux/MacOS: Tested on Linux/MacOS
  - Evidence: README.md#Key Features
- Tested on x64, ARMv5: Tested on x64, ARMv5
  - Evidence: README.md#Key Features
- Build system designed for pleasant cross-compilation: Build system designed for pleasant cross-compilation
  - Evidence: README.md#Key Features

## Technology stack

- Languages: C, C++, CMake, Shell, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: tabulate
- Build/package tools: CMake configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bench/main.cpp, tst/main.cpp, src/include/com/amazonaws/kinesis/video/webrtcclient/NullableDefs.h, src/include/com/amazonaws/kinesis/video/webrtcclient/Stats.h

## Setup and usage

- Tracing high memory and/or cpu usage: If you would like to specifically find the code path that causes high memory and/or cpu usage, you need to recompile the SDK with this command:
- Tracing high memory and/or cpu usage: cmake .. -DLINK_PROFILER=ON
- Tracing high memory and/or cpu usage: The flag will link the SDK with gperftools profiler.

## Limitations and caveats

- Known issues:: Our GStreamer samples leverage MatroskaMux to receive media from its peer and save it to a file. However, MatroskaMux is designed for scenarios where the media's format remains constant throughout streaming. When the media's format changes mid-streaming (referred to as "caps changes"), MatroskaMux encounters limitations, its behavior cannot be pred
- Known issues:: matroskamux matroska-mux.c:1134:gst_matroska_mux_video_pad_setcaps: error: Caps changes are not supported by Matroska
- Known issues:: To address this issue, users need to adapt the pipeline to utilize components capable of managing dynamic changes in media formats. This might involve integrating different muxers or customizing the pipeline to handle caps changes effectively.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c/blob/main/README.md
- README SHA: 3d22ff123b8bea06c30a804848715b90d94c80e2
- Manifests: CMakeLists.txt, bench/CMakeLists.txt, samples/CMakeLists.txt, src/CMakeLists.txt, tst/CMakeLists.txt, scripts/profile-stats/requirements.txt
- Sampled source files: bench/main.cpp, tst/main.cpp, src/include/com/amazonaws/kinesis/video/webrtcclient/NullableDefs.h, src/include/com/amazonaws/kinesis/video/webrtcclient/Stats.h
- Git tree state: captured
- Evidence fingerprint: 7251476579b24800b967b65e72d1c94c5887e91450482818764557dd47589ab0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
