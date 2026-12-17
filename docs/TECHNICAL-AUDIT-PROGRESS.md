# Repository technical-audit progress

Updated: 2026-12-17T09:06:47+00:00

## Latest run

- Processed: 200
- Errors: 0
- Semantic model configured: no

## Catalogue coverage

- Inventory records: 33806
- YAML audit records: 5538
- Markdown dossiers expected: 5538
- evidence_only: 5402
- insufficient_evidence: 52
- manual_reviewed: 84

## Status definitions

- llm_interpreted: model interpretation grounded in inspected evidence; not human sign-off, tests, security scan or exhaustive source review.
- evidence_only: deterministic evidence captured; semantic interpretation pending.
- llm_error: model call failed; evidence-only output retained.
- insufficient_evidence: no usable README or meaningful description located.
- manual_reviewed: curated human-checked record.

Counts describe generated files, not a claim that every repository is fully audited.


## Manual review batch — 2026-12-17

Four Baidu dossiers were upgraded after inspecting upstream documentation, build/package metadata, selected source files and licences: ARK, ERNIE-Image, DDParser and AnyQ. Their reports retain explicit execution boundaries. DDParser's pretrained-model helper disables TLS certificate verification; remediation is recorded in its dossier.
