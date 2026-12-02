# Verificatie van de btw-code `INKOOP-VRIJGESTELD`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **21 november 2026**. De tabel is in deze ronde gewijzigd: beide rijen gaan naar
`geverifieerd`.

**Werkwijze.** Voor beide rijen zijn tarief, rubriek, basisregel, geldigheidsdatums en
aftrekbaarheid tegen de bron gelegd. Art. 11 lid 1 Wet OB 1968 en het voorbeeld in de opmerking
(art. 11 lid 1 onderdeel j onder 2) zijn in de toestanden 2020-01-01 tot en met 2026-01-01
nagelezen. De algemene regel voor vrijgestelde prestaties is van de Belastingdienst-pagina
over vrijgestelde goederen en diensten gelezen.

---

## 1. De rijen

```csv
INKOOP-VRIJGESTELD;Inkoop van een vrijgestelde prestatie (geen btw);vrijgesteld;inkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 (onderdeel per prestatie);2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 21-11-2026 tegen Wet OB 1968 art. 11 lid 1 en de Belastingdienst-pagina over vrijgestelde goederen en diensten. Een vrijgestelde inkoop brengt geen btw in rekening en hoort niet in de btw-aangifte. De code geeft geen recht op voorbelasting over de prestatie zelf. Bijvoorbeeld een vrijgestelde betaaldienst (art. 11 lid 1 onderdeel j onder 2). Zie docs/btw-verificatie/INKOOP-VRIJGESTELD.md.
INKOOP-VRIJGESTELD;Inkoop van een vrijgestelde prestatie (geen btw);vrijgesteld;inkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 (onderdeel per prestatie);2020-01-01;2025-12-31;verschuldigdheid;geverifieerd;Geverifieerd 21-11-2026 tegen Wet OB 1968 art. 11 lid 1 in de toestanden 2020-01-01 tot en met 2026-01-01, met als voorbeeld art. 11 lid 1 onderdeel j onder 2, en de Belastingdienst-pagina over vrijgestelde goederen en diensten. Een vrijgestelde inkoop brengt geen btw in rekening en hoort niet in de btw-aangifte. De code geeft geen recht op voorbelasting over de prestatie zelf. Zie docs/btw-verificatie/INKOOP-VRIJGESTELD.md.
```

### Rij A — 2026-01-01 t/m 9999-12-31

| Kolom | Waarde |
|---|---|
| code | `INKOOP-VRIJGESTELD` |
| naam | Inkoop van een vrijgestelde prestatie (geen btw) |
| tarief | vrijgesteld |
| categorie | inkoop |
| rubriek_btw_aangifte | - |
| voorbelasting_aftrekbaar | nee |
| btw_aangifte | n.v.t. |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 11 lid 1 (onderdeel per prestatie) |
| geldig_van | 2026-01-01 |
| geldig_tot | 9999-12-31 |
| peilregel | verschuldigdheid |

### Rij B — 2020-01-01 t/m 2025-12-31

Alle kolommen zijn gelijk aan rij A, behalve `geldig_van`, `geldig_tot` en `opmerking`.

---

## 2. Uitkomst per veld

Geraadpleegd op **21 november 2026**.

### Rij A (2026)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `vrijgesteld` | **bevestigd** | Art. 11 lid 1 Wet OB 1968 begint met “Onder bij algemene maatregel van bestuur vast te stellen voorwaarden zijn van de belasting vrijgesteld”. De opmerking noemt als voorbeeld art. 11 lid 1 onderdeel j onder 2 (giro- en rekeningcourantverkeer, betalingen en overmakingen). |
| rubriek_btw_aangifte | `-` | **bevestigd** | De Belastingdienst-pagina over vrijgestelde goederen en diensten: over vrijgestelde omzet brengt u geen btw in rekening; over vrijgestelde omzet hoeft u geen btw-aangifte te doen. Er is dus geen rubriek. |
| basisregel | `art. 11 lid 1 (onderdeel per prestatie)` | **bevestigd** | Art. 11 lid 1 is de vrijstellingslijst; welk onderdeel geldt, hangt van de prestatie af. De code is bewust generiek en noemt daarom geen vast onderdeel. |
| geldig_van | `2026-01-01` | **bevestigd** | De toestand 1-1-2026 kent art. 11 lid 1; de rij begint op de jaargrens en sluit aan op 2025-12-31. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 21-11-2026 is geen einddatum bekend; een wijziging hoort een nieuwe rij te worden (I3). |
| voorbelasting_aftrekbaar | `nee` | **bevestigd voor de prestatie zelf** | Een vrijgestelde prestatie brengt geen btw in rekening, dus er is over die prestatie niets als voorbelasting af te trekken. De algemene pro-rata voor gemengde omzet raakt deze code niet. |
| btw_aangifte | `n.v.t.` | **bevestigd** | Geen btw in rekening en geen aangifterubriek; de code is geen verleggings- of invoercode. |
| grondslag | `factuur` | **bevestigd** | De factuurwaarde is de vergoeding; er wordt geen btw berekend. |
| categorie | `inkoop` | **bevestigd** | De code staat aan de inkoopkant. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | Er is geen btw verschuldigd over de vrijgestelde prestatie; de code volgt de gewone boekdatum. |
| naam | `Inkoop van een vrijgestelde prestatie (geen btw)` | **bevestigd** | De naam beschrijft de inkoop en het ontbreken van btw. |
| opmerking | zie rij A | **bevestigd** | De voorbeeldpost j2 is in de wet te vinden; “geen btw en niet in de aangifte” is juist. |

### Rij B (2020-2025)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `vrijgesteld` | **bevestigd** | Art. 11 lid 1 in de toestanden 1-1-2020 tot en met 1-1-2025; het voorbeeld onder j2 is in al die toestanden gevonden. |
| rubriek_btw_aangifte | `-` | **bevestigd** | De vrijgestelde prestatie hoort in al die jaren niet in een btw-rubriek. |
| basisregel | zie rij A | **bevestigd** | Art. 11 lid 1 is in de periode dezelfde vrijstellingslijst; de code noemt geen vast onderdeel. |
| geldig_van | `2020-01-01` | **bevestigd** | De toestand 1-1-2020 kent art. 11 lid 1. |
| geldig_tot | `2025-12-31` | **bevestigd** | De toestand 1-1-2026 sluit aan; de rij eindigt op de jaargrens. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd voor de prestatie zelf** | Als rij A; de algemene pro-rata voor gemengde omzet raakt deze code niet. |
| btw_aangifte | `n.v.t.` | **bevestigd** | Als rij A. |
| grondslag | `factuur` | **bevestigd** | Als rij A. |
| categorie | `inkoop` | **bevestigd** | Als rij A. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | Als rij A. |
| naam | als rij A | **bevestigd** | Als rij A. |
| opmerking | zie rij B | **bevestigd, maar de statuszin is achterhaald** | De bronopmerking is inhoudelijk juist. De nieuwe opmerking vervangt de slotzin “Niet per jaar afzonderlijk geverifieerd”. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **A — 2026** | **mag naar `geverifieerd`.** Alle vijf velden zijn bevestigd. |
| **B — 2020-2025** | **mag naar `geverifieerd`.** Dezelfde velden zijn voor de hele periode bevestigd. |

**Voor de code als geheel:** beide rijen mogen naar `geverifieerd`.

---

## 4. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 11 lid 1 (vrijstellingslijst); onderdeel j onder 2 noemt giro- en rekeningcourantverkeer, betalingen en overmakingen. | 21-11-2026 |
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) | Dezelfde vrijstellingslijst; j2 is gelijk. | 21-11-2026 |
| [Wet OB 1968, toestanden 1-1-2021 tot en met 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Art. 11 lid 1 en j2 zijn in die toestanden gevonden. | 21-11-2026 |
| [Belastingdienst, vrijgestelde goederen of diensten](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert) | Over vrijgestelde prestaties brengt u geen btw in rekening; over vrijgestelde omzet hoeft u geen btw-aangifte te doen; de btw over kosten en inkoop is niet aftrekbaar. | 21-11-2026 |
| `docs/btw-verificatie/VRIJ-ZORG.md` en `VRIJ-ONDERWIJS.md` | Dezelfde algemene regel voor vrijgestelde prestaties en voorbelasting. | 21-11-2026 |

---

## 5. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| V1-1 | De 2026-opmerking noemt geen rapportpad. | rij A | De nieuwe opmerking noemt het rapport. | LOW | RESOLVED |
| V1-2 | De historische opmerking zegt dat de rij niet per jaar is geverifieerd. | rij B | De nieuwe opmerking noemt de bron voor 2020-2026. | LOW | RESOLVED |
| V1-3 | De code is generiek en noemt geen specifiek art. 11-onderdeel. | rij A en B | Dat is bewust: het onderdeel hangt van de prestatie af. De code blijft bruikbaar voor elke vrijgestelde inkoop. | INFORMATIONAL | REPORTED |
