# NVIDIA/SkillEvaluator

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/SkillEvaluator
- Default branch inspected: main
- Repository ID: 1278676884
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Confidence: high for tier separation and selected local sandbox behavior; no skill-evaluation efficacy test.
- Manual review date: 2026-12-18

## Project purpose

SkillEvaluator validates AI-agent skills and plugins, checks compatibility with agent harnesses, scans for quality and security problems, detects semantic overlap and can compare agent task performance with and without a selected skill.

## Core features

- Tiered analysis: static validation and code-risk checks at the base tier, with optional higher tiers for semantic and live-agent evaluation.
- Skill manifest/schema, version, licence, PII, Unicode and script checks.
- Security scanning, compatibility checks, semantic overlap and generated evaluation datasets.
- CLI and reusable GitHub Actions/GitLab CI templates for users who choose to integrate them.

## Technology and architecture

- Python CLI; the inspected pyproject requires Python >=3.12,<3.15 and declares Apache-2.0.
- Base installation is intentionally static-validation capable and avoids bringing in Harbor or LLM clients; those are behind optional extras.
- The reviewed local sandbox module uses Bubblewrap on Linux and Seatbelt on macOS.
- The code documents sandbox modes: require (default and fail-closed if no kernel backend is usable), prefer (degrades to advisory-only guardrails with a warning) and off (trusted mode that skips backend probing).
- Linux Bubblewrap provides namespace isolation, read-only system view and run-directory-only writes; network is isolated when air-gapped but shared for model egress.
- macOS Seatbelt is described as a semi-trusted backend: it lacks a PID namespace and cannot guarantee cleanup of detached descendants.

## Security and operational caveats

- Do not set prefer or off for untrusted skill execution if kernel-enforced isolation is a requirement; they deliberately weaken the sandbox guarantee.
- The source explicitly does not use RLIMIT_AS or RLIMIT_NPROC as per-sandbox caps for compatibility/reliability reasons. Use container/cgroup-level resource controls for stronger process/memory containment.
- Model-egress network access can remain available in configured modes; apply least-privilege egress and secret handling outside the sandbox too.
- CI templates are optional integration artefacts in the repository. This review did not execute them or trigger any GitHub Actions.
- No confirmed vulnerability was established by the selected static review.

## Evidence

- [README](https://github.com/NVIDIA/SkillEvaluator/blob/main/README.md)
- [Apache-2.0 LICENSE](https://github.com/NVIDIA/SkillEvaluator/blob/main/LICENSE)
- [SECURITY.md](https://github.com/NVIDIA/SkillEvaluator/blob/main/SECURITY.md)
- [pyproject.toml](https://github.com/NVIDIA/SkillEvaluator/blob/main/pyproject.toml)
- [Local sandbox implementation](https://github.com/NVIDIA/SkillEvaluator/blob/main/src/skillevaluator/tier3/harbor/local_sandbox.py)

## Review boundary

Manual static review of README, package metadata, security policy and local sandbox implementation. No SkillEvaluator install, skill scan, Harbor run, agent harness execution, sandbox escape attempt or security test was performed. No CI or GitHub Actions were run.
