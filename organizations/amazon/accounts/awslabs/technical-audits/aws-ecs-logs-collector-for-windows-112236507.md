# awslabs/aws-ecs-logs-collector-for-windows

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-ecs-logs-collector-for-windows
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:46:33+00:00

## Project purpose

This project was created to collect Amazon ECS log files and OS logs for troubleshooting Amazon ECS on Windows customer support cases.

## Why this project is used

The script will be used to collect general os logs as well as Docker and ecs-agent logs, it also support to enable debug mode for docker and ecs-agent in Windows 2016.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Usage: Run this script as an elevated user:
- Usage: Invoke-WebRequest -OutFile ecs-logs-collector.ps1 https://raw.githubusercontent.com/awslabs/aws-ecs-logs-collector-for-windows/refs/heads/master/ecs-logs-collector.ps1
- Usage: .\ecs-logs-collector.ps1
- Usage: The script can be used in normal(Brief) or debug mode.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-ecs-logs-collector-for-windows/blob/master/README.md
- README SHA: 680a4e93493c4715fcf3467d22f1a53016a67052
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: dc86f3c0c1e9e2ee5ed98fa475f2cf4e17f97540d33e97797823cdad6f359336

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
