# Alphabet (Google) — repository catalogue

Company account: [google](https://github.com/google)

**Inventory status:** not yet exhaustive. The list below contains only projects whose README has been reviewed and documented in this catalogue. It is not a complete organization listing.

| Repository | Purpose | Audit |
|---|---|---|
| [Guava](guava.md) ([upstream](https://github.com/google/guava)) | Google Core Libraries for Java: a set of reusable Java libraries for common data structures and utility functionality. | README reviewed |
| [LangExtract](langextract.md) ([upstream](https://github.com/google/langextract)) | A Python library that uses LLMs to extract structured information from unstructured text according to user-defined instructions, while grounding extracted details back to the source text. | README reviewed |


## Completeness

Do not treat this file as exhaustive until the full public repository listing for the verified company account has been retrieved with pagination and reconciled against these README-audited records.

## Additional README-reviewed repositories — 23 November 2026

5 additional project briefs were added in this batch. These are a reviewed subset, not a complete account inventory.

| Repository brief | Upstream | Purpose | Review status |
|---|---|---|---|
| [zx — JavaScript shell scripting utility](zx.md) | [https://github.com/google/zx](https://github.com/google/zx) | JavaScript wrappers for cross-platform shell command execution. | README reviewed |
| [Google Style Guides](styleguide.md) | [https://github.com/google/styleguide](https://github.com/google/styleguide) | Central index of Google language coding conventions and style guides. | README reviewed |
| [GoogleTest and GoogleMock](googletest.md) | [https://github.com/google/googletest](https://github.com/google/googletest) | C++ unit testing and mocking framework. | README reviewed |
| [LevelDB](leveldb.md) | [https://github.com/google/leveldb](https://github.com/google/leveldb) | Ordered key-value storage library with write batches and snapshots. | README reviewed |
| [Comprehensive Rust](comprehensive-rust.md) | [https://github.com/google/comprehensive-rust](https://github.com/google/comprehensive-rust) | Multi-day Rust course developed by Google's Android team. | README reviewed |

**Discovery sample:** [First ranked search page](../discovery/search-page-1-2026-11-23.json). Up to 100 search results; not exhaustive.

## Additional README-reviewed repositories — 23 November 2026 (continued)

| Repository brief | Upstream | Purpose | Review status |
|---|---|---|---|
| [FlatBuffers](flatbuffers.md) | [https://github.com/google/flatbuffers](https://github.com/google/flatbuffers) | FlatBuffers is a cross-platform serialization library designed for memory efficiency. Its central feature is allowing applications to access serialized data directly without first parsing or unpacking it, while retaining forward and backward compatibility across schema versions. | README reviewed |


## Additional Google Cloud account discovery — 24 November 2026

No manually interpreted project dossier has yet been added for the separate Google Cloud account. Google's official Cloud documentation links to public code samples in [GoogleCloudPlatform](https://github.com/GoogleCloudPlatform), including:

| Example repository | Language / purpose |
|---|---|
| [python-docs-samples](https://github.com/GoogleCloudPlatform/python-docs-samples) | Python code samples used on cloud.google.com |
| [golang-samples](https://github.com/GoogleCloudPlatform/golang-samples) | Go sample applications for Google Cloud |
| [nodejs-docs-samples](https://github.com/GoogleCloudPlatform/nodejs-docs-samples) | Node.js code samples |
| [java-docs-samples](https://github.com/GoogleCloudPlatform/java-docs-samples) | Java/Kotlin samples |
| [dotnet-docs-samples](https://github.com/GoogleCloudPlatform/dotnet-docs-samples) | .NET code samples |

These projects are maintained in a separate GitHub account and must be paginated independently from `google`.


## Google Cloud and Gemini README reviews — 24 November 2026

| Repository dossier | Upstream | Focus |
|---|---|---|
| [Online Boutique — Cloud-First Microservices Demo](online-boutique.md) | [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo) | A cloud-first web e-commerce demo application that lets users browse products, add items to a cart and complete a sample checkout. Google uses it to demonstrate application modernization and cloud-native deployment patterns; the README says it can run on any Kubernetes cluster. |
| [Generative AI on Google Cloud — Samples and Notebooks](google-cloud-generative-ai-samples.md) | [GoogleCloudPlatform/generative-ai](https://github.com/GoogleCloudPlatform/generative-ai) | A repository of notebooks, code samples, sample applications and other learning resources that demonstrate how to use, develop and manage generative-AI workflows on Google Cloud and the Gemini platform. |
| [Terraformer — Infrastructure-to-Code Import CLI](terraformer.md) | [GoogleCloudPlatform/terraformer](https://github.com/GoogleCloudPlatform/terraformer) | A Go command-line tool that generates Terraform configuration and state files from existing cloud and infrastructure resources (reverse Terraform), allowing teams to bring already-deployed infrastructure into an infrastructure-as-code workflow. |
| [kubectl-ai — LLM-Powered Kubernetes Assistant](kubectl-ai.md) | [GoogleCloudPlatform/kubectl-ai](https://github.com/GoogleCloudPlatform/kubectl-ai) | A command-line assistant that translates natural-language intent into Kubernetes operations. It can inspect and act on clusters through Kubernetes tooling, while allowing different hosted and local LLM providers. |
| [Agent Starter Pack — Archived Predecessor to Agents CLI](agent-starter-pack.md) | [GoogleCloudPlatform/agent-starter-pack](https://github.com/GoogleCloudPlatform/agent-starter-pack) | Agent Starter Pack was a collection of Google Cloud generative-AI agent templates intended to accelerate project creation and deployment with infrastructure, CI/CD, evaluation and observability scaffolding. Its current README is a migration notice rather than a full project guide. |
| [Agents CLI — Skills and CLI for Building Google Cloud Agents](agents-cli.md) | [google/agents-cli](https://github.com/google/agents-cli) | A command-line tool and skill suite that equips coding assistants with workflows for building, evaluating, deploying, publishing and observing agents on Google's Gemini platform and Google Cloud. The README emphasizes that Agents CLI is a tool for coding agents, not a coding agent itself. |
| [Gemini API Cookbook — Tutorials and Practical Examples](gemini-api-cookbook.md) | [google-gemini/cookbook](https://github.com/google-gemini/cookbook) | A structured learning resource containing hands-on notebooks, tutorials and examples for using the Gemini API, including multimodal inputs, agent workflows and practical application patterns. |

These seven records include active samples/tools and two archived/superseded projects. The lifecycle status is documented in each dossier rather than inferred from repository popularity.

## Manually reviewed technical briefs — 1 December 2026

| Repository brief | Upstream | Purpose and verified stack | Review |
|---|---|---|---|
| [Gson](google-gson.md) | [google/gson](https://github.com/google/gson) | Java JSON serialization/deserialization; Maven, Java 8+ runtime, JDK 17+ build, Gson generic/custom adapters. | Manual README/POM review |
| [Google Benchmark](google-benchmark.md) | [google/benchmark](https://github.com/google/benchmark) | C++ microbenchmark library; C++17, CMake, optional GoogleTest and libpfm. | Manual README/CMake review |
| [Filament](filament.md) | [google/filament](https://github.com/google/filament) | Real-time PBR renderer; C/C++, CMake, Java/JNI, JavaScript, OpenGL/Vulkan/Metal/WebGPU/WebGL. | Manual README/CMake review |
