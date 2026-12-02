# Vpb-aangiftevoorbereiding en werkkostenregeling — functioneel ontwerp

Status: **gebouwd** in de kern, de opslag, de app, de desktopcommando's en de schermen (08-11-2026, taak VPB-WKR;
aangevuld 15-11-2026 met art. 20a, het liquidatieverlies, de last Vpb na verliesverrekening, de catalogus in het
scherm, de loonsom uit de verloning en de bevestiging bij een tweede concept). De bewijsstand staat in `VOORTGANG.md`.
Besluiten: `docs/BESLUITEN-FISCAAL.md` §29 (VPB-WKR-1 t/m VPB-WKR-4 met de correctie van 15-11-2026, VPB-V1, VPB-V2,
VPB-20A, VPB-XBRL) en `docs/BESLUITEN.md` §110-VPB-WKR en de paragraaf VPB-V1/VPB-V2/VPB-20A. De status van elke
fiscale waarde staat per rij in `data/belasting/winst-parameters.csv` en `wkr-vrijstellingen.csv`.

## 1. Doel en grens

Twee indicaties die een mens controleert. De app **boekt niets** (I5, I6) en **verstuurt niets** (I7). Indienen van de
Vpb-aangifte hoort bij de Digipoort-route.

## 2. Vpb-aangiftevoorbereiding (alleen bv)

- **Invoer per boekjaar:** optioneel een eigen belastbaar bedrag vóór verliesverrekening en vóór liquidatieverlies
  (anders de fiscale winst uit de winstberekening, RA-39), of het verlies van dat jaar bij beschikking is vastgesteld,
  de **beleggingstoets** (ja, nee, niet ingevuld), een opmerking en desgewenst een **belangwijziging** (art. 20a):
  tijdstip, gewijzigd percentage, de delen uit erfrecht/huwelijksvermogensrecht en uitbreiding (lid 2), de winst vóór
  en na het tijdstip, de vragen van lid 3, lid 4 onderdeel a en b, lid 9 en of de belastingplicht in dat jaar begon of
  eindigde. **Beginverliezen** (met vaststelling en beleggingstoets), **voorlopige aanslagen** (kenmerk, dagtekening,
  opgelegd, betaald) en **liquidatieverliezen** (deelneming, jaar, opgeofferd bedrag, uitkeringen, lid 2 en lid 14).
- **Berekening** (`boekhoud_core::vpb`): alleen een vastgesteld verlies wordt verrekend; oudste eerst voorwaarts tot
  € 1 mln plus 50% van het meerdere; terugwenteling naar het voorafgaande jaar volgt de wet (geen keuze) en deelt de
  grens; het liquidatieverlies (art. 13d lid 2, 5, 14) gaat af van de winst; de toets van art. 20a (VPB-20A) met
  splitsing, toerekening en de uitzonderingen; Vpb vóór en na verrekening; saldo ten opzichte van de voorlopige
  aanslagen. Een ontbrekend gegeven is `ONBEKEND` of behoudend en maakt de uitkomst *onvolledig*.
- **Aangifteopbouw:** regels `VB01`…`VB18` met de officiële rubriek en het element-id (2025 definitief, 2026 bèta),
  status berekend / invoer / ONBEKEND, de lijst *zelf invullen* en een CSV-export (UTF-8 met BOM). De XBRL-conceptnamen
  staan in VPB-XBRL; de app maakt geen XBRL-bericht.
- **Memoriaalvoorstel *last Vpb*** (RA-46, VPB-V2): het verschil tussen de Vpb ná verliesverrekening volgens de aangifte
  van het jaar en wat al op 8900 staat; geen voorstel bij een onvolledige of ONBEKENDE verliesverrekening.
- **Rechten (VPB-V1):** lezen en exporteren *Rapportage* L; invoer bewaren *Jaarrekening* S (auditregel met oud en
  nieuw, ook per veld van de toets). Invoer wordt niet verwijderd (bewaarplicht). Een gearchiveerde administratie is
  alleen-lezen.
- **Art. 20a lid 7, 10, 11 en 12 en art. 13d lid 3 en 6 t/m 15** (VPB-20A-VERVOLG, 17-11-2026): invoer in inklapbare
  groepen (lid 7: recent begonnen werkzaamheid en het jaar dat als oudste jaar geldt; lid 10: beschikking op vraag a
  tot en met e met kenmerk, gaat vóór het eigen antwoord; lid 11: verzoek en het deel van de winst uit bestaande
  werkzaamheden per jaar; lid 12: bedrag dat vóór het tijdstip in de winst komt; art. 13d: negen correctiebedragen).
  Lid 8 is een begripsbepaling en staat als uitleg bij de beleggingstoets. Een wijziging van de belangwijziging krijgt
  een eigen auditregel (`vpb_belangwijziging`). De Vpb-voorbereiding en het voorstel last Vpb laden het grootboek één
  keer en rekenen een jaar met een zelf ingevulde winst niet opnieuw door (zelfde uitkomst, test).
- **Niet gebouwd:** beleggingsinstellingen
  (art. 20 lid 3); gemoedsbezwaren; fiscale eenheid; rubriek 18f en 18g; een XBRL-bericht; indienen.

## 3. Werkkostenregeling

- **Invoer per boekjaar:** fiscale loonsom (handmatig, of met de knop *Overnemen uit de verloning*: de som van kolom 14
  van de **vastgestelde** verloningen van dat **aangiftejaar**, dat is het jaar waarin het loon genoten is: een verloning van
  december die in januari wordt betaald, telt mee in het jaar van de betaling en niet in het verloningsjaar (besluit MP-F9),
  en een door een correctie vervangen verloning telt niet mee; zonder vastgestelde verloning verandert er niets), de concernkeuze
  met de gegevens van de andere leden, en kostenposten (datum, omschrijving, bedrag, behandeling en, bij een gerichte
  vrijstelling of nihilwaardering, een regel uit de catalogus met de paragraaf van het Handboek Loonheffingen 2026).
- **Berekening** (`boekhoud_core::wkr`): vrije ruimte per schijf HALF_UP; aanspraak = som van de posten met behandeling
  *vrije ruimte*; overschrijding en eindheffing (80%); benutting; bij een concern de gezamenlijke berekening.
- **Conceptboeking:** na bevestiging en met een door de gebruiker gekozen kostenrekening een memoriaalconcept
  (debet kosten, credit 2200 of eigen keuze), alleen zonder concernregeling en alleen als het bedrag nog gelijk is.
  Bestaat er voor dat jaar al een concept, dan opent een **bevestigingsdialoog** met de eerdere concepten (nog concept,
  of geboekt/verwijderd) en een tweede bevestiging; pas dan stuurt het scherm `ondanksBestaand`.
- **Nummering:** een verwijderde post wordt zacht verwijderd; haar nummer komt nooit terug.
- **Rechten (VPB-V1):** zoals bij de Vpb; het concept vraagt *Rapportage* L en *Boekhouding — Boeken* S (niet
  *Jaarrekening* S: zie VPB-V1); overnemen uit de verloning vraagt *Salaris — Verloning* L en *Jaarrekening* S.
- **Niet gebouwd:** de toets van het gebruikelijkheidscriterium, de normbedragen van de gerichte vrijstellingen, de
  aangifte van de eindheffing, het Belastingplan 2027-voorstel over eigen producten.

## 4. Opslag

Migraties 265 `vpb_jaar` + `vpb_beginverlies`, 266 `vpb_voorlopige_aanslag`, 267 `wkr_jaar`, 268 `wkr_post`, 269
`wkr_concept`, 375 `vpb_belangwijziging` + `vpb_liquidatieverlies` + kolom `beleggingstoets` (SQLite en MySQL),
bedragen als `*_e4`, percentages als honderdsten (`*_c`), tenantsleutel `administratie_id`, archieftriggers, geen
verwijdering behalve de zachte verwijdering van `wkr_post`.

## 5. Scherm

*Rapportage → Vpb-voorbereiding* en *Rapportage → Werkkostenregeling* (`VpbVoorbereidingPagina`, `WkrPagina`), ontworpen
volgens `design/prompts/vpb-01` t/m `vpb-03` en `wkr-01` t/m `wkr-03` (verdict in `design/REVIEW.md`). Op telefoonbreedte
staan de posten en liquidatieverliezen als kaartjes; brede tabellen zijn een scrollbaar gebied met toetsenbordfocus.
Playwright: `apps/web/e2e/vpb-wkr.spec.ts` (licht en donker, 1440 en 400 px, axe).
