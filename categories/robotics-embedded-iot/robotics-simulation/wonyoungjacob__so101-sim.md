---
repository: wonyoungjacob/so101-sim
url: https://github.com/wonyoungjacob/so101-sim
category: robotics-embedded-iot
subcategory: robotics-simulation
source_report: Batch 1 discovery queue
audit_status: preliminary_readme_review
---
# wonyoungjacob/so101-sim

**Repository:** [wonyoungjacob/so101-sim](https://github.com/wonyoungjacob/so101-sim)  
**Category:** robotics-embedded-iot / robotics-simulation  
**Dossier status:** Preliminary README review only.

## What it does
연구실의 **실물 SO-101 셋업(카메라 3대, 콘크리트 블록 2개, 목표 칸 2개)을 MuJoCo로 옮긴 모방학습 환경**이다. IK 전문가 시연 자동 수집 → LeRobot 데이터셋 변환 → 정책 4종(ACT · Diffusion · SmolVLA · π0.5) 학습 → 같은 평가 시드에서 상대 비교까지의 파이프라인을 담았다. | 단계 | 상태 | |---|---| | 실물 셋업 → MJCF 장면 (좌표 · 블록 치수 · 질량 · ChArUco 캘리브레이션 카메라) | 완료 |

## Core features
- **SO-101 정밀 배치 시뮬레이션** — README section; details require deeper verification.
- **현재 상태** — README section; details require deeper verification.
- **과제 정의** — README section; details require deeper verification.
- **왜 중심 거리가 아닌 "조적 검측식" 오차인가** — README section; details require deeper verification.
- **설계 결정과 실패 기록** — README section; details require deeper verification.
- **저장소 구조** — README section; details require deeper verification.
- **실행** — README section; details require deeper verification.
- **한계** — README section; details require deeper verification.
- **만든 사람** — README section; details require deeper verification.

## Technology stack
- Technologies/frameworks mentioned by README: Python, Go, C, MuJoCo, LeRobot.
- README keyword matches only; inspect manifests and source before treating as a complete stack.

## Why / how it is useful
Potentially useful for robotics simulation/learning, research discovery, citation graph construction or scientific-paper workflows as indicated by the README. Verify data provenance, reproducibility, hardware and maintenance before use.

## Evidence
- [Upstream README](https://github.com/wonyoungjacob/so101-sim/blob/HEAD/README.md)
- README length: 4390 characters
- Headings sampled: SO-101 정밀 배치 시뮬레이션; 현재 상태; 과제 정의; 왜 중심 거리가 아닌 "조적 검측식" 오차인가; 설계 결정과 실패 기록; 저장소 구조; 실행; 한계; 만든 사람

## Verification limits
No robot hardware, simulation, model-training, scholarly dataset, API calls, benchmark, build or runtime tests were independently performed in this preliminary record.
