Hogy ne kelljen container registry-t, illetve pull költséget fizetni, .tar.gz formátumban buildelhető a prod image:

```
sh build-prod-image.sh
```

Ezt föl kell másolni a szerverre, ott `gunzip -c szeu-prod.tar.gz | docker load`.

Föl kell másolni a szerverre a `deploy` és a `docker` mappát, a `docker-compose.prod.yml` fájlt és a `env.prod.dist` fájlt.
A `docker-compose.prod.yml`-t le kell másolni `docker-compose.yml` néven és átírni a host nevet benne. 
A `.env.prod.dist` fájlt le kell másolni és beállítani a production azonosítókat (a DB password pl. legyen valami random), az APP_KEY-t le kell generálni (ld. comment) stb.

Egy pár jogosultságot (a szervertől/deployment módjától függően) be kellhet állítani (hogy az .env fájlt ne olvashassa senki, a sphinx pedig tudja futtatni a scripteket).

```
chmod 600 .env.prod
chmod o+x sphinx/reindex.sh
chmod o+x sphinx/start.sh
```

*A Letsencrypt eleinte maradjon staging, amíg nem jó minden, utána ki lehet kommentezni azt a sort és újraindítani containert, különben 2 napra letilt.*

Ha minden jónak tűnik, akkor el lehet indítani:

```
docker compose --env-file .env.prod up -d
```

Ezek után pedig jöhet az adatok betöltése,

```
docker compose --env-file .env.prod exec -u www-data app bash
```

Ha esetleg újra kell indexelni a sphinx-et, akkor a containeren belül ezt kell mondani:

```
touch /opt/sphinx/trigger/indexer
```

(Ennek a fájlnak a jelenléte triggereli az indexert.)

### Tűzfal probléma

Az `ufw` nagyon jó, csakhogy a docker simán kinyitja a portot akkor is, ha az ufw letiltja... Ha csak pl. SSH tunnelen keresztül akarsz elérni egy container portot, akkor "127.0.0.1:5432:5432" pl., amit a compose ports szekciójába beírhatsz.


