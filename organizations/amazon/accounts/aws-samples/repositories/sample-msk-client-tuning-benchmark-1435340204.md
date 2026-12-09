# aws-samples/sample-msk-client-tuning-benchmark

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-msk-client-tuning-benchmark](https://github.com/aws-samples/sample-msk-client-tuning-benchmark)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-msk-client-tuning-benchmark/blob/main/README.md)
- README blob SHA: c4679193609e6e83a35b9ff9f808d010a9c3aaf4
- README bytes captured: 29201
- README truncated at capture limit: False
- Repository ID: 1435340204
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:48:27+00:00

### Short excerpt (up to 300 words)

> Architecture: Amazon EC2 harness. The repository contains two An AWS account dedicated See SECURITY.md for the

### README headings

- Amazon MSK client-tuning benchmark
- Start here: pick the question you have
- Contents
- What drives broker saturation
- Architecture
- Amazon EC2 harness
- Amazon EKS harness
- Prerequisites
- Quick start: Amazon EC2 harness
- 1. Deploy the VPC, producer host and consumer hosts (AWS CDK). Bootstrap once per account and Region.
- 2. Create the Amazon MSK Standard test cluster and its topics (20-30 minutes).
- 3. Publish the Amazon CloudWatch dashboard.
- 4. Choose the client profile for this run (see "Bring your own client config"). This overwrites the tracked
- active file, so `git status` shows it as modified; that's expected.
- 5. Start producers on the producer host and a consumer group on each consumer host.
- 6. Let the load reach steady state, record the window, then stop load.
- 7. Repeat steps 4-6 with scripts/profiles/aws-tuned.properties and compare.
- Quick start: Amazon EKS harness
- 0. Run steps 1 and 2 of the EC2 quick start first. Step 1 creates the VPC (LoadBenchmarkNetworkStack); step 2
- creates the MSK cluster and its topics (the topics are created from the producer host). The pods don't
- create topics.
- 1. Fill in eks/cluster.yaml. Replace every REPLACE_ME value with the LoadBenchmarkNetworkStack outputs
- (VpcId, PrivateSubnetIds, ClientSecurityGroupId), and replace the account ID 111122223333 and the Region
- us-east-1 (region, availability zones, and the pod policy ARNs) with yours. Lower desiredCapacity if you
- only run small workloads. Then create the cluster.
- 2. Build the client image for the node architecture (c5n is x86_64) and push it to Amazon ECR
- (create the repository first; see eks/ecr.md).
- 3. Put the IAM bootstrap string of the MSK cluster into k8s/base/20-configmap-msk-bootstrap.yaml.
- 4. Apply the namespace, ServiceAccount and ConfigMaps.
- 5. Generate and apply a workload with the baseline profile, then with aws-tuned. Always pass your image.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start: Amazon EC2 harness

> Architecture: Amazon EC2 harness.

### Architecture and design: Architecture

> The repository contains two

### Technology and requirements: Prerequisites

> An AWS account dedicated

### Limitations and security: Security

> See SECURITY.md for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 141,311 |
| Shell | 101,091 |
| Java | 89,724 |
| TypeScript | 20,978 |
| Dockerfile | 8,524 |
| JavaScript | 265 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- analysis/requirements.txt (capture: captured) — dependency clues: boto3
- infra/package.json (capture: captured) — dependency clues: @swc/core, @swc/jest, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, tsx, typescript
- kstreams-emulator/Dockerfile (capture: captured)
- kstreams-emulator/pom.xml (capture: captured) — dependency clues: aws-msk-iam-auth, junit-jupiter, kafka-streams, kafka-streams-test-utils, kstreams-emulator, maven-compiler-plugin, maven-shade-plugin, maven-surefire-plugin, slf4j-api, slf4j-simple
- k8s/image/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-30T02:29:28Z
- Last pushed: 2026-10-28T16:05:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-msk-client-tuning-benchmark)
- [README](https://github.com/aws-samples/sample-msk-client-tuning-benchmark/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-msk-client-tuning-benchmark/issues)
- [Releases](https://github.com/aws-samples/sample-msk-client-tuning-benchmark/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
