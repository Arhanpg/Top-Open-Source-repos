# Azure Pipelines Tasks — Built-in CI/CD Task Implementations

- **Company association:** Microsoft
- **Upstream:** [microsoft/azure-pipelines-tasks](https://github.com/microsoft/azure-pipelines-tasks)
- **Default branch inspected:** `master`
- **Review status:** Manual README and package manifest review
- **License:** MIT
- **Evidence:** [README](https://github.com/microsoft/azure-pipelines-tasks/blob/master/README.md) · [package.json](https://github.com/microsoft/azure-pipelines-tasks/blob/master/package.json)

## What the repository is about

This repository contains task implementations supplied out of the box with Azure Pipelines and Team Foundation Server. The README also presents the code as an open example of how developers can write reusable custom pipeline tasks.

A task is described as a tool runner: for example, it can invoke MSBuild or VSTest, handle standard output/error and publish timeline records expected by the build system.

## Why pipeline authors use it

Azure Pipelines users rely on tasks to package common build, test, deployment and tool-invocation workflows into reusable units. Developers can also study the implementations when building custom tasks or extensions for internal delivery systems.

## Core features documented upstream

1. **Built-in task catalog:** supplies task implementations for Azure Pipelines and Team Foundation Server.
2. **Tool execution integration:** tasks run tools such as MSBuild and VSTest and communicate results to pipeline infrastructure.
3. **Timeline reporting:** task runners can turn tool output and return codes into pipeline timeline records.
4. **Credential-aware pipeline integration:** the README notes that tasks can access credentials to write back to TFS/Azure Pipelines.
5. **Custom task development examples:** the repository illustrates patterns for writing and packaging reusable tasks.
6. **Cross-platform CI:** the README shows build/test pipelines for Windows, macOS and Linux.
7. **Deprecation notices:** deprecated tasks are identified and include warnings before removal; the README documents common reasons and directs users to migration guidance.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Main package ecosystem | Node.js / npm |
| Language / tooling | TypeScript is a declared development dependency; JavaScript is used by the package build scripts |
| Build and task packaging | Node-based `make.js` scripts |
| Pipeline integration | Azure DevOps / Azure Pipelines task execution and extension packaging |
| Selected manifest dependencies | azure-devops-node-api, esbuild, fast-xml-parser, js-yaml, minimatch, Mocha, node-fetch, ShellJS, typed-rest-client |
| Package manager | npm package scripts; pnpm is declared as a development dependency |

The root package manifest contains many developer/build dependencies. They should not all be assumed to be required at runtime by every individual pipeline task.

## Lifecycle and adoption considerations

The README explicitly warns that some tasks are deprecated and no longer actively maintained. It recommends migration to replacements before the stated removal window. A task that still exists in the repository should not automatically be assumed supported for new pipeline definitions.

## Practical fit

This repository is useful to understand Azure Pipelines task architecture, implement custom task runners and inspect the official task implementations used by Azure DevOps build/release pipelines. For ordinary pipeline authoring, users generally consume the published tasks through pipeline YAML rather than building this monorepo.

## Review boundary

This brief is based on the upstream README and root package.json. Individual task folders, task manifests and runtime implementations were not audited, and no task was packaged or executed.

## Upstream references

- [Repository](https://github.com/microsoft/azure-pipelines-tasks)
- [README](https://github.com/microsoft/azure-pipelines-tasks/blob/master/README.md)
- [Package manifest](https://github.com/microsoft/azure-pipelines-tasks/blob/master/package.json)
- [Azure Pipelines documentation](https://learn.microsoft.com/azure/devops/pipelines/)
