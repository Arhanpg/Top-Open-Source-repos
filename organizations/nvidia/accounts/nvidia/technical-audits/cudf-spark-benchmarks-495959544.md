# NVIDIA/cudf-spark-benchmarks

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cudf-spark-benchmarks
- Default branch: dev
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:19:15+00:00

## Project purpose

A repo for Spark related benchmark sets and utilities using the NVIDIA cuDF plugin for Apache Spark.

## Why this project is used

cuDF plugin Benchmarks – benchmark sets and utilities for the NVIDIA cuDF plugin for Apache Spark

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Scala, Java, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: commons-cli, gson, hadoop-client, junit, maven-compiler-plugin, maven-dependency-plugin, maven-jar-plugin, mockito-core, scala-library, scala-maven-plugin, scalatest_${scala.binary.version}, spark-core_${scala.binary.version}, spark-rapids-env-detector, spark-sql_${scala.binary.version}, tpcds-gen, tpch-gen, zstandard
- Build/package tools: Maven project manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: env-detector/src/main/scala/com/nvidia/sparkrapids/envdetector/benchmark/BenchmarkConfig.scala, env-detector/src/main/scala/com/nvidia/sparkrapids/envdetector/benchmark/BenchmarkModels.scala, env-detector/src/main/scala/com/nvidia/sparkrapids/envdetector/benchmark/BenchmarkRunner.scala, env-detector/src/main/scala/com/nvidia/sparkrapids/envdetector/benchmark/CpuBenchmark.scala

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cudf-spark-benchmarks/blob/dev/README.md
- README SHA: 97e88661bb0bee4814c52cc1f2e156f6f5cd3e03
- Manifests: env-detector/pom.xml, yarn-resource-cost/pyproject.toml, nds-h/tpch-gen/Makefile, nds-h/tpch-gen/pom.xml, nds/tpcds-gen/Makefile, nds/tpcds-gen/pom.xml
- Sampled source files: env-detector/src/main/scala/com/nvidia/sparkrapids/envdetector/benchmark/BenchmarkConfig.scala, env-detector/src/main/scala/com/nvidia/sparkrapids/envdetector/benchmark/BenchmarkModels.scala, env-detector/src/main/scala/com/nvidia/sparkrapids/envdetector/benchmark/BenchmarkRunner.scala, env-detector/src/main/scala/com/nvidia/sparkrapids/envdetector/benchmark/CpuBenchmark.scala
- Git tree state: captured
- Evidence fingerprint: 6f2f5cbfb30429934d36faa665ccd0fd385cff46eef36664b99fe649d7284941

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
