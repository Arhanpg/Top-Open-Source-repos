# rapidsai/spark-examples

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/spark-examples
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:15:55+00:00

## Project purpose

This repo provides docs and example applications that demonstrate the RAPIDS.ai GPU-accelerated XGBoost-Spark project.

## Why this project is used

[ARCHIVED] Moved to github.com/NVIDIA/spark-xgboost-examples

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cudf, maven-assembly-plugin, maven-scala-plugin, sample_xgboost_apps, scala-library, scalatest-maven-plugin, scalatest_${scala.binary.version}, spark-mllib_${scala.binary.version}, spark-sql_${scala.binary.version}, xgboost4j-spark_2.x, xgboost4j_2.x
- Build/package tools: Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: getting-started-guides/csp/gcp/spark-gpu/internal/install-gpu-driver-debian.sh, getting-started-guides/csp/gcp/spark-gpu/internal/install-gpu-driver-ubuntu.sh, getting-started-guides/csp/gcp/spark-gpu/rapids.sh

## Setup and usage

- Getting Started Guides: Try one of the Getting Started guides below. Please note that they target the Mortgage dataset as written, but with a few changes to EXAMPLE_CLASS, trainDataPath, and evalDataPath, they can be easily adapted to the Taxi or Agaricus datasets.
- Getting Started Guides: You can get a small size datasets for each example in the datasets folder. These datasets are only provided for convenience. In order to test for performance, please prepare a larger dataset by following Preparing Datasets. We also provide a larger dataset: Morgage Dataset (1 GB uncompressed), which is used in the guides below.
- Getting Started Guides: - Building applications
- Getting Started Guides: - Getting started on on-prem clusters
- Getting Started Guides: - Standalone cluster for Scala
- Getting Started Guides: - Standalone cluster for Python
- Getting Started Guides: - Getting started on cloud service providers
- Getting Started Guides: - Google Cloud Platform

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/spark-examples/blob/master/README.md
- README SHA: a1fabedfdda85d511d13f13928c2c910c787c231
- Manifests: Dockerfile, examples/apps/scala/pom.xml
- Sampled source files: getting-started-guides/csp/gcp/spark-gpu/internal/install-gpu-driver-debian.sh, getting-started-guides/csp/gcp/spark-gpu/internal/install-gpu-driver-ubuntu.sh, getting-started-guides/csp/gcp/spark-gpu/rapids.sh
- Git tree state: captured
- Evidence fingerprint: 14254ae57df1cfb069fb7e796f81a3be57b609105d4fcbea0b92f1cf4becff21

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
