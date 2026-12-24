# awslabs/aws-ec2rescue-linux

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-ec2rescue-linux
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:44:50+00:00

## Project purpose

Amazon Elastic Compute Cloud (EC2) Rescue for Linux (ec2rl) is a framework for executing diagnostic and troubleshooting modules to analyze and remediate issues on Linux instances on AWS.

## Why this project is used

Amazon Web Services Elastic Compute Cloud (EC2) Rescue for Linux is a python-based tool that allows for the automatic diagnosis of common problems found on EC2 Linux instances.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Makefile, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/python3/certifi/__main__.py, ec2rlcore/main.py, lib/boto3/__init__.py, lib/boto3/compat.py

## Setup and usage

- Installation: No ec2rl specific installation required. Unpack the tarball and run the tool.
- Usage: ec2rl: A framework for executing diagnostic and troubleshooting
- Usage: modules for analyzing issues on Linux instances on AWS.
- Usage: ec2rl [subcommand] [parameters]
- Usage: The following are the accepted subcommands:
- Usage: menu-config - use a text-based menu system to create a configuration file, configuration.cfg
- Usage: save-config - use the provided arguments to create a configuration file, configuration.cfg
- Usage: run - executes modules

## Limitations and caveats

- What are the limitations of the bundled build?: SSL and curses functionality may not work depending upon the versions of these libraries on the system. This impacts three subcommands:
- What are the limitations of the bundled build?: 1. The "menu-config" subcommand may not function.
- What are the limitations of the bundled build?: 2. The "upload" subcommand may not function.
- What are the limitations of the bundled build?: 3. The "version-check" subcommand may not function.

## Evidence and provenance

- README: https://github.com/awslabs/aws-ec2rescue-linux/blob/develop/README.md
- README SHA: 97857686d3e7f38a6ec9923dbd16b1a1d2ce894c
- Manifests: Makefile, requirements.txt
- Sampled source files: lib/python3/certifi/__main__.py, ec2rlcore/main.py, lib/boto3/__init__.py, lib/boto3/compat.py
- Git tree state: captured
- Evidence fingerprint: 037bd9213d4c624bfb4be40935ceab3ef502c4c6c1229551a323ca0b73dd5d6a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
