# Functioneel ontwerp — toeslagen (indicatie)

**Status:** `ONTWERP`; rekenkern zorgtoeslag, kindgebonden budget en huurtoeslag gebouwd (`crates/boekhoud-core/src/toeslagen.rs`, 21 tests, waaronder de rekenvoorbeelden van de Belastingdienst); kinderopvangtoeslag gebouwd in `kinderopvangtoeslag.rs` (8 tests, de vier rekenvoorbeelden van de Belastingdienst); voorwaarden voor het recht (werk/studie van beide ouders) `ONBEKEND`; nog niet aangesloten op de app · **Datum:** 08-11-2026 · **Eigenaar:** regisseur
**Scope:** een **indicatie** van het recht op zorgtoeslag, huurtoeslag, kindgebonden budget en later kinderopvangtoeslag. De app vraagt niets aan en wijzigt niets bij de Belastingdienst/Toeslagen (I7). Geen rekenwaarde zonder bron (G4). Alle vier de toeslagen zijn in scope (besluit PART-5).

## 1. Waarom

Toeslagen hangen aan twee getallen die de app al kan leveren: het **toetsingsinkomen** (uit de IB-kern en het huishoudboekje) en het **vermogen op 1 januari** (box 3-grondslag). Een gebruiker die een grens overschrijdt, verliest de toeslag; de app waarschuwt daarvoor.

## 2. Onderzochte feiten

**Hoofdbron: de Belastingdienst** (besluit PART-9). De rekenstappen komen uit de publicaties *Berekening zorgtoeslag 2026*, *Berekening kindgebonden budget 2026* en *Berekening huurtoeslag 2026* (`download.belastingdienst.nl/toeslagen/docs/…tg0821z62fd`, `…tg0811z61fd`, `…tg0831z62fd`, gelezen 09-11-2026); de wettekst bevestigt de percentages. Het jaartal van elke bron staat in de CSV-kolom `bron`; 2025-documenten (andere bedragen!) zijn niet gebruikt.

| Onderwerp | 2026 | 2027 |
|---|---|---|
| Zorgtoeslag: standaardpremie | € 2.119 (tweemaal met partner) | `ONBEKEND` |
| Zorgtoeslag: drempelinkomen en normpremie | € 29.736; 1,912% (alleen) of 4,289% (met partner) van het drempelinkomen + 13,73% van het toetsingsinkomen boven het drempelinkomen | `ONBEKEND` |
| Zorgtoeslag: maximum en inkomensgrens | € 1.550 (alleen) en € 2.963 (met partner); **geen recht** boven toetsingsinkomen € 40.857 resp. € 51.142 (een aparte harde grens: de formule alleen zou pas bij circa € 41.029 resp. € 51.314 nul geven); partner geen verzekerde: 50% | `ONBEKEND` |
| Zorgtoeslag en kindgebonden budget: vermogen op 1 januari | € 146.011 alleen; € 184.633 met partner (groene beleggingen tellen mee) | € 119.122 alleen; € 158.748 met partner |
| Kindgebonden budget | € 2.580 per kind (alleenstaande ouder: 1 kind € 5.996, 2 kinderen € 8.576, vanaf het derde + € 2.580); + € 724 (12–15) of € 964 (16–17); afbouw 7,6% boven € 29.736 (alleen) of € 39.141 (met partner) | afbouw 8,05% (wettekst) |
| Huurtoeslag | rekenhuur = kale huur (zonder servicekosten) begrensd door de huurgrens € 932,93 (alle huishoudens onder 21: € 498,20); basishuur € 202,52 (1 persoon) of € 200,71 (2+); 100% tot € 498,20, 65% tot de aftoppingsgrens (€ 713,02 bij 1–2 personen, € 764,14 bij 3+), 40% daarboven; correctie (rekeninkomen − ijkpunt) × afbouw/12 met ijkpunt € 23.425 / € 31.500 en afbouw 27% / 22%; maandbedrag naar beneden; inwonend kind < 23: alleen inkomen boven € 6.218; vermogen € 38.479, met partner € 76.958, per medebewoner € 38.479 | `ONBEKEND` |
| Kinderopvangtoeslag | maximumuurtarief € 11,23 (dagopvang), € 9,98 (bso), € 8,49 (gastouder); hoogstens 230 uur per maand per kind; percentage van de kosten uit een tabel van 69 inkomensklassen (1e kind 96,0% tot € 56.412 afbouwend naar 36,5%; 2e en volgende kind tot 68,2%), zie `data/belasting/kinderopvangtoeslag-tabel-2026.csv`; maandbedrag naar beneden afgerond | `ONBEKEND` |

**Onzeker gelaten.** Afronding van zorgtoeslag en kindgebonden budget per maand (de publicatie zegt het niet; de module rondt het jaarbedrag HALF_UP); of het medebewonersvermogen per persoon of gezamenlijk wordt getoetst (de module toetst per persoon).

## 3. Gedrag

1. **Invoer:** toetsingsinkomen (voorstel uit IB/huishoudboekje, gebruiker bevestigt), vermogen op 1 januari (voorstel uit box 3-invoer), toeslagpartner ja/nee, kinderen en leeftijden, huur.
2. **Uitvoer:** per toeslag *kans op recht* (onder grens / boven grens / `ONBEKEND`) en, zodra de formules gevalideerd zijn, een bedrag met herkomst per getal. De app toont voor elke toeslag een bedrag met herkomst; de voorwaarden voor het recht op kinderopvangtoeslag (beide ouders werken of studeren) vraagt zij als ja/nee-vragen en beoordeelt zij niet zelf.
3. **Waarschuwingen:** vermogen of inkomen binnen 10% van een grens; wijziging van een grens bij jaarwisseling (2027).
4. **Rechten:** lezen met het IB-leesrecht; geen schrijfrecht buiten de eigen indicatie. Persoonsgegevens (BSN) komen niet in de indicatie.
5. **Foutpaden:** ontbrekende parameter voor het jaar → melding, geen schatting; grens `te-valideren` → label "nog niet bevestigd".

## 3b. Fiscale partners en toeslagpartners

Toeslagen rekenen met het gezamenlijke inkomen en vermogen van de **toeslagpartner**. Dat is niet altijd dezelfde persoon als de fiscale partner. Omdat beide partners in dezelfde praktijk staan (zie `docs/FISCAAL-PARTNER-FUNCTIONEEL-ONTWERP.md`), toont de app de indicatie voor het huishouden en laat zij zien welke verdeling van aftrek en vermogen de toeslag raakt. De definitie van toeslagpartner is `ONBEKEND` tot P1/P6.

## 4. Niet in scope

Aanvragen, wijzigen of terugbetalen van toeslagen; correctie van een definitieve berekening. Kinderopvangtoeslag is wél in scope (PART-5); haar bronnen (Wet kinderopvang, uurtarieven, inkomensafhankelijk percentage) zijn nog niet onderzocht en staan als `ONBEKEND` in P1.

## 5. Acceptatiecriteria (voor de bouw)

- Elke parameter komt uit het CSV met bron en geldigheidsdatum; een jaar zonder rijen geeft een melding.
- Tests tegen de officiële voorbeelden van de Belastingdienst (bijvoorbeeld € 190.000 met partner → geen kindgebonden budget 2026).
- Negatieve tests: vermogen precies op de grens, één euro erboven, ontbrekende partner.
- Afronding en bedragen als `Decimal` (I1, I2).

## 6. Bronnen

- https://download.belastingdienst.nl/toeslagen/docs/berekening_zorgtoeslag_tg0821z62fd.pdf
- https://download.belastingdienst.nl/toeslagen/docs/berekening_kindgebonden_budget_tg0811z61fd.pdf
- https://download.belastingdienst.nl/toeslagen/docs/berekening_huurtoeslag_tg0831z62fd.pdf
- https://www.belastingdienst.nl/wps/wcm/connect/nl/zorgtoeslag/content/maximaal-inkomen-voor-zorgtoeslag
- https://www.belastingdienst.nl/wps/wcm/connect/nl/zorgtoeslag/content/maximaal-vermogen-zorgtoeslag
- https://www.belastingdienst.nl/wps/wcm/connect/nl/kindgebonden-budget/content/maximaal-vermogen-kindgebonden-budget
- https://www.belastingdienst.nl/wps/wcm/connect/nl/huurtoeslag/content/maximaal-vermogen-huurtoeslag
- https://www.belastingdienst.nl/wps/wcm/connect/nl/huurtoeslag/content/huurtoeslag-verandert-vanaf-2026
- https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/berichten/nieuws/toeslagen/lagere-vermogensgrenzen-zorgtoeslag-kindgebonden-budget-vanaf-1-januari-2027

## 7. Jaarkeuze 2025 en alimentatie (TOESLAG-JAAR-1, ALIMENTATIE-1, 25-11-2026)

**Gebouwd.** De rekenhulp rekent 2025 of 2026 (radiogroep *Berekeningsjaar*, standaard 2026); een ander jaar weigert de kern met een Nederlandse melding. De waarden van 2025 staan in `docs/BESLUITEN-FISCAAL.md` (TOESLAG-JAAR-1-FISC) en `data/belasting/toeslagen-parameters.csv` (geldig 2025) en `kinderopvangtoeslag-tabel-2025.csv`.

- **Huurtoeslag 2025 rekent anders dan 2026:** rekenhuur = kale huur plus de meetellende servicekosten (vier soorten, elk tot € 12); boven de huurgrens (€ 900,07; jongeren jonger dan 23: € 477,20) geen recht, behalve uitzonderingen (aangepaste woning, huishouden van acht of meer, verworven recht) die de indicatie niet rekent en in de melding noemt; basishuur met de formule van de Belastingdienst.
- **Alimentatie:** twee velden in de kaart *Inkomen*: ontvangen partneralimentatie (ook een afkoopsom) wordt bij het toetsingsinkomen van de aanvrager opgeteld; betaalde partneralimentatie (ook een afkoopsom) wordt afgetrokken, alleen als de gebruiker haar in de aangifte aftrekt. Kinderalimentatie telt niet mee. Een negatief toetsingsinkomen na alimentatie geeft een melding.
- **Niet gebouwd:** een rekenmodel voor de hoogte van alimentatie (alimentatienormen van de Expertgroep, rechtspraak.nl): open vraag in `VOORTGANG.md`.
