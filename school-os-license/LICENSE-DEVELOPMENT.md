# School OS Development License

| | |
|---|---|
| Azonosító | `LicenseRef-School-OS-Development` |
| Verzió | 1.0 |
| Dátum | 2026-12-10 |
| Jogtulajdonos (licencadó) | Frank Tamás |
| Irányadó jog és nyelv | magyar |

Ez a licenc a School OS fejlesztési, tesztelési, integrációs, CI-, demonstrációs és értékelési felhasználásának
feltételeit határozza meg. A nagy kezdőbetűs fogalmak (School OS, Kiadás, Éles intézményi működés, Saját komponens,
Harmadik fél komponense) jelentését a [`LICENSE.md`](LICENSE.md) 7. pontja adja; a licencstruktúra, a közreműködés és
az irányadó jog ugyanott áll, és e licenc része.

## 1. A licenc tárgya és felei

1.1. A Jogtulajdonos e licenc alapján felhasználási jogot ad a School OS-re bármely természetes vagy jogi személynek,
aki a School OS-t (különösen a development image-et) jogszerűen megszerzi, és e licencet elfogadja (a továbbiakban:
**Licencvevő**).

1.2. A Licencvevő a jogait a munkavállalói, megbízottai és a vele együttműködő fejlesztők útján is gyakorolhatja, a
Licencvevő céljaira; azért, hogy ők e licenc keretei között járjanak el, a Licencvevő felel.

## 2. Elfogadás

2.1. A Licencvevő e licencet a School OS (a development image, a forrás vagy bármely Kiadás) letöltésével vagy
használatával fogadja el. Aki e licencet nem fogadja el, a School OS-t e licenc alapján nem töltheti le és nem
használhatja.

2.2. A School OS-ben nincs alkalmazásszintű licencelfogadó képernyő; az elfogadás nem függ technikai lépéstől.

## 3. Felhasználási jogok

3.1. **Díjmentes fejlesztési használat.** A Licencvevő a School OS-t díjmentesen használhatja fejlesztésre,
tesztelésre, integrációra, folyamatos integrációra (CI), demonstrációra és értékelésre, Éles intézményi működésen
kívül.

3.2. **Korlátlan példányszám.** A Licencvevő a 3.1. pont szerinti célokra korlátlan számú fejlesztői és tesztpéldányt
futtathat, bármely infrastruktúrán; ehhez a School OS-t többszörözheti és tárolhatja (például saját gépen, saját
CI-ben, belső registryben vagy gyorsítótárban).

3.3. **Kereskedelmi célú fejlesztés.** A 3.1. pont szerinti használat kereskedelmi célú is lehet: a Licencvevő külső
modult és adaptert fejleszthet, tesztelhet és értékesíthet a School OS-hez, ügyfele megbízásából is.

3.4. **Forrásmegismerés és módosítás.** A Licencvevő a School OS forrását a 3.1–3.3. pont szerinti célokhoz szükséges
mértékben megismerheti, tanulmányozhatja és módosíthatja, és a módosított változatot e célokra használhatja.

3.5. **Saját komponens.** E licenc nem korlátozza a Licencvevő Saját komponensének önálló licencelését és
terjesztését: a Licencvevő a Saját komponensét tetszőleges licenccel, nyilvánosan vagy zártan, díjmentesen vagy
díjazás ellenében kiadhatja, ha az nem tartalmazza a School OS proprietary részét. A sablonokból átvett Apache-2.0 kód
eredeti jogait, licencét és attribúcióját a Saját komponensben is meg kell őrizni ([`LICENSE.md`](LICENSE.md) 5. pont).

3.6. **Jogszabályi felhasználói jogok.** E licenc nem korlátozza azokat a jogokat, amelyeket jogszabály a szoftver
jogszerű felhasználójának kötelezően biztosít (különösen az Szjt. 59. és 60. §-a).

## 4. Korlátozások

4.1. **Éles használat.** E licenc nem ad engedélyt a School OS Éles intézményi működésben való használatára. Ehhez a
School OS Production License szükséges ([`LICENSE-PRODUCTION.md`](LICENSE-PRODUCTION.md)), akkor is, ha a development
image fut.

4.2. **Újraterjesztés.** E licenc nem ad engedélyt a School OS proprietary részének, vagy annak módosított
változatának nyilvános újraterjesztésére (például nyilvános registryben, nyilvános repóban vagy letölthető csomagban),
sem harmadik személy részére történő értékesítésére vagy bérbeadására; ehhez a Jogtulajdonos írásbeli külön engedélye
szükséges. A 3.2. pont szerinti belső többszörözést és a hivatalos forrásra (például a development image nyilvános
címére és digestjére) való hivatkozást ez nem korlátozza.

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

E licencre a magyar jog az irányadó ([`LICENSE.md`](LICENSE.md) 12. pont). A licenc nyelve a magyar; más nyelvű
változattal való eltérés esetén a magyar szöveg az irányadó.
