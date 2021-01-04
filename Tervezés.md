## 2.1 Fejlesztői környezet

- Backend: Laravel 8 (PHP)
- Authentikáció: Passport (OAuth2)
- Adatbázis: SQLite
- CI: Travis-ci
- Deploy: Heroku és GitHub Pages
- Frontend: Angular (TypeScript)

## 2.2 Adatbázis

![](https://github.com/anonymus1928/full-stack-penzugy/blob/master/man/fullstack_penzugy_v3.png)

## 2.3.1 Könyvtárstruktúra (backend)

A backend igazodik az MVC architektúrához. Ez a könyvtárstruktúrán is látható.

- *Model:* ```app/Models/```
- *Controller:* ```app/Http/Controllers/```
- *Middleware:* ```app/Http/Middleware/```

----

- *Migration:* ```database/migrations/```
- *Factory:* ```database/factories/```
- *Seeder:* ```database/seeders```

----

- *Privát és publikus kulcsok:* ```storage/```
- *Config:* ```config/```
- *Teszt esetek:* ```tests/Feature```

## 2.3.2 Könyvtárstruktúra (frontend)

Minden forrásfájl az ```src``` könyvtárban található. Ezen belül a következők szerepelnek:

- *Környezeti változók:* ```enviroment/```
- *A programkönyvtár:* ```app/```

----

- *Autentikáció:* ```auth/```
- *Komponenskönyvtárak:*
  - *Kategória:* ```categories/```
  - *Befektetések:* ```investments/```
  - *Menü:* ```menu/```
  - *Nem található oldal (404):* ```pagenotfound/```
  - *Részvények:* ```shares/```
  - *Tranzakciók:* ```transactions/```
- *Core modul:* ```core/```
  - *Autorizációt ellenőrző script:* ```guards/```
  - *Komponens modelek:* ```interfaces/```
  - *Jelszó validátor (egyedi):* ```validators/```

## 2.4 Végpontok

### 2.4.1 API végpontok

Minden esetben a kommunikáció JSON formátumban történik. A kérésnek a táblázat utolsó sorában lévő kulcsokat kell tartalmaznia, a ```?```-el jelöltek opcionálisak.

Az ```/api/register``` és ```/api/login``` végpontok kivételével mindenhol kötelező a hitelesítés (Authentication: Bearer \<api-token\>)

A válasz minen esetben tartalmaz egy ```status``` kulcsot, melynek értéke sikeres lefutás esetén _OK_, hiba esetén _error_.

Amennyiben valamilyen hiba történt, a válaszban kapunk egy ```error``` kulcsot, melynek értéke egy tömb. A tömb elemei hibaüzenetek.

#### Authentikáció

Metódus | Végpont | Funkció | Paraméterek (JSON kulcsok) | Válasz
------- | ------- | ------- | -------------------------- | ------
```POST``` | ```/api/register``` | Regisztráció                  | name, email, password | ...
```POST``` | ```/api/login```    | Bejelentkezés                 | email, password       | ...
```POST``` | ```/api/logout```   | Kijelentkezés (token törlése) | -                     | ...
```GET```  | ```/api/info```     | Aktuális felhasználó          | -                     | ...

#### Kategória

Metódus | Végpont | Funkció | Paraméterek (JSON kulcsok) | Válasz
------- | ------- | ------- | -------------------------- | ------
```GET```    | ```/api/categories```       | Összes kategória       | -                   | ...
```GET```    | ```/api/categories/{id}```  | Egy kategória lekérése | -                   | ...
```POST```   | ```/api/categories```       | Új kategória           | name, description?  | ...
```PATCH```  | ```/api/categories/{id}```  | Kategória módosítása   | name?, description? | ...
```DELETE``` | ```/api/categories/{id?}``` | Kategória törlése      | [id nélkül összes]  | ...

#### Tranzakció

Metódus | Végpont | Funkció | Paraméterek (JSON kulcsok) | Válasz
------- | ------- | ------- | -------------------------- | ------
```GET```    | ```/api/transactions```                      | Tranzakciók lekérése  | -                                          | ...
```GET```    | ```/api/transactions/{id}```                 | Tranzakció lekérése   | -                                          | ...
```POST```   | ```/api/transactions```                      | Új tranzakció         | amount, due, description?, categories[]?   | ...
```PATCH```  | ```/api/transactions/{id}```                 | Tranzakció módosítása | amount?, due?, description?, categories[]? | ...
```DELETE``` | ```/api/transactions/{id}```                 | Tranzakció törlése    | -                                          | ...
```POST```   | ```/api/transactions/{id}/categories/{ct}``` | Kat. tranz-hoz rendel | -                                          | ...
```DELETE``` | ```/api/transactions/{id}/categories/{ct}``` | Kat. tranz-hoz töröl  | -                                          | ...

#### Befektetési részvények

Metódus | Végpont | Funkció | Paraméterek (JSON kulcsok) | Válasz
------- | ------- | ------- | -------------------------- | ------
```GET```    | ```/api/investments```          | Összes befektetés lekérése | -                           | ...
```GET```    | ```/api/investments/{id}```     | Befektetés lekérése        | -                           | ...
```GET```    | ```/api/investments/{symbol}``` | Egy termék részvényei      | -                           | ...
```POST```   | ```/api/investments```          | Új befektetés              | symbol, price, amount, date | ...
```PATCH```  | ```/api/investments/{id}```     | Befektetés módosítása      | ?price, ?amount, ?date      | ...
```DELETE``` | ```/api/investments/{id?}```    | Befektetés törlése         |                             | ...

#### Tárolt részvények (termékek)

Metódus | Végpont | Funkció | Paraméterek (JSON kulcsok) | Válasz
------- | ------- | ------- | -------------------------- | ------
```GET``` | ```/api/shares```          | Összes tárolt termék           | - | ...
```GET``` | ```/api/shares/{symbol}``` | Egy termék lekérése            | - | ...
```PUT``` | ```/api/shares/{symbol}``` | Egy termék frissítése (online) | - | ...


### 2.4.2 WEB végpontok

Végpont | Funkció
------- | -------
```/```                | Bejelentkezési oldal, ha be van jelentkezve, átirányítja a ```/transactions``` oldalra.
```/transactions```    | A tárolt tranzakciók listája. Itt lehetőség van ezek módosítására és új rögzítésére.
```/categories```      | A tárolt kategóriák listája. Itt lehetőség van ezek módosítására és új rögzítésére.
```/investments```     | A tárolt befektetési részvények listája. Itt lehetőség van ezek módosítására és új rögzítésére.
```/shares```          | A szerveren tárolt részvénykibocsátók listája. Itt lehetőség van új lekérésére, mely nem szerepel a listában.
```/shares/{symbol}``` | A szerveren tárolt részvénykibocsátók között keres, azok szimbóluma alapján.
```/404```             | Minden hibás kérés ide irányítódik át.

### 2.4.3 A ```/api/investments``` (POST) api végpont bemutatása

Talán ez a végpont a legérdekesebb. A végpontra küldött POST kéréssel a body-ban küldött adatokkal egy új befektetési részvény rögzítését tudjuk elérni.

A body-nak tartalmaznia kell a következő adatokat: vételi ár (```price```), vételi mennyiség (```amount```), dátum (```date```) és a részvénykibocsáltó szimbólumát (```symbol```).

Az adatok mindenek előtt validáción esnek át (mindegyik kötelező, illetve az elsőnek egész, míg a másodiknak egész vagy törtszámnak kell lennie. A dátumnak dátumformátum szükséges.) Sikertelen validáció esetén 422-es kódú hibaüzenettel tér vissza.

Sikeres validáció esetén a szimbólum alapján felkutatja a részvénykibocsáltót. Amennyiben még nincs lokálisan eltárolva, API-n keresztül az AlphaVantage-től lekéri azt. Amennyiben egy napnál régebbi a tárolt verzió frissíti. Két hiba fordulhat elő itt. Amennyiben hibás vagy nem létező (sok részvényt nem ismert, pl.: magyarokat sem sajnos...) a megadott szimbólum 404-es hibával tér vissza. Ha az AlphaVantage API elérte valamelyik limitét (5 kérés percenként, 500 kérés naponta az ingyenes verzió), akkor 429-es hibával tér vissza.

Amennyiben nincs hiba, elkészíti a rekordot és tárolja azt. 201-es kóddal tér vissza, a válasz ```status```-a OK, emellett a ```investment``` kulcs alatt visszaküldi az újonnan létrehozott rekordot.