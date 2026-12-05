# aws-samples/ha-nodeport-floatingip-solution-eks-localzone-outpost

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/ha-nodeport-floatingip-solution-eks-localzone-outpost](https://github.com/aws-samples/ha-nodeport-floatingip-solution-eks-localzone-outpost)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/ha-nodeport-floatingip-solution-eks-localzone-outpost/blob/main/README.md)
- README blob SHA: 1c2138047eadd56637df65d0c8a43aac017d40a0
- README bytes captured: 7268
- README truncated at capture limit: False
- Repository ID: 487971532
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository contains code for adding floating ip to active worker nodes for high availability.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:14:01+00:00

### Short excerpt (up to 300 words)

> In Local Zones, Outposts

### README headings

- Floating Ip - High Available NodePort IP Solution in LocalZones/Outpost
- Architecure
- Introduction
- Solution
- overview
- Step 1:  Create the EKS cluster
- Step 2: Allocate or Reserve Highly Available Floating IP
- For IPV4 use:
- For IPV6 use:
- For Elastic IPs use:
- Step 3:  Build Floating Ip image and push image to ECR Repo
- Step 4:  Create floatingip deployments & config maps
- Step 7: Verify access is working with this HA Nodeport IP
- Failure Scenarios
- 1) Deleting the pod - No impact
- 2: Cordon node & delete the pod - No Impact
- 3) Worst case Failure(Node is replaces):  ~64 secs
- Heath check logs
- Service reachability logs
- Cleanup
- Conclusion
- License
- Contributors

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> In Local Zones, Outposts

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 13,827 |
| Shell | 666 |
| Dockerfile | 489 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- Pipfile (capture: captured) — dependency clues: boto3, name, python_version, url, verify_ssl

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-01-22T00:27:26Z
- Last pushed: 2022-06-07T13:31:52Z
- Topics: eks, nodeport

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/ha-nodeport-floatingip-solution-eks-localzone-outpost)
- [README](https://github.com/aws-samples/ha-nodeport-floatingip-solution-eks-localzone-outpost/blob/main/README.md)
- [Issues](https://github.com/aws-samples/ha-nodeport-floatingip-solution-eks-localzone-outpost/issues)
- [Releases](https://github.com/aws-samples/ha-nodeport-floatingip-solution-eks-localzone-outpost/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
