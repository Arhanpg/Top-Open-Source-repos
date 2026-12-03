---
repository: zero0x00/ai-security-radar-
url: https://github.com/zero0x00/ai-security-radar-
category: cybersecurity-defensive-security
subcategory: ai-security
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_readme_only
audit_date: 2026-12-03
verification_scope: README and generated JSON catalogue file inventory inspected; no root code/build manifest or LICENSE found
---

# zero0x00/ai-security-radar-

**GitHub:** [https://github.com/zero0x00/ai-security-radar-](https://github.com/zero0x00/ai-security-radar-)  
**Category:** Cybersecurity and defensive security / AI security repository discovery  
**Default branch:** `main`  
**Audit status:** README/data-catalogue review only. The inspected root contains a generated JSON repository catalogue and historical data directory, but no root application source tree, build manifest or LICENSE was found.

## Technology stack

- **Project type:** Automatically generated discovery catalogue for repositories related to AI security, LLM security, MCP/RAG security, agent security, model security and supply-chain security.
- **Primary data artifact:** `data/AI_SECURITY_REPOS.json`, approximately 602 KB in the inspected GitHub listing.
- **Presentation:** Markdown summary/index with category pages and historical-data directory.
- **Automation claim:** README badges and prose describe daily discovery/updates and trusted-source scoring, but the workflow implementation was not present in the inspected root listing.
- **License:** No root LICENSE was found in the inspected root listing; redistribution terms are not established by the files reviewed.

## Core features

- Aggregates a large set of AI-security GitHub repositories into a single JSON data file.
- Groups projects into categories including AI governance/risk, red teaming, supply chain, agent security, LLM application security, MCP security, model security and RAG security.
- Provides repository metadata such as stars, forks, activity and category labels in the generated listing.
- Includes a historical data directory and Markdown overview.

## Why and how it is useful

This repository is useful as a discovery index for surveying the AI-security ecosystem and finding tools or research projects by category. It is not itself a vulnerability scanner, security framework or maintained database service that this audit could reproduce.

## Evidence and verification status

- [Upstream README](https://github.com/zero0x00/ai-security-radar-/blob/main/README.md)
- [Repository catalogue JSON](https://github.com/zero0x00/ai-security-radar-/blob/main/data/AI_SECURITY_REPOS.json)
- [Historical data directory](https://github.com/zero0x00/ai-security-radar-/tree/main/data/history)
- Verified: README taxonomy, stated metrics, last-updated timestamp, JSON catalogue existence and root file inventory.
- **Freshness caveat:** The inspected README says “updated daily” but its displayed last-updated timestamp is 3 May 2026, so the daily-refresh claim is not supported by the snapshot inspected on 3 December 2026.
- **License caveat:** No root LICENSE was found. Public visibility of the generated catalogue does not by itself establish redistribution rights for its contents or linked repository metadata.
- Not verified: discovery workflow, data-source list, scheduled updates, deduplication, repository scoring, completeness or freshness of the JSON catalogue.
