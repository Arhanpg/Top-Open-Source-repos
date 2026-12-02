---
repository: CodeWithSushil/sarvam.ai
url: https://github.com/CodeWithSushil/sarvam.ai
category: indian-multilingual-technology
subcategory: developer-examples
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: readme_review_only
audit_date: 2026-12-03
verification_scope: README, three example request files and LICENSE inspected; no package manifest or API tests found in root listing
---

# CodeWithSushil/sarvam.ai

**GitHub:** [https://github.com/CodeWithSushil/sarvam.ai](https://github.com/CodeWithSushil/sarvam.ai)  
**Category:** Indian-language and multilingual technology / developer examples  
**Default branch:** `master`  
**Audit status:** Manual static review of README, Python/TypeScript/shell request examples and MIT license. No package/build manifest or working API call was verified.

## Technology stack

- **Languages:** Python and TypeScript/JavaScript, plus shell/cURL examples.
- **HTTP clients:** Python `requests` and the browser/Node `fetch` API; shell uses cURL according to the README.
- **Service dependency:** Hosted Sarvam Chat Completions endpoint (`/v1/chat/completions`).
- **Packaging:** No Python or Node package manifest appeared in the inspected repository root.
- **License:** MIT.

## Core features

- Summarizes Sarvam AI's API capability areas, including multilingual chat, speech-to-text, text-to-speech, speech translation, translation and transliteration.
- Provides minimal Chat Completions request examples in Python, JavaScript/TypeScript and cURL.
- The examples show a model selection field (`sarvam-m`) and a messages payload.
- The repository is primarily a small API explainer/snippet collection; it does not contain evidence of implementing or hosting the underlying LLM/STT/TTS models.

## Why and how it is useful

This repository can serve as a lightweight starting point for developers who want to see the shape of a Sarvam Chat Completions HTTP request from common languages. For a maintained production integration, prefer the official Sarvam API docs and SDK/cookbook, and adapt the example with current authentication, error handling, request validation and secret management.

## Evidence and verification status

- [Upstream README](https://github.com/CodeWithSushil/sarvam.ai/blob/master/README.md)
- [Python example](https://github.com/CodeWithSushil/sarvam.ai/blob/master/index.py)
- [TypeScript example](https://github.com/CodeWithSushil/sarvam.ai/blob/master/index.ts)
- [LICENSE](https://github.com/CodeWithSushil/sarvam.ai/blob/master/LICENSE)
- Verified: listed API concepts, example language files, HTTP-client usage and MIT license.
- **Important code caveat:** The checked-in examples use placeholder `Authorization: Authorization` values and sample message content. They are templates, not executable requests as committed; replace with the actual API-key scheme documented by Sarvam before use.
- Not verified: current endpoint contract, API key format, response schema, model availability, successful request, SDK compatibility or production readiness.
