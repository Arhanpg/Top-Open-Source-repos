# amazon-science/tokenalign

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/tokenalign
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:41:13+00:00

## Project purpose

This repo releasing the code and benchmark datasets for paper "Token Alignment via Character Matching for Subword Completion" in ACL Findings 2024. In our paper, we noticed LLMs usually generate sub-optimal responses when their input prompts ending with partial tokens. The issues are generically associated to tokenization artifacts, and are especially important when applying LLMs in practical applications like code completions. This paper proposes a novel technique, namely token alignment, to well mitigate such issues. We optimized the inference efficiency with pre-built character trie and mask cache. We conducted extensive experiments on code completions and general NL tasks to validate the improvements of our proposed token alignment.

## Why this project is used

Token Alignment via Character Matching for Subword Completion (ACL Findings 2024)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Kotlin, Java, PHP, JavaScript, Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: evaluate_model.py, fewshot_prompting/java_fewshot_v1.java, fewshot_prompting/javascript_fewshot_v1.js, fewshot_prompting/kotlin_fewshot_v1.kt

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/tokenalign/blob/main/README.md
- README SHA: bacbae7644716c923674b348964eb83041425597
- Manifests: none
- Sampled source files: evaluate_model.py, fewshot_prompting/java_fewshot_v1.java, fewshot_prompting/javascript_fewshot_v1.js, fewshot_prompting/kotlin_fewshot_v1.kt
- Git tree state: captured
- Evidence fingerprint: 2817357fc81bc924644646c79ff272aac21ae8b3cc0c98cfcc911d9d70a2dbe5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
