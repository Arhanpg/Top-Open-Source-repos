# NVIDIA/cudf-spark-examples

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cudf-spark-examples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T09:53:16+00:00

## Project purpose

This is the NVIDIA cuDF plugin for Apache Spark examples repo. The cuDF plugin accelerates Spark applications with no code changes. You can download the latest version of the cuDF plugin here. This repo contains examples and applications that showcases the performance and benefits of using the cuDF plugin in data processing and machine learning pipelines. There are broadly five categories of examples in this repo: 1. SQL/Dataframe 2. Spark XGBoost 3. Machine Learning/Deep Learning 4. cuDF plugin UDF 5. Databricks Tools demo notebooks

## Why this project is used

A repo for all spark examples using Rapids Accelerator including ETL, ML/DL, etc.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: columnar-datasource-v2-example, junit, jupyterlab, matplotlib, maven-assembly-plugin, maven-compiler-plugin, maven-scala-plugin, maven-surefire-plugin, pyspark-client, sample_xgboost_examples, scala-library, scalatest-maven-plugin, scalatest_${scala.binary.version}, spark-mllib_${scala.binary.version}, spark-sql_${scala.binary.version}, xgboost4j-spark-gpu_${scala.binary.version}
- Build/package tools: Docker build configuration, Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/encoding/python/com/nvidia/spark/encoding/main.py, scripts/encoding/python/main.py, scripts/building/python_build.sh, scripts/csp-startup-scripts/emr/cgroup-bootstrap-action-emr6.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cudf-spark-examples/blob/main/README.md
- README SHA: 789c5d9f23c9d208af7d43e02b34ff208de7a02d
- Manifests: dockerfile/Dockerfile, examples/XGBoost-Examples/pom.xml, examples/spark-connect-gpu/client/Dockerfile, examples/spark-connect-gpu/client/requirements.txt, examples/SQL+DF-Examples/columnar-datasource-v2/pom.xml, examples/UDF-Examples/RAPIDS-accelerated-UDFs/Dockerfile
- Sampled source files: scripts/encoding/python/com/nvidia/spark/encoding/main.py, scripts/encoding/python/main.py, scripts/building/python_build.sh, scripts/csp-startup-scripts/emr/cgroup-bootstrap-action-emr6.sh
- Git tree state: captured
- Evidence fingerprint: 07c43f150ba06bffb1e8859a7fd7f3d1c5fa6d2f068e546189bcd91a6cd3b81a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
