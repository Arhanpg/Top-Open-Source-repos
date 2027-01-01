# google/cuckoo-index

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cuckoo-index
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:45:36+00:00

## Project purpose

**NOTE** This is not an officially supported Google product.

## Why this project is used

Cuckoo Index: A Lightweight Secondary Index Structure

## Core features

- 100% correct results for lookups with occurring keys (as opposed to per-partition filters).: 100% correct results for lookups with occurring keys (as opposed to per-partition filters).
  - Evidence: README.md#Features
- Configurable scan rate (ratio of false positive partitions) for lookups with non-occurring keys.: Configurable scan rate (ratio of false positive partitions) for lookups with non-occurring keys.
  - Evidence: README.md#Features
- Much smaller footprint size than full-fledged indexes that store full-sized keys.: Much smaller footprint size than full-fledged indexes that store full-sized keys.
  - Evidence: README.md#Features
- Smaller footprint size than per-partition filters for low-to-medium cardinality columns.: Smaller footprint size than per-partition filters for low-to-medium cardinality columns.
  - Evidence: README.md#Features

## Technology stack

- Languages: C++, Starlark, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bitmap_benchmark_test.cc, build_benchmark.cc, common/bit_packing.h, common/bit_packing_benchmark.cc

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: * Requires access to all keys at build time.
- Limitations: * Relatively high build time (in O(n) but with a high constant factor) compared to e.g. per-partition Bloom filters.
- Limitations: * Once built, CI is immutable but fast to query (it uses a rank support structure for efficient rank calls).

## Evidence and provenance

- README: https://github.com/google/cuckoo-index/blob/master/README.md
- README SHA: 824b149c6f5bb8233a0778543e7f48467f4741f2
- Manifests: CMakeLists.txt
- Sampled source files: bitmap_benchmark_test.cc, build_benchmark.cc, common/bit_packing.h, common/bit_packing_benchmark.cc
- Git tree state: captured
- Evidence fingerprint: e1b1262144092f2c6f64f1acd532ae4509560bc19c1333c09b2432f38e9acaad

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
