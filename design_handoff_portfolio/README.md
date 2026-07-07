# Handoff: Osobní portfolio — Jakub Šleis

## Overview
Jednostránkové (single-page), extrémně minimalistické „text-first" portfolio seniorního UX/UI produktového designéra. Cílem je působit sebevědomě a přehledně přes čistou typografii a whitespace — žádné 3D mockupy, dekorace ani „grafické" prvky. Web má hero sekci, přehled znalostí/nástrojů, textové případovky vybraných projektů, galerii vizuálních výstupů (s NDA disclaimerem) a kontaktní patičku.

## About the Design Files
Soubory v tomto balíčku jsou **designové reference vytvořené v HTML** — prototyp, který ukazuje zamýšlený vzhled, hierarchii a chování. **Nejde o produkční kód určený k přímému zkopírování.**

Zdrojový soubor `Portfolio.dc.html` je tzv. „Design Component" — používá vlastní runtime (`support.js`) a nestandardní tagy (`<x-dc>`, `<helmet>`, `style-hover`). **Nepřebírejte tuto strukturu.** Úkolem je **znovu vytvořit tento design ve zvoleném prostředí** — použijte to, co dává pro projekt největší smysl:
- **Nejjednodušší nasazení:** jeden statický `index.html` + Tailwind CSS (přes CDN nebo build). Původní zadání to preferovalo.
- **Nebo** komponentový framework (React/Next, Astro, Vue) podle preference.

Ať zvolíte cokoli, výsledek musí být **jeden plně responzivní web** vizuálně shodný s referencí níže.

## Fidelity
**High-fidelity (hifi).** Barvy, typografie, spacing a rozvržení jsou finální — reprodukujte je přesně dle hodnot v sekci Design Tokens a popisů jednotlivých sekcí.

## Layout — základ
- **Font:** `Inter` (Google Fonts, váhy 400/500/600/700), fallback `system-ui, -apple-system, sans-serif`.
- **Pozadí stránky:** `#fafaf9` (jemné off-white).
- **Základní barva textu:** `#18181b`.
- **Textový sloupec:** vše je v centrovaném kontejneru `max-width: 760px; margin: 0 auto; padding: 0 24px;`.
- **Výjimka:** galerie se „vylévá" na plnou šířku okna (full-bleed) přes barevný pás — viz sekce Galerie.
- `html { scroll-behavior: smooth; }`, `* { box-sizing: border-box; }`, `body { margin: 0; }`.
- Odkazy: barva `#2f5aad`, hover `#1e3f80`, `text-decoration: none`. `::selection { background: #dbe3f5; }`.
- Nadpisy sekcí (`<h2>`) mají jednotný styl: `font-size:13px; font-weight:600; letter-spacing:0.12em; text-transform:uppercase; color:#71717a;` (drobný „eyebrow" štítek, ne velký nadpis).

## Screens / Views
Jde o jednu stránku; níže jsou její sekce v pořadí shora dolů.

### 1. Header (hlavička)
- **Layout:** `display:flex; align-items:center; justify-content:space-between; padding:44px 0; font-size:14px;` (uvnitř 760px kontejneru).
- **Vlevo:** jméno `Jakub Šleis` — `font-weight:600; letter-spacing:-0.01em;`.
- **Vpravo:** status s tečkou. Kontejner `display:flex; align-items:center; gap:8px; color:#71717a; font-size:13px;`. Tečka: `width:7px; height:7px; border-radius:50%; background:#3ba55d;` (rgb 59,165,93). Text: `UX/UI designér`.

### 2. Hero
- **Layout:** `padding:104px 0 120px;`.
- **H1:** text `Funkční design pro komplexní produkty.` — `font-size:clamp(2.4rem, 6vw, 4.1rem); line-height:1.04; font-weight:700; letter-spacing:-0.035em; color:#18181b; text-wrap:balance; margin:0;`.
- **Podnadpis (`<p>`):** `margin:44px 0 0; max-width:600px; font-size:clamp(1.05rem, 2.2vw, 1.25rem); line-height:1.6; color:#3f3f46; font-weight:400;`. Text: „Jsem UX/UI designér. Mám za sebou roky praxe s e-commerce platformami a webovými aplikacemi i prezentacemi."

### 3. Znalosti & Nástroje
- **Section:** `padding:32px 0 104px;`.
- **H2 (eyebrow):** „Znalosti & Nástroje", `margin:0 0 44px`.
- **Vnitřek:** `display:flex; flex-direction:column; gap:40px;` — dvě řady, mezi nimi dělící linka `<div style="height:1px; background:#ececec;">`.
- **Každá řada** je grid: `grid-template-columns:repeat(auto-fit, minmax(min(100%, 500px), 1fr)); gap:14px 20px; align-items:baseline;` (label vlevo, chips vpravo; na úzké šířce se label zalomí nad chips).
  - **Label:** `font-size:13px; color:#a1a1aa; font-weight:500; padding-top:2px;`.
  - **Chips kontejner:** `display:flex; flex-wrap:wrap; gap:8px;`.
  - **Chip (štítek):** `font-size:13.5px; color:#3f3f46; border:1px solid #e4e4e7; background:#fff; border-radius:7px; padding:6px 12px;`.
- **Řada „Domény":** E-commerce · B2B Administrace · ERP · Aplikace
- **Řada „Metodiky & Nástroje":** Figma · Design Systémy · AI Workflow (Claude) · Baymard Institute · Adobe Creative Cloud

### 4. Vybrané projekty
- **Section:** `padding:32px 0 64px;`. H2 (eyebrow) „Vybrané projekty", `margin:0 0 12px`.
- **Každý projekt = `<article>`** oddělený horní linkou: `border-top:1px solid #e4e4e7; padding:56px 0;`.
- **Hlavička článku:** `display:flex; flex-wrap:wrap; align-items:baseline; justify-content:space-between; gap:8px 24px;`.
  - Vlevo skupina `display:flex; align-items:baseline; gap:14px;`:
    - **Číslo:** `font-size:13px; font-weight:600; color:#2f5aad; font-variant-numeric:tabular-nums;` → `01` / `02` / `03`.
    - **Název (`<h3>`):** `font-size:clamp(1.3rem, 3vw, 1.6rem); font-weight:600; letter-spacing:-0.02em; line-height:1.2; margin:0;`.
  - Vpravo **role:** `font-size:14px; color:#71717a;`.
- **Tělo článku:** grid `grid-template-columns:repeat(auto-fit, minmax(min(100%, 280px), 1fr)); gap:28px 48px; margin-top:36px;` — dva sloupce „VÝZVA" / „Řešení", které se pod ~580px zalomí pod sebe.
  - **Label sloupce:** `font-size:12px; font-weight:600; letter-spacing:0.08em; text-transform:uppercase; color:#a1a1aa; margin:0 0 8px;`.
  - **Text (`<p>`):** `font-size:15px; line-height:1.6; color:#3f3f46; margin:0;`.

Obsah projektů (přesné texty):

**01 — E-commerce lídr v CEE regionu (NDA)** · role „UX/UI Designer · 9+ let"
- VÝZVA: „Nahromaděný designový dluh a roztříštěnost konverzní cesty po letech živelného vývoje."
- Řešení: „Iterativní čištění nákupního procesu na základě uživatelského testování, Baymard standardů a dat od kolegů z UX research. Návrh vnitrofiremního ERP systému pro klíčové logistické a administrativní procesy."
- Pozn.: „(NDA)" za názvem je menší: `font-size:0.7em; font-weight:500; color:#a1a1aa;`.

**02 — Dynamické softwarové studio** · role „UX/UI Designer · Současnost"
- VÝZVA: „Návrh rozmanitých digitálních produktů s vysokým důrazem na rychlost dodání a reálný byznysový dopad."
- Řešení: „Návrh komplexních webových/mobilních aplikací a pokročilých produktových konfigurátorů. Úzká kooperace s datovými analytiky a PMs. Aktivní integrace AI nástrojů do každodenního design workflow pro zrychlení výzkumu a ideace."

**03 — E-commerce portfolio Z-Trade** · role „UX/UI Designer"
- VÝZVA: „Potřeba rychlého spouštění a rebrandování e-shopů pro různé vertikály v portfoliu firmy."
- Řešení: „Návrh škálovatelné a modulární UI/UX architektury, která umožňuje efektivní klonování e-shopů. Sjednocení online/offline zákaznické zkušenosti přes retailové šablony."

### 5. UI & Vizuální výstupy — disclaimer + galerie
Dvě části:

**a) Blok s disclaimerem** (uvnitř 760px kontejneru), `section padding:56px 0 72px;`:
- H2 (eyebrow) „UI & Vizuální výstupy", `margin:0 0 24px`.
- **Infobox:** `border:1px solid #e4e4e7; background:#fff; border-radius:10px; padding:18px 20px; display:flex; gap:14px; align-items:flex-start; max-width:640px;`.
  - **Ikona „i":** kroužek `width:20px; height:20px; border:1px solid #d4d4d8; border-radius:50%; display:flex; align-items:center; justify-content:center; font-size:12px; font-weight:600; color:#a1a1aa;` s obsahem `i`.
  - **Text (`<p>`):** `font-size:14px; line-height:1.6; color:#71717a; margin:0;` → „Z důvodu podepsaných NDA dohod nemohu veřejně prezentovat kompletní uživatelská rozhraní a případové studie složitých interních systémů. Rád vás s nimi detailně provedu na osobní schůzce. Níže naleznete průřez vybranými ukázkami UI."

**b) Galerie (full-bleed pás):**
- **Vnější section:** `width:100vw; margin-left:calc(50% - 50vw); background:#f4f4f2; border-top:1px solid #e9e9e6; border-bottom:1px solid #e9e9e6; padding:36px 0 8px;`. (Tip: pokud web NENÍ v centrovaném 760px kontejneru, full-bleed trik s `100vw`/`margin-left` řešit jinak — např. sekci prostě dát na plnou šířku a obsah centrovat vnitřním wrapperem.)
- **Vnitřní wrapper:** `max-width:1160px; margin:0 auto; padding:48px 24px 48px;`.
- **Masonry mřížka bez media queries** přes CSS multi-column: `columns:300px 3; column-gap:28px;` (prohlížeč sám naskládá tolik ~300px sloupců, kolik se vejde — přeteče z 3 na 1). Pokud budete používat CSS grid/masonry, cíl je: 3 sloupce na desktopu → 2 → 1 na mobilu.
- **Položka (`<figure>`):** `break-inside:avoid; margin:0 0 28px;` (nutné pro column layout).
  - **Obrázek:** `width:100%; display:block; border:1px solid #e4e4e7; border-radius:8px; background:#fff;`, `loading="lazy"`.
  - **Popisek (`<figcaption>`):** `margin-top:9px; font-size:12.5px; color:#a1a1aa;`.
- **Pořadí a popisky** (obrázky ve složce `assets/`):
  1. `pf.jpg` — „Redakční e-shop — fashion vertikála"
  2. `htex.jpg` — „Landing page — B2B textil"
  3. `Hotel_Adrspach.jpg` — „Vizuální identita — hospitality"
  4. `veba2.jpg` — „Produktový katalog — sazba"
  5. `broumovsky_bike.jpg` — „Event web — landing & registrace"
  6. `Vilka_Orlik.jpg` — „Branding — aplikace loga"
  7. `mh2.jpg` — „Web — hero & prezentace"
  8. `HZJ1.jpg` — „Tiskoviny — sazba lístku"
  9. `na_udoli.jpg` — „Web — sekce & ikonografie"
  10. `Broumov_poster_2.jpg` — „Plakát — event komunikace"

### 6. Footer (patička)
- **Layout:** `border-top:1px solid #e4e4e7; padding:96px 0 112px; display:flex; flex-wrap:wrap; justify-content:space-between; gap:40px;`.
- **Blok Kontakt:** label „Kontakt" (`font-size:12px; font-weight:600; letter-spacing:0.08em; text-transform:uppercase; color:#a1a1aa; margin:0 0 8px;`), pod ním e-mail odkaz `mailto:jakub.sleis@gmail.com` se stylem `font-size:clamp(1.15rem, 2.5vw, 1.5rem); font-weight:600; letter-spacing:-0.02em;` (hover → `#1e3f80`).
- **Blok Odkazy:** `display:flex; flex-direction:column; gap:10px;`. Label „Odkazy" jako výše (`margin:0 0 2px`). Odkaz „LinkedIn ↗" → `https://www.linkedin.com/in/jakub-%C5%A1leis-b258b2390/` (`target="_blank" rel="noopener"`, `font-size:15px`). (Odkaz na Jobs.cz je připraven jako volitelný — v aktuální verzi vypnutý.)
- **Copyright řádek pod footerem:** `<div style="padding-bottom:28px; font-size:13px; color:#c4c4c8;">© 2026 Jakub Šleis</div>`.

## Interactions & Behavior
- **Odkazy:** hover mění barvu z `#2f5aad` na `#1e3f80` (a e-mail v patičce na `#1e3f80`). Doporučeno lehké `transition: color .15s ease`.
- **Smooth scroll** na úrovni dokumentu.
- **Žádné JS interakce, stavy, formuláře ani animace nad rámec hoverů.** Web je statický.
- **Responsivita** je řešena čistě přes `clamp()` u typografie a přes `auto-fit`/multi-column mřížky — bez media queries. Můžete použít i klasické breakpointy, pokud vám to v cílovém frameworku vyhovuje, ale výsledné chování musí odpovídat: chip řady, dvousloupcové projekty i galerie se plynule zalomí na 1 sloupec na mobilu; textový sloupec zůstává max 760px, galerie je full-bleed.

## State Management
Žádný. Statická prezentační stránka.

## Design Tokens
**Barvy**
- Pozadí stránky: `#fafaf9`
- Pozadí galerie (pás): `#f4f4f2`; jeho linky: `#e9e9e6`
- Bílá plocha (chips, infobox, obrázky): `#ffffff`
- Text primární: `#18181b`
- Text sekundární (odstavce): `#3f3f46`
- Text tlumený / role / disclaimer: `#71717a`
- Text nejtlumenější / labely / popisky: `#a1a1aa`
- Copyright: `#c4c4c8`
- Linky/oddělovače: `#e4e4e7` (hlavní), `#ececec` (uvnitř skills)
- Akcent (odkazy, čísla projektů): `#2f5aad`; hover `#1e3f80`
- Status tečka (zelená): `#3ba55d`
- Selection background: `#dbe3f5`
- Border ikony „i": `#d4d4d8`

**Typografie**
- Rodina: `Inter`, fallback `system-ui, -apple-system, sans-serif`
- H1 hero: `clamp(2.4rem, 6vw, 4.1rem)` / 700 / line-height 1.04 / letter-spacing -0.035em
- Podnadpis hero: `clamp(1.05rem, 2.2vw, 1.25rem)` / 400 / lh 1.6
- H3 název projektu: `clamp(1.3rem, 3vw, 1.6rem)` / 600 / letter-spacing -0.02em / lh 1.2
- Eyebrow H2: 13px / 600 / letter-spacing 0.12em / uppercase
- Label sloupce projektu: 12px / 600 / letter-spacing 0.08em / uppercase
- Odstavec projektu: 15px / lh 1.6
- Chip: 13.5px
- Popisek galerie: 12.5px
- E-mail v patičce: `clamp(1.15rem, 2.5vw, 1.5rem)` / 600

**Border radius**
- Chips: 7px · Infobox: 10px · Obrázky galerie: 8px · Ikona/tečka: 50%

**Spacing (klíčové)**
- Kontejner: max-width 760px, boční padding 24px
- Header padding vert.: 44px · Hero: 104px/120px · Skills: 32px/104px · Projekty section: 32px/64px · Article: 56px vert. · Disclaimer section: 56px/72px · Galerie inner: 48px vert. · Footer: 96px/112px
- Mezera mezi eyebrow H2 a obsahem: 44px (skills), 12px (projekty), 24px (galerie)

## Assets
Ve složce `assets/` je 10 JPG mockupů/ukázek (viz pořadí výše). Jsou to prezentační obrázky — přeneste je 1:1. Ikony nejsou potřeba (jediná „ikona" je textové „i" v kroužku a barevná tečka statusu, obojí čistě CSS). Font Inter se načítá z Google Fonts.

## Screenshots
Ve složce `screenshots/` jsou referenční snímky finálního designu (desktop) po sekcích:
- `01-hero.png` — hlavička + hero
- `02-skills.png` — Znalosti & Nástroje (obě řady chipů)
- `03-projects.png` — Vybrané projekty (dvousloupcová případovka)
- `04-disclaimer.png` — NDA infobox
- `05-gallery.png` — masonry galerie ukázek
- `06-footer.png` — patička (kontakt + odkazy)

## Files
- `Portfolio.dc.html` — zdrojová designová reference (Design Component; NEpřebírat runtime `<x-dc>`/`support.js`, jen vzhled a obsah).
- `assets/*.jpg` — obrázky galerie.
- Tento `README.md` — kompletní specifikace; developer by měl být schopen web postavit i bez přístupu k původní konverzaci.
