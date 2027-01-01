# aws/network-flow-monitor-agent

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/network-flow-monitor-agent
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:24:36+00:00

## Project purpose

This is an on-host agent that passively collects performance statistics related to various communication protocols of interest, beginning with TCP. The statistics can be published in an OpenTelemetry format to an ingestion endpoint.

## Why this project is used

Amazon CloudWatch Network Monitoring - Network Flow Monitor agent repository

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Shell, Python, HTML, Makefile, Go Template, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: anyhow, aws-config, aws-credential-types, aws-sign-v4, aya, aya-ebpf, aya-obj, bitflags, caps, cargo_metadata, chrono, clap, dhat, flate2, futures, getifaddrs, hashbrown, hex, hyper, hyper-util, k8s-openapi, kube, libc, log, lru, netlink-packet-core, netlink-packet-netfilter, netlink-packet-utils, netlink-sys, nfm-common, opentelemetry-proto, procfs, prometheus, prost, rand, regex, reqwest, rustls, serde, serde_json, shadow-rs, signal-hook, snap, structured-logger, sys-info, tempfile, tokio, tokio-stream, tokio-util, tonic, tonic-prost, tower, url, which
- Build/package tools: Cargo manifest, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .ci/load-tests/tcp-tester-bpf/src/main.rs, .ci/load-tests/tcp-tester-common/src/lib.rs, .ci/load-tests/tcp-tester/src/bin/tcp-tester/main.rs, .ci/load-tests/tcp-tester/src/lib.rs

## Setup and usage

- Installation: > available](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-NetworkFlowMonitor-agents.html)
- Installation: > to deploy across a fleet of EC2 instances or EKS clusters and integrate with
- Installation: > Amazon CloudWatch Network Flow Monitor.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/network-flow-monitor-agent/blob/main/README.md
- README SHA: 334e02db28f11a3d22170ea4078443a9bc2faf62
- Manifests: Cargo.toml, nfm-bpf/Cargo.toml, nfm-common/Cargo.toml, nfm-controller/Cargo.toml, charts/amazon-network-flow-monitor-agent/Makefile, packaging/linux/Dockerfile
- Sampled source files: .ci/load-tests/tcp-tester-bpf/src/main.rs, .ci/load-tests/tcp-tester-common/src/lib.rs, .ci/load-tests/tcp-tester/src/bin/tcp-tester/main.rs, .ci/load-tests/tcp-tester/src/lib.rs
- Git tree state: captured
- Evidence fingerprint: 2cf9d37276249804ba7b88477a2db1aa52b4433b01c07fcc387f49965f81eac9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
