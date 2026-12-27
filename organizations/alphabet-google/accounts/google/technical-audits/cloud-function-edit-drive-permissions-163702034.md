# google/cloud-function-edit-drive-permissions

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cloud-function-edit-drive-permissions
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:08:08+00:00

## Project purpose

This is not an officially supported Google product, though support will be provided on a best-effort basis.

## Why this project is used

This sample Cloud Function code is designed to remove permissions from a Drive file where the file is visible across the entire domain. The Function is triggered against a Pub/Sub payload that contains Drive document metadata and sharing events that would prompt the Function to execute.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: google-api-python-client, google-auth, google-cloud-pubsub, google-oauth, oauth2client
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/cloud-function-edit-drive-permissions/blob/master/README.md
- README SHA: d9ace15a57473595fe6bbdf57645b1bf7ab2f037
- Manifests: requirements.txt
- Sampled source files: main.py
- Git tree state: captured
- Evidence fingerprint: 7954fca3ef3ecd2e5749e7a26a012f6972ab04389fd800dfd0cc0a2f61ca4de4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
