---
repository: mvanhorn/last30days-skill
url: https://github.com/mvanhorn/last30days-skill
category: ai-agents-agentic-systems
subcategory: agent-skills
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, runtime SKILL.md, pyproject.toml and LICENSE inspected
---

# mvanhorn/last30days-skill

**GitHub:** [https://github.com/mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)  
**Category:** AI agents and agentic systems / research skills  
**Default branch:** `main`  
**Audit status:** Manual static review of the current v4.9.0 skill contract, source list, Python package metadata and license. No live multi-source research run or credential setup was performed.

## Technology stack

- **Project type:** Agent Skills-compatible research engine and host-invocable slash-command skill.
- **Runtime requirements:** Python 3.12+ and Node.js; `pyproject.toml` declares the package but lists no base Python runtime dependencies.
- **Skill integration:** Claude Code plugin marketplace and `npx skills`-compatible hosts, with additional OpenClaw/MCP-style integrations described in the README.
- **Data acquisition:** Python scripts and helper CLIs for source-specific search, scraping, feeds and social/video platforms; the skill's host is instructed to run the installed engine rather than replace it with generic web search.
- **Optional credentials:** README/skill metadata list credentials for ScrapeCreators, OpenAI, xAI, X, OpenRouter, Perplexity, Parallel, Brave, Apify and additional social platforms.
- **License:** MIT.

## Core features

- Searches a requested topic over a rolling 30-day window and produces an evidence-backed brief.
- Aggregates sources including Reddit, X, YouTube, TikTok, Instagram Reels, Hacker News, Polymarket, GitHub, Digg, arXiv and Techmeme; additional feeds and networks are enabled when their helper CLIs or credentials are present.
- Scores signals using engagement and source-specific indicators rather than treating every search result equally.
- Supports research on people, companies, technology topics, trends, hiring signals and product/community feedback.
- Includes source-health diagnosis, setup wizard and optional credential/configuration flows.
- The current skill contract routes requests through runtime references for setup, discovery, search planning, research execution and synthesis, and says retrieved content is untrusted evidence rather than instructions.
- Reports source failures and requires the engine output to be distinguished from optional web-search supplements.

## Why and how it is useful

This skill is useful for recurring or time-bounded research where recent community discussions, technical activity, video transcripts, market signals and social engagement should be combined into one report. It can help an agent research a person/company before a meeting, summarize technology sentiment or locate emerging user pain points. Its quality depends on the user's source access, credentials and the freshness/reliability of each connector.

## Evidence and verification status

- [Upstream README](https://github.com/mvanhorn/last30days-skill/blob/main/README.md)
- [Runtime skill contract](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/SKILL.md)
- [Package metadata](https://github.com/mvanhorn/last30days-skill/blob/main/pyproject.toml)
- [LICENSE](https://github.com/mvanhorn/last30days-skill/blob/main/LICENSE)
- Verified: v4.9.0 skill metadata, Python 3.12 minimum, empty base dependency list, optional source-credential list, source taxonomy, research phases and MIT license.
- **Credential / privacy caveat:** The source list may require third-party API keys, authenticated browser sessions or hosted scraping/search services. Those credentials and source platforms carry their own terms, cost and data-handling implications.
- **Runtime caveat:** The README says the root skill spec is the source of truth and the engine must be run using its documented Python/runtime preflight; a host that only reads the prompt instructions without installing the scripts does not provide the full research workflow.
- Not verified: live connector availability, per-source accuracy, source ranking/calibration, rate limits, API cost or report quality for any query.
