# google/amp-client-id-library

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/amp-client-id-library
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:10:45+00:00

## Project purpose

**NOTE: The library below is intended to be used in conjuction with the yet-to-be-released AMP Client ID API for custom integrations. Code and JavaScript libraries below aren't useful yet. If you want to use the AMP Client ID API in conjuction with Google Analytics, please consult the documentation for the AMP Client ID API in Google Analytics.**

## Why this project is used

**NOTE: The library below is intended to be used in conjuction with the yet-to-be-released AMP Client ID API for custom integrations. Code and JavaScript libraries below aren't useful yet. If you want to use the AMP Client ID API in conjuction with Google Analytics, please consult the documentation for the AMP Client ID API in Google Analytics.**

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: chai, http-server, mocha, sinon, sinon-chai
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.js, ampcid.extern.js, test.js

## Setup and usage

- Usage: Choose one of the following options to integrate the Google AMP Client ID Library in your non-AMP pages:
- Cookie usage: The Google AMP Client ID library uses the AMP_TOKEN cookie to store information. This cookie serves two purposes:
- Cookie usage: 1. To persist a security token that is received from the API server, which can be used to exchange CID values next time.
- Cookie usage: 2. To act as a lock so that no concurrent requests are being sent.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/amp-client-id-library/blob/master/README.md
- README SHA: 674a92627ebefa7ba2462ce028fbc847c97dcdee
- Manifests: package.json
- Sampled source files: index.js, ampcid.extern.js, test.js
- Git tree state: captured
- Evidence fingerprint: b2aca44f40835db06ca158f3c1416b3f57b8b695efccd117c5b2043acacdb1de

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
