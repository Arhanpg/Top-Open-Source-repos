# aws/aws-iot-device-sdk-arduino-yun

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-device-sdk-arduino-yun
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:19:25+00:00

## Project purpose

> This repository is archived and no longer maintained. The AWS IoT Arduino Yún SDK reached end of support on June 19, 2026. It no longer receives updates, including security updates, and the Arduino Yún hardware it was built for has been discontinued. > > The source remains available, read-only, for historical reference. We do not recommend it for new or existing projects. > > For current, supported ways to connect devices to AWS IoT, see the AWS IoT Device SDKs.

## Why this project is used

SDK for connecting to AWS IoT from an Arduino Yún.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, C, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: AWS-IoT-Python-Runtime/lib/comm/__init__.py, AWS-IoT-Python-Runtime/lib/comm/communicationServer.py, AWS-IoT-Python-Runtime/lib/comm/serialCommunicationServer.py, AWS-IoT-Python-Runtime/lib/command/__init__.py

## Setup and usage

- Installation on Mac OS/Linux: Before proceeding to the following steps, please make sure that you have expect installed on your computer and correctly installed the Arduino IDE.
- Installation on Mac OS/Linux: For Ubuntu, simply run sudo apt-get install expect.
- Installation on Mac OS/Linux: For Mac, expect is installed as default.
- Installation on Mac OS/Linux: For Arduino IDE installation on Linux, please visit here.
- Installation on Mac OS/Linux: 1. Setup the Arduino Yún board and connect it to WiFi. Obtain its IP address and password.
- Installation on Mac OS/Linux: 2. Make sure your computer is connected to the same network (local IP address range).
- Installation on Mac OS/Linux: 3. Download the AWS IoT CA file from here.
- Installation on Mac OS/Linux: 4. Put your AWS IoT CA file, private key and certificate into AWS-IoT-Arduino-Yun-SDK/AWS-IoT-Python-Runtime/certs. If you are using MQTT over Websocket, you can put only your AWS IoT CA file into the directory. You should have a correctly configured AWS Identity and Access Management (IAM) role with a proper policy, and a pair of AWS Access Key an

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-iot-device-sdk-arduino-yun/blob/master/README.md
- README SHA: 84abbdcf7985399504b0b2e607571a92a17a2cd0
- Manifests: none
- Sampled source files: AWS-IoT-Python-Runtime/lib/comm/communicationServer.py, AWS-IoT-Python-Runtime/lib/comm/serialCommunicationServer.py
- Git tree state: captured
- Evidence fingerprint: e8adf9fcc987076cc7911af9cc0f1becd90a7305a0e24a33cf97dc3803f41069

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
