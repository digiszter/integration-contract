# Vendor-neutral integration contract

School OS owns the function, the business rules, the data model and the versioned interface. The translation to a
vendor's system is a separate **adapter**: an explicitly installed module (the in-process form) or an outside
middleware (the HTTPS form). This page is their common ground: the elements of the contract, the rules of the two forms
and the behaviour during maintenance and restore.

## The elements of the contract (`school-os/module-api` 2.1 or newer, `SchoolOs\ModuleApi\Integration`)

- **Function** (`IntegrationFunction`): with a namespace (`<module>.<name>`, e.g. `example_notes.note_feed`), a
  `MAJOR.MINOR` version, its own **port** (one interface per function, no mega-interface), optional **capabilities**
  (`for_parents`…) and an optional inbound handler (`InboundHandler`). It is registered by the function's owner: a
  module with `Registrar::integrationFunction()`, the core at its own registration point. A core function's port and value objects are in the module API
  (`school-os/module-api`, e.g. `Printing\PrintersSource`): its adapter is a module package, built on the API only
  (`module-boundary`). The core asks for a core function's adapter through its own port, the installation binds it under `adapters.core.<name>.<instance>`,
  and its adapter comes from a module, as any function's. The `core` namespace is the core's: no module named `core`
  can be installed, and the startup checks the function ids for collisions.
  A core function has one name everywhere, generic and vendor-neutral: the `<name>` in the function id (`core.<name>`),
  in the binding's key (`adapters.core.<name>`) and in its switch (`integrations.<name>`); there are
  no aliases. The core functions: `core.printers`,
  `core.entry_system`, `core.calendar`, `core.directory`, `core.website_feed`, `core.wifi`. A core function is the core's (`foreign` when a module asks
  for it); the core may share the function of public, read-only data with every module (`CoreIntegrationFunction`
  `forModules`, without an inbound handler and a state): `core.website_feed`.
- **Adapter** (`IntegrationAdapter`): a provider's (`<module>.<name>`) in-process implementation of one version of a
  function, with its capabilities. Any installed module may register one (`Registrar::integrationAdapter()`), without
  a change to the function's module or to the core. It neither gives nor brings a right: a user's right comes from the
  module's declared permission bundle, approved by the rights administrator; a machine credential belongs to the binding's instance only.
- **Compatibility** (`Compatibility::problems()`): the same major version, the adapter's minor version at most the
  function's, only capabilities the function knows, the port is an interface and the adapter implements it.
- **Version boundaries**: whatever is a compatibility boundary of its own has a version of its own and changes on its
  own:
  - the **function** (`MAJOR.MINOR`, its port's `VERSION` constant and its registration): the host serves it, the
    adapter fits it (above, „Compatibility”);
  - the **protocol** and the HTTPS **envelope** (the `v1` of the path, „The two forms”): an incompatible change is a new
    path, the old one stays beside it;
  - the **JSON schemas** of the function's messages (`<directory>/schema-<version>.json`, with several messages
    `<name>-<version>.json`; the `$id` names the protocol, the function and the version): the version the host serves is
    that of the newest released schema, and a schema never comes before the host serves it;
  - the schemas of the public **feeds** (`website-feed/<feed>-<version>.json`), independent of the functions;
  - the **package** (`school-os/integration-contract`, SemVer) and its form (the archive's root, the manifest, the
    `SHA256SUMS`).

  A released schema never changes: a new, incompatible version is a new file beside the old one (a minor version of the
  package), dropping a schema (the end of its support) a major version of the package. A consumer builds on a fully
  released version only: with every file of its Release.
- **Binding**: only the installation's settings choose (`adapters.<module>.<function>.<instance>`): exactly one provider
  and one form per instance. The secret of an HTTPS binding (`{secret: …}`) is its own credential only: no other binding
  (nor the same one twice) may name it, and loading the settings refuses that (two in-process bindings may share an
  outbound secret). No automatic discovery, no provider fallback, no two active writers for the same target.
- **Fail closed** (`Adapters::adapter()` → `AdapterUnavailable`): without a binding `unbound`, switched off `disabled`
  (also when the provider's module is switched off), an unknown provider or one bound to HTTPS `unknown_provider`,
  another version `incompatible`, a missing capability `missing_capability`, during restore `held`, another module's
  function or another port `foreign`. Only the function concerned stops; the rest of the module works.
- **Common invariants**: `ExternalId` (the source and the external id; the source is always the binding's instance,
  never the sender's word), `InboundMessage` (validated, normalised input), `Outcome` (`accepted`/`duplicate` =
  acknowledged, only after a durable commit; `transient` with Retry-After; `permanent`; `uncertain` = not to be repeated
  blindly), `RetryPolicy` (bounded, doubling waits, honours Retry-After, gives up on a too long wait), `Freshness` and
  `AdapterStatus::health()` (healthy / disabled / unhealthy).
  Idempotency is the handler's job: the external key is unique in its own table (e.g. an `external_key` column).
- **Test kit** (`school-os/module-testkit` 2.1 or newer): `FakeAdapters` (the host's rules without a host),
  `FakeOutboundHttp` (allowlist, recorded calls), `InboundConformance::problems()` (the handler's common rules: an
  acknowledgement only after the commit, a repetition is a duplicate, bad input is permanent and writes nothing),
  `RecordingRegistrar` (the registered functions and adapters too).

## The two forms

**In-process** (an explicitly installed, trusted package; no sandbox, no new central right): the function's module asks
for the bound adapter through the `Adapters` port; the host builds it in the *provider* module's container (with that
module's ports and tables), per call, bound to the called instance (`BoundInstance`, module API 2.2 or newer): an adapter asking for it in its constructor serves that instance and calls out under it, so
one installed adapter may serve several instances, each with its own binding (credential, endpoints, token exchange),
without a setting that names the instance. Only an adapter built for the call gets the `BoundInstance`, no other class
of the module. An adapter that does not ask for it works with the instance it names itself. The startup check takes the `BoundInstance` as resolvable too. An outbound call goes only
through the `OutboundHttp` port:

- only for an in-process instance bound to its own provider and switched on;
- only to the binding's `endpoints` allowlist (an exact address, or under a base ending in `/`, without `..`), only
  https, without user info, fragment and control characters;
- the host resolves the name and checks every address: never loopback, link-local, reserved or unspecified; a private
  address (10/8, 172.16/12, 192.168/16, 100.64/10, fc00::/7) only for an endpoint with `lan: true`; an IPv4-mapped IPv6
  never; the call is pinned to the checked address, so DNS
  cannot change in between;
- without redirects and proxy, with TLS verification, with the binding's `timeout` (at most 30 s, connecting 5 s), the
  answer at most `max_bytes` (at most 1 MiB; for an in-process `core.website_feed` and `core.wifi` binding 8 MiB, as a
  poster is a full still image and a WiFi controller's device list grows with the access points; the settings check refuses more); the endpoint of a LAN device
  with a self-signed certificate (`tls_pin: sha256//…`) is bound to its public key, without a certificate authority:
  with another key nothing goes out (`permanent`);
- the credential is a `{credential}` placeholder in the header: the host puts in the binding's first secret, the
  adapter never sees the stored secret, nor does the log;
- for a token-based supplier the binding's `auth` block
  (`kind: jwt_bearer`, `token_url`, `issuer`, `scope`, `subjects`) is a token exchange by RFC 7523: a `{token}` (on behalf
  of the issuer) or `{token:<account>}` (on behalf of an account, with domain-wide delegation) placeholder in the
  header; the host signs the request with RS256 with the binding's first secret (a PEM key, or the `private_key` field of
  a JSON key file), gets the access token from the `token_url` (which must also be among the binding's endpoints, with
  the same checks) and keeps it until 60 s before it expires (by function, instance and account, only in the process's
  memory). An account outside `subjects` (an exact address or `@<domain>`) is `permanent` without a request. A failure of
  the token endpoint: no certain answer, 401, 429 and 5xx are `transient` (with `Retry-After`, if there is one),
  anything else is `permanent` with the error code; neither the key, nor the signed request, nor the token reaches the
  adapter or the log.

**HTTPS** (an outside middleware, in any language): `POST /api/integration/v1/<function>/<instance>`, with an
`X-Integration-Token` header. The order of the refusals: an unknown, unbound, switched-off or in-process-bound instance
`404`; not https `403`; a sender outside the binding's `networks` list `403` (an additional condition, not the
authentication); a missing token `401`, a wrong one `403` (another binding's token too: the wrong scope, as the security
log calls it; and a token that another binding would accept beside its own, as it names no single source); during
restore `503` + `Retry-After: 300` (for a `core.*` function following an integration also when the restore layer switched
the integration off: not `404` until the binding's stage; a switched-off module's function is `404` during restore too);
above `max_bytes` `413`; above `rate_per_minute` `429` + `Retry-After` (if its counter cannot be opened or written, the
request is `429` too: fail closed); a malformed envelope `400`. `occurred_at` may only be an existing time (`2026-02-31`
or `25:00` is a permanent error, it does not roll over into the next month).
A function whose outside adapter pulls its desired state (`core.wifi`) answers `GET` on the same path with the instance's current state
document (`{"version": …}` and the document), with the same refusals in the same order (without a body); for the other
functions `GET` is `404`. So the middleware always opens the connection itself.
No user session, no trusted-header shortcut (a gateway in front lets this path through without its own login, but the application authenticates). Rotation: a binding may
have two secrets at a time (the new and the old one), and accepts both.

The envelope (JSON Schema, draft 2020-12):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://school-os.example/schemas/integration/v1/request.json",
  "type": "object",
  "required": ["version", "messages"],
  "properties": {
    "version": {"type": "string", "pattern": "^(0|[1-9][0-9]*)\\.(0|[1-9][0-9]*)$",
      "description": "the function's contract version: the same major, at most the installation's minor"},
    "messages": {"type": "array", "minItems": 1, "maxItems": 100, "items": {
      "type": "object",
      "required": ["id", "occurred_at", "data"],
      "properties": {
        "id": {"type": "string", "pattern": "^[\\x21-\\x7E]{1,128}$", "description": "the sending system's stable id"},
        "occurred_at": {"type": "string", "format": "date-time"},
        "data": {"type": "object", "description": "by the function's own schema"}
      }
    }}
  }
}
```

The answer on `200`, per message, in the order of the request:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://school-os.example/schemas/integration/v1/response.json",
  "type": "object",
  "required": ["version", "results"],
  "properties": {
    "version": {"type": "string"},
    "results": {"type": "array", "items": {
      "type": "object",
      "required": ["id", "outcome"],
      "properties": {
        "id": {"type": ["string", "null"]},
        "outcome": {"enum": ["accepted", "duplicate", "transient", "permanent", "uncertain"]},
        "reason": {"type": "string", "maxLength": 200},
        "retry_after": {"type": "integer", "minimum": 1, "maximum": 86400}
      }
    }}
  }
}
```

On an error `{"error": "<reason>"}`. The sender's duty: it keeps a message until it is `accepted` or `duplicate`; after
`transient` it sends it again no sooner than `retry_after` seconds later, a bounded number of times; a `permanent`
message never unchanged; an `uncertain` message it reconciles, it does not send it blindly.

One semantics, two ways: the HTTPS form and the in-process adapter call the same handler; there
are no two business implementations.

### The HTTPS sender on a machine: `sos-adapter`

A sender running outside School OS (e.g. an adapter on a LAN machine collecting the printers' counters) is installed,
updated and rolled back with the vendor-neutral `sos-adapter` CLI. Its package carries an `adapter.yaml` (`sos-adapter/adapter/v1`):
the adapter type, the version, the functions it speaks (`compatibility.api`: this contract's function and its
`MAJOR.MINOR` version), the files, the systemd units, the contract of its settings and of its durable state. The
instance per machine is described by the institution's deployment repository (`sos-adapter/deployment/v1`,
`adapter-hosts/<machine>.yaml`): the local instance id, the release's repository, version and digest, and the binding
(`binding: <function>/<instance>`, here the `adapters.<function>.<instance>`). The binding's secret is in the machine's
instance settings (`/etc/sos-adapter/instances/<instance>/env`), never in the package or the manifest. The CLI holds no
vendor logic; it checks the signature and the digest, refuses an unknown schema, a bad path and archive, runs no
adapter-side script as root, and never deletes the settings, the token or the spool.
The approval is the reviewed change of the machine's manifest in the deployment repository: if the machine's manifest says `updates: mode: automatic`, the CLI's own oneshot timer
(`sos-adapter auto run`) pulls the merged manifest fast-forward on every run (outside the window and in manual mode too;
this does not touch the installation), and in the manifest's time window updates the CLI and every installed instance
whose pin differs. Before switching it downloads and checks every due update (signature, digest, package): if one
fails, it applies none of them; a failed switch rolls back by itself. On an error the unit is `failed`, the reason in
the log and in `sos-adapter auto status`. In manual mode (the default) the operator applies it (`update apply`).

## Logging, data minimisation

The audit log writes counts (function, instance, provider, the number of outcomes), the security log the reason of a
refusal; neither writes a secret, a token or a message's content. The handler stores only what the function needs
(e.g. a title, whether it is for parents, the time and the external key). An exception of the handler is `transient`
(with the reason `belső hiba`, an internal error), only its class goes into the log.

## Maintenance and restore

During maintenance the whole web traffic is `503` +
`Retry-After`, and the scheduler does not run. In restore mode every
binding stays held until its own reopening stage lets it go: outbound `transient` (300 s), inbound `503` +
`Retry-After: 300`, the in-process adapter `held`, also when the restore layer switched the followed integration off
(not `404`, not `disabled`: the sender keeps the message). Until then the binding's key (`adapter:<function>/<instance>`)
is not in the restore mode's adapter list, so the outbound gate holds
it, fail closed; the restored instance does not take the bindings from the backup, the traffic layer gives them. The reopening
goes per instance, the same way for both forms. The binding of a `core.*` function that
follows an integration's switch opens only after the integration's stage, and the `events` and the `finish` stages
wait until every switched-on binding is reopened. A held inbound message stays with the sender (503) and comes in after
the reopening with the same external id.
