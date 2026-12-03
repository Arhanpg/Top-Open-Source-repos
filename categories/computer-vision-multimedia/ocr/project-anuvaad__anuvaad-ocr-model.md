---
repository: project-anuvaad/anuvaad-ocr-model
url: https://github.com/project-anuvaad/anuvaad-ocr-model
category: computer-vision-multimedia
subcategory: ocr
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README model catalogue, root LICENSE and root file inventory inspected; no model code or runtime manifest found
---

# project-anuvaad/anuvaad-ocr-model

**GitHub:** [https://github.com/project-anuvaad/anuvaad-ocr-model](https://github.com/project-anuvaad/anuvaad-ocr-model)  
**Category:** Computer vision and multimedia / Indic OCR model catalogue  
**Default branch:** `master`  
**Audit status:** Manual static review of the repository's model-link catalogue and MIT license. This repository does not present a runnable OCR application or training pipeline in its inspected root file inventory.

## Technology stack

- **Project type:** Model and checkpoint index for the Anuvaad OCR work.
- **Model formats/frameworks:** Tesseract `.traineddata` models and PyTorch `.pth` files; layout models are described as trained using LayoutParser/Detectron2.
- **Languages/scripts:** README lists Hindi, Bengali, Kannada, Malayalam, Marathi, Odia, Tamil and Telugu Tesseract recognition models, plus Hindi/Tamil scene-text models.
- **Model tasks:** Text recognition, scene-text recognition, judgement-line detection, document layout and table layout.
- **Runtime/build:** No model source code, training scripts, package manifest or inference runtime was present in the inspected root listing.
- **License:** MIT for the repository content, subject to the separate terms of any linked datasets/weights.

## Core features

- Provides direct links to trained Tesseract language data for several Indian languages.
- Lists scene-text recognition weights and line/layout detection model checkpoints.
- Includes links for judgement layout and table-layout model artifacts.
- README directs users to contact the Anuvaad team for clarification/interpretation/usage of linked datasets.

## Why and how it is useful

This repository is useful as a discovery index for pretrained OCR and document-layout weights associated with Anuvaad, especially for Indian-language document processing. It is not itself a production OCR toolkit; developers must obtain compatible model artifacts and use the corresponding Tesseract, PyTorch or LayoutParser/Detectron2 runtime.

## Evidence and verification status

- [Upstream README](https://github.com/project-anuvaad/anuvaad-ocr-model/blob/master/README.md)
- [LICENSE](https://github.com/project-anuvaad/anuvaad-ocr-model/blob/master/LICENSE)
- [Repository root](https://github.com/project-anuvaad/anuvaad-ocr-model/tree/master)
- Verified: listed model families/tasks, Indian-language names, Tesseract/Detectron2 descriptions, README contact note and MIT license.
- **Model-download caveat:** Several README entries use pre-signed S3 URLs with expiry timestamps from 2023–2024. Those signed links are expired as of 3 December 2026. The underlying bucket objects may or may not remain accessible through a refreshed link; that was not tested.
- **Reproducibility caveat:** The repository does not include model training code, data preparation, evaluation splits or checksums in its inspected root. Model quality and provenance cannot be reproduced from this catalogue alone.
- **License caveat:** The repository's MIT license does not automatically license external datasets or model artifacts linked from third-party storage.
- Not verified: checkpoint availability, model accuracy, language coverage beyond the README table, compatibility with current Tesseract/PyTorch versions or inference performance.
