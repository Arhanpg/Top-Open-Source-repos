# GoogleCloudPlatform/container-image-transfer

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/container-image-transfer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:31:07+00:00

## Project purpose

This is not an officially supported Google product.

## Why this project is used

This is not an officially supported Google product.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: dumpimage.sh

## Setup and usage

- Usage: To use the script, first download and install crane from https://github.com/google/go-containerregistry/releases,
- Usage: dumpimage.sh image dest-dir
- Usage: You can laterly run the auto.sh in dest-dir to upload the image to another registry.
- Usage: To use the generated auto.sh, you need to set the following environment variables:
- Usage: - TARGETHOST: the hostname of private registry you want to push to.
- Usage: - TARGETNAMESPACE: the namespace ifn that registry you want to push to, default is "library"
- Usage: - AUTHCRED: the credentials used for authenticate to the registry, for basic authentication,
- Usage: use this command to set(assume user and pass are username and password respectively):

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/container-image-transfer/blob/main/README.md
- README SHA: ceabc9a561bb5c2e6b8471a60c57565d51d873e7
- Manifests: none
- Sampled source files: dumpimage.sh
- Git tree state: captured
- Evidence fingerprint: 6d2df8a15de6638257dc46c884e69a37cc40f41da95c6df0b32b9652cf8375c6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
