# oracle/node-oracledb

- Company: Oracle (catalogue company association; configured GitHub-account mapping remains unverified)
- GitHub account: [oracle](https://github.com/oracle)
- Repository: https://github.com/oracle/node-oracledb
- Default branch inspected: main
- Repository ID: 28612154
- Audit status: manual_reviewed
- Manual review scope: README.md and package.json inspected; no source implementation review or database connection tests performed.
- Confidence: medium

## Project purpose

node-oracledb is Oracle's Node.js add-on for building high-performance Oracle Database applications in JavaScript or TypeScript.

## Why this project is used

It provides a Node.js driver interface for issuing SQL and PL/SQL operations, ingesting data, using Oracle's document APIs and integrating application logic with Oracle Database.

## Core features

- **SQL and PL/SQL execution:** Provides application control over SQL and PL/SQL statement execution.
- **Fast data ingestion:** README identifies fast data-ingestion support.
- **Document API support:** Supports calling Oracle's NoSQL-style Simple Oracle Document Access (SODA) APIs.
- **Queueing and notifications:** The README documents message queueing and database notifications.
- **High availability and security:** The README identifies high-availability and security features.
- **Pipelined database operations:** Database operations can optionally be pipelined, as documented in the README.
- **Thin and Thick modes:** From node-oracledb 6+, Thin mode connects directly to Oracle Database; Thick mode loads optional Oracle Client libraries for additional functionality.

## Technology stack

- Languages: JavaScript and TypeScript are explicitly documented as application languages.
- Runtime: Node.js >=18.12, as declared in package.json.
- Database: Oracle Database; README specifies Oracle Database 12.1+ for Thin mode and 11.2+ or later for Thick mode depending on Oracle Client version.
- Client libraries: Oracle Client libraries are optional in current Thin mode; Thick mode requires Oracle Client libraries (README specifies version 19 or later for the documented current version).
- Package/build: npm package `oracledb`; package.json scripts use Mocha for tests and include build/package scripts.
- Development dependencies: ESLint and Mocha are declared in package.json.

## Setup and usage

- README documents installation with `npm install oracledb`.
- README links Getting Started, quick-start installation, examples and test instructions.

## Limitations and caveats

- Some advanced functionality is available only in Thick mode with Oracle Client libraries.
- Database/client version interoperability depends on the selected Thin or Thick mode and Oracle Client version.
- No Oracle Database connection, SQL execution, build or test suite was run during this review.

## Evidence and provenance

- Upstream README: https://github.com/oracle/node-oracledb/blob/main/README.md
- Build/dependency manifest: https://github.com/oracle/node-oracledb/blob/main/package.json
- Repository owner/name and default branch cross-checked against GitHub repository search results.
- This dossier records maintainer-documented capabilities. No source build, runtime execution, test suite, deployment, benchmark or security scan was performed.

## Company attribution note

The repository is published under the GitHub account shown above. The catalogue's company-account mapping CSV currently marks this account mapping as unverified; the dossier therefore preserves that caveat instead of presenting the corporate relationship as independently verified.
