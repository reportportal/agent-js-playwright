# AGENTS.md

`@reportportal/agent-js-playwright`: a **Playwright custom reporter** (`RPReporter`) that reports runs to ReportPortal via `@reportportal/client-javascript`. Users register it in `playwright.config.ts` as `reporter: [['@reportportal/agent-js-playwright', rpConfig]]`. TypeScript → CommonJS; Node >= 16; Jest (ts-jest) for its own tests. Config options are documented in `README.md`.

See `DEV_GUIDE.md` for event flow, item tree, the `ReportingApi` channel, code patterns, and test conventions.

## Commands

| Task       | Command                                                                                                                        |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Install    | `npm install`                                                                                                                  |
| Build      | `npm run build` (cleans `build/`, runs `tsc`; published entry is `build/index.js`)                                             |
| Lint       | `npm run lint` (ESLint: airbnb-typescript/base + @typescript-eslint + prettier, over `src/**/*.ts`); fix with `npm run format` |
| Test       | `npm test`; one file `npx jest src/__tests__/reporter/retriesReporting.spec.ts`; one test `-t "<name>"`                        |
| Coverage   | `npm run test:coverage` (global 80% threshold: branches, functions, lines, statements)                                         |
| Code graph | `npm run codegraph` (sync), `-- --force` (rebuild)                                                                             |

CI (`.github/workflows/CI-pipeline.yml`, Node 24): `npm install` → `npm audit --audit-level=high --omit=dev` → build → lint → test:coverage.

Don't hand-format: quotes, width and commas are enforced by Prettier through ESLint.

## Rules & gotchas

**Event handlers**

- Never wrap client calls in try/catch; route them through `addRequestToPromisesQueue(promise, failMessage)`. `onEnd` awaits the queue before the launch is done.
- The reporter must never throw into Playwright. Utilities fail soft (fallback value or `console.error`).
- Pair every `startTestItem` with a `finishTestItem` under the right parent `tempId`.

**State & lifecycle**

- Reporter state lives in Maps on `RPReporter`: `suites` / `suitesInfo` (built lazily in `createSuites`), `testItems`, `nestedSteps` / `activeSteps`, `launchLogs`, `loggedErrors`, `stepAttachments`. State fields stay public (specs set them directly), so don't add `private`.
- Retry / serial-mode bookkeeping (`testInvocationsLeft`, `descendants`, `executedTestCount`, `isLaunchFinishSend`): after touching `onTestEnd` / `onEnd`, run the `retries*Reporting.spec.ts` specs. There is a history of race conditions here.
- `RP_LAUNCH_ID` (or `launchId`) joins an existing launch, which is then never finished here.

**Known traps**

- Node >=16 is supported but CI only runs Node 24, and `tsconfig` targets es6 / lib es2016. Don't use newer APIs.
- `ReportingApi` runs in the worker, the reporter in the main process, so reporter state is unreachable from the API. Launch-level methods (`launchLog`, `setLaunchStatus*`) have no `suite`, so they only work via annotations inside a test.
- `onStdOut` treats any valid JSON of the event shape as an RP event; keep the `{type, data, suite}` shape stable.
- Config values may arrive as strings (`isFalse` accepts `'false'`). `uploadTrace`, `uploadVideo` and `extendTestDescriptionWithLastError` default to `true`.
- Avoid `any` and `@ts-ignore`; existing uses are for Playwright private fields (`_parallelMode`, `_staticAnnotations`). If unavoidable, add a reason comment.

**Code style (not enforced by tooling)**

- New `.ts` files start with the Apache license header (copy from an existing file). Lint does not check this.
- No JSDoc. Use short `//` comments that explain _why_.
- `interface` for object shapes, `type` for aliases / unions; enums for constants (UPPER_SNAKE name and members); no `I` prefix; `import type` for type-only imports; alias clashing Playwright types (`Suite as PWSuite`).
- Named exports only, except the default `RPReporter` in `src/index.ts`.
- Utilities are `export const` arrow functions with explicit return types.

## Public contract

Users depend on these. Ask before changing any, and update `README.md` and `CHANGELOG.md` in the same change.

- `src/index.ts` is the public API: default export `RPReporter`; named exports `ReportingApi` and the constants (`STATUSES`, `LOG_LEVELS`, `PREDEFINED_LOG_LEVELS`). Add exports there deliberately.
- Config options (`README.md`) and their defaults; only `RP_LAUNCH_ID` is read from the environment.
- `ReportingApi` methods and the stdout event shape `{type, data, suite}`.
- `package.json`: `main: build/index.js`, `types: build/index.d.ts`, `files: ["/build"]`, `engines.node >=16.x`, scripts.

## Tests

- Every behavior change or bug fix needs a spec in `src/__tests__/` (`<concern>Reporting.spec.ts`, camelCase). For bugs, write the failing test first. Coverage must stay >= 80%.
- Reuse `RPClientMock` and `mockConfig` (`src/__tests__/mocks/`), plus the `buildTestCase()` / `createDeferred()` pattern from `retriesRaceReporting.spec.ts`, instead of new mocks.
- Details: `DEV_GUIDE.md` → Test conventions (also loaded for `src/__tests__/**` through `.claude/rules/tests.md`). Never hit a real ReportPortal.

## Code graph

When `codegraph` MCP tools are available (`.codegraph/`, gitignored), prefer `codegraph_explore` before reading or editing symbols and check dependents. If results don't match disk, resync with `npm run codegraph` (`-- --force` to rebuild).

## Boundaries

**Always**

- Run `npm run lint && npm run build && npm test` before calling a change done.
- Branch from `develop`; PRs target `develop` (`master` is the release branch). Keep diffs minimal and don't reformat unrelated code.
- For a public change, add a `CHANGELOG.md` entry ([keepachangelog](https://keepachangelog.com/en/1.1.0/)): no version/date heading (generated during release); `### Added|Changed|Fixed|Security` sections; link the issue (`resolves [#N](url)` / `addresses [#N](url)`); prefix breaking changes with `**Breaking change**`; write client bumps as `` `@reportportal/client-javascript` bumped to version `X` ``.

**Ask first**

- Any [public contract](#public-contract) change.
- Adding, removing, or upgrading a dependency (runtime deps must pass `npm audit`).
- Bumping versions or editing `VERSION` / `version_fragment`: `release.yml` (on push to `master`) derives the release from `VERSION` (`-SNAPSHOT` on develop) plus `version_fragment` (`patch|minor|major`), and `publish.yml` runs on the `version-released` dispatch.

**Never**

- Read, print, or commit `.env*` / `.npmrc` files (ReportPortal and npm credentials).
- Commit `build/`, `coverage/`, `*.tgz`, `.codegraph/` data, or `PR-*-summary.md` files.
- Put contributor notes in `README.md` (published to npm; use `DEV_GUIDE.md`), or run `npm publish`.
