# BTW-regelingen: KOR, OSS, verlegging en kasstelsel

Status: GESCHREVEN, onderzoek 18-10-2026; fiscale formuleringen TE VALIDEREN door een registeraccountant.

## 1. Doel van dit document

De administratie-instellingen van Boekhouder bevatten vier vlaggen per administratie: KOR, OSS, verlegging en kasstelsel. Bij een aantal vlaggen toont het programma nu een waarschuwing. Die waarschuwingen en de codes achter de vlaggen zijn niet getoetst aan de bronnen van de Belastingdienst.

De operator heeft daarom gevraagd om onderzoek naar deze vier regelingen. Dit document beschrijft:

- wat elke regeling is en wanneer ze geldt;
- wat ze betekenen voor de btw-aangifte;
- of het programma de regeling zelf uit de boekingen kan afleiden;
- welke punten in de huidige repository niet kloppen of niet volledig zijn;
- welk besluit is genomen over de vlaggen en de waarschuwingen.

Dit document is geen fiscaal advies. Waar een gegeven niet in de bronnen is teruggevonden, staat dat als ONBEKEND.

## 2. Per regeling

### 2.1 KOR (kleineondernemersregeling)

- **Wat het is:** een btw-vrijstelling voor kleine ondernemers. Deelnemers brengen geen btw in rekening, mogen geen voorbelasting aftrekken en doen in principe geen btw-aangifte. Alleen bij EU-handel is incidenteel een aangifte nodig [S1][S2].
- **Wie / voorwaarden:** vestiging in Nederland; omzet van maximaal EUR 20.000 per kalenderjaar, zowel in het jaar van aanmelding als in het jaar ervoor. Alleen met btw belaste prestaties tellen mee [S1][S2].
- **Aanmelden:** met een verzoek bij de Belastingdienst; de KOR gaat niet automatisch in. De aanmeldtermijn van 4 weken vóór het tijdvak is niet zelf geverifieerd (ONBEKEND) [S3].
- **Afmelden:** minstens 4 weken vooraf, per eerste dag van een tijdvak (geverifieerd) [S3].
- **Per ondernemer of per transactie:** per ondernemer. De omzet van subnummers telt samen [S1].
- **Begin en einde (geldigheid):** boven EUR 20.000 meldt u zich direct af. De transactie die over de grens gaat, is volledig belast. Na het afmelden kunt u de rest van dat jaar en het jaar erna niet opnieuw deelnemen [S3]. De minimale deelnameduur is ONBEKEND.
- **Wetsartikel:** Wet OB 1968, artikelen 25 tot en met 25g. Alleen de inhoudsopgave is gezien; de tekst van de artikelen is niet gelezen [S4].
- **Effect op de btw-aangifte:** geen reguliere aangifte, dus geen effect op een rubriek.
- **EU-KOR:** een aparte regeling met een EU-grens van EUR 100.000. Dit is alleen uit een zoekresultaat bekend en niet geopend [S5].
- **Kan de app het afleiden uit boekingen?** Nee. De KOR is een status van de ondernemer en staat niet in de boekingen. De app kan wel controleren of de omzet in de buurt van de grens komt of of er btw is geboekt terwijl de KOR-vlag aan staat.

### 2.2 OSS (One-Stop-Shop, Unieregeling)

- **Wat het is:** de regeling voor afstandsverkopen van goederen en diensten aan particulieren in andere EU-landen. Over deze verkopen is de btw van het bestemmingsland verschuldigd. Met een OSS-aangifte doet u dit via Nederland, in een aangifte per kwartaal [S6].
- **Wie / voorwaarden:** de drempel is EUR 10.000 per kalenderjaar, exclusief btw, voor afstandsverkopen plus digitale diensten aan EU-particulieren. Onder de drempel is meestal Nederlandse btw verschuldigd. U kunt via een melding kiezen voor de btw van het andere land; die keuze geldt minimaal 2 jaar [S6][S7]. Met een vaste inrichting in een ander EU-land geldt de drempel niet [S6][S7].
- **Aanmelden:** via Mijn Belastingdienst Zakelijk [S6]. De ingangsdatum is ONBEKEND.
- **Per ondernemer of per transactie:** per ondernemer, met een drempel over het hele kalenderjaar.
- **Uitzonderingen:** niet voor margegoederen en niet voor installatieleveringen [S6].
- **Begin en einde (geldigheid):** de ingangsdatum is ONBEKEND. Het einde van de regeling is in de bronnen niet onderzocht.
- **Effect op de btw-aangifte:** de OSS-aangifte staat los van de gewone btw-aangifte. Onder de drempel vermeldt u de omzet in rubriek 1. Wie in elk EU-land zelf aangifte doet, vermeldt de omzet ook in rubriek 3c [S6][S7].
- **Kan de app het afleiden uit boekingen?** Niet betrouwbaar. De app heeft geen btw-code voor OSS en geen koppeling naar rubriek 3c (zie §3).
- **Waarschuwing in de aangifte (V02, 21-10-2026, PR #213):** staat de OSS-vlag aan, dan meldt de app bij de
  aangifte dat rubriek 3c niet wordt berekend en dat de gebruiker zelf moet controleren of zulke omzet
  ontbreekt. Dat is een waarschuwing, geen blokkade: de vlag zegt niet dat er in dit tijdvak
  daadwerkelijk 3c-omzet is. De vlag kent geen periodegeschiedenis.

### 2.3 Verleggingsregeling

- **Wat het is:** bij verlegging betaalt de afnemer de btw in plaats van de leverancier. De leverancier rekent dan geen btw in rekening. De factuur vermeldt "btw verlegd" en het btw-identificatienummer van de afnemer [S8].
- **Wie / voorwaarden:** de regeling geldt per transactie. Er is geen aanmelding [S8].
- **Reikwijdte bouw:** volgens een kennisgroep van de Belastingdienst beperkt artikel 12 lid 5 (bouw) zich tot de bouw, metaalconstructiebouw en scheepsbouw. Dit is alleen uit een zoekresultaat bekend [S9].
- **Per ondernemer of per transactie:** per transactie.
- **Begin en einde (geldigheid):** de regeling heeft geen aanmelding en dus geen begin- of einddatum. De bouwverlegging boven EUR 50.000 die in de repository staat, is ONBEKEND (zie §3).
- **Effect op de btw-aangifte:**
  - Leverancier: bij een Nederlandse afnemer in rubriek 1e. Bij een EU-zakelijke afnemer in rubriek 3b of 3c [S8].
  - Afnemer: de verlegde btw staat in rubriek 2 (binnenland) of rubriek 4 (buitenland). De aftrek hoort in dezelfde aangifte als voorbelasting, in rubriek 5b [S8].
  - In de repository gelden de rubrieken 2a (binnenland), 4a (buiten de EU) en 4b (binnen de EU) [S10].
- **Kan de app het afleiden uit boekingen?** Ja, uit de gebruikte btw-codes (sinds BTWC-02 en MVP-taak 3,
  20-10-2026):
  - INKOOP-VERLEGD-NL-21 en -09: rubrieken 2a en 5b.
  - INKOOP-EU-GOED-21/-09 en INKOOP-EU-DIENST-21/-09: rubrieken 4b en 5b.
  - INKOOP-NIETEU-DIENST-21/-09 en INKOOP-INVOER-VERLEGD-21/-09: rubrieken 4a en 5b.
  - VERLEGD-NL (leverancier): rubriek 1e.
  - De oude codes INKOOP-VERLEGGING-EU, -BOUW, -RIJKS en INKOOP-BUITEN-EU zijn vervallen (RA-11, BTWC-01): niet
    meer meegeleverd en voor een nieuwe boeking geweigerd; een bestaande boeking ermee telt nog mee.

### 2.4 Kasstelsel

- **Wat het is:** btw is verschuldigd over de bedragen die in het tijdvak daadwerkelijk zijn ontvangen. De voorbelasting blijft op factuurdatum aftrekbaar [S11].
- **Wie / voorwaarden:** verplicht voor onder meer winkeliers, markthandelaren, kappers, horeca, rijscholen en advocaten die alleen werken. Ook verplicht voor wie meer dan 90% aan particulieren levert vanuit een daartoe ingerichte vestiging. Wie daarvan wil afzien, moet dat kunnen aantonen uit de administratie. Anderen kunnen via een verzoek bij het belastingkantoor kiezen als zij langer dan 1 kalenderjaar 80% of meer aan particulieren leveren [S12].
- **Omzetgrens:** geen op de gelezen pagina's. Een vaak genoemde grens van EUR 2.000.000 is niet bevestigd [S11][S12].
- **Per ondernemer of per transactie:** ONBEKEND.
- **Begin en einde (geldigheid):** ONBEKEND.
- **Wetsartikel:** ONBEKEND.
- **Effect op de btw-aangifte:** geen nieuwe rubriek, wel een ander moment. Het kasstelsel gebruikt de rubrieken 1a, 1b en 5a. Het privégebruik hoort in rubriek 1d in de laatste aangifte van het jaar [S11].
- **Kan de app het afleiden uit boekingen?** Nee. Het kasstelsel is een status van de ondernemer. Het moment van betaling staat niet automatisch in de boekingen.

## 3. Bevindingen in de repository

Alle bevindingen hieronder hebben status REPORTED: ze zijn gemeld, maar in deze stap niet in code of data aangepast. De fiscale juistheid is TE VALIDEREN door een registeraccountant. Ernst is UNKNOWN, omdat die nog niet is vastgesteld.

**B1. Verlegging binnenland op de verkeerde rubriek**
- Beschrijving: de code HOOG-VERLEGGING-21 staat in `data/btw/btw-codes-2026.csv` op rubriek 3b met 21%.
- Bewijs: volgens [S8] hoort binnenlandse verlegging bij de leverancier in rubriek 1e.
- Impact: de omzet kan op de verkeerde rubriek van de aangifte komen.
- Ernst: UNKNOWN. Status: REPORTED. Actie: laten controleren door een registeraccountant; de code en rubriek corrigeren na die controle.
- Stand 20-10-2026 (MVP-taak 3): HOOG-VERLEGGING-21 is vervallen (RA-10) en vervangen door VERLEGD-NL (rubriek 1e).

**B2. Code KOR-LAAG is onjuist**
- Beschrijving: KOR-LAAG had tarief LAAG, rubriek 3a en de bron "Middelingsbesluit KOR".
- Bewijs: de KOR kent geen verlaagd tarief. Rubriek 3a is uitvoer [S1][S2].
- Impact: een KOR-ondernemer zou een verkeerd tarief kunnen krijgen.
- Ernst: UNKNOWN. Status: RESOLVED (20-10-2026, F395). Actie: de code is op grond van RA-05/C2 verwijderd; `KOR-VRIJ` dekt de KOR.

**B3. Geen code voor OSS en geen koppeling naar rubriek 3c**
- Beschrijving: er is geen btw-code voor OSS en er is geen koppeling naar rubriek 3c.
- Bewijs: [S6][S7].
- Impact: OSS-omzet kan niet correct worden vastgelegd of aangegeven.
- Ernst: UNKNOWN. Status: REPORTED. Actie: ontwerp en codes laten vaststellen.

**B4. Tabel btw_vlag heeft geen geldigheidsdatum**
- Beschrijving: de tabel btw_vlag heeft geen geldig-vanaf- of geldig-tot-datum.
- Bewijs: invariant I3 (fiscale gegevens dragen een geldigheidsdatum).
- Impact: een wijziging van een vlag herschrijft historie.
- Ernst: UNKNOWN. Status: **RESOLVED** (18-10-2026): migratie 023 `btw_vlag_periode` geeft KOR en kasstelsel een geldigheid (zie §4).

**B5. KOR-waarschuwing is onvolledig**
- Beschrijving: de waarschuwing luidt "De KOR is van toepassing. Het programma berekent de KOR niet; controleer de aangifte zelf."
- Bewijs: met de KOR is in principe geen aangifte nodig [S1][S2].
- Impact: de tekst suggereert een aangifte die in principe niet hoeft te worden gedaan.
- Ernst: UNKNOWN. Status: **RESOLVED** (18-10-2026): de teksten uit §4 staan in de app (`apps/web/src/i18n/nl-vlaggen.ts`), `TE VALIDEREN`.

**B6. Onboardingtekst is misleidend**
- Beschrijving: de tekst "De app berekent btw alsof u geen KOR toepast." staat in de onboarding.
- Bewijs: een KOR-deelnemer brengt geen btw in rekening [S1][S2].
- Impact: de gebruiker krijgt een onjuist beeld van de btw-berekening.
- Ernst: UNKNOWN. Status: **RESOLVED** (18-10-2026): `onboarding.korNietOndersteund` zegt nu wat de KOR is en dat de app haar niet berekent.

**B7. FUNCTIONEEL-DESIGN.md noemt een KOR-aangifte per kwartaal**
- Beschrijving: het functioneel ontwerp noemt "KOR-aangifte per kwartaal".
- Bewijs: in strijd met [S1][S2].
- Impact: het ontwerp beschrijft een aangifte die volgens de bronnen in principe niet nodig is.
- Ernst: UNKNOWN. Status: RESOLVED (18-10-2026, `FUNCTIONEEL-DESIGN.md` gecorrigeerd; F158). Actie: ontwerp corrigeren.

**B8. FUNCTIONEEL-DESIGN.md noemt bouwverlegging boven EUR 50.000**
- Beschrijving: het functioneel ontwerp noemt een grens van EUR 50.000 voor bouwverlegging.
- Bewijs: de grens is ONBEKEND; zij is in de gelezen bronnen niet gevonden.
- Impact: een grens die niet is bevestigd, kan verkeerd worden toegepast.
- Ernst: UNKNOWN. Status: RESOLVED (18-10-2026, `FUNCTIONEEL-DESIGN.md` gecorrigeerd; F158). Actie: grens verwijderen of bevestigen.

**B9. FUNCTIONEEL-DESIGN.md verwijst naar art. 20/12a BW voor verlegging**
- Beschrijving: het functioneel ontwerp noemt art. 20 en 12a BW voor de verlegging.
- Bewijs: vermoedelijk is de Wet OB 1968 de juiste wet [S4][S8]. Dit is nog niet geverifieerd.
- Impact: een verkeerde wetsverwijzing in het ontwerp.
- Ernst: UNKNOWN. Status: RESOLVED (18-10-2026, `FUNCTIONEEL-DESIGN.md` gecorrigeerd; F158). Actie: wetsverwijzing laten controleren.

**B10. Toelichting bij rubriek 1a is niet zelf geopend**
- Beschrijving: de repository-CSV zegt bij rubriek 1a: "Omzet uit het eenloketsysteem (OSS) niet invullen".
- Bewijs: de tekst komt uit de Toelichting 2026, die niet zelf is geopend.
- Impact: de tekst is niet geverifieerd.
- Ernst: UNKNOWN. Status: REPORTED. Actie: tekst controleren aan de officiële Toelichting 2026 voordat hij wordt gewijzigd.

## 4. Besluit

**Besluit van Claude, 18-10-2026, op verzoek van de operator.** Dit besluit is TE VALIDEREN door een registeraccountant.

**Gekozen optie (a):** de vlaggen blijven bestaan.
- KOR en kasstelsel zijn een status van de ondernemer. Ze zijn niet uit boekingen af te leiden. Daarom blijven het vlaggen.
- Er komt een melding die is afgeleid uit de btw-codes die per tijdvak werkelijk zijn gebruikt. Bijvoorbeeld: er zijn verlegde inkopen geboekt, maar de verlegging-vlag staat uit.
- Er komt een plausibiliteitscontrole. Voorbeeld: de KOR-vlag staat aan, maar er is btw groter dan nul geboekt. De app toont dan een waarschuwing.

**Geldigheid van de vlaggen (I3):** de vlaggen KOR en kasstelsel krijgen een geldig-vanaf- en geldig-tot-datum. Een wijziging maakt een nieuwe periode aan; historie wordt niet overschreven.

**Gecorrigeerde waarschuwingsteksten (voorstel, TE VALIDEREN):**

- **KOR:** "Bij de KOR brengt u geen btw in rekening en doet u in principe geen btw-aangifte. Deze aangifte is dan niet nodig, behalve bij EU-handel. Boven EUR 20.000 per kalenderjaar moet u zich afmelden."
- **OSS:** "Verkopen aan EU-particulieren boven EUR 10.000 per jaar gaan via de Unieregeling (eigen kwartaalaangifte). Deze app berekent die aangifte niet."
- **Verlegging:** "Verlegde btw staat bij u als afnemer in rubriek 2 of 4 en is in dezelfde aangifte aftrekbaar. Deze app berekent die rubrieken nog niet."
- **Kasstelsel:** "Bij het kasstelsel is de btw verschuldigd bij ontvangst, niet bij factuur. Voorbelasting blijft op factuurdatum. Deze app bepaalt het tijdvak nog op factuur- of boekdatum."

**Stand van de uitvoering (18-10-2026).**
- Uitgevoerd: de vlaggen blijven; KOR en kasstelsel hebben een geldigheid (migratie 023); de gecorrigeerde teksten
  staan in de app en in de onboarding; de melding over verlegging volgt de werkelijk gebruikte codes van het tijdvak
  (ook met het kenmerk uit); een plausibiliteitswaarschuwing bij een KOR-vlag met geboekte btw; het kasstelsel
  blokkeert het gereedmelden (bevinding V01, strakker dan T4: zie `BESLUITEN-FISCAAL.md` T4-KASSTELSEL). De teksten
  blijven `TE VALIDEREN` (besluit op basis van onderzoek, zonder registeraccountant).
- Nog niet uitgevoerd: een ingangsdatum die de gebruiker zelf kiest (`VOORTGANG.md` F149), de correcties in
  `FUNCTIONEEL-DESIGN.md` (B7, B8, B9; F150), OSS-codes en rubriek 3c (B3).
- Blijft `ONBEKEND`: de ingangsdatum van OSS, de minimale deelnameduur van de KOR, de omzetgrens en het wetsartikel van
  het kasstelsel.

## 5. Bronnen

De bronnen zijn in deze stap gebruikt als onderzoeksresultaat. Waar een bron alleen als zoekresultaat is gezien, staat dat erbij.

- [S1] Belastingdienst, kleineondernemersregeling. https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/kleineondernemersregeling/kleineondernemersregeling
- [S2] Belastingdienst, KOR-voorwaarden. https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/kor-voorwaarden
- [S3] Belastingdienst, afmelden KOR. https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/afmelden-kor
- [S4] Wet OB 1968 (BWBR0002629). https://wetten.overheid.nl/BWBR0002629/ (alleen de inhoudsopgave gezien)
- [S5] Belastingdienst, kleineondernemersregeling in de Europese Unie (EU-KOR). https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/kleineondernemersregeling-in-de-europese-unie-eu-kor (alleen zoekresultaat)
- [S6] Belastingdienst, afstandsverkopen zoals e-commerce binnen de EU. https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/afstandsverkopen-zoals-e-commerce-en-diensten-voor-particulieren-in-andere-eu-landen/afstandsverkopen-zoals-e-commerce-binnen-de-eu/
- [S7] Belastingdienst, btw-goederen aan EU-particulieren. https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-goederen-eu-particulieren
- [S8] Belastingdienst, hoe werkt btw verleggen. https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/waarover_btw_berekenen/verleggingsregeling/hoe_werkt_btw_verleggen
- [S9] Kennisgroepen Belastingdienst, reikwijdte verleggingsregeling (KG 2102025 11). https://kennisgroepen.belastingdienst.nl/publicaties/kg210202511-reikwijdte-verleggingsregeling/ (alleen zoekresultaat)
- [S10] Belastingdienst, ik moet btw-aangifte doen, hoe vul ik die in. https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/ik-moet-btw-aangifte-doen-hoe-vul-ik-die-in
- [S11] Belastingdienst, kasstelsel. https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/bereken_het_bedrag/hoe_berekent_u_het_btw_bedrag/kasstelsel/kasstelsel
- [S12] Belastingdienst, voor wie geldt het kasstelsel. https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/bereken_het_bedrag/hoe_berekent_u_het_btw_bedrag/kasstelsel/voor_wie_geldt_het_kasstelsel
