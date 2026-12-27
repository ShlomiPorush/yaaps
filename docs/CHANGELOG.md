# Changelog

All notable changes to YAAPS are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## [1.11.2] - 2026-12-27

### Changed

- The API reference at `/docs/reference` has a refreshed look, and its test request dialog has a new "Open in browser" button for GET requests. The reference library's new links to AI services stay hidden.
- Updated the API reference to `@scalar/api-reference` 1.89.0 and refreshed development dependencies, including Playwright 1.66.1, Vitest 5.1.2, Vite 8.4.4, ESLint 10.17.0, Prettier 3.10.3, and jsdom 31.3.0.
- Updated runtime dependencies to `@fastify/helmet` 13.2.1, `@fastify/rate-limit` 11.3.0, `@simplewebauthn/server` and `@simplewebauthn/browser` 14.2.0, and the Heebo and Rubik font packages 5.3.1.

### Fixed

- Updated Fastify to 5.12.9, an upstream security release.
- Updated minimatch to 11.0.10 through `@fastify/static` and semver to 7.8.6 through Fastify to resolve published advisories.

## [1.11.1] - 2026-12-06

### Changed

- Pinned the transitive `cross-spawn` dependency to 7.1.1, which removes the critical and high-severity advisories reported for the version that the linter uses.

### Removed

- Release images no longer carry the `yaaps.compose-sha256` label.

## [1.11.0] - 2026-11-29

### Changed

- `docker-compose.yml` is now the host's file: copy it and `.env.example`, then fill `.env`. It runs `ghcr.io/shlomiporush/yaaps:${VERSION}`, routes `Host(${DOMAIN})`, and has no `container_name` and no `healthcheck:`, so the image's health check, which reports the drain, applies. A stopping container now has 60 seconds instead of 20 to finish the requests it holds. See "What the host's Compose file needs" in `docs/operations.md`.
- This release changes `docker-compose.yml`, so it cannot be rolled out and is updated by hand: copy the new `docker-compose.yml` to the host, add `VERSION` and `DOMAIN` to `.env` (`DOMAIN` replaces `YAAPS_HOSTNAME`), and run the commands in "Update a pinned deployment" in `docs/operations.md`.
- A release run checks that the image it publishes carries the `docker-rollout.pre-stop-hook` label and a health check, and publishes nothing when either is missing.

## [1.10.0] - 2026-11-27

### Added

- YAAPS can be updated with a zero-downtime rollout. The new container runs beside the old one on the same data directory while the old one drains, and the image tells docker rollout to drain it before it stops, so the reverse proxy stops sending it requests first. The host's Compose file must not override the image's health check; see "Two instances during a rollout" and "What the host's Compose file needs" in `docs/operations.md`.
- Release images carry the `yaaps.compose-sha256` and `yaaps.rollout-from` labels for deployment tools that check whether a release can run beside the running one. `yaaps.rollout-from` is computed from the release history. The first release with rollout support, and any release with a breaking database change, is updated with a short stop; see "Rollout labels" in `docs/operations.md`.

### Changed

- A release run refuses a version whose image tag is already published, so a version tag never moves to another image. `latest` and the npm package are published in their own jobs, so either can be re-run without publishing the image again.
- The image's health check runs every 5 seconds and reports a draining container as unhealthy.
- Retention cleanup runs on one container at a time, removes unreferenced report files on every run, and removes temporary upload files only when they are older than one hour. The server no longer removes files at startup.
- An older release now starts on a database that a newer release changed only with expand-only migrations, so going back to the previous image works after such an update. It still refuses a database changed by a breaking migration.
- The skill installers download the skill package from an address that contains its checksum, so the package and its checksum always match during a rollout. The fixed download addresses keep working.
- Each container copies its dashboard assets and skill package into `dashboard-assets/` and `skill-downloads/` in the data directory at startup. Do not delete these directories.

### Fixed

- A public report that is deleted while it is being read now answers "not found" instead of a server error.

## [1.9.0] - 2026-11-23

### Changed

- The server image and CI now run Node.js 26.13.1, the current Node.js 26 LTS release. The workspace accepts Node.js 24 (24.15.0 or later) and 26, and the `yaaps-ai` CLI accepts Node.js 24 and 26.
- Updated runtime dependencies to `@fastify/static` 10.1.11, `@simplewebauthn/server` 14.1.0, better-sqlite3 13.2.0, Kysely 0.29.9, parse5 8.1.1, and parse5-sax-parser 8.0.1, the API reference to `@scalar/api-reference` 1.77.0, and the CLI to commander 15.1.0, and refreshed development dependencies, including Playwright 1.65.0, Vite 8.3.6, and jsdom 31.0.1.

### Fixed

- The server image now includes dependencies that npm installs inside the server and contracts workspace folders, so a dependency update that npm cannot hoist no longer stops the server from starting. The Docker verification now prints the container logs when the server fails to start.
- Updated glob to 14.0.6 through `@fastify/static` to resolve a published advisory.

## [1.8.4] - 2026-11-10

### Changed

- The server image and CI now run Node.js 24.22.2, which includes the Node.js 24.22.1 security fixes.
- Updated runtime dependencies to Zod 4.6.7, React 19.3.1, `@fastify/cookie` 11.1.5, `@fastify/helmet` 13.2.0, `@fastify/rate-limit` 11.2.2, `@fastify/static` 10.1.8, Kysely 0.29.8, and parse5 8.1.0, and refreshed development dependencies, including Playwright 1.64.1, Vitest 5.1.0, Vite 8.3.5, ESLint 10.14.0, and Prettier 3.9.10.

## [1.8.3] - 2026-11-10

### Changed

- Test suites now generate a one-time bootstrap secret for each run instead of using fixed values committed to the repository.
- The API reference at `/docs/reference` now uses Scalar instead of Swagger UI and ReDoc. It still loads only from the YAAPS server, and the old `/docs/swagger` and `/docs/redoc` addresses redirect to it. The runtime image no longer includes the Redoc bundle, which shipped an outdated DOMPurify.

### Fixed

- Updated Zod to 4.6.6 and Fastify to 5.12.8 to resolve published advisories.
- Updated transitive `undici`, `dompurify`, `fast-uri`, and `ip-address` to patched releases, and the development dependency Vite to 8.3.3, so `npm audit --audit-level=high` passes.

## [1.8.2] - 2026-10-07

### Changed

- Updated SimpleWebAuthn to server 14.0.3 and browser 14.0.0. Passkey registration still offers and accepts only EdDSA, ES256, and RS256 keys instead of the library's new ML-DSA-44 default, so registration behavior is unchanged and the server does not trigger Node.js experimental post-quantum warnings.
- Updated `@fastify/static` to 10.1.5 and refreshed development dependencies, including Vitest 5.0.3, Vite 8.3.1, Prettier 3.9.9, and typescript-eslint 8.71.0.

### Fixed

- Updated transitive dependencies to resolve published advisories in `fast-uri`, `brace-expansion`, `ip-address`, `source-map-js`, and `dompurify`.

## [1.8.1] - 2026-09-28

### Changed

- Updated runtime dependencies to React 19.3.0, Zod 4.6.5, Fastify 5.12.5, `@fastify/static` 10.1.4, Kysely 0.29.6, Redoc 2.5.4, and Swagger UI 5.33.0.
- Refreshed development dependencies, including Vitest 5, Playwright 1.63, Vite 8.3, ESLint 10.11, and Prettier 3.9.8.

## [1.8.0] - 2026-09-17

### Changed

- Reports can now be kept for up to one year. The maximum retention rose from 30 days to 365 days, the dashboard extend menu gained a one-year preset alongside the existing ones, and an instance that sets `YAAPS_MAX_TTL_SECONDS` still overrides the default limit.

## [1.7.2] - 2026-09-10

### Changed

- Pinned the transitive `js-yaml` dependency to 4.3.2, which removes the high-severity advisory reported for the version bundled with the API documentation renderer.

### Fixed

- API key parsing no longer scans the `Authorization` header with an ambiguous pattern, so an unauthenticated request with a long malformed key can no longer stall the server.

## [1.7.1] - 2026-09-08

### Changed

- Updated runtime dependencies to Zod 4.5.4 and SimpleWebAuthn server 13.3.3, and refreshed development dependencies for testing, linting, Node.js types, and React tooling.
- Zod string limits now count Unicode code points instead of UTF-16 code units. Older CLI versions may reject metadata accepted by the new server when it exceeds the previous UTF-16 limits. Bootstrap secrets containing characters outside the Basic Multilingual Plane must meet the minimum of 32 Unicode code points.

## [1.7.0] - 2026-09-08

### Changed

- New report links use 16-character random identifiers containing only English letters and digits. Existing report links remain valid.

## [1.6.1] - 2026-09-01

### Changed

- Updated the React DOM development type definitions used to validate the dashboard.

## [1.6.0] - 2026-08-27

### Changed

- Connected publishing is now the default across the API, CLI, and Agent Skill helpers; choose isolated mode explicitly for reports that must block automatic external resource loading.

## [1.5.0] - 2026-08-27

### Added

- Show total public views for each report and immutable version in owner APIs and the dashboard.

### Changed

- The YAAPS Agent Skill now selects connected publishing whenever a report automatically loads external HTTPS presentation resources, including web fonts, and reserves isolated publishing for fully embedded reports.

## [1.4.0] - 2026-08-27

### Added

- Publishers can choose an isolated or connected resource policy for each immutable report version. Isolated remains the default, while connected reports may load HTTPS images, fonts, and stylesheets; HTTPS hyperlinks work in both modes, and active content and programmatic network access remain blocked.

## [1.3.1] - 2026-08-27

### Changed

- The landing publishing chat now uses a locally hosted bilingual Rubik typeface for conversational text while keeping command and report-link fragments monospace.

## [1.3.0] - 2026-08-26

### Added

- Reports can be grouped under a category. The dashboard shows each report's category, filters the list by it, and lets it be set, changed, or cleared; the agent API accepts a category when publishing, updating, and listing drafts and reports the categories in use; the CLI adds `publish --category`, `list --category`, and `categorize`; and the Agent Skill helpers expose the same commands.

## [1.2.0] - 2026-08-26

### Added

- A monthly GitHub Actions check now raises the deferred upgrades for discussion when Node.js 26 reaches LTS or the latest typescript-eslint release supports TypeScript 7, without changing dependencies or creating duplicate issues.

### Changed

- The public landing page now explains publishing through a localized chat illustration that shows a natural-language request, YAAPS processing, and a temporary report link with its live expiry time.
- Merges to main no longer rerun the full verification matrix, and a release pull request that only bumps the version files now runs the light quality checks alone; pull requests, the weekly scheduled run, and the release tag remain the verification gates, and the release tag reruns full verification before anything is published.

## [1.1.0] - 2026-08-26

### Added

- API keys can be renamed from the dashboard, so a key's name can stay meaningful without revoking and recreating it.
- A report's expiry can be extended from the dashboard with one-day, one-week, or 30-day presets counted from the moment of the change, within the instance retention limits. The agent API accepts the same `ttlSeconds` field when updating a draft.

### Changed

- A report's title in the dashboard now opens the shared report directly, and the open-report link looks like the other row actions instead of a plain text link.
- The report list shows the expiry date in the device's regional date format, with the remaining time in parentheses.

### Fixed

- Share-preview images are now served with a relaxed cross-origin resource policy, so browser-based link-preview checkers can display the social card image instead of a broken placeholder.
- The Windows skill helper no longer crashes while waiting for connection approval when PowerShell 7 runs with a non en-US regional format, which previously lost the approval and left the device unconnected.
- The CLI now accepts draft IDs that start with `-` for `inspect`, `disable`, `enable`, and `delete` instead of failing with an unknown option error, and newly generated draft IDs avoid a leading dash.

## [1.0.1] - 2026-08-26

### Fixed

- Added the repository metadata that npm provenance verification requires to the published `yaaps-ai` package.

## [1.0.0] - 2026-08-26

Initial release.

### Added

- Passkey (WebAuthn) authentication with invitations, optional open self-registration, recovery codes, revocable sessions, roles, and audit events.
- Owner-scoped report drafts with immutable versions, configurable expiry, scheduled retention cleanup, and public capability URLs under `/d/`.
- Strict server-side HTML validation and sandboxed report serving that blocks scripts, forms, frames, plugins, and network access.
- Bearer API keys and a browser-approved agent connection flow that keeps the full key out of chat, shell history, and the server.
- The `yaaps-ai` CLI for connecting, publishing self-contained HTML with local bitmap embedding, and managing draft lifecycle.
- A provider-neutral Agent Skill with Windows, macOS, and Linux helpers, origin-bound installers, and Codex and Claude packaging.
- A localized English and Hebrew dashboard with RTL and LTR layouts, light and dark themes, and responsive desktop and mobile support.
- An OpenAPI 3.1 contract with self-hosted Swagger UI and ReDoc documentation.
- SQLite metadata with content-addressed immutable HTML storage, coordinated backup and restore, and startup orphan recovery.
- A hardened Docker image and Compose deployment, full local verification tooling, and tag-driven publication of the container image and npm package.
