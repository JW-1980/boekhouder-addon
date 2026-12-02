# NUL-ICP-GOED — verificatie van de btw-code

> **Achterhaald op 1 november 2026 (na dit rapport).** De rubriek over 2020-2023 is alsnog
> gestaafd in [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5. De conclusie hieronder dat de
> historische rij `te-valideren` blijft, vervalt daarmee; de rij staat op `geverifieerd`. De velden
> en bronnen in dit rapport blijven ongewijzigd geldig.

**Code:** `NUL-ICP-GOED` · **Geraadpleegd:** 1 november 2026 · **Rijen in de tabel:** 2 (2026 en 2020-2025)
**Werkwijze:** `docs/BTW-CODES-VERIFICATIE.md` (stappen 1 t/m 6). **Tabel:** `data/btw/btw-codes-2026.csv` (regels 7 en 8).

## 1. De huidige rij(en)

```csv
NUL-ICP-GOED;Intracommunautaire levering van goederen;0%;verkoop;3b;nee;n.v.t.;factuur;Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 6 - BTW-Richtlijn art. 138;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Klant-btw-nummer verplicht. Op ICP melden. Opgaaf in tijdvak factuurdatum.
NUL-ICP-GOED;Intracommunautaire levering van goederen;0%;verkoop;3b;nee;n.v.t.;factuur;Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 6 - BTW-Richtlijn art. 138;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BV60 met de waarden van de 2026-rij. OA-04: tarief en wettekst 2020-2025 ongewijzigd. Rubriek 2024-2025 bevestigd (BD-TOEL24 en BD-TOEL25). Rubriek 2020-2023 ONBEKEND (O23) - de btw-aangifte over 2020-2023 wordt geweigerd en boeken en export kunnen.
```

## 2. De vijf velden die de status `geverifieerd` dragen

| Veld | Waarde in de tabel | Oordeel | Bron en bewijs (1 november 2026) |
|---|---|---|---|
| `tarief` | `0%` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 13, bij 3b: "Voor intracommunautaire leveringen van goederen mag u het 0%-tarief toepassen." Ook *Goederen met 0% btw*: 0% bij "goederen die u levert aan het buitenland". |
| `rubriek_btw_aangifte` | `3b` | **bevestigd** | Idem p. 13: "3b Leveringen naar of diensten in landen binnen de EU — Vul hier het bedrag in van de goederen en diensten ... uw intracommunautaire prestaties." 1e sluit ICP juist uit (p. 12: "behalve export (vraag 3a) of intracommunautaire leveringen (vraag 3b)"). |
| `basisregel` | `Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 6 - BTW-Richtlijn art. 138` | **bevestigd** | Wet OB 1968 (tekst 1-1-2026) art. 9 lid 2 onderdeel b: "nihil voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel II". Tabel II onderdeel a post 6 (letterlijk): "goederen die worden vervoerd naar een andere lidstaat, wanneer deze goederen aldaar zijn onderworpen aan heffing van belasting ter zake van intracommunautaire verwerving van die goederen". De koppeling met richtlijnartikel 138 lid 1 staat op *Extra factuureisen bij goederen*: de factuur vermeldt "'tabel II, onderdeel a, post 6, Wet OB '68' of 'artikel 138, lid 1, Richtlijn 2006/112'". |
| `geldig_van` / `geldig_tot` (2026-rij) | `2026-01-01` / `9999-12-31` | **bevestigd** | Art. 9 lid 2 onderdeel b en tabel II post 6 zijn op 1-1-2026 letterlijk gelijk aan 1-1-2025 en 1-1-2020 (vergeleken op drie peildata, zie §4). `9999-12-31` is de sentinel "geen einddatum", geen juridische datum. |
| `geldig_van` / `geldig_tot` (2020-2025-rij) | `2020-01-01` / `2025-12-31` | **bevestigd** | Idem: de bepaling bestaat in deze vorm op 1-1-2020 en 1-1-2025. |
| `voorbelasting_aftrekbaar` | `nee` | **bevestigd** | De kolom betekent "is de btw op deze factuur voorbelasting" (vergelijk `HOOG-21` = `nee`). Bij 0% is er geen btw om af te trekken. Dat het 0%-tarief de aftrek van eigen voorbelasting **niet** beperkt, staat in *Toelichting 2026* p. 15: prestaties met verlegging of 0% "gelden ook als belaste bedrijfsactiviteiten". |

**Uitkomst:** alle vijf zijn bevestigd voor de 2026-rij. Voor de 2020-2025-rij zijn tarief, basisregel, datums en aftrekbaarheid bevestigd, maar de **rubriek** niet over de volle periode (zie §4).

## 3. Overige kolommen (niet de poort, wel gemeld)

| Veld | Oordeel | Toelichting |
|---|---|---|
| `grondslag` = `factuur` | **bevestigd** | De aangifte vraagt "het bedrag in van de goederen en diensten" (p. 13), dus de factuurwaarde. |
| `peilregel` = `verschuldigdheid` | **bevestigd** | Art. 12a lid 3 Wet OB: bij een levering met toepassing van tabel II post 6 "wordt de belasting ... verschuldigd op het tijdstip van uitreiking van de factuur". Dat sluit aan op "Opgaaf in tijdvak factuurdatum". |
| `opmerking` | **bevestigd, maar onvolledig** | De drie beweringen kloppen: btw-nummer verplicht, op ICP melden, tijdvak factuurdatum. Twee nuances ontbreken, zie bevinding B-2 en B-4. |

## 4. Wat ik niet heb gecontroleerd

- De wettekst is vergeleken op **1-1-2020, 1-1-2025 en 1-1-2026**. De jaargangen 2021 t/m 2024 zijn niet als losse versie opgevraagd; een wijziging die binnen die periode in- en weer uitging is daarmee niet uitgesloten.
- De *Toelichting btw-aangifte* is beschikbaar vanaf 2024 (2024, 2025, 2026). Voor **2020, 2021, 2022 en 2023** is de officiële toelichting in deze sessie niet gevonden; die rubriek blijft dus **ONBEKEND**. Dat is dezelfde O23 als in de tabel staat.
- Niet onderzocht: de ICP-drempels en de aparte route voor nieuwe vervoermiddelen (buiten deze code).

## 5. Bevindingen (rapportformat §8.4)

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| B-1 | De 2020-2025-rij kan niet mee naar `geverifieerd`, omdat de rubriek voor 2020-2022 niet tegen een officiële toelichting is te controleren | Geen officiële *Toelichting btw-aangifte* 2020-2023 gevonden; O23 in de rij zelf | R03 blijft blokkeren voor historische tijdvakken | MEDIUM | REPORTED | Historie laten staan tot een jaargang van de toelichting is gevonden, of O23 als besluit nemen |
| B-2 | `opmerking` zegt "Klant-btw-nummer verplicht" maar niet dat het een nummer uit een **ander EU-land dan Nederland** moet zijn | *Toelichting 2026* p. 13: "een geldig btw-id uit een ander EU-land dan Nederland"; Uitvoeringsbesluit OB 1968 art. 12 lid 2 onderdeel a onder 2° | Een levering aan een afnemer met alleen een Nederlands btw-id wordt ten onrechte als ICP behandeld | MEDIUM | REPORTED | Tekst aanvullen (zie §7) |
| B-3 | De `opmerking` noemt niet dat de factuur een aanduiding "intracommunautaire levering" moet dragen | Wet OB 1968 art. 35a lid 1 onderdeel l; *Extra factuureisen bij goederen* | Onvolledige factuur, dus discussie over het 0%-tarief | LOW | REPORTED | Aanvullen in de opmerking of in de factuursjablooncontrole |
| B-4 | De eis is sterker dan "klant-btw-nummer verplicht": het 0%-tarief is alleen van toepassing als ook de opgaaf ICP op tijd, juist en volledig is gedaan | Uitvoeringsbesluit OB 1968 art. 12 lid 2 onderdeel a onder 2° (drie voorwaarden); *Toelichting 2026* p. 13 | Een levering zonder (tijdige) ICP-opgaaf verliest het 0%-tarief; de app kan dat nu niet zichtbaar maken | MEDIUM | REPORTED | Aparte controle bij de aangifte (past bij R03/I8), niet in deze rij op te lossen |

## 6. Eindoordeel

- **Rij 2026-01-01 t/m 9999-12-31: mag naar `geverifieerd`.** Tarief, rubriek, basisregel, geldigheidsdatums en aftrekbaarheid zijn alle vijf bevestigd tegen officiële bronnen.
- **Rij 2020-01-01 t/m 2025-12-31: mag niet naar `geverifieerd`.** De rubriek is voor 2020-2022 ONBEKEND (O23). De rij blijft `te-valideren`.

Antwoord op de deelvraag uit de opdracht: **ja**, de eis "btw-nummer van de afnemer verplicht" en **rubriek 3b** kloppen voor een intracommunautaire levering van goederen. Twee aanvullingen: het nummer moet door een **andere lidstaat** zijn toegekend, en de eis is een **voorwaarde voor het 0%-tarief** (Uitvoeringsbesluit art. 12 lid 2 onderdeel a onder 2°), niet alleen een factuurvereiste (art. 35a lid 1 onderdeel d).

## 7. Exacte `opmerking` bij statuswissel (rij 2026)

Eén regel, zonder puntkomma (D5 in `CLAUDE.md` §0.7 verbiedt `;` in vrije tekstvelden; het template in `docs/BTW-CODES-VERIFICATIE.md` stap 6 gebruikt er één en moet daarop worden aangepast):

```
Geverifieerd 1 november 2026 tegen Toelichting btw-aangifte 2026 p. 13, Wet OB 1968 art. 9 lid 2 onderdeel b en tabel II onderdeel a post 6 (tekst 1 januari 2026, gelijk op 1 januari 2020 en 1 januari 2025), art. 12a lid 3 en art. 35a lid 1 onderdeel d en l, en Uitvoeringsbesluit OB 1968 art. 12 lid 2 onderdeel a onder 2. Tarief 0% en rubriek 3b bevestigd. Klant-btw-nummer verplicht en dat nummer moet door een andere lidstaat dan Nederland zijn toegekend. Het 0%-tarief geldt alleen bij een tijdige juiste en volledige opgaaf ICP. Op de factuur een aanduiding dat het een intracommunautaire levering is. Opgaaf in tijdvak factuurdatum.
```

## 8. Bronnen (geraadpleegd 1 november 2026)

- Belastingdienst, *Toelichting bij de btw-aangifte (omzetbelasting) 2026*, oktober 2026, p. 12, 13 en 15 — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf
- Belastingdienst, *Toelichting btw-aangifte 2025* — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t53fd.pdf
- Belastingdienst, *Toelichting btw-aangifte 2024* — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t42fd.pdf
- Belastingdienst, *Goederen met 0% btw* — https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/goederen_0_btw/
- Belastingdienst, *Extra factuureisen bij goederen* — https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_naar_andere_eu_landen/factureren/extra_factuureisen_bij_goederen
- Belastingdienst, *Opgaaf ICP* — https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_naar_andere_eu_landen/opgaaf_icp/opgaaf_icp
- Wet OB 1968, tekst 1-1-2026 — https://wetten.overheid.nl/BWBR0002629/2026-01-01 (art. 9, 12a, 15, 35a, tabel II)
- Wet OB 1968, tekst 1-1-2025 — https://wetten.overheid.nl/BWBR0002629/2025-01-01
- Wet OB 1968, tekst 1-1-2020 — https://wetten.overheid.nl/BWBR0002629/2020-01-01
- Uitvoeringsbesluit OB 1968, tekst 1-1-2026 — https://wetten.overheid.nl/BWBR0002633/2026-01-01 (art. 12)

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23; de status
is in die levering niet gewijzigd. Deze notitie beschrijft de stand van 1-11-2026.
