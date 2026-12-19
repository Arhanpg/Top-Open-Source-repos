# amazon-science/listen-know-spell-dataset

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/listen-know-spell-dataset
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:16:44+00:00

## Project purpose

This dataset contains ~2M (paried audio-text) samples of data used in [1]. Speech utterances used in our experiments include data from Mozilla’s Common Voice [2] and TED-LIUM [3] datasets, as well as TTS data generated from Wikidata5M dataset[4]. We considered speech examples containing at least 1 pair of related entities for this dataset generation. We found that there is a dearth of such speech examples in public datasets. For instance, the TED-LIUM test set has less than 50 samples that mention a pair of related entities. We overcame this challenge by generating TTS data containing named entities using the publicly available Amazon Polly service [5]. First, we leveraged the open-sourced Wikidata5M dataset [4] that provides a semantically annotated text corpus of Wikipedia descriptions. We extracted ∼19M sentences by splitting the description paragraphs to obtain short utterances. We t

## Why this project is used

This dataset contains ~2M (paried audio-text) samples of data used in [1]. Speech utterances used in our experiments include data from Mozilla’s Common Voice [2] and TED-LIUM [3] datasets, as well as TTS data generated from Wikidata5M dataset[4]. We considered speech examples containing at least 1 pair of related entities for this dataset generation. We found that there is a dearth of such speech examples in public datasets. For instance, the TED-LIUM test set has less than 50 samples that mention a pair of related entities. We overcame this challenge by generating TTS data containing named entities using the publicly available Amazon Polly service [5]. First, we leveraged the open-sourced Wikidata5M dataset [4] that provides a semantically annotated text corpus of Wikipedia descriptions. We extracted ∼19M sentences by splitting the description paragraphs to obtain short utterances. We t

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/listen-know-spell-dataset/blob/main/README.md
- README SHA: 68a9046469238aa8385e710a2a2d96a26b90489d
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 7f075bb66b691777fb973dc7086a957cbe8acf3e780e2f0b8ee189d5491acc19

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
