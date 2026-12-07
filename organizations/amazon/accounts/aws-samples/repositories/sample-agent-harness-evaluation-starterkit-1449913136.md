# aws-samples/sample-agent-harness-evaluation-starterkit

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-harness-evaluation-starterkit](https://github.com/aws-samples/sample-agent-harness-evaluation-starterkit)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-harness-evaluation-starterkit/blob/main/README.md)
- README blob SHA: 09c3a3da207f976aae9f4af6c4f4a926418f6f14
- README bytes captured: 40975
- README truncated at capture limit: False
- Repository ID: 1449913136
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:38:38+00:00

### Short excerpt (up to 300 words)

> The kit was scanned

### README headings

- Agent-DLC starter-kit: AgentCore Evaluations / Optimization in six steps
- 与 lifecycle 参考实现的关系
- Setup
- 从零运行 (clone 之后)
- ① 定义: 门禁配置、数据集 v1、三个自定义评估器
- ② 构建: 部署 Agent (首次部署建 STAGING / PROD 两个端点, 都在 version 1, 和前门 Gateway)
- ③ 评估 (on-demand 需要会话结束 5 分钟后再评)
- ④ 发布: 先在 PROD (已发布版本) 上测基线并提交, 再部署候选、跑门禁、记录、发布
- ⑤ 观测: PROD 上挂 Online 评估和告警
- ⑥ 回流: 低分 -> bad case 候选 -> 复核 -> 新数据集版本; 根因与提示词建议
- 可选: A/B、金丝雀、AgentCore Policy、流水线 (2026-11-07 在同一个 clone 里都跑过)
- A/B: 当前提示词 (control) vs Recommendations 的候选 (treatment), 走前门 Gateway, Online 评估打分
- 金丝雀: 前门 90 / 10 分给 PROD / STAGING 两个 target
- 自动回滚: 告警 -> EventBridge -> Lambda -> PROD 回到 /<prefix>/release/previous (每次发布最多一次)
- AgentCore Policy: 引擎先 LOG_ONLY 观测, 审计无误伤再 ENFORCE
- ... 走前门发一些流量, 等 5-10 分钟指标
- CodePipeline (S3 源): Source -> DeployStaging -> Gate -> 人工审批 -> Release
- GitHub Actions: 三个 OIDC 角色, 仓库 secrets / vars, production environment (required reviewers)
- GitHub environments: staging (pr job; required reviewers recommended) and production (release job)
- Settings -> Environments -> production -> Required reviewers (私有仓库需要 GitHub Team / Enterprise)
- 安全扫描: Amazon Inspector (依赖, CI 里) 与 AWS Continuum (代码, 发布前)
- Amazon Inspector: SBOM (inspector-sbomgen, 仅 Linux) -> ScanSbom -> 有 HIGH 及以上即 exit 1
- CI 里是部署步骤的第一步 (buildspec-deploy.yml / github-actions.yml pr 作业), 有漏洞就什么都不部署
- AWS Continuum (可选, 默认不启用; 会产生费用): 代码 zip + 业务上下文放进 S3, 验证漏洞是否可利用, 确认的漏洞变成 issue 并生成补丁
- setup / scan 需要显式打开: CONTINUUM_ENABLED=1 (或 --enable); CI 里不调用这个脚本
- Step -> files -> what it does -> verified
- The loop as it ran on 2026-11-06 (演示数据)
- Security model (what the gate proves, and what protects the gate)
- Things the run taught (also in the script headers)
- Minimum IAM per step (what the v2 run actually needed)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security model (what the gate proves, and what protects the gate)

> The kit was scanned

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 163,896 |
| Shell | 63,518 |
| TypeScript | 2,464 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, pytest, pyyaml, strands-agents, strands-agents-evals
- agent/evaldeck/agentcore/cdk/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/node, aws-cdk, aws-cdk-lib, constructs, typescript
- agent/evaldeck/app/ShopAgent/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, botocore, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-11-17T07:14:44Z
- Last pushed: 2026-11-08T08:57:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-harness-evaluation-starterkit)
- [README](https://github.com/aws-samples/sample-agent-harness-evaluation-starterkit/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-harness-evaluation-starterkit/issues)
- [Releases](https://github.com/aws-samples/sample-agent-harness-evaluation-starterkit/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
