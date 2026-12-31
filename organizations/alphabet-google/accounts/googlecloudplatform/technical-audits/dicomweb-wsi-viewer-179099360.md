# GoogleCloudPlatform/dicomweb-wsi-viewer

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dicomweb-wsi-viewer
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:03:43+00:00

## Project purpose

This repository contains a proof-of-concept whole slide imaging viewer powered by a DICOMweb server. This particular tool uses the Google Cloud Healthcare API DICOMweb implementation.

## Why this project is used

Proof of concept whole slide imaging viewer on top of Google Cloud Healthcare DICOM API.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: viewer.js

## Setup and usage

- Getting Started: Once you've created a DICOM store with some DICOM WSIs in it, the following
- Getting Started: steps will bring up the viewer:
- Getting Started: 1) Clone this repository
- Getting Started: 2) Insert client secret id:
- Getting Started: - Open Google Cloud Console
- Getting Started: - Create new OAuth Client ID (type 'Web application')
- Getting Started: - When setting up the OAuth consent screen make sure to add https://www.googleapis.com/auth/cloud-healthcare to the list of scopes.
- Getting Started: - Add http://localhost:8000 to the Authorized JavaScript Origins & Authorized redirect URIs

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dicomweb-wsi-viewer/blob/master/README.md
- README SHA: b69b354950f4a09da37657feac30193368aed508
- Manifests: none
- Sampled source files: viewer.js
- Git tree state: captured
- Evidence fingerprint: fa74bd4031577ec69e395751061d80272dc2df139fffc885b5d3bd0a17e58a1f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
