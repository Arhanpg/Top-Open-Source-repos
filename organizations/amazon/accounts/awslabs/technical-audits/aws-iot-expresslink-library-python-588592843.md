# awslabs/aws-iot-expresslink-library-python

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iot-expresslink-library-python
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:02:03+00:00

## Project purpose

This project is a library to interface with AWS IoT ExpressLink modules with Linux/macOS/Windows devices running Python or microcontrollers running CircuitPython and MicroPython. It uses AT commands and provides a thin Python wrapper for parsing and integrating into your Python-based projects.

## Why this project is used

This project is a library to interface with AWS IoT ExpressLink modules with Linux/macOS/Windows devices running Python or microcontrollers running CircuitPython and MicroPython. It uses AT commands and provides a thin Python wrapper for parsing and integrating into your Python-based projects.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/aws_iot_expresslink.py

## Setup and usage

- Installation: On Python using Linux/macOS/Windows, download and copy the aws_iot_expresslink.py file from this repository into your project or package folder. You can also install it as pip package using pip install git+https://github.com/awslabs/aws-iot-expresslink-library-python.git
- Installation: On CircuitPython, download and copy the aws_iot_expresslink.py file from this repository into your CIRCUITPY/lib/ folder.
- Installation: On MicroPython, download and copy the aws_iot_expresslink.py file from this repository into your /pyboard/ folder using rshell.
- Usage: First, import the library:
- Usage: from aws_iot_expresslink import ExpressLink
- Usage: Second, create the ExpressLink object and pass necessary signal pins:
- Usage: el = ExpressLink(port='/dev/tty.usbserial-14440') # pySerial on Linux
- Usage: el = ExpressLink(rx=board.RX, tx=board.TX) # CircuitPython

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iot-expresslink-library-python/blob/main/README.md
- README SHA: aa7d88f809318fa9557ae3d02406ae464bdb2a69
- Manifests: none
- Sampled source files: src/aws_iot_expresslink.py
- Git tree state: captured
- Evidence fingerprint: 3162cb4db4a954e2e72aeae07c4d37813d9e09cf2afed1cae01d5b552be51b8d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
