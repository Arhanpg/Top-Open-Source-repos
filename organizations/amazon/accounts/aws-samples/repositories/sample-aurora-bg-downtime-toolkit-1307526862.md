# aws-samples/sample-aurora-bg-downtime-toolkit

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aurora-bg-downtime-toolkit](https://github.com/aws-samples/sample-aurora-bg-downtime-toolkit)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aurora-bg-downtime-toolkit/blob/main/README.md)
- README blob SHA: 6afa4ca68bb56062e4ff2b9148d847ed0972d3d6
- README bytes captured: 25273
- README truncated at capture limit: False
- Repository ID: 1307526862
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Reproducible test harness to measure and minimize Aurora MySQL Blue/Green switchover, failover, and reboot downtime with the AWS Advanced JDBC Wrapper.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:52:47+00:00

### Short excerpt (up to 300 words)

> If you discover a

### README headings

- Aurora BG Toolkit
- ⚡ TL;DR
- 🎯 What / Why / How
- 📊 Results at a Glance
- 📑 Final Report (single source of truth)
- 🏆 Optimal Config (v11)
- configs/v11-final.yaml — production reference
- MANDATORY JVM flags (v9 H1 — DNS TTL is the killer feature):
- -Dnetworkaddress.cache.ttl=5
- -Dnetworkaddress.cache.negative.ttl=2
- Without these, reboot is ~50× slower (DNS stays pinned to the old IP).
- 🚀 Quick Start
- One-command end-to-end
- One-time CDK setup (per AWS account/region)
- End-to-end run (~2h wall, ~$5 AWS)
- Watch live progress (optional, recommended)
- Toggle v10 / v11 / v12 views via URL hash (#v11 default)
- ⏱ Test Lifecycle — Single Run ~2h
- 📚 Optimization Journey (v9 → v17)
- 🔬 Why These Parameters?
- 📂 Reports & Data
- 📁 Project Layout
- 🤝 Hitting Long BG Downtime? Start Here
- ⚠️ Disclaimer
- 🔐 Security
- 📜 License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: 🔐 Security

> If you discover a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 239,175 |
| Shell | 171,152 |
| Java | 104,238 |
| JavaScript | 87,000 |
| HTML | 16,293 |
| Dockerfile | 1,577 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pom.xml (capture: captured) — dependency clues: HikariCP, assertj-core, aurora-bg-toolkit, aws-advanced-jdbc-wrapper, docker-java-api, docker-java-transport-zerodep, junit-jupiter, maven-compiler-plugin, maven-failsafe-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, mysql, mysql-connector-j, slf4j-api, slf4j-simple, snakeyaml, testcontainers
- infra/cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-11-25T04:43:54Z
- Last pushed: 2026-09-01T00:47:49Z
- Topics: aurora, aws, benchmark, blue-green-deployment, failover, jdbc, mysql, sample-code

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aurora-bg-downtime-toolkit)
- [README](https://github.com/aws-samples/sample-aurora-bg-downtime-toolkit/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aurora-bg-downtime-toolkit/issues)
- [Releases](https://github.com/aws-samples/sample-aurora-bg-downtime-toolkit/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
