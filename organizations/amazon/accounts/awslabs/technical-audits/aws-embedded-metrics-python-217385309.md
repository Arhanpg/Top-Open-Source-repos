# awslabs/aws-embedded-metrics-python

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-embedded-metrics-python
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:02:58+00:00

## Project purpose

Generate CloudWatch Metrics embedded within structured log events. The embedded metrics will be extracted so you can visualize and alarm on them for real-time incident detection. This allows you to monitor aggregated values while preserving the detailed event context that generated them.

## Why this project is used

Amazon CloudWatch Embedded Metric Format Client Library

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws_embedded_metrics/__init__.py, aws_embedded_metrics/config/__init__.py, aws_embedded_metrics/config/configuration.py, aws_embedded_metrics/config/environment_configuration_provider.py

## Setup and usage

- Installation: pip3 install aws-embedded-metrics
- Usage: To get a metric logger, you can decorate your function with a metric_scope:
- Usage: from aws_embedded_metrics import metric_scope
- Usage: from aws_embedded_metrics.storage_resolution import StorageResolution
- Usage: def my_handler(metrics):
- Usage: metrics.put_dimensions({"Foo": "Bar"})
- Usage: metrics.put_metric("ProcessingLatency", 100, "Milliseconds", StorageResolution.STANDARD)
- Usage: metrics.put_metric("Memory.HeapUsed", 1600424.0, "Bytes", StorageResolution.HIGH)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-embedded-metrics-python/blob/master/README.md
- README SHA: 408e34ebfa5852195107bb67bb552923a77ab93d
- Manifests: setup.py, examples/ec2/metadata-endpoint/Dockerfile, tests/canary/agent/Dockerfile, tests/integ/agent/Dockerfile
- Sampled source files: aws_embedded_metrics/__init__.py, aws_embedded_metrics/config/__init__.py, aws_embedded_metrics/config/configuration.py, aws_embedded_metrics/config/environment_configuration_provider.py
- Git tree state: captured
- Evidence fingerprint: 22723d3058ea98a38c17f26d65e6844d211be3b5181a4681a5be60a9c9d31ba7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
