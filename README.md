# Web SK Malá Skála

Web fotbalového klubu SK Malá Skála na adrese **https://skmalaskala.cz**. Běží zdarma na GitHub Pages, obsah se upravuje v administraci **Pages CMS** (app.pagescms.org).

Doména skmalaskala.cz je registrovaná u Wedosu (účet klubu, správce má přístup jako oprávněný uživatel). V DNS jsou 4 A záznamy na adresy GitHub Pages, CNAME `www` na danzamohru.github.io a TXT záznam `_github-pages-challenge-danzamohru` pro ověření domény. Ty záznamy ani soubor `CNAME` v repozitáři nemazat, jinak web na doméně přestane fungovat.

## Jak se web upravuje

Správce obsahu se přihlásí na **app.pagescms.org** (odkazem z pozvánky v e-mailu) a v levém menu vybere:

- **Články a reporty**: nový článek přes tlačítko pro přidání. U reportu vyplň i část **Zápas**. Výsledek a znaky se pak ukážou samy.
- **Zápasy (program a výsledky)**: všechny zápasy áčka v jednom seznamu. Po zápase stačí otevřít zápas a doplnit góly, web ho sám přesune z programu do výsledků. Pořadí v seznamu nevadí.
- **Tabulka 7. ligy**: pořadí a čísla podle fotbal.cz.
- **Hráči**: každý hráč má vlastní položku (jméno, číslo, post, fotka a odpovědi z dotazníku). Nového hráče přidáš tlačítkem pro přidání, odcházejícího smažeš. Na webu se po kliknutí na kartu hráče otevře jeho profil. Fotku nahraj do Fotek hráčů, ideálně na výšku.
- **Statistiky hráčů**: zápasy, minuty, góly a karty v jednom seznamu, hráč se vybírá ze složky Hráči. Nového hráče nejdřív přidej v Hráčích, pak ho tu vyber. Když hráče přejmenuješ, vyber ho tu znovu.
- **Fotogalerie**: jedno album = jedna položka (zápas, akce). Vyplň název a datum a vyber nebo nahraj fotky, klidně víc najednou. První fotka je obálka alba. Fotky před nahráním zmenši na delší stranu kolem 2000 px, jinak se galerie načítá pomalu. Sekce i odkaz v menu se ukážou, jakmile existuje aspoň jedno album.
- **Klub a kontakty**: týmová fotka nad soupiskou, realizační tým, telefony a e-maily, odkazy, vstupné, údaje o areálu pro diváky (cesta vlakem a autobusem, klubovna…) a blok minigolfu. Vstupné a čas otevření klubovny se ukazují i pod kartou příštího domácího zápasu.
- **Partneři a sponzoři**: loga v pruhu nad patičkou na každé stránce. Nové logo nahraj v Médiích do Loga partnerů, u světlého loga zaškrtni Tmavé pozadí.
- **Historie klubu**: text stránky skmalaskala.cz/historie/ (odkaz Historie v menu). Mezititulky přes tlačítko nadpisu, staré fotky jde vložit přímo do textu.

Po uložení se web sám přestaví a změna je vidět asi do dvou minut.

### Týdenní postup po zápase
1. V **Zápasech** otevři odehraný zápas a doplň naše góly a góly soupeře.
2. V **Tabulce** přepiš čísla podle fotbal.cz a seřaď kluby.
3. Ve **Statistikách hráčů** připiš zápasy, minuty, góly a karty a jednou ulož.
4. Napiš **report** v Článcích a reportech.

## Struktura (pro správce webu)

| Soubor nebo složka | Co obsahuje |
|---|---|
| `index.html` | hlavní stránka (šablona) |
| `_layouts/` | šablona stránky, článku a textové stránky (Historie) |
| `_includes/` | menší kousky šablon (karta článku, infobox…) |
| `_posts/` | články, jeden soubor = jeden článek |
| `_hraci/` | hráči, jeden soubor = jeden hráč (profil a odpovědi z dotazníku) |
| `historie.md` | text stránky Historie klubu |
| `_data/` | tabulka, zápasy, statistiky hráčů, klub, partneři (JSON) |
| `assets/` | styly (`styl.css`), skript (`skript.js`) a písma (`fonts/`, uložená u webu, nestahují se od Googlu) |
| `fotky/` | fotky nahrané v administraci |
| `fotky-hracu/` | fotky hráčů do profilů |
| `_galerie/` | alba fotogalerie, jeden soubor = jedno album |
| `galerie/` | fotky nahrané do fotogalerie |
| `znaky/` | znaky klubů |
| `partneri/` | loga partnerů a sponzorů |
| `.pages.yml` | nastavení formulářů v administraci |

Adresu webu (včetně vlastní domény) si web zjistí sám, při přechodu na doménu se v kódu nic měnit nemusí.
