# industrial-edge/mounting-an-nfs-share-to-ied

- Company: Siemens
- Account: industrial-edge
- Repository: https://github.com/industrial-edge/mounting-an-nfs-share-to-ied
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:12:36+00:00

## Project purpose

This is a tutorial on how to use a Network File System protocol (NFS for short) to connect a shared folder located on a server to a Industrial Edge Device and use it as a volume for Docker container.

## Why this project is used

This example shows how to mount an NFS share to Industrial Edge Device as a volume.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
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

- Installation: A step by step installation guide can be found in the docs
- Installation: If installed correctly, the *shared* folder at the server will be mounted to the *nfs* folder at the Industrial Edge Device.
- Usage: After installing the app to Industrial Edge Device, you should be able to SSH to the OpenSSH-server container to test that everything works correctly. Use the following credentials on your machine to connect to the Edge device to see how the NFS Docker volumes work.
- Usage: ssh edge@192.168.178.20 -p 45555

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/industrial-edge/mounting-an-nfs-share-to-ied/blob/main/README.md
- README SHA: bbf4ef4ccabf025fa56789c34f662b476280a8c9
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: d8d2a5486ea971b98d017d3d24ff012acd54ddcec50702a5478f9453f38fcf63

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
