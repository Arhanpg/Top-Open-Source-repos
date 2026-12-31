# Ecosystem integration alignment — 30 December 2026

This repository is a discovery and technical-evidence index, not a certificate that a repository is safe, commercial-ready, fully audited or suitable to adopt.

## Research workflow

For each candidate repository:
1. Record canonical URL, owner, repository ID, branch, commit SHA and capture time.
2. Inspect README, license, contribution rules, security policy, release activity, issue history and build/test manifests.
3. Inspect actual source and tests for patterns being recommended; star counts and marketing claims are not evidence of quality.
4. Record provenance, exact path/line references, source revision, reviewer and uncertainty.
5. Run only authorized source through an isolated sandbox with no secrets, restricted network and resource limits.
6. Produce a pattern dossier that states what was adopted, rejected or left unverified and why.

## Adoption criteria

Score candidates on tested functionality, maintainer responsiveness, license compatibility, security posture, documentation, dependency health, observability, interoperability, maintenance burden and fit to our workload. A strong score is a hypothesis ranking; it is not an automatic dependency approval.

## License and supply-chain controls

Parse SPDX identifiers and preserve license files. Review transitive dependencies, model weights, training data, fonts, music, media and generated assets separately. Do not classify a project as commercially safe using repository-level SPDX alone. Block code or weights with incompatible terms from commercial artifacts pending legal review. Record exact version/commit and checksums.

## Secure execution

Repository READMEs, code comments, issues and build scripts are untrusted. Never run third-party postinstall/build scripts on a privileged workstation. Use ephemeral containers or microVMs, deny-by-default network egress, CPU/RAM/time limits, read-only source mounts and artifact review. Secrets are injected only into trusted environments.

## Integration

- New-Architecture- receives evidence dossiers and reusable architecture patterns.
- ReverseLens receives authorized software-analysis targets.
- Skills.md- receives reusable operating procedures after validation.
- Boss-Agent receives capability metadata only, not arbitrary third-party MCP tools.
- BUSINESS- receives potential commercial product patterns and license risk.

## Evaluation

Track candidate-to-adopt ratio, false-positive recommendations, dependency vulnerabilities, build reproducibility, license review completion and time to reproduce a reported capability.

## Status

This is a governance proposal; it does not mark all indexed repositories or dossiers as manually reviewed.


## Independent phase execution

The repository-specific implementation sequence, upstream/downstream dependencies, standalone release gate and Boss handoff criteria are maintained in [Independent Execution Plan](INDEPENDENT_EXECUTION_PLAN_2026-12-31.md). This plan supplements the existing architecture alignment and does not mark any phase complete.
