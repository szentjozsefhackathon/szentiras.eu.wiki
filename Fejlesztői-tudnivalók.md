# Fejlesztőkörnyezet telepítése

- Apache-Mysql-Php telepítése. (Minimum PHP 5.4, php5-gd és php5-mcrypt könyvtárakkal.)
 - Linux esetén információk: [LAMP](https://help.ubuntu.com/community/ApacheMySQLPHP), [php5-gd](http://www.cyberciti.biz/faq/ubuntu-linux-install-or-add-php-gd-support-to-apache/), php5-[mcrypt](http://php.net/manual/en/mcrypt.installation.php).
 - Windows esetén ajánlott: [xampp](https://www.apachefriends.org/hu/index.html).
- [Git telepítése](http://git-scm.com/book/en/Getting-Started-Installing-Git) és [beállítása](http://git-scm.com/book/en/Getting-Started-First-Time-Git-Setup). (Windows: [git for windows](https://git-for-windows.github.io/))
 - Majd a fájlok másolása: `clone https://github.com/borazslo/szentiras.hu.git /var/www/szentiras.hu`
 - A tulajdonos átállítása saját névre: `chown _username_ -R /var/www/szentiras.hu/`
 - [Laravel loghoz hozzáférés engedélyezéséhez:](http://stackoverflow.com/a/23207524/2379355) `chgrp -R www-data app/storage`
- Apache-ban [új virtuális host létrehozása és engedélyezése](https://help.ubuntu.com/12.04/serverguide/httpd.html) 
(a DoumentRoot legyen `/var/www/szentiras.hu/public` ) + a2enmod rewrite
 - valamint beállítani, hogy az új site http címére a virtuális szerver válaszoljon (pl. a `hosts` file-ba egy `127.0.0.1     dev.szentiras.hu` sor)
- [npm](http://nodejs.org/) telepítése: `sudo apt-get install npm`
- [composer](https://getcomposer.org) telepítése
- Opcionális (a teljes működéshez szükséges, de már ezek nélkül is lehet fejelszteni):
 - [sphinx](http://sphinxsearch.com/) keresőmotor telepítése. E nélkül nem működik a keresés.
 - [redis](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-redis) (cache) telepítése.
 - [hunspell](http://hunspell.sourceforge.net/) telepítése magyar szótárral: `sudo apt-get install hunspell-hu`.

### Javasolt IDE
- [NetBeans](https://netbeans.org/)
    - https://netbeans.org/kb/docs/php/configure-php-environment-ubuntu.html
- [InelliJ](http://www.jetbrains.com/idea/)
    - sajnos az Ultimate Edition érdemes csak

# Telepítés
- adatbázis létrehozása: `mysqladmin -u root -p create bible`
- tesztadatbázis/séma importálása: `mysql -u root -p bible < /var/www/szentiras.hu/tmp/database.sql`
- biztosabb, ha [lértrehozunk külön mysql felhasználót is](https://help.ubuntu.com/community/ApacheMySQLPHP#line-292)
- [enviroment változók](https://help.ubuntu.com/community/EnvironmentVariables) beállítása (`MYSQL_SZENTIRAS_USER`, `MYSQL_SZENTIRAS_PASSWORD`, `SZENTIRAS_WEBAPP_ENVIRONMENT`=dev/staging/production)
- függőségek telepítése (composer) és az adatbázis frissítése (artisan migrate): `install.sh`
```
node_modules/.bin/bower --config.interactive=false install
node_modules/.bin/grunt
php composer.phar install
php artisan migrate --env=$SZENTIRAS_WEBAPP_ENVIRONMENT
```
- Adatbázis feltöltése fordításokkal / versekkel helyi fájlból:
   `php artisan szentiras:updateTexts {fordítás rövidítése} --file="{szövegforrás xls/xlsx/xlsm fájl elérési útja}"  --nohunspell`
  
  vagy közvetlenül a központi dropbox fájlból (pontos url-ért keress meg): `php artisan szentiras:updateTexts {fordítás rövidítése} --url="{szövegforrás xls/xlsx/xlsm fájl dropbox elérhetősége}?raw=1"  --nohunspell`

# Néhány vegyes gondolat
- continuous deployment van, azaz:
    - push után a travis-mc.org/borazslo/szentiras.hu
        - letölti a függőségeket
        - létrehozza az adatbázist
        - lefuttatja a séma manipuláló migrationöket és a data seedert (ami a tesztadatokat tölti be)
        - lefuttatja a teszteket
        - sikeres tesztek esetén felpusholja a staging environmentbe az aktuális állapotot
    - a master branch kerül ki a staging környezetbe (staging.szentiras.hu) automatikusan
    - a production branch kerül ki az élesbe
    - a production branchet normál esetben a master után pull requesttel húzzuk. A pull requestet a travis lefordítja, leteszteli, és ha zöld, akkor a pull request merge-ölése után megint travis, és az feltolja élesbe
    - van egy git hook, ami push után
        - leállítja a webkiszolgálót
        - átáll az új kódra
        - letölti a függőségeket
        - lefuttatja a migrationöket (a seedert nem, hiszen azok csak az integrációs tesztek adatai)
        - elindítja a webkiszolgálót
- fontos, hogy az adatbázisséma minden módosítása migration legyen
    - feltöltés előtt tesztelni kell, ehhez --env=testing beállításnál használható a migration:refresh (ami az összes saját táblát eldobja és újrahúzza)
    - a data seederben csak az integrációs tesztek adatai vannak, a sémaváltozással összefüggő default adatbetöltés, legacy migráció stb. helye a migrationökben van (bármit is mond a laravelbook.com meg mások), hiszen azok az adatok abszolút függenek az aktuális sémaverziótól.
- A tesztelésről
    - a célunk, hogy minél többen kapcsolódjanak be a fejlesztésbe
    - egy ilyen open source projektnél különösen fontos, hogy sok automatizált teszt legyen
        - unit testek: live függőségek nélkül, minden service-t (adatbázis, mailer, dropbox etc.) mockolva
        - integrációs tesztek: előre vagy a teszt közben bekonfigurált teszt-service-ekkel
        - funkcionális tesztek: Selenium
- Code review
    - fontos, hogy jó minőségű kód kerüljön be, [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself), [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)), [KISS](https://en.wikipedia.org/wiki/KISS_principle)
- Code conventions, practices
    - [PSR-1](http://www.php-fig.org/psr/psr-1/) és [PSR-2](http://www.php-fig.org/psr/psr-2/)
    - dependency injection (a tesztelés segítésére)
- Angol kód, kommentek, commit üzenetek
    - angol nyelven csinálunk mindent, aminek köze van a kódhoz, erre volt már szükség pl. amikor az egyik library-be bug reportot küldtünk és a kijavításhoz a fejlesztőnek rá kellett nézni a mi kódunkra