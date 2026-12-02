---
repository: sarvamai/sarvam-ai-sdk
url: https://github.com/sarvamai/sarvam-ai-sdk
category: indian-multilingual-technology
subcategory: speech-and-language-sdks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P4 / T2 / E2 / Actively developed.
---

# sarvamai/sarvam-ai-sdk

**GitHub:** [https://github.com/sarvamai/sarvam-ai-sdk](https://github.com/sarvamai/sarvam-ai-sdk)  
**Category:** indian-multilingual-technology / speech-and-language-sdks  
**Source-report category:** 12. Indian-Language and Multilingual Technology (Equal  
**Stars in report (2026-12-02):** 22  
**License in report:** Unspecified on repo overview (Verification Required)  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  
**Discovery track:** Low-star hidden gem.


## What it does

Official TypeScript provider wrapping Sarvam AI's Indian-language models (sarvam-105b, saaras:v3/v4 STT, bulbul:v3/v4-flash TTS, mayura:v1 translation, transliteration, language ID, and sarvam-prism decision model in v7 fork) into Vercel AI SDK's standard generateText/transcribe/generateSpeech interface.

## Why it is useful

Lets TypeScript/Next.js/Hono teams integrate Indian-language voice and chat capabilities quickly with zero custom REST boilerplate, backed by Sarvam's open- weight 30B/105B ecosystem (announced Mar 6, 2026).

## Core features

Unified provider instance reading SARVAM_API_KEY; tool calling via Zod schemas; Malayalam/Hindi/Tamil/Telugu/etc. translation, transliteration, and language identification; streaming STT/TTS PRs actively progressing.

## Technology stack

TypeScript, npm (sarvam-ai-sdk, ai@6 or ai@7), Zod.

## Architecture

Thin typed adapter mapping Vercel AI SDK provider contracts onto Sarvam REST APIs.

## Installation and quick start

npm i sarvam-ai-sdk ai@6 (or ai@7 on v7 branch), set SARVAM_API_KEY, call generateText({ model: sarvam("sarvam-105b"), prompt: ... }).

## Practical use cases and integration

Multilingual Indian web/mobile chat apps, voice procurement/OPD healthcare intake agents, and Next.js/Hono apps.

## Community and trend evidence

Active PR stream (Oct–Nov 2026 adding Saaras v4 / Bulbul v4 Flash); highlighted in official Sarvam API docs (docs.sarvam.ai) and Nov 2026 India AI reviews (masaischool.com, productgrowth.in).

## License and security

FLAG — License not displayed on inspected GitHub overview (verify package.json/LICENSE before commercial bundling); depends on hosted Sarvam API key and external API pricing (Sarvam docs list Sarvam 105B at ₹10 input / ₹25 output per 1M tokens).

## Limitations and risks

Strict Vercel AI SDK major-version lock (0.3.x breaks on ai@7); translation, transliteration, and language ID operate only on prompt/role:user messages (not system/assistant); generateObject deprecated; hosted API dependency (though Sarvam 30B/105B checkpoints exist separately on Hugging Face).

## Engineering value score

8.10 / 10 (Usefulness: 8.4 | Popularity: P4 (C:5.5) | Trend: T2 (A:9.0) — U:8.4 P:8.8 I:7.8 Q:8.2 D:8.4 C:5.5 A:9.0 N:8.8 G:9.2 R:7.2).

## Evidence and audit status

Directly browsed GitHub repo, PRs, fork sarvam- ai/ai-sdk, and official Sarvam docs (github.com/sarvamai/sarvam-ai-sdk, docs.sarvam.ai). README, API limits, and version compatibility verified; raw package.json and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
