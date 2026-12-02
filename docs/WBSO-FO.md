# S&O-administratie voor de WBSO (F20-17)

**Status:** fase 1 (ontwerp, rekenkern en migratieontwerp) `GESCHREVEN` op 20-11-2026; fase 2 (migratie 452, opslag,
use-cases, Tauri-commando's, contracten en de pagina) gebouwd op 21-11-2026, zie §16 voor wat is uitgevoerd en wat niet is
gecontroleerd. Dit ontwerp werkt feature F20-17 uit de lijst van besluit FEAT20-1 uit.

## 1. Doel en afbakening

Een onderneming met een S&O-verklaring houdt in de app haar **S&O-administratie** bij: welke
persoon op welke dag hoeveel uur aan welk S&O-project werkte, welke kosten en uitgaven bij een
project horen, en hoe de realisatie zich verhoudt tot wat in de verklaring is toegekend. Aan het
eind van het jaar staan de totalen klaar die de gebruiker voor de mededeling van de realisatie
nodig heeft.

De app ondersteunt:

* **S&O-verklaringen** als invoer van de beschikking: kenmerk, periode, toegekende uren en — bij
  werkelijke kosten en uitgaven — de toegekende kosten en uitgaven, met de projecten die de
  verklaring noemt;
* **S&O-projecten**: projectnummer van de aanvraag, titel en periode, naar keuze gekoppeld aan een
  bestaand project uit *Projecten*;
* **uren** per persoon, per dag en per project, met een maandafsluiting waarna een regel niet meer
  verandert en een verbetering een correctieregel is;
* **kosten en uitgaven** per project met een verplichte verwijzing naar een inkoopfactuur of een
  boeking;
* **overzichten**: gerealiseerde uren per project, persoon en maand; realisatie tegenover
  toekenning per verklaring en per kalenderjaar; en de totalen voor de mededeling.

**De app dient niets in en berekent geen belastingvoordeel.** Zij kent geen tarief, geen
schijfgrens, geen forfaitair bedrag, geen S&O-uurloon en geen bedrag van de S&O-aftrek, en doet geen
uitspraak over de vraag of werkzaamheden S&O zijn. De mededeling doet de gebruiker zelf in het
portaal van RVO (I7).

**Buiten deze versie:** de projectadministratie zelf (documenten over aard, inhoud en voortgang; de
app bewaart alleen een korte omschrijving per urenregel), de aansluiting met de verlof- en
ziekteregistratie, de verzamelloonstaat, de bsn-melding, de berekening van het deel van een uitgave
van € 1 miljoen of meer dat per jaar meetelt, een fiscale eenheid of een gezamenlijk project, een
export in het formaat van de RVO-urenstaat of het invoermodel, en een memoriaalconcept.

## 2. Onderzoek naar wat al bestaat (G2)

Gezocht op 20-11-2026 op `wbso`, `S&O`, `speur`, `uren`, `project_uur` en `urenregistratie` in
`crates`, `apps`, `migrations`, `data` en `docs`.

| Gevonden | Wat het is | Gevolg voor dit ontwerp |
|---|---|---|
| `urenregistratie` (migratie 172, `boekhoud_core::uren`) | Uren van de ondernemer voor het urencriterium, in minuten, zonder project en zonder medewerker; een regel mag worden gewijzigd en verwijderd | Geen S&O-urenstaat: er is geen project en geen onwijzigbaarheid. Wel herkomst voor de uren van een zelfstandige (§5.4). De kern hergebruikt `uren::MAX_MINUTEN_PER_DAG`; fase 2 hergebruikt `uren::minuten_uit_uren` en `uren::uren_tekst` |
| `project`, `project_uur`, `project_kosten` (migratie 237, `boekhoud-bedrijfsvoering::projecten`) | Klantprojecten met uren (in e4), goedkeuring en facturatie; `project_uur` heeft **geen medewerker** en is wijzigbaar tot de uren zijn gefactureerd | Geen S&O-urenstaat (WBSO-2). Een S&O-project kan aan een `project` worden gekoppeld en een projecturenregel kan worden overgenomen |
| `medewerker` (migratie 080) | Medewerkers van de salarisadministratie | De persoon van een urenregel; `resource_inschatting` (408) verwijst er al zo naar |
| `inkoopfactuur` (007), `journaalpost` (001) | Inkoopfacturen en boekingen | De verwijzing van een kostenregel |
| `winst-parameters.csv`: `sno_aftrek` 2020–2024, enum `SnoAftrek`, `SnoMinUren` in `winstparameters.rs` | Parameters voor het winstoverzicht van de ondernemer | Niet gebruikt: deze feature rekent niet met de S&O-aftrek |
| `boekhoud-loon`: `VrlAVSO` in de aangifte-invoer | Het veld *afdrachtvermindering S&O* in de loonaangifte, als invoer | Niet gekoppeld: de app berekent de vermindering niet en vult het veld niet (open punt 9) |
| Een bestaande WBSO- of S&O-administratie | Niet gevonden. Niet vinden is geen bewijs van afwezigheid; `VOORTGANG.md` noemt F20-17 als `ONTWERP` | Nieuwe tabellen `wbso_*` |

## 3. Bronnen en fiscale waarden (FEAT20-3)

Eén bron is gelezen: **Handleiding WBSO 2027**, Rijksdienst voor Ondernemend Nederland, pdf
aangemaakt op 02-11-2026, <https://www.rvo.nl/sites/default/files/2026-11/Handleiding_WBSO_2027_v1.pdf>
(gelezen op 20-11-2026). Zij geldt voor het **kalenderjaar 2027**. De handleiding zegt zelf dat de
voorwaarden en parameters pas definitief zijn na goedkeuring door de Eerste Kamer. Voor **2026 en
eerdere jaren is geen bron gelezen**; alles hieronder is voor die jaren `ONBEKEND`. De wettekst
(Wet vermindering afdracht loonbelasting en premie voor de volksverzekeringen, het S&O-besluit en de
S&O-regeling) is **niet** gelezen; de zekerheid is daarom nergens hoger dan *letterlijk in de
handleiding van RVO*.

| Onderwerp | Wat de bron zegt (2027) | Plaats | Gebruik in de app |
|---|---|---|---|
| Drie administraties | Projectadministratie, urenadministratie en (bij werkelijke kosten en uitgaven) een kosten/uitgaven-administratie, die op elkaar aansluiten | §4.1 | Uren en kosten in de app; de projectadministratie niet (§1) |
| Uren | Per persoon, per project en per dag | §4.3 | Sleutel van de urenregel (§5.4) |
| Termijn uren | De urenadministratie steeds binnen 10 werkdagen bijwerken | §4.3 | **Geen vaste waarde in de code.** Instelling zonder standaard; het scherm noemt de bron als hulp (WBSO-7) |
| Termijn projectadministratie | Binnen 2 maanden na afloop van elk kalenderkwartaal bijwerken | §4.2 | Niet gebruikt (projectadministratie valt buiten deze versie) |
| Bewaren | De S&O-administratie 7 jaar bewaren | §4.1 | Niets met S&O-gegevens wordt verwijderd na afsluiting of gebruik; de bestaande archiefregels gelden |
| Wie houdt wat bij | Project- en urenadministratie: inhoudingsplichtigen en belastingplichtigen. Kosten/uitgaven: alleen inhoudingsplichtigen die voor werkelijke kosten/uitgaven kozen | §4.1 | Controle op soort aanvrager en kostenwijze van een verklaring (§6) |
| Kosten en uitgaven | Per project; alleen wat vooraf per project is aangevraagd en toegekend; uitsluitend dienstbaar en direct toerekenbaar, zo nodig met een vastgelegde berekening; op het moment van de mededeling betaald | §4.4 | Verplichte verwijzing, toegerekend deel met berekening, betaaldatum (§5.6, §6) |
| Kosten ingezet, uitgaven in gebruik genomen | Tel alleen kosten mee die al zijn ingezet en uitgaven die al in gebruik zijn genomen | Bijlage D, stap 2 | Datum *ingezet of in gebruik genomen* per regel (§5.6) |
| Mededeling | Na afloop van het kalenderjaar: de gerealiseerde uren en, bij werkelijke kosten/uitgaven, de totaalbedragen van de kosten en van de uitgaven; één mededeling, ook bij meerdere verklaringen | §6.1, §6.2, bijlage D | De drie totalen van §7.3 |
| Termijn mededeling | Binnen 3 maanden na afloop van het kalenderjaar, dus uiterlijk 31 maart; andere termijnen bij een verklaring die na afloop van het jaar is afgegeven, bij beëindiging van de onderneming en bij het einde van de inhoudingsplicht | §6.2 | **Niet in de app**: geen datum, geen herinnering (WBSO-8) |
| Zelfstandige | Een belastingplichtige die minder dan 500 S&O-uren maakte, moet een mededeling doen | §6.3 | **Niet in de app**: geen drempel, geen signaal (WBSO-8) |
| Schuiven | Toegekende uren en bedragen mogen binnen hetzelfde kalenderjaar schuiven tussen goedgekeurde projecten, ook tussen verklaringen; uren met uren en euro's met euro's | §6.2.1, §6.3.1 | Het jaartotaal staat naast de som van de toekenningen; per verklaring is een uitsplitsing en geen grens (§7.2) |
| Welke uren tellen | Onder meer: projecten die zijn toegekend en uren die na de start van de periode in de verklaring zijn verricht | Bijlage D, stap 1 | De dekkingsregel van §7.2, met de grens die daar staat |
| Uitgaven van € 1 miljoen of meer | Hoogstens 20% van de aanschafwaarde per jaar, hoogstens 5 keer | Bijlage D, stap 2 | Niet gebouwd; de gebruiker voert zelf het bedrag van het jaar in (§1) |

`ONBEKEND` en daarom niet in de app (geen bron gelezen of niet in de bron gevonden):

* of de uren in de mededeling op hele uren worden opgegeven en hoe dan wordt afgerond — de app toont
  uren en minuten exact en rondt niet af;
* of kosten en uitgaven inclusief of exclusief btw worden opgegeven — de gebruiker voert het bedrag
  in zoals hij het moet opgeven;
* de regels voor 2026 en eerder;
* of een uur op een toegekend project telt als het is gemaakt **na** het einde van de periode van
  de verklaring die het project noemt en in geen andere verklaring valt (zie §7.2).

## 4. Begrippen

| Begrip | Betekenis in de app |
|---|---|
| S&O-verklaring | De beschikking van RVO, door de gebruiker overgenomen |
| Soort aanvrager | *Inhoudingsplichtige* (personeel verricht S&O) of *belastingplichtige* (een zelfstandige verricht zelf S&O) |
| Kostenwijze | *Forfait*, *werkelijke kosten en uitgaven* of *niet van toepassing* (zelfstandige); zoals op de beschikking |
| S&O-project | Een project uit de aanvraag, met het projectnummer van de aanvraag |
| Urenregel | Uren van één persoon op één dag voor één S&O-project |
| Correctieregel | Een nieuwe regel die een afgesloten maand verbetert, met een reden |
| Maandafsluiting | De handeling waarmee de gebruiker de uren van een maand vastzet |
| Kosten, uitgaven | De twee soorten van de kosten/uitgaven-administratie; de gebruiker kiest de soort per regel |
| Buiten een verklaring | Uren of bedragen in het jaar die door geen verklaring worden gedekt |
| Peildatum | De datum waarop het overzicht beoordeelt of een bedrag is betaald en in gebruik is |

## 5. Gegevensmodel

Zeven nieuwe tabellen (SQLite en MySQL, migratie **452**; in het ontwerp van fase 1 nog 436), elk met `administratie_id` in de
primaire sleutel (tenantsleutel; de administratie hoort bij één werkomgeving). Uren in minuten,
bedragen in e4 met hooguit twee decimalen, datums als ISO-datum.

### 5.1 `wbso_instelling`

| Kolom | Betekenis |
|---|---|
| `administratie_id` | Sleutel |
| `termijn_werkdagen` | Termijn voor het signaal *laat vastgelegd*, 1–60, of leeg (geen signaal). **Geen standaard** |
| `gewijzigd_utc` | Laatste wijziging |

### 5.2 `wbso_verklaring` en `wbso_verklaring_project`

| Kolom | Betekenis |
|---|---|
| `verklaring_id` | Volgnummer binnen de administratie, aaneengesloten |
| `kenmerk` | Kenmerk van de beschikking, 1–60 tekens |
| `soort_aanvrager` | `inhoudingsplichtige` of `belastingplichtige` |
| `kostenwijze` | `forfait`, `werkelijk` of `geen` |
| `van_datum`, `tot_datum` | Periode; binnen één kalenderjaar |
| `afgiftedatum` | Datum van de beschikking, optioneel |
| `toegekend_minuten` | Toegekende S&O-uren |
| `toegekend_kosten_e4`, `toegekend_uitgaven_e4` | Alleen bij `werkelijk`; minstens één van beide |
| `vervangt_verklaring_id` | De eerdere invoer die deze vervangt, optioneel |
| `notitie` | Vrije notitie, hooguit 500 tekens |
| `vervallen` | 0 of 1; eenmalig van 0 naar 1 |
| `aangemaakt_utc` | Wanneer vastgelegd |

`wbso_verklaring_project` koppelt een verklaring aan de S&O-projecten die zij noemt, met een
optioneel aantal toegekende minuten per project (ter informatie; de kern rekent er niet mee).

Een verklaring is **onwijzigbaar** (patroon van `lease`, migratie 401): alleen `vervallen` gaat één
keer van 0 naar 1. Een vergissing of een correctie-S&O-verklaring is een nieuwe invoer die naar de
oude verwijst. Een koppeling wordt niet gewijzigd of verwijderd en niet meer toegevoegd aan een
vervallen verklaring. Niets wordt verwijderd.

### 5.3 `wbso_project`

| Kolom | Betekenis |
|---|---|
| `sno_project_id` | Volgnummer, aaneengesloten |
| `projectnummer` | Projectnummer van de aanvraag, uniek per administratie (hoofdletterongevoelig) |
| `titel` | Titel, 1–200 tekens |
| `van_datum`, `tot_datum` | Periode; de einddatum mag leeg zijn |
| `project_id` | Optionele koppeling met een bestaand `project` |
| `status` | `open` of `afgesloten` |

Titel, periode, koppeling en status zijn wijzigbaar. De periode kan niet zo worden gewijzigd dat
bestaande uren of kosten erbuiten vallen. Een project met uren, kosten of een verklaring wordt niet
verwijderd.

### 5.4 `wbso_uur`

| Kolom | Betekenis |
|---|---|
| `uur_id` | Volgnummer, aaneengesloten |
| `sno_project_id` | Het S&O-project |
| `medewerker_id` | De medewerker; leeg voor de ondernemer zelf |
| `datum` | De gewerkte dag |
| `minuten` | 1 t/m 1440 bij een gewone regel; −1440 t/m 1440 en niet nul bij een correctie |
| `soort` | `regel` of `correctie` |
| `corrigeert_uur_id` | De regel die een correctie verbetert; verplicht bij een correctie naar beneden |
| `omschrijving` | Korte omschrijving van de werkzaamheden, hooguit 500 tekens |
| `reden` | Reden van de correctie, verplicht bij een correctie |
| `bron_project_id`, `bron_uur_nr` | Herkomst: de projecturenregel waaruit de regel is overgenomen |
| `bron_uren_id` | Herkomst: de regel uit de urenregistratie van de ondernemer |
| `vastgelegd_door`, `vastgelegd_utc`, `gewijzigd_utc` | Wie en wanneer |

Een bronregel kan één keer worden overgenomen (unieke index). De herkomst is **geen** foreign key:
de bestaande urenstaten blijven wijzigbaar zoals zij zijn, en de app toont in het overzicht dat de
bron is gewijzigd of verdwenen (WBSO-2).

### 5.5 `wbso_maandafsluiting`

Sleutel (`administratie_id`, `jaar`, `maand`), met `totaal_minuten`, `aantal_regels`,
`afgesloten_door` en `afgesloten_utc`. De database rekent bij het invoegen na dat het totaal en het
aantal kloppen met de urenregels van die maand en dat de maand voorbij is. Een afsluiting wordt niet
gewijzigd en niet verwijderd; er is geen heropenen (WBSO-4).

### 5.6 `wbso_kosten`

| Kolom | Betekenis |
|---|---|
| `kosten_id` | Volgnummer, aaneengesloten |
| `sno_project_id` | Het S&O-project |
| `soort` | `kosten` of `uitgaven` |
| `datum` | Datum van de kosten of uitgaven |
| `omschrijving` | 1–500 tekens |
| `bronbedrag_e4` | Het bedrag volgens het brondocument |
| `bedrag_e4` | Het deel dat aan het S&O-project is toegerekend; hooguit het bronbedrag |
| `berekening` | Hoe het deel is berekend; verplicht als het kleiner is dan het bronbedrag |
| `inkoopfactuur_id` of `boeking_id` | Precies één verwijzing, met foreign key |
| `betaald_op` | Betaaldatum; wordt één keer ingevuld |
| `in_gebruik_op` | Datum waarop de kosten zijn ingezet of de uitgaven in gebruik zijn genomen; één keer |
| `vervallen` | 0 of 1; eenmalig van 0 naar 1 |

Een kostenregel is onwijzigbaar op drie eenmalige stappen na: de betaaldatum invullen, de datum van
ingebruikname invullen en vervallen verklaren. Niets wordt verwijderd.

### 5.7 Archief

Na archiveren van de administratie is alles alleen-lezen: elke invoeging, wijziging of verwijdering
die anders nog mogelijk was, wordt geweigerd met de bestaande archiefmelding.

## 6. Rekenregels en validaties

De regels staan in `boekhoud_core::wbso` (zuiver, zonder opslag) en worden door de database
herhaald waar een trigger dat kan. Alle meldingen zijn Nederlands.

**Verklaring** (`beoordeel_verklaring`)

| Geval | Melding |
|---|---|
| Begindatum na einddatum | De begindatum moet op of voor de einddatum liggen. |
| Periode over de jaargrens | Een S&O-verklaring geldt voor één kalenderjaar; de periode loopt over de jaargrens. |
| Toegekende uren nul of negatief | Vul de toegekende S&O-uren van de verklaring in; het aantal moet groter dan nul zijn. |
| Forfait of werkelijk bij een zelfstandige, of *niet van toepassing* bij personeel | De keuze voor forfait of werkelijke kosten en uitgaven hoort alleen bij een verklaring voor personeel (inhoudingsplichtige). |
| Bedragen zonder *werkelijk*, *werkelijk* zonder bedrag, negatief of meer dan twee decimalen | Toegekende kosten en uitgaven vult u alleen in bij werkelijke kosten en uitgaven: minstens één van beide, niet negatief en met hooguit twee decimalen. |

**Urenregel** (`beoordeel_uurregel`, `mag_wijzigen`)

| Geval | Melding |
|---|---|
| Datum in de toekomst | De datum ligt in de toekomst. Uren en kosten legt u vast nadat ze zijn gemaakt. |
| Buiten de periode van het project | De datum valt buiten de periode van het S&O-project. |
| Project afgesloten | Het S&O-project is afgesloten; er worden geen uren of kosten meer op vastgelegd. |
| Gewone regel buiten 1 minuut t/m 24 uur | Het aantal uren moet groter dan nul zijn en hoogstens 24 uur per regel. |
| Dagsaldo van de persoon boven 24 uur (alle S&O-projecten samen) | Op deze dag staan voor deze persoon al uren; samen zou u meer dan 24 uur vastleggen. |
| Gewone regel in een afgesloten maand, of wijzigen of verwijderen daarvan | De maand *mm-jjjj* is afgesloten. Afgesloten uren veranderen niet meer; leg een correctie vast als nieuwe regel. |
| Correctie in een open maand | Deze maand is nog open: wijzig of verwijder de regel zelf. Een correctie is er voor een afgesloten maand. |
| Correctie zonder reden | Geef bij een correctie de reden op. |
| Correctie van nul of van meer dan 24 uur | Een correctie is niet nul en hoogstens 24 uur, naar boven of naar beneden. |
| Correctie naar beneden zonder regel, of bij een regel van een ander project, een andere persoon, een andere dag of bij een correctie | Een correctie naar beneden hoort bij een bestaande urenregel van dezelfde persoon, dezelfde dag en hetzelfde S&O-project. |
| Saldo van de regel of van de dag wordt negatief | De correctie is groter dan de uren die er staan; het saldo zou negatief worden. |
| Een correctieregel wijzigen of verwijderen | Een correctieregel verandert niet meer. Leg een nieuwe correctie vast. |
| Tekst te lang of met een stuurteken | Een tekst is te lang of bevat een ongeldig teken. |

Vergeten uren in een afgesloten maand zijn een correctie naar boven zonder verwijzing. Uren worden
ingevoerd als decimaal aantal uren (bijvoorbeeld `7,5`) en exact naar minuten omgezet met de
bestaande `uren::minuten_uit_uren`; wat niet op een hele minuut uitkomt, wordt geweigerd en niet
afgerond. De weergave is `u:mm` (`uren::uren_tekst`); die functie is voor een negatief saldo niet
bedoeld, dus een correctie naar beneden toont fase 2 als minteken met de absolute waarde.

**Maandafsluiting** (`beoordeel_afsluiting`, `maandtotaal`)

| Geval | Melding |
|---|---|
| Al afgesloten | Deze maand is al afgesloten. |
| Maand nog niet voorbij | Een maand kan pas worden afgesloten als zij voorbij is. |
| Maand bestaat niet | De maand bestaat niet. |

Maanden hoeven niet op volgorde te worden afgesloten. Een maand zonder uren kan worden afgesloten.

**Laat vastgelegd** (`werkdagen_tussen`, `laat_vastgelegd`). Het signaal verschijnt als het aantal
werkdagen tussen de gewerkte dag en het vastleggen boven de ingestelde termijn ligt. Werkdagen zijn
maandag tot en met vrijdag; **feestdagen kent de app niet** en telt zij als werkdag, zodat het
aantal nooit te laag is en het signaal hoogstens te vroeg komt. Zonder ingestelde termijn is er geen
signaal. Het signaal is een waarschuwing en blokkeert niets.

**Overnemen uit projecturen** (`minuten_uit_uren_e4`). Projecturen staan in tienduizendsten van een
uur. Komen zij niet op een hele minuut uit, of vallen zij buiten 1 minuut t/m 24 uur, dan: *De
projecturen komen niet op een hele minuut uit en kunnen niet worden overgenomen.*

**Kostenregel** (`beoordeel_kostenregel`)

| Geval | Melding |
|---|---|
| Bedrag nul, negatief of meer dan twee decimalen | Het bedrag moet groter dan nul zijn en hooguit twee decimalen hebben. |
| Toegerekend deel groter dan het bronbedrag | Het deel dat u aan het S&O-project toerekent, is groter dan het bedrag van het brondocument. |
| Deel kleiner dan het bronbedrag zonder berekening | U rekent een deel van het bedrag toe. Leg vast hoe u dat deel heeft berekend. |
| Geen verwijzing | Kies de boeking of de inkoopfactuur waar deze kosten of uitgaven bij horen. |
| Datum, betaaldatum of ingebruikname in de toekomst | De datum ligt in de toekomst. Uren en kosten legt u vast nadat ze zijn gemaakt. |
| Buiten de projectperiode of project afgesloten | Als bij de urenregel. |

De app rekent geen bedrag uit: het toegerekende deel is invoer van de gebruiker (I5). Er wordt
alleen opgeteld; er is geen afronding (I2).

## 7. Overzichten

### 7.1 Uren per project, persoon en maand

`uren_per_project_medewerker_maand`: het saldo van alle regels en correcties, gesorteerd op project,
persoon en maand. De pagina toont daaruit ook de sommen per project, per persoon en per maand.

### 7.2 Realisatie tegenover toekenning

`jaaroverzicht(jaar, verklaringen, uren, kosten, peildatum)`:

* Alleen niet-vervallen verklaringen van het jaar tellen, op begindatum en daarna op nummer.
* Een urenregel telt bij de **eerste** verklaring waarvan de periode de dag bevat en die het
  project noemt. Zo telt een uur bij overlappende verklaringen één keer.
* Een urenregel die door geen verklaring wordt gedekt, staat apart als **buiten een verklaring** en
  telt niet mee in het gerealiseerde totaal.
* Het jaartotaal *gerealiseerd* staat naast de som van de toekenningen van het jaar. Omdat binnen
  het kalenderjaar mag worden geschoven (§3), is het jaartotaal de vergelijking die ertoe doet; de
  regel per verklaring is een uitsplitsing. De app meldt een overschrijding per verklaring daarom
  als gegeven en niet als fout.
* Kosten en uitgaven tellen alleen bij een verklaring met kostenwijze *werkelijk* die het project
  noemt en waarvan de periode de datum bevat. Binnen zo'n verklaring: niet betaald op de peildatum
  → *nog niet betaald*; betaald maar niet ingezet of in gebruik genomen op de peildatum → *nog niet
  in gebruik*; anders *meetellend*. Vervallen regels tellen nergens.

**Grens van de dekkingsregel.** De bron zegt dat uren tellen voor toegekende projecten en na de
start van de periode in de verklaring. Of een uur telt dat na het **einde** van die periode is
gemaakt en in geen andere verklaring valt, is `ONBEKEND` (§3). De app kiest de behoudende variant:
zulke uren staan zichtbaar apart en de gebruiker beslist zelf wat hij opgeeft (WBSO-5).

### 7.3 Totalen voor de mededeling

`Jaaroverzicht::mededeling`:

| Totaal | Inhoud |
|---|---|
| Gerealiseerde S&O-uren | De uren binnen een verklaring, in uren en minuten, niet afgerond |
| Kosten | De meetellende kosten; alleen als er dat jaar een verklaring met *werkelijk* is |
| Uitgaven | De meetellende uitgaven; idem |

Het scherm toont daaronder wat **niet** is meegeteld en waarom (buiten een verklaring, nog niet
betaald, nog niet in gebruik), en de vaste tekst: *Dit zijn de totalen uit uw administratie. U
beslist zelf wat u opgeeft; de app dient niets in en berekent geen afdrachtvermindering of
S&O-aftrek.*

## 8. Rechten

Geen nieuwe module en geen nieuw schermrecht (voorstel, WBSO-9):

| Handeling | Recht uit `docs/RECHTEN-MATRIX.md` |
|---|---|
| De pagina zien, overzichten lezen | *Projecten* — lezen |
| Uren en kosten vastleggen, wijzigen en verwijderen in een open maand; correcties; S&O-projecten beheren | *Projecten* — schrijven. De rol *Uren* heeft hier `S*` (alleen eigen gegevens): zij legt alleen uren en correcties vast, wijzigt en verwijdert alleen regels van de medewerker die aan de ingelogde gebruiker is gekoppeld (de bestaande koppeling `medewerker_gebruiker`, migratie 305, gelegd op *Verlof en verzuim*, *Koppeling en bewaartermijn*; WBSO-15). Zonder koppeling, voor een andere medewerker of de ondernemer zelf, bij *Overnemen* en voor S&O-projecten en kosten weigert de app met uitleg en een auditregel |
| Verklaringen vastleggen en laten vervallen, een maand afsluiten, de termijn instellen | *Projecten — Uren goedkeuren* — schrijven |

De pagina toont namen van medewerkers aan wie *Projecten* mag lezen, zoals *Resourceplanning* dat
al doet; zij toont geen bsn, loon of andere salarisgegevens.

**Alleen eigen gegevens bij lezen (WBSO-15).** De rol *Uren* ziet alleen de uren van de gekoppelde medewerker (zonder
koppeling geen), alleen die medewerker in de keuzelijsten, geen kosten en uitgaven, geen toegekende bedragen of notities
van verklaringen en bij een afgesloten maand het eigen saldo. Alle totalen op de pagina rekenen dan alleen met de eigen
uren. De toegekende uren van een verklaring en de afgesloten maanden blijven zichtbaar, omdat de signalen per regel
(*buiten een verklaring*, *afgesloten*) die nodig hebben. De medewerker in het uren- en correctievenster staat vast op de
gekoppelde medewerker; de server controleert dat altijd opnieuw.

## 9. Schermen en toestanden

De pagina **S&O-administratie (WBSO)** staat onder *Boekhouding*, naast *Projecten*. Kop van één
regel met het kalenderjaar en de knop *Uren toevoegen*; daaronder de vaste regel dat de app niets
indient en geen afdrachtvermindering berekent. Vijf tabbladen:

| Tabblad | Inhoud |
|---|---|
| **Uren** | Kerncijfers van het jaar (gerealiseerd, toegekend, nog niet gerealiseerd), maandkeuze met status *Open* of *Afgesloten op … door …*, filters op persoon en project, de urentabel (datum, persoon, project, uren, werkzaamheden, vastgelegd op, status), het maandtotaal, *Overnemen uit projecturen* en *Maand afsluiten*. Een afgesloten maand toont een slotje en *Correctie toevoegen* |
| **Projecten** | S&O-projecten met projectnummer, titel, periode, gekoppeld project, status en gerealiseerde uren |
| **Verklaringen** | Verklaringen met kenmerk, periode, soort, kostenwijze, toekenning, projecten en status; *Nieuwe verklaring* (wizard in drie stappen: gegevens, projecten, controle) en *Laten vervallen* |
| **Kosten en uitgaven** | Regels per project met soort, datum, omschrijving, bronbedrag, toegerekend deel, verwijzing, betaald op, in gebruik op en status |
| **Overzicht** | De tabellen van §7.1 en §7.2 en de totalen van §7.3 met een peildatum |

Toestanden: leeg (*Er is nog geen S&O-verklaring vastgelegd* met *Nieuwe verklaring*), laden, fout,
geen leesrecht (pagina niet zichtbaar), geen schrijfrecht (geen knoppen), gearchiveerde
administratie (alleen lezen), maand open, maand afgesloten, *laat vastgelegd* (waarschuwing met
icoon en tekst), *bron gewijzigd* (waarschuwing bij een overgenomen regel waarvan de bron afwijkt
of weg is). De maandafsluiting vraagt een bevestiging die het totaal en het aantal regels toont en
zegt dat afsluiten niet ongedaan kan worden gemaakt. Op 400 px staan de tabbladen in een
uitklapkeuze, zijn de tabelrijen kaarten en beslaat de kop één regel (§4.14). Elke status heeft een
icoon én tekst.

**Stitch.** Prompt `design/prompts/wbso-01-uren-licht.txt` (tabblad *Uren*, desktop, licht). De
uitkomst en het verdict staan in `docs/f20/F20-17-overdracht.md`.

## 10. Integratie, instellingen, AI, export

* **Integratie.** S&O-projecten kunnen aan bestaande projecten hangen; personen zijn de bestaande
  medewerkers; kosten verwijzen naar bestaande inkoopfacturen en boekingen. Er wordt niets geboekt,
  geen concept gemaakt en niets verzonden (I6, I7).
* **Instellingen.** Eén instelling: de termijn in werkdagen voor *laat vastgelegd*, zonder
  standaard (§4.15, FEAT20-3).
* **AI.** Geen AI in deze versie. Of werk S&O is, is een beoordeling van de onderneming en RVO; een
  model mag uren niet toewijzen (I6). Een latere hulp bij het samenvatten van de werkzaamheden is
  een open punt.
* **Volledige export (I11).** De zeven tabellen gaan mee in de volledige export, de back-up en de
  cloud-export, op dezelfde manier als `resource_inschatting` (fase 2).
* **Audit.** Elke geslaagde schrijfactie krijgt één auditregel; de overzichten worden bij elk lezen
  opnieuw berekend en niet opgeslagen.

## 11. Use-cases (fase 2)

| Use-case | Recht | Uitvoer |
|---|---|---|
| `wbso_overzicht` (jaar, peildatum) | *Projecten* L | Verklaringen, projecten, afsluitingen, totalen en het jaaroverzicht |
| `wbso_uren` (jaar, maand) | *Projecten* L | Urenregels met signalen |
| `leg_wbso_verklaring_vast`, `laat_wbso_verklaring_vervallen` | *Uren goedkeuren* S | De verklaring |
| `bewaar_wbso_project` | *Projecten* S | Het project |
| `bewaar_wbso_uur`, `verwijder_wbso_uur`, `corrigeer_wbso_uur` | *Projecten* S | De regel |
| `neem_projecturen_over` | *Projecten* S | De nieuwe regels |
| `sluit_wbso_maand` | *Uren goedkeuren* S | De afsluiting |
| `leg_wbso_kosten_vast`, `markeer_wbso_kosten` (betaald, in gebruik, vervallen) | *Projecten* S | De regel |
| `bewaar_wbso_instelling` | *Uren goedkeuren* S | De instelling |

## 12. Acceptatiecriteria

1. Een verklaring, een S&O-project, uren, kosten en een maandafsluiting kunnen worden vastgelegd.
2. Na de maandafsluiting kan een gewone regel van die maand niet worden ingevoegd, gewijzigd of
   verwijderd, ook niet rechtstreeks in de database; een correctie is een nieuwe regel met een reden.
3. Het saldo van een regel en van een dag wordt nooit negatief en een dag nooit meer dan 24 uur.
4. Het jaaroverzicht telt elk uur van het jaar precies één keer: bij één verklaring of buiten een
   verklaring.
5. Kosten tellen alleen mee bij *werkelijk*, betaald en in gebruik op de peildatum.
6. De app toont geen bedrag aan belastingvoordeel en geen wettelijke termijn als feit zonder bron.
7. Een gebruiker zonder leesrecht ziet de pagina niet; een gearchiveerde administratie is
   alleen-lezen; een andere administratie ziet niets.
8. De gegevens gaan mee in de volledige export en de back-up.
9. De tests falen als de afsluiting, de dekkingsregel, het dagsaldo of de tenantgrens wordt
   verwijderd.

## 13. Bewuste grenzen

* De app zegt niet of de administratie aan de eisen van RVO voldoet; zij helpt haar bijhouden.
* De app controleert niet of een persoon in dienst is, op de verzamelloonstaat staat of die dag
  verlof had of ziek was.
* De herkomst van een overgenomen regel is geen harde koppeling: de bron blijft wijzigbaar en de app
  meldt een verschil.
* Er is geen heropenen van een maand.
* Feestdagen tellen als werkdag in het signaal *laat vastgelegd*.

## 14. Open punten

1. De regels voor 2026 en eerder zijn niet gelezen (§3). De administratie zelf werkt voor elk jaar;
   alleen de hulptekst bij de instelling noemt de bron voor 2027.
2. De wettekst is niet gelezen; alle bronverwijzingen zijn naar de handleiding van RVO.
3. ~~De koppeling tussen een gebruiker en een medewerker voor *alleen eigen gegevens* (rol *Uren*).~~ Opgelost met
   WBSO-15 (21-11-2026): de bestaande koppeling `medewerker_gebruiker` (§8).
4. Of uren na het einde van de periode van een verklaring tellen (§7.2).
5. Afronding van uren en btw in de mededeling (§3).
6. De regel voor uitgaven van € 1 miljoen of meer is niet gebouwd.
7. Een signaal als de urenadministratie niet klopt met de verlof- en ziekteregistratie (`HR`).
8. Een export in het formaat van de voorbeeld-urenstaat en het invoermodel van RVO.
9. Geen koppeling met het veld *afdrachtvermindering S&O* van de loonaangifte.
10. De projectadministratie (documenten per project) en de koppeling met het documentenarchief.
11. MySQL en MariaDB: de migratie is niet uitgevoerd (`NOT EXECUTED`).

## 15. Besluiten

Besluiten van de bouwagent binnen FEAT20-1, ter bevestiging door de operator. Zij vervangen geen
eerder besluit.

| Datum | ID | Besluit | Gevolg |
|---|---|---|---|
| 20-11-2026 | WBSO-1 | **De S&O-administratie is een register.** Zij dient niets in, boekt niets, maakt geen concept en berekent geen afdrachtvermindering of S&O-aftrek; er staat geen tarief, schijf, forfait of uurloon in de code of in `data/` (I5, I6, I7, FEAT20-3). | Rekenkern `boekhoud_core::wbso`; de totalen voor de mededeling zijn sommen uit de administratie. |
| 20-11-2026 | WBSO-2 | **De S&O-uren krijgen een eigen tabel `wbso_uur`, met herkomst uit de bestaande urenstaten.** Een markering op `project_uur` of `urenregistratie` volstaat niet: `project_uur` heeft geen medewerker en beide zijn bewust wijzigbaar, terwijl S&O-uren per persoon zijn en na de maandafsluiting niet meer veranderen. Een bestaande regel wordt wel **overgenomen** (één keer per bronregel), zodat niemand dubbel typt; de herkomst is geen foreign key en de app meldt een verschil met de bron. | De bestaande projecten- en urenmodules en hun migraties veranderen niet. |
| 20-11-2026 | WBSO-3 | **Na de maandafsluiting is een verbetering een correctieregel.** Een gewone regel is alleen in een open maand in te voegen, te wijzigen en te verwijderen. Een correctie heeft een reden, is vanaf het vastleggen onwijzigbaar, verwijst bij een verlaging naar de regel die zij verbetert en maakt het saldo van die regel en van de dag nooit negatief. | Triggers in migratie 452 (eerst ontworpen als 436) en `beoordeel_uurregel`, `mag_wijzigen`. |
| 20-11-2026 | WBSO-4 | **Een maandafsluiting is definitief en wordt nagerekend.** Zij kan pas als de maand voorbij is, legt het saldo en het aantal regels vast, en wordt niet gewijzigd, verwijderd of heropend. De afsluiting geldt per administratie en maand, niet per persoon. | Tabel `wbso_maandafsluiting`; de database weigert een totaal dat niet klopt. |
| 20-11-2026 | WBSO-5 | **Een uur telt bij de eerste verklaring waarvan de periode de dag bevat en die het project noemt; anders staat het apart als *buiten een verklaring*.** Het jaartotaal naast de som van de toekenningen is de hoofdvergelijking (schuiven binnen het kalenderjaar); per verklaring is een uitsplitsing. Omdat onbekend is of uren na het einde van de periode tellen, is dit de behoudende variant. | `jaaroverzicht`; het scherm toont wat niet is meegeteld en waarom. |
| 20-11-2026 | WBSO-6 | **Kosten en uitgaven hebben een verplichte verwijzing naar een inkoopfactuur of boeking, een toegerekend deel met berekening, een betaaldatum en een datum van ingebruikname.** Zij tellen alleen mee bij een verklaring op basis van werkelijke kosten en uitgaven en pas als zij op de peildatum zijn betaald en in gebruik zijn. Een regel is onwijzigbaar op die twee datums en het vervallen na. | Tabel `wbso_kosten`; `beoordeel_kostenregel`. |
| 20-11-2026 | WBSO-7 | **De termijn voor *laat vastgelegd* is een instelling zonder standaard.** De bron voor 2027 noemt 10 werkdagen; voor andere jaren is geen bron gelezen. Het scherm toont die bron als hulp; de gebruiker vult de termijn zelf in. Feestdagen tellen als werkdag. Het signaal blokkeert niets. | `wbso_instelling.termijn_werkdagen`; `laat_vastgelegd` geeft zonder instelling geen signaal. |
| 20-11-2026 | WBSO-8 | **De app toont geen termijn voor de mededeling en geen drempel voor zelfstandigen.** De datum hangt af van de afgiftedatum van de verklaring en van beëindiging; een verkeerde herinnering is schadelijker dan geen. | Geen melding in het meldingscentrum in deze versie. |
| 20-11-2026 | WBSO-9 | **Rechten: de bestaande modules *Projecten* en *Projecten — Uren goedkeuren*.** Geen nieuwe module en geen nieuw schermrecht. | Voorstel aan de regisseur; `docs/RECHTEN-MATRIX.md` is niet gewijzigd. |
| 20-11-2026 | WBSO-10 | **Een S&O-verklaring is invoer van de beschikking en onwijzigbaar.** Een vergissing of een correctie-S&O-verklaring is een nieuwe invoer; de oude vervalt en blijft bewaard. Toegekende uren staan in minuten, omdat niet is vastgesteld dat een toekenning altijd in hele uren is. | Patroon van `lease` (migratie 401). |

## 16. Stand van de bouw (fase 2, 21-11-2026)

**Gebouwd** (code en tests in de repository; de uitkomsten per commando staan in `VOORTGANG.md` §4.NIEUW (nummer onbekend)):

| Laag | Bestand |
|---|---|
| Migratie 452 (SQLite en MySQL; zeven tabellen, 45 triggers in SQLite en 21 in MySQL) | `migrations/sqlite/452_wbso.sql`, `migrations/mysql/452_wbso.sql` |
| Opslag, elke query met `administratie_id` | `crates/boekhoud-infra/src/wbso.rs` |
| Use-cases met rechten (§8, WBSO-11) en audit | `crates/boekhoud-app/src/wbso.rs` |
| Tauri-commando's | `apps/desktop/src-tauri/src/wbso.rs` |
| Contracten (`WbsoOverzicht` en de invoertypen) en de poort | `packages/contracts/src/index.ts`, `apps/web/src/data/tauri-poort.ts` |
| Pagina met vijf tabbladen, dialogen en wizard | `apps/web/src/paginas/WbsoPagina.tsx`, `apps/web/src/paginas/wbso/` |
| Export (I11), tenantlaag en audit | `cloud_export.rs`, `tests_tenant.rs`, `audit.rs` (zes entiteiten `wbso_*`) |

**Afwijkingen van het ontwerp van fase 1** (besluiten WBSO-11 t/m WBSO-14 in `docs/BESLUITEN.md`):

* De rol *Uren* (alleen eigen gegevens) schrijft en ziet alleen de S&O-uren van de medewerker die aan de gebruiker is
  gekoppeld (WBSO-15, vervangt de weigering van WBSO-11 voor die rol; §8).
* *Overnemen* vraagt ook het S&O-project: de koppeling met het bestaande project volgt daaruit, en de gebruiker wijst de
  persoon aan.
* De afsluiting toont de datum en het gebruikersnummer, geen naam.
* De termijn voor *laat vastgelegd* staat in een eigen dialoog op het tabblad *Uren* (alleen met het recht *Uren goedkeuren*).

**Stitch ronde 5 en 6 verwerkt (21-11-2026, `design/REVIEW.md`).** Telefoon: kop met daaronder *Kalenderjaar*,
*Onderdeel* en de primaire knop over de volle breedte; projectkaarten met nummer, status, *Periode* en *Uren in {jaar}*;
verklaringen als gelabelde regels met *Laten vervallen* over de volle breedte; overzicht als rijkaartjes; uren- en kostenkaarten
met gelabelde regels en scheidingslijnen, acties onderaan; dialogen als blad aan de onderkant (actieknop boven *Annuleren*,
witte velden, gevulde gevaarknop). Tablet: werkbalk in twee rijen, *Overnemen uit projecturen* en *Maand afsluiten* even breed
onder de totaalregel, *Werkzaamheden* onder de datum. Overal Inter met tabulaire cijfers; laad- en foutstaat volgens wbso-21.
*Vervallen* bij een verklaring is neutraal (aanbeveling van de regisseur, ter bevestiging bij de operator). Het blad
*S&O-project toevoegen* (wbso-29) is afgekeurd: op de telefoon blijft dat het gecentreerde venster.

**Niet uitgevoerd of niet gecontroleerd:** MySQL en MariaDB (`NOT EXECUTED`); de desktop-app (Tauri) en Playwright; het dialoogblad *S&O-project toevoegen* op de telefoon heeft geen geaccepteerd ontwerp (wbso-29, `design/REVIEW.md`); de regels voor 2026 en eerder en de wettekst zijn niet gelezen (§14 punt 1 en 2).
