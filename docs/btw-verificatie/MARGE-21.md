# MARGE-21 — verificatie van de btw-code

**Verificatierapport.** Opgesteld op 1 november 2026. Bronnen geraadpleegd op 1 november 2026.
**Rijen in `data/btw/btw-codes-2026.csv`:** 1 (geldig vanaf 2026-01-01).
**Eindoordeel:** **mag naar `geverifieerd`.** De vijf verplichte velden zijn bevestigd. Op
26-11-2026 is de `opmerking` vervangen: de formule staat er nu in, de linkerkolom van 1a is
toegevoegd en de kunstvoorwerpen-voorwaarde van art. 28c is opgenomen. De margeberekening is
inmiddels gebouwd en wordt via *Inkoop → Margegoederen* gebruikt.

## 1. De huidige rij

```text
MARGE-21;Margeregeling gebruikte goederen - btw over de winstmarge 21%;21%;verkoop;1a;nee;marge;factuur;Wet OB 1968 art. 28b lid 1 en lid 2 jo. art. 9 lid 1 - keuze art. 28f lid 1 - factuur art. 28h lid 2 en art. 35a lid 1 onderdeel p;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 1-11-2026 tegen Wet OB 1968 art. 28b lid 1 en lid 2, art. 28c, art. 28e, art. 28f lid 1, art. 28h lid 2, art. 35a lid 1 onderdeel p en art. 9 lid 1 (toestand 2026-01-01) en tegen Belastingdienst.nl Margeregeling. De winstmarge is de vergoeding min hetgeen aan de wederverkoper is of moet worden voldaan. De marge is inclusief btw en de btw is 21/121 van de marge. In de aangifte staat de winstmarge exclusief btw in de linkerkolom van 1a en de btw in de rechterkolom van 1a. Alleen voor goederen van een leverancier uit art. 28b lid 2. Kunstvoorwerpen, voorwerpen voor verzamelingen en antiquiteiten vallen onder art. 28b als de leverancier in art. 28b lid 2 staat. Is post 29 op de inkoop van toepassing, dan is voor de keuzeregeling van art. 28c een verzoek met een beschikking van de inspecteur nodig. Geen btw afzonderlijk op de factuur (art. 28h lid 2) en de vermelding bijzondere regeling - gebruikte goederen (art. 35a lid 1 onderdeel p). Geen aftrek van de btw in het aan de wederverkoper in rekening gebrachte bedrag (art. 28e). Een negatieve marge geeft geen btw en geen aftrek. De aangifte deelt deze code in via de margeboeking van Inkoop - Margegoederen. In een gewone boeking of factuur is zij niet te kiezen. Vervangt VRIJ-TWEEDEHANDS (besluit RA-08). Zie docs/btw-verificatie/MARGE-21.md.
```

## 2. Bronnen

| ID | Bron | Wat is gelezen |
|---|---|---|
| W-OB-26 | Wet OB 1968, toestand **2026-01-01**: art. 9 lid 1 en lid 2, art. 28b lid 1 en lid 2, art. 28c, art. 28d, art. 28e, art. 28f lid 1, art. 28h lid 2, art. 35a lid 1 onderdeel p, tabel I onderdeel a | [wetten.overheid.nl/BWBR0002629/2026-01-01](https://wetten.overheid.nl/BWBR0002629/2026-01-01) |
| BD-MARGE | Belastingdienst, *Margeregeling: btw niet berekenen over omzet, maar over winstmarge* | [belastingdienst.nl …/margeregeling/margeregeling](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/bijzondere_regelingen/margeregeling/margeregeling) |
| BD-MARGE-BEREKEN | Belastingdienst, *Btw berekenen bij margegoederen* | [belastingdienst.nl …/margegoederen/btw_berekenen_bij_margegoederen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/bijzondere_regelingen/margeregeling/margegoederen/btw_berekenen_bij_margegoederen) |
| BD-MARGE-AANGIFTE | Belastingdienst, *Aangifte doen bij handel in margegoederen* | [belastingdienst.nl …/margeregeling_aangifte_doen/aangifte_doen_bij_handel_in_margegoederen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/bijzondere_regelingen/margeregeling/margeregeling_aangifte_doen/aangifte_doen_bij_handel_in_margegoederen) |
| PROJ-RUB | `data/belasting/btw-aangifte-rubrieken.csv`, rij 1a (projectbron, `geverifieerd`) | lokaal bestand |

**Niet geraadpleegd:** *Toelichting bij de btw-aangifte 2026* (BD-TOEL26, een PDF). De rubriek is daarom
op BD-MARGE-AANGIFTE gebaseerd, niet op de Toelichting. Dat verschil is hieronder expliciet gemaakt.

## 3. Per veld

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | 21% | **bevestigd** | W-OB-26 art. 9 lid 1: *"De belasting bedraagt 21 percent."* Art. 28b lid 1 wijkt alleen de **maatstaf** af ("de belasting berekend over de winstmarge"), niet het tarief. BD-MARGE-AANGIFTE rekent het voor: *"Winstmarge inclusief btw: € 10.000 — Btw: (€ 10.000 x 21/121 =) € 1.736"*. |
| rubriek_btw_aangifte | 1a | **bevestigd, met een afleiding** | BD-MARGE-AANGIFTE, letterlijk: *"De btw over uw winstmarge van margegoederen vult u in de aangifte omzetbelasting in bij de rechterkolom van rubriek 1 'Prestaties binnenland'."* De bron noemt "rubriek 1" als geheel, niet 1a. Dat de 21%-marge in **1a** hoort, volgt uit de tariefsplitsing van rubriek 1 (1a = hoog tarief, 1b = laag tarief; `PROJ-RUB`) en uit dezelfde pagina: *"Als u handelt in goederen die belast zijn met het algemene tarief (21%) en in goederen die belast zijn met het verlaagde tarief (9%), berekent u de winstmarge per goederensoort."* Zekerheid: **HOOG** voor "rechterkolom van rubriek 1", **MIDDEL** voor de splitsing naar 1a. |
| voorbelasting_aftrekbaar | nee | **bevestigd** | W-OB-26 art. 28e: *"In afwijking van artikel 15 vindt geen aftrek plaats: a. ingeval de artikelen 28b, 28c of 28d toepassing vinden, van de belasting welke begrepen is in het door de wederverkoper in rekening gebrachte bedrag"*. |
| basisregel | art. 28b lid 1 en lid 2 jo. art. 9 lid 1 - keuze art. 28f lid 1 - factuur art. 28h lid 2 en art. 35a lid 1 onderdeel p | **bevestigd** | Alle vijf onderdelen letterlijk gelezen. Zie §4 voor de citaten. |
| geldig_van | 2026-01-01 | **bevestigd** | De code is nieuw in de codetabel 2026 en vervangt `VRIJ-TWEEDEHANDS` (besluit RA-08). De onderliggende regeling is niet per 2026-01-01 gewijzigd: art. 28b is voor het laatst gewijzigd per 2025-01-01 (Stb. 2023, 278), art. 28f per 1995-01-01 en art. 28h per 2004-01-01. |
| geldig_tot | 9999-12-31 | **bevestigd** | Geen wettelijke einddatum; sentinel van de tabel. |

### De basisregel, letterlijk

- **art. 28b lid 1** — *"Ingeval een wederverkoper gebruikte goederen, kunstvoorwerpen, voorwerpen voor
  verzamelingen of antiquiteiten levert, wordt, in afwijking van artikel 8, eerste lid, de belasting
  berekend over de winstmarge. De winstmarge is het verschil tussen de vergoeding en hetgeen ter zake van
  de levering van een dergelijk goed aan de wederverkoper door hem is of moet worden voldaan."*
  → de formule "vergoeding min inkoopprijs" in de rij is juist.
- **art. 28b lid 2** — de leveranciers van wie de wederverkoper het goed moet hebben gekregen: een
  niet-ondernemer (a), een ondernemer met toepassing van art. 11 lid 1 onderdeel r (b), een KOR-ondernemer
  voor een bedrijfsmiddel (c), een andere wederverkoper (d) of een ondernemer of wederverkoper uit een
  andere lidstaat (e). → "Alleen voor goederen die de wederverkoper kreeg van een leverancier uit
  art. 28b lid 2" is juist en dekt alle vijf de gevallen.
- **art. 28f lid 1** — *"In afwijking van de artikelen 28b en 28c is de wederverkoper ter zake van elk van
  zijn leveringen die voor toepassing van die artikelen in aanmerking komen, gerechtigd de belasting te
  berekenen overeenkomstig artikel 8, eerste lid."* → "keuze per levering" is juist.
- **art. 28h lid 2** — *"Het is de wederverkoper die goederen levert met toepassing van artikel 28b, 28c of
  28d niet toegestaan om de belasting afzonderlijk te vermelden op de ter zake van die levering uit te
  reiken factuur."* → juist. BD-MARGE: *"U mag als handelaar geen factuur uitreiken waarop u de btw
  afzonderlijk vermeldt."*
- **art. 35a lid 1 onderdeel p** — *"wanneer een van de bijzondere regelingen voor gebruikte goederen,
  kunstvoorwerpen, voorwerpen voor verzamelingen of antiquiteiten wordt gehanteerd, de vermelding
  «bijzondere regeling – gebruikte goederen» …"* → juist.
- **art. 9 lid 1** — 21%. → juist.

## 4. Wat er niet klopt

**M-1 — "formule ONBEKEND - O7" is niet meer juist.**
De rij zegt dat de aangifte blokkeert *"tot de margeberekening is gebouwd (formule ONBEKEND - O7)"*. Het
blokkeren zelf is juist en staat zo in `docs/BTW-AANGIFTE-BEREKENING.md`. Maar de **formule is niet
ONBEKEND**: de Belastingdienst geeft haar letterlijk, met een rekenvoorbeeld.

> BD-MARGE-BEREKEN: *"Trek de inkoopprijs af van de verkoopprijs. Vermenigvuldig het verschil met 21/121.
> In dit voorbeeld is de verschuldigde btw dan: (€ 321 - € 200) x 21/121 = € 21."*
>
> BD-MARGE-AANGIFTE: *"De winstmarge vult u in de linkerkolom in, **exclusief btw**."* En in het
> voorbeeld: *"Winstmarge inclusief btw: € 10.000 — Btw: (€ 10.000 x 21/121 =) € 1.736 — Winstmarge
> exclusief btw: (€ 10.000 - € 1.736 =) € 8.264. In uw aangifte omzetbelasting vult u bij de rechterkolom
> van rubriek 1 'Prestaties binnenland' € 1.736 in. In de linkerkolom van deze rubriek vult u € 8.264 in."*

Daarmee is O7 ("Formule margeregeling (marge inclusief btw)", `docs/BESLUITEN-FISCAAL.md` regel 955) te
sluiten: btw = marge inclusief btw × 21/121, omzet in de linkerkolom = marge inclusief btw − btw.
Ernst: **MEDIUM** (geen fout in de cijfers, wel een verouderde open punt dat werkpakket 10 onnodig
tegenhoudt). Status: **RESOLVED** op 26-11-2026: de formule staat in de rij en de margeberekening is
gebouwd.

**M-2 — de linkerkolom van de aangifte ontbreekt.**
De rij noemt alleen *"in de rechterkolom van 1a"*. Volgens BD-MARGE-AANGIFTE moet de **winstmarge
exclusief btw** in de linkerkolom. Een invoerder die alleen de rechterkolom vult, laat de omzet in 1a
leeg en krijgt een aangifte waarin de btw niet door omzet wordt gedekt. Ernst: **HIGH** (dit is een
rekenfout in de aangifte als de rij als specificatie wordt gebruikt). Status: **RESOLVED**. Verwerkt in
de opmerking van 26-11-2026.

**M-3 — kunstvoorwerpen vallen niet zonder meer onder deze code.**
De rij zegt: *"Ook voor kunstvoorwerpen die een wederverkoper levert."* Dat is onvolledig. Voor
kunstvoorwerpen, voorwerpen voor verzamelingen en antiquiteiten geldt de margeregeling alleen **op
verzoek**, bij beschikking van de inspecteur, en alleen als het goed is gekocht van de maker of van een
ondernemer die geen wederverkoper is, of door de wederverkoper is ingevoerd (art. 28c lid 1 en lid 2,
met een minimale duur van twee kalenderjaren). Zonder dat verzoek geldt het gewone regime.
Ernst: **MEDIUM**. Status: **RESOLVED**. Verwerkt in de opmerking van 26-11-2026.

**M-4 — `grondslag` = "factuur" is een tussenstap, niet de heffingsgrondslag.**
De heffingsgrondslag is de winstmarge (art. 28b lid 1), niet de factuurwaarde. Dat de rij
`btw_aangifte = marge` heeft, vangt dit op; het veld `grondslag` blijft echter misleidend. Ernst:
**INFORMATIONAL**. Status: **REPORTED**. Geen actie nodig als de berekening de marge als maatstaf neemt.

**M-5 — wat wél klopt en vaak fout gaat.**
"Negatieve marge geeft geen btw en geen aftrek" is bevestigd: BD-MARGE *"Over een negatieve winstmarge
hoeft u geen btw te betalen, maar u krijgt geen btw terug"*, en art. 28e voor de aftrek. Ook bevestigd:
BD-MARGE-AANGIFTE *"Is uw winstmarge van de margegoederen negatief? Dan mag u deze niet aftrekken van de
winstmarge over de normale omzet."* (verrekenen kan alleen binnen de globalisatiemethode, met een latere
positieve marge in hetzelfde jaar). Status: **RESOLVED** (geen afwijking).

## 5. Opmerking-regel bij een statuswissel

```text
Geverifieerd 1 november 2026 tegen Wet OB 1968 art. 28b lid 1 en lid 2, art. 28c, art. 28e, art. 28f lid 1, art. 28h lid 2, art. 35a lid 1 onderdeel p en art. 9 lid 1 (toestand 2026-01-01) en tegen Belastingdienst.nl Margeregeling, Btw berekenen bij margegoederen en Aangifte doen bij handel in margegoederen. Winstmarge is de vergoeding min hetgeen aan de wederverkoper is of moet worden voldaan (art. 28b lid 1). De marge is inclusief btw en de btw is 21/121 van de marge. In de aangifte staat de winstmarge exclusief btw in de linkerkolom van 1a en de btw in de rechterkolom van 1a. Alleen voor goederen van een leverancier uit art. 28b lid 2. Kunstvoorwerpen, voorwerpen voor verzamelingen en antiquiteiten vallen alleen onder de regeling op verzoek met een beschikking van de inspecteur (art. 28c). Geen btw afzonderlijk op de factuur (art. 28h lid 2) en de vermelding bijzondere regeling - gebruikte goederen (art. 35a lid 1 onderdeel p). Geen aftrek van de btw in het aan de wederverkoper in rekening gebrachte bedrag (art. 28e). Een negatieve marge geeft geen btw en geen aftrek. Keuze per levering (art. 28f lid 1 - instelling S05). De aangifte blokkeert deze code tot de margeberekening is gebouwd. Vervangt VRIJ-TWEEDEHANDS (besluit RA-08).
```

De actuele rij van 26-11-2026:

```text
MARGE-21;Margeregeling gebruikte goederen - btw over de winstmarge 21%;21%;verkoop;1a;nee;marge;factuur;Wet OB 1968 art. 28b lid 1 en lid 2 jo. art. 9 lid 1 - keuze art. 28f lid 1 - factuur art. 28h lid 2 en art. 35a lid 1 onderdeel p;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 1-11-2026 tegen Wet OB 1968 art. 28b lid 1 en lid 2, art. 28c, art. 28e, art. 28f lid 1, art. 28h lid 2, art. 35a lid 1 onderdeel p en art. 9 lid 1 (toestand 2026-01-01) en tegen Belastingdienst.nl Margeregeling. De winstmarge is de vergoeding min hetgeen aan de wederverkoper is of moet worden voldaan. De marge is inclusief btw en de btw is 21/121 van de marge. In de aangifte staat de winstmarge exclusief btw in de linkerkolom van 1a en de btw in de rechterkolom van 1a. Alleen voor goederen van een leverancier uit art. 28b lid 2. Kunstvoorwerpen, voorwerpen voor verzamelingen en antiquiteiten vallen onder art. 28b als de leverancier in art. 28b lid 2 staat. Is post 29 op de inkoop van toepassing, dan is voor de keuzeregeling van art. 28c een verzoek met een beschikking van de inspecteur nodig. Geen btw afzonderlijk op de factuur (art. 28h lid 2) en de vermelding bijzondere regeling - gebruikte goederen (art. 35a lid 1 onderdeel p). Geen aftrek van de btw in het aan de wederverkoper in rekening gebrachte bedrag (art. 28e). Een negatieve marge geeft geen btw en geen aftrek. De aangifte deelt deze code in via de margeboeking van Inkoop - Margegoederen. In een gewone boeking of factuur is zij niet te kiezen. Vervangt VRIJ-TWEEDEHANDS (besluit RA-08). Zie docs/btw-verificatie/MARGE-21.md.
```

## 6. Eindoordeel

| Vraag | Antwoord |
|---|---|
| Tarief bevestigd? | ja (21%) |
| Rubriek bevestigd? | ja (rubriek 1, rechterkolom; 1a met afleiding) |
| Basisregel bevestigd? | ja |
| Geldigheidsdatums bevestigd? | ja |
| Aftrekbaarheid bevestigd? | ja (geen aftrek, art. 28e) |
| **Mag naar `geverifieerd`?** | **ja** — M-1, M-2 en M-3 zijn op 26-11-2026 in `opmerking` verwerkt. |

De margeberekening is gebouwd (`crates/boekhoud-core/src/margeregeling.rs` en `margeverkoop.rs`) en
wordt via *Inkoop → Margegoederen* gebruikt. De code blijft in een gewone boeking of factuur
bewust niet kiesbaar.

## 7. Zuster-code

`MARGE-09` (9%) staat in [`MARGE-09.md`](MARGE-09.md). De conclusies zijn gelijk, behalve het tarief, de
rubriek (1b) en de formule (9/109).
