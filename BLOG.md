# Jak psát články na blog ALMO interiér

Návod pro každého (i pro Clauda), kdo přidává články na `almointerier.cz/blog`.

## Kam článek patří

- Jeden článek = jeden soubor v `content/blog/`, například `content/blog/jak-vybrat-pracovni-desku.md`.
- Název souboru je adresa článku: jen **malá písmena bez diakritiky, číslice a pomlčky** (`jak-vybrat-pracovni-desku`). Po zveřejnění ho neměňte, rozbily by se odkazy.
- Fotky k článku dejte do `public/img/blog/` ve formátu **WebP**, šířka nejvýš **2400 px**, ideálně do 400 kB. V textu se na ně odkazuje jako `/img/blog/nazev.webp`. Smí se použít i existující fotky webu z `public/img/`.

## Hlavička článku (povinná)

```markdown
---
title: Nadpis článku (do 70 znaků)
date: 2026-12-11
description: Jedna až dvě věty pro seznam článků a Google (do 160 znaků).
cover: /img/blog/nazev-fotky.webp
coverAlt: Krátký popis toho, co je na fotce
draft: true
---
```

- `date` ve tvaru RRRR-MM-DD. Seznam je seřazený od nejnovějšího.
- `draft: true` = koncept: na webu se nezobrazí, vidět je jen při vývoji (`npm run dev`). Pro zveřejnění řádek smažte.
- `cover` a `coverAlt` jsou nepovinné, ale doporučené.

## Text článku

Pod hlavičkou běžný Markdown: `## Mezititulek`, `**tučně**`, odrážky `-`, číslované seznamy, odkazy `[text](/#kontakt)` a obrázky `![popis](/img/blog/foto.webp)`. HTML se nevykreslí.

- Používejte `##` a `###`, ne `#` (nadpis stránky je `title`).
- Na konec článku se automaticky přidá výzva ke konzultaci, nepište ji znovu.

## Jak psát

- **Česky, vykání s velkým V** (Vám, Vaše), jako zbytek webu. Věcně, přátelsky, bez reklamních superlativů.
- **Nic si nevymýšlejte.** Žádné vymyšlené zakázky, citace zákazníků, ceny, termíny dodání, záruky ani čísla. Fakta o firmě berte jen z tohoto seznamu a z webu:
  - ALMO interier s.r.o., prodejna Masarykova 94a, Rudná u Prahy, otevřeno Po–Čt 9–17 (Pá–Ne zavřeno), konzultace po domluvě
  - telefon +420 605 832 038, e-mail info@almointerier.cz
  - značky kuchyní: **Ballerina Küchen** (německé) a **DAN Küchen** (rakouské)
  - nabízíme: kuchyně na míru, vestavěné skříně, interiéry, chytré detaily (výsuvy, organizéry)
  - 15+ let zkušeností, 100+ dodaných kuchyní
- Nejste si jistí faktem? Vynechte ho, nebo ho v pull requestu označte jako otázku.
- Odkazy na web: realizace `/#realizace`, značky `/#znacky`, kontakt `/#kontakt`.
- Ideální délka 500–1200 slov, krátké odstavce, mezititulky každých pár odstavců.

## Zveřejnění a odebrání

- **Přidat článek:** nahrajte nový soubor do `content/blog/` ve větvi `main`.
- **Odebrat článek:** smažte jeho soubor z `content/blog/` ve větvi `main`.
- Každá změna v `content/blog/` ve větvi `main` se na almointerier.cz projeví automaticky: web kontroluje změny každých 30 minut mezi 6:00 a 23:00, takže nejpozději zhruba do 40 minut (změna v noci až ráno po 6:00).
- Průběh a případnou chybu najdete v repozitáři `almo-web` na záložce Actions (běh „Nasazení na almointerier.cz“). Chybná hlavička nebo název souboru sestavení zastaví a web zůstane beze změny.
