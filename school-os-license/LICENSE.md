# School OS – licencstruktúra és hatókör

| | |
|---|---|
| Verzió | 1.2 |
| Dátum | 2026-12-16 |
| Jogtulajdonos | Frank Tamás |
| Irányadó jog és nyelv | magyar |

*English translation: [below](#english-translation). The Hungarian text governs.*

Ez a dokumentum meghatározza a School OS licencstruktúráját: mely részére milyen licenc vonatkozik, mi a két
terméklicenc (Production License és Development License) hatóköre, és hogyan viszonyulnak egymáshoz, a külön licencű
komponensekhez és a harmadik féltől származó komponensekhez. Ugyanitt áll a két terméklicenc közös fogalomtára, a
közreműködés szabálya és az irányadó jog.

## 1. A licencfájlok

| Fájl | Tartalma |
|---|---|
| `LICENSE.md` (ez a dokumentum) | a licencstruktúra, a hatókör, a közös fogalmak, a közreműködés és az irányadó jog |
| [`LICENSE-PRODUCTION.md`](LICENSE-PRODUCTION.md) | School OS Production License: az intézményi felhasználás feltételei |
| [`LICENSE-DEVELOPMENT.md`](LICENSE-DEVELOPMENT.md) | School OS Development License: a fejlesztés, a tesztelés és az értékelés feltételei |
| [`NOTICE`](NOTICE) | a licencstruktúra rövid összefoglalója és a harmadik féltől származó komponensek licencei |

A School OS saját licencének azonosítói: `LicenseRef-School-OS-Production` (Production License) és
`LicenseRef-School-OS-Development` (Development License). Ezek kizárólag a School OS saját licencét jelölik; nem
jelentik, hogy egy kiadás, image vagy forráscsomag minden mellékelt komponense ugyanilyen licencű (5. és 8. pont).

Mindhárom licencfájl a magyar szöveg után annak angol fordítását is tartalmazza; a fordítás tájékoztató jellegű, a
magyar szöveg az irányadó (12. pont).

## 2. Jogtulajdonos

A School OS proprietary részének (4. pont) szerzői jogi jogosultja, a közreműködők hozzájárulásainak a 10. pont
szerinti felhasználási jogosultja és a két terméklicenc kiadója (a továbbiakban: **Jogtulajdonos**): Frank Tamás egyéni
vállalkozó.

## 3. Terjesztési modell

| Erőforrás | Láthatóság | Licenc |
|---|---|---|
| `digiszter/school-os` (a hiteles forrásrepó) | privát | proprietary, minden jog fenntartva (4. pont) |
| `ghcr.io/digiszter/school-os` (production image) | nyilvános | School OS Production License |
| `ghcr.io/digiszter/school-os-dev` (development image) | nyilvános | School OS Development License |
| `module-api` | nyilvános | Apache-2.0 (a 2.4.2 verziótól, 5. pont) |
| `module-testkit` | nyilvános | Apache-2.0 (a 2.3.3 verziótól, 5. pont) |
| `integration-contract` | nyilvános | Apache-2.0 (az 1.1.2 verziótól, 5. pont) |
| `module-template` | nyilvános | Apache-2.0 |
| `adapter-template` | nyilvános | Apache-2.0 |
| `sos-adapter` | nyilvános | Apache-2.0 |
| általános gyártói adapterek | nyilvános | Apache-2.0 |
| intézményspecifikus komponensek (modulok, adapterek, distribution, deployment) | alapértelmezésben privát | a jogosultjuk által meghatározott licenc |

Egy intézményspecifikus komponens licencét a jogosultja határozza meg; privát komponens is lehet Apache-2.0 licencű.
Egy erőforrás láthatósága és licence egymástól független: a nyilvános hozzáférhetőség nem ad felhasználási jogot (9.
pont), és a privát láthatóság nem szűkíti a licenc szerinti jogokat.

## 4. A School OS proprietary része

A School OS forrásrepójának és kiadásainak minden olyan része, amely nem az 5. pont szerinti külön licencű komponens
és nem harmadik féltől származik, a School OS proprietary része: a mag, a standard és az opcionális modulok, a
portálok és a kioszkok, a build- és a deploymentreferencia, az eszközök, a dokumentáció, valamint ezek bármely
formája (forrás, image, forráscsomag) és módosított változata. A `composer.json` licencjelölése ennek megfelelően
`proprietary`.

A proprietary részre a Jogtulajdonos minden jogot fenntart. Felhasználására kizárólag a School OS Production License
vagy a School OS Development License ad engedélyt, a saját hatókörében és feltételei szerint, illetve a Jogtulajdonos
írásbeli külön engedélye. Ami e licencekben kifejezetten nincs megengedve, az nem megengedett.

## 5. Külön licencű komponensek

Egy külön licencű komponens saját licencfájlja (`LICENSE`, `NOTICE`) és licencmetaadata (például a `composer.json`
`license` mezője) a komponens hatókörében felülírja a School OS 4. pont szerinti általános jogfenntartását. Ez akkor is
így van, ha a komponens a School OS forrásrepójában készül, és onnan exportálódik a saját kiadási repójába.

A `module-api` (`packages/module-api`), a `module-testkit` (`packages/module-testkit`) és az `integration-contract`
(`docs/sos/integration-contract` és a funkciók szerződései, `docs/sos/INTEGRATION-CONTRACT.md` és `docs/sos/*/*.json`)
Apache-2.0 licencű: a `module-api` a 2.4.2, a `module-testkit` a 2.3.3, az `integration-contract` az 1.1.2 verziójától
kezdve, a saját `LICENSE` és `NOTICE` fájlja és licencmetaadata szerint. Ezek a komponensek a School OS forrásrepójában
készülnek, de nem tartoznak a proprietary részhez. A korábbi verzióikra a kiadásukkor megnevezett licenc vonatkozik.
Egy komponens adott verziójára mindig az a licenc vonatkozik, amelyet a saját licencfájlja és metaadata abban a
verzióban megnevez; egy már kiadott verzió licence utólag nem változik.

Az `integration-contract` kiadásainak `school-os-license/` könyvtára a School OS licencszövegeinek (e dokumentum, a
Development License és a `NOTICE`) változatlan másolata, hogy a Development License a development image letöltése előtt
nyilvánosan olvasható legyen. Ezekre a szövegekre nem a komponens Apache-2.0 licence vonatkozik; a School OS
licencfeltételeit ők maguk határozzák meg.

Egy sablonból (`module-template`, `adapter-template`) átvett Apache-2.0 licencű kódhoz tartozó eredeti szerzői jogi
megjelöléseket, licenceket és attribúciókat a sablonból készült komponensben is meg kell őrizni, akkor is, ha a
fejlesztő a saját kódját más licenccel adja ki.

## 6. A licenc a felhasználást szabályozza, nem az image típusát

A két terméklicenc a megengedett felhasználást szabályozza, nem azt, hogy melyik image, forrás vagy build fut:

- **éles intézményi működéshez** (7. pont) a School OS Production License szükséges, akár a production image, akár a
  development image, akár saját build fut, és csak a Production License szerinti Licencelt kiadásokkal;
- **fejlesztéshez, teszteléshez, integrációhoz, CI-hoz, demonstrációhoz és értékeléshez** a School OS Development
  License ad engedélyt, bármelyik image-dzsel, a forrással vagy saját builddel.

Ugyanaz a személy mindkét licenc alapján is eljárhat, mindig a felhasználás céljának megfelelően.

A licencek betartása szerződéses kötelezettség, nem technikai korlátozás: a School OS-ben nincs online aktiváció,
hardverhez kötés, licencszerver, működést megszakító lejáratellenőrzés, és alkalmazásszintű licencelfogadó képernyő
sincs. A licencek elfogadásának módját a Production License 2. pontja és a Development License 2. pontja határozza meg.

## 7. Fogalmak

A két terméklicenc ezeket a fogalmakat ugyanebben az értelemben használja.

- **School OS:** a Jogtulajdonos által kiadott School OS szoftver proprietary része (4. pont), bármely formájában
  (forrás, image, forráscsomag, saját build) és módosított változataival együtt.
- **Kiadás:** a School OS egy verziószámmal azonosított termékkiadása (a production és a development image, a hozzá
  tartozó forráscsomag, a dokumentáció és a kiadási metaadatok). **Új funkcionális kiadás:** új funkciót hozó minor
  vagy major Kiadás. **Patch-kiadás:** új funkciót nem hozó, hibát javító Kiadás; **Biztonsági frissítés:** biztonsági
  hibát javító Kiadás.
- **Támogatott ág:** egy minor verzió (X.Y) Kiadásainak sora, amelyre a Jogtulajdonos a közzétett támogatási szabályai
  vagy a Szerződés szerint, a támogatási idő végéig Patch-kiadásokat és Biztonsági frissítéseket ad ki.
- **Szerződő fél:** aki a Szerződést a Jogtulajdonossal megköti: maga az Intézmény, vagy az Intézmény fenntartója,
  illetve más személy, aki egy vagy több Intézmény javára szerződik.
- **Intézmény:** az az oktatási intézmény, amelyet a Szerződés a Production License jogosultjaként név szerint
  megnevez. Ha a Szerződés több intézményt nevez meg, mindegyikük külön Intézmény; a Szerződő fél más, a Szerződésben
  meg nem nevezett intézménye nem Intézmény.
- **Szerződés:** a Jogtulajdonos és a Szerződő fél között létrejött, a Production License-re hivatkozó írásbeli
  szerződés, amely megnevezi az Intézményt vagy Intézményeket.
- **Licencelt kiadás:** az a Kiadás, amelyet az Intézmény a Production License alapján Éles intézményi működésre
  használhat: a Szerződésben kifejezetten megnevezett Kiadás, a Production License 4. pontja szerinti jogosultsági idő
  alatt kiadott Kiadás, valamint a Production License 5.1. pontja szerinti Patch-kiadás és Biztonsági frissítés.
- **Megbízott:** az a természetes vagy jogi személy (fejlesztő, üzemeltető), aki az Intézmény megbízásából, az
  Intézmény javára dolgozik a School OS-sel.
- **Éles intézményi működés:** a School OS használata egy intézmény tényleges működésében: az intézmény munkatársainak,
  tanulóinak vagy a tanulók szüleinek valós feladataira, vagy az intézmény valós személyes adatainak kezelésére. Nem
  éles intézményi működés a kizárólag szintetikus vagy anonim adattal folyó fejlesztés, tesztelés, integráció, CI,
  demonstráció és értékelés.
- **Saját komponens:** egy fejlesztő vagy intézmény által írt modul, adapter vagy más szoftver, amely a School OS-hez a
  publikált szerződéseken (`module-api`, `integration-contract`) keresztül kapcsolódik, és nem tartalmazza a School OS
  proprietary részét.
- **Harmadik fél komponense:** a School OS-sel együtt terjesztett, nem a Jogtulajdonostól származó szoftver (például a
  Composer- és frontendcsomagok, a base image és a rendszerfüggőségek, a fontok).

## 8. Harmadik féltől származó komponensek

A School OS licencei nem korlátozzák a mellékelt harmadik fél komponensek saját licencében biztosított jogokat; ezekre
kizárólag a saját licencük vonatkozik, a felelősségre és a szavatosságra is. A futásidejű LGPL-komponenseket a
[`NOTICE`](NOTICE) sorolja fel; licencszövegük a komponenssel együtt érkezik. Az LGPL-komponensek cseréjét és
módosítását a School OS licencei nem tiltják.

## 9. A forrás hozzáférhetősége és a technikai hozzáférés

A nyilvános development image szükségszerűen hozzáférhetővé teszi a benne lévő School OS PHP-forrást, a production
kiadáshoz pedig az Intézmény a saját buildhez szükséges forráscsomagot kapja. A forrás hozzáférhetősége önmagában nem
ad felhasználási jogot: arra kizárólag a 6. pont szerinti licenc vagy a Jogtulajdonos külön engedélye jogosít.

Ugyanígy a technikai hozzáférés önmagában nem keletkeztet jogot az Éles intézményi működésre, és egy Kiadást sem tesz
Licencelt kiadássá: így egy Kiadás letöltése (a development image névtelen letöltése is), egy registry- vagy
repóhozzáférés, illetve egy tükrözött, archivált vagy gyorsítótárban tárolt image sem. Ha egy Intézmény technikailag
olyan Kiadáshoz is hozzáfér, amely számára nem Licencelt kiadás (például a jogosultsági idején túl kiadott Új
funkcionális kiadáshoz), azt fejlesztésre és értékelésre a Development License szerint használhatja, élesen nem.

A School OS forrásrepójához vagy egy nem nyilvános kiadáshoz adott hozzáférés (például egy partnerintézmény kijelölt
fejlesztőjének olvasási joga a közreműködéshez, 10. pont) a Development License szerinti felhasználásra jogosít, és a
Jogtulajdonos döntése szerint megszüntethető; a már jogszerűen megszerzett jogokat ez nem érinti.

## 10. Közreműködés

**A proprietary rész.** Aki a School OS proprietary részéhez (4. pont) hozzájárulást (kódot, dokumentációt, tesztet,
javítást vagy más szerzői műnek minősülő tartalmat) küld be a Jogtulajdonosnak, különösen pull request, patch vagy
issue útján (a továbbiakban: **Közreműködő**), a beküldéssel:

1. a hozzájárulására a Jogtulajdonosnak nem kizárólagos, területi és időbeli korlátozás nélküli, díjmentes,
   visszavonhatatlan, harmadik személyre átruházható és továbbengedélyezhető felhasználási jogot ad, amely kiterjed a
   felhasználás minden ismert módjára, így különösen a többszörözésre, az átdolgozásra, a terjesztésre, a nyilvánossághoz
   közvetítésre, a School OS licencei (köztük e dokumentum és a két terméklicenc bármely verziója) szerinti, kereskedelmi
   célú terjesztésre is, és az újralicencelésre, más licencfeltételekkel is;
2. kijelenti, hogy a hozzájárulás a saját szellemi alkotása, vagy annak felhasználására és az 1. pont szerinti
   engedély megadására jogosult (különösen: ha munkáltatója vagy megbízója jogosult a hozzájárulásra, annak engedélyével
   jár el), és hogy a hozzájárulás harmadik személy jogát nem sérti;
3. kijelenti, hogy ha a hozzájárulás harmadik féltől származó kódot tartalmaz, azt a beküldéskor a forrás és a licenc
   megnevezésével jelöli, és annak licence az 1. pont szerinti felhasználással összeegyeztethető;
4. tudomásul veszi, hogy a hozzájárulása és a beküldéshez tartozó adatai (név, a beküldés módja és ideje) a School OS
   forrástörténetében tartósan megmaradnak, és a School OS-sel együtt terjeszthetők.

A Közreműködő szerzői jogát és a hozzájárulás saját felhasználásának jogát ez nem érinti. A Közreműködő a hozzájárulásért
díjra nem jogosult, kivéve ha erről a Jogtulajdonossal külön írásban megállapodott. Ha a Közreműködő egy beküldést nem
kíván e feltételekkel benyújtani, a beküldésben ezt kifejezetten jelzi; ilyen beküldést a Jogtulajdonos nem vesz át.

A Közreműködő az első beküldése előtt írásban nyilatkozik e pont elfogadásáról (a módját a `CONTRIBUTING.md` írja le).
Ha a hozzájárulásaira munkáltatója, megbízója vagy az az intézmény jogosult, amelynek kijelölt fejlesztőjeként eljár,
a nyilatkozathoz annak írásbeli hozzájárulását is csatolja. A nyilatkozatot a Közreműködő minden további beküldéssel
megerősíti; ha a jogosultsága megváltozik, a következő beküldése előtt jelzi.

A beküldés a Közreműködő azonosítható fiókjából, az időpontjával együtt változatlanul visszaidézhető módon rögzül; a
Közreműködő és a Jogtulajdonos a beküldést és az ahhoz kapcsolódó fenti nyilatkozatot írásbeli jognyilatkozatnak
tekinti (Ptk. 6:7. § (3) bekezdés, Szjt. 45. § (1) bekezdés).

**A külön licencű komponensek.** Az 5. pont szerinti Apache-2.0 licencű komponensekhez (a `module-api`, a
`module-testkit` és az `integration-contract`, akkor is, ha a School OS forrásrepójában készülnek; a sablonok, a
`sos-adapter` és az általános gyártói adapterek) beküldött hozzájárulásra az Apache License 2.0 5. pontja vonatkozik: a
hozzájárulás a komponens licencével, Apache-2.0 alatt kerül be, ha a Közreműködő a beküldésben kifejezetten mást nem
jelez (ilyen beküldést a Jogtulajdonos nem vesz át). Egy beküldés, amely a proprietary részt és egy Apache-2.0
komponenst is érint, mindegyik részére a rá vonatkozó szabály szerint kerül be. Egy intézményspecifikus komponens
közreműködési feltételeit a jogosultja határozza meg.

## 11. Verziók

E dokumentum és a két terméklicenc külön verziózott; a fejlécben álló verziószám és dátum azonosítja a szöveget. Egy
kiadás megnevezi a rá vonatkozó licencverziókat, és tartalmazza azok szövegét. Egy kiadásra az a licencverzió
vonatkozik, amellyel kiadták; egy későbbi licencverzió a már jogszerűen megszerzett kiadásokra vonatkozó jogokat nem
szűkíti.

## 12. Irányadó jog és nyelv

E dokumentumra, a két terméklicencre és a 10. pont szerinti közreműködésre a magyar jog az irányadó, különösen a
Polgári Törvénykönyvről szóló 2013. évi V. törvény (Ptk.) és a szerzői jogról szóló 1999. évi LXXVI. törvény (Szjt.).
A licencek nyelve a magyar. A licencfájlokban a magyar szöveg után álló angol fordítás tájékoztató jellegű; eltérés
vagy értelmezési kérdés esetén a magyar szöveg az irányadó.

Ha e dokumentum vagy egy terméklicenc valamely rendelkezése érvénytelen vagy végrehajthatatlan, az a többi rendelkezés
érvényességét nem érinti; az érvénytelen rendelkezés helyébe a céljához legközelebb álló érvényes rendelkezés lép.

---

## English translation

*This is an English translation of the Hungarian text above, for information. In case of any discrepancy or question
of interpretation, the Hungarian text governs (section 12).*

### School OS – licence structure and scope

| | |
|---|---|
| Version | 1.2 |
| Date | 2026-12-16 |
| Rights holder | Frank Tamás |
| Governing law and language | Hungarian |

This document sets out the licence structure of School OS: which licence applies to which part of it, the scope of
the two product licences (Production License and Development License), and how they relate to each other, to the
separately licensed components and to the third-party components. It also contains the common definitions of the two
product licences, the rules on contributions and the governing law.

#### 1. The licence files

| File | Contents |
|---|---|
| `LICENSE.md` (this document) | the licence structure, the scope, the common definitions, contributions and the governing law |
| [`LICENSE-PRODUCTION.md`](LICENSE-PRODUCTION.md) | School OS Production License: the terms of institutional use |
| [`LICENSE-DEVELOPMENT.md`](LICENSE-DEVELOPMENT.md) | School OS Development License: the terms of development, testing and evaluation |
| [`NOTICE`](NOTICE) | a short summary of the licence structure and the licences of the third-party components |

The identifiers of School OS's own licence are `LicenseRef-School-OS-Production` (Production License) and
`LicenseRef-School-OS-Development` (Development License). They denote School OS's own licence only; they do not mean
that every component included in a release, image or source package is under the same licence (sections 5 and 8).

Each of the three licence files contains, after the Hungarian text, its English translation; the translation is for
information, the Hungarian text governs (section 12).

#### 2. Rights holder

The copyright holder of the proprietary part of School OS (section 4), the holder of the rights of use in the
contributors' contributions under section 10, and the issuer of the two product licences (the **Rights Holder**): Frank
Tamás, sole trader.

#### 3. Distribution model

| Resource | Visibility | Licence |
|---|---|---|
| `digiszter/school-os` (the authoritative source repository) | private | proprietary, all rights reserved (section 4) |
| `ghcr.io/digiszter/school-os` (production image) | public | School OS Production License |
| `ghcr.io/digiszter/school-os-dev` (development image) | public | School OS Development License |
| `module-api` | public | Apache-2.0 (from version 2.4.2, section 5) |
| `module-testkit` | public | Apache-2.0 (from version 2.3.3, section 5) |
| `integration-contract` | public | Apache-2.0 (from version 1.1.2, section 5) |
| `module-template` | public | Apache-2.0 |
| `adapter-template` | public | Apache-2.0 |
| `sos-adapter` | public | Apache-2.0 |
| general vendor adapters | public | Apache-2.0 |
| institution-specific components (modules, adapters, distribution, deployment) | private by default | the licence determined by their right holder |

The licence of an institution-specific component is determined by its right holder; a private component may also be
licensed under Apache-2.0. A resource's visibility and its licence are independent of each other: public availability
grants no right of use (section 9), and private visibility does not narrow the rights granted by the licence.

#### 4. The proprietary part of School OS

Every part of the School OS source repository and releases that is neither a separately licensed component under
section 5 nor of third-party origin is the proprietary part of School OS: the core, the standard and the optional
modules, the portals and the kiosks, the build and deployment reference, the tools, the documentation, and any form
of these (source, image, source package) and their modified versions. Accordingly, the licence designation of
`composer.json` is `proprietary`.

The Rights Holder reserves all rights in the proprietary part. Its use is permitted only by the School OS Production
License or the School OS Development License, within its scope and under its terms, or by a separate written
permission of the Rights Holder. What these licences do not expressly permit is not permitted.

#### 5. Separately licensed components

A separately licensed component's own licence files (`LICENSE`, `NOTICE`) and licence metadata (for example the
`license` field of `composer.json`) override, within the component's scope, the general reservation of rights of
School OS under section 4. This holds even if the component is developed in the School OS source repository and is
exported from there to its own release repository.

`module-api` (`packages/module-api`), `module-testkit` (`packages/module-testkit`) and `integration-contract`
(`docs/sos/integration-contract` and the functions' contracts, `docs/sos/INTEGRATION-CONTRACT.md` and
`docs/sos/*/*.json`) are licensed under Apache-2.0: `module-api` from version 2.4.2, `module-testkit` from version
2.3.3 and `integration-contract` from version 1.1.2, as their own `LICENSE` and `NOTICE` files and licence metadata
state. These components are developed in the School OS source repository but do not belong to the proprietary part.
Their earlier versions remain under the licence named at their release. A given version of a component is always
under the licence named by its own licence file and metadata in that version; the licence of a version already
released does not change afterwards.

The `school-os-license/` directory of the `integration-contract` releases is an unchanged copy of the School OS
licence texts (this document, the Development License and the `NOTICE`), so that the Development License can be read
publicly before the development image is downloaded. These texts are not under the component's Apache-2.0 licence;
they themselves set out the licence terms of School OS.

The original copyright notices, licences and attributions belonging to Apache-2.0 code taken from a template
(`module-template`, `adapter-template`) must be preserved in the component made from the template, even if the
developer releases their own code under another licence.

#### 6. The licence governs the use, not the image type

The two product licences govern the permitted use, not which image, source or build is running:

- **for productive institutional operation** (section 7) the School OS Production License is required, whether the
  production image, the development image or an own build is running, and only with Licensed Releases under the
  Production License;
- **for development, testing, integration, CI, demonstration and evaluation** the School OS Development License
  grants permission, with either image, the source or an own build.

The same person may act under both licences, always according to the purpose of the use.

Compliance with the licences is a contractual obligation, not a technical restriction: School OS has no online
activation, hardware binding, licence server or expiry check that interrupts operation, nor an application-level
licence acceptance screen. The way the licences are accepted is set out in section 2 of the Production License and
section 2 of the Development License.

#### 7. Definitions

The two product licences use these terms in the same sense.

- **School OS:** the proprietary part (section 4) of the School OS software released by the Rights Holder, in any form
  (source, image, source package, own build), together with its modified versions.
- **Release:** a product release of School OS identified by a version number (the production and the development
  image, the corresponding source package, the documentation and the release metadata). **New Functional Release:** a
  minor or major Release that brings new functionality. **Patch Release:** a Release that fixes defects without
  bringing new functionality; **Security Update:** a Release that fixes a security defect.
- **Supported Branch:** the line of Releases of a minor version (X.Y) for which the Rights Holder issues Patch
  Releases and Security Updates, under its published support rules or the Contract, until the end of the support
  period.
- **Contracting Party:** the party concluding the Contract with the Rights Holder: the Institution itself, or the
  Institution's maintaining body (fenntartó), or another person contracting for the benefit of one or more
  Institutions.
- **Institution:** the educational institution named in the Contract as a licensee of the Production License. If the
  Contract names several institutions, each of them is a separate Institution; another institution of the Contracting
  Party that is not named in the Contract is not an Institution.
- **Contract:** the written contract between the Rights Holder and the Contracting Party that refers to the
  Production License and names the Institution or Institutions.
- **Licensed Release:** a Release that the Institution may use for Productive Institutional Operation under the
  Production License: a Release expressly named in the Contract, a Release issued during the entitlement period under
  section 4 of the Production License, and a Patch Release or Security Update under section 5.1 of the Production
  License.
- **Agent:** the natural or legal person (developer, operator) who works with School OS on behalf of and for the
  benefit of the Institution.
- **Productive Institutional Operation:** the use of School OS in the actual operation of an institution: for real
  tasks of the institution's staff, students or the students' parents, or for processing the institution's real
  personal data. Development, testing, integration, CI, demonstration and evaluation carried out exclusively with
  synthetic or anonymous data are not Productive Institutional Operation.
- **Own Component:** a module, adapter or other software written by a developer or an institution that connects to
  School OS through the published contracts (`module-api`, `integration-contract`) and does not contain the
  proprietary part of School OS.
- **Third-party Component:** software distributed together with School OS that does not originate from the Rights
  Holder (for example the Composer and front-end packages, the base image and the system dependencies, the fonts).

#### 8. Third-party components

The School OS licences do not restrict the rights granted by the included third-party components' own licences; only
their own licence applies to them, including liability and warranty. The runtime LGPL components are listed in the
[`NOTICE`](NOTICE); their licence texts ship with the component. The School OS licences do not prohibit replacing or
modifying the LGPL components.

#### 9. Availability of the source and technical access

The public development image necessarily makes the School OS PHP source it contains available, and for a production
release the Institution receives the source package needed for its own build. The availability of the source does not
in itself grant any right of use: only a licence under section 6 or a separate permission of the Rights Holder does.

Likewise, technical access does not in itself create any right to Productive Institutional Operation and does not
make a Release a Licensed Release: neither downloading a Release (including the anonymous download of the development
image), nor access to a registry or repository, nor a mirrored, archived or cached image does. If an Institution
technically also has access to a Release that is not a Licensed Release for it (for example a New Functional Release
issued after its entitlement period), it may use that Release for development and evaluation under the Development
License, but not in production.

Access granted to the School OS source repository or to a non-public release (for example a partner institution's
designated developer's read access for contributing, section 10) entitles to use under the Development License, and
may be withdrawn at the Rights Holder's discretion; rights already lawfully acquired are not affected.

#### 10. Contributions

**The proprietary part.** Anyone who submits a contribution (code, documentation, tests, fixes or other content
qualifying as a work of authorship) to the proprietary part of School OS (section 4) to the Rights Holder, in
particular by pull request, patch or issue (the **Contributor**), by submitting it:

1. grants the Rights Holder a non-exclusive, worldwide, perpetual, royalty-free, irrevocable, transferable and
   sublicensable licence to use the contribution, covering every known mode of use, in particular reproduction,
   adaptation, distribution, communication to the public, distribution under the School OS licences (including any
   version of this document and of the two product licences), for commercial purposes too, and relicensing, also under
   other licence terms;
2. declares that the contribution is their own intellectual creation, or that they are entitled to use it and to
   grant the licence under point 1 (in particular: if their employer or principal holds rights in the contribution,
   they act with its permission), and that the contribution does not infringe any third party's rights;
3. declares that if the contribution contains third-party code, they mark it on submission with its source and
   licence, and that its licence is compatible with the use under point 1;
4. acknowledges that the contribution and the data belonging to the submission (name, manner and time of submission)
   remain permanently in the source history of School OS and may be distributed together with School OS.

This does not affect the Contributor's copyright or their right to use the contribution themselves. The Contributor is
not entitled to remuneration for the contribution unless they have agreed so separately in writing with the Rights
Holder. If the Contributor does not wish to submit a contribution under these terms, they state so expressly in the
submission; the Rights Holder does not accept such a submission.

Before their first submission, the Contributor declares in writing that they accept this section (`CONTRIBUTING.md`
describes how). If their employer, principal or the institution for which they act as a designated developer holds
rights in their contributions, they attach its written consent to the declaration. The Contributor confirms the
declaration with each further submission; if their entitlement changes, they say so before their next submission.

The submission is recorded from the Contributor's identifiable account, with its time, in a way that can be retrieved
unchanged; the Contributor and the Rights Holder regard the submission and the related declaration above as a written
legal statement (Section 6:7(3) of the Civil Code, Section 45(1) of the Copyright Act).

**The separately licensed components.** A contribution submitted to an Apache-2.0 component under section 5
(`module-api`, `module-testkit` and `integration-contract`, even when developed in the School OS source repository;
the templates, `sos-adapter` and the general vendor adapters) is governed by section 5 of the Apache License 2.0: the
contribution is included under the component's licence, Apache-2.0, unless the Contributor expressly states otherwise
in the submission (the Rights Holder does not accept such a submission). A submission that touches both the
proprietary part and an Apache-2.0 component is included, for each part, under the rule that applies to it. The
contribution terms of an institution-specific component are determined by its right holder.

#### 11. Versions

This document and the two product licences are versioned separately; the version number and date in the header
identify the text. A release names the licence versions that apply to it and contains their text. A release is
governed by the licence version it was released with; a later licence version does not narrow the rights relating to
releases already lawfully acquired.

#### 12. Governing law and language

This document, the two product licences and contributions under section 10 are governed by Hungarian law, in
particular Act V of 2013 on the Civil Code (Ptk.) and Act LXXVI of 1999 on Copyright (Szjt.). The language of the
licences is Hungarian. The English translation following the Hungarian text in the licence files is for information;
in case of any discrepancy or question of interpretation, the Hungarian text governs.

If any provision of this document or of a product licence is invalid or unenforceable, this does not affect the
validity of the other provisions; the invalid provision is replaced by the valid provision closest to its purpose.
