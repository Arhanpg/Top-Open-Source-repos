# aws-samples/CloudInstanceOptimizer

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/CloudInstanceOptimizer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:17:29+00:00

## Project purpose

This advanced automation tool offers a two-pronged approach to optimize AWS EC2 workloads: 1. Determine the most suitable EC2 instance type for a given workload. 2. Optimize the workload itself to perform optimally on specific EC2 instance types.

## Why this project is used

This advanced automation tool offers a two-pronged approach to optimize AWS EC2 workloads: 1. Determine the most suitable EC2 instance type for a given workload. 2. Optimize the workload itself to perform optimally on specific EC2 instance types.

## Core features

- **Flexible Workload Support**: The automation tool supports running virtually any workload by leveraging containers hosted in Amazon Elastic Container Registry : **Flexible Workload Support**: The automation tool supports running virtually any workload by leveraging containers hosted in Amazon Elastic Container Registry (ECR).
  - Evidence: README.md#Key Features
- **Customizable Instance Selection**: Users can specify the EC2 instance families they want to evaluate, enabling them to focus on specific CPU or GPU types.: **Customizable Instance Selection**: Users can specify the EC2 instance families they want to evaluate, enabling them to focus on specific CPU or GPU types.
  - Evidence: README.md#Key Features
- **Replicate Runs**: To account for variability in runtimes, the tool allows users to specify the number of replicates to run for each instance type.: **Replicate Runs**: To account for variability in runtimes, the tool allows users to specify the number of replicates to run for each instance type.
  - Evidence: README.md#Key Features
- **Cost Estimation**: The tool provides cost estimates for each instance type based on the on-demand pricing and expected runtime.: **Cost Estimation**: The tool provides cost estimates for each instance type based on the on-demand pricing and expected runtime.
  - Evidence: README.md#Key Features
- **Reporting and Visualization**: After completing the runs, the tool generates CSV files and figures to help users compare the performance and cost across diffe: **Reporting and Visualization**: After completing the runs, the tool generates CSV files and figures to help users compare the performance and cost across different instance types.
  - Evidence: README.md#Key Features
- **ML-Based Optimization**: Two optimization methods are included:: **ML-Based Optimization**: Two optimization methods are included:
  - Evidence: README.md#Key Features
- Brute-force grid search: Suitable for small parameter spaces.: Brute-force grid search: Suitable for small parameter spaces.
  - Evidence: README.md#Key Features
- Bayesian Optimization: Preferable for large parameter spaces and when workload runtimes are long. This method minimizes the number of samples needed to find the: Bayesian Optimization: Preferable for large parameter spaces and when workload runtimes are long. This method minimizes the number of samples needed to find the optimal configuration.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk-lib, aws_cdk_lib, awswrangler, boto3, constructs, matplotlib, pandas, plotly, psutil, pygad, requests, scikit-optimize, streamlit, tenacity, tqdm
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: CDKBenchEnv/app.py, src/monitor_system.py, src/utils.py, CDKBenchEnv/benchmark_utils.py

## Setup and usage

- Getting Started: To use this automation tool, follow these steps:
- Getting Started: 1. Install the required dependencies (e.g., AWS CDK, Python). CDK installation instructions can be found here.
- Getting Started: 2. Ensure the AWS CLI is installed and that your EC2 instance has admin permissions for your account. Run aws configure.
- Getting Started: 3. Clone this repo to your EC2 instance. Then run pip install -r requirements.txt to install all necessary python packages.
- Getting Started: 4. Provide a JSON configuration file with the desired EC2 instance families and the number of replicates. The examples folder provides json files to review or use.
- Getting Started: 5. Create your container and push to ECR. Note the various Dockerfiles in this repo. A user can setup a container however they want, but the automation expects some source files to be available within the container for execution. An example of a container building off of a previous generated container is found in Dockerfile-infrn. If a user would l
- Getting Started: 6. Deploy the necessary infrastructure using the provided CDK deployment. See the example folders. To run the simple prime number tests, navigate to the CDK directory and deploy the infrastructure via the following commands.
- Getting Started: cdk synth -c json_file_path=../examples/prime_numbers/benchmark_config.json

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/CloudInstanceOptimizer/blob/main/README.md
- README SHA: 14789e5071dde3d89a76cfba713e2ad59d3c74b5
- Manifests: requirements.txt, CDKBenchEnv/requirements.txt, examples/prime_numbers/Dockerfile
- Sampled source files: CDKBenchEnv/app.py, src/monitor_system.py, src/utils.py, CDKBenchEnv/benchmark_utils.py
- Git tree state: captured
- Evidence fingerprint: 4b98fd2eb0bd80222b42478368b683fd0ce602bf3c00a4a4d870e1928cdd5d18

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
