# awslabs/amazon-translate-browser-extension

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-translate-browser-extension
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:49:41+00:00

## Project purpose

This project is a browser extension for translating web pages using Amazon Translate. It primarily works in Chromium based browsers but also works with Firefox. Whenever you want to translate a web page, just simply select your source (automatic by default) and target language and hit translate. Your webpage will now be translated to the target language.

## Why this project is used

A browser extension for translating web pages using Amazon Translate.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Vue, SCSS, JavaScript, HTML, Shell, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @antfu/eslint-config, @ava/typescript, @aws-sdk/client-translate, @ffflorian/jszip-cli, @iconify/json, @types/fs-extra, @types/jsdom, @types/lockr, @types/node, @types/node-localstorage, @types/sjcl, @types/webextension-polyfill, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-vue, @vue/compiler-sfc, @vueuse/core, ava, chokidar, commitizen, cross-env, crx, cz-conventional-changelog, eslint, eslint-config-prettier, eslint-plugin-prettier, esno, fs-extra, fs-jetpack, husky, jsdom, kolorist, lint-staged, lockr, nock, node-localstorage, npm-install-peers, npm-run-all, prettier, rimraf, sass, semantic-release, svg2png, ts-node, typescript, unplugin-auto-import, unplugin-icons, unplugin-vue-components, vite, vite-plugin-windicss, vite-svg-loader, vue, vue-demi, web-ext, webext-bridge, webextension-polyfill, windicss
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/_contracts/index.ts, src/api/index.ts, src/contentScripts/index.ts, src/modules/index.ts

## Setup and usage

- Manual Installation Steps (Chrome): 1. Navigate to the Github releases page here.
- Manual Installation Steps (Chrome): 2. Download the latest version *zip file* and unzip it on your machine (it will unzip to the name "extension").
- Manual Installation Steps (Chrome): 3. Open up the Chrome extension settings.
- Manual Installation Steps (Chrome): 4. At the top-right of the extension settings screen, click the **Developer Mode** toggle.
- Manual Installation Steps (Chrome): 5. On the developer toolbar click the **Load unpacked** button.
- Manual Installation Steps (Chrome): 6. Navigate on your machine to the extension folder that you unzipped and then select it and click open.
- Manual Installation Steps (Chrome): 7. You now have the extension installed in your browser.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-translate-browser-extension/blob/main/README.md
- README SHA: 712386f1de3fa4af2a733bf501ba12ae7a67042e
- Manifests: package.json
- Sampled source files: src/_contracts/index.ts, src/api/index.ts, src/contentScripts/index.ts, src/modules/index.ts
- Git tree state: captured
- Evidence fingerprint: daefc43838d891be100b7b1b72f7d7c88bd2fc7ef17edd2f23489921f70e1980

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
