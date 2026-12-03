# school-os/integration-contract

The vendor-neutral integration contract of School OS: how an adapter delivers a function's data to the host, in
process (a module package) or over HTTPS (an outside middleware), and the JSON schemas of the core functions.

- `INTEGRATION-CONTRACT.md`: the contract (functions, adapters, compatibility, binding, fail-closed states, the
  HTTPS envelope and its answers, the sender's duties, logging, maintenance and restore).
- `<directory>/*.json`: per core function and per public feed its JSON schemas (`schema-1.0.json`, `report-1.0.json`,
  …) and examples (`example-*.json`). The schemas are byte for byte the ones the host validates with; a published
  schema never changes, a new version is a new file beside it.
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

This repository is a one-way, automatic export of the School OS repository; nothing is developed or merged here (see
`NOTICE`).
