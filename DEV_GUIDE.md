# Dev Guide

Internal notes for contributors. This content is intentionally kept out of
README.md, which is published to package registries.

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
