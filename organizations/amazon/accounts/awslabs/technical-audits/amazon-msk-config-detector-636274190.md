# awslabs/amazon-msk-config-detector

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-msk-config-detector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:05:21+00:00

## Project purpose

MSKConfigDetector is a tool that analyzes your Kafka cluster configuration and makes recommendations based on the instance type, storage configuration and topic configuration. Using Amazon MSK best practices guideline, the tool clearly indicates which configuration changes are necessary, taking into account factors such as instance type, local storage, tiered storage, segment size and retention period of your Kafka cluster running with Amazon Managed Streaming for Apache Kafka (MSK). Additionally, the tool can detect storage and partition imbalances on your cluster, and provide specific recommendations for correcting these imbalances.

## Why this project is used

MSKConfigDetector is a tool that analyzes your Kafka cluster configuration and makes recommendations based on the instance type, storage configuration and topic configuration. Using Amazon MSK best practices guideline, the tool clearly indicates which configuration changes are necessary, taking into account factors such as instance type, local storage, tiered storage, segment size and retention period of your Kafka cluster running with Amazon Managed Streaming for Apache Kafka (MSK). Additionally, the tool can detect storage and partition imbalances on your cluster, and provide specific recommendations for correcting these imbalances.

## Core features

- The tool detects the broker type (m5.xlarge..), number of brokers, storage mode (local, provisioned, tiered), and the number of availability zones (AZs).: The tool detects the broker type (m5.xlarge..), number of brokers, storage mode (local, provisioned, tiered), and the number of availability zones (AZs).
  - Evidence: README.md#Current features
- Based on the instance type, the tool recommends an appropriate provisioned throughput configuration.: Based on the instance type, the tool recommends an appropriate provisioned throughput configuration.
  - Evidence: README.md#Current features
- Provides the current configuration of the cluster and provides recommendations for the following configurations based on the instance type and storage mode:: Provides the current configuration of the cluster and provides recommendations for the following configurations based on the instance type and storage mode:
  - Evidence: README.md#Current features
- num.io.threads: num.io.threads
  - Evidence: README.md#Current features
- num.network.threads: num.network.threads
  - Evidence: README.md#Current features
- remote.log.reader.threads: remote.log.reader.threads
  - Evidence: README.md#Current features
- log.segment.bytes: log.segment.bytes
  - Evidence: README.md#Current features
- num.replica.fetchers: num.replica.fetchers
  - Evidence: README.md#Current features
- Provides the current topic configuration for each topic and provides recommendations for the following configurations :: Provides the current topic configuration for each topic and provides recommendations for the following configurations :
  - Evidence: README.md#Current features
- replication factor: replication factor
  - Evidence: README.md#Current features
- min.insync.replicas: min.insync.replicas
  - Evidence: README.md#Current features
- segment.bytes: segment.bytes
  - Evidence: README.md#Current features
- Provides recommended per broker partition count and current partition count per broker to identify any partition imbalance.: Provides recommended per broker partition count and current partition count per broker to identify any partition imbalance.
  - Evidence: README.md#Current features
- Provides information about the disk usage per broker to identify any disk usage imbalance.: Provides information about the disk usage per broker to identify any disk usage imbalance.
  - Evidence: README.md#Current features
- This tool is designed to work with Amazon MSK **provisioned** clusters and supports **PlainText** and **SASL/SCRAM** authentication.: This tool is designed to work with Amazon MSK **provisioned** clusters and supports **PlainText** and **SASL/SCRAM** authentication.
  - Evidence: README.md#Current features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: mskConfigDetector.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-msk-config-detector/blob/main/README.md
- README SHA: 7b7c7afdfba1207e26349ed0060143fd6db1fb26
- Manifests: none
- Sampled source files: mskConfigDetector.py
- Git tree state: captured
- Evidence fingerprint: 421356c9c4c98f52ff9c7a2261b8a22b8977b76e7cfa80b927215c0f5dac0366

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
