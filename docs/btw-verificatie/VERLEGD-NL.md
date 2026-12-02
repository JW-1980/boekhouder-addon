# VERLEGD-NL — verificatie van de btw-code

> **Achterhaald op 1 november 2026 (na dit rapport).** De rubriek over 2020-2023 is alsnog
> gestaafd in [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5. De conclusie hieronder dat de
> historische rij `te-valideren` blijft, vervalt daarmee; de rij staat op `geverifieerd`. De velden
> en bronnen in dit rapport blijven ongewijzigd geldig.

**Code in de tabel:** `VERLEGD-NL` · **Geraadpleegd:** 1 november 2026 · **Rijen in de tabel:** 2 (2026 en 2020-2025)
**Werkwijze:** `docs/BTW-CODES-VERIFICATIE.md`. **Tabel:** `data/btw/btw-codes-2026.csv` (regels 36 en 53).

> **Naamverschil.** De opdracht noemde `VERLEGGING-NL`; die code bestaat niet in de tabel. Er is gegrepd op
> `VERLEGGING` en `VERLEGD`; de enige verkoopcode voor binnenlandse verlegging is **`VERLEGD-NL`**. De oude code
> `HOOG-VERLEGGING-21` is volgens de `opmerking` vervangen en staat niet meer in het bestand.

## 1. De huidige rij(en)

```csv
VERLEGD-NL;Levering of dienst in Nederland - btw verlegd naar de afnemer;verlegd;verkoop;1e;nee;n.v.t.;factuur;Wet OB 1968 art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 en art. 24ba lid 1 en art. 24bb - factuur art. 35a lid 1 onderdeel d en m;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Omzet in rubriek 1e zonder btw bij de verkoper. De afnemer geeft de btw aan in 2a. Op de factuur de vermelding btw verlegd en het btw-identificatienummer van de afnemer (art. 35a lid 1 onderdeel d en m - Uitvoeringsbesluit OB 1968 art. 24b lid 6). Alleen in de aangewezen gevallen: onderaanneming in de bouw (art. 24b) - levering van onroerende zaak met keuze - goud - mobiele telefoons en geïntegreerde schakelingen en spelcomputers en tablets en laptops vanaf 10.000 euro per levering per soort - telecommunicatiediensten - gas- en elektriciteitscertificaten - emissierechten - executieverkoop (art. 24ba lid 1) - afval en oude materialen en schroot (art. 24bb). EU-diensten en EU-goederen gebruiken NUL-ICP-DIENST en NUL-ICP-GOED. Vervangt HOOG-VERLEGGING-21 (besluit RA-10 en C1).
VERLEGD-NL;Levering of dienst in Nederland - btw verlegd naar de afnemer;verlegd;verkoop;1e;nee;n.v.t.;factuur;Wet OB 1968 art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 en art. 24ba lid 1 en art. 24bb - factuur art. 35a lid 1 onderdeel d en m;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BTWC-03 (R2-BTW-P8) met de waarden van de 2026-rij. Tarief en basisregel gecontroleerd tegen Wet OB 1968 toestanden 2020-01-01 t/m 2025-01-01. Rubriek 2024-2025 volgens de Toelichting btw-aangifte. Rubriek 2020-2023 ONBEKEND (O23).
```

## 2. De vijf velden die de status `geverifieerd` dragen

| Veld | Waarde in de tabel | Oordeel | Bron en bewijs (1 november 2026) |
|---|---|---|---|
| `tarief` | `verlegd` | **bevestigd** | Art. 12 lid 5 Wet OB: "In bij algemene maatregel van bestuur aan te wijzen gevallen wordt ... de belasting ... geheven van degene aan wie de levering wordt verricht of de dienst wordt verleend." De verleggingsregeling laat het tarief van de prestatie onverlet; er wordt alleen geen btw aan de afnemer in rekening gebracht. |
| `rubriek_btw_aangifte` | `1e` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 12, bij 1e: "leveringen van goederen en diensten waarbij de btw verlegd is naar een andere ondernemer". Ook *Hoe werkt btw verleggen?*: "Hebt u de btw verlegd naar een Nederlandse afnemer? Dan vult u de omzet in bij rubriek 1e". |
| `basisregel` | `art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 en art. 24ba lid 1 en art. 24bb - factuur art. 35a lid 1 onderdeel d en m` | **bevestigd** | Art. 24b lid 5 Uitvoeringsbesluit: "Als gevallen als zijn bedoeld in artikel 12, vijfde lid, van de wet worden aangewezen de gevallen waarin: a. een onderaannemer een in het eerste lid, onderdeel b, bedoeld werk geheel of gedeeltelijk uitvoert; b. een werknemer ... ter beschikking is gesteld". Art. 24ba lid 1: onroerende zaak met keuze (onderdeel a), goud of halffabrikaat ≥ 325/1000 (b), beleggingsgoud met keuzerecht (c), executie (d en e), emissierechten (f), mobiele telefoons, geïntegreerde schakelingen, spelcomputers, tablets en laptops vanaf € 10 000 per levering per soort (g), telecommunicatiediensten (h), gas- en elektriciteitscertificaten (i). Art. 24bb lid 1: afval, oude materialen en schroot. Art. 35a lid 1 onderdeel d: het btw-id van de afnemer "waaronder hij ... heeft afgenomen waarvoor hij tot voldoening van de belasting is gehouden"; onderdeel m: "de vermelding «btw verlegd»". |
| `geldig_van` / `geldig_tot` (2026-rij) | `2026-01-01` / `9999-12-31` | **bevestigd** | Art. 12 lid 5, art. 35a lid 1 onderdeel d en m en de drie besluitartikelen zijn op 1-1-2026 letterlijk gelijk aan 1-1-2025, 1-1-2021 en 1-1-2020. `9999-12-31` is de sentinel "geen einddatum". |
| `geldig_van` / `geldig_tot` (2020-2025-rij) | `2020-01-01` / `2025-12-31` | **bevestigd** | Idem. Nieuw ten opzichte van BTWC-03: ook de **drie besluitartikelen** zijn op 1-1-2020 en 1-1-2021 vergeleken, niet alleen de wet. |
| `voorbelasting_aftrekbaar` | `nee` | **bevestigd** | Kolombetekenis: op deze factuur staat geen btw, dus er is niets af te trekken (vergelijk `HOOG-21` = `nee`). De afnemer trekt de verlegde btw af op grond van art. 15 lid 1 onderdeel c onder 2°; zie `INKOOP-VERLEGD-NL-21`. |

**Uitkomst:** alle vijf bevestigd voor de 2026-rij. Voor de 2020-2025-rij zijn tarief, basisregel, datums en aftrekbaarheid bevestigd; de rubriek is niet over de volle periode te bevestigen (§4).

## 3. Overige kolommen (niet de poort, wel gemeld)

| Veld | Oordeel | Toelichting |
|---|---|---|
| `grondslag` = `factuur` | **bevestigd** | De omzet is de vergoeding die op de factuur staat; bij verlegging wordt alleen de btw niet in rekening gebracht. |
| `peilregel` = `verschuldigdheid` | **ONBEKEND** | Voor de verkoper is er geen verschuldigdheid (de btw wordt van de afnemer geheven). Hoe de rekenkern het tijdvak bepaalt, heb ik niet onderzocht. |
| `opmerking` "Op de factuur de vermelding btw verlegd en het btw-id van de afnemer (**Uitvoeringsbesluit OB 1968 art. 24b lid 6**)" | **afwijkend (bronverwijzing)** | Art. 24b lid 6 zegt alleen: "Indien het vijfde lid van toepassing is, dient op de uit te reiken factuur te worden vermeld: btw verlegd." Het btw-id staat in **art. 35a lid 1 onderdeel d** van de wet. De rest van de zin en de verwijzing "(art. 35a lid 1 onderdeel d en m)" kloppen wel. |
| `opmerking` "goud" | **bevestigd, onvolledig** | Art. 24ba lid 1 onderdeel b gaat over "goud of een halffabrikaat met een zuiverheid van ten minste 325/1000"; de drempel ontbreekt in de tekst. |
| `opmerking` lijst van gevallen | **bevestigd** | Alle genoemde gevallen zijn in art. 24b, 24ba lid 1 en 24bb terug te vinden, inclusief "vanaf 10.000 euro per levering per soort" (art. 24ba lid 1 onderdeel g, "€ 10 000 of meer per levering per soort goed, de omzetbelasting niet daaronder begrepen"). |
| `opmerking` "EU-diensten en EU-goederen gebruiken NUL-ICP-DIENST en NUL-ICP-GOED" | **bevestigd** | Grensoverschrijdende B2B-diensten en intracommunautaire leveringen vallen onder 3b en de opgaaf ICP, niet onder de binnenlandse verlegging (1e/2a). |

## 4. Wat ik niet heb gecontroleerd

- De wettekst en het besluit zijn vergeleken op **1-1-2020, 1-1-2021, 1-1-2025 en 1-1-2026**; 2022, 2023 en 2024 niet als losse jaargang.
- De officiële *Toelichting btw-aangifte* 2020-2023 is in deze sessie niet gevonden; de rubriek over die jaren blijft **ONBEKEND** (O23).
- Niet onderzocht: de uitzondering van art. 24b lid 7 (werk dat geheel of grotendeels op de vestigingsplaats van de onderaannemer wordt verricht) en de samenloop met de KOR.

## 5. Bevindingen (rapportformat §8.4)

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| V-1 | De `opmerking` schrijft de btw-id-verplichting toe aan Uitvoeringsbesluit art. 24b lid 6, dat alleen "btw verlegd" voorschrijft | Art. 24b lid 6 Uitvoeringsbesluit; art. 35a lid 1 onderdeel d Wet OB | Verkeerde bronverwijzing in gebruikersgerichte tekst; de verplichting zelf klopt | LOW | REPORTED | Verwijzing naar art. 35a lid 1 onderdeel d verplaatsen (tekst in §7) |
| V-2 | De drempel "ten minste 325/1000" ontbreekt bij "goud" | Art. 24ba lid 1 onderdeel b | Een levering van laagwaardig goud wordt ten onrechte als verlegging behandeld | LOW | REPORTED | Aanvullen in `opmerking` |
| V-3 | De 2020-2025-rij kan niet mee naar `geverifieerd` zolang de rubriek voor 2020-2022 ONBEKEND is | O23 in de rij zelf; geen officiële toelichting 2020-2023 gevonden | R03 blijft blokkeren voor historische tijdvakken | MEDIUM | REPORTED | Laten staan tot een jaargang is gevonden of O23 als besluit is genomen |
| V-4 | De uitzondering van art. 24b lid 7 staat niet in de `opmerking` | Art. 24b lid 7 | Werk dat geheel of grotendeels bij de onderaannemer wordt verricht, is niet verlegd; de app kan dat nu niet herkennen | INFORMATIONAL | REPORTED | Overwegen als aparte controle |

## 6. Eindoordeel

- **Rij 2026-01-01 t/m 9999-12-31: mag naar `geverifieerd`.** Tarief, rubriek, basisregel, geldigheidsdatums en aftrekbaarheid zijn alle vijf bevestigd. De twee tekstbevindingen (V-1, V-2) zijn tekstverbeteringen in `opmerking` en blokkeren de status niet, mits de nieuwe `opmerking` uit §7 wordt gebruikt.
- **Rij 2020-01-01 t/m 2025-12-31: mag niet naar `geverifieerd`**, omdat de rubriek voor 2020-2022 ONBEKEND is. De rij blijft `te-valideren`. Wel nieuw bewijs: de basisregel is nu ook voor het **Uitvoeringsbesluit** op 1-1-2020 en 1-1-2021 bevestigd, niet alleen voor de wet.

## 7. Exacte `opmerking` bij statuswissel (rij 2026)

Eén regel, zonder puntkomma (D5 in `CLAUDE.md` §0.7):

```
Geverifieerd 1 november 2026 tegen Toelichting btw-aangifte 2026 p. 12, Wet OB 1968 art. 12 lid 5, art. 15 lid 1 onderdeel c onder 2 en art. 35a lid 1 onderdeel d en m (tekst 1 januari 2026, gelijk op 1 januari 2025, 1 januari 2021 en 1 januari 2020) en Uitvoeringsbesluit OB 1968 art. 24b lid 5, art. 24ba lid 1 en art. 24bb. Tarief verlegd en rubriek 1e bevestigd. Omzet in rubriek 1e zonder btw bij de verkoper en de afnemer geeft de btw aan in 2a. Op de factuur de vermelding btw verlegd op grond van art. 24b lid 6 van het besluit en het btw-identificatienummer van de afnemer op grond van art. 35a lid 1 onderdeel d van de wet. Alleen in de aangewezen gevallen: onderaanneming in de bouw en het uitlenen van personeel daarvoor (art. 24b) - levering van onroerende zaak met keuze - goud of een halffabrikaat met een zuiverheid van ten minste 325/1000 en beleggingsgoud met keuzerecht - mobiele telefoons en geïntegreerde schakelingen en spelcomputers en tablets en laptops vanaf 10.000 euro per levering per soort - telecommunicatiediensten - gas- en elektriciteitscertificaten - emissierechten - executieverkoop (art. 24ba lid 1) - afval en oude materialen en schroot (art. 24bb). Niet verlegd als het werk geheel of grotendeels op de vestigingsplaats van de onderaannemer wordt verricht (art. 24b lid 7). EU-diensten en EU-goederen gebruiken NUL-ICP-DIENST en NUL-ICP-GOED. Vervangt HOOG-VERLEGGING-21 (besluit RA-10 en C1).
```

## 8. Bronnen (geraadpleegd 1 november 2026)

- Belastingdienst, *Toelichting bij de btw-aangifte (omzetbelasting) 2026*, p. 12, 13 en 15 — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf
- Belastingdienst, *Toelichting btw-aangifte 2025* — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t53fd.pdf
- Belastingdienst, *Toelichting btw-aangifte 2024* — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t42fd.pdf
- Belastingdienst, *Hoe werkt btw verleggen?* — https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/waarover_btw_berekenen/verleggingsregeling/hoe_werkt_btw_verleggen
- Wet OB 1968, tekst 1-1-2026 — https://wetten.overheid.nl/BWBR0002629/2026-01-01 (art. 12, 15, 35a)
- Wet OB 1968, tekst 1-1-2025, 1-1-2021 en 1-1-2020 — https://wetten.overheid.nl/BWBR0002629/2025-01-01 · /2021-01-01 · /2020-01-01
- Uitvoeringsbesluit OB 1968, tekst 1-1-2026 — https://wetten.overheid.nl/BWBR0002633/2026-01-01 (art. 24b, 24ba, 24bb)
- Uitvoeringsbesluit OB 1968, tekst 1-1-2025, 1-1-2021 en 1-1-2020 — https://wetten.overheid.nl/BWBR0002633/2025-01-01 · /2021-01-01 · /2020-01-01

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23; de status
is in die levering niet gewijzigd. Deze notitie beschrijft de stand van 1-11-2026.
