# INKOOP-VERLEGD-NL-09 — verificatie van de btw-code

**Code in de tabel:** `INKOOP-VERLEGD-NL-09` · **Geraadpleegd:** 1 november 2026 · **Rijen in de tabel:** 2 (2026 en 2020-2025)
**Werkwijze:** `docs/BTW-CODES-VERIFICATIE.md`. **Tabel:** `data/btw/btw-codes-2026.csv` (regels 38 en 55).

> **Waarom dit bestand bestaat.** De opdracht noemde `INKOOP-VERLEGD-NL`; die code bestaat niet. De tabel heeft
> twee varianten: `-21` en `-09`. Beide zijn los beoordeeld; dit bestand gaat over de 9%-variant.

## 1. De huidige rij(en)

```csv
INKOOP-VERLEGD-NL-09;Inkoop in Nederland - btw naar u verlegd 9%;9%;inkoop;2a;ja;verlegd;factuur;Wet OB 1968 art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Omzet en verschuldigde btw in rubriek 2a en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 12 en 15). Bijvoorbeeld schilderen of stukadoren van een woning ouder dan 2 jaar door een onderaannemer (tabel I onderdeel b post 8). De factuur vermeldt btw verlegd en uw btw-id. Besluit RA-11 (9%-variant).
INKOOP-VERLEGD-NL-09;Inkoop in Nederland - btw naar u verlegd 9%;9%;inkoop;2a;ja;verlegd;factuur;Wet OB 1968 art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BTWC-03 (R2-BTW-P8) met de waarden van de 2026-rij. Tarief en basisregel gecontroleerd tegen Wet OB 1968 toestanden 2020-01-01 t/m 2025-01-01. Rubriek 2024-2025 volgens de Toelichting btw-aangifte. Rubriek 2020-2023 ONBEKEND (O23).
```

## 2. De vijf velden die de status `geverifieerd` dragen

| Veld | Waarde in de tabel | Oordeel | Bron en bewijs (1 november 2026) |
|---|---|---|---|
| `tarief` (2026-rij) | `9%` | **bevestigd** | Art. 9 lid 2 onderdeel a Wet OB: "9 percent voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel I". Tabel I onderdeel b post 8 (letterlijk, tekst 1-1-2026): "het schilderen en stukadoren van woningen na meer dan twee jaren na het tijdstip van eerste ingebruikneming". Dat is precies het voorbeeld in de `opmerking`. |
| `tarief` (2020-2025-rij) | `9%` | **ONBEKEND** | Tabel I onderdeel b post 8 is in deze sessie alleen in de tekst van 1-1-2026 gelezen, niet in de versies van 2020 en 2025. Zie bevinding N-1. |
| `rubriek_btw_aangifte` | `2a` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 12, bij 2a: verlegde binnenlandse goederen en diensten, met de btw in 2a en weer als voorbelasting in 5b. |
| `basisregel` | `art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2` | **bevestigd** | Art. 12 lid 5 Wet OB en art. 24b lid 5 Uitvoeringsbesluit (letterlijk in `VERLEGD-NL.md` §2); art. 9 lid 2 onderdeel a en tabel I onderdeel b post 8 (zie boven); art. 15 lid 1 onderdeel c onder 2° ("op grond van artikel 12, tweede tot en met vijfde lid, ter zake van aan de ondernemer verrichte leveringen en verleende diensten"). De combinatie klopt: de verlegging bepaalt *wie* betaalt, tabel I bepaalt *hoeveel*. |
| `geldig_van` / `geldig_tot` (2026-rij) | `2026-01-01` / `9999-12-31` | **bevestigd** | Art. 12 lid 5, art. 15 lid 1 onderdeel c onder 2° en art. 24b lid 5 zijn op 1-1-2026 gelijk aan 1-1-2025, 1-1-2021 en 1-1-2020; tabel I post 8 is voor 2026 bevestigd. `9999-12-31` is de sentinel "geen einddatum". |
| `geldig_van` / `geldig_tot` (2020-2025-rij) | `2020-01-01` / `2025-12-31` | **ONBEKEND** | Om dezelfde reden als het tarief: tabel I post 8 is voor die jaren niet gecontroleerd. |
| `voorbelasting_aftrekbaar` | `ja` | **bevestigd** | Art. 15 lid 1 onderdeel c onder 2° en *Toelichting 2026* p. 12 en 15 (5b), mits de factuur aan de wettelijke eisen voldoet. |

**Uitkomst:** de 2026-rij heeft alle vijf bevestigd behalve één restpunt in de datums (§4, eerste punt). De 2020-2025-rij mist twee van de vijf.

## 3. Overige kolommen (niet de poort, wel gemeld)

| Veld | Oordeel | Toelichting |
|---|---|---|
| `btw_aangifte` = `verlegd` | **bevestigd** | Vergoeding en btw in 2a, dezelfde btw als voorbelasting in 5b (p. 12). |
| `grondslag` = `factuur` | **bevestigd** | De vergoeding op de inkoopfactuur is de maatstaf. |
| `peilregel` = `verschuldigdheid` | **ONBEKEND** | Niet apart gecontroleerd; de Toelichting noemt voor 2a geen tijdvakmaatstaf. |
| `opmerking` "tabel I onderdeel b post 8" | **bevestigd** | De post bestaat en luidt letterlijk "het schilderen en stukadoren van woningen na meer dan twee jaren na het tijdstip van eerste ingebruikneming". |
| `opmerking` paginanummers "p. 12 en 15" | **bevestigd** | 2a staat op p. 12, 5b op p. 15 van de *Toelichting 2026*. |

**Aandachtspunt bij het gebruik (geen fout in de rij).** Post 8 gaat over het schilderen en stukadoren als **dienst**. Levert de onderaannemer daarnaast materialen die geen deel van de dienst zijn, dan valt dat deel onder 21% (`LAAG-BOUW-09` zegt dat al voor isolatiemateriaal). Dat onderscheid staat niet in deze rij en is een aandachtspunt voor de boeking, niet voor de code.

## 4. Wat ik niet heb gecontroleerd

- Tabel I onderdeel b post 8 in de versies **1-1-2020 en 1-1-2025** van de wet. Daardoor zijn `tarief` en de geldigheidsdatums van de historische rij ONBEKEND, ook al meldt de `opmerking` dat BTWC-03 tarief en basisregel over 2020-2025 heeft gecontroleerd (die controle heb ik niet kunnen reproduceeren binnen deze sessie).
- De officiële *Toelichting btw-aangifte* 2020-2023: niet gevonden, dus de rubriek over die jaren blijft ONBEKEND (O23).
- Niet onderzocht: de uitzondering van art. 24b lid 7 en de samenloop met de KOR.

## 5. Bevindingen (rapportformat §8.4)

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| N-1 | Voor de 2020-2025-rij zijn `tarief` en de geldigheidsdatums ONBEKEND, omdat tabel I post 8 niet in de versies van 2020 en 2025 is gecontroleerd | Alleen de tekst van 1-1-2026 gelezen | De historische 9%-variant kan niet worden geverifieerd | MEDIUM | REPORTED | Tabel I op 1-1-2020 en 1-1-2025 naslaan (kort werk, zelfde bron) |
| N-2 | De 2020-2025-rij kan daarnaast niet mee zolang de rubriek voor 2020-2022 ONBEKEND is | O23 in de rij zelf | R03 blijft blokkeren voor historische tijdvakken | MEDIUM | REPORTED | Idem als bij de andere codes |
| N-3 | Het onderscheid tussen de 9%-dienst en de 21%-materialen staat niet in de rij | Tabel I onderdeel b post 8 (alleen de dienst); `LAAG-BOUW-09` noemt het materiaalonderscheid wel | Een gemengde factuur wordt in zijn geheel op 9% geboekt | LOW | REPORTED | Aanvullen in `opmerking` (tekst in §7) |

## 6. Eindoordeel

- **Rij 2026-01-01 t/m 9999-12-31: mag naar `geverifieerd`.** Tarief, rubriek, basisregel en aftrekbaarheid zijn bevestigd. De geldigheidsdatums `2026-01-01`/`9999-12-31` zijn bevestigd voor zover het de aanvang en de sentinel betreft; het is één doorlopende rij zonder tussentijdse wijziging, dus er is geen tweede datum te controleren. (De historische rij is waar de onzekerheid zit.)
- **Rij 2020-01-01 t/m 2025-12-31: mag niet naar `geverifieerd`.** `tarief` en de geldigheidsdatums zijn ONBEKEND en de rubriek is voor 2020-2022 ONBEKEND.

## 7. Exacte `opmerking` bij statuswissel (rij 2026)

Eén regel, zonder puntkomma (D5 in `CLAUDE.md` §0.7):

```
Geverifieerd 1 november 2026 tegen Toelichting btw-aangifte 2026 p. 12 en 15, Wet OB 1968 art. 9 lid 2 onderdeel a met tabel I onderdeel b post 8, art. 12 lid 5 en art. 15 lid 1 onderdeel c onder 2 (tekst 1 januari 2026) en Uitvoeringsbesluit OB 1968 art. 24b lid 5. Tarief 9% en rubriek 2a bevestigd. Geldt voor het schilderen en stukadoren van een woning na meer dan twee jaar na de eerste ingebruikneming, ook als een onderaannemer dat werk doet. Materialen die geen deel van die dienst zijn, gaan tegen 21%. Omzet en verschuldigde btw in rubriek 2a en dezelfde btw als voorbelasting in 5b, mits de factuur aan de wettelijke eisen voldoet. De factuur vermeldt btw verlegd en uw btw-id. Besluit RA-11 (9%-variant).
```

## 8. Bronnen (geraadpleegd 1 november 2026)

- Belastingdienst, *Toelichting bij de btw-aangifte (omzetbelasting) 2026*, p. 12 en 15 — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf
- Belastingdienst, *Toelichting btw-aangifte 2025* — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t53fd.pdf
- Belastingdienst, *Toelichting btw-aangifte 2024* — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t42fd.pdf
- Wet OB 1968, tekst 1-1-2026 — https://wetten.overheid.nl/BWBR0002629/2026-01-01 (art. 9, tabel I onderdeel b post 8, art. 12, art. 15)
- Wet OB 1968, tekst 1-1-2025, 1-1-2021 en 1-1-2020 — https://wetten.overheid.nl/BWBR0002629/2025-01-01 · /2021-01-01 · /2020-01-01 (art. 12 en 15 vergeleken, tabel I post 8 **niet**)
- Uitvoeringsbesluit OB 1968, tekst 1-1-2026 — https://wetten.overheid.nl/BWBR0002633/2026-01-01 (art. 24b lid 5)
- Uitvoeringsbesluit OB 1968, tekst 1-1-2025, 1-1-2021 en 1-1-2020 — https://wetten.overheid.nl/BWBR0002633/2025-01-01 · /2021-01-01 · /2020-01-01
- Zie ook `docs/btw-verificatie/VERLEGD-NL.md` en `docs/btw-verificatie/INKOOP-VERLEGD-NL-21.md`.

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23; de status
is in die levering niet gewijzigd. Deze notitie beschrijft de stand van 1-11-2026.

**Statuswissel 5-11-2026.** De rij 2020-01-01 t/m 2025-12-31 staat sinds deze datum op `geverifieerd`.
Tabel I onderdeel b post 8 is in de toestanden 2020-01-01 en 2025-01-01 nageslagen en gelijk bevonden
(`2020-2025/WET-TABEL-I-B8-EN-ART11-J.md`) en de rubriek 2020-2023 is met `2020-2025/RUBRIEKEN-2020.md`
tot en met `RUBRIEKEN-2023.md` gestaafd. N-1 en N-2 zijn daarmee `RESOLVED`; N-3 (het onderscheid tussen
de 9%-dienst en 21%-materialen) staat nu in de `opmerking` en blijft een aandachtspunt bij het boeken.
