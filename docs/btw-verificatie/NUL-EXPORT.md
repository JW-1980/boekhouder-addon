# NUL-EXPORT — verificatie van de btw-code

> **Achterhaald op 1 november 2026 (na dit rapport).** De rubriek over 2020-2023 is alsnog
> gestaafd in [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5. De conclusie hieronder dat de
> historische rij `te-valideren` blijft, vervalt daarmee; de rij staat op `geverifieerd`. De velden
> en bronnen in dit rapport blijven ongewijzigd geldig.

**Code:** `NUL-EXPORT` · **Geraadpleegd:** 1 november 2026 · **Rijen in de tabel:** 2 (2026 en 2020-2025)
**Werkwijze:** `docs/BTW-CODES-VERIFICATIE.md`. **Tabel:** `data/btw/btw-codes-2026.csv` (regels 10 en 11).

## 1. De huidige rij(en)

```csv
NUL-EXPORT;Export van goederen buiten EU;0%;verkoop;3a;nee;n.v.t.;factuur;Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 2;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Geen ICP. Aangifte als bewijs bij uitvoer.
NUL-EXPORT;Export van goederen buiten EU;0%;verkoop;3a;nee;n.v.t.;factuur;Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 2;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BV60 met de waarden van de 2026-rij. OA-04: tarief en wettekst 2020-2025 ongewijzigd. Rubriek 2024-2025 bevestigd (BD-TOEL24 en BD-TOEL25). Rubriek 2020-2023 ONBEKEND (O23) - de btw-aangifte over 2020-2023 wordt geweigerd en boeken en export kunnen.
```

## 2. De vijf velden die de status `geverifieerd` dragen

| Veld | Waarde in de tabel | Oordeel | Bron en bewijs (1 november 2026) |
|---|---|---|---|
| `tarief` | `0%` | **bevestigd** | *Goederen met 0% btw*: "U hanteert het 0%-tarief als u bijvoorbeeld goederen levert aan het buitenland"; en *Toelichting 2026* p. 12 waar 1e het 0%-tarief van tabel II noemt met uitzondering van export naar 3a. |
| `rubriek_btw_aangifte` | `3a` | **bevestigd** | *Toelichting 2026* p. 13: "3a Leveringen naar landen buiten de EU (uitvoer) — Vul hier de omzet in van goederen die u hebt uitgevoerd naar landen buiten de EU. Het gaat hier ook om goederen die onder het stelsel van douane-entrepot worden gebracht." |
| `basisregel` | `Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 2` | **bevestigd** | Art. 9 lid 2 onderdeel b (tekst 1-1-2026): "nihil voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel II". Tabel II onderdeel a post 2 (letterlijk): "goederen welke door een ondernemer worden: – uitgevoerd uit de Unie, met uitzondering van goederen welke zijn bestemd voor de bevoorrading in Nederland van vervoermiddelen; – geplaatst onder de regeling douane-entrepot op basis van artikel 237, tweede lid, van het Douanewetboek van de Unie". |
| `geldig_van` / `geldig_tot` (2026-rij) | `2026-01-01` / `9999-12-31` | **bevestigd** | Art. 9 lid 2 onderdeel b en tabel II post 2 zijn op 1-1-2026 letterlijk gelijk aan 1-1-2025 en 1-1-2020. `9999-12-31` is de sentinel "geen einddatum". |
| `geldig_van` / `geldig_tot` (2020-2025-rij) | `2020-01-01` / `2025-12-31` | **bevestigd** | Idem, vergeleken op 1-1-2020 en 1-1-2025. |
| `voorbelasting_aftrekbaar` | `nee` | **bevestigd** | Kolombetekenis: geen btw op de factuur, dus niets af te trekken (vergelijk `HOOG-21` = `nee`). Het nultarief beperkt de aftrek van eigen voorbelasting niet (*Toelichting 2026* p. 15: prestaties met 0% "gelden ook als belaste bedrijfsactiviteiten"). |

**Uitkomst:** alle vijf bevestigd voor de 2026-rij. Voor de 2020-2025-rij geldt dat voor vier van de vijf; de rubriek is niet over de volle periode te bevestigen (§4).

## 3. Overige kolommen (niet de poort, wel gemeld)

| Veld | Oordeel | Toelichting |
|---|---|---|
| `grondslag` = `factuur` | **bevestigd** | De aangifte vraagt "de omzet" van de uitgevoerde goederen (p. 13), dus de factuurwaarde. |
| `peilregel` = `verschuldigdheid` | **ONBEKEND** | Bij een 0%-levering is er geen verschuldigde btw; de Toelichting noemt voor 3a geen tijdvakmaatstaf. Ik heb niet onderzocht hoe de rekenkern `verschuldigdheid` invult (geen code gelezen). |
| `opmerking` "Geen ICP" | **bevestigd** | De opgaaf ICP gaat over intracommunautaire prestaties (levering naar een andere lidstaat), niet over uitvoer naar derde landen. *Toelichting 2026* p. 13 plaatst export in 3a en de ICP bij 3b. |
| `opmerking` "Aangifte als bewijs bij uitvoer" | **bevestigd, maar onduidelijk geformuleerd** | De wet eist dat de aanspraak op het nultarief "uit boeken en bescheiden blijkt" (Uitvoeringsbesluit OB 1968 art. 12 lid 1). Zij schrijft geen specifiek document voor. Zie bevinding E-2. |

## 4. Wat ik niet heb gecontroleerd

- De wettekst is vergeleken op **1-1-2020, 1-1-2025 en 1-1-2026**; 2021 t/m 2024 niet als losse jaargang.
- De officiële *Toelichting btw-aangifte* 2020-2023 is in deze sessie niet gevonden; de rubriek over die jaren blijft **ONBEKEND** (O23).
- Niet onderzocht: de bijzondere regels voor accijnsgoederen, nieuwe vervoermiddelen en margegoederen bij uitvoer (andere codes of buiten scope).

## 5. Bevindingen (rapportformat §8.4)

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| E-1 | De 2020-2025-rij kan niet mee naar `geverifieerd` zolang de rubriek voor 2020-2022 ONBEKEND is | O23 in de rij zelf; geen officiële toelichting 2020-2023 gevonden | R03 blijft blokkeren voor historische tijdvakken | MEDIUM | REPORTED | Laten staan tot een jaargang van de toelichting is gevonden of O23 als besluit is genomen |
| E-2 | "Aangifte als bewijs bij uitvoer" is niet eenduidig: de wet eist bewijs uit de administratie, niet een bepaald document | Uitvoeringsbesluit OB 1968 art. 12 lid 1 | De gebruiker kan menen dat de btw-aangifte het bewijs is, terwijl de douane-uitvoeraangifte en vervoersdocumenten worden bedoeld | LOW | REPORTED | Tekst verduidelijken (zie §7) |
| E-3 | De `opmerking` noemt niet dat de code ook geldt voor goederen onder douane-entrepot (het tweede streepje van post 2) | Tabel II onderdeel a post 2, tweede streepje; *Toelichting 2026* p. 13 | Een levering onder douane-entrepot wordt misschien niet als `NUL-EXPORT` geboekt | INFORMATIONAL | REPORTED | Aanvullen in `opmerking` |

## 6. Eindoordeel

- **Rij 2026-01-01 t/m 9999-12-31: mag naar `geverifieerd`.** Tarief, rubriek, basisregel, geldigheidsdatums en aftrekbaarheid zijn alle vijf bevestigd.
- **Rij 2020-01-01 t/m 2025-12-31: mag niet naar `geverifieerd`**, omdat de rubriek voor 2020-2022 ONBEKEND is. De rij blijft `te-valideren`.

## 7. Exacte `opmerking` bij statuswissel (rij 2026)

Eén regel, zonder puntkomma (D5 in `CLAUDE.md` §0.7):

```
Geverifieerd 1 november 2026 tegen Toelichting btw-aangifte 2026 p. 13, Wet OB 1968 art. 9 lid 2 onderdeel b en tabel II onderdeel a post 2 (tekst 1 januari 2026, gelijk op 1 januari 2020 en 1 januari 2025) en Uitvoeringsbesluit OB 1968 art. 12 lid 1. Tarief 0% en rubriek 3a bevestigd. Geen opgaaf ICP. Het nultarief geldt ook voor goederen die onder de regeling douane-entrepot worden geplaatst. De toepassing moet uit de administratie blijken, bijvoorbeeld met de uitvoeraangifte bij de Douane en de vervoersdocumenten.
```

## 8. Bronnen (geraadpleegd 1 november 2026)

- Belastingdienst, *Toelichting bij de btw-aangifte (omzetbelasting) 2026*, p. 12, 13 en 15 — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf
- Belastingdienst, *Toelichting btw-aangifte 2025* — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t53fd.pdf
- Belastingdienst, *Toelichting btw-aangifte 2024* — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t42fd.pdf
- Belastingdienst, *Goederen met 0% btw* — https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/goederen_0_btw/
- Wet OB 1968, tekst 1-1-2026 — https://wetten.overheid.nl/BWBR0002629/2026-01-01 (art. 9, tabel II)
- Wet OB 1968, tekst 1-1-2025 en 1-1-2020 — https://wetten.overheid.nl/BWBR0002629/2025-01-01 · https://wetten.overheid.nl/BWBR0002629/2020-01-01
- Uitvoeringsbesluit OB 1968, tekst 1-1-2026 — https://wetten.overheid.nl/BWBR0002633/2026-01-01 (art. 12 lid 1)

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23; de status
is in die levering niet gewijzigd. Deze notitie beschrijft de stand van 1-11-2026.
