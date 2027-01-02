# awslabs/engineering-development-hub

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/engineering-development-hub
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:41:04+00:00

## Project purpose

Engineering Development Hub (EDH) is a complete environment designed to help you run your engineering workloads on AWS and run your simulations at scale.

## Why this project is used

Engineering Development Hub (EDH) is a solution that helps customers deploy and operate a multiuser environment for computationally intensive workflows.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HTML, Jinja, Shell, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Babel, PyYAML, aws-cdk-lib, boto3, botocore, colored, cryptography, email-validator, jinja2, psycopg, pydantic, questionary, requests, rich
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/soca/cluster_manager/mesh_sidecar/app.py, source/soca/cluster_manager/overlay_daemon/__main__.py, source/soca/cluster_manager/tools/edhctl/app.py, source/soca/cluster_manager/tools/j2generator/app.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/engineering-development-hub/blob/main/README.md
- README SHA: d406bba0d44c1f03a0a6079a281709f8b17640bb
- Manifests: source/requirements.txt, installer/resources/src/requirements.txt, installer/resources/functions/UsbAllowlistResolver/requirements.txt, installer/resources/src/helpers/cdk/cross_region/setup.py
- Sampled source files: source/soca/cluster_manager/mesh_sidecar/app.py, source/soca/cluster_manager/overlay_daemon/__main__.py, source/soca/cluster_manager/tools/edhctl/app.py, source/soca/cluster_manager/tools/j2generator/app.py
- Git tree state: captured
- Evidence fingerprint: 526dad2540586c6c03cb078685ace7dd4e4196ab4a046b35eb92108da0922189

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
