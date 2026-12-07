# amazon-science/StaminaBench

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/StaminaBench
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T15:54:59+00:00

## Project purpose

paper | data

## Why this project is used

paper | data

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: fastapi, litellm, numpy, omegaconf, openai, pandas, pydantic, pyyaml, requests, strands-agents, strands-ai-functions, tabulate, tqdm, uvicorn
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/staminabench/benchmarks/elevator_sim/engine/__main__.py, src/staminabench/benchmarks/factory_sim/engine/__main__.py, src/staminabench/benchmarks/kernel_sim/engine/__main__.py, src/staminabench/benchmarks/router_sim/engine/__main__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Known issues: llm.zip has two issues with generated tests that unfairly fail agents' code:
- Known issues: - In 2 scenarios, a test sends a float such as 2000.0 to an int field. This happens when a bound of the field is a float.
- Known issues: - In 1 scenario, an enum field has a minimum or maximum.
- Known issues: We believe these issues do not change the scores significantly. The generator is now fixed, so scenarios that you generate yourself do not have them.

## Evidence and provenance

- README: https://github.com/amazon-science/StaminaBench/blob/main/README.md
- README SHA: 5dbab142b35efe8c158d040c8544f99b051287b8
- Manifests: pyproject.toml
- Sampled source files: src/staminabench/benchmarks/elevator_sim/engine/__main__.py, src/staminabench/benchmarks/factory_sim/engine/__main__.py, src/staminabench/benchmarks/kernel_sim/engine/__main__.py, src/staminabench/benchmarks/router_sim/engine/__main__.py
- Git tree state: captured
- Evidence fingerprint: 3830bf48807403b79139c7d31ceba0e3bd6b86193aae0ed59aeb39433138ea66

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
