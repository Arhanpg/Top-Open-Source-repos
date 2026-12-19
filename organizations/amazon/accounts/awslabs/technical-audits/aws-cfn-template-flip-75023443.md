# awslabs/aws-cfn-template-flip

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-cfn-template-flip
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:55:41+00:00

## Project purpose

> [!WARNING] > ## This project is deprecated > > **AWS CloudFormation Template Flip is no longer maintained**, including the > cfn_flip and cfn_tools APIs. Issues and pull requests are no longer > reviewed, and no further releases or security patches are planned. The > repository remains available read-only, and existing releases remain on > PyPI. > > For CloudFormation template work, consider the > AWS CLI or AWS CDK.

## Why this project is used

Tool for converting AWS CloudFormation templates between JSON and YAML formats.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Click, PyYAML, six, tox
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cfn_flip/__main__.py, cfn_flip/main.py, cfn_clean/__init__.py, cfn_clean/yaml_dumper.py

## Setup and usage

- Installation: AWS CloudFormation Template Flip can be installed using pip:
- Usage: AWS CloudFormation Template Flip is both a command line tool and a python library.
- Usage: Note that the command line tool is spelled cfn-flip with a hyphen, while the python package is cfn_flip with an underscore.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-cfn-template-flip/blob/master/README.md
- README SHA: 1feacda0bc4539a1fcfe2c158a0c99ffc41b93f0
- Manifests: Dockerfile, requirements.txt, setup.py
- Sampled source files: cfn_flip/__main__.py, cfn_flip/main.py, cfn_clean/__init__.py, cfn_clean/yaml_dumper.py
- Git tree state: captured
- Evidence fingerprint: 0f96eaad53e3a85da249abc7ad71035255880c3c6bf77314f0d07ac806c2c8af

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
