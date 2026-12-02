# Verificatie van de btw-code `INKOOP-EU-DIENST-09`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **20 november 2026**. De tabel is in deze ronde **niet** gewijzigd.

**Werkwijze.** Voor beide rijen zijn tarief, rubriek, basisregel, geldigheidsdatums en
aftrekbaarheid tegen de bron gelegd. De artikelen 6, 8, 9, 12, 13 en 15 zijn in de toestanden
2020-01-01 tot en met 2026-01-01 nageslagen. Tabel I is in dezelfde toestanden gecontroleerd op
post b 4 (het herstellen van fietsen), het voorbeeld in de opmerking. Voor de rubricering is de
Toelichting btw-aangifte 2026 p. 15 gelezen; voor 2020-2025 is de rubriekentabel gebruikt.

---

## 1. De rijen

```csv
INKOOP-EU-DIENST-09;Inkoop dienst uit andere EU-lidstaat - btw verlegd 9%;9%;inkoop;4b;ja;verlegd;factuur;Wet OB 1968 art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 6 lid 1, art. 12 lid 2 en 3, art. 8 lid 1, art. 9 lid 2 onderdeel a jo. tabel I, art. 13 lid 1 onderdeel a en art. 15 lid 1 onderdeel c onder 2, en de Toelichting btw-aangifte 2026 p. 15. Het 9%-tarief, rubriek 4b, de verlegging, de aftrek in 5b en het tijdvak van de dienst zijn bevestigd. Diensten aan onroerende zaken gaan naar 2a. Zie docs/btw-verificatie/INKOOP-EU-DIENST-09.md.
INKOOP-EU-DIENST-09;Inkoop dienst uit andere EU-lidstaat - btw verlegd 9%;9%;inkoop;4b;ja;verlegd;factuur;Wet OB 1968 art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2;2020-01-01;2025-12-31;verschuldigdheid;geverifieerd;Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 6 lid 1, art. 12 lid 2 en 3, art. 8 lid 1, art. 9 lid 2 onderdeel a jo. tabel I, art. 13 lid 1 onderdeel a en art. 15 lid 1 onderdeel c onder 2 in de toestanden 2020-01-01 tot en met 2026-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Het 9%-tarief, rubriek 4b, de verlegging, de aftrek in 5b en het tijdvak van de dienst zijn voor 2020-2025 bevestigd. Zie docs/btw-verificatie/INKOOP-EU-DIENST-09.md.
```

### Rij A — 2026-01-01 t/m 9999-12-31

| Kolom | Waarde |
|---|---|
| code | `INKOOP-EU-DIENST-09` |
| naam | Inkoop dienst uit andere EU-lidstaat - btw verlegd 9% |
| tarief | 9% |
| categorie | inkoop |
| rubriek_btw_aangifte | 4b |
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
| rubriek_btw_aangifte | `4b` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 15: diensten van een ondernemer uit een ander EU-land die de btw naar de afnemer heeft verlegd horen in 4b. Diensten aan onroerende zaken gaan naar 2a. |
| basisregel | `art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2` | **bevestigd** | Art. 6 lid 1 geeft voor een dienst aan een handelende ondernemer de plaats van de afnemer. Art. 12 lid 2 wijst de heffing aan de Nederlandse afnemer met een Nederlands btw-id; art. 12 lid 3 doet dat voor de overige gevallen waarin de afnemer een in Nederland gevestigde ondernemer of een Nederlands lichaam is. Art. 9 lid 2 onderdeel a jo. tabel I geeft 9%; art. 15 lid 1 onderdeel c onder 2 geeft de aftrek. |
| geldig_van | `2026-01-01` | **bevestigd** | De toestand 1-1-2026 kent dezelfde artikelen; de rij begint op de jaargrens en sluit aan op 2025-12-31. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 20-11-2026 is geen einddatum bekend; een wijziging hoort een nieuwe rij te worden (I3). |
| voorbelasting_aftrekbaar | `ja` | **bevestigd als hoofdregel** | Art. 15 lid 1 onderdeel c onder 2. De algemene uitsluitingen (privé, BUA, KOR) blijven buiten deze code. |
| btw_aangifte | `verlegd` | **bevestigd** | De dienst is in 4b aangegeven en dezelfde btw wordt in 5b als voorbelasting afgetrokken; de code is geen gewone binnenlandse inkoop. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1: de belasting wordt berekend over de vergoeding. Bij de verlegging is de factuurwaarde de vergoeding. |
| categorie | `inkoop` | **bevestigd** | De code staat aan de inkoopkant; de afnemer is de Nederlandse ondernemer. |
| peilregel | `verschuldigdheid` | **bevestigd voor de hoofdregel** | Art. 13 lid 1 onderdeel a bepaalt dat de btw voor een dienst als bedoeld in art. 12 lid 2 verschuldigd wordt op het tijdstip waarop de dienst wordt verricht. De Toelichting 2026 p. 15 zegt hetzelfde voor intracommunautaire diensten. Voor de variant van art. 12 lid 3 noemt de wet die uitzondering niet; zie D09-4. |
| naam | `Inkoop dienst uit andere EU-lidstaat - btw verlegd 9%` | **bevestigd** | De naam beschrijft de inkoop, de EU-herkomst, het 9%-tarief en de verlegging. |
| opmerking | zie rij A | **bevestigd, met een interne verwijzing** | De fiscale kern (4b, 5b, tijdvak van de dienst, tabel I en de uitzondering voor onroerende zaken) is juist. RA-11 is een interne verwijzing en is hier niet zelfstandig tegen een fiscale bron gelegd. |

### Rij B (2020-2025)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Art. 9 lid 2 onderdeel a in de toestanden 1-1-2020 tot en met 1-1-2025; tabel I onderdeel b post 4 is in al die toestanden gelijk. |
| rubriek_btw_aangifte | `4b` | **bevestigd** | De rubriekentabel 2020-2025 is voor 4b `geverifieerd`; de Toelichtingen van die jaren noemen diensten uit andere EU-landen met verlegging in 4b. |
| basisregel | zie rij A | **bevestigd** | Art. 6 lid 1, 12 lid 2 en 12 lid 3 zijn in de toestanden 2020-01-01 tot en met 2025-01-01 gelijk. Art. 15 lid 1 onderdeel c onder 2 is in die toestanden gelijk. Tabel I onderdeel b post 4 is in alle toestanden gevonden. |
| geldig_van | `2020-01-01` | **bevestigd** | De toestand 1-1-2020 kent dezelfde artikelen. |
| geldig_tot | `2025-12-31` | **bevestigd** | De toestand 1-1-2026 sluit aan; de rij eindigt op de jaargrens. |
| voorbelasting_aftrekbaar | `ja` | **bevestigd als hoofdregel** | Art. 15 lid 1 onderdeel c onder 2 in de toestand 2020-01-01; de algemene uitsluitingen blijven buiten deze code. |
| btw_aangifte | `verlegd` | **bevestigd** | 4b en 5b zoals bij rij A. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1 in de toestand 2020-01-01. |
| categorie | `inkoop` | **bevestigd** | Als rij A. |
| peilregel | `verschuldigdheid` | **bevestigd voor de hoofdregel** | Art. 13 lid 1 onderdeel a in de toestand 2020-01-01; de Toelichting van die jaren noemt het tijdvak van de dienst. Voor de variant van art. 12 lid 3 geldt dezelfde nuance als bij rij A. |
| naam | als rij A | **bevestigd** | Als rij A. |
| opmerking | zie rij B | **bevestigd, maar de statuszin is achterhaald** | De bronopmerking is inhoudelijk juist. De slotzin “De status blijft te-valideren” hoort na een statuswissel te worden vervangen. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **A — 2026** | **mag naar `geverifieerd`.** Tarief, rubriek, basisregel, datums, grondslag en aftrekbaarheid zijn bevestigd. |
| **B — 2020-2025** | **mag naar `geverifieerd`.** Dezelfde velden zijn voor de hele periode bevestigd. |

**Voor de code als geheel:** beide rijen mogen naar `geverifieerd`.

---

## 4. Voorgestelde `opmerking` bij de statuswissel

**Rij A:**

```
Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 6 lid 1, art. 12 lid 2 en 3, art. 8 lid 1, art. 9 lid 2 onderdeel a jo. tabel I, art. 13 lid 1 onderdeel a en art. 15 lid 1 onderdeel c onder 2, en de Toelichting btw-aangifte 2026 p. 15. Het 9%-tarief, rubriek 4b, de verlegging, de aftrek in 5b en het tijdvak van de dienst zijn bevestigd. Diensten aan onroerende zaken gaan naar 2a. Zie docs/btw-verificatie/INKOOP-EU-DIENST-09.md.
```

**Rij B:**

```
Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 6 lid 1, art. 12 lid 2 en 3, art. 8 lid 1, art. 9 lid 2 onderdeel a jo. tabel I, art. 13 lid 1 onderdeel a en art. 15 lid 1 onderdeel c onder 2 in de toestanden 2020-01-01 tot en met 2026-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Het 9%-tarief, rubriek 4b, de verlegging, de aftrek in 5b en het tijdvak van de dienst zijn voor 2020-2025 bevestigd. Zie docs/btw-verificatie/INKOOP-EU-DIENST-09.md.
```

---

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 6 lid 1 (plaats van dienst), 8 lid 1 (vergoeding), 9 lid 2 onderdeel a (9%), 12 lid 2 en 3 (verlegging), 13 lid 1 onderdeel a (tijdstip) en 15 lid 1 onderdeel c onder 2 (aftrek). | 20-11-2026 |
| [Tabel I, toestand 1-1-2026](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=I&z=2026-01-01&g=2026-01-01) | Onderdeel b post 4 noemt het herstellen van fietsen. | 20-11-2026 |
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) | Dezelfde artikelen in de oude toestand. | 20-11-2026 |
| [Wet OB 1968, toestanden 1-1-2021 tot en met 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Art. 6, 12 en 15 zijn in die toestanden gelijk. | 20-11-2026 |
| [Tabel I, toestanden 1-1-2020 tot en met 1-1-2025](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=I&z=2025-01-01&g=2025-01-01) | Onderdeel b post 4 is in al die toestanden gevonden. | 20-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 15: diensten uit een ander EU-land met verlegging in 4b, behalve onroerende zaken (2a); de btw in 5b; het tijdvak van de dienst is bepalend. | 20-11-2026 |
| `data/belasting/btw-aangifte-rubrieken.csv` | 4b en 5b zijn voor 2020-2026 `geverifieerd`; 4b noemt diensten uit andere EU-landen met verlegging. | 20-11-2026 |
| `docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md` tot en met `RUBRIEKEN-2024-2025.md` | De rubriek 4b is voor 2020-2025 per jaar gestaafd. | 20-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| D09-1 | De 2026-opmerking noemt geen rapportpad. | rij A | Bij de statuswissel moet de bron worden toegevoegd; de regel in §4 doet dat. | LOW | REPORTED |
| D09-2 | De historische opmerking eindigt met “De status blijft te-valideren”. | rij B | Na de statuswissel is die volzin niet meer juist; de regel in §4 vervangt haar. | LOW | REPORTED |
| D09-3 | De opmerking noemt een interne verwijzing (RA-11) zonder fiscale bron. | rij A | De fiscale velden zijn wel bevestigd; de interne verwijzing is geen onderdeel van deze broncontrole. | INFORMATIONAL | REPORTED |
| D09-4 | De wet koppelt het tijdstip “dienst verricht” in art. 13 lid 1 onderdeel a aan art. 12 lid 2. Voor de variant van art. 12 lid 3 noemt de wet die uitzondering niet. | rij A en B; art. 13 lid 1 onderdeel a | De officiële Toelichting noemt voor intracommunautaire diensten het tijdvak van de dienst. De afwijkende wettelijke route voor art. 12 lid 3 verdient een aparte noot; de rubriek 4b/5b verandert daardoor niet. | LOW | REPORTED |
