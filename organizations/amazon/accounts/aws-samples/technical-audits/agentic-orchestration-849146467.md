# aws-samples/agentic-orchestration

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/agentic-orchestration
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:41:50+00:00

## Project purpose

This repository provides step-by-step instructions for creating a collaborative multi-agent system that leverages graph-based orchestration. It demonstrates how to combine Amazon Bedrock Agent with agents developed using open-source frameworks, enabling enhanced reasoning capabilities and seamless integration. The exercise will guide you through the process of building a reasoning orchestration system using Amazon Bedrock, Knowledge Bases for Amazon Bedrock and Agents for Amazon Bedrock as well as customer fine tuned models. We will also explore the integration of Bedrock agents with open source orchestration frameworks LangGgraph and CrewAI for dispatching and reasoning.

## Why this project is used

This repository provides step-by-step instructions for creating a collaborative multi-agent system that leverages graph-based orchestration. It demonstrates how to combine Amazon Bedrock Agent with agents developed using open-source frameworks, enabling enhanced reasoning capabilities and seamless integration. The exercise will guide you through the process of building a reasoning orchestration system using Amazon Bedrock, Knowledge Bases for Amazon Bedrock and Agents for Amazon Bedrock as well as customer fine tuned models. We will also explore the integration of Bedrock agents with open source orchestration frameworks LangGgraph and CrewAI for dispatching and reasoning.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, boto3, botocore, chromadb, ipywidgets, langchain, langchain-aws, langchain-community, langchain-core, langchain_huggingface, langgraph, opensearch-py, retrying, sec_api, setuptools, torch, tqdm, transformers, typing-extensions
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Reasoning-through-incentives/src/gvpo_trainer.py, Reasoning-through-incentives/src/train_gvpo.py, scripts/agent.py, scripts/bedrock.py

## Setup and usage

- Getting Started: Set up Amazon Bedrock: Follow the official Amazon Bedrock documentation to create your Bedrock environment and configure the necessary permissions and resources.
- Getting Started: Integrate Knowledge Bases: Explore the Knowledge Bases service and learn how to integrate it with your Bedrock-powered application. Ensure that your knowledge base is populated with relevant information to support your reasoning tasks.
- Getting Started: Utilize Langchain: Dive into the Langchain framework and understand how to use it to orchestrate the reasoning process. Explore the various Langchain components, such as agents, chains, and prompts, to build your reasoning system.
- Getting Started: Integrate Langgraph: Introduce Langgraph into your system to manage the agentic services involved in the reasoning process. Learn how to dispatch tasks and reason about the various components of your system using Langgraph.
- Getting Started: Develop your Reasoning Orchestration System: Combine the knowledge and tools you've acquired to build your reasoning orchestration system. Ensure that the different components (Bedrock, Knowledge Bases, Langchain, and Langgraph) work seamlessly together to provide the desired functionality.
- Getting Started: Test and Refine: Thoroughly test your reasoning orchestration system, and make any necessary adjustments to improve its performance and reliability.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/agentic-orchestration/blob/main/README.md
- README SHA: d15d0c6463652ad01eae6ea04f3c919c5138ce06
- Manifests: requirements.txt, Reasoning-through-incentives/requirements.txt
- Sampled source files: Reasoning-through-incentives/src/gvpo_trainer.py, Reasoning-through-incentives/src/train_gvpo.py, scripts/agent.py, scripts/bedrock.py
- Git tree state: captured
- Evidence fingerprint: 192e4db6f1b0e200f0ac092f167abba44927f38f958b1552cb580c0fd323c1e9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
