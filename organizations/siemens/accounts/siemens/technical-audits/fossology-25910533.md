# siemens/fossology

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/fossology
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:43:44+00:00

## Project purpose

SPDX-License-Identifier: GPL-2.0-only -->

## Why this project is used

(Fork for Preparing and Testing Contributions) The FOSSology software is a system for analyzing and studying FOSS – Free and Open Source Software. Today people use FOSSology as part of their open source governance activities. Specifically to scan files for licenses and copyrights.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PHP, HTML, C, Twig, JavaScript, Shell, C++, CMake, Python, Roff, CSS, Makefile, Perl, Dockerfile, PLpgSQL, Java, PureBasic
- Frameworks/libraries: Unknown / not established
- Dependency names: composer/spdx-licenses, doctrine/instantiator, easyrdf/easyrdf, ext-curl, ext-gettext, ext-json, ext-mbstring, ext-openssl, ext-pgsql, ext-posix, ext-sqlite3, ext-uuid, ext-xml, ext-zip, firebase/php-jwt, guzzlehttp/guzzle, hamcrest/hamcrest-php, league/oauth2-client, mockery/mockery, monolog/monolog, myclabs/deep-copy, php-coveralls/php-coveralls, phpoffice/phpspreadsheet, phpoffice/phpword, phpstan/phpstan, phpunit/phpunit, slim/psr7, slim/slim, squizlabs/php_codesniffer, symfony/cache, symfony/config, symfony/dependency-injection, symfony/http-foundation, symfony/mime, symfony/process, symfony/translation, symfony/yaml, twbs/bootstrap, twig/twig
- Build/package tools: CMake configuration, Composer manifest, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/nomos/agent_tests/testdata/NomosTestfiles/LGPL/main.cpp, src/nomos/agent_tests/testdata/NomosTestfiles/See-file/main.c, src/pkgagent/agent/main.c, src/scanoss/agent/main.c

## Setup and usage

- Installation: FOSSology should work with many Linux distributions.
- Installation: See https://github.com/fossology/fossology/releases for source code download of the releases.
- Installation: For installation instructions see Install from Source

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/fossology/blob/master/README.md
- README SHA: 4a20978e7a9e323a8ba03235f4211a68c1650d77
- Manifests: CMakeLists.txt, Dockerfile, install/CMakeLists.txt, src/CMakeLists.txt, src/composer.json, src/adj2nest/CMakeLists.txt
- Sampled source files: src/nomos/agent_tests/testdata/NomosTestfiles/LGPL/main.cpp, src/nomos/agent_tests/testdata/NomosTestfiles/See-file/main.c, src/pkgagent/agent/main.c, src/scanoss/agent/main.c
- Git tree state: captured
- Evidence fingerprint: ce5852fb95d8ef61d3ce7ebba07ebe8c4526033ffa2247adcb77c2baee0dc060

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
