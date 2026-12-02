# IBM/Project_CodeNet

- Company: IBM (catalogue association; GitHub-account mapping remains unverified)
- GitHub account: [IBM](https://github.com/IBM)
- Repository: https://github.com/IBM/Project_CodeNet
- Default branch inspected: main
- Repository ID: 363800912
- Audit status: manual_reviewed
- Manual review scope: README inspected; dataset payloads and processing scripts were not downloaded or executed.
- Confidence: medium

## Project purpose

Project CodeNet is a large curated dataset created to support AI-for-Code research, benchmarking and experimentation. The README describes approximately 14 million code samples corresponding to around 4,000 coding problems.

## Why this project is used

It provides diverse source-code submissions and rich problem/submission metadata that researchers can use to train, evaluate and compare code-search, summarization, completion, translation and related AI-for-Code methods.

## Core features

- **Large multi-language code corpus:** README describes approximately 14 million code samples across more than 50 programming languages.
- **Problem collection and statements:** The dataset contains solutions for around 4,000 coding problems; over 90% of problems are described as having associated problem statements.
- **Submission metadata:** Metadata includes code size, memory footprint, CPU runtime and submission status/error type.
- **Benchmarking and experiments:** README provides links to models, experiments and benchmark use cases for AI-for-Code research.
- **Data retrieval and organization:** README documents dataset download, directory structure, naming conventions and relationships between problem metadata and individual source submissions.
- **Processing tools:** README contains sections for statistics, access/selection and preprocessing of source files.

## Technology stack

- Project type: dataset and benchmark resource, not a conventional runtime application or framework.
- Dataset content: source-code submissions in 50+ programming languages; dominant languages named by README include C++, C, Python and Java.
- Metadata: problem-level and submission-level structured metadata such as resource usage and acceptance/error status.
- Tools: README documents utilities for statistics, access/selection and preprocessing; implementation language/dependency details were not inspected.
- Storage/distribution: README provides dataset download guidance and Zenodo DOI linkage; full payload was not downloaded.

## Setup and usage

- README directs users to download the dataset and describes dataset overview, metadata and directory structure.
- README includes examples for resolving source files from metadata and retrieving metadata for source submissions.

## Limitations and caveats

- The dataset is large and must be handled with storage and preprocessing capacity appropriate to roughly 14 million samples.
- Dataset licenses, problem-source terms and submission provenance should be reviewed before redistributing or using subsets in research.
- No dataset archive was downloaded, no checksum was validated and no preprocessing pipeline was run.

## Evidence and provenance

- Upstream README: https://github.com/IBM/Project_CodeNet/blob/main/README.md
- Build/dependency manifest: Not applicable; dataset repository README inspected
- Repository name, owner and default branch cross-checked against GitHub repository search results.
- This dossier summarizes maintainer-documented functionality. No source build, runtime execution, tests, deployment, benchmark or security scan was performed.

## Company attribution note

The repository is published under the GitHub account shown above. The catalogue configuration currently marks this account-to-company mapping as unverified; this dossier therefore does not present the company relationship as independently verified.
