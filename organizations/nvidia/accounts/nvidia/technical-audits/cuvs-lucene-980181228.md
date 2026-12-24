# NVIDIA/cuvs-lucene

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cuvs-lucene
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:22:11+00:00

## Project purpose

> [!IMPORTANT] > Active development of this project has moved to the cuVS repository. Please open new issues and pull requests against cuvs-lucene there instead of in this repository. See NVIDIA/cuvs#2353 for more information.

## Why this project is used

A Lucene codec for vector search and clustering on the GPU

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: commons-io, cuvs-java, cuvs-lucene, cuvs-lucene-benchmarks, examples, jacoco-maven-plugin, jmh-core, jmh-generator-annprocess, lucene-backward-codecs, lucene-codecs, lucene-core, lucene-test-framework, maven-assembly-plugin, maven-clean-plugin, maven-compiler-plugin, maven-deploy-plugin, maven-install-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-project-info-reports-plugin, maven-resources-plugin, maven-shade-plugin, maven-site-plugin, maven-source-plugin, maven-surefire-plugin, spotless-maven-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bench/src/main/java/com/nvidia/cuvs/lucene/benchmarks/AcceleratedHnswIndexingBenchmarks.java, bench/src/main/java/com/nvidia/cuvs/lucene/benchmarks/AcceleratedHnswSearchBenchmarks.java, bench/src/main/java/com/nvidia/cuvs/lucene/benchmarks/CagraIndexingBenchmarks.java, bench/src/main/java/com/nvidia/cuvs/lucene/benchmarks/CagraSearchBenchmarks.java

## Setup and usage

- Getting Started: The example below plugs the GPU-accelerated HNSW codec into a standard Lucene IndexWriter. Once the codec is set on the IndexWriterConfig, indexing proceeds exactly as it would with the default Lucene codec, and search uses the stock KnnFloatVectorQuery.
- Getting Started: Before running it, make sure cuVS is installed and available on your system library load path. The cuVS tarball install instructions show how to set this up.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cuvs-lucene/blob/main/README.md
- README SHA: d609bcc335edf0b7d2e419441044d3646dcf268f
- Manifests: pom.xml, bench/pom.xml, examples/pom.xml
- Sampled source files: bench/src/main/java/com/nvidia/cuvs/lucene/benchmarks/AcceleratedHnswIndexingBenchmarks.java, bench/src/main/java/com/nvidia/cuvs/lucene/benchmarks/AcceleratedHnswSearchBenchmarks.java, bench/src/main/java/com/nvidia/cuvs/lucene/benchmarks/CagraIndexingBenchmarks.java, bench/src/main/java/com/nvidia/cuvs/lucene/benchmarks/CagraSearchBenchmarks.java
- Git tree state: captured
- Evidence fingerprint: 8a690a8d7169c25f4214b6a639727aef592ff2dfe1fbbbb7d063cfef401ece87

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
