# ADR-0005 — React 19 + Vite 7 als webclient

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 15-10-2026
**Betrokken:** kernteam, UX

## Context

De webclient en de desktopclient delen dezelfde schermen. De eisen aan de frontend:

- **Zware gegevenstabellen**: honderdduizenden facturen, debiteuren en boekingen moeten snel
  scrollen, filteren, sorteren en in bulk bewerken.
- **Uitgebreide formulieren**: facturen, BTW-aangifte, jaarrekening, projecten.
- **Toegankelijkheid (WCAG 2.1 AA)** — vereist volwassen ARIA- en focusbeheer.
- **Sneltoetsen en commandobal** als kerninteractie, niet als extra.
- **Gedeelde componentbibliotheek** met de desktopclient.
- Responsive van 1280px tot mobiel.

## Besluit

**React 19** met **Vite 7** als bundler, **TypeScript 5.9** in strikte modus, **Tailwind CSS 4**
voor styling, en **Radix/shadcn** als toegankelijke primitieven.

| Aspect | Keuze |
|---|---|
| Framework | React 19 |
| Bundler | Vite 7 (dev-server en productie-build) |
| Taal | TypeScript, `strict: true` |
| Styling | Tailwind CSS 4, tokens in `packages/ui/tokens` |
| Componentprimitieven | Radix UI (dialog, menu, combobox, tabs, toast) — met eigen opmaak |
| Componentbibliotheek | `packages/ui` — **de enige** bron, gebruikt door web én desktop |
| Datatabellen | TanStack Table voor logica; eigen opmaak |
| Serverstaat | TanStack Query in de webclient |
| Lokale staat | Zustand, uitsluitend UI-state (selecties, panelen, filters) |
| Internationalisatie | i18next-achtige inrichting, voorlopig alleen `nl-NL` |
| Iconen | Eén iconenset (Lucide), nooit iconen zonder tekstondertitel in de navigatie |

### Regels voor de frontend

1. **Bedagen worden als string in NL-notatie doorgegeven** en pas in de Rust-kern tot `Decimal`
   omgezet. Er komt nooit een `number` uit de kern.
2. **Datumvelden tonen `dd-mm-jjjj`**; `Date`-objecten met tijdzone-semantiek zijn verboden in de UI.
3. Elk scherm wordt ontworpen in alle acht verplichte toestanden (zie
   `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` §9).
4. Geen component gebruikt een string rechtstreeks in de markup; alle teksten lopen via een
   vertaalfunctie, zodat `nl-NL` later echt schaalbaar blijft.
5. Toegankelijkheidstests (`axe-core`) draaien in CI op alle kernschermen.

## Gevolgen

**Positief**
- Het grootste ecosysteem voor datatabellen, formulieren en toegankelijke primitieven — precies
  waar dit product zwaar op leunt.
- Radix levert de lastige focus- en ARIA-problemen al opgelost aan.
- Vite bouwt snel; de ontwikkelcyclus is kort.
- TypeScript in strikte modus vangt fouten in de UI-laag voordat ze de kern bereiken.
- De gedeelde `packages/ui` maakt functionele pariteit tussen web en desktop vrijwel gratis.

**Negatief**
- Bundlegrootte is hoger dan bij een lichtere framework, ook met tree-shaking.
- React's model vraft discipline tegen overmatig her-renderen; we zetten daarom performance-budgets.
- Radix levert geen visuele componenten, alleen gedrag — dat is een investering, geen besparing.
- Het gedeelde componentpakket moet bewust vrij blijven van framework-specifieke optimalisaties.

## Alternatieven

| Alternatief | Waarom verworpen |
|---|---|
| **Svelte 5** | Lichte bundle en snel, maar een kleiner ecosysteem voor de zware tabel- en formulierscenario's die hier centraal staan. We zouden meer zelf moeten bouwen. |
| **Vue 3** | Sterk alternatief, maar vergelijkbaar ecosysteem, en minder aanwezigheid bij de datatabel-oplossingen die we willen gebruiken. |
| **Angular** | Uitstekend enterprise, maar zwaar; het reactivity-model is minder geschikt voor onze fijnmazige tabelinteracties. |
| **SolidJS** | Snelst, maar het ecosysteem is nog te klein voor een bedrijfskritisch product. |
| **Volledig server-rendered** (Next/SvelteKit) | Onze app is grotendeels interactief achter authenticatie; SSR levert weinig op en compliceert de WASM-integratie. |

## Gerelateerd

`ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` · `TECHNIEK-ONTWERP.md` §2.2, §6 · `ADR-0004` (desktop)