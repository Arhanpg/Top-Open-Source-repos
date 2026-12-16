# GoogleCloudPlatform/ai-ml-recipes

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/ai-ml-recipes
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T08:09:47+00:00

## Project purpose

AI/ML Recipes for Gemini Enterprise, Managed Service for Apache Spark, and BigQuery is an open-source repository to jumpstart data processing, machine learning, and generative AI notebooks using **Gemini Enterprise** (formerly Vertex AI), **BigQuery**, and **Managed Service for Apache Spark** (serverless, formerly Dataproc Serverless).

## Why this project is used

AI/ML Recipes for Vertex AI, Serverless Spark and BigQuery open-source project is an effort to jumpstart your development of data processing and machine learning notebooks using VertexAI, BigQuery and Dataproc's distributed processing capabilities.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: bigframes, bigquery-jupyter-plugin, dataproc-spark-connect, dbt-core, dbt-spark, google-auth, google-cloud-bigquery, google-cloud-dataproc, google-cloud-spark-connect, google-cloud-storage, google-genai, jupyterlab, matplotlib, nbformat, notebook, numpy, pandas, pyspark, scikit-learn, seaborn, streamlit
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .ci/scripts/_git_utils.py, .ci/scripts/add_notebook_entry.py, .ci/scripts/validate_entries.py, .ci/scripts/validate_licenses.py

## Setup and usage

- Usage in Gemini Enterprise Workbench notebooks: These notebooks are available from within the **Gemini Enterprise Workbench** (formerly Vertex AI Workbench) notebooks environment.
- Usage in Gemini Enterprise Workbench notebooks: Navigate to the JupyterLab home screen and click on **Notebooks** to browse the templates and copy them into your environment.
- Usage in your local environment: 1) Install the Google Cloud CLI (gcloud)
- Usage in your local environment: 2) Run gcloud init and gcloud auth application-default login to set up your default Google Cloud configuration
- Usage in your local environment: 3) Clone this repository:
- Usage in your local environment: git clone https://github.com/GoogleCloudPlatform/ai-ml-recipes.git
- Usage in your local environment: 4) Install requirements:
- Usage in your local environment: pip install -r requirements.txt

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/ai-ml-recipes/blob/main/README.md
- README SHA: 66b2374983c97c6b755f02ed8ac3c79155a52a7b
- Manifests: requirements.txt, notebooks/spark-hub-code-samples/51-dbt-pipelines/requirements.txt
- Sampled source files: .ci/scripts/_git_utils.py, .ci/scripts/add_notebook_entry.py, .ci/scripts/validate_entries.py, .ci/scripts/validate_licenses.py
- Git tree state: captured
- Evidence fingerprint: f9714df0b3152de8f792bbdc6746aac20be70c6492a4d5046f2b92fb26778f51

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
