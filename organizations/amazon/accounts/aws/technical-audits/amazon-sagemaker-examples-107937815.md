# aws/amazon-sagemaker-examples

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-sagemaker-examples
- Default branch: default
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T01:57:05+00:00

## Project purpose

Today, Amazon SageMaker is excited to announce the release of SageMaker-Core, a new Python SDK that provides an object-oriented interface for interacting with SageMaker resources such as TrainingJob, Model, and Endpoint. This SDK introduces the resource chaining feature, allowing developers to pass resource objects as parameters, eliminating manual parameter specification and simplifying code management. SageMaker-Core abstracts low-level details like resource state transitions and polling logic, achieving full parity with SageMaker APIs. It also includes usability improvements such as auto code completion, comprehensive documentation, and type hints, enhancing the overall developer experience.

## Why this project is used

Example 📓 Jupyter notebooks that demonstrate how to build, train, and deploy machine learning models using 🧠 Amazon SageMaker.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, JavaScript, Shell, HTML, Dockerfile, CSS, Batchfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: asttokens, attrs, boto3, botocore, certifi, charset-normalizer, cloudpickle, colorama, comm, datasets, decorator, dill, docker, exceptiongroup, executing, google-pasta, grpcio-tools, idna, importlib-metadata, ipython, ipywidgets, jedi, jmespath, jsonschema, jsonschema-specifications, jupyterlab-widgets, markdown-it-py, matplotlib-inline, mdurl, multiprocess, numpy, packaging, pandas, parso, pathos, pexpect, platformdirs, pox, ppft, prompt-toolkit, protobuf, psutil, ptyprocess, pure-eval, pygments, python-dateutil, pytz, pywin32, pyyaml, referencing, requests, rich, rpds-py, s3transfer, sagemaker, schema, scikit-learn, six, smdebug-rulesconfig, stack-data, tblib, torch, torchvision, tqdm, traitlets, transformers, typing-extensions, tzdata, urllib3, uv, wcwidth, widgetsnbextension, zipp
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files:    inference/sm-marketplace_build_model_package_for_listing/src/scoring_logic.py,    inference/sm-marketplace_build_model_package_for_listing/src/wsgi.py,       training/sm-heterogeneous_clusters_for_model_training/code/dataset_feed_pb2.py,       training/sm-heterogeneous_clusters_for_model_training/code/dataset_feed_pb2_grpc.py

## Setup and usage

- :computer: Usage: These example notebooks are automatically loaded into SageMaker Notebook Instances.
- :computer: Usage: They can be accessed by clicking on the SageMaker Examples tab in Jupyter or the SageMaker logo in JupyterLab.
- :computer: Usage: Although most examples utilize key Amazon SageMaker functionality like distributed, managed training or real-time hosted endpoints, these notebooks can be run outside of Amazon SageMaker Notebook Instances with minimal modification (updating IAM role definition and installing the necessary libraries).

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-sagemaker-examples/blob/default/README.md
- README SHA: b6a445e2cf6f27be93816b0ed3d278ef6bf2d676
- Manifests: Makefile,       training/sm-remote_function_pytorch_mnist/requirements.txt,      model_customization/sm-training_sessions_grpo_gsm8k/requirements.txt,    inference/sm-app_autoscaling_realtime_endpoints_inference_components/requirements.txt,       training/sm-heterogeneous_clusters_for_model_training/code/requirements.txt,       training/sm-scikit_build_your_own_container/container/Dockerfile
- Sampled source files:    inference/sm-marketplace_build_model_package_for_listing/src/scoring_logic.py,    inference/sm-marketplace_build_model_package_for_listing/src/wsgi.py,       training/sm-heterogeneous_clusters_for_model_training/code/dataset_feed_pb2.py,       training/sm-heterogeneous_clusters_for_model_training/code/dataset_feed_pb2_grpc.py
- Git tree state: captured
- Evidence fingerprint: b1922d3bc2b0c32b0f2e5e1ada20813772cec68430f9bd4abab36ce639ac0d96

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
