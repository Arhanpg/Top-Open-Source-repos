# aws/sagemaker-hyperpod-recipes

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/sagemaker-hyperpod-recipes
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:45:04+00:00

## Project purpose

Amazon SageMaker HyperPod recipes help customers get started with training and fine-tuning popular publicly available foundation models in just minutes, with state-of-the-art performance. They provide a pre-configured training stack that is tested and validated on Amazon SageMaker.

## Why this project is used

Amazon SageMaker HyperPod recipes help customers get started with training and fine-tuning popular publicly available foundation models in just minutes, with state-of-the-art performance. They provide a pre-configured training stack that is tested and validated on Amazon SageMaker.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, boto3, hydra-core, omegaconf, pathspec, pydantic, pynvml, pytest-cov, pytest-subtests, pytest-xdist, requests, ruamel.yaml, sagemaker, tensorboard, tqdm, zstandard
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: launcher/nemo/nemo_framework_launcher/auto_configurator/main.py, launcher/nemo/nemo_framework_launcher/launcher_scripts/main.py, main.py, launcher/nemo/nemo_framework_launcher/launcher_scripts/nemo_launcher/core/__init__.py

## Setup and usage

- Installation: Amazon SageMaker HyperPod recipes should be installed on the head node of your HyperPod cluster or on your local machine with a virtual python environment.
- Installation: git clone --recursive git@github.com:aws/sagemaker-hyperpod-recipes.git
- Installation: cd sagemaker-hyperpod-recipes
- Installation: source venv/bin/activate
- Installation: pip3 install -r requirements.txt
- Usage Guide: When using the SageMaker HyperPod recipes, you can either create your own training script or use the provided recipes which include popular publicly-available models. Based on your specific needs, you might need to modify the parameters defined in the recipes for pre-training or fine-tuning. Once your configurations are setup, you can run training 

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/sagemaker-hyperpod-recipes/blob/main/README.md
- README SHA: 1319e34cad6d2bb7333d91cdb8266b9d572706a6
- Manifests: pyproject.toml, requirements.txt, launcher/nemo/nemo_framework_launcher/Dockerfile, launcher/nemo/nemo_framework_launcher/requirements.txt, launcher/nemo/nemo_framework_launcher/csp_tools/aws/Dockerfile
- Sampled source files: launcher/nemo/nemo_framework_launcher/auto_configurator/main.py, launcher/nemo/nemo_framework_launcher/launcher_scripts/main.py, main.py, launcher/nemo/nemo_framework_launcher/launcher_scripts/nemo_launcher/core/__init__.py
- Git tree state: captured
- Evidence fingerprint: 6b6ecfed4617eb034391ccf9f0be2da712b07fd637bef2e0995328a3fe01129c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
