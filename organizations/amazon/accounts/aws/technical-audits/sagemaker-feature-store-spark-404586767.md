# aws/sagemaker-feature-store-spark

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/sagemaker-feature-store-spark
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:39:44+00:00

## Project purpose

SageMaker FeatureStore Spark is an open source Spark library for Amazon SageMaker FeatureStore.

## Why this project is used

SageMaker Feature Store Spark Connector

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Scala, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: setuptools
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: pyspark-sdk/src/__init__.py, pyspark-sdk/src/feature_store_pyspark/__init__.py, pyspark-sdk/src/feature_store_pyspark/FeatureStoreManager.py, pyspark-sdk/src/feature_store_pyspark/wrapper.py

## Setup and usage

- Getting Started: FeatureStoreManager is the interface for all Spark library operations, such as data ingestion and loading feature definitions.

## Limitations and caveats

- Python / PySpark Compatibility Matrix: | Python \ PySpark | 3.1 | 3.2 | 3.3 | 3.4 | 3.5 |
- Python / PySpark Compatibility Matrix: |---|---|---|---|---|---|
- Python / PySpark Compatibility Matrix: | 3.8 | ✅ | ✅ | ✅ | ✅ | ✅ |
- Python / PySpark Compatibility Matrix: | 3.9 | ✅ | ✅ | ✅ | ✅ | ✅ |
- Python / PySpark Compatibility Matrix: | 3.10 | ❌ | ✅ | ✅ | ✅ | ✅ |
- Python / PySpark Compatibility Matrix: | 3.11 | ❌ | ❌ | ❌ | ✅ | ✅ |
- Python / PySpark Compatibility Matrix: | 3.12 | ❌ | ❌ | ❌ | ✅ | ✅ |

## Evidence and provenance

- README: https://github.com/aws/sagemaker-feature-store-spark/blob/main/README.md
- README SHA: 14f5cd8f3b456e19a21d906a3b40cb62b346584e
- Manifests: pyspark-sdk/pyproject.toml, pyspark-sdk/setup.py
- Sampled source files: pyspark-sdk/src/feature_store_pyspark/__init__.py, pyspark-sdk/src/feature_store_pyspark/FeatureStoreManager.py, pyspark-sdk/src/feature_store_pyspark/wrapper.py
- Git tree state: captured
- Evidence fingerprint: 5427bb59e749d878d60aa951077e1378f889b33cecf2c31412ea5789a43baca6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
