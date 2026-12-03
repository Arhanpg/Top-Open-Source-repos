---
repository: meta-llama/purplellama
url: https://github.com/meta-llama/PurpleLlama
category: cybersecurity-defensive-security
subcategory: ai-safety
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, CybersecurityBenchmarks README/license and component-level license table inspected
---

# meta-llama/purplellama

**GitHub:** [https://github.com/meta-llama/PurpleLlama](https://github.com/meta-llama/PurpleLlama)  
**Category:** Cybersecurity and defensive security / generative-AI safety and security evaluations  
**Default branch:** `main`  
**Audit status:** Manual static review of the umbrella project, CyberSecEval benchmark documentation and component license boundaries. No benchmark harness or safeguard model was executed.

## Technology stack

- **Project type:** Umbrella repository for tools and evaluations intended to support responsible development with generative-AI models.
- **Benchmark tooling:** `CybersecurityBenchmarks` includes Python-based evaluation workflows for model security and defensive capabilities.
- **Safeguards:** Repository includes Llama Guard and Prompt Guard model/code components, alongside related evaluation assets.
- **Evaluation scope:** README describes tests for cybersecurity risk, secure code generation, false-refusal behavior and defensive capabilities.
- **License:** Component-specific. CybersecurityBenchmarks has an MIT LICENSE; safeguard/model components use the corresponding Llama Community Licenses listed in the root README. The root LICENSE is the Llama 3.2 Community License, not a blanket MIT license for every folder.

## Core features

- Provides CyberSecEval benchmarks for evaluating cybersecurity risks and defensive performance of LLM systems.
- Includes tests for model behavior around security-related prompts, secure code generation and false refusal.
- CyberSecEval 4 adds CyberSOCEval evaluations for malware-analysis and threat-intelligence reasoning, plus AutoPatchBench for security-fix capability, as described by the benchmark README.
- Includes safeguard components such as Llama Guard and Prompt Guard, with model-specific usage/license terms.
- Links papers, model releases and implementation material for evaluation and safeguard workflows.

## Why and how it is useful

Purple Llama is useful as a collection of AI safety and cybersecurity evaluation components rather than one end-user security product. It can help teams assess model behavior, compare safeguards and explore how defensive controls fit into generative-AI applications. Benchmark results must be interpreted against the tested model version, prompt set and evaluation protocol.

## Evidence and verification status

- [Upstream README](https://github.com/meta-llama/PurpleLlama/blob/main/README.md)
- [CybersecurityBenchmarks README](https://github.com/meta-llama/PurpleLlama/blob/main/CybersecurityBenchmarks/README.md)
- [CybersecurityBenchmarks MIT license](https://github.com/meta-llama/PurpleLlama/blob/main/CybersecurityBenchmarks/LICENSE)
- [Root Llama 3.2 Community License](https://github.com/meta-llama/PurpleLlama/blob/main/LICENSE)
- Verified: project purpose, named safeguard components, CyberSecEval 4 benchmark areas and explicit component-level licensing table.
- **Critical license caveat:** The README states that evaluations/benchmarks are MIT, while Llama Guard and other model safeguards use different Llama Community Licenses. Review the license for the exact component and checkpoint you intend to use; do not apply the root Llama license to the MIT benchmark folder or vice versa.
- **Benchmark caveat:** The README describes what the evaluations measure. Results and comparative claims depend on model, prompt, environment and benchmark version; this audit did not reproduce them.
- Not verified: benchmark execution, model downloads, safety efficacy, model rankings, deployment compatibility or the behavior of any safeguard in a production application.
