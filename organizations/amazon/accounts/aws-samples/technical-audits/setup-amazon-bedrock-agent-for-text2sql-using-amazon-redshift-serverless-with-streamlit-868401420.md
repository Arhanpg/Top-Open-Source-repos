# aws-samples/Setup-Amazon-Bedrock-Agent-for-Text2SQL-Using-Amazon-Redshift-Serverless-with-Streamlit

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/Setup-Amazon-Bedrock-Agent-for-Text2SQL-Using-Amazon-Redshift-Serverless-with-Streamlit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:26:39+00:00

## Project purpose

This project sets up an Amazon Bedrock agent with an action group that translates natural language to SQL queries. It uses Amazon Redshift Serverless for data storage and querying, with a Streamlit frontend for user interaction.

## Why this project is used

This project integrates AWS services to create a natural language interface for querying Amazon Redshift Serverless databases. It utilizes Amazon Bedrock for AI-powered text-to-SQL conversion, AWS Lambda for database operations, and a Streamlit frontend for user interaction. The system is deployed using AWS CloudFormation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Pillow, boto3, pandas, streamlit
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: streamlit_app/app.py, function/lambda_function.py, function/redshift_serverless_functions.py, restart_streamlit.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/Setup-Amazon-Bedrock-Agent-for-Text2SQL-Using-Amazon-Redshift-Serverless-with-Streamlit/blob/main/README.md
- README SHA: 3d245bb59b005f933e3f029ec0da32e7ee264571
- Manifests: streamlit_app/requirements.txt
- Sampled source files: streamlit_app/app.py, function/lambda_function.py, function/redshift_serverless_functions.py, restart_streamlit.sh
- Git tree state: captured
- Evidence fingerprint: a1c0d19b8497f87f3eb546dd6e50552b600cedd6d17bf0c669e4abc4285dd098

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
