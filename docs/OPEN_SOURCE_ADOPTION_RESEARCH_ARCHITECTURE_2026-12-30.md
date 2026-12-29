# Top-Open-Source-repos: architecture and adoption intelligence

**Status:** research methodology extension. Generated catalogue entries are leads, not verified adoption recommendations.

## 1. Purpose

Find public repositories that can improve the owner ecosystem's architecture, algorithms, tests, tool adapters or operations. Discover broadly; adopt selectively. The repository catalogue has generated coverage, not complete manual source review. Keep its own status counts and evidence levels truthful.

## 2. Five repository-evaluation approaches

| Candidate | Method | Strength | Failure mode |
|---|---|---|---|
| R1 metadata ranking | Stars, updates, language, tags and README | Cheap candidate discovery | Popularity is not correctness or maintainability |
| R2 dependency/security scanning | Manifests, CVEs, license scanners, SBOM and CI signals | Surface obvious operational risks | Automated scanners miss context and transitive model/data terms |
| R3 source architecture audit | Read entry points, control/data flow, state, concurrency, tests and failure handling | Real technical understanding | Costly; cannot fully infer runtime without executing |
| R4 reproducible POC | Run selected modules/tests on synthetic or authorized fixture data | Confirms specific behavior and performance | Environment-specific; must avoid unsafe execution |
| R5 adoption evidence dossier | Combine R2/R3/R4 with license, maintenance, threat model, alternatives and fit to target repo | Decision-ready and auditable | Requires explicit maintainer review |

**Target:** R5. R1/R2 are triage; R3/R4 determine whether a candidate is useful.

## 3. Standard source dossier

Record original URL, owner, repo, exact commit SHA, default branch, capture date, license file and SPDX, release date, supported runtime, dependencies, CI, security policy, maintainers, issue/PR activity, architecture boundaries, data flows, test types, benchmark methodology, known CVEs, contribution state and model/data licenses.

The repository's license may not cover datasets, fonts, weights, submodules or binaries. Verify every relevant artifact.

## 4. Technical inspection rubric

Inspect:
- project shape, packages, runtime and build instructions;
- public APIs/CLI and type/schema contracts;
- ownership of state, storage, cache, queues and background work;
- concurrency, cancellation, retries, idempotency and recovery;
- test quality, fixtures, adversarial/failure cases and CI;
- logging, telemetry, secret handling, authorization and sandbox;
- performance measurements and reproducibility;
- maintainability, governance and dependency health.

Use source-level findings with file/function references. Avoid equating file counts or LOC with maturity.

## 5. Clean-room adoption flow

1. Define an ecosystem problem and required behavior.
2. Search candidate repositories and identify exact source.
3. Check license, policy, security posture and dependencies.
4. Read relevant code/tests; distinguish documentation from implementation.
5. Create an isolated reproduction using synthetic/owned fixtures.
6. Compare with the existing baseline and alternative candidates.
7. Record adoption as adopt, adapt, trial, defer or reject with evidence.
8. Implement independently or comply with the upstream license and notices.
9. Pin version/commit and add regression tests.
10. Schedule source/maintenance/security re-review.

Never copy proprietary code, designs, prompt templates, assets or undocumented APIs. Do not install unknown repository code on the host. Sandbox tests and block network/secret access unless specifically needed and authorized.

## 6. Benchmark protocol

Same input, hardware, software versions and acceptance criteria. Measure functionality, output quality, p50/p95, memory, failure/recovery, security findings, developer setup time, dependency footprint and total maintenance cost. Keep raw output and scripts with the dossier. Stars, downloads and claims in README are not benchmark evidence.

## 7. Catalogue status semantics

- discovered: metadata only;
- source-inspected: actual relevant source read;
- license-checked: all in-scope files/artifacts checked;
- reproduced: exact behavior executed;
- benchmarked: comparative test run;
- adopted: owner-approved integration with tests;
- rejected/deferred: rationale preserved.

Never call a generated dossier "fully reviewed" without source-level evidence. The current catalogue itself reports many evidence-only/automatically generated entries; retain that distinction.
