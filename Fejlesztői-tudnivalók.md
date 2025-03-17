# Fejlesztőkörnyezet telepítése

Docker Compose alapú fejlesztői környezet van, ennek a telepítése itt:
https://github.com/szentjozsefhackathon/szentiras.hu/tree/master/docker

### Javasolt IDE
- [VS Code](https://code.visualstudio.com/) Miután elindultak a containerek, VS Code-ban **Dev Containers: Attach to Running Container...**
- [PhpStorm vagy IntelliJ Ultimate](http://www.jetbrains.com)

### Fejlesztési folyamat
- a master branch-re csak maintainerek commitolnak közvetlenül
- feature branch-eken dolgozunk
- a production branch az éles környezet

Vannak alapszintű unit és integrációs tesztek, ezek futtatása
```
php artisan test
```
Ha változott az adatbázis séma, akkor előtte le kell futtatni:
```
php artisan migrate:refresh --seed --env=testing
```
- fontos, hogy az adatbázisséma minden módosítása migration legyen
- a data seederben csak az integrációs tesztek adatai vannak, a sémaváltozással összefüggő default adatbetöltés, legacy migráció stb. helye a migrationökben van hiszen azok az adatok abszolút függenek az aktuális sémaverziótól.
- a migrationökben a `down` rész csak korlátozottan használható, hiszen az adatok mentéséről kéne gondoskodni benne, illetve minden egyes `up`-ban az adatok visszatöltéséről. Ez koncepcionálisan nem igazán jó, ezért a `down` lehet destruktív. 
- van statikus kódelemzés, 
```
./vendor/bin/phpstan analyse --memory-limit=1G
```
- Code conventions, practices
  - [PSR-1](http://www.php-fig.org/psr/psr-1/) és [PSR-2](http://www.php-fig.org/psr/psr-2/)
  - dependency injection (a tesztelés segítésére)
  - Angol kód, kommentek, commit üzenetek
    - angol nyelven csinálunk mindent, aminek köze van a kódhoz, erre volt már szükség pl. amikor az egyik library-be bug reportot küldtünk és a kijavításhoz a fejlesztőnek rá kellett nézni a mi kódunkra
    - a különböző AI coding eszközök is sokkal hatékonyabbak így (bár néha a saját kódunkat ajánlják, aztán aggódnak a licensz miatt :)) 