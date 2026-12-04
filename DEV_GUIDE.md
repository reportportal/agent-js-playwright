# Dev Guide

Internal notes for contributors. This content is intentionally kept out of
README.md, which is published to package registries.

## Architecture

### Event flow

| Playwright event        | Handler                        | ReportPortal effect                                                                                                        |
| ----------------------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| constructor             | `RPReporter`                   | config defaults (`uploadTrace`, `uploadVideo`, `extendTestDescriptionWithLastError`), `RP_LAUNCH_ID`, `RPClient`           |
| `onBegin`               | `onBegin`                      | reset `isLaunchFinishSend`; `startLaunch` (joins when `launchId` is set)                                                   |
| `onTestBegin`           | `onTestBegin` → `createSuites` | start missing ancestor suites (file, project, `describe`s), then `startTestItem(STEP)` for the test                        |
| `onStepBegin`           | `onStepBegin`                  | nested STEP items when `includeTestSteps`; `nestedSteps` / `activeSteps`                                                   |
| `onStepEnd`             | `onStepEnd`                    | step attachments, `processAnnotations`, `finishTestItem` for the step                                                      |
| `onStdOut` / `onStdErr` | `onStdOut` / `onStdErr`        | JSON `{type, data, suite}` → `onEventReport`; anything else → log line                                                     |
| `onTestEnd`             | `onTestEnd`                    | annotations, attachments (video / trace), error logs, `finishTestItem`; retry bookkeeping; finish suites with no work left |
| `onEnd`                 | `onEnd`                        | force-finish open suites; `finishLaunch` unless `launchId`; await `this.promises`                                          |

### Item tree

```text
Launch  "launch name"                       startLaunch, or joined via launchId / RP_LAUNCH_ID
└─ Suite "chromium"                         project (when set); suites created lazily from the parent chain
   └─ Suite "tests/login.spec.ts"           file
      └─ Suite "describe A"                 describe
         └─ Step "user logs in"             STEP; one item per retry attempt, final attempt flagged
            └─ Step "page.click(...)"       nested Playwright step (includeTestSteps)
```

### `ReportingApi` → reporter

```text
worker process (test)                                      main process (RPReporter)
ReportingApi.addAttributes(…)            (no suite)  ──▶   test.info().annotations → processAnnotations at step / test end
ReportingApi.addAttributes(…, 'suite')   (suite)     ──▶   process.stdout JSON {type, data, suite} → onStdOut → onEventReport
```

`sendEventToReporter` in `src/utils.ts` picks the path. Event types come from `EVENTS` in `@reportportal/client-javascript/constants`. A new API method touches `reportingApi.ts`, the dispatch in `reporter.ts` (`onEventReport`), and `models/`.

### Patterns in the code

- **Promise queue.** `addRequestToPromisesQueue` wraps every client promise with `promiseErrorHandler`; `onEnd` awaits `this.promises`.
- **Lazy suites with counters.** `createSuites` / `createSuitesOrder` walk the test's parent chain; each suite tracks `testInvocationsLeft` and `descendants` so it finishes once its last test (including retries) ends.
- **Annotations as a channel.** Inside a test, API data rides on `test.info().annotations` and is read in `processAnnotations`.
- **Files.** `src/reporter.ts` (`RPReporter`, ~800 lines), `src/reportingApi.ts`, `src/utils.ts` (`sendEventToReporter`, `getCodeRef`, attachments, `isFalse`), `src/constants/`, `src/models/`, `src/index.ts`.

### Where to look

| Symptom                                                | Look here first                                                           |
| ------------------------------------------------------ | ------------------------------------------------------------------------- |
| Tests under the wrong suite                            | `createSuites`, `createSuitesOrder`                                       |
| Retries create duplicate items / wrong ancestor counts | `onTestEnd` retry branch, `updateAncestorsTestInvocations`                |
| Video / trace not attached                             | `onTestEnd` attachment loop, `uploadVideo` / `uploadTrace`                |
| Steps missing                                          | `onStepBegin` / `onStepEnd`, `includeTestSteps`                           |
| `ReportingApi` data not applied                        | `processAnnotations`, `onStdOut` → `onEventReport`                        |
| stdout / stderr not in RP                              | `onStdOut`, `onStdErr`                                                    |
| Project name in `codeRef`                              | `includePlaywrightProjectNameToCodeReference`, `getCodeRef` in `utils.ts` |

## Code knowledge graph

This repo carries a local **code knowledge graph** ([colbymchenry/codegraph](https://github.com/colbymchenry/codegraph))
that the ReportPortal AI agents (and your own tooling) use to resolve symbols and
references without scanning raw files.

```bash
npm run codegraph             # build it the first time, fast incremental sync after
npm run codegraph -- --force  # rebuild from scratch
```

The graph lives in `.codegraph/codegraph.db` — it is **gitignored and local to your
machine** (only `.codegraph/.gitignore` is committed). It is a pure derivative of the
source, so regenerate it any time. The engine is fetched on demand via `npx`, so there
is no added project dependency.

## Test conventions

- Specs live in `src/__tests__/`; reporter specs in `src/__tests__/reporter/<concern>Reporting.spec.ts`. Use `.spec.ts` and camelCase names.
- Create the reporter with the mocked client:
  ```ts
  const reporter = new RPReporter(mockConfig);
  reporter.client = new RPClientMock(mockConfig) as unknown as typeof reporter.client;
  ```
- State fields are public, so specs set them directly (`reporter.launchId = 'tempLaunchId'`, `reporter.suites = new Map(...)`).
- Build partial Playwright objects with `buildTestCase()` or a cast (`<TestCase>{...}`); don't construct real Playwright objects.
- Pin time with `jest.spyOn(helpers, 'now').mockReturnValue(...)`, mock utils with `jest.spyOn(utils, 'getAttachments')`, and control promise ordering with `createDeferred<T>()` (see `retriesRaceReporting.spec.ts`).
- Call `jest.clearAllMocks()` in `beforeEach`. `src/__tests__/setup.ts` globally mocks `@reportportal/client-javascript/helpers`.
- Match the surrounding file's `test`/`it` and `describe('<method> testing')` style. Name regression tests with the issue number, e.g. `(#212)`.
- ts-jest reports type errors only for spec files; source type errors show up in `npm run build`.
