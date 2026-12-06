# aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud](https://github.com/aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud/blob/main/README.md)
- README blob SHA: c5ed7679ebf034355ce532a13dc023d8a944b6e8
- README bytes captured: 34759
- README truncated at capture limit: False
- Repository ID: 815385323
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T01:06:41+00:00

### Short excerpt (up to 300 words)

> Many organizations are seeking This chatbot uses the The architecture makes use See CONTRIBUTING for more

### README headings

- RAG Chatbot with Amazon Bedrock, OpenSearch and document summaries in AWS GovCloud
- Overview
- Goals
- Architecture
- Semantic search capability
- Document summary Retrieval Augmented Generation (RAG) technique
- Search based on document age
- Guardrails to filter harmful content
- Deployment options
- Development and testing deployment
- To deploy for development and testing, the following steps are required:
- Production-like deployment
- To deploy production-like, the following steps are required:
- Choice of foundation models for Q&A
- Tunable parameters
- [/cloudformation/chatbot_demo_cfn.yml](https://github.com/aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud/blob/main/cloudformation/chatbot_demo_cfn.yml)
- [/containers/streamlit/rag_search.cfg](https://github.com/aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud/blob/main/containers/streamlit/rag_search.cfg)
- [/containers/lambda_index/index_documents_helper.py](https://github.com/aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud/blob/main/containers/lambda_index/index_documents_helper.py)
- [/containers/lambda_index/app.py](https://github.com/aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud/blob/main/containers/lambda_index/app.py)
- Document index status feature
- Bedrock invocations CloudWatch dashboard feature
- Markdown S3 key to weblink reference feature
- Cleanup
- Supported region
- Contributors
- Acknowledgements
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Many organizations are seeking

### Features and capabilities: Semantic search capability

> This chatbot uses the

### Architecture and design: Architecture

> The architecture makes use

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 131,591 |
| Python | 59,032 |
| Shell | 14,732 |
| Dockerfile | 1,639 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- containers/lambda_index/Dockerfile (capture: captured)
- containers/lambda_index/requirements.txt (capture: captured) — dependency clues: langchain-text-splitters, opensearch-py, pypdf, python-docx
- containers/lambda_setup_opensearch/Dockerfile (capture: captured)
- containers/lambda_setup_opensearch/requirements.txt (capture: captured) — dependency clues: accelerate, cfnresponse, deprecated, opensearch-py-ml, pandas, sentence-transformers, temp
- containers/streamlit/Dockerfile (capture: captured)
- containers/streamlit/requirements.txt (capture: captured) — dependency clues: boto3, deprecated, opensearch-py, opensearch-py-ml, pandas, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 11
- Forks at capture: 4
- Last updated: 2026-05-01T02:00:03Z
- Last pushed: 2024-10-06T18:51:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud)
- [README](https://github.com/aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud/blob/main/README.md)
- [Issues](https://github.com/aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud/issues)
- [Releases](https://github.com/aws-samples/rag-chatbot-with-bedrock-opensearch-and-document-summaries-in-govcloud/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
