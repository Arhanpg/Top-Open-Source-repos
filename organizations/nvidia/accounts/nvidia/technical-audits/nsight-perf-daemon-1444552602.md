# NVIDIA/nsight-perf-daemon

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nsight-perf-daemon
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:20:09+00:00

## Project purpose

The NVIDIA Nsight Perf daemon hosts the out-of-process service used by NvTrace clients and tools to collect performance data.

## Why this project is used

The NVIDIA Nsight Perf SDK for AI Daemon binaries, configuration, installation assets, and documentation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/install_nvidia_nsight_perf.sh

## Setup and usage

- Linux installation: For a multi-user systemd deployment, follow the
- Linux installation: Linux installation guide and use the
- Linux installation: installation script. Run the script
- Linux installation: from this repository root with the path to the separately supplied daemon binary.

## Limitations and caveats

- MetricConfig compatibility: NVIDIA Nsight Perf reads NV::MetricConfig version 7 and rejects other versions. Nsight Systems version-5 files must be converted. The PerfWorks MetricConfigurations v1.0.0 authoring format is a different format and is not accepted as MetricConfig.
- MetricConfig compatibility: Each selected metric set must identify its hardware through architecture. A chips field alone is not consumed by the shared reader.
- MetricConfig compatibility: A document can be supplied by absolute file path or inline content, but not both. Relative file paths resolve against the service working directory. Prefix a colocated file with {ServiceBinaryDirectory} and place that token in a single-quoted YAML scalar.
- MetricConfig compatibility: For multiple GPU families:
- MetricConfig compatibility: file: /etc/nvidia-nsight-perf/metric_configs/gb20x.yaml
- MetricConfig compatibility: setSpecifier: Default
- MetricConfig compatibility: file: /etc/nvidia-nsight-perf/metric_configs/gb10x.yaml
- MetricConfig compatibility: file: /etc/nvidia-nsight-perf/metric_configs/generic.yaml

## Evidence and provenance

- README: https://github.com/NVIDIA/nsight-perf-daemon/blob/main/README.md
- README SHA: b5b0aa302c761ecb088235607ac863c121a788da
- Manifests: none
- Sampled source files: scripts/install_nvidia_nsight_perf.sh
- Git tree state: captured
- Evidence fingerprint: a5a9d208ad04d1f6197ceafe52b28ecec46f233dac48676188a7bc3c6976fa37

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
