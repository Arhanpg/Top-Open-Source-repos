# awslabs/aws-serverless-twitter-event-source

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-serverless-twitter-event-source
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:14:43+00:00

## Project purpose

This serverless app turns a twitter search query into an AWS Lambda event source by invoking a given lambda function to process tweets found by search. It works by periodically polling the freely available public Twitter Standard Search API and invoking a lambda function you provide to process tweets found.

## Why this project is used

A serverless app that periodically polls the public Twitter Standard Search API and invokes a given lambda function to process new tweets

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

Architecture is not interpreted in evidence-only mode. Sampled source files: app/checkpoint.py, app/lambdainit.py, app/poller.py, app/twitter_proxy.py

## Setup and usage

- Installation Steps: This app is meant to be used as part of a larger application, so the recommended way to use it is to embed it as a nested app in your serverless application. To do this, paste the following into your SAM template:
- Installation Steps: Type: AWS::Serverless::Application
- Installation Steps: ApplicationId: arn:aws:serverlessrepo:us-east-1:077246666028:applications/aws-serverless-twitter-event-source
- Installation Steps: SemanticVersion: 2.0.0
- Installation Steps: # Non-URL-encoded search text poller should use when querying Twitter Search API.
- Installation Steps: SearchText: '#serverless -filter:nativeretweets'
- Installation Steps: # Name of lambda function that should be invoked to process tweets. Note, this must be a function name and not a function ARN.
- Installation Steps: TweetProcessorFunctionName: !Ref MyFunction

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-serverless-twitter-event-source/blob/master/README.md
- README SHA: f7746c2cbc16b92ce3a923a802bc650f638e6e50
- Manifests: Makefile
- Sampled source files: app/checkpoint.py, app/lambdainit.py, app/poller.py, app/twitter_proxy.py
- Git tree state: captured
- Evidence fingerprint: d17a85b93cdf6503f98797ddfc1b69134e5c2ec74597fee38b5225389865b85d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
