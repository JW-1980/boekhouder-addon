# Boeken in vreemde valuta met koersverschillen — functioneel ontwerp (K7, B8)

Status: `ONTWERP` en gedeeltelijk gebouwd; §8 (K7-01, factuur in vreemde valuta opstellen) is op
19-11-2026 gebouwd, §10 (K7-6, creditnota in vreemde valuta) op 20-11-2026 en §13 (K7-6,
saldoherwaardering van bank en kas) op 24-11-2026; de rest zie §6. Besluiten: `docs/BESLUITEN.md` §K7, VALUTA-V1 en VALUTA-V2
(§172) en K7-12 t/m K7-14 (sectie *Herstel na de audit van 15-11-2026*); fiscaal onderzoek:
`docs/BESLUITEN-FISCAAL.md` §31, KV-H5 (§14.3) en K7-F4. (Een eerdere versie van dit ontwerp in een parallelle tak
verwees naar "KV-H5-A"; die paragraaf bestaat in `main` niet. De bron voor koers en tijdstip is KV-H5 met
VALUTA-V1.)

## 1. Doel
Een ondernemer factureert of koopt in USD, GBP of een andere valuta. De boekhouding blijft in euro; de rekenkern
bepaalt het eurobedrag, de koersverschillen bij betaling en het voorstel voor de herwaardering aan het jaareinde.

## 2. Begrippen
- **Koers:** eenheden vreemde valuta per 1 euro (ECB-notering), hoogstens 8 decimalen, met datum en bron
  (`ecb` of `handmatig`). Een waarneming is onwijzigbaar.
- **Valutadocument:** een verkoop- of inkoopfactuur met valuta, koers, bedrag in valuta en bedrag in euro.
  Het documentnummer is bij verkoop het factuurnummer en bij inkoop het volgnummer van de inkoopfactuur
  (`inkoopfactuur.id`); een inkoopfactuur kan valutagegevens krijgen (MERGE-1130-2; K7-6 is daarmee
  voor inkoop vervangen).
- **Gerealiseerd koersverschil:** euro op de bank min euro waarvoor de post openstond (verkoop; bij inkoop omgekeerd).
- **Herwaardering:** voorstel op de peildatum, `open bedrag / slotkoers − boekwaarde`.

## 3. Regels
1. Eurobedrag per regel `bedrag / koers`, HALF_UP op twee decimalen; het totaal is de som van de regels (I2, I5).
2. De betaling die een post afsluit neemt precies het resterende eurobedrag af; er blijft geen restcent.
3. De betaalpost sluit altijd; het deel dat al als herwaardering is genomen wordt vrijgegeven.
   Een **deelbetaling** na een herwaardering wordt in deze versie geweigerd: betaal de post in één
   keer, of maak de herwaardering eerst ongedaan. De rekenkern geeft de volledige herwaardering vrij
   en de deelbetaling is nog niet veilig (K7-06).
4. De btw-aangifte, ICP en de 21-puntencontrole werken uitsluitend in euro (I8, I9).
5. Een herwaardering wordt nooit automatisch geboekt (I6); de rekenkern neemt de nieuwste koerswaarneming op of vóór
   de peildatum en zonder koers is er geen omzetting (geen verzonnen waarde). De gebruiker bevestigt het getoonde
   resultaat.
6. De koersbron is een keuze per waarneming (`ecb` of `handmatig`); een storing van de ECB-bron laat handmatige
   invoer ongemoeid. Er is geen aparte btw-koers: de btw volgt de eurobedragen van de boeking (K7-8).
7. Een valutadocument verwijst naar een vastgelegde koerswaarneming van dezelfde bron en heeft die koers exact
   (K7-9).
8. Het valutabedrag moet de euroboeking verklaren binnen een cent per regel plus een cent voor het afronden van het
   valutabedrag (K7-11); een groter verschil is een fout.
9. Een factuur met valutagegevens wordt alleen via de valutamodule afgelost (K7-10): de gewone betaalroute, de
   uitbetaling en een creditfactuur weigeren haar, en een document op een al betaalde of afgeboekte factuur is geweigerd.
10. Een inkoopfactuur kan valutagegevens krijgen (MERGE-1130-2). Het btw-bedrag in euro op de
    inkoopfactuur is de basis voor de aftrek; de app rekent geen btw uit het valutabedrag. Ontbreekt
    bij een factuur **met btw** een bevestigd btw-bedrag in euro, dan verschijnt *Hulp nodig* en wordt
    het document niet geweigerd. De gewone inkoopbetaalroute weigert een factuur met valutagegevens;
    betalen gaat via de valutamodule.
11. Een deelbetaling die in euro het hele restant of meer afdekt is een fout; de peildatum van een herwaardering ligt
    niet vóór de koersdatum (K7-11).
12. Van een valuta en datum mogen meerdere koerswaarnemingen bestaan (bijvoorbeeld de ECB-koers en een eigen
    verkoopkoers); de kern kiest de nieuwste op datum en volgnummer en het scherm toont ze alle.
13. De koersrekeningen zijn niet te wijzigen zolang een herwaardering op een nog openstaande post staat: de
    vrijgave bij de betaling gebruikt de rekening van dat moment, en een wijziging zou een saldo achterlaten.
14. De koersdatum van een verkoopdocument is de factuurdatum (VALUTA-V1, K7-14): de laatst bekendgemaakte ECB-koers
    op of vóór die dag, zonder dagengrens, of een handmatige koers van die dag met bronvermelding. Een andere
    koersdatum wordt geweigerd.
15. Een betaling in vreemde valuta wordt niet via *Bank — Mutaties* teruggedraaid of ontkoppeld (K7-12); oninbaar
    afboeken en een providerbetaling weigeren een factuur in vreemde valuta (K7-13). Daarvoor is de eigen route
    *Betaling ongedaan maken* (VALUTA-ONGEDAAN-1, regel 16).
16. **Betaling ongedaan maken** (VALUTA-ONGEDAAN-1): de journaalpost van de betaling (bank, debiteuren, koersverschil
    en een eventuele vrijgave van de herwaardering) wordt volledig tegengeboekt op een datum in een open periode, niet
    vóór de betaling (I4); de bankmutatie komt weer open; het register krijgt in `valuta_afletter_tegen` een tegenregel
    met exact de tegengestelde bedragen, afgedwongen door een databasetrigger die ook eist dat de tegenboeking de
    stornering van de oorspronkelijke post is. Daarna staat de factuur in vreemde valuta en in euro exact weer open
    zoals vóór de betaling. Alleen de laatste nog tellende betaling van een factuur kan ongedaan worden gemaakt, en niet
    als op of na de betaaldatum een herwaardering van die factuur is geboekt. De gebruiker geeft een reden en typt het
    bedrag in vreemde valuta over. Het voorstel vraagt *Bank — Mutaties* L en per soort *Verkoop — Facturen* L of
    *Inkoop — Betalingen* L; het ongedaan maken vraagt daarnaast *Debiteurenbeheer* S of *Inkoop — Betalingen* S.
    Elke handeling heeft een auditregel. Niets wordt
    verwijderd: register en tegenregister zijn onwijzigbaar.

## 4. Acceptatiecriteria
A1 omrekening per regel HALF_UP en som; A2 koers buiten 0 < k ≤ 8 decimalen wordt geweigerd; A3 aflettering in
delen telt op tot de post; A4 de betaalpost sluit voor verkoop en inkoop, winst en verlies; A5 herwaardering is
idempotent; A6 de gebruiker bevestigt het berekende resultaat vóór het boeken, met de nieuwste koers op of vóór de
peildatum; A7 rechten: schrijven vraagt per handeling *Boekhouding — Boeken* S, *Verkoop — Facturen* S of
*Inkoop — Facturen* S; een betaling vraagt altijd *Bank — Mutaties* S en *Boekhouding — Boeken* S en per
soort daarnaast *Debiteurenbeheer* S of *Inkoop — Betalingen* S; A8 elke handeling heeft een
auditregel; A9 inkoopposten zijn alleen leesbaar en schrijfbaar met het inkooprecht en bankbedragen van betalingen
alleen met *Bank — Mutaties*; A10 een document zonder vastgelegde koers of met een afwijkende koers wordt geweigerd;
A11 een document op een al betaalde, afgeboekte of gecrediteerde factuur wordt geweigerd; A12 een inkoopfactuur **met btw** zonder
bevestigd btw-bedrag in euro geeft *Hulp nodig* en wordt niet geweigerd; A13 een deelbetaling die het hele restant in euro afdekt wordt geweigerd; A14 een peildatum vóór de
koersdatum wordt geweigerd; A15 een wijziging van de koersrekeningen wordt geweigerd zolang een herwaardering open
staat; A16 een foutmelding van de koersbron bevat geen Engels technisch detail (I10); A17 een koersdatum anders dan
de factuurdatum wordt geweigerd; A18 terugdraaien of ontkoppelen van een valutabetaling via de bank wordt geweigerd
en het register, de debiteuren en het grootboek blijven gelijk; A19 oninbaar afboeken en een providerbetaling van een
factuur in vreemde valuta worden geweigerd; A20 een betaling ongedaan maken herstelt het openstaande bedrag in vreemde
valuta en in euro, de debiteuren en elk grootboeksaldo exact (heen en terug = nul); een verkeerd bevestigd bedrag, een
lege reden, een datum vóór de betaling, een gesloten periode, een latere betaling, een latere herwaardering of
ontbrekend schrijfrecht boekt niets.

## 5. Schermen
*Verkoop → Vreemde valuta*: koersen en rekeningen, documenten, betaling vastleggen, herwaardering, en in de kaart
*Betalingen en koersresultaat* de status per betaling en het bevestigingspaneel *Betaling ongedaan maken* (Stitch
`valuta-02-betaling-ongedaan-licht`). Dezelfde pagina verwerkt verkoop- én inkoopdocumenten en -betalingen; er is
geen apart inkoopscherm.

## 6. Bouwstand
§8 (K7-01) is op 19-11-2026 gebouwd: migratie 411, `valuta_concept`, de kolommen op
`valuta_document`, de app- en desktoproute, het contract, het Stitch-venster
`valuta-03-factuur-in-valuta-licht` en de tests. Zie `VOORTGANG.md` §4.295. De overige K7-punten
staan in `docs/AUDIT-VALUTA-K7-2026-11-18.md`.

## 8. Factuur in vreemde valuta opstellen (K7-01, 19-11-2026)

### 8.1 Doel
Een verkoopfactuur wordt **in de vreemde valuta ingevoerd**, met de oorspronkelijke regels, aantallen,
eenheidsprijzen en btw. De app rekent elke regel om tegen één vastgelegde koers en maakt daarvan een
gewone eurofactuur. De boekhouding, de btw-aangifte en de grootboekposten blijven in euro; het
origineel in vreemde valuta wordt onwijzigbaar bewaard.

### 8.2 Flow
1. Op *Verkoop → Vreemde valuta*, kaart *Documenten*, kiest de gebruiker **Factuur in vreemde valuta**.
2. Een groot modaal venster vraagt de factuurgegevens (relatie, factuurdatum, leverdatum, kenmerk,
   debiteurenrekening, btw-rekening), de valuta en de koers (ECB of handmatig, koersdatum is de
   factuurdatum) en de regels in vreemde valuta.
3. Per regel vult de gebruiker omschrijving, aantal, eenheid, eenheidsprijs in vreemde valuta,
   btw-code, omzetrekening en of het een **levering of dienst** is in. Het venster toont direct de
   omrekening: het bedrag in vreemde valuta, het bedrag in euro en de totalen (grondslag, btw en
   totaal in beide valuta's).
4. **Concept opslaan** bewaart eerst het gewone euroconcept (met de omgerekende regels) en daarna
   de rij `valuta_concept` met de oorspronkelijke regels, de koers en het gewijzigd-stempel van het
   concept. Mislukt het tweede, dan wordt het eerste teruggedraaid. De twee schrijfacties zijn
   echter geen één databasetransactie: een crash precies tussen beide laat een euroconcept zonder
   origineel achter, dat dan als gewoon euroconcept definitief kan worden. Dat is een bekende grens
   (K7-01-opvolg); de kans is klein en de fout wordt niet stilzwijgend gemeld.
5. Het concept verschijnt in de gewone verkoopstroom. **Definitief maken** neemt de oorspronkelijke
   regels in dezelfde transactie over naar `valuta_document` (in de nieuwe kolommen) en verwijdert
   de conceptrij. Het eurototaal moet dan nog exact de omrekening van de oorspronkelijke regels zijn;
   is het concept intussen gewijzigd, dan weigert de app met uitleg en blijft alles staan.
6. Een concept in vreemde valuta wordt in deze slice **niet heropend**. De gewone concepteditor kan
   het euroconcept wijzigen; daarna weigert het definitief maken omdat de koers niet meer bij het
   concept hoort. De gebruiker verwijdert het concept en voert het opnieuw in. Het conceptvenster
   maakt bij elke opslag een nieuw concept; het toont geen bestaand concept.

### 8.3 Regels
1. Per regel: `vreemd bedrag = aantal × eenheidsprijs`, HALF_UP op twee decimalen; `euro = vreemd
   bedrag / koers`, HALF_UP op twee decimalen. Het eurototaal is de som van de afgeronde regels
   (I2), nooit opnieuw afgerond.
2. De eurofactuur houdt het aantal en de eenheidsprijs als `aantal × (prijs / koers)` exact op de
   regel past; anders wordt de regel samengevat tot `1 × eurobedrag`. De oorspronkelijke regel
   blijft altijd in het origineel bewaard.
3. De btw in vreemde valuta is `vreemd bedrag × tarief`, HALF_UP op twee decimalen, per regel
   gesommeerd. De btw in euro volgt de gewone rekenkern uit het eurobedrag en de btw-code (I8).
4. De koersdatum is de factuurdatum (K7-14); een andere datum wordt geweigerd. Zonder koers is er
   geen omrekening en geen concept (G4). Een koers met bron **ECB** moet als ECB-waarneming van
   dezelfde valuta op of vóór de factuurdatum in het koersenregister staan; anders kiest de
   gebruiker *Handmatig* met een bronvermelding.
5. De oorspronkelijke regels, de vreemde btw, de totalen en de bronvermelding van een handmatige
   koers zijn na het definitief maken onwijzigbaar en worden nooit verwijderd (bewaarplicht art. 52
   AWR).
6. Rechten: schrijven vraagt *Verkoop — Facturen* **S**; lezen volgt de gewone conceptrechten. Elke
   handeling heeft een auditregel.
7. Deze slice doet **alleen verkoop**; inkoopdocumenten lopen via `leg_valutadocument_vast`
   (MERGE-1130-2). Een creditnota in vreemde valuta is in §10 gebouwd.

### 8.4 Acceptatiecriteria
A21 de omrekening per regel is HALF_UP en de som van de regels is het totaal (I2).
A22 het origineel bewaart omschrijving, aantal, eenheid, eenheidsprijs, vreemd bedrag, vreemde btw
en het eurobedrag per regel, plus de totalen en de koers met bron en datum.
A23 een concept dat na de koers is gewijzigd, of waarvan de euroregels niet meer kloppen, wordt bij
het definitief maken geweigerd; er is niets vastgelegd.
A24 een ontbrekende of ongeldige koers, een lege regel, een tarief dat niet bij de code hoort of een
negatief bedrag wordt geweigerd met Nederlandse uitleg.
A25 het definitief maken schrijft het origineel in dezelfde transactie als de factuur; een fout laat
geen factuur zonder origineel achter.
A26 het scherm toont de omrekening vóór het opslaan en de gebruiker bevestigt met *Concept opslaan*.
A27 zonder *Verkoop — Facturen* S wordt er niets opgeslagen of omgerekend.
A28 de oorspronkelijke regels zijn na het definitief maken niet te wijzigen of te verwijderen.

### 8.5 Scherm
Groot modaal venster *Factuur in vreemde valuta* op de pagina *Vreemde valuta* (Stitch
`valuta-03-factuur-in-valuta-licht`, prompt `design/prompts/valuta-03-factuur-in-valuta-licht.txt`).
Licht thema, vaste indeling, Nederlandse tekst, bedragen als `USD 1.500,00` en `€ 1.363,64`.

### 8.6 Grenzen
- **Lokaal origineel.** Nieuwe valutaconcepten gaan niet naar de sync-outbox; het origineel staat
  alleen in de lokale SQLite-database. Een definitieve factuur synchroniseert als gewone
  eurofactuur, maar het origineel blijft lokaal. Op een ander apparaat is het origineel dus niet
  zichtbaar. Bewerk een valutaconcept daarom op dezelfde desktop.
- **Geen inkoopconcept in dit venster**; inkoopdocumenten lopen via de bestaande valutamodule
  (`leg_valutadocument_vast`). Een creditnota in vreemde valuta staat in §10.
- **Geen verzonnen koers.** Zonder ECB- of handmatige koers op de factuurdatum stopt de flow.

## 9. Opvolg K7-01: atomair, heropenen en het origineel tonen (19-11-2026)

### 9.1 Atomair opslaan
Het euroconcept en de rij `valuta_concept` worden in **één databasetransactie** geschreven
(`Opslag::bewaar_concept_met_valuta`). Mislukt de valutarij, dan rolt ook het concept terug; er is
geen tweede schrijfactie en geen compensatie meer. Een nieuw valutaconcept gaat niet naar de
sync-outbox (K7-01-F). De gewone concepteditor weigert een concept waarvoor `valuta_concept` bestaat:
zonder die weigering zou hij het origineel loslaten en het concept alsnog synchroniseren.

### 9.2 Heropenen
De kaart *Concepten in vreemde valuta* toont de bewaarde concepten met valuta, koers, datum en het
aantal regels. **Openen** laadt het euroconcept en het origineel en vult hetzelfde venster; opslaan
werkt het bestaande concept bij met het gewijzigd-stempel (optimistische vergrendeling) en vervangt
de valutarij in dezelfde transactie. **Verwijderen** verwijdert concept en origineel samen.

### 9.3 Origineel tonen en afdrukken
Bij een definitieve factuur opent **Origineel** een alleen-lezen venster met de oorspronkelijke
regels, eenheid, prijs, btw-code, vreemd bedrag, eurobedrag, de koers met bron en de totalen.
**Afdrukken** opent een eigen venster met dezelfde gegevens en start de afdruk; het scherm zelf
blijft ongewijzigd. Ontbreekt het origineel (een oude factuur met alleen totalen), dan zegt het
venster dat.

### 9.4 Syncgrens
Een valutaconcept is **lokaal**: de opslag schrijft geen outboxregel en de gewone editor weigert het
concept. Een ander apparaat krijgt het concept dus niet en kan het niet als gewoon euroconcept
definitief maken. Een definitieve factuur synct wel als eurofactuur; het origineel blijft lokaal en
is daar niet zichtbaar. Dat is de bewuste grens van K7-01 (K7-30).

### 9.5 Acceptatiecriteria
A29 het concept en het origineel ontstaan of verdwijnen samen; een fout in de valutarij laat geen
concept achter.
A30 een nieuw valutaconcept staat niet in de sync-outbox en de gewone editor weigert het.
A31 een bewaard concept kan worden heropend, gewijzigd en opnieuw opgeslagen; het conceptnummer
blijft gelijk en het gewijzigd-stempel wordt gebruikt.
A32 verwijderen verwijdert concept en origineel.
A33 het origineel is na het definitief maken leesbaar en toont per regel de oorspronkelijke velden
en de totalen.
A34 afdrukken levert een leesbaar venster met dezelfde regels en totalen; zonder origineel volgt een
duidelijke melding.

### 9.6 Schermen
- `valuta-04-concepten-licht`: de kaart *Concepten in vreemde valuta*.
- `valuta-05-origineel-licht`: het alleen-lezen venster *Origineel in vreemde valuta*.
Beide **ACCEPTED WITH NOTES** in `design/REVIEW.md`; de prompts staan in `design/prompts/`.

## 10. Creditnota in vreemde valuta (K7-6, 20-11-2026)

### 10.1 Doel
Een verkoopfactuur of inkoopfactuur in vreemde valuta kan worden gecrediteerd zonder het
valutaregister open te laten. De creditnota blijft een gewoon eurodocument: de rekenkern berekent de
euroregels en de boeking. Daarnaast legt de app vast welk deel van het **oorspronkelijke
valutadocument** vervalt, in vreemde valuta en in euro, zodat de openstaande stand in beide valuta's
klopt.

### 10.2 Koers
De creditnota gebruikt de **koers van de oorspronkelijke factuur**. De btw over die factuur is tegen
die koers verschuldigd geworden (art. 91 van de btw-richtlijn, uitgewerkt in de bestaande K7-14-regel:
de koers op de factuurdatum). Een nieuwe koers op de creditnotadatum zou de btw-correctie niet gelijk
maken aan de btw die op de oorspronkelijke factuur is geboekt. De app vraagt daarom geen nieuwe koers
en laat de koers en de koersdatum van het origineel zien.

### 10.3 Verkoop
1. **Gedeeltelijke creditnota.** De gebruiker crediteert per regel een aantal of een bedrag, zoals in
   de bestaande creditnota (FO §5.5). Voor een factuur met een bewaard origineel rekent de app het
   vreemde deel per regel uit het oorspronkelijke vreemde bedrag en de vreemde btw, naar rato van het
   gecrediteerde eurobedrag. Bij een volledig gecrediteerde regel neemt zij het originele vreemde
   bedrag en de vreemde btw exact over. Het resultaat gaat als één rij naar `valuta_credit`.
2. **Volledige creditfactuur.** De bestaande volledige creditfactuur neemt de totalen van de
   oorspronkelijke factuur over; het vreemde en eurodeel gaan exact mee naar `valuta_credit`.
3. **Oudere factuur zonder bewaard origineel.** Een gedeeltelijke creditnota wordt geweigerd: zonder
   de oorspronkelijke vreemde regels is het vreemde deel niet betrouwbaar te bepalen. Een volledige
   creditfactuur kan wel, omdat zij alleen de totalen nodig heeft.
4. **Na een herwaardering.** Een creditnota op een post met een geboekte herwaardering wordt
   geweigerd. De herwaardering is onwijzigbaar en heeft geen eigen undo-route; het vrijgeven daarvan
   bij een creditnota is nog niet gebouwd.
5. **Na een betaling.** De bestaande creditnota weigert een (deels) betaalde factuur; dat blijft zo.
   De gebruiker maakt eerst de betaling ongedaan (K7-12).

### 10.4 Inkoop
Een inkoopcreditnota crediteert het hele inkoopdocument (een gedeeltelijke inkoopcreditnota bestaat
nog niet). Heeft het document valutagegevens, dan neemt de creditnota het vreemde en eurototaal exact
over en verlaagt zij het valutaregister met dat totaal. De voorbelasting gaat in het tijdvak van de
creditnota terug, zoals bij elke inkoopcreditnota.

### 10.5 Register en controle
- `valuta_credit` is onwijzigbaar en wordt nooit verwijderd; archief en bewaarplicht gelden.
- De som van alle creditnota's op een document blijft binnen het oorspronkelijke vreemde en
  eurobedrag. De app controleert dat vóór de boeking; de database bewaakt de onwijzigbaarheid.
- De openstaande stand in vreemde valuta is `bedrag_valuta − betalingen − creditnota's`; de
  openstaande eurostand komt uit de gewone openposten, waarin de creditnota al is verwerkt.
- Het totale koersresultaat verandert niet door een creditnota: zij rekent tegen de oorspronkelijke
  koers en levert daarom geen nieuw gerealiseerd verschil op.

### 10.6 Schermen
- **Verkoop:** het bestaande paneel *Gedeeltelijke creditnota* en *Creditfactuur* krijgt bij een
  valutafactuur een blok met de oorspronkelijke valuta, koers, openstand en het al gecrediteerde
  bedrag. Stitch `valuta-06-creditnota-verkoop-licht`, prompt
  `design/prompts/valuta-06-creditnota-verkoop-licht.txt`.
- **Inkoop:** de bestaande kaart *Creditnota op inkoopfactuur* krijgt hetzelfde blok. Stitch
  `valuta-07-creditnota-inkoop-licht`, prompt
  `design/prompts/valuta-07-creditnota-inkoop-licht.txt`.
Beide zijn **ACCEPTED WITH NOTES** in `design/REVIEW.md`.

### 10.7 Acceptatiecriteria
- A35 een gedeeltelijke verkoopcreditnota op een valutafactuur verlaagt het valutaregister met het
  gecrediteerde vreemde deel en de bijbehorende euro; de som van alle creditnota's blijft binnen het
  origineel.
- A36 een volledige verkoopcreditfactuur en een inkoopcreditnota sluiten het valutaregister exact op
  nul en gebruiken de totalen van het origineel.
- A37 een creditnota op een oud document zonder bewaard origineel (gedeeltelijk) of na een
  herwaardering wordt met Nederlandse uitleg geweigerd; er wordt niets geboekt.
- A38 de creditnota vraagt geen nieuwe koers; het scherm toont de oorspronkelijke koers en de stand.
- A39 het valutaregister, de debiteuren/crediteuren en het grootboek blijven in beide valuta's
  sluiten; de creditnota is onwijzigbaar en heeft een auditregel.
- A40 de PDF van een verkoopcreditnota toont het gecrediteerde vreemde bedrag, de oorspronkelijke
  koers en het eurobedrag; zonder valutacredit blijft de PDF ongewijzigd.

### 10.8 Grenzen
- Een **bankrekening in vreemde valuta** kan sinds 20-11-2026 een mutatie in euro boeken
  (§11). Het **saldo herwaarderen** is nog niet gebouwd. Een **open valutamutatie** kan sinds
  23-11-2026 aan een valutafactuur worden gekoppeld; een **kasrekening in vreemde valuta** boekt
  sinds 20-11-2026 (§12). Een betaling in vreemde valuta van een creditnota is eveneens niet
  gebouwd.
- De **PDF** van een verkoopcreditnota toont het gecrediteerde vreemde bedrag en de koers van de
  oorspronkelijke factuur (A40); de inkoopcreditnota heeft nog geen eigen PDF-route.
- Een **gedeeltelijke inkoopcreditnota** bestaat niet; dat is de bestaande inkoopgrens.
- Een creditnota na een **herwaardering** wordt geweigerd; de herwaardering heeft geen undo-route.
- Een valutadocument met een **eurocreditnota van vóór K7-6** kan niet automatisch worden
  gecrediteerd: het register kent die eerdere creditnota niet. De app weigert en vraagt de bestaande
  correctie eerst te controleren; er wordt niets half geboekt.

## 11. Bankrekening in vreemde valuta: bankfase (K7-6, 20-11-2026)

### 11.1 Doel en keuze
Een bankrekening heeft **één valuta** (`bankrekening.valuta`, besluit K7-6-bank). De bankmutaties
hebben dezelfde valuta; de bestaande databasetrigger bewaakt dat. De boekhouding blijft in euro: van
een mutatie in vreemde valuta wordt het eurobedrag geboekt. De rekening wordt in de bestaande
banklijst met haar valuta getoond.

### 11.2 Koers
De app gebruikt de **nieuwste vastgelegde koers op of vóór de boekdatum** van de mutatie. De koers
wordt als `bankmutatie.koers_e8` bewaard (eenheden vreemde valuta per euro) en het eurobedrag als
`bankmutatie.bedrag_euro_e4` (migratie 439, alleen SQLite). Bestaande euro- en oude rijen houden de kolommen leeg;
voor euro geldt het bestaande bedrag.

Ontbreekt bij de import een koers, dan blijven de kolommen leeg. De app vult bij het openen van de
mutatie de nieuwste koers aan en zet haar bij de eerste **geslaagde** boeking eenmalig vast, in
dezelfde transactie als de post. Zo kan de gebruiker eerst het bankafschrift importeren en daarna de
koers vastleggen, en blijft een mislukte boeking de mutatie ongemoeid. Zonder koers wordt niet geboekt:
de mutatie blijft open en de detailkaart zegt dat de koers nog ontbreekt, met een verwijzing naar
*Verkoop → Vreemde valuta*.

### 11.3 Boeken
- De bankboeking gebruikt het eurobedrag voor de bankregel; de kern controleert dat de post in
  balans is en de databasetrigger controleert dat het eurobedrag op de bankgrootboekrekening gelijk
  is aan het vastgelegde eurobedrag.
- De bronbedragen in vreemde valuta blijven op de mutatie staan. De detailkaart toont zowel het
  vreemde bedrag als het eurobedrag en de koers.
- Een **open** mutatie in dezelfde valuta kan sinds 23-11-2026 via de valutabetaling aan een
  valutafactuur worden gekoppeld. De bank boekt daarbij haar eigen eurobedrag; het verschil met de
  boekkoers van de factuur is het gerealiseerde koersverschil. Een al geboekte mutatie wordt
  geweigerd, zodat de bankregel niet dubbel wordt geboekt. Een mutatie in een andere valuta wordt
  met een Nederlandse melding geweigerd; een euro-mutatie blijft de gewone route.
- De AI-boekroute (`ai_uitvoering`) blijft dezelfde grens volgen: geen valutamutatie voor een
  AI-voorstel zonder de valutabetalingsroute.

### 11.4 Grenzen
- **Herwaardering van het banksaldo** is sinds 24-11-2026 gebouwd: alleen op de balansdatum, als
  voorstel en na bevestiging (§13).
- **Geen valutamutatie in een andere valuta dan de factuur.** Een euro-mutatie of een open mutatie
  in dezelfde valuta kan wel.
- **Kas heeft dezelfde eerste basis** sinds 20-11-2026 (§12). Een kasrekening in vreemde valuta
  boekt met de nieuwste koers in euro; het valutasaldo herwaarderen is nog niet gebouwd.
- **Alleen lokaal.** De kolommen en de route staan in SQLite; de cloud-API en de MySQL-repository
  kennen deze bankvaluta niet (K7-30). Een gesynchroniseerde mutatie zonder koers kan lokaal niet
  worden geboekt tot de koers bekend is.
- **Geen nieuwe schermen.** De bestaande banklijst en mutatiedetailkaart krijgen alleen de
  valutaregel en de eerlijke koersmelding; er is geen nieuw visueel patroon.

### 11.5 Acceptatiecriteria
- A41 een bankrekening in vreemde valuta heeft één valuta; een mutatie in een andere valuta wordt
  door de database geweigerd.
- A42 een mutatie in vreemde valuta wordt met de nieuwste koers op of vóór de boekdatum in euro
  geboekt; de koers en het eurobedrag zijn daarna vastgelegd.
- A43 zonder koers wordt niets geboekt; de kaart noemt de ontbrekende koers en de route naar het
  koersscherm.
- A44 een open mutatie in vreemde valuta kan via de valutabetaling aan een valutafactuur in dezelfde
  valuta worden gekoppeld; een al geboekte mutatie of een mutatie in een andere valuta wordt met
  Nederlandse uitleg geweigerd. De gewone factuur-, beginpost- en inkoopkoppeling blijft deze
  mutatie weigeren.
- A45 de bestaande eurobankboeking, de banklijst en de aansluiting blijven ongewijzigd.

## 12. Kasrekening in vreemde valuta (K7-6, 20-11-2026)

### 12.1 Doel en keuze
Een kasrekening heeft **één valuta**, net als een bankrekening. De eerste boeking op de rekening
legt de valuta vast in `kas_valuta`; een latere boeking in een andere valuta wordt geweigerd. Een
bestaande kasrekening met euroboekingen kan niet later een valutarekening worden: daarvoor is een
nieuwe kasrekening nodig. De boekhouding blijft in euro.

### 12.2 Koers en register
Het bedrag dat de gebruiker invoert is in de valuta van de kasrekening. De app gebruikt de
**nieuwste vastgelegde koers op of vóór de boekdatum** en boekt het eurobedrag. De oorspronkelijke
bedragen staan in `kas_valuta_mutatie` (migratie 440, alleen SQLite): valuta, bedrag in valuta,
koers en eurobedrag, gekoppeld aan de journaalpost. Zonder koers wordt niets geboekt en noemt de
melding de ontbrekende koers en het koersscherm.

### 12.3 Scherm
De bestaande pagina *Kas* krijgt een keuze voor de valuta van de kasrekening en toont bij een
vreemde boeking het eurobedrag dat de kern heeft berekend. De keuze is een uitbreiding van het
bestaande kasformulier; er is geen nieuw scherm.

### 12.4 Grenzen
- **Herwaardering van het kasvaluta-saldo** is sinds 24-11-2026 gebouwd volgens dezelfde lijn als bij
  de bank: alleen op de balansdatum en na bevestiging (§13).
- **De kassa (balieverkoop) blijft euro.** De afzonderlijke kassa-instelling en dagafslag zijn niet
  op dit kasregister aangesloten.
- **Alleen lokaal.** De tabellen en de route staan in SQLite; de cloud/MySQL-route kent dit niet
  (K7-30).
- **Geen omzetting van oude kasboekingen.** Een rekening met historie wordt niet stilzwijgend een
  valutarekening.

### 12.5 Acceptatiecriteria
- A46 een kasrekening heeft één valuta; een tweede valuta wordt met Nederlandse uitleg geweigerd.
- A47 een vreemde kasboeking wordt met de nieuwste koers op of vóór de boekdatum in euro geboekt;
  het valutabedrag, de koers en het eurobedrag staan in `kas_valuta_mutatie`.
- A48 zonder koers wordt niets geboekt; de melding verwijst naar *Verkoop → Vreemde valuta*.
- A49 een bestaande eurokasrekening kan niet later een valutarekening worden.
- A50 de bestaande eurokasboeking en het kassaldo blijven ongewijzigd.

## 13. Saldoherwaardering van bank en kas (K7-6, 24-11-2026)

### 13.1 Doel en route
Het saldo van een bank- of kasrekening in vreemde valuta wordt op een balansdatum tegen de nieuwste
koers op of vóór die datum gewaardeerd. De app toont eerst een **voorstel** met het vreemde saldo, het
geboekte eurosaldo, de koers en het resultaat. Er wordt pas geboekt nadat de gebruiker het getoonde
resultaat bevestigt; er is geen automatische herwaardering en geen herwaardering zonder koers.

De route staat op *Verkoop → Vreemde valuta* in de kaart **Bank- en kasrekeningen in vreemde valuta**.
Zij gebruikt de bestaande kaart- en tabelpatronen; er is geen nieuw scherm. Een bankrekening wordt
alleen getoond als de gebruiker *Bank — Rekeningen* **L** heeft. Voorstellen en boeken vragen
*Boekhouding — Boeken* **S**; de kasroute volgt dezelfde grens als de kaspagina.

### 13.2 Berekening en boeking
- Het vreemde saldo van een bankrekening is de som van de **geboekte** bankmutaties (status
  `afgeletterd`) met boekdatum op of vóór de peildatum, met de richting van de mutatie. Een
  geïmporteerde maar nog niet geboekte mutatie telt niet mee, want zij staat niet in het grootboek.
- Het vreemde saldo van een kasrekening komt uit `kas_valuta_mutatie`, met de richting van de
  kasregel in de journaalpost, eveneens alleen posten op of vóór de peildatum. Het eurosaldo is het
  saldo van de gekoppelde grootboekrekening op die datum.
- De waarde is `vreemd saldo / slotkoers`, met twee decimalen en HALF_UP. Het resultaat is die waarde
  min het eurosaldo; een positief resultaat is winst.
- De app controleert dat het eurosaldo gelijk is aan de som van de geboekte vreemde mutaties plus
  eerdere saldoherwaarderingen. Wijkt het af (bijvoorbeeld een niet-geboekt openingssaldo of een
  handmatige post op dezelfde grootboekrekening), dan toont zij geen boekknop en vraagt zij eerst de
  ontbrekende post te boeken. Zo wordt een niet-onderbouwd saldo niet als koersverschil geboekt.
- Bij winst wordt de bank- of kasrekening gedebiteerd en de bestaande koerswinstrekening
  gecrediteerd. Bij verlies is het omgekeerd. De peildatum is de boekdatum; een gesloten periode
  wordt door het grootboek geweigerd. De rekeningen komen uit de bestaande valutainstelling; zij
  moeten bestaan en verschillen van de bank- of kasrekening.
- De journaalpost, de registerregel en de auditregel worden in één transactie bewaard. De
  registerregel staat in `valuta_balans_herwaardering` (migratie 497, alleen SQLite) met haar eigen
  volgnummer en is onwijzigbaar en niet verwijderbaar. Per administratie, soort, rekening en
  peildatum is er hoogstens één herwaardering; een tweede poging wordt met een Nederlandse melding
  geweigerd.

### 13.3 Grenzen en eerlijke meldingen
- **Alleen geboekte mutaties.** Een bankafschrift met een openingssaldo dat niet als geboekte mutatie
  in het grootboek staat, is niet als vreemd saldo beschikbaar. De app verzint geen openingssaldo;
  de gebruiker boekt eerst de ontbrekende mutaties of gebruikt de bestaande beginpost.
- **Alleen lokale administraties.** De tabel en de route staan in SQLite; de cloud-API en MySQL
  kennen deze saldoherwaardering niet (K7-30).
- **Privérekeningen blijven verborgen.** De banklijst voor deze kaart vraagt hetzelfde `Bankzicht`
  als de bankmodule; een auditor zonder privézicht krijgt een privérekening niet te zien en kan haar
  ook niet via een direct verzoek herwaarderen.
- **Geen automatische herwaardering en geen herwaardering zonder koers.** Ontbreekt de koers, dan
  toont de kaart een melding en is er geen boekknop. Een resultaat van nul levert ook geen boeking.
- **Geen deelherwaardering per valuta binnen één rekening.** Een rekening heeft één valuta; de
  herwaardering geldt altijd haar hele saldo.
- **Geen terugdatering.** Een nieuwe peildatum moet na de laatste geboekte saldoherwaardering van
  dezelfde rekening liggen; een eerdere of gelijke datum wordt geweigerd. Een latere peildatum is een
  nieuwe rij; de oude rij blijft staan.

### 13.4 Acceptatiecriteria
- A51 de kaart toont een voorstel met vreemd saldo, eurosaldo, koers en resultaat; zonder koers is er
  geen boekknop en noemt de melding de ontbrekende koers.
- A52 boeken vraagt hetzelfde resultaat als het voorstel; een afwijkend bevestigd resultaat wordt
  geweigerd zonder iets te boeken.
- A53 een winst debiteert de bank- of kasrekening en crediteert de koerswinstrekening; een verlies
  doet het omgekeerde; de peildatum is de boekdatum.
- A54 de registerregel, de journaalpost en de auditregel zijn in één transactie vastgelegd; de
  registerregel is onwijzigbaar en niet verwijderbaar.
- A55 dezelfde rekening en peildatum kunnen niet twee keer worden herwaardeerd; de tweede poging
  wordt met Nederlandse uitleg geweigerd.
- A56 de bestaande eurobank- en eurokasboeking, de banklijst en het kassaldo blijven ongewijzigd.
- A57 wijkt het grootboeksaldo af van de geboekte valutamutaties plus eerdere herwaarderingen, dan
  is er geen boekknop en vraagt de melding eerst de ontbrekende post te boeken.
- A58 een privébankrekening blijft voor een lezer zonder privézicht verborgen; een nieuwe peildatum
  vóór of op de laatste saldoherwaardering van dezelfde rekening wordt met Nederlandse uitleg
  geweigerd.

## 7. Bewuste grenzen

- **MySQL en de valutacode:** de app normaliseert elke code naar hoofdletters (`Valutacode::nieuw`). De MySQL-kolom
  vergelijkt zonder hoofdlettergevoeligheid, SQLite niet; een directe SQL-schrijver moet daarom zelf hoofdletters
  gebruiken. De CHECK in beide dialecten laat de app nooit een kleine letter vastleggen.
- **Geen foreign keys** naar `factuur`, `inkoopfactuur` of `bankmutatie`: een valutadocument en een aflettering
  verwijzen met het nummer of de id, zoals elders in het schema. De app bewaakt de integriteit; een handmatige
  schrijver kan een rij aan een niet-bestaand document hangen.
- **Rekening voor het koersverschil in het mkb-schema (VALUTA-V3, besluit operator 25-11-2026, `docs/BESLUITEN.md`
  §387):** `7640` *Valutawinst/-verlies betaalstromen* (`data/grootboekschema/grootboekschema-mkb-uitbreiding.csv`,
  categorie `valuta`). `8996` *Valutaresultaat op geconsolideerde posten* (categorie `consolidatie`) is een ander
  begrip en geen standaard voor het koersverschil van een betaling. Dit vervangt het mkb-deel van VALUTA-V2; het
  zzp-schema blijft `8300` (koersverlies) en `4903` (koerswinst). De rekeningen blijven per administratie instelbaar
  (K7-4); de code kent geen vaste standaard, dus een bestaande instelling wordt niet gewijzigd. Status `te-valideren`
  tot de RGS-controle.
- **Geen eigen herwaarderingsrekening in de seed:** het zzp- en mkb-schema hebben geen rekening met een eigen
  RGS-code voor nog niet gerealiseerde koersverschillen. De administratie kiest daarom zelf een balansrekening
  (regel 13); een eigen seed-regel zou zonder bron een verzonnen RGS-koppeling zijn (I3, D8).
