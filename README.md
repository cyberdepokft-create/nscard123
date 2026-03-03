# NS Card – webshop adminos verzió

- a publikus menüsorban nincs külön Admin menüpont
- az admin felület közvetlenül az `admin.html` oldalon érhető el
- Netlify-n az `/admin` útvonal is az admin oldalra mutat
- kliensoldali admin belépés:
  - felhasználónév: `NSadmin`
  - jelszó: `123321rewREW!`
- termék CRUD (hozzáadás, szerkesztés, duplikálás, törlés)
- a leírás mező opcionális
- egy termékhez több kép is feltölthető (max. 5)
- a termék első képe fő kép, a többi galériakép
- a publikus terméklista a gyökérben lévő `catalog.json` fájlra is elő van készítve
- a gyökérben lévő `netlify.toml` előre megadja a base (`.`), build parancsot és a publish mappát
- az admin külön 1-klikkes Netlify linket generál, ami a hivatalos `start/deploy` útvonalat nyitja meg `branch=main` (vagy a beállított branch) paraméterrel
- az adminból GitHub API-val frissíthető a `catalog.json`, így a deploy után minden eszköz ugyanazt a kínálatot látja
- GitHub publikáláshoz elegendő a gyökérben lévő egyetlen `catalog.json` fájlt frissíteni
- JSON export / import
- helyi vázlat mentés (`localStorage`) + publikus cache kezelés

## Netlify telepítés előre kitöltött branch-csel

A sima Git-import képernyő a `Branch to deploy` mezőt nem a repó fájljaiból kényszeríti ki. Emiatt ebben a csomagban az admin felület generál egy biztos, előre kitöltött Netlify linket.

Példa a hivatalos Netlify linkre:

`https://app.netlify.com/start/deploy?repository=https://github.com/OWNER/REPO&branch=main&base=.`

Ez a link a Netlify új site létrehozásakor a production branch-et `main`-re állítja.

Megjegyzés: ez a csomag lapos (flat) szerkezetű, minden feltölthető fájl a gyökérben van, nincs szükség almappákra.
