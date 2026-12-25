# awslabs/aws-iot-analytics-notebook-containers

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iot-analytics-notebook-containers
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:31:17+00:00

## Project purpose

An extension for Jupyter notebooks that allows running notebooks inside a Docker container and converting them to executable Docker images.

## Why this project is used

An extension for Jupyter notebooks that allows running notebooks inside a Docker container and converting them to runnable Docker images.

## Core features

- Special Jupyter kernels that execute cells inside a Docker container: Special Jupyter kernels that execute cells inside a Docker container
  - Evidence: README.md#Features
- Simple wizard UI for converting the container to an executable Docker image: Simple wizard UI for converting the container to an executable Docker image
  - Evidence: README.md#Features
- Parameterized execution of notebooks with a variable replacement mechanism (read more in the **Notebook parameterization** section below): Parameterized execution of notebooks with a variable replacement mechanism (read more in the **Notebook parameterization** section below)
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, JavaScript, Jupyter Notebook, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: iota_notebook_containers/static/index.js, install.sh, iota_notebook_containers/__init__.py, iota_notebook_containers/constants.py

## Setup and usage

- Installation: The extension is automatically installed in Jupyter notebooks provisioned via the AWS IoT Analytics Console.
- Installation: To install the extension manually, run the install.sh script.
- Installation: Run the following commands in a Jupyter Terminal to download and install the most recent version of the extension:
- Installation: aws s3 cp s3://iotanalytics-notebook-containers/iota_notebook_containers.zip /tmp
- Installation: unzip iota_notebook_containers.zip
- Installation: cd iota_notebook_containers

## Limitations and caveats

- Jupyter Compatibility: The extension relies on certain configurations specific to Jupyter notebooks offered by Amazon SageMaker service. In particular, it assumes that Docker is installed, relies on Environment Kernels plugin and specific kernel name prefix to create matching containerized kernels. It also expects certain directories to be present (in order to mount them
- Jupyter Compatibility: With that said, the core functionality of the extension should be compatible with most Jupyter installations.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iot-analytics-notebook-containers/blob/master/README.md
- README SHA: 4fad553e004ced333a46f8b700434e7b11e37099
- Manifests: setup.py
- Sampled source files: iota_notebook_containers/static/index.js, install.sh, iota_notebook_containers/__init__.py, iota_notebook_containers/constants.py
- Git tree state: captured
- Evidence fingerprint: 62b1c0cec922086ac9bf9d53bb0865c95e454efd0d56bc8975e42722da51c8e6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
