# Top-Open-Source-repos — independent execution and Boss handoff plan

**Date:** 31 December 2026  
**Repository purpose:** Discovery and technical adoption intelligence for open-source repositories. Catalogue entries are leads until source, license, security and reproducible POC evidence exists.

**Plan status:** execution crosswalk only. Writing this document does not complete any phase. Existing phase documentation remains canonical where listed below.

## Canonical phase source

docs/OPEN_SOURCE_ADOPTION_RESEARCH_ARCHITECTURE_2026-12-30.md, docs/INVENTORY-PROCESS.md and the existing technical audit pipeline.

## Dependencies and consumers

**Upstream dependencies:** New-Architecture- evidence conventions; Reverse-Engineering-Output- for persisted source snapshots and POC outputs.

**Downstream consumers:** ReverseLens, App-Analysis, Personal-SkyDive, Core-App-Builder and specialist agents.

## Repository-specific phase execution

### Phase 0 — inventory and source provenance

Audit the existing catalogue, collectors, source URLs, exact commits, default branches and freshness. Separate generated metadata from manually inspected evidence.

**Exit gate:** every candidate has an exact source identity and freshness state.

### Phase 1 — discovery and normalized schema

Implement paginated discovery, deduplication, language/topic/runtime normalization, owner identity and snapshot history.

**Exit gate:** repeat collection is idempotent and does not silently overwrite prior snapshots.

### Phase 2 — low-cost triage

Rank candidates by fit, recency, maintenance, dependency signals and declared license; label popularity as metadata, not quality proof.

**Exit gate:** ranking explanation and uncertainty fields are emitted for every result.

### Phase 3 — license and security review

Inspect license files, model/data/weight/font/submodule terms, SBOM, dependency risks, known advisories, CI and security policy.

**Exit gate:** no adoption recommendation without license/security disposition.

### Phase 4 — source-level architecture audit

Inspect entry points, public contract, data/control flow, state, concurrency, cancellation, retries, idempotency, tests and operations. Cite exact file/function/commit.

**Exit gate:** an engineer can reproduce every reported finding from the pinned commit.

### Phase 5 — sandboxed POC

Run the smallest relevant POC on synthetic/authorized fixtures in an isolated environment with network and filesystem restrictions.

**Exit gate:** behavior, performance and failure limitations are measured; no untrusted code runs on the host.

### Phase 6 — adoption dossier and handoff

Produce adopt/adapt/reject decision, alternatives, integration cost, license obligations, test additions and owning repo/ADR.

**Exit gate:** owner approval and a pinned, reviewable change proposal exist before copying code.

### Ecosystem adapter — Boss research capability

Expose candidate search and dossier retrieval as read-only typed capabilities with provenance IDs and query budgets.

**Exit gate:** Boss can request a dossier without direct access to untrusted source execution.

## Architecture locks and non-goals

Popularity is not correctness. Never execute an untrusted repository outside a sandbox. License metadata is not complete until model/data/asset/submodule terms are checked.

## Standalone release gate

Before calling this repository independently usable, demonstrate:
- Clean checkout install/build and documented run/start/stop commands.
- Local domain workflow works without Boss; test fixtures and user data are isolated.
- Versioned inputs/outputs, configuration and health/diagnostic path are documented.
- Unit, integration, negative, security/rights and failure/retry/cancel tests pass for the declared capability.
- Backup/recovery, logs, limits and known unsupported cases are documented.
- No secrets, private account data or unlicensed artifacts are committed.

## Boss handoff gate

Do not start Boss integration until the repository provides:
- A versioned capability/service manifest and schema examples.
- Health/readiness and a bounded execute/status/events/cancel interface (CLI/library adapters are valid when more appropriate).
- Idempotency, deadline, retry, cancellation and stable error semantics.
- Permission/approval requirements and explicit read/write side-effect classes.
- Artifact/evidence references with checksum, source/provenance, rights and retention metadata.
- Passing shared contract tests, integration tests and a domain-specific evaluation report.
- A standalone operator/deployment runbook.

**Required handoff:** Reconcile current catalogue coverage and stale inventory dates; build a reproducible source dossier for one high-value candidate end to end.

## Phase tracking record

Track each phase with one of: **NOT STARTED, IN PROGRESS, BLOCKED, PASS, FAIL**. A phase can be marked PASS only with commit SHA, exact test commands, environment/tool versions and retained test evidence. Keep planned work separate from verified functionality.


### Phase 7 — OSS audit SkillManifest and SkillPack

**Status:** PLANNED after the standalone adoption dossier and sandboxed POC gates.

Deliverables:
- Create a SkillManifest for OSS technical adoption and map generic dependencies: repository onboarding, dependency review, threat modeling, code review, contract testing and skill-supply-chain review.
- Build SkillPacks for metadata triage, licence/security audit, source-level architecture review, sandbox POC and adoption decision.
- Preserve exact upstream commit, source paths, licence/notice, model/data/asset terms and content hashes in skill provenance.
- Keep upstream skill packs non-routable until review; never auto-run scripts or install dependencies based on a skill.
- Add trigger tests distinguishing catalogue search, technical audit, security/license review and actual adoption request.

Exit criteria:
- Each pack chooses only the required skills and approved sandbox capabilities.
- A generated catalogue entry cannot be promoted to manually audited or adopted without direct source/POC evidence.
- Boss receives read-only dossiers and does not automatically execute or copy upstream source code.


## SkillPack and future architecture references

- [Repository phase SkillPack](../skill-packs/phase-skill-pack.v1.json)
- [Append-only post-roadmap architecture extensions](POST_ROADMAP_ARCHITECTURE_EXTENSIONS_2027.md)
- [Central skill adoption and governance programme](https://github.com/Arhanpg/Skills.md-/blob/main/docs/SKILL_ADOPTION_AND_PHASE_EXTENSION_2026-12-31.md)

The SkillPack is a phase-selection overlay, not proof of runtime skill loading or callable capability readiness. Preserve the canonical phase numbering above.
