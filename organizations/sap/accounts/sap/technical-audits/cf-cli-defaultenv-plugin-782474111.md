# SAP/cf-cli-defaultenv-plugin

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cf-cli-defaultenv-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:28:54+00:00

## Project purpose

This Cloud Foundry CLI plugin is designed to support local development of multi-target applications (MTAs) in Cloud Foundry. The default-env command creates a local default-env.json file containing the environment variables of a specified Cloud Foundry application. These variables typically include connection details for bound Cloud Foundry services such as SAP HANA HDI Containers, XSUAA (User Account and Authentication), and intra-MTA destinations defined in the mta.yaml file. The environment variables written to default-env.json include VCAP_APPLICATION, VCAP_SERVICES and destinations. The default-env.json file is used by @sap/approuter and @sap/hdi-deploy when running locally and it's also possible to use default-env.json from your own Node.js applications via @sap/xsenv as follows:

## Why this project is used

A Cloud Foundry CLI plugin to create a default-env.json file from the Cloud Foundry Environment.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go
- Frameworks/libraries: Unknown / not established
- Dependency names: code.cloudfoundry.org/cli, github.com/cloudfoundry/go-cfclient/v3, github.com/codegangsta/inject, github.com/davecgh/go-spew, github.com/fsnotify/fsnotify, github.com/go-martini/martini, github.com/martini-contrib/render, github.com/onsi/ginkgo, github.com/onsi/gomega, github.com/oxtoacart/bpool, github.com/pmezard/go-difflib, github.com/stretchr/testify, golang.org/x/oauth2, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: DefaultEnv_plugin.go

## Setup and usage

- Download and Installation: Check if you have a previous version installed by running cf plugins. If the DefaultEnv plugin is already installed, you need to uninstall it first and then to install the new version. You can uninstall the plugin by running cf uninstall-plugin DefaultEnv.
- Manual Installation: You can install any version of the plugin by manually downloading it from the releases page and installing the binaries for your specific operating system.
- Manual Installation: The latest version of the plugin can be downloaded from the project's releases page. Download the plugin for your platform (Darwin, Linux, Windows) and install it using the following command:
- Manual Installation: cf install-plugin https://github.com/SAP/cf-cli-defaultenv-plugin/releases/latest/download/DefaultEnv.osx
- Manual Installation: cf install-plugin https://github.com/SAP/cf-cli-defaultenv-plugin/releases/latest/download/DefaultEnv.linux64
- Manual Installation: > If you are running on a Unix-based system, you may need to make the plugin executable before installing it.
- Usage: The DefaultEnv CF plugin supports the following commands:
- Usage: | Command Name | Command Description |

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/cf-cli-defaultenv-plugin/blob/main/README.md
- README SHA: 9f48b95588daa28084009ac68a5439ed720586a6
- Manifests: go.mod
- Sampled source files: DefaultEnv_plugin.go
- Git tree state: captured
- Evidence fingerprint: f075bc8c9f891d05498e2b13663d0aa6d3e0daa3a5c7777d18446f2da364293e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
