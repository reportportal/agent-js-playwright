---
paths:
  - "src/__tests__/**"
---

- Build the reporter with `new RPReporter(mockConfig)` and swap in `RPClientMock` (`as unknown as typeof reporter.client`).
- Reuse `mocks/`, `buildTestCase()` and `createDeferred()`; don't add new client mocks.
- `jest.clearAllMocks()` in `beforeEach`; pin time with `jest.spyOn(helpers, 'now')`.
- Name regression tests with the issue number, e.g. `(#212)`. Follow the surrounding file's `test`/`it` style.
- More detail: `DEV_GUIDE.md`, section "Test conventions".
