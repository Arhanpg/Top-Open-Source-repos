# aws-samples/amazon-bedrock-news-summarizer

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-bedrock-news-summarizer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:31:53+00:00

## Project purpose

Amazon bedrock project demonstrates how to add Bedrock Agent calling news data source from the web and integrating with Amazon Bedrock. The code fetch news from multiple RSS feeds, APIs and utilize Amazon Bedrock to process and generate list of news and summary based on the fetched news data. It integrates news data from RSS feeds from Cointelegraph, GNews and NewsAPI, formats it, and sends it to an Amazon Bedrock Anthropic Claude models(interchangeable) for summary of list of latest news.

## Why this project is used

Amazon bedrock project demonstrates how to add Bedrock Agent calling news data source from the web and integrating with Amazon Bedrock. The code fetch news from multiple RSS feeds, APIs and utilize Amazon Bedrock to process and generate list of news and summary based on the fetched news data. It integrates news data from RSS feeds from Cointelegraph, GNews and NewsAPI, formats it, and sends it to an Amazon Bedrock Anthropic Claude models(interchangeable) for summary of list of latest news.

## Core features

- **News Data Retrieval**: Fetch news from the RSS feeds, GNews and NewsAPI services. You can add or remove RSS feeds and APIs based on your requirememnts.: **News Data Retrieval**: Fetch news from the RSS feeds, GNews and NewsAPI services. You can add or remove RSS feeds and APIs based on your requirememnts.
  - Evidence: README.md#Features
- **Amazon Bedrock Integration**: Use Amazon Bedrock to invoke a machine learning model that processes news data.: **Amazon Bedrock Integration**: Use Amazon Bedrock to invoke a machine learning model that processes news data.
  - Evidence: README.md#Features
- **Modular Design**: Easily extendable for additional news sources like RSS feeds, news Apis by implementing a base news fetcher class.: **Modular Design**: Easily extendable for additional news sources like RSS feeds, news Apis by implementing a base news fetcher class.
  - Evidence: README.md#Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, feedparser, langchain, langchain-aws, newsapi-python, requests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py, news_fetchers.py

## Setup and usage

- Sample IAM Role for Amazon Bedrock Usage:: Here's an example of an IAM role JSON policy document that grants necessary permissions to use Amazon Bedrock, specifically tailored for allowing the invocation of models and managing API interactions:
- Sample IAM Role for Amazon Bedrock Usage:: "Version": "2012-10-17",
- Sample IAM Role for Amazon Bedrock Usage:: "Sid": "BedrockModelInvoke",
- Sample IAM Role for Amazon Bedrock Usage:: "bedrock:InvokeModel"
- Sample IAM Role for Amazon Bedrock Usage:: "arn:aws:bedrock:*:123456789012:model/*"
- Sample IAM Role for Amazon Bedrock Usage:: "Sid": "ManageAPIInteractions",
- Sample IAM Role for Amazon Bedrock Usage:: "bedrock:ListModelVersions",
- Sample IAM Role for Amazon Bedrock Usage:: 6. Security Considerations

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-bedrock-news-summarizer/blob/main/README.md
- README SHA: 9a0712a268753884c9978228efebe6af6c87095f
- Manifests: requirements.txt
- Sampled source files: main.py, news_fetchers.py
- Git tree state: captured
- Evidence fingerprint: 2a5cf4f8be69380509a41ea7b04b2dc93838297fbdea1b2d7392ed9cc6923ec0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
