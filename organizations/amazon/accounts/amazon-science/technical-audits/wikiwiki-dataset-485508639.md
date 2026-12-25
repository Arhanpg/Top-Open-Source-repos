# amazon-science/wikiwiki-dataset

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/wikiwiki-dataset
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:41:00+00:00

## Project purpose

WikiWiki dataset curates (mentions, entity_id, entity_type_id) triples from 10M wikipedia documents. WikiWiki contains ~2.2M entities comprising of 40K entity types referencing ~39M mentions across documents.

## Why this project is used

WikiWiki dataset curates (mentions, entity_id, entity_type_id) triples from 10M wikipedia documents. WikiWiki contains ~2.2M entities comprising of 40K entity types referencing ~39M mentions across documents.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: data/download_data.sh

## Setup and usage

- Getting Started: We will release the data in the following files:
- Getting Started: - train.jsonl : consists of all training instances used in our pretraining experiments
- Getting Started: - test_seen_entities.jsonl : our testset containing entities seen in training
- Getting Started: - test_unseen_entities.jsonl : our testset containing unseen entities & hence possibly unseen types, not seen in training.
- Getting Started: - glossary.tsv : glossary file where each line is has 3 columns (qid, name, natural language description from wikidata)
- Getting Started: Accessing the data : bash data/download_data.sh

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/wikiwiki-dataset/blob/main/README.md
- README SHA: c7418d664afab84bb6b24d6690b23616f267e0b5
- Manifests: none
- Sampled source files: data/download_data.sh
- Git tree state: captured
- Evidence fingerprint: a639de674b7a69c7df6919d76573be8f0b500d8567a581b280408cba79c66b23

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
