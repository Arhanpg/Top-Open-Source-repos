# Repository technical-audit progress

Updated: 2026-12-17T09:06:47+00:00

## Latest run

- Processed: 200
- Errors: 0
- Semantic model configured: no

## Catalogue coverage

- Inventory records: 33806
- YAML audit records: 5539
- Markdown dossiers expected: 5539
- evidence_only: 5400
- insufficient_evidence: 52
- manual_reviewed: 87

## Status definitions

- llm_interpreted: model interpretation grounded in inspected evidence; not human sign-off, tests, security scan or exhaustive source review.
- evidence_only: deterministic evidence captured; semantic interpretation pending.
- llm_error: model call failed; evidence-only output retained.
- insufficient_evidence: no usable README or meaningful description located.
- manual_reviewed: curated human-checked record.

Counts describe generated files, not a claim that every repository is fully audited.


## Manual review batch — 2026-12-17

Four Baidu dossiers were upgraded after inspecting upstream documentation, build/package metadata, selected source files and licences: ARK, ERNIE-Image, DDParser and AnyQ. Their reports retain explicit execution boundaries. DDParser's pretrained-model helper disables TLS certificate verification; remediation is recorded in its dossier.


## Manual review batch — 2026-12-17

Baidu Dify AI Guard and Tencent BrowserSkill were upgraded from evidence-only after README, manifest, privacy/documentation and selected implementation review. A new Tencent RapidJSON Markdown/YAML dossier was added after README, CMake, test-configuration and licence inspection. Existing Alibaba Nacos and Arthas dossiers were expanded with current POM/source/configuration reviews; their status remains manual_reviewed and the catalogue's Alibaba account-mapping caveat remains unchanged.

The Dify review records a mismatch between the 120-second plugin budget and a Requests timeout of 5000 seconds, a presence-only credential check and raw response logging. BrowserSkill review documents the signed-in browser trust boundary, optional unpaired-local impersonation risk, remote pairing/WSS, residual sensitive-content retention and MCP credential-input limitation. RapidJSON review records native-CPU build flags and third-party licence exceptions. No builds, tests, integration checks, benchmarks or comprehensive security scans were performed.
