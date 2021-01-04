## 1.1 Rövid leírás

Ez az alkalmazás az ELTE IK Full-Stack Webprogramozás tárgyára készült beadandó.

Az alkalmazáson segítségével a regisztrált felhasználó nyomon tudja követni pénzügyi helyzetét (költések, bevételek). A jobb átláthatóság érdekében egyedi kategóriákat lehet létrehozni. Mindegyik tranzakcióhoz tetszőleges számú kategória tartozhat.

A portál másik fő funkciója, hogy számon tudja tartani befektetési portfólióját. Mindezek mellett hasznos információkhoz juthat befektetési lehetőségekről (társaság rövid leírása, 30 napnyi visszamenőleges adat a részvények árairól). Technikai akadályok miatt az adatok nem frissek. 1-2 napos csúszásra kell számítani (külső API korlátok miatt).

A részvények mellett az alkalmazásban tárolhatóak befektetési jegyek is.

A portál használatához felhasználói fiókkal kell rendelkezni.

## 1.2 Funkciók

- Felhasználó hitelesítése (Regisztráció, Bejelentkezés, Kijelentkezés)
- Tranzakciólista lekérése
- Tranzakció létrehozása, módosítása és törlése
- Kategória létrehozása, módosítása és törlése
- Tranzakciók kategóriákba rendezése
- Befektetések számontatása (létrehozás, módosítás, törlés)
- Befektetés aktuális értékének kijelzése
- Információszerzés egy befektetésről

## 1.3 Use-Case Model

![](https://github.com/anonymus1928/full-stack-penzugy/blob/master/man/use_case_v1.png)

## 1.4 Szerepkörök

Nincsenek kitűntetett felhasználók. Alapértelmezetten csak felhasználó van, de ez kiegészül vendéggel (anonymous user). Utóbbi csak regisztrálni tud.

## 1.5 Szakterületi fogalomjegyzék

- **transaction (tranzakció):** Névvel, leírással és dátummal rendelkező bejegyzés, mely pénzmozgást rögzít (utóbbi lehet negatív vagy pozitív).
- **category (kategória):** Névvel és leírással rendelkező "cimke", tranzakciókhoz adható a könnyebb beazonosíthatóság végett.
- **investment (befektetés[i részvény]):** Egy részvénykibocsáltótól megvásárolt értékpapír, mely tulajdonjogot testesít meg az adott részvénytársaságban (korlátozott tulajdonosi jogkörrel). Rendelkezik vételi árral, mennyiséggel, dátummal és a részvénykibocsáltó információival.
- **share (részvény [kibocsáltó]):** Az a részvénytársaság, mely részvényt adott ki. Rendelkezik szimbólummal, névvel, leírással, melyik tőzsdén jegyezték be, mely pénznemben folyik a kereskedelme, mely államhoz tartozik, mely iparban és szektorban tevékenykedik, hol van a székhelye, a főállású dolgozóinak a száma és a piaci kapitalizációjával. Ezek mellett lekérhetőek az utóbbi 30 nap kereskedelmének statisztikai adatai.
- **symbol (szimbólum):** A részvénykibocsáltó egyedi azonosítója, mely alapján a tőzsdén azonosítható.
- **piaci kapitalizáció:** A részvénykibocsáltó elméleti teljes piaci értéke. Az összes kiadott részvény szorozva az aktuális árfolyammal.