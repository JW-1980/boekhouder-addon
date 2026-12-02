# Verificatie van de btw-code `NUL-ZONNEPANELEN`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **22 november 2026**. Beide rijen gaan naar `geverifieerd`.

**Werkwijze.** Voor beide rijen zijn tarief, rubriek, basisregel, geldigheidsdatums en
aftrekbaarheid tegen de bron gelegd. Tabel II is in de toestanden 2023-01-01 tot en met
2026-01-01 nagelezen. De beleidsbesluiten van 16-06-2023 (2023-2024) en 21-11-2024 (2025-2026)
zijn gelezen. De encodingfout in de 2026-opmerking is gecorrigeerd.

---

## 1. De rijen

```csv
NUL-ZONNEPANELEN;Zonnepanelen op of bij een woning - levering en installatie;0%;verkoop;1e;nee;n.v.t.;factuur;Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 10 en onderdeel b post 7 - Uitvoeringsbesluit OB 1968 art. 12 lid 1;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 22-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 10 en onderdeel b post 7, Uitvoeringsbesluit OB 1968 art. 12 lid 1, het Besluit van 21-11-2024 nr. 2024-29602 en de Toelichting btw-aangifte 2026 p. 12. Het 0%-tarief geldt voor panelen op of in de onmiddellijke nabijheid van een woning, met de direct noodzakelijke onderdelen en montage, rubriek 1e zonder btw-bedrag. Zie docs/btw-verificatie/NUL-ZONNEPANELEN.md.
NUL-ZONNEPANELEN;Zonnepanelen op of bij een woning - levering en installatie;0%;verkoop;1e;nee;n.v.t.;factuur;Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 10 en onderdeel b post 7 - Uitvoeringsbesluit OB 1968 art. 12 lid 1;2023-01-01;2025-12-31;verschuldigdheid;geverifieerd;Geverifieerd 22-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 10 en onderdeel b post 7, Uitvoeringsbesluit OB 1968 art. 12 lid 1, het Besluit van 16-06-2023 nr. 2023-6393 voor 2023-2024 en het Besluit van 21-11-2024 nr. 2024-29602 voor 2025-2026, de rubriekentabel 2023-2025 en de Toelichting btw-aangifte van die jaren. Het 0%-tarief geldt voor panelen op of in de onmiddellijke nabijheid van een woning, met de direct noodzakelijke onderdelen en montage, rubriek 1e zonder btw-bedrag. Zie docs/btw-verificatie/NUL-ZONNEPANELEN.md.
```

---

## 2. Uitkomst per veld

### Rij A (2026)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `0%` | **bevestigd** | Art. 9 lid 2 onderdeel b jo. tabel II a10 en b7. |
| rubriek_btw_aangifte | `1e` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 12: 1e is voor 0%-prestaties of niet bij u belaste prestaties. De toelichting noemt zonnepanelen niet afzonderlijk; de algemene regel is toepasselijk. |
| basisregel | `art. 9 lid 2b jo. tabel II a10 en b7 - Uitvoeringsbesluit art. 12 lid 1` | **bevestigd** | Tabel II a10 noemt de levering van zonnepanelen en zonnepanelen als dakbedekking, bestemd voor installatie op of in de onmiddellijke nabijheid van woningen. b7 noemt de installatie. Uitvoeringsbesluit art. 12 lid 1 eist dat de toepasselijkheid uit boeken en bescheiden blijkt. |
| geldig_van / geldig_tot | 2026 / 9999 | **bevestigd** | De code is in 2026 geldig; geen einddatum bekend. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd voor de factuur** | De verkoper brengt geen btw in rekening; de kolom gaat over de inkoopkant. |
| btw_aangifte | `n.v.t.` | **bevestigd** | Geen btw-bedrag; 1e is de informatieve rubriek. |
| grondslag | `factuur` | **bevestigd** | De factuurwaarde is de omzet in 1e. |
| categorie | `verkoop` | **bevestigd** | De code staat aan de verkoopkant. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | De 0%-levering volgt het gewone boekdatumtijdvak. |
| naam | `Zonnepanelen op of bij een woning - levering en installatie` | **bevestigd** | De naam dekt a10 en b7. |
| opmerking | zie rij | **bevestigd** | De reikwijdte, de direct noodzakelijke onderdelen en de uitsluitingen zijn juist. De encodingfout is weg. |

### Rij B (2023-2025)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `0%` | **bevestigd** | Tabel II a10 en b7 zijn in 2023-2025 gelijk. |
| rubriek_btw_aangifte | `1e` | **bevestigd** | De rubriekentabel 2023-2025 is voor 1e `geverifieerd`; de algemene regel geldt. |
| basisregel | zie rij A | **bevestigd** | Dezelfde posten en art. 12 lid 1. |
| geldig_van / geldig_tot | 2023 / 2025 | **bevestigd** | Het nultarief geldt vanaf 1-1-2023; de toestand 2026 sluit aan. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd voor de factuur** | Als rij A. |
| btw_aangifte | `n.v.t.` | **bevestigd** | Als rij A. |
| grondslag | `factuur` | **bevestigd** | Als rij A. |
| categorie | `verkoop` | **bevestigd** | Als rij A. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | Als rij A. |
| naam | als rij A | **bevestigd** | Als rij A. |
| opmerking | zie rij B | **bevestigd** | De bronopmerking noemt de twee beleidsbesluiten en het rapport. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **2026** | **mag naar `geverifieerd`.** De vijf velden en de rubricering zijn bevestigd. |
| **2023-2025** | **mag naar `geverifieerd`.** Dezelfde velden zijn voor de hele periode bevestigd; de reikwijdte is met beide beleidsbesluiten gecontroleerd. |

**Voor de code als geheel:** beide rijen mogen naar `geverifieerd`.

---

## 4. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 9 lid 2 onderdeel b (0% voor tabel II). | 22-11-2026 |
| [Tabel II, toestand 1-1-2026](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=II&z=2026-01-01&g=2026-01-01) | a10 (zonnepanelen) en b7 (installatie). | 22-11-2026 |
| [Tabel II, toestanden 1-1-2023 tot en met 1-1-2025](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=II&z=2025-01-01&g=2025-01-01) | Dezelfde posten in 2023-2025. | 22-11-2026 |
| [Uitvoeringsbesluit OB 1968 art. 12 lid 1](https://wetten.overheid.nl/BWBR0002633/2026-01-01/0/Tekst) | Het nultarief geldt alleen als de toepasselijkheid uit boeken en bescheiden blijkt. | 22-11-2026 |
| [Besluit 16-06-2023, nr. 2023-6393](https://zoek.officielebekendmakingen.nl/stcrt-2023-17463.html) | Beleid voor 2023-2024: reikwijdte, bewijs, onderdelen en uitsluitingen. | 22-11-2026 |
| [Besluit 21-11-2024, nr. 2024-29602](https://zoek.officielebekendmakingen.nl/stcrt-2024-38565.html) | Beleid voor 2025-2026: dezelfde reikwijdte, geactualiseerd voor de KOR. | 22-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 12: 1e voor 0%-prestaties of niet bij u belaste prestaties. | 22-11-2026 |
| `data/belasting/btw-aangifte-rubrieken.csv` | 1e is voor 2023-2026 `geverifieerd`. | 22-11-2026 |

---

## 5. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| Z1-1 | De 2026-opmerking bevatte een encodingfout (`ge�ntegreerde`). | rij A | Opgelost. | LOW | **RESOLVED** |
| Z1-2 | De historische opmerking zei dat het besluit voor 2023-2024 niet was gelezen. | rij B | Opgelost met Stcrt. 2023, 17463. | MEDIUM | **RESOLVED** |
| Z1-3 | Rubriek 1e wordt niet letterlijk bij zonnepanelen genoemd. | Toelichting 2026 p. 12 | De algemene 1e-regel is toepasselijk; een aparte zonnepanelenregel bestaat niet. | LOW | **REPORTED** |
