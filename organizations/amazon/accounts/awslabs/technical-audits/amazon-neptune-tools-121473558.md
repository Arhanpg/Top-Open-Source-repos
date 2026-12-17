# awslabs/amazon-neptune-tools

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-neptune-tools
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:54:55+00:00

## Project purpose

Utilities to enable loading data and building graph applications with Amazon Neptune.

## Why this project is used

Tools and utilities to enable loading data and building graph applications with Amazon Neptune.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Java, JavaScript, Shell, Jupyter Notebook
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-crypto/sha256-js, @aws-sdk/credential-providers, @smithy/signature-v4, airline, async, aws-kinesis-agg, beautifulsoup4, boto3, botocore, cachetools, certifi, commons-csv, dotenv-java, elasticsearch, eslint, gremlin, jackson-databind, jest, joda-time, junit, lombok, maven-clean-plugin, maven-compiler-plugin, maven-deploy-plugin, maven-install-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-resources-plugin, maven-shade-plugin, maven-site-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, neo4j-java-driver, neo4j-to-neptune, neptune, neptunedata, netty-nio-client, numpy, protobuf, python_dateutil, rdflib, requests, requests_aws4auth, retire, retrying, s3, s3-transfer-manager, six, snakeyaml, tabulate
- Build/package tools: npm-compatible manifest, Maven project manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: neptune-schema-stats/src/neptune_schema_stats/__main__.py, neo4j-to-neptune/src/main/java/com/amazonaws/services/neptune/ConvertCsv.java, neo4j-to-neptune/src/main/java/com/amazonaws/services/neptune/io/Directories.java, neo4j-to-neptune/src/main/java/com/amazonaws/services/neptune/io/Neo4jStreamWriter.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-neptune-tools/blob/master/README.md
- README SHA: 6f2ed55ecfd7ffdb9964a0deeb23750250c873a6
- Manifests: neo4j-to-neptune/pom.xml, neptune-gremlin-js/package.json, neptune-python-utils/setup.py, neptune-schema-stats/pyproject.toml, neptune-serverless-evaluator/requirements.txt, export-neptune-to-elasticsearch/lambda/requirements.txt
- Sampled source files: neptune-schema-stats/src/neptune_schema_stats/__main__.py, neo4j-to-neptune/src/main/java/com/amazonaws/services/neptune/ConvertCsv.java, neo4j-to-neptune/src/main/java/com/amazonaws/services/neptune/io/Directories.java, neo4j-to-neptune/src/main/java/com/amazonaws/services/neptune/io/Neo4jStreamWriter.java
- Git tree state: captured
- Evidence fingerprint: 19567317e663c55c953763de72ad5897dcf1546a19fba697479ff98c99b560d5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
