# GoogleCloudPlatform/dataproc-templates

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dataproc-templates
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:57:40+00:00

## Project purpose

> NOTE: > This repository has been archived (starting from Apr 30, 2026). Templates are still available to use. > Some of these templates are tested nightly on version 1.2 of Serverless for Apache Spark. If a different version is being used or if the specific template does not suit your needs, the recommended approach is to develop the Spark code with assistance from Google Gemini. This is elaborated further in Develop with Gemini.

## Why this project is used

Dataproc templates and pipelines for solving in-cloud data tasks

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Java, Jupyter Notebook, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: *, aopalliance, argcomplete, attrs, black, bleach, cachetools, caffeine, certifi, cffi, charset-normalizer, click, colorlog, commonmark, commons-cli, commons-codec, commons-compress, commons-csv, commons-io, conscrypt-openjdk-uber, coverage, cryptography, dataproc-templates, delta-spark_${scala.binary.version}, delta-spark_2.13, distlib, docutils, filelock, gax-bom, gcp-docuploader, gcp-releasetool, google-api-client, google-api-core, google-auth, google-auth-library-bom, google-cloud-bigquery, google-cloud-bigtable, google-cloud-core, google-cloud-pubsub, google-cloud-secret-manager, google-cloud-secretmanager, google-cloud-spanner, google-cloud-spanner-bom, google-cloud-spanner-jdbc, google-cloud-storage, google-crc32c, google-oauth-client, google-resumable-media, googleapis-common-protos, grpc-bom, guava, hbase-client, hbase-spark, hibernate-validator, hibernate-validator-cdi, iceberg-spark-runtime-${spark.major.version}_${scala.binary.version}, iceberg-spark-runtime-3.5_2.13, idna, importlib-metadata, jackson-annotations, jackson-bom, jackson-core, jackson-databind, jackson-dataformat-yaml, jacoco-maven-plugin, jakarta.el, jaraco-classes, javax.annotation-api, javax.inject, jeepney, jinja2, jnr-posix, json, json4s-jackson_${scala.binary.version}, jsr305, junit-jupiter, junit-jupiter-engine, kafka-clients, keyring, libraries-bom, log4j, logback-classic, markupsafe, maven-shade-plugin, maven-surefire-plugin, mock, mongo-spark-connector_2.13, more-itertools, mysql-connector-j, netty-bom, nox, numpy, packaging, pandas, papermill, pkginfo, platformdirs, postgresql, protobuf, protobuf-bom, protobuf-java, pyarrow, pyasn1, pyasn1-modules, pycparser, pygments, pyjwt, pyparsing, pyperclip, pyspark, pytest, pytest-cov, python-dateutil, readme-renderer, requests, requests-toolbelt, rfc3986, rich, rsa, secretstorage
- Build/package tools: Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: python/main.py, gemini-codegen/java/src/main/java/com/customer/app/CassandraToBigQuery.java, gemini-codegen/java/src/main/java/com/customer/app/CsvToKafka.java, gemini-codegen/java/src/main/java/com/customer/app/DeltaLakeToIceberg.java

## Setup and usage

- Getting Started: 1) Clone this repository
- Getting Started: git clone https://github.com/GoogleCloudPlatform/dataproc-templates.git
- Getting Started: 2) Obtain authentication credentials
- Getting Started: Create local credentials by running the following command and following the
- Getting Started: oauth2 flow (read more about the command here.
- Getting Started: gcloud auth application-default login
- Getting Started: Or manually set the GOOGLE_APPLICATION_CREDENTIALS environment variable
- Getting Started: to point to a service account key JSON file path.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dataproc-templates/blob/main/README.md
- README SHA: bab95a9922cd4a09e969357c1003be745ba06fc5
- Manifests: .kokoro/requirements.txt, java/pom.xml, notebooks/requirements.txt, python/requirements.txt, python/setup.py, gemini-codegen/java/pom.xml
- Sampled source files: python/main.py, gemini-codegen/java/src/main/java/com/customer/app/CassandraToBigQuery.java, gemini-codegen/java/src/main/java/com/customer/app/CsvToKafka.java, gemini-codegen/java/src/main/java/com/customer/app/DeltaLakeToIceberg.java
- Git tree state: captured
- Evidence fingerprint: 981f3356b2c89ea99f9c2e98a1fddeca05117c237a309a588d2795daf1b12837

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
