# aws-samples/sample-rapidly-scale-read-replicas-with-ebs-multi-attach

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rapidly-scale-read-replicas-with-ebs-multi-attach](https://github.com/aws-samples/sample-rapidly-scale-read-replicas-with-ebs-multi-attach)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rapidly-scale-read-replicas-with-ebs-multi-attach/blob/main/README.md)
- README blob SHA: 60edf715feabd12bb9a720798e7eebabc1c2fedc
- README bytes captured: 12437
- README truncated at capture limit: False
- Repository ID: 1280868913
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Scale read replicas without copying data — one EBS Multi-Attach volume + GFS2, read by up to 16 EC2 instances. RocksDB worked example.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:53:59+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- Rapidly Scale Read Replicas with EBS Multi-Attach
- Watch the walkthrough
- What this is, in 30 seconds
- The problem it solves
- The value
- Why one volume, many instances — the key strength
- Generalizing beyond RocksDB
- Read the docs in order
- Quick start
- 1. Build the machine image (one-time, ~16 min)
- 2. Deploy the stack (~3 min) — creates VPC, ASG (1 node), ALB, the shared EBS volume
- 3. Wait ~2 min for the first node to set itself up as the writer, then open the dashboard
- Key numbers
- Project layout
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 144,426 |
| Python | 115,276 |
| HTML | 54,765 |
| C++ | 40,911 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs, httpx, textual

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-02T14:24:58Z
- Last pushed: 2026-10-26T03:48:03Z
- Topics: aws, aws-cdk, cluster-filesystem, ebs, ebs-multi-attach, ec2, gfs2, pacemaker, read-replicas, rocksdb, scalability, shared-storage

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rapidly-scale-read-replicas-with-ebs-multi-attach)
- [README](https://github.com/aws-samples/sample-rapidly-scale-read-replicas-with-ebs-multi-attach/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rapidly-scale-read-replicas-with-ebs-multi-attach/issues)
- [Releases](https://github.com/aws-samples/sample-rapidly-scale-read-replicas-with-ebs-multi-attach/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
