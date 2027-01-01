# google/cwisstable

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cwisstable
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:52:00+00:00

## Project purpose

cwisstable is a single-header C11 port of the Abseil project's SwissTables. This project is intended to bring the proven performance and flexibility of SwissTables to C projects which cannot require a C++ compiler or for projects which otherwise struggle with dependency management.

## Why this project is used

Single-header C11 port of https://abseil.io SwissTable

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, Starlark, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ci/clang-format.sh, cwisstable/cwisstable_benchmark.cc, cwisstable/cwisstable_test.cc, cwisstable/declare.h

## Setup and usage

No setup information established.

## Limitations and caveats

- Compatibility Warnings: We don't version cwisstable.h; instead, users are expected to vendor the
- Compatibility Warnings: unified file into their projects and manually update it; cwisstable's
- Compatibility Warnings: distribution method (or, lack of one) is intended to eliminate all friction to
- Compatibility Warnings: its use in traditional C projects.
- Compatibility Warnings: That said, we do not provide any kind of ABI or API stability from one revision
- Compatibility Warnings: to another that would allow cwisstable.h to appear in another library's public
- Compatibility Warnings: headers. You must not, under any circumstances, expose this header in your
- Compatibility Warnings: public headers. Doing so may clash with _another_ project making the same

## Evidence and provenance

- README: https://github.com/google/cwisstable/blob/main/README.md
- README SHA: e328be8da5603e004cd75298412ef6daf118b5c5
- Manifests: none
- Sampled source files: ci/clang-format.sh, cwisstable/cwisstable_benchmark.cc, cwisstable/cwisstable_test.cc, cwisstable/declare.h
- Git tree state: captured
- Evidence fingerprint: d29567cac36ea4ca4ed614adede45d96f404bf91983adefe37bb4f2fad816774

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
