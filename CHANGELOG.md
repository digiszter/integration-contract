# Changelog

The versions of the integration contract. The versioning is [SemVer](https://semver.org/): a change that can break an
adapter is a new major version, an addition a minor one, a clarification a patch (`README.md`); the versions come
from `tools/package-export/prepare.sh`, never written by hand.

## 1.1.0 (2026-12-02)
<!-- release-inputs: sha256:f8c1ba9b01744e706b9bd0f3ba3c8374b7af2da68641f0f7c345569f45b81029 -->

- feat(package-export): guard the module API's and the contract's compatibility boundaries

## 1.0.0 (2026-12-02)
<!-- release-inputs: sha256:cefe3897d9978dc200dbc7c76c967a8773431ec8cd578eb0d40daf93ebc61f26 -->

- The contract (`INTEGRATION-CONTRACT.md`): functions and their versions, in-process and HTTPS adapters, compatibility,
  binding and fail-closed states, the HTTPS envelope (`/api/integration/v1/<function>/<instance>`) and its answers,
  logging, maintenance and restore.
- The schemas and examples of the core functions: `core.printers` 1.0 (`print-counters/`), `core.entry_system` 1.0
  (`entry-events/`), `core.wifi` 1.0 (`wifi-control/`: the report and the desired state) and the public website feeds
  1.0 (`website-feed/`).
