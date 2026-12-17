# amazon-science/contrastive-controlled-mt

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/contrastive-controlled-mt
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:44:30+00:00

## Project purpose

The machine translation (MT) task is typically formulated as that of returning a single translation for an input segment. However, in many cases, multiple different translations are valid and the appropriate translation may depend on the intended target audience, characteristics of the speaker, or even the relationship between speakers. Specific problems arise when dealing with honorifics, particularly translating from English into languages with formality markers. For example, the sentence "Are you sure?" can be translated in German as "Sind Sie sich sicher?" (formal register) or "Bist du dir sicher?" (informal). Using wrong or inconsistent tone may be perceived as inappropriate or jarring for users of certain cultures and demographics. This work addresses the problem of learning to control target language attributes, in this case formality, from a small amount of labeled contrastive da

## Why this project is used

Code and data for the IWSLT 2022 shared task on Formality Control for SLT

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Ruby, JavaScript, NewLisp, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: IWSLT2022/scorer.py, IWSLT2022/submissions/formality-control_UMD/EN-JA/unconstrained/formality/blind-test/test.py, IWSLT2023/formality_classifier.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/contrastive-controlled-mt/blob/main/README.md
- README SHA: 4d61256dafe7b5f182b4a64522565d9eb4e8caa4
- Manifests: none
- Sampled source files: IWSLT2022/scorer.py, IWSLT2022/submissions/formality-control_UMD/EN-JA/unconstrained/formality/blind-test/test.py, IWSLT2023/formality_classifier.py
- Git tree state: captured
- Evidence fingerprint: 01d767247c0a423099f98779ccc442aa8781695d40bee055b1e331b4be834186

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
