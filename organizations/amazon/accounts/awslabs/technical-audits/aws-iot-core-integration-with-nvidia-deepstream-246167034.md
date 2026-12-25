# awslabs/aws-iot-core-integration-with-nvidia-deepstream

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iot-core-integration-with-nvidia-deepstream
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:38:37+00:00

## Project purpose

This project implements protocol adaptor between NVIDIA DeepStream SDK and AWS (edge to cloud messaging). The adaptor implements the API for client applications to publish inference results or metadata using MQTT messages to AWS IoT Core.

## Why this project is used

This project implements protocol adaptor between NVIDIA DeepStream SDK and AWS (edge to cloud messaging). The adaptor implements the API for client applications to publish inference results or metadata using MQTT messages to AWS IoT Core.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, C++, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws_protocol_adaptor/device_client/aws_config_parser.c, aws_protocol_adaptor/device_client/aws_config_parser.h, aws_protocol_adaptor/device_client/aws_iot_config.h, aws_protocol_adaptor/device_client/aws_nvmsgbroker.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iot-core-integration-with-nvidia-deepstream/blob/master/README.md
- README SHA: 0f83d6cbeeac16f17abdeddf879a19ec57cee195
- Manifests: aws_protocol_adaptor/device_client/Makefile
- Sampled source files: aws_protocol_adaptor/device_client/aws_config_parser.c, aws_protocol_adaptor/device_client/aws_config_parser.h, aws_protocol_adaptor/device_client/aws_iot_config.h, aws_protocol_adaptor/device_client/aws_nvmsgbroker.c
- Git tree state: captured
- Evidence fingerprint: 73311a80bb1623c187bc80efbe093c82fe8ccc1dff537cc43451da3c9bad18b7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
