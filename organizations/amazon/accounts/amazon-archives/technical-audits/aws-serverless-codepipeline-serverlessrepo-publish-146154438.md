# amazon-archives/aws-serverless-codepipeline-serverlessrepo-publish

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-serverless-codepipeline-serverlessrepo-publish
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T16:09:39+00:00

## Project purpose

This is a serverless app that provides automated publishing of serverless applications to the AWS Serverless Application Repository (SAR) via AWS CodePipeline. See this tutorial for a step-by-step walkthrough.

## Why this project is used

This is a serverless app that publishes applications to AWS Serverless Application Repository. This app creates a Lambda function that a user can then use as an Invoke action target in their CodePipeline.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/codepipelinehelper.py, src/config.py, src/handler.py, src/lambdainit.py

## Setup and usage

- Installation Instructions: For a step-by-step walkthrough of using this app with AWS CodePipeline, see this tutorial.
- Installation Instructions: You can also embed this app in the same SAM template that defines your CodePipeline and artifact store bucket using nested apps. Below is a SAM template snippet that nests AWS CodePipeline SAR Auto-Publish app and creates a three-stage (Source, Build, Deploy) pipeline:
- Installation Instructions: AWSTemplateFormatVersion: '2010-09-09'
- Installation Instructions: Transform: 'AWS::Serverless-2016-10-31'
- Installation Instructions: CodePipelineServerlessRepoPublishApp:
- Installation Instructions: Type: 'AWS::Serverless::Application'
- Installation Instructions: ApplicationId: 'arn:aws:serverlessrepo:us-east-1:077246666028:applications/aws-serverless-codepipeline-serverlessrepo-publish'
- Installation Instructions: SemanticVersion: 1.0.0

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-serverless-codepipeline-serverlessrepo-publish/blob/master/README.md
- README SHA: a42434b53ce47e61c792ff33680856113eb8794c
- Manifests: Makefile, test/integration/testdata/Makefile
- Sampled source files: src/codepipelinehelper.py, src/config.py, src/handler.py, src/lambdainit.py
- Git tree state: captured
- Evidence fingerprint: f4e8bc912df992d342bb3299534fe0585b4078c13dc1c1de3924570c449c12d9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
