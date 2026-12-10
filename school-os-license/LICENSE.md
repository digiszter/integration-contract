# School OS – licencstruktúra és hatókör

| | |
|---|---|
| Verzió | 1.0 |
| Dátum | 2026-12-10 |
| Jogtulajdonos | Frank Tamás |
| Irányadó jog és nyelv | magyar |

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

## 2. Jogtulajdonos

A School OS proprietary részének (4. pont) szerzői jogi jogosultja és a két terméklicenc kiadója (a továbbiakban:
**Jogtulajdonos**): Frank Tamás egyéni vállalkozó.

## 3. Terjesztési modell

| Erőforrás | Láthatóság | Licenc |
|---|---|---|
| `digiszter/school-os` (a hiteles forrásrepó) | privát | proprietary, minden jog fenntartva (4. pont) |
| `ghcr.io/digiszter/school-os` (production image) | privát | School OS Production License |
| `ghcr.io/digiszter/school-os-dev` (development image) | nyilvános | School OS Development License |
| `module-api` | nyilvános | Apache-2.0 (célállapot; az átállásig proprietary, 5. pont) |
| `module-testkit` | nyilvános | Apache-2.0 (célállapot; az átállásig proprietary, 5. pont) |
| `integration-contract` | nyilvános | Apache-2.0 (célállapot; az átállásig proprietary, 5. pont) |
| `module-template` | nyilvános | Apache-2.0 |
| `adapter-template` | nyilvános | Apache-2.0 |
| `sos-adapter` | nyilvános | Apache-2.0 |
| általános gyártói adapterek | nyilvános | Apache-2.0 |
| intézményspecifikus komponensek (modulok, adapterek, distribution, deployment) | alapértelmezésben privát | a jogosultjuk által meghatározott licenc |

Egy intézményspecifikus komponens licencét a jogosultja határozza meg; privát komponens is lehet Apache-2.0 licencű.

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
(`docs/sos/integration-contract` és a funkciók szerződései) a terjesztési modell szerint Apache-2.0 licencre vált. Az
átállásig a saját licencfájljuk (`NOTICE`) és metaadatuk (a `composer.json` `license` mezője) proprietary licencet
nevez meg: addig a School OS proprietary részéhez tartoznak (4. pont), és felhasználásukra a két terméklicenc vagy a
Jogtulajdonos külön engedélye ad jogot. Egy komponens adott verziójára mindig az a licenc vonatkozik, amelyet a saját
licencfájlja és metaadata abban a verzióban megnevez; egy már kiadott verzió licence utólag nem változik.

Egy sablonból (`module-template`, `adapter-template`) átvett Apache-2.0 licencű kódhoz tartozó eredeti szerzői jogi
megjelöléseket, licenceket és attribúciókat a sablonból készült komponensben is meg kell őrizni, akkor is, ha a
fejlesztő a saját kódját más licenccel adja ki.

## 6. A licenc a felhasználást szabályozza, nem az image típusát

A két terméklicenc a megengedett felhasználást szabályozza, nem azt, hogy melyik image, forrás vagy build fut:

- **éles intézményi működéshez** (7. pont) a School OS Production License szükséges, akár a production image, akár a
  development image, akár saját build fut;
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
  tartozó forráscsomag, a dokumentáció és a kiadási metaadatok).
- **Intézmény:** az az oktatási intézmény, amelyet a Jogtulajdonossal kötött szerződés a Production License
  licencvevőjeként megnevez.
- **Szerződés:** a Jogtulajdonos és az Intézmény között létrejött, a Production License-re hivatkozó írásbeli szerződés.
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

## 9. A forrás hozzáférhetősége

A nyilvános development image szükségszerűen hozzáférhetővé teszi a benne lévő School OS PHP-forrást, a production
kiadáshoz pedig az Intézmény a saját buildhez szükséges forráscsomagot kapja. A forrás hozzáférhetősége önmagában nem
ad felhasználási jogot: arra kizárólag a 6. pont szerinti licenc vagy a Jogtulajdonos külön engedélye jogosít.

## 10. Közreműködés

Aki a School OS-hez hozzájárulást (kódot, dokumentációt, tesztet, javítást vagy más szerzői műnek minősülő tartalmat)
küld be a Jogtulajdonosnak, különösen pull request, patch vagy issue útján (a továbbiakban: **Közreműködő**), a
beküldéssel:

1. a hozzájárulására a Jogtulajdonosnak nem kizárólagos, területi és időbeli korlátozás nélküli, díjmentes,
   visszavonhatatlan, harmadik személyre átruházható és továbbengedélyezhető felhasználási jogot ad, amely kiterjed a
   felhasználás minden ismert módjára, így különösen a többszörözésre, az átdolgozásra, a terjesztésre, a nyilvánossághoz
   közvetítésre, a School OS licencei (köztük e dokumentum és a két terméklicenc bármely verziója) szerinti terjesztésre
   és az újralicencelésre, más licencfeltételekkel is;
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

A beküldés a Közreműködő azonosítható fiókjából, az időpontjával együtt változatlanul visszaidézhető módon rögzül; a
Közreműködő és a Jogtulajdonos a beküldést és az ahhoz kapcsolódó fenti nyilatkozatot írásbeli jognyilatkozatnak
tekinti (Ptk. 6:7. § (3) bekezdés, Szjt. 45. § (1) bekezdés).

## 11. Verziók

E dokumentum és a két terméklicenc külön verziózott; a fejlécben álló verziószám és dátum azonosítja a szöveget. Egy
kiadás megnevezi a rá vonatkozó licencverziókat, és tartalmazza azok szövegét. Egy kiadásra az a licencverzió
vonatkozik, amellyel kiadták; egy későbbi licencverzió a már jogszerűen megszerzett kiadásokra vonatkozó jogokat nem
szűkíti.

## 12. Irányadó jog és nyelv

E dokumentumra, a két terméklicencre és a 10. pont szerinti közreműködésre a magyar jog az irányadó, különösen a
Polgári Törvénykönyvről szóló 2013. évi V. törvény (Ptk.) és a szerzői jogról szóló 1999. évi LXXVI. törvény (Szjt.).
A licencek nyelve a magyar; ha más nyelvű változatuk készül, eltérés esetén a magyar szöveg az irányadó.

Ha e dokumentum vagy egy terméklicenc valamely rendelkezése érvénytelen vagy végrehajthatatlan, az a többi rendelkezés
érvényességét nem érinti; az érvénytelen rendelkezés helyébe a céljához legközelebb álló érvényes rendelkezés lép.
