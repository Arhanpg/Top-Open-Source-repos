# microsoft/fabric_data_agent_client

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/fabric_data_agent_client](https://github.com/microsoft/fabric_data_agent_client)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/fabric_data_agent_client/blob/main/README.md)
- README blob SHA: 2810ce3fbd1aaf55fbc59606a6eb2ff22a8ffd8f
- README bytes captured: 15598
- README truncated at capture limit: False
- Repository ID: 1041137288
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

a sample to call a fabric data agent outside of fabric

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T22:51:15+00:00

### Short excerpt (up to 300 words)

> This client enables you 🔐 **Interactive Browser Authentication** 1. Clone or download Python 3.7+ Azure tenant Authentication tokens are handled

### README headings

- Fabric Data Agent External Client
- Overview
- Features
- Requirements
- Installation
- Configuration
- Option 1: Environment Variables
- Option 2: .env File
- Option 3: Direct Configuration
- Usage
- Basic Usage
- Initialize the client (will open browser for authentication)
- Ask a simple question
- Thread Management and Conversation Persistence
- Creating and Managing Threads
- Method 1: Let the client manage thread creation
- Each call creates a new thread (no conversation history) unless you specify an existing thread name
- Method 2: Use named threads for conversation persistence or managing multiple threads
- First question creates the thread
- Follow-up questions maintain context
- Advanced Thread Management
- Explicitly create or retrieve a thread
- Use the thread for multiple related questions
- Thread Management Best Practices
- Getting Detailed Run Information with SQL Query Extraction (Experimental - relies on parsing response)
- Get detailed run information including steps and SQL queries for lakehouse data sources
- Check if SQL queries were extracted (indicates lakehouse data source)
- Getting Raw Run Response
- Get raw response data for advanced analysis
- Thread Management

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This client enables you

### Features and capabilities: Features

> 🔐 **Interactive Browser Authentication**

### Getting started and usage: Installation

> 1. Clone or download

### Technology and requirements: Requirements

> Python 3.7+ Azure tenant

### Limitations and security: Security Notes

> Authentication tokens are handled

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 57,284 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: azure-identity, openai, python-dotenv

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 36
- Forks at capture: 19
- Last updated: 2026-10-22T23:14:27Z
- Last pushed: 2026-10-22T19:04:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/fabric_data_agent_client)
- [README](https://github.com/microsoft/fabric_data_agent_client/blob/main/README.md)
- [Issues](https://github.com/microsoft/fabric_data_agent_client/issues)
- [Releases](https://github.com/microsoft/fabric_data_agent_client/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
