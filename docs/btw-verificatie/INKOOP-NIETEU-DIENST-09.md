# Verificatie van de btw-code `INKOOP-NIETEU-DIENST-09`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **20 november 2026**. De tabel is in deze ronde **niet** gewijzigd.

**Werkwijze.** Voor beide rijen zijn tarief, rubriek, basisregel, geldigheidsdatums en
aftrekbaarheid tegen de bron gelegd. De artikelen 6, 8, 9, 12, 13 en 15 zijn in de toestanden
2020-01-01 tot en met 2026-01-01 nageslagen. Tabel I is in dezelfde toestanden gecontroleerd op
post b 4 (het herstellen van fietsen), het voorbeeld in de opmerking. De Toelichting btw-aangifte
2026 p. 14 en 15 is gelezen. O25 is op 20-11-2026 besloten: een dienst aan een onroerende zaak
gaat naar 2a en valt buiten deze code.

---

## 1. De rijen

```csv
INKOOP-NIETEU-DIENST-09;Inkoop dienst van ondernemer buiten de EU - btw verlegd 9%;9%;inkoop;4a;ja;verlegd;factuur;Wet OB 1968 art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 6 lid 1, art. 12 lid 2 en 3, art. 8 lid 1, art. 9 lid 2 onderdeel a jo. tabel I, art. 13 lid 1 en art. 15 lid 1 onderdeel c onder 2, en de Toelichting btw-aangifte 2026 p. 14 en 15. Het 9%-tarief, rubriek 4a, de verlegging en de aftrek in 5b zijn bevestigd. Deze code is voor diensten zonder onroerende zaak. Een dienst aan een onroerende zaak in Nederland gaat naar 2a (O25). Gebruik daarvoor INKOOP-NIETEU-ONROEREND-09. Zie docs/btw-verificatie/INKOOP-NIETEU-DIENST-09.md.
INKOOP-NIETEU-DIENST-09;Inkoop dienst van ondernemer buiten de EU - btw verlegd 9%;9%;inkoop;4a;ja;verlegd;factuur;Wet OB 1968 art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2;2020-01-01;2025-12-31;verschuldigdheid;geverifieerd;Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 6 lid 1, art. 12 lid 2 en 3, art. 8 lid 1, art. 9 lid 2 onderdeel a jo. tabel I, art. 13 lid 1 en art. 15 lid 1 onderdeel c onder 2 in de toestanden 2020-01-01 tot en met 2026-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Het 9%-tarief, rubriek 4a, de verlegging en de aftrek in 5b zijn voor 2020-2025 bevestigd. Deze code is voor diensten zonder onroerende zaak. Een dienst aan een onroerende zaak in Nederland gaat naar 2a (O25). Gebruik daarvoor INKOOP-NIETEU-ONROEREND-09. Zie docs/btw-verificatie/INKOOP-NIETEU-DIENST-09.md.
```

### Rij A — 2026-01-01 t/m 9999-12-31

| Kolom | Waarde |
|---|---|
| code | `INKOOP-NIETEU-DIENST-09` |
| naam | Inkoop dienst van ondernemer buiten de EU - btw verlegd 9% |
| tarief | 9% |
| categorie | inkoop |
| rubriek_btw_aangifte | 4a |
| voorbelasting_aftrekbaar | ja |
| btw_aangifte | verlegd |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2 |
| geldig_van | 2026-01-01 |
| geldig_tot | 9999-12-31 |
| peilregel | verschuldigdheid |

### Rij B — 2020-01-01 t/m 2025-12-31

Alle kolommen zijn gelijk aan rij A, behalve `geldig_van`, `geldig_tot` en `opmerking`.

---

## 2. Uitkomst per veld

Geraadpleegd op **20 november 2026**.

### Rij A (2026)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Art. 9 lid 2 onderdeel a Wet OB 1968 noemt 9% voor goederen en diensten in tabel I. Tabel I onderdeel b post 4 noemt het herstellen van fietsen. |
| rubriek_btw_aangifte | `4a` | **bevestigd voor de code; onroerende diensten vallen buiten de code (2a)** | *Toelichting btw-aangifte 2026* p. 14: diensten van een ondernemer van buiten de EU met verlegging horen in 4a. Voor een dienst aan een onroerende zaak noemt p. 14 geen uitzondering; p. 15 noemt die uitzondering wél voor 4b (daar gaat het naar 2a). Zie O25. |
| basisregel | `art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2` | **bevestigd** | Art. 6 lid 1 geeft voor een dienst aan een handelende ondernemer de plaats van de afnemer. Art. 12 lid 2 wijst de heffing aan de Nederlandse afnemer met een Nederlands btw-id; art. 12 lid 3 doet dat voor de overige gevallen waarin de afnemer een in Nederland gevestigde ondernemer of een Nederlands lichaam is. Art. 9 lid 2 onderdeel a jo. tabel I geeft 9%; art. 15 lid 1 onderdeel c onder 2 geeft de aftrek. |
| geldig_van | `2026-01-01` | **bevestigd** | De toestand 1-1-2026 kent dezelfde artikelen; de rij begint op de jaargrens en sluit aan op 2025-12-31. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 20-11-2026 is geen einddatum bekend; een wijziging hoort een nieuwe rij te worden (I3). |
| voorbelasting_aftrekbaar | `ja` | **bevestigd als hoofdregel** | Art. 15 lid 1 onderdeel c onder 2. De algemene uitsluitingen (privé, BUA, KOR) blijven buiten deze code. |
| btw_aangifte | `verlegd` | **bevestigd** | De dienst is in 4a aangegeven en dezelfde btw wordt in 5b als voorbelasting afgetrokken; de code is geen gewone binnenlandse inkoop. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1: de belasting wordt berekend over de vergoeding. Bij de verlegging is de factuurwaarde de vergoeding. |
| categorie | `inkoop` | **bevestigd** | De code staat aan de inkoopkant; de afnemer is de Nederlandse ondernemer. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | De dienst is verschuldigd in de btw-aangifte van de Nederlandse afnemer. De opmerking noemt geen afwijkend tijdvak; art. 13 lid 1 onderdeel a is de algemene regel. |
| naam | `Inkoop dienst van ondernemer buiten de EU - btw verlegd 9%` | **bevestigd** | De naam beschrijft de inkoop, de niet-EU-herkomst, het 9%-tarief en de verlegging. |
| opmerking | zie rij A | **bevestigd, met O25-scope** | De kern (4a, 5b, verlegging, tabel I) is juist. Een onroerende dienst valt buiten deze code en gaat naar 2a. |

### Rij B (2020-2025)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Art. 9 lid 2 onderdeel a in de toestanden 1-1-2020 tot en met 1-1-2025; tabel I onderdeel b post 4 is in al die toestanden gelijk. |
| rubriek_btw_aangifte | `4a` | **bevestigd voor de code; onroerende diensten vallen buiten de code (2a)** | De rubriekentabel 2020-2025 is voor 4a `geverifieerd`; dezelfde O25-vraag geldt in die jaren. |
| basisregel | zie rij A | **bevestigd** | Art. 6 lid 1, 12 lid 2 en 12 lid 3 zijn in de toestanden 2020-01-01 tot en met 2025-01-01 gelijk. Art. 15 lid 1 onderdeel c onder 2 is in die toestanden gelijk. Tabel I onderdeel b post 4 is in alle toestanden gevonden. |
| geldig_van | `2020-01-01` | **bevestigd** | De toestand 1-1-2020 kent dezelfde artikelen. |
| geldig_tot | `2025-12-31` | **bevestigd** | De toestand 1-1-2026 sluit aan; de rij eindigt op de jaargrens. |
| voorbelasting_aftrekbaar | `ja` | **bevestigd als hoofdregel** | Art. 15 lid 1 onderdeel c onder 2 in de toestand 2020-01-01; de algemene uitsluitingen blijven buiten deze code. |
| btw_aangifte | `verlegd` | **bevestigd** | 4a en 5b zoals bij rij A. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1 in de toestand 2020-01-01. |
| categorie | `inkoop` | **bevestigd** | Als rij A. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | Als rij A. |
| naam | als rij A | **bevestigd** | Als rij A. |
| opmerking | zie rij B | **bevestigd, maar de statuszin is achterhaald** | De bronopmerking is inhoudelijk juist. De nieuwe opmerking vervangt de slotzin “De status blijft te-valideren”. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **A — 2026** | **mag naar `geverifieerd`.** Tarief, basisregel, datums, grondslag, aftrek en rubriek 4a zijn bevestigd voor diensten zonder onroerende zaak. O25 is op 20-11-2026 besloten: een dienst aan een onroerende zaak gaat naar 2a en valt buiten deze code. |
| **B — 2020-2025** | **mag naar `geverifieerd`.** Dezelfde velden zijn voor de hele periode bevestigd; dezelfde O25-scope geldt. |

**Voor de code als geheel:** beide rijen mogen naar `geverifieerd`, met de aangescherpte
`opmerking` die onroerende diensten naar 2a verwijst.

---

## 4. Stand na de O25-keuze

Op **20-11-2026** is O25 besloten: **2a**. De reden is dat art. 6b Wet OB 1968 een dienst aan een
onroerende zaak lokaliseert bij de zaak zelf; ligt die in Nederland, dan is 2a de algemene
verleggingsrubriek. De code `INKOOP-NIETEU-DIENST-*` blijft daarom voor **4a** en voor diensten
zonder onroerende zaak. Voor de 2a-route zijn `INKOOP-NIETEU-ONROEREND-21` en `-09` toegevoegd;
daarmee is het productgat gesloten.

---

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 6 lid 1 (plaats van dienst), 8 lid 1 (vergoeding), 9 lid 2 onderdeel a (9%), 12 lid 2 en 3 (verlegging), 13 lid 1 (tijdstip) en 15 lid 1 onderdeel c onder 2 (aftrek). | 20-11-2026 |
| [Tabel I, toestand 1-1-2026](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=I&z=2026-01-01&g=2026-01-01) | Onderdeel b post 4 noemt het herstellen van fietsen. | 20-11-2026 |
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) | Dezelfde artikelen in de oude toestand. | 20-11-2026 |
| [Wet OB 1968, toestanden 1-1-2021 tot en met 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Art. 6, 12 en 15 zijn in die toestanden gelijk. | 20-11-2026 |
| [Tabel I, toestanden 1-1-2020 tot en met 1-1-2025](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=I&z=2025-01-01&g=2025-01-01) | Onderdeel b post 4 is in al die toestanden gevonden. | 20-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 14: diensten van buiten de EU met verlegging in 4a en de btw in 5b. P. 15: voor 4b geldt de uitzondering voor onroerende zaken (2a). | 20-11-2026 |
| [Belastingdienst, diensten afnemen van leveranciers buiten de EU](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/zakendoen_buiten_de_eu/aangifte_doen_als_u_zakendoet_buiten_de_eu/aangifte_doen_als_u_diensten_afneemt_van_leveranciers_uit_niet_eu_landen) | Diensten van een ondernemer buiten de EU met verlegging horen in 4a; de btw gaat naar 5b. | 20-11-2026 |
| `data/belasting/btw-aangifte-rubrieken.csv` | 4a en 5b zijn voor 2020-2026 `geverifieerd`; 4a noemt diensten van ondernemers buiten de EU met verlegging. | 20-11-2026 |
| `docs/BESLUITEN-FISCAAL.md` O25 | Op 20-11-2026 besloten: een dienst aan een Nederlandse onroerende zaak van een niet-EU-ondernemer gaat naar 2a. | 20-11-2026 |
| `docs/onderzoek/DUBBELCHECK-BTW-SUPPLETIE.md` | De Belastingdienst sluit onroerende diensten alleen bij 4b uit; voor 4a staat die uitsluiting niet in de Toelichting. | 20-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| N09-1 | De rubricering van een dienst aan een Nederlandse onroerende zaak was ONBEKEND (2a of 4a). | rij A en B; Toelichting 2026 p. 14-15; O25 | Op 20-11-2026 besloten: 2a. De code is voor 4a en voor diensten zonder onroerende zaak. | MEDIUM | **RESOLVED** |
| N09-2 | De 2026-opmerking noemde geen rapportpad. | rij A | De nieuwe opmerking noemt het rapport. | LOW | RESOLVED |
| N09-3 | De historische opmerking zei dat de status `te-valideren` blijft. | rij B | De nieuwe opmerking vervangt die zin. | LOW | RESOLVED |
| N09-4 | Voor een niet-EU-dienst aan een onroerende zaak was er nog geen aparte code met rubriek 2a. | rij A en B; O25 | Opgelost met `INKOOP-NIETEU-ONROEREND-21`. | MEDIUM | RESOLVED |
