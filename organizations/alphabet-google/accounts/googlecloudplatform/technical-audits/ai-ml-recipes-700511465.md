# GoogleCloudPlatform/ai-ml-recipes

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/ai-ml-recipes
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:21:27+00:00

## Project purpose

AI/ML Recipes for Vertex AI, Serverless Spark and BigQuery open-source project is an effort to jumpstart your development of data processing and machine learning notebooks using VertexAI, BigQuery and Dataproc's distributed processing capabilities.

## Why this project is used

AI/ML Recipes for Vertex AI, Serverless Spark and BigQuery open-source project is an effort to jumpstart your development of data processing and machine learning notebooks using VertexAI, BigQuery and Dataproc's distributed processing capabilities.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: bigquery-jupyter-plugin, dataproc-spark-connect, dbt-core, dbt-spark, google-auth, google-cloud, google-cloud-dataproc, google-cloud-storage, google-genai, imblearn, jupyterlab, notebook, numpy, pandas, pyspark, scikit-learn, seaborn, streamlit
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .ci/scripts/enhance_notebook.py, .ci/scripts/generate_docs.py, .ci/scripts/validate_entries.py, notebooks/spark-hub-code-samples/51-dbt-pipelines/dbt_wrapper.py

## Setup and usage

- Usage in Vertex AI Workbench notebooks: These notebooks are available from within the Vertex AI Workbench notebooks environment.
- Usage in Vertex AI Workbench notebooks: Navigate to JupyterLab home screen and click on Notebooks to see the list of notebooks and a button for you to download/copy them into your environment.
- Usage in your local environment: 1) Install gcloud cli
- Usage in your local environment: 2) Run gcloud init to setup your default GCP configuration
- Usage in your local environment: 3) Clone this repository by running
- Usage in your local environment: git clone https://github.com/GoogleCloudPlatform/ai-ml-recipes.git
- Usage in your local environment: 4) Install requirements by running pip install -r requirements.txt
- Usage in your local environment: 5) For the **PySpark notebooks**, use one of the approaches using the *Dataproc Jupyter Plugin*:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/ai-ml-recipes/blob/main/README.md
- README SHA: 09bf8d5531b6000fc19512440dd81997ca60ab00
- Manifests: requirements.txt, notebooks/spark-hub-code-samples/51-dbt-pipelines/requirements.txt
- Sampled source files: .ci/scripts/enhance_notebook.py, .ci/scripts/generate_docs.py, .ci/scripts/validate_entries.py, notebooks/spark-hub-code-samples/51-dbt-pipelines/dbt_wrapper.py
- Git tree state: captured
- Evidence fingerprint: 97bc49c6c9c7eeb0c601c32029b1e18b3dc287e52675e3d4558e8c3791d7d7b4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
