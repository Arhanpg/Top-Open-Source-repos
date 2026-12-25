# amazon-science/when-thinking-fails-RLLM-if-evaluation

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/when-thinking-fails-RLLM-if-evaluation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:38:13+00:00

## Project purpose

🎉 **Our paper has been accepted to NeurIPS 2025 as a Spotlight paper (https://neurips.cc/virtual/2025/poster/115354)!**

## Why this project is used

🎉 **Our paper has been accepted to NeurIPS 2025 as a Spotlight paper (https://neurips.cc/virtual/2025/poster/115354)!**

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: openai, pandas, scikit-learn, torch, tqdm, transformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: attention_utils.py, ComplexBench/eval_all.sh, ComplexBench/evaluation/aggregation.py, ComplexBench/evaluation/con_rule.py

## Setup and usage

- Quickstart: 1. **Clone the repo**
- Quickstart: 2. **Install dependencies**
- Quickstart: pip install -r requirements.txt
- Quickstart: 3. **Generate CoT and non-CoT outputs**
- Quickstart: - Use reasoning_prompt_template() in templates.py to prompt LLMs on IFEval and ComplexBench instructions.
- Quickstart: 4. **Clean and parse responses**
- Quickstart: from utils import clean_think_responses
- Example usage:: responses = [...] # raw model generations

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/when-thinking-fails-RLLM-if-evaluation/blob/main/README.md
- README SHA: a4cc5c302907b30e33adbcab3e1048c956ea0076
- Manifests: requirements.txt
- Sampled source files: attention_utils.py, ComplexBench/eval_all.sh, ComplexBench/evaluation/aggregation.py, ComplexBench/evaluation/con_rule.py
- Git tree state: captured
- Evidence fingerprint: 9296d9dc70c3ddacbea11606daa0e8b6cbd5a2dc94b77fe719190410f50f64af

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
