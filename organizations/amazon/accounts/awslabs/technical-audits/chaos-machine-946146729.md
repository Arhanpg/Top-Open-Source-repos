# awslabs/chaos-machine

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/chaos-machine
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T10:02:23+00:00

## Project purpose

Chaos Machine is a complete chaos engineering workflow that enables customers to run controlled chaos experiments and test hypotheses related to system behavior. Chaos Machine uses metric and alarm data from both Amazon CloudWatch and Prometheus as inputs to evaluate system behavior before, during, and after the experiment. The Chaos Machine provides a simple, consistent way to organize and execute chaos experiments, and is appropriate to use for both building and conducting ad-hoc experiments or integrating into more sophisticated automation pipelines. Chaos Machine can use AWS Fault Injection Service (FIS) or AWS Systems Manager (SSM) to run controlled experiments, and AWS Step Functions and AWS Lambda for orchestration and execution.

## Why this project is used

Chaos Machine is a complete chaos engineering workflow that enables customers to run controlled chaos experiments with the AWS Fault Injection Service and test hypotheses related to system behavior using metrics and alarms from CloudWatch and Prometheus.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, flask, jsonschema, pre-commit, psutil, pytest, pytest-xdist, requests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/continue_execution.py, lambda/evaluate_hypothesis.py, lambda/start_experiment.py, lambda/steady_state.py

## Setup and usage

- Usage: * Review the architecture diagram above to understand how the Chaos Machine works, then see the examples directory for working examples to reference. I recommend copying an example to a separate deployment directory outside of the project repo.
- Usage: * Create the chaos-machine Lambda layer before deploying the stack. This layer also includes the JSON schema for validation, so the layer must be updated whenever the schema is updated. This must be done from the project directory and requires Python 3.11 is available on the local machine.
- Usage: * Deploy the stack from the deployment directory.
- Usage: region = local.region
- Usage: module "chaos-machine" {
- Usage: source = "/home/ec2-user/repos/chaos-machine"
- Usage: create_iam_roles = true
- Usage: project_env = local.project_env

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/chaos-machine/blob/main/README.md
- README SHA: e8ecb301c47822b9c3fd3050b75ad2cee7ce8d08
- Manifests: Makefile, requirements.txt, examples/tests/requirements.txt, lambda/layer/requirements.txt, examples/experiments/ec2-cpu-stress/requirements.txt
- Sampled source files: lambda/continue_execution.py, lambda/evaluate_hypothesis.py, lambda/start_experiment.py, lambda/steady_state.py
- Git tree state: captured
- Evidence fingerprint: 20f1f61a09631329c2a8b8b180e80fbc48b16b50bd6cba1cafbbcb6d8e61fd48

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
