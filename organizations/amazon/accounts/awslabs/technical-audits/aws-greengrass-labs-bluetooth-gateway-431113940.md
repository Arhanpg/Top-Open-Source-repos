# awslabs/aws-greengrass-labs-bluetooth-gateway

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-bluetooth-gateway
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:13:31+00:00

## Project purpose

Bluetooth and Bluetooth Low Energy (BLE) devices are ubiquitous in our daily lives managing connectivity across smart home automation, retail, entertainment, health and automotive devices. Being comparatively short range (up to 100m), BLE devices are expected to connect (or pair) with a central controller such as mobiles or tablets to process information and act as a gateway to applications and other services.

## Why this project is used

Bluetooth and Bluetooth Low Energy (BLE) devices are ubiquitous in our daily lives managing connectivity across smart home automation, retail, entertainment, health and automotive devices. Being comparatively short range (up to 100m), BLE devices are expected to connect (or pair) with a central controller such as mobiles or tablets to process information and act as a gateway to applications and other services.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, esp32-ble-device/main.py, src/ble/ble_scanner.py, src/ble/ble_uart_controller.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Known Limitations and Prickly Edges:: * BLE Message MTU: 512bytes - Limitation of the ESP32 Board and lack of BLE L2CAP support in MicroPython.
- Known Limitations and Prickly Edges:: * BLE message buffer causes exception if multiple messages read/write simultaneously. Can mitigate by requesting message ACK as per BLE standard but still found can error in some cases.
- Known Limitations and Prickly Edges:: * Central Greengrass component developed using BluePy which out of the box only supports Linux so limitation on architectures the Greengrass BLE Gateway component can be deployed.
- Known Limitations and Prickly Edges:: * Micro-Python for Peripheral - no RTOS or embedded support as yet but FreeRTOS has Nordic UART support that should integrate with some additional qualification.
- Known Limitations and Prickly Edges:: * BLE peripheral are not connected as IoT things to AWS Cloud or Greengrass device, and therefore:
- Known Limitations and Prickly Edges:: * No native support for OTA updates of peripheral devices over BLE.
- Known Limitations and Prickly Edges:: * No certificate-based authentication of peripheral, just of central controller which acts as a proxy. There are ways to prevent unauthorized BLE connections to the central device.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-bluetooth-gateway/blob/main/README.md
- README SHA: 2c3953c0bcf3dcaf46c95f63a39bc594cfd78176
- Manifests: none
- Sampled source files: src/main.py, esp32-ble-device/main.py, src/ble/ble_scanner.py, src/ble/ble_uart_controller.py
- Git tree state: captured
- Evidence fingerprint: b74c540c8b573366de1a6e352ed14cbfd28e44819b409e9065b9acecf0a52f1f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
