---
repository: triggerdotdev/trigger.dev
url: https://github.com/triggerdotdev/trigger.dev
category: ai-automation-workflows
subcategory: workflow-orchestration
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, workspace package.json and Apache-2.0 LICENSE inspected
---

# triggerdotdev/trigger.dev

**GitHub:** [https://github.com/triggerdotdev/trigger.dev](https://github.com/triggerdotdev/trigger.dev)  
**Category:** AI automation and workflow systems / durable TypeScript task orchestration  
**Default branch:** `main`  
**Audit status:** Manual static review of the task execution platform, workspace architecture and license. No task deployment or hosted execution was performed.

## Technology stack

- **Language/runtime:** TypeScript / JavaScript with Node.js.
- **Monorepo:** pnpm workspaces across apps, packages and integrations; Turborepo orchestrates builds and tests.
- **Developer SDK:** TypeScript SDK for defining tasks, schedules, queues and durable workflows.
- **Execution model:** Long-running background tasks with retries, queue controls, idempotency and persistence across deploys/restarts.
- **AI tooling:** AI chat/agent workflows, prompt versioning, LLM observability, MCP server, agent skills and streaming interfaces.
- **Infrastructure:** Docker and self-hosting configuration alongside the managed Trigger.dev service; database migrations and worker infrastructure are part of the stack.
- **License:** Apache-2.0.

## Core features

- Builds AI workflows and background jobs in TypeScript.
- Supports long-running tasks without typical serverless-function timeouts.
- Provides durable execution, retry policies, queues and idempotency.
- Includes human-in-the-loop pauses/approvals, realtime input/streaming and observability.
- Adds LLM tracing, token/cost/latency visibility, prompt management and AI chat-agent support.
- Exposes projects to coding agents through MCP and provides agent skills for authoring Trigger.dev tasks.
- Supports scheduled/cron tasks, webhooks, development branches and atomic deployments that keep task code aligned with application releases.

## Why and how it is useful

Trigger.dev is useful for TypeScript applications that need durable background tasks and long-running AI workflows rather than short-lived request handlers. It combines a familiar developer SDK with managed or self-hosted execution, retry/queue semantics and run-level observability. It is particularly relevant for agent tasks, media jobs, webhooks, and application workflows that may run for minutes or hours.

## Evidence and verification status

- [Upstream README](https://github.com/triggerdotdev/trigger.dev/blob/main/README.md)
- [Root workspace package.json](https://github.com/triggerdotdev/trigger.dev/blob/main/package.json)
- [LICENSE](https://github.com/triggerdotdev/trigger.dev/blob/main/LICENSE)
- Verified: task execution model, AI/MCP capabilities, workspace structure, Docker/self-hosting references and Apache-2.0 license.
- **Platform caveat:** Managed Trigger.dev and self-hosted deployments have different operational responsibilities and feature/service boundaries; confirm the current deployment docs and plan details.
- **Reliability caveat:** Durable execution does not make task side effects automatically idempotent. Use the framework's idempotency and retry patterns when tasks call external services or mutate business data.
- Not verified: task recovery, scaling, latency/throughput, hosted plan limits, self-hosting completeness or security.
