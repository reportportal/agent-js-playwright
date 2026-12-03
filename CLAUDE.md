# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`@reportportal/agent-js-playwright` is a Playwright custom reporter that sends results to ReportPortal via `@reportportal/client-javascript`. Users register it in `playwright.config.ts` as `reporter: [['@reportportal/agent-js-playwright', rpConfig]]`. The default export (`src/index.ts`) is `RPReporter`; `ReportingApi` and the constants (`STATUSES`, `LOG_LEVELS`, `PREDEFINED_LOG_LEVELS`) are named exports. Config options are documented in `README.md`.

## Commands

- `npm run build` — clean `build/` and compile with `tsc` (published entry is `build/index.js`)
- `npm run lint` / `npm run format` — ESLint (airbnb-typescript/base + @typescript-eslint + prettier) over `src/**/*.ts`; `format` auto-fixes. Don't hand-format: quotes, width and commas are enforced by Prettier via ESLint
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

## Code conventions (not enforced by tooling)

- New `.ts` files start with the Apache license header (copy from an existing file). Lint does not check this.
- No JSDoc. Use short `//` comments that explain *why*.
- `interface` for object shapes, `type` for aliases/unions; enums for constants (UPPER_SNAKE name and members); no `I` prefix; `import type` for type-only imports; alias clashing Playwright types (`Suite as PWSuite`).
- Named exports only, except the default `RPReporter` in `src/index.ts`. `src/index.ts` is the public API: add exports there deliberately.
- Utilities are `export const` arrow functions with explicit return types. Reporter state fields stay public (specs set them directly), so don't add `private`.
- Avoid `any` and `@ts-ignore`; existing uses are for Playwright private fields (`_parallelMode`, `_staticAnnotations`). If unavoidable, add a reason comment.
- Never wrap client calls in try/catch; route them through `addRequestToPromisesQueue(promise, failMessage)`. Utilities fail soft (fallback value or `console.error`). The reporter must never throw into Playwright.
- A public change (config option, `ReportingApi` method) must update `README.md` and `CHANGELOG.md` in the same change.

## Gotchas

- Node >=16 is supported but CI only runs Node 24, and `tsconfig` targets es6/lib es2016. Don't use newer APIs.
- `ReportingApi` runs in the worker, the reporter in the main process, so reporter state is unreachable from the API. Launch-level methods (`launchLog`, `setLaunchStatus*`) have no `suite`, so they only work via annotations inside a test.
- `onStdOut` treats any valid JSON of the event shape as an RP event; keep the `{type, data, suite}` shape stable.
- Retry/serial-mode bookkeeping (`testInvocationsLeft`, `descendants`, `executedTestCount`, `isLaunchFinishSend`): after touching `onTestEnd`/`onEnd` run the `retries*Reporting.spec.ts` specs.
- Config values may arrive as strings (`isFalse` accepts `'false'`). `uploadTrace`, `uploadVideo` and `extendTestDescriptionWithLastError` default to true.

## Testing rules

- Every behavior change or bug fix needs a spec in `src/__tests__/` (`<concern>Reporting.spec.ts`, camelCase). For bugs, write the failing test first. Coverage must stay >= 80%.
- Reuse `RPClientMock`, `mockConfig`, `buildTestCase()` and `createDeferred()` instead of new mocks. Details are in `DEV_GUIDE.md`.

## Workflow

- Before finishing run `npm run lint && npm run build && npm test`. CI also runs `npm audit --audit-level=high --omit=dev` and `test:coverage`.
- Branch from `develop`; PRs target `develop`. Keep diffs minimal and don't reformat unrelated code.
- Don't bump versions or edit `VERSION` / `version_fragment` unless asked.

## Release conventions

`develop` is the working branch; `master` is the release branch. `VERSION` holds the next version with `-SNAPSHOT` on develop. `release.yml` (on push to `master`) derives the release from `VERSION` plus `version_fragment` (`patch|minor|major`), and `publish.yml` runs on the `version-released` dispatch.

`CHANGELOG.md` follows https://keepachangelog.com/en/1.1.0/. Don't write a version/date heading (generated during release); use `### Added|Changed|Fixed|Security` sections. Link the issue (`resolves [#N](url)` / `addresses [#N](url)`), prefix breaking changes with `**Breaking change**`, and write client dependency bumps as `` `@reportportal/client-javascript` bumped to version `X` ``.
