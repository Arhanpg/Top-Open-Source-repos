# aws-samples/sample-in-region-genai-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-in-region-genai-gateway](https://github.com/aws-samples/sample-in-region-genai-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-in-region-genai-gateway/blob/main/README.md)
- README blob SHA: f288e4b5117fe07a4adb74556b16deace184feaf
- README bytes captured: 61193
- README truncated at capture limit: False
- Repository ID: 1261026962
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample CDK solution: in-region GenAI gateway (Smart Router + Higress on EKS, scale-to-zero vLLM, in-region Amazon Bedrock fallback)

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:48:51+00:00

### Short excerpt (up to 300 words)

> 연구원 PC(내부망)에서 Direct Connect AWS CLI configured (ap-northeast-2

### README headings

- In-Region GenAI Gateway
- TL;DR
- [1] 인프라 — 전체 스택 배포 (~60-90분, EKS Auto Mode + 17 스택, 테스트 클라이언트 포함)
- [2] 후처리 — NLB DNS 조회 → SmartRouter 재배선 → Higress 구성 적용
- [3] 체험 — VPC 안 테스트 클라이언트(EC2 + Claude Code)에 SSM 접속 (Name 태그로 조회)
- [4] 테스트 — cold 면 Bedrock(Seoul); `genai-gw-warmup coding` 후 같은 명령이 vLLM(Qwen3.5)로
- [5] 정리 — 데모 종료 시 전체 삭제
- 왜 이 repo가 필요한가
- Architecture
- 라우팅 흐름 (2단계)
- Deployment
- Prerequisites
- 1. HuggingFace 토큰 발급 + Secrets Manager 등록 (필수)
- 2. Gated 모델 라이선스 승인 (선택 — `longcontext`·`math`를 쓸 때만)
- Deploy (2-command)
- [1] 인프라 — 전체 스택 배포 (~60-90분, EKS Auto Mode + 17 스택, 테스트 클라이언트 포함)
- [2] 후처리 — NLB DNS 조회 → SmartRouter 재배선 → Higress 구성 적용
- 체험 + 정리 (3~5)
- [3] SSM 접속 — Name 태그(genai-gw-test-client)로 조회. (CloudFormation output 으로도 가능:
- aws cloudformation describe-stacks --stack-name GenAiGwTestClientStack --query ...InstanceId)
- [4] cold 면 Bedrock(Seoul). genai-gw-warmup coding 후엔 같은 명령이 vLLM(Qwen3.5)로
- [5] 데모 종료 — 전체 스택 삭제
- 단계별 배포 (권장)
- Phase 0: 네트워크 + EKS + Karpenter
- Phase 1-6: 모델별 vLLM (선택적)
- gated 모델(GenAiGwVllm-Longcontext, GenAiGwVllm-Math)은 HF 승인 후에만 추가
- (연구원 피드백 후 나머지 추가)
- Phase 7-10: 인증서 + Higress + SmartRouter + Warmup + Reservation + Admin + DNS
- (GenAiGwHigressStack의 Helm release·NLB는 GenAiGwEksStack에 렌더되므로 GenAiGwEksStack도 함께 재배포)
- 후처리: NLB DNS 조회 → SmartRouter 재배선 → Higress 구성 적용

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> 연구원 PC(내부망)에서 Direct Connect

### Technology and requirements: Prerequisites

> AWS CLI configured (ap-northeast-2

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 187,735 |
| Shell | 106,585 |
| Python | 79,540 |
| HTML | 5,535 |
| Dockerfile | 443 |
| JavaScript | 224 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/lambda-layer-kubectl-v32, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- admin-console/Dockerfile (capture: captured)
- admin-console/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, httpx, jinja2, python-multipart, uvicorn
- smart-router/Dockerfile (capture: captured)
- smart-router/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, httpx, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-04T01:01:16Z
- Last pushed: 2026-11-04T01:02:25Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-in-region-genai-gateway)
- [README](https://github.com/aws-samples/sample-in-region-genai-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-in-region-genai-gateway/issues)
- [Releases](https://github.com/aws-samples/sample-in-region-genai-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
