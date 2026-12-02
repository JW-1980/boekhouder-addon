# Stichting en vereniging

**Status:** `GESCHREVEN` op 20-11-2026. De fasen SV-1 en SV-2 zijn gebouwd en **gedeeltelijk** getest (zie §3, §10
en `VOORTGANG.md`; de volledige poorten van de workspace zijn niet gedraaid, de desktop-crate en MySQL evenmin). Fase
SV-3 is gebouwd tot en met het scherm *Verkoop → Leden en contributie* (21-11-2026) en **gedeeltelijk**
getest (§4). De fasen SV-6 (§7), SV-7 (§8.1, vrijwilligers) en SV-9 (§8.3) zijn gebouwd, met schermen en meldingen, en **gedeeltelijk** getest (§7.8, §8.1.10, §8.3). De fasen SV-4, SV-5
en SV-8 hebben de status `ONTWERP`.

Opdracht van de operator (20-11-2026): "Bouw ook alles wat nodig en handig is voor een boekhouding van een
stichting en vereniging. Weet niet of we dat al doen, maar die ook laten kiezen tijdens onboarding." De besluiten
staan in `docs/BESLUITEN.md` (kop *Stichting en vereniging*, SV-1 t/m SV-9) en `docs/BESLUITEN-FISCAAL.md` (kop
*Stichting en vereniging: wettelijke en fiscale waarden 2026*). Het bronnenonderzoek staat letterlijk in
`docs/onderzoek/STICHTING-VERENIGING-2026-11-20.md`; elke waarde hieronder verwijst daarnaar met het punt
(bijvoorbeeld *A3*, *E1*).

## 1. Doel en afbakening

### 1.1 Wat er al was (inventaris 20-11-2026)

De rechtsvormen `stichting` en `vereniging` waren al te kiezen in de onboarding, in de cloud en in de opslag
(`crates/boekhoud-core/src/toegang.rs`, `migrations/*/001_basis.sql`). Er hing **geen gedrag** aan:

| Onderwerp | Stand vóór SV-1 |
|---|---|
| Rekeningschema | Het zzp-schema, met `3000 Eigen vermogen (particuliere ondernemer)`, privé-opnamen en gestort kapitaal. Geen reserves, fondsen of baten uit contributie en giften |
| Jaarafsluiting | Geen voorgestelde rekening voor het resultaat; geen bestemming |
| Benamingen | "Winst-en-verliesrekening" en "winst", ook voor een stichting of vereniging |
| Menu | *Fiscale winst* en *Vpb-voorbereiding* stonden in het menu; de app weigerde ze daarna |
| Inrichtingsvoorstel | Alleen de algemene aandachtspunten |
| Leden, contributie, giften, fondsen, kascommissie, ANBI, vrijwilligers | Bestonden niet |

Wel herbruikbaar: abonnementen en terugkerende facturen, SEPA-incasso met machtigingen, kostenplaatsen en
kostendragers, budget per rekening en maand, de rapportagelaag, de sportkantine (rubriek 1c) en de markering
*buiten de btw*.

### 1.2 Doel

Een stichting of vereniging kan haar wettelijke administratie voeren (art. 2:10 BW; *A1*) en verantwoorden: een
passend rekeningschema, een balans en een **staat van baten en lasten**, een bestemming van het saldo naar
reserves en fondsen, en hulp bij de verplichtingen die uit de wet en de Belastingdienst volgen. De rekenkern
bepaalt de cijfers (I5); niets wordt zonder akkoord geboekt (I6) of verzonden (I7).

### 1.3 Fasen

| Fase | Inhoud | Status |
|---|---|---|
| **SV-1** | Rekeningschema voor stichting en vereniging, inrichten, jaarafsluiting, benamingen, menu, aandachtspunten bij de inrichting | Gebouwd |
| **SV-2** | Bestemming van het saldo: register van reserves en fondsen (naam, soort, doel, besluit), bestemmingsboeking na de jaarafsluiting, verloopoverzicht | Gebouwd (gedeeltelijk getest) |
| **SV-3** | Ledenadministratie en contributie: leden, lidsoorten, contributieronde naar conceptfacturen en incasso | Gebouwd met scherm (gedeeltelijk getest; Stitch-ontwerpen sv3-01 t/m sv3-08) |
| **SV-4** | Giften en donateurs: giftregistratie, periodieke gift, jaaroverzicht van giften per gever | Gebouwd 21-11-2026 met scherm (gedeeltelijk getest; §5.8; Stitch-ontwerpen sv4-01 t/m sv4-04b) |
| **SV-5** | Verantwoording: staat van baten en lasten met begroting en vorig jaar, jaarstukken voor het bestuur of de algemene vergadering, kascommissie, termijnbewaking | Gebouwd, gedeeltelijk getest (staat in drie kolommen, jaarstukken, kascommissie, termijn met verlenging en taak, titel-9-signaal; titel 9 als instelling en een bewaarde vrije toelichting `ONTWERP`) |
| **SV-6** | ANBI en SBBI: status, publicatieplicht, signaal voor het standaardformulier | Gebouwd (gedeeltelijk getest) |
| **SV-7** | Vrijwilligers: vergoedingen met de maxima van de vrijwilligersregeling, signalen | Gebouwd met scherm (gedeeltelijk getest; §8.1) |
| **SV-8** | Btw voor stichting en vereniging: codes voor de vrijstellingen, grensbewaking fondswerving | `ONTWERP` |
| **SV-9** | Fiscale positie en registers: signaal Vpb-vrijstelling, register van uitkeringen (stichting) | Gebouwd (gedeeltelijk getest) |

Elke fase na SV-1 heeft nieuwe schermen en vraagt daarom eerst een geaccepteerd Stitch-ontwerp (`CLAUDE.md`
§4.12) en, waar zij een tabel toevoegt, een sceptische review (§0.9 punt 7).

### 1.4 Buiten dit ontwerp

- **Jaarrekening volgens titel 9 BW** voor een stichting of vereniging met een onderneming boven de grens van
  art. 2:360 lid 3 BW (*A6*): de helft van € 15.000.000 netto-omzet. De app meldt dat titel 9 dan geldt en dat
  zij die jaarrekening niet opstelt.
- **Modelindelingen volgens RJ 640, RJk C1, RJ 650 en RJk C2.** De bundels 2026 zijn niet vrij leesbaar (*G1*,
  *G4*); de modelindeling 2026 is `ONBEKEND`. De app noemt haar overzicht daarom "staat van baten en lasten" in
  de zin van art. 2:10 BW en claimt geen RJ-model.
- **Aangifte vennootschapsbelasting.** SV-9 geeft alleen een signaal.
- **Deponering.** Voor een stichting bestaat geen deponeringsplicht (*A7*: het wetsvoorstel is op 24-03-2026
  verworpen).
- **Rechtsvorm wijzigen** van of naar een stichting of vereniging (`docs/RECHTSVORM-WIJZIGEN-FO.md` N2).

## 2. Fase SV-1: rekeningschema, jaarafsluiting en benamingen

### 2.1 Rekeningschema

Nieuw bestand `data/grootboekschema/grootboekschema-stichting-vereniging.csv`, zelfde kolommen als het
zzp-schema. De RGS-codes komen letterlijk uit RGS 3.8 definitief (*I2*); de status van de RGS-koppeling is
`geverifieerd` waar de code en de naam in de bron staan. De btw-kolommen blijven leeg: of een bate belast,
vrijgesteld of buiten de btw is, hangt af van de tegenprestatie (*C1*, *C5*) en wordt niet door het schema
bepaald (SV-8).

| Nummer | Naam | Soort | RGS | Voor |
|---|---|---|---|---|
| 3600 | Stichtingskapitaal | passief | `BEivSevSti` | stichting |
| 3610 | Verenigingskapitaal | passief | `BEivSevVnk` | vereniging |
| 3620 | Continuïteitsreserve | passief | `BEivOvrCor` | beide |
| 3630 | Bestemmingsreserves | passief | `BEivBerBer` | beide |
| 3640 | Bestemmingsfondsen | passief | `BEivBefBef` | beide |
| 3650 | Overige reserves | passief | `BEivOvrOrs` | beide |
| 4610 | Contributies | opbrengst | `WOvbBueCtb` | beide |
| 4620 | Donaties en giften | opbrengst | `WOvbBueDeg` | beide |
| 4630 | Collecten | opbrengst | `WOvbBueCol` | beide |
| 4640 | Sponsoring | opbrengst | `WOvbBueSpo` | beide |
| 4650 | Nalatenschappen | opbrengst | `WOvbBueNal` | beide |
| 4660 | Overheidssubsidies | opbrengst | `WOvbOrsOel` | beide |
| 4670 | Overige subsidies | opbrengst | `WOvbOrsOsu` | beide |
| 7880 | Verstrekte subsidies en giften | kosten | `WKprTvlVsg` | beide |

De nummers 3600–3650, 4610–4670 en 7880 waren in geen meegeleverd schema in gebruik.

Regels bij het inrichten (`richt_rekeningschema_in`), alleen als de rechtsvorm `stichting` of `vereniging` is:

1. De rekeningen hierboven worden ingericht; `3600` alleen bij een stichting, `3610` alleen bij een vereniging.
2. De rekeningen uit het basisschema die bij een ondernemer of een kapitaalvennootschap horen, worden **niet**
   ingericht: `2410`, `2411`, `2421`, `3000`, `3010`–`3015` en `3020` (RGS `BEivGok`, `BEivAgi`, `BEivOkc`,
   `BEivKap…`). Een stichting of vereniging heeft geen gestort aandelenkapitaal, geen agio en geen privé.
   `2420 Eigen vermogen - winstreserve` (`BEivOvrAlr`, algemene reserve) blijft.
3. Een bestaande administratie verliest niets: inrichten voegt alleen toe. Staat een van de rekeningen van
   punt 2 er al, dan blijft zij staan; de gebruiker zet haar zelf inactief.
4. *Meegeleverde rekeningen bijwerken* en de herkomst van een rekening kennen het nieuwe schema (herkomst
   `stichting_vereniging`, in het scherm *Meegeleverd (stichting en vereniging)*), alleen bij deze twee
   rechtsvormen. Een stichting of vereniging van vóór SV-1 krijgt de nieuwe rekeningen via *Rekeningen
   bijwerken*. De herkomst telt het hele schema: een eigen `3610` in een stichting heet ook meegeleverd, al
   richt de app haar daar niet in; zo leiden desktop en cloud dezelfde herkomst af.
5. Een andere rechtsvorm krijgt deze rekeningen nooit; een eigen `3600` in een bv blijft een eigen rekening.
6. Kiest een stichting of vereniging de **MKB-uitbreiding**, dan komt die zonder de rekeningen voor dividend en
   de directeur-grootaandeelhouder: `1240`, `2300`, `2310` en `2451` (besluit SV-MKB). De rest van de
   uitbreiding blijft, ook `8900` en `8910`.

Er is geen migratie: het schema is seed-data en de rekeningen staan in de bestaande tabellen.

### 2.2 Jaarafsluiting

- De voorgestelde rekening voor het saldo is **`3650 Overige reserves`** (besluit SV-3). De gebruiker kan elke
  andere eigen-vermogensrekening kiezen. Ontbreekt `3650`, dan stelt de app niets voor en zegt zij dat de
  rekeningen voor stichting en vereniging via *Rekeningschema → Inrichten* kunnen worden toegevoegd.
- De tekst bij de afsluiting spreekt van "het saldo van baten en lasten" en noemt geen winst, geen dividend en
  geen vennootschapsbelasting.
- De bestemming naar reserves en fondsen gebeurt na de afsluiting bij *Reserves en fondsen → Saldo bestemmen*
  (SV-2, §3). De app zegt dat bij de afsluiting en biedt na een geslaagde afsluiting de knop *Saldo bestemmen*.

### 2.3 Benamingen

Bij een stichting of vereniging heet in het menu, in de koppen en in de afdruk:

| Elders | Stichting en vereniging |
|---|---|
| Winst-en-verliesrekening | Staat van baten en lasten |
| Opbrengsten / Kosten (koppen in dat overzicht) | Baten / Lasten |
| Winst, Verlies, Resultaat (uitkomst van dat overzicht) | Saldo van baten en lasten |

Grond: art. 2:10 lid 2 BW noemt "de balans en de staat van baten en lasten" (*A1*). De cijfers en de indeling
veranderen niet; alleen de naam. De routes blijven gelijk.

### 2.4 Menu en weigeringen

- *Fiscale winst* en *Vpb-voorbereiding* staan bij een stichting of vereniging niet in het menu. De app weigerde ze al; een menupunt dat altijd weigert is een defect.
- Een directe aanroep blijft geweigerd, met een melding die de rechtsvorm noemt en zegt dat een stichting of
  vereniging alleen vennootschapsbelasting betaalt voor zover zij een onderneming drijft (art. 2 lid 8 Wet
  Vpb; *B1*) en dat de app daarvoor nog geen berekening heeft.

### 2.5 Aandachtspunten bij de inrichting

Het regelgebaseerde inrichtingsvoorstel toont bij een stichting of vereniging, naast de algemene punten:

| Punt | Tekst (kern) | Bron |
|---|---|---|
| Jaarstukken | Binnen zes maanden na het boekjaar maakt het bestuur een balans en een staat van baten en lasten | art. 2:10 lid 2 BW (*A1*) |
| Vereniging: verantwoording | Het bestuur legt binnen zes maanden verantwoording af aan de algemene vergadering; zonder accountant of raad van commissarissen benoemt de vergadering een commissie van ten minste twee leden die geen bestuurder zijn | art. 2:48 BW (*A3*) |
| Eigen vermogen | Het schema heeft reserves en fondsen; een bestemmingsfonds is geld waaraan een derde een bestemming gaf, een bestemmingsreserve geld waaraan het bestuur die gaf | begrippen uit RJ-Uiting 2016-13 (*G3*; bron uit 2016, als begrip gebruikt, niet als model 2026) |
| Vennootschapsbelasting | Alleen voor zover de organisatie een onderneming drijft; de app berekent dit niet | art. 2 lid 8 Wet Vpb (*B1*) |
| Btw | Giften, donaties en contributie zonder tegenprestatie zijn onbelast; voor sport, fondswerving en sociaal-cultureel werk bestaan vrijstellingen. Kies per bate de juiste btw-behandeling | Belastingdienst (*C1*, *C5*) |

Het punt over de ondernemersaftrek en het punt over de bv verschijnen niet. De rekeninglijst van het voorstel
toont de kapitaalrekening (`3600` of `3610`), `3650`, `4610` en `4620` in plaats van `3000`. Geen bedrag in deze teksten komt
uit een model (I5); de teksten noemen in SV-1 geen grensbedragen.

### 2.6 Onboarding

De keuze stichting of vereniging bestond al. In SV-1 verandert alleen wat erop volgt: het schema van §2.1, de
aandachtspunten van §2.5 en de standaardweergave (uitgebreid; ongewijzigd). Vervolgvragen (ANBI, leden,
kascommissie) horen bij SV-3 tot en met SV-6 en vragen een Stitch-ontwerp.

### 2.7 Cloud

De cloud-API richt geen rekeningschema in (bestaand gedrag) en rekent niet (SA-REKEN-1). Zij herkent de herkomst
`stichting_vereniging` van een rekening op dezelfde manier als `vof`: alleen bij de passende rechtsvorm.

## 3. Fase SV-2: bestemming van het saldo

Gebouwd op 20-11-2026 en **gedeeltelijk** getest (zie `VOORTGANG.md`). Besluiten SV-10 tot en met SV-21
(`docs/BESLUITEN.md`, ter bevestiging door de operator). De rekenregels staan in
`crates/boekhoud-core/src/reservefonds.rs`; het scherm staat onder *Boekhouding → Reserves en fondsen* met de
tabbladen *Register*, *Saldo bestemmen* en *Verloopoverzicht* (ontwerp: `design/REVIEW.md`, kop *Reserves en
fondsen en bestemming van het saldo — SV-2*). Alleen bij rechtsvorm stichting of vereniging: het menu toont het
scherm anders niet en elke use-case weigert met "Reserves en fondsen en de bestemming van het saldo zijn er
alleen voor een stichting of een vereniging". De functie draait op de desktop; in de cloud-webclient bestaat het
scherm niet en weigeren de methoden met "niet in de cloud".

### 3.1 Register van reserves en fondsen

Een **post** is een subadministratie op een eigen-vermogensrekening.

| Veld | Regel |
|---|---|
| Nummer | Loopt op; een uitgegeven nummer komt nooit terug, ook niet na verwijderen (teller) |
| Naam | 1 tot en met 100 tekens; uniek in de administratie, hoofdletterongevoelig en accentgevoelig ("Keuken" is "keuken", "Cafe" is niet "Café"). De kern berekent de sleutel (trim en Unicode-kleine letters); beide dialecten bewaren die met een unieke index (migratie 434, naamsleutel in migratie 437; MySQL met `utf8mb4_bin`, omdat de tabelcollatie accentongevoelig is) |
| Soort | Continuïteitsreserve, bestemmingsreserve, bestemmingsfonds of overige reserve (begrippen: *G3*; geen RJ-model, §1.4) |
| Doel | Hoogstens 500 tekens; verplicht bij een bestemmingsreserve en een bestemmingsfonds |
| Beperking opgelegd door | Volgt uit de soort: het bestuur bij een bestemmingsreserve, een derde bij een bestemmingsfonds, niemand bij de andere twee |
| Naam van de derde | Verplicht bij een bestemmingsfonds (hoogstens 200 tekens); bij elke andere soort leeg |
| Datum van het besluit | Verplicht bij een bestemmingsreserve en een bestemmingsfonds; niet in de toekomst. Bij een fonds is dit de datum van de beschikking of schenking |
| Kenmerk van het besluit | Optioneel, hoogstens 80 tekens |
| Grootboekrekening | Een actieve passiefrekening met een RGS-code die met `BEiv` begint, niet `0100`. De app stelt per soort `3620`, `3630`, `3640` of `3650` voor als die rekening in het schema staat |
| Status | Actief of afgesloten |

- **Vast na een mutatie.** Zodra er een beginstand of bestemming op een post staat, veranderen de soort en de
  rekening niet meer (het verloop en de aansluiting hangen ervan af). Naam, doel, derde en besluit blijven te
  wijzigen; de auditregel noemt oud en nieuw.
- **Afsluiten** kan alleen bij stand nul. Een afgesloten post krijgt geen bestemming, geen beginstand en geen
  tegenmutatie bij terugdraaien (§3.3); hij kan worden heropend.
- **Verwijderen** kan alleen zolang er geen beginstand op staat en de post in geen enkele bestemming voorkomt
  (ook niet in een concept of een ingetrokken concept). Daarna geldt de bewaarplicht (art. 52 AWR).
- **Beginstand.** Per post één keer, bij de ingebruikname en vóór elke andere mutatie: datum, bedrag (nul of meer,
  hoogstens twee decimalen) en een toelichting. De beginstand **boekt niets** in het grootboek; zij zegt welk deel
  van het saldo dat al op de rekening staat bij deze post hoort. De datum ligt niet in de toekomst. Een nieuwe post
  met een beginstand wordt in **één transactie** bewaard (post, teller, beginstand en auditregels): wordt de
  beginstand geweigerd, dan is ook de post niet bewaard.
- Andere mutaties ontstaan **alleen** uit een goedgekeurde bestemming (§3.3) of uit het terugdraaien ervan. Er is
  geen losse handmatige stand. De database dwingt dat af (migratie 434).

### 3.2 Saldo, bronrekening en wat er nog te bestemmen is

- Een boekjaar kan worden bestemd als het met de jaarafsluiting is afgesloten (§2.2). De **bronrekening** is de
  rekening waarop die afsluiting het saldo boekte; het **saldo** is het saldo van baten en lasten van dat boekjaar
  (een overschot is positief, een tekort negatief).
- **Al bestemd** is de som van de geboekte, niet teruggedraaide bestemmingen van dat boekjaar. **Nog te bestemmen**
  is saldo min al bestemd. Aanvullend bestemmen mag: één boekjaar kan meer dan één bestemmingsboeking hebben.
- **Boekjaar in een beginstand.** Eindigt een boekjaar op of vóór de laatste beginstanddatum van de posten op de
  bronrekening, dan is het saldo in die beginstanden begrepen: het wordt niet opnieuw bestemd en telt niet als
  "nog te bestemmen". Een post met een beginstand per een datum op of na het einde van een boekjaar kan het saldo
  van dat boekjaar ook niet ontvangen.

### 3.3 De bestemming

De gebruiker vult per post een bedrag in: een **toevoeging** (positief) of een **onttrekking** (negatief). De
rekenkern controleert en stelt de journaalpost op; de pagina rekent niet (I5).

1. Elk bedrag is niet nul, heeft hoogstens twee decimalen (I1; er wordt niet afgerond) en hoort bij één actieve
   post; een post staat hoogstens één keer in de verdeling.
2. **Geen post onder nul**: een onttrekking is hoogstens de stand van de post.
3. **De som van de verdeling is het bedrag dat van de bronrekening afgaat.** De journaalpost: de bronrekening
   debet voor de som (bij een negatieve som credit); per rekening de toevoegingen samen credit en de onttrekkingen
   samen debet. Debet is gelijk aan credit. Een post op de bronrekening zelf (het deel dat als overige reserve
   blijft staan) geeft een creditregel op die rekening naast de debetregel van de som.
4. **Aansluiting** (§3.4): elke rekening van een post in de verdeling, en de bronrekening als daar posten op
   staan, sluit aan op het grootboek of het verschil is verklaard. Anders weigert de kern met de rekening en het
   verschil.
5. **Uitdrukkelijke bevestiging.** Blijft de som binnen wat er nog te bestemmen is (zelfde teken, niet groter) en
   wisselt de bronrekening niet van teken, dan is geen bevestiging nodig; wat overblijft, blijft op de
   bronrekening staan. Is de som groter dan het nog te bestemmen saldo, heeft zij het andere teken, of gaat het
   saldo van de bronrekening door de boeking van credit naar debet (of omgekeerd), dan toont de app precies die
   punten en moet de gebruiker de verdeling uitdrukkelijk bevestigen. Zonder die bevestiging bewaart de app geen
   concept en boekt zij niets.
6. **Boekdatum**: de eerste dag van de eerste open maand na het boekjaar, dezelfde regel als de afsluitboeking
   (`eerste_open_datum_na`). Omschrijving: "Bestemming saldo" met de naam van het boekjaar.

**Concept en akkoord (I6).** *Controleren* toont de som, het restant, de nieuwe stand per post en de punten die
bevestiging vragen. *Concept maken* bewaart de verdeling als concept; er is dan nog niets geboekt en de standen
zijn niet veranderd. Per boekjaar staat er **hoogstens één open concept**: een tweede concept (ook door een
dubbele klik) wordt geweigerd met "Er staat al een concept voor dit boekjaar klaar. Keur het goed of trek het in."
Het open concept wijzigen kan wel. Veranderen de bedragen na *Controleren*, dan zegt het scherm dat de controle
opnieuw moet en staat *Concept maken* uit tot dan. Het concept toont de journaalpost. *Concept verwijderen* trekt het in (het blijft bewaard met
de status ingetrokken). *Goedkeuren en boeken* is het akkoord: de kern controleert de verdeling opnieuw tegen de
stand van dat moment, boekt de journaalpost en legt **in dezelfde transactie** de status en de mutaties per post
vast. Mislukt een van die stappen, dan is er niets geboekt en blijft het concept staan.

Het concept is een eigen concept van de bestemming en geen concept in het scherm *Memoriaal* (besluit SV-12): de
verdeling per post is in een memoriaalconcept niet uit te drukken, en een concept dat daar kan worden gewijzigd of
geboekt, zou de posten en het grootboek uit elkaar laten lopen. De boeking zelf loopt wel via de bestaande
boekroute van de kern en de opslag, met de gewone auditregel van een journaalpost.

**Terugdraaien (I4).** Een geboekte bestemming wordt nooit verwijderd of gewijzigd. *Terugdraaien* vraagt een reden
en maakt een tegenboeking op de datum van de handeling (in een open periode), met in dezelfde transactie de
tegenmutaties per post. De kern weigert als een post daardoor onder nul zou komen (de toevoeging is intussen
onttrokken). Het saldo is daarna weer te bestemmen. Een bestemmingsboeking kan niet met een losse tegenboeking in
het journaal worden gecorrigeerd: de app verwijst dan naar *Saldo bestemmen*. Staat in de bestemming een post die
intussen is **afgesloten**, dan weigert de kern ("Post '…' is afgesloten. Heropen de post eerst; daarna kunt u
deze bestemming terugdraaien."): terugdraaien zou een afgesloten post weer een stand geven.

### 3.4 Aansluiting met het grootboek

Per rekening waarop een post staat toont de app: het saldo in het grootboek (credit positief), de som van de
posten, het nog te bestemmen saldo van afgesloten boekjaren waarvan dit de bronrekening is, en het **verschil**:
grootboek min posten min nog te bestemmen. Bij verschil nul sluit de rekening aan.

Een verschil ontstaat bijvoorbeeld door een memoriaalboeking rechtstreeks op `3630`, of door een beginstand
zonder saldo in het grootboek. De app meldt het met het bedrag en de richting. Ander werk wordt niet geblokkeerd;
een **nieuwe bestemming op die rekening wel**, tot de gebruiker:

- het verschil **wegboekt** met een memoriaalboeking, of
- het **verklaart**: een toelichting bij precies dit bedrag. De client stuurt het verschil mee dat de gebruiker zag
  (als tekst, nooit als getal met drijvende komma); is het actuele verschil intussen anders, dan weigert de app met
  "Het verschil is intussen veranderd. Ververs het scherm en bekijk het nieuwe verschil." De verklaring is
  onveranderlijk en geldt alleen zolang het verschil dat bedrag is; verandert het verschil, dan blokkeert de
  rekening opnieuw.

### 3.5 Verloopoverzicht

Per boekjaar, per post: beginstand, toevoegingen, onttrekkingen en eindstand, met een subtotaal per soort en een
totaal. Beginstand plus toevoegingen min onttrekkingen is de eindstand.

- Een bestemming telt mee in **het boekjaar waarvan het saldo is bestemd**, niet in het jaar van de boekdatum
  (zoals de afsluitboeking aan het afgesloten jaar wordt toegerekend).
- De beginstand van een boekjaar is: de beginstanden met een datum tot en met het einde van dat boekjaar, plus de
  bestemmingen van eerdere boekjaren.
- Wordt een bestemming later teruggedraaid, dan blijft het verloop van eerdere boekjaren ongewijzigd (SV-41, vervangt
  de tweede zin van SV-18). De tegenmutatie telt als mutatie in het boekjaar waarin de boekdatum van de tegenboeking
  valt: het terugdraaien van een toevoeging is daar een onttrekking, van een onttrekking een toevoeging. Zo volgt het
  verloop het grootboek en blijft een vastgesteld overzicht aansluiten op de balans van dat jaar.
- Een post zonder stand en zonder mutatie in of vóór het boekjaar staat er niet in.
- Export als CSV via het gedeelde exportmechanisme (venster *Opslaan als* van de desktop; `;`, UTF-8 met BOM,
  decimale komma).

### 3.6 Fouten en weigeringen

Elke weigering noemt in het Nederlands wat er mis is en wat de gebruiker kan doen: een veld van een post, een
boekjaar dat niet is afgesloten of in een beginstand zit, een lege verdeling, een onbekende, dubbele of afgesloten
post, een ongeldig bedrag, een post onder nul, een rekening die niet aansluit, een ontbrekende bevestiging, een
bestemming die al is verwerkt, een ontbrekend akkoord, een lege reden bij terugdraaien, een gesloten periode en
een gearchiveerde administratie. Na een weigering is er niets bewaard.

### 3.7 AI

Geen AI in SV-2 (AI Opportunity Assessment, `CLAUDE.md` Chapter 9). De verdeling van het saldo is een besluit van
het bestuur of de algemene vergadering; een model heeft daar geen bron voor en mag geen bedrag voorstellen (I5).
De rekenkern controleert alleen. Een latere fase kan een gift met een bestemming van de gever (SV-4) als
regelgebaseerd voorstel bij het juiste fonds aanbieden; dat is geen AI.

### 3.8 Acceptatiecriteria SV-2

1. Een stichting of vereniging kan een post van elke soort vastleggen; een fonds zonder derde, een
   bestemmingsreserve zonder doel of besluitdatum en een rekening die geen eigen vermogen is, worden geweigerd.
2. Een andere rechtsvorm ziet het scherm niet en krijgt van elke use-case de weigering.
3. Na de jaarafsluiting naar `3650` is het hele saldo "nog te bestemmen" en sluit `3650` aan.
4. Een concept verandert het grootboek en de standen niet; pas *Goedkeuren en boeken* boekt, en de journaalpost
   en de mutaties bestaan daarna allebei of geen van beide.
5. De journaalpost sluit; de som van de verdeling is het bedrag van de bronrekening; na een volledige bestemming
   is er niets meer te bestemmen en sluit elke rekening aan.
6. Een onttrekking boven de stand, een verdeling op een rekening met een onverklaard verschil en een verdeling
   boven het saldo zonder bevestiging worden geweigerd.
7. Terugdraaien maakt een tegenboeking, zet de standen terug en maakt het saldo weer te bestemmen.
8. Het verloopoverzicht sluit per post en in de totalen, en rekent de bestemming toe aan het bestemde boekjaar.
9. Lezen vraagt *Rapportage*; wijzigen en bestemmen vraagt *Boekhouding — Perioden afsluiten* (§9).

### 3.9 Niet in SV-2

- De cloud-API en de cloud-webclient (de tabellen bestaan in MySQL, de code niet).
- RGS 3.9-codes voor resultaatbestemming: nog bèta (*I1*), niet gebruikt.
- De staat van baten en lasten met resultaatbestemming onderaan en de jaarstukken: SV-5.
- Een gift met een bestemming automatisch naar een fonds: SV-4.

## 4. Fase SV-3: leden en contributie

Gebouwd op 20-11-2026 tot en met de applicatielaag, de desktopcommando's en het contract, en **gedeeltelijk**
getest (zie `VOORTGANG.md`). Het scherm *Verkoop → Leden en contributie* (`apps/web/src/paginas/LedenContributiePagina.tsx`)
is op 21-11-2026 gebouwd naar de ontwerpen sv3-01 t/m sv3-08 (`design/REVIEW.md`): inrichten, ledentabel, lid toevoegen,
lidmaatschap wijzigen, beëindigen en verwijderen, lidsoort toevoegen en wijzigen, contributie per datum,
contributieronde en ledenverloop. Niet nagebouwd uit het ontwerp: een filterknop (het FO noemt geen filters) en een
totaalregel onder de ledentabel (die zou een optelling in de webclient vragen, I5). Een bedrag van een lidsoort
verwijderen (`verwijderLidsoortBedrag`) heeft nog geen ontwerp en staat niet in het scherm. De vaste ontwerpbesluiten van de regisseur staan in `docs/BESLUITEN.md` (SV-23 tot en met
SV-31, ter bevestiging). De rekenregels staan in `crates/boekhoud-bedrijfsvoering/src/leden.rs`, naast de abonnementen
waarvan de pro-rataregel wordt hergebruikt (`abonnementen::pro_rata`).

Alleen bij rechtsvorm stichting of vereniging: elke use-case weigert anders met "Leden en contributie zijn er alleen
voor een stichting of een vereniging. Deze administratie heeft een andere rechtsvorm." De functie draait op de
desktop; in de cloud-webclient weigeren de methoden met "niet in de cloud" (`cloud-poort-niet.ts`). Een stichting
gebruikt dezelfde module voor donateurs of deelnemers die periodiek bijdragen; de teksten zeggen "leden".

### 4.1 Inrichten en privacy

De ledenadministratie is ingericht zodra de gebruiker één vraag heeft beantwoord: "Zegt het lidmaatschap iets over
geloof, levensovertuiging, politieke opvatting, vakbondslidmaatschap of gezondheid?" Zonder antwoord weigert de app
("Beantwoord de vraag …"), en zolang de administratie niet is ingericht, kan er geen lid worden vastgelegd. Bij *ja*
toont het overzicht de vaste waarschuwing: de lidgegevens zijn bijzondere persoonsgegevens (art. 9 AVG), leg alleen vast
wat nodig is voor de contributie; een gekoppelde AI-client (MCP) krijgt leden en hun facturen niet te zien; de
AI-functies in de app zelf, zoals het verwerken van bankmutaties, kunnen namen en omschrijvingen van betalingen van
leden wel naar het gekozen model sturen; daarom werken de bankronde (A03) en de herkenning van terugkerende kosten
(A135) in zo'n administratie alleen met een lokaal model (SV-40): met een internetmodel toont de knop *Niet toegestaan*
met de uitleg, weigert de router zonder stille overstap naar een ander model, en weigert ook de vastlegging van een
verzending vóór er iets naar een aanbieder gaat. Bij het inrichten kiest de
gebruiker ook de regel voor pro rata (§4.5). Beide zijn later te wijzigen; elke wijziging is een auditregel.

**Gegevensminimalisatie (§3.15).** Een lid is een bestaande relatie (klant) met een lidmaatschap; de module bewaart
naast de relatie alleen lidnummer, lidsoort, ingang, einde en reden. Geen geboortedatum, geslacht of andere
persoonsgegevens.

**AI en MCP.** SV-3 heeft geen eigen AI-pad en geen MCP-tool voor leden. Staat de vlag *bijzondere
persoonsgegevens* aan, dan geldt in de MCP-poort (`crates/boekhoud-app/src/mcp.rs`, met de hulp
`Praktijk::lidafscherming`) voor elke relatie met een lidnummer in die administratie, ook een oud-lid:

| MCP-tool | Gedrag bij de vlag aan |
|---|---|
| `zoek_relaties` | slaat de relatie over, ook bij een zoekopdracht op haar schuilnaam |
| `zoek_facturen` | slaat elke factuur van die relatie over (niet alleen contributie) |
| `lees_factuur` | weigert met dezelfde melding als een onbekend nummer ("Factuur 7 bestaat niet.") |
| `stel_memoriaal_voor` | een factuur van die relatie als bron: dezelfde melding als een onbekende factuur; haar schuilnaam in de tekst: "bestaat niet in deze administratie" |
| `stel_relatie_voor` | een wijziging van die relatie: "Relatie 3 bestaat niet." |
| `proefbalans`, `kerncijfers`, `btw_overzicht` | ongewijzigd: totalen zonder relatie |
| `koppel_bon_voor`, `praktijk_*`, `stel_klantvraag_voor` | ongewijzigd: geen relatie of factuur van de administratie |

Met de vlag uit, of zonder ledenadministratie, verandert er niets. De **ingebouwde AI-functies** zijn niet afgeschermd:
de AI-ronde over bankmutaties (A03) stuurt tegenpartij, IBAN en omschrijving van open mutaties, en de herkenning van
terugkerende kosten (A135) de naam van de tegenpartij, naar het gekozen model; een betaling is vóór het koppelen niet
betrouwbaar aan een lid toe te wijzen. Dat staat in de waarschuwing en is gemeld als bevinding. De assistentcontext
(ASSIST-1) bevat geen relatie-, factuur- of bankgegevens.

### 4.2 Lidsoort

| Veld | Regel |
|---|---|
| Naam | 1 tot en met 100 tekens; uniek in de administratie, hoofdletterongevoelig en accentgevoelig (sleutel van de kern, zoals SV-22) |
| Periode | Maand, kwartaal of jaar. Ligt vast zodra er contributie op is gefactureerd (dan een nieuwe lidsoort) |
| Contributie | Bedrag per periode **exclusief btw** (de conventie van een factuurregel: eenheidsprijs exclusief btw), nul of meer, hoogstens twee decimalen (I1), **vanaf een datum**. Een bedrag verandert nooit; een nieuw bedrag krijgt een eigen ingangsdatum (I3). Een bedrag kan alleen weg zolang er op of na zijn ingangsdatum geen contributie is gefactureerd, en nooit het laatste |
| Btw-code | **Verplicht, zonder voorselectie** (besluit SV-9): een btw-code voor verkoop die vandaag geldt in de codetabel van de administratie. Of contributie belast, vrijgesteld of buiten de btw is, hangt af van de tegenprestatie (*C1*, *C5*). De markering *buiten de btw* (migratie 042) bestaat alleen per journaalregel; de verkoopfactuurlaag kent haar niet en biedt daarom geen keuze "buiten de btw" (bevinding) |
| Opbrengstrekening | Een actieve opbrengstrekening; standaard `4610 Contributies` als die in het schema staat |
| Debiteurenrekening, btw-rekening | Een actieve actief- respectievelijk passiefrekening; standaard `1200` en `2100` als die bestaan |
| Actief | Een inactieve lidsoort krijgt geen nieuwe leden en doet niet mee in een ronde. Een lidsoort wordt nooit verwijderd |

### 4.3 Lid en lidmaatschap

- **Relatie.** Een lid is een bestaande relatie die **klant** is (zij krijgt contributiefacturen). De tabel `relatie`
  verandert niet. Is de gekozen relatie geen klant, dan weigert de app met de uitleg om bij de relatie *klant* aan te
  zetten; een nieuwe relatie maakt de gebruiker als klant via de bestaande relatieroute. Een samengevoegde relatie
  (alleen te lezen) wordt geen lid.
- **Lidnummer.** Het lidnummer hoort bij de relatie: één nummer per relatie, ook na opnieuw lid worden. De app geeft
  het volgende nummer uit (hoogste ooit plus één); de gebruiker mag bij de eerste keer een eigen nummer opgeven als dat
  nog nooit is uitgegeven. Een uitgegeven nummer verandert niet en komt nooit terug (database: geen verwijdering; de
  enige wijziging is het ontkoppelen hieronder).
- **Relatie verwijderen** (recht op vergetelheid zonder grond in de bewaarplicht). Een relatie met een lidnummer maar
  zonder lidmaatschap met contributie mag weg als zij aan de gewone voorwaarden voldoet (geen facturen, geen concepten,
  geen VIES-controle): haar lidmaatschappen zonder contributie verdwijnen mee, het lidnummer blijft bezet zonder relatie
  (`relatie_id` leeg, `ontkoppeld_utc` gezet) en komt nooit terug, met een auditregel per stap. Heeft een lidmaatschap
  contributie, dan weigert de app: "Deze relatie is lid met gefactureerde contributie en wordt daarom niet verwijderd
  (bewaarplicht art. 52 AWR). Beëindig het lidmaatschap met een einddatum."
- **Lidmaatschap.** Lidsoort, ingangsdatum, einddatum (optioneel), reden van beëindiging en toelichting. De reden is
  verplicht bij een einddatum en leeg zonder: *opgezegd door het lid*, *opgezegd namens de vereniging of stichting*,
  *ontzetting*, *overlijden* (de vier wijzen van art. 2:35 lid 1 BW), *andere lidsoort* of *anders* (toelichting
  verplicht). De toelichting is hoogstens 500 tekens.
- **Status** (afgeleid, op vandaag): *toekomstig* (ingang na vandaag), *lid*, *beëindigd* (einde vóór vandaag).
- **Geen overlap.** Twee lidmaatschappen van dezelfde relatie overlappen niet (kern en database). Een overstap naar een
  andere lidsoort is: het oude lidmaatschap beëindigen (reden *andere lidsoort*) en een nieuw beginnen.
- **Vast na facturering.** Zodra er contributie op een lidmaatschap is gefactureerd, liggen relatie, lidsoort en
  ingangsdatum vast en wordt het niet meer verwijderd (bewaarplicht art. 52 AWR); beëindigen kan altijd.
- **Machtiging** (alleen lezen, en alleen met leesrecht op *Bank — Betaalpakket*, het recht dat de incassolaag zelf
  eist; anders leeg). Het overzicht toont per lid of de relatie een bruikbare SEPA-machtiging heeft, met de
  regel van de incassolaag (`boekhoud_bank::bepaal_volgorde` op vandaag: ingetrokken, nog niet geldig, eenmalig al
  gebruikt of vervallen na 36 maanden). Machtigingen beheert de gebruiker bij *Verkoop → Incasso*.

### 4.4 Contributieronde

1. De gebruiker kiest één of meer **actieve** lidsoorten, de eerste dag van de periode (de eerste van een maand) en een
   factuurdatum. Per lidsoort loopt de periode van die dag tot en met de dag vóór dezelfde dag een maand, kwartaal of
   jaar later (een verenigingsjaar van september tot en met augustus kan dus).
2. **Voorstel** (bewaart niets): per relatie en lidsoort één regel, uit alle lidmaatschappen van die relatie met die
   lidsoort die niet vóór de periode eindigden. Het bedrag is het bedrag dat **op de eerste dag van de periode** geldt,
   met pro rata volgens §4.5. Niet opgenomen, met de reden in het Nederlands:
   - *al gefactureerd voor (een deel van) deze periode*: er is al een concept of factuur voor die relatie en lidsoort
     waarvan de periode deze periode raakt;
   - *niet lid in deze periode*: het lidmaatschap begint na de periode (een lidmaatschap dat vóór de periode eindigde,
     staat er niet in);
   - de relatie kan geen factuur krijgen: samengevoegd, geen klant, of adres, postcode of plaats ontbreekt (nodig
     voor de factuur, art. 35a Wet OB);
   - *geen contributiebedrag op de eerste dag van de periode*;
   - *contributie is € 0,00* (bijvoorbeeld ereleden);
   - de lidsoort kan op de **factuurdatum** geen factuur dragen (I3): haar btw-code geldt dan niet of is geen
     verkoopcode, of haar opbrengst-, debiteuren- of btw-rekening bestaat niet, is inactief of heeft de verkeerde
     soort (met de naam van de code of rekening en wat de gebruiker kan doen);
   - *door u uitgesloten*: de gebruiker zette de regel uit.
   Bij *hele periode* krijgt een opgenomen regel een waarschuwing als de relatie in dezelfde periode ook onder een
   andere lidsoort lid is (een overstap): dan betaalt het lid voor beide het volle bedrag. De gebruiker kan per regel
   (relatie en lidsoort) uitzetten; het voorstel wordt dan opnieuw berekend. De regel steunt op het laatste
   lidmaatschap **met dagen in de periode**. Het voorstel toont het aantal conceptfacturen, het totaal exclusief btw,
   het aantal niet opgenomen en een **vingerafdruk**: SHA-256 over de factuurdatum en de gesorteerde opgenomen regels
   (relatie, lidsoort, lidmaatschap, periode, bedrag, btw-code en de drie rekeningen).
3. **Bevestigen.** De gebruiker bevestigt uitdrukkelijk; de app stuurt dezelfde keuze (met de uitgezette regels) en
   de vingerafdruk terug. De kern berekent het voorstel opnieuw; wijkt de vingerafdruk af, dan weigert de app ("Het
   voorstel is intussen veranderd. Bekijk het opnieuw. Er is niets gemaakt."). Was precies deze ronde al gemaakt
   (een tweede klik), dan zegt de app "Deze contributieronde is al gemaakt." (of "al voor een deel gemaakt"). Zonder
   bevestiging gebeurt er niets.
4. **Concepten.** Per opgenomen regel één **conceptfactuur** via de bestaande verkoopfactuurlaag: één regel
   "Contributie {lidsoort} {begin} t/m {einde}" (bij pro rata naar tijd met "(x van y dagen)"), aantal 1, het bedrag
   als eenheidsprijs exclusief btw, de btw-code, opbrengst-, debiteuren- en btw-rekening van de lidsoort,
   leverdatum de eerste dag van de periode, kenmerk "Contributie lid {lidnummer} {begin}". Nooit een definitieve
   factuur, nooit verzenden (I6, I7).
5. **Idempotent en veilig herhaalbaar.** Concept, koppeling (`contributie_factuur`) en auditregels zijn per lid één
   transactie. De koppeling heeft relatie, lidsoort en eerste dag als sleutel en een databasecontrole op overlappende
   perioden: een lid krijgt voor dezelfde lidsoort en (een deel van) dezelfde periode nooit een tweede concept, ook niet
   bij een dubbele klik of een herhaalde ronde (de ronde draait onder het generatieslot van de administratie). Stopt een
   ronde halverwege, dan zijn de gemaakte concepten heel en noemt de uitkomst de gemaakte concepten, de overgeslagen
   leden en de fout: een *weigering* met de uitleg van de opslag of een *storing* met de foutcode (een storing wordt
   nooit als ongeldige invoer gemeld); een nieuw voorstel slaat de leden met een concept over.
6. **Daarna de bestaande keten.** Verwijdert de gebruiker een contributieconcept, dan verdwijnt de koppeling mee en kan
   het lid opnieuw een concept voor die periode krijgen; een tombstone van de sync doet hetzelfde (ook voor een
   abonnementskoppeling), en een concept dat de sync binnenhaalt krijgt nooit een nummer dat een koppeling bezet houdt. Bij *definitief maken* onthoudt de koppeling het
   factuurnummer; daarna loopt alles via de bestaande verkoop, incasso (`mandaat`, `incassobatch`) en het
   betaalverzoek. Een concept- of factuurnummer dat aan een contributie is gekoppeld, wordt nooit opnieuw uitgegeven.

### 4.5 Pro rata

Instelling per administratie (besluit SV-26):

- **Hele periode** (standaard): het volle bedrag zodra het lid één dag van de periode lid is.
- **Naar tijd**: bedrag × dagen lid in de periode / dagen van de periode, HALF_UP op twee decimalen **per regel**
  (I2), met `abonnementen::pro_rata`. Het resultaat is nooit meer dan het periodebedrag.

### 4.6 Overzichten

- **Ledenlijst** (de gegevens; het scherm ontbreekt): per lidmaatschap lidnummer, naam, lidsoort, ingang, einde,
  reden, status, machtiging en de **contributiestand**: het totaal van de definitieve contributiefacturen en wat
  daarvan openstaat (uit de bestaande open posten, niet herrekend) en het aantal concepten. Zonder leesrecht op
  *Verkoop — Facturen* staat de stand er niet in.
- **Ledenverloop** van een datum tot en met een datum: per lidsoort het aantal leden bij het begin (aan het einde van de
  dag ervoor), de instroom (ingang in de periode), de uitstroom (einde in de periode) en het aantal aan het einde (een
  lid met einde op de laatste dag telt daar niet meer mee). Begin + instroom − uitstroom = einde, per lidsoort en in
  het totaal. Het **totaal** telt de vereniging: lidmaatschappen van één relatie die op elkaar aansluiten (het
  volgende begint de dag na het einde van het vorige, zoals een overstap) zijn samen één; een overstap is per lidsoort
  uit- en instroom, in het totaal geen van beide. De uitstroom per reden volgt het totaal.

### 4.7 Gegevensmodel (migratie 438, op de tak eerst 424 en daarna 437; SQLite en MySQL)

| Tabel | Inhoud | Regels in de database |
|---|---|---|
| `ledeninstelling` | pro rata, bijzondere persoonsgegevens | niet verwijderen |
| `lidsoort` | naam (+ sleutel), periode, btw-code, drie rekeningen, actief | nummering, periode vast na facturering, niet verwijderen, unieke naamsleutel |
| `lidsoort_bedrag` | bedrag vanaf een datum | niet wijzigen; verwijderen alleen als ongebruikt |
| `lidnummer` | lidnummer per relatie; `ontkoppeld_utc` | niet verwijderen; uitgeven alleen met een relatie; de enige wijziging is het ontkoppelen van een relatie zonder lidmaatschap (`relatie_id` leeg); uniek per relatie |
| `lidmaatschap` (+ `lidmaatschap_teller`) | relatie, lidsoort, ingang, einde, reden, toelichting | nummering met teller, geen overlap, vast en niet verwijderen na facturering |
| `contributie_factuur` | relatie, lidsoort, periode, lidmaatschap, concept, factuurnummer, bedrag | geen overlappende periode; alleen het factuurnummer één keer zetten; verwijderen alleen zonder factuurnummer |

Alle tabellen hebben de tenantsleutel `administratie_id` en archieftriggers; een relatie die nog aan een lidnummer hangt,
wordt in de database niet verwijderd (de app ontkoppelt eerst, §4.3). Bij het samenvoegen van relaties blijft een lidmaatschap bij de oorspronkelijke relatie. De tabellen
gaan mee in de cloudexport en de tenanttests. De cloud-API gebruikt ze nog niet.

### 4.8 Rechten

Zie §9 (besluit SV-28): geen nieuwe module.

### 4.9 AI

Geen AI in SV-3 (AI Opportunity Assessment, `CLAUDE.md` Chapter 9). Een latere kans: contributiebetalingen in de
bankimport herkennen aan het lidnummer in de omschrijving. Dat kan regelgebaseerd via de bestaande bankkoppeling en
vraagt geen model; bij bijzondere persoonsgegevens gaat er niets naar internet-AI.

### 4.10 Fouten en weigeringen

Elke weigering is Nederlands en zegt wat de gebruiker kan doen: een andere rechtsvorm, niet ingericht, een onbeantwoorde
privacyvraag, een ongeldig veld van een lidsoort (naam, periode, btw-code, rekening, bedrag, datum), een dubbele naam of
datum, een gebruikt of laatste bedrag, een relatie die geen klant is of is samengevoegd, een inactieve lidsoort, datums
in de verkeerde volgorde, een reden zonder einde of omgekeerd, *anders* zonder toelichting, overlap, een lidnummer dat al
is uitgegeven, een wijziging of verwijdering na facturering, een ronde zonder lidsoort of met een periode die niet op de
eerste van een maand begint, een ontbrekende bevestiging, een veranderd voorstel en een gearchiveerde administratie. Na
een weigering is er niets bewaard.

### 4.11 Acceptatiecriteria SV-3

1. Een andere rechtsvorm krijgt van elke use-case de weigering.
2. Zonder antwoord op de privacyvraag geen inrichting; zonder inrichting geen lid; bij *ja* staat de waarschuwing in
   het overzicht.
3. Een lidsoort zonder btw-code, met een inkoopcode of met een rekening van de verkeerde soort wordt geweigerd.
4. Een lidnummer komt nooit terug; overlap van lidmaatschappen wordt geweigerd; een relatie die opnieuw lid wordt,
   houdt haar nummer.
5. *Hele periode* geeft precies het periodebedrag; *naar tijd* nooit meer dan het periodebedrag, HALF_UP per regel; een
   lid buiten de periode krijgt niets.
6. Een voorstel bewaart niets; zonder bevestiging of met een afwijkend totaal wordt niets gemaakt; een herhaalde ronde
   maakt niets dubbel.
7. Een ronde maakt alleen concepten; na het verwijderen van een concept is het lid weer factureerbaar; na het definitief
   maken toont de stand het bedrag van de factuur en het openstaande deel.
8. Het ledenverloop sluit per lidsoort en in het totaal.
9. Leden lezen vraagt *Relatiebeheer* lezen; de stand vraagt daarnaast *Verkoop — Facturen* lezen, de machtiging
   *Bank — Betaalpakket* lezen; de ronde vraagt *Verkoop — Facturen* en *Relatiebeheer* lezen.
10. Met de vlag *bijzondere persoonsgegevens* geven de MCP-tools een lid en zijn facturen niet (§4.1).

### 4.12 Niet in SV-3

- Het scherm *Leden en contributie* en het menupunt (geen geaccepteerd Stitch-ontwerp; §4).
- De cloud-API en de cloud-webclient (de tabellen bestaan in MySQL, de code niet).
- Een afscherming van de ingebouwde AI-functies (bankronde A03, terugkerende kosten A135) bij bijzondere
  persoonsgegevens (§4.1); de MCP-poort is wel afgeschermd.
- Een keuze *buiten de btw* op een contributiefactuur (§4.2).
- Een lid automatisch klant maken (§4.3).
- Export van de ledenlijst.

## 5. Fase SV-4: giften en donateurs (gebouwd 21-11-2026, poorten gedeeltelijk; zie §5.8)

Besluiten SV-G1 t/m SV-G7 (`docs/BESLUITEN.md`, kop *NIEUW. Giften en donateurs*). Bronnen *D5* en *D6* van
`docs/onderzoek/STICHTING-VERENIGING-2026-11-20.md`.

### 5.1 Gift

| Veld | Regel |
|---|---|
| Datum | Verplicht |
| Gever | Een relatie (SV-7: een donateur is een relatie) of *anoniem* |
| Bedrag | Groter dan nul, hoogstens twee decimalen (I1). Bij *in natura* de waarde die de gebruiker vastlegt; de app schat niets |
| Wijze | *Bank*, *Contant* of *In natura*. Bij *Contant* toont de app: "Contante giften zijn voor de gever niet aftrekbaar." (*D6*) |
| Bestemming | *Vrij* of een bestemmingsfonds uit het register van SV-2 |
| Opbrengstrekening | Standaard `4620` (SV-1) |
| Periodieke gift | Optioneel het transactienummer van een overeenkomst; dan zelfde gever, wijze *Bank* en een datum binnen de looptijd (SV-G4) |
| Omschrijving | Vrij |

**Boeken (SV-G2).** Het register van giften boekt niet zelf: een gift komt via de bank, de kas of een memoriaalpost
in het grootboek, zoals nu. De registratie is de verantwoording per gever. Een conceptboeking vanuit het register is
een latere stap en wordt niet als bestaand gemeld.

### 5.2 Periodieke gift (*D5*)

| Veld | Regel |
|---|---|
| Transactienummer | Alleen cijfers, ten hoogste vijftien (art. 41 onder e Uitvoeringsregeling IB 2001). De app geeft het volgende vrije nummer uit als `jjjj` + volgnummer van vier cijfers (`20260001`); een eigen nummer mag als het uniek is. Een uitgegeven nummer wordt nooit opnieuw gegeven (SV-G3) |
| Gever | Altijd een relatie, nooit anoniem |
| Beginjaar en eindjaar | Looptijd van **vijf of meer** kalenderjaren (art. 6.38 lid 1 Wet IB 2001) |
| Jaarbedrag | Groter dan nul, twee decimalen |
| RSIN | Negen cijfers; de app controleert alleen de vorm |
| Aktedatum | Verplicht |
| Beëindigd in | Optioneel jaar binnen de looptijd (bijvoorbeeld overlijden) |

**Stand per jaar** (SV-G6): *Toekomstig* (vóór het beginjaar), *Loopt* (ontvangen ≥ jaarbedrag), *Achter* (minder
ontvangen; alleen een signaal, het jaar kan nog worden ingehaald), *Afgelopen* (na het laatste jaar).

De app vult het formulier van de Belastingdienst niet in: de veldindeling is niet gelezen (`ONBEKEND`, SV-G5). Een
periodieke gift in natura (verstrekkingen) bouwt de app niet (SV-G4).

### 5.3 Jaaroverzicht van giften

Per gever en kalenderjaar: naam en RSIN van de instelling, naam en adres van de gever, per gift datum, wijze,
omschrijving (bij een periodieke gift met transactienummer) en bedrag, het totaal, waarvan contant en waarvan
periodiek, en de vaste voetnoot "Contante giften zijn niet aftrekbaar. De Belastingdienst schrijft geen model voor dit
overzicht voor; het bevat de gegevens die de instelling heeft vastgelegd." (*D6*). Anonieme giften komen in geen
overzicht. De app verstuurt het overzicht niet (I7).

### 5.4 Bestemming

Een gift met een bestemming van de gever hoort in een bestemmingsfonds. In SV-4 legt de gebruiker het fonds vast bij de
gift; het voorstel bij de bestemming van het saldo (SV-2) gebruikt dat nog niet (SV-G7, gemeld).

### 5.5 Rechten (SV-G1)

| Handeling | Module en recht |
|---|---|
| Giften, overeenkomsten en jaaroverzicht bekijken | *Relatiebeheer* — lezen |
| Gift of overeenkomst vastleggen of wijzigen, transactienummer uitgeven | *Relatiebeheer* — schrijven |
| Gift vervallen verklaren (GIFT-VERVAL-1; een gift wordt nooit verwijderd) of overeenkomst zonder giften verwijderen | *Relatiebeheer* — verwijderen |

Elke schrijfactie schrijft één auditregel (`gift`, `periodieke_gift`). **AVG art. 9:** staat de vlag *bijzondere persoonsgegevens* van de ledenadministratie aan, dan verbergt de MCP-poort ook elke gever van een gift of periodieke gift, zoals een lid (`Praktijk::lidafscherming`, §4); de gifttabellen hebben geen eigen MCP-tool of AI-pad. Een overeenkomst met giften is niet te
verwijderen; zij kan worden beëindigd.

### 5.6 Fouten en weigeringen

Bedrag nul of negatief; meer dan twee decimalen; geen opbrengstrekening; onbekend transactienummer; anonieme gift onder
een periodieke gift; andere gever dan in de overeenkomst; contant of in natura onder een periodieke gift; datum buiten
de looptijd; looptijd korter dan vijf jaar; jaarbedrag nul; RSIN geen negen cijfers; transactienummer ongeldig of al
uitgegeven; geen nummer meer vrij; beëindiging buiten de looptijd. Elke weigering heeft een Nederlandse tekst
(`crates/boekhoud-bedrijfsvoering/src/giften.rs`, `GiftFout`).

### 5.7 Acceptatiecriteria SV-4

1. Een overeenkomst van 2026 t/m 2029 wordt geweigerd; 2026 t/m 2030 wordt aanvaard.
2. Een transactienummer van zestien cijfers of met een streepje wordt geweigerd; vijftien cijfers wordt aanvaard.
3. Het eerste nummer van 2026 is `20260001`; een uitgegeven nummer komt nooit terug.
4. Een anonieme, contante of andere-gever-gift onder een periodieke gift wordt geweigerd.
5. Het jaaroverzicht bevat geen anonieme giften en geen giften uit een ander jaar; het totaal is de som van de regels.
6. Contant staat apart in het overzicht met de voetnoot.
7. Een lezer zonder *Relatiebeheer* — lezen ziet geen giften.

### 5.8 Gegevensmodel (migratie 484, op de tak plaatshouder 441; SQLite en MySQL)

| Tabel | Inhoud | Regels (triggers) |
|---|---|---|
| `gift_instelling` | RSIN van de instelling | Nooit verwijderd |
| `periodieke_gift_nummer` | Elk uitgegeven transactienummer | Nooit gewijzigd of verwijderd (SV-G3) |
| `periodieke_gift` | De overeenkomst | Nummer vast; gever vast zodra er een gift onder valt; looptijd dekt de giften; niet verwijderd met giften |
| `gift` met `gift_teller` | De gift | Nummer loopt op en komt niet terug; onder een periodieke gift dezelfde gever, wijze `bank` en een datum binnen de looptijd; een fonds is een `bestemmingsfonds` |

Daarnaast: een relatie met giften of een overeenkomst wordt niet verwijderd (en blijft bij samenvoegen bij de
oorspronkelijke relatie), en een fonds met giften wordt niet verwijderd en blijft een bestemmingsfonds. Elke tabel heeft
de archieftriggers (bewaarplicht art. 52 AWR) en een tenantsleutel; de volledige cloudexport neemt de vijf tabellen
mee. De cloud-API gebruikt de tabellen nog niet; de functie draait op de desktop.

### 5.9 Stand van de bouw (21-11-2026)

Gebouwd: rekenkern (`crates/boekhoud-bedrijfsvoering/src/giften.rs`), migratie 484 (op de tak 441; SQLite en MySQL), opslag
(`crates/boekhoud-infra/src/giften.rs`), use-cases (`crates/boekhoud-app/src/giften.rs`), zeven Tauri-commando's,
het contract en de pagina *Verkoop → Giften en donateurs* (`apps/web/src/paginas/GiftenPagina.tsx`) op de ontwerpen
sv4-01, sv4-02b, sv4-03 en sv4-04b (`design/REVIEW.md`). De uitkomsten van de poorten staan in `VOORTGANG.md`
(*Giften en donateurs*). Niet gebouwd: CSV-export van het jaaroverzicht (het ontwerp toont een knop; alleen
afdrukken is gebouwd), de koppeling met het saldo-voorstel van SV-2 (SV-G7), een conceptboeking vanuit het register
(SV-G2) en de cloudroute.

### 5.10 Vervallen gift en art. 9-vraag bij het giftenregister (GIFT-VERVAL-1, GIFT-AVG-1; gebouwd 25-11-2026)

Besluiten van de operator van 25-11-2026, gebouwd na de sceptische review van de regisseur ("bouwen met wijzigingen",
bevindingen F1 t/m F10). Poorten en uitkomsten: `VOORTGANG.md` (*Besluiten operator 25-11-2026*).

**A. Vervallen gift (migratie 602, SQLite en MySQL).** Geen `ALTER TABLE` (MIGR-HERSTART-1):

| Tabel | Kolommen | Regels (triggers) |
|---|---|---|
| `gift_vervallen` | `administratie_id`, `gift_id` (PK samen, FK naar `gift`), `reden` (1-500 tekens), `gebruiker_id`, `vervallen_utc` | Alleen invoegen: `gift_vervallen_niet_wijzigen`, `gift_vervallen_niet_verwijderen`; archieftriggers volgens het bestaande patroon (SQLite drie, MySQL `_archief_invoegen` naast de onvoorwaardelijke weigeringen) |
| `gift` | ongewijzigd | Nieuw: `gift_niet_verwijderen` (elke DELETE geweigerd) en `gift_vervallen_inhoud_vast` (geen wijziging van datum, bedrag, wijze, bestemming, rekening, periodieke gift of omschrijving van een vervallen gift) |

* **Bestaande MySQL-triggers (F4).** `gift_wijzigen` (BEFORE UPDATE) bewaakt de archivering, het nummer, de gever en
  looptijd onder een periodieke gift en het fonds; `gift_verwijderen` (BEFORE DELETE) weigerde alleen in een
  gearchiveerde administratie. Beide blijven ongewijzigd (een toegepaste migratie verandert niet); de nieuwe triggers
  hebben eigen namen en `IF NOT EXISTS`. De trigger is de grens, ook voor wie (nog) `DELETE`-recht heeft; het recht is
  daarnaast weggenomen.
* **Gever (F1).** `relatie_id` valt buiten `gift_vervallen_inhoud_vast`. Bij het samenvoegen van relaties staat `gift`
  in de lijst `BLIJFT` (`crates/boekhoud-infra/src/relatie_samenvoegen.rs`): een gift houdt haar oorspronkelijke gever
  en wordt niet herkoppeld. De test `samenvoegen_van_relaties_met_een_vervallen_gift` bewijst dat samenvoegen met een
  vervallen gift slaagt en de gift bij haar gever blijft.
* **Opslag en use-case (F3).** `Opslag::verval_gift` schrijft in één transactie de rij en een auditregel (`gift`,
  bewerking `vervallen`); een al vervallen gift of een lege reden wordt geweigerd. `Praktijk::verval_gift` vraagt
  *Relatiebeheer* — verwijderen. `verwijder_gift` (opslag, use-case, Tauri-commando, poortmethode `verwijderGift`) is
  **verwijderd** en vervangen door `verval_gift`/`vervalGift`; het contract `Gift` kreeg `vervallenReden` en
  `vervallenOp`.
* **Weergave.** Het overzicht toont een vervallen gift met de status *Vervallen* en het bedrag doorgestreept, zonder
  wijzigknop; totalen, het ontvangen bedrag per overeenkomst en het jaaroverzicht tellen haar niet mee.
* **Jaaroverzicht (F7).** De app legt niet vast of een jaaroverzicht al is opgesteld of verstrekt. Daarom geeft
  `verval_gift` bij een gift met een gever altijd de melding "Jaaroverzicht {jaar} is opnieuw op te stellen", en toont
  de dialoog die waarschuwing al vóór het bevestigen. Een taak in het meldingscentrum is **niet** gebouwd (er is geen
  gebeurtenis "jaaroverzicht verstrekt" om haar aan te koppelen); dat blijft een mogelijke uitbreiding.
* **Looptijd (F7).** De bestaande trigger `periodieke_gift_looptijd_dekt_giften` telt ook vervallen giften: een
  looptijd kan niet worden ingekort tot buiten een vervallen gift, en een overeenkomst met een vervallen gift wordt niet
  verwijderd (alleen beëindigd). Besluit van de regisseur: zo laten (behoudend; de gift staat in het register en de
  akte blijft er zichtbaar mee verbonden).
* **Sync (F5).** `gift_vervallen` is append-only (geen UPDATE, geen DELETE); er is daarom geen syncgrafsteen nodig. De
  cloud-API gebruikt de gifttabellen nog niet.
* **Rechten MySQL (F9).** `gift` `SELECT, INSERT, UPDATE` (zonder `DELETE`); `gift_vervallen` `SELECT, INSERT`.
* **Export (F6).** `gift_vervallen` staat in de volledige cloudexport, de tenantlijst en de lokale volledige export
  (die neemt elke tabel met een administratie mee); een back-up en terugzetten houden de rij (test
  `terugzetten_houdt_de_vervallen_gift_en_de_avg_instelling`, I11).

**B. Art. 9-vraag bij het giftenregister (migratie 603, SQLite en MySQL).** `avg_instelling` is de **enige bron** (F8):

| Tabel | Kolommen | Regels |
|---|---|---|
| `avg_instelling` | `administratie_id` (PK), `bijzondere_gegevens` (0/1), `bron` (`leden`, `giften`, `migratie`; auditveld), aangemaakt/gewijzigd | Nooit verwijderd (trigger, ook in MySQL); sleutel vast; archieftriggers |

* De migratie neemt elke bestaande `ledeninstelling` over (`INSERT OR IGNORE`/`INSERT IGNORE`, herstartbaar), dus ook
  een "nee"; een gearchiveerde administratie kan geen rij krijgen (archieftrigger) en houdt de oude kolom als terugval.
  `ledeninstelling.bijzondere_gegevens` blijft daarnaast alleen als historie bestaan; het ledenscherm schrijft
  voortaan ook naar `avg_instelling` (bron `leden`), het giftenregister met bron `giften`. Het laatste antwoord geldt,
  uit welk scherm ook; elke wijziging heeft een auditregel (`avg_instelling`).
* Eén functie `Praktijk::bijzondere_gegevens_actief` (F2) voor `lidafscherming` (MCP), `ai_alleen_lokaal` (SV-40) en
  het ledenoverzicht.
* `bewaar_gift_instelling` vraagt het antwoord verplicht naast het RSIN; het overzicht geeft `bijzondereGegevens` en de
  pagina toont een melding zolang de vraag niet is beantwoord.
* Rechten MySQL (F9): `avg_instelling` `SELECT, INSERT, UPDATE` en een trigger die `DELETE` weigert.
* Scherm: ontwerpen sv4-05 en sv4-06 (`design/REVIEW.md`, F10).
* Tests: zonder ledenadministratie en met "ja" bij de giften verbergt de MCP-poort de gever en draaien A03 en A135
  alleen lokaal; "nee" zet het weer uit; het ledenscherm schrijft naar dezelfde bron; een oude ledenrij zonder
  avg-rij geldt als terugval.

## 6. Fase SV-5: verantwoording (gebouwd, gedeeltelijk getest)

De verantwoording hergebruikt wat er is: de staat van baten en lasten en de balans met vergelijkingskolom uit de
rapportagelaag (`boekhoud_core::rapportage`, benaming van SV-1), het budget per rekening en maand
(`docs/BUDGET-FO.md`), de grootboekkaart (`rekeningkaart`), de bankaansluiting en de open posten. SV-5 voegt
alleen de samenstelling en drie rekenregels toe (`boekhoud_core::verantwoording`). Er wordt niets geboekt, bewaard,
ondertekend of verzonden (I5–I7).

### 6.1 Staat van baten en lasten met drie kolommen

- Kolommen: **werkelijk** (het gekozen boekjaar), **begroot** (een bestaand budget van dat kalenderjaar),
  **verschil** (werkelijk min begroot) en **vorig boekjaar** (de vergelijking *vorig jaar* van de rapportagelaag).
- Baten zijn de opbrengstrekeningen, lasten de kostenrekeningen plus de belastingen over het saldo. Afsluitboekingen
  tellen niet mee (zoals in de staat en het budget).
- Een rekening zonder budgetbedrag toont *niet begroot* (`null`), nooit `0,00`; een begrote rekening zonder
  beweging staat er met werkelijk nul. Zonder gekozen budget blijven begroot en verschil leeg.
- Een budget is per kalenderjaar en maand vastgelegd. Bij een boekjaar dat geen kalenderjaar is (art. 2:10a BW,
  *A2*) weigert de app een budget met die reden en blijft de kolom leeg; een budget van een ander jaar wordt
  geweigerd (besluit SV5-2).
- Het overzicht heet *staat van baten en lasten* in de zin van art. 2:10 BW en claimt geen RJ-model (§1.4).

### 6.2 Jaarstukken (gebouwd)

Eén document met de balans per einde boekjaar (met vorig jaar), de staat van 6.1 en de toelichting, voor het bestuur
(stichting) of de algemene vergadering (vereniging), via de bestaande PDF-route (Chromium-print, één opmaakbron;
`CLAUDE.md` §0.4 rij *PDF*). De wet zegt "op papier" (*A1*); de app maakt het af te drukken document en tekent niets.
Bij een vereniging staan onderaan regels voor de ondertekening door bestuurders en commissarissen met een vak voor de
reden van een ontbrekende handtekening (art. 2:48 lid 1, *A3*). De toelichting: het verloop van reserves en fondsen
(SV-2) en een vrij tekstveld van het bestuur; het bewaren van die tekst vraagt opslag en is daarom niet gebouwd. De
netto-omzet van een onderneming bij de staat (art. 2:48 lid 3, 2:299a) is niet uit het grootboek af te leiden en
wordt door de gebruiker opgegeven (`ONTWERP`).

**Stand 21-11-2026.** Gebouwd: *Jaarstukken afdrukken* drukt de staat (6.1), de balans per einde boekjaar met
vorig jaar, de toelichting met het verloop van reserves en fondsen (SV-2, bestaande use-case) en een lege regel
voor de toelichting van het bestuur, en bij een vereniging de regels voor ondertekening en de reden van een
ontbrekende handtekening af via `window.print()` (de Chromium-print van de desktop). Niet gebouwd: een bewaarde
vrije toelichting en de netto-omzet (de gebruiker vult ze op papier in).

### 6.3 Kascommissie (gebouwd)

Alleen bij een vereniging (art. 2:48 lid 2, *A3*; de wet zegt "commissie", de app zegt *kascommissie (commissie
van art. 2:48 lid 2 BW)*). Een controlepakket om af te drukken of te exporteren: balans, staat (6.1),
grootboekkaarten van de gekozen rekeningen, de banksaldi per einde boekjaar tegenover de afschriften (bestaande
bankaansluiting) en de open posten. Daarbij een **lege verklaring** met vakken voor de namen (ten minste twee, geen
bestuurslid), de bevindingen, datum en handtekening, die de commissie zelf invult en ondertekent. De app tekent
niets, vult geen bevinding in en legt geen oordeel vast (besluit SV5-4).

**Stand 21-11-2026.** Tabblad *Kascommissie* (alleen vereniging) naar Stitch `sv5-02`. Het hergebruikt zonder
nieuwe achterkant de bestaande controles van de afsluiting: `aansluiting_bank` (leesrecht *Bank — Rekeningen* en
*Bank — Mutaties*), `aansluiting_subadministratie` (leesrecht *Boekhouding — Boeken*, *Debiteurenbeheer*,
*Crediteurenbeheer*) en `rekeningkaart` (*Rapportage*). Een onderdeel waarvoor het recht ontbreekt, toont *Dit
onderdeel kunt u niet inzien met uw rechten*; de rest blijft zichtbaar. *Controlepakket afdrukken* gebruikt
dezelfde printroute.

### 6.4 Termijnbewaking

- **Vereniging** (art. 2:48 lid 1): uiterlijk zes maanden na het einde van het boekjaar naar de algemene
  vergadering; verlenging door de algemene vergadering, zonder wettelijk maximum.
- **Stichting of vereniging onder titel 9** (art. 2:49 lid 1, 2:300 lid 1; *A4*, *A5*): zes maanden, verlenging met
  ten hoogste vier maanden.
- **Gewone stichting**: art. 2:10 BW noemt geen termijn; de app toont *geen wettelijke termijn, kijk in de
  statuten* en verzint geen datum (besluit SV5-3). Dit verfijnt de eerdere regel "zes maanden" van dit hoofdstuk.
- **Verlenging** (vereniging): *Verlenging vastleggen* (Stitch `sv5-03`) legt het besluit van de algemene
  vergadering vast: nieuwe uiterste datum, besluitdatum en kenmerk. De rekenkern (`controleer_verlenging`) eist een
  datum na de wettelijke termijn (en onder titel 9 hoogstens vier maanden later), een besluit na het einde van het
  boekjaar; de app weigert een besluit in de toekomst. Tabel `verantwoording_verlenging` (migratie 441,
  plaatshouder; SQLite en MySQL): onveranderlijk, niet te verwijderen, aaneengesloten genummerd, geweigerd bij een
  gearchiveerde administratie; per boekjaar geldt de laatste. Schrijfrecht *Boekhouding — Perioden afsluiten*, met
  auditregel in dezelfde transactie. Een stichting krijgt *er is niets te verlengen*.
- **Taak in het meldingscentrum**: soort `boekhouding.verantwoording_termijn` (Actie, recht *Boekhouding — Perioden
  afsluiten* lezen, kanaal scherm), alleen bij een vereniging, voor het laatst afgelopen boekjaar (uit de
  boekjaarindeling) vanaf de dag na het einde tot dertig dagen na de geldende datum. Een verlenging lost de oude taak
  op en maakt een nieuwe. De context bevat alleen het einde van het boekjaar, de datum en het aantal dagen.

### 6.5 Titel 9

Signaal van §1.4. De wet kijkt naar de netto-omzet van de onderneming (art. 2:360 lid 3); die staat niet in het
grootboek. Het signaal gebruikt de som van de baten als bovengrens: liggen de baten in dit of het vorige boekjaar
onder € 7.500.000 (de helft van € 15.000.000 uit art. 2:396 lid 1 onder b; *A6*, zekerheid MIDDEL voor de helft),
dan geldt titel 9 op grond van die twee jaren niet (*nee*); halen beide jaren de grens, dan *mogelijk*, met de
melding dat de app die jaarrekening niet opstelt; is het vorige jaar niet bekend, dan *onbekend*. De termijn van
6.4 rekent zonder titel 9 tot de gebruiker titel 9 kan vastleggen (`ONTWERP`) (besluit SV5-5).

### 6.6 Rechten

Lezen met *Rapportage* (zoals de balans, de staat en het budget); een rol die alleen eigen gegevens ziet, krijgt
het overzicht niet. Geen nieuwe module (besluit SV5-1). SV-5 heeft nu geen schrijvende handeling; een latere
verlenging of toelichting valt onder *Boekhouding — Perioden afsluiten* — schrijven, met auditregel.

### 6.7 Scherm

*Rapportage → Verantwoording* (na *Budget*), alleen bij een stichting of vereniging en met leesrecht op
*Rapportage*. Gebouwd naar de Stitch-ontwerpen `sv5-01` tot en met `sv5-03` (`design/REVIEW.md`, ACCEPTED WITH NOTES):
boekjaar (uit de boekjaarindeling, dus ook een gebroken boekjaar; zonder leesrecht op *Perioden* de kalenderjaren;
de keuzelijst *Begroting* alleen bij een kalenderjaar), begroting, de termijnbalk, de tabel met drie
kolommen en *niet begroot*, de voetnoot en *Jaarstukken afdrukken*. Niet overgenomen uit het ontwerp: het label
*Versie: Vastgesteld concept*, het KvK-nummer en het menupunt *Kolommenbalans* (verzonnen). De cloud weigert de functie.

### 6.8 Acceptatiecriteria SV-5

1. Een vereniging met een budget van het jaar krijgt per rekening werkelijk, begroot, verschil en vorig jaar; een
   niet begrote rekening heeft begroot `null`.
2. Het saldo is baten min lasten in elke kolom; zonder budget is het begrote saldo `null`.
3. De termijn van een vereniging met boekjaar = kalenderjaar 2025 is 30-06-2026 met grondslag art. 2:48 lid 1 BW;
   een stichting heeft geen wettelijke termijn.
4. Een budget van een ander jaar, een budget bij een gebroken boekjaar en een andere rechtsvorm worden geweigerd
   met de reden; een gebruiker zonder leesrecht op *Rapportage* krijgt niets.
5. Het titel-9-signaal is *nee* zodra één van beide jaren onder de grens ligt.
6. Een verlenging op of vóór de wettelijke termijn, met een besluit vóór het einde van het boekjaar of in de
   toekomst, of zonder kenmerk wordt geweigerd en laat niets achter; een geldige verlenging verschuift de geldende
   datum en de taak; een stichting en een gebruiker zonder schrijfrecht kunnen niets vastleggen.
7. Het tabblad *Kascommissie* bestaat alleen bij een vereniging, toont een onderdeel zonder recht als niet in te
   zien en bevat een lege verklaring.

## 7. Fase SV-6: ANBI en SBBI (gebouwd, gedeeltelijk getest)

Opdracht: een stichting of vereniging kan haar ANBI- of SBBI-status vastleggen en krijgt hulp bij de verplichtingen die
daaruit volgen: de publicatieplicht en het standaardformulier. De app **publiceert niets**, controleert niet of de
Belastingdienst de status heeft toegekend en beslist niets (I6, I7). Schermontwerp: `design/prompts/sv6-01` en `sv6-02`,
verdict in `design/REVIEW.md`. Besluiten SV6-1 t/m SV6-7 in `docs/BESLUITEN.md`, waarden in `docs/BESLUITEN-FISCAAL.md`
(SV-6-9-FISC).

### 7.1 Instelling

- Eén instelling per administratie: **status** (*Geen*, *ANBI*, *Culturele ANBI*, *SBBI*), **RSIN**, **ingangsdatum** en
  **fondswervend** (de instelling werft actief geld of goederen onder derden).
- Bij een status zijn RSIN en ingangsdatum verplicht. Het RSIN is negen cijfers; spaties tellen niet mee. De app doet **geen
  elfproef**: de bron waaruit die regel voor een RSIN volgt, is niet gelezen (G4).
- De instelling wordt nooit verwijderd (zij wijzigt); elke wijziging schrijft een auditregel met het oude en het nieuwe.
- De app zegt op het scherm dat zij niet controleert of de status is toegekend (*D1*, *D4*).

### 7.2 Publicatieplicht (*D2*)

- Voor een **ANBI** en een **culturele ANBI** een controlelijst van de acht onderdelen van art. 1a lid 7 onder a t/m h
  Uitvoeringsregeling AWR 1994: naam, RSIN of fiscaal nummer, adres of telefoonnummer of e-mailadres, doelstelling, hoofdlijnen
  van het beleidsplan, bestuurssamenstelling met beloningsbeleid en namen, verslag van de activiteiten, balans en staat van
  baten en lasten met toelichting. Per boekjaar markeert de gebruiker een onderdeel als **klaar** met een datum (niet na
  vandaag); een markering mag worden ingetrokken. De app controleert niet of het onderdeel online staat.
- **Termijn**: zes maanden na afloop van het boekjaar (art. 1a lid 9; *D2*). De regeling noemt de termijn voor onderdeel h; de
  app bewaakt hem voor de hele lijst (de strengste lezing) en zegt dat erbij. Einde boekjaar plus zes maanden klemt op de laatste
  dag van de maand (31-12 wordt 30-06).
- Toestanden per boekjaar: *niet van toepassing* (geen plicht of de status ging na het boekjaar in), *termijn onbekend*,
  *volledig*, *open* (met dagen over; de uiterste dag zelf telt nog mee) en *verlopen* (met dagen te laat).
- Voor een **SBBI** vond het onderzoek in art. 5c AWR en art. 1f van de regeling **geen publicatieplicht en geen
  standaardformulier** (*D4*); de app toont dan geen controlelijst en zegt dat, met de vraag de regeling na te lezen.
- De pagina toont het lopende boekjaar en de vier eerdere (uit de boekjaarindeling van het grootboek); zonder keuze het
  laatst afgelopen boekjaar, omdat de publicatie daarvan nu speelt.
- Voor een zuiver vermogensfonds of kerkgenootschap geldt een andere invulling van onderdeel h (geen balans, wel een overzicht van
  voorgenomen bestedingen). De app weet niet of dat voor de instelling geldt en zegt dat bij het onderdeel (*D3*).

### 7.3 Standaardformulier (*D3*)

- Maatstaf: bij **fondswervend** de totale **baten**, anders de totale **lasten**. De grenzen komen uit
  `data/belasting/stichting-vereniging-parameters.csv`: € 50.000 baten, € 100.000 lasten.
- De regeling (art. 1a lid 8) zegt "ten minste", de Belastingdienst "meer dan". Besluit SV-FISC: de app waarschuwt bij de
  **strengere lezing** (vanaf precies de grens) en zegt erbij dat de Belastingdienst "meer dan" schrijft. Uitkomsten: *onder*
  (geen waarschuwing), *op de grens* (waarschuwing met uitleg), *boven* (waarschuwing), *grens onbekend* (niet getoetst, met tekst),
  *niet van toepassing* (geen plicht).
- De baten en lasten komen uit de rekenkern: de resultatenrekening van het boekjaar (opbrengsten; kosten plus belastingen over het
  resultaat; afsluitboekingen tellen niet mee). Of een bate uit rente of een buitengewone bate onder "totale baten" van de
  regeling valt, is niet in de bron gelezen: de app telt alle opbrengstrekeningen en meldt dat als open punt (§11).
- Er is geen eigen grens voor een vermogensfonds: dat werft niet actief en valt onder de grens van de lasten. De app vult het
  formulier van de Belastingdienst niet in en kiest geen formuliervariant (de veldindeling is `ONBEKEND`).

### 7.4 Waarden, geldigheid en bron

Elke waarde heeft een rij met `geldig_van`, `geldig_tot`, bron, citaat en status in
`data/belasting/stichting-vereniging-parameters.csv` (D5, D6). Op 21-11-2026 zijn de wetteksten (wetten.overheid.nl, art. 1a
Uitvoeringsregeling AWR 1994 en art. 6 Wet Vpb 1969) letterlijk gelezen in de versies van 01-01-2025 en 01-01-2026, en de
Belastingdienst-pagina's (anbi.belastingdienst.nl, publicatie 15-07-2026 en update 22-07-2026; belastingdienst.nl zonder datum).
De rijen gelden daarom van 01-01-2025 tot en met 31-12-2026. **Voor een jaar buiten die periode is een waarde `ONBEKEND`**:
de kern toetst niet en meldt dat in plaats van een waarde te gebruiken (G3). Een rij met een andere status dan `geverifieerd`
doet niet mee.

### 7.5 Meldingscentrum

Twee nieuwe soorten in `crates/boekhoud-app/src/meldingen/catalogus.rs`, afgeleid in de planner (patroon van de
contractmeldingen, `verzoen_bron`):

| Soort | Ernst | Trigger | Recht |
|---|---|---|---|
| `boekhouding.anbi_publicatie_nadert` | Aandacht, *Actie nodig* na de termijn | Het lopende of laatst afgelopen boekjaar heeft een ANBI-plicht, niet alle onderdelen zijn klaar en de uiterste datum ligt binnen 60 dagen (ontwerpkeuze) of is verstreken | *Rapportage* lezen |
| `boekhouding.anbi_standaardformulier` | Aandacht | Afgelopen boekjaar, plicht, niet alles klaar en het signaal van §7.3 waarschuwt | *Rapportage* lezen |

Eén melding per boekjaar; ze vervalt zodra alle onderdelen klaar zijn en keert terug als een markering wordt ingetrokken. De
context bevat alleen de einddatum van het boekjaar en een aantal dagen, geen bedrag. Oudere boekjaren geven geen melding (ze zijn
bijna altijd al buiten de app gepubliceerd).

### 7.6 Gegevensmodel (migratie 441; SQLite en MySQL)

`anbi_instelling` (één rij per administratie, nooit verwijderd), `anbi_publicatiepunt` (boekjaar-einde, onderdeel, klaar op;
een markering wordt ingetrokken en opnieuw gezet, niet gewijzigd). De tabellen van SV-9 staan in §8.3. Elke tabel heeft de
tenantsleutel, de archieftriggers van een gearchiveerde administratie en staat in de volledige export (I11).

### 7.7 Rechten, fouten en weigeringen

Rechten: §9. Weigeringen met Nederlandse uitleg: een andere rechtsvorm dan stichting of vereniging; een RSIN dat geen negen cijfers
is; een status zonder RSIN of ingangsdatum; een markering bij een status zonder publicatieplicht, voor een datum na vandaag, voor een
onbekend onderdeel of voor een datum die niet de laatste dag van een boekjaar van de administratie is; een gearchiveerde
administratie.

### 7.8 Acceptatiecriteria SV-6

1. Een administratie van een andere rechtsvorm dan stichting of vereniging krijgt geen pagina en elke use-case weigert met de
   rechtsvorm als reden.
2. De status wordt bewaard met een auditregel (oud en nieuw); een ongeldig RSIN of een ontbrekende ingangsdatum bewaart niets en schrijft
   geen auditregel.
3. Voor een ANBI toont het overzicht acht onderdelen en de termijn van zes maanden na het gekozen boekjaar (31-12-2025 geeft 30-06-2026),
   met *verlopen* en het aantal dagen te laat na die datum.
4. Op een baten-grens van precies € 50.000 (fondswervend) waarschuwt de app en noemt "ten minste" en "meer dan"; een cent eronder niet;
   niet fondswervend telt alleen de lasten.
5. Een SBBI krijgt geen controlelijst, geen formulier en geen melding.
6. Alle onderdelen klaar lost beide meldingen op; een markering intrekken zet ze terug.
7. Een jaar zonder vastgelegde grens (2027) wordt niet getoetst en toont dat.
8. Een lezer leest, maar legt niets vast.

### 7.9 Niet in SV-6

- Publiceren, de formulieren van de Belastingdienst invullen en controleren of de gegevens online staan.
- De aanvraag of de beoordeling van de ANBI-status, de eisen aan vermogen en beheerkosten (art. 1a lid 1 en art. 1b Uitvoeringsregeling AWR
  1994) en de controle van beloningen van bestuurders.
- Giften, periodieke giften en giftbewijzen (SV-4).
- Een melding bij een afwijkende datum van een eerder boekjaar dan het laatst afgelopen.

## 8. Fase SV-7, SV-8 en SV-9

### 8.1 SV-7 Vrijwilligers (gebouwd, gedeeltelijk getest)

#### 8.1.1 Doel en grondslag (SV-7)

Een stichting of vereniging mag haar vrijwilligers een vergoeding geven zonder loonheffingen, zolang die vergoeding
binnen de **vrijwilligersregeling** blijft: art. 2 lid 6 Wet LB 1964 (*E1*) noemt ten hoogste € 220 per maand en
€ 2.200 per kalenderjaar voor wie niet bij wijze van beroep arbeid verricht voor een algemeen nut beogende instelling,
een sportorganisatie of een niet-belastingplichtig lichaam. SV-7 laat de gebruiker vastleggen wat is uitbetaald, telt
per vrijwilliger per maand en per kalenderjaar op en **waarschuwt** bij een overschrijding. De app voert **geen
loonadministratie** voor vrijwilligers (besluit SV7-2) en rekent geen loonheffing. De rekenkern bepaalt elk bedrag en
elk signaal (I5); een vergoeding boekt nooit zelf (I6) en verzendt niets (I7).

#### 8.1.2 Waarden en bron (I3)

De waarden staan in `data/belasting/vrijwilligersregeling.csv` (`;`, UTF-8 met BOM, `parameter;waarde;eenheid;geldig_van;
geldig_tot;bron;citaat;zekerheid;status`), per periode vier rijen:

| Parameter | Waarde 2026 | Letterlijk in de bron |
|---|---|---|
| `maand_maximum` | € 220,00 | "De maximale bedragen in 2026 zijn: € 220 per maand" |
| `jaar_maximum` | € 2.200,00 | "… € 2.200 per jaar" |
| `uur_21_of_ouder` | € 5,75 | "€ 5,75 per uur als u 21 jaar of ouder bent" |
| `uur_jonger_dan_21` | € 3,40 | "€ 3,40 per uur als u jonger dan 21 jaar bent" |

**Bron en jaartal:** de Belastingdienst, `belastingdienst.nl/wps/wcm/connect/nl/werk-en-inkomen/content/ik-doe-vrijwilligerswerk-en-krijg-daarvoor-betaald`
en `stichtingenvereniging.belastingdienst.nl/belastingplicht/loonheffingen/vrijwilligersregeling/`; beide zijn op
21-11-2026 opnieuw gelezen en noemen letterlijk **2026**. De rijen zijn `geverifieerd` met zekerheid `HOOG` en
`geldig_van` 2026-01-01 tot 2026-12-31. De wettekst van art. 2 lid 6 is overgenomen uit het onderzoek van 20-11-2026
(`docs/onderzoek/STICHTING-VERENIGING-2026-11-20.md` E1, versie 2026-10-08) en in deze sessie niet opnieuw gelezen.

**Onbekend, dus niet getoetst (G3, besluit SV7-3):** 2027 (nog geen regeling gepubliceerd, *E3*) en elk jaar vóór 2026.
Het onderzoek citeert wel € 210 en € 2.100 voor 2025 en 2024, maar de uurbedragen van die jaren staan nergens en de
pagina's van 21-11-2026 noemen eerdere jaren niet; daarom is er voor die jaren geen rij. Een jaar zonder rij toont
"Bedragen voor {jaar} onbekend", toetst niets en laat de vergoedingen wel in het register staan. Een nieuw jaar is een
nieuwe rij met nieuwe `geldig_van`, nooit een overschrijving (D6). Een regeling telt voor een jaar alleen als zij het
hele kalenderjaar dekt.

#### 8.1.3 Vrijwilliger en vergoeding

- **Vrijwilliger** (besluit SV7-1): een bestaande relatie die de gebruiker als vrijwilliger aanmerkt (tabel
  `vrijwilliger`), geen aparte personenlijst. De **geboortedatum** is optioneel en dient alleen de uurgrens naar
  leeftijd (§3.15, gegevensminimalisatie); zonder geboortedatum wordt de uurgrens niet naar leeftijd getoetst. Een
  relatie hoeft geen klant of leverancier te zijn. Een samengevoegde relatie is alleen te lezen.
- **Vergoeding**: datum van uitbetaling, soort, bedrag (exact, twee decimalen, groter dan nul), omschrijving (200
  tekens), de dekking (eerste maand en aantal maanden, 1 t/m 12) en optioneel de uren.
  - `geld` (ook vacatiegeld): telt mee.
  - `natura`: telt mee met het bedrag inclusief btw van de inkoopfactuur (*E2*).
  - `onkosten`: vergoeding van **aankopen die de vrijwilliger voor de organisatie deed**; telt niet mee (*E2*).
- **Dekking binnen één kalenderjaar** (*E2*): een bedrag dat in één keer voor meer maanden wordt uitbetaald, wordt
  gelijk over die maanden gedeeld; de dekking mag niet over het einde van het kalenderjaar lopen (de melding zegt dat
  het deel na december als aparte vergoeding in het volgende jaar hoort). Het jaar van een vergoeding is het jaar van
  haar datum.
- Een vergoeding wordt **niet gewijzigd en nooit verwijderd** (bewaarplicht, art. 52 AWR): zij wordt *ingetrokken*
  (met reden; er is dan niets geboekt) of, als zij is geboekt, *teruggedraaid* met een tegenboeking (I4). Statussen:
  `geregistreerd`, `concept`, `geboekt`, `teruggedraaid`, `ingetrokken`. Alleen de eerste drie tellen mee.

#### 8.1.4 De toets (rekenkern)

Alles in `crates/boekhoud-bedrijfsvoering/src/vrijwilligers.rs`, zonder afronding in de toets (I1):

1. **Maand**: de som van wat in de maand meetelt, tegenover `maand_maximum`. Een maximum is "ten hoogste": precies
   € 220,00 geeft geen signaal, € 220,01 wel.
2. **Jaar**: de som van wat dat kalenderjaar meetelt, tegenover `jaar_maximum`.
3. **Uur** (alleen bij een vergoeding met uren): bedrag groter dan uren maal de uurgrens, naar de leeftijd op de
   datum van uitbetaling (21 jaar of ouder: `uur_21_of_ouder`; jonger: `uur_jonger_dan_21`). De uurgrens is volgens de
   Belastingdienst een aanname dat de vergoeding niet marktconform is; een hogere uurvergoeding kan een
   vrijwilligersvergoeding blijven als de organisatie dat aannemelijk maakt. Daarom is het een signaal met die
   uitleg. Is de leeftijd onbekend, dan komt er een signaal als het bedrag boven de uurgrens voor jonger dan 21 jaar
   ligt, met de vraag de geboortedatum vast te leggen; ligt het boven de hoogste grens, dan is het in elk geval te
   veel.
4. **Deling over maanden exact**: de kern rekent met bedragen maal 27 720 (het kleinste gemene veelvoud van 1 t/m 12),
   zodat 1.540,00 over zeven maanden precies € 220,00 per maand is en 1.540,01 een signaal geeft; het getoonde
   maandbedrag is HALF_UP op twee decimalen (I2) en wordt nooit teruggerekend naar de toets.
5. Het **aandeel van het jaarmaximum** voor de voortgangsbalk is een geheel percentage, HALF_UP (`aandeel_procent`).

#### 8.1.5 Signalen

Een signaal is een waarschuwing, **geen blokkade** (besluit SV7-2): de gebruiker weet soms meer dan de app. Het
overzicht toont per vrijwilliger het signaal met icoon én tekst; het detail toont de teksten en daaronder de zin dat
de organisatie bij uitbetaling boven de maxima aan niet in dienst zijnde vrijwilligers waarschijnlijk gegevens bij de
Belastingdienst moet aanleveren (*E2*). Bij het vastleggen geeft het resultaat de signalen van de nieuwe stand van het
jaar terug; vastleggen slaagt altijd als de invoer geldig is. De app levert die gegevens niet aan (§8.1.11).

#### 8.1.6 Boeken (I5, I6)

Een uitbetaling die al via de bank of de kas is geboekt, registreert de gebruiker zonder boeking. Wil zij de
vergoeding hier als boeking klaarzetten, dan kiest zij **zelf** de kostenrekening (soort kosten) en de rekening
waarvan is betaald (soort actief). De app kiest geen rekening: een RGS-code voor vrijwilligersvergoedingen is
`ONBEKEND` (§11 punt 4) en SV-1 heeft geen rekening voor vrijwilligersvergoedingen opgenomen (G4). Alleen **geld** kan als concept; natura
en een onkostenvergoeding lopen via de inkoopfactuur. Het concept boekt pas na een uitdrukkelijk akkoord
(*Goedkeuren en boeken*): debet de kostenrekening, credit de betaalrekening, op de datum van uitbetaling, zonder btw;
de journaalpost en de status gaan in één transactie. De kern (het grootboek) weigert bijvoorbeeld een gesloten
periode; het concept blijft dan staan. Een geboekte vergoeding draait men terug via *Terugdraaien* (reden verplicht,
tegenboeking); de algemene tegenboekroute weigert een vergoedingsboeking, zodat het register niet een uitbetaling
blijft tellen die is teruggedraaid.

#### 8.1.7 Gegevensmodel (migratie 480, eerst 441 en 442 op de tak; SQLite en MySQL)

Het nummer is het eerste vrije op de tak (hoogste in `origin/main`: 440 in SQLite, 438 in MySQL); de regisseur kan het
bij het samenvoegen wijzigen (`CLAUDE.md` §0.10).

| Tabel | Inhoud |
|---|---|
| `vrijwilliger` | `administratie_id`, `relatie_id` (sleutel), `geboortedatum` (optioneel, vanaf 1900), tijdstippen. Verdwijnt alleen zolang er geen vergoeding is (de foreign key weigert anders) |
| `vrijwilligersvergoeding` | `vergoeding_id` (aaneengesloten per administratie, nooit hergebruikt), `relatie_id`, `datum`, `soort`, `bedrag_e4`, `eerste_maand`, `maanden`, `uren_e4`, `omschrijving`, `status`, `kostenrekening`, `betaalrekening`, `boeking_id`, `tegenboeking_id`, `reden`, tijdstippen |

De database dwingt af (triggers en CHECKs, ook in MySQL): een vergoeding wijzigt niet en verdwijnt nooit; alleen de
statusovergangen `geregistreerd`/`concept` -> `ingetrokken`, `concept` -> `geboekt` en `geboekt` -> `teruggedraaid`;
een reden bij intrekken en terugdraaien; rekeningen alleen bij geld; een geboekte of teruggedraaide vergoeding heeft
haar journaalpost; een gearchiveerde administratie verandert niet. Tenantgrens: elke query heeft de
administratievoorwaarde (MT-4). De tabellen zitten in de export (I11) en de tenantlijsten. Een relatie met
vergoedingen wordt niet verwijderd (melding met de bewaarplicht); een vrijwilliger zonder vergoedingen gaat mee met de
relatie. Samenvoegen van relaties laat de vergoedingen bij de oorspronkelijke relatie.

#### 8.1.8 Rechten en schermen

Zie §9 (geen nieuwe module). Het scherm *Relaties → Vrijwilligers* (alleen stichting en vereniging; de desktop) volgt
de Stitch-ontwerpen `sv7-01` (overzicht), `sv7-02` (detail) en `sv7-03` (dialoog *Vergoeding vastleggen*); de
beoordeling staat in `design/REVIEW.md`. Compacte kop van één regel, jaarkeuze, zoeken, telling, tabel met status in
icoon én tekst; alleen-lezen zonder schrijfrecht. Het menupunt staat bij de groep Relaties en niet in de eenvoudige
weergave. De functie werkt alleen op de desktop: de commando's staan in de Tauri-laag en de cloudpoort weigert ze (`cloud-poort-niet.ts`).

#### 8.1.9 Fouten en weigeringen

| Situatie | Gedrag |
|---|---|
| Andere rechtsvorm dan stichting of vereniging | Weigering met uitleg |
| Bedrag nul, negatief, meer dan twee decimalen of onleesbaar | Weigering; niets vastgelegd |
| Dekking over het einde van het kalenderjaar, maanden buiten 1 t/m 12, uren nul | Weigering met uitleg |
| Soort onbekend, boeken voor natura of onkosten, rekening van de verkeerde soort | Weigering met uitleg |
| Relatie is geen vrijwilliger, samengevoegd of niet aanwezig | Weigering |
| Boven een maximum | **Signaal**, geen weigering |
| Jaar zonder bekende waarden | Geen toets; de pagina zegt dat |
| Intrekken of terugdraaien zonder reden; een status die dat niet meer toelaat | Weigering |
| Akkoord ontbreekt, concept niet meer aanwezig, gesloten periode | Niets geboekt; het concept blijft |
| Vrijwilliger of relatie met vergoedingen verwijderen | Geweigerd (bewaarplicht) |
| Parameterbestand onleesbaar | Fout met regelnummer (de levering is stuk); niet stil terugvallen |

#### 8.1.10 Acceptatiecriteria SV-7

1. 2026: € 220,00 in een maand en € 2.200,00 in het jaar geven geen signaal; € 220,01 en € 2.200,01 wel (kern- en
   propertytests, exact voor elke verdeling over 1 t/m 12 maanden).
2. 2027 en 2025 zijn `ONBEKEND`: geen toets, geen signaal, de pagina zegt het; het register werkt gewoon.
3. Natura telt mee, een onkostenvergoeding niet; een ingetrokken of teruggedraaide vergoeding telt niet meer.
4. De uurgrens volgt de leeftijd op de datum van uitbetaling (21e verjaardag telt vanaf de dag zelf).
5. Een concept boekt niet zonder akkoord; na akkoord staan journaalpost en status samen; terugdraaien laat de boeking
   staan en maakt een tegenboeking; de algemene tegenboekroute weigert een vergoedingsboeking.
6. De database weigert wijzigen, verwijderen, een niet-aaneengesloten nummer en een niet-toegestane statusovergang.
7. Een lezer ziet het overzicht maar wijzigt, boekt en verwijdert niets; elke schrijfactie schrijft één auditregel.
8. Elke waarde in het CSV-bestand heeft bron, citaat, zekerheid en status; een geverifieerde rij zonder citaat, een
   dubbele parameter of overlappende periodes weigert de lezer.

#### 8.1.11 Niet in SV-7

- **Loonadministratie en loonheffingen** voor vrijwilligers; de app toetst alleen wat de gebruiker vastlegt.
- **Gegevensaanlevering aan de Belastingdienst** bij een overschrijding (*E2*): de app waarschuwt, levert niets aan.
- Het oordeel of een vrijwilliger "bij wijze van beroep" werkt of of de uurvergoeding marktconform is.
- Afzien van een vergoeding als gift met een verklaring van de instelling (*D7*): SV-4.
- Fictieve vrijwilligerskosten bij de Vpb (*B4*): SV-9.
- Een eigen RGS-code of standaardrekening voor vrijwilligersvergoedingen (`ONBEKEND`, §11 punt 4).
- De bedragen van 2025 en eerder en van 2027 (`ONBEKEND`); uitvoer van het register naar CSV; de browser en de cloud.
- De afscherming van vrijwilligersgegevens voor de MCP-poort en de AI-functies: een vrijwilliger is gewoon een relatie;
  de vlag *bijzondere persoonsgegevens* van de ledenadministratie dekt dit niet (gemeld in `VOORTGANG.md`).

### 8.2 SV-8 Btw (`ONTWERP`)

Btw-codes voor fondswervende activiteiten (art. 11 lid 1 onder v), ledenorganisaties (onder t) en sociaal-cultureel werk (onder f), sinds
23-11-2026 `geverifieerd` tegen de bron; bewaking van de fondswervingsgrenzen (€ 68.067 leveringen, € 22.689 diensten,
€ 50.000 diensten sportorganisaties; *C3*).

**Stand 23-11-2026 (gebouwd, SV-44 t/m SV-46):** vier codes `VRIJ-FONDSWERVING-LEVERING`,
`VRIJ-FONDSWERVING-DIENST`, `VRIJ-LEDEN` en `VRIJ-SOCIAAL-CULTUREEL` in `data/btw/btw-codes-2026.csv`
(`geverifieerd`); de grenzen 2026 in `data/belasting/btw-parameters.csv` (`geverifieerd`, 2027 `ONBEKEND`);
`boekhoud_core::btw_fondswerving::fondswerving_status` telt per jaar de ontvangsten per soort op
opbrengstrekeningen en geeft een signaal bij meer dan de grens (precies op de grens is niet overschreden). Een
vrijgestelde factuurregel vermeldt "Vrijgesteld van btw" (met grondslag). Rubrieken,
ICP en de 21-puntencontrole zijn ongewijzigd: de codes hebben rubriek `-`. **Open:** aansluiting op het
meldingscentrum en de instelling *sportorganisatie*, en *buiten de btw* op de factuur (SV-42), beide met Stitch.
**Stand 21-11-2026, tweede deel (SV-8b, besluiten `NIEUW.` in `docs/BESLUITEN.md`):**
- *Instelling sportorganisatie* (art. 11 lid 1 onderdeel e): tabel `btw_sportorganisatie_instelling`
  (migratie 482). Een keuze geldt vanaf een kalenderjaar; voor jaar J geldt de keuze met het
  hoogste *vanaf-jaar* ≤ J, bij gelijk jaar de laatst vastgelegde; zonder keuze geen sportorganisatie. Een keuze
  wordt nooit gewijzigd of verwijderd (database), elke keuze heeft een auditregel. Lezen en wijzigen vragen
  *Instellingen — BTW* (L en S). Het jaar ligt tussen 2000 en het jaar na vandaag. Gebouwd in de applicatielaag
  (`btw_sportorganisatie`, `zet_btw_sportorganisatie`); scherm: kaart *Fondswerving* in Instellingen → Administratie (Stitch `sv8-01`, geaccepteerd met opmerkingen),
  alleen bij een stichting of vereniging.
- *Meldingscentrum*: soort `belasting.fondswerving_grens` (categorie Belasting, ernst Actie, zichtbaar met
  leesrecht *BTW — Overzicht*). De dagelijkse verversing maakt voor het lopende kalenderjaar per soort
  (leveringen, diensten) één melding als de grens is overschreden, of als de grens van dat jaar `ONBEKEND` is
  terwijl er ontvangsten zijn. De titel noemt geen bedrag; bedragen en de volledige tekst staan in de context. Een
  melding die niet meer geldt (bijvoorbeeld na het instellen van *sportorganisatie*), wordt opgelost.
- *Buiten de btw op een verkoopfactuur* (SV-42) is **niet gebouwd**. Onderzoek voor de UBL-kant (Peppol BIS 3.0,
  geraadpleegd 21-11-2026): categorie `O` *Not subject to VAT* mag alleen als de factuur **geen** btw-nummer van
  verkoper, fiscaal vertegenwoordiger of afnemer bevat (BR-O-02), **geen andere** btw-uitsplitsing heeft
  (BR-O-11), op de regel **geen** tarief draagt (BR-O-05) en een vrijstellingsreden of -code heeft (BR-O-10).
  Een vereniging met een btw-nummer en gemengde regels kan dus geen `O`-factuur als UBL maken; de e-factuurlaag
  moet zo'n factuur weigeren met uitleg in plaats van een andere categorie te kiezen. De bouw raakt
  `factuur::BerekendeRegel` (die nu altijd een btw-code heeft), de factuurtabellen, de PDF-weergave, de
  e-factuurlaag, de WebAssembly-brug, de contracten en het factuurscherm.
- **Ontwerp voor de bouw (SV-8c, `ONTWERP`; Stitch `sv8-02` geaccepteerd met opmerkingen):**
  1. *Kern.* Regelsoort `buiten_de_btw` met een verplichte reden van 1 tot 200 tekens (dezelfde grens als
     migratie 042). Zo'n regel krijgt geen btw-code, geen levering of dienst en geen rubriek; zij komt in een eigen
     lijst naast `Berekend::regels`, zodat elke bestaande optelling voor rubrieken, ICP, KOR en de
     21-puntencontrole haar niet ziet (I8 door constructie). Het nettototaal en het factuurtotaal tellen haar wel.
     Vermelding op de factuur: "Buiten de btw: {reden}." Verzendkosten worden niet over een regel buiten de btw
     verdeeld.
  2. *Boeking.* Een creditregel op de omzetrekening zonder btw-rol, met `btw_buiten_reden` (migratie 042); R05
     van de aangifte blokkeert daar niet op.
  3. *Opslag.* Een nieuwe migratie: `factuurregel` (en `creditnotaregel`, `factuurconceptregel`,
     `terugkerende_factuurregel`) krijgt een kolom voor de reden; de controle "btw-code verplicht" en de
     FK op `btw_code_versie` gelden dan alleen voor een regel zonder reden. Omdat SQLite `NOT NULL` niet kan
     versoepelen, vraagt dit een tabelherbouw of een zijtabel; daarvoor is eerst een sceptische review nodig
     (§0.9 punt 7).
  4. *E-factuur.* Alleen als **alle** regels buiten de btw zijn en er geen btw-nummer van verkoper of afnemer op
     de factuur staat: categorie `O` zonder tarief op de regel, één uitsplitsing `O` met de reden als BT-120.
     Anders weigert de app de UBL met: "Deze factuur heeft een regel buiten de btw. Een e-factuur (UBL) mag dan
     geen btw-nummer bevatten en geen regels met btw (Peppol-regels BR-O-02 en BR-O-11). Maak de factuur als PDF,
     of factureer de regels buiten de btw apart." Geen andere categorie als terugval.
  5. *Creditnota, terugkerende factuur, contributieronde, WebAssembly, cloud-API (PHP) en export* nemen de
     regelsoort over; de lidsoort krijgt de keuze *buiten de btw* in plaats van een btw-code (FO §4.2).
  6. *Tests.* Kern: een factuur met een regel buiten de btw heeft dezelfde rubriekbedragen en hetzelfde
     ICP-totaal als dezelfde factuur zonder die regel (propertytest); totaal = som van alle regels + btw; de
     reden is verplicht. E-factuur: weigering bij gemengd en bij een btw-nummer, `O` zonder `Percent` bij alleen
     buiten de btw. Opslag: de database weigert een regel zonder btw-code en zonder reden.

- **Bouwplan SV-8c (25-11-2026, `ONTWERP`, ter sceptische review vóór de bouw, §0.9 punt 7).** Besluit van de
  regisseur: *optie B*, een eigen regelsoort in de kern en **zijtabellen**, geen btw-code `BUITEN` (een code met
  tarief `vrijgesteld` zou als vrijgestelde omzet meetellen in de 21-puntencontrole en de pro-rata,
  `crates/boekhoud-core/src/btw_aangifte.rs`). Fiscale grondslag: `docs/BESLUITEN-FISCAAL.md` SV-8c-FISC-1 (keuze
  van de gebruiker met reden, nooit standaard). Migratienummers uit blok 600-619 (NUMMERBLOK-1).
  1. *Migratie 600 `buiten_de_btw_regels.sql`* (SQLite en MySQL; bestaande migraties blijven ongewijzigd,
     §3.14):
     - Zijtabellen `factuurregel_buiten_btw`, `creditnotaregel_buiten_btw`, `factuurconceptregel_buiten_btw` en
       `terugkerende_factuurregel_buiten_btw`, elk met de sleutel van de oudertabel
       (`administratie_id`, `nummer`/concept-id, `regelnummer`), `rij_uuid`, `omschrijving`, `aantal_e4`, `eenheid`,
       `prijs_e4`, `netto_e4` (dezelfde CHECK's als `factuurregel`, veelvoud van 100), `omzetrekening` (FK op
       `rekening`) en `reden` (`length(trim(reden)) BETWEEN 1 AND 200`, als migratie 042). **Geen** btw-code,
       tarief, btw, soort of ICP-kolom.
     - **Eén regelnummerreeks per factuur over beide tabellen**: `factuur.aantal_regels` telt alle regels. Een
       factuur met alleen regels buiten de btw voldoet zo aan de bestaande CHECK `aantal_regels >= 1` (054).
       Daarvoor worden de invoegtriggers `factuurregel_invoegen` (005) en de gelijke triggers van creditnota en
       concept **gedropt en opnieuw gemaakt** zodat de volgnummercontrole `count(beide tabellen) + 1` telt; de
       zijtabel krijgt een gelijke invoegtrigger (alleen bij `soort = 'factuur'`, binnen `aantal_regels`, gelijke
       administratie).
     - `factuurregel_totalen` (laatste versie in 055) wordt gedropt en opnieuw gemaakt als **twee** triggers
       (`AFTER INSERT` op `factuurregel` en op `factuurregel_buiten_btw`) die vuren zodra
       `count(beide) = aantal_regels`, en controleren: `som(netto beide) = totaal_netto_e4`; de btw-controle van 055
       ongewijzigd over alleen `factuurregel` (met de grens `aantal_regels * 50` vervangen door het aantal regels
       **met** btw). Gelijk voor creditnota.
     - Onwijzigbaarheid, archief en tenant: dezelfde triggers als de oudertabel (geen UPDATE/DELETE na definitief,
       archieftriggers als 008, MySQL-tenanttriggers als 379/395 en `_administratie_vast`). Versleuteling van
       `omschrijving`/`eenheid`/`reden` in een `_gevoelig`-tabel volgens 416 is **open punt R1** voor de review.
     - MySQL: nieuwe regel in `dialect_vertaling.sha256` met `BOEKHOUD_DIALECT_TOEVOEGEN=1`; tellers en
       `GATEN_*` in `tests_versies.rs`; `TenantBronscan` en de Rust-tenanttest dekken de nieuwe SQL.
  2. *Kern (`boekhoud-core::factuur`).* Invoer: `Regelinvoer` krijgt een variant (enum
     `Regelsoort::{MetBtw{code..}, BuitenDeBtw{reden}}`). `Berekend` krijgt `regels_buiten_btw:
     Vec<BuitenDeBtwRegel>` (omschrijving, aantal, eenheid, prijs, netto HALF_UP per regel, omzetrekening, reden);
     `regels`, `per_tarief`, rubrieken, ICP, KOR, verzendkostenverdeling (082) en de 21-puntencontrole zien die
     regels niet. `totaal_netto` en `totaal` tellen ze wel; `totaal_btw` niet. `vermeldingen` krijgt per
     unieke reden "Buiten de btw: {reden}.". Fouten: lege of te lange reden; regel buiten de btw op een
     creditfactuur die de oorspronkelijke regelsoort niet volgt. `journaalpost`: creditregel op de omzetrekening
     zonder btw-rol met `btw_buiten_reden`; R05 blokkeert daar niet.
  3. *E-factuur (`boekhoud-efactuur`).* `BtwCategorie::NietOnderworpen` (`O`), `vast_tarief` = geen `Percent`
     (BR-O-05), vrijstellingsreden BT-120 = de reden (BR-O-10; bij meerdere redenen samengevoegd, open punt R2),
     één uitsplitsing `O` met belastbaar bedrag = som en btw 0. Weigering vóór het schrijven, met de tekst van punt 4
     hierboven, als een btw-nummer van verkoper, fiscaal vertegenwoordiger of afnemer aanwezig is (BR-O-02) of als
     er naast `O` regels met btw zijn (BR-O-11). Ontvangen UBL met `O`: open punt R3 (nu weigeren met uitleg).
  4. *Applicatielaag en opslag (`boekhoud-app`, `boekhoud-infra`).* Lezen en schrijven van de zijtabellen in de
     transactie van de factuur; creditnota volgt de regels van de factuur; terugkerende factuur en
     contributieronde nemen de regelsoort over; export (XAF, XLSX) toont de regel zonder btw-code; PDF:
     vermelding "Buiten de btw: {reden}." Rechten ongewijzigd (*Verkoop — Facturen*).
  5. *Contracten en WebAssembly.* `packages/contracts`: regel krijgt een gediscrimineerd veld `soort:
     'btw' | 'buiten_de_btw'` met `reden`; **additief** (oude clients sturen alleen `btw`); `boekhoud-wasm`
     (de)serialiseert dezelfde vorm.
  6. *Cloud-API (`server/cloud`, PHP).* SA-55 (som regels = opgeslagen totaal) telt de zijtabel mee
     (`Factuurcontrole`, `FactuurDefinitief`, `FactuurCreditnota`, `Verkoopfacturen`); `Indeling`, `Dekking` en
     `GevoeligeVelden` kennen de nieuwe tabel; PHPUnit-tests op een factuur met gemengde regels en een met alleen
     regels buiten de btw. Geen rekenregel in PHP (SA-REKEN-1).
  7. *UI.* Factuurscherm volgens Stitch `sv8-02` (geaccepteerd met opmerkingen): per regel de keuze *buiten de btw*
     met verplicht redenveld (1-200 tekens), hulptekst volgens SV-8c-FISC-1.
  8. *Tests.* Proptest: rubrieken en ICP-totaal gelijk met en zonder regels buiten de btw (I8); totaal = som alle
     regels + btw; reden verplicht. Opslag (SQLite en MySQL 8.4/MariaDB 11.8): weigering van een regel zonder
     reden, van een te lange reden, van een volgnummer buiten de reeks, en van totalen die niet sluiten (beide
     tabellen); onwijzigbaarheid na definitief. E-factuur: weigering bij btw-nummer en bij gemengd; `O` zonder
     `Percent`, BT-120 aanwezig, validatie tegen de Peppol-schematron als die in de repository staat. PHP: SA-55.
  - *Open punten voor de review:* R1 versleuteling van reden en omschrijving (416-patroon); R2 meerdere redenen op
    één UBL-factuur; R3 ontvangen UBL met `O`; R4 of `factuurconceptregel` een zijtabel of een nullable kolom krijgt
    (concepten zijn wijzigbaar); R5 de volgorde van uitrol (MySQL-triggers vóór de PHP-wijziging).

- **Bouwplan SV-8c, herzien na de sceptische review (25-11-2026, oordeel "bouwen met wijzigingen"). Deze punten gaan
  vóór het plan hierboven.**
  - *Totalentriggers (F1, F2, F3).* Elke som over beide tabellen als `COALESCE(SUM(..), 0)`. **Beide**
    `AFTER INSERT`-triggers (op `factuurregel` en op `factuurregel_buiten_btw`) voeren de volledige sluitcontrole uit:
    netto over beide tabellen = `totaal_netto`, btw over `factuurregel` = `totaal_btw` (per regel streng, bij de
    totaalmethode binnen de grens per btw-regel). Per dialect: SQLite in e4 met grens `aantal_btw_regels * 50`; MySQL
    in `DECIMAL(18,4)` met grens `aantal_btw_regels * 0.005`. Gelijk voor creditnota. Negatieve test: alleen regels
    buiten de btw met `totaal_btw <> 0` wordt geweigerd.
  - *MySQL-volgorde (F4).* Nieuwe triggers eerst onder een **nieuwe naam** (met `FOLLOWS` waar nodig), daarna de oude
    droppen; vertaling door `dialect.rs`/`Dialect.php` op MariaDB 11.8 controleren; de hashregel via de generator.
    Geen nummer in de kop van het bestand (MIGRATIE-HASH-2).
  - *Creditnota (F5).* `creditnotaregel_buiten_btw` krijgt de tegenhangers van `creditnotaregel_origineel` en
    `_netto` (054): de oorsprong is een regel buiten de btw van de gecrediteerde factuur, met dezelfde omzetrekening
    en reden; het gecumuleerde bedrag is hooguit het origineel. Tests: gedeeltelijke en volledige creditering van een
    gemengde factuur; de storno draagt `btw_buiten_reden`.
  - *Dekking (F6).* De nieuwe tabellen en hun `_gevoelig`-tabellen staan in de lijsten en match-armen van de
    cloudexport, de volledige export en exit, de back-up, `tests_zoekpaden`, `mysql_btw_bronnen.rs`,
    `BtwBronnen.php` en XAF/XLSX. Test: terugzetten van een volledige export houdt een factuur met alleen regels
    buiten de btw sluitend. Het overzicht krijgt "Omzet buiten de btw"; de tekst in `btw_aangifte.rs` (rond 2809-2823)
    wordt daarop aangepast.
  - *Aftrek (F7, F11).* Geen berekening; een melding en een controlepunt (SV-8c-FISC-1). De hulptekst noemt eerst
    VRIJ-LEDEN en VRIJ-SPORT en de gevolgen voor de aftrek.
  - *UBL (F8, R2, R3).* BT-121 = `VATEX-EU-O`; BT-120 = de unieke redenen samengevoegd met "; ", geweigerd (niet
    afgekapt) als dat te lang is; validatie tegen de vastgezette schematron is verplicht. Met een btw-nummer meldt het
    scherm dat alleen PDF kan. Een ontvangen UBL met `O` wordt geweigerd met uitleg (vervolgpunt).
  - *Verzendkosten (F9).* Een factuur met regels buiten de btw én verzendkosten wordt met uitleg geweigerd tot er een
    fiscaal besluit is.
  - *Contract (F10).* Een contractversie of capaciteitsvlag, zodat een oude client zo'n factuur niet verkeerd leest.
  - *Volgnummers (F12).* Test op een dubbel regelnummer over beide tabellen.
  - *Versleuteling (R1).* Verplicht: `_gevoelig`-tabellen volgens 416/492 voor `omschrijving`, `eenheid` en `reden`.
  - *Concepten (R4).* Ook een zijtabel, met respect voor de wijzigbaarheid van concepten en de nummering bij
    definitief maken; eerst nagaan hoe concepten worden opgeslagen.
  - *Uitrol (R5).* MySQL-migratie → PHP (SA-55, `Indeling`, `Dekking`, `GevoeligeVelden`, export) → contractversie →
    functie in de client.
- **Stand 28-11-2026 (terugkerende factuur, gebouwd):** in het bewerkformulier van een terugkerende factuur
  (Verkoop → Terugkerende facturen; Stitch `sv8-03`, geaccepteerd met opmerkingen) kiest de gebruiker per regel
  *Buiten de btw* met een verplichte reden (1-200 tekens, zelfde controle als de factuur); bewaren kan pas met een
  geldige reden. Een bewaard sjabloon met zo'n regel wordt bij bewerken weer als regel buiten de btw getoond (eerder
  viel de reden bij bewerken en opnieuw bewaren stil weg). Elk concept dat het sjabloon maakt, krijgt dezelfde reden en
  geen btw-code (`crates/boekhoud-app/src/terugkerend.rs`, test
  `een_regel_buiten_de_btw_gaat_met_de_reden_naar_het_concept`). Terugkerende facturen bestaan alleen op de desktop; de
  cloud-API kent ze niet (`apps/web/src/data/cloud-poort-niet.ts`), dus er is geen cloudpad. Het blijft een keuze van de
  gebruiker (SV-8c-FISC-1): de app kiest *buiten de btw* nooit zelf.
- **Open (G4, gemeld 28-11-2026):** een "waarschuwing over giften" bij regels buiten de btw als melding in het
  meldingscentrum is **niet gespecificeerd**. SV-8c-FISC-1 en F7 kennen alleen de melding
  `belasting.buiten_de_btw_aftrek` (gebouwd); §5 (giften) kent alleen de schermtekst bij een contante gift. Zonder
  besluit over tekst, voorwaarde, ernst en recht wordt geen meldingssoort gebouwd.

**Gift of sponsoring (gebouwd 28-11-2026, GIFT-TEGENPRESTATIE-1; poorten gedeeltelijk).** Een bijdrage van een bedrijf
waartegenover de instelling iets levert, is volgens de Belastingdienst geen gift maar sponsoring
(`docs/BESLUITEN-FISCAAL.md`, GIFT-TEGENPRESTATIE-1-FISC). De app beoordeelt dat niet. Het meldingscentrum meldt per jaar
de niet-vervallen giften van een relatie met soort *bedrijf* zonder beoordeling (`docs/MELDINGSCENTRUM.md` §3.1). In het
giftenregister staat dan de kolom *Tegenprestatie* (icoon én tekst: *Niet beoordeeld*, *Geen tegenprestatie*, *Wel een
tegenprestatie*), het filter *Alleen giften van een bedrijf zonder beoordeling* en per open gift de knop *Beoordelen*
(dialoog *Gift beoordelen: tegenprestatie*, schrijfrecht *Relatiebeheer*). De beoordeling komt in `gift_beoordeling`
(migratie 690; alleen invoegen, de laatste geldt, alleen voor de gever op het moment van beoordelen) met een auditregel.
Bij *Wel een tegenprestatie* boekt de app niets en toont de vaste tekst over sponsoring; de gebruiker laat de gift
vervallen (GIFT-VERVAL-1) en boekt de sponsoring zelf met de juiste btw-code. Niet in de cloud-API (de cloudclient meldt
*niet beschikbaar*, zoals het hele giftenregister).

### 8.3 SV-9 Fiscale positie en register van uitkeringen (gebouwd, gedeeltelijk getest)

Schermontwerp: `design/prompts/sv9-01` en `sv9-02`. Besluiten SV9-1 t/m SV9-5. De app **dient niets in en beslist niet over de
belastingplicht** (I7).

**Signaal vrijstelling art. 6 Wet Vpb 1969 (*B3*).** Een stichting of vereniging is alleen vennootschapsbelastingplichtig voor zover zij een
onderneming drijft (art. 2 lid 1 onder e en lid 8). Zij is vrijgesteld als de winst van het jaar niet meer is dan **€ 15.000**, of de winst van
het jaar en de vier voorafgaande jaren samen niet meer dan **€ 75.000**; een verliesjaar telt als nihil.

- **Invoer**: de gebruiker of zijn adviseur geeft de **winst uit onderneming per jaar** op (tabel `vpb_winst_jaar`; een negatief bedrag is een
  verlies; hoogstens twee decimalen). De app leidt de winst niet af uit de boekhouding: de winst volgens hoofdstuk II Wet Vpb 1969 (zonder
  art. 9a en art. 12) is een fiscale uitkomst die zij niet bepaalt. Een jaar zonder onderneming geeft de gebruiker op als 0.
- **Uitkomsten**: *vrijgesteld op de jaargrens*; *vrijgesteld op de grens van vijf jaar*; *niet vrijgesteld* (beide grenzen overschreden);
  *niet te beoordelen* (er is geen opgave voor het jaar zelf, of er ontbreekt een van de vier voorafgaande jaren terwijl de som nog onder de
  grens ligt: onbekend is nooit nul); *grens onbekend* (het jaar valt buiten de gecontroleerde periode). Ligt de som van de bekende jaren al boven
  de grens, dan veranderen ontbrekende jaren niets en is de uitkomst *niet vrijgesteld*.
- **Tekst**: de pagina noemt dat het alleen een signaal is, en dat de vrijstelling niet geldt voor winst waarop de instelling het verzoek van
  art. 6 lid 3 heeft gedaan (opzegging per het vijfde jaar). Bij *vrijgesteld* zegt zij dat de app niets heeft ingediend.
- **Melding**: `belasting.vpb_vrijstelling_niet` (*Aandacht*, *Rapportage* lezen) voor het nieuwste jaar met een opgave als dat *niet vrijgesteld*
  is; ze vervalt als de opgaven veranderen.
- De winstopgave mag worden gewijzigd en verwijderd (de auditregel blijft); zij is geen boekhouding.

**Register van uitkeringen (art. 2:290 BW, *H1*; alleen een stichting).** Het bestuur houdt een register bij met de namen en adressen van de personen
aan wie een uitkering is gedaan die niet meer bedraagt dan 25 procent van het voor uitkering vatbare bedrag in een boekjaar, met het bedrag en de
datum, en werkt het regelmatig bij.

- Een uitkering heeft datum (niet na vandaag), naam, adres, bedrag (groter dan nul, hoogstens twee decimalen) en een opmerking. De app **boekt niets**:
  de uitkering zelf boekt de gebruiker in het grootboek. De app berekent niet of een uitkering binnen de 25 procent blijft: het voor uitkering vatbare
  bedrag volgt uit de wet en de statuten, niet uit de boeken (`ONBEKEND` als rekenregel, §11).
- Een uitkering wordt **nooit verwijderd** (bewaarplicht, via art. 2:10 lid 3 BW zeven jaar, afleiding *MIDDEL*); een fout herstelt de gebruiker met
  *Wijzigen*, en het auditlog bewaart het oude en het nieuwe.
- Het overzicht toont per boekjaar (kalenderjaar) de uitkeringen op datum met het totaal uit de kern. Een vereniging heeft dit register niet (de
  bepaling staat in titel 6, stichtingen); de app weigert dat met uitleg.
- **Privacy**: naam en adres zijn persoonsgegevens. Het register heeft geen AI- of MCP-pad (SV9-5); de lezer van het register is beperkt tot *Rapportage*
  lezen.

**Gegevensmodel (migratie 441):** `vpb_winst_jaar`, `uitkering_register` (met `anbi_instelling` en `anbi_publicatiepunt` van §7.6).

**Acceptatiecriteria SV-9.**

1. 14.000 in 2026 is vrijgesteld op de jaargrens; precies 15.000 ook; 15.000,01 niet.
2. Met 15.000,01 in 2026 en 59.999,99 over de vier jaren daarvoor (som precies 75.000,00) is de uitkomst *vrijgesteld op de grens van vijf jaar*; een cent meer
   is *niet vrijgesteld*.
3. Een verlies in een voorafgaand jaar compenseert niet: het telt als nihil.
4. Zonder opgave voor het jaar, of met ontbrekende jaren terwijl de bekende som onder de grens ligt, is de uitkomst *niet te beoordelen*; ligt de bekende som
   al boven de grens, dan *niet vrijgesteld*.
5. Voor 2027 (grens niet vastgelegd) wordt niet getoetst.
6. Een vereniging of een administratie van een andere rechtsvorm krijgt het register niet; een stichting wel.
7. Een uitkering van nul, zonder naam of adres, of na vandaag wordt geweigerd; verwijderen kan niet, ook niet rechtstreeks in de database.
8. Een lezer leest, maar legt niets vast.

**Niet in SV-9.** De aangifte vennootschapsbelasting, de berekening van de fiscale winst, het verzoek of de opzegging van art. 6 lid 3, de berekening van
de 25 procent van art. 2:290 BW en de export van het register als bestand.

## 9. Rechten

SV-1 voegt geen module toe: inrichten valt onder *Instellingen → Rekeningschema*, de jaarafsluiting en de
overzichten onder hun bestaande modules.

**SV-2 voegt ook geen module toe** (besluit SV-19):

| Handeling | Module en recht | Reden |
|---|---|---|
| Register, aansluiting en verloopoverzicht bekijken en exporteren | *Rapportage* — lezen | Reserves en fondsen zijn posten van de balans; wie de balans mag lezen, mag haar onderverdeling lezen |
| Post toevoegen, wijzigen, afsluiten, heropenen of verwijderen; beginstand; verschil verklaren; concept maken, intrekken, goedkeuren; terugdraaien | *Boekhouding — Perioden afsluiten* — schrijven | De bestemming is het vervolg op de jaarafsluiting, die deze module gebruikt (`sluit_boekjaar`). De module kent in de rechtenmatrix alleen lezen en schrijven; verwijderen van een post zonder mutaties valt daarom onder schrijven |

Elke schrijfactie schrijft één auditregel op haar entiteit (`reserve_post`, `reserve_bestemming`,
`reserve_aansluitverklaring`); het boeken en terugdraaien schrijft daarnaast de gewone auditregel van de
journaalpost, in dezelfde transactie.

**SV-3 voegt geen module toe** (besluit SV-28; modulenamen uit `crates/boekhoud-core/src/toegang.rs`):

| Handeling | Module en recht | Reden |
|---|---|---|
| Overzicht van leden en lidsoorten, ledenverloop | *Relatiebeheer* — lezen | Een lid is een relatie met een lidmaatschap |
| Inrichten, lidsoort of bedrag vastleggen, lid toevoegen of wijzigen | *Relatiebeheer* — schrijven | Idem |
| Ongebruikt bedrag of lidmaatschap zonder contributie verwijderen | *Relatiebeheer* — verwijderen | Idem; de module kent verwijderen |
| Contributiestand per lid zien | *Verkoop — Facturen* — lezen (naast *Relatiebeheer* lezen) | De stand komt uit de verkoopfacturen |
| Machtiging per lid zien | *Bank — Betaalpakket* — lezen (naast *Relatiebeheer* lezen) | Het leesrecht dat de incassolaag zelf eist |
| Voorstel van een contributieronde | *Verkoop — Facturen* — lezen **en** *Relatiebeheer* — lezen | Zoals de abonnementen; het voorstel toont namen, lidnummers en lidsoorten |
| Contributieronde uitvoeren (conceptfacturen) | *Verkoop — Facturen* — schrijven **en** *Relatiebeheer* — lezen | Zoals `genereer_abonnement_facturen` |
| Relatie met lidnummer zonder contributie verwijderen | *Relatiebeheer* — verwijderen | De bestaande route `verwijder_relatie` |

Elke schrijfactie schrijft één auditregel (`ledeninstelling`, `lidsoort` met alle drie de rekeningen, `lidmaatschap`,
`lidnummer` (*ontkoppeld*) bij het ontkoppelen); een contributieconcept
daarnaast de gewone auditregel van het concept, in dezelfde transactie. **SV-7 voegt ook geen module toe** (besluit SV7-6; modulenamen uit `crates/boekhoud-core/src/toegang.rs`):

| Handeling | Module en recht | Reden |
|---|---|---|
| Overzicht, detail en register van vrijwilligers en vergoedingen bekijken | *Relatiebeheer* — lezen | Een vrijwilliger is een relatie met een register |
| Relatie aanmerken als vrijwilliger, geboortedatum wijzigen, vergoeding vastleggen (ook als concept) of intrekken | *Relatiebeheer* — schrijven | Idem; er wordt nog niets geboekt |
| Vrijwilliger zonder vergoedingen weghalen | *Relatiebeheer* — verwijderen | Idem; de module kent verwijderen |
| Concept goedkeuren en boeken; geboekte vergoeding terugdraaien | *Boekhouding — Boeken* — schrijven | Het is een journaalpost; zoals elke boeking |

Elke schrijfactie schrijft één auditregel op haar entiteit (`vrijwilliger`, `vrijwilligersvergoeding`); het boeken en
terugdraaien schrijft daarnaast de gewone auditregel van de journaalpost, in dezelfde transactie. SV-4 heeft zijn besluit (SV-G1, §5.5); SV-5 en SV-8 krijgen bij hun bouw
elk een eigen besluit over modules in `docs/RECHTEN-MATRIX.md`.

**SV-6 en SV-9 voegen geen module toe** (besluit SV6-4; modulenamen uit `crates/boekhoud-core/src/toegang.rs`):

| Handeling | Module en recht | Reden |
|---|---|---|
| ANBI en SBBI, fiscale positie en register van uitkeringen bekijken | *Rapportage* — lezen | Het zijn overzichten bij de balans en de staat van baten en lasten; dezelfde grens als de reserves en fondsen (SV-19) |
| De ANBI-status vastleggen of wijzigen | *Instellingen — Bedrijf* — schrijven | Een instelling van de administratie, zoals de dividendmethode (R4-7b) |
| Een onderdeel van de publicatielijst markeren of intrekken; een winstopgave vastleggen, wijzigen of verwijderen; een uitkering toevoegen of corrigeren | *Jaarrekening* — schrijven | Invoer voor de verantwoording, zoals de invoer van de Vpb-voorbereiding (VPB-WKR-2) |

Een uitkering in het register en de ANBI-instelling worden nooit verwijderd; een winstopgave en een markering wel (met auditregel). Elke
schrijfactie schrijft één auditregel op haar entiteit (`anbi_instelling`, `anbi_publicatiepunt`, `vpb_winst_jaar`, `uitkering_register`).

## 10. Acceptatiecriteria SV-1

1. Een nieuwe stichting krijgt `3600` en `3620`–`3650`, `4610`–`4670` en `7880`, en niet `3610`, `2410`,
   `2411`, `2421`, `3000`–`3020`. Een nieuwe vereniging krijgt `3610` en niet `3600`.
2. Een eenmanszaak, vof, bv of nv krijgt geen van de nieuwe rekeningen en houdt haar bestaande schema.
3. Opnieuw inrichten voegt niets dubbel toe en verwijdert niets.
4. De herkomst van `3620` is bij een stichting *Stichting en vereniging*; een eigen rekening `3620` in een bv
   heeft herkomst *eigen*.
5. De jaarafsluiting van een stichting of vereniging stelt `3650` voor; na de afsluiting staat het saldo op de
   gekozen rekening en zijn de resultaatrekeningen nul.
6. Het overzicht heet *Staat van baten en lasten* bij een stichting en een vereniging, en
   *Winst-en-verliesrekening* bij elke andere rechtsvorm.
7. *Fiscale winst* en *Vpb-voorbereiding* staan niet in het menu van een stichting of vereniging.
8. Het inrichtingsvoorstel van een vereniging bevat het punt over de algemene vergadering en de commissie; dat
   van een stichting niet.
9. Elke RGS-code in het nieuwe schema staat in `data/rgs/rgs-taxonomie-structuur.csv`, gegenereerd uit RGS 3.8
   definitief.

### 10.1 Niet in SV-1 (gemeld, zie `VOORTGANG.md`)

- De CSV-export van het overzicht in de browser (WebAssembly) en in de cloud heet nog
  *Winst-en-verliesrekening*; de export van de desktop heet *Staat van baten en lasten*.
- De naam staat nog vast in de dashboardwidgets, de assistent, de AI-uitleg bij een rapport, de rapportbouwer en
  de titel van het venster *Opslaan als*.
- *Vastleggen* biedt "privé betaald" en "privé opgenomen" ook bij een stichting of vereniging.

## 11. Open punten

| # | Punt | Status |
|---|---|---|
| 1 | Modelindeling RJ 640 / RJk C1 / RJ 650 / RJk C2 voor 2026 | `ONBEKEND` (betaalmuur) |
| 2 | Alle waarden voor 2027 | `ONBEKEND` |
| 3 | RGS 3.9 (codes voor resultaatbestemming) | bèta; niet gebruikt |
| 4 | RGS-code voor vrijwilligersvergoedingen | `ONBEKEND`; geen rekening in SV-1 |
| 5 | Wie UBO is bij een stichting of vereniging | `ONBEKEND` (*H2*) |
| 6 | Inrichten van het rekeningschema in de cloud | bestaat voor geen enkele rechtsvorm |
| 7 | Elfproef op het RSIN | `ONBEKEND`: de bron waaruit die regel voor een RSIN volgt, is niet gelezen (§7.1) |
| 8 | Of een bate uit rente of een buitengewone bate onder de "totale baten" van art. 1a lid 8 valt | `ONBEKEND`: de app telt alle opbrengstrekeningen (§7.3) |
| 9 | Het voor uitkering vatbare bedrag van art. 2:290 BW en dus de 25 procent | `ONBEKEND` als rekenregel; de app berekent het niet (§8.3) |
| 10 | Waarden van art. 1a Uitvoeringsregeling AWR 1994 en art. 6 Wet Vpb 1969 voor 2027 en eerder dan 2025 | `ONBEKEND`; de kern toetst dan niet (§7.4) |
| 11 | Veldindeling van de standaardformulieren publicatieplicht | `ONBEKEND` (SV-FISC onbekend punt 4) |
| 12 | Bedragen van de vrijwilligersregeling voor 2025 en eerder (de uurbedragen ontbreken) en voor 2027 | `ONBEKEND` (§8.1.2) |
| 13 | Vrijwilligersfunctie in de browser en de cloud (de commando's staan alleen in de Tauri-laag) | niet gebouwd |
