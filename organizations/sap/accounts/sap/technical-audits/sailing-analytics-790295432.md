# SAP/sailing-analytics

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/sailing-analytics
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:14:12+00:00

## Project purpose

You're looking at the "downstream" repository whose "upstream" lives as Eclipse Azimuth Sailing Analytics. For any usual development activity, issue reporting, or pull requests, please refer to the upstream project. This downstream repository only contains SAP-specific branding, naming, or interfacing with other SAP technology such as a HANA Cloud data extractor.

## Why this project is used

The Sailing Analytics, formerly known as the "SAP Sailing Analytics," are a solution for portraying and analyzing sailing regattas, support training scenarios, and power the vast archive at https://sapsailing.com.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, JavaScript, HTML, Objective-C, Shell, Swift, CSS, Python, Go, Jupyter Notebook, Mustache, Ruby, C, Go Template, Ada, Makefile, R, Dockerfile, Vim Script
- Frameworks/libraries: Unknown / not established
- Dependency names: @sap/hdi-deploy, android, android-maven-plugin, android-sdk-linux, build-tools-linux, install-android-sdk, maven-antrun-plugin, maven-dependency-plugin, platform-tools-linux, workspace
- Build/package tools: Gradle build file, Docker build configuration, Bundler manifest, npm-compatible manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: java/com.tractrac.clientmodule/src/com/tractrac/subscription/app/tracapi/Main.java, configuration/aws-automation/lib/build-config.sh, configuration/aws-automation/lib/functions_app.sh, configuration/aws-automation/lib/functions_ec2.sh

## Setup and usage

- Quick Start with Docker Compose: To run the latest release build (currently available for linux/amd64 and linux/arm64 architectures), try this:
- Quick Start with Docker Compose: wget "https://github.com/SAP/sailing-analytics/raw/refs/heads/main/docker/docker-compose.yml"
- Quick Start with Docker Compose: Based on the docker/docker-compose.yml definition you should end up with three running Docker containers:
- Quick Start with Docker Compose: - a MongoDB server, listening on default port 27017
- Quick Start with Docker Compose: - a RabbitMQ server, listening on default port
- Quick Start with Docker Compose: - a Sailing Analytics server, listening for HTTP requests on port 8888 and for telnet connections to the OSGi console on port 14888
- Quick Start with Docker Compose: Try a request to http://127.0.0.1:8888/index.html or http://127.0.0.1:8888/gwt/status to see if things worked. The default login to your local administration console at http://127.0.0.1:8888/gwt/AdminConsole.html uses the user name admin with password admin.
- Quick Start with Docker Compose: To use Java 25, use the docker-compose-25.yml file instead:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/sailing-analytics/blob/main/README.md
- README SHA: 17846090f92babf516632f32541f7cba0cdb683a
- Manifests: build.gradle, Gemfile, pom.xml, db/package.json, docker/Dockerfile, install-android-sdk/pom.xml
- Sampled source files: java/com.tractrac.clientmodule/src/com/tractrac/subscription/app/tracapi/Main.java, configuration/aws-automation/lib/build-config.sh, configuration/aws-automation/lib/functions_app.sh, configuration/aws-automation/lib/functions_ec2.sh
- Git tree state: captured
- Evidence fingerprint: 82d163c5e4e4fee5afb64924fa3493c34841458f5671f81feab57dee682e3dab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
