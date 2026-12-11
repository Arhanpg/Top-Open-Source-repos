# aws-samples/sample-vla-finetuning

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-vla-finetuning](https://github.com/aws-samples/sample-vla-finetuning)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-vla-finetuning/blob/main/README.md)
- README blob SHA: 8c936ba17d230da27aefae7d80cbb89964152da1
- README bytes captured: 22193
- README truncated at capture limit: False
- Repository ID: 1276440990
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:24:28+00:00

### Short excerpt (up to 300 words)

> The launcher (containers/vla-ft/vla_ft_cli.py) picks One intent goes in; This README does not

### README headings

- vla-ft — VLA Fine-Tuning on AWS (Imitation + Reinforcement)
- Architecture at a glance
- Why run it here — the Well-Architected case
- Quickstart
- from the launcher venv (boto3 + sagemaker installed)
- 0. see the plan + cost estimate, launch NOTHING (the default without --yes)
- 1. one-command end-to-end on the bundled OpenArm-lift dataset (IL)
- 2. RL: a sim policy from a task id (Isaac Lab headless PPO on Batch)
- 3. RLVR: post-train a pretrained pi0.5 with PPO, reward = task success (LIBERO)
- eval the SFT checkpoint -> train -> eval the PPO checkpoint -> compare
- What you provide, what you get
- Backends
- How the backend is chosen
- Spot reclaim: resume, not restart
- Repository layout
- Status
- How it compares
- When it fits — and when it's overkill
- Honest limitations
- Design docs
- Naming
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quickstart

> The launcher (containers/vla-ft/vla_ft_cli.py) picks

### Architecture and design: Architecture at a glance

> One intent goes in;

### Limitations and security: Honest limitations

> This README does not

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 510,575 |
| TypeScript | 216,763 |
| Shell | 52,235 |
| Dockerfile | 23,427 |
| JavaScript | 159 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- mcp/requirements.txt (capture: captured) — dependency clues: boto3, mcp
- containers/gr00t-n17/docker/Dockerfile (capture: captured)
- containers/isaac-lab-rl/docker/Dockerfile (capture: captured)
- containers/vla-ft/docker/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-10T00:03:51Z
- Last pushed: 2026-11-30T23:26:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-vla-finetuning)
- [README](https://github.com/aws-samples/sample-vla-finetuning/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-vla-finetuning/issues)
- [Releases](https://github.com/aws-samples/sample-vla-finetuning/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
