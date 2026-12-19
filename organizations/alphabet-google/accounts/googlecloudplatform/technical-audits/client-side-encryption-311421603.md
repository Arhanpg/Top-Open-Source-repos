# GoogleCloudPlatform/client-side-encryption

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/client-side-encryption
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:22:13+00:00

## Project purpose

This project wraps gsutil and the Python client library for Google Cloud Storage in order to perform local encryption and decryption.

## Why this project is used

Client side encryption wrappers for gsutil and the GCS Python client library

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, absl-py, cachetools, certifi, cffi, chardet, google-api-core, google-api-python-client, google-auth, google-auth-httplib2, google-cloud-assured-workloads, google-cloud-core, google-cloud-storage, google-crc32c, google-resumable-media, googleapis-common-protos, grpcio, httplib2, idna, libcst, mypy-extensions, numpy, oauth2client, pandas, proto-plus, protobuf, pyasn1, pyasn1-modules, pycparser, python-dateutil, pytz, requests, rsa, scipy, six, tink, typing-extensions, typing-inspect, uritemplate, urllib3
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: encryption_wrapper/__init__.py, encryption_wrapper/common.py, encryption_wrapper/encryption.py, encryption_wrapper/storage.py

## Setup and usage

- Installation: The process for installing this encryption wrapper is as follows:
- Installation: 1. Install the latest release. For example:
- Installation: wget https://github.com/GoogleCloudPlatform/client-side-encryption/releases/download/v0.9.2/client_side_encryption_0.9.2.deb
- Installation: apt-get install -y ./client_side_encryption_0.9.2.deb
- Installation: 2. Create a KMS key (note that this should be in the same region as the instances that will be calling KMS)
- Installation: 3. Create a service account
- Installation: 4. Assign roles to the service account
- Installation: 5. Download the service account's credentials file

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/client-side-encryption/blob/main/README.md
- README SHA: 1fa8a32865b07731d43f1eb4831aac438bbe3658
- Manifests: requirements.txt
- Sampled source files: encryption_wrapper/__init__.py, encryption_wrapper/common.py, encryption_wrapper/encryption.py, encryption_wrapper/storage.py
- Git tree state: captured
- Evidence fingerprint: e2d3a74648df65f38ca9d394f21a96fb69936a51c563a776d2ccd702edc82b96

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
