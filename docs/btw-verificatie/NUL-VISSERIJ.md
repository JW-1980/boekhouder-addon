# Verificatie van de btw-code `NUL-VISSERIJ`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **21 november 2026**. De rij is in deze ronde op `geverifieerd` gezet.

**Werkwijze.** Voor beide rijen zijn tarief, rubriek, basisregel, geldigheidsdatums en
aftrekbaarheid tegen de bron gelegd. Tabel II is in de toestanden 2020-01-01 tot en met
2026-01-01 gelezen. De Toelichting btw-aangifte 2026 p. 12 is gelezen voor rubriek 1e. De
historische rij is op 22-11-2026 toegevoegd.

---

## 1. De rij

```csv
NUL-VISSERIJ;Visserij en bevoorrading zeeschepen;0%;verkoop;1e;nee;n.v.t.;factuur;Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 3 en 4 en onderdeel b post 1;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 21-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 3 en 4 en onderdeel b post 1 en de Toelichting btw-aangifte 2026 p. 12. Nultarief voor bevoorrading en diensten aan zeeschepen, rubriek 1e zonder btw-bedrag. Zie docs/btw-verificatie/NUL-VISSERIJ.md.
NUL-VISSERIJ;Visserij en bevoorrading zeeschepen;0%;verkoop;1e;nee;n.v.t.;factuur;Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 3 en 4 en onderdeel b post 1;2020-01-01;2025-12-31;verschuldigdheid;geverifieerd;Geverifieerd 22-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 3 en 4 en onderdeel b post 1 in de toestanden 2020-01-01 tot en met 2026-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Nultarief voor bevoorrading en diensten aan zeeschepen, rubriek 1e zonder btw-bedrag. Zie docs/btw-verificatie/NUL-VISSERIJ.md.
```

---

## 2. Uitkomst per veld

Geraadpleegd op **21 november 2026**.

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `0%` | **bevestigd** | Art. 9 lid 2 onderdeel b Wet OB 1968 jo. tabel II. Tabel II onderdeel a post 3 noemt de bevoorrading van schepen die voor 70% of meer op volle zee varen, waaronder schepen voor de visserijactiviteit; post 4 noemt de schepen en de voorwerpen die voor hun exploitatie dienen. Onderdeel b post 1 noemt de diensten aan die schepen. |
| rubriek_btw_aangifte | `1e` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 12: 1e is voor goederen en diensten in Nederland tegen het 0%-tarief of die niet bij u belast zijn. |
| basisregel | `art. 9 lid 2 onderdeel b jo. tabel II a 3 en 4 en b 1` | **bevestigd** | De drie posten zijn in de tabel en in de wettekst gevonden. |
| geldig_van | `2026-01-01` | **bevestigd** | De code is in 2026 ingevoerd; er is geen historische rij. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 21-11-2026 is geen einddatum bekend. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd voor de factuur** | De leverancier brengt geen btw in rekening. Dat de 0%-prestatie voor de ondernemer een belaste handeling is en de voorbelasting op zijn kosten dus niet beperkt, is een aparte regel en raakt deze kolom niet. |
| btw_aangifte | `n.v.t.` | **bevestigd** | Er is geen btw-bedrag; 1e is de informatieve rubriek. |
| grondslag | `factuur` | **bevestigd** | De factuurwaarde is de omzet in 1e. |
| categorie | `verkoop` | **bevestigd** | De code staat aan de verkoopkant. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | De 0%-levering volgt het gewone boekdatumtijdvak. |
| naam | `Visserij en bevoorrading zeeschepen` | **bevestigd** | De naam dekt de posten a3/a4 en b1. |
| opmerking | zie rij | **bevestigd** | “Nultarief, geen vrijstelling” is juist. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **2026** | **mag naar `geverifieerd`.** De vijf velden en de rubricering zijn bevestigd. |
| **2020-2025** | **mag naar `geverifieerd`.** Dezelfde posten zijn in alle toestanden gevonden; de historische rij is toegevoegd. |

**Voor de code als geheel:** beide rijen mogen naar `geverifieerd`.

---

## 4. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 9 lid 2 onderdeel b (0% voor tabel II). | 21-11-2026 |
| [Tabel II, toestand 1-1-2026](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=II&z=2026-01-01&g=2026-01-01) | Onderdeel a post 3 en 4 en onderdeel b post 1. | 21-11-2026 |
| [Tabel II, toestand 1-1-2020](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=II&z=2020-01-01&g=2020-01-01) | Dezelfde posten zijn in 2020 gevonden. | 21-11-2026 |
| [Tabel II, toestanden 1-1-2021 tot en met 1-1-2025](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=II&z=2025-01-01&g=2025-01-01) | Dezelfde posten zijn in 2021-2025 gevonden. | 22-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 12: 1e voor 0%-prestaties of niet bij u belaste prestaties. | 21-11-2026 |
| `data/belasting/btw-aangifte-rubrieken.csv` | 1e is voor 2020-2026 `geverifieerd`. | 21-11-2026 |

---

## 5. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| V2-1 | Er was geen historische rij voor 2020-2025, terwijl de tabel II-posten in 2020 bestonden. | historische rij; tabel II 2020-2025 | Opgelost op 22-11-2026. | MEDIUM | **RESOLVED** |
| V2-2 | De code noemt de drie tabel II-posten; de toepassing hangt af van de 70%-vaart op volle zee en het soort schip. | tabel II a3/a4/b1 | De gebruiker moet de voorwaarden per schip controleren; dat is inherent aan de post. | INFORMATIONAL | **REPORTED** |
