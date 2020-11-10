## 2.1 Fejlesztői környezet

- Backend: Laravel 8 (PHP)
- Authentikáció: Passport (OAuth2)
- Adatbázis: SQLite
- CI: Travis-ci
- Deploy: Heroku

## 2.2 Adatbázis

![](https://github.com/anonymus1928/full-stack-penzugy/blob/master/man/fullstack_penzugy_v2.png)

## 2.3 Könyvtárstruktúra (backend)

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


### 2.2.2 WEB végpontok