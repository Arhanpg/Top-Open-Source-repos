# awslabs/aws-greengrass-labs-lookoutvision-gstreamer

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-lookoutvision-gstreamer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:28:09+00:00

## Project purpose

This AWS IoT Greengrass component provides a GStreamer plugin that enables you to perform Lookout for Vision anomaly detection in your custom GStreamer pipelines. This plugin takes the image buffer and sends it to Lookout for Vision Edge Agent and gets back the inference result as response.

## Why this project is used

The GStreamer for LookoutForVision Component (aws.greengrass.labs.lookoutvision.GStreamer) provides a GStreamer plugin that enables you to perform Lookout for Vision anomaly detection in your custom GStreamer pipelines.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, CMake, C, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/gst/lookoutvision/gstlookoutvision.cc, src/gst/lookoutvision/gstlookoutvision.h, src/gst/lookoutvisionmeta/gstlookoutvisionmeta.cc, src/gst/lookoutvisionmeta/gstlookoutvisionmeta.h

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-lookoutvision-gstreamer/blob/main/README.md
- README SHA: d90e186bbcecd9312f1721c91f4306d3638c907c
- Manifests: CMakeLists.txt, tst/CMakeLists.txt, mqtt-publish-sample/mqttpublisher-gstreamer-plugin/CMakeLists.txt
- Sampled source files: src/gst/lookoutvision/gstlookoutvision.cc, src/gst/lookoutvision/gstlookoutvision.h, src/gst/lookoutvisionmeta/gstlookoutvisionmeta.cc, src/gst/lookoutvisionmeta/gstlookoutvisionmeta.h
- Git tree state: captured
- Evidence fingerprint: 6830c18166a71ab95257ad0b241f6311aac00653b49fdc5dacca0dfdbab9f710

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
