# Changelog

The versions of the integration contract. The versioning is [SemVer](https://semver.org/): a change that can break an
adapter is a new major version, an addition a minor one, a clarification a patch (`README.md`); the versions come
from `tools/package-export/prepare.sh`, never written by hand.

## 1.1.9 (2026-12-21)
<!-- release-inputs: sha256:c4be130c8c2822a3b5c8f8934a62d748121452199b8cc17d5d2b8edff349a070 -->

- docs(license): replace the product licences with one School OS licence
- docs(license): link the public security policy and keep the terms in one place

## 1.1.8 (2026-12-17)
<!-- release-inputs: sha256:4f027a71ebb1c2305c531fa937f0e12d8a13f14e2d6462d26ae66b2ff8ada4b1 -->

- docs(license): licence 1.3 without source paths and with both public images

## 1.1.7 (2026-12-17)
<!-- release-inputs: sha256:cde9a7f45d6b9f5f14b89d947dfbc3b74079dc3582f48c92dec16518f749fd3e -->

- docs(integration-contract): name where a production contract is requested

## 1.1.6 (2026-12-16)
<!-- release-inputs: sha256:0bc666354389d4f79ff9c5bde893342e1c2a8bd322d02a729fede885755c06e1 -->

- docs(license): publish the Production License with the public licence texts
- docs(license): licence 1.2 with the public production image and the termination of rights

## 1.1.5 (2026-12-11)
<!-- release-inputs: sha256:a2cbb20afb9f852de1c3313c415594ff93363c3ad109e940b44dbdb82f8326db -->

- fix(package-export): publish the 0.1.0-fast.1 images' missing third-party licence texts with the licences

## 1.1.4 (2026-12-11)
<!-- release-inputs: sha256:b2da6996b2ec7fabf2ca37edfcdd215072d6a86e36ed3404180a9fdbacabdb72 -->

- docs(license): clarify the licences in version 1.1 and add their English translation

## 1.1.3 (2026-12-10)
<!-- release-inputs: sha256:3b7aa1342609364ad22d59238c23aadab926b973ba4bdd1d7060ab21cf305823 -->

- docs(packages): point to the public text of the School OS development licence

## 1.1.2 (2026-12-10)
<!-- release-inputs: sha256:0695a2f5f2dc17631ef1b5eb3e273507cd855dd4a240413faf925a4df9c919f3 -->

- docs(packages): license the module API, test kit and integration contract under Apache-2.0

## 1.1.1 (2026-12-03)
<!-- release-inputs: sha256:a92129e23cb9f6049339cae36bbc5b1d76c80b88f70e2ca7e4e07c03c3e514ca -->

- docs(packages): make the exported components' texts generic and English
- docs(packages): give the test kit's standalone setup and drop commit and pull request wording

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
