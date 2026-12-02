# Verificatie van de btw-code `LAAG-BOUW-09`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`. Het is
geschreven op **1 november 2026**. De tabel zelf is in deze ronde **niet** gewijzigd.

**Werkwijze.** Dezelfde als bij `HOOG-21` (zie `docs/btw-verificatie/HOOG-21.md` §2). De vijf velden
die de status bepalen zijn **tarief**, **rubriek**, **basisregel**, **geldigheidsdatums** en
**aftrekbaarheid**. `naam`, `btw_aangifte`, `grondslag`, `peilregel` en `opmerking` zijn mee
gecontroleerd.

---

## 1. De rij zoals hij nu in de tabel staat

`LAAG-BOUW-09` heeft **één** rij: regel 6 van `data/btw/btw-codes-2026.csv`. Er is **geen** rij voor
2020-2025; zie bevinding B-2.

```csv
LAAG-BOUW-09;Schilderen stukadoren en isoleren van woning ouder dan 2 jaar;9%;verkoop;1b;nee;betaald;factuur;Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 8 en 19;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Alleen de arbeid van schilderen, stukadoren en isoleren bij een woning die meer dan 2 jaar na eerste ingebruikneming is (tabel I onderdeel b post 8 en 19). Isolatiemateriaal dat een deel van de waarde vormt is 21%. Overige renovatie is 21%. Schoonmaak binnen woningen gebruikt LAAG-SCHOONMAAK-09. Besluit RA-13.
```

### Rij A — geldig 2026-01-01 t/m 9999-12-31 (regel 6)

| Kolom | Waarde |
|---|---|
| code | `LAAG-BOUW-09` |
| naam | Schilderen stukadoren en isoleren van woning ouder dan 2 jaar |
| tarief | 9% |
| categorie | verkoop |
| rubriek_btw_aangifte | 1b |
| voorbelasting_aftrekbaar | nee |
| btw_aangifte | betaald |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 8 en 19 |
| geldig_van | 2026-01-01 |
| geldig_tot | 9999-12-31 |
| peilregel | verschuldigdheid |
| status | te-valideren |
| opmerking | Alleen de arbeid van schilderen, stukadoren en isoleren bij een woning die meer dan 2 jaar na eerste ingebruikneming is (tabel I onderdeel b post 8 en 19). Isolatiemateriaal dat een deel van de waarde vormt is 21%. Overige renovatie is 21%. Schoonmaak binnen woningen gebruikt LAAG-SCHOONMAAK-09. Besluit RA-13. |

---

## 2. Uitkomst per veld

Geraadpleegd op **1 november 2026**. De bronnen staan met hun volledige URL in §5.

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Wet OB 1968 art. 9 lid 2 onderdeel a, toestand 1-1-2026: "9 percent voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel I". Beide posten staan in tabel I. Ook: *Btw-tarief werkzaamheden aan woningen*: "Het isoleren, schilderen, stukadoren en behangen van woningen die ouder zijn dan 2 jaar valt onder het 9%-tarief." |
| rubriek_btw_aangifte | `1b` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 11 ("1a en 1b Leveringen/diensten belast met hoog of laag tarief"); Stichting en Vereniging Loket (21-9-2026): 1b is "laag tarief" tegen 9%. De rubriekentabel 2026 kent 1b met status `geverifieerd`. |
| basisregel | `Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 8 en 19` | **bevestigd** | Post b 8 luidt letterlijk: "het schilderen en stukadoren van woningen na meer dan twee jaren na het tijdstip van eerste ingebruikneming". Post b 19 luidt: "het aanbrengen van op energiebesparing gericht isolatiemateriaal aan vloeren, muren en daken van woningen na meer dan twee jaren na het tijdstip van eerste ingebruikneming, met uitzondering van materialen die een deel vertegenwoordigen van de waarde van deze diensten". Beide posten bestaan in de toestand 1-1-2026. |
| geldig_van | `2026-01-01` | **bevestigd** | Beide posten gelden op 1-1-2026 en zijn op die datum niet gewijzigd. De datum is de jaargrens van de dataset. Let op: de posten bestonden ook al in 2020-2025 (zie bevinding B-2); er is geen wettelijke gebeurtenis op 1-1-2026 die de rij verklaart. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 1-11-2026 is er geen einddatum van deze posten bekend. Dit is **geen** bevestiging dat 9% tot 9999 geldt: een wijziging van tabel I hoort een nieuwe rij te worden (I3, D6). Zie bevinding B-5. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd** | Art. 2 Wet OB 1968: alleen de belasting ter zake van prestaties **aan** de ondernemer is aftrekbaar. `btw_aangifte = betaald` hoort bij rubriek 1. |
| btw_aangifte | `betaald` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 11: bij 1b vult u in de kolom "Btw" het btw-bedrag over de eigen omzet in. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1 Wet OB 1968: "De belasting wordt berekend over de vergoeding." |
| categorie | `verkoop` | **bevestigd** | De code dekt de btw over eigen prestaties aan de opdrachtgever, niet de inkoopkant. |
| peilregel | `verschuldigdheid` | **bevestigd** | Binnen 2026 valt geen tariefwijziging. `verschuldigdheid` is de normale regel. |
| naam | `Schilderen stukadoren en isoleren van woning ouder dan 2 jaar` | **bevestigd, met een aanvulling** | De drie genoemde werkzaamheden dekken post b 8 (schilderen, stukadoren) en post b 19 (isoleren). Niet genoemd is het **behangen** van zo'n woning: dat is ook 9%, maar op grond van een **goedkeuring** in het Besluit toelichting tabel I (paragraaf 5 bij post b 8, onderdeel 7) en niet op grond van post b 8 zelf. Zie bevinding B-4. |
| **opmerking** | zie rij A hierboven | **afwijkend** | De eerste volzin zegt "Alleen de arbeid van schilderen, stukadoren en isoleren". Voor schilderen en stukadoren is dat **onjuist**: "De bij het schilderen en stukadoren gebruikte materialen vallen onder het verlaagde btw-tarief" (Besluit toelichting tabel I 2026, paragraaf 5 bij post b 8, onderdeel 6). De uitsluiting van materialen geldt **alleen** bij post b 19 (isoleren). Zie bevinding B-1. Ook ontbreken de kernvoorwaarden van post b 19 ("op energiebesparing gericht", "aan vloeren, muren en daken"), zie bevinding B-3. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **A — 2026-01-01 t/m 9999-12-31** | **mag naar `geverifieerd`**, op één voorwaarde: de `opmerking` moet eerst worden vervangen door de regel in §4. Tarief, rubriek, basisregel, geldigheidsdatums en aftrekbaarheid zijn alle vijf bevestigd, maar de huidige `opmerking` bevat een **onjuiste** bewering over de materialen (bevinding B-1). Een `geverifieerde` rij met een onware `opmerking` is in strijd met `CLAUDE.md` §0.7 D2. |

**Voor de code als geheel:** `mag naar geverifieerd` zodra de `opmerking` is gecorrigeerd. Er is
maar één rij, dus er staat niets anders in de weg. Na de wissel valt `LAAG-BOUW-09` voor een aangifte
over 2026 uit R03 (`crates/boekhoud-core/src/btw_aangifte.rs:2158`, status per codeversie). R04 staat
dat niet in de weg: rubriek 1b heeft voor 2026 al de status `geverifieerd`.

**Waarom dit de enige code van de vier is die in één keer rond kan:** er is geen historische rij, dus
de rubriek over 2020-2023 speelt hier niet.

---

## 4. De regel die in `opmerking` moet komen

**Rij A (2026-01-01 t/m 9999-12-31), bij de statuswissel naar `geverifieerd`:**

```
Schilderen en stukadoren van woningen die meer dan twee jaar na het tijdstip van eerste ingebruikneming in gebruik zijn (tabel I onderdeel b post 8) en het aanbrengen van op energiebesparing gericht isolatiemateriaal aan vloeren, muren en daken van zulke woningen (post 19). Bij schilderen en stukadoren vallen de gebruikte materialen onder het verlaagde tarief. Bij isoleren niet: materialen die een deel van de waarde vormen zijn 21% en ramen en deuren zijn geen isolatiemateriaal. Het aanbrengen van behang in zo'n woning is 9% op grond van een goedkeuring in het Besluit toelichting tabel I, het behang zelf is 21%. Overige renovatie is 21%. Schoonmaak binnen woningen gebruikt LAAG-SCHOONMAAK-09. Geverifieerd 1-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a en tabel I onderdeel b post 8 en 19 in de toestand 1-1-2026, het Besluit toelichting tabel I 2026 paragraaf 5 bij post b 8 en b 19, en de Toelichting btw-aangifte 2026 p. 11 (rubriek 1b). Besluit RA-13.
```

De regel bevat **geen puntkomma** (`CLAUDE.md` §0.7 D5); zie `HOOG-21.md` bevinding H-4.

---

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Tabel I onderdeel b post 8 en post 19 (letterlijke tekst in §2); art. 9 lid 2 onderdeel a; art. 8 lid 1; art. 2. | 1-11-2026 |
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) | Post b 8 en b 19 bestaan al in deze toestand, met dezelfde tekst. | 1-11-2026 |
| [Wet OB 1968, toestand 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Idem, geldend t/m 31-12-2025. | 1-11-2026 |
| [Besluit omzetbelasting toelichting tabel I, geldend 1-1-2026](https://wetten.overheid.nl/BWBR0052086/2026-01-01/0) | Paragraaf 5 bij post b 8, onderdeel 6: "De bij het schilderen en stukadoren gebruikte materialen vallen onder het verlaagde btw-tarief." Onderdeel 7 (Behangen): goedkeuring voor het aanbrengen van behang bij een woning die aan de ouderdomseis voldoet, met dien verstande dat de levering van het behang onder het algemene tarief valt. Bij post b 19, onderdeel 2: de post "heeft alleen betrekking op diensten en niet op leveringen van isolatiemateriaal"; ramen en deuren zijn geen isolatiemateriaal; een groendak kwalificeert niet. | 1-11-2026 |
| [Btw-tarief werkzaamheden aan woningen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/diensten_9_btw/werkzaamheden_aan_woningen) | "Het isoleren, schilderen, stukadoren en behangen van woningen die ouder zijn dan 2 jaar valt onder het 9%-tarief." En: "Werkzaamheden aan woningen anders dan hierboven genoemd, zijn belast met 21% btw." | 1-11-2026 |
| [Toelichting btw-aangifte 2026 (pdf)](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 11: "1a en 1b Leveringen/diensten belast met hoog of laag tarief." | 1-11-2026 |
| [Invullen rubrieken (Stichting en Vereniging Loket, 21-9-2026)](https://stichtingenvereniging.belastingdienst.nl/aangifte/aangifte-omzetbelasting/invullen-rubrieken/) | "1b Leveringen/diensten belast met laag tarief [...] tegen het 9%-tarief (laag tarief)". | 1-11-2026 |
| [Tarieven en vrijstellingen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/) | "het lage tarief van 9%". | 1-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| B-1 | De `opmerking` zegt "Alleen de arbeid van schilderen, stukadoren en isoleren". Bij schilderen en stukadoren vallen de **materialen** wél onder 9%. | `data/btw/btw-codes-2026.csv` regel 6 tegenover Besluit toelichting tabel I 2026, paragraaf 5 bij post b 8, onderdeel 6. | Wie de regel volgt, splitst verf, stuc en kit ten onrechte af en berekent daarover 21% te veel. Dat is een onjuiste btw op de factuur, met correctie- en naheffingsrisico. | MEDIUM | REPORTED | De `opmerking` vervangen door de regel in §4. |
| B-2 | Er is geen rij voor 2020-2025, terwijl post b 8 en b 19 in die jaren bestonden. | De tabel heeft alleen regel 6 (2026-01-01 t/m 9999-12-31); de toestanden 1-1-2020 en 1-1-2025 van de wet bevatten beide posten. | Een boeking in 2020-2025 met deze code is niet mogelijk (`BtwCode::is_geldig_op`); de gebruiker moet terugvallen op een andere code, bijvoorbeeld `LAAG-09`. | LOW | REPORTED | Buiten de opdracht van deze ronde (de tabel mag niet worden gewijzigd). Een historische rij toevoegen is een aparte taak met eigen broncontrole. |
| B-3 | De `opmerking` noemt de kernvoorwaarden van post b 19 niet: "op energiebesparing gericht", "aan vloeren, muren en daken", en dat ramen en deuren geen isolatiemateriaal zijn. | Besluit toelichting tabel I 2026, paragraaf 5 bij post b 19, onderdelen 2 en 3. | Een dakkapel, een groendak of een compleet prefab gevelelement kan ten onrechte als 9%-isolatiewerk worden geboekt. | MEDIUM | REPORTED | De `opmerking` vervangen door de regel in §4. |
| B-4 | Het behangen van een woning ouder dan twee jaar is ook 9%, maar staat niet in de code en niet in de `opmerking`. Het berust op een goedkeuring, niet op post b 8. | Besluit toelichting tabel I 2026, paragraaf 5 bij post b 8, onderdeel 7; *Btw-tarief werkzaamheden aan woningen* noemt behangen in dezelfde adem als schilderen, stukadoren en isoleren. | De dekking van de code is smaller dan de praktijk; een behangopdracht valt nu onder de algemene code `LAAG-09`. Dat geeft het juiste tarief, maar zonder de juiste basisregel. | INFORMATIONAL | REPORTED | Vermelden in de `opmerking` (gebeurt in §4). Een eigen code is niet nodig. |
| B-5 | `geldig_tot = 9999-12-31` is een sentinel. | Geen bron noemt een einddatum. Zie ook `HOOG-21.md` bevinding H-3 over de aanhangige wetsvoorstellen op tabel I. | De sentinel is geen toekomstgarantie. | INFORMATIONAL | REPORTED | Geen actie: een wijziging hoort een nieuwe rij te worden (I3, D6). |
