# Pracovní poznámky k webu

Stav projektu pro navázání v novém vlákně s Claudem. README.md popisuje, jak se web používá. Tenhle soubor říká, kde jsme skončili a co je v plánu. Na web se nepublikuje (je v `exclude` v `_config.yml`).

Naposledy aktualizováno: 28. 11. 2026

## Jak s Claudem začít nové vlákno

Napiš třeba „jdeme na web Skaly“ a připoj, co chceš udělat. Claude si připojí repozitář DanzaMohru/mala-skala, přečte si tenhle soubor a naváže.

Na konci práce řekni „aktualizuj poznámky“ a Claude sem zapíše, co se udělalo a co zbývá.

## Co je hotové

- Web běží na **https://skmalaskala.cz** (od 24. 11. 2026) na GitHub Pages, doména u Wedosu.
- Jednostránkový tmavý web s vlastní grafikou. Sekce: aktuality, tabulka, tým, areál, kontakt. Pruh partnerů nad patičkou, stránka 404.
- Samostatné stránky článků a reportů (`/clanky/nazev-clanku/`) s infoboxem, sestavami a znaky klubů.
- Administrace **Pages CMS** (app.pagescms.org): články a reporty, zápasy, tabulka 7. ligy, soupiska se statistikami, klub a kontakty, partneři. Formuláře nastavuje `.pages.yml`.
- Zápasy jsou v jednom seznamu, web je sám dělí na program a výsledky podle toho, jestli jsou vyplněné góly. Rozpis je zadaný až do jara 2027.
- Na webu jsou čtyři články (reporty Lučany, Harrachov, Hodkovice a zimní MOL Cup) a soupiska s 26 hráči.
- Písma jsou uložená přímo u webu, nestahují se od Googlu.

## Rozpracované a v plánu

- **Fotky hráčů na kartách soupisky.** Po media day týmu, aby měl každý hráč fotku. V soupisce zatím chybí pole pro fotku, bude potřeba ho přidat do `_data/soupiska.json`, `.pages.yml` a šablony.
- **Předání webu někomu z klubu**, kdo bude psát reporty a nahrávat fotky. Proto mají být úpravy co nejjednodušší a všechno běžné se má dát udělat přes formuláře v administraci.

## Pravidla a rozhodnutí

- Klub se na webu jmenuje **Skala** (bez čárky). Reporty se titulují „Skala – Soupeř 2:1“, naše góly první. V tabulce zůstává oficiální název Malá Skála, podle něj se zvýrazní náš řádek.
- Trenéři áčka: Petr Srbek a Heřman Kubín, na webu oba.
- Klub má jen muže A a B, žádnou mládež.
- Vzhled: jednostránkový tmavý web, inspirace Hereford FC. Převzatá je grafika a rozložení, ne obsah.
- Kód se do chatu nevypisuje celý. Claude upravuje soubory přímo v repozitáři.
- Pages CMS ukládá změny rovnou do větve `main` a každá změna v `main` je asi do dvou minut na webu. Před úpravou proto vždy pracovat s aktuální verzí z GitHubu.
- Nemazat soubor `CNAME` ani DNS záznamy u Wedosu, jinak web na doméně přestane fungovat.
