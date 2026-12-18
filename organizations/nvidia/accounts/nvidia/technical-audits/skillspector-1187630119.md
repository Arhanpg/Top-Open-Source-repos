# NVIDIA/SkillSpector

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/SkillSpector
- Default branch inspected: main
- Repository ID: 1187630119
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Confidence: high for documented features and selected sandbox/resource-bound implementation; no security effectiveness claim.
- Manual review date: 2026-12-18

## Project purpose

SkillSpector is a security scanner for AI-agent skills and plugins. It reviews skills before installation, focusing on malicious instructions, tool overreach, prompt injection, data exfiltration, supply-chain and dependency risks.

## Core features

- Scans Git repositories, URLs, ZIP archives, local directories and individual files.
- README documents 71 patterns across 17 categories, including prompt injection, data exfiltration, privilege escalation, supply chain, dangerous code, tool misuse, MCP least privilege and tool poisoning.
- Combines fast static analysis with optional LLM semantic evaluation.
- Provides terminal, JSON, Markdown and SARIF output, risk scoring, vulnerability lookups and baseline-based suppression.

## Technology and architecture

- Python package with Python >=3.12,<3.16 in the inspected project manifest.
- Uses tree-sitter language parsers, YARA, Pydantic, HTTPX, YAML and optional LLM/framework integrations.
- A distinct disposable dependency-analysis worker uses a Linux syscall allowlist. The reviewed module describes denying filesystem access, networking, process creation and execution after trusted imports, and raises an error on unsupported platform/architecture rather than silently proceeding without its intended confinement.
- The resource-bound guide describes ceilings for bundle discovery, file materialization, nested artifacts, parser/decoder work, reports and analysis inputs. When a ceiling is reached, the scanner records a limitation/partial-analysis state rather than treating unexamined content as clean.

## Security observations and caveats

- The isolated dependency worker and resource limits are meaningful defense-in-depth features for untrusted skill packages.
- The worker-specific seccomp controls are Linux-specific; do not assume equivalent OS-level confinement across every host just because the main CLI runs.
- Scanner output is evidence about inspected inputs and enabled rules. A low score or no finding does not prove a skill is safe, especially when formats or behaviors are unsupported, dynamically loaded, or outside scanned files.
- Optional LLM analysis, live OSV lookups and third-party package retrieval create separate dependency, availability and data-handling considerations.
- Pin scanner versions, preserve reports, and gate installation on both result severity and completeness/limitations.
- No confirmed vulnerability in SkillSpector was established by this static review.

## Evidence

- [README](https://github.com/NVIDIA/SkillSpector/blob/main/README.md)
- [Apache-2.0 LICENSE](https://github.com/NVIDIA/SkillSpector/blob/main/LICENSE)
- [SECURITY.md](https://github.com/NVIDIA/SkillSpector/blob/main/SECURITY.md)
- [pyproject.toml](https://github.com/NVIDIA/SkillSpector/blob/main/pyproject.toml)
- [Dependency worker sandbox](https://github.com/NVIDIA/SkillSpector/blob/main/src/skillspector/dependency_sandbox.py)
- [Analysis resource bounds](https://github.com/NVIDIA/SkillSpector/blob/main/docs/ANALYSIS_RESOURCE_BOUNDS.md)

## Review boundary

Manual static review of the listed documentation, package manifest and two implementation/documentation files. No scanner install, sample skill scan, false-positive/negative evaluation, seccomp execution, OSV lookup, LLM call, build, fuzzing or penetration test was performed.
