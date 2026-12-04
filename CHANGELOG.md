### Security
- Addressed [CVE-2026-102276](https://www.cve.org/CVERecord?id=CVE-2026-102276), [CVE-2026-102277](https://www.cve.org/CVERecord?id=CVE-2026-102277), [CVE-2026-102278](https://www.cve.org/CVERecord?id=CVE-2026-102278), [CVE-2026-111755](https://www.cve.org/CVERecord?id=CVE-2026-111755), [CVE-2026-111756](https://www.cve.org/CVERecord?id=CVE-2026-111756), [CVE-2026-116689](https://www.cve.org/CVERecord?id=CVE-2026-116689), [CVE-2026-118773](https://www.cve.org/CVERecord?id=CVE-2026-118773).

## [5.5.0] - 2026-09-14

### Changed
- **Breaking change** Drop support of Node.js 14. The version [5.4.3](https://github.com/reportportal/agent-js-playwright/releases/tag/v5.4.3) is the latest that supports it. The minimum supported Node.js version is now 16.0.0.
- `@reportportal/client-javascript` bumped to version `5.6.0`.

## [5.4.3] - 2026-09-09
### Fixed
- Retry race condition where a failing attempt with attachments could orphan the retried test item and hang the whole launch at "IN PROGRESS", resolves [#212](https://github.com/reportportal/agent-js-playwright/issues/212).

## [5.4.2] - 2026-07-13
### Added
- Report skipped test steps with skip reason, addresses [#171](https://github.com/reportportal/agent-js-playwright/issues/171).
### Changed
- Outdated `uuid` lib replaced with Node.js native `crypto.randomUUID`, resolves [#210](https://github.com/reportportal/agent-js-playwright/issues/210).
- `@reportportal/client-javascript` bumped to version `5.5.12`.
### Security
- Addressed [CVE-2026-12143](https://www.cve.org/CVERecord?id=CVE-2026-12143).

## [5.4.1] - 2026-05-26
### Security
- Addressed [CVE-2025-69873](https://www.cve.org/CVERecord?id=CVE-2025-69873), [CVE-2026-33750](https://www.cve.org/CVERecord?id=CVE-2026-33750), [CVE-2026-6321](https://www.cve.org/CVERecord?id=CVE-2026-6321), [CVE-2026-6322](https://www.cve.org/CVERecord?id=CVE-2026-6322), [CVE-2026-32141](https://www.cve.org/CVERecord?id=CVE-2026-32141), [CVE-2026-33228](https://www.cve.org/CVERecord?id=CVE-2026-33228), [CVE-2026-33916](https://www.cve.org/CVERecord?id=CVE-2026-33916), [CVE-2026-33937](https://www.cve.org/CVERecord?id=CVE-2026-33937), [CVE-2026-33938](https://www.cve.org/CVERecord?id=CVE-2026-33938), [CVE-2026-33939](https://www.cve.org/CVERecord?id=CVE-2026-33939), [CVE-2026-33940](https://www.cve.org/CVERecord?id=CVE-2026-33940), [CVE-2026-33941](https://www.cve.org/CVERecord?id=CVE-2026-33941), [CVE-2026-26996](https://www.cve.org/CVERecord?id=CVE-2026-26996), [CVE-2026-27903](https://www.cve.org/CVERecord?id=CVE-2026-27903), [CVE-2026-27904](https://www.cve.org/CVERecord?id=CVE-2026-27904), [CVE-2026-33671](https://www.cve.org/CVERecord?id=CVE-2026-33671), [CVE-2026-33672](https://www.cve.org/CVERecord?id=CVE-2026-33672), [GHSA-7rx3-28cr-v5wh](https://github.com/advisories/GHSA-7rx3-28cr-v5wh), [GHSA-442j-39wm-28r2](https://github.com/advisories/GHSA-442j-39wm-28r2).
### Added
- Google Analytics improvements.

## [5.4.0] - 2026-02-05
### Added
- Report logs and attachments under related nested steps, resolves [#172](https://github.com/reportportal/agent-js-playwright/issues/172).
- Report skipping reason for the skipped tests in their description, addresses [#119](https://github.com/reportportal/agent-js-playwright/issues/119).
- Support for custom log levels in `ReportingApi.log()` and `ReportingApi.launchLog()` methods. You can now pass any string as a log level in addition to the predefined values (TRACE, DEBUG, INFO, WARN, ERROR, FATAL).
**Note:** Custom logs management supported by ReportPortal versions from [25.2](https://github.com/reportportal/reportportal/releases/tag/25.2).
### Changed
- `@reportportal/client-javascript` bumped to version `5.5.10`.
### Security
- Addressed [CVE-2026-25547](https://www.cve.org/CVERecord?id=CVE-2026-25547).

## [5.3.2] - 2025-10-29
### Changed
- `@reportportal/client-javascript` bumped to version `5.5.2`.

## [5.3.1] - 2025-10-29
### Fixed
- Client errors when the `restClientConfig` not specified.
### Changed
- `@reportportal/client-javascript` bumped to version `5.5.1`.

## [5.3.0] - 2025-10-28
### Added
- Full http/https proxy support with `noProxy` configuration, check [Proxy configuration options](https://github.com/reportportal/client-javascript?tab=readme-ov-file#proxy-configuration-options) for more details.
### Changed
- `@reportportal/client-javascript` bumped to version `5.5.0`.

## [5.2.4] - 2025-10-20
### Added
- OAuth 2.0 Password Grant authentication, check [Authentication options](https://github.com/reportportal/agent-js-playwright?tab=readme-ov-file#authentication-options) for more details.
### Fixed
- Intermittent issue with empty launches.
### Changed
- `@reportportal/client-javascript` bumped to version `5.4.3`.

## [5.2.3] - 2025-10-02
### Added
- Allow configuring the HTTP retry strategy via `restClientConfig.retry` and tune the [default policy](https://github.com/reportportal/client-javascript?tab=readme-ov-file#retry-configuration).
### Changed
- `@reportportal/client-javascript` bumped to version `5.4.2`.
### Security
- Updated versions of vulnerable packages (axios).

## [5.2.2] - 2025-09-08
### Fixed
- [#187](https://github.com/reportportal/agent-js-playwright/issues/187) Logs being displayed in incorrect order and with identical timestamps.

## [5.2.1] - 2025-08-27
### Fixed
- [#184](https://github.com/reportportal/agent-js-playwright/issues/184) Test run failures in case of string static annotations and skipping reasons used.

## [5.2.0] - 2025-08-22
### Added
- Semantic names for test artefacts based on the test names. Resolves [#173](https://github.com/reportportal/agent-js-playwright/issues/173).
### Changed
- Use Playwright's `testInfo.annotations` for ReportPortal runtime data for tests. Addresses [#113](https://github.com/reportportal/agent-js-playwright/issues/113).
- Revert time format back to milliseconds (based on [#217](https://github.com/reportportal/client-javascript/issues/217#issuecomment-2659843471)). This is also fixing the issue with agents installation on ARM processors [#212](https://github.com/reportportal/agent-js-cypress/issues/212).
- `@reportportal/client-javascript` bumped to version `5.4.1`.
### Security
- Updated versions of vulnerable packages (axios).

## [5.1.11] - 2024-09-23
### Changed
- The agent now supports reporting the time for launches, test items and logs with microsecond precision in the ISO string format.
  For logs, microsecond precision is available on the UI from ReportPortal version 24.2.
- `@reportportal/client-javascript` bumped to version `5.3.0`.

## [5.1.10] - 2024-09-17
### Changed
- `@reportportal/client-javascript` bumped to version `5.2.0`.

## [5.1.9] - 2024-06-26
### Changed
- `@reportportal/client-javascript` bumped to version `5.1.4`.
### Security
- Updated versions of vulnerable packages (braces).

## [5.1.8] - 2024-04-11
### Changed
- `@reportportal/client-javascript` bumped to version `5.1.3`, new `launchUuidPrintOutput` types introduced: 'FILE', 'ENVIRONMENT'.

## [5.1.7] - 2024-02-21
### Changed
- `@reportportal/client-javascript` bumped to version `5.1.2`.
### Fixed
- Setting step id in case of existing one, thanks to [noacohen1](https://github.com/noacohen1).

## [5.1.6] - 2023-12-19
### Fixed
- Serial mode execution. Fix invocations calculation for indirect test parents.

## [5.1.5] - 2023-12-19
### Added
- `extendTestDescriptionWithLastError` option to the RP config to be able to toggle the last error log attaching to the test description.
### Fixed
- Test results inconsistency while using [serial mode](https://playwright.dev/docs/test-retries#serial-mode).
### Changed
- `@reportportal/client-javascript` bumped to version `5.0.15`. Logging link to the launch on its finish now available by default.

## [5.1.4] - 2023-10-05
### Changed
- `@reportportal/client-javascript` bumped to version `5.0.14`.

## [5.1.3] - 2023-09-07
### Fixed
- [#111](https://github.com/reportportal/agent-js-playwright/issues/111) Test is not finished when `expect().toPass()` exceed test timeout.
### Changed
- `@reportportal/client-javascript` bumped to version `5.0.13`. `launchUuidPrint` and `launchUuidPrintOutput` configuration options introduced.

## [5.1.2] - 2023-06-23
### Changed
- `token` configuration option was renamed to `apiKey` to maintain common convention.
- `@reportportal/client-javascript` bumped to version `5.0.12`.

## [5.1.1] - 2023-06-13
### Fixed
- Nested steps and launch finishing when `includeTestSteps: true`. Addressed [#76](https://github.com/reportportal/agent-js-playwright/issues/76), [#97](https://github.com/reportportal/agent-js-playwright/issues/97).

## [5.1.0] - 2023-06-05
### Added
- `launchId` option to the config to attach run results to an existing launch. Related to parallel execution on one and several machines [#86](https://github.com/reportportal/agent-js-playwright/issues/86).
- `uploadVideo` and `uploadTrace` options to the config to disable auto-attaching the Playwright's [video](https://playwright.dev/docs/api/class-testoptions#test-options-video) and [trace](https://playwright.dev/docs/api/class-testoptions#test-options-trace). Addressed [#98](https://github.com/reportportal/agent-js-playwright/issues/98).
### Changed
- `@reportportal/client-javascript` bumped to version `5.0.11`.

## [5.0.11] - 2023-04-13
### Fixed
- Errors in case of Playwright doesn't provide the internal `_staticAnnotations` property to the `TestCase`s.
### Added
- [`printsToStdio`](https://playwright.dev/docs/api/class-reporter#reporter-prints-to-stdio) method implemented. Now the Playwright will provide additional output to the terminal to enhance user experience in case of only `@reportportal/agent-js-playwright` reporter used.

## [5.0.10] - 2023-04-12
### Fixed
- Issue with suites finishing after run interruption via Playwright [`globalTimeout`](https://playwright.dev/docs/api/class-testconfig#test-config-global-timeout).

## [5.0.9] - 2023-03-21
### Fixed
- Issue [#79](https://github.com/reportportal/agent-js-playwright/issues/79) with duplicating tests with wrong statuses using `testInfo.fail()`.
- Issue [#85](https://github.com/reportportal/agent-js-playwright/issues/85) with suites finishing when retrying statically annotated (`.fixme()` or `.skip()`) tests. The issue still reproducible in some rare cases, refer [Issues troubleshooting](./README.md#issues-troubleshooting) for details.
### Changed
- `testCase.outcome()` used instead of `testResult.status` to calculate the final status for the test case in RP. Thanks to [clouddra](https://github.com/clouddra).
- `testCase.id` used instead of full test path to identify the test case.
- `engines` field in `package.json`. The agent supports the minimal version of `Node.js` required by `@playwright/test` (>=14).
- TypeScript compilation target changed to ES6.
- Docs [Attachments](./README.md#attachments) section actualized.
- `@reportportal/client-javascript` bumped to version `5.0.8`.

## [5.0.8] - 2022-09-28
### Fixed
- Issue [#46](https://github.com/reportportal/agent-js-playwright/issues/46) with suites finishing when retrying skipped tests.
- Issue [#69](https://github.com/reportportal/agent-js-playwright/issues/69) with wrong logs attaching.

## [5.0.7] - 2022-09-15
### Fixed
- Suites finishing algorithm bugfixes

## [5.0.6] - 2022-09-13
### Fixed
- [#56](https://github.com/reportportal/agent-js-playwright/issues/56) and [#57](https://github.com/reportportal/agent-js-playwright/issues/57)
  Error (cannot read property of undefined 'rootSuite').
- Launch finishing for skipped tests with retries.
### Added
- Ability to switch on/off adding Playwright project names to code reference via config property `includePlaywrightProjectNameToCodeReference`.

## [5.0.5] - 2022-07-12
### Fixed
- Error with test steps finishing
- Test steps nesting structure
- Launch mode property support

## [5.0.4] - 2022-05-30
### Fixed
- [#42](https://github.com/reportportal/agent-js-playwright/issues/42) Error when using same filenames
- Error is related to retries due to which the launch is not finish
- [#45](https://github.com/reportportal/agent-js-playwright/issues/45) Agent failed when enabled includeTestSteps

## [5.0.3] - 2022-04-04
### Added
- Ability include test steps to the report on log level via config property `includeTestSteps`.
### Fixed
- The correct end time for suites is now displayed.

## [5.0.2] - 2022-02-04
### Added
- Ability to attach logs to items via `console.*` [methods](./README.md#logging)
### Fixed
- [#26](https://github.com/reportportal/agent-js-playwright/issues/26) Error when value is not allowed for field 'status'

## [5.0.1] - 2022-01-17
### Added
- Ability to attach screenshots and other files via [test info attachments](https://playwright.dev/docs/api/class-testinfo#test-info-attachments)
- TypeScript definitions provided
### Fixed
- Error when reporting tests without describe blocks
- Escape codes removed from error messages and stacktrace
### Changed
- Package size reduced

## [5.0.0] - 2021-12-16
### Added
- Full compatibility with ReportPortal version 5.\* (see [reportportal releases](https://github.com/reportportal/reportportal/releases))
