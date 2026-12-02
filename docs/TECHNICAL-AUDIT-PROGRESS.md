# Repository technical-audit progress

Updated: 2026-12-02

## Latest run

- Processed: 200
- Errors: 0
- Semantic model configured: no

## Catalogue coverage

- Inventory records: 33583
- YAML audit records: 2744
- Markdown dossiers expected: 2744
- evidence_only: 2680
- insufficient_evidence: 41
- manual_reviewed: 23

## Status definitions

- llm_interpreted: model interpretation grounded in inspected evidence; not human sign-off, tests, security scan or exhaustive source review.
- evidence_only: deterministic evidence captured; semantic interpretation pending.
- llm_error: model call failed; evidence-only output retained.
- insufficient_evidence: no usable README or meaningful description located.
- manual_reviewed: curated human-checked record.

Counts describe generated files, not a claim that every repository is fully audited.

## Company-level coverage snapshot — 2026-12-02

- Committed repository Markdown dossiers: 2,744.
- Company directories with generated dossiers: 21.
- Company directories in catalogue: 151.
- Company directories with no generated dossiers: 130.
- Coverage report: [COMPANY-BY-COMPANY-AUDIT-2026-12-02.md](COMPANY-BY-COMPANY-AUDIT-2026-12-02.md).
- This is file coverage, not a count of fully human-reviewed repositories.

## Company-by-company review update — 2026-12-02

- Eight existing repository dossiers were enriched from their upstream README and their paired YAML records were synchronized.
- The eight records remain `evidence_only`; this is not an increase to the `manual_reviewed` status count.
- The enrichment list and ownership caveats are recorded in [COMPANY-BY-COMPANY-AUDIT-2026-12-02.md](COMPANY-BY-COMPANY-AUDIT-2026-12-02.md).
- 100–200 repositories were not individually source-audited in this pass; the requested scale remains outstanding.

## Manual audit mode — latest batch

- Twenty new repository pairs (Markdown + YAML) were manually added across twelve company directories: IBM, Intel, Netflix, Spotify, Uber, Shopify, Anthropic, Oracle, Salesforce, Alibaba, Palantir and Qualcomm.
- Each new dossier includes project purpose, README-backed features, technology stack, setup/usage notes, limitations and upstream evidence links.
- The README and key build manifest were inspected where available. Nine of the twenty reviews were README-only (Luigi, Anthropic Skills, CodeGen, Netflix Eureka, Claude Cookbooks, GraalVM, BLIP, Arthas and Project CodeNet); the other eleven also inspected one key manifest.
- All twenty new records are marked `manual_reviewed` with the limited scope stated in each dossier. This does not mean source code was exhaustively reviewed or tests/builds/security scans were run.
- The GitHub account-to-company mappings for these twelve companies remain unverified in `config/company_accounts.csv`; this caveat is retained in each dossier.
- No Actions-based 500-repository audit configuration is part of this manual review. The workflow remains at its previous 200-item configuration; no new workflow changes were made in this manual batch.
- The requested 500-repository manual audit target is **not yet complete**. Progress counts include only dossiers actually inspected and committed.

## Previously queued workflow run — 2026-12-02

- Run [#46](https://github.com/Arhanpg/Top-Open-Source-repos/actions/runs/46850633535) was triggered by the earlier temporary workflow-cap commit before the manual-only instruction and is now in progress.
- The workflow file on `main` has since been restored to its earlier configuration (200-item default); no further workflow changes were made for the manual audits.
- The connected GitHub interface available in this session exposes run inspection but not run cancellation. This already-started run cannot be stopped from this session.
