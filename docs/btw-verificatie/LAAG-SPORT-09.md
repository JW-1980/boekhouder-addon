# Verificatie van de btw-code `LAAG-SPORT-09`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **22 november 2026**. Beide rijen gaan naar `geverifieerd`.

**Werkwijze.** Voor beide rijen zijn tarief, rubriek, basisregel, geldigheidsdatums en
aftrekbaarheid tegen de bron gelegd. Tabel I is in de toestanden 2020-01-01 tot en met 2026-01-01
nagelezen. De basisregel is gecorrigeerd: post 14 staat onder **onderdeel a**, niet onder
onderdeel b.

---

## 1. De rijen

```csv
LAAG-SPORT-09;Sportbeoefening en toegang tot sportwedstrijden - verlaagd tarief;9%;verkoop;1b;nee;betaald;factuur;Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 3 en onderdeel a post 14 onderdeel f;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 22-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 3 en onderdeel a post 14 onderdeel f, en de Toelichting btw-aangifte 2026 p. 11. Het 9%-tarief en rubriek 1b zijn bevestigd. Zonder winstoogmerk is het geven van gelegenheid tot sport vrijgesteld; toegang tot wedstrijden valt niet onder die vrijstelling. Zie docs/btw-verificatie/LAAG-SPORT-09.md.
LAAG-SPORT-09;Sportbeoefening en toegang tot sportwedstrijden - verlaagd tarief;9%;verkoop;1b;nee;betaald;factuur;Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 3 en onderdeel a post 14 onderdeel f;2020-01-01;2025-12-31;verschuldigdheid;geverifieerd;Geverifieerd 22-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 3 en onderdeel a post 14 onderdeel f in de toestanden 2020-01-01 tot en met 2026-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Het 9%-tarief en rubriek 1b zijn voor 2020-2025 bevestigd. Zie docs/btw-verificatie/LAAG-SPORT-09.md.
```

---

## 2. Uitkomst per veld

### Rij A (2026)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Art. 9 lid 2 onderdeel a jo. tabel I. Onderdeel b post 3 noemt het geven van gelegenheid tot sportbeoefening en baden; onderdeel a post 14 onderdeel f noemt toegang tot sportwedstrijden, sportdemonstraties en dergelijke. |
| rubriek_btw_aangifte | `1b` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 11: 1b is voor binnenlandse prestaties tegen 9%. |
| basisregel | `art. 9 lid 2 a jo. tabel I b3 en a14f` | **bevestigd, gecorrigeerd** | De oude tekst zette post 14 onder onderdeel b; post 14 staat onder **onderdeel a**. De verwijzing is nu `onderdeel a post 14 onderdeel f`. |
| geldig_van / geldig_tot | 2026 / 9999 | **bevestigd** | De code is in 2026 geldig; geen einddatum bekend. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd voor de factuur** | De verkoper brengt 9% btw in rekening; de kolom gaat over de aftrek aan de inkoopkant. |
| btw_aangifte | `betaald` | **bevestigd** | De 9% is verschuldigd in 1b. |
| grondslag | `factuur` | **bevestigd** | De vergoeding op de factuur is de grondslag. |
| categorie | `verkoop` | **bevestigd** | De code staat aan de verkoopkant. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | De dienst volgt het gewone tijdvak. |
| naam | `Sportbeoefening en toegang tot sportwedstrijden - verlaagd tarief` | **bevestigd** | De naam dekt beide posten. |
| opmerking | zie rij | **bevestigd** | De vrijstelling zonder winstoogmerk en de uitzondering voor wedstrijden zijn juist. |

### Rij B (2020-2025)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Tabel I b3 en a14f zijn in alle toestanden 2020-2025 gevonden; art. 9 lid 2 onderdeel a is gelijk. |
| rubriek_btw_aangifte | `1b` | **bevestigd** | De rubriekentabel 2020-2025 is voor 1b `geverifieerd`. |
| basisregel | zie rij A | **bevestigd** | Dezelfde posten in alle toestanden; de tekst is gecorrigeerd. |
| geldig_van / geldig_tot | 2020 / 2025 | **bevestigd** | De toestand 1-1-2020 en 1-1-2026 sluiten aan. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd voor de factuur** | Als rij A. |
| btw_aangifte | `betaald` | **bevestigd** | Als rij A. |
| grondslag | `factuur` | **bevestigd** | Als rij A. |
| categorie | `verkoop` | **bevestigd** | Als rij A. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | Als rij A. |
| naam | als rij A | **bevestigd** | Als rij A. |
| opmerking | zie rij B | **bevestigd, maar de statuszin is achterhaald** | De nieuwe opmerking vervangt de slotzin “De status blijft te-valideren”. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **2026** | **mag naar `geverifieerd`.** De vijf velden zijn bevestigd. |
| **2020-2025** | **mag naar `geverifieerd`.** Dezelfde velden zijn voor de hele periode bevestigd. |

**Voor de code als geheel:** beide rijen mogen naar `geverifieerd`.

---

## 4. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 9 lid 2 onderdeel a (9% voor tabel I). | 22-11-2026 |
| [Tabel I, toestand 1-1-2026](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=I&z=2026-01-01&g=2026-01-01) | Onderdeel b post 3 (sport en baden) en onderdeel a post 14 onderdeel f (toegang tot sportwedstrijden). | 22-11-2026 |
| [Tabel I, toestanden 1-1-2020 tot en met 1-1-2025](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=I&z=2025-01-01&g=2025-01-01) | Dezelfde posten zijn in 2020-2025 gevonden. | 22-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 11: 1b voor 9%-prestaties. | 22-11-2026 |
| [Wet OB 1968 art. 11 lid 1 onderdeel e](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | De vrijstelling voor sport door instellingen, met uitzondering van toegang tot wedstrijden en demonstraties. | 22-11-2026 |
| `data/belasting/btw-aangifte-rubrieken.csv` | 1b is voor 2020-2026 `geverifieerd`. | 22-11-2026 |

---

## 5. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| S1-1 | De basisregel zette post 14 onder onderdeel b; post 14 staat onder onderdeel a. | tabel I | De verwijzing was onjuist en is gecorrigeerd. | MEDIUM | **RESOLVED** |
| S1-2 | De historische opmerking zei dat de status `te-valideren` blijft. | rij B | De nieuwe opmerking vervangt die zin. | LOW | **RESOLVED** |
| S1-3 | `VRIJ-SPORT` stond bij de controle nog op `te-valideren`; deze code dekt alleen de belaste sportvariant. | `VRIJ-SPORT`-rapport | Op 23-11-2026 afgerond; de code dekt de vrijgestelde variant, deze code de belaste variant. | INFORMATIONAL | **RESOLVED** |
