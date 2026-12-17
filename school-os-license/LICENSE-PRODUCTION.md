# School OS Production License

| | |
|---|---|
| Azonosító | `LicenseRef-School-OS-Production` |
| Verzió | 1.2 |
| Dátum | 2026-12-16 |
| Jogtulajdonos (licencadó) | Frank Tamás |
| Irányadó jog és nyelv | magyar |

*English translation: [below](#english-translation). The Hungarian text governs.*

Ez a licenc a School OS intézményi felhasználásának feltételeit határozza meg. A nagy kezdőbetűs fogalmak (School OS,
Kiadás, Új funkcionális kiadás, Patch-kiadás, Biztonsági frissítés, Támogatott ág, Szerződő fél, Intézmény, Szerződés,
Licencelt kiadás, Megbízott, Éles intézményi működés, Saját komponens, Harmadik fél komponense) jelentését a
[`LICENSE.md`](LICENSE.md) 7. pontja adja; a licencstruktúra, a közreműködés és az irányadó jog ugyanott áll, és e
licenc része.

## 1. A licenc tárgya és felei

1.1. A Jogtulajdonos e licenc alapján felhasználási jogot ad az Intézménynek a School OS-re, az alábbi feltételekkel.

1.2. E licenc a Szerződés része. A Szerződést az Intézmény maga, vagy más Szerződő fél (például az Intézmény
fenntartója) köti meg az Intézmény javára; egy Szerződés több Intézményt is megnevezhet. Az e licenc szerinti jogok
minden megnevezett Intézményt külön-külön illetnek meg; a Szerződő fél más, a Szerződésben meg nem nevezett intézménye
(például a fenntartó további intézményei) e licenc alapján nem jogosult.

1.3. A Szerződés megnevezi az Intézményt vagy Intézményeket és e licenc verzióját, és meghatározza az Új funkcionális
kiadásokhoz való hozzáférés jogosultsági idejét és díját (4. pont), valamint a támogatást (5.3. pont). E licenc minden
Szerződésben azonos; a Szerződés az Intézmény e licenc szerinti jogain túl további jogokat adhat, de azokat nem
szűkítheti. Ha a Szerződő fél nem maga az Intézmény, a Szerződés határozza meg, hogy az e licenc szerinti
kötelezettségekért a Szerződő fél és az Intézmény hogyan felel.

## 2. Elfogadás

2.1. A licenc a Szerződés hatálybalépésével jön létre a Szerződésben megnevezett Intézmények javára. A Szerződő fél e
licencet a Szerződés megkötésével fogadja el; ha az Intézmény nem maga a Szerződő fél, a School OS e licenc szerinti
használatával fogadja el.

2.2. A School OS technikai letöltése vagy elérése (a production image letöltése, a development image névtelen
letöltése, egy forráscsomag vagy egy registry-hozzáférés) nem minősül e licenc elfogadásának, és e licenc szerinti
jogot nem keletkeztet ([`LICENSE.md`](LICENSE.md) 9. pont).

2.3. A School OS-ben nincs alkalmazásszintű licencelfogadó képernyő; a licenc elfogadása és betartása nem függ
technikai lépéstől.

## 3. Felhasználási jogok

3.1. **Teljes intézményi használat.** Az Intézmény a Licencelt kiadásokat a saját Éles intézményi működéséhez teljes
terjedelmükben használhatja: minden kiadott funkciójukat és moduljukat, munkatársainak, tanulóinak, a tanulók
szüleinek és minden más érintettnek a számára. A felhasználói kör méretéért, a felhasználók számáért vagy az egyes
modulok használatáért külön díj nem jár; a School OS kiadott funkcióit a Jogtulajdonos mesterségesen, modulonként
díjazott részekre nem bontja.

3.2. **Időkorlát nélküli használat.** Az Intézmény minden Licencelt kiadást időkorlát nélkül használhat. Ez a jog a 4.
pont szerinti jogosultság lejárta vagy meg nem újítása, valamint a Szerződés megszűnése vagy lejárta után is fennmarad,
és csak a 13. pont szerint szűnik meg. Egy Kiadás, amely az Intézmény számára nem Licencelt kiadás (például a
jogosultsági idején túl kiadott Új funkcionális kiadás), akkor sem használható az Intézmény Éles intézményi működésében,
ha az Intézmény technikailag hozzáfér.

3.3. **Saját üzemeltetés és módosítás.** Az Intézmény a Licencelt kiadásokat
- a saját vagy általa választott infrastruktúrán üzemeltetheti;
- telepítheti, újratelepítheti, más infrastruktúrára költöztetheti, menthet róluk és helyreállíthatja őket,
  tetszőleges számú példányban, ha azok az Intézmény működését szolgálják (ide értve a tesztelő, tartalék és átmeneti
  példányokat);
- módosíthatja, átdolgozhatja, a saját igényeihez igazíthatja, és Saját komponenssel bővítheti;
- a Licencelt kiadáshoz kapott forráscsomagból, vagy annak módosított változatából saját buildet készíthet, és azt
  használhatja.

3.4. **Megbízott.** Az Intézmény a 3.1–3.3. pont szerinti jogait Megbízottja útján is gyakorolhatja. A Megbízott a
School OS-t kizárólag az Intézmény megbízásának teljesítésére, az Intézmény javára használhatja, a megbízás idejére. A
Megbízott lehet a Szerződő fél (például a fenntartó) is, és több Intézmény jogait közösen is gyakorolhatja (például
közös üzemeltetésben), ha mindegyikük e licenc szerinti Intézmény. Az Intézmény felel azért, hogy Megbízottja e licenc
keretei között járjon el.

3.5. **Jogszabályi felhasználói jogok.** E licenc nem korlátozza azokat a jogokat, amelyeket jogszabály a szoftver
jogszerű felhasználójának kötelezően biztosít (különösen az Szjt. 59. és 60. §-a).

## 4. Új funkcionális kiadások

4.1. A Szerződésben meghatározott jogosultsági idő alatt kiadott Új funkcionális kiadások az Intézmény Licencelt
kiadásai; az Intézmény ezekhez hozzáférést kap. Ez a jogosultság a Szerződés szerint megújítható.

4.2. A jogosultsági idő alatt kiadott Kiadások a jogosultság lejárta után is az Intézmény Licencelt kiadásai maradnak
(3.2. pont).

4.3. A jogosultsági időn kívül kiadott Új funkcionális kiadás a jogosultság megújításával vagy a Szerződés szerint válik
Licencelt kiadássá.

## 5. Patch-kiadások, biztonsági frissítések és támogatás

5.1. **Támogatott ágak javításai.** Ha a Jogtulajdonos egy Licencelt kiadás Támogatott ágán Patch-kiadást vagy
Biztonsági frissítést ad ki, az az Intézmény számára díjmentesen elérhető, és Licencelt kiadás, akkor is, ha a 4. pont
szerinti jogosultság már lejárt vagy nem újult meg. A Támogatott ágakat és támogatási idejüket a Jogtulajdonos
közzétett támogatási szabályai és a Szerződés határozzák meg; a Jogtulajdonos nem vállalja minden korábbi ág határozatlan
ideig tartó javítását. Egy Támogatott ág javításai nem hoznak új funkciót, ezért nem adnak jogot Új funkcionális
kiadásra.

5.2. **Jogszabályi kötelezettségek.** A jogszabály által előírt biztonsági frissítéseket a Jogtulajdonos az ott
előírt ideig és módon teszi elérhetővé; ezekhez a hozzáférést a 4. pont szerinti jogosultság lejárta nem zárja ki.

5.3. **Támogatás.** Az ezen túli támogatást (hibaelhárítás, üzemeltetési segítség, fejlesztés) a Szerződés vagy külön
megállapodás határozza meg.

## 6. Nincs technikai licencellenőrzés

6.1. A School OS működése nem függ online aktivációtól, hardverhez kötéstől, licencszervertől vagy a Jogtulajdonos
bármely rendszerével fennálló kapcsolattól, és nincs benne olyan lejáratellenőrzés, amely a működést korlátozná vagy
megszakítaná.

6.2. A Jogtulajdonos nem helyez el a School OS-ben olyan funkciót, amely a licenc lejárta, a Szerződés megszűnése vagy
vitás helyzet miatt a School OS működését korlátozná, adatokhoz férne hozzá vagy adatokat továbbítana.

## 7. Korlátozások

7.1. E licenc nem ad jogot arra, hogy az Intézmény a School OS-t vagy annak módosított változatát más intézménynek
(a Szerződő fél Szerződésben meg nem nevezett intézményének is) vagy harmadik személynek átadja, értékesítse, bérbe
adja, szolgáltatásként nyújtsa vagy nyilvánosan terjessze, kivéve a Megbízottnak a 3.4. pont szerinti átadást. Saját
komponensének terjesztését ez nem korlátozza, ha az nem tartalmazza a School OS proprietary részét.

7.2. Az Intézmény nem távolíthatja el és nem változtathatja meg a School OS-ben és a harmadik fél komponenseiben
elhelyezett szerzői jogi és licencmegjelöléseket.

7.3. E licenc az Intézményhez kötött. Másik intézményre a Szerződés módosításával vagy a Jogtulajdonos írásbeli
hozzájárulásával terjeszthető ki vagy ruházható át; jogszabály szerinti jogutódlás esetén a licenc az Intézmény
jogutódjára száll át. Az Intézmény fenntartójának változása az Intézmény Licencelt kiadásokra vonatkozó 3. pont
szerinti jogait nem érinti.

## 8. Saját fejlesztések és közreműködés

8.1. Az Intézmény és Megbízottja által írt módosítások és Saját komponensek szerzői jogát e licenc nem érinti. A School
OS-ből átvett részekre e licenc feltételei vonatkoznak a módosított változatban is.

8.2. Ha az Intézmény vagy Megbízottja egy módosítást vagy más hozzájárulást beküld a Jogtulajdonosnak, arra a
[`LICENSE.md`](LICENSE.md) 10. pontja (Közreműködés) vonatkozik.

## 9. Adatok

9.1. Az Intézmény (illetve a jogszabály szerint adatkezelőként eljáró fenntartója) a saját üzemeltetésében futó School
OS-ben kezelt adatok tekintetében önállóan jár el, és felel a személyes adatok kezelésének jogszerűségéért, valamint
az adatai mentéséért. A School OS az Intézmény által kezelt adatokat nem továbbítja a Jogtulajdonosnak.

9.2. Ha a Jogtulajdonos az Intézmény adataihoz hozzáfér (például támogatás során), annak feltételeit a Szerződés vagy
külön adatfeldolgozási megállapodás határozza meg.

## 10. Harmadik fél komponensei

A School OS-sel együtt terjesztett harmadik fél komponenseire a saját licencük vonatkozik, a felelősségre és a
szavatosságra is ([`LICENSE.md`](LICENSE.md) 8. pont). E licenc nem korlátozza az ezekben biztosított jogokat.

## 11. Szavatosság és felelősség

11.1. A School OS-t a Jogtulajdonos az adott Kiadás állapotában bocsátja rendelkezésre. A Jogtulajdonos a magyar jog
által megengedett legszélesebb körben kizárja a szavatosságot, különösen azért, hogy a School OS hibátlan, megszakítás
nélkül működik, vagy az Intézmény meghatározott céljára alkalmas; kivéve, ha a Szerződés ennél többet vállal.

11.2. A Jogtulajdonos a magyar jog által megengedett legszélesebb körben kizárja a felelősségét a School OS
használatából vagy használhatatlanságából eredő károkért, ide értve a közvetlen és a következményi károkat, az
elmaradt hasznot, az adatvesztést és az üzemszünetet is.

11.3. A 11.1. és a 11.2. pont nem zárja ki és nem korlátozza a felelősséget a szándékosan vagy súlyosan gondatlanul
okozott, valamint az emberi életet, testi épséget vagy egészséget megkárosító szerződésszegésért (Ptk. 6:152. §), és
nem érinti a jogszabály alapján kötelezően fennálló, ki nem zárható felelősséget és szavatosságot.

11.4. Az Intézmény felel a School OS üzemeltetéséért, beállításáért, mentéseiért, a Saját komponenseiért és a
módosításaiért, valamint a Megbízottja eljárásáért.

## 12. Irányadó jog és nyelv

E licencre a magyar jog az irányadó ([`LICENSE.md`](LICENSE.md) 12. pont). A licenc nyelve a magyar; az alábbi angol
fordítás tájékoztató jellegű, eltérés vagy értelmezési kérdés esetén a magyar szöveg az irányadó.

## 13. A jogok megszűnése

13.1. A Szerződés megszűnése vagy lejárta nem érinti a megszűnéskor Licencelt kiadásokra vonatkozó, 3. pont szerinti
jogokat, és azt sem, hogy a Licencelt kiadások Támogatott ágán kiadott Patch-kiadások és Biztonsági frissítések az 5.1.
pont szerint díjmentesen elérhetők, és Licencelt kiadások. Ugyanez áll arra az intézményre is, amely a Szerződésből
kikerül: a kikerülésekor számára Licencelt kiadásokra vonatkozó jogai fennmaradnak.

13.2. Az Intézmény Licencelt kiadásokra vonatkozó jogai csak súlyos licencsértés esetén szűnnek meg. Súlyos licencsértés
a 7.1. pont megsértése. A Jogtulajdonos írásban felszólítja a Szerződő felet és az érintett Intézményt a jogsértés
megszüntetésére. Ha a jogsértés a felszólítástól számított 30 napon belül nem szűnik meg, a jogsértő Intézmény Licencelt
kiadásokra vonatkozó jogai megszűnnek; más Intézmény jogait ez nem érinti.

13.3. A jogok megszűnése nem érinti az Intézmény Saját komponenseire vonatkozó jogait, és azokat a jogokat sem,
amelyeket harmadik személy az Intézmény Saját komponensére jogszerűen szerzett.

---

## English translation

*This is an English translation of the Hungarian text above, for information. In case of any discrepancy or question
of interpretation, the Hungarian text governs (section 12).*

### School OS Production License

| | |
|---|---|
| Identifier | `LicenseRef-School-OS-Production` |
| Version | 1.2 |
| Date | 2026-12-16 |
| Rights holder (licensor) | Frank Tamás |
| Governing law and language | Hungarian |

This licence sets out the terms of the institutional use of School OS. The meaning of the capitalised terms (School
OS, Release, New Functional Release, Patch Release, Security Update, Supported Branch, Contracting Party, Institution,
Contract, Licensed Release, Agent, Productive Institutional Operation, Own Component, Third-party Component) is given
in section 7 of [`LICENSE.md`](LICENSE.md); the licence structure, contributions and the governing law are set out
there too, and form part of this licence.

#### 1. Subject and parties

1.1. Under this licence the Rights Holder grants the Institution a right to use School OS, on the terms below.

1.2. This licence is part of the Contract. The Contract is concluded by the Institution itself, or by another Contracting
Party (for example the Institution's maintaining body) for the benefit of the Institution; one Contract may name
several Institutions. The rights under this licence belong to each named Institution separately; another institution
of the Contracting Party not named in the Contract (for example the maintaining body's further institutions) is not
entitled under this licence.

1.3. The Contract names the Institution or Institutions and the version of this licence, and determines the
entitlement period and fee for access to New Functional Releases (section 4) and the support (section 5.3). This
licence is the same in every Contract; the Contract may grant the Institution further rights beyond those under this
licence, but may not narrow them. If the Contracting Party is not the Institution itself, the Contract determines how
the Contracting Party and the Institution are liable for the obligations under this licence.

#### 2. Acceptance

2.1. The licence comes into being when the Contract enters into force, for the benefit of the Institutions named in
the Contract. The Contracting Party accepts this licence by concluding the Contract; if the Institution is not itself the
Contracting Party, it accepts it by using School OS under this licence.

2.2. Technically downloading or accessing School OS (downloading the production image, the anonymous download of the
development image, a source package or registry access) does not constitute acceptance of this licence and creates no
right under this licence (section 9 of [`LICENSE.md`](LICENSE.md)).

2.3. School OS has no application-level licence acceptance screen; acceptance of and compliance with the licence do
not depend on any technical step.

#### 3. Rights of use

3.1. **Full institutional use.** The Institution may use the Licensed Releases in full for its own Productive
Institutional Operation: all their released functions and modules, for its staff, its students, the students'
parents and everyone else concerned. No separate fee is due for the size of the user base, the number of users or the
use of individual modules; the Rights Holder does not artificially split the released functions of School OS into
parts charged per module.

3.2. **Use without time limit.** The Institution may use every Licensed Release without time limit. This right survives
the expiry or non-renewal of the entitlement under section 4 and the termination or expiry of the Contract, and ends
only under section 13. A Release that is not a Licensed Release for the Institution (for example a New Functional
Release issued after its entitlement period) may not be used in the Institution's Productive Institutional Operation,
even if the Institution has technical access to it.

3.3. **Own operation and modification.** The Institution may
- operate the Licensed Releases on its own infrastructure or on infrastructure of its choice;
- install, reinstall, migrate to other infrastructure, back up and restore them, in any number of instances, provided
  they serve the Institution's operation (including test, standby and transitional instances);
- modify, adapt and tailor them to its own needs, and extend them with Own Components;
- make its own build from the source package received for a Licensed Release, or from a modified version of it, and
  use that build.

3.4. **Agent.** The Institution may also exercise its rights under sections 3.1–3.3 through its Agent. The Agent may
use School OS solely to perform the Institution's engagement, for the benefit of the Institution, for the duration of
the engagement. The Agent may also be the Contracting Party (for example the maintaining body), and may exercise the
rights of several Institutions jointly (for example in shared operation), provided each of them is an Institution
under this licence. The Institution is responsible for its Agent acting within the limits of this licence.

3.5. **Statutory user rights.** This licence does not restrict the rights that law mandatorily grants to the lawful
user of software (in particular Sections 59 and 60 of the Copyright Act).

#### 4. New Functional Releases

4.1. New Functional Releases issued during the entitlement period determined in the Contract are Licensed Releases of
the Institution; the Institution receives access to them. This entitlement is renewable under the Contract.

4.2. Releases issued during the entitlement period remain Licensed Releases of the Institution after the entitlement
expires (section 3.2).

4.3. A New Functional Release issued outside the entitlement period becomes a Licensed Release by renewal of the
entitlement or as the Contract provides.

#### 5. Patch Releases, security updates and support

5.1. **Fixes on Supported Branches.** If the Rights Holder issues a Patch Release or a Security Update on the
Supported Branch of a Licensed Release, it is available to the Institution free of charge and is a Licensed Release,
even if the entitlement under section 4 has expired or has not been renewed. The Supported Branches and their support
periods are determined by the Rights Holder's published support rules and the Contract; the Rights Holder does not
undertake to fix every earlier branch indefinitely. Fixes on a Supported Branch bring no new functionality and
therefore give no right to a New Functional Release.

5.2. **Statutory obligations.** The Rights Holder makes the security updates required by law available for the period
and in the manner required there; the expiry of the entitlement under section 4 does not exclude access to them.

5.3. **Support.** Any further support (troubleshooting, operational assistance, development) is determined by the
Contract or a separate agreement.

#### 6. No technical licence enforcement

6.1. The operation of School OS does not depend on online activation, hardware binding, a licence server or any
connection to a system of the Rights Holder, and it contains no expiry check that would restrict or interrupt its
operation.

6.2. The Rights Holder does not place any function in School OS that would restrict the operation of School OS, access
data or transmit data because of the expiry of the licence, the termination of the Contract or a dispute.

#### 7. Restrictions

7.1. This licence gives the Institution no right to hand over, sell, rent out, provide as a service or publicly
distribute School OS or a modified version of it to another institution (including an institution of the Contracting
Party not named in the Contract) or to a third party, except for handing it over to the Agent under section 3.4. This
does not restrict the distribution of its Own Component, provided that it does not contain the proprietary part of
School OS.

7.2. The Institution may not remove or alter the copyright and licence notices placed in School OS and in the
third-party components.

7.3. This licence is bound to the Institution. It may be extended or transferred to another institution by amending
the Contract or with the Rights Holder's written consent; in the case of legal succession under the law, the licence
passes to the Institution's legal successor. A change of the Institution's maintaining body does not affect the
Institution's rights under section 3 in the Licensed Releases.

#### 8. Own developments and contributions

8.1. This licence does not affect the copyright in the modifications and Own Components written by the Institution and
its Agent. The parts taken from School OS remain under the terms of this licence in the modified version too.

8.2. If the Institution or its Agent submits a modification or other contribution to the Rights Holder, section 10
(Contributions) of [`LICENSE.md`](LICENSE.md) applies to it.

#### 9. Data

9.1. The Institution (or its maintaining body acting as controller under the law) acts independently with regard to
the data processed in School OS running under its own operation, and is responsible for the lawfulness of the
processing of personal data and for backing up its data. School OS does not transmit the data processed by the
Institution to the Rights Holder.

9.2. If the Rights Holder accesses the Institution's data (for example during support), the terms are determined by
the Contract or a separate data processing agreement.

#### 10. Third-party components

The third-party components distributed together with School OS are governed by their own licences, including
liability and warranty (section 8 of [`LICENSE.md`](LICENSE.md)). This licence does not restrict the rights granted by
them.

#### 11. Warranty and liability

11.1. The Rights Holder provides School OS in the state of the given Release. To the widest extent permitted by
Hungarian law, the Rights Holder excludes warranty, in particular that School OS is free of defects, operates without
interruption or is fit for a particular purpose of the Institution; unless the Contract undertakes more.

11.2. To the widest extent permitted by Hungarian law, the Rights Holder excludes liability for damage arising from the
use of or inability to use School OS, including direct and consequential damage, lost profit, data loss and downtime.

11.3. Sections 11.1 and 11.2 do not exclude or limit liability for breach of contract caused intentionally or by
gross negligence, or damaging human life, physical integrity or health (Section 6:152 of the Civil Code), and do not
affect liability and warranty that exist mandatorily under the law and cannot be excluded.

11.4. The Institution is responsible for the operation, configuration and backups of School OS, for its Own Components
and modifications, and for the conduct of its Agent.

#### 12. Governing law and language

This licence is governed by Hungarian law (section 12 of [`LICENSE.md`](LICENSE.md)). The language of the licence is
Hungarian; this English translation is for information, and in case of any discrepancy or question of interpretation,
the Hungarian text governs.

#### 13. Termination of rights

13.1. The termination or expiry of the Contract does not affect the rights under section 3 in the Releases that are
Licensed Releases at that time, nor the free availability of the Patch Releases and Security Updates issued on the
Supported Branch of a Licensed Release, which are Licensed Releases too (section 5.1). The same applies to an
institution that leaves the Contract: its rights in the Releases that were Licensed Releases for it when it left
survive.

13.2. The Institution's rights in Licensed Releases terminate only in the case of a serious licence breach. A serious
licence breach is a breach of section 7.1. The Rights Holder calls on the Contracting Party and the Institution
concerned in writing to end the breach. If the breach does not end within 30 days of the notice, the infringing
Institution's rights in Licensed Releases terminate; the rights of other Institutions are not affected.

13.3. The termination of rights does not affect the Institution's rights in its Own Components, nor the rights that a
third party has lawfully acquired in the Institution's Own Component.
