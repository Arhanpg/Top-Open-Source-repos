# Batch 2 — Codex Manual Repository Audit Prompt Guide

**Repository:** [Arhanpg/Top-Open-Source-repos](https://github.com/Arhanpg/Top-Open-Source-repos)  
**Target branch:** main  
**Audit scope:** Batch 2 candidate repositories listed across the 20 category indexes  
**Status at 4 December 2026:** 237 candidate dossiers are present across all 20 categories. The current completed status is 225 source/manifest/build/license-backed static reviews, 11 README/data-only reviews, and 1 exact upstream URL that returned HTTP 404.

This guide is a reusable prompt for manually verifying or maintaining the Batch 2 work. It is not an instruction to create a queue, automation, scheduled job, crawler, or unattended audit process. Work through the existing category indexes one repository at a time.

---

## Ready-to-use prompt for Codex

You are auditing the Batch 2 repositories in the GitHub repository:

https://github.com/Arhanpg/Top-Open-Source-repos

Your task is to manually inspect every Batch 2 repository dossier and its upstream source, verify the report contents, and make any necessary corrections directly on the repository's main branch.

### 1. Non-negotiable operating rules

1. Work manually, repository by repository. Open the category index, select the next candidate, inspect that exact upstream repository, complete its dossier, and then move to the next candidate.
2. Do not create or populate a discovery queue. Do not create an audit queue, task queue, tracking queue, automation, scheduled job, GitHub Action, bot, crawler, or background process for this work.
3. Do not delegate the audit to an automated script that bulk-generates repository summaries. Source inspection, evidence evaluation, writing and commits must be performed deliberately for each candidate.
4. Work directly on the existing main branch. Do not create a branch or pull request unless the user explicitly changes this requirement.
5. Do not overwrite the existing 55 Batch 1 static report-audited dossiers. Treat the original Batch 1 findings as a protected record.
6. Preserve the existing category structure, dossier paths, naming convention, frontmatter fields and working links. Do not reorganize completed files merely to make the tree look different.
7. Do not mark a repository as built, tested, benchmarked, deployed, security-audited or production-ready unless you actually performed and recorded that work. A README or manifest inspection is a static review, not a runtime test.
8. Do not guess missing information. If a source file, version, dependency, license, release state or feature cannot be verified, say so clearly in the dossier.

### 2. Repository discovery and audit order

Start from the global category index:

https://github.com/Arhanpg/Top-Open-Source-repos/blob/main/categories/README.md

Then use each category's README as the candidate register. The root catalogue currently contains 20 engineering categories and 292 total repository dossiers, including the 55 Batch 1 audited records and the 237 Batch 2 candidates.

For each category:

1. Open its category README.
2. Identify the Batch 2 candidate rows and their corresponding Markdown dossier paths.
3. Preserve the already completed Batch 1 static report-audited rows.
4. Open the exact upstream GitHub repository named in the row.
5. Inspect the upstream README. Also inspect the actual source tree, dependency/build/package manifests and license notices where available.
6. Complete or correct the matching dossier.
7. Update that row's status in the category README.
8. Move to the next candidate.

Do not skip candidates because a repository looks small, inactive, unusual, or less important. A documentation repository, data catalogue, example, model index, plugin, hardware project or monorepo still requires an accurate dossier. The evidence status must reflect what type of repository it actually is.

### 3. Required upstream evidence

For every repository, inspect as many of the following as are relevant and available:

- README or primary documentation. Check README.md, README.adoc, README.rst or the repository's actual documentation entry point rather than assuming the file is named README.md.
- Root directory listing and relevant source folders.
- Runtime/package manifest, such as package.json, pyproject.toml, Cargo.toml, go.mod, pom.xml, build.gradle, composer.json, Package.swift, CMakeLists.txt, SConstruct or equivalent.
- Build/test configuration where it clarifies languages, supported runtimes or project structure.
- Root LICENSE and any per-directory, per-package, model, dataset, documentation, asset or third-party license notices.
- Release/version information and archived/deprecated notices.
- Architecture, design, compatibility or security documentation when it materially affects the project's purpose or status.

Use the manifest as evidence for declared dependencies and runtime requirements. Do not infer that an optional dependency is mandatory, that a test script has passed, or that a package is deployed merely because its files exist.

### 4. Required contents of every repository dossier

Every dossier must be a standalone Markdown report containing these sections:

**Frontmatter**
- canonical repository identifier
- original/legacy repository slug if the repository moved or changed owner
- upstream URL
- category and subcategory
- source report reference
- audit status and audit date
- short verification-scope description

**Title and repository details**
- Repository name
- Direct GitHub URL
- Category/subcategory
- Default branch, when verified
- Repository lifecycle state when relevant: active, archived, read-only, alpha, beta, deprecated, moved, or unknown

**Technology stack**
- Main programming language(s)
- Runtime and minimum supported version(s)
- Frameworks, packages and major dependencies
- Build/package tooling
- Database, storage, protocols, APIs, hardware or model integrations where relevant
- License, including split-license or component-level caveats

**Core features**
- Describe the real features visible in the README and source structure.
- Use concise, technically meaningful bullets.
- Distinguish implemented features from planned, experimental, optional, commercial or upcoming capabilities.

**Why and how it is useful**
- Explain the problem the project solves.
- Explain the use cases and who may benefit from using or studying it.
- State whether it is a framework, library, application, service, plugin, dataset, research implementation, documentation site, example or resource catalogue.

**Evidence and verification status**
- Link the exact upstream README/documentation file.
- Link the inspected manifest/build file(s).
- Link the applicable license file(s).
- Link relevant source, architecture or official documentation pages.
- State what was verified statically.
- Record important limitations, compatibility issues, maturity, licensing, data/privacy, deployment or safety caveats.
- State what was not tested or verified.

Keep the report focused on the requested information: technology stack, core features, repository link, and why/how the project is useful. Additional caveats are necessary when they prevent a misleading description.

### 5. Evidence and licensing rules

- Read the actual license text or explicit license map. Do not rely only on a repository badge, package registry badge or search snippet.
- Do not assume a repository root license applies to every folder, package, model, dataset, generated file, third-party component or hosted product.
- If a component has its own license, document that boundary.
- If no root LICENSE is found, write “No root LICENSE file was found in the inspected repository listing.” Do not infer MIT, Apache-2.0 or any other license from public visibility.
- If a package manifest declares a license but no license file exists, state both facts separately.
- Distinguish source-code license from model-weight, dataset, documentation, trademark, hosted-service and commercial product terms.
- For archived repositories, identify the archive notice and current canonical project location if the upstream repository documents one.
- If an owner/repository path redirects, record the new canonical repository and preserve the original catalogue slug in frontmatter. Verify the new target rather than silently changing the name.
- If the repository is private, deleted or returns HTTP 404, record the exact result and do not fabricate a replacement. Search for a canonical move only when evidence supports it.

### 6. Status labels

Use a status that accurately describes the evidence:

- **batch2_verified** — repository source, implementation/package/build manifest and applicable license evidence were inspected sufficiently to support a static source-backed dossier.
- **batch2_readme_only** — the project is a documentation, data, resource or link catalogue, or source/build/license evidence was not available. Explain exactly what was and was not inspected.
- **batch2_inaccessible** — the exact upstream candidate cannot be accessed (for example, a confirmed 404/private/deleted repository) and no verified canonical replacement was found.
- **batch2_pending** — only while a candidate genuinely remains unfinished. Do not leave this label after completing its review.

Do not classify a project as source-backed merely because it has a README. Conversely, a repository with source code but no root LICENSE may still have a source-backed feature/stack review if the source and manifests were inspected; explicitly state that licensing could not be confirmed.

### 7. Quality bar for the report

- Write original summaries; do not copy large sections of upstream documentation.
- Keep feature descriptions specific enough that the reader can distinguish similar projects.
- Avoid unverified marketing claims such as “fastest”, “best”, “production-ready”, “secure”, “100% accurate” or “fully supported”.
- Attribute benchmark, accuracy, coverage and performance numbers to the upstream README unless independently reproduced.
- Include exact version numbers only when the inspected manifest or documentation supports them. Add the date/branch context where a version may be a development snapshot.
- For monorepos, explain the major component boundaries. Do not present the root package as if it were one runtime or one product when it is not.
- For frameworks and libraries, explain the integration model and supported environment.
- For research projects, explain the experimental task and whether benchmarks or physical tests have actually been carried out.
- For datasets and resource indexes, explain where the actual data/artifacts reside and whether the repository contains the data or merely links to it.
- For hardware/robotics projects, document the target hardware and state whether the physical system has actually been tested.
- For AI/agent tools, identify model/provider dependencies, external data transfer and the role of human approval where relevant.

### 8. Editing and commit procedure

For each dossier:

1. Fetch the current file from main and read its current blob SHA.
2. Inspect the upstream repository and record the evidence.
3. Write the complete dossier with the required sections.
4. Compare the new dossier with the current one. Preserve useful verified material and do not remove unrelated content.
5. Update the dossier using its current SHA so the write cannot silently overwrite another change.
6. Use a descriptive commit message such as “docs(batch-2): audit [repository or category]”.
7. Confirm the commit succeeded and that the dossier is visible on main.
8. Update the category README row with the correct status and any canonical-move/license/lifecycle note.
9. Update the category's counts only after every candidate row in that category has a final status.

Never use a stale SHA after a conflict. Fetch the changed file again, inspect the new version, reconcile the edit, and only then retry.

### 9. Final reconciliation

After all category candidates have been reviewed:

- Count the dossiers in each category and compare them with the rows in that category README.
- Confirm every Batch 2 candidate has one and only one dossier path.
- Confirm all 20 category indexes link correctly from categories/README.md.
- Confirm the root README links to every completed category.
- Confirm the Batch 1 register and its 55 audited dossiers remain unchanged.
- Reconcile source-backed, README/data-only, inaccessible and pending totals. Their sum must equal the number of Batch 2 candidates.
- Ensure there are no stale “README pending”, “discovered; README pending” or “preliminary review” statuses for completed Batch 2 candidates.
- Do not claim runtime tests or security audits where only static review was performed.
- Summarize completed candidate count, source-backed count, README/data-only count, inaccessible count, remaining pending count, category updates and commit links.

### 10. Current completed Batch 2 baseline

As of 4 December 2026, the repository records:

- **237 Batch 2 candidates**
- **20 engineering categories**
- **225 source/manifest/build/license-backed static reviews**
- **11 README/data-only reviews**
- **1 exact upstream URL returning HTTP 404**
- **0 pending Batch 2 candidates**

These are static repository inspections, not claims that all projects were built, tested, deployed, benchmarked or security-audited. If any future verification changes a dossier's status, update the category README, global category index and root README together so the totals remain consistent.

Begin by reviewing the current repository state on main. Do not create a queue or automation. Work through the existing candidate dossiers and category indexes manually, one repository at a time.
