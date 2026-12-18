# NVIDIA/NeMo-text-processing

- Repository: https://github.com/NVIDIA/NeMo-text-processing
- Default branch / repository ID: main / 561932404
- Stars at review: 525
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Project purpose

NeMo Text Processing is a Python library for text normalization (written form to spoken/verbalized form) and inverse text normalization (spoken form to written form), primarily for ASR/TTS preprocessing and post-processing.

## Core features

- Weighted finite-state transducer (WFST/FST) grammars for numbers, dates, currency, measurements, times, punctuation, electronic strings and other language-specific forms.
- Separate text-normalization and inverse-normalization grammars.
- English and other language modules, grammar customization and FAR (Finite-state Archive) compilation/caching.
- Optional audio-aware/hybrid normalization extras that add further model dependencies.
- FST alignment utilities for mapping normalized text segments back to input spans.

## Technology and architecture

- Python package with Pynini/OpenFst, grammar data files and generated/compiled FAR archives.
- pyproject declares Python >=3.9 and constrains Pynini to <=2.1.7. Audio/hybrid functionality is optional; hybrid additionally needs a separately installed PyTorch build.
- English tokenizer/classifier composes individual FST grammars (cardinal, decimal, date, measure, money, ordinal, telephone, punctuation, etc.) into a sentence-level transducer. Inverse text normalization uses a separate grammar composition that converts spoken forms such as “minus twenty three” into structured numeric output.
- The alignment utility derives substring correspondences using the shortest path in an FST and documents that its heuristic may fail for non-monotonic/reordered outputs.

## Compatibility and operational caveats

- README says pip installation is supported on Linux x86_64; macOS and Windows pip builds are not supported directly because of Pynini/OpenFst native dependencies. It recommends conda-forge Pynini for those platforms.
- The project is grammar/rule driven; language, number formats, locale conventions, whitelist content and deterministic/non-deterministic graph choice affect output quality. Evaluate domain-specific inputs and custom grammars rather than treating generic normalization as universal.
- FST alignment is documented as heuristic and can fail where the transform reorders word pieces; do not rely on it as a universal token-alignment guarantee.
- No confirmed vulnerability was established by this selected static review.

## Evidence and review boundary

- [README and platform-specific install guidance](https://github.com/NVIDIA/NeMo-text-processing/blob/main/README.md)
- [Apache-2.0 LICENSE](https://github.com/NVIDIA/NeMo-text-processing/blob/main/LICENSE)
- [pyproject.toml](https://github.com/NVIDIA/NeMo-text-processing/blob/main/pyproject.toml)
- [English text normalization cardinal grammar](https://github.com/NVIDIA/NeMo-text-processing/blob/main/nemo_text_processing/text_normalization/en/taggers/cardinal.py)
- [English sentence-level normalization grammar](https://github.com/NVIDIA/NeMo-text-processing/blob/main/nemo_text_processing/text_normalization/en/taggers/tokenize_and_classify.py)
- [English inverse-normalization cardinal grammar](https://github.com/NVIDIA/NeMo-text-processing/blob/main/nemo_text_processing/inverse_text_normalization/en/taggers/cardinal.py)
- [English sentence-level inverse-normalization grammar](https://github.com/NVIDIA/NeMo-text-processing/blob/main/nemo_text_processing/inverse_text_normalization/en/taggers/tokenize_and_classify.py)
- [FST alignment utility and heuristic limitation](https://github.com/NVIDIA/NeMo-text-processing/blob/main/nemo_text_processing/fst_alignment/alignment.py)

No Pynini installation, grammar compilation, FAR generation, text normalization run, ASR/TTS integration, alignment test or security test was performed.
