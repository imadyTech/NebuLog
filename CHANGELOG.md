# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[semantic versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.6] — 2026-12-24

Two checks that were watching the wrong thing, a content security policy that had gone stale
without anything noticing, and the December platform patches. All three supply-chain layers clean.

**This release carries the .NET 10.0.16 servicing update of 2026-12-08** (26 CVEs across the runtime
and ASP.NET Core, including several remote-code-execution fixes). Both layers are covered: the
`Microsoft.*` packages were raised to 10.0.16, and the rebuilt image carries the 10.0.16 shared
runtime — verified in the deployed image with `dotnet --list-runtimes`, against 10.0.15 in 2.1.5.
Microsoft notes that three of those CVEs are not remediated by updating the base image alone and
require the application to be rebuilt, which is what this release is.

### Fixed

- The linearity benchmark for `LogStore` now **counts the entries the filter examines** instead of
  comparing two wall-clock measurements. It asserts exactly 25,000 and 100,000 examinations — no
  threshold, no tolerance, no clock.

  The timing version failed six Dependabot pull requests on 2026-11-18 that touched nothing in the
  dashboard (ratios of 11.40, 9.83 and 8.10 against a threshold of 8). The median-of-five sampling
  added in 2.1.5 did not help, because the fault was never an occasional spike: the ratio's
  denominator is only 1–2 ms on a shared runner, so the ratio *amplified* the runner's noise rather
  than cancelling the machine out. The 2.1.5 note calling that a fix was premature. Probed against a
  deliberately quadratic filter, the counting assertion reports 312,512,500 against an expected
  25,000.

- `HubIntegrationTests.SendCommandReachesTheTargetProducer` no longer races the server. The client's
  `StartAsync` returns when the handshake response arrives, but the hub registers the connection in
  `OnConnectedAsync`, which is dispatched after that response is written — so a `SendCommand`
  addressed by connection id could reach the server before the registry knew the producer. The test
  now waits for the `ClientsChanged` broadcast, which is the order the product itself works in: an
  operator only ever learns a connection id from that broadcast, sent after registration. The race
  was in the test, not in the hub. Reproduced by widening the window with a delay in
  `OnConnectedAsync`: the old form then fails with the exact CI message, the new form passes.

### Changed

- Dependabot no longer opens major-version pull requests for **any** package, in any of the six
  manifests. Moving to .NET 11 means moving the base images, `global.json`, the target framework and
  CI together, which is a work order rather than a dependency bump; five such pull requests opened
  on 2026-11-18 could not build against a net10.0 project.

  The first version of this rule named only `Microsoft.*`, and `Scalar.AspNetCore` 2.20.0 → 3.5.1
  walked straight through it on 2026-12-18 because it is third-party. That one turned out to be
  harmless, but it changed how the reference page loads its assets and nobody looked at it before it
  merged — which is the thing the rule exists to prevent. Minors and patches still flow; a major now
  goes in by hand.

- The content security policy for `/scalar` no longer allows `cdn.jsdelivr.net` as a script, style
  or font source. Since Scalar.AspNetCore 3.x the reference page serves its own bundle from
  `/scalar` instead of pulling it from the CDN, so those allowances were admitting a third-party
  script host that the page does not use — on the one path in the whole application that ever
  allowed one. `'unsafe-inline'` stays: the page still emits an inline configuration script.

  `HostInfrastructureTests.ScalarGetsItsOwnWiderPolicy` was green throughout, because it asserted
  that the string `cdn.jsdelivr.net` appeared in the policy — never that the policy covered what the
  page loads. It now reads the hosts out of the served markup and checks them against the policy, so
  the two stay in step in both directions, and requires the extracted asset list to be non-empty so
  a markup change cannot quietly reduce the check to a no-op. That guard earned its place
  immediately: the first version of the extraction only matched root-relative URLs and Scalar writes
  them document-relative, so it found nothing.
- The remaining .NET packages are grouped into one `dotnet` pull request. Versions live in a single
  central `Directory.Packages.props` and several sit on adjacent lines; Git merges with three lines
  of context, so separate pull requests changing adjacent lines conflict with each other.

### Dependencies

Fourteen grouped Dependabot pull requests, merged 2026-12-18 to 2026-12-24. Minor and patch only —
the major-version rule held, with nothing to review by hand.

- `Microsoft.*` 10.0.15 → **10.0.16** (the December servicing update described above), arriving as
  one grouped pull request rather than eleven.
- OpenTelemetry instrumentation 1.21.0 → 1.22.0, now level with the core packages again.
- `Google.Protobuf` 3.36.2 → 3.37.1, `Grpc.Tools` 2.85.0 → 2.86.0, `Scalar.AspNetCore` 3.5.1 →
  3.6.0, `xunit.v3` 4.0.3 → 4.0.4.
- TypeScript 7.0 → 7.1 across all four npm manifests; `tsc -b` passes, so this is type-checked
  rather than only bundled. Vite 8.4.0 → 8.4.4, oxlint 1.95.0 → 1.98.0, jsdom 31.0.1 → 31.3.0,
  react-router 8.5.3 → 8.5.5, Playwright 1.66.0 → 1.66.1.
- The `ws` memory-exhaustion advisory (GHSA-37g9-w4hg-h9qr) reached the lockfile and is resolved.
  It had been assessed as unreachable — the built bundle carries SignalR but none of `ws` — so this
  closes it rather than fixing an exposure.

## [2.1.5] — 2026-11-12

Dependency maintenance, plus a fix to the benchmark that blocked the previous attempt. All three
supply-chain checks were clean before and after.

**2.1.4 has a tag but no images.** Its release build failed on the benchmark described under Fixed,
on the same commit whose `master` build had passed minutes earlier — the clearest possible sign the
measurement was unstable rather than the code. The tag is kept as a record of that; nothing was ever
published under it. Use 2.1.5.

### Changed

- All eleven ASP.NET Core packages are now on **10.0.15**. Dependabot raised three; the other eight
  were brought up in the same commit, as in 2.1.3 — mixed patch versions let NuGet resolve
  transitive dependencies in combinations nobody chose.
- `Scalar.AspNetCore` 2.20.0, `react-router` 8.5.1, `@tanstack/react-virtual` 3.14.26, Playwright
  1.65.0, `vite` 8.3.6 in the browser sample, `xunit.v3` 4.0.3, and the grouped dev-tooling bumps
  for both front ends.

### Fixed

- The linearity benchmark used a single sample per size, and divided by the 25,000-entry time —
  under two milliseconds on a fast machine. One GC pause or JIT moment in that denominator was
  enough to triple the ratio, which is how a shared runner produced 9.9x for code that measures
  2.6–3.5x locally. It now takes the median of five runs after a discarded warm-up pass. Measured
  over eight consecutive runs the ratio is 3.89–4.91 — both tighter and closer to the theoretical
  4x, because the old ordering charged JIT time to the denominator and quietly flattered the
  result. The 8x threshold is unchanged; a real quadratic still measures 15.4x.

### Left alone, deliberately

- `OpenTelemetry.Instrumentation.AspNetCore` is on 1.20.2 while the other OpenTelemetry packages
  are on 1.20.1. Unlike the ASP.NET Core case, this one **is** a difference in release cadence:
  1.20.2 was published for the instrumentation package only, and 1.20.1 is the newest release of
  the rest. There is nothing to align.
- `Microsoft.Extensions.DependencyModel` still resolves to 10.0.10 transitively, for the reasons
  given in 2.1.3.

## [2.1.3] — 2026-10-29

Dependency maintenance. No functional change, and no vulnerability was reachable in 2.1.2 — all
three supply-chain checks were clean before and after.

### Changed

- All eleven ASP.NET Core packages are now on **10.0.14**. Dependabot had raised four of them; the
  remaining seven were brought up in one commit rather than waiting for separate pull requests.
  Mixed patch versions let NuGet resolve transitive dependencies in combinations nobody chose, and
  the October SignalR advisories landed on `SignalR.Protocols.MessagePack` — which was one of the
  seven lagging behind.
- `react-router` 8.5.0, `@tanstack/react-virtual` 3.14.22, `vite` 8.3.5 (console and browser
  sample), `oxlint` 1.89.0, `Grpc.Tools` 2.85.0, and the usual dev-tooling bumps.

### Not changed, deliberately

- `Microsoft.Extensions.DependencyModel` still resolves to 10.0.10 as a transitive dependency of the
  test host. It has no known advisory and never reaches a production image. Pinning it explicitly
  would add a permanent maintenance entry for the sake of a tidy version list; the scanner will
  raise it if it ever matters.

## [2.1.2] — 2026-10-23

Dependency maintenance. No functional change, and nothing here fixes a vulnerability that was
reachable in 2.1.1 — see the note below.

### Changed

- OpenTelemetry 1.19.1 → **1.20.1** across the SDK, the OTLP exporter, the hosting extensions and
  both instrumentation packages. This is the one upgrade worth watching: NebuLog builds on SDK
  internals (`BaseExporter<LogRecord>`, `BaseProcessor<LogRecord>`, `LoggerProviderBuilder`), so a
  minor version is not automatically safe. All 251 tests pass, including the compatibility test that
  drives the stock OTLP exporter end to end.
- React and React DOM 19.2.8 → 19.3.1 in the console and the shop; `@tanstack/react-virtual`
  3.14.15 → 3.14.21; Playwright 1.64.1; `Scalar.AspNetCore` 2.18.0 → 2.18.2; plus the usual
  dev-tooling bumps.
- Dependabot now covers all four npm manifests, so `web/shop`, `tests/smoke` and `samples/browser`
  received their first updates since they were added.

### Note on the October 2026 ASP.NET Core advisories

A batch of advisories was published on 2026-10-13, including two rated Critical in Kestrel
([CVE-2026-88092](https://github.com/dotnet/announcements/issues/472), request smuggling;
[CVE-2026-70188](https://github.com/dotnet/announcements/issues/462), security feature bypass). All
are fixed in 10.0.13.

Kestrel ships in the shared framework, not as a NuGet package, so `dotnet list package
--vulnerable` does not report it — checking the runtime inside the image is what answers the
question. The 2.1.1 image was verified to carry `Microsoft.AspNetCore.App 10.0.13`, so it already
contained these fixes; 2.1.2 is built on the same or newer runtime.

## [2.1.1] — 2026-10-14

### Security

- Updated the ASP.NET Core packages from 10.0.12 to 10.0.13, which carries the fixes for two
  SignalR advisories published after 2.1.0:
  - [GHSA-86xp-94pg-8r6r](https://github.com/advisories/GHSA-86xp-94pg-8r6r) (moderate, CVSS 5.3) —
    the MessagePack protocol can consume excessive memory deserializing deeply nested arrays from a
    client. **This one is reachable here**: NebuLog uses the MessagePack protocol, and although the
    hub requires an authenticated principal, the read-only demo account is open to anyone.
  - [GHSA-334f-vvp4-7g6p](https://github.com/advisories/GHSA-334f-vvp4-7g6p) (high, CVSS 7.5) — a
    stateful-reconnect client can block broadcasts indefinitely. NebuLog does not enable stateful
    reconnect, so this path is not reachable; the package was updated because it is in the
    dependency graph, not because the server was exposed.

### Changed

- Dependabot updates merged before the above: `Scalar.AspNetCore` 2.17.13 → 2.17.14,
  `Microsoft.Testing.Extensions.CodeCoverage` 18.11.2 → 18.12.0.

## [2.1.0] — 2026-10-07

A public face for the project: a landing page, guided demos, and a small application to generate
real traffic for them.

### Added

- **Landing page** at `/`, open to anonymous visitors, with live ingest figures from a new public
  endpoint and an architecture overview. Figures quoted on the page come from the v2.0.0 evaluation
  and are kept in one file with their sources noted.
- **Guided demos** at `/demo`: eight scenarios, each opening the demo shop in one window and a
  pre-filtered console in the other.
- **NebuShop**, a deliberately small demo application in two services:
  - `nebulog-shop-orders` serves the same five operations through **both** a Minimal API and an MVC
    pipeline, so the console can show what each one logs for an identical request.
  - `nebulog-shop-payments` is called by the orders service over HTTP, which is what gives a single
    checkout one TraceId across two services.
  - Both run with no published ports; the server reverse-proxies them at `/apps/shop` for signed-in
    viewers only, with its own rate limit.
- **Console additions**: the active scenario's hint bar, removable filter chips with an
  "N of M in buffer" count, filtering by TraceId, a panel summarising the visitor's own requests,
  and two-way synchronisation between the filters and the URL, so a view can be shared as a link.
- **`GET /api/public/summary`** and **`GET /api/public/site-config`**: anonymous, output-cached for
  five seconds, separately rate limited. The summary returns totals, a 60-second rate curve, a
  service *count* and an uptime — never log content, and never service names.
- Design tokens shared by the console, the shop and the site pages, with self-hosted fonts so the
  content security policy can keep `font-src 'self'`.

### Changed

- Signing in now lands on `/demo` rather than the console; the console moved to `/dashboard`.
- The login page leads with the read-only demo visitor and offers staff sign-in second.
- `returnUrl` is honoured only for same-origin paths, so the sign-in page cannot be used as an open
  redirect.
- The contrast check in CI now covers the shared site tokens as well as the console theme.

### Fixed

- The shop's assets were requested relative to the document, which resolved to the wrong directory
  when the page was opened without a trailing slash and left it blank. They are now referenced by
  the full proxied path, with a test that reads the built HTML.
- The hint bar's buttons used a border that measured 2.70:1 against the bar's tint, under the 3:1
  WCAG 1.4.11 asks of a control boundary.

## [2.0.0] — 2026-10-05

A complete rewrite on .NET 10 around OpenTelemetry. v1's code is not carried forward; it is archived
at the [`v1-final`](https://github.com/imadyTech/NebuLog/tree/v1-final) tag.

### Added

- **OpenTelemetry-native ingest.** Applications log through the standard `ILogger` and the official
  OTel SDK exports. Two receivers — `NebuLogExporter` over SignalR with MessagePack, and OTLP/HTTP
  at `POST /v1/logs` in protobuf or JSON, gzip optional — converge on one `ILogIngestor`.
- **Authentication and authorisation from the start.** Cookie sessions for people, hashed API keys
  for programs, selected per request by a policy scheme. Roles: Viewer, Operator, Admin, Producer.
  No registration endpoint; accounts are seeded from configuration.
- **A React console** holding entries in a fixed-capacity ring outside React state, committing
  batches per animation frame, maintaining filter results incrementally and virtualising the table:
  about 51 rows in the DOM for a 100,000-entry buffer.
- **`RedactionProcessor`**, masking sensitive attribute values before anything leaves the process.
- **Production hygiene**: read-only root filesystem, non-root user, a single writable volume,
  immutable image tags, ProblemDetails errors, health probes, rate limiting and forwarded-header
  handling that trusts only configured networks.
- 280 automated tests, including a compatibility test that drives the stock OTLP exporter end to end
  with nothing but a URL.

### Changed

- Target framework .NET 6 → .NET 10; central package management; `.slnx` solution format.
- Tests run on Microsoft.Testing.Platform, as .NET 10 no longer supports VSTest.

### Fixed

- **Cross-site scripting.** v1 inserted log bodies into the page as HTML, so any producer could run
  script in the dashboard. All content is now rendered as text, enforced by two CI checks.
- **The hub was open to anyone.** It now requires an authenticated principal.
- **The project would not build from a clean clone.**
- **57 dependency advisories** (8 critical, 12 high, 37 moderate) are gone with the rewrite.

## 1.x — 2018 to 2022

Developed as *MyLogger* from December 2018, renamed **NebuLog** in August 2019, and released as the
`imady.NebuLog` NuGet packages. Logs travelled over SignalR to an ASP.NET Core MVC dashboard, with
collectors for MVC, WPF, Unity and Blazor WebAssembly hosts, custom live statistics (2020) and Unity
3D monitoring (2022). The repository was included in the GitHub Arctic Code Vault in 2020. The final
state is archived at [`v1-final`](https://github.com/imadyTech/NebuLog/tree/v1-final); the author's
contemporary write-ups are linked from the README.

[2.1.5]: https://github.com/imadyTech/NebuLog/compare/v2.1.3...v2.1.5
[2.1.3]: https://github.com/imadyTech/NebuLog/compare/v2.1.2...v2.1.3
[2.1.2]: https://github.com/imadyTech/NebuLog/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/imadyTech/NebuLog/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/imadyTech/NebuLog/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/imadyTech/NebuLog/releases/tag/v2.0.0
