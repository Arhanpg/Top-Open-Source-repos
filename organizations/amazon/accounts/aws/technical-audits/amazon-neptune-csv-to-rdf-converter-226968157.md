# aws/amazon-neptune-csv-to-rdf-converter

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-neptune-csv-to-rdf-converter
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:51:29+00:00

## Project purpose

A tool for Amazon Neptune that converts property graphs stored as comma separated values into RDF graphs.

## Why this project is used

Amazon Neptune CSV to RDF Converter is a tool for Amazon Neptune that converts property graphs stored as comma separated values into RDF graphs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-neptune-csv2rdf, commons-csv, exec-maven-plugin, jackson-databind, jackson-dataformat-properties, junit-jupiter-api, log4j-slf4j-impl, lombok, maven-deploy-plugin, maven-enforcer-plugin, maven-failsafe-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-project-info-reports-plugin, maven-release-plugin, maven-shade-plugin, maven-site-plugin, maven-source-plugin, maven-surefire-plugin, nexus-staging-maven-plugin, picocli, rdf4j-rio-api, rdf4j-rio-nquads, slf4j-api
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/software/amazon/neptune/csv2rdf/Csv2Rdf.java, src/main/java/software/amazon/neptune/csv2rdf/Csv2RdfException.java, src/main/java/software/amazon/neptune/csv2rdf/NeptuneCsvHeader.java, src/main/java/software/amazon/neptune/csv2rdf/NeptuneCsvInputParser.java

## Setup and usage

- Usage: Amazon Neptune CSV to RDF Converter is a Java library for converting a property graph stored in
- Usage: CSV files to RDF. It expects an input directory containing the CSV files, an output directory, and an
- Usage: optional configuration file. The output directory will be created if it does not exist.
- Usage: See Gremlin Load Data Format
- Usage: about the input and RDF 1.1 N-Quads about the output format.
- Usage: The input files need to be UTF-8 encoded. The same encoding is used for the output files.
- Usage: The library is available as executable Jar file and can be run from the command line by java -jar amazon-neptune-csv2rdf.jar -i -o . Use java -jar amazon-neptune-csv2rdf.jar -h to see all options:
- Usage: Usage: java -jar amazon-neptune-csv2rdf.jar [-hV] [-c= ]

## Limitations and caveats

- Known Limitations: The general mapping from property graph vertices and edges is done individually for each CSV line in order to avoid
- Known Limitations: loading the whole CSV file into memory. However, that means that properties being defined on different lines are not joined
- Known Limitations: and cardinality constraints cannot be checked. For example, the RDF mapping (using the simplified namespaces from the small
- Known Limitations: example above) of the following property graph
- Known Limitations: * should reject the statement "tomorrow" because edge properties have *single*
- Known Limitations: * should contain only one statement (however, RDF joins multiple equal
- Known Limitations: statements into one), and
- Known Limitations: * should not generate the statement because

## Evidence and provenance

- README: https://github.com/aws/amazon-neptune-csv-to-rdf-converter/blob/master/README.md
- README SHA: 050ac890a5470649437b506dd4cb79db939b5308
- Manifests: pom.xml
- Sampled source files: src/main/java/software/amazon/neptune/csv2rdf/Csv2Rdf.java, src/main/java/software/amazon/neptune/csv2rdf/Csv2RdfException.java, src/main/java/software/amazon/neptune/csv2rdf/NeptuneCsvHeader.java, src/main/java/software/amazon/neptune/csv2rdf/NeptuneCsvInputParser.java
- Git tree state: captured
- Evidence fingerprint: 0fb752cf8dc22cada8dad3bb1cf7274c3ed362b0ca012aa4f01bf2586b685406

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
