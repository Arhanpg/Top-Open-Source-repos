---
repository: usememos/memos
url: https://github.com/usememos/memos
category: desktop-self-hosted
subcategory: notes-and-knowledge
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, go.mod, MIT LICENSE and deployment model inspected
---

# usememos/memos

**GitHub:** [https://github.com/usememos/memos](https://github.com/usememos/memos)  
**Category:** Desktop and self-hosted software / personal note-taking and knowledge management  
**Default branch:** `main`  
**Audit status:** Manual static review of the self-hosted notes application, Go dependency manifest and license. No Memos instance or synchronization workflow was deployed.

## Technology stack

- **Language/runtime:** Go 1.27.4 in the inspected `go.mod`.
- **Backend:** Go application with database adapters for SQLite, PostgreSQL and MySQL.
- **Frontend:** Web application with Markdown editing and timeline interface.
- **Integrations:** S3-compatible object storage, OAuth/JWT, OpenAI/Anthropic/Google GenAI SDKs and an MCP SDK appear in the dependency manifest.
- **Deployment:** Docker image and Docker Compose/Kubernetes/binary installation paths are documented.
- **License:** MIT.

## Core features

- Self-hosted note-taking app for short memos and longer Markdown entries.
- Organizes notes in a personal timeline and links related memos through tags.
- Supports private and shared notes, including controlled public sharing.
- Stores its data on the user's own server; README identifies the persistent data directory for backup.
- Offers a minimal interface and deployment choices ranging from Docker to Kubernetes/plain binary.
- Current source includes connectors for databases, object storage and AI/MCP integrations.

## Why and how it is useful

Memos is useful for lightweight personal or team knowledge capture when users want a simple timeline rather than a complex workspace/wiki. Its self-hosted model gives the operator control over the data location and backup process.

## Evidence and verification status

- [Upstream README](https://github.com/usememos/memos/blob/main/README.md)
- [Go module](https://github.com/usememos/memos/blob/main/go.mod)
- [MIT LICENSE](https://github.com/usememos/memos/blob/main/LICENSE)
- [Deployment documentation](https://usememos.com/docs/deploy)
- Verified: Go version, database/object-storage/AI SDK dependencies, Docker quick start, personal timeline/sharing features and MIT license.
- **Data ownership caveat:** Self-hosting moves responsibility for backups, updates, access control and storage security to the operator. The README highlights the persistent data directory as the key backup location.
- **Privacy caveat:** Optional AI integrations and external object storage can move content or metadata outside the local instance. Review enabled providers and configuration before storing sensitive notes.
- Not verified: backup/restore, access control, synchronization, data export, AI feature behavior or production security.
