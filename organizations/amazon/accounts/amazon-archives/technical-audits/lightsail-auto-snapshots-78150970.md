# amazon-archives/lightsail-auto-snapshots

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/lightsail-auto-snapshots
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-14T09:10:59+00:00

## Project purpose

An AWS Lambda function to automatically snapshot all Amazon Lightsail virtual private servers in an account and retain them for a given number of days. The included AWS Serverless Application Model (SAM) template will upload and create the function, grant it the permissions necessary to list your Lightsail instances and snapshots and create and delete snapshots, and schedule it to run once per day.

## Why this project is used

Lambda function to automatically back up your Lightsail instances.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/index.py

## Setup and usage

- Usage: To install this function, ensure you have the [AWS Command Line Interface
- Usage: (AWS CLI)][cli] installed and configured.
- Usage: Run the deploy script and optionally specify the region to install the function
- Usage: and the number of days for which snapshots should be retained. By default, the
- Usage: script will install the function into your default configured region and retain
- Usage: snapshots for 30 days.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/lightsail-auto-snapshots/blob/master/README.md
- README SHA: 85da428b124ebfd66dce59e1ed5715629a638e02
- Manifests: none
- Sampled source files: lambda/index.py
- Git tree state: captured
- Evidence fingerprint: c96fda228eb52d449438ebb78f00bd5e0c35cb588a7059e7d5ed8e870ac086a1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
