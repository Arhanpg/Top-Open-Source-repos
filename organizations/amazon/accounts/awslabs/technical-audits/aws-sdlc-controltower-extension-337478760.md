# awslabs/aws-sdlc-controltower-extension

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-sdlc-controltower-extension
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:05:11+00:00

## Project purpose

This solution will provide the capability to deploying a number of accounts into an AWS Management Account that will be under the governance of AWS Control Tower. The solution uses a number of AWS Services to provision and integrate Software Development Lifecycle (SDLC) accounts. AWS Step Functions is used to watch for the status of the account creation since AWS Control Tower is currently serial when creating accounts. There is additional logic in the solution that will search for an existing account creation and will put it in a wait cycle until the initial account creation has completed.

## Why this project is used

This solution will provide the capability to deploying a number of accounts into an AWS Management Account that will be under the governance of AWS Control Tower. The solution uses a number of AWS Services to provision and integrate Software Development Lifecycle (SDLC) accounts. AWS Step Functions is used to watch for the status of the account creation since AWS Control Tower is currently serial when creating accounts. There is additional logic in the solution that will search for an existing account creation and will put it in a wait cycle until the initial account creation has completed.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: bandit, cfn-flip, moto, pylint, pytest, pytest-cov, pytest-mock, requests, safety, tox
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/custom_resources/CTE_CrossAccountCloudFormation/src/main.py, lambda/custom_resources/CTE_InvokeCreateAccountFn/src/main.py, lambda/stepfunctions/CTE_CreateAccountFn/src/main.py, lambda/stepfunctions/CTE_GetAccountStatusFn/src/main.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-sdlc-controltower-extension/blob/main/README.md
- README SHA: 3e9f67052584894bd487db242efa29cffa6362e1
- Manifests: requirements.txt, lambda/layers/CTE_CfnResponse/requirements.txt, lambda/layers/CTE_CfnResponse/setup.py, lambda/layers/CTE_Common/requirements.txt, lambda/layers/CTE_Common/setup.py, lambda/custom_resources/CTE_CrossAccountCloudFormation/src/requirements.txt
- Sampled source files: lambda/custom_resources/CTE_CrossAccountCloudFormation/src/main.py, lambda/custom_resources/CTE_InvokeCreateAccountFn/src/main.py, lambda/stepfunctions/CTE_CreateAccountFn/src/main.py, lambda/stepfunctions/CTE_GetAccountStatusFn/src/main.py
- Git tree state: captured
- Evidence fingerprint: 6f55a18e31c795b1de676f85212407823d1ff4826a13c26538d369383f0e67ea

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
