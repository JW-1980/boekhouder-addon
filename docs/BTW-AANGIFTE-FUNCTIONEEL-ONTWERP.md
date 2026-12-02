# Functioneel ontwerp — btw-aangifte, afwerking tot een afgeronde feature

**Status:** `ONTWERP` · **Datum:** 21-10-2026 · **Eigenaar:** regisseur (gemachtigd, `docs/BESLUITEN.md` §19b)
**Scope:** de btw-aangifte per tijdvak (maand, kwartaal, jaar), de opgaaf ICP, de suppletie en de
bijbehorende controles, signalering en het indienen. De berekening bestaat al grotendeels; dit document
beschrijft wat er ontbreekt en hoe de feature **af** wordt.

---

## 1. Uitgangspunt: wat er al staat

De inventaris (uitgevoerd op de code, 21-10-2026) laat zien dat de btw-aangifte **als concept end-to-end
bestaat** en dat de ontbrekende delen duidelijk zijn.

| Onderdeel | Status | Bewijs |
|---|---|---|
| Rubrieken 1a, 1b, 1e, 2a, 3a, 3b, 4a, 4b, 5a, 5b | **bestaat** | `crates/boekhoud-core/src/btw_aangifte.rs` (Rubriek, `berekenbaar` L448, `stel_concept_op` L1735) |
| Rubrieken 1c, 1d, 3c | **ontbreekt** (expliciete reden in de kern) | idem L448 |
| 21-puntencontrole P01–P08, P11, P14, P16–P20 | **bestaat** | idem `Context::controleer` L2485 |
| P09, P10, P12, P21 | **bestaat als uitkomst *niet uitvoerbaar* met reden**; de controle zelf is niet gebouwd | idem L2503–L2524, L2545–L2549 |
| P13 | **bestaat als *onbekend* met een besloten grondslag**; de controle is niet gebouwd | idem L2525–L2532; `data/belasting/btw-parameters.csv` (`grens_personeelsvoorzieningen`) |
| P15 (aansluiting vorige aangifte) | **bestaat in de applicatielaag** | `crates/boekhoud-app/src/btw.rs` L1695 |
| Tijdvakken + instelling met versies | **bestaat** | `aangifte_instelling.rs`, migratie 006 |
| Afronding rekenkundig / in uw voordeel | **bestaat** | `Afrondingswijze` L923 |
| Afrondingsmethode per regel vs factuurtotaal (KV-B4) — backend | **bestaat** | `afronding.rs`, migratie 053, app `afronding.rs` |
| **UI voor KV-B4** | **ontbreekt** | de strings `btwAfronding.*` en de poortmethoden bestaan, geen component gebruikt ze |
| Concept vastleggen (niet alleen berekenen) | **bewust niet** (BTW-2, 30-11-2026): het concept wordt steeds uit de boekhouding herberekend, zie §4.3; het wizardklad (tijdvak, afronding, stap) staat per tijdvak | `BtwAangiftePagina.tsx`, `btwKladsleutel.test.ts` |
| Zelf ingediende aangifte vastleggen (momentopname) | **bestaat** | migratie 028, `leg_btw_aangifte_vast` |
| ICP-opgaaf berekenen + CSV | **bestaat** | `factuur::icp_opgaaf` L1019, `btw_icp_export` |
| ICP: fictieve leveringen, maandplicht > € 50.000, elektronisch indienen | **deels**: maandplichtsignaal gebouwd; fictieve leveringen en e-indienen niet | `IcpOpgaafWeergave`, `BtwIcpTabel` |
| Suppletie (concept, grens, termijn, export, afrekening) | **bestaat** | `btw_suppletie.rs`, migratie 037 |
| KOR / OSS / kasstelsel | **alleen vlaggen en blokkades** | `pas_regelingen_toe` L1175 |
| Termijnen, herinneringen, betalen | **deels**: de uiterste datum is berekend en getoond (W02/W03); herinneringen en betalen niet | `btw_aangifte.rs` (`uiterste_aangifte`), `BtwAangiftePagina.tsx` |
| Elektronisch indienen (Digipoort/SBR) | **deels** (09-11-2026): use-case met bevestiging over de SHA-256, verse tweede factor en de transportlaag (intermediair of derde partij) gebouwd en tegen een lokale server getest; rechtstreeks via Digipoort (WUS-envelop) en de opslag van kanalen ontbreken, de desktop weigert dus met een melding | `crates/boekhoud-app/src/btw_xbrl.rs`, `VOORTGANG.md` §4.149, I7 |
| XBRL/SBR-uitvoer, officieel formulier, PDF | **XBRL gebouwd** (09-11-2026): aangifte OB 2026 en opgaaf ICP 2026 volgens NT20 BD-release 20251210.b, met Arelle gevalideerd; download via *Opslaan als*. Vraagt het OSWO-relatienummer in de build (`ONBEKEND`). Officieel formulier en PDF ontbreken | `crates/boekhoud-core/src/btw_xbrl.rs`, `VOORTGANG.md` §4.149 |
| Rechten + audit per handeling | **bestaat** | `Module::BtwAangifteOpstellen`, `BtwAangifteIndienen`, `BtwOverzicht` |
| Hulp per scherm | **ontbreekt** | alleen een sneltoetsendialoog |

**Blokkade in de praktijk:** alle 63 btw-codes in `data/btw/btw-codes-2026.csv` hebben status
`te-valideren`. Daardoor geeft controle R03 elke aangifte de status *niet gereed* en is "gereed voor
verzending" in de praktijk altijd `false`. Zonder die validatie is de rest van de feature niet aantoonbaar
bruikbaar.

---

## 2. Doel van de afwerking

De berekening is er; wat ontbreekt is **vertrouwen en afronding**:

1. de gebruiker weet **wat** hij moet doen en **wanneer**;
2. de app vult **alles** voor dat zij kan vullen en toont de bron per rubriek;
3. de app legt uit **waarom** een controle blokkeert en hoe je het oplost;
4. de aangifte kan **worden ingediend** (zelf of via Digipoort) en het bewijs wordt bewaard;
5. de aangifte kan **worden betaald/herinnerd** en na de deadline is er een eerlijke melding;
6. de hele flow is **ontworpen** (Stitch) en **getest** (Vitest, Playwright, golden master).

---

## 3. Onderzochte feiten (met bron)

| # | Feit | Bron | Status |
|---|---|---|---|
| B1 | De btw-aangifte wordt gedaan in Mijn Belastingdienst Zakelijk (eHerkenning/DigiD) **of** met administratiesoftware of via een fiscaal dienstverlener | [Belastingdienst — btw-aangifte invullen en versturen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/btw-aangifte-waar-moet-u-aan-denken/hoe-btw-aangifte-invullen-en-versturen) | `GEVERIFIEERD` |
| B2 | De btw-aangifte en de opgaaf ICP worden via SBR in XBRL aan Digipoort geleverd; de Belastingdienst en ODB zijn de bron voor de verplichting en de specificatie | [ODB — leeswijzer productoverzicht](https://odb.belastingdienst.nl/leeswijzer-productoverzicht/), [Belastingdienst — SBR](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/intermediairs/aangifte_doen/standard_business_reporting/standard_business_reporting) | `GEVERIFIEERD`; SRA/Exact alleen als toelichting |
| B3 | Voor SBR is een PKIoverheid services servercertificaat nodig; Digipoort is het kanaal | [Belastingdienst — aansluiten op SBR](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/intermediairs/aangifte_doen/standard_business_reporting/aansluiten_op_sbr_wat_moet_u_doen/aansluiten_op_sbr_wat_moet_u_doen) | `GEVERIFIEERD` |
| B4 | De oude Digipoort-WUS-omgeving wordt voor de Belastingdienst **1-12-2026** uitgezet; daarna alleen de nieuwe Digipoort | [Logius — Digipoort](https://www.logius.nl/onze-dienstverlening/gegevensuitwisseling/digipoort) | `GEVERIFIEERD` |
| B5 | Een boekhoudpakket kan de aangifte **namens de gebruiker** versturen zonder dat de gebruiker zelf inlogt; dit is **illustratief** voor de commerciële werkomgeving, niet het bewijs van de juridische vorm | [e-Boekhouden — btw-aangifte](https://www.e-boekhouden.nl/functies/btw-aangifte) | `ILLUSTRATIEF`; de machtigingsvorm is `ONBEKEND` |
| B6 | De laatste btw-aangifte van het jaar bevat de afrekeningen over het kalenderjaar (o.a. privégebruik) | [Belastingdienst — laatste btw-aangifte](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/btw-aangifte-waar-moet-u-aan-denken/laatste-btw-aangifte-van-het-jaar) | `GEVERIFIEERD` |
| B7 | Na verzending krijgt de gebruiker een ontvangstbevestiging in Mijn Belastingdienst Zakelijk; bij een fiscaal dienstverlener krijgt die de bevestiging | [Belastingdienst — btw-aangifte invullen en versturen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/btw-aangifte-waar-moet-u-aan-denken/hoe-btw-aangifte-invullen-en-versturen) | `GEVERIFIEERD` |
| B8 | De **G1/G3-certificaten van PKIoverheid vervallen uiterlijk 12-11-2028**; zonder overstap naar **G4** werken de veilige verbindingen met Digipoort en SBR daarna niet meer. Of Digipoort/SBR zelf een opvolger krijgt, is niet vastgesteld | [Logius — PKIoverheid](https://www.logius.nl/onze-dienstverlening/toegang/pkioverheid) | `GEVERIFIEERD` (G4-verval); opvolger `ONBEKEND` |

---

## 4. De wizard: wel of niet?

**Ja, maar niet als enige route.** De btw-aangifte heeft een vaste, korte volgorde en veel gebruikers doen
hem vier keer per jaar; een wizard met vijf stappen verlaagt de last significant. Tegelijk is de bestaande
tabelweergave voor ervaren gebruikers sneller. Daarom:

- **Wizard** is de standaard voor iedereen die de aangifte voor het eerst of met aandacht doet;
- **Tabelweergave** (het huidige scherm) blijft bereikbaar met "ervaren modus";
- beide gebruiken **dezelfde** berekening, dezelfde controles en dezelfde indienstap; er is één bron van
  waarheid.

### 4.1 Vijf stappen

| Stap | Titel | Wat de gebruiker ziet | Voorinvulling |
|---|---|---|---|
| 1 | **Periode** | Het tijdvak (uit de instelling), de deadline, de status van de vorige aangifte | instelling + kalender |
| 2 | **Cijfers** | De 13 rubrieken, gegroepeerd; per rubriek omzet en btw in hele euro's, met "waar komt dit vandaan?" | grootboek, facturen, bank, memoriaal |
| 3 | **Bijzonderheden** | Correcties, ICP, KOR/OSS/kasstelsel, privégebruik (1d), herziening | vlaggen, suppletie, activa |
| 4 | **Controle** | De 21 punten met ernst, uitleg en herstelknop; de aansluiting op de vorige aangifte (P15) | rekenkern |
| 5 | **Indienen** | Route kiezen, bevestigen, bewijs bewaren, betaalgegevens | gebruiker |

Elke stap toont **"Opslaan en later verder"** en bewaart de voortgang (autosave). De wizard heeft de
toestanden leeg, gedeeltelijk, gereed, aandacht nodig, geblokkeerd, offline en geen recht.

### 4.2 Wat de wizard nadrukkelijk niet doet

- Geen stap overslaan zonder dat de gebruiker ziet dat hij is overgeslagen.
- Geen bedrag invullen dat niet uit een bron komt; een lege rubriek heet "geen posten" en niet "€ 0".
- Geen indienen zonder bevestiging (I7) en zonder groene controle (I9).
- Geen "volgende" als een blokkade openstaat.

### 4.3 Geen bewaard concept; wel een klad per tijdvak (BTW-2, 30-11-2026)

Het concept van de aangifte wordt **bewust niet bewaard** (T3 vervalt). Elke opening berekent het opnieuw
uit de boekhouding (`stel_concept_op`), met dezelfde controles. Redenen:

1. de bron van waarheid is de boekhouding; een bewaard concept zou daarnaast een tweede stand zijn die
   stil kan afwijken zodra er een post bijkomt of wordt gecorrigeerd (CLAUDE.md §3.2);
2. de aangifte bevat geen invoer van de gebruiker die niet al in de boekhouding of in een eigen opslag
   staat: correcties, 1c (kantine), 1d (privégebruik), werknemers en vlaggen hebben elk hun eigen tabel;
3. wat wél vast moet staan, wordt vastgelegd op het moment dat het telt: de momentopname bij *zelf
   ingediend vastleggen* (migratie 028) en het XBRL-bericht met SHA-256 bij route B.

Wat de wizard wel bewaart is een **klad** (HERVAT-1): tijdvak, afronding en stap, zonder bedragen (I5).
Sinds BTW-2 is er **één klad per tijdvak**: de sleutel is `btw-aangifte-wizard-<jaar>-<soort>[-<nummer>]`
(bijvoorbeeld `btw-aangifte-wizard-2026-kwartaal-3`) en de route noemt het tijdvak
(`belasting/btw-aangifte?tijdvak=kwartaal-2026-3`). *Verder waar u was* opent zo precies het tijdvak van
het klad, en de wizard van een ander tijdvak overschrijft het niet. Een klad met de oude sleutel zonder
tijdvak (`btw-aangifte-wizard`) wordt niet meer geladen en vervalt na de gewone bewaartermijn van het
kladblad.

---

## 5. Voorinvulling: nu al bijna alles

De btw-aangifte is de feature waarbij 100% voorinvulling **realistisch** is, omdat alle cijfers in de eigen
administratie staan.

| Rubriek | Bron | Wat ontbreekt |
|---|---|---|
| 1a | verkoopfacturen + memoriaal met 21%-code | — |
| 1b | idem 9% | — |
| 1c | forfait sportkantine | **geen berekening**; kolommen niet vastgesteld |
| 1d | privégebruik goederen/diensten | **geen berekening**; vraagt een privégebruikregister |
| 1e | idem 0% / overige | — |
| 2a | verlegde btw (binnenland) | omzetkolom rust op een besloten rijtekst (F701) |
| 3a | leveringen buiten de EU | — |
| 3b | ICP-leveringen | — |
| 3c | installatie/afstandsverkoop | **geen code in de codetabel** |
| 4a | leveringen/diensten uit landen buiten de EU | — |
| 4b | leveringen/diensten uit landen binnen de EU | tijdvak op boekdatum i.p.v. verrichtingsdatum (F709) |
| 5a/5b | voorbelasting | — |
| ICP | definitieve/creditfacturen met 0% EU | fictieve leveringen, maandplicht |

**Concreet voor de afwerking:**

1. **1d eerst** (besluit AUDIT2). Daarvoor is een privégebruikregister nodig: per goed/dienst het gebruik,
   de btw-herziening en de laatste aangifte van het jaar.
2. **1c** daarna, met de kolommen uit de Toelichting; géén forfait verzinnen.
3. **3c** pas als de codetabel een code heeft; tot dan blijft de rubriek "niet ondersteund" met reden.
4. **P09/P10** vragen een verrichtingsdatum in het grootboek; dat is een kernwijziging, geen UI-truc.
5. **P12** hangt aan 1d; **P21** vraagt een brondocumentdossier (bonen bij de post).

---

## 6. Controles: van 21 punten naar een bruikbare controle

De 21 punten bestaan, maar de UI toont nu een statuspil en een melding. Voor een afgeronde feature moet
elke bevinding **drie dingen** hebben:

1. **Wat** er mis is, in gewone taal;
2. **Waarom** het blokkeert of waarschuwt (zonder juridisch citaat in de UI);
3. **Wat de actie is**: een knop naar de post, de instelling of de uitleg.

Naast **blokkade**, **waarschuwing** en **informatief** kent de kern een vierde uitkomst: **niet uitvoerbaar
wegens ontbrekende gegevens** (P09, P10, P12, P21) en **onbekend** (P13). De UI noemt die toestand bij naam
en toont de reden; zij doet nooit alsof het punt geslaagd is.

| Ernst | Gedrag |
|---|---|
| **Blokkade** | indienen is onmogelijk; de knop is zichtbaar maar uitgeschakeld met de reden |
| **Waarschuwing** | indienen kan na een expliciete bevestiging met reden; de reden komt in het auditlog |
| **Niet uitvoerbaar / onbekend** | het punt wordt getoond met de ontbrekende gegevens en een actie; het telt niet als geslaagd |
| **Informatief** | alleen tonen, geen actie nodig |

De controle **P20** (totaal klopt) blijft volgens D-F2456 blokkeren bij een rekenkundige afwijking. **P15**
(aansluiting op de vorige aangifte) blijft in de applicatielaag. **P16** blijft in de set, als echte toets
of als "niet van toepassing" met reden — nooit stil geslaagd.

**Nieuwe controles die de wizard toevoegt (bovenop de 21):**

| # | Controle | Ernst |
|---|---|---|
| W01 | De aangifte is niet leeg (alle rubrieken nul) zonder bevestiging "geen omzet" | waarschuwing |
| W02 | De deadline is binnen 7 dagen | waarschuwing |
| W03 | De deadline is verstreken | **waarschuwing** met datum, gevolgen en "alsnog indienen"; geen blokkade — te late aangifte is een verzuim, maar blijft mogelijk en is beter dan niet indienen |
| W04 | Het btw-nummer ontbreekt of is ongeldig | **blokkade op de ICP-opgaaf en de 0%-factuur**; **waarschuwing op de aangifte** zelf (besluit D-F937) |
| W05 | De afrondingsmethode is niet gekozen terwijl de administratie facturen van derden heeft | waarschuwing |
| W06 | De aangifte wijkt > 25% af van hetzelfde tijdvak vorig jaar | waarschuwing |
| W07 | Een suppletie is nodig (fout in een ingediende aangifte) | informatief met link |

---

## 7. Indienen: drie routes, één bewijs

Net als bij de IB (zie `docs/IB-AANGIFTE-FUNCTIONEEL-ONTWERP.md` §4) komt er één **verzendlaag** met drie
routes:

| Route | Wat | Voorwaarde |
|---|---|---|
| **A. Zelf indienen** | kopieerbaar overzicht + PDF in de volgorde van Mijn Belastingdienst Zakelijk; daarna "zelf ingediend vastleggen" (bestaat al) | altijd |
| **B. Digipoort** | SBR/XBRL-bericht via de **nieuwe** Digipoort, status en ontvangstbewijs | PKIoverheid-certificaat + aansluiting |
| **C. Accountant** | dossierpakket (PDF + CSV + JSON) voor het pakket van de accountant | altijd |

Route A bestaat en blijft de standaard. Route B is een apart besluit (net als bij de IB) en wordt achter
dezelfde trait gebouwd, met de nieuwe Digipoort-endpoints (B4) en een **G4**-certificaat (B8). De migratie van
WUS naar de nieuwe Digipoort is een **harde mijlpaal vóór 1-12-2026**. Route B mag nooit "verzonden" melden
zonder ontvangstbewijs (B7) en gebruikt dezelfde certificaat- en retry-eisen als het IB-ontwerp §4
(niet-exporteerbare sleutel, servercertificaatvalidatie, CRL/OCSP, maximaal drie pogingen).

**Waarom niet meteen "wij versturen namens iedereen" (zoals e-Boekhouden, B5)?** Dat maakt de leverancier
intermediair en vereist een certificaat, een contract en een machtiging per klant. Het is technisch
mogelijk, maar het is een strategisch besluit dat de operator moet nemen; het staat open in §13.

---

## 8. Termijnen, betalen en signalering

De app berekent de **uiterste aangifte- en betaaldatum** uit het tijdvak en de wettelijke termijn.
Sinds BTW-6 (30-11-2026) staan de **aangifte-, betaal- en ICP-termijn** in `data/belasting/btw-parameters.csv`
(zie §12a); de code leest ze. Ontbreekt een parameter, dan toont de app "deadline onbekend" —
geen verzonnen datum.

**Gerealiseerd (21-10-2026).** De uiterste datum voor aangifte en betaling wordt nu berekend uit het
tijdvak: de laatste dag van de maand erna, en 31 maart bij een jaaraangifte. De regel is getest tegen de
tabel 2026 van de Belastingdienst en gaat mee in het contract; het scherm toont haar en waarschuwt binnen
zeven dagen en na de datum (W02/W03), zonder te blokkeren. De parameterroute blijft voor de ICP-termijn en
de coulance.

**Opgaaf ICP heeft een eigen termijn en periodiciteit.** De opgaaf moet **binnen één maand na het tijdvak**
binnen zijn; bij meer dan **€ 50.000 aan goederen per kwartaal** is een **maandopgave** verplicht. Daarom:

- de ICP-termijn en -frequentie komen als instelling en als parameter in `btw-parameters.csv`;
- de app bewaakt de drempel per kwartaal en stelt de maandopgave voor zodra die wordt overschreden;
- het meldingscentrum krijgt een **eigen taak** voor de ICP-opgaaf, los van de btw-aangifte;
- `icp_opgaaf` in de kern is periodebeperkt; de app bepaalt de frequentie en levert het juiste tijdvak aan.

**Gerealiseerd (21-10-2026).** De app berekent de som van de goederenleveringen in de opgaaf en waarschuwt
in de ICP-kaart wanneer die in een kwartaal boven € 50.000 komt: vanaf dat kwartaal is de opgaaf per maand
verplicht. Sinds 19-11-2026 kijkt de waarschuwing ook naar de vier voorafgaande kalenderkwartalen
(`btw_concept::icp_frequentie`), op de uit de facturen berekende historie. De splitsing van het
overschrijdingskwartaal, een opgeslagen/goedgekeurde historie en een aparte meldingstaak staan nog
open (`docs/OSS-KASSTELSEL-ICP-FO.md`).

- Het dashboard toont "Btw-aangifte Q3 staat klaar, uiterlijk 31-10" met een knop.
- Het meldingscentrum (nog niet gebouwd) krijgt een taak per naderende deadline.
- Na de deadline: een blijvende melding met de gevolgen en de route naar suppletie.
- **Betalen** gebeurt buiten de app (bank of iDEAL in Mijn Belastingdienst); de app toont het te betalen
  bedrag en de betaalgegevens, en legt vast dat de gebruiker heeft betaald. Geen automatische incasso.
- **Btw-Alert** (herinnering van de Belastingdienst) wordt niet nagebootst.

---

## 9. Rechten (RBAC): bestaand, maar aanscherpen

De btw heeft al drie modules: *BTW — Overzicht* (L), *BTW — Aangifte opstellen* (L,S,A) en
*BTW - Aangifte indienen* (A). Dat dekt de vraag "lezen, schrijven en/of verzenden" al. Vier punten worden
toch aangescherpt:

1. **Overzicht losknippen van opstellen.** Nu heeft *Opstellen* ook `L`; dat is nodig voor de wizard. Het
   *Overzicht* (alleen lezen, geen concept) blijft voor iedereen met `L`.
2. **Export van de aangifte** valt onder *Opstellen* (L). Dat is verdedigbaar, maar een rol die alleen mag
   lezen zou geen bestand met alle bedragen moeten kunnen exporteren zonder dat te loggen. Daarom wordt
   elke export van een aangifte **altijd** als leesactie gelogd (nu al via `controleer_en_log`).
3. **Indienen** blijft `A` en vereist daarnaast een groene controle; de bevestiging is verplicht.
4. **Geen apart recht voor de suppletie**: suppletie valt onder *Opstellen* (L,S) en het vastleggen onder
   *Indienen* (A), zoals nu.

De wizard voegt **geen** nieuwe rechten toe. De "ervaren modus" en de wizard zijn twee weergaven van
dezelfde use-case.

---

## 10. Schermen (Stitch)

De bestaande schermen zijn deels ontworpen (`design/stitch/btw-aangifte-concept.*`,
`btw-aangifte-gereed.*`, en de toestandsbeelden in `design/implementatie/`). Wat ontbreekt:

| Scherm/toestand | Status | Actie |
|---|---|---|
| Wizard stap 1–5 | **geen ontwerp** | Stitch-prompt `btw-wizard-1..5` |
| KV-B4-keuze (afrondingsmethode) | **geen ontwerp** | Stitch-prompt `btw-afronding` |
| 1c/1d/3c "niet ondersteund" met uitleg | **geen ontwerp** | Stitch-prompt `btw-rubriek-niet-ondersteund` |
| Deadline/te laat | **geen ontwerp** | Stitch-prompt `btw-deadline` |
| Digipoort-verzending (route B) | **geen ontwerp** | Stitch-prompt `btw-digipoort` |
| Controle met herstelknop | deels (bestaand) | uitbreiden |
| Hulp-icoon per stap | **geen ontwerp** | Stitch-prompt `help-btw-*` |

Ontwerpregels: dezelfde visuele taal als het bestaande btw-scherm, één primaire actie, bedragen in hele
euro's met de exacte waarde in de tooltip, en een **help-icoon** dat de uitleg van dit scherm opent
(`docs/HULPFUNCTIE-FUNCTIONEEL-ONTWERP.md`).

---

## 11. Wat er technisch moet gebeuren (bouwopdracht)

| # | Taak | Bestand/migratie | Afhankelijkheid |
|---|---|---|---|
| T1 | Btw-codetabel 2026 verifiëren (63 rijen) | `data/btw/btw-codes-2026.csv` | onderzoek + tweede controle |
| T2 | UI voor KV-B4 | `apps/web/src/paginas/BtwInstellingenKaart.tsx` of nieuwe kaart | — |
| T3 | ~~Concept opslaan~~ vervallen (BTW-2, §4.3): het concept wordt steeds herberekend; klad per tijdvak | — | — |
| T4 | Wizard 5 stappen | `apps/web/src/paginas/btw/` | T3, autosave |
| T5 | Deadline + signalering (aangifte en betaling) | `data/belasting/btw-parameters.csv`, app | T4 |
| T5b | ICP-termijn (1 maand), drempel (€ 50.000 goederen per kwartaal) en maandfrequentie als instelling + meldingstaak | `btw-parameters.csv`, app, meldingscentrum | T5 |
| T6 | 1d privégebruikregister + berekening | core + migratie | onderzoek |
| T7 | 1c forfait | core + data | onderzoek |
| T8 | 3c code + berekening | data + core | onderzoek |
| T9 | P09/P10/P12/P21 uitvoerbaar maken en **P13** bouwen met `grens_personeelsvoorzieningen` | core | verrichtingsdatum in grootboek; parameter valideren |
| T10 | Digipoort-adapter (route B) | nieuwe laag, gedeeld met IB | besluit + certificaat |
| T11 | PDF/invulblad | app + UI | T4 |
| T12 | Hulpteksten per scherm | `content/hulp/btw-*` | helpontwerp |
| T13 | Stitch-ontwerpen | `design/prompts/` | `STITCH_API_KEY` |
| T14 | Tests: Vitest, Playwright, golden master | `apps/web`, `crates` | elke taak |

**Volgorde:** T1 → T2 → T3 → T4 → T5/T5b/T11 → T12/T13 → T6–T9 → T10. T1 is blokkerend voor alles.

---

## 11a. Foutpaden en privacy

| Situatie | Gedrag |
|---|---|
| Concept opslaan mislukt | de berekening blijft staan; de gebruiker ziet "niet opgeslagen" met de oorzaak en een retry; geen stille nul |
| Codetabel of parameterbestand ongeldig | de aangifte weigert met een Nederlandse fout en de naam van het ontbrekende bestand; geen schatting |
| Een controle wijzigt na een correctie | de status gaat terug naar *aandacht nodig*; de knop "indienen" wordt direct uitgeschakeld |
| Export mislukt (schijf vol, geen recht) | foutcode + retry; geen half bestand achterlaten |
| Digipoort-time-out | maximaal drie pogingen met backoff en idempotentiesleutel; daarna "niet verzonden" met bewijs; nooit "verzonden" zonder ontvangstbevestiging |
| Certificaat verlopen of ingetrokken | route B geblokkeerd met uitleg; route A blijft |
| Deadline verstreken | waarschuwing, geen blokkade (W03); de aangifte blijft indienbaar |
| Migratie mislukt | de migratie zet terug; de app start niet met een half schema |

**Privacy.** De aangifte bevat bedrijfsgegevens en btw-nummers. Zij worden **niet** naar de backend gestuurd
(§0.4). Het SBR-bericht gaat alleen naar de Belastingdienst via Digipoort en bevat precies de velden die de
specificatie vraagt. De app bewaart het verzendbewijs en de momentopname; na 7 jaar kan worden gearchiveerd.
Een export wordt gelogd (aantal, tijdstip, filter) zonder de bedragen te herhalen. Het btw-nummer van een
afnemer wordt in de ICP-tabel volledig getoond (nodig voor de controle) maar nooit in een log.

---

## 12. Acceptatiecriteria

- [ ] Een nieuwe gebruiker doorloopt de wizard in vijf stappen en dient de aangifte in zonder de
      tabelweergave te openen.
- [ ] Elke rubriek toont de bron en de exacte waarde; een lege rubriek toont "geen posten", niet € 0.
- [ ] De 21 punten zijn allemaal uitvoerbaar, expliciet "niet van toepassing" of **niet uitvoerbaar/onbekend
      met reden**; geen enkel punt wordt stil als geslaagd getoond.
- [ ] Een blokkade verhindert indienen; een waarschuwing vraagt om een reden die in het auditlog staat.
- [ ] De afrondingsmethode (KV-B4) is kiesbaar en de keuze is zichtbaar in de aangifte.
- [ ] De deadline wordt berekend of eerlijk als onbekend getoond.
- [ ] Zelf indienen levert een invulblad en een vastgelegde momentopname.
- [ ] Digipoort (route B) faalt veilig en bewaart het ontvangstbewijs.
- [ ] De suppletie is bereikbaar vanuit een fout in een ingediende aangifte.
- [ ] De rechten werken: lezer ziet het overzicht maar kan niet opstellen of indienen.
- [ ] Elke wijziging staat in het auditlog met actor en reden.
- [ ] De hulp opent per stap en per veld met één klik.

---

## 12a. Gebouwd in de zes-FO-ronde (30-11-2026, tak `zes/btw`)

| Nr | Gedrag | Waar |
|---|---|---|
| BTW-2 | Klad per tijdvak; concept bewust niet bewaard (§4.3) | `BtwAangiftePagina.tsx`, `btwHulp.tsx` |
| BTW-11 | **Vier ogen bij het indienen** (instelling per administratie, standaard uit, *Instellingen → Administratie*). De opsteller legt in de stap *Controle* (of in de ervaren modus naast de controles) vast dat hij het concept heeft gecontroleerd; de app bewaart wie en de SHA-256 van het concept (rubrieken, totaal, opgaaf ICP, afronding, uitkomst per controlepunt). Staat de instelling aan, dan weigeren *zelf ingediend vastleggen*, de nihilaangifte en de XBRL-indiening als er geen controle is, als het concept sindsdien veranderde, of als de indiener de controle zelf vastlegde; de weigering staat in het auditlog (`vier_ogen_geweigerd`). Rechten: instelling *Instellingen — BTW* L/S; controle vastleggen *BTW — Aangifte opstellen* S | `btw_vier_ogen.rs` (app en infra), migratie `920_btw_vier_ogen.sql` (plaatshouder, alleen SQLite), `BtwVierOgenKaart.tsx` |
| Bijlage F punt 2 | Schermrecht `btwAangifteSchrijven` (*BTW — Aangifte opstellen*, schrijven): wizardklad, *Later verder* en *Controle vastleggen* zonder indienrecht | `schermrechten.rs`, `Rechtenkaart.php` (gegenereerd) |
| BTW-3 | P09/P10 noemen een memoriaalpost in rubriek 3b als niet getoetst (signaal, met link naar de post). P12 is in de laatste aangifte van het jaar `niet uitvoerbaar`: ander privégebruik dan de auto kent de app niet. W04 (eigen btw-nummer ontbreekt of ongeldig), W05 (facturen uit een verkoopkanaal zonder gekozen afrondingsmethode) en W06 (totaal wijkt meer dan 25% af van de vastgelegde aangifte van hetzelfde tijdvak vorig jaar; zonder vastgelegde aangifte `niet uitvoerbaar`) zijn waarschuwingen. W01 is de nihilroute (BTW-NIH-1, P14). Herstellinks: P08 → relaties, P15 → suppletie, R03 → btw-codes, W04/W05 → Instellingen → Administratie | `btw_concept.rs`, `btw_aangifte.rs`, `btw_wizardcontroles.rs`, `BtwControles.tsx` |
| BTW-4 | P06 vergelijkt 3b en de opgaaf ICP **in centen, onafgerond**; bij gelijkheid volgt 3b het per afnemer afgeronde ICP-totaal (RA-20). Afronding per afnemer geeft dus nooit een valse blokkade; een echt verschil van één cent blokkeert (I8). Bewezen voor 1–8 afnemers met ,49/,50/,51 | `tests/btw_aangifte.rs` |
| BTW-6 | Aangifte-, betaal- en ICP-termijn als parameters (`aangiftetermijn`, `aangiftetermijn_jaar`, `betaaltermijn`, `betaaltermijn_jaar`, `icp_termijn`, regel `laatste_dag_maand_na_tijdvak`). `Aangiftetijdvak::uiterste_aangifte` en `uiterste_datum` lezen de tabel. 2026 en later `geverifieerd` (tabel Belastingdienst 2026/2027); 2020–2025 `te-valideren` (afgeleid, §18 MIDDEL); de ICP-termijn `te-valideren` (alleen D-BTW-3; de pagina's van de Belastingdienst noemen geen termijn) | `data/belasting/btw-parameters.csv`, `btw_suppletie.rs` |
| BTW-7 | Melding `belasting.icp_opgaafdatum_nadert`: eigen taak per tijdvak met ICP-prestaties binnen de meldtermijn vóór de ICP-termijn; geen melding na een ICP-indiening. Lost op na de datum, omdat een zelf ingediende opgaaf ICP nog niet kan worden vastgelegd. De maandopgave bij een kwartaalaangifte heeft nog geen eigen instelling | `meldingen/bronnen.rs`, `catalogus.rs` |
| BTW-9 | Geldt de KOR het hele tijdvak zonder naar de ondernemer verlegde btw (T4-KOR, BTW-KOR-1), dan toont de pagina geen uiterste datum en geen deadlinemelding (`regelingen.korZonderAangifte`); de melding `aangiftedatum_nadert` deed dat al | `btw.rs`, `BtwAangiftePagina.tsx` |
| BTW-15 | De opgaaf ICP toont per afnemer de laatste vastgelegde VIES-controle en een knop *Controleer bij VIES* (alleen op verzoek, `controleerBtwIdBijVies`) | `IcpViesCel.tsx`, `BtwIcpTabel.tsx` |
| BTW-16 | Een memoriaalregel **zonder btw-code** op een btw-rekening kan, maar de beoordeling geeft een waarschuwing met uitleg (telt niet in de aangifte, verschil in de afstemming) | `memoriaal.rs` (`waarschuwingen_btw_rekening`), `BoekenPagina.tsx` |
| BTW-1 | Invulblad in de wizardstap *Indienen*: de rubrieken in formuliervolgorde met per vak een kopieerknop (hele euro's); een niet berekende rubriek zonder bedrag; het totaal ter controle. **PDF niet gebouwd** | `BtwInvulblad.tsx` |

## 13. Open punten

1. **Wordt de leverancier intermediair** (route B voor iedereen mogelijk maken)? Dit is een besluit van de
   operator; tot dat besluit blijft route B voorbehouden aan een werkomgeving met een eigen certificaat.
2. **Digipoort/SBR en de certificaten**: G1/G3 vervallen uiterlijk 12-11-2028 (B8); de transportlaag wordt
   geïsoleerd en eist G4. Of er een opvolger komt, is `ONBEKEND` en wordt vóór T10 onderzocht.
3. **1d en 1c**: de fiscale grondslag en de kolommen moeten worden onderzocht (`docs/BESLUITEN-FISCAAL.md`);
   tot dan blijft de rubriek "niet ondersteund" met reden.
4. **OSS**: de stroom is nog niet gebouwd (D-F879); de aangifte waarschuwt (V02) tot die er is.
5. **KOR**: alleen een vlag; de berekening en de € 20.000-grens zijn niet gebouwd.
6. **Kasstelsel**: blokkeert nu (V01); de berekening naar ontvangstdatum ontbreekt.
7. **ICP-drempel en maandfrequentie**: de drempel van € 50.000 en de vier-kwartalenregel zijn als
   waarschuwing gebouwd (`btw_concept::icp_frequentie`, vijf kwartalen, alleen goederen). Een
   opgeslagen/goedgekeurde historie, de splitsing van het overschrijdingskwartaal en de keuze of de
   kern of de app de periodiciteit bepaalt, blijven open (`docs/OSS-KASSTELSEL-ICP-FO.md`).

---

## 14. Bronnen

- Belastingdienst — btw-aangifte invullen en versturen (B1, B7).
- Exact/SRA — SBR verplicht voor btw en ICP (B2).
- Belastingdienst — aansluiten op SBR (B3).
- Logius — Digipoort en de nieuwe omgeving (B4, B8).
- e-Boekhouden — btw-aangifte namens de klant (B5).
- Belastingdienst — laatste btw-aangifte van het jaar (B6).
- `docs/BTW-AANGIFTE-BEREKENING.md`, `docs/BTW-REGELINGEN.md` — bestaande berekening en regelingen.
