---
repository: sarvamai/n8n-sarvam-node
url: https://github.com/sarvamai/n8n-sarvam-node
category: ai-automation-workflows
subcategory: indic-integrations
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: README, package.json, node/credential package structure and MIT LICENSE inspected
---

# sarvamai/n8n-sarvam-node

**GitHub:** [https://github.com/sarvamai/n8n-sarvam-node](https://github.com/sarvamai/n8n-sarvam-node)  
**Category:** AI automation and workflow systems / Indic-language integrations  
**Default branch:** `main`  
**Audit status:** Manual static review of the community node's operations, package manifest and license. No n8n instance or Sarvam API request was run.

## Technology stack

- **Runtime:** Node.js 22.14+ according to `package.json`.
- **Integration platform:** n8n community node API (`n8n-workflow` peer dependency).
- **Language/build:** TypeScript/JavaScript source compiled with the n8n node CLI.
- **Packaging:** npm package `n8n-nodes-sarvam`, version 0.2.1 in the inspected manifest.
- **Service dependency:** Sarvam hosted API using a user-supplied Sarvam API key.
- **License:** MIT.

## Core features

- Adds Sarvam AI operations to n8n as a community node.
- Speech-to-text uses Saaras V4 by default, with options for transcription, English translation, Roman transliteration, code-mixed and verbatim modes; README also describes Saaras V3 selection.
- Text-to-speech uses Bulbul V4 Flash by default and documents Bulbul V3 as an alternative in the README.
- Chat completion operations use Sarvam-105B / Sarvam-105B Conversations.
- README lists 23 speech-to-text languages and 11 text-to-speech languages.
- Provides a dedicated credential type for the Sarvam API key and a node operation interface for building these calls into n8n workflows.

## Why and how it is useful

This node is useful when an n8n workflow needs to include Indic speech recognition, speech generation or Sarvam chat calls without implementing custom HTTP request nodes. It enables orchestration of voice-based intake, transcription, translation, spoken responses and multilingual AI workflows alongside n8n's other integrations.

## Evidence and verification status

- [Upstream README](https://github.com/sarvamai/n8n-sarvam-node/blob/main/README.md)
- [package.json](https://github.com/sarvamai/n8n-sarvam-node/blob/main/package.json)
- [LICENSE.md](https://github.com/sarvamai/n8n-sarvam-node/blob/main/LICENSE.md)
- Verified: package version, Node engine, n8n node metadata, API credential type, documented operations, language counts and MIT license.
- **Model lifecycle caveat:** README says Bulbul V3 ends on 10 November 2026. That date has passed as of this audit date (3 December 2026); check the live Sarvam model/API documentation before selecting V3. The README's mention of V3 may therefore be stale.
- **Hosted service caveat:** The node does not run speech models locally. A Sarvam API key, account entitlements, network access and API quotas are required.
- Not verified: npm installation, n8n compatibility matrix, actual model availability, live API behavior, quality, latency or API pricing.
