---
repository: semgrep/semgrep
url: https://github.com/semgrep/semgrep
category: cybersecurity-defensive-security
subcategory: static-analysis
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, dune-project and LGPL-2.1 LICENSE inspected
---

# semgrep/semgrep

**GitHub:** [https://github.com/semgrep/semgrep](https://github.com/semgrep/semgrep)  
**Category:** Cybersecurity and defensive security / static application security testing  
**Default branch:** `develop`  
**Audit status:** Manual static review of the semantic code-search approach, language support, build configuration and license. No target codebase or custom Semgrep rule was scanned.

## Technology stack

- **Core implementation:** OCaml with Dune/opam build configuration.
- **CLI distribution:** Python package/binary distribution, Homebrew, Docker and release binaries are documented.
- **Analysis model:** Syntax-aware pattern matching over code structure; `dune-project` describes AST-level pattern matching that can also use semantic information such as types and control flow.
- **Language support:** README advertises 30+ languages, with language parsers and rules maintained in the repository and ecosystem.
- **Use locations:** Local CLI, IDE, pre-commit and CI/CD workflows.
- **License:** GNU Lesser General Public License 2.1 (LGPL-2.1-only) for the core Semgrep package.

## Core features

- Performs static code analysis to find patterns associated with bugs, security weaknesses and coding-standard violations.
- Uses declarative rules that resemble source code rather than requiring users to write regular expressions for every pattern.
- Supports custom rules and community rule collections.
- Integrates into local development, editors, pre-commit and CI pipelines.
- README distinguishes the Community Edition from the commercial Semgrep AppSec Platform, which adds additional cross-file/cross-function data-flow analysis, SAST/SCA/secrets capabilities and AI-assisted finding triage.

## Why and how it is useful

Semgrep is useful for applying repeatable static checks to application code and enforcing secure coding patterns in pull requests and CI. Its rule language makes it relatively approachable to extend with project-specific checks. The Community Edition and commercial AppSec Platform have different analysis capabilities, so feature expectations should be matched to the selected edition.

## Evidence and verification status

- [Upstream README](https://github.com/semgrep/semgrep/blob/develop/README.md)
- [Dune project/build metadata](https://github.com/semgrep/semgrep/blob/develop/dune-project)
- [LICENSE](https://github.com/semgrep/semgrep/blob/develop/LICENSE)
- [Language support documentation](https://semgrep.dev/docs/supported-languages)
- Verified: AST/semantic rule approach, stated language coverage, CLI/CI usage, edition distinction, Dune build definition and LGPL-2.1-only declaration.
- **Edition caveat:** The README explicitly warns that Community Edition has single-function/file analysis boundaries and recommends the AppSec Platform for broader security testing. Do not assume commercial cross-file/data-flow features are included in the open-source CLI.
- **License caveat:** The root license is LGPL-2.1. Review the license and third-party component notices when distributing modified binaries or integrating Semgrep into another product.
- Not verified: rule effectiveness, language-specific coverage, false-positive/negative rates, AppSec Platform features, performance or result quality.
