# awslabs/aws-streamer

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-streamer
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:01:33+00:00

## Project purpose

The AWS Streamer is a collection of video processing and streaming tools for AWS platform. It will enable users to stream from multiple camera sources, process the video streams and upload to the cloud and/or local storage. It can be used standalone on the edge device, inside AWS Lambda functions, AWS ECS container or running on an AWS IoT Greengrass as a Lambda.

## Why this project is used

Video Processing for AWS

## Core features

- Streams from multiple cameras in parallel locally and to the cloud: Streams from multiple cameras in parallel locally and to the cloud
  - Evidence: README.md#Key Features
- Upload video streams in chunks to the S3 and/or store in the local disk: Upload video streams in chunks to the S3 and/or store in the local disk
  - Evidence: README.md#Key Features
- Upload video streams directly to Kinesis Video Streams: Upload video streams directly to Kinesis Video Streams
  - Evidence: README.md#Key Features
- Perform ML inference on the video stream: Perform ML inference on the video stream
  - Evidence: README.md#Key Features
- Run computer vision algorithm on the video streams: Run computer vision algorithm on the video streams
  - Evidence: README.md#Key Features
- Preview live stream in the browser: Preview live stream in the browser
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, C++, CMake, HTML, C, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: PyGObject, attrs, autopep8, boto3, dataclasses, flake8, flask, numpy, pebble, pycairo, pytest, pytest-benchmark, requests, urllib3
- Build/package tools: CMake configuration, Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: awstreamer/gst_plugins/mxnet/src/common.hpp, awstreamer/gst_plugins/mxnet/src/gstmxnet.cpp, awstreamer/gst_plugins/mxnet/src/gstmxnet.h, awstreamer/gst_plugins/mxnet/src/ImageProcessor.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-streamer/blob/master/README.md
- README SHA: 8ee2ecf01b87ea032f3b15b0ecc418e2cd51bc9d
- Manifests: CMakeLists.txt, Dockerfile, requirements.txt, setup.py, awstreamer/CMakeLists.txt, awstreamer/gst_metadata/CMakeLists.txt
- Sampled source files: awstreamer/gst_plugins/mxnet/src/common.hpp, awstreamer/gst_plugins/mxnet/src/gstmxnet.cpp, awstreamer/gst_plugins/mxnet/src/gstmxnet.h, awstreamer/gst_plugins/mxnet/src/ImageProcessor.cpp
- Git tree state: captured
- Evidence fingerprint: 7f55f6c53e7c3dba66fc47e8cfdda466c930e4c597274ff9bf97bf0944276763

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
