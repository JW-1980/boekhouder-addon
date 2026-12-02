# MARGE-09 — verificatie van de btw-code

**Verificatierapport.** Opgesteld op 1 november 2026. Bronnen geraadpleegd op 1 november 2026.
**Rijen in `data/btw/btw-codes-2026.csv`:** 1 (geldig vanaf 2026-01-01).
**Eindoordeel:** **mag naar `geverifieerd`.** De vijf verplichte velden zijn bevestigd. Op
26-11-2026 is de `opmerking` vervangen: de formule 9/109 staat erin en de linkerkolom van 1b is
toegevoegd. De margeberekening is gebouwd en wordt via *Inkoop → Margegoederen* gebruikt.

## 1. De huidige rij

```text
MARGE-09;Margeregeling gebruikte goederen - btw over de winstmarge 9%;9%;verkoop;1b;nee;marge;factuur;Wet OB 1968 art. 28b lid 1 en lid 2 jo. art. 9 lid 2 onderdeel a jo. tabel I onderdeel a - keuze art. 28f lid 1 - factuur art. 28h lid 2 en art. 35a lid 1 onderdeel p;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 1-11-2026 tegen Wet OB 1968 art. 28b lid 1 en lid 2, art. 28c, art. 28e, art. 28f lid 1, art. 28h lid 2, art. 35a lid 1 onderdeel p en art. 9 lid 2 onderdeel a jo. tabel I onderdeel a (toestand 2026-01-01) en tegen Belastingdienst.nl Margeregeling. De winstmarge is de vergoeding min hetgeen aan de wederverkoper is of moet worden voldaan. De marge is inclusief btw en de btw is 9/109 van de marge. In de aangifte staat de winstmarge exclusief btw in de linkerkolom van 1b en de btw in de rechterkolom van 1b. Alleen voor goederen uit tabel I onderdeel a die ook bij levering door een wederverkoper 9% hebben, bijvoorbeeld boeken post 30. Niet voor kunstvoorwerpen. Alleen voor goederen van een leverancier uit art. 28b lid 2. Geen btw afzonderlijk op de factuur (art. 28h lid 2) en de vermelding bijzondere regeling - gebruikte goederen (art. 35a lid 1 onderdeel p). Geen aftrek van de btw in het aan de wederverkoper in rekening gebrachte bedrag (art. 28e). Een negatieve marge geeft geen btw en geen aftrek. De aangifte deelt deze code in via de margeboeking van Inkoop - Margegoederen. In een gewone boeking of factuur is zij niet te kiezen. Vervangt VRIJ-TWEEDEHANDS (besluit RA-08). Zie docs/btw-verificatie/MARGE-09.md.
```

## 2. Bronnen

| ID | Bron | Wat is gelezen |
|---|---|---|
| W-OB-26 | Wet OB 1968, toestand **2026-01-01**: art. 9 lid 2 onderdeel a, art. 28b, art. 28c, art. 28e, art. 28f lid 1, art. 28h lid 2, art. 35a lid 1 onderdeel p, **tabel I onderdeel a post 29 en post 30** | [wetten.overheid.nl/BWBR0002629/2026-01-01](https://wetten.overheid.nl/BWBR0002629/2026-01-01) |
| BD-MARGE-BEREKEN | Belastingdienst, *Btw berekenen bij margegoederen* | [belastingdienst.nl …/margegoederen/btw_berekenen_bij_margegoederen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/bijzondere_regelingen/margeregeling/margegoederen/btw_berekenen_bij_margegoederen) |
| BD-MARGE-AANGIFTE | Belastingdienst, *Aangifte doen bij handel in margegoederen* | [belastingdienst.nl …/margeregeling_aangifte_doen/aangifte_doen_bij_handel_in_margegoederen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/bijzondere_regelingen/margeregeling/margeregeling_aangifte_doen/aangifte_doen_bij_handel_in_margegoederen) |
| BD-MARGE | Belastingdienst, *Margeregeling* | [belastingdienst.nl …/margeregeling](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/bijzondere_regelingen/margeregeling/margeregeling) |

## 3. Per veld

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | 9% | **bevestigd** | W-OB-26 art. 9 lid 2 onderdeel a: *"9 percent voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel I"*. Dat het 9%-tarief ook voor de **marge** geldt, zegt BD-MARGE-AANGIFTE: *"Als u handelt in goederen die belast zijn met het algemene tarief (21%) en in goederen die belast zijn met het verlaagde tarief (9%), berekent u de winstmarge per goederensoort"*, met in het globalisatievoorbeeld *"Vermenigvuldig een positieve winstmarge met 21/121 of 9/109."* |
| rubriek_btw_aangifte | 1b | **bevestigd, met een afleiding** | BD-MARGE-AANGIFTE: de marge-btw gaat naar *"de rechterkolom van rubriek 1 'Prestaties binnenland'"*. Dat het bij 9%-goederen **1b** is, volgt uit de tariefsplitsing van rubriek 1 (`PROJ-RUB`: 1a hoog, 1b laag) en uit de regel dat de winstmarge per goederensoort wordt berekend. Zekerheid: **HOOG** voor "rubriek 1, rechterkolom", **MIDDEL** voor 1b. |
| voorbelasting_aftrekbaar | nee | **bevestigd** | W-OB-26 art. 28e onderdeel a: geen aftrek van de belasting die begrepen is in het door de wederverkoper in rekening gebrachte bedrag. |
| basisregel | art. 28b lid 1 en lid 2 jo. art. 9 lid 2 onderdeel a jo. tabel I onderdeel a - keuze art. 28f lid 1 - factuur art. 28h lid 2 en art. 35a lid 1 onderdeel p | **bevestigd** | Alle onderdelen letterlijk gelezen; zie §4. |
| geldig_van | 2026-01-01 | **bevestigd** | Nieuwe code in de codetabel 2026 (vervangt `VRIJ-TWEEDEHANDS`, besluit RA-08). De regeling zelf is niet per 2026-01-01 gewijzigd: art. 28b laatst gewijzigd per 2025-01-01, art. 28f per 1995-01-01, art. 28h per 2004-01-01. |
| geldig_tot | 9999-12-31 | **bevestigd** | Geen wettelijke einddatum; sentinel van de tabel. |

## 4. De kern van deze code: waarom 9% en niet 21%

De rij doet twee specifieke beweringen over tabel I. Beide zijn letterlijk te controleren en beide
blijken juist.

**Tabel I onderdeel a, post 29 (de letterlijke tekst, toestand 2026-01-01):**

> *29. a. kunstvoorwerpen, voorwerpen voor verzamelingen en antiquiteiten, voor zover deze worden
> ingevoerd; b. kunstvoorwerpen voor zover deze worden geleverd door: 1°. de maker of diens
> rechtverkrijgende onder algemene titel; of 2°. een ondernemer, andere dan een wederverkoper, die
> ingevolge artikel 15, eerste lid, de belasting ter zake van zijn verkrijging volledig in aftrek brengt;*

→ De bewering *"post 29 onderdeel b geldt alleen voor de maker of een ondernemer die geen wederverkoper
is - dan MARGE-21"* is **bevestigd**: een wederverkoper valt niet onder post 29 onderdeel b, dus zijn
levering van een kunstvoorwerp is 21%.

**Tabel I onderdeel a, post 30 (letterlijke tekst):**

> *30. boeken, met inbegrip van alle andere dan papieren fysieke dragers waarop de inhoud van een boek is
> aangebracht; digitale educatieve informatie die is aangebracht op fysieke dragers en die kennelijk
> uitsluitend of nagenoeg uitsluitend is bestemd voor informatieoverdracht in het onderwijs; dagbladen,
> weekbladen, tijdschriften en andere tenminste driemaal per jaar periodiek verschijnende uitgaven;*

→ *"bijvoorbeeld boeken - post 30"* is **bevestigd**. Post 30 kent geen uitzondering voor wederverkopers,
dus ook een gebruikt boek dat een wederverkoper levert, valt onder het 9%-tarief — en dus is de marge
9%.

**De rest van de basisregel:** zie [`MARGE-21.md` §3](MARGE-21.md) voor de letterlijke citaten van
art. 28b lid 1 en lid 2, art. 28f lid 1, art. 28h lid 2 en art. 35a lid 1 onderdeel p. Die zijn
identiek van toepassing op deze code.

## 5. Wat er niet klopt

**M-6 — "formule ONBEKEND - O7" is niet meer juist.**
De formule staat letterlijk bij de Belastingdienst: btw = marge inclusief btw × **9/109** voor
9%-goederen (BD-MARGE-AANGIFTE, globalisatievoorbeeld), en de omzet in de linkerkolom is de marge
**exclusief** btw. Zie [`MARGE-21.md` §4, M-1](MARGE-21.md) voor het volledige citaat en de gevolgen.
Ernst: **MEDIUM**. Status: **RESOLVED**. De formule staat nu in de rij en de margeberekening is
gebouwd.

**M-7 — de linkerkolom van rubriek 1b ontbreekt.**
De rij noemde alleen de rechterkolom. Volgens BD-MARGE-AANGIFTE hoort de winstmarge exclusief btw in de
linkerkolom. Ernst: **HIGH**. Status: **RESOLVED**. Verwerkt in de opmerking van 26-11-2026.

**M-8 — de negatieve marge, bevestigd.**
"Negatieve marge geeft geen btw en geen aftrek" is juist (BD-MARGE en art. 28e). Aanvulling die de rij
niet noemt maar die wel telt: een negatieve marge mag niet van de normale omzet worden afgetrokken en
kan alleen binnen de globalisatiemethode met een latere positieve marge in hetzelfde jaar worden
verrekend (BD-MARGE-AANGIFTE). Ernst: **INFORMATIONAL**. Status: **REPORTED**.

**M-9 — kunstvoorwerpen staan hier terecht buiten.**
Anders dan bij `MARGE-21` bevat deze rij geen onjuiste bewering over kunstvoorwerpen; zij sluit ze
correct uit. Status: **RESOLVED**.

## 6. Opmerking-regel bij een statuswissel

```text
Geverifieerd 1 november 2026 tegen Wet OB 1968 art. 28b lid 1 en lid 2, art. 28e, art. 28f lid 1, art. 28h lid 2, art. 35a lid 1 onderdeel p, art. 9 lid 2 onderdeel a en tabel I onderdeel a post 29 en 30 (toestand 2026-01-01) en tegen Belastingdienst.nl Margeregeling en Aangifte doen bij handel in margegoederen. Alleen voor goederen uit tabel I onderdeel a die ook bij levering door een wederverkoper 9% hebben, bijvoorbeeld boeken (post 30). Niet voor kunstvoorwerpen, want post 29 onderdeel b geldt alleen voor de maker of een ondernemer die geen wederverkoper is - die levering is 21% en hoort bij MARGE-21. Winstmarge is de vergoeding min hetgeen aan de wederverkoper is of moet worden voldaan (art. 28b lid 1). De marge is inclusief btw en de btw is 9/109 van de marge. In de aangifte staat de winstmarge exclusief btw in de linkerkolom van 1b en de btw in de rechterkolom van 1b. Alleen voor goederen van een leverancier uit art. 28b lid 2. Geen btw afzonderlijk op de factuur (art. 28h lid 2) en de vermelding bijzondere regeling - gebruikte goederen (art. 35a lid 1 onderdeel p). Geen aftrek van de btw in het aan de wederverkoper in rekening gebrachte bedrag (art. 28e). Een negatieve marge geeft geen btw en geen aftrek en mag niet van de normale omzet worden afgetrokken. Keuze per levering (art. 28f lid 1 - instelling S05). De aangifte blokkeert deze code tot de margeberekening is gebouwd. Vervangt VRIJ-TWEEDEHANDS (besluit RA-08).
```

De actuele rij van 26-11-2026:

```text
MARGE-09;Margeregeling gebruikte goederen - btw over de winstmarge 9%;9%;verkoop;1b;nee;marge;factuur;Wet OB 1968 art. 28b lid 1 en lid 2 jo. art. 9 lid 2 onderdeel a jo. tabel I onderdeel a - keuze art. 28f lid 1 - factuur art. 28h lid 2 en art. 35a lid 1 onderdeel p;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 1-11-2026 tegen Wet OB 1968 art. 28b lid 1 en lid 2, art. 28c, art. 28e, art. 28f lid 1, art. 28h lid 2, art. 35a lid 1 onderdeel p en art. 9 lid 2 onderdeel a jo. tabel I onderdeel a (toestand 2026-01-01) en tegen Belastingdienst.nl Margeregeling. De winstmarge is de vergoeding min hetgeen aan de wederverkoper is of moet worden voldaan. De marge is inclusief btw en de btw is 9/109 van de marge. In de aangifte staat de winstmarge exclusief btw in de linkerkolom van 1b en de btw in de rechterkolom van 1b. Alleen voor goederen uit tabel I onderdeel a die ook bij levering door een wederverkoper 9% hebben, bijvoorbeeld boeken post 30. Niet voor kunstvoorwerpen. Alleen voor goederen van een leverancier uit art. 28b lid 2. Geen btw afzonderlijk op de factuur (art. 28h lid 2) en de vermelding bijzondere regeling - gebruikte goederen (art. 35a lid 1 onderdeel p). Geen aftrek van de btw in het aan de wederverkoper in rekening gebrachte bedrag (art. 28e). Een negatieve marge geeft geen btw en geen aftrek. De aangifte deelt deze code in via de margeboeking van Inkoop - Margegoederen. In een gewone boeking of factuur is zij niet te kiezen. Vervangt VRIJ-TWEEDEHANDS (besluit RA-08). Zie docs/btw-verificatie/MARGE-09.md.
```

## 7. Eindoordeel

| Vraag | Antwoord |
|---|---|
| Tarief bevestigd? | ja (9%) |
| Rubriek bevestigd? | ja (rubriek 1, rechterkolom; 1b met afleiding) |
| Basisregel bevestigd? | ja, inclusief de tabel-I-posten 29 en 30 |
| Geldigheidsdatums bevestigd? | ja |
| Aftrekbaarheid bevestigd? | ja (geen aftrek, art. 28e) |
| **Mag naar `geverifieerd`?** | **ja** — M-6 en M-7 zijn op 26-11-2026 in `opmerking` verwerkt. |
