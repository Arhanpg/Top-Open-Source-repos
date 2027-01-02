# Top-Open-Source-repos — post-roadmap architecture extensions (2027)

**Status:** PROPOSED, append-only architecture horizon.  
**Current canonical roadmap:** the repository's existing roadmap and `docs/INDEPENDENT_EXECUTION_PLAN_2026-12-31.md`.  
**Current programme scope:** Open-source discovery, audit dossiers and technical adoption evidence.

## 1. Preservation rule

Do not renumber, delete, reorder or silently redefine any existing phase. The additions below are proposed after the current canonical phase sequence (ending at Phase 6 where numbered) and must be approved as the next roadmap increment before implementation. They do not mark any phase complete. Existing architecture decisions remain binding unless changed through a new ADR with evidence and owner approval.

The companion `skill-packs/phase-skill-pack.v1.json` is a workflow overlay. Its `PHASE_AUDIT`, `PHASE_DESIGN`, `PHASE_IMPLEMENTATION`, `PHASE_VERIFICATION`, `PHASE_RELEASE` and `BOSS_HANDOFF_READINESS` identifiers are lifecycle steps, not replacements for these numeric phases.

## 2. Proposed append-only horizon

### Phase 7 — Commit-pinned source snapshotter

Make each dossier traceable to exact repository commit, tree hash, file list, license evidence and capture date. Distinguish current HEAD from the revision actually audited.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive and negative tests, failure/recovery checks, exact commit and reproducible verification record.

### Phase 8 — License and policy lifecycle engine

Normalize license identifiers, notices, exceptions, dependency obligations and unresolved legal status. Escalate ambiguous or missing licensing instead of inferring permission.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive and negative tests, failure/recovery checks, exact commit and reproducible verification record.

### Phase 9 — Supply-chain and security evidence

Add reproducible dependency inventories, SBOM/provenance, vulnerability reachability, secret scanning, maintenance health and threat evidence with explicit unverified states.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive and negative tests, failure/recovery checks, exact commit and reproducible verification record.

### Phase 10 — Sandboxed proof-of-concept runner

Run selected builds/tests in isolated ephemeral environments with network/resource allowlists and captured logs. Preserve failures and do not equate a successful build with adoption approval.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive and negative tests, failure/recovery checks, exact commit and reproducible verification record.

### Phase 11 — Adoption scorecard and drift monitoring

Score evidence quality, buildability, security, license clarity, maintenance, fit and operating cost; refresh stale dossiers and record changed commits.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive and negative tests, failure/recovery checks, exact commit and reproducible verification record.

### Phase 12 — Research capability handoff

Expose a queryable read-only catalogue and dossier references to downstream research agents. Only promote a candidate after license, security and POC gates pass.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive and negative tests, failure/recovery checks, exact commit and reproducible verification record.

## 3. Execution protocol

For each proposed phase:
1. Audit the latest commit, canonical roadmap, source tree and actual test/runtime evidence.
2. Confirm prerequisites, phase scope, ownership and compatibility impact.
3. Load required skills from the local SkillPack and verify the exact SkillManifest version and owner path.
4. Design the change and acceptance matrix before implementation.
5. Implement in the repository's existing architecture; avoid adding a new service when a library, CLI, schema or worker is sufficient.
6. Run unit, integration, contract, negative, security/rights, cancellation/recovery and domain evaluation tests appropriate to the change.
7. Update status, architecture decisions, migration/rollback, runbooks and evidence.
8. Evaluate Boss readiness separately. A successful standalone phase does not imply `BOSS_READY`.

## 4. Release and stop conditions

A phase remains `PLANNED` until the owner approves it. It can become `PASS` only with the exact commit SHA, environment/toolchain, test commands, outputs and retained evidence. Stop on an unresolved authorization/rights issue, schema incompatibility, destructive migration without rollback, unbounded retry/resource use, missing approval, or a material regression.

**No automatic deployment, publication, spend, merge or destructive data action is authorized by this proposal.**

## 5. Relationship to ecosystem architecture

Use the shared SkillManifest and SkillPack definitions in [New-Architecture-](https://github.com/Arhanpg/New-Architecture-/tree/main/schemas/skills/v1), the shared domain contracts in [schemas/ecosystem/v1](https://github.com/Arhanpg/New-Architecture-/tree/main/schemas/ecosystem/v1), and the ecosystem adoption guide in [Skills.md-](https://github.com/Arhanpg/Skills.md-/blob/main/docs/SKILL_ADOPTION_AND_PHASE_EXTENSION_2026-12-31.md). Keep this repository's domain algorithms and data authoritative here; Boss only orchestrates the verified interface.



## 6. MoneyPrinterTurbo and Monid repository-evaluation extension (proposed)

Evaluate MoneyPrinterTurbo: provider registries, typed request schemas, async run/task managers, TTS/stock/video integrations, media renderer, artifact handling, security and tests. Evaluate Monid's public integration model: gateway/CLI/MCP, Discover/Inspect/Run, endpoint schemas, pricing, run lifecycle and provider-specific behavior. Exact extraction implementation is not assumed.

### Top-Open-Source phases 13–18 (append-only)
- **Phase 13:** Maintain architecture maps for media automation and social-data gateway repositories, including modules and dependency paths.
- **Phase 14:** Compare provider abstraction quality, runtime discovery, schema contracts, pricing metadata, async execution and normalization.
- **Phase 15:** Assess license, platform terms, privacy, security posture, credential handling, proxy/browser behavior only where documented, and dependency risk.
- **Phase 16:** Benchmark reproducible coverage and quality for Reddit/TikTok/YouTube public endpoint workflows and video render jobs without uncontrolled live spend.
- **Phase 17:** Publish adopt/adapt/do-not-adopt decisions with required attribution, compatibility and migration plan.
- **Phase 18:** Keep a versioned source catalogue with upstream commit, inspection date, endpoint/version changes and regression review.

Distinguish observed source facts from marketing claims and inference. No code transplant without license and dependency review.


## Top-Open-Source-repos phases 19–21 — adoption provenance and reproducible source review

### Phase 19 — Immutable source identity and archive provenance
For every reviewed repository record canonical owner/name, source URL, exact commit/tag or package release, inspection date, retrieved archive SHA-256, license files/notices, file inventory and whether the analysis used source code, documentation or generated metadata. Archive filename or branch name is not an immutable source revision. Do not claim a pinned commit when only a ZIP snapshot was provided.

### Phase 20 — Dependency, plugin and nested-license review
Extend repository dossiers to distinguish root license from per-directory/component licenses, fonts, images, models, datasets, vendored binaries, plugin scripts and transitive dependencies. Flag mixed-license or unknown-license packages for manual review. Separate adopt, adapt, reference-only and do-not-adopt decisions, with explicit redistribution and execution status.

### Phase 21 — Reproducible adoption decision and maintenance watch
Require a claim-to-file/source map, exact evidence line/path, test/benchmark status, compatibility matrix, known limitations, security review, maintenance signals and reviewer decision. Separate popularity/community stars from code quality, safety, support and fit. Revalidate source pins on new releases and mark stale findings rather than silently assuming they remain current.

These phases formalize the evidence standards for the catalogue; they do not automate code transplantation or imply source execution.
