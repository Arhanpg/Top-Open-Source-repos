---
repository: AI4Bharat/BhasaAnuvaad
url: https://github.com/AI4Bharat/BhasaAnuvaad
category: indian-multilingual-technology
subcategory: speech-datasets
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, requirements.txt, and setup.sh inspected; no runtime execution claimed
---

# AI4Bharat/BhasaAnuvaad

**GitHub:** [https://github.com/AI4Bharat/BhasaAnuvaad](https://github.com/AI4Bharat/BhasaAnuvaad)  
**Category:** Indian-language and multilingual technology / speech datasets  
**Default branch:** `master`  
**Repository status:** Public, not marked archived at inspection.  
**Audit status:** Manual static review of the upstream README and two setup/dependency files. No pipeline run or dataset reproduction was performed.

## Technology stack

- **Language and runtime:** Python 3.10; Conda environment.
- **ML / speech:** PyTorch 2.2.0, CUDA 12.1, NVIDIA NeMo Toolkit from the AI4Bharat NeMo `nemo-v2` Git dependency, PyTorch Lightning 2.4, Hugging Face Transformers 4.40, Hugging Face Hub.
- **Audio and alignment:** Librosa, Lhotse, Pyannote Audio, Pydub, SoundFile, WebDataset.
- **Text / multilingual processing:** Sonar Text Encoder (`sonar-space`), SentencePiece, Indic NLP Library, Fairseq2 / Fairseq2n.
- **Pipeline / configuration:** Hydra, PyYAML, Pandas, Datasets, Joblib, MinIO client.
- **Build evidence:** `requirements.txt` and `setup.sh` explicitly pin or install the dependencies above; setup installs PyTorch with the CUDA 12.1 package channel.

## Core features

- Provides the data-generation pipeline used to construct BhasaAnuvaad in NeMo-compatible format.
- Uses NeMo Forced Aligner to align sentence text with audio chunks.
- Uses the Sonar text encoder to embed candidate bilingual text segments and cosine-similarity scoring for bi-text mining.
- Accepts a YAML pipeline configuration and JSONL input manifest; the README instructs users to prepare a separate configuration/manifest for each translation direction.
- The project describes a dataset of more than **44,400 hours of speech** and **17 million text segments**, spanning **13 of India's 22 scheduled languages plus English**. This is the README's dataset description, not a count independently recomputed in this audit.

## Why and how it is useful

BhasaAnuvaad is useful when building or researching speech-translation systems that need aligned audio/text material and mined bilingual sentence pairs. The pipeline is relevant to speech corpus curation, alignment quality workflows, multilingual ASR/AST training-data preparation, and reproducible conversion into NeMo-style datasets. It is a data-generation pipeline and dataset resource, not a ready-made speech-recognition inference server.

## Evidence and verification status

- [Upstream README](https://github.com/AI4Bharat/BhasaAnuvaad/blob/master/README.md)
- [requirements.txt](https://github.com/AI4Bharat/BhasaAnuvaad/blob/master/requirements.txt)
- [setup.sh](https://github.com/AI4Bharat/BhasaAnuvaad/blob/master/setup.sh)
- Verified: README task description, stated dataset scale/language count, YAML/JSONL configuration flow, named alignment and mining components, and declared environment/dependency pins.
- **Licensing:** README says the dataset is released under CC BY 4.0. The repository root listing did not expose a separate code LICENSE file during this review; do not assume the dataset license necessarily settles every third-party component or all code licensing questions.
- **Caveat:** The bibliography text contains a title wording that says 14 Indian languages while the overview states 13 of 22 scheduled languages plus English. The overview wording is retained here and the discrepancy is not silently reconciled.
- Not verified: successful installation, GPU compatibility on a current system, pipeline execution, alignment quality, dataset contents, model-quality results, or current access to the linked AI4Bharat NeMo dependency.
