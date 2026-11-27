# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`@reportportal/agent-js-playwright` is a Playwright custom reporter that sends results to ReportPortal via `@reportportal/client-javascript`. Users register it in `playwright.config.ts` as `reporter: [['@reportportal/agent-js-playwright', rpConfig]]`. The default export (`src/index.ts`) is `RPReporter`; `ReportingApi` and the constants (`STATUSES`, `LOG_LEVELS`, `PREDEFINED_LOG_LEVELS`) are named exports. Config options are documented in `README.md`.

## Commands

- `npm run build` — clean `build/` and compile with `tsc` (published entry is `build/index.js`)
- `npm run lint` / `npm run format` — ESLint (airbnb-base + prettier) over `src/**/*.ts`; `format` auto-fixes
- `npm test` — Jest (ts-jest); specs live in `src/__tests__/`
- `npx jest src/__tests__/reporter/retriesReporting.spec.ts` — single file; add `-t "name"` for a single test
- `npm run test:coverage` — enforces a global 80% threshold (branches/functions/lines/statements)
- `npm run codegraph` — optional local code knowledge graph (see `DEV_GUIDE.md`; `.codegraph/` DB is gitignored)

## Architecture

Source is small: `src/reporter.ts` (the `RPReporter` class, ~800 lines), `src/reportingApi.ts`, `src/utils.ts`, plus `constants/` and `models/`.

**Reporter state** — `RPReporter` implements Playwright's `Reporter` lifecycle (`onBegin`, `onTestBegin`, `onStepBegin/End`, `onTestEnd`, `onStdOut/StdErr`, `onEnd`) and tracks ReportPortal items in several Maps: `suites`/`suitesInfo` (suite hierarchy built lazily from the test's parent chain in `createSuites`), `testItems`, `nestedSteps`/`activeSteps` (Playwright steps become nested RP items), `launchLogs`, `loggedErrors`, `stepAttachments`. All client calls go through `addRequestToPromisesQueue`, and `onEnd` awaits the queue before finishing the launch. Retries are handled in `onTestEnd` (each attempt is a separate RP item, with the final attempt flagged); there is a history of race conditions here (see `retriesRaceReporting.spec.ts`), so be careful with ordering.

**ReportingApi → reporter channel** — `ReportingApi` runs inside the Playwright *worker* process, while the reporter runs in the *main* process, so they communicate indirectly (`sendEventToReporter` in `utils.ts`):
- Inside a test (no `suite` argument): pushes an annotation onto `test.info().annotations`; the reporter reads them in `processAnnotations` at `onTestEnd`/step end.
- With a `suite` name: writes a JSON `{type, data, suite}` to `process.stdout`; the reporter's `onStdOut` tries `JSON.parse` and dispatches to `onEventReport`, otherwise treats the chunk as a plain log line.
Event types come from `EVENTS` in `@reportportal/client-javascript/constants`. Adding a new API method means touching `reportingApi.ts`, the dispatch in `reporter.ts`, and `models/`.

**Tests** — `src/__tests__/mocks/` provides `RPClientMock` and `configMock`; reporter specs are split per concern under `src/__tests__/reporter/`.

## Release conventions

Update `CHANGELOG.md` (without version and date block - they are generated automatically during release, the changelog format is https://keepachangelog.com/en/1.1.0/) and `version_fragment` / `package.json` for releases. `develop` is the working branch; `master` is the release branch, and versions on develop carry `-SNAPSHOT`. Node.js >=16 is the minimum supported version.
