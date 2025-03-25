Akár a fejlesztői környezetet, akár a kitelepített környezetet nézzük, az első indulás után az adatbázis üres, ezért fel kell tölteni:
1. szövegekkel
1. embedding vektorokkal
1. görög szövegekkel
1. görög szótárral
1. képekkel

## Előkészítés
A különböző fájlok betöltése alapvetően vagy a helyi fájlrendszerből, vagy S3 bucketből lehetséges.
Ha S3 bucketet használsz, akkor be kell állítani a megfelelő `.env` változókat.

### Szövegek betöltése
A szövegek (a régi bibliák kivételével) jogvédettek, illetve nem kompatibilisek a mi licenszünkkel, ezért nem lehet őket teljes egészükben a repóban letölthetővé tenni. 
A betöltésre több lehetőség van, mindenesetre valahogyan hozzá kell jutni a betölthető forrásfájlokhoz. Ezt vagy fel kell rakni s3-ba, vagy elérhetővé kell tenni a container számára.
Ha a `TEXT_SOURCE_SZIT` stb.  `.env` változók értéke `s3`, akkor a megadott bucketben lévő `xlsx` mappában keresi az `xlsx` kiterjesztésű fájlokat, pl. `xlsx/SZIT.xlsx`.
A betöltésre az `szentiras:importScripture` artisan parancsot használjuk:

```
php artisan szentiras:importScripture
```

Paraméter nélkül a beállított `TEXT_SOURCE_...` változó értéke alapján tölti le a forrásfájlokat.

Ha helyi fájlt szeretnénk betölteni:
```
php artisan szentiras:importScripture --file=/tmp/SZIT.xlsx
```

Éles környezetben nem biztos, hogy van a szótövezéshez használt `hunspell`, ezért ott a `--no-hunspell` paramétert kellhet használni.

### Embedding vektorok betöltése
Az embedding vektorok előállítása hosszú és költséges folyamat, ezért alapvetően már előállított vektorokkal dolgozunk.
A vektorok betöltése:

```
php artisan szentiras:create-embedding-vectors --source=s3 SZIT
```

Ez betölti a `SZIT` fordításhoz tartozó vektorokat az `s3` bucketből. A vektoroknak a `vectors` mappában kell lenniük, a generált elnevezési konvenció szerint, pl.

`SZIT_MAT_text-embedding-3-large_512.verse.1`

Ha a fejlesztéshez előre generált vektorokra van szükséged, keresd a vezető fejlesztőket (egy S3 accountra lesz szükség, amely olvasási jogot kaphat egy buckethez).

A vektorokat magadnak is előállíthatod, ha lefuttatod például ezt az parancsot:

`php artisan szentiras:create-embedding-vectors --target=filesystem -b MAT,GEN SZIT`

Ez előállítja a vektorokat  a `SZIT` fordításhoz, Máté evangéliumához és a Teremtés könyvéhez, és kiírja a fájlrendszerbe (`storage/app/private/vectors`).

Ezeket utána be tudod tölteni az adatbázisba:

`php artisan szentiras:create-embedding-vectors --source=filesystem -b MAT,GEN SZIT`

### Görög szövegek betöltése

A görög szövegforrás szerencsére public domain, ezért ugyan mérete miatt nem tesszük be a repóba, automatikusan le tudjuk tölteni. A görög szövegkhez is tartoznak vektorok, ezért azok is betölthetők az alábbi paranccsal.

```
php artisan szentiras:import-greek --create-vectors --source=s3
```

Ez a letölti a szövegeket, a szóelemezéseket GitHubról és betölti az adatbázisba, majd letölti az s3-ról a vektorokat és azokat is betölti (a `vectors_greek` mappából, pl `vectors_greek/BMT_REV_text-embedding-3-large_512.22`).
Ezt különböző variációkban lehet használni, ld. `php artisan szentiras:import-greek --help`.

Ez után a Sphinx-et újra kell indexelni: 

```
touch /opt/sphinx/trigger/indexer
```

### Görög szótár betöltése
AI segítségével generáltunk szótárat is, amit nem túl meglepő módon szintén fájlrendszerből vagy s3-ból lehet betölteni.

```
php artisan szentiras:generate-strong-word-translations --source=s3
```

Ez betölti a fordításokat az adatbázisba a `translation` mappából, pl. `translation/4965_claude-3-5-haiku-20241022.json`.

### Illusztrációk betöltése
Ez a legkomplikáltabb sajnos, mert itt a betöltés során fájlokat fog létrehozni a `private` mappában. Ezért előkészítésképpen valahova el kell helyezni az illusztrációkat egy konvenció szerint elnevezve, pl `LUK_02_01.jpg`: ez a Lk 2,1-hez tartozó illusztráció. A jó hír, hogy ez lehet s3 mappában is, ekkor pl. a`s3:LUK_02_01.jpg` fájlnevet kell megadni majd, és a bucketben a `media` mappába elhelyezni a fájlt (a `media` alatt lehetnek külön mappák, akkor az a fájlnév elé kerül, pl. `s3:SweetPublishing/LUK_02_01.jpg`).

Először létre kell hozni a média típusához tartozó rekordot:

`php artisan szentiras:media create --type="SweetPublishing -- https://unfoldingword.org/sweet-publishing/ -- CC BY-SA 3.0"`

Majd ez után be lehet tölteni a fájlokat egyesével:

`php artisan szentiras:media create --file=s3:LUK_02_01.jpg --type=SweetPublishing`

Mivel sok fájl lehet, ezért ha nem egyesével szeretnél betölteni, sajnos kell rá egy scriptet írni/generálni. Pl. összeszeded a fájlokat a gépeden, átnevezed a konvenciónak megfelelően, majd:

```
ls /tmp/my-media | awk '{print "php artisan szentiras:media create --file=s3:" $0 " --type=SweetPublishing"}' > upload-script.sh
```

Ez után

```
sh upload-script.sh
```

A `szentiras:media` parancs segítségével változtatni is lehet (törölni, cserélni, átmozgatni, ld. `php artisan szentiras:media --help`).

Itt egy példa átnevező scriptre:

```bash
#!/bin/bash

# Declare an associative array for your mappings
declare -A mapping=(
    ["03_Le"]="LEV"
    ["04_Nu"]="NUM"
    ["05_De"]="DEU"
    ["06_Jo"]="JOS"
    ["07_Ju"]="JDG"
    ["08_Ru"]="RUT"
    ["09_1Sa"]="1SA"
    ["10_2Sa"]="2SA"
    ["11_1Ki"]="1KI"
    ["12_2Ki"]="2KI"
    ["13_1Ch"]="1CH"
    ["14_2Ch"]="2CH"
    ["15_Ezr"]="EZR"
    ["16_Ne"]="NEH"
    ["17_Es"]="EST"
    ["18_Jb"]="JOB"
    ["19_Ps"]="PSA"
    ["23_Is"]="ISA"
    ["24_Jer"]="JER"
    ["26_Eze"]="EZK"
    ["27_Da"]="DAN"
    ["32_Jon"]="JON"
    ["40_Mt"]="MAT"
    ["41_Mk"]="MRK"
    ["42_Lk"]="LUK"
    ["43_Jn"]="JHN"
    ["44_Ac"]="ACT"
    ["54_1Ti"]="1TI"
    ["55_2Ti"]="2TI"
    ["56_Tit"]="TIT"
    ["59_Ja"]="JAS"
    ["62_1Jn"]="1JN"
    ["66_Re"]="REV"
)

# Loop through all files in the current directory
for file in *.jpg; do
    # Extract the prefix (e.g., "03_Le") from the filename
    prefix=$(echo "$file" | cut -d'_' -f1-2)

    # Check if the prefix exists in the mapping
    if [[ -n "${mapping[$prefix]}" ]]; then
        # Create the new name
        new_name="${mapping[$prefix]}_$(echo "$file" | cut -d'_' -f3- )"

        # Rename the file
        mv "$file" "$new_name"
        echo "Renamed $file to $new_name"
    else
        echo "No mapping found for $file"
    fi
done
```