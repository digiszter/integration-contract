# Gyártófüggetlen integrációs szerződés

A SOS a funkció, az üzleti szabály, az adatmodell és a verziózott interfész tulajdonosa. A gyártóhoz kötött fordítás
külön **adapter**: egy explicit telepített modul (in-process forma) vagy egy külső middleware (HTTPS forma). Ez a lap a
közös alap: a szerződés elemei, a két forma szabályai, a restore-viselkedés.

Fejlesztői útmutató (adapter írása, regisztráció, testkit): docs/modules/README.md,
„Integrációs funkciók és adapterek”. A telepítés beállítása: docs/configuration.md, `adapters`.

## 2. A szerződés elemei (`school-os/module-api` 2.1, `SchoolOs\ModuleApi\Integration`)

- **Funkció** (`IntegrationFunction`): névtérrel (`<modul>.<név>`, pl. `example_notes.note_feed`), `MAJOR.MINOR`
  verzióval, saját **porttal** (egy interfész funkciónként, nincs mega-interfész), opcionális **képességekkel**
  (`for_parents`…) és opcionális bejövő kezelővel (`InboundHandler`). Azt regisztrálja, aki a funkció tulajdonosa:
  egy modul a `Registrar::integrationFunction()`-nel, a core a saját regisztrációs pontján, a
  `config/integration_functions.php` egy `CoreIntegrationFunction` sorával (azonosító `core.<név>`, a bejövő kezelőhöz
  az azt építő closure is). A core funkciójának portja és értékobjektumai a module API-ban vannak (`school-os/module-api`,
  pl. `Printing\PrintersSource`): az adaptere egy modulcsomag, és az csak az API-ra épülhet (`module-boundary`). A core funkcióját a core kódja a `HostAdapters::core($db)` porton kéri el,
  a telepítés `adapters.core.<név>.<példány>` alatt köti, az adaptere modulból jön, mint bármely funkcióé. A `core`
  névtér a core-é: `core` nevű modul nem telepíthető, és a funkcióazonosítók ütközését az indulás ellenőrzi
  (`ModuleCollisions`).
  Egy core-funkció neve mindenütt ugyanaz, generikus és gyártófüggetlen: a `<név>` a funkcióazonosítóban (`core.<név>`),
  a kötés kulcsában (`adapters.core.<név>`), a kapcsolójában (`integrations.<név>`, a `config/integrations.php` kulcsa)
  és az ADAPTER-MATRIX.md sorában; alias nincs. Ma: `core.printers`,
  `core.entry_system`, `core.calendar`, `core.directory`, `core.website_feed`, `core.wifi`. A core funkciója a core-é (egy modul kérésére `foreign`); a nyilvános, csak olvasható adat funkcióját
  a core minden modulnak megoszthatja (`CoreIntegrationFunction` `forModules`, bejövő kezelő és állapot nélkül): ma a
  `core.website_feed`.
- **Adapter** (`IntegrationAdapter`): egy szolgáltató (`<modul>.<név>`) in-process megvalósítása egy funkció egy
  verziójához, a képességeivel. Bármelyik telepített modul regisztrálhatja (`Registrar::integrationAdapter()`), a
  funkció moduljának és a core-nak a módosítása nélkül. Jogot nem ad és nem hoz: a felhasználói jog a modul
  deklarált jogcsomagjából, a jogosultság-kezelő jóváhagyásával lesz (RBAC.md „Modul-jogcsomagok”), a
  gépi credential csak a kötés példányáé.
- **Kompatibilitás** (`Compatibility::problems()`): azonos major, az adapter minorja legfeljebb a funkcióé, csak a
  funkció által ismert képesség, a port interfész és az adapter megvalósítja.
- **Verzióhatárok**: ami külön kompatibilitási határ, annak külön verziója van, és külön változik:
  - a **funkció** (`MAJOR.MINOR`, a portja `VERSION` állandója és a regisztrációja): ezt szolgálja ki a host, ehhez
    illeszkedik az adapter (fent, „Kompatibilitás”);
  - a **protokoll** és a HTTPS-**boríték** (az útvonal `v1`-e, a 3. pont): egy nem kompatibilis változás új útvonal, a régi
    mellette marad;
  - a funkció üzeneteinek **JSON-sémái** (`<könyvtár>/schema-<verzió>.json`, több üzenetnél `<név>-<verzió>.json`; a
    `$id` a protokollt, a funkciót és a verziót nevezi meg): a host által kiszolgált verzió a legújabb kiadott sémáé, és
    egy séma nem előzi meg a kiszolgálást;
  - a nyilvános **hírfolyamok** sémái (`website-feed/<hírfolyam>-<verzió>.json`), a funkcióktól függetlenül;
  - a **csomag** (`school-os/integration-contract`, SemVer) és a formája (az archívum gyökere, a manifest, a
    `SHA256SUMS`).

  Egy kiadott séma nem változik: egy új, nem kompatibilis verzió új fájl a régi mellett (a csomag alverziója), egy séma
  elhagyása (a támogatása vége) a csomag főverziója. Egy fogyasztó csak teljesen kiadott verzióra épít: a Release
  minden fájljával.
- **Hozzárendelés**: csak a telepítés beállítása választ (`adapters.<modul>.<funkció>.<példány>`): egy példányhoz
  pontosan egy szolgáltató és egy forma. Egy HTTPS kötés titka (`{secret: …}`) csak az ő hitelesítője: más kötés (és ő
  maga kétszer) nem nevezheti meg, ezt a beállítás betöltése elutasítja (két in-process kötés kifelé menő titka közös
  lehet). Nincs automatikus felderítés, nincs szolgáltató-fallback, nincs két aktív író
  ugyanarra a célra.
- **Fail closed** (`Adapters::adapter()` → `AdapterUnavailable`): kötés nélkül `unbound`, kikapcsolva `disabled` (a
  szolgáltató modulja kikapcsolva is), ismeretlen vagy HTTPS-re kötött szolgáltató `unknown_provider`, más verzió
  `incompatible`, hiányzó képesség `missing_capability`, restore alatt `held`, más modul funkciója vagy más port
  `foreign`. Csak az érintett funkció áll meg; a modul többi része működik.
- **Közös invariánsok**: `ExternalId` (a forrás és a külső azonosító; a forrás mindig a kötés példánya, sosem a küldő
  szava), `InboundMessage` (validált, normalizált bemenet), `Outcome` (`accepted`/`duplicate` = nyugtázva, csak
  tartós commit után; `transient` Retry-After-rel; `permanent`; `uncertain` = vakon nem ismételhető), `RetryPolicy`
  (korlátos, duplázódó várakozás, a Retry-After-t tiszteli, túl hosszú várakozásnál feladja), `Freshness` és
  `AdapterStatus::health()` (healthy / disabled / unhealthy). Az idempotencia a kezelő dolga: a
  külső kulcs egyedi a saját táblájában (a példamodulé: `external_key`).
- **Testkit** (`school-os/module-testkit` 2.1): `FakeAdapters` (a host szabályai host nélkül), `FakeOutboundHttp`
  (allowlist, rögzített hívások), `InboundConformance::problems()` (a kezelő közös szabályai: nyugta csak commit után,
  az ismétlés duplikátum, a rossz bemenet végleges és nem ír), `RecordingRegistrar` a két új listával.

## 3. A két forma

**In-process** (explicit telepített, megbízható csomag; nem sandbox, nincs új központi joga): a funkció modulja az
`Adapters` porton kéri el a kötött adaptert; a host a *szolgáltató* modul konténerében építi (annak portjai és táblái),
hívásonként, a hívott példánnyal kötve (`BoundInstance`, module API 2.2): a konstruktorában ezt kérő adapter azt
a példányt szolgálja és az alatt hív kifelé, így egy telepített adapter több példányt is szolgálhat, mindegyiket a saját
kötésével (credential, végpontok, token-csere), példányt nevező beállítás nélkül. A `BoundInstance`-t csak a hívásra
épülő adapter kaphatja meg, a modul többi osztálya nem. Az az adapter, amelyik nem kéri, változatlanul a maga nevezte
példánnyal dolgozik (a 2.2 előtti adapterek így módosítás nélkül futnak). Az indulási ellenőrzés (`bin/modules.php
check`) a `BoundInstance`-t is feloldhatónak veszi. Kimenő hívást csak az `OutboundHttp` porton indíthat:

- csak a saját szolgáltatójához kötött, bekapcsolt in-process példánynak;
- csak a kötés `endpoints` allowlistjére (pontos cím, vagy `/`-re végződő alap alatt, `..` nélkül), csak https,
  felhasználói adat, töredék és vezérlőkarakter nélkül;
- a host oldja fel a nevet, és minden címet ellenőriz: soha loopback, link-local, fenntartott vagy meghatározatlan
  cím; magáncím (10/8, 172.16/12, 192.168/16, 100.64/10, fc00::/7) csak `lan: true` végpontnál; IPv4-re képzett IPv6
  soha; a hívás a megvizsgált címre van rögzítve (`CURLOPT_RESOLVE`), így a DNS nem válthat közben;
- átirányítás és proxy nélkül, TLS-ellenőrzéssel, a kötés `timeout`-jával (legfeljebb 30 s, a kapcsolódás 5 s), a
  válasz legfeljebb `max_bytes` (legfeljebb 1 MiB; egy in-process `core.website_feed` és `core.wifi` kötésnél 8 MiB, mert egy plakát
  teljes álló kép, egy WiFi-vezérlő eszközlistája pedig a hozzáférési pontokkal nő: `IntegrationBinding::maxBytesOf()`, a beállítás-ellenőrzés a fölötte lévőt elutasítja); egy saját aláírású tanúsítványú LAN-eszköz végpontja (`tls_pin: sha256//…`) a
  nyilvános kulcsához kötve, tanúsítványkiadó nélkül: más kulcsnál semmi nem megy ki (`permanent`);
- a hitelesítő a fejlécben `{credential}` helyőrző: a host teszi be a kötés első titkát, az adapter sosem látja a
  tárolt titkot, és napló sem;
- tokenes szállítónál a kötés `auth` blokkja (`kind: jwt_bearer`, `token_url`, `issuer`, `scope`,
  `subjects`) egy RFC 7523 szerinti token-csere: a fejlécben `{token}` (a kiadó nevében) vagy `{token:<fiók>}` (egy
  fiók nevében, domain-szintű delegálással) helyőrző, a host a kötés első titkával (PEM kulcs, vagy egy JSON kulcsfájl
  `private_key` mezője) RS256-tal aláírja a kérést, a `token_url`-től (ennek is a kötés végpontjai között kell lennie,
  ugyanazokkal az ellenőrzésekkel) elkéri a hozzáférési tokent, és lejárat előtt 60 s-ig tárolja (funkció, példány,
  fiók szerint, csak a folyamat memóriájában). A `subjects`-en kívüli fiók (pontos cím vagy `@<domain>`) kérés nélkül
  `permanent`. A token-végpont hibája: nem biztos válasz, 401, 429 és 5xx `transient` (`Retry-After`-rel, ha van),
  minden más `permanent` a hibakóddal; a kulcs, az aláírt kérés és a token sem az adapterhez, sem a naplóba nem kerül.

**HTTPS** (külső middleware, nyelvfüggetlen): `POST /api/integration/v1/<funkció>/<példány>`, `X-Integration-Token`
fejléccel. Az elutasítások sorrendje: ismeretlen, kötetlen, kikapcsolt vagy in-process-re kötött példány `404`; nem
https `403`; a kötés `networks` listáján kívüli küldő `403` (kiegészítő feltétel, nem az azonosítás); hiányzó token
`401`, rossz `403` (egy másik kötés tokenje is: rossz hatókör, a biztonsági napló így nevezi; és az a token is, amelyet
a saját kötés mellett egy másik is elfogadna, mert az nem nevez meg egyetlen forrást); restore alatt `503`
+ `Retry-After: 300` (egy integrációt követő `core.*` funkciónál akkor is, ha a restore-réteg az integrációt kikapcsolta:
a kötés lépcsőjéig nem `404`; egy kikapcsolt modul funkciója restore alatt is `404`); `max_bytes` fölött `413`; `rate_per_minute` fölött `429` + `Retry-After` (ha a számlálója nem
nyitható vagy írható, a kérés akkor is `429`: fail closed); hibás boríték `400`. Az `occurred_at` csak létező
időpont lehet (`2026-02-31` vagy `25:00` végleges hiba, nem gördül át a következő hónapra).
Egy funkció, amelynek külső adaptere a kívánt állapotát húzza (`core.wifi`, WIFI-CONTROL.md), ugyanazon az
úton `GET`-re a példány mostani állapotdokumentumát adja (`{"version": …}` és a dokumentum), ugyanezekkel az
elutasításokkal ugyanebben a sorrendben (törzs nélkül); a többi funkciónál a `GET` `404`. A middleware így mindig maga
nyitja a kapcsolatot.
Nincs felhasználói munkamenet, nincs megbízható fejléc kerülőútja (a gateway ezt az útvonalat ForwardAuth nélkül
engedi át, `deploy/compose/gateway/surfaces.yaml`, de az azonosítást az alkalmazás végzi). Rotáció: a kötésnek két
titka lehet egyszerre (az új és a régi), mindkettőt elfogadja.

A boríték (JSON Schema, draft 2020-12):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://school-os.example/schemas/integration/v1/request.json",
  "type": "object",
  "required": ["version", "messages"],
  "properties": {
    "version": {"type": "string", "pattern": "^(0|[1-9][0-9]*)\\.(0|[1-9][0-9]*)$",
      "description": "a funkció szerződésverziója: azonos major, legfeljebb a telepítés minorja"},
    "messages": {"type": "array", "minItems": 1, "maxItems": 100, "items": {
      "type": "object",
      "required": ["id", "occurred_at", "data"],
      "properties": {
        "id": {"type": "string", "pattern": "^[\\x21-\\x7E]{1,128}$", "description": "a küldő rendszer stabil azonosítója"},
        "occurred_at": {"type": "string", "format": "date-time"},
        "data": {"type": "object", "description": "a funkció saját sémája szerint"}
      }
    }}
  }
}
```

A válasz `200`-nál üzenetenként, a kérés sorrendjében:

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

Hiba esetén `{"error": "<ok>"}`. A küldő kötelessége: egy üzenetet addig őriz, amíg `accepted` vagy `duplicate` nem
lesz; `transient` után legkorábban `retry_after` másodperc múlva, korlátos számban küldi újra; `permanent` üzenetet
változatlanul soha; `uncertain` üzenetet egyeztet, nem küld vakon. A példa: `examples/module-package/bin/push-notes.php`.

Egy szemantika, két út: a HTTPS forma és az in-process adapter ugyanazt a kezelőt hívja (a példában a `NoteFeedPull`
a kötött adapter jegyzeteit ugyanabba a `NoteFeedInbox`-ba adja), nincs két üzleti megvalósítás.

### A HTTPS-küldő a gépen: `sos-adapter`

A School OS-en kívül futó küldő (pl. egy LAN-gépen a nyomtatók számlálóit gyűjtő adapter) telepítése, frissítése és
visszaállítása a gyártófüggetlen `sos-adapter` CLI-vel történik. A csomag egy `adapter.yaml`-t hordoz (`sos-adapter/adapter/v1`): az adaptertípust, a
verziót, a beszélt funkciókat (`compatibility.api`: ez a szerződés funkciója és `MAJOR.MINOR` verziója), a fájlokat, a
systemd-egységeket, a beállítás és a tartós állapot szerződését. A gépenkénti példányt az intézmény deployment repója
írja le (`sos-adapter/deployment/v1`, `adapter-hosts/<gép>.yaml`): a helyi példányazonosítót, a kiadás repóját,
verzióját és digestjét, és a kötést (`binding: <funkció>/<példány>`, itt az `adapters.<funkció>.<példány>`). A kötés titka a gép
példánybeállításában van (`/etc/sos-adapter/instances/<példány>/env`), sosem a csomagban vagy a manifestben. A CLI
gyártói logikát nem tartalmaz; ellenőrzi az aláírást és a digestet, elutasítja az ismeretlen sémát, a hibás útvonalat
és archívumot, nem futtat adapteroldali szkriptet rootként, és a beállítást, a tokent és a spoolt sosem törli.
A jóváhagyás a deployment-repó PR-jének mergelése: ha a gép manifestje
`updates: mode: automatic`, a CLI saját oneshot időzítője (`sos-adapter auto run`, 0.2.0-tól) minden futáskor
fast-forward pullal behúzza a mergelt manifestet (az ablakon kívül és kézi módban is; a telepítést ez nem érinti), és a
manifest időablakában frissíti a CLI-t és minden telepített példányt, amelynek a rögzítése eltér. Váltás előtt minden
esedékes frissítést letölt és ellenőriz (aláírás, digest, csomag; 0.2.1-től): ha egy nem megy át, egyiket sem
alkalmazza; egy elbukott váltás magától visszaáll. Hiba esetén a unit `failed`, az ok a naplóban és a
`sos-adapter auto status`-ban. Kézi módban (alapértelmezés) a kezelő alkalmazza (`update apply`).

## 4. Napló, adatminimalizálás

Az audit napló darabszámokat ír (funkció, példány, szolgáltató, kimenetek száma), a biztonsági napló az elutasítás
okát; titkot, tokent, üzenettartalmat egyik sem. A kezelő csak azt tárolja, ami a funkcióhoz kell (a példában a cím, a
szülőknek szól-e, az időpont és a külső kulcs). A kezelő kivétele `transient` (`belső hiba`), a naplóba csak az osztálya
kerül.

## 5. Karbantartás és restore

A meglévő kapukra épül, újat nem hoz: karbantartás alatt a teljes webes forgalom `503` + `Retry-After`,
az ütemező nem fut. Restore módban minden kötés visszatartva marad, amíg a saját újranyitási lépcsője ki nem
engedi: kifelé `transient` (300 s), befelé `503` + `Retry-After: 300`, az in-process adapter `held`, akkor is, ha a restore-réteg a követett integrációt
kikapcsolta (nem `404`, nem `disabled`: a küldő megtartja az üzenetet). A kötés kulcsa
(`adapter:<funkció>/<példány>`) addig a restore mód adapterlistájában nem szerepel, így az `Egress` fail closed tartja; a
visszaállított példány a kötéseket nem a mentésből veszi (`config/restore_bindings.php`: `adapters` → `traffic`),
azokat a forgalmi réteg adja. A kiengedés példányonként, mindkét formánál ugyanúgy megy:
`bin/restore.php reopen apply --stage adapter --adapter <funkció>/<példány>` (`--endpoint` nélkül: a kötés a célon álló
blokkal, a forgalmi rétegével nyit), a terv azonosítójához kötve (a blokk és a titkai ujjlenyomatával). Egy integráció
kapcsolóját követő `core.*` funkció kötése csak az integráció lépcsője után nyílhat, és az `events` meg a `finish`
lépcső addig vár, amíg minden bekapcsolt kötés ki nincs engedve. A visszatartott bejövő üzenet a küldőnél marad (503),
és a kiengedés után ugyanazzal a külső azonosítóval jön be; a lépcsők: backup.md
(„Újranyitás”).
