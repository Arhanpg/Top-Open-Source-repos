# aws-samples/sample-multi-turn-rl-wordle

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-turn-rl-wordle](https://github.com/aws-samples/sample-multi-turn-rl-wordle)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-turn-rl-wordle/blob/main/README.md)
- README blob SHA: ba8a5b75ca409da9e7594ffd2cda3fca66b65689
- README bytes captured: 40339
- README truncated at capture limit: False
- Repository ID: 1377899425
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Train gpt-oss-20b to play Wordle with SageMaker AI Multi-Turn Reinforcement Learning and an agent on Amazon Bedrock AgentCore

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:04:13+00:00

### Short excerpt (up to 300 words)

> Wordle is a word The system has two

### README headings

- Wordle-MTRL: Training a Language Model to Play Wordle with Multi-Turn Reinforcement Learning on Amazon SageMaker AI
- Table of Contents
- Why Wordle? The Multi-Turn RL Challenge
- What is Wordle?
- Why multi-turn RL?
- An example rollout
- The Technology Stack: Why SageMaker AI and AgentCore?
- Getting Started
- Prerequisites
- 1. Set up the environment
- 2. Create the IAM roles
- Repository layout
- Usage
- 1. Test the environment locally
- 2. Build the dataset
- 3. Deploy the agent
- 4. Launch training
- 5. Evaluate the trained model at serving settings
- 6. Baseline any Bedrock model
- 7. Clean up
- 1. Agent runtime and its execution role. `remove all` resets the project
- config; the next deploy sees the empty state and tears down the resources.
- 2. MLflow app
- 3. Datasets, job output, and evaluation output
- The Reinforcement Learning Strategy
- 1. The outcome
- 2. Shaping: penalties for rule violations and mistakes (the "stick")
- 3. Shaping: bonuses for strategic play (the "carrot")
- 4. Penalties for inefficiency
- 5. How the pieces combine

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is Wordle?

> Wordle is a word

### Technology and requirements: The Technology Stack: Why SageMaker AI and AgentCore?

> The system has two

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 74,685 |
| TypeScript | 43,390 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-bedrock-token-generator, bedrock-agentcore, sagemaker-train, strands-agents
- Wordle/agentcore/cdk/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/node, aws-cdk, aws-cdk-lib, constructs, prettier, typescript
- Wordle/app/Wordle/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, botocore, mcp, sagemaker-train, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-22T00:33:08Z
- Last pushed: 2026-11-24T04:10:57Z
- Topics: bedrock-agentcore, grpo, lora, reinforcement-learning, sagemaker, strands-agents, wordle

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-turn-rl-wordle)
- [README](https://github.com/aws-samples/sample-multi-turn-rl-wordle/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-turn-rl-wordle/issues)
- [Releases](https://github.com/aws-samples/sample-multi-turn-rl-wordle/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
