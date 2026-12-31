# GoogleCloudPlatform/docker-registry-driver-gcs

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/docker-registry-driver-gcs
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:21:38+00:00

## Project purpose

**Update, February 2015**: We've launched Google Container Registry and recommend using it instead of docker-registry. Container Registry is a private Docker registry running on Google Cloud Storage. It uses the same authentication, storage, and billing as docker-registry, without the need to run a host instance for your registry. Images on Google Container Registry can be accessed easily from Google Compute Engine, Managed VMs, Google Container Engine, non-Google cloud providers, or your own machines.

## Why this project is used

Docker Registry Google Cloud Storage driver

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: docker-registry-core, gcs-oauth2-boto-plugin
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: docker_registry/__init__.py, docker_registry/drivers/__init__.py, docker_registry/drivers/gcs.py, run.sh

## Setup and usage

- Usage: After google/docker-registry is built or pulled from the public registry you can push/pull docker images to/from your Google Cloud Storage bucket.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/docker-registry-driver-gcs/blob/master/README.md
- README SHA: b8de0041773897446d69274b1809b0d0f59c596d
- Manifests: Dockerfile, requirements.txt, setup.py
- Sampled source files: docker_registry/__init__.py, docker_registry/drivers/__init__.py, docker_registry/drivers/gcs.py, run.sh
- Git tree state: captured
- Evidence fingerprint: e1ad3924607863f5e200ae1bc5a1b020c9815fce598b127495ef454248afd1b3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
