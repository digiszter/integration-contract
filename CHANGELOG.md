# Changelog

The versions of the integration contract. The versioning is [SemVer](https://semver.org/): a change that can break an
adapter is a new major version, an addition a minor one, a clarification a patch (`README.md`).

## 1.0.0 (2026-12-02)

- The contract (`INTEGRATION-CONTRACT.md`): functions and their versions, in-process and HTTPS adapters, compatibility,
  binding and fail-closed states, the HTTPS envelope (`/api/integration/v1/<function>/<instance>`) and its answers,
  logging, maintenance and restore.
- The schemas and examples of the core functions: `core.printers` 1.0 (`print-counters/`), `core.entry_system` 1.0
  (`entry-events/`), `core.wifi` 1.0 (`wifi-control/`: the report and the desired state) and the public website feeds
  1.0 (`website-feed/`).
