# Repository technical-audit progress

Updated: 2026-12-02

## Latest run

- Processed: 200
- Errors: 0
- Semantic model configured: no

## Catalogue coverage

- Inventory records: 33583
- YAML audit records: 2724
- Markdown dossiers expected: 2724
- evidence_only: 2680
- insufficient_evidence: 41
- manual_reviewed: 3

## Status definitions

- llm_interpreted: model interpretation grounded in inspected evidence; not human sign-off, tests, security scan or exhaustive source review.
- evidence_only: deterministic evidence captured; semantic interpretation pending.
- llm_error: model call failed; evidence-only output retained.
- insufficient_evidence: no usable README or meaningful description located.
- manual_reviewed: curated human-checked record.

Counts describe generated files, not a claim that every repository is fully audited.

## Company-level coverage snapshot — 2026-12-02

- Committed repository Markdown dossiers: 2,724.
- Company directories with generated dossiers: 9.
- Company directories in catalogue: 151.
- Company directories with no generated dossiers: 142.
- Coverage report: [COMPANY-BY-COMPANY-AUDIT-2026-12-02.md](COMPANY-BY-COMPANY-AUDIT-2026-12-02.md).
- This is file coverage, not a count of fully human-reviewed repositories.

## Company-by-company review update — 2026-12-02

- Eight existing repository dossiers were enriched from their upstream README and their paired YAML records were synchronized.
- The eight records remain `evidence_only`; this is not an increase to the `manual_reviewed` status count.
- The enrichment list and ownership caveats are recorded in [COMPANY-BY-COMPANY-AUDIT-2026-12-02.md](COMPANY-BY-COMPANY-AUDIT-2026-12-02.md).
- 100–200 repositories were not individually source-audited in this pass; the requested scale remains outstanding.

## Manual audit mode

- Repository reviews are being performed manually in bounded batches.
- No Actions-based 500-repository audit configuration is part of the manual review scope.
- Progress counts are increased only for dossiers actually inspected and updated.
