## 3.1 Fejlesztői környezet

### 3.1.1 Felhasznált technológiák

- Backend: [Laravel 8 (PHP)](https://laravel.com/)
- Frontend: [Angular 10.2.4 (TypeScript)](https://angular.io/)
- Authentikáció: [Passport (OAuth2)](https://laravel.com/docs/8.x/passport)
- Adatbázis: SQLite
- CI: [Travis-ci](https://travis-ci.com/)
- Deploy: [Heroku](https://heroku.com/), [GitHub Pages](https://pages.github.com/)
- Verziókövetés: [git](https://git-scm.com/), [GitHub](https://github.com/)
- JavaScript környezet és csomag repository: [Node.js](https://nodejs.org/), [npm](https://www.npmjs.com/)

### 3.1.2 Verziókövetés és deploy

A fejlesztés a ```dev``` branchen történik. Mikor egy funkció készen van, kikerül a ```master```-re. Az itt található állapot van publikálva Herokun és GH-Pages-en.

A ```gh-pages``` branch kizárólag a frontend deploynak van fenntartva. A CI ide publikálja az alkalmazást.

## 3.2 Könyvtárstruktúra

### 3.2.1 Szerveroldal (```backend/```)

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

### 3.2.2 Kliensoldal (```frontend/```)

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