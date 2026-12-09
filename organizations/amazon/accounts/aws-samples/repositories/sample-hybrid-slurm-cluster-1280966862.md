# aws-samples/sample-hybrid-slurm-cluster

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-hybrid-slurm-cluster](https://github.com/aws-samples/sample-hybrid-slurm-cluster)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-hybrid-slurm-cluster/blob/main/README.md)
- README blob SHA: a973f6107598487059e17be24bf9ceac57ad7add
- README bytes captured: 16240
- README truncated at capture limit: False
- Repository ID: 1280966862
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:35:14+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for security

### README headings

- Slurm Federation on AWS ParallelCluster
- 하이브리드 HPC 클러스터 아키텍처 가이드
- 목차
- 1. 왜 이 아키텍처인가
- 해결하는 문제
- 이 구성이 선택하지 않은 것
- 2. 핵심 개념: Slurm Federation이란
- 한 줄 정의
- Sibling Job 메커니즘
- 중요한 제약
- 공유 slurmdbd의 역할
- 3. 전체 아키텍처
- 논리 구성도
- 네트워크 구성
- 보안 그룹 트래픽 흐름
- 4. 구성 요소 설명
- slurmdbd (공유 어카운팅 서버)
- Munge 키 (공유 인증)
- ParallelCluster `ExternalSlurmdbd`
- EFS (공유 스토리지)
- 5. Terraform 코드 구조
- 모듈 구성
- 배포 의존성 흐름
- 6. 사전 요구사항 및 배포 순서
- 사전 요구사항
- 배포 순서
- 1. Terraform: 인프라 + slurmdbd (약 5~7분)
- 2. slurmdbd 준비 확인 (6819 포트 리스닝)
- 3. ParallelCluster 수동 배포 (각 15~20분)
- 4. Federation 등록 (헤드노드에서 1회)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 45,167 |
| Shell | 12,919 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-29T05:42:46Z
- Last pushed: 2026-06-29T05:37:33Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-hybrid-slurm-cluster)
- [README](https://github.com/aws-samples/sample-hybrid-slurm-cluster/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-hybrid-slurm-cluster/issues)
- [Releases](https://github.com/aws-samples/sample-hybrid-slurm-cluster/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
