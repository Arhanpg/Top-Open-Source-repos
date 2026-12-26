# Azure/RAI-vNext-Preview

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/RAI-vNext-Preview
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:05:19+00:00

## Project purpose

Welcome to the public preview for the new Responsible AI dashboard in Azure Machine Learning (AzureML) SDK/CLIv2 and studio. The following is a guide for you to onboard to the new capabilities. For questions, please contact mithigpe@microsoft.com. Visit the Microsoft how-to docs relating to this repo.

## Why this project is used

A Repository for the public preview of Responsible AI in AML vNext

## Core features

- Setting your global data cohort to any cohort of interest will update the error tree instead of disabling it.: Setting your global data cohort to any cohort of interest will update the error tree instead of disabling it.
  - Evidence: README.md#Accessing full functionality with a connected compute resource in Azure ML studio
- Selecting other error or performance metrics is supported.: Selecting other error or performance metrics is supported.
  - Evidence: README.md#Accessing full functionality with a connected compute resource in Azure ML studio
- Selecting any subset of features for training the error tree map is supported.: Selecting any subset of features for training the error tree map is supported.
  - Evidence: README.md#Accessing full functionality with a connected compute resource in Azure ML studio
- Changing the minimum number of samples required per leaf node and error tree depth is supported.: Changing the minimum number of samples required per leaf node and error tree depth is supported.
  - Evidence: README.md#Accessing full functionality with a connected compute resource in Azure ML studio
- Dynamically updating the heatmap for up to two features is supported.: Dynamically updating the heatmap for up to two features is supported.
  - Evidence: README.md#Accessing full functionality with a connected compute resource in Azure ML studio
- An individual conditional expectation (ICE) plot in the individual feature importance tab is supported.: An individual conditional expectation (ICE) plot in the individual feature importance tab is supported.
  - Evidence: README.md#Accessing full functionality with a connected compute resource in Azure ML studio
- Generating a new what-if counterfactual datapoint to understand the minimum change required for a desired outcome is supported.: Generating a new what-if counterfactual datapoint to understand the minimum change required for a desired outcome is supported.
  - Evidence: README.md#Accessing full functionality with a connected compute resource in Azure ML studio
- Selecting any individual datapoint, perturbing its treatment features, and seeing the expected causal outcome of causal what-if is supported (only for regressio: Selecting any individual datapoint, perturbing its treatment features, and seeing the expected causal outcome of causal what-if is supported (only for regression ML scenarios).
  - Evidence: README.md#Accessing full functionality with a connected compute resource in Azure ML studio

## Technology stack

- Languages: Python, PowerShell, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-ai-ml, azure-common, azureml_dataprep, azureml_dataprep_rslex, jupyter, mltable, numpy, pandas, pyarrow, raiwidgets, responsibleai, shap
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: single-rai-job/src/run_rai.py, src/responsibleai/docker_env/patch_mlflow_sklearn.py, src/responsibleai/rai_analyse/_score_card/_rai_insight_data.py, src/responsibleai/rai_analyse/_score_card/classification_components.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: The current set of components have a number of limitations on their use:
- Limitations: - All models must be in registered in AzureML in MLFlow format with an sklearn flavour
- Limitations: - The models must be loadable in the component environment
- Limitations: - The models must be pickleable
- Limitations: - The models must be supplied to the RAI components using the 'Fetch Registered Model' component which we provide. We plan to switch to the new AzureML 'model-as-input' feature in the near future
- Limitations: - The dataset inputs must be pandas DataFrames in Parquet format. We plan to start using AzureML's new MLTable feature in the near future
- Limitations: - A model must still be supplied even if only a causal analysis of the data is performed. The DummyClassifier and DummyRegressor estimators from SciKit-Learn can be used for this purpose

## Evidence and provenance

- README: https://github.com/Azure/RAI-vNext-Preview/blob/main/README.md
- README SHA: c5a015c63398903b55370c5e3ad430437bfd00b1
- Manifests: requirements.txt, src/responsibleai/docker_env/Dockerfile
- Sampled source files: single-rai-job/src/run_rai.py, src/responsibleai/docker_env/patch_mlflow_sklearn.py, src/responsibleai/rai_analyse/_score_card/_rai_insight_data.py, src/responsibleai/rai_analyse/_score_card/classification_components.py
- Git tree state: captured
- Evidence fingerprint: ff9d3d4a53c2941dd8491fa6b66de06039615510f6c785bc59493aa7a7b68238

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
