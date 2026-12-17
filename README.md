# school-os/integration-contract

The vendor-neutral integration contract of School OS: how an adapter delivers a function's data to the host, in
process (a module package) or over HTTPS (an outside middleware), and the JSON schemas of the core functions.

- `INTEGRATION-CONTRACT.md`: the contract (functions, adapters, compatibility, binding, fail-closed states, the
  HTTPS envelope and its answers, the sender's duties, logging, maintenance and restore).
- `<directory>/*.json`: per core function and per public feed its JSON schemas (`schema-1.0.json`, `report-1.0.json`,
  …) and examples (`example-*.json`). The schemas are byte for byte the ones the host validates with; a published
  schema never changes, a new version is a new file beside it.
- `LICENSE`, `NOTICE`: the licence (Apache-2.0) and the copyright notice.
- `school-os-license/`: the School OS licences, the Development License (`LICENSE-DEVELOPMENT.md`) and the Production
  License (`LICENSE-PRODUCTION.md`), with the licence structure they build on (`LICENSE.md`) and the `NOTICE`, byte for
  byte as the School OS source carries them ([School OS licences](#school-os-licences)); in
  `school-os-license/supplements/`, a published School OS release's supplement to its images' third-party notices
  (`<version>.md`).
- `CHANGELOG.md`: the versions. [SemVer](https://semver.org/): a change that can break an adapter (a removed or
  stricter rule, a new required field, a new major version of a schema) is a new major version; an addition (a new
  function, an optional field, a new minor version of a schema) a minor one; a clarification a patch.

## Use

Every version is a Release of this repository with three files: `integration-contract-X.Y.Z.zip` (the files above at
its root), `integration-contract.json` (the manifest: the version, its source, every file's sha256) and `SHA256SUMS`
(the archive and the manifest).

```sh
v=1.0.0
gh release download "$v" --repo <owner>/integration-contract
sha256sum -c SHA256SUMS
unzip "integration-contract-$v.zip" -d integration-contract
```

The tag of a version marks the archive's content; a published version is never changed, a fix is a new version.

## Source

This component is developed in the School OS repository: the contract page and the core functions' schemas and
examples. This repository is a one-way, automatic export with one snapshot per released version, traceable to its
source. Nothing is developed or merged here; a change goes into the School OS repository and reaches the component with
its next released version.

## School OS licences

The School OS licences are published here, in `school-os-license/`, so that anyone can read them before pulling an image
or installing School OS: the Development License (`LICENSE-DEVELOPMENT.md`), under which School OS, its development
image (`ghcr.io/<owner>/school-os-dev`) included, is used for development, testing and evaluation; the Production
License (`LICENSE-PRODUCTION.md`), under which an institution runs School OS in production, granted by a contract with
the rights holder (reading or downloading it grants no right); and the licence structure they build on (`LICENSE.md`)
with the `NOTICE`. The files are the School OS source's own, copied unchanged by the export, and a licence change
reaches this repository with the next version. Each version keeps the texts current at its release, so an earlier
licence version stays readable under the tag that carried it; a School OS release names its licence versions with their
sha256 in its signed release manifest, and each image holds its own licence, the licence structure and the `NOTICE` in
`/usr/share/school-os/licenses/`. These files are the licence of School OS, not of this component. A contract for
production use is requested from the rights holder, at the contact address on the profile page of the organisation
that publishes this repository.

A published release is never changed. If its images lack a third-party notice, the missing text is published here
afterwards, in `school-os-license/supplements/<version>.md`, naming the images by digest; the next release's images
carry it.

## Licence

Copyright 2026 Frank Tamás. Licensed under the Apache License, Version 2.0 (`LICENSE`, `NOTICE`). A version released
before this licence keeps the terms it was released under.
