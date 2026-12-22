# amazon-science/pizza-semantic-parsing-dataset

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/pizza-semantic-parsing-dataset
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:54:31+00:00

## Project purpose

The PIZZA dataset continues the exploration of task-oriented parsing by introducing a new dataset for parsing pizza and drink orders, whose semantics cannot be captured by flat slots and intents.

## Why this project is used

The PIZZA dataset continues the exploration of task-oriented parsing by introducing a new dataset for parsing pizza and drink orders, whose semantics cannot be captured by flat slots and intents.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: utils/__init__.py, utils/entity_resolution.py, utils/express_utils.py, utils/semantic_matchers.py

## Setup and usage

- Getting Started: The repo structure is as follows:
- Getting Started: | |_____ PIZZA_train_unshuffled.json.zip # a zipped version of the training data. Shuffle before use.
- Getting Started: | |_____ PIZZA_train.10_percent.json.zip # a random subset representing 10% of training data
- Getting Started: | |_____ PIZZA_dev.json # the dev portion of the data
- Getting Started: | |_____ PIZZA_test.json # the test portion of the data
- Getting Started: | |_____ entity_resolution.py # entity resolution script
- Getting Started: | |_____ express_utils.py # utilities
- Getting Started: | |_____ semantic_matchers.py # metric functions

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/pizza-semantic-parsing-dataset/blob/main/README.md
- README SHA: 62f186bc307b4a6490e78ce4ce60ceb2731619c6
- Manifests: none
- Sampled source files: utils/__init__.py, utils/entity_resolution.py, utils/express_utils.py, utils/semantic_matchers.py
- Git tree state: captured
- Evidence fingerprint: 0ad61cf16adb3a6e1ca88e3dd200b8b6c984570792d90c942133840662bbfbdc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
