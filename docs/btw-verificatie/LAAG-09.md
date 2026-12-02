# Verificatie van de btw-code `LAAG-09`

> **Achterhaald op 1 november 2026 (na dit rapport).** De rubriek over 2020-2023 is alsnog
> gestaafd in [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5. De conclusie hieronder dat de
> historische rij `te-valideren` blijft, vervalt daarmee; de rij staat op `geverifieerd`. De velden
> en bronnen in dit rapport blijven ongewijzigd geldig.

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`. Het is
geschreven op **1 november 2026**. De tabel zelf is in deze ronde **niet** gewijzigd.

**Werkwijze.** Dezelfde als bij `HOOG-21` (zie `docs/btw-verificatie/HOOG-21.md` §2): de vijf
velden die de status bepalen zijn **tarief**, **rubriek**, **basisregel**, **geldigheidsdatums** en
**aftrekbaarheid**. `naam`, `btw_aangifte`, `grondslag`, `peilregel` en `opmerking` zijn mee
gecontroleerd omdat een onjuiste `opmerking` in een `geverifieerde` rij een onwaarheid vastlegt
(`CLAUDE.md` §0.7 D2). `code` en `status` zijn interne velden zonder externe bron.

---

## 1. De rijen zoals ze nu in de tabel staan

`LAAG-09` heeft twee rijen: regel 4 en regel 5 van `data/btw/btw-codes-2026.csv`.

```csv
LAAG-09;Goederen/diensten - verlaagd tarief;9%;verkoop;1b;nee;betaald;factuur;Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Eten/drinken, geneesmiddelen, boeken, sierteelt, personenvervoer, kappers, kunstenaars.
LAAG-09;Goederen/diensten - verlaagd tarief;9%;verkoop;1b;nee;betaald;factuur;Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BV60 met de waarden van de 2026-rij. OA-04: tarief en wettekst 2020-2025 ongewijzigd. Rubriek 2024-2025 bevestigd (BD-TOEL24 en BD-TOEL25). Rubriek 2020-2023 ONBEKEND (O23) - de btw-aangifte over 2020-2023 wordt geweigerd en boeken en export kunnen.
```

### Rij A — geldig 2026-01-01 t/m 9999-12-31 (regel 4)

| Kolom | Waarde |
|---|---|
| code | `LAAG-09` |
| naam | Goederen/diensten - verlaagd tarief |
| tarief | 9% |
| categorie | verkoop |
| rubriek_btw_aangifte | 1b |
| voorbelasting_aftrekbaar | nee |
| btw_aangifte | betaald |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I |
| geldig_van | 2026-01-01 |
| geldig_tot | 9999-12-31 |
| peilregel | verschuldigdheid |
| status | te-valideren |
| opmerking | Eten/drinken, geneesmiddelen, boeken, sierteelt, personenvervoer, kappers, kunstenaars. |

### Rij B — geldig 2020-01-01 t/m 2025-12-31 (regel 5)

Alle kolommen zijn gelijk aan rij A, behalve:

| Kolom | Waarde |
|---|---|
| geldig_van | 2020-01-01 |
| geldig_tot | 2025-12-31 |
| opmerking | Rij 2020-2025 op besluit BV60 met de waarden van de 2026-rij. OA-04: tarief en wettekst 2020-2025 ongewijzigd. Rubriek 2024-2025 bevestigd (BD-TOEL24 en BD-TOEL25). Rubriek 2020-2023 ONBEKEND (O23) - de btw-aangifte over 2020-2023 wordt geweigerd en boeken en export kunnen. |

---

## 2. Uitkomst per veld

Geraadpleegd op **1 november 2026**. De bronnen staan met hun volledige URL in §5.

### Rij A (2026-01-01 t/m 9999-12-31)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Wet OB 1968 art. 9 lid 2 onderdeel a, toestand 1-1-2026: "9 percent voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel I". Ook: *Tarieven en vrijstellingen*: "het lage tarief van 9%". |
| rubriek_btw_aangifte | `1b` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 11 ("1a en 1b Leveringen/diensten belast met hoog of laag tarief"); Stichting en Vereniging Loket (21-9-2026): "1b Leveringen/diensten belast met laag tarief [...] tegen het 9%-tarief (laag tarief)". De rubriekentabel 2026 kent 1b als "laag tarief" met status `geverifieerd`. |
| basisregel | `Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I` | **bevestigd** | Letterlijk: lid 2 opent met "In afwijking van het eerste lid bedraagt de belasting:" en onderdeel a luidt "9 percent voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel I". De verwijzing naar tabel I zonder tabelpost is juist voor een algemene code die niet één post dekt. |
| geldig_van | `2026-01-01` | **bevestigd** | De toestand van de wet per 1-1-2026 geeft 9% in art. 9 lid 2 onderdeel a, en tabel I staat er ongewijzigd in. De datum is de jaargrens van de dataset en sluit aan op `geldig_tot` 2025-12-31 van rij B. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 1-11-2026 is er geen einddatum van het verlaagde tarief bekend. Dit is **geen** bevestiging dat 9% tot 9999 geldt: een tariefwijziging of het vervallen van een tabelpost hoort een nieuwe rij te worden (I3, D6). Zie bevinding L-4 en `HOOG-21.md` bevinding H-3. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd** | Art. 2 Wet OB 1968: alleen de belasting ter zake van prestaties **aan** de ondernemer is aftrekbaar. De btw over eigen omzet is verschuldigd. `btw_aangifte = betaald` hoort bij rubriek 1. |
| btw_aangifte | `betaald` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 11: bij 1b vult u in de kolom "Btw" het btw-bedrag over de eigen omzet in. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1 Wet OB 1968: "De belasting wordt berekend over de vergoeding." |
| categorie | `verkoop` | **bevestigd** | De code dekt de btw die de ondernemer over zijn eigen prestaties verschuldigd is; niet de inkoopkant. |
| peilregel | `verschuldigdheid` | **bevestigd** | Binnen 2026 valt geen tariefwijziging. `verschuldigdheid` is de normale regel. |
| naam | `Goederen/diensten - verlaagd tarief` | **bevestigd** | Art. 9 lid 2 onderdeel a geldt voor goederen én diensten die in tabel I staan; de naam dekt beide. |
| opmerking | `Eten/drinken, geneesmiddelen, boeken, sierteelt, personenvervoer, kappers, kunstenaars.` | **bevestigd, niet limitatief** | Alle zeven genoemde groepen staan in tabel I en zijn in de toestand 1-1-2026 nog 9%: a 1 (voedingsmiddelen), a 6 (geneesmiddelen), a 30 (boeken, dagbladen, weekbladen, tijdschriften), a 48 (sierteeltproducten), b 9 (personenvervoer), b 7 (kappers), b 17 (optreden door uitvoerende kunstenaars). Belangrijk: de in het Belastingplan 2025 voorgenomen afschaffing van a 30 en b 17 per 1-1-2026 is **ingetrokken** (Besluit toelichting tabel I 2026, §1), en beide posten staan in de geconsolideerde tekst van 1-1-2026. De opsomming is echter een greep uit ongeveer dertig posten; zie bevinding L-2. |

### Rij B (2020-01-01 t/m 2025-12-31)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Art. 9 lid 2 onderdeel a in de toestand 1-1-2020 en in de toestand 1-1-2025: telkens "9 percent [...] genoemd in de bij deze wet behorende tabel I". |
| basisregel | `Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I` | **bevestigd** | Zelfde tekst in beide geconsolideerde toestanden. |
| geldig_van | `2020-01-01` | **bevestigd** | De toestand 1-1-2020 geeft 9%; de rij begint op een moment waarop de waarde klopt. |
| geldig_tot | `2025-12-31` | **bevestigd** | De toestand 1-1-2025 (geldend t/m 31-12-2025) geeft nog 9%; de rij sluit aan op rij A zonder gat en zonder overlap. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd** | Als rij A (art. 2 Wet OB 1968). |
| btw_aangifte | `betaald` | **bevestigd** | Als rij A. |
| grondslag | `factuur` | **bevestigd** | Als rij A (art. 8 lid 1). |
| categorie | `verkoop` | **bevestigd** | Als rij A. |
| peilregel | `verschuldigdheid` | **bevestigd** | Binnen 2020-2025 valt geen wijziging van het verlaagde tarief. |
| naam | `Goederen/diensten - verlaagd tarief` | **bevestigd** | Als rij A. |
| **rubriek_btw_aangifte** | `1b` | **ONBEKEND voor 2020-2023, bevestigd voor 2024-2025** | 2024: *Toelichting btw-aangifte 2024* p. 9; 2025: *Toelichting btw-aangifte 2025* p. 10. Voor **2020, 2021, 2022 en 2023** is de Toelichting van die jaren op 1-11-2026 niet meer bij de Belastingdienst te downloaden; de brochurepagina biedt alleen 2024, 2025 en 2026 aan. Zonder die bronnen is de rubriek voor die vier jaren niet bevestigd. |
| opmerking | zie rij B hierboven | **afwijkend** | De laatste volzin is afgebroken ("... wordt geweigerd en boeken en export kunnen."). Zie bevinding L-1. De overige beweringen (OA-04, rubriek 2024-2025) kloppen met wat in deze ronde is gevonden. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **A — 2026-01-01 t/m 9999-12-31** | **mag naar `geverifieerd`.** Tarief, rubriek, basisregel, geldigheidsdatums en aftrekbaarheid zijn alle vijf bevestigd. |
| **B — 2020-01-01 t/m 2025-12-31** | **blijft `te-valideren`.** Ontbrekend punt: de rubriek over **2020-2023**. Tarief, basisregel, geldigheidsdatums en aftrekbaarheid zijn bevestigd. |

**Voor de code als geheel:** `blijft te-valideren`, omdat rij B niet rond is. Dat blokkeert de
aangifte over 2026 niet: R03 kijkt per codeversie
(`crates/boekhoud-core/src/btw_aangifte.rs:2158`), dus na de statuswissel van rij A valt `LAAG-09`
voor 2026 uit R03. R04 staat dat niet in de weg, want rubriek 1b heeft in
`data/belasting/btw-aangifte-rubrieken.csv` voor 2026 al de status `geverifieerd`.

---

## 4. De regel die in `opmerking` moet komen

**Rij A (2026-01-01 t/m 9999-12-31), bij de statuswissel naar `geverifieerd`:**

```
Verlaagd tarief voor de goederen en diensten in tabel I bij de Wet OB 1968, waaronder eten en drinken (post a 1), geneesmiddelen (a 6), boeken en periodieken (a 30), sierteelt (a 48), personenvervoer (b 9), kappers (b 7) en het optreden door uitvoerende kunstenaars (b 17). De opsomming is niet limitatief. Geverifieerd 1-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a en tabel I in de toestand 1-1-2026, en tegen de Toelichting btw-aangifte 2026 p. 11 (rubriek 1b).
```

**Rij B (2020-01-01 t/m 2025-12-31), zonder statuswissel.** De rij blijft `te-valideren`. Wordt de
afgebroken volzin hersteld, gebruik dan:

```
Rij 2020-2025 op besluit BV60 met de waarden van de 2026-rij. Tarief en wettekst 2020-2025 op 1-11-2026 opnieuw gecontroleerd tegen de Wet OB 1968 in de toestand 2020-01-01 en 2025-01-01. Rubriek 2024-2025 bevestigd tegen de Toelichting btw-aangifte 2024 p. 9 en 2025 p. 10. Rubriek 2020-2023 ONBEKEND (O23) omdat de Toelichting van die jaren niet meer bij de Belastingdienst beschikbaar is. Volgens O23 wordt de btw-aangifte over 2020-2023 geweigerd terwijl boeken en exporteren mogelijk blijven.
```

Beide regels bevatten **geen puntkomma** (`CLAUDE.md` §0.7 D5); zie `HOOG-21.md` bevinding H-4.

---

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 9 lid 2 onderdeel a "9 percent [...] genoemd in de bij deze wet behorende tabel I"; tabel I onderdeel a post 1, 6, 30 en 48 en onderdeel b post 7, 9 en 17; art. 8 lid 1; art. 2. | 1-11-2026 |
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) | Zelfde bepalingen, met tabel I post 8, 19 en 20 ongewijzigd. | 1-11-2026 |
| [Wet OB 1968, toestand 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Zelfde bepalingen; geldend t/m 31-12-2025. | 1-11-2026 |
| [Besluit omzetbelasting toelichting tabel I, geldend 1-1-2026](https://wetten.overheid.nl/BWBR0052086/2026-01-01/0) | §1: "de in het Belastingplan 2025 opgenomen afschaffing van de tabelposten a 29, a 30, b 2, b 3, b 14, onderdelen c, d en f, b 17 en b 21 per 1 januari 2026 is in de Wet van 29 oktober 2025 [...] ingetrokken." | 1-11-2026 |
| [Tarieven en vrijstellingen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/) | "Het algemene btw-tarief is 21%. Voor sommige goederen en diensten geldt het lage tarief van 9%, het 0%-tarief of een vrijstelling." | 1-11-2026 |
| [Toelichting btw-aangifte 2026 (pdf)](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 11: "1a en 1b Leveringen/diensten belast met hoog of laag tarief." | 1-11-2026 |
| [Toelichting btw-aangifte 2025 (pdf)](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t53fd.pdf) | P. 10: dezelfde tekst. | 1-11-2026 |
| [Toelichting btw-aangifte 2024 (pdf)](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t42fd.pdf) | P. 9: dezelfde tekst. | 1-11-2026 |
| [Invullen rubrieken (Stichting en Vereniging Loket, 21-9-2026)](https://stichtingenvereniging.belastingdienst.nl/aangifte/aangifte-omzetbelasting/invullen-rubrieken/) | "1b Leveringen/diensten belast met laag tarief [...] tegen het 9%-tarief (laag tarief)". | 1-11-2026 |
| [Brochurepagina Toelichting bij de btw-aangifte](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/themaoverstijgend/brochures_en_publicaties/toelichting_bij_de_digitale_aangifte_omzetbelasting) | Alleen 2024, 2025 en 2026 beschikbaar op 1-11-2026. | 1-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| L-1 | De `opmerking` van rij B eindigt in een afgebroken zin: "de btw-aangifte over 2020-2023 wordt geweigerd en boeken en export kunnen." | `data/btw/btw-codes-2026.csv` regel 5. | De regel leest als een fout en de bedoelde strekking gaat verloren. | LOW | REPORTED | Vervangen door de tweede regel in §4. |
| L-2 | De `opmerking` van rij A noemt zeven groepen terwijl tabel I er ongeveer dertig posten telt. Zij leest als een volledige opsomming. | `data/btw/btw-codes-2026.csv` regel 4 tegenover tabel I Wet OB 1968. Niet genoemd zijn bijvoorbeeld b 1 (herstel van hulpmiddelen), b 4 (fietsen), b 5 (schoeisel), b 6 (kleding), b 10 (kamperen), b 14 (toegang tot cultuur) en b 20 (schoonmaak in woningen). | Een gebruiker kan een fietsreparatie of een schoonmaakdienst als 21% behandelen, of omgekeerd een niet-genoemde post wantrouwen. | LOW | REPORTED | Bij de statuswissel de `opmerking` vervangen door de regel in §4, die expliciet zegt dat de opsomming niet limitatief is. |
| L-3 | De rubriek over 2020-2023 is niet te bevestigen. | De brochurepagina van de Belastingdienst biedt op 1-11-2026 alleen 2024, 2025 en 2026 aan. | Rij B kan niet naar `geverifieerd`. De aangifte over 2020-2023 wordt al geweigerd (OA-01/OA-03), dus het gevolg blijft beperkt tot de status van de rij. | MEDIUM | REPORTED | Niets in de tabel; de bron ontbreekt. Als de rubriekentabel van 2020-2023 alsnog wordt gevonden, kan rij B in één ronde mee. |
| L-4 | `geldig_tot = 9999-12-31` is een sentinel, geen bevestigde einddatum. Bovendien staan er twee aanhangige wetsvoorstellen die tabel I raken. | Wettenbank, wijzigingenoverzicht bij de Wet OB 1968: dossier 37022 "Tabel: I" en dossier 36315 "Tabelen: I, II", beide aanhangig. | De sentinel is geen toekomstgarantie. | INFORMATIONAL | REPORTED | Geen actie in de tabel: een aangenomen wijziging hoort een nieuwe rij te worden (I3, D6). |

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23; de status
is in die levering niet gewijzigd. Deze notitie beschrijft de stand van 1-11-2026.
