# Azure/abfs-backport

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/abfs-backport
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:05:35+00:00

## Project purpose

The ABFS driver allows **Hadoop** clusters and those frameworks that utilize the **Hadoop FileSystem** to connect to their data that is stored in Azure Data Lake Storage Gen2 (ADLS). This driver has been committed into the Apache code repository since version 3.1.

## Why this project is used

This project will provide a bash script and the backported jar. The bash script will patch the cluster with the backported hadoop-azure jar.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: patch-cluster-node.sh

## Setup and usage

- Usage: patch-cluster-node.sh [-a] [-u HDFS_USER] [-t TARGET_VERSION] [-p DIRECTORY_PREFIX] [-P HDFS_DIRECTORY_PREFIX] [-R ROLLBACK_VERSION] [-?]
- Usage: -a Update HDFS contents. This switch should only be specified for ONE node in a cluster patch.
- Usage: -u HDFS_USER Specifies the user name with superuser privileges on HDFS. Applicable only if the -a switch is specified. The default value is hdfs.
- Usage: -p DIRECTORY_PREFIX Specifies a prefix that is specific to the Hadoop distro & version to search for files to patch. The default value is /
- Usage: -P HDFS_DIRECTORY_PREFIX Specifies a prefix that is specific to the Hadoop distro & version to search on HDFS for files to patch. The default value is /
- Usage: -R ROLLBACK_VERSION Rollback installation. Restores previously backed up versions of hadoop-azure jar file. Rollback for HDFS should follow same model as deployment. Specify the backup version for the rollback. Ex: Specify 2020-06-07-10-10-10 for the backup file named hadoop-azure.*.jar.original_2020-06-07-10-10-10

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/abfs-backport/blob/master/README.md
- README SHA: d63ba29b67363d7d8672e72f8ec9eb13e8198d3b
- Manifests: none
- Sampled source files: patch-cluster-node.sh
- Git tree state: captured
- Evidence fingerprint: d07eb672ef7a76f7c7727864e69653a89bfc21def22f4e67e43921cf69611ee4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
