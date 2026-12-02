# Gedrukte layouten: register (S7, besluit K12-5)

`VOORTGANG.md` §4.1 S7 plande een map `data/artefacten/` met losse bestanden voor de gedrukte layouten. Die bestanden
zijn **bewust niet gemaakt**: de layouten zijn echte afdrukweergaven in de app (Chromium-print, één opmaakbron,
`CLAUDE.md` §0.4), en een losse mock zou kunnen afwijken van wat de app drukt. Dit bestand is het register: welke
layout waar staat en welke test haar afdruk toetst. Er staat geen fiscale waarde in; alleen verwijzingen.

Elke weergave heeft een route buiten het venster van de app, een lichte afdrukopmaak (de klasse `rapportdocument` of
`.factuurdocument` houdt het papier licht, ook in een donker thema) en een `@page`-regel of de standaard A4-pagina.

| Layout | Weergave in de app | Route (hash) | Papier | Toets van de afdruk (Chromium, echte pdf) | Toets van de inhoud |
|---|---|---|---|---|---|
| Verkoopfactuur (en creditnota) | `FactuurAfdruk`, `FactuurDocument` (`apps/web/src/paginas/FactuurPagina.tsx`, `FactuurDocument.tsx`) | `#/verkoop/facturen/<nr>/afdruk` | A4 | `e2e/afdruk.spec.ts` (tabelkop herhaalt, rijen breken niet, pdf), `e2e/watermerk.spec.ts` | `FactuurDocument.test.tsx`, `verkoop.test.tsx` |
| Offerte | `OfferteAfdruk` (`OffertesPagina.tsx`) | `#/verkoop/offertes/<nr>/afdruk` | A4 | geen eigen Playwright-test (**open**, zie hieronder) | `offertes.test.tsx` |
| Balans en winst-en-verliesrekening | `RapportAfdruk` (`RapportAfdruk.tsx`) | `#/rapportage/balans/<datum>/afdruk`, `#/rapportage/winst-en-verlies/...` | A4, marges 14/12/16/12 mm, paginanummer in `@page` | `e2e/afdruk.spec.ts` (Frame weg, meer dan één pagina), `e2e/rapportage.spec.ts` (één A4-pagina), `e2e/watermerk.spec.ts` | `rapportage.test.tsx` |
| Inrichtingsjaarrekening | `JaarrekeningAfdruk` (`JaarrekeningPagina.tsx`) | `#/rapportage/jaarrekening/<jaar>/afdruk` | A4, marges 16/14/18/14 mm, een sectie per pagina | `e2e/afdruk-layouten.spec.ts` (sectie per pagina, A4-`MediaBox`, meer dan één pagina) | `jaarrekening.test.tsx` |
| Briefpapier, envelop, visitekaartje (drukklare pdf) | `DrukklaarKaart`, `DrukklaarBlad` (`DrukklaarBlad.tsx`, maten in `drukklaar.ts`) | knop in de drukwerkeditor (Sjablonen en huisstijl) | afgewerkt formaat + afloop + snijmerken, `@page` op ware grootte | `e2e/afdruk-layouten.spec.ts` (paginamaat uit de `MediaBox`, één pagina, geen `DeviceCMYK`, snijmerken) | `drukklaar.test.tsx`; ontwerp `docs/SJABLONEN-HUISSTIJL-FO.md` §7a |
| Elk ander scherm | knop *Scherm afdrukken* in de bovenbalk (BOVENBALK-KNOPPEN-1; voorheen K12-2 in de commandobalk) | het scherm zelf | A4 | `e2e/afdruk.spec.ts` (Frame verdwijnt in print) | per scherm |

Harnassen (alleen op de ontwikkelserver, niet in de productiebuild): `apps/web/e2e/harnas/verkoop.tsx`,
`rapportage.tsx`, `jaarrekening-afdruk.tsx`, `drukwerk.tsx`. De afdrukspecs draaien ook zonder chatdienst met
`playwright.print.config.ts`.

## Open

- **Offerte** heeft een afdrukweergave maar nog geen eigen test van de pdf (`REPORTED`, LOW).
- **Bestellen van drukwerk** bij een drukker: `ONBEKEND` (O2); alleen de pdf-export bestaat (SJ-4).
- **Afloop en veiligheidsmarge** van 3 mm zijn gangbare maten, geen gecontroleerde norm: `TE VALIDEREN` bij de drukker.
