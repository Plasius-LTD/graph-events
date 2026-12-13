# Changelog

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**, and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.21] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.20] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.19] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.18] - 2026-10-21

- Restore trusted-push CI to the approved quarantined self-hosted Linux/X64 group,
  with bounded jobs, credential-free checkout, clean lockfile installation and
  final-package admission; preserve hosted exact-main npm OIDC publication.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.17] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.16] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.15] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.14] - 2026-09-27

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-27). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.13] - 2026-09-20

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-20). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.12] - 2026-09-13

### Changed
- Refresh compatible npm dependencies from the registry for the weekly dependency maintenance wave.


- **Added**
  - (placeholder)

- **Changed**
  - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.
  - Added a pre-publication package inventory check to the package lifecycle.
  - (placeholder)

- **Fixed**
  - Added exact-commit CI dispatch and disabled package-manager cache finalization in both hosted validation jobs.
  - (placeholder)

- **Security**
  - Removed the npm write-token path, added a fail-closed npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to reviewed CI.
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - Moved reviewed CI to explicit GitHub-hosted runners while retaining the same-repository pull-request guard.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - (placeholder)

## [0.1.11] - 2026-06-28

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed development dependency baselines to `@types/node@26.0.1`, `@typescript-eslint/*@8.62.0`, and `eslint@10.6.0`.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.10] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.9] - 2026-06-22

- **Added**
  - Added replayable projection checkpoint primitives (`ReplayableProjector`, `InMemoryProjectorCheckpointStore`) for stream-safe, idempotent downstream projection batch processing.

- **Changed**
  - `GraphEventProcessor` remains unchanged; public package API now includes reusable checkpointing utilities in addition.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.6] - 2026-05-13

- **Added**
  - Version ordering guard to skip out-of-order hydration events.
  - Schema compatibility guard via `supportedSchemaVersions`.
  - Event telemetry for lag, processed outcomes, and failures.
  - Contract compatibility test suite for event envelope/schema handling.
  - ADR-0003 documenting event ordering and telemetry baseline.

- **Changed**
  - `GraphEventProcessResult` now includes optional `reason` for skipped events.
  - README now documents processing guarantees and TTL fallback linkage.

- **Fixed**
  - N/A

- **Security**
  - N/A

## [0.1.5] - 2026-05-13

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.4] - 2026-04-21

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.3] - 2026-04-02

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.2] - 2026-03-06

- **Added**
  - Version ordering guard to skip out-of-order hydration events.
  - Schema compatibility guard via `supportedSchemaVersions`.
  - Event telemetry for lag, processed outcomes, and failures.
  - Contract compatibility test suite for event envelope/schema handling.
  - ADR-0003 documenting event ordering and telemetry baseline.

- **Changed**
  - `GraphEventProcessResult` now includes optional `reason` for skipped events.
  - README now documents processing guarantees and TTL fallback linkage.

- **Fixed**
  - N/A

- **Security**
  - N/A

## [0.1.1] - 2026-03-05

### Added

- Initial package scaffolding.
- Initial source implementation and baseline tests.
- CI/CD workflow baseline for GitHub Actions and npm publish path.

[0.1.1]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.1
[0.1.2]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.2
[0.1.3]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.3
[0.1.4]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.4
[0.1.5]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.5
[0.1.6]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.6
[0.1.9]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.9
[0.1.10]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.10
[0.1.11]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.11
[0.1.12]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.12
[0.1.13]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.13
[0.1.14]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.14
[0.1.15]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.15
[0.1.16]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.16
[0.1.17]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.17
[0.1.18]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.18
[0.1.19]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.19
[0.1.20]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.20
[0.1.21]: https://github.com/Plasius-LTD/graph-events/releases/tag/v0.1.21
