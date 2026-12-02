# Functioneel ontwerp — Vervoersbewijs bij intracommunautaire leveringen (ICP-VB)

| Veld | Waarde |
|---|---|
| Status | `GEBOUWD` — optie 1 is gebouwd (kern, opslag, app, Tauri, contract), inclusief de externe ICP-factuur sinds 23-10-2026 (migratie 062, §11.2). Sinds 30-11-2026 (P8, B-04a, AUD-P8-1) ook het land van bestemming (migratie 706), de herinneringen van §5.4 en het paneel op de eigen verkoopfactuur; zie §11.3. Een Stitch-ontwerp van het paneel ontbreekt nog (time-out) |
| Datum | 20-10-2026; bijgewerkt 23-10-2026 (externe factuur) |
| Opgesteld door | Claude (regisseur), op verzoek van de operator |
| Bouwer | De DeepSeek-coderingsagent, onder review van Claude |
| Grondslag | Besluit KV-E3 (`docs/BESLUITEN-FISCAAL.md` §14, BESLOTEN 20-10-2026; `docs/BESLUITEN.md` KV-FISC) |
| Hangt samen met | `docs/KOPPELINGEN-VERKOOPKANALEN-FO.md` §5.4 punt 7; werkpakket WP-KV-ICP in `docs/KOPPELINGEN-BOUWOPDRACHT-DEEPSEEK.md` |

**Regels voor de bouwer.** Dezelfde regels gelden als in `docs/KOPPELINGEN-VERKOOPKANALEN-FO.md` §1:

- volg `CLAUDE.md` (`AGENTS.md` is een identieke kopie; bij verschil geldt `CLAUDE.md`, besluit POL-1);
- schermen worden eerst door Google Stitch ontworpen, met de sleutel uit de Windows-omgevingsvariabele
  `STITCH_API_KEY`; die wordt nooit geprint of gecommit;
- de poorten van §6.3 moeten groen zijn vóór de PR;
- er wordt niets verzonnen: wat de bronnen niet zeggen, blijft ONBEKEND.

---

## 1. Doel

Een levering van goederen aan een ondernemer in een ander EU-land mag alleen tegen 0% (rubriek 3b en de
opgaaf ICP) als de administratie **aantoont** dat de goederen naar dat land zijn vervoerd. Dit ontwerp
zorgt dat de app per ICP-levering het vervoersbewijs vastlegt, en dat de btw-controle vóór de aangifte
een ontbrekend bewijs tegenhoudt.

## 2. Wettelijke grond (uit besluit KV-E3)

| Regel | Bron | Zekerheid |
|---|---|---|
| Het 0%-tarief geldt alleen als de toepasselijkheid "uit boeken en bescheiden blijkt", met het btw-id van de afnemer en een juiste opgaaf ICP | Uitvoeringsbesluit OB 1968 art. 12 lid 1 en lid 2 a 2° | HOOG |
| Het vervoer naar een andere lidstaat is een voorwaarde voor het nultarief | Wet OB 1968 tabel II a post 6 | HOOG |
| **Weerlegbaar vermoeden** van vervoer: twee niet-tegenstrijdige bewijsstukken uit lid 3 a, of één uit lid 3 a en één uit lid 3 b. Ze komen van twee partijen die onafhankelijk zijn van elkaar, van de verkoper en van de afnemer | Uitv.vo. (EU) 282/2011 art. 45 bis lid 1 a (ingevoegd bij 2018/1912) | HOOG |
| Vervoert de afnemer zelf, dan is daarnaast een schriftelijke verklaring van de afnemer nodig, uiterlijk op de 10e van de maand na de levering | art. 45 bis lid 1 b | HOOG |
| Lid 3 a: CMR-document of -vrachtbrief, cognossement, factuur voor luchtvracht, **factuur van de vervoerder**. Lid 3 b: verzekeringspolis of bankdocument over het vervoer, officieel document (bijvoorbeeld van een notaris), ontvangstbewijs van een entrepothouder | art. 45 bis lid 3 | HOOG |
| Bij afhalen noemt de Belastingdienst een vervoersverklaring met naam, kenteken, factuurnummer, plaats van bestemming en een toezegging van nadere informatie | belastingdienst.nl, "Vervoersverklaring bij afhaaltransacties" | HOOG |
| Of een **track-and-trace** van een pakketdienst een vervoersdocument is | geen bron | ONBEKEND |
| Of een ontbrekend bewijs het **boeken** of de **aangifte** moet blokkeren | geen bron; ontwerpkeuze | LAAG |

Het vermoeden is niet de enige manier van bewijzen. Ander bewijs mag ook, maar levert geen vermoeden
op: dat vraagt een menselijke beoordeling.

## 3. Huidige stand in de code

- **P07** (ICP-indeling volledig), **P08** (btw-nummer VIES-gevalideerd) en **P06** (rubriek 3b gelijk aan
  het ICP-totaal) zijn gebouwd in `crates/boekhoud-core/src/btw_aangifte.rs`.
- **P21** ("Volledigheid dossiers": "het dossier moet de brondocumenten bevatten") gaf bij het
  schrijven van dit ontwerp altijd `Uitkomst::NietUitvoerbaar`, met de reden "de kern beheert geen
  dossier met brondocumenten". **Sinds 21-10-2026** beoordeelt P21 het ICP-deel (§11); het overige
  dossierdeel is nog niet gebouwd.
- Verkoopfacturen kennen per regel een ICP-soort (`icp`, `Prestatiesoort`) in `crates/boekhoud-app/src/verkoop.rs`.
  Een opslag voor bijlagen bestaat al voor inkoop (tabel `inkoopbijlage` in `migrations/sqlite/007_inkoop.sql`, functie
  `voeg_inkoop_origineel_toe` in `crates/boekhoud-app/src/inkoop.rs`). Dat patroon wordt hergebruikt.

## 4. Keuze: waar het controlepunt komt (besluit operator nodig)

Invariant I9 noemt een **21-puntencontrole**, en `data/belasting/btw-controlepunten.csv` heeft er precies 21.

| Optie | Wat | Gevolg | Advies |
|---|---|---|---|
| **1. Onderdeel van P21** | Het vervoersbewijs wordt het eerste gebouwde deel van P21 "Volledigheid dossiers". Het bewijs is een brondocument, en P21 eist al dat het dossier de brondocumenten bevat | Geen wijziging van I9 of van het aantal punten. De tekst van P21 in de CSV krijgt een aanvulling (een nieuwe versie van de rij, D6). P21 is daarmee niet langer altijd `NietUitvoerbaar` voor ICP | **Aanbevolen**: past bij de bestaande tekst van P21 en de wettelijke eis "uit boeken en bescheiden" |
| 2. Nieuw punt P22 | Een eigen controlepunt | I9 moet naar een 22-puntencontrole (wijziging van `CLAUDE.md` §0.6, Chapter 11). De CSV, de tests (`punten().len() == 21`), het ontwerp en de UI-teksten moeten mee | Alleen als de operator een apart, zichtbaar punt wil |
| 3. Melding buiten de controle | Alleen een melding in het meldingscentrum, niet in de 21 punten | Blokkeert de aangifte niet. Zwakker dan het besluit KV-E3 | Niet aanbevolen |

**Tot de operator kiest, bouwt de bouwer optie 1.** Die vraagt geen wijziging van de standaard. Kiest de
operator optie 2, dan is het een kleine verplaatsing van dezelfde logica naar een eigen punt-id.

## 5. Functionele werking

### 5.1 Wat per ICP-levering wordt vastgelegd

Dit geldt voor elke verkoopfactuur met minstens één regel met ICP-soort **goederen**. Diensten (ICP-dienst)
hebben geen vervoer en vallen buiten dit ontwerp.

| Gegeven | Waarden | Verplicht |
|---|---|---|
| Vervoerswijze | *verkoper vervoert (of laat vervoeren)* / *afnemer vervoert (of laat vervoeren, of haalt af)* | ja |
| Bewijsstukken | 0..n bijlagen. Per bijlage: soort, uitgevende partij (vrije tekst, bijvoorbeeld de naam van de vervoerder), documentdatum, bestand | ja (≥ 1 voor een geldig bewijs) |
| Soort bijlage | *vervoersdocument (lid 3 a)*: CMR, cognossement, luchtvrachtfactuur of factuur van de vervoerder · *ander bewijsstuk (lid 3 b)*: verzekering of bankdocument, officieel document, ontvangstbewijs entrepot · *verklaring van de afnemer (lid 1 b)* · *ander bewijs, te beoordelen*: bijvoorbeeld track-and-trace (ONBEKEND of dat telt) | ja |
| Datum ontvangst verklaring afnemer | datum | alleen bij vervoer door de afnemer |
| Beoordeling door een mens | *voldoende* / *onvoldoende*, met naam, datum en een toelichting | alleen bij "ander bewijs" |

Bijlagen worden opgeslagen zoals de originelen bij inkoop:

- de hash wordt bewaard;
- het mediatype wordt gecontroleerd;
- de maximale grootte volgt de bestaande controle;
- een bijlage is onwijzigbaar na de periodeafsluiting (I4);
- bijlagen gaan mee in de volledige export (I11).

### 5.2 Beoordeling per levering (rekenkern)

De beoordeling is een **zuivere functie** in `boekhoud-core`. Ze krijgt de vervoerswijze, de bijlagen en
de leverdatum, en geeft één van deze uitkomsten:

| Uitkomst | Wanneer |
|---|---|
| **Vermoeden** | Twee bijlagen van soort *vervoersdocument* van twee **verschillende** uitgevende partijen. Of één *vervoersdocument* en één *ander bewijsstuk* van twee verschillende partijen. **En**, als de afnemer vervoert, een *verklaring van de afnemer* die uiterlijk op de 10e van de maand na de leverdatum is ontvangen |
| **Beoordeeld voldoende** | Geen vermoeden, maar een mens heeft het bewijs (ook "ander bewijs") als *voldoende* beoordeeld |
| **Te beoordelen** | Er is bewijs, maar het levert geen vermoeden op en is nog niet beoordeeld |
| **Ontbreekt** | Geen enkele bijlage, of de verklaring van de afnemer ontbreekt of kwam na de 10e, zonder beoordeling *voldoende* |
| **Beoordeeld onvoldoende** | Een mens heeft het bewijs als *onvoldoende* beoordeeld |

"Verschillende partijen" vergelijkt de app op de genormaliseerde naam van de uitgevende partij:
hoofdletters gelijk en spaties ingekort. De app kan niet zelf vaststellen dat partijen onafhankelijk zijn
van de verkoper en de afnemer. De gebruiker bevestigt dat bij het toevoegen met een vinkje "Deze partij is
niet de verkoper of de afnemer". Zonder dat vinkje telt de bijlage niet mee voor het vermoeden.

### 5.3 Effect op de btw-controle (P21, optie 1)

Per aangiftetijdvak kijkt P21 naar alle ICP-goederenleveringen die in de opgaaf ICP van dat tijdvak vallen.
De uitkomst van P21 is de zwaarste van het ICP-deel en het overige dossierdeel. Volgorde van zwaar naar
licht: Afgekeurd, Signaal, NietUitvoerbaar, Geslaagd, NietVanToepassing.

| ICP-deel van P21 | Uitkomst |
|---|---|
| Minstens één levering **Ontbreekt** of **Beoordeeld onvoldoende** | **Afgekeurd** (blokkerend), met de factuurnummers |
| Anders minstens één **Te beoordelen** | **Signaal**, met de factuurnummers |
| Alle leveringen **Vermoeden** of **Beoordeeld voldoende** | Geslaagd |
| Geen ICP-goederenleveringen in het tijdvak | NietVanToepassing |

Het overige deel van P21 (andere brondocumenten) blijft `NietUitvoerbaar` tot het dossier verder is
gebouwd. Een **Afgekeurd** in het ICP-deel weegt zwaarder en blokkeert dus de aangifte, ook al is het
overige deel niet uitvoerbaar.

**Boeken wordt niet geblokkeerd.** Een ICP-factuur kan worden geboekt zonder bewijs (ontwerpkeuze, LAAG).
De controle blokkeert alleen de aangifte en het definitief maken van de opgaaf ICP.

**De opgaaf ICP** (export) toont per regel de bewijsstatus. Bij **Ontbreekt** of **Beoordeeld onvoldoende** kan
de opgaaf niet definitief worden gemaakt. Een concept blijft mogelijk.

### 5.4 Herinneringen (meldingscentrum, categorie Belasting)

| Melding | Trigger | Ernst | Actie |
|---|---|---|---|
| Vervoersbewijs ontbreekt | ICP-goederenlevering zonder bijlage, 14 dagen na de leverdatum | 🟠 Actie nodig | `Bewijs toevoegen` |
| Verklaring afnemer nodig | De afnemer vervoert en er is geen verklaring; 3 dagen vóór de 10e van de volgende maand | 🟠 Actie nodig | `Verklaring toevoegen` |
| Bewijs te beoordelen | Status **Te beoordelen** | 🟡 Aandacht | `Beoordelen` |
| **P21 afgekeurd: vervoersbewijs** | Bij het opstellen van de aangifte | 🔴 Blokkerend | `Naar de leveringen` |

### 5.5 Rechten

| Rol | Mag |
|---|---|
| Eigenaar / directeur, Boekhouder | Bijlagen toevoegen; beoordelen *voldoende* of *onvoldoende* |
| Medewerker verkoop | Bijlagen toevoegen; **niet** beoordelen |
| Accountant (extern), Auditor (extern) | Inzien |
| Lezer / adviseur, Medewerker uren | Geen toegang |

Elke toevoeging en elke beoordeling levert een auditregel op.

## 6. Datamodel (voorstel; nieuwe migraties voor SQLite **en** MySQL)

Een bestaande migratie wordt nooit gewijzigd. De eigen route staat in **058**; de externe route in
**062** (SQLite en MySQL). Beide nummers volgen op de laatste migratie bij de bouw.

| Tabel | Kolommen (kern) | Regels |
|---|---|---|
| `icp_vervoer` | `administratie`, `factuur_id` (uniek), `vervoerswijze`, `verklaring_ontvangen_op` (nullable), `beoordeling` (nullable: voldoende/onvoldoende), `beoordeeld_door`, `beoordeeld_op`, `toelichting` | Eén rij per **eigen** ICP-factuur. Onwijzigbaar na periodeafsluiting (trigger, zoals bij de bestaande boekingstabellen) |
| `icp_vervoersbewijs` | `id`, `administratie`, `factuur_id`, `soort`, `uitgever`, `uitgever_onafhankelijk` (bool), `documentdatum`, `bestandsnaam`, `mediatype`, `sha256`, `inhoud` (blob), `toegevoegd_door`, `toegevoegd_op` | Append-only, zoals `inkoopbijlage`. Verwijderen niet toegestaan; een verkeerde bijlage krijgt een eigen beoordeling *onvoldoende*. Meerdere bewijsstukken per factuur zijn toegestaan; hetzelfde bestand (zelfde SHA-256) niet twee keer |
| `icp_vervoer_extern` | `administratie`, `extern_factuur_id` (uniek per administratie), `vervoerswijze`, `verklaring_ontvangen_op`, `beoordeling`, `beoordeeld_door`, `beoordeeld_op`, `toelichting` | Dezelfde regels als `icp_vervoer`, maar voor een **externe** factuur. De sleutel `(administratie, extern_factuur_id)` is de equivalente sleutel van `(administratie, factuur_nummer)`: een externe factuur heeft geen rij in `factuur`. Triggers controleren de boekdatum van de externe factuur, het archief en het niet-verwijderen |
| `icp_vervoersbewijs_extern` | `bewijs_id`, `administratie`, `extern_factuur_id`, dezelfde bewijsvelden als `icp_vervoersbewijs` | Append-only, uniek per externe factuur en SHA-256, met een foreign key naar `icp_vervoer_extern`; dezelfde archief- en periodecontrole |

De app voert beide bronnen samen in één overzicht. In de bestaande API is `factuur_nummer` voor een
externe factuur een synthetisch nummer (`4.000.000.000 + extern_factuur_id`); een bewijsnummer van
een externe factuur is op dezelfde manier opgebouwd. Daardoor houden de bestaande methoden,
rechten, auditregels en foutpaden één ingang, zonder dat de eigen factuurnummers kunnen botsen.

**Welke periode vergrendelt?** De **boekdatum** (de journaalpost), niet de leverdatum: de aangifte
deelt op boekdatum in, dus daar hoort het bewijs bij. Een levering op 28 september die op 1 oktober
is geboekt, valt in het oktober-/Q4-tijdvak en blijft daar vastlegbaar, ook als september al is
afgesloten. De tiende-dagregel van de verklaring van de afnemer blijft wél op de **leverdatum** staan
(art. 45 bis lid 1 b) en wordt in de kern berekend, niet in de database. Zie ICP-VB-7 in
`docs/BESLUITEN.md` §23.

**Tekst van P21 in `data/belasting/btw-controlepunten.csv`.** De CSV heeft de kolommen `id`, `naam`,
`beschrijving`, `afkeurgrond`, `ernst` en `test_richtlijn`. Er is **geen** kolom voor een geldigheidsdatum
(gecontroleerd op 20-10-2026). Een nieuwe versie van de rij naast de oude kan dus niet (D6), en de tekst
stil overschrijven mag niet. Daarom:

- De bouwer wijzigt de CSV **niet**.
- De code verwijst in de bevinding van P21 naar dit ontwerp en naar besluit KV-E3.
- Een aanvulling van de tekst van P21 ("waaronder het vervoersbewijs per intracommunautaire levering van
  goederen, art. 45 bis Uitv.vo. 282/2011") wacht op een besluit van de operator over het wijzigen van een
  rij zonder geldigheidskolom (ICP-VB-3).

## 7. Tests (verplicht)

| Soort | Wat het bewijst |
|---|---|
| Unit (kern) | Elke rij van de uitkomsttabel in §5.2. Twee lid-3a-stukken van **dezelfde** partij geven geen vermoeden. Een verklaring van de afnemer op de 11e geeft **Ontbreekt**. "Ander bewijs" zonder beoordeling geeft **Te beoordelen** |
| Property (`proptest`) | Het toevoegen van een extra bijlage verlaagt de uitkomst nooit; vermoeden ⇒ minstens twee bijlagen van verschillende partijen |
| Integratie (app + infra, echte SQLite) | Bijlage toevoegen, opnieuw openen, hash gelijk. Na periodeafsluiting weigert de trigger wijzigen en verwijderen. Bijlagen zitten in de volledige export |
| Aangifte | Een tijdvak met één ICP-levering zonder bewijs geeft P21 **Afgekeurd** en blokkeert het gereedmelden van de aangifte. Met vermoeden: geen blokkade door het ICP-deel. Een tijdvak **zonder ICP-goederenleveringen**: het ICP-deel is *niet van toepassing*, maar P21 als geheel blijft **NietUitvoerbaar** omdat het overige dossierdeel nog niet is gebouwd (de ernst blijft dan waarschuwing) |
| Regressie | `punten().len() == 21` blijft gelden (optie 1). P06, P07 en P08 veranderen niet |
| Mutatiecontrole | De verschil-in-partij-controle en de 10e-dag-regel uitschakelen laat de tests falen |
| UI | Vitest en Playwright: bijlage toevoegen, soort kiezen, beoordelen; axe (WCAG 2.1 AA) |

## 8. Schermen voor Stitch

| Scherm | Toestanden |
|---|---|
| Verkoopfactuur, tabblad **Vervoersbewijs** (alleen bij ICP-goederen) | geen bewijs, vermoeden compleet, te beoordelen, afnemer vervoert zonder verklaring |
| Dialoog **Bewijs toevoegen** (bestand, soort, uitgever, vinkje onafhankelijk, documentdatum) | normaal, verkeerd bestandstype, te groot |
| Btw-aangifte, P21 met ICP-deel | afgekeurd met factuurnummers, signaal |

Dit zijn ongeveer 9 generaties. Controleer eerst het budget in `design/stitch-budget.json`.

## 9. Acceptatie

1. Per ICP-goederenfactuur kunnen de vervoerswijze en de bijlagen worden vastgelegd. Dat blijft bewaard,
   is onwijzigbaar na afsluiting en zit in de export.
2. De beoordeling volgt §5.2 exact. De tests van §7 slagen en de mutaties worden gevangen.
3. Bij **Ontbreekt** of **Beoordeeld onvoldoende** in het tijdvak blokkeert P21 de aangifte en het definitief
   maken van de opgaaf ICP. Boeken blijft mogelijk.
4. Er komen geen 22 punten zolang de operator niet voor optie 2 kiest.
5. `VOORTGANG.md`, `GENERATIE-CATALOGUS.md` (§6 Btw: "Vervoersbewijs ICP") en `docs/MELDINGSCENTRUM.md`
   zijn bijgewerkt.

## 10. Open punten

| # | Punt | Status |
|---|---|---|
| ICP-VB-1 | Keuze optie 1, 2 of 3 (§4) | **Besloten (D-OPEN-7, `docs/BESLUITEN.md` §33, 23-10-2026): de controle is een onderdeel van P21; I9 blijft 21 punten** (optie 1, zo gebouwd) |
| ICP-VB-2 | Telt track-and-trace als vervoersdocument? | ONBEKEND; nu "ander bewijs, te beoordelen" |
| ICP-VB-3 | Mag de tekst van P21 in `btw-controlepunten.csv` worden aangevuld? De CSV heeft geen geldigheidskolom (§6) | **Besloten (D-OPEN-8, `docs/BESLUITEN.md` §33, 23-10-2026)**; eerder voorstel in `docs/BESLUITEN.md` §23; de CSV is ongewijzigd gebleven en de kern verhoogt alleen bij een afgekeurd ICP-deel de ernst |
| ICP-VB-4 | Telt een beoordeling *voldoende* zonder bewijsstuk? | **Besloten (D-OPEN-8, `docs/BESLUITEN.md` §33, 23-10-2026)**; eerder voorstel in `docs/BESLUITEN.md` §23: nee |
| ICP-VB-5 | Rechten: de matrix kent geen eigen recht voor toevoegen/beoordelen; FO §5.5 wijkt af | **Besloten (D-OPEN-8, `docs/BESLUITEN.md` §33, 23-10-2026)**; eerder voorstel in `docs/BESLUITEN.md` §23: de matrix volgen; de afwijking staat in §11 |
| ICP-VB-6 | Vraagt een creditfactuur een eigen vervoersbewijs? | **Besloten (D-OPEN-8, `docs/BESLUITEN.md` §33, 23-10-2026)**; eerder voorstel in `docs/BESLUITEN.md` §23: nee |
| ICP-VB-7 | Vergrendelt de periodeafsluiting op de boekdatum of de leverdatum? | **Besloten (D-OPEN-8, `docs/BESLUITEN.md` §33, 23-10-2026)**; eerder voorstel in `docs/BESLUITEN.md` §23: de boekdatum; zie §6 |
| ICP-VB-8 | Gaan de bestandsbytes door de Tauri-IPC? | **Besloten (D-OPEN-8, `docs/BESLUITEN.md` §33, 23-10-2026)**; eerder voorstel in `docs/BESLUITEN.md` §23: nee, het bestand wordt in Rust gelezen en geschreven |

De vier schermen van §8 en de herinneringen van §5.4 zijn nog niet gebouwd; zie §11.

## 11. Wat er is gebouwd (21-10-2026) en wat afwijkt

De bouw volgt optie 1. De keten is: vastleggen (app + opslag) → beoordelen (kern) → P21 (kern) →
aangifte blokkeren (kern en app). De onderdelen:

| Laag | Wat |
|---|---|
| Kern | `boekhoud_core::icp_vervoer`: `Vervoerswijze`, `Bewijssoort`, `Bewijsstuk`, `Beoordeling`, `Bewijsstatus`, `beoordeel`, `heeft_vermoeden`, `uiterste_verklaring`, `partij`. `btw_aangifte::Context::p21` beoordeelt het ICP-deel; `IcpHerkomst.goederen` markeert een goederenlevering |
| Opslag | migratie **083** (SQLite en MySQL): `icp_vervoer` (één rij per factuur, te wijzigen zolang de maand van de boekdatum open is, nooit te verwijderen) en `icp_vervoersbewijs` (alleen-toevoegen, SHA-256, mediatype, archief- en periodeTriggers). **151** voegt dezelfde opslag voor externe facturen toe: `icp_vervoer_extern` en `icp_vervoersbewijs_extern`, met dezelfde waarborgen. API in `boekhoud_infra::icp_vervoer` |
| App | `boekhoud_app::icp_vervoer`: overzicht per levering met status, vervoerswijze vastleggen, bewijsstuk toevoegen (dezelfde bestandscontrole als het inkooporigineel), beoordelen, teruglezen met hashcontrole. Het overzicht en de schrijf- en leesmethoden verwerken zowel eigen als externe facturen; de weergave noemt `factuur_soort` en gebruikt voor extern het synthetische nummer. De aangifte krijgt de status per factuur en de opgaaf ICP een kolom `vervoersbewijs` |
| Desktop | zeven Tauri-commando's (`icp_vervoer`, `bewaar_icp_vervoer`, `kies_icp_bewijsstuk`, `vergeet_icp_bewijsstuk`, `voeg_icp_bewijsstuk_toe`, `bewaar_icp_bewijsstuk`, `beoordeel_icp_vervoer`) en de bijbehorende `Toepassing`-functies |
| Contract | `IcpVervoer`, `IcpVervoerOverzicht`, `IcpVervoerInvoer`, `IcpBewijsstuk(Invoer)`, `IcpOordeelInvoer`, `BtwIcpBewijsstatus` en vier poortmethoden |

**Afwijkingen en keuzes die een besluit van de operator vragen** (vastgelegd in
`docs/NACHT-BESLUITEN-2026-10-18.md`, ICP-VB-4 t/m ICP-VB-6):

1. **Ernst van P21.** De rij in `btw-controlepunten.csv` zegt `waarschuwing`. Een afgekeurd ICP-deel moet
   de aangifte blokkeren (§5.3), en de CSV mag niet worden gewijzigd (ICP-VB-3). De kern verhoogt daarom
   **alleen bij een afgekeurd ICP-deel** de ernst naar blokkade; een signaal blijft een waarschuwing. Zodra
   de operator de rij mag aanvullen, hoort de ernst in de CSV te staan.
2. **Rechten.** De rechtenmatrix kent geen apart recht voor "bewijsstuk toevoegen" of "beoordelen". De
   implementatie gebruikt *Verkoop - Facturen*: lezen voor het overzicht, schrijven voor het vastleggen en
   toevoegen, aanmelden voor het oordeel. Gevolg: de medewerker verkoop kan (volgens de matrix) geen stuk
   toevoegen en de accountant kan wél beoordelen; §5.5 zegt het omgekeerde. De matrix is de bindende bron
   (`docs/RECHTEN-MATRIX.md`); een aanpassing daarvan is een besluit van de operator.
3. **Beoordeling zonder bewijsstuk** levert *ontbreekt*, geen *beoordeeld voldoende*: zonder bescheid is er
   niets beoordeeld (Uitvoeringsbesluit OB art. 12 lid 1). De app weigert zo'n beoordeling ook.
4. **Creditfacturen** vragen geen eigen vervoersbewijs: het bewijs hoort bij de levering die zij corrigeert.
   De opgaaf ICP markeert een creditfactuur daarom niet als goederenlevering voor P21.
5. **Het "definitief maken van de opgaaf ICP"** bestaat in de app niet als aparte handeling (de opgaaf is
   een berekening en een CSV-export). P21 blokkeert het gereedmelden van de aangifte; de export toont de
   status per afnemer in de kolom `vervoersbewijs`. Een aparte "definitief"-stand vraagt een ontwerp.
6. **De herinneringen van §5.4** zijn niet gebouwd: de app heeft geen meldingscentrum (zie
   `docs/MELDINGSCENTRUM.md` §10). Zij staan daar als ontwerp.
7. **De schermen van §8** zijn niet gebouwd: daarvoor is eerst een Stitch-ontwerp nodig (besluit STITCH-1);
   dat is in deze ronde niet aangevraagd. De gegevens die een scherm nodig heeft, komen volledig uit de
   zeven commando's en het contract.

### 11.1 Na de sceptische review (22-10-2026)

De review van WP-KV-ICP vond één HIGH en zeven MEDIUM-punten. Wat er is hersteld:

| Punt | Uitkomst |
|---|---|
| **V1 (HIGH) periodevergrendeling** | De triggers van migratie 083 vergrendelen nu op de **boekdatum** (§6, ICP-VB-7). Een levering op 28 september die op 1 oktober is geboekt blijft vastlegbaar als september gesloten is; de test staat in `crates/boekhoud-infra/src/tests_migratie_058.rs` |
| V2 bewijsstuk teruglezen | Drie commando's en poortmethoden erbij: `kies_icp_bewijsstuk`, `vergeet_icp_bewijsstuk` en `bewaar_icp_bewijsstuk` (schrijft het bestand via "Opslaan als"; §11, ICP-VB-8) |
| V3 encoding | De acht beschadigde tekens in `docs/NACHT-BESLUITEN-2026-10-18.md` zijn hersteld; het bestand eindigt met een newline |
| V4 tekst | "Meerdere bewijsstukken per factuur; hetzelfde bestand niet twee keer" (was "één bestand per factuur") |
| V5 verklaring bij verkeerde vervoerswijze | De app weigert een *verklaring van de afnemer* bij vervoer door de verkoper en `beoordeel` negeert zo'n stuk: het bewijs blijft dan *ontbreken* (P21 blijft blokkeren) |
| V6 besluiten | De keuzes zijn sinds 23-10-2026 besloten (D-OPEN-7 en D-OPEN-8); ze stonden eerst als **voorstel** in `docs/BESLUITEN.md` §33; deze paragraaf en §33 verwijzen ernaar. Het werkpakket is als architectuurwijziging (schema, aangifte) aan een sceptische expertreview onderworpen (§0.9 punt 7) |
| V7 MySQL | De MySQL-suite is echt gedraaid; zie de telling in `crates/boekhoud-infra/src/tests_versies.rs` |
| V8 IPC-bytes | Het bewijsstuk gaat niet als getallenlijst door de IPC: de app leest het gekozen bestand in Rust en schrijft het met "Opslaan als" (ICP-VB-8) |
| V9–V15 | De P06/P07/P08-test vergelijkt nu echte uitkomsten met en zonder bewijs; de invoeg- en archieftriggers en de auditregel zijn getest; de tekstfouten en verouderde verwijzingen zijn hersteld |

### 11.2 Externe ICP-goederenleveringen (23-10-2026)

Een externe ICP-factuur (een factuur van een webshop of marktplaats, zie
`docs/KOPPELINGEN-VERKOOPKANALEN-FO.md` §7.6) had geen eigen factuurrij en kon daardoor geen
vervoersbewijs krijgen. P21 behandelde haar daarom altijd als *ontbrekend bewijs*. Dat is nu
opgelost:

- **Opslag.** Migratie **062** voegt `icp_vervoer_extern` en `icp_vervoersbewijs_extern` toe. De
  sleutel is `(administratie, extern_factuur_id)`; de waarborgen zijn gelijk aan 058: één rij per
  factuur, alleen-toevoegen bewijs, uniek per factuur en SHA-256, geen verwijderen, archief- en
  periodeTriggers op de **boekdatum van de externe factuur**. De bestaande eigen route is niet
  gewijzigd.
- **App en API.** `bewaar_icp_vervoer`, `voeg_icp_bewijsstuk_toe`, `beoordeel_icp_vervoer`,
  `icp_bewijsstuk` en `icp_vervoer_overzicht` (en de alias `icp_vervoer`) verwerken beide soorten.
  Een externe factuur wordt met het synthetische nummer `4.000.000.000 + extern_factuur_id`
  aangesproken; een extern bewijsnummer heeft dezelfde offset. De rechten, het auditlog, de
  tenantcontrole, de periodecontrole en de Nederlandse foutmeldingen zijn gelijk aan de eigen
  route. De beoordeling zelf blijft `boekhoud_core::icp_vervoer`; er is geen tweede motor.
- **P21 en de opgaaf.** Een externe goederenlevering met geldig bewijs haalt het ICP-deel van P21;
  zonder bewijs blijft P21 blokkeren met dezelfde melding als bij een eigen factuur. De opgaaf ICP
  en rubriek 3b bevatten de externe factuur al (I8); een credit verlaagt beide en vraagt geen eigen
  bewijs. Het overige dossierdeel van P21 blijft `NietUitvoerbaar` (zoals bij een eigen levering);
  dat blokkeert niet.
- **Tests.** `extern_icp_vervoersbewijs_maakt_p21_haalbaar` in
  `crates/boekhoud-app/src/tests_uitbetaling.rs` dekt: zonder bewijs blokkeert P21; met bewijs en
  een menselijk oordeel *voldoende* blokkeert P21 niet; 3b en de opgaaf blijven gelijk; een credit
  verlaagt beide en vraagt geen bewijs; een niet-ICP-externe factuur en een factuur van een andere
  administratie worden geweigerd; hetzelfde bestand twee keer wordt geweigerd; een gesloten periode
  weigert een wijziging. De MySQL-schemapariteit en de herhaalbaarheid van 062 zijn op MySQL 8.4
  gedraaid.

**Wat open blijft.** De schermen en Tauri-commando's voor externe facturen (M6) zijn sinds
23-10-2026 gebouwd: het tabblad *Externe facturen* opent het ICP-bewijs van een externe factuur met
de bestaande commando's `bewaar_icp_vervoer`, `kies_icp_bewijsstuk`, `voeg_icp_bewijsstuk_toe` en
`beoordeel_icp_vervoer`, met het synthetische nummer `4.000.000.000 + extern_factuur_id`. De knop
staat uit met uitleg bij een factuur die geen ICP-levering is. De herinneringen van §5.4
zijn niet gebouwd. Een externe credit vraagt geen bewijs, maar heeft ook geen eigen
bewijsroute nodig. De vervoerswijze en bewijsstukken zijn dezelfde als bij een eigen factuur; een
aparte route voor een track-and-tracebewijs is niet toegevoegd.

### 11.3 Land van bestemming, herinneringen en het paneel op de factuur (30-11-2026, P8)

- **Land van bestemming** (bevinding B-04a, besluit AUD-P8-1 in `docs/naleving-2026-10-20/hertriage/notities/P8.md`):
  kolom `land_bestemming` in `icp_vervoer` en `icp_vervoer_extern` (migratie 706, plaatshouder). Nederland of een land
  buiten de EU geeft de status *Bestemming niet in een ander EU-land* (`bestemming_ongeldig`), die P21 laat blokkeren,
  ook bij een vermoeden of een oordeel *voldoende*. Een ander EU-land dan dat van het btw-id geeft een signaal; een
  niet vastgelegd land verandert de status niet maar geeft een herinnering.
- **Herinneringen van §5.4**: gebouwd als vijf meldingsoorten (`belasting.icp_vervoersbewijs_ontbreekt`,
  `belasting.icp_verklaring_afnemer`, `belasting.icp_bewijs_te_beoordelen`, `belasting.icp_bestemming` en
  `belasting.icp_bewijs_afgekeurd`); de laatste vervangt de melding *P21 afgekeurd* en is blokkerend. Punt 6 van §11
  is daarmee achterhaald.
- **Paneel**: `apps/web/src/paginas/IcpBewijsPaneel.tsx`, gedeeld door de externe factuur en de eigen verkoopfactuur.
  Een Stitch-ontwerp ontbreekt nog (time-out, `design/REVIEW.md`); het paneel bestaat uit catalogusonderdelen.

