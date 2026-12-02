# NUL-ICP-DIENST — verificatie van de btw-code

**Code:** `NUL-ICP-DIENST` · **Geraadpleegd:** 21 november 2026 · **Rijen in de tabel:** 2
**Werkwijze:** `docs/BTW-CODES-VERIFICATIE.md`. **Tabel:** `data/btw/btw-codes-2026.csv`.

## 1. De rijen

```csv
NUL-ICP-DIENST;Intracommunautaire dienst - verlegging;0%;verkoop;3b;nee;n.v.t.;factuur;Wet OB 1968 art. 6 lid 1 - BTW-richtlijn art. 44 en 196;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 21-11-2026 tegen Toelichting btw-aangifte 2026 p. 13 en 15, Wet OB 1968 art. 6 lid 1 en BTW-richtlijn 2006/112/EG art. 44 en 196. Geen 0%-tarief van tabel II maar een dienst waarvan de plaats in een andere lidstaat ligt, dus niet in Nederland belast. Rubriek 3b en de opgaaf ICP in het tijdvak waarin de dienst is verleend. Op de factuur btw verlegd en de btw-id's van beide partijen. Niet in 3b en niet op de ICP bij diensten aan onroerende zaken, personenvervoer, toegang tot evenementen, horeca, kortdurende verhuur van vervoermiddelen, OSS en diensten die in het land van de afnemer zijn vrijgesteld of met 0% belast. Zie docs/btw-verificatie/NUL-ICP-DIENST.md.
NUL-ICP-DIENST;Intracommunautaire dienst - verlegging;0%;verkoop;3b;nee;n.v.t.;factuur;Wet OB 1968 art. 6 lid 1 - BTW-richtlijn art. 44 en 196;2020-01-01;2025-12-31;verschuldigdheid;geverifieerd;Geverifieerd 21-11-2026 tegen de Toelichting btw-aangifte 2020 tot en met 2026, Wet OB 1968 art. 6 lid 1 en BTW-richtlijn 2006/112/EG art. 44 en 196. Geen 0%-tarief van tabel II maar een dienst waarvan de plaats in een andere lidstaat ligt, dus niet in Nederland belast. Rubriek 3b en de opgaaf ICP in het tijdvak waarin de dienst is verleend. Op de factuur btw verlegd en de btw-id's van beide partijen. Zie docs/btw-verificatie/NUL-ICP-DIENST.md.
```

## 2. De velden

| Veld | Waarde | Oordeel | Bron en bewijs |
|---|---|---|---|
| `tarief` | `0%` | **bevestigd als appmarkering; geen juridisch 0%-tarief** | De uitkomst klopt: er wordt geen Nederlandse btw in rekening gebracht. De grond is de plaats van dienst (art. 6 lid 1), niet tabel II. De opmerking zegt dat nu expliciet. |
| `rubriek_btw_aangifte` | `3b` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 13: 3b is voor goederen en diensten naar/in de EU en wordt gespecificeerd in de opgaaf ICP. |
| `basisregel` — nationaal | `Wet OB 1968 art. 6 lid 1` | **bevestigd** | Art. 6 lid 1: de plaats van een dienst aan een handelende ondernemer is de plaats van de afnemer. Ligt die in een andere lidstaat, dan is Nederland niet heffingsbevoegd. |
| `basisregel` — richtlijn | `BTW-richtlijn art. 44 en 196` | **bevestigd** | Richtlijn 2006/112/EG, geconsolideerde tekst: art. 44 geeft de B2B-plaats van dienst; art. 196 wijst de btw aan de afnemer toe als de dienstverrichter niet in die lidstaat is gevestigd. |
| `geldig_van` / `geldig_tot` | `2026-01-01` / `9999-12-31` en `2020-01-01` / `2025-12-31` | **bevestigd** | Art. 6 lid 1 is in 2020-2026 gelijk; de historische rij is nu toegevoegd. |
| `voorbelasting_aftrekbaar` | `nee` | **bevestigd** | Er staat geen btw op de factuur, dus er is over de prestatie zelf niets af te trekken. De eigen voorbelasting van de ondernemer wordt hierdoor niet beperkt. |
| `btw_aangifte` | `n.v.t.` | **bevestigd** | Geen Nederlandse btw verschuldigd; 3b is een informatieve rubriek en de opgaaf ICP staat daarnaast. |
| `grondslag` | `factuur` | **bevestigd** | De aangifte vraagt het bedrag van de diensten; de factuurwaarde is de grondslag. |
| `peilregel` | `verschuldigdheid` | **bevestigd als classificatie** | Voor 3b en de ICP geldt het tijdvak waarin de dienst wordt verleend. De Toelichting 2020-2026 zegt steeds dat de factuurdatum hierbij niet van belang is. |
| `naam` | `Intracommunautaire dienst - verlegging` | **bevestigd** | De afnemer geeft de btw in zijn eigen lidstaat aan; dat is de verlegging. |
| `opmerking` | zie rij | **bevestigd** | De opmerking noemt 3b, de ICP, het tijdvak van de dienst, de factuurvermelding en de uitsluitingen. |

## 3. Tijdvak van de opgaaf

De eerdere conclusie dat het tijdvak niet uit de wettekst te bevestigen was, is aangevuld met de
officiële Toelichtingen. In **2020, 2021, 2022, 2023, 2024, 2025 en 2026** staat letterlijk dat
bij intracommunautaire diensten het tijdvak waarin de diensten worden geleverd geldt en dat de
factuurdatum niet van belang is. Daarmee is de `opmerking` voor beide rijen bevestigd.

## 4. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **2026** | **mag naar `geverifieerd`.** De vijf velden en de rubricering zijn bevestigd. |
| **2020-2025** | **mag naar `geverifieerd`.** Dezelfde velden zijn voor de hele periode bevestigd; de historische rij is toegevoegd. |

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 6 lid 1 (B2B-plaats van dienst). | 21-11-2026 |
| [Wet OB 1968, toestanden 1-1-2020 tot en met 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Art. 6 lid 1 is gelijk. | 21-11-2026 |
| [Richtlijn 2006/112/EG, geconsolideerd](https://eur-lex.europa.eu/legal-content/NL/TXT/HTML/?uri=CELEX:02006L0112-20250101) | Art. 44 (B2B-plaats) en art. 196 (btw verschuldigd door de afnemer). | 21-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 13 en 15: 3b, opgaaf ICP en het tijdvak van de dienst; de factuurdatum is niet van belang. | 21-11-2026 |
| Toelichtingen 2020-2025 | Dezelfde regel in de edities 2020, 2021, 2022, 2023, 2024 en 2025. | 21-11-2026 |
| `data/belasting/btw-aangifte-rubrieken.csv` | 3b is voor 2020-2026 `geverifieerd`. | 21-11-2026 |

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| N1-1 | De historische rij ontbrak en het tijdvak was niet bevestigd. | de nieuwe 2020-2025-rij; Toelichtingen 2020-2026 | Opgelost. | HIGH | **RESOLVED** |
| N1-2 | `tarief` = `0%` leest als een tabel II-tarief, terwijl de grond de plaats van dienst is. | rij 2026; Toelichting p. 13 | De opmerking maakt het onderscheid nu expliciet; het veld blijft een appmarkering. | MEDIUM | **RESOLVED** |
| N1-3 | De richtlijnartikelen 44 en 196 waren niet gelezen. | geconsolideerde richtlijn | Opgelost. | LOW | **RESOLVED** |
