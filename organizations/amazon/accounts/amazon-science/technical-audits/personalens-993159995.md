# amazon-science/PersonaLens

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/PersonaLens
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:07:43+00:00

## Project purpose

PersonaLens is a comprehensive benchmark designed to evaluate how well AI assistants can personalize their responses while completing tasks. Unlike existing benchmarks that focus on chit-chat, non-conversational tasks, or narrow domains, PersonaLens captures the complexities of personalized task-oriented assistance through rich user profiles, diverse tasks, and an innovative multi-agent evaluation framework.

## Why this project is used

Code repository for PersonaLens paper (ACL 2025).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, botocore, diskcache
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/evaluate_dialogue.py, src/generate_dialogue.py, src/generate_dialogue_md.py, evaluate_dialogue.sh

## Setup and usage

- Installation: Ensure you have Python 3.11+ installed. Install dependencies using:
- Installation: pip install -r requirements.txt
- Installation: You also need to use Amazon Bedrock in order to run the code. Please refer to the Amazon Bedrock documentation for setup instructions. And please make sure you have the necessary permissions to access the models used in this benchmark.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/PersonaLens/blob/main/README.md
- README SHA: 079b9b0e5758260f6c2092e181dc2e89e03fa9e5
- Manifests: requirements.txt
- Sampled source files: src/evaluate_dialogue.py, src/generate_dialogue.py, src/generate_dialogue_md.py, evaluate_dialogue.sh
- Git tree state: captured
- Evidence fingerprint: 1d0603b9e462fd3e69f9d166bb306ab6e8362bf82c391c11fae011a92c6df10f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
