# GoogleCloudPlatform/dataflow-solution-guides

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dataflow-solution-guides
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:03:33+00:00

## Project purpose

The Dataflow Solution Guides provide production-grade **Cloud + Code reference architectures** and full end-to-end deployments for the most common real-time streaming and batch AI workloads on Google Cloud Dataflow.

## Why this project is used

The Dataflow Solution Guides offer full end-to-end deployment for the most common streaming solutions to run on Dataflow.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Java, HCL, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: apache-beam, fsspec, gcsfs, google-cloud-aiplatform, pandas
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: pipelines/synthetic-llm-dataflow-bigquery/packages/sdfb-beam/src/sdfb_beam/ddl/cli.py, pipelines/synthetic-llm-dataflow-bigquery/packages/sdfb-evaluation/src/sdfb_evaluation/cli/main.py, pipelines/anomaly_detection/main.py, pipelines/cdp/main.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dataflow-solution-guides/blob/main/README.md
- README SHA: a072b2705cabc6613c637ec4113b4e0aca115fb8
- Manifests: pipelines/anomaly_detection/Dockerfile, pipelines/anomaly_detection/requirements.txt, pipelines/anomaly_detection/setup.py, pipelines/cdp/Dockerfile, pipelines/cdp/requirements.txt, pipelines/cdp/setup.py
- Sampled source files: pipelines/synthetic-llm-dataflow-bigquery/packages/sdfb-beam/src/sdfb_beam/ddl/cli.py, pipelines/synthetic-llm-dataflow-bigquery/packages/sdfb-evaluation/src/sdfb_evaluation/cli/main.py, pipelines/anomaly_detection/main.py, pipelines/cdp/main.py
- Git tree state: captured
- Evidence fingerprint: 19ab26871c507f239fcdd526c501be33dc8fa6392d4e05970cbfd779004d72d3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
