---
repository: nloui/paperless-mcp
url: https://github.com/nloui/paperless-mcp
category: desktop-self-hosted
subcategory: document-ai-integrations
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json and root license inventory inspected
---

# nloui/paperless-mcp

**GitHub:** [https://github.com/nloui/paperless-mcp](https://github.com/nloui/paperless-mcp)  
**Category:** Desktop and self-hosted software / MCP connector for document management  
**Default branch:** `main`  
**Audit status:** Manual static review of the MCP server interface, npm manifest and license boundary. No Paperless-NGX server, MCP client or document operation was connected or executed.

## Technology stack

- **Runtime:** Node.js with TypeScript.
- **Package:** npm package `@nloui/paperless-mcp`, version 1.0.0 in the inspected `package.json`.
- **Dependencies:** Model Context Protocol SDK 1.11.1, Express 5.1, TypeScript 5.8.3 and Zod 3.24.
- **Integration:** Calls the Paperless-NGX REST API using the server URL and API token supplied in MCP configuration.
- **Testing:** The package manifest's test script currently exits with “no test specified”; an MCP Inspector workflow is provided.
- **License:** The package manifest declares ISC, but no root LICENSE file was present in the inspected listing.

## Core features

- Exposes Paperless-NGX document operations as MCP tools for AI assistants.
- Supports listing, retrieving, searching and downloading documents.
- Provides management operations for tags, correspondents, document types and other Paperless metadata.
- Includes bulk-edit actions, including tag changes, metadata updates, document reprocessing and deletion, according to the README.
- Can be configured in Claude Desktop or compatible MCP clients by providing the Paperless-NGX endpoint and API token.

## Why and how it is useful

Paperless-MCP is useful when a user wants an AI assistant to search and manage documents stored in an existing Paperless-NGX installation. It bridges the document-management API to MCP; it is not a document-management system or OCR/archive engine itself.

## Evidence and verification status

- [Upstream README](https://github.com/nloui/paperless-mcp/blob/main/README.md)
- [npm package manifest](https://github.com/nloui/paperless-mcp/blob/main/package.json)
- [Source tree](https://github.com/nloui/paperless-mcp/tree/main/src)
- Verified: npm package/version, Node/TypeScript and MCP dependencies, documented API operations, MCP configuration pattern and manifest license field.
- **Dependency caveat:** A running Paperless-NGX server and a valid API token are required. The connector does not provide storage, OCR, authentication or the Paperless server itself.
- **Permission caveat:** Tools include document download and destructive/bulk operations. Use a least-privilege Paperless API token, limit who can invoke the MCP server and require confirmation for deletion or large bulk edits.
- **License caveat:** The package manifest says ISC but no root LICENSE file was found in the inspected listing. Confirm the author's intended license and applicable dependency terms before redistribution.
- Not verified: MCP tool execution, Paperless API compatibility, token handling, destructive-operation safeguards, test coverage or production security.
