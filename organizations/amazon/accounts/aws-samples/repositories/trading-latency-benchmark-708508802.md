# aws-samples/trading-latency-benchmark

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/trading-latency-benchmark](https://github.com/aws-samples/trading-latency-benchmark)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/trading-latency-benchmark/blob/main/README.md)
- README blob SHA: faf6f59998b08f5e8bdb7b3b979ca30688649f65
- README bytes captured: 13303
- README truncated at capture limit: False
- Repository ID: 708508802
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-12T01:46:09+00:00

### Short excerpt (up to 300 words)

> The primary goal of For fastest deployment and The benchmark suite consists Before using this benchmark

### README headings

- AWS EC2 Network Latency Benchmark for Trading Applications
- Project Overview
- Purpose
- Why This Matters
- Components
- Sequence Diagram
- Prerequisites
- Getting Started
- Option A: Quick Start with Pre-Built OS-Tuned AMI (Recommended)
- Option B: Standard Deployment with Manual OS Tuning
- 1. Deploy Infrastructure with CDK
- Default Single Instance Deployment
- Client-Server Architecture with Cluster Placement Group
- Multi-AZ Deployment
- AMI Builder Deployment
- 2. Run the Benchmark Tests
- Provision EC2 base (system deps, mock trading server)
- Provision HFT client (default: Java)
- Or provision the Rust client instead:
- ansible-playbook provision_rust_client.yaml --key-file $SSH_KEY_FILE -i ./inventory/inventory.aws_ec2.yml
- Or provision the C++ client instead:
- ansible-playbook provision_cpp_client.yaml --key-file $SSH_KEY_FILE -i ./inventory/inventory.aws_ec2.yml
- Apply OS-level performance tuning
- Start the mock trading server
- Start the latency test (default: Java client)
- Or start with Rust client:
- ansible-playbook start_latency_test.yaml --key-file $SSH_KEY_FILE -i ./inventory/inventory.aws_ec2.yml -e client_type=rust
- Or start with C++ client:
- ansible-playbook start_latency_test.yaml --key-file $SSH_KEY_FILE -i ./inventory/inventory.aws_ec2.yml -e client_type=cpp
- Let the test run for desired duration, then stop it

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Purpose

> The primary goal of

### Getting started and usage: Option A: Quick Start with Pre-Built OS-Tuned AMI (Recommended)

> For fastest deployment and

### Architecture and design: Components

> The benchmark suite consists

### Technology and requirements: Prerequisites

> Before using this benchmark

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C | 616,498 |
| C++ | 479,865 |
| Python | 451,416 |
| Go | 434,893 |
| JavaScript | 279,080 |
| Shell | 270,207 |
| TypeScript | 149,841 |
| Java | 121,555 |
| Rust | 82,777 |
| Svelte | 28,064 |
| HTML | 23,524 |
| Makefile | 17,635 |
| CSS | 8,787 |
| CMake | 3,542 |
| Dockerfile | 3,114 |
| Meson | 540 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- mock-trading-server/Cargo.toml (capture: captured) — dependency clues: actix, actix-web, actix-web-actors, config, env_logger, log, rand, rustls, rustls-pemfile, serde, serde_json, uuid
- deployment/cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- hft_client/cpp-client/CMakeLists.txt (capture: captured)
- hft_client/java_client/pom.xml (capture: captured) — dependency clues: ExchangeFlow, HdrHistogram, affinity, disruptor, fastjson, jackson-databind, jmh-core, jmh-generator-annprocess, jna, jna-platform, log4j-core, maven-compiler-plugin, maven-jar-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, netty-all, netty-tcnative-boringssl-static, netty-transport-native-epoll, netty-transport-native-io_uring
- hft_client/rust_client/Cargo.toml (capture: captured) — dependency clues: env_logger, futures-util, hdrhistogram, log, native-tls, proptest, serde, serde_json, thiserror, tokio, tokio-native-tls, tokio-tungstenite, uuid
- networking_benchmarks/af_xdp/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 106
- Forks at capture: 28
- Last updated: 2026-11-30T00:25:47Z
- Last pushed: 2026-11-04T15:33:20Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/trading-latency-benchmark)
- [README](https://github.com/aws-samples/trading-latency-benchmark/blob/main/README.md)
- [Issues](https://github.com/aws-samples/trading-latency-benchmark/issues)
- [Releases](https://github.com/aws-samples/trading-latency-benchmark/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
