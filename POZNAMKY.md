# Pracovní poznámky k webu

Stav projektu pro navázání v novém vlákně s Claudem. README.md popisuje, jak se web používá. Tenhle soubor říká, kde jsme skončili a co je v plánu. Na web se nepublikuje (je v `exclude` v `_config.yml`).

Naposledy aktualizováno: 15. 12. 2026

## Jak s Claudem začít nové vlákno

Napiš třeba „jdeme na web Skaly“ a připoj, co chceš udělat. Claude si připojí repozitář DanzaMohru/mala-skala, přečte si tenhle soubor a naváže.

Na konci práce řekni „aktualizuj poznámky“ a Claude sem zapíše, co se udělalo a co zbývá.

## Co je hotové

- Web běží na **https://skmalaskala.cz** (od 24. 11. 2026) na GitHub Pages, doména u Wedosu.
- Jednostránkový tmavý web s vlastní grafikou. Sekce: aktuality, tabulka, tým, areál, kontakt. Pruh partnerů nad patičkou, stránka 404.
- Samostatné stránky článků a reportů (`/clanky/nazev-clanku/`) s infoboxem, sestavami a znaky klubů.
- Administrace **Pages CMS** (app.pagescms.org): články a reporty, zápasy, tabulka 7. ligy, soupiska se statistikami, klub a kontakty, partneři. Formuláře nastavuje `.pages.yml`.
- Zápasy jsou v jednom seznamu, web je sám dělí na program a výsledky podle toho, jestli jsou vyplněné góly. Rozpis je zadaný až do jara 2027.
- Na webu jsou čtyři články (reporty Lučany, Harrachov, Hodkovice a zimní MOL Cup).
- **Hráči** (od 3. 12. 2026): složka `_hraci/`, jeden soubor na hráče, v administraci sekce Hráči (přidat, upravit, smazat). 31 hráčů: 26 z původní soupisky a 5 z dotazníku navíc (Hrstka, Mašek, Novák, Porš, Salaba). Odpovědi z dotazníku (Google Formulář, listopad 2026) jsou přenesené a lehce učesané (překlepy, bez zkratek FK/TJ). Dotazník nevyplnili Konečný, Pařík a Hapiak.
- **Profil hráče v okně**: kliknutí na kartu v soupisce otevře okno s místem pro fotku (zatím číslo dresu), statistikami, údaji a odpověďmi. Obsah je v `<template>` za každou kartou v `index.html`, otevírá ho `otevriHrace()` ve `skript.js`.
- **Fotogalerie** (od 3. 12. 2026): sekce `#fotogalerie` mezi Týmem a Areálem a odkaz v menu (ukážou se, jen když existuje album). Alba jsou v `_galerie/`, fotky v `galerie/`, v administraci sekce Fotogalerie (pole obrázků s výběrem více fotek). Album se otevře v okně, fotka se zvětší, šipky a klávesy ← → přepínají. Ukázkové album Podzim 2026 je ze tří fotek z `fotky/`.
- **Statistiky hráčů** jsou v `_data/statistiky.json` (dřív `soupiska.json`), každý řádek odkazuje na hráče jménem (pole typu reference v Pages CMS).
- Písma jsou uložená přímo u webu, nestahují se od Googlu.
- **Historie klubu** (od 15. 12. 2026): stránka `/historie/` z `historie.md` (šablona `_layouts/stranka.html`), odkaz Historie v menu, v administraci sekce Historie klubu. Text vychází ze vzpomínek Ladislava Vrbase, výstřižků a odpovědí Kuby Mikeze. Údaje, které Kuba ještě nepotvrdil, na webu nejsou (sezona prvního místa ve III. třídě, rok návratu do 7. ligy, roky B-týmu na Semilsku, rok pojmenování Stadionu Petra Šafáře).

## Rozpracované a v plánu

- **Fotky hráčů.** Pole Fotka v Hráčích je hotové (složka médií Fotky hráčů, `fotky-hracu/`). Po media day stačí fotky nahrát a přiřadit hráčům, ideálně na výšku 3:4.
- **Předání webu někomu z klubu**, kdo bude psát reporty a nahrávat fotky. Proto mají být úpravy co nejjednodušší a všechno běžné se má dát udělat přes formuláře v administraci.

## Pravidla a rozhodnutí

- Klub se na webu jmenuje **Skala** (bez čárky). Maloskaláci říkají „na Skale“, ne „ve Skale“. Reporty se titulují „Skala – Soupeř 2:1“, naše góly první. V tabulce zůstává oficiální název Malá Skála, podle něj se zvýrazní náš řádek.
- Trenéři áčka: Petr Srbek a Heřman Kubín, na webu oba.
- Klub má jen muže A a B, žádnou mládež.
- Vzhled: jednostránkový tmavý web, inspirace Hereford FC. Převzatá je grafika a rozložení, ne obsah.
- Kód se do chatu nevypisuje celý. Claude upravuje soubory přímo v repozitáři.
- Pages CMS ukládá změny rovnou do větve `main` a každá změna v `main` je asi do dvou minut na webu. Před úpravou proto vždy pracovat s aktuální verzí z GitHubu.
- Nemazat soubor `CNAME` ani DNS záznamy u Wedosu, jinak web na doméně přestane fungovat.
