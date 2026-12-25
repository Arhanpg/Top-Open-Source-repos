# NVIDIA/docker-volume-netshare

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/docker-volume-netshare
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:28:53+00:00

## Project purpose

Mount NFS v3/4, AWS EFS or CIFS inside your docker containers. This is a docker plugin which enables these volume types to be directly mounted within a container.

## Why this project is used

Docker NFS, AWS EFS, Ceph & Samba/CIFS Volume Plugin

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, netshare/drivers/ceph.go, netshare/drivers/cifs.go, netshare/drivers/driver.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security Option: Some CIFS servers may require a specific security mode to connect. The security option defines the sec option that is passed to mount.cifs. More information about available sec options.
- Security Option: e.g.: Apple Time Capsule's require the security mode ntlm.

## Evidence and provenance

- README: https://github.com/NVIDIA/docker-volume-netshare/blob/master/README.md
- README SHA: d6633ef5dcd83280860c9585e8594fa319c4baa6
- Manifests: Dockerfile, Makefile
- Sampled source files: main.go, netshare/drivers/ceph.go, netshare/drivers/cifs.go, netshare/drivers/driver.go
- Git tree state: captured
- Evidence fingerprint: a2afd6457eedcd7aad6598111504ceae66610b81de36a354fec2b22555975599

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
