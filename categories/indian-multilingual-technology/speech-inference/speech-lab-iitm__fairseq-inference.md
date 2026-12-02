---
repository: Speech-Lab-IITM/Fairseq-Inference
url: https://github.com/Speech-Lab-IITM/Fairseq-Inference
category: indian-multilingual-technology
subcategory: speech-inference
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: README, infer.py and LICENSE inspected
---

# Speech-Lab-IITM/Fairseq-Inference

**GitHub:** [https://github.com/Speech-Lab-IITM/Fairseq-Inference](https://github.com/Speech-Lab-IITM/Fairseq-Inference)  
**Category:** Indian-language and multilingual technology / speech inference  
**Default branch:** `master`  
**Audit status:** Manual static review of the inference script, README and license. No checkpoint was available or executed during this review.

## Technology stack

- **Language/runtime:** Python 3.8+.
- **Model framework:** Fairseq.
- **Deep learning:** PyTorch 1.10+; the README's tested environment lists PyTorch 1.12.1 and torchaudio 0.12.1.
- **Audio I/O and transforms:** SoundFile and torchaudio SoX effects.
- **Hardware:** CUDA 11.3 in the README's stated test environment; code chooses CUDA when available and otherwise CPU.
- **Repository layout:** Includes an `infer.py` entry script and a nested `fairseq-0.12.2` tree.
- **License:** MIT at the repository root.

## Core features

- Provides a command-line inference script for CCC-Wav2Vec 2.0 and Data2Vec-AQC model checkpoints.
- Reads an audio file as float32 using SoundFile.
- Applies audio gain normalization using torchaudio SoX effects.
- Loads a Fairseq model ensemble/checkpoint, runs the encoder in evaluation mode and decodes token IDs using the task target dictionary.
- Collapses repeated consecutive token IDs and formats the decoded output as a transcription string.
- Takes a model checkpoint path and audio path as command-line arguments.

## Why and how it is useful

This repository is useful as a compact reference for running Fairseq speech checkpoints outside a training pipeline. It shows the audio loading, normalization, checkpoint loading and greedy CTC-style token decoding steps that can be adapted for an offline ASR inference utility. It is narrow in scope: it is an inference script, not a general multilingual ASR training framework or a benchmark suite.

## Evidence and verification status

- [Upstream README](https://github.com/Speech-Lab-IITM/Fairseq-Inference/blob/master/README.md)
- [Inference script](https://github.com/Speech-Lab-IITM/Fairseq-Inference/blob/master/infer.py)
- [LICENSE](https://github.com/Speech-Lab-IITM/Fairseq-Inference/blob/master/LICENSE)
- Verified: model families named in README, Python/PyTorch version guidance, Fairseq imports, audio normalization, model checkpoint loading and decoding path.
- **Reproducibility caveat:** README's setup text says to install the nested Fairseq 0.12.2 code in editable mode and install SoundFile. It does not supply a dedicated top-level requirements lock or a checkpoint download link in the inspected README.
- Not verified: exact target language coverage, checkpoint provenance/license, WER, diarization, model architecture details beyond README labels, runtime performance or successful execution.
