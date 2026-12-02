# Verificatie van de btw-code `INKOOP-EU-DIENST-21`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **20 november 2026**. De tabel is in deze ronde **niet** gewijzigd.

**Werkwijze.** Voor beide rijen zijn tarief, rubriek, basisregel, geldigheidsdatums en
aftrekbaarheid tegen de bron gelegd. De artikelen 6, 8, 9, 12, 13 en 15 zijn in de toestanden
2020-01-01 tot en met 2026-01-01 nageslagen. De 9%-tabel is voor de 09-variant in dezelfde
toestanden gecontroleerd. Voor de rubricering is de Toelichting btw-aangifte 2026 p. 15 gelezen;
voor 2020-2025 is de rubriekentabel gebruikt.

---

## 1. De rijen

```csv
INKOOP-EU-DIENST-21;Inkoop dienst uit andere EU-lidstaat - btw verlegd 21%;21%;inkoop;4b;ja;verlegd;factuur;Wet OB 1968 art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Waarde en verschuldigde btw in rubriek 4b in het tijdvak waarin de dienst wordt verricht en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 15). Diensten aan onroerende zaken gaan naar 2a (INKOOP-EU-ONROEREND-21). Besluit RA-02 (rekening 7002) en KV-D1 en BTWC-02.
INKOOP-EU-DIENST-21;Inkoop dienst uit andere EU-lidstaat - btw verlegd 21%;21%;inkoop;4b;ja;verlegd;factuur;Wet OB 1968 art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - aftrek art. 15 lid 1 onderdeel c onder 2;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BTWC-03 (R2-BTW-P8) met de waarden van de 2026-rij. Tarief en basisregel gecontroleerd tegen Wet OB 1968 toestanden 2020-01-01 t/m 2025-01-01. Rubriek 2024-2025 volgens de Toelichting btw-aangifte. Rubriek 2020-2023 gestaafd met de Toelichting bij de aangifte omzetbelasting van dat jaar (Web Archive, zie docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot en met RUBRIEKEN-2023.md). De btw-aangifte over 2020-2023 kan alleen na een uitdrukkelijke bevestiging van de gebruiker (besluit BTW-HIST-1, zie docs/BEKENDE-BEPERKINGEN.md). De status blijft te-valideren tot de rij volgens de werkwijze van docs/BTW-CODES-VERIFICATIE.md als geheel is afgesloten.
```

### Rij A — 2026-01-01 t/m 9999-12-31

| Kolom | Waarde |
|---|---|
| code | `INKOOP-EU-DIENST-21` |
| naam | Inkoop dienst uit andere EU-lidstaat - btw verlegd 21% |
| tarief | 21% |
| categorie | inkoop |
| rubriek_btw_aangifte | 4b |
| voorbelasting_aftrekbaar | ja |
| btw_aangifte | verlegd |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - aftrek art. 15 lid 1 onderdeel c onder 2 |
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
| rubriek_btw_aangifte | `4b` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 15: diensten van een ondernemer uit een ander EU-land die de btw naar de afnemer heeft verlegd horen in 4b. Diensten aan onroerende zaken gaan naar 2a. |
| basisregel | `art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - aftrek art. 15 lid 1 onderdeel c onder 2` | **bevestigd** | Art. 6 lid 1 geeft voor een dienst aan een handelende ondernemer de plaats van de afnemer. Art. 12 lid 2 wijst de heffing aan de Nederlandse afnemer met een Nederlands btw-id; art. 12 lid 3 doet dat voor de overige gevallen waarin de afnemer een in Nederland gevestigde ondernemer of een Nederlands lichaam is. Art. 15 lid 1 onderdeel c onder 2 geeft de aftrek. |
| geldig_van | `2026-01-01` | **bevestigd** | De toestand 1-1-2026 kent dezelfde artikelen; de rij begint op de jaargrens en sluit aan op 2025-12-31. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 20-11-2026 is geen einddatum bekend; een wijziging hoort een nieuwe rij te worden (I3). |
| voorbelasting_aftrekbaar | `ja` | **bevestigd als hoofdregel** | Art. 15 lid 1 onderdeel c onder 2. De algemene uitsluitingen (privé, BUA, KOR) blijven buiten deze code. |
| btw_aangifte | `verlegd` | **bevestigd** | De dienst is in 4b aangegeven en dezelfde btw wordt in 5b als voorbelasting afgetrokken; de code is geen gewone binnenlandse inkoop. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1: de belasting wordt berekend over de vergoeding. Bij de verlegging is de factuurwaarde de vergoeding. |
| categorie | `inkoop` | **bevestigd** | De code staat aan de inkoopkant; de afnemer is de Nederlandse ondernemer. |
| peilregel | `verschuldigdheid` | **bevestigd voor de hoofdregel** | Art. 13 lid 1 onderdeel a bepaalt dat de btw voor een dienst als bedoeld in art. 12 lid 2 verschuldigd wordt op het tijdstip waarop de dienst wordt verricht. De Toelichting 2026 p. 15 zegt hetzelfde voor intracommunautaire diensten. Voor de variant van art. 12 lid 3 noemt de wet die uitzondering niet; zie D21-4. |
| naam | `Inkoop dienst uit andere EU-lidstaat - btw verlegd 21%` | **bevestigd** | De naam beschrijft de inkoop, de EU-herkomst, het 21%-tarief en de verlegging. |
| opmerking | zie rij A | **bevestigd, met een interne verwijzing** | De fiscale kern (4b, 5b, tijdvak van de dienst en uitzondering voor onroerende zaken) is juist. RA-02, KV-D1 en BTWC-02 zijn interne verwijzingen en zijn hier niet zelfstandig tegen een fiscale bron gelegd. |

### Rij B (2020-2025)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `21%` | **bevestigd** | Art. 9 lid 1 in de toestanden 1-1-2020 tot en met 1-1-2025; het tarief is in de periode niet gewijzigd. |
| rubriek_btw_aangifte | `4b` | **bevestigd** | De rubriekentabel 2020-2025 is voor 4b `geverifieerd`; de Toelichtingen van die jaren noemen diensten uit andere EU-landen met verlegging in 4b. |
| basisregel | zie rij A | **bevestigd** | Art. 6 lid 1, 12 lid 2 en 12 lid 3 zijn in de toestanden 2020-01-01 tot en met 2025-01-01 gelijk. Art. 15 lid 1 onderdeel c onder 2 is in die toestanden gelijk. |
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
Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 6 lid 1, art. 12 lid 2 en 3, art. 8 lid 1, art. 9 lid 1, art. 13 lid 1 onderdeel a en art. 15 lid 1 onderdeel c onder 2, en de Toelichting btw-aangifte 2026 p. 15. Het 21%-tarief, rubriek 4b, de verlegging, de aftrek in 5b en het tijdvak van de dienst zijn bevestigd. Diensten aan onroerende zaken gaan naar 2a. Zie docs/btw-verificatie/INKOOP-EU-DIENST-21.md.
```

**Rij B:**

```
Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 6 lid 1, art. 12 lid 2 en 3, art. 8 lid 1, art. 9 lid 1, art. 13 lid 1 onderdeel a en art. 15 lid 1 onderdeel c onder 2 in de toestanden 2020-01-01 tot en met 2026-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Het 21%-tarief, rubriek 4b, de verlegging, de aftrek in 5b en het tijdvak van de dienst zijn voor 2020-2025 bevestigd. Zie docs/btw-verificatie/INKOOP-EU-DIENST-21.md.
```

---

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 6 lid 1 (plaats van dienst), 8 lid 1 (vergoeding), 9 lid 1 (21%), 12 lid 2 en 3 (verlegging), 13 lid 1 onderdeel a (tijdstip) en 15 lid 1 onderdeel c onder 2 (aftrek). | 20-11-2026 |
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) | Dezelfde artikelen in de oude toestand. | 20-11-2026 |
| [Wet OB 1968, toestanden 1-1-2021 tot en met 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Art. 6, 12 en 15 zijn in die toestanden gelijk. | 20-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 15: diensten uit een ander EU-land met verlegging in 4b, behalve onroerende zaken (2a); de btw in 5b; het tijdvak van de dienst is bepalend. | 20-11-2026 |
| `data/belasting/btw-aangifte-rubrieken.csv` | 4b en 5b zijn voor 2020-2026 `geverifieerd`; 4b noemt diensten uit andere EU-landen met verlegging. | 20-11-2026 |
| `docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md` tot en met `RUBRIEKEN-2024-2025.md` | De rubriek 4b is voor 2020-2025 per jaar gestaafd. | 20-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| D21-1 | De 2026-opmerking noemt geen rapportpad. | rij A | Bij de statuswissel moet de bron worden toegevoegd; de regel in §4 doet dat. | LOW | REPORTED |
| D21-2 | De historische opmerking eindigt met “De status blijft te-valideren”. | rij B | Na de statuswissel is die volzin niet meer juist; de regel in §4 vervangt haar. | LOW | REPORTED |
| D21-3 | De opmerking noemt interne verwijzingen (RA-02, KV-D1, BTWC-02) zonder fiscale bron. | rij A | De fiscale velden zijn wel bevestigd; de interne verwijzingen zijn geen onderdeel van deze broncontrole. | INFORMATIONAL | REPORTED |
| D21-4 | De wet koppelt het tijdstip “dienst verricht” in art. 13 lid 1 onderdeel a aan art. 12 lid 2. Voor de variant van art. 12 lid 3 noemt de wet die uitzondering niet. | rij A en B; art. 13 lid 1 onderdeel a | De officiële Toelichting noemt voor intracommunautaire diensten het tijdvak van de dienst. De afwijkende wettelijke route voor art. 12 lid 3 verdient een aparte noot; de rubriek 4b/5b verandert daardoor niet. | LOW | REPORTED |
