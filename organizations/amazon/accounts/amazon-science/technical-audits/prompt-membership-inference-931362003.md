# amazon-science/prompt-membership-inference

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/prompt-membership-inference
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:19:19+00:00

## Project purpose

We introduce Prompt Detective, a method for verifying if a particular system prompt was used to produce generations by a language model. Prompt Detective works by comparing two groups of text generations based on their semantic embeddings, it performs a permutation test to assess the statistical significance of the difference between the mean embeddings of the two groups.

## Why this project is used

We introduce Prompt Detective, a method for verifying if a particular system prompt was used to produce generations by a language model. Prompt Detective works by comparing two groups of text generations based on their semantic embeddings, it performs a permutation test to assess the statistical significance of the difference between the mean embeddings of the two groups.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __init__.py, prompt_detective.py, setup.py

## Setup and usage

- Getting Started: To use Prompt Detective, install the package using pip. Make sure you use Python version 3.9.
- Getting Started: cd prompt-membership-inference
- Usage: Please, note that texts provided in group1 and group2 should be generated using similar task prompts
- Usage: and listed in the same order. For example, group1[i] and group2[i] should be generations in response to the same task prompt.
- Usage: When using multiple generations per task prompts, they should be grouped together, for example if using n generations per task prompts,
- Usage: group1[n*i: n*(i+1)] and group2[n*i: n*(i+1)] should be generations in response to the same task prompt.
- Usage: from prompt_detective import PromptDetective
- Usage: from datasets import Dataset

## Limitations and caveats

- Limitations: While Prompt Detective can accurately detect when two sets of generations come from different system prompts, there is
- Limitations: still a possibility of errors. Additionally, the Prompt Detective can conclude that two system prompts are similar only
- Limitations: when generations come from the same language model.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/prompt-membership-inference/blob/main/README.md
- README SHA: 9b7a70a039414f20506fb8f6cf3b0e90ef7810df
- Manifests: setup.py
- Sampled source files: __init__.py, prompt_detective.py, setup.py
- Git tree state: captured
- Evidence fingerprint: d649d0a4146ca3c1814fc5ae991f42a6d22bd709f98d959728f289415f17dbb1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
