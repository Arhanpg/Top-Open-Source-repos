# amazon-science/resource-constrained-naturalized-semantic-parsing

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/resource-constrained-naturalized-semantic-parsing
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:37:24+00:00

## Project purpose

This repository is released as part of our paper Training Naturalized Semantic Parsers with Very Little Data

## Why this project is used

This repository is made public for reproducibility of our recent work on Training Naturalized Semantic Parsers with Very Little Data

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

- Getting Started: For the Pizza dataset and each of the eight domains of the Overnight dataset, there are five subfolders containing files for different tasks:
- Getting Started: **annotated**: Contains the annotated data for each split (n=16, 32, 48, or 200). The .src files contain utterances and .tgt files contain the canonical forms.
- Getting Started: **unannotated**: Contains the remaining data from the original dataset that didn't go into the respective annotated split. We assume this data has no annotations (ignore the .tgt files) and use it to create the mask prediction task.
- Getting Started: **maskpred**: Contains the mask prediction data we create from unnannoted utterances (.src file in unannotated folder). We super sample 10x and mask spans of size equal to roughly 25% of the total sequence length. The .src files contain the masked utterances and .tgt files contain the original utterances.
- Getting Started: **denoising**: Contains the denoising data we created by randomly generating lots of target canonical forms. The .tgt files contain the canonical forms and .src files contain noised versions of those examples (25% noise operations on non-content tokens). For Pizza, the target canonical forms are sampled from the synthetic training dataset and for O
- Getting Started: **jt**: Contains the combined joint training data for each data split. The .src files are created by concatenating the respective .src files of from the annotated, maskpred, and denoising folders. The .tgt files are similarly created by concatenating the .tgt files from the annotated, maskpred, and denoising folders.
- Getting Started: **original**: Contains the original full training data files which includes the utterances, canonical forms, and exrs (executable representations/semantic parses).
- Getting Started: NOTE: We haven't attached the self training and paraphrase augmentation data since that is produced after the first round of joint training. The model checkpoints created after training the JT models are used to tag the unannotated utterances and any new paraphrases produced from existing utterances.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/resource-constrained-naturalized-semantic-parsing/blob/main/README.md
- README SHA: 9562664cb359bb3b86980e5fff611fe7f014a1bf
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 98ba1338f60432ffe5ea4cd3f80478612b6e2b677508eb710cb248c787960a8f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
