# Azure/spark-azure-encryption

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/spark-azure-encryption](https://github.com/Azure/spark-azure-encryption)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/spark-azure-encryption/blob/main/README.md)
- README blob SHA: 11ee372a0980b667eb2897e4422e2f49ed6acf65
- README bytes captured: 15549
- README truncated at capture limit: False
- Repository ID: 608400998
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A set of example Java classes for handling encrypting and decrypting data via Spark UDFs

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T07:11:31+00:00

### Short excerpt (up to 300 words)

> If you're running your

### README headings

- Data Encryption using Azure Key Vault / Managed HSM via Spark UDFs
- What's in this repository?
- Problem Statement
- Solution Architecture
- Important: Before you begin
- Core Components
- Performance
- Cost
- Deploying This Solution
- Creating a Service Principal and Assign Permissions
- Compiling the JAR
- Adding the JAR/Classes to your Classpath
- Configure your Spark Environment Variables
- Register the UDF(s)
- Encrypting Data
- ... assuming df is a data frame with a column we want to encrypt
- we can use the UDF in combination with expr() to pass in the column you want to encrypt, and the key URI you want to use.
- Decrypting Data
- ... assuming df is a data frame with a column we want to decrypt
- we can use the UDF in combination with expr() to pass in the column you want to decrypt, and the key URI you want to use.
- Additional Considerations
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Solution Architecture

> If you're running your

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 26,509 |
| Java | 3,257 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: azure-identity, azure-security-keyvault-keys, azure-security-keyvault-secrets, crypto, maven-assembly-plugin, maven-clean-plugin, maven-compiler-plugin, maven-deploy-plugin, maven-install-plugin, maven-jar-plugin, maven-project-info-reports-plugin, maven-resources-plugin, maven-site-plugin, maven-surefire-plugin, spark-sql_2.12

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 1
- Forks at capture: 5
- Last updated: 2026-06-15T09:38:10Z
- Last pushed: 2024-06-11T20:13:37Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/spark-azure-encryption)
- [README](https://github.com/Azure/spark-azure-encryption/blob/main/README.md)
- [Issues](https://github.com/Azure/spark-azure-encryption/issues)
- [Releases](https://github.com/Azure/spark-azure-encryption/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
