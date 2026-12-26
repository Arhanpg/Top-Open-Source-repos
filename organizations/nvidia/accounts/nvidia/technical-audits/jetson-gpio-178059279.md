# NVIDIA/jetson-gpio

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/jetson-gpio
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:20:03+00:00

## Project purpose

Jetson TX1, TX2, AGX Xavier, and Nano development boards contain a 40 pin GPIO header, similar to the 40 pin header in the Raspberry Pi. These GPIOs can be controlled for digital input and output using the Python library provided in the Jetson GPIO Library package. The library has the same API as the RPi.GPIO library for Raspberry Pi in order to provide an easy way to move applications running on the Raspberry Pi to the Jetson board.

## Why this project is used

A Python library that enables the use of Jetson's GPIOs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/python/Jetson/__init__.py, lib/python/Jetson/GPIO/__init__.py, lib/python/Jetson/GPIO/constants.py, lib/python/Jetson/GPIO/gpio.py

## Setup and usage

- Installation: These are the way to install Jetson.GPIO python modules on your system. For the samples applications, please clone this repository to your system.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/jetson-gpio/blob/master/README.md
- README SHA: 760756bbe84ff922e86b298df1d5ca85dcd7c073
- Manifests: setup.py, samples/docker/Dockerfile
- Sampled source files: lib/python/Jetson/__init__.py, lib/python/Jetson/GPIO/__init__.py, lib/python/Jetson/GPIO/constants.py, lib/python/Jetson/GPIO/gpio.py
- Git tree state: captured
- Evidence fingerprint: 350795be1679b1897881ce097cff1ef77bdd81195ab6f845dc4c201ede20a76c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
