# MHD Pexeso

Autor: Adam Bárta

## 1. Herní logika

- Hráč má na začátku na ploše 12 neotočených karet
- Snaží se otáčet karty a nalézt dvojce za co nejméně pokusů.
  - Kartu lze otočit kliknutím.
  - Po otočení druhé karty bude zkontrolováno, jestli je karta stejná. V tomto případě zůstane otočená, jinak se otočí automaticky zpět.
  - Skóre *Počet pokusů* počítá, kolik dvojic již uživatel zkusil otočit.
  - Jakmile otočí všechny vyjede karta, zobrazující aktuální skóre.
  - Pokud chce hrát znovu, lze stisknout tlačítko *reset*, které otočí všechny karty zpět a zamíchá je.
- Po stisknutí tlačítka *Jak hrát* se objeví karta s postupem.

## 2. Uživatelské rozhraní

- Desktop: Navbar přes celou délku, tlačítka vedle sebe, kartičky 3x4
- Mobil: Navbar - menu, tlačítka pod sebou, kartičky 6x2

### Wireframe

![Wireframe desktop](./img/wireframe.jpg)

## 3. Assets

| Soubor | Co to je | Zdroj |
|---|---|---|
| `./img/Karticky/52t.png` | Karta pexesa | https://www.dpp.cz/spolecnost/o-spolecnosti/vozovy-park/tramvaje/skoda-52t |
| `./img/Karticky/KT8.png` | Karta pexesa | https://pid.cz/v-praze-jezdi-prvni-tramvaj-v-novem-kabatu-prazske-integrovane-dopravy/ |
| `./img/Karticky/NB18.png` | Karta pexesa | https://www.dpp.cz/vozovy-park/autobusy-a-elektrobusy/sor-nb18 |
| `./img/Karticky/RegioFox.png` | Karta pexesa | Vlastní Foto |
| `./img/Karticky/RegioPanter.png` | Karta pexesa | Vlastní Foto |
| `./img/Karticky/Trollino24.png` | Karta pexesa | https://www.dpp.cz/vozovy-park/trolejbusy/skoda-solaris-24m |
| `./img/Karticky/zakryteLogoPexeso2.png` | Spodní strana karty pexesa | Vlastní grafika |
| `./img/Logo2(orez).png` | Logo webu | Vlastní grafika|


## 4. Zdroje

- https://www.w3schools.com/html/html_favicon.asp
- https://www.youtube.com/watch?v=BhtLMe2AQnk
- https://www.youtube.com/watch?v=xKOyDDuQSVY&list=LL&index=13
- https://www.w3schools.com/js/js_random.asp
- https://www.geeksforgeeks.org/javascript/javascript-set-an-image-source-dynamically-using-js/
- **Gemini** (automatický model) - nápověda o logických chybách programu, nápověda ohledně nastavování kartiček: `mista[cislo].src = lokace;`
