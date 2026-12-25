# awslabs/aws-iot-framework-for-agl

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iot-framework-for-agl
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:03:24+00:00

## Project purpose

AWS IoT Framework for AGL is the reference implementation to enable native integration of AWS IoT Greengrass and AWS IoT into the AGL software stack. The AWS IoT Framework is composed of the AWS Greengrass Core and a AWS IoT binding service. The AWS IoT binding service is built using AGL Framework SDK and AWS IoT device SDK to provide APIs for publishing and subscribing to MQTT topics on AWS Greengrass core.

## Why this project is used

AWS IoT Framework for AGL is the reference implementation to enable native integration of AWS Greengrass and AWS IoT into the AGL software stack. This allows developers, OEMS, suppliers and Auto Tech start-ups to easily connect their implementations to the AWS cloud.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, CMake, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deployment/build-wgt.sh, source/aws-iot-binding/aws-iot-afb/binding/application.cpp, source/aws-iot-binding/aws-iot-afb/binding/application.hpp, source/aws-iot-binding/aws-iot-afb/binding/aws-gg-pubsub.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iot-framework-for-agl/blob/master/README.md
- README SHA: e718337cf7d9b89fe3725a244bb5e43522c4c385
- Manifests: source/aws-iot-binding/CMakeLists.txt, source/aws-iot-binding/aws-iot-afb/CMakeLists.txt, source/aws-iot-binding/data/CMakeLists.txt
- Sampled source files: deployment/build-wgt.sh, source/aws-iot-binding/aws-iot-afb/binding/application.cpp, source/aws-iot-binding/aws-iot-afb/binding/application.hpp, source/aws-iot-binding/aws-iot-afb/binding/aws-gg-pubsub.cpp
- Git tree state: captured
- Evidence fingerprint: 6a71ebf7ca590b31e1e3c89e588607f17623394233001824dff35497963d8734

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
