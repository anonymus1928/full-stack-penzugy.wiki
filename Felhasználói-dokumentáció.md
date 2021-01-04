## Tartalomjegyzék

1. [Telepítés/beüzemelés](https://github.com/anonymus1928/full-stack-penzugy/wiki/Felhaszn%C3%A1l%C3%B3i-dokument%C3%A1ci%C3%B3#1-telep%C3%ADt%C3%A9sbe%C3%BCzemel%C3%A9s)
2. [Regisztráció, bejelentkezés](https://github.com/anonymus1928/full-stack-penzugy/wiki/Felhaszn%C3%A1l%C3%B3i-dokument%C3%A1ci%C3%B3#2-regisztr%C3%A1ci%C3%B3-bejelentkez%C3%A9s)
3. [Tranzakciók](https://github.com/anonymus1928/full-stack-penzugy/wiki/Felhaszn%C3%A1l%C3%B3i-dokument%C3%A1ci%C3%B3#3-tranzakci%C3%B3k)
4. [Tranzakciókhoz tartozó kategóriák](https://github.com/anonymus1928/full-stack-penzugy/wiki/Felhaszn%C3%A1l%C3%B3i-dokument%C3%A1ci%C3%B3#4-tranzakci%C3%B3khoz-tartoz%C3%B3-kateg%C3%B3ri%C3%A1k)
5. [Részvények](https://github.com/anonymus1928/full-stack-penzugy/wiki/Felhaszn%C3%A1l%C3%B3i-dokument%C3%A1ci%C3%B3#5-r%C3%A9szv%C3%A9nyek)
6. [Részvénykibocsáltók](https://github.com/anonymus1928/full-stack-penzugy/wiki/Felhaszn%C3%A1l%C3%B3i-dokument%C3%A1ci%C3%B3#6-r%C3%A9szv%C3%A9nykibocs%C3%A1lt%C3%B3k)

## 1. Telepítés/beüzemelés

### 1.1 Lokális telepítés

#### 1.1.1 Szerveroldal

Az adatok tárolása és az adat manipuláció szerveroldalon történik. Alább a **lokális telepítés** menete van részletezve, webszerveren való közzététel esetén lásd: https://laravel.com/docs/8.x/deployment

Előkövetelmények:
- PHP 7.3+ *(BCMath PHP, Ctype PHP, Fileinfo, JSON, Mbstring, OpenSSL, PDO, Tokenizer, XML PHP Extension-ök szükségesek)*
- Composer

**Lépések:**

1. A GitHub repository letöltése (```git clone https://github.com/anonymus1928/full-stack-penzugy.git```)
2. A ```backend``` könyvtárban indítsunk el egy parancssort!
3. Függőségek telepítése Composer-rel (```composer install```)
4. Adatbázis fájl elkészítése (```touch database/database.sqlite```) *[opcionális]*
5. Adatbázis táblák létrehozása (```php artisan migrate:fresh```) *[opcionális]*
6. Passport telepítése (alapértelmezett felhasználó, kulcsok legenerálása) (```php artisan passport:install```) *[opcionális]*
7. Lokális szerver elindítása (```php artisan serve```)

*A 3-4-5 lépések kihagyhatóak, mert a letöltött csomag tartalmazza már ezeket, azonban igény szerint ezek is elvégezhetőek.*

#### 1.1.2 Kliensoldal

Az alkalmazás grafikus kezeléséhez a kliensoldali program szükséges. Webszerveren való beüzemeléshez további információ itt található: https://angular.io/start/start-deployment

Előkövetelmények:
- Node.js
- npm

1. A szerveroldal (```backend/```) mellett megtalálható a kliensoldal (```frontend/```). Utóbbi könyvtárban nyissunk egy parancssort.
2. Függőségek telepítése (```npm install```)
3. A szerveroldali alkalmazás alap elérési útját (```baseURL```) adjuk meg a ```src/enviroments/enviroment.ts``` fájlban. Lokális futtatásnál ez többnyire ```http://localhost:8000/api```. **Fontos, hogy nem hagyható le a végéről az ```/api```!**
4. Futatás a ```ng serve``` paranccsal.

## 2. Regisztráció, bejelentkezés

**Az oldal használatához regisztráció szükséges!**

Regisztrálni a ```https://anonymus1928.github.io/full-stack-penzugy/``` oldalon lehet a **Regisztráció** lapon. Név, email cím és egy szabadon választott jelszó szükséges. A jelszónak minimum 8 karakter hosszúnak kell lennie és tartalmaznia kell kisbetűt, számot, nagybetűt és egy speciális karatert (.,/$#&@ stb...).

Bejelentkezni ugyanitt lehet, a már megadott email címmel és jelszóval.

Regisztráció és bejelentkezést követően a tranzakciók listájára irányít át.

## 3. Tranzakciók

Ezen az oldalon listázódnak ki a rögzített tranzakciók. Új felvitele a jobb alsó sarokban lévő ```+``` jelre kattintva lehetséges.

Egy előugró modális ablakban meg kell adni a tranzakció adatait. A mentés gombra kattintva kerülnek rögzítésre az adatok.

A lista egyik sorára kattintva megjelennek a részletek. Itt lehetőség van bejegyzés törlésére és módosítására. Módosítás esetén a már ismert modális ablak jelenik meg, ahol módosíthatóak a már megadott értékek. A mentés gombra kattintva érvényre lépnek a módosítások.

## 4. Tranzakciókhoz tartozó kategóriák

A kategória listában megjelennek a már rögzített kategóriák. Itt lehetőség van új felvitelére (```+``` gomb), vagy egy létező törlésére, illetve módosítására.

## 5. Részvények

A részvények listában jelennek meg. A jobb alsó sarokban a ```+``` gombra kattintva felvihető új, míg a lista egyik elemére kattintva a szokott módon törölhető, illetve módosítható.

## 6. Részvénykibocsáltók

A szerveren tárolt adatok egy táblázatban jelennek meg. A táblázat fejlécére kattintva az adott oszlop szerint sorbarendezhető, a táblázat feletti szűrővel végezhetünk szűréseket a rekordok között.

Amennyiben egy részvényt nem találunk, az lekérhető az oldal tetején levő ```Szibólum``` mezőbe írva. Fontos megjegyezni, hogy sok részvénykibocsáltó (köztük a magyar részvények is) nem elérhetőek.

A táblázat egy sorára kattintva hasznos információkhoz juthatunk az adott részvénykibocsáltóról. A szürke "kapszulák" a következő adatokat tartalmazzák:
- Cég mely országban vagy bejegyezve
- Ipar és szektor
- Székhely
- Teljes foglalkoztatottságban itt dolgozók száma
- Piaci kapitalizációja és pénznem

Egy rövid leírás is elérhető angolul az adott cég tevékenységéről. A leírás alatt egy részletes grafikonon megtekinthető a cég részvényeinek 30 napos teljesítménye.