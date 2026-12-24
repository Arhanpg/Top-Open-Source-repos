# NVIDIA/cudf-spark-examples

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cudf-spark-examples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:20:55+00:00

## Project purpose

This is the NVIDIA cuDF plugin for Apache Spark examples repo. The cuDF plugin accelerates Spark applications with no code changes. You can download the latest version of the cuDF plugin here. This repo contains examples and applications that showcases the performance and benefits of using the cuDF plugin in data processing and machine learning pipelines. There are broadly five categories of examples in this repo: 1. SQL/Dataframe 2. Spark XGBoost 3. Machine Learning/Deep Learning 4. cuDF plugin UDF 5. Databricks Tools demo notebooks

## Why this project is used

A repo for all spark examples using Rapids Accelerator including ETL, ML/DL, etc.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: apache-rat-plugin, exec-maven-plugin, jupyterlab, matplotlib, maven-antrun-plugin, maven-assembly-plugin, maven-dependency-plugin, maven-jar-plugin, maven-resources-plugin, maven-scala-plugin, pyspark-client, rapids-4-spark-udf-examples_2.12, rapids-4-spark_${scala.binary.version}, sample_xgboost_examples, scala-library, scala-maven-plugin, scalatest-maven-plugin, scalatest_${scala.binary.version}, spark-hive_${scala.binary.version}, spark-mllib_${scala.binary.version}, spark-sql_${scala.binary.version}, xgboost4j-spark-gpu_${scala.binary.version}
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
- README SHA: 1b1dc3cac3d347ac72c346df67b635cf5fba3726
- Manifests: dockerfile/Dockerfile, examples/XGBoost-Examples/pom.xml, examples/spark-connect-gpu/client/Dockerfile, examples/spark-connect-gpu/client/requirements.txt, examples/UDF-Examples/RAPIDS-accelerated-UDFs/Dockerfile, examples/UDF-Examples/RAPIDS-accelerated-UDFs/pom.xml
- Sampled source files: scripts/encoding/python/com/nvidia/spark/encoding/main.py, scripts/encoding/python/main.py, scripts/building/python_build.sh, scripts/csp-startup-scripts/emr/cgroup-bootstrap-action-emr6.sh
- Git tree state: captured
- Evidence fingerprint: 8b7615547c4b4d907b28c6f679f1f7114134dfb2719b1d1d54e5e11240974841

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
