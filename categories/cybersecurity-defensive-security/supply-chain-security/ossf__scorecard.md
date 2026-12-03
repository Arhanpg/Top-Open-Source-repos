---
repository: ossf/scorecard
url: https://github.com/ossf/scorecard
category: cybersecurity-defensive-security
subcategory: supply-chain-security
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, go.mod, Apache-2.0 LICENSE and check catalog inspected
---

# ossf/scorecard

**GitHub:** [https://github.com/ossf/scorecard](https://github.com/ossf/scorecard)  
**Category:** Cybersecurity and defensive security / open-source project security posture  
**Default branch:** `main`  
**Audit status:** Manual static review of the scoring model, check catalogue, CLI/API/Action integrations and license. No repository was scored.

## Technology stack

- **Language/runtime:** Go 1.27.4.
- **CLI:** Go command-line tool exposed through release binaries and repository tooling.
- **Integrations:** GitHub Action, REST API, public score data, badges and an MCP server are described by the README.
- **Checks:** Modular checkers evaluate repository practices and supply-chain signals.
- **License:** Apache-2.0.

## Core features

- Runs automated checks on open-source repositories and assigns a score from 0–10 for each check.
- Evaluates security-relevant practices such as branch protection, dangerous workflow permissions, code review, dependency updates, signed releases, token permissions and other project signals.
- Can run as a CLI, GitHub Action or through the Scorecard API.
- Publishes public Scorecard data and badges for projects.
- Includes a detailed check catalogue with scoring criteria, risk descriptions and remediation guidance.
- README also lists an MCP server interface for agent-assisted queries.

## Why and how it is useful

OpenSSF Scorecard is useful for assessing observable security-maintenance practices of open-source dependencies and repositories. It helps consumers identify weaker supply-chain practices and helps maintainers prioritize improvements. It is not a vulnerability scanner and does not prove that a repository or release is secure.

## Evidence and verification status

- [Upstream README](https://github.com/ossf/scorecard/blob/main/README.md)
- [Go module](https://github.com/ossf/scorecard/blob/main/go.mod)
- [LICENSE](https://github.com/ossf/scorecard/blob/main/LICENSE)
- [Check catalogue](https://github.com/ossf/scorecard/blob/main/docs/checks.md)
- Verified: Go version, 0–10 score scale, CLI/Action/API/MCP interfaces, check documentation and Apache-2.0 license.
- **Interpretation caveat:** Scores are heuristic signals based on observable repository practices. A high score is not a penetration test, code audit, proof of non-malicious behavior or guarantee that a release is safe.
- **Coverage caveat:** Some checks depend on public forge metadata and repository visibility. Private or non-GitHub projects may yield incomplete/limited results.
- Not verified: any project's current score, check coverage, API response accuracy, false-positive/negative rates or predictive value for compromise.
