# SAP/hana-my-thai-star-data-generator

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/hana-my-thai-star-data-generator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:54:00+00:00

## Project purpose

A data generator that creates sample data for the SAP HANA use-cases of the devonfw reference application (My Thai Star)

## Why this project is used

A data generator that creates sample data for the SAP HANA use-cases of the devonfw reference application (My Thai Star)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: hdbcli, plotly
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/address_generator.py, src/holiday.py, src/math_utils.py

## Setup and usage

- Installation: Use pip to install dependencies:
- Installation: $ pip install -r requirements.txt
- Usage: After you have installed and configured the generator you have to first generate the consolidated address data by running the address generator from the generator's root directory.
- Usage: $ python src/address_generator.py
- Usage: Then you can run the main generator from the generator's root directory.
- Usage: While the generator is running it will display progress information. The output of a successful generator run looks like the following:
- Usage: Dish 0: 100% inserted...
- Usage: Dish 1: 100% inserted...

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/hana-my-thai-star-data-generator/blob/master/README.md
- README SHA: a5090ed638fa7718df2a5f88c155c58b34401b8e
- Manifests: requirements.txt
- Sampled source files: src/main.py, src/address_generator.py, src/holiday.py, src/math_utils.py
- Git tree state: captured
- Evidence fingerprint: 3076f77b83ddd35aecb5340d62b7d301419918fa5af28b31c14a7901338f6079

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
