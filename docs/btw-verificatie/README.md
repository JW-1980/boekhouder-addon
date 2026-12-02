# Verificatie van de vrijstellings- en bijzondere regelingen in de btw-codetabel

**Opgesteld:** 1 november 2026. **Bronnen geraadpleegd:** 1 november 2026.
**Opdracht:** de rijen `KOR-VRIJ`, `INKOOP-KOR`, `MARGE-21`, `MARGE-09` en alle `VRIJ-*`-codes uit
`data/btw/btw-codes-2026.csv` verifiëren, alle rijen per code, met per veld een oordeel en een bron.

**Wat deze map niet doet.** De rapporten zijn voorstellen van 1 november 2026 en deze map wijzigt zelf geen
code. De statuswissel in `data/btw/btw-codes-2026.csv` is daarna door één schrijver doorgevoerd; zie
[`../BTW-CODES-VERIFICATIE.md`](../BTW-CODES-VERIFICATIE.md) voor de stand. De code en `VOORTGANG.md` zijn
door deze map niet gewijzigd.
De werkwijze staat in [`../BTW-CODES-VERIFICATIE.md`](../BTW-CODES-VERIFICATIE.md).

**Toetsingsregel die in elk rapport is gebruikt.** Een veld is `bevestigd` als de bewering letterlijk
tegen een officiële bron is gecontroleerd, `afwijkend` als de bron iets anders zegt, en `ONBEKEND` als er
geen bron is of de bron in deze omgeving niet leesbaar was. Een code gaat pas naar `geverifieerd` als
**tarief, rubriek, basisregel, geldigheidsdatums en aftrekbaarheid** alle vijf bevestigd zijn. Een
onjuiste bewering in de `opmerking` blokkeert de statuswissel ook, omdat de rij anders een aantoonbaar
onjuiste mededeling als "geverifieerd" zou dragen.

## Uitkomst in één tabel

| Code | Rijen | Eindoordeel | Wat er blokkeert |
|---|---|---|---|
| [`KOR-VRIJ`](KOR-GROEP.md) | 2026 + 2020-2025 | **ja** | art. 25 lid 1/4/6 (2020-2024) en art. 25a lid 1/4/5 (2025-2026) bevestigd; de 2026-opmerking noemt nu de vier-wekenregel |
| [`INKOOP-KOR`](KOR-GROEP.md) | 2026 + 2020-2025 | **ja** | art. 25 lid 4 (2020-2024) en art. 25a lid 4 (2025-2026) bevestigd; `vrijgesteld` is de appmarkering voor geen btw-berekening; de UI vraagt om het brutobedrag |
| [`MARGE-21`](MARGE-21.md) | 2026 | **ja** | formule 21/121, linkerkolom 1a, art. 28c en de margeboeking zijn bevestigd; de code is op 26-11-2026 afgerond |
| [`MARGE-09`](MARGE-09.md) | 2026 | **ja** | formule 9/109, linkerkolom 1b en de margeboeking zijn bevestigd; de code is op 26-11-2026 afgerond |
| [`INKOOP-GEMOED`](INKOOP-GEMOED.md) | 2026 | **ja** | de splitsing op regelniveau is op 27-11-2026 als definitieve route vastgelegd; de rekenhulp onder **Inkoop → Gemengde kosten** berekent de pro-rata en de app boekt bewust niet automatisch |
| [`VRIJ-ZORG`](VRIJ-ZORG.md) | 2026 | **mag** | alleen een naamverbetering (Z-1), niet-blokkerend |
| [`VRIJ-ONDERWIJS`](VRIJ-ONDERWIJS.md) | 2026 + 2020-2025 | **ja, met naschrift** | de 2026-rij mag; voor de historische rij is de rubriek 2020-2023 alsnog gestaafd in [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5, dat de eerdere conclusie achterhaalt |
| [`VRIJ-FIN`](VRIJ-FIN.md) | 2026 + 2020-2025 | **ja, met naschrift** | de 2026-rij en de historische rij mogen; art. 11 lid 1 onderdeel j is op 5-11-2026 in de toestanden 2020-01-01 en 2025-01-01 nageslagen (zie [`2020-2025/WET-TABEL-I-B8-EN-ART11-J.md`](2020-2025/WET-TABEL-I-B8-EN-ART11-J.md)), en de aftrekuitzondering voor afnemers buiten de EU (F-1) is een nuance voor de pro-rata, niet voor deze rij |
| [`VRIJ-SPORT`](VRIJ-SPORT.md) | 2026 | **ja** | art. 11 lid 1 e jo. lid 2, 3 en 4 bevestigd; de opmerking noemt nu sportlessen, accommodatie, de lid 2-uitsluiting en de twee uitzonderingen |
| [`LAAG-SCHOONMAAK-09`](LAAG-SCHOONMAAK-09.md) | 2026 + 2020-2025 | **ja** | 9%, 1b, tabel I onderdeel b post 20 en de uitsluitingen zijn bevestigd; de historische rij is op 23-11-2026 afgerond |
| [`VRIJ-FONDSWERVING-LEVERING`](VRIJ-GROEP.md) | 2026 | **ja** | art. 11 lid 1 v, de goederengrens van 68.067 euro en de voorwaarden zijn bevestigd |
| [`VRIJ-FONDSWERVING-DIENST`](VRIJ-GROEP.md) | 2026 | **ja** | art. 11 lid 1 v, de dienstengrens van 22.689 euro en de sportgrens van 50.000 euro zijn bevestigd |
| [`VRIJ-LEDEN`](VRIJ-GROEP.md) | 2026 | **ja** | art. 11 lid 1 t jo. lid 3, de kring van organisaties en de winsttoets zijn bevestigd |
| [`VRIJ-SOCIAAL-CULTUREEL`](VRIJ-GROEP.md) | 2026 | **ja** | art. 11 lid 1 f jo. Uitvoeringsbesluit art. 7 lid 1 en bijlage B zijn bevestigd; art. 7 lid 2 valt buiten de code |
| [`VRIJ-LEVERING-ONROEREND`](VRIJ-LEVERING-ONROEREND.md) | 2026 + 2020-2025 | **ja, met naschrift** | de 2026-rij en de historische rij mogen; de rubriek 2020-2023 is gestaafd in [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5 |
| [`VRIJ-VERHUUR-ONROEREND`](VRIJ-VERHUUR-ONROEREND.md) | 2026 + 2020-2025 | **ja, met naschrift** | de 2026-rij en de historische rij mogen; de rubriek 2020-2023 is gestaafd in [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5 |
| [`INKOOP-VERLEGD-NL-09`](INKOOP-VERLEGD-NL-09.md) | 2026 + 2020-2025 | **ja, met naschrift** | de 2026-rij en de historische rij mogen; tabel I onderdeel b post 8 is op 5-11-2026 in de toestanden 2020-01-01 en 2025-01-01 nageslagen (zie [`2020-2025/WET-TABEL-I-B8-EN-ART11-J.md`](2020-2025/WET-TABEL-I-B8-EN-ART11-J.md)) |
| [`INKOOP-21`](INKOOP-21.md) | 2026 + 2020-2025 | **ja, met naschrift** | tarief, rubriek 5b, art. 15 lid 1 onderdeel a, datums en aftrekbaarheid zijn bevestigd; beide rijen zijn op 20-11-2026 op `geverifieerd` gezet |
| [`INKOOP-09`](INKOOP-09.md) | 2026 + 2020-2025 | **ja, met naschrift** | tarief, rubriek 5b, art. 15 lid 1 onderdeel a, datums en aftrekbaarheid zijn bevestigd; beide rijen zijn op 20-11-2026 op `geverifieerd` gezet |
| [`INKOOP-EU-GOED-21`](INKOOP-EU-GOED-21.md) | 2026 + 2020-2025 | **ja, met naschrift** | tarief, 4b/5b, art. 17b-17d en aftrek zijn voor 2020-2026 bevestigd; art. 17d is in 2023 met post 10 uitgebreid, zonder tariefwijziging; beide rijen zijn op 20-11-2026 op `geverifieerd` gezet |
| [`INKOOP-EU-GOED-09`](INKOOP-EU-GOED-09.md) | 2026 + 2020-2025 | **ja, met naschrift** | tarief, 4b/5b, art. 17b-17d en aftrek zijn voor 2020-2026 bevestigd; art. 17d is in 2023 met post 10 uitgebreid, zonder tariefwijziging; beide rijen zijn op 20-11-2026 op `geverifieerd` gezet |
| [`INKOOP-EU-DIENST-21`](INKOOP-EU-DIENST-21.md) | 2026 + 2020-2025 | **ja, met naschrift** | art. 6 lid 1, 12 lid 2/3, 8 lid 1, 9 lid 1, 13 lid 1a en 15 lid 1c2 zijn voor 2020-2026 bevestigd; 4b/5b en het tijdvak van de dienst zijn bevestigd; beide rijen zijn op 20-11-2026 op `geverifieerd` gezet |
| [`INKOOP-EU-DIENST-09`](INKOOP-EU-DIENST-09.md) | 2026 + 2020-2025 | **ja, met naschrift** | art. 6 lid 1, 12 lid 2/3, 8 lid 1, 9 lid 2a jo. tabel I, 13 lid 1a en 15 lid 1c2 zijn voor 2020-2026 bevestigd; 4b/5b en tabel I post b4 zijn bevestigd; beide rijen zijn op 20-11-2026 op `geverifieerd` gezet |
| [`INKOOP-NIETEU-DIENST-21`](INKOOP-NIETEU-DIENST-21.md) | 2026 + 2020-2025 | **ja, met naschrift** | art. 6 lid 1, 12 lid 2/3, 8 lid 1, 9 lid 1 en 15 lid 1c2 zijn bevestigd; 4a/5b zijn bevestigd voor diensten zonder onroerende zaak; O25 is op 20-11-2026 op **2a** besloten; aparte 2a-codes: `INKOOP-NIETEU-ONROEREND-21` en `-09`; beide rijen zijn op 20-11-2026 op `geverifieerd` gezet |
| [`INKOOP-NIETEU-DIENST-09`](INKOOP-NIETEU-DIENST-09.md) | 2026 + 2020-2025 | **ja, met naschrift** | art. 6 lid 1, 12 lid 2/3, 8 lid 1, 9 lid 2a jo. tabel I en 15 lid 1c2 zijn bevestigd; 4a/5b en tabel I post b4 zijn bevestigd; O25 is op 20-11-2026 op **2a** besloten; aparte 2a-codes: `INKOOP-NIETEU-ONROEREND-21` en `-09`; beide rijen zijn op 20-11-2026 op `geverifieerd` gezet |
| [`INKOOP-NIETEU-ONROEREND-21`](INKOOP-NIETEU-ONROEREND-21.md) | 2026 + 2020-2025 | **ja** | art. 6b, 8 lid 1, 9 lid 1, 12 lid 3, 13 lid 1a en 15 lid 1c2 zijn voor 2020-2026 bevestigd; 2a en 5b zijn bevestigd; vult de 2a-route voor een niet-EU-onroerende dienst in |
| [`INKOOP-NIETEU-ONROEREND-09`](INKOOP-NIETEU-ONROEREND-09.md) | 2026 + 2020-2025 | **ja** | art. 6b, 8 lid 1, 9 lid 2a jo. tabel I, 12 lid 3, 13 lid 1a en 15 lid 1c2 zijn voor 2020-2026 bevestigd; 2a en 5b zijn bevestigd; vult de 9%-route voor een niet-EU-onroerende dienst in |
| [`INKOOP-EU-ONROEREND-21`](INKOOP-EU-ONROEREND-21.md) | 2026 + 2020-2025 | **ja** | art. 6b, 8 lid 1, 9 lid 1, 12 lid 3, 13 lid 1a en 15 lid 1c2 zijn voor 2020-2026 bevestigd; 2a en 5b zijn bevestigd; 4b is expliciet uitgesloten |
| [`INKOOP-EU-ONROEREND-09`](INKOOP-EU-ONROEREND-09.md) | 2026 + 2020-2025 | **ja** | art. 6b, 8 lid 1, 9 lid 2a jo. tabel I, 12 lid 3, 13 lid 1a en 15 lid 1c2 zijn voor 2020-2026 bevestigd; 2a en 5b zijn bevestigd; 4b is expliciet uitgesloten |
| [`INKOOP-VRIJGESTELD`](INKOOP-VRIJGESTELD.md) | 2026 + 2020-2025 | **ja** | art. 11 lid 1, geen btw, geen rubriek en geen voorbelasting over de prestatie zelf zijn voor 2020-2026 bevestigd; het voorbeeld j2 is in alle toestanden gevonden |
| [`INKOOP-PARTICULIER`](INKOOP-PARTICULIER.md) | 2026 | **ja** | art. 15 lid 1 en lid 5 en BUA art. 1 bevestigd; de UI vraagt nu om het bedrag inclusief btw en zet niets in 5b; de oude naam en encodingfout zijn gecorrigeerd |
| [`NUL-ICP-DIENST`](NUL-ICP-DIENST.md) | 2026 + 2020-2025 | **ja** | art. 6 lid 1 en richtlijn art. 44/196 bevestigd; 3b en de ICP, met het tijdvak van de dienst in alle jaren 2020-2026; de historische rij is toegevoegd |
| [`HERZIENING-GROEP`](HERZIENING-GROEP.md) | 2026 | **ja** | 5b is bevestigd; 1a/1b zijn op 27-11-2026 als presentatiebeslissing vastgelegd: 1a bij 21%, 1b bij 9%, 1a als terugval |
| [`NUL-VISSERIJ`](NUL-VISSERIJ.md) | 2026 + 2020-2025 | **ja** | art. 9 lid 2b jo. tabel II a3/a4/b1 en rubriek 1e bevestigd; het nultarief is geen vrijstelling; de historische rij is op 22-11-2026 toegevoegd |
| [`LAAG-SPORT-09`](LAAG-SPORT-09.md) | 2026 + 2020-2025 | **ja** | art. 9 lid 2a jo. tabel I b3 en a14f en rubriek 1b bevestigd; de basisregel is gecorrigeerd; `VRIJ-SPORT` is op 23-11-2026 afgerond |
| [`NUL-ZONNEPANELEN`](NUL-ZONNEPANELEN.md) | 2026 + 2023-2025 | **ja** | art. 9 lid 2b jo. tabel II a10/b7, Uitvoeringsbesluit art. 12 lid 1 en rubriek 1e bevestigd; de besluiten 2023-6393 en 2024-29602 zijn gelezen; de encodingfout is weg |
| [`INKOOP-INVOER-21`](INKOOP-INVOER-GROEP.md) | 2026 | **ja** | art. 1d, 19, 20 lid 1, 22 en 15 lid 1 c 1°, Uitvoeringsbeschikking art. 10 en 5b bevestigd; de btw aan de Douane staat in geen rubriek 1-4 |
| [`INKOOP-INVOER-09`](INKOOP-INVOER-GROEP.md) | 2026 | **ja** | art. 1d, 19, 20 lid 2a jo. tabel I a, 22 en 15 lid 1 c 1°, Uitvoeringsbeschikking art. 10 en 5b bevestigd |
| [`INKOOP-INVOER-VERLEGD-21`](INKOOP-INVOER-GROEP.md) | 2026 | **ja** | art. 23 lid 1/5, 20 lid 1, 19 en 15 lid 1 c 1°, Uitvoeringsbeschikking art. 17/17a/18, 4a en 5b bevestigd; de lijst bijlage A is gelezen |
| [`INKOOP-INVOER-VERLEGD-09`](INKOOP-INVOER-GROEP.md) | 2026 | **ja** | art. 23 lid 1/5, 20 lid 2a jo. tabel I a, 19 en 15 lid 1 c 1°, Uitvoeringsbeschikking art. 17/17a/18, 4a en 5b bevestigd |
| [`EU-INSTALL`](EU-OSS-GROEP.md) | 2026 | **ja** | art. 3 lid 1 f en art. 5 lid 1 a/b bevestigd; de plaats van installatie volgt uit art. 5 lid 1 b; rubriek 3c |
| [`EU-AFSTAND-ZONDER-OSS`](EU-OSS-GROEP.md) | 2026 | **ja** | art. 5a lid 1 a, art. 2a lid 1 w en art. 6k lid 1 c bevestigd; drempel 10.000 euro en rubriek 3c |

Vier codes hebben één enkele rij (`MARGE-21`, `MARGE-09`, `VRIJ-ZORG` en `VRIJ-SPORT`); `KOR-VRIJ`
heeft sinds de verificatieronde ook historische rijen (2020-2024 en 2025). Van de vier staan
`VRIJ-ZORG` en `VRIJ-SPORT` op `geverifieerd`; de twee margecodes blijven open.
De rubriek over 2020-2023 stond in negen historische rijen als ONBEKEND (O23). Die toelichtingen zijn
inmiddels gelezen: zie [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5. De negen rapporten per
code zijn met een naschrift achterhaald verklaard; de rijen staan op `geverifieerd`. Op 5-11-2026 zijn
de laatste twee historische rijen gevolgd (`VRIJ-FIN` en `INKOOP-VERLEGD-NL-09`), zodat er elf
historische rijen `geverifieerd` waren. Op 20-11-2026 zijn daar de vier historische inkooprijen van
`INKOOP-21`, `INKOOP-09`, `INKOOP-EU-GOED-21` en `INKOOP-EU-GOED-09` bij gekomen (vijftien), gevolgd
door de twee historische EU-dienstenrijen (zeventien), de twee historische niet-EU-dienstenrijen
(negentien), de historische rijen van `INKOOP-NIETEU-ONROEREND-21` en `-09` (eenentwintig) en de
historische rij van `INKOOP-EU-ONROEREND-21` (tweeëntwintig) en de historische rij van
`INKOOP-EU-ONROEREND-09` (drieëntwintig), de historische rij van `INKOOP-VRIJGESTELD`
(vierentwintig), de historische rij van `NUL-ICP-DIENST` (vijfentwintig) en de historische rij
van `NUL-VISSERIJ` (zesentwintig), de historische rij van `LAAG-SPORT-09` (zevenentwintig), de
historische rij van `NUL-ZONNEPANELEN` (achtentwintig) en de historische rij van
`LAAG-SCHOONMAAK-09` (negenentwintig), de twee historische `KOR-VRIJ`-rijen en de twee historische
`INKOOP-KOR`-rijen (drieëndertig). **O23 is op 5-11-2026 gesloten** (`docs/BESLUITEN-FISCAAL.md` §15.11); de
`opmerking` van alle veertien betrokken rijen (de dertien historische rijen die nog `ONBEKEND (O23)`
noemden en `NUL-ZONNEPANELEN` vanaf 2023-01-01) noemt sindsdien de rubriekbron per jaar. Sinds besluit BTW-HIST-1 (05-11-2026, `docs/BESLUITEN.md` §88) bevat
`data/belasting/btw-aangifte-rubrieken.csv` ook de rubrieken van 2020-2023 en is een btw-aangifte over die jaren
mogelijk na een uitdrukkelijke bevestiging van de twee risico's van die jaren (OSS vanaf 1 juli 2021 en tabel I per
jaar); zonder bevestiging blokkeert `R08`. Rubriek 5a van 2020-2025 is op 7-11-2026 met de officiële
suppletie-toelichting geverifieerd (`2020-2025/RUBRIEK-5A-2020-2025.md`), zodat R04 daar niet meer op blokkeert;
R03 kan nog blokkeren zolang een gebruikt btw-code `te-valideren` is. De twee bronnen die
in §5 van de conclusie nog ontbraken (tabel I onderdeel b post 8 en art. 11 lid 1 onderdeel j) zijn op
5-11-2026 in de teksttoestanden 2020-01-01 en 2025-01-01 nageslagen en vastgelegd in
[`2020-2025/WET-TABEL-I-B8-EN-ART11-J.md`](2020-2025/WET-TABEL-I-B8-EN-ART11-J.md); die twee rijen
staan sindsdien op `geverifieerd` (25 `geverifieerd` en 46 `te-valideren` op 5-11-2026; **33 en 40 op
20-11-2026** na de acht inkooprijen van `INKOOP-21`, `INKOOP-09`, `INKOOP-EU-GOED-21` en
`INKOOP-EU-GOED-09`; **37 en 36** na de vier EU-dienstenrijen; **41 en 32** na de vier
niet-EU-dienstenrijen; **45 en 32** na de vier niet-EU-onroerendrijen; **47 en 30** na de twee
EU-onroerendrijen; **49 en 30** na de vier EU-onroerendrijen; **51 en 28** na de twee
VRIJGESTELD-rijen; **52 en 27** na de PARTICULIER-rij; **54 en 25** na de twee
NUL-ICP-DIENST-rijen; **55 en 24** na de 5b-herzieningsrij; **57 en 27 op 84 datarijen op
22-11-2026**; **59 en 25** na `LAAG-SPORT-09`; **61 en 23** na `NUL-ZONNEPANELEN`;
**65 en 19** na de vier `INKOOP-INVOER-*`; **66 en 18** na `LAAG-SCHOONMAAK-09`;
**70 en 14** na de vier `VRIJ-*`-codes; **71 en 13** na `VRIJ-SPORT`; **73 en 11** na
`EU-INSTALL` en `EU-AFSTAND-ZONDER-OSS`; **79 en 5** na de zes KOR-rijen; **81 en 3** na de
twee margecodes; **83 en 1** na de twee herzieningscodes; **84 en 0** na `INKOOP-GEMOED` op
27-11-2026). **Op 7-11-2026 (JAAR-1)**
zijn ook 2024-2025 toegevoegd, met een eigen notitie en SHA-256:
[`2020-2025/RUBRIEKEN-2024-2025.md`](2020-2025/RUBRIEKEN-2024-2025.md).

## Wat er met elkaar samenhangt

- **De KOR is per 2025-01-01 verplaatst van artikel 25 naar artikel 25a.** Dat raakt de basisregels van
  `KOR-VRIJ` en `INKOOP-KOR` per periode (2020-2024 tegenover 2025-2026) en de interne verwijzing in
  `VRIJ-VERHUUR-ONROEREND` (onderdeel b onder 5°). Zie [`KOR-GROEP.md`](KOR-GROEP.md).
- **De margeformule (O7) is niet ONBEKEND.** De Belastingdienst geeft haar letterlijk: btw = marge inclusief
  btw × 21/121 respectievelijk 9/109, en de winstmarge **exclusief** btw gaat in de linkerkolom van rubriek
  1. Zie [`MARGE-21.md`](MARGE-21.md) §4 en [`MARGE-09.md`](MARGE-09.md) §5. Het open punt is op
  26-11-2026 gesloten; de margeberekening is gebouwd en de codes staan op `geverifieerd`.
- **Vrijgestelde omzet komt niet in de aangifte.** Dat is voor alle `VRIJ-*`-codes dezelfde grond
  (Belastingdienst, *Wat moet u doen als u vrijgestelde goederen of diensten levert?*).

## Bronnen die in deze ronde zijn gebruikt

| Bron | Soort | Gebruikt voor |
|---|---|---|
| Wet OB 1968, toestand 2026-01-01 (BWBR0002629) | wet, officiële XML | art. 9, 11 (alle onderdelen), 25a, 28b-28h, 35a, tabel I |
| Wet OB 1968, toestanden 2020-01-01, 2022-01-01, 2023-01-01, 2024-01-01 en 2025-01-01 | wet | om te bepalen sinds wanneer art. 25a bestaat en of de gebruikte onderdelen ongewijzigd zijn |
| Uitvoeringsbesluit OB 1968, toestand 2026-01-01 (BWBR0002633) | AMvB | art. 24ba lid 1 (verlegging bij onroerende zaken) |
| Belastingdienst, *Margeregeling* · *Btw berekenen bij margegoederen* · *Aangifte doen bij handel in margegoederen* | website | formule, rubriek, negatieve marge, factuur |
| Belastingdienst, KOR-pagina's (*Wat betekent meedoen* en *Aanmelden*) | website | geen aangifte, geen aftrek, ingangsmoment |
| Belastingdienst, *Vrijstellingen van btw* en de deelpagina's gezondheidszorg, onderwijs, financiële diensten, sportorganisaties | website | tarief, rubriek, aftrek per vrijstelling |
| Belastingdienst, *Wat moet u doen als u vrijgestelde goederen of diensten levert?* | website | "geen btw-aangifte over vrijgestelde omzet", "geen aftrek" |

**Niet gebruikt, en daarom niet als bewijs aangevoerd:** *Toelichting bij de btw-aangifte* 2024, 2025 en
2026 (BD-TOEL24/25/26). Dat zijn PDF's en die konden in deze omgeving niet worden gelezen. Waar een rij
zich op die documenten beroept, staat dat in het rapport als "niet zelf gecontroleerd" en niet als
bevestigd.
