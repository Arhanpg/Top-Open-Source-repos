# palantir/blueprint

- Company: Palantir (catalogue association; GitHub-account mapping remains unverified)
- GitHub account: [palantir](https://github.com/palantir)
- Repository: https://github.com/palantir/blueprint
- Default branch inspected: develop
- Repository ID: 71939872
- Audit status: manual_reviewed
- Manual review scope: README and package.json inspected; source components and tests were not reviewed or executed.
- Confidence: medium

## Project purpose

Blueprint is a React-based UI toolkit for building complex, data-dense web interfaces, particularly desktop-style applications running in modern browsers.

## Why this project is used

It provides reusable web UI components and design-system packages for applications that need sophisticated tables, selection controls, date/time components, icons and consistent styling.

## Core features

- **Core UI components and styles:** The package catalog identifies `@blueprintjs/core` as the core styles and components library.
- **Date/time controls:** A dedicated package provides components for interacting with dates and times.
- **Selection controls:** The package catalog includes components for selecting items from a list.
- **Icon APIs:** The icons package provides APIs for displaying icons, including SVG and icon-font implementations.
- **Spreadsheet-like tables:** The table package provides scalable and interactive spreadsheet-like table components.
- **Documentation and demos:** The monorepo includes documentation and landing applications plus demo and table-development applications.

## Technology stack

- Languages: TypeScript/JavaScript are evidenced by package tooling and repository scripts; SCSS is included in formatting/linting patterns.
- Framework: React 18 is declared in package.json; Blueprint is explicitly described as React-based.
- Build/package: pnpm 12.21.0, Node.js >=24.14.1, Nx, Vite, TypeScript, Storybook and npm workspaces.
- Testing/linting: package scripts include Vitest, Storybook, ESLint, Stylelint and Prettier.
- Distribution: component libraries are published as `@blueprintjs/*` npm packages.

## Setup and usage

- README directs developers to the Blueprint documentation and CodeSandbox examples.
- package.json includes workspace scripts for building, compiling, testing, linting and running Storybook.

## Limitations and caveats

- README explicitly says Blueprint is not a mobile-first UI toolkit and is optimized for desktop applications in modern browsers.
- The monorepo is a multi-package workspace; components and applications have distinct package-level responsibilities.
- No package install, build, test suite or browser rendering test was run.

## Evidence and provenance

- Upstream README: https://github.com/palantir/blueprint/blob/develop/README.md
- Build/dependency manifest: https://github.com/palantir/blueprint/blob/develop/package.json
- Repository name, owner and default branch cross-checked against GitHub repository search results.
- This dossier summarizes maintainer-documented functionality. No source build, runtime execution, tests, deployment, benchmark or security scan was performed.

## Company attribution note

The repository is published under the GitHub account shown above. The catalogue configuration currently marks this account-to-company mapping as unverified; this dossier therefore does not present the company relationship as independently verified.
