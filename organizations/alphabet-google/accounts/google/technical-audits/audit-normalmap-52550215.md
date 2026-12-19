# google/audit-normalmap

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/audit-normalmap
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:20:13+00:00

## Project purpose

audit-normalmap is a tool to check internal consistency of normal map image files.

## Why this project is used

audit-normalmap is a tool to check internal consistency of normal map image files.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, JavaScript, Shell, HTML, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: audit-many/index.js, audit-many/audit-many.sh, audit-normalmap.c

## Setup and usage

- Usage: git submodule update --remote
- Usage: ./audit-normalmap infile.tga
- Usage: * -o output.hdr: additional to a text report, output an image file
- Usage: highlighting the regions of the image that contain inconsistent normals.
- Usage: * Red channel: inconsistencies with heightmap (if present).
- Usage: * Green channel: denormal vectors.
- Usage: * Blue channel: internal inconsistencies (M.C.Escher).
- Usage: * -c: do not show global inconsistencies that can be fixed by scaling the

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/audit-normalmap/blob/master/README.md
- README SHA: 1feb57d6ae25934f85428a03b4900d975089f77d
- Manifests: Makefile
- Sampled source files: audit-many/index.js, audit-many/audit-many.sh, audit-normalmap.c
- Git tree state: captured
- Evidence fingerprint: c5b979864c3cbadb8d38cb81901ab56a47cc32d1963998cfc34a4063e27b6a1f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
