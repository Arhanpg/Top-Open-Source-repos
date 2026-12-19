# aws/aws-iot-device-sdk-cpp

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-device-sdk-cpp
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:21:18+00:00

## Project purpose

A new AWS IoT Device SDK is now available. It is a complete rework, built to improve reliability, performance, and security. We invite your feedback!

## Why this project is used

SDK for connecting to AWS IoT from a device using C++

## Core features

No separately supported feature list extracted.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Action.cpp, src/ClientCore.cpp, src/ClientCoreState.cpp, src/discovery/Discovery.cpp

## Setup and usage

- Installation: This section explains the individual steps to retrieve the necessary files and be able to build your first application using the AWS IoT C++ SDK.
- Installation: The SDK uses CMake to generate the necessary Makefile. CMake version 3.2 and above is required.
- Installation: * Make sure to have latest CMake installed. Minimum required version is 3.2
- Installation: * Compiler should support C++11 features. We have tested this SDK with gcc 5+, clang 3.8 and on Visual Studio 2015.
- Installation: * OpenSSL has version 1.1.0 and libssl-dev has version 1.1.0.
- Installation: * You can find basic information on how to set up the above on some popular platforms in Platform.md
- Installation: * The SDK itself builds as a library by default. All the samples/tests link to the library. The library target is aws-iot-sdk-cpp
- Installation: * Unit tests - aws-iot-unit-tests

## Limitations and caveats

- Porting to different platforms: The SDK has been written to adhere to C++11 standard without any additional compiler specific features enabled. It should compile on any platform that has a modern C++11 enabled compiler without issue.
- Porting to different platforms: The platform should be able to provide a C++11 compatible threading implementation (eg. pthread on linux).
- Porting to different platforms: TLS libraries can be added by simply implementing a derived class of NetworkConnection and providing an instance to the Client.
- Porting to different platforms: We provide the following reference implementations for the Network layer:
- Porting to different platforms: * OpenSSL - MQTT over TLS using OpenSSL v1.1.0. Tested on Windows (VS 2015) and Linux
- Porting to different platforms: * The provided implementation requires OpenSSL to be pre-installed on the device
- Porting to different platforms: * Use the mqtt port setting from the config file while setting up the network instance
- Porting to different platforms: * MbedTLS - MQTT over TLS using MbedTLS. Tested on Linux

## Evidence and provenance

- README: https://github.com/aws/aws-iot-device-sdk-cpp/blob/master/README.md
- README SHA: 789edbab891a885ce4d1ec41a7ac731a3fc15c09
- Manifests: CMakeLists.txt, cli/CMakeLists.txt, samples/Discovery/CMakeLists.txt, samples/Jobs/CMakeLists.txt, samples/JobsAgent/CMakeLists.txt, samples/PubSub/CMakeLists.txt
- Sampled source files: src/Action.cpp, src/ClientCore.cpp, src/ClientCoreState.cpp, src/discovery/Discovery.cpp
- Git tree state: captured
- Evidence fingerprint: 3c43734279dfff2bc344d14063496a8ea512f854f0a52bee7c944413c9176250

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
