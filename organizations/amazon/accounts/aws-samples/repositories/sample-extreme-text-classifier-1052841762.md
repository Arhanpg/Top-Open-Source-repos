# aws-samples/sample-extreme-text-classifier

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-extreme-text-classifier](https://github.com/aws-samples/sample-extreme-text-classifier)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-extreme-text-classifier/blob/main/README.md)
- README blob SHA: ea4646618e6d0fe390839ac7ddbd6cdc937f0520
- README bytes captured: 21353
- README truncated at capture limit: False
- Repository ID: 1052841762
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A Python text classifier for large-scale multi-class classification using Amazon Bedrock. Supports classification of 1000+ classes with LLM reranking and attribute validation.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:06:58+00:00

### Short excerpt (up to 300 words)

> **Large-Scale Classification**: Handle 1000+ 1. **Prerequisites**: Python 3.8+ The classifier uses a tech_dataset = generator.generate_dummy_dataset("software tools", See CONTRIBUTING for more

### README headings

- Extreme Text Classifier
- Features
- How It Works
- 1. 🔍 Semantic Search (Required)
- 2. 🎯 LLM Reranking (Optional)
- 3. ✅ Attribute Validation (Optional)
- Example in practice
- Why This Pipeline Works
- Installation
- Quick Start
- Basic Classification Examples
- 1. Basic Text Classification
- 2. Classification with Reranking
- 3. PDF Document Classification
- Attribute Validation Examples
- 4a. Simple Attribute Validation
- 4c. Generate Attributes with LLM
- Configure attribute generation
- Load existing classes from dataset
- Generate attributes for all classes (returns standard format)
- Save generated attributes
- 4d. Use Generated Attributes
- Convert generated attributes to standard format
- Reranking Models
- Dedicated Reranking Models
- Amazon Rerank
- Cohere Rerank
- Text-to-Text LLMs
- Amazon Nova family
- Anthropic Claude family

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Large-Scale Classification**: Handle 1000+

### Getting started and usage: Installation

> 1. **Prerequisites**: Python 3.8+

### Architecture and design: How It Works

> The classifier uses a

### Technology and requirements: Technology domain

> tech_dataset = generator.generate_dummy_dataset("software tools",

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 426,884 |
| TypeScript | 371,320 |
| Shell | 5,894 |
| JavaScript | 3,315 |
| HTML | 1,555 |
| CSS | 1,355 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, numpy, pillow, pymupdf, pypdf2, pytest, strands-agents
- requirements.txt (capture: captured) — dependency clues: Pillow, PyMuPDF, PyPDF2, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, fastapi, numpy, pydantic, pytest, python-multipart, strands-agents, uvicorn
- ui/frontend/package.json (capture: captured) — dependency clues: @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jest, @types/node, @types/react, @types/react-dom, @types/react-router-dom, autoprefixer, lucide-react, postcss, react, react-dom, react-router-dom, react-scripts, tailwindcss, typescript, web-vitals, zustand

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 11
- Forks at capture: 6
- Last updated: 2026-03-27T16:28:40Z
- Last pushed: 2026-02-14T09:22:02Z
- Topics: amazon-bedrock, attribute-validation, extreme-classification, large-scale-classification, llm, machine-learning, python, semantic-search, text-classification

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-extreme-text-classifier)
- [README](https://github.com/aws-samples/sample-extreme-text-classifier/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-extreme-text-classifier/issues)
- [Releases](https://github.com/aws-samples/sample-extreme-text-classifier/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
