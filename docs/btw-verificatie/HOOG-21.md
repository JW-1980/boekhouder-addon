# Verificatie van de btw-code `HOOG-21`

> **Achterhaald op 1 november 2026 (na dit rapport).** De rubriek over 2020-2023 is alsnog
> gestaafd in [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5. De conclusie hieronder dat de
> historische rij `te-valideren` blijft, vervalt daarmee; de rij staat op `geverifieerd`. De velden
> en bronnen in dit rapport blijven ongewijzigd geldig.

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`. Het is
geschreven op **1 november 2026**. De tabel zelf is in deze ronde **niet** gewijzigd: dit bestand
legt vast wat is gecontroleerd, wat daarvan de uitkomst is en welke regel in `opmerking` hoort
als de status wisselt.

**Werkwijze.** Van elke rij zijn de vijf velden gecontroleerd die samen de status `geverifieerd`
bepalen: **tarief**, **rubriek**, **basisregel**, **geldigheidsdatums** en **aftrekbaarheid**.
Daarnaast zijn `naam`, `btw_aangifte`, `grondslag`, `peilregel` en `opmerking` tegen de bron
gelegd, omdat een onjuiste `opmerking` in een `geverifieerde` rij een onwaarheid vastlegt
(`CLAUDE.md` §0.7 D2). `code` en `status` zijn interne velden zonder externe bron en tellen niet mee.

---

## 1. De rijen zoals ze nu in de tabel staan

`HOOG-21` heeft twee rijen: regel 2 en regel 3 van `data/btw/btw-codes-2026.csv`.

```csv
HOOG-21;Goederen/diensten - standaardtarief;21%;verkoop;1a;nee;betaald;factuur;Wet OB 1968 art. 9 lid 1;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Standaardtarief. Meeste diensten en goederen voor consumenten.
HOOG-21;Goederen/diensten - standaardtarief;21%;verkoop;1a;nee;betaald;factuur;Wet OB 1968 art. 9 lid 1;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BV60 met de waarden van de 2026-rij. OA-04: tarief en wettekst 2020-2025 ongewijzigd. Rubriek 2024-2025 bevestigd (BD-TOEL24 en BD-TOEL25). Rubriek 2020-2023 ONBEKEND (O23) - de btw-aangifte over 2020-2023 wordt geweigerd en boeken en export kunnen.
```

### Rij A — geldig 2026-01-01 t/m 9999-12-31 (regel 2)

| Kolom | Waarde |
|---|---|
| code | `HOOG-21` |
| naam | Goederen/diensten - standaardtarief |
| tarief | 21% |
| categorie | verkoop |
| rubriek_btw_aangifte | 1a |
| voorbelasting_aftrekbaar | nee |
| btw_aangifte | betaald |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 9 lid 1 |
| geldig_van | 2026-01-01 |
| geldig_tot | 9999-12-31 |
| peilregel | verschuldigdheid |
| status | te-valideren |
| opmerking | Standaardtarief. Meeste diensten en goederen voor consumenten. |

### Rij B — geldig 2020-01-01 t/m 2025-12-31 (regel 3)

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
| tarief | `21%` | **bevestigd** | Wet OB 1968 art. 9 lid 1, toestand 1-1-2026: "De belasting bedraagt 21 percent." Ook: *Tarieven en vrijstellingen*: "Het algemene btw-tarief is 21%." |
| rubriek_btw_aangifte | `1a` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 11: "1a en 1b Leveringen/diensten belast met hoog of laag tarief"; Stichting en Vereniging Loket (bijgewerkt 21-9-2026): "1a Leveringen/diensten belast met hoog tarief [...] tegen het 21%-tarief (hoog tarief)". De rubriekentabel 2026 kent 1a als "hoog tarief" met status `geverifieerd`. |
| basisregel | `Wet OB 1968 art. 9 lid 1` | **bevestigd** | Letterlijk: art. 9 lid 1 luidt "De belasting bedraagt 21 percent." De verwijzing is volledig en zonder verschuiving. |
| geldig_van | `2026-01-01` | **bevestigd** | De toestand van de wet per 1-1-2026 geeft 21% (art. 9 lid 1). Op 1-1-2026 is het algemene tarief niet gewijzigd; de datum is de jaargrens van de dataset en sluit aan op `geldig_tot` 2025-12-31 van rij B. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 1-11-2026 is er geen einddatum van het 21%-tarief bekend, dus de sentinelwaarde is de juiste weergave van "geen einddatum". Dit is **geen** bevestiging dat 21% tot 9999 geldt: bij een tariefwijziging hoort een nieuwe rij (invariant I3, `CLAUDE.md` §0.7 D6). Zie bevinding H-3 over de aanhangige wetsvoorstellen. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd** | Art. 2 Wet OB 1968: alleen de belasting "ter zake van de aan de ondernemer verrichte leveringen van goederen en verleende diensten" wordt afgetrokken. De btw over eigen omzet is verschuldigd, geen voorbelasting. `btw_aangifte = betaald` hoort bij rubriek 1 (`Aangiftesoort::Betaald`). |
| btw_aangifte | `betaald` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 11: bij 1a vult u in de kolom "Btw" het btw-bedrag over de eigen omzet in. Dat is verschuldigde btw over eigen omzet. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1 Wet OB 1968: "De belasting wordt berekend over de vergoeding." Niet de douanewaarde (art. 19) en geen marge. |
| categorie | `verkoop` | **bevestigd** | Art. 9 gaat over de belasting die de ondernemer over zijn eigen prestaties verschuldigd is; de code staat niet op de inkoopkant. |
| peilregel | `verschuldigdheid` | **bevestigd** | Binnen de geldigheidsduur valt geen tariefwijziging voor het algemene tarief, dus de peilregel kan geen ander tarief opleveren. `verschuldigdheid` is de normale regel (`Peilregel::Verschuldigdheid`). |
| naam | `Goederen/diensten - standaardtarief` | **bevestigd** | Art. 9 lid 1 is het algemene tarief voor alle goederen en diensten die niet in tabel I of tabel II staan en niet zijn vrijgesteld (*Tarieven en vrijstellingen*: "geldt voor alle goederen en diensten die niet vrijgesteld zijn, en die niet onder het 9%-tarief of het 0%-tarief vallen"). |
| opmerking | `Standaardtarief. Meeste diensten en goederen voor consumenten.` | **afwijkend** | De tweede volzin suggereert dat het standaardtarief vooral voor consumenten geldt. Dat is onjuist: 21% geldt ook voor prestaties aan ondernemers (B2B). Zie bevinding H-1. |

### Rij B (2020-01-01 t/m 2025-12-31)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `21%` | **bevestigd** | Art. 9 lid 1 in de toestand 1-1-2020: "De belasting bedraagt 21 percent." Idem in de toestand 1-1-2025. |
| basisregel | `Wet OB 1968 art. 9 lid 1` | **bevestigd** | Zelfde tekst in beide geconsolideerde toestanden. |
| geldig_van | `2020-01-01` | **bevestigd** | De toestand 1-1-2020 geeft 21% in art. 9 lid 1; de rij begint op een moment waarop de waarde klopt. |
| geldig_tot | `2025-12-31` | **bevestigd** | De toestand 1-1-2025 (geldend t/m 31-12-2025) geeft nog 21%; de rij eindigt waar rij A begint, zonder gat en zonder overlap. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd** | Als rij A (art. 2 Wet OB 1968). |
| btw_aangifte | `betaald` | **bevestigd** | Als rij A. |
| grondslag | `factuur` | **bevestigd** | Als rij A (art. 8 lid 1). |
| categorie | `verkoop` | **bevestigd** | Als rij A. |
| peilregel | `verschuldigdheid` | **bevestigd** | Binnen 2020-2025 valt geen wijziging van het algemene tarief. |
| naam | `Goederen/diensten - standaardtarief` | **bevestigd** | Als rij A. |
| **rubriek_btw_aangifte** | `1a` | **ONBEKEND voor 2020-2023, bevestigd voor 2024-2025** | 2024: *Toelichting btw-aangifte 2024* p. 9 "1a en 1b Leveringen/diensten belast met hoog of laag tarief". 2025: idem p. 10. Voor **2020, 2021, 2022 en 2023** is de Toelichting van die jaren niet meer bij de Belastingdienst te downloaden: de brochurepagina biedt op 1-11-2026 alleen 2024, 2025 en 2026 aan. Zonder die bronnen is de rubriek voor die vier jaren niet bevestigd. |
| opmerking | zie rij B hierboven | **afwijkend** | De laatste volzin is een afgebroken zin ("... wordt geweigerd en boeken en export kunnen."). Zie bevinding H-2. De inhoud klopt verder met wat in deze ronde is gevonden. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **A — 2026-01-01 t/m 9999-12-31** | **mag naar `geverifieerd`.** Tarief, rubriek, basisregel, geldigheidsdatums en aftrekbaarheid zijn alle vijf bevestigd. Voorwaarde: eerst de `opmerking` vervangen door de regel in §4 (bevinding H-1), zodat er geen onjuiste tekst in een `geverifieerde` rij staat. |
| **B — 2020-01-01 t/m 2025-12-31** | **blijft `te-valideren`.** Ontbrekend punt: de rubriek over **2020-2023**. Tarief, basisregel, geldigheidsdatums en aftrekbaarheid zijn bevestigd; de rubriek is alleen voor 2024 en 2025 bevestigd. |

**Voor de code als geheel:** `blijft te-valideren`, want rij B is niet rond. Dat blokkeert de
aangifte over 2026 **niet**: controlepunt R03 kijkt per codeversie
(`crates/boekhoud-core/src/btw_aangifte.rs:2158`, `CodeStatussen::status(code, geldig_van)`), dus
zodra rij A op `geverifieerd` staat, valt `HOOG-21` voor een aangifte over 2026 uit R03. R04
(rubriek niet geverifieerd) staat dat niet in de weg: in `data/belasting/btw-aangifte-rubrieken.csv`
heeft rubriek 1a voor 2026 al de status `geverifieerd`.

**Wat nodig is om rij B ook rond te maken:** de rubriekentabel en de Toelichting btw-aangifte van
2020, 2021, 2022 en 2023. Die zijn op 1-11-2026 niet op `belastingdienst.nl` beschikbaar. Zolang ze
ontbreken, blijft de rubriek voor die jaren `ONBEKEND` (O23). Dat is geen verzuim van deze ronde maar
een ontbrekende bron; de aangifte over 2020-2023 wordt al geweigerd (OA-01/OA-03).

---

## 4. De regel die in `opmerking` moet komen

**Rij A (2026-01-01 t/m 9999-12-31), bij de statuswissel naar `geverifieerd`:**

```
Standaardtarief voor alle goederen en diensten die niet onder tabel I, tabel II of een vrijstelling vallen, ongeacht of de afnemer consument of ondernemer is. Geverifieerd 1-11-2026 tegen Wet OB 1968 art. 9 lid 1 (21 percent) en de Toelichting btw-aangifte 2026 p. 11 (rubriek 1a, hoog tarief).
```

**Rij B (2020-01-01 t/m 2025-12-31), zonder statuswissel.** De rij blijft `te-valideren`. Wordt de
afgebroken volzin hersteld, gebruik dan:

```
Rij 2020-2025 op besluit BV60 met de waarden van de 2026-rij. Tarief en wettekst 2020-2025 op 1-11-2026 opnieuw gecontroleerd tegen de Wet OB 1968 in de toestand 2020-01-01 en 2025-01-01. Rubriek 2024-2025 bevestigd tegen de Toelichting btw-aangifte 2024 p. 9 en 2025 p. 10. Rubriek 2020-2023 ONBEKEND (O23) omdat de Toelichting van die jaren niet meer bij de Belastingdienst beschikbaar is. Volgens O23 wordt de btw-aangifte over 2020-2023 geweigerd terwijl boeken en exporteren mogelijk blijven.
```

Beide regels bevatten **geen puntkomma**, omdat `;` het scheidingsteken van de CSV is
(`CLAUDE.md` §0.7 D5). Zie bevinding H-4: de werkwijze in `docs/BTW-CODES-VERIFICATIE.md` stap 6
schrijft zelf een puntkomma voor en zou de tabel daarmee breken.

---

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet op de omzetbelasting 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 9 lid 1: "De belasting bedraagt 21 percent." Art. 9 lid 2 onderdeel a: "9 percent voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel I". Art. 8 lid 1: "De belasting wordt berekend over de vergoeding." Art. 2: aftrek alleen voor belasting ter zake van prestaties aan de ondernemer. | 1-11-2026 |
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) | Zelfde teksten in art. 9 lid 1 en lid 2 onderdeel a. | 1-11-2026 |
| [Wet OB 1968, toestand 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Zelfde teksten; geldend t/m 31-12-2025. | 1-11-2026 |
| [Besluit omzetbelasting toelichting tabel I, geldend 1-1-2026](https://wetten.overheid.nl/BWBR0052086/2026-01-01/0) | Onder meer §1: de afschaffing van de tabelposten a 29, a 30, b 2, b 3, b 14 c/d/f, b 17 en b 21 per 1-1-2026 is ingetrokken (Stb. 2025, 339). | 1-11-2026 |
| [Tarieven en vrijstellingen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/) | "Het algemene btw-tarief is 21%. Voor sommige goederen en diensten geldt het lage tarief van 9%, het 0%-tarief of een vrijstelling." En: 21% "geldt voor alle goederen en diensten die niet vrijgesteld zijn, en die niet onder het 9%-tarief of het 0%-tarief vallen." | 1-11-2026 |
| [Toelichting bij de btw-aangifte 2026 (pdf)](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 11: "1a en 1b Leveringen/diensten belast met hoog of laag tarief. Vul in de kolom 'Omzet' het bedrag waarover btw wordt berekend in. Vul in de kolom 'Btw' het btw-bedrag in." | 1-11-2026 |
| [Toelichting btw-aangifte 2025 (pdf)](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t53fd.pdf) | P. 10: dezelfde tekst voor 1a en 1b. | 1-11-2026 |
| [Toelichting btw-aangifte 2024 (pdf)](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t42fd.pdf) | P. 9: dezelfde tekst voor 1a en 1b. | 1-11-2026 |
| [Invullen rubrieken (Stichting en Vereniging Loket, bijgewerkt 21-9-2026)](https://stichtingenvereniging.belastingdienst.nl/aangifte/aangifte-omzetbelasting/invullen-rubrieken/) | "1a Leveringen/diensten belast met hoog tarief [...] tegen het 21%-tarief (hoog tarief)"; "1b Leveringen/diensten belast met laag tarief [...] tegen het 9%-tarief (laag tarief)". | 1-11-2026 |
| [Ik moet btw-aangifte doen — hoe vul ik die in?](https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/ik-moet-btw-aangifte-doen-hoe-vul-ik-die-in) | "Bij 1a, 'Levering/diensten belast met hoog tarief', vult u uw omzet van het afgelopen kwartaal in." | 1-11-2026 |
| [Brochurepagina Toelichting bij de btw-aangifte](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/themaoverstijgend/brochures_en_publicaties/toelichting_bij_de_digitale_aangifte_omzetbelasting) | Biedt op 1-11-2026 alleen de toelichtingen 2024, 2025 en 2026 aan. De toelichtingen van 2020-2023 zijn daar niet meer te downloaden. | 1-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| H-1 | De `opmerking` van rij A zegt "Meeste diensten en goederen voor consumenten". Het standaardtarief geldt ook voor prestaties aan ondernemers. | `data/btw/btw-codes-2026.csv` regel 2; art. 9 lid 1 Wet OB 1968 kent geen onderscheid naar afnemer. | Een gebruiker kan denken dat een B2B-dienst onder 9% of 0% valt, of dat de code alleen voor particulieren is. | LOW | REPORTED | Bij de statuswissel de `opmerking` vervangen door de regel in §4. |
| H-2 | De `opmerking` van rij B eindigt in een afgebroken zin: "de btw-aangifte over 2020-2023 wordt geweigerd en boeken en export kunnen." | `data/btw/btw-codes-2026.csv` regel 3 (en regel 5 voor `LAAG-09`). | De regel leest als een fout en de bedoelde strekking ("blijven mogelijk") is niet te lezen. | LOW | REPORTED | Vervangen door de tweede regel in §4. |
| H-3 | Bij `geldig_tot = 9999-12-31` staan twee **aanhangige** wetsvoorstellen die tabel I raken. | Wettenbank, wijzigingenoverzicht bij de Wet OB 1968: dossier 37022 "Aanhangig [...] Tabel: I" en dossier 36315 "Aanhangig [...] Artikelen: 17d, 20 Tabelen: I, II". | De sentinel is geen toekomstgarantie. Zolang de voorstellen aanhangig zijn, is er geen bron die een einddatum of een toekomstige wijziging bevestigt. | INFORMATIONAL | REPORTED | Geen actie in de tabel: een aangenomen wijziging hoort een **nieuwe rij** te worden (I3, D6). De bronwachter en de review van nieuwe wetgeving horen dit op te vangen. |
| H-4 | De werkwijze schrijft een puntkomma voor in `opmerking`, terwijl `;` het scheidingsteken van de CSV is. | `docs/BTW-CODES-VERIFICATIE.md` stap 6: "`Geverifieerd <datum> tegen <bron-URL of document>; <wat precies is bevestigd>.`" tegenover `CLAUDE.md` §0.7 D5. | Wie de werkwijze letterlijk volgt, voegt een kolom toe en verschuift `status` en `opmerking`. Dat is een stille datacorruptie in een fiscaal bestand. | MEDIUM | REPORTED | De werkwijze op dat punt corrigeren (komma of punt in plaats van puntkomma). Buiten de opdracht van deze ronde, want zij raakt `docs/BTW-CODES-VERIFICATIE.md`. |

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23; de status
is in die levering niet gewijzigd. Deze notitie beschrijft de stand van 1-11-2026.
