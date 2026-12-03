---
repository: pocketbase/pocketbase
url: https://github.com/pocketbase/pocketbase
category: web-development
subcategory: embedded-backend
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, go.mod, MIT LICENSE and archived repository status inspected
---

# pocketbase/pocketbase

**GitHub:** [https://github.com/pocketbase/pocketbase](https://github.com/pocketbase/pocketbase)  
**Category:** Web development / embedded Go backend and BaaS  
**Default branch:** master  
**Repository status:** Archived GitHub source repository; README points to a new project location at https://ganigeorgiev.com/pocketbase/pocketbase  
**Audit status:** Manual static review of the GitHub source snapshot, Go module, service features and MIT license. No PocketBase server or database was launched.

## Technology stack

- **Language/runtime:** Go; the README instructs developers to use Go 1.27+ for the inspected source snapshot.
- **Database:** Embedded SQLite database, with the application distributed as a single executable.
- **Runtime extension:** Embedded JavaScript VM/plugin support for extending server behavior.
- **Backend interfaces:** REST-style API, realtime subscriptions, authentication/user management and file storage.
- **Admin tools:** Built-in web-based administration dashboard and Go package API.
- **License:** MIT.

## Core features

- Provides a compact backend service with an embedded SQLite database.
- Includes user authentication and management, file storage and access control.
- Exposes REST-style APIs and realtime subscriptions.
- Provides a built-in admin dashboard for managing collections, users and application data.
- Can run as a standalone executable or be embedded as a Go library in a custom application.
- Supports JavaScript extensions through the built-in VM plugin.

## Why and how it is useful

PocketBase is useful for prototypes, small applications and self-hosted services that need authentication, data storage, file handling and realtime updates without operating a separate database server and multiple backend services. Its single-executable design makes it convenient for local development and lightweight deployments.

## Evidence and verification status

- [Upstream README](https://github.com/pocketbase/pocketbase/blob/master/README.md)
- [Go module](https://github.com/pocketbase/pocketbase/blob/master/go.mod)
- [LICENSE.md](https://github.com/pocketbase/pocketbase/blob/master/LICENSE.md)
- [Official documentation](https://pocketbase.io/docs/)
- Verified: Go module, SQLite backend, realtime/auth/files/admin/API feature list, standalone and Go-library modes, and MIT license text.
- **Critical repository-lifecycle caveat:** The README states that the GitHub repository has moved to https://ganigeorgiev.com/pocketbase/pocketbase. The inspected GitHub repository is archived; use the new project location for current development and support rather than relying on this archived source snapshot.
- **Compatibility caveat:** The README warns that full backward compatibility is not guaranteed before v1.0.0. Review migration and release notes before using it for durable production data.
- **Architecture caveat:** The single-executable/embedded SQLite model reduces operational complexity but does not automatically provide horizontal scaling, managed backups or high availability.
- Not verified: new project location, current release compatibility, data durability, auth security, realtime behavior or production suitability.
