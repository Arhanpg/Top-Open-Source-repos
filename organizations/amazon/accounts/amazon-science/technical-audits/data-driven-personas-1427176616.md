# amazon-science/data-driven-personas

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/data-driven-personas
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T09:03:58+00:00

## Project purpose

This code is being released solely for academic and scientific reproducibility purposes, in support of the methods and findings described in the associated publication. Pull requests are not being accepted in order to maintain the code exactly as it was used in the paper.

## Why this project is used

This code is being released solely for academic and scientific reproducibility purposes, in support of the methods and findings described in the associated publication. Pull requests are not being accepted in order to maintain the code exactly as it was used in the paper.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, botocore, datasets, huggingface-hub, jupyterlab, matplotlib, numpy, pandas, tqdm
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/batch_inference_utils.py, src/model_input_formatter.py, src/parallel_bedrock.py, src/persona_generation_source.sh

## Setup and usage

- Installation: source venv/bin/activate
- Installation: pip install -r requirements.txt
- Installation: The example .sh scripts in src/ activate ../venv and read a .aws_batch_config file from the
- Installation: directory they are run in. Create that file yourself with your own values, for example:
- Installation: export BEDROCK_BATCH_ROLE_ARN=
- Installation: You need your own AWS account with access to the Amazon Bedrock models you want to use.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/data-driven-personas/blob/main/README.md
- README SHA: 02544b9eae61d6a520162c42bacb472537d31f51
- Manifests: pyproject.toml, requirements.txt
- Sampled source files: src/batch_inference_utils.py, src/model_input_formatter.py, src/parallel_bedrock.py, src/persona_generation_source.sh
- Git tree state: captured
- Evidence fingerprint: 15117024635858bc405a1d88ecbd43061a368fb962f13043b516680cf5df686e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
