# aws-samples/amazon-comprehend-automated-pdf-prelabeling-tool

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-comprehend-automated-pdf-prelabeling-tool
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:44:26+00:00

## Project purpose

Training a custom entity recognizer on Comprehend for PDF documents requires the user to provide **Annotation files** which map the custom entities to their location in the PDF. The most common way to get these Annotation files, is to use Ground Truth Labeling jobs and let human annotators manually annotate the documents by drawing bounding boxes around the entities that need to be detected. This process of labeling is time consuming and can be expensive for customers.

## Why this project is used

Training a custom entity recognizer on Comprehend for PDF documents requires the user to provide **Annotation files** which map the custom entities to their location in the PDF. The most common way to get these Annotation files, is to use Ground Truth Labeling jobs and let human annotators manually annotate the documents by drawing bounding boxes around the entities that need to be detected. This process of labeling is time consuming and can be expensive for customers.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, HTML, CSS, JavaScript, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-textract-caller, boto3, botocore, certifi, chardet, charset-normalizer, fuzzywuzzy, idna, jmespath, numpy, pandas, pdfminer.six, pdfplumber, pillow, pycryptodome, pydantic, pypdf2, python-Levenshtein, python-dateutil, requests, s3fs, s3transfer, six, sortedcontainers, typing-extensions, urllib3, wand
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Pre_labeling_tool/src/lambda/code/comprehend_prelabeling_check_comprehend_batch_prediction/check_active_comprehend_jobs.py, Pre_labeling_tool/src/lambda/code/comprehend_prelabeling_check_comprehend_batch_prediction/comprehend_prelabeling_check_comprehend_batch_prediction.py, Pre_labeling_tool/src/lambda/code/comprehend_prelabeling_combine_outputs/comprehend_prelabeling_combine_outputs.py, Pre_labeling_tool/src/lambda/code/comprehend_prelabeling_combine_outputs/data_handling_combine.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-comprehend-automated-pdf-prelabeling-tool/blob/main/README.md
- README SHA: 85bcc57560500730e56ce0895b87b177b0acc6d2
- Manifests: Makefile, src/requirements.txt, Pre_labeling_tool/src/lambda/code/comprehend_prelabeling_combine_outputs/requirements.txt, Pre_labeling_tool/src/lambda/code/comprehend_prelabeling_write_manifest/requirements.txt, Pre_labeling_tool/src/lambda/code/prelabeling_create_gt_labeling_job/requirements.txt, Pre_labeling_tool/src/lambda/code/prelabeling_execute_preannotation_jobs_mapstate/requirements.txt
- Sampled source files: Pre_labeling_tool/src/lambda/code/comprehend_prelabeling_check_comprehend_batch_prediction/check_active_comprehend_jobs.py, Pre_labeling_tool/src/lambda/code/comprehend_prelabeling_check_comprehend_batch_prediction/comprehend_prelabeling_check_comprehend_batch_prediction.py, Pre_labeling_tool/src/lambda/code/comprehend_prelabeling_combine_outputs/comprehend_prelabeling_combine_outputs.py, Pre_labeling_tool/src/lambda/code/comprehend_prelabeling_combine_outputs/data_handling_combine.py
- Git tree state: captured
- Evidence fingerprint: 54a7bce8508f9d0af47a070b3493139bf946191121c21ac7584e9a209ed89c06

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
