# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | Ověřeno v DevTools před úpravami | 20/20 |
| WAVE (Errors a Contrast Errors) | Zjištěny drobné nedostatky v kontrastu/struktuře | 0 Errors, 0 Contrast Errors (1 Alert: Layout table ověřen ručně) |
| Test klávesnicí | Průchod klávesnicí bez pasti, drobné úpravy fokus/odkazů | Průchod `Tab`, `Shift+Tab`, `Enter`, `Space` funkční, viditelný fokus |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Nadbytečný vnořený tag `<table>` v sekci `#dovednosti` v `index.html` | Kontrola HTML struktury a validace | `8b85c84f6492a870a28b53d3f81ba071c94cab97` | 1.3.1 |
| Kontrast odkazů a textu v tmavém režimu v `css/style.css` | WAVE / kontrola barevných proměnných | `838c7332ecfe635df15247a282f98542007dc880` | 1.4.3 |
| Chybějící `scroll-margin-top` pro kotvy sekcí a `min-height: 44px` pro navigaci | Ruční test navigace a kotvení | `8aaa9c5ca7198f7128018fd739076509e81a1975` | 2.4.11, 2.5.8 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí a čitelný text/odkazy podle proměnných v `css/style.css` | Ano |
| prefers-contrast: more | Vysoký kontrast pozadí, textu, rámečků a odkazů | Ano |
| prefers-reduced-motion: reduce | Vypnuto plynulé rolování a animace/přechody | Ano |
| prefers-reduced-transparency: reduce | Vypnuto rozostření pozadí (`backdrop-filter: none`) | Ano |
| forced-colors: active | Systémové barvy a ohraničení karet/odkazů zachovány | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Obrázky v `index.html` mají atribut `alt`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádné samostatné audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce nejsou přednahraná videa se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce nejsou žádná multimédia vyžadující popis. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce nejsou žádná přednahraná videa. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické značky (`header`, `nav`, `main`, `section`, `article`, `footer`, `table`, `caption`, `th` se `scope`) a opravený vnořený `<table>`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML a responzivním rozložení dává smysl. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny nespoléhají pouze na tvar, barvu nebo polohu. |
| 1.3.4 | Orientation | AA | Splněno | Layout funguje na výšku i na šířku bez omezení orientace. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formulářová pole pro osobní údaje. |
| 1.4.1 | Use of Color | A | Splněno | Informace nejsou předávány pouze barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast upraven v `css/style.css`, WAVE hlásí 0 Contrast Errors. |
| 1.4.4 | Resize Text | AA | Splněno | Ověřeno při 200 % přiblížení v prohlížeči. |
| 1.4.5 | Images of Text | AA | Splněno | Texty jsou tvořeny HTML prvky, nikoli obrázky textu. |
| 1.4.10 | Reflow | AA | Splněno | Ověřeno při 400 % přiblížení bez ztráty obsahu. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení prvků a fokus stavy mají dostatečný kontrast. |
| 1.4.12 | Text Spacing | AA | Splněno | Úprava řádkování a rozestupů v DevTools nerozbije layout. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Stránka nemá dodatečný obsah zobrazovaný jen při hover/focus. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy a prvky jsou ovladatelné klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při procházení klávesnicí nikde nevzniká past. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není automaticky běžící pohybující se obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | Na stránce není žádné blikání. |
| 2.4.1 | Bypass Blocks | A | Splněno | Přítomen `.skip-link` („Přejít na obsah“) a sémantická navigace. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný element `<title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí zaměření odpovídá logickému toku stránky. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů v navigaci a kontaktu jasně určují cíl. |
| 2.4.5 | Multiple Ways | AA | Splněno | Lze přejít přes hlavní navigaci, odkaz na obsah i posuvníkem/kotvami. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy (`h1`–`h3`), popisky tabulek a `aria-label` navigace jsou jasné. |
| 2.4.7 | Focus Visible | AA | Splněno | Zaměřené prvky mají viditelný obrys (`outline`). |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Kotvené sekce mají `scroll-margin-top` v `css/style.css`. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje složitá vícedotyková nebo tahová gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardně při uvolnění/kliknutí. |
| 2.5.3 | Label in Name | A | Splněno | Přístupný název odkazů odpovídá jejich viditelnému textu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyužívá pohyb senzoru zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje ovládání tažením (drag-and-drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační položky mají `min-height: 44px`. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Element `<html>` má nastavený atribut `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Splněno | Texty jsou v češtině v souladu s nastaveným jazykem stránky. |
| 3.2.1 | On Focus | A | Splněno | Zaměření prvku nezpůsobuje nečekanou změnu kontextu. |
| 3.2.2 | On Input | A | Splněno | Při zadávání/interakci nedochází k nečekaným změnám. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Navigace je umístěna konzistentně se stejným pořadím položek. |
| 3.2.4 | Consistent Identification | AA | Splněno | Prvky se stejnou funkcí jsou označeny stejně. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nemá samostatný mechanismus nápovědy napříč více stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formuláře s validací chyb. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje vstupní formulářová pole. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře s chybovými hlášeními. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani datové transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje vícestupňové formuláře s opakovaným zadáváním. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlašování ani ověřování totožnosti. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity sémantické HTML prvky a `aria-label` / `aria-labelledby`. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce nevznikají dynamické stavové zprávy. |