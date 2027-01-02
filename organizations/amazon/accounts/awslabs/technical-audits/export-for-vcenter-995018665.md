# awslabs/export-for-vcenter

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/export-for-vcenter
- Default branch: development
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:42:08+00:00

## Project purpose

Export for vCenter is a Python script designed to collect inventory data from VMware vCenter. It retrieves only data that is required as inputs for AWS Transform for VMware and AWS Transform Assessments. Data is written out with filenames and column headers that match the RVTools CSV format. This is not a replacement for RVTools as it retrieves only the data required by AWS Transform.

## Why this project is used

An RVTools alternative for use with AWS Transform for VMware and AWS Assessments.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: pytest, pytest-cov, pyvmomi, six
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/collectors/__init__.py, src/collectors/host_collector.py, src/collectors/network_collector.py

## Setup and usage

- Getting started: Why might you want to use Export for vCenter instead of RVTools?
- Getting started: - You do not want to install a Windows executable to retrieve vCenter inventory.
- Getting started: - Your Application Security group has already approved Python, and you do not want to wait for RVTools aproval.
- Getting started: - You want to see exactly which API calls are being made against your vCenter Server.
- Getting started: - You are a Mac or Linux user and do not want to use Windows to retrieve vCenter inventory.
- Getting started: - You want control over which VMs get exported.
- Getting started: - You need to ensure only the minimum required information is exported from vCenter
- Basic Usage: The main script is located in the src/ directory. Run it from the project root:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/export-for-vcenter/blob/development/README.md
- README SHA: 45a9ef19800879e86f5bbd3a483e37e6a2084630
- Manifests: requirements.txt
- Sampled source files: src/__init__.py, src/collectors/__init__.py, src/collectors/host_collector.py, src/collectors/network_collector.py
- Git tree state: captured
- Evidence fingerprint: 21209814fd12e9b98973ae31237f39d3ffce0446af4637ff9fbe5bb3c953e1db

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
