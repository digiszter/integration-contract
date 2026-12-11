# School OS Development License

| | |
|---|---|
| Azonosító | `LicenseRef-School-OS-Development` |
| Verzió | 1.1 |
| Dátum | 2026-12-11 |
| Jogtulajdonos (licencadó) | Frank Tamás |
| Irányadó jog és nyelv | magyar |

*English translation: [below](#english-translation). The Hungarian text governs.*

Ez a licenc a School OS fejlesztési, tesztelési, integrációs, CI-, demonstrációs és értékelési felhasználásának
feltételeit határozza meg. A nagy kezdőbetűs fogalmak (School OS, Kiadás, Licencelt kiadás, Éles intézményi működés,
Saját komponens, Harmadik fél komponense) jelentését a [`LICENSE.md`](LICENSE.md) 7. pontja adja; a licencstruktúra, a
közreműködés és az irányadó jog ugyanott áll, és e licenc része.

## 1. A licenc tárgya és felei

1.1. A Jogtulajdonos e licenc alapján felhasználási jogot ad a School OS-re bármely természetes vagy jogi személynek,
aki a School OS-t (különösen a nyilvános development image-et) jogszerűen megszerzi, és e licencet a 2. pont szerint
elfogadja (a továbbiakban: **Licencvevő**).

1.2. A Licencvevő a jogait a munkavállalói, megbízottai és a vele együttműködő fejlesztők útján is gyakorolhatja, a
Licencvevő céljaira; azért, hogy ők e licenc keretei között járjanak el, a Licencvevő felel.

## 2. Elfogadás

2.1. E licenc szövege a development image letöltése előtt, névtelenül olvasható a School OS nyilvános, verziózott
licenchelyén, és a development image is tartalmazza (`/usr/share/school-os/licenses/`).

2.2. A development image letöltéséhez nem kell regisztráció, azonosítás vagy külön elfogadó lépés; a letöltés névtelen
is lehet. A Licencvevő e licencet a School OS használatával fogadja el: a telepítésével, futtatásával (CI-ben is), a
forrás megismerésével vagy módosításával. Aki e licencet nem fogadja el, a School OS-t nem használhatja, és a letöltött
példányt törli.

2.3. A letöltés és e licenc elfogadása nem ad jogot az Éles intézményi működésre, és egyetlen Kiadást sem tesz
Licencelt kiadássá (4.1. pont, [`LICENSE.md`](LICENSE.md) 9. pont).

2.4. A School OS-ben nincs alkalmazásszintű licencelfogadó képernyő; az elfogadás nem függ technikai lépéstől.

## 3. Felhasználási jogok

3.1. **Díjmentes fejlesztési használat.** A Licencvevő a School OS-t díjmentesen használhatja fejlesztésre,
tesztelésre, integrációra, folyamatos integrációra (CI), demonstrációra és értékelésre, Éles intézményi működésen
kívül.

3.2. **Korlátlan példányszám.** A Licencvevő a 3.1. pont szerinti célokra korlátlan számú fejlesztői és tesztpéldányt
futtathat, bármely saját vagy általa igénybe vett infrastruktúrán; ehhez a School OS-t többszörözheti és tárolhatja
(például saját gépen, saját vagy külső szolgáltató által üzemeltetett CI-ben, belső registryben, tükörben vagy
gyorsítótárban).

3.3. **Zárt megosztás és külső CI.** A Licencvevő a School OS-t, módosított változatát is, a 3.1. pont szerinti
célokra nem nyilvánosan megoszthatja: az 1.2. pont szerinti személyekkel, azzal az ügyféllel és annak fejlesztőivel,
akinek a megbízásából Saját komponenst fejleszt, és más Licencvevőkkel egy közös fejlesztési vagy integrációs munkában.
A School OS-t külső szolgáltató által üzemeltetett CI-, build- és tárolási szolgáltatásban is futtathatja és tárolhatja.
Feltétel, hogy a hozzáférés a munkában részt vevőkre korlátozódjon, a címzettek a School OS-t csak e licenc szerint
használják, és a megosztás ne tegye a School OS-t nyilvánosan hozzáférhetővé. A nyilvános development image
változatlan letöltéséhez és használatához egy külső CI-ben nincs szükség külön engedélyre vagy hozzáférési titokra.

3.4. **Kereskedelmi célú fejlesztés.** A 3.1. pont szerinti használat kereskedelmi célú is lehet: a Licencvevő külső
modult és adaptert fejleszthet, tesztelhet és értékesíthet a School OS-hez, ügyfele megbízásából is.

3.5. **Forrásmegismerés és módosítás.** A Licencvevő a School OS forrását a 3.1–3.4. pont szerinti célokhoz szükséges
mértékben megismerheti, tanulmányozhatja és módosíthatja, és a módosított változatot e célokra használhatja.

3.6. **Saját komponens.** E licenc nem korlátozza a Licencvevő Saját komponensének önálló licencelését és
terjesztését: a Licencvevő a Saját komponensét tetszőleges licenccel, nyilvánosan vagy zártan, díjmentesen vagy
díjazás ellenében kiadhatja, ha az nem tartalmazza a School OS proprietary részét. A sablonokból átvett Apache-2.0 kód
eredeti jogait, licencét és attribúcióját a Saját komponensben is meg kell őrizni ([`LICENSE.md`](LICENSE.md) 5. pont).

3.7. **Jogszabályi felhasználói jogok.** E licenc nem korlátozza azokat a jogokat, amelyeket jogszabály a szoftver
jogszerű felhasználójának kötelezően biztosít (különösen az Szjt. 59. és 60. §-a).

## 4. Korlátozások

4.1. **Éles használat.** E licenc nem ad engedélyt a School OS Éles intézményi működésben való használatára. Ehhez a
School OS Production License szükséges ([`LICENSE-PRODUCTION.md`](LICENSE-PRODUCTION.md)), akkor is, ha a development
image fut.

4.2. **Újraterjesztés.** E licenc nem ad engedélyt a School OS proprietary részének, vagy annak módosított
változatának nyilvános újraterjesztésére (például nyilvános registryben, nyilvános repóban vagy bárki számára
letölthető csomagban), sem harmadik személy részére történő értékesítésére vagy bérbeadására; ehhez a Jogtulajdonos
írásbeli külön engedélye szükséges. A 3.2. pont szerinti többszörözés és a 3.3. pont szerinti zárt megosztás nem
nyilvános újraterjesztés, és a hivatalos forrásra (például a development image nyilvános címére és digestjére) való
hivatkozást ez nem korlátozza.

4.3. **Megjelölések.** A Licencvevő nem távolíthatja el és nem változtathatja meg a School OS-ben és a harmadik fél
komponenseiben elhelyezett szerzői jogi és licencmegjelöléseket.

4.4. Ami e licencben kifejezetten nincs megengedve, azt a Jogtulajdonos fenntartja ([`LICENSE.md`](LICENSE.md) 4. pont).

## 5. Közreműködés

Ha a Licencvevő módosítást vagy más hozzájárulást küld be a Jogtulajdonosnak, arra a [`LICENSE.md`](LICENSE.md) 10.
pontja (Közreműködés) vonatkozik.

## 6. Harmadik fél komponensei

A School OS-sel együtt terjesztett harmadik fél komponenseire, a development image fejlesztői függőségeire is, a saját
licencük vonatkozik, a felelősségre és a szavatosságra is ([`LICENSE.md`](LICENSE.md) 8. pont). E licenc nem
korlátozza az ezekben biztosított jogokat.

## 7. Szavatosság és felelősség

7.1. A School OS-t a Jogtulajdonos e licenc alapján díjmentesen, az adott Kiadás állapotában bocsátja rendelkezésre. A
Jogtulajdonos a magyar jog által megengedett legszélesebb körben kizárja a szavatosságot, különösen azért, hogy a
School OS hibátlan, megszakítás nélkül működik, vagy a Licencvevő meghatározott céljára alkalmas.

7.2. A Jogtulajdonos a magyar jog által megengedett legszélesebb körben kizárja a felelősségét a School OS
használatából vagy használhatatlanságából eredő károkért, ide értve a közvetlen és a következményi károkat, az
elmaradt hasznot és az adatvesztést is.

7.3. A 7.1. és a 7.2. pont nem zárja ki és nem korlátozza a felelősséget a szándékosan vagy súlyosan gondatlanul
okozott, valamint az emberi életet, testi épséget vagy egészséget megkárosító szerződésszegésért (Ptk. 6:152. §), és
nem érinti a jogszabály alapján kötelezően fennálló, ki nem zárható felelősséget és szavatosságot.

7.4. A Jogtulajdonos e licenc alapján támogatásra, hibajavításra vagy frissítésre nem köteles.

## 8. A jogok megszűnése

8.1. Ha a Licencvevő e licenc feltételeit megszegi, az e licenc szerinti jogai a jogsértő felhasználásra nem terjednek
ki; a Jogtulajdonos a jogsértés tudomására jutása után írásban felszólíthatja a jogsértés megszüntetésére. Ha a
Licencvevő a jogsértést a felszólítástól számított 30 napon belül nem szünteti meg, e licenc szerinti jogai megszűnnek.

8.2. A jogok megszűnése nem érinti a Licencvevő Saját komponenseire vonatkozó jogait, és azokat a jogokat sem, amelyeket
harmadik személy a Licencvevő Saját komponensére jogszerűen szerzett.

## 9. Irányadó jog és nyelv

E licencre a magyar jog az irányadó ([`LICENSE.md`](LICENSE.md) 12. pont). A licenc nyelve a magyar; az alábbi angol
fordítás tájékoztató jellegű, eltérés vagy értelmezési kérdés esetén a magyar szöveg az irányadó.

---

## English translation

*This is an English translation of the Hungarian text above, for information. In case of any discrepancy or question
of interpretation, the Hungarian text governs (section 9).*

### School OS Development License

| | |
|---|---|
| Identifier | `LicenseRef-School-OS-Development` |
| Version | 1.1 |
| Date | 2026-12-11 |
| Rights holder (licensor) | Frank Tamás |
| Governing law and language | Hungarian |

This licence sets out the terms of the development, testing, integration, CI, demonstration and evaluation use of
School OS. The meaning of the capitalised terms (School OS, Release, Licensed Release, Productive Institutional
Operation, Own Component, Third-party Component) is given in section 7 of [`LICENSE.md`](LICENSE.md); the licence
structure, contributions and the governing law are set out there too, and form part of this licence.

#### 1. Subject and parties

1.1. Under this licence the Rights Holder grants a right to use School OS to any natural or legal person who lawfully
obtains School OS (in particular the public development image) and accepts this licence under section 2 (the
**Licensee**).

1.2. The Licensee may also exercise its rights through its employees, contractors and the developers cooperating with
it, for the Licensee's purposes; the Licensee is responsible for them acting within the limits of this licence.

#### 2. Acceptance

2.1. The text of this licence can be read anonymously, before the development image is downloaded, at the public,
versioned licence location of School OS, and the development image contains it too (`/usr/share/school-os/licenses/`).

2.2. Downloading the development image requires no registration, identification or separate acceptance step; the
download may be anonymous. The Licensee accepts this licence by using School OS: by installing or running it (in CI
too), or by studying or modifying the source. Anyone who does not accept this licence may not use School OS and
deletes the downloaded copy.

2.3. Downloading and accepting this licence give no right to Productive Institutional Operation and do not make any
Release a Licensed Release (section 4.1, section 9 of [`LICENSE.md`](LICENSE.md)).

2.4. School OS has no application-level licence acceptance screen; acceptance does not depend on any technical step.

#### 3. Rights of use

3.1. **Free development use.** The Licensee may use School OS free of charge for development, testing, integration,
continuous integration (CI), demonstration and evaluation, outside Productive Institutional Operation.

3.2. **Unlimited number of instances.** For the purposes under section 3.1 the Licensee may run any number of
development and test instances, on any infrastructure of its own or used by it; to this end it may reproduce and
store School OS (for example on its own machine, in CI operated by itself or by an external provider, in an internal
registry, a mirror or a cache).

3.3. **Closed sharing and external CI.** The Licensee may share School OS, including a modified version, non-publicly
for the purposes under section 3.1: with the persons under section 1.2, with the client and its developers on whose
behalf it develops an Own Component, and with other Licensees in a joint development or integration work. It may also
run and store School OS in CI, build and storage services operated by an external provider. The conditions are that
access is limited to those taking part in the work, the recipients use School OS only under this licence, and the
sharing does not make School OS publicly accessible. Downloading and using the unchanged public development image in
an external CI requires no separate permission or access secret.

3.4. **Commercial development.** The use under section 3.1 may also be commercial: the Licensee may develop, test and
sell external modules and adapters for School OS, also on behalf of its clients.

3.5. **Studying and modifying the source.** The Licensee may study, examine and modify the source of School OS to the
extent necessary for the purposes under sections 3.1–3.4, and may use the modified version for these purposes.

3.6. **Own Component.** This licence does not restrict the independent licensing and distribution of the Licensee's
Own Component: the Licensee may release its Own Component under any licence, publicly or privately, free of charge or
for a fee, provided that it does not contain the proprietary part of School OS. The original rights, licence and
attribution of Apache-2.0 code taken from the templates must be preserved in the Own Component (section 5 of
[`LICENSE.md`](LICENSE.md)).

3.7. **Statutory user rights.** This licence does not restrict the rights that law mandatorily grants to the lawful
user of software (in particular Sections 59 and 60 of the Copyright Act).

#### 4. Restrictions

4.1. **Production use.** This licence does not permit the use of School OS in Productive Institutional Operation. That
requires the School OS Production License ([`LICENSE-PRODUCTION.md`](LICENSE-PRODUCTION.md)), even if the development
image is running.

4.2. **Redistribution.** This licence does not permit the public redistribution of the proprietary part of School OS
or of a modified version of it (for example in a public registry, a public repository or a package downloadable by
anyone), nor its sale or rental to a third party; that requires a separate written permission of the Rights Holder.
Reproduction under section 3.2 and closed sharing under section 3.3 are not public redistribution, and referring to
the official source (for example the public address and digest of the development image) is not restricted by this.

4.3. **Notices.** The Licensee may not remove or alter the copyright and licence notices placed in School OS and in
the third-party components.

4.4. What this licence does not expressly permit is reserved by the Rights Holder (section 4 of
[`LICENSE.md`](LICENSE.md)).

#### 5. Contributions

If the Licensee submits a modification or other contribution to the Rights Holder, section 10 (Contributions) of
[`LICENSE.md`](LICENSE.md) applies to it.

#### 6. Third-party components

The third-party components distributed together with School OS, including the development dependencies of the
development image, are governed by their own licences, including liability and warranty (section 8 of
[`LICENSE.md`](LICENSE.md)). This licence does not restrict the rights granted by them.

#### 7. Warranty and liability

7.1. Under this licence the Rights Holder provides School OS free of charge, in the state of the given Release. To the
widest extent permitted by Hungarian law, the Rights Holder excludes warranty, in particular that School OS is free of
defects, operates without interruption or is fit for a particular purpose of the Licensee.

7.2. To the widest extent permitted by Hungarian law, the Rights Holder excludes liability for damage arising from the
use of or inability to use School OS, including direct and consequential damage, lost profit and data loss.

7.3. Sections 7.1 and 7.2 do not exclude or limit liability for breach of contract caused intentionally or by gross
negligence, or damaging human life, physical integrity or health (Section 6:152 of the Civil Code), and do not affect
liability and warranty that exist mandatorily under the law and cannot be excluded.

7.4. Under this licence the Rights Holder is not obliged to provide support, fixes or updates.

#### 8. Termination of rights

8.1. If the Licensee breaches the terms of this licence, its rights under this licence do not extend to the infringing
use; after becoming aware of the infringement, the Rights Holder may call on the Licensee in writing to end it. If the
Licensee does not end the infringement within 30 days of the notice, its rights under this licence terminate.

8.2. The termination of rights does not affect the Licensee's rights in its Own Components, nor the rights that a
third party has lawfully acquired in the Licensee's Own Component.

#### 9. Governing law and language

This licence is governed by Hungarian law (section 12 of [`LICENSE.md`](LICENSE.md)). The language of the licence is
Hungarian; this English translation is for information, and in case of any discrepancy or question of interpretation,
the Hungarian text governs.
