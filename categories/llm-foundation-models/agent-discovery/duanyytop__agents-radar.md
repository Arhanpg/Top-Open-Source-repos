---
repository: duanyytop/agents-radar
url: https://github.com/duanyytop/agents-radar
category: llm-foundation-models
subcategory: agent-discovery
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, config.yml, scheduled workflow, MCP Worker implementation and LICENSE inspected
---

# duanyytop/agents-radar

**GitHub:** [https://github.com/duanyytop/agents-radar](https://github.com/duanyytop/agents-radar)  
**Category:** LLM and foundation-model ecosystem / AI ecosystem discovery and reporting  
**Default branch:** `master`  
**Audit status:** Manual static review of the data-source list, TypeScript package, daily workflow and MCP Worker. No workflow dispatch, API collection, model call or deployment was triggered.

## Technology stack

- **Language/runtime:** TypeScript / Node.js; package uses ES modules, pnpm 9 and Node.js 22 in the documented GitHub Actions workflow.
- **Data collection:** GitHub APIs, GitHub Trending HTML/API, Hacker News Algolia, Product Hunt GraphQL, arXiv API, Hugging Face Hub API, Dev.to Forem API, Lobste.rs JSON API and publisher sitemap checks.
- **LLM summarization:** OpenAI and Anthropic SDK dependencies are declared; the scheduled workflow selects a Qwen/DashScope provider through environment variables.
- **Automation / publishing:** GitHub Actions, committed Markdown digests, GitHub Issues, GitHub Pages, RSS, Telegram and Feishu notifications.
- **MCP interface:** Separate TypeScript Cloudflare Worker exposing report-list, latest-report, report-fetch and keyword-search tools.
- **Testing/tooling:** TypeScript, ESLint, Prettier, Husky and Vitest.
- **License:** MIT.

## Core features

- Aggregates AI ecosystem signals from ten documented sources, including repository activity, AI skills, trending repositories, news, product launches, research papers, model trends and official company/blog content.
- Tracks a configurable set of AI CLI tools, agent projects and inference infrastructure through `config.yml`.
- Produces bilingual Chinese/English reports and daily digests as Markdown files and GitHub Issues.
- Publishes historical reports through GitHub Pages and an RSS feed.
- Sends Telegram and Feishu notifications.
- Includes an MCP server deployed as a Cloudflare Worker. Its tools list reports, fetch the latest report, fetch a report by date/type and search recent reports.
- Includes utility commands for manifest generation, notifications and closing stale digest issues.

## Why and how it is useful

Agents Radar is useful as a lightweight AI-ecosystem intelligence and discovery feed. It consolidates activity from source-control platforms, technical communities, product directories, research indexes and model hubs into searchable daily reports. The MCP layer makes the resulting report corpus queryable from agent clients; it exposes collected reports, not a general-purpose autonomous research agent.

## Evidence and verification status

- [Upstream README](https://github.com/duanyytop/agents-radar/blob/master/README.md)
- [Package manifest](https://github.com/duanyytop/agents-radar/blob/master/package.json)
- [Source configuration](https://github.com/duanyytop/agents-radar/blob/master/config.yml)
- [Daily GitHub Actions workflow](https://github.com/duanyytop/agents-radar/blob/master/.github/workflows/daily-digest.yml)
- [MCP Worker implementation](https://github.com/duanyytop/agents-radar/blob/master/mcp/src/index.ts)
- [LICENSE](https://github.com/duanyytop/agents-radar/blob/master/LICENSE)
- Verified: listed source integrations, package dependencies, report delivery channels, MCP tool handlers, MIT license and workflow structure.
- **Scheduling detail:** The repository itself contains a GitHub Actions schedule at `22:37 UTC` (documented as 06:37 CST / UTC+8 on the following day), plus manual dispatch. This is part of the candidate project being described; no workflow was created, enabled or run as part of this audit.
- **Credential / operation caveat:** The workflow expects GitHub, DashScope, Product Hunt, Telegram and Feishu secrets as configured for the owner's repository. The README's hosted Web UI and MCP endpoint are external deployments and were not independently availability-tested.
- Not verified: source API reliability, rate-limit handling under load, LLM summary factuality, live scheduled runs, notification delivery or hosted MCP availability.
