---
repository: semgrep/semgrep
url: https://github.com/semgrep/semgrep
category: cybersecurity-defensive-security
subcategory: static-analysis
source_report: Batch 1 discovery queue
audit_status: preliminary_readme_review
---
# semgrep/semgrep

**Repository:** [semgrep/semgrep](https://github.com/semgrep/semgrep)  
**Category:** cybersecurity-defensive-security / static-analysis  
**Dossier status:** Preliminary README review only.

## What it does
 Code scanning at ludicrous speed. Semgrep is a fast, open-source, static analysis tool that searches code, finds bugs, and enforces secure guardrails and coding standards. Semgrep [supports 30+ languages](#language-support) and can run in an IDE, as a pre-commit check, and as part of CI/CD workflows. Semgrep is semantic grep for code. While running `grep "2"` would only match the exact string _2_, Semgrep would [match `x = 1; y = x + 1` when searching for _2_](https://semgrep.dev/playground/s/5rKgj). Semgrep rules look like the code you already write; no abstract syntax trees, regex wrestling, or painful DSLs. Note that in security contexts, Semgrep Community Edition will miss many true positives as it can only analyze code within the boundaries of a single function or file. If you want to use Semgrep for security purposes (**SAST**, **SCA**, or **secrets scanning**), the Semgrep AppSec

## Core features
- **Language support** — README section; details require implementation-level verification.
- **Getting started 🚀** — README section; details require implementation-level verification.
- **Option 1: Getting started from the Semgrep Appsec Platform (Recommended)** — README section; details require implementation-level verification.
- **Notes:** — README section; details require implementation-level verification.
- **Option 2: Getting started from the CLI** — README section; details require implementation-level verification.
- **Semgrep Ecosystem** — README section; details require implementation-level verification.
- **Semgrep Rules** — README section; details require implementation-level verification.
- **Extensions** — README section; details require implementation-level verification.
- **Documentation** — README section; details require implementation-level verification.
- **Metrics** — README section; details require implementation-level verification.
- **More** — README section; details require implementation-level verification.
- **Upgrading** — README section; details require implementation-level verification.
- **Using pipx** — README section; details require implementation-level verification.
- **Using uv tool command** — README section; details require implementation-level verification.
- **Using Homebrew** — README section; details require implementation-level verification.

## Technology stack
- Technologies/frameworks mentioned by README: Python, Go, Rust, TypeScript, JavaScript, Java, C++, C, Semgrep, Docker, AI, MCP, Guardrails.
- README keyword matches only; confirm direct dependencies and runtime use from manifests and source.

## Why / how it is useful
Potentially useful for defensive security, application assurance, AI red-teaming or software supply-chain protection. Test only within authorized systems and verify rule coverage and false-positive handling before operational use.

## Evidence
- [Upstream README](https://github.com/semgrep/semgrep/blob/HEAD/README.md)
- README length: 20552 characters
- Headings sampled: Language support; Getting started 🚀; Option 1: Getting started from the Semgrep Appsec Platform (Recommended); Notes:; Option 2: Getting started from the CLI; Semgrep Ecosystem; Semgrep Rules; Extensions; Documentation; Metrics

## Verification limits
No scanners were run. No rules, signatures, vulnerabilities, source files, CI pipelines, test results or license terms were independently validated in this preliminary record.
