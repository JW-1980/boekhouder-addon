# Verificatie van de btw-code `INKOOP-NIETEU-ONROEREND-21`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **20 november 2026**. De code is in deze ronde toegevoegd en op `geverifieerd` gezet.

**Werkwijze.** Voor beide rijen zijn tarief, rubriek, basisregel, geldigheidsdatums en
aftrekbaarheid tegen de bron gelegd. De artikelen 6b, 8, 9, 12, 13 en 15 zijn in de toestanden
2020-01-01 tot en met 2026-01-01 nageslagen. O25 is op 20-11-2026 op **2a** besloten. De
Toelichting btw-aangifte 2026 p. 15 noemt voor 4b de uitzondering voor onroerende zaken; die
uitzondering is hier de gekozen route.

---

## 1. De rijen

```csv
INKOOP-NIETEU-ONROEREND-21;Inkoop dienst aan onroerende zaak van ondernemer buiten de EU - btw verlegd 21%;21%;inkoop;2a;ja;verlegd;factuur;Wet OB 1968 art. 6b en art. 12 lid 3 - tijdstip art. 13 lid 1 onderdeel a - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 6b, art. 8 lid 1, art. 9 lid 1, art. 12 lid 3, art. 13 lid 1 onderdeel a en art. 15 lid 1 onderdeel c onder 2, en de Toelichting btw-aangifte 2026 p. 15. Het 21%-tarief, rubriek 2a, de verlegging, de aftrek in 5b en het factuurtijdstip zijn bevestigd. Een dienst aan een onroerende zaak in Nederland gaat naar 2a (O25). Zie docs/btw-verificatie/INKOOP-NIETEU-ONROEREND-21.md.
INKOOP-NIETEU-ONROEREND-21;Inkoop dienst aan onroerende zaak van ondernemer buiten de EU - btw verlegd 21%;21%;inkoop;2a;ja;verlegd;factuur;Wet OB 1968 art. 6b en art. 12 lid 3 - tijdstip art. 13 lid 1 onderdeel a - aftrek art. 15 lid 1 onderdeel c onder 2;2020-01-01;2025-12-31;verschuldigdheid;geverifieerd;Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 6b, art. 8 lid 1, art. 9 lid 1, art. 12 lid 3, art. 13 lid 1 onderdeel a en art. 15 lid 1 onderdeel c onder 2 in de toestanden 2020-01-01 tot en met 2026-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Het 21%-tarief, rubriek 2a, de verlegging, de aftrek in 5b en het factuurtijdstip zijn voor 2020-2025 bevestigd. Een dienst aan een onroerende zaak in Nederland gaat naar 2a (O25). Zie docs/btw-verificatie/INKOOP-NIETEU-ONROEREND-21.md.
```

### Rij A — 2026-01-01 t/m 9999-12-31

| Kolom | Waarde |
|---|---|
| code | `INKOOP-NIETEU-ONROEREND-21` |
| naam | Inkoop dienst aan onroerende zaak van ondernemer buiten de EU - btw verlegd 21% |
| tarief | 21% |
| categorie | inkoop |
| rubriek_btw_aangifte | 2a |
| voorbelasting_aftrekbaar | ja |
| btw_aangifte | verlegd |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 6b en art. 12 lid 3 - tijdstip art. 13 lid 1 onderdeel a - aftrek art. 15 lid 1 onderdeel c onder 2 |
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
| tarief | `21%` | **bevestigd** | Art. 9 lid 1 Wet OB 1968 noemt 21%. |
| rubriek_btw_aangifte | `2a` | **bevestigd** | O25 is op 20-11-2026 op 2a besloten. De Toelichting 2026 p. 15 noemt voor 4b de uitzondering voor diensten aan onroerende zaken: die gaan naar 2a. De rubriekentabel noemt 2a voor verlegde diensten. |
| basisregel | `art. 6b en art. 12 lid 3 - tijdstip art. 13 lid 1 onderdeel a - aftrek art. 15 lid 1 onderdeel c onder 2` | **bevestigd** | Art. 6b lokaliseert een dienst aan een onroerende zaak bij de zaak. Art. 12 lid 3 wijst de heffing aan de Nederlandse afnemer als de buitenlandse ondernemer hier geen vaste inrichting heeft. Art. 13 lid 1 onderdeel a geeft het factuurtijdstip en art. 15 lid 1 onderdeel c onder 2 de aftrek. |
| geldig_van | `2026-01-01` | **bevestigd** | De toestand 1-1-2026 kent dezelfde artikelen; de rij begint op de jaargrens en sluit aan op 2025-12-31. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 20-11-2026 is geen einddatum bekend; een wijziging hoort een nieuwe rij te worden (I3). |
| voorbelasting_aftrekbaar | `ja` | **bevestigd als hoofdregel** | Art. 15 lid 1 onderdeel c onder 2. De algemene uitsluitingen (privé, BUA, KOR) blijven buiten deze code. |
| btw_aangifte | `verlegd` | **bevestigd** | De dienst is in 2a aangegeven en dezelfde btw wordt in 5b als voorbelasting afgetrokken. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1: de belasting wordt berekend over de vergoeding. Bij de verlegging is de factuurwaarde de vergoeding. |
| categorie | `inkoop` | **bevestigd** | De code staat aan de inkoopkant; de afnemer is de Nederlandse ondernemer. |
| peilregel | `verschuldigdheid` | **bevestigd** | De dienst is verschuldigd in de btw-aangifte van de Nederlandse afnemer; art. 13 lid 1 onderdeel a noemt het factuurtijdstip. |
| naam | `Inkoop dienst aan onroerende zaak van ondernemer buiten de EU - btw verlegd 21%` | **bevestigd** | De naam beschrijft de inkoop, de onroerende zaak, de niet-EU-herkomst, het 21%-tarief en de verlegging. |
| opmerking | zie rij A | **bevestigd** | De verwijzing naar 2a, 5b, O25 en het factuurtijdstip is juist. |

### Rij B (2020-2025)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `21%` | **bevestigd** | Art. 9 lid 1 in de toestanden 1-1-2020 tot en met 1-1-2025; het tarief is niet gewijzigd. |
| rubriek_btw_aangifte | `2a` | **bevestigd** | De rubriekentabel 2020-2025 is voor 2a `geverifieerd`; O25 geldt voor de hele periode. |
| basisregel | zie rij A | **bevestigd** | Art. 6b, 12 lid 3, 13 lid 1 onderdeel a en 15 lid 1 onderdeel c onder 2 zijn in de toestanden 2020-01-01 tot en met 2025-01-01 gelijk. |
| geldig_van | `2020-01-01` | **bevestigd** | De toestand 1-1-2020 kent dezelfde artikelen. |
| geldig_tot | `2025-12-31` | **bevestigd** | De toestand 1-1-2026 sluit aan; de rij eindigt op de jaargrens. |
| voorbelasting_aftrekbaar | `ja` | **bevestigd als hoofdregel** | Art. 15 lid 1 onderdeel c onder 2 in de toestand 2020-01-01; de algemene uitsluitingen blijven buiten deze code. |
| btw_aangifte | `verlegd` | **bevestigd** | 2a en 5b zoals bij rij A. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1 in de toestand 2020-01-01. |
| categorie | `inkoop` | **bevestigd** | Als rij A. |
| peilregel | `verschuldigdheid` | **bevestigd** | Als rij A. |
| naam | als rij A | **bevestigd** | Als rij A. |
| opmerking | zie rij B | **bevestigd** | De bronopmerking noemt dezelfde velden en het rapport. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **A — 2026** | **mag naar `geverifieerd`.** Alle vijf velden zijn bevestigd. |
| **B — 2020-2025** | **mag naar `geverifieerd`.** Dezelfde velden zijn voor de hele periode bevestigd. |

**Voor de code als geheel:** beide rijen mogen naar `geverifieerd`. De code vult het productgat
voor de 2a-route van een niet-EU-dienst aan een onroerende zaak.

---

## 4. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 6b (plaats van de dienst bij de onroerende zaak), 8 lid 1 (vergoeding), 9 lid 1 (21%), 12 lid 3 (verlegging), 13 lid 1 onderdeel a (tijdstip) en 15 lid 1 onderdeel c onder 2 (aftrek). | 20-11-2026 |
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) | Dezelfde artikelen in de oude toestand; art. 6b is gelijk. | 20-11-2026 |
| [Wet OB 1968, toestanden 1-1-2021 tot en met 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Art. 6b, 12, 13 en 15 zijn in die toestanden gelijk. | 20-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 15: voor 4b geldt de uitzondering voor diensten aan onroerende zaken; die gaan naar 2a. | 20-11-2026 |
| [Belastingdienst, diensten afnemen van leveranciers buiten de EU](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/zakendoen_buiten_de_eu/aangifte_doen_als_u_zakendoet_buiten_de_eu/aangifte_doen_als_u_diensten_afneemt_van_leveranciers_uit_niet_eu_landen) | Diensten van een ondernemer buiten de EU met verlegging; de btw gaat naar 5b. | 20-11-2026 |
| `data/belasting/btw-aangifte-rubrieken.csv` | 2a en 5b zijn voor 2020-2026 `geverifieerd`; 2a noemt verlegde diensten. | 20-11-2026 |
| `docs/BESLUITEN-FISCAAL.md` O25 | Op 20-11-2026 besloten: een dienst aan een Nederlandse onroerende zaak van een niet-EU-ondernemer gaat naar 2a. | 20-11-2026 |
| `docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md` tot en met `RUBRIEKEN-2024-2025.md` | De rubriek 2a is voor 2020-2025 per jaar gestaafd. | 20-11-2026 |

---

## 5. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| NO21-1 | De code bestond nog niet, waardoor een niet-EU-dienst aan een onroerende zaak de 2a-route niet met een eigen code kon kiezen. | O25; de nieuwe rijen | Opgelost met deze code. | MEDIUM | **RESOLVED** |
| NO21-2 | De code is alleen de 21%-variant. | rij A en B | De 9%-variant is toegevoegd als `INKOOP-NIETEU-ONROEREND-09`; de tarieven zijn gescheiden. | INFORMATIONAL | RESOLVED |
