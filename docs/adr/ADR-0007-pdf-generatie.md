# ADR-0007 — PDF-generatie via Chromium-print

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 15-10-2026
**Betrokken:** kernteam

## Context

Het product moet PDF's produceren die in de praktijk op papier en als bijlage voorkomen:

| Document | Vereisten |
|---|---|
| **Factuur** | Huisstijl met logo en kleuren; NL-notatie voor bedragen; lettertypes ingesloten |
| **Offerte** | Huisstijl; optioneel digitaal te ondertekenen |
| **Jaarrekening** | Vaste structuur, paginering, bijschriften; identiek op elke machine |
| **Rapportage** | Kop met periode en filters; paginanummers |
| **Kassabon** | Smal formaat, aangepast aan bonprinters |

Eisen: **identieke weergave op elke machine** (geen verschil door ontbrekende systeemlettertypen),
ingebouwde lettertypes, en de mogelijkheid om dezelfde opmaak in de UI te tonen (WYSIWYG).

## Besluit

PDF's worden gegenereerd door dezelfde UI-componenten via **Chromium-print**, in een afzonderlijk,
kortlevend Chromium-proces.

| Aspect | Uitwerking |
|---|---|
| **Opmaak** | React-componenten, identiek aan de schermen in de UI — één bron |
| **Rendering** | Headless Chromium via de Tauri-webview-runtime (desktop) of een aparte binary (web/CI) |
| **Lettertypes** | Ingebouwd (woff2 in de build), **geen** systeemlettertypen |
| **Browserspecificaties** | `print` media, `@page` met marges en paginanummers |
| **Isolatie** | Chromium draait in een apart proces met geen netwerktoegang en een tijdelijke map |
| **Font-initialisatie** | Wachten tot `document.fonts.ready` voor de eerste render |
| **Reproduceerbaarheid** | PDF-metadata (titel, auteur, bedrijfsnaam) wordt expliciet gezet |
| **Bewaarplicht** | Gegenereerde documenten worden samen met de brongegevens opgeslagen (art. 52 AWR) |

**Lettertypes:** één familie voor de interface en één voor de rapportage, beide als woff2 in de
repository. Er wordt nooit naar een systeemlettertype teruggevallen — als de lettertype niet laadt,
faalt de generatie hard, zodat het probleem zichtbaar wordt in plaats van stil te verschijnen.

## Gevolgen

**Positief**
- Eén opmaakbron: wat de gebruiker op het scherm ziet, is wat er op het papier staat. Geen
  tweede lay-outtaal die uit elkaar kan lopen.
- Volledige CSS-controle: huisstijl, kleuren, logo's, `@page`.
- Identieke weergave op elke machine, ook op een kassasysteem-pc zonder fonts.
- Toekomstbestendig: nieuwe componenten verschijnen automatisch in documenten.
- Dezelfde aanpak wordt hergebruikt voor e-mailbijlagen en voor het rapportvoorbeeld op scherm.

**Negatief**
- Chromium is een zware afhankelijkheid (~150 MB in de build) voor wat "alleen PDF" betreft.
- De eerste render wacht op lettertypes → 100–400 ms extra per document.
- Headless rendering in een aparte omgeving (CI, server) vraagt extra werk.
- In de browser kan geen PDF worden geschreven zonder de Chromium-binary te downloaden; daar
  gebruiken we de WebView-runtime of een server-side renderer.

## Alternatieven

| Alternatief | Waarom verworpen |
|---|---|
| **Dedicated PDF-library** (bijv. typst, wkhtmltopdf, pdf-lib) | Een tweede layouttaal. Elke wijziging in de UI moet dan dubbel worden gemaakt, en huisstijl wordt een aparte taal. Grote bron van visuele afwijkingen. |
| **wkhtmltopdf** | Verouderde rendering; geen moderne CSS. |
| **typst** | Uitstekend voor typesetting, maar geen WYSIWYG-koppeling met onze React-componenten. |
| **Zelfgeschreven PDF-generator** | Zware investering; tabellen, paginering en lettertype-inlining zijn allemaal lastig goed te doen. |
| **Alleen HTML-print via browserdialoog** | Niet reproduceerbaar, geen automatische opslag voor de bewaarplicht, en gebruiker kiest het formaat zelf. |

## Gerelateerd

`TECHNIEK-ONTWERP.md` (T5 afgerond) · `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` §10 · `ADR-0005` (webclient)