# NVIDIA/logits-processor-zoo

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/logits-processor-zoo
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T10:04:14+00:00

## Project purpose

Struggling to get LLMs to follow your instructions? LogitsProcessorZoo offers a zoo of tools to use LLMs for specific tasks, beyond just grammar enforcement!

## Why this project is used

A collection of LogitsProcessors to customize and enhance LLM behavior for specific tasks.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, torch, transformers, vllm
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: logits_processor_zoo/transformers/__init__.py, logits_processor_zoo/transformers/base.py, logits_processor_zoo/transformers/cite_prompt.py, logits_processor_zoo/transformers/generation_length.py

## Setup and usage

- Installation: pip install logits-processor-zoo
- Usage: from logits_processor_zoo.vllm import GenLengthLogitsProcessor, CiteFromPromptLogitsProcessor, ForceLastPhraseLogitsProcessor
- Usage: trust_remote_code=True,
- Usage: tokenizer = model.get_tokenizer()
- Usage: logits_processors = [
- Usage: CiteFromPromptLogitsProcessor(tokenizer, boost_factor=2.0),
- Usage: GenLengthLogitsProcessor(tokenizer, boost_factor=-0.2, p=1),
- Usage: ForceLastPhraseLogitsProcessor("\n\nReferences:\n", tokenizer)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/logits-processor-zoo/blob/main/README.md
- README SHA: 6e04154f02628e62d81dee827359dd57e84a4ae6
- Manifests: pyproject.toml
- Sampled source files: logits_processor_zoo/transformers/__init__.py, logits_processor_zoo/transformers/base.py, logits_processor_zoo/transformers/cite_prompt.py, logits_processor_zoo/transformers/generation_length.py
- Git tree state: captured
- Evidence fingerprint: 3e578e013b8a4412746e3e96f80062b5a000a8863983af728a77d5b99ca7d0ff

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
