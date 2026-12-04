# Repository technical-audit progress

Updated: 2026-12-04T13:06:07+00:00

## Latest run

- Processed: 200
- Errors: 0
- Semantic model configured: no

## Catalogue coverage

- Inventory records: 33,583
- YAML audit records: 3,133
- Markdown dossiers expected: 3,133
- evidence_only: 3,011
- insufficient_evidence: 42
- manual_reviewed: 80

## Status definitions

- `llm_interpreted`: model interpretation grounded in inspected evidence; not human sign-off, tests, security scan or exhaustive source review.
- `evidence_only`: deterministic evidence captured; semantic interpretation pending.
- `llm_error`: model call failed; evidence-only output retained.
- `insufficient_evidence`: no usable README or meaningful description located.
- `manual_reviewed`: curated human-checked record.

Counts describe generated files, not a claim that every repository is fully audited. See [the technical audit schema](TECHNICAL-AUDIT-SCHEMA.md) and [main catalogue navigation](../README.md).
