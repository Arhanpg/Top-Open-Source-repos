# aws-samples/Multi-Interface-Chatbot-using-Amazon-Q-and-Slack-with-CloudFront-Clickable-References

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/Multi-Interface-Chatbot-using-Amazon-Q-and-Slack-with-CloudFront-Clickable-References
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:18:23+00:00

## Project purpose

This application is an AI-powered chatbot designed to help users navigate and utilize the Spack package manager tool. This innovative chatbot that employs Retrieval-Augmented Generation (RAG) technology to provide responses to user queries and can be interacted with both in Slack and Amazon Q. This solution can be applied to a variety of use cases that require knowledge integration to a chatbot. The two main selling points of this solution is: (1) having the ability to interact with the chatbot in two mediums and (2) being able to show sources in websites and documents in an S3 bucket via CloudFront.

## Why this project is used

This app is a RAG (Retrieval Augmented Generation) chatbot that uses Amazon Q and Slack as it interface. It also provides a CloudFront links whenever it provides a source.

## Core features

- Slackbot and Amazon Q both share the same vector database reducing solution complexity and cost.: Slackbot and Amazon Q both share the same vector database reducing solution complexity and cost.
  - Evidence: README.md#Notable Features:
- Both Slackbot and Amazon Q bot provides clickable links to its sources for generating answers in their responses:: Both Slackbot and Amazon Q bot provides clickable links to its sources for generating answers in their responses:
  - Evidence: README.md#Notable Features:
- https://spack-tutorial.readthedocs.io/en/latest/index.html: https://spack-tutorial.readthedocs.io/en/latest/index.html
  - Evidence: README.md#Notable Features:
- Text files (docuemnts/slack/*.txt) uploaded to S3 bucket via CloudFront distribution: Text files (docuemnts/slack/*.txt) uploaded to S3 bucket via CloudFront distribution
  - Evidence: README.md#Notable Features:
- Automated updates of both data sources.: Automated updates of both data sources.
  - Evidence: README.md#Notable Features:
- Dashboard for tracking bot invocations for Slack and Amazon Q:: Dashboard for tracking bot invocations for Slack and Amazon Q:
  - Evidence: README.md#Notable Features:
- Aws Console -> Amazon Q Business -> Radiuss -> Analytics dashboard: Aws Console -> Amazon Q Business -> Radiuss -> Analytics dashboard
  - Evidence: README.md#Notable Features:
- Aws Console -> Cloudformation -> Stacks -> SlackStack -> Outputs -> AmazonQCloudwatchDashboardOutput: Aws Console -> Cloudformation -> Stacks -> SlackStack -> Outputs -> AmazonQCloudwatchDashboardOutput
  - Evidence: README.md#Notable Features:

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk-lib, aws-lambda-powertools, aws_xray_sdk, cdk-nag, constructs, pypandoc, pypandoc_binary
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.py, lambdas/documentation_processing/index.py, lambdas/documentation_processing/process.py, lambdas/documentation_processing/s3.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/Multi-Interface-Chatbot-using-Amazon-Q-and-Slack-with-CloudFront-Clickable-References/blob/main/README.md
- README SHA: bd286fc56a2c803ea8097e138d29ef72d09a060d
- Manifests: requirements.txt, lambdas/documentation_processing/requirements.txt, lambdas/metrics/requirements.txt, lambdas/slack_bot/requirements.txt, lambdas/slack_ingest/requirements.txt, lambdas/slack_processing/requirements.txt
- Sampled source files: app.py, lambdas/documentation_processing/index.py, lambdas/documentation_processing/process.py, lambdas/documentation_processing/s3.py
- Git tree state: captured
- Evidence fingerprint: f6f07633d95600bef1810a15a4c514fb8db01acbd9d7233dc00f58e1b69ee74f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
