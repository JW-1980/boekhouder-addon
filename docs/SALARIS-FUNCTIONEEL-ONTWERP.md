# Salarisadministratie — Functioneel ontwerp

**Status:** `ONTWERP`, deels gebouwd. Stand 09-11-2026: verloning per maand, vaststellen, loonjournaalpost (concept, boeken na bevestiging), loonstrook, loonaangifte opstellen/valideren/XML (niet verzenden), betaalbestand nettolonen en DGA-toets/fictief loon zijn in de app gebouwd (besluiten SALARIS-APP-1 t/m 8, `VOORTGANG.md` §4.151). Historische stand: Op 20-10-2026 bestaan alleen de loonparameters
(`data/loon/`, `tools/loon/`), de parameterlezer en de codelijsten in `crates/boekhoud-loon` (SAL-003, SAL-002), de
officiële tabelfixtures (SAL-019) en de rekenkern transitievergoeding (`transitievergoeding.rs`, BW 7:673). Er is geen
loonheffingsrekenkern, geen migratie en geen scherm voor salarisadministratie (zie §1.2 en §22.2).
**Bijgewerkt naar de fiscale besluiten SF-1…SF-21, SF-17b en SF-17c (taak SAL-007, 20-10-2026).** Elke wijziging
noemt het SF- of SB-nummer waarop zij rust. Het bouwplan voor P0 staat in
[`docs/onderzoek/SALARIS-P0-BOUWPLAN.md`](onderzoek/SALARIS-P0-BOUWPLAN.md).
**Peildatum onderzoek:** 20-10-2026. **Auteur:** Claude (regisseur), op verzoek van de operator.
**Doelgroep van dit document:** de bouwagent (DeepSeek via OpenCode), de operator en de reviewers.
**Bindend:** `CLAUDE.md` gaat altijd voor dit document. Bij strijd tussen dit document en een besluit in
[`docs/BESLUITEN.md`](BESLUITEN.md) geldt het besluit.

> **Besluiten genomen (20-10-2026).** De operator heeft besluit **SB-1** genomen: salarisadministratie is **in
> scope**, gefaseerd. Alle besluiten SB-1…SB-19b staan in `docs/BESLUITEN.md` §10 en zijn in dit document verwerkt
> (§20.1 geeft per besluit de uitkomst). Het voorbehoud van onderzoek bij SB-2 (afronding) en SB-7 (boekingsdatum) is
> na SF-20 en SF-21 opgeheven door SB-2b en SB-7b (20-10-2026); de uitzondering loonheffingen op I2 staat sinds SB-2c
> in `CLAUDE.md` §0.6. De operator ging akkoord met SF-1…SF-19 (SB-20). Waar dit document vóór de besluiten "VOORSTEL"
> zei, geldt nu de uitkomst in §20.1 en §20.2. Bij strijd tussen dit document en `docs/BESLUITEN-FISCAAL.md` §13 geldt
> het fiscale besluit.

---

## Inhoudsopgave

- [0. Hoe je dit document leest (voor de bouwagent)](#0-hoe-je-dit-document-leest-voor-de-bouwagent)
- [1. Samenvatting en onderzoeksuitkomst](#1-samenvatting-en-onderzoeksuitkomst)
- [2. Doel, scope en niet-doelen](#2-doel-scope-en-niet-doelen)
- [3. Wettelijk en fiscaal kader](#3-wettelijk-en-fiscaal-kader)
- [4. Concurrentieanalyse en feature parity](#4-concurrentieanalyse-en-feature-parity)
- [5. Gebruikers, rollen en rechten](#5-gebruikers-rollen-en-rechten)
- [6. Domeinmodel](#6-domeinmodel)
- [7. Rekenkern: van bruto naar netto](#7-rekenkern-van-bruto-naar-netto)
- [8. Verloning: de maandelijkse cyclus](#8-verloning-de-maandelijkse-cyclus)
- [9. Loonaangifte](#9-loonaangifte)
- [10. Integratie met de boekhouding](#10-integratie-met-de-boekhouding)
- [11. Levenscyclus van de medewerker](#11-levenscyclus-van-de-medewerker)
- [12. Bijzondere regelingen](#12-bijzondere-regelingen)
- [13. Documenten en uitvoer](#13-documenten-en-uitvoer)
- [14. Controles vóór en na de verloning](#14-controles-vóór-en-na-de-verloning)
- [15. Meldingen en salariskalender](#15-meldingen-en-salariskalender)
- [16. AI in de salarisadministratie](#16-ai-in-de-salarisadministratie)
- [17. Schermen en gebruikerservaring](#17-schermen-en-gebruikerservaring)
- [18. Privacy, beveiliging en bewaartermijnen](#18-privacy-beveiliging-en-bewaartermijnen)
- [19. Niet-functionele eisen en teststrategie](#19-niet-functionele-eisen-en-teststrategie)
- [20. Besluiten, open vragen en risico's](#20-besluiten-open-vragen-en-risicos)
- [21. Opdeling in bouwpakketten en prioriteiten](#21-opdeling-in-bouwpakketten-en-prioriteiten)
- [22. Bouwtaken voor de bouwagent](#22-bouwtaken-voor-de-bouwagent)
- [Bijlage A — Parameters 2026 en 2027 met bron](#bijlage-a--parameters-2026-en-2027-met-bron)
- [Bijlage B — Voorgestelde grootboekrekeningen](#bijlage-b--voorgestelde-grootboekrekeningen)
- [Bijlage C — User stories](#bijlage-c--user-stories)
- [Bijlage D — Bronnen](#bijlage-d--bronnen)
- [Bijlage E — Woordenlijst](#bijlage-e--woordenlijst)
- [Bijlage F — Verslag van de reviews](#bijlage-f--verslag-van-de-reviews)

---

## 0. Hoe je dit document leest (voor de bouwagent)

### 0.1 Leesvolgorde

1. `CLAUDE.md` (hoofdstuk 0, de invarianten §0.6 en de verificatieregels §6.2–§6.3).
2. Dit document §0–§2 (wat en waarom), daarna het hoofdstuk van je taak.
3. De taak zelf in §22. Elke taak noemt de paragrafen die je moet lezen.
4. De officiële bron die de taak noemt (Bijlage D). **De officiële bron gaat voor dit document** waar het om een
   rekenregel, een bedrag of een code gaat (`CLAUDE.md` §9, "Projectdocumentatie is een afgeleide, niet de bron").

### 0.2 Statuswoorden in dit document

| Woord | Betekenis |
|---|---|
| `MOET` | Wettelijke eis of harde productregel. Niet bouwen = taak niet af |
| `ZAL` | Productkeuze in dit ontwerp. Afwijken alleen met een besluit |
| `KAN` | Optioneel; staat in een latere prioriteit |
| `ONBEKEND` | Geen bron gevonden. **Niet invullen, niet schatten** (`CLAUDE.md` G3, G4) |
| `TE VALIDEREN` | Waarde staat in een bron, maar is nog niet door een tweede controle tegen die bron gegaan |
| `VOORSTEL` | Keuze van de regisseur die een besluit van de operator vraagt (§20) |

### 0.3 Harde regels voor de bouw (samenvatting; de volledige regels staan in `CLAUDE.md`)

| # | Regel | Grond |
|---|---|---|
| H1 | Geld is `Decimal` in Rust en `*_e4 INTEGER` in SQLite / `DECIMAL(18,4)` in MySQL. Nooit `f32`/`f64` | I1 |
| H2 | **Afronding volgt de officiële rekenregel (besluit SB-2b).** Waar de Rekenvoorschriften of het Handboek naar beneden, naar boven of op 5 decimalen afronden, doe je precies dat. Elders HALF_UP per regel. Zie §7.2 | I2, RV26 |
| H3 | Elke fiscale of wettelijke waarde komt uit een parametertabel met `geldig_van`/`geldig_tot` (Bijlage A, taak SAL-003). Nooit een getal in de code | I3, D6 |
| H4 | Een definitieve verloning is onveranderlijk. Een fout herstel je met een **correctierun** en een **verschilboeking** (§8.6), nooit door te overschrijven | I4 |
| H5 | De rekenkern bepaalt elk bedrag. AI suggereert nooit een bedrag | I5, I6 |
| H6 | Niets gaat naar buiten zonder menselijke bevestiging (`bevestigd: true`): geen loonaangifte, geen betaalbestand, geen loonstrook per e-mail | I7 |
| H7 | Alle gebruikerstekst is Nederlands, via i18n | I10 |
| H8 | Elke nieuwe tabel komt in de volledige export, de back-up, de archieftriggers en de migratietests | I11; `docs/ROUTE-1.0.md` punt 5 |
| H9 | Een gegeven dat de wet niet toestaat (bijvoorbeeld een ziektediagnose), bestaat niet als veld | AVG, §18 |
| H10 | Wat je niet kunt bouwen zonder externe partij (Digipoort, pensioenfonds, UWV, het portaal van de Belastingdienst), bouw je niet als nep. Je bouwt de eerlijke variant die dit document noemt | `CLAUDE.md` §3.11, G6, G7 |
| H11 | **Snapshots accepteert de reviewer, niet de bouwagent.** Een golden master is pas een test als de verwachte waarden uit een onafhankelijke bron komen (officiële tabel, voorbeeld uit het Handboek, handberekening van de regisseur, VTS). Anders is de status `ONBEKEND` | `CLAUDE.md` §6.1 (T10) |
| H12 | **Tests downloaden nooit.** Officiële bestanden worden één keer opgehaald, met URL, datum en SHA-256 vastgelegd, en als fixture gecommit | `CLAUDE.md` §6.2 |

### 0.4 Relatie met bestaande documenten

| Document | Wat het hier betekent |
|---|---|
| `FUNCTIONEEL-DESIGN.md` §1.2 | Zet salaris buiten scope. Wordt aangepast **na** besluit SB-1 (taak SAL-000) |
| `docs/KOPPELINGEN.md` §3, §8, §9 punt 5 | Payroll-koppelingen (Exact Salaris, bestand) blijven bestaan als **importroute** voor wie een extern salarispakket houdt (§10.9) |
| `docs/RECHTEN-MATRIX.md` §1, §4.2, §7 punt 7 | "Extra-meisbeveiliging op salarisgegevens" is nergens uitgewerkt. Dit ontwerp vult dat in voor salaris (§5) |
| `docs/CLOUD-SYNC-FUNCTIONAL-DESIGN.md` | Kent al het datadomein **Payroll**, standaard niet gedeeld (`crates/boekhoud-sync/src/domain.rs:26`). Salaris gebruikt dat domein (§10.11) |
| `docs/LARAVEL-BACKEND.md` §15.3 | Partnertriggers TR-17/18/19 wachten op een personeelsregister (F166). Dit ontwerp levert dat register, maar **stuurt niets naar de backend** (§18.6) |
| `docs/MELDINGSCENTRUM.md` | Krijgt de categorie *Salaris* (§15) |
| `docs/ROUTE-1.0.md` | De bouwtaken van dit ontwerp (§22) worden na SB-1 als V-taken overgenomen |
| `docs/BESLUITEN-FISCAAL.md` | Fiscale twijfelpunten uit dit ontwerp worden daar als besluit op onderzoek vastgelegd (§20.2) |

---

## 1. Samenvatting en onderzoeksuitkomst

### 1.1 De vraag

De operator vroeg op 20-10-2026: hebben we salarisadministratie al beschreven of gebouwd? Zo niet, schrijf een
volledig functioneel ontwerp dat volledig integreert met de rest van de software, met minimaal feature parity met
de markt, de wettelijke eisen, best practices, en een opdeling in prioriteiten voor de bouwagent.

### 1.2 Wat er al is (onderzocht in de code en de documenten, 20-10-2026)

**Antwoord: salarisadministratie is niet beschreven en niet gebouwd.** Er is alleen randwerk.

| Wat | Waar | Stand |
|---|---|---|
| Scope-uitsluiting | `FUNCTIONEEL-DESIGN.md:51` (§1.2), `docs/KOPPELINGEN.md:148` (§8) | Salaris is bewust **buiten scope v1** |
| Payroll als koppeling | `docs/KOPPELINGEN.md:18, :49–50, :164`; `docs/ROUTE-1.0.md:452` (V195, `EXTERN`) | Alleen genoemd, niet ontworpen of gebouwd |
| Grootboekrekeningen voor loon | `data/grootboekschema/grootboekschema-zzp.csv:48–49, :84–96`, `grootboekschema-mkb-uitbreiding.csv:28–44` | Bestaan (2200, 2210, 5000–5310, …); RGS-codes `te-valideren`; netto lonen te betalen, reserveringen en pensioen te betalen **ontbreken** (Bijlage B) |
| Personeel als getal | `migrations/sqlite/011_bedrijfsgegevens_medewerkers_regio.sql` | Alleen een **aantal** medewerkers; geen BSN, geen dienstverband |
| Betaalbestand | `crates/boekhoud-bank/src/pain001.rs` | Bibliotheek `pain.001.001.03` bestaat; **geen aanroep in de app** (V088b `OPEN`) |
| Salarisbatch in bankafschrift | `crates/boekhoud-bank/tests/camt.rs:114–119` | camt.053-batch met `PMNT/ICDT/SALA` wordt herkend |
| Datadomein cloudsync | `crates/boekhoud-sync/src/domain.rs:26–27` | `SyncDomain::Payroll`, standaard niet gedeeld |
| Rechten | `docs/RECHTEN-MATRIX.md:20–21, :117, :178` | "Extra-meisbeveiliging salaris" genoemd, **niet** uitgewerkt of gebouwd |
| Btw personeelsvoorzieningen | `crates/boekhoud-core/src/btw_aangifte.rs:1932–1938` (besluit RA-16) | Controlepunt P13 (€ 227 per werknemer) staat in de 21-puntencontrole, maar geeft `Uitkomst::Onbekend`: "de controle is nog niet gebouwd" |
| Loonheffingsberekening, loonaangifte, WKR, gebruikelijk loon | — | **Nergens** gevonden |

### 1.3 Wat dit ontwerp oplevert

Een **eigen, in de rekenkern geïntegreerde salarisadministratie** voor werkgevers met 1 tot ongeveer 50
medewerkers en voor de directeur-grootaandeelhouder (DGA). De kern:

1. **Rekenkern volgens de Rekenvoorschriften van de Belastingdienst**, getest tegen de officiële tabellen.
2. **Verloning per maand** (later per 4 weken) met concept, controle, goedkeuring, definitief, boeken en betalen.
3. **Loonaangifte** als volledig bericht volgens de gegevensspecificaties, met correcties, nul- en nihilaangifte. Het
   verzenden via Digipoort vraagt een PKIoverheid-certificaat en is daarom een latere stap; tot dan een eerlijke
   invulhulp voor Mijn Belastingdienst Zakelijk (§9.5).
4. **Volledige integratie met de boekhouding**: journaalpost per verloning, betaalbestand nettolonen, afdracht met
   betalingskenmerk, automatisch afletteren van de bank, aansluitcontroles, WKR-monitor uit het grootboek,
   jaarrekeningtoelichting en btw-correctie.
5. **Privacy by design**: BSN en ID-kopie versleuteld, geen ziektediagnose, bewaartermijnen per documentsoort.
6. **Dingen die de markt niet goed doet** (§4.3): uitleg per loonstrookregel, gebruikelijkloontoets voor de DGA
   met verwerking van fictief loon, WKR-monitor uit het eigen grootboek, correctie als verschilboeking zonder
   koppelingsgedoe, aansluiting aangifte–grootboek–bank in één scherm.

### 1.4 Wat de lezer moet weten over zekerheid

- Alle bedragen en percentages in dit document komen uit officiële bronnen die op 20-10-2026 zijn gelezen
  (Bijlage A, D). Ze staan **niet** in de code; ze gaan via taak SAL-003 naar `data/loon/` met status
  `te-valideren`, en worden daar letterlijk tegen de bron gecontroleerd (§0.7 D8, `CLAUDE.md` §6.1 punt 3).
- Voor 2027 zijn alleen de **Prinsjesdagversies** gepubliceerd. Die zijn voorlopig; de definitieve tabellen volgen
  (Tweede Kamerversie, december). Het product MOET met een nieuwe tabelversie overweg kunnen (§7.9).
- Wat niet gevonden is, staat als `ONBEKEND` in §20.3. Dat is geen verzuim; het mag niet worden ingevuld.

---

## 2. Doel, scope en niet-doelen

### 2.1 Doel

Een ondernemer met personeel, of een DGA, doet zijn salarisadministratie **in hetzelfde programma als de
boekhouding**, lokaal en offline, zonder koppeling en zonder abonnement per loonstrook, en met dezelfde
betrouwbaarheid als een gespecialiseerd salarispakket voor de situaties die we ondersteunen. Wat we niet
ondersteunen, zeggen we eerlijk vóór de gebruiker begint (§2.4).

### 2.2 Doelgroepen

| Segment | Typisch | Wat ze nodig hebben | Prioriteit |
|---|---|---|---|
| **DGA zonder personeel** | BV met alleen de DGA op de loonlijst | Gebruikelijk loon en fictief loon, maandelijkse aangifte, nulaangifte in maanden zonder loon, Zvw-inhouding, journaalpost, geen werknemersverzekeringen | P0 |
| **Eerste werknemer** | Zzp'er of kleine BV neemt iemand aan | Inrichting werkgever, één medewerker, loonstrook, aangifte, betalen, uitleg wat de wet vraagt | P0 |
| **Klein MKB (2–15)** | Winkel, horeca, bouw, dienstverlening | Vaste en variabele uren, vakantiegeld, verlof, ziekte, WKR, reiskosten, auto van de zaak | P0–P1 |
| **MKB (15–50)** | Met cao en pensioenfonds | Loonregeling met schalen en toeslagen (cao-light), pensioen, 4-wekenverloning, beslag | P1–P2 |
| **Accountant / boekhouder** | Verloont voor meerdere klanten | Multi-administratie, bulk aangifte, controles, rapporten | P2 |

**Bovengrens.** Het ontwerp is bedacht voor **maximaal 50 inkomstenverhoudingen per administratie**. Meer
mag technisch, maar wordt niet als ondersteund gemeld zonder prestatiemeting (§19.1).

**Geschiktheidscheck (P0).** Vóór de gebruiker iets invoert, toont het product één scherm "Is de salarisadministratie
in dit programma iets voor u?" met de vragen: sector (uitzend, overheid?), cao en verplicht pensioenfonds, uitkeringen
via de werkgever (zwangerschapsverlof, Ziektewet), medewerkers in het buitenland, meer dan 10 dienstverbanden
(aangiftekanaal, §9.5). Per antwoord: "ondersteund", "ondersteund vanaf versie …" of "niet ondersteund", met de reden.
Zo ontdekt niemand na een uur invoeren dat zijn situatie er niet in past.

### 2.3 In scope

Zie de volledige lijst in §21 (bouwpakketten). Kort: werkgeverinrichting, medewerkers en dienstverbanden,
looncomponenten, loonregelingen, verloning maand en 4 weken, witte en groene tabel, bijzondere beloningen,
herleidingsregels, premies werknemersverzekeringen en Zvw, WML-toets, vakantiegeld en -dagen, 13e maand,
loonstrook, loonstaat, jaaropgaaf, loonaangifte met correcties, betalen, journaalpost, WKR, reiskosten,
thuiswerken, auto en fiets van de zaak, verzuim en poortwachter-termijnen, uit dienst en transitievergoeding,
loonbeslag, pensioenregeling als component, LKV, 30%-regeling, DGA, rapporten, controles, meldingen.

### 2.4 Niet-doelen (bewust niet, met reden)

| Niet | Reden | Wat de gebruiker ziet |
|---|---|---|
| Uitzendbureaus en payrollbedrijven als werkgever | Eigen fasesystemen, sector 52, Wet allocatie arbeidskrachten; complex en buiten doelgroep | Bij sector 52 bij inrichting: "Deze sector ondersteunen we niet" (blokkerend) |
| Overheidswerkgevers (Ufo, eigenrisicodrager WW) | Andere premies | Blokkerend bij inrichting |
| Zeevarenden, artiesten- en beroepssportregeling, aannemers van werk, thuiswerkers, sekswerkers (opting-in) | Aparte tarieven en regels | Blokkerend per medewerker met uitleg |
| Grensarbeiders met een andere heffingsstaat dan Nederland, sociale zekerheid buiten NL (A1-verklaring) | Verdragstoepassing per land | Blokkerend per medewerker |
| Eigenrisicodrager ZW of WGA | Uitkeringen zelf betalen, aparte administratie; niet onderzocht (`ONBEKEND`) | Waarschuwing; de premie Whk blijft het beschikkingspercentage dat de gebruiker invoert |
| UWV-uitkeringen die de werkgever doorbetaalt (Wazo-zwangerschapsverlof, Ziektewet-vangnet, WGA) — **in P0** | Aparte rubrieken (AWf-/Aof-uitkering), hoge Aof-premie, per 2027 de samenvoegbepaling met twee inkomstenverhoudingen en geen arbeidskorting over het uitkeringsdeel (HB26 §7.2, §7.5; NB27) | P0: blokkerend in de geschiktheidscheck en bij invoer ("Uitkeringen via de werkgever ondersteunen we nog niet; laat het UWV rechtstreeks aan de werknemer betalen"). P1: bouwen (§12.12) |
| Pensioenaangifte rechtstreeks naar een fonds (UPA) | Fondsspecifiek; vraagt aansluiting per fonds (`ONBEKEND`) | Overzicht per fonds om over te nemen (§12.7) |
| Een volledige cao-bibliotheek | Er is geen open, volledige en machineleesbare bron van alle cao-tabellen; de concurrentie koopt dit in. Wel open (onderzoek 20-11-2026, `docs/KENNISBANK-BRONNEN.md` §3.1b): de avv-bepalingen met loontabellen in de Staatscourant als XML, HTML en PDF (opname in de kennisbank: KENNIS-12), de laagste loonschaal per cao (SZW, CC-0) en de CBS-codelijst cao's | Loonregeling met schalen, toeslagen en percentages die de gebruiker invult (§12.8) |
| Volledig HR-pakket (werving, beoordelingen, opleidingsbudget) | Niet de kern | — |
| Medewerkersportaal in de cloud in v1 | Vraagt cloudidentiteit (CS-1, nog geen besluit) | Loonstrook als PDF; later portaal (§17.7) |
| Loonbeslag berekenen (beslagvrije voet zelf uitrekenen) | De deurwaarder stelt de beslagvrije voet vast (Rv art. 475da, 475g) | De gebruiker voert de vastgestelde beslagvrije voet in (§12.5) |

---

## 3. Wettelijk en fiscaal kader

Dit hoofdstuk zegt **wat** de wet vraagt en **wat dat voor het product betekent**. De getallen staan in Bijlage A,
met bron. Afkortingen: RV26 = Rekenvoorschriften geautomatiseerde loonadministratie 2026 (versie 2); HB26 =
Handboek Loonheffingen 2026 (maart 2026); CB26 = Cijferbijlage Nieuwsbrief Loonheffingen 2026 (uitgave 4,
25-06-2026); GS27 = Gegevensspecificaties aangifte loonheffingen 2027 v2.0; NB26/NB27 = Nieuwsbrief Loonheffingen
2026/2027. Volledige URL's in Bijlage D.

### 3.1 Loonheffingen (Wet op de loonbelasting 1964)

| Onderwerp | Wat de wet vraagt | Gevolg voor het product | Bron |
|---|---|---|---|
| Inhoudingsplicht | Werkgever houdt loonbelasting/premie volksverzekeringen (LB/PH) in en draagt af | Rekenkern §7; aangifte §9 | Wet LB; HB26 |
| Tabellen zijn bindend | "De tabellen zijn bindend"; de formule mag alleen als hij hetzelfde geeft. Bij Lmax is € 0,01 verschil toegestaan | Rekenkern volgt RV26 exact; testorakel = officiële tabellen (§19.3) | RV26 h2 |
| Witte en groene tabel | Wit voor loon uit tegenwoordige arbeid (met arbeidskorting); groen voor loon uit vroegere arbeid (zonder arbeidskorting) | Tabelkleur per looncomponent/inkomstenverhouding | RV26; HB26 |
| Tijdvakken | Kwartaal, maand, 4 weken, week, dag (factor 4/12/13/52/260) | Maand (P0) en 4 weken (P1); week/dag/kwartaal alleen als **tabel** voor herleiding, niet als aangiftetijdvak | RV26 tabel 1b |
| Tabel bijzondere beloningen | Voor vakantiegeld, bonus, 13e maand. Het "jaarloon" is het loon over het **vorige kalenderjaar** | Apart rekenpad (§7.6) met opgeslagen jaarloon vorig jaar | RV26 h3 |
| Loonheffingskorting | Alleen op **schriftelijk, gedateerd en ondertekend verzoek** van de werknemer; bij één werkgever tegelijk | Vinkje met datum en bewijsdocument (opgaaf gegevens) | HB26 §2.3.2, §24.1 |
| Anoniementarief | 52% als naam, adres, woonplaats of BSN ontbreekt, de identiteit niet is vastgesteld, of een vreemdeling geen geldige verblijfs- of tewerkstellingsvergunning heeft. Dan ook **geen** maximumpremieloon en geen maximumbijdrageloon Zvw; herstel binnen hetzelfde jaar via correcties mag | Geen blokkade: het product past het anoniementarief automatisch toe en meldt het (rood) | HB26 §2.3.1, §2.6, h8 |
| Herleidingsregels | Situaties A–F (< AOW) en G–L (AOW+) bij gedeeltelijke heffingsplicht | P1; substitutiewaarden uit de bijlage | RV26 h7–9 |
| Jonggehandicaptenkorting | Niet in de tabellen; zelf per tijdvak aftrekken | Vast bedrag per tijdvak uit parameters | RV26 tabel 13 |
| AOW-leeftijd | 67 jaar voor 2024–2027; AOW-kolom vanaf de 1e van de maand waarin die leeftijd wordt bereikt | Leeftijdsgroep per tijdvak automatisch | HB26 §2.3.2, §9.3.1 |
| Loonstaat | Eén loonstaat per dienstbetrekking (bij voorkeur per IKV), met vaste kolommen (model loonstaat) | Loonstaat is een **afgeleid rapport** uit de definitieve verloningen (§13.3) | HB26 §3.2.1; model loonstaat |
| Opgaaf gegevens | Naam, BSN, adres, woonland, geboortedatum, verzoek loonheffingskorting; vóór de eerste werkdag; gedateerd en ondertekend (QES/AES mag) | Formulier in het product, ondertekend te uploaden of digitaal te accorderen (§11.1) | HB26 §2.2–2.3 |
| Identiteit | Leesbare kopie van een geldig ID (voor- en achterkant als BSN op de achterkant staat) **vóór de eerste werkdag** in de loonadministratie; boete tot € 6.709. Bij een vreemdeling ook aard, nummer en een **afschrift** van de verblijfs- of tewerkstellingsvergunning (of het verblijfsdocument met 'arbeid vrij toegestaan') | Verplichte documenten per medewerker; zonder: anoniementarief + rode melding | HB26 §2.2, §2.6; Wet LB art. 28 lid 1f, art. 29 lid 1 |
| Eerstedagsmelding | Alleen als de Belastingdienst die heeft opgelegd; anders niet sturen | Geen functie; wel een vinkje "EDM opgelegd" met waarschuwing (`KAN`, P3) | HB26 §2.4 |
| Bewaarplicht | Loonadministratie 7 jaar; ID-kopie, opgaaf gegevens en beschikkingen 5 kalenderjaren na einde dienstverband | Bewaartermijnmotor (§18.4) | HB26 §3.5.2 |
| Jaaropgaaf | Na afloop van het jaar aan elke werknemer; verplichte velden; vrije vorm | §13.2 | HB26 h15; Wet LB art. 28 lid 1e |
| Correcties | Een losse correctie binnen 8 weken na ontdekking; zolang de aangiftetermijn van het laatste tijdvak van het vorige jaar loopt, gaat een correctie over dat jaar mee in (een nieuwe) aangifte over dat laatste tijdvak; correcties zijn mogelijk tot en met 31 maart van het zesde jaar erna (in 2027: 2021–2026) (**besluit SF-16**) | §9.6 | HB26 h14, §14.2.4, §14.4.2; GS27 §2.4.2. "Wet LB art. 28a" is **niet** nagelezen en geen grondslag (SF-16) |
| Genietingsmoment (loon-in) | Loon wordt genoten bij betaling; een **nabetaling** geeft u aan in het tijdvak van betaling (loon-in). Loon-over (aangeven in het tijdvak waarop het betrekking heeft) mag alleen binnen hetzelfde kalenderjaar en bij een bestendige gedragslijn; over een vorig jaar altijd loon-in | Systematiek is een werkgeverinstelling met historie (§6.2); nabetaling ≠ correctie (§8.6) | HB26 r. 8900–9020 (h9) |

### 3.2 Premies werknemersverzekeringen en Zvw (Wfsv, Zvw)

| Onderwerp | Wat de wet vraagt | Gevolg | Bron |
|---|---|---|---|
| AWf laag/hoog | Laag alleen bij een **schriftelijk** contract voor **onbepaalde tijd** dat **geen oproepovereenkomst** is; het contract MOET in de loonadministratie zitten | Drie indicaties per contract; zonder contractdocument: hoog | HB26 §7.2 |
| Altijd laag | BBL zonder uitzendbeding; < 21 jaar met ≤ 48 uur (4 wk) / ≤ 52 uur (maand); uitkeringen via werkgever | Automatisch | HB26 §7.2 |
| AWf herzien | Terug naar hoog bij (1) einde dienstbetrekking ≤ 2 maanden na start, (2) meer dan 30% extra verloonde uren in het kalenderjaar (niet bij gemiddeld > 30 uur/week) | Herzieningscontrole bij uitdienst en bij jaareinde (§7.7, §11.4) | HB26 §7.2 |
| Aof laag/hoog | Laag voor kleine werkgever (premieloon t−2 ≤ 25 × gemiddeld premieloon) | Werkgeversklasse als instelling per jaar (§6.2) | CB26 tabel 9; HB26 h7 |
| Wko-opslag | 0,50% bovenop Aof-grondslag | Parameter | CB26 |
| Whk | Gedifferentieerd per werkgever via beschikking (november); kleine werkgever: sectorpremie | Gebruiker voert het beschikkingspercentage per jaar in; zonder beschikking bij een kleine werkgever: terugval op de sectorpremie met melding (§14 SC-05) | CB26 tabel 10; HB26 §7.6.7 |
| Maximum premieloon | Per tijdvak; geldt ook als maximum bijdrageloon Zvw | Parameter; VCR (hieronder) | CB26 |
| Voortschrijdend cumulatief rekenen (VCR) | Premies werknemersverzekeringen en Zvw MOETEN met VCR, **per werknemer over alle inkomstenverhoudingen bij deze werkgever heen** (niet per IKV); het jaarmaximum is een absoluut maximum; cumulatief Zvw-loon nooit negatief; zonder tijdvakloon geen heffingsruimte | Drie VCR-reeksen per werknemer per jaar (werknemersverzekeringen, Zvw-werkgeversheffing, Zvw-inhouding), aanwas evenredig verdeeld over de IKV's (§7.5, **besluit SF-1**) | HB26 h5–6 (§6.2 uitgangspunten d, h, i; §6.3); W-WFSV art. 17 lid 3 |
| Zvw | Werkgeversheffing 6,10% (standaard) of ingehouden bijdrage 4,85% (o.a. een DGA die niet verzekerd is voor de werknemersverzekeringen) | Zvw-code per IKV; DGA zonder verzekeringsplicht standaard 'inhouding' (§12.9) | CB26; HB26 §8.2.2, r. 13853 |

### 3.3 Loonaangifte

| Onderwerp | Wat de wet vraagt | Gevolg | Bron |
|---|---|---|---|
| Aanmelding | Formulier "Melding Loonheffingen Aanmelding Werkgever"; loonheffingennummer = RSIN/BSN + `L` + 2 cijfers | Veld met elfproef op de eerste 9 cijfers (GS27 regel 0014.1) | HB26 §2.1; GS27 §3.2 |
| Aangifteplicht | Ook zonder loon: nihilaangifte (geen werknemers) of nulaangifte (wel werknemers, geen loon) | Beide ondersteund (§9.4) | HB26 §13.2.3 |
| Kanaal | Digitaal. Online via Mijn Belastingdienst Zakelijk (max. 10 IKV's per loonheffingennummer; DigiD of eHerkenning) of via software over **Digipoort** (PKIoverheid-servercertificaat) | Fase 1: invulhulp voor het portaal + XML-bestand; fase 2: Digipoort (§9.5) | HB26 §13.2.1 |
| Tijdvak en termijn | Maand of 4 weken. Maand: aangifte én betaling uiterlijk de laatste dag van de volgende maand. 4 weken: één maand na het einde van het tijdvak. Aangifteperiode 1 begint altijd op 1 januari en periode 13 eindigt op 31 december, en kan dus afwijken van de loonperiode (53e week) | Termijnen **alleen** uit `TijdvakCodesAangifteBetaalDatums` per jaar (§15); loon- en aangifteperiode apart gemodelleerd (§6.6) | HB26 h13; ODB27 |
| Inhoud | Collectief deel in hele euro's (mag in het voordeel van de werkgever worden afgerond); nominatief deel per IKV met 2 decimalen | §9.3 | HB26; GS27 0318 |
| Correcties | Binnen termijn: nieuwe volledige aangifte; zelfde jaar na termijn: correctie in volgende aangifte; vorig jaar zolang de termijn van het laatste tijdvak loopt: via de aangifte over dat laatste tijdvak; daarna: losse correctie met de specs van dat jaar, één bericht per jaar, zonder saldo (**SF-16**) | §9.6 | HB26 h14, §14.4.2; GS27 §2.3–2.4 |
| Certificering software | **Geen** verplichte certificering gevonden; vrijwillig testen via de ValidatieTestService (VTS) | Testplan met VTS (§19.3) | HB26; ODB27 VTS |

### 3.4 Werkkostenregeling (WKR)

| Onderwerp | Wat de wet vraagt | Gevolg | Bron |
|---|---|---|---|
| Vrije ruimte | 2,00% van de fiscale loonsom tot € 400.000, daarboven 1,18% (2026); 2027: 2,16% over de eerste schijf | Parameter; berekening op jaarbasis (§12.2) | CB26 tabel 13; NB26 §16.5 |
| Eindheffing | 80% over het meerdere; geen premies | Collectieve rubriek in de aangifte | CB26 |
| Moment | Uiterlijk in de aangifte over het **2e tijdvak** van het volgende jaar | Melding + jaarwerk (§15) | HB26 §10.1.6 |
| Gerichte vrijstellingen | O.a. reiskosten € 0,25/km (2026, met terugwerkende kracht, was € 0,23), thuiswerken € 2,45/dag; per werknemer vastleggen | Looncomponenten met vrijstellingssoort (§6.5) | CB26 uitg. 4; HB26 §3.3.2 |
| Gebruikelijkheidstoets | Maximaal 30% afwijking van wat gebruikelijk is; tot € 2.400 per persoon per jaar geldt als gebruikelijk | Parameter; waarschuwing boven de drempel, geen blokkade | CB26; HB26 r. 3127–3136 |
| Concernregeling | ≥ 95% belang; vrije ruimte over totale concernloonsom | P3 (vraagt meerdere administraties) | HB26 h22 |

### 3.5 Arbeidsrecht met gevolgen voor de verloning (BW Boek 7, WML)

| Onderwerp | Wat de wet vraagt | Gevolg | Bron |
|---|---|---|---|
| Minimumloon | Alleen nog een **uurloon** (sinds 2024); per leeftijd; wijzigt 1-1 en 1-7; jeugdstaffel wijzigt per 1-1-2027 | WML-toets per IKV per tijdvak (§7.8); parameters met geldigheid | WML art. 8; Stb. 2026, 279 |
| Wat telt mee voor WML | Wel: basisloon, overwerk, toeslagen, vaste provisie. Niet: vakantiebijslag, winstdeling, eenmalige uitkeringen, onkostenvergoedingen, eindejaarsuitkering, transitievergoeding, spaarloon | Vlag `telt_mee_voor_wml` per looncomponent | WML art. 6 lid 1 en art. 7; Rijksoverheid (opbouw minimumloon) |
| Geen inhouding onder WML | Het minimumloon mag niet worden verlaagd door inhoudingen of verrekening, behalve: pensioenpremie (WML art. 13 lid 2) en verrekening van een vooraf schriftelijk afgesproken voorschot (art. 13 lid 3; BW 7:632 lid 2). Beslag wordt begrensd door de beslagvrije voet, niet door de WML | Controle SC-21 met uitzonderingen per soort inhouding (§14) | WML art. 13; BW 7:632; Rv 475b |
| Vakantiebijslag | Minimaal 8%; uitbetalen in **juni** over de periode tot en met 31 mei, tenzij schriftelijk anders (minimaal 1× per jaar); bij einde dienstverband volledig | Reservering per tijdvak; uitbetalingsmoment per regeling (§12.3) | WML art. 15–17 |
| Loonstrook | Bij elke betaling een schriftelijke of elektronische opgave met de verplichte inhoud; niet nodig als er niets veranderde; elektronisch alleen met **uitdrukkelijke instemming**, en de werknemer moet hem kunnen opslaan en later inzien (ook na uitdienst) | §13.1; instemming vastleggen met datum | BW 7:626 lid 1–4 |
| Betaling van het loon | Uiterlijk op de afgesproken dag; bij te late betaling heeft de werknemer recht op een wettelijke verhoging (5% per dag vanaf de 4e werkdag, daarna 1%, max. 50%) | Melding als de betaaldatum na de uiterste betaaldag ligt; het product berekent de verhoging niet (de rechter kan matigen) | BW 7:623, 7:625 |
| Vakantiedagen | Wettelijk 4× de arbeidsduur per week; vervallen 6 maanden na het jaar, **tenzij** de werknemer ze redelijkerwijs niet kon opnemen (de werkgever moet actief informeren en aansporen, HvJ EU C-684/16); bovenwettelijk verjaart na 5 jaar; opbouw tijdens ziekte, zwangerschapsverlof en betaald ouderschapsverlof, niet tijdens onbetaald ouderschapsverlof; uitbetalen bij einde tegen het loon over een tijdvak (incl. structureel variabel loon) | Twee saldi met eigen vervalregel; opbouwregel per afwezigheidssoort (§12.4) | BW 7:634–642 |
| Ziekte | 70% loondoorbetaling 104 weken, eerste 52 weken minimaal WML; maar 6 weken bij AOW-leeftijd; verlenging bij loonsanctie of vrijwillige verlenging; max. 2 **bedongen** wachtdagen, niet opnieuw bij samentelling; periodes tellen samen bij < 4 weken onderbreking; loon kan worden opgeschort of geweigerd (met kennisgeving) | Verzuimregistratie met loonregel en instelbare einddatum (§12.6) | BW 7:629 lid 1, 2, 3, 6, 7, 9, 10, 11 |
| Poortwachter | Probleemanalyse binnen 6 weken; plan van aanpak binnen 2 weken na het oordeel van de bedrijfsarts; ziekmelding UWV uiterlijk na 42 weken; eerstejaarsevaluatie; de **werknemer** vraagt WIA aan (uiterlijk week 93), de werkgever levert het re-integratieverslag. Termijnen mogen gemotiveerd afwijken | Termijnmotor relatief aan ingevoerde data (§15) | Regeling procesgang art. 2–6; ZW art. 38; WIA art. 64 |
| Ziek uit dienst | Eindigt het dienstverband tijdens ziekte, dan meldt de werkgever dat op de laatste dag bij het UWV; bij ≥ 6 weken ook een re-integratieverslag met afschrift aan de werknemer | Blokkerende melding bij uitdienst met open verzuim (§11.4) | ZW art. 38 lid 2; Regeling procesgang art. 6 lid 2 |
| Wet arbeid en zorg | Zwangerschaps- en bevallingsverlof (geen loon; UWV-uitkering, eventueel via de werkgever), geboorteverlof 1 week 100%, aanvullend geboorteverlof en betaald ouderschapsverlof (UWV), kortdurend zorgverlof 70%, calamiteitenverlof 100% | Verlofsoorten met doorbetaalregel (P1, §12.4); uitkering via de werkgever P1 (§12.12) | Wazo; BW 7:629 lid 4; WML art. 15 |
| Privacy verzuim | Alleen: telefoon/verpleegadres, verwachte duur, lopende afspraken, vangnet ja/nee, bedrijfsongeval, verkeersongeval met aansprakelijke derde. **Nooit diagnose of aard** | Velden beperkt tot deze lijst (H9) | Beleidsregels AP (BWBR0037896) |
| Transitievergoeding | 1/3 maandloon per dienstjaar, pro rata; max € 102.000 of één jaarsalaris (2026); maandloon inclusief vakantiebijslag, vaste eindejaarsuitkering en structurele toeslagen, variabel loon over 3 jaar (Besluit loonbegrip vergoeding aanzegtermijn en transitievergoeding, Stb. 2014, 538; **SF-17**); samentelling eerdere contracten; uitzonderingen (lid 7). **Fiscaal:** loon uit vroegere dienstbetrekking, groene tabel bijzondere beloningen (tabelcode 020), aparte IKV (code 62), geen premies werknemersverzekeringen, Zvw K of M rond de AOW-leeftijd (**SF-17, SF-17b**). Idem aanzegvergoeding (alleen art. 2 van het besluit) | Calculator met volledige invoer (§11.4) | BW 7:673 lid 2–7; 7:668 lid 3; HB26 r. 8079, 9093, 24900 |
| Ketenregeling en aanzegging | > 36 maanden of > 3 contracten (tussenpozen ≤ 6 maanden) = onbepaalde tijd; aanzeggen ≥ 1 maand vooraf | Contractregister met teller en melding (§11.3) | BW 7:668, 7:668a |
| Oproepkrachten | Na 12 maanden binnen 1 maand een aanbod vaste uren (zolang dat niet is gedaan: loon over die uren); minimaal 3 uur loon per oproep (ook bij < 15 uur/week zonder vaste tijden); loon bij intrekken of wijzigen van een oproep binnen 4 dagen | Mutatiesoorten en controles (P1/P2) | BW 7:628a lid 1, 3, 5, 8 |
| Loonbeslag | Beslagvrije voet vastgesteld door de deurwaarder; beslag gaat vóór verrekening van voorschotten en andere netto-inhoudingen; onkostenvergoedingen vallen buiten de grondslag; samenloop via coördinerende deurwaarder; **derdenverklaring binnen 2 weken na beslag** (anders kan de werkgever voor het hele bedrag worden veroordeeld); beslag op een nabetaling alleen voor zover het bij tijdige betaling zou hebben gegolden | §12.5 | Rv art. 475a–475h, 476a, 477a, 478; BW 7:632 |
| Pensioen | Verplichtstelling bedrijfstakpensioenfonds; Wtp-transitie uiterlijk 1-1-2028; werkgever moet melden of de werknemer deelneemt | Pensioenregeling als component met geldigheid (§12.7) | Wet Bpf 2000; BW 7:655 |
| Loontransparantie (EU 2023/970) | Wetsvoorstel 36.949, beoogd per 1-1-2027; nog niet aangenomen. Voor **alle** werkgevers: op verzoek binnen 2 maanden informatie over het eigen loonniveau en het gemiddelde per categorie naar geslacht, jaarlijks melden dat dat recht bestaat (art. 10b); rapportage pas vanaf 100 werknemers (art. 10c) | Informatie op verzoek P3, pas na inwerkingtreding (§12.11) | Kst. 36949-2 |

### 3.6 Privacy (AVG, UAVG, Wabb)

| Onderwerp | Regel | Gevolg | Bron |
|---|---|---|---|
| BSN | Alleen gebruiken voor de wet die het voorschrijft (loonheffingen, UWV, pensioen) | Gemaskeerd in de UI; nergens anders gebruikt; niet in logs | UAVG art. 46; Wet LB art. 29 |
| Gezondheidsgegevens | Alleen binnen UAVG art. 30 en de AP-beleidsregels | Zie §3.5 privacy verzuim | UAVG art. 30 |
| Bewaren | 7 jaar loonadministratie; 5 kalenderjaren na einde voor ID en opgaaf; verzuimadministratie max. 2 jaar na einde dienstverband | Bewaartermijnmotor met verwijderwerkstroom (§18.4) | HB26 §3.5.2; AP-beleidsregels §6.1 |
| Verwerkersovereenkomst | Een accountant die voor de klant verloont is verwerker (art. 28 AVG); bij cloudsync is ook de opslagaanbieder (sub)verwerker, mogelijk met doorgifte buiten de EU | Melding bij het uitnodigen van een accountant voor salaris (§5.4); salarisdomein niet naar een opslagaanbieder zonder melding en vestigingsland (§10.11) | AVG art. 28, hoofdstuk V |
| Informatieplicht | Medewerkers moeten weten welke gegevens de werkgever verwerkt | Privacyverklaring voor medewerkers als sjabloon (P1, §18.7) | AVG art. 13 |
| Opslagbeperking | Gegevens niet langer bewaren dan nodig, als standaard | Bewaartermijnmotor met voorstel tot verwijderen of pseudonimiseren als **standaard** (§18.4) | AVG art. 5 lid 1e, art. 25 |

---

## 4. Concurrentieanalyse en feature parity

### 4.1 Wie wat heeft (onderzoek 20-10-2026)

**Hoofdbevinding.** e-Boekhouden, Moneybird, Rompslomp en (voor zover gevonden) MoneyMonk en Twinfield hebben
**geen eigen salarisadministratie**; ze koppelen aan Employes, Nmbrs, Loket of Loon en importeren de
loonjournaalpost. Jortt en SnelStart (alleen Accountant Pro) hebben er wel een. Exact Online en AFAS hebben een
volledig eigen pakket. Bronnen in Bijlage D (C1–C36).

Legenda: ✅ aanwezig volgens bron · ❌ volgens bron afwezig · `?` niet gevonden (geen "nee").

| Functie | Nmbrs | Loket | Exact | AFAS | Employes | Jortt | SnelStart AP | **Wij** (prioriteit) |
|---|---|---|---|---|---|---|---|---|
| Loonstrook + portaal | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (portaal ?) | ✅ PDF P0; portaal (MP-9) |
| App voor medewerker | ✅ | ? | ✅ | ✅ | ✅ | ? | ? | P3 |
| Loonaangifte vanuit het pakket | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | **Achterstand:** P0 alleen invulhulp (overtypen) + XML; rechtstreeks indienen pas na SB-10 (onderzoek P1, bouwen P2) |
| Cao-ondersteuning | ✅ | ✅ | ✅ (150) | ✅ (200+) | ✅ | ❌ | deels | Loonregeling (cao-light) P1 |
| Pensioenaangifte | ✅ | ? | ✅ | ? | ✅ | ❌ | ? | Overzicht P1; UPA niet |
| Journaalpost naar boekhouding | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | **Geïntegreerd**, P0 |
| SEPA-betaalbestand nettolonen | ? | ✅ | ✅ | ? | ✅ | ✅ | ? | P0 |
| WKR | ✅ | ? | ✅ | ? | ? | ✅ | ? | P1 + monitor uit grootboek |
| Verlof en verzuim | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ? | P1 |
| Onboarding / workflows | ✅ | ✅ | ? | ✅ | ✅ | ? | ? | P0 indienstwizard |
| Digitaal ondertekenen | ✅ | ? | ? | ? | ✅ | ? | ? | Niet in v1: documenten worden buiten het product ondertekend en geüpload (§11.1) |
| Declaraties | ✅ | ✅ | ? | ✅ | ✅ | ? | ? | P2 via Bon scannen |
| Uren importeren | ? | ✅ | ✅ | ✅ | ✅ | handmatig | ? | P1 CSV; later uit urenmodule |
| Reserveringen vakantiegeld / 13e maand | ? | ? | ✅ | ? | ? | ✅ | ? | P0 / P1 |
| LKV | ? | ? | ? | ? | ? | ? | ? | P2 |
| AWf-herziening automatisch | ? | ? | ✅ | ? | ? | ? | ? | P1 |
| Transitievergoeding berekenen | ? | ? | ? | ? | ? | ❌ | ? | P1 |
| Loonbeslag | ? | ? | ? | ? | ? | ✅ | ? | P1 |
| Auto van de zaak | ? | ? | ✅ | ? | ? | ✅ | ? | P1 |
| 30%-regeling | ✅ | ? | ✅ | ? | ? | ❌ | ? | P2 |
| DGA-pakket | ? | ? | ? | ? | ✅ | ✅ | ✅ | **P0** |
| Gebruikelijkloontoets | ? | ? | ? | ? | ? | ❌ | ? | **P0** (onderscheidend) |
| Jaaropgaaf | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ? | P0 |
| Correcties met terugwerkende kracht | ? | ✅ | ✅ | ✅ | ? | ? | ? | P0 (zelfde jaar), P1 (vorige jaren) |
| Controles vóór de run | ✅ | ✅ (250+) | ✅ | ✅ (130+) | deels | ? | ? | P0 (§14), uitbreidbaar |
| Bruto-netto / proforma | ✅ | ? | ✅ | ? | ✅ | ? | ✅ | P1 scenario's + netto-naar-bruto (bruteren) |
| Audittrail met waarom | ? | ? | ✅ | ✅ | deels | ? | ? | P0 |
| Rapporten | ✅ | ✅ | ✅ | ✅ | ✅ | ? | deels | P0–P1 |
| Multi-administratie / accountant | ✅ | ✅ | ✅ | ✅ | ✅ | ? | ✅ | P1 overzicht over administraties; P2 bulk |
| API | ✅ | ? | ✅ | ? | ✅ | ? | ? | P3 (via bestaande API-ontwerp) |
| AI | ✅ | ✅ | ? | ✅ | ? | ? | ? | P2, alleen uitleg en signalen (§16) |
| Salarisbenchmark | ? | ✅ | ? | ? | ? | ? | ? | Niet (geen betrouwbare bron) |

### 4.2 Klachten en wensen in de markt (en ons antwoord)

| Klacht of wens | Bron | Ons antwoord |
|---|---|---|
| Correcties via een koppeling zijn lastig: oude journaalpost handmatig weg, nieuwe importeren | C24, C26 | Correctie is automatisch een verschilboeking met verwijzing naar de gecorrigeerde verloningen (§8.6, §10.2) |
| Grootboekmapping loopt uit de pas, er wordt niets geboekt | C28 | Mapping zit in hetzelfde programma; controle vóór definitief maken (§14, controle SC-40) |
| Loonstrook te summier, medewerker snapt inhoudingen niet | C25 | Uitleg per regel: welke tabel, welke grondslag, waarom anders dan vorige maand (§13.1.3) |
| Geen app of overzicht voor de werkgever | C25 | Kerncijfers en goedkeuren in de telefoon-metgezel (P2, alleen lezen + akkoord, §10.12) |
| Inlog- en 2FA-frictie, storingen na updates | C34 | Lokaal en offline; geen inlog bij een dienst nodig |
| Geen gepubliceerde prijzen, minimum van 10 medewerkers | C7, C14 | Onderdeel van het product; geen minimum (prijsbeleid is geen onderdeel van dit ontwerp) |
| Cao-dekking is de grootste foutbron | C7 | Eerlijk: geen cao-bibliotheek; loonregeling met controle en waarschuwing (§12.8) |
| Overstappen het best per 1 januari; testverloning en vergelijken | C3, C7, C36 | Proefverloning naast de oude loonstrook (§11.6) en beginstanden voor overstap gedurende het jaar (P1) |

### 4.3 Waarmee we beter zijn dan de markt (voorstel)

| # | Functie | Waarom het beter is | Prioriteit |
|---|---|---|---|
| D1 | **Geïntegreerd in de rekenkern**: geen koppeling, geen import | Geen mappingfouten; correcties zijn verschilboekingen met verwijzing (I4) | P0 |
| D2 | **Uitleg per loonstrookregel** ("Waarom dit bedrag?") | Rekenkern levert per bedrag het rekenpad; vaste oorzakenlijst en sjablonen (§17.4a); deterministisch, geen AI nodig | P0 (scherm en loonstrook) |
| D3 | **Gebruikelijkloontoets voor de DGA** met jaarprognose, voorstel "verhoog het loon vanaf maand X" en verwerking van fictief loon in de laatste aangifte | Voor zover gevonden toont geen concurrent dit expliciet (niet getest); risico op naheffing voor de DGA | P0 |
| D4 | **WKR-monitor uit het eigen grootboek** | Kosten die al geboekt zijn tellen mee; vrije ruimte gedurende het jaar zichtbaar | P1 |
| D5 | **Aansluitcontrole aangifte ↔ grootboek ↔ bank** | Saldo "loonheffingen te betalen" moet gelijk zijn aan de aangifte; zichtbaar in één scherm | P0 |
| D6 | **Lokaal**, met volledige export | Privacy; geen afhankelijkheid van een dienst. Let op: aangifte en betaling gaan toch online, dus "offline" is hier minder waard dan elders | P0 |
| D7 | **Scenario's**: wat kost een extra medewerker of een loonsverhoging, inclusief werkgeverslasten | Rekenkern op proefgegevens | P1 |
| D8 | **Wat-verandert-er-per-1-januari-overzicht** per medewerker (oud vs. nieuw netto) | Gebruikers worden in januari verrast; dit maakt het zichtbaar vóór de run | P1 |
| D9 | **Controles als data** (`data/loon/controles.csv`) met bron per controle, net als de 21 btw-controlepunten | Uitbreidbaar en controleerbaar | P0 |
| D10 | **Minder overtypen**: de invulhulp toont standaard alleen wat afwijkt van vorige maand; "kopieer vorige maand" bij de mutaties met één klik | Antwoord op het grootste nadeel van kanaal A (§9.5) | P0 |
| D11 | **Maandafsluitkaart** met de drie deadlines (loonstrook, aangifte, afdracht) en de aansluiting | Eén overzicht in plaats van drie schermen | P0 |
| D12 | **Telefoon als goedkeurknop** (alleen akkoord) — alleen zinvol bij meer dan één gebruiker | Wens "werkgeversapp" | P2 |

---

## 5. Gebruikers, rollen en rechten

### 5.1 Uitgangspunt

Salarisgegevens zijn bijzonder gevoelig. De bestaande rechtenmatrix (`data/rechten/rechtenmatrix.csv`, 45
modules × 7 rollen) heeft geen salarismodule. **Besluit SB-4 (20-10-2026, expert-review van het rechtenmodel
verplicht):** vijf nieuwe modules, de **boekhouder krijgt standaard toegang**, en er komt een nieuwe rol
**Salarisadministratie** voor iemand die alleen de salarissen doet.

| Module (nieuw) | eigenaar | boekhouder | salarisadministratie (nieuw) | verkoop | uren | accountant | lezer | auditor |
|---|---|---|---|---|---|---|---|---|
| Salaris — Medewerkers | L,S,V | L,S | L,S | — | — | L,S | — | — |
| Salaris — Verloning | L,S,A | L,S,A | L,S,A | — | — | L,S,A | — | — |
| Salaris — Loonaangifte | L,S,A | L,S,A | L,S,A | — | — | L,S,A | — | — |
| Salaris — Instellingen | L,S | L | L | — | — | L,S | — | — |
| Salaris — Rapporten | L | L | L | — | — | L | — | — |
| Salaris — Afdracht (SR-R10, 23-11-2026) | L,S,A | L,S,A | L,S,A | — | — | L,S,A | — | — |
| Salaris — Onboarding (SR-R10) | L,S | L,S | L,S | — | — | L,S | — | — |
| Salaris — Medewerkerportaal (SR-R10) | L,S | L,S | L,S | — | — | L,S | — | — |

De rol **Salarisadministratie** heeft buiten salaris alleen: Bank — Betaalpakket `L,S,A` (betaalbestand nettolonen en
afdracht) en Dashboard `L*` (alleen de salariskaart); geen grootboek, verkoop of inkoop. Of zij ook de
loonjournaalpost in het grootboek mag inzien, beslist de eigenaar per gebruiker (tot RBAC-1: nee).

**SR-R10 (23-11-2026).** Afdracht, onboarding en het werkgeversdeel van het medewerkerportaal hadden geen eigen
module en hingen aan *Salaris — Medewerkers*. Zij zijn nu eigen modules met dezelfde bedoeling als de vijf hierboven:
L/S per module, en `A` waar geld of een bestand klaargezet wordt (afdracht). De loonstrookroute leest met
*Salaris — Rapporten*, zodat een rol met alleen rapporten geen verloning hoeft te mogen openen; de server telt en
toont, de client rekent niet.

Toelichting:
- **Fijnmazig RBAC (besluit SB-4, opmerking).** De operator wil voor de **hele software** rechten per handeling
  (bijvoorbeeld "verloning definitief maken", "loonaangifte verzenden", "BSN tonen") met rollen als bundels. Dat is
  een **eigen ontwerp (RBAC-1)** met onderzoek naar een bestaande, onderhouden RBAC-bibliotheek (`CLAUDE.md` §3.1) en
  een expert-review; het raakt alle modules. Salaris gebruikt het zodra het er is. Tot dan geldt de tabel hierboven
  (rol × module) en de vlag `salaris_bevoegd` (§5.2) om toegang per gebruiker te **beperken** (de eigenaar kan een
  boekhouder salaris ontzeggen).
- **Lezer en auditor** zien geen persoonsgegevens van medewerkers (`docs/RECHTEN-MATRIX.md` §4.2). Wel zien ze in
  de gewone rapportage (balans, W&V, grootboek) de **totalen** van de loonjournaalpost, want die staan in het
  grootboek. Het grootboek toont bij een salarisboeking geen namen of BSN (§10.2).
- **`V` (verwijderen) bij medewerkers** betekent alleen: een medewerker die nooit verloond is verwijderen. Een
  verloonde medewerker wordt nooit verwijderd; alleen bijlagen na de bewaartermijn (§18.4).
- **Mutaties in het rechtenmodel** (`toegang.rs`, CSV, `docs/RECHTEN-MATRIX.md` §3) vragen een sceptische review
  (`docs/ROUTE-1.0.md` §5.0).

### 5.2 Salarisbevoegdheid per gebruiker

| Eigenschap | Regel |
|---|---|
| Wie kent toe | Alleen de eigenaar |
| Wat | Vlag `salaris_bevoegd` per toewijzing (gebruiker × administratie). Dit past niet in het huidige model (`Toewijzing` kent alleen `rol` en geldigheid, `crates/boekhoud-core/src/toegang.rs:405–412`; de matrix is rol × module): het vraagt een **migratie op de toewijzing** (SAL-010) en een wijziging van de rechtenevaluatie in de kern (SAL-012): `salaris_rechten(rol, module, bevoegd) = bevoegd ? rechten(rol, module) : ∅` voor een salarismodule, behalve voor de eigenaar (besluiten SB-34 en SB-35: de vlag **beperkt** alleen en verleent nooit extra; de eigenaar kan zichzelf niet buitensluiten). Buiten salaris verandert de vlag niets. Gebouwd in `Rechtenmatrix::salaris_rechten` en `Toegangsregister::controleer_salaris` (SAL-012) |
| Audit | Toekennen en intrekken komt in het auditlog met wie, wanneer en reden |
| Stap-omhoog | **Besluit SB-5:** het openen van een salarismodule vraagt een verse TOTP-code als tweestapsverificatie aan staat, één keer per sessie van maximaal 15 minuten (sluit aan bij LOCK, `docs/BESLUITEN.md`). Dit is een **instelling** van de administratie (standaard aan als 2FA aan staat). **Gebouwd 07-11-2026 (app-laag, geen scherm):** `Praktijk::salaris_stap_omhoog` (alleen een TOTP-code, controle van de grendel met replay-verbod en pogingslimiet; vraagt salarisrecht), `Praktijk::controleer_salaris_en_log` weigert lezen en schrijven zonder geldige stap-omhoog (ook voor de eigenaar) met een auditregel, 15 minuten vanaf de code, per gebruiker en administratie, alleen in het geheugen. Zonder tweestapsverificatie geen stap-omhoog. **Review-opvolging 07-11-2026:** vergrendelen van de desktop vergeet de stap-omhoog; de termijn geldt op de klok van de computer én op een monotone klok (een teruggezette klok verlengt niets); de auditregels van de codecontrole komen alleen in de betrokken administratie (`entiteit_id` `salaris`, in de transactie van het verbruik); een ontbrekende stap-omhoog heeft de eigen foutcode `salaris_stap_omhoog_nodig`; herhaalde pogingen zonder salarisrecht geven hoogstens één auditregel per 60 seconden met het aantal overgeslagen pogingen. **Factor per installatie:** de TOTP-grendel geldt voor de hele installatie (één geheim), dus de stap-omhoog bewijst "iemand met de authenticator van deze installatie", geen persoonlijke factor per gebruiker; de stand wordt wel per gebruiker en administratie bijgehouden. **Eis aan de Tauri-commando's (nog te bouwen):** de `GebruikerId` voor `salaris_stap_omhoog` en voor elke salarishandeling komt uit de sessie van de desktop, **nooit** uit de frontend; anders kan de stap-omhoog van de ene gebruiker aan een andere worden toegeschreven. **08-11-2026:** de Tauri-commando's van het personeelsregister nemen de gebruiker uit de sessie (`Toepassing::actieve`), en vergrendelen vergeet de stap-omhoog (`toepassing.rs`, al sinds 07-11-2026); het scherm *Salaris › Medewerkers* vraagt de code via het venster *Verse code nodig* (TOTP-HANDELING-1). **Niet gebouwd:** de instelling om haar per administratie uit te zetten (vraagt een migratie; tot dan geldt de standaard *aan*; TOTP-HANDELING-1 laat de eigenaar *Salarisgegevens openen* wel uitzetten), de schermen van de andere salarismodules; de volledige export en archivering vragen geen stap-omhoog (wacht op een besluit van de operator). Hangt **niet** af van de werkgeverinstellingen van SAL-013 |
| Desktop met één gebruiker | `LOKALE_GEBRUIKER` is eigenaar (`apps/desktop/src-tauri/src/toepassing.rs:37`) en heeft dus toegang. Dat is correct: de eigenaar doet het zelf |

### 5.2a Privacy bij weinig medewerkers

"Totalen zonder namen" in het grootboek (§10.2) beschermt niet bij één medewerker of een DGA alleen: het totaal **is**
dan het salaris van die persoon, zichtbaar voor boekhouder, lezer en auditor. Het product toont bij het inrichten
van salaris bij minder dan 3 dienstverbanden: "Met minder dan 3 medewerkers kan iedereen die het grootboek ziet, uit
de loonkosten afleiden wat iemand verdient." Een technische oplossing (salarisrekeningen afschermen in het
grootboek) is een wijziging van het rechtenmodel en blijft een open punt (SB-17).

### 5.3 De medewerker zelf

In v1 heeft de medewerker **geen** toegang tot het product. Hij krijgt zijn loonstrook en jaaropgaaf als PDF
(handmatig doorgestuurd, of na SB-9 per e-mail). Het medewerkersportaal (§17.7) wordt sinds MP-9 gebouwd.

### 5.4 Accountant als salarisverwerker

Als de eigenaar een accountant salarisrechten geeft, toont het product eenmalig: "Uw accountant verwerkt
persoonsgegevens van uw medewerkers namens u. De AVG vraagt daarvoor een verwerkersovereenkomst (art. 28 AVG)."
met een vinkje "Ik heb een verwerkersovereenkomst" en de datum. Het product blokkeert niet; het legt vast.

---

## 6. Domeinmodel

Dit hoofdstuk beschrijft de entiteiten **functioneel**: velden, betekenis, regels. Het fysieke schema (tabellen,
kolommen, triggers) maakt de bouwagent in taak SAL-010 volgens de conventies van `migrations/sqlite/001_basis.sql`
(STRICT, `*_e4` voor geld, datum als `JJJJ-MM-DD`, `administratie_id` op elke tabel, archieftriggers zoals in
`027_memoriaal_archief.sql`). Alle entiteiten horen bij **één administratie**, en elke administratie bij één werkomgeving (`administratie_id` als tenant-sleutel; gedeeld schema sinds 25-10-2026, MT-1 en MT-2 in `docs/BESLUITEN.md` §51; §0.4).

### 6.1 Overzicht

```
Werkgeverinstellingen (1 per administratie, per jaar versies)
  └─ Loonregeling (0..n)          ─ schalen, toeslagen, vakantie, 13e maand, pensioen
Medewerker (persoon)
  └─ Dienstverband / Inkomstenverhouding (IKV) (1..n per medewerker)
       ├─ Contract (1..n, met geldigheid)
       ├─ Vaste looncomponenten (0..n, met geldigheid)
       ├─ Fiscale instellingen IKV (tabel, korting, codes, met geldigheid)
       ├─ Saldi: vakantiedagen, reserveringen (afgeleid + beginstanden)
       ├─ Verzuimmeldingen, Verlofaanvragen
       ├─ Loonbeslagen, Auto/fiets van de zaak
       └─ Documenten (ID-kopie, opgaaf gegevens, contract, verklaringen)
Verloning (run per verloningsperiode; correctie verwijst naar de vervangen verloning)
  ├─ Mutaties (variabele invoer per IKV)
  ├─ Resultaatregels per IKV (berekend, met rekenpad)
  ├─ Loonstrook (afgeleid, onveranderlijk na definitief)
  └─ verloning_boeking (boeking_id, rol regulier|verschil)
Loonaangifte (per aangiftetijdvak; volledig, correctie, nul, nihil)
  ├─ Aangifteberichten (versies) en ontvangstbewijzen/terugmeldingen
  └─ loonaangifte_boeking (afrondingsverschil)
Betaalopdracht (per bron en soort; hooguit één actief) └─ regels
Beginstanden (per IKV per jaar, bij overstap)
Parameterset (per jaar en versie, uit data/loon/)
Looncomponentcatalogus (systeem + eigen)
```

### 6.2 Werkgeverinstellingen

Per administratie, **per kalenderjaar** een versie (wijzigingen in een lopend jaar krijgen een
`geldig_van`-datum).

| Veld | Type | Verplicht | Regel / bron |
|---|---|---|---|
| Loonheffingennummer | tekst 12 (`9 cijfers` + `L` + `2 cijfers`) | ja | Eerste 9 cijfers elfproef (GS27 0014.1); minstens één van de eerste drie cijfers ≠ 0 (GS27 0313) |
| Naam inhoudingsplichtige | tekst | ja | Op loonstrook en loonstaat |
| Adres werkgever | adres | ja | Model loonstaat |
| Aangiftetijdvak | `maand` \| `vier_weken` | ja | Wijzigen per volgend jaar; formulier vóór 14 december (HB26 §13.1) → melding |
| Sectorcode | 1–69 | ja | Uit beschikking; codelijst CB26 tabel 10; sector 52 en overheid = niet ondersteund (§2.4) |
| Premiepercentage Whk (gedifferentieerd) | percentage (opslag zie §6.10) | ja | Uit beschikking per jaar (komt in november); zonder beschikking: kleine werkgever valt terug op de sectorpremie met melding, anders blokkeert SC-05 |
| Werkgeversklasse Aof | `klein` \| `middelgroot_of_groot` | ja | Klein als het premieloon van jaar t−2 ≤ 25 × het gemiddelde premieloon van jaar t (2026: € 1.082.500 over het premieloon 2024); starters 2 jaar klein (HB26 r. 7492–7520). Het product berekent dit uit eigen verloningen van t−2 als die er zijn, anders invoer met reden |
| Eerste aangiftetijdvak | tijdvak | ja | Start van de aangifteplicht in dit product; SC-45 kijkt niet verder terug |
| Genietingssystematiek | `loon_in` (standaard) \| `loon_over` | ja | Met `geldig_van`; loon-over alleen binnen een kalenderjaar, voor alle werknemers op dezelfde manier en na de bevestiging "bestendige gedragslijn" (HB26 h9, **SF-12**). Bepaalt hoe nabetalingen worden aangegeven (§8.6). Een nabetaling over een vorig jaar is altijd loon-in. **P0 bouwt alleen loon-in** (SF-10 aanvulling 1: loon-in mag altijd); loon-over is P1 |
| Loon over december betaald in januari aangeven in december | ja/nee (standaard **nee**) | ja | **SF-10 correctie 1, SF-12.** Alleen als dat in het bedrijf gebruikelijk is (HB26 r. 8956–8960). Wijzigen alleen per 1 januari, met auditregel. Bij "ja" valt zulk loon in het laatste aangiftetijdvak van het vorige jaar, met de tabellen van dat jaar. P1 |
| Nabetaling van tijdvakloon | `tabel_bijzondere_beloningen` (standaard) \| `herberekening` | ja | **SF-12**; beide toegestaan (HB26 r. 9746–9751). Over tijdvakken zonder eerder tijdvakloon is de tijdvaktabel verplicht, ongeacht deze instelling (§8.6) |
| Heffing over fictief loon verhalen op de DGA | `via_rc_dga` (standaard) \| `later` \| `niet` | alleen bij DGA | **SF-19.** "Niet" vraagt bruteren (P1) en blokkeert tot dan; "later" geeft een melding over het rentevoordeel (§12.9) |
| Telling werknemers jaarrekening | `fte` (standaard) \| `personen` | nee (P1) | **SF-4**, met historie; voltijdnorm in uren per week (standaard 40) als tweede instelling (§10.6) |
| Verdeling inhouding over IKV's bij uitkering + loon | `evenredig` (standaard) \| `alles_in_uitkering` | nee (P1) | **SF-18**; harde regel: cumulatief per IKV nooit negatief (§12.12) |
| Machtiging intermediair / eHerkenning | tekst (vrij, alleen voor de checklist) | nee | Alleen als geheugensteun: welk middel de werkgever heeft om in Mijn Belastingdienst Zakelijk in te loggen (eHerkenning voor een BV, DigiD voor een eenmanszaak) |
| Startende werkgever (Aof) | ja/nee + startjaar | ja | Starters gelden 2 jaar als klein |
| Cao-code | code uit CBS-cao-codelijst of "geen cao" | ja | GS27: code MOET op de CBS-lijst staan |
| Standaard loonregeling | verwijzing | nee | §12.8 |
| Betalingskenmerk-basis | afgeleid van loonheffingennummer | — | §9.7 |
| Bankrekening voor salarissen | IBAN uit de bestaande bankrekeningen | ja voor betalen | |
| Grootboekmapping | per boekingssoort een rekening | ja | Bijlage B als standaard; de gebruiker kiest per boekingssoort (en per looncomponent) **vrij** een rekening, ook een eigen rekening; naam en RGS-code van rekeningen zijn aan te passen, nummer en soort van een bestaande rekening niet (besluit SB-14, I4) |
| DGA-situatie | ja/nee | ja | Schakelt DGA-functies in (§12.9) |
| WKR-concern | nee (v1) | — | Concernregeling P3 |

### 6.3 Medewerker (persoon)

| Veld | Type | Verplicht | Regel |
|---|---|---|---|
| Personeelsnummer | tekst, uniek per administratie | ja | Automatisch voorgesteld, wijzigbaar tot eerste verloning |
| Achternaam, voorvoegsels, voorletters, roepnaam | tekst | achternaam + voorletters | GS27 §5.2 |
| BSN | 9 cijfers, elfproef (BSN-variant) | ja (anders anoniementarief) | Versleuteld opgeslagen (§18.2); getoond als `•••••1234` |
| Geboortedatum | datum | ja | Leeftijd voor WML, AOW, jeugd-AWf |
| Geslacht | `man` \| `vrouw` \| `onbekend` | nee (v1) | Nodig voor loontransparantie (P3); bij P0 niet vragen (dataminimalisatie) |
| Nationaliteit | land | nee | Alleen vragen als TWV-controle nodig (§11.1) |
| Woonadres binnenland of buitenland | adres + land | ja | Woonland bepaalt herleiding (RV26 h8); buiten NL → zie §2.4 |
| E-mailadres | tekst | nee | Voor loonstrook per e-mail (na SB-9) |
| IBAN | IBAN-controle | ja voor betalen | Bestaande IBAN-validatie hergebruiken |
| Verblijfs- of tewerkstellingsvergunning | soort, nummer, geldig tot, afschrift (document) | alleen bij een vreemdeling die dat nodig heeft | Ontbreekt of verlopen: anoniementarief (HB26 §2.6) |
| Tenaamstelling rekening | tekst | ja voor betalen | pain.001 `Cdtr/Nm` |
| Instemming digitale loonstrook | datum + bewijs | nee | BW 7:626 lid 4 |
| Notitie | — | — | **Bestaat niet** (H9: geen vrij tekstveld over een persoon) |

#### 6.3a Sleutel van de salarisvelden (SAL-014, besluit SB-12/D-IB-4; gebouwd 09-11-2026, VERLONING-PORT)

- **Waar:** de sleutel (AES-256-GCM, 32 byte) staat per administratie in de tabel `salaris_veldsleutel` (migratie 243) **in dezelfde SQLCipher-database** als het BSN, met een versienummer (nu 1) en onwijzigbaar (triggers: geen update, geen delete). Er is geen aparte sleutelkluis buiten de database.
- **Back-up en herstel:** de back-up is een SQLCipher-kopie van de hele database. De sleutel gaat daardoor mee en komt bij herstel op een andere computer terug; het BSN blijft leesbaar met alleen het bestand en het wachtwoord. Lezen maakt nooit een sleutel aan: ontbreekt hij, dan meldt de app dat met het herstel en wordt er niets nieuws gemaakt.
- **Wanneer ontstaat de sleutel:** alleen bij het eerste vastleggen van een BSN, ná de rechtencontrole (*Salaris — Medewerkers* schrijven met salarisbevoegdheid en, met tweestapsverificatie aan, de verse code van SB-5) en de elfproef, in dezelfde transactie als het BSN.
- **Gebonden aan de medewerker:** de AAD is `boekhouder/bsn/v1/<administratie>/<medewerker>`; een blob onder een andere medewerker ontsleutelt niet.
- **Tonen:** de lijst toont negen stippen zonder te ontsleutelen; *Tonen* haalt het BSN per veld met dezelfde rechten, verse code en auditregel `veld_getoond` als IBAN en e-mail (DG-B44).
- **Gebruik:** de verloning rekent met een BSN niet meer met het anoniementarief (SC-06) en de loonaangifte neemt het ontsleutelde BSN op.
- **Uitsluiting:** de tabel staat op `NIET_EXPORTEREN` en `NIET_GEEXPORTEERD` (geen export, geen cloudexport). De volledige export (I11) bevat het ontsleutelde BSN als afgeleide kolom `bsn` in `medewerker.csv`, **alleen** met salarisrecht (`Salarisgegevens::Meenemen`) en met *BSN ontsleuteld* in de auditregel van de export; zonder salarisrecht is er geen medewerkertabel en dus geen BSN.
- **Versie en rotatie:** de versie wordt bij het BSN opgeslagen en bij lezen gebruikt; rotatie (nieuwe versie, herversleuteling) is niet gebouwd en blijft `ONTWERP`. Documentnummers (identiteit, verblijf) worden nog niet vastgelegd.

### 6.4 Dienstverband / inkomstenverhouding (IKV)

Een medewerker heeft één of meer IKV's (bijvoorbeeld een tweede IKV voor een uitkering via de werkgever, of
opnieuw in dienst). De IKV is de eenheid van de loonaangifte.

| Veld | Type | Verplicht | Regel |
|---|---|---|---|
| Nummer IKV | geheel getal, uniek per medewerker | ja | Blijft gelijk bij overstap (HB26 §13.2.1); bij overstap invoeren |
| Datum aanvang | datum | ja | |
| Datum einde | datum | nee | Bij uitdienst; met code reden einde (GS27; 2026: 32/33/34) |
| Soort IKV | `tegenwoordige_arbeid` \| `vroegere_dienstbetrekking` (o.a. transitie- en aanzegvergoeding, code 62) | ja | Een transitievergoeding krijgt een **eigen** IKV (HB26 r. 24900); termijnen vóór en na de einddatum krijgen elk een eigen 62-IKV (**SF-17c**) |
| Code soort inkomstenverhouding (SrtIV) | code (GS27 T5) | ja | **SF-13**: uit de situatie (§11.1): 15 gewone werknemer, 17 DGA niet verzekerd, 13 directeur wel verzekerd, 62 ontslag-, transitie- of aanzegvergoeding. `data/loon/codes-soort-inkomstenverhouding.csv` |
| Aard arbeidsverhouding | code (GS27 T1) | bij SrtIV 11, 13, 15, 18 | Codelijst uit GS27 → `data/loon/codes-aard-arbeidsverhouding.csv`. **SF-13:** verplicht bij SrtIV 11, 13, 15, 18 (GS27 1606); niet aanleveren bij SrtIV 17 (2218); bij 62 niet aanleveren (SF-17b) |
| Invloed verzekeringsplicht | code (GS27 T2) | nee | **SF-13:** alleen bij SrtIV 11 of 15 (GS27 1906); leeg bij een gewone werknemer; D/E bij oproepkrachten (E gaat voor D); A/B alleen zonder gezagsverhouding (buiten P0). Bij DGA geen standaard (§12.9) |
| Verzekerd WW / ZW / WAO-WIA | ja/nee per stuk | ja | Uit de situatie (`situaties.csv`, SF-13) of handmatig met reden. **SF-10 correctie 2:** WW en WAO/IVA/WGA worden 'N' vanaf de **exacte datum** waarop de AOW-leeftijd wordt bereikt (nieuwe IKV of tweede inkomstenperiode); ZW blijft 'J' |
| Weekrooster | uren per weekdag (ma–zo) | ja bij vast maandloon | **SF-11:** nodig voor de WML-toets bij een vast maandloon (jaaruren / 12, §7.8). Bij invoer van alleen weekuren: voorstel gelijk verdeeld over ma–vr, de gebruiker bevestigt |
| Code Zvw | code (GS27) | ja | Werkgeversheffing of inhouding |
| Code loonbelastingtabel | code (GS27, bijv. 012 wit/maand; 010 is wit, uitsluitend tabel bijzondere beloningen — SF-13) | ja | Afgeleid van tabelkleur, tijdvak, woonland |
| Loonheffingskorting | ja/nee + ingangsdatum + document | ja | Alleen ja met opgaaf gegevens (§3.1) |
| Jonggehandicaptenkorting | ja/nee + ingangsdatum | ja | |
| Alleenstaande-ouderenkorting | ja/nee + ingangsdatum | ja | Alleen relevant AOW+ |
| Indicatie schriftelijk contract onbepaalde tijd | ja/nee | bij SrtIV 11/13/15 met aard 1, 11, 21–24, 82, 83 | AWf. **SF-13:** verplicht volgens GS27 2213–2215; niet aanleveren bij SrtIV 17 (2221) en bij 62 (SF-17b) |
| Indicatie oproepovereenkomst | ja/nee | idem | AWf, loonstrook. Contracturen 0 zonder code A en zonder einddatum → 'J' (GS27 2202) |
| Gemiddeld aantal contracturen per week | decimaal | ja | AWf-herziening, vakantiedagen, WML |
| Functie | tekst | ja | Loonstrook (optioneel), transitievergoeding |
| Loonregeling | verwijzing | nee | §12.8 |
| Kostenplaats / project | verwijzing | nee | Pas als kostenplaatsen bestaan (V122) |

**Regel:** wijzigingen in fiscale velden hebben een `geldig_van`. **Peildatum per regel** (zie de tabel in §6.6a):
de rekenkern kiest niet overal "de laatste dag", maar de datum die de bron per regel voorschrijft. Meerdere
inkomstenperioden binnen één tijdvak (GS27 §2.6.6) zijn P1; in P0 geldt de versie op de laatste dag van de
verloningsperiode, en een wijziging midden in een periode geeft de waarschuwing "Wijziging midden in de periode:
wordt pas vanaf de volgende periode exact verwerkt". **Twee uitzonderingen (SF-10 correcties 2 en 3):**
(a) de **contractindicaties** gelden per inkomstenperiode, dagprecies; voor de AWf-premie telt de stand op de datum
aanvang van het aangiftetijdvak en een wijziging werkt pas "vanaf het eerste genietingsmoment in het eerstvolgende
aangiftetijdvak" (HB26 §29.5 Let op 5); (b) de **AOW-indicaties** (WW en WAO/IVA/WGA 'N') wisselen op de exacte datum
van het bereiken van de AOW-leeftijd; de kern splitst dan de IKV (nieuwe IKV, voorkeur volgens SF-13 S9) of, in P1, de
inkomstenperiode (GS27 r. 4868–4870). **P0 (VOORSTEL regisseur):** bereikt een werknemer de AOW-leeftijd binnen een
verloningsperiode, dan blokkeert SC-29 het definitief maken tot de gebruiker in de wizard de nieuwe IKV vanaf die datum
heeft aangemaakt.


**Correctieversie (besluit IKV-CORRECTIEVERSIE, 20-11-2026).** Is een versie van de loongegevens (`ikv_versie` en het
vaste salaris) al in een definitieve verloning gebruikt, dan verandert zij niet meer (I3). Een fout in die versie met
dezelfde ingangsdatum herstelt de gebruiker met een **correctieversie**: dezelfde ingangsdatum, het volgende
correctienummer, een verwijzing naar de versie die zij vervangt (0 = de oorspronkelijke) en een verplichte reden, met een
auditregel. Een nieuwe berekening (ook de correctie van §8.6 B) rekent met de nieuwste correctieversie; een vastgestelde
verloning rekent bij herberekening met de versie die zij gebruikte (vastgelegd per verloning), zodat de vervangen
verloning met haar oorspronkelijke gegevens herberekenbaar en zichtbaar blijft. Is de versie nog niet gebruikt, dan
wijzigt de gebruiker haar gewoon; een correctieversie wordt dan geweigerd.
### 6.5 Looncomponent

Een looncomponent is een soort regel op de loonstrook. Er is een **systeemcatalogus** (vast, uit
`data/loon/looncomponenten.csv`, taak SAL-004) en de gebruiker kan **eigen componenten** maken op basis van een
systeemsoort.

| Eigenschap | Waarden | Betekenis |
|---|---|---|
| Code | bijv. `SALARIS`, `UURLOON`, `OVERWERK`, `VAKANTIEGELD_UIT`, `REISKOSTEN_VRIJ`, `THUISWERK_VRIJ`, `BIJTELLING_AUTO`, `EIGEN_BIJDRAGE_AUTO`, `PENSIOEN_WN`, `PENSIOEN_WG`, `BESLAG`, `VOORSCHOT`, `VOORSCHOT_VERREKENING`, `NETTO_VERGOEDING`, `BONUS`, `NABETALING`, `DERTIENDE_MAAND`, `ZIEKTE_KORTING`, `VAKANTIEDAGEN_UIT`, `BRUTO_CORRECTIE` (met verplichte reden), `TRANSITIEVERGOEDING`, `AANZEGVERGOEDING`, … | Systeemsoort bepaalt het rekengedrag |
| Richting | `bruto_plus`, `bruto_min`, `netto_plus`, `netto_min`, `natura` (geen betaling), `werkgever` (alleen kosten) | |
| Telt mee voor loon LB/PH (kol 14) | ja/nee | |
| Telt mee voor loon SV (kol 8) | ja/nee | |
| Telt mee voor loon Zvw (kol 12) | ja/nee | |
| Aftrekpost voor alle heffingen (kol 7) | ja/nee | **SF-8:** ja voor de werknemersbijdrage pensioen (alleen bij een regeling die de gebruiker als fiscaal zuiver bevestigt), PAWW, het werknemersdeel van ZW/WAZO/WW/WIA-overeenkomstige regelingen en ongevallen overlijden/invaliditeit; werkt door in loon LB/PH, SV én Zvw. **Nee** voor nettopensioen, bijdragen aan fondsen, eigen bijdrage auto en afzien van loon (cafetaria verlaagt kolom 3) |
| Vaste of variabele looncomponent (transitievergoeding) | `vast` \| `variabel` \| `geen` | **SF-17:** standaard volgens de Regeling looncomponenten en arbeidsduur (BWBR0035984); `TE VALIDEREN` |
| Tabel | `tijdvak` \| `bijzondere_beloning` \| `geen` | Rekenpad §7.4/§7.6 |
| Tabelkleur | `wit` \| `groen` | |
| WKR | `geen` \| `gerichte_vrijstelling` \| `nihilwaardering` \| `vrije_ruimte` \| `intermediair` | §12.2 |
| Telt mee voor WML | ja/nee | §7.8 |
| Telt mee voor vakantiegeldgrondslag | ja/nee | §12.3 |
| Telt mee voor pensioengrondslag | ja/nee | §12.7 |
| Telt mee voor transitievergoeding (maandloon) | ja/nee | §11.4 |
| Telt mee voor vakantieloon (uitbetaling dagen) | ja/nee | §12.4 (structureel variabel loon telt mee) |
| Telt mee voor de beslaggrondslag | ja/nee | Onkostenvergoedingen niet (Rv 475a lid 3), §12.5 |
| Soort inhouding (alleen bij `netto_min`/`bruto_min`) | `wettelijk` \| `pensioen` \| `beslag` \| `voorschot_schriftelijk` \| `overig` | Volgorde (§7.3 R10) en WML-uitzondering (SC-21) |
| Grootboekrekening | rekeningnummer | Bijlage B; per component overschrijfbaar |
| Op loonstrook | ja/nee + volgorde + label | |
| Waarde-type | `bedrag` \| `uren × tarief` \| `percentage van component(en)` \| `formule uit systeem` | Geen vrije formules in v1 (veiligheid en toetsbaarheid) |

**Regel:** de vlaggen van systeemsoorten met een wettelijke betekenis (bijvoorbeeld `REISKOSTEN_VRIJ` telt niet mee
voor loon) zijn **niet** wijzigbaar door de gebruiker. Eigen componenten erven ze.

### 6.6 Verloning (run)

| Veld | Regel |
|---|---|
| Verloningsperiode | De periode waarover gewerkt is: jaar + maand (1–12) of jaar + 4-wekenperiode (1–13) |
| Betaaldatum | Datum van uitbetaling = **genietingsmoment** (loon-in, HB26 h9) |
| Aangiftetijdvak | **Afgeleid (SF-10, SF-14)**: de officiële tijdvakcode uit `tijdvakken-<jaar(genietingsmoment)>.csv` waarin het genietingsmoment (betaaldatum) valt; nooit zelf berekend. Normaal gelijk aan de verloningsperiode; bij betaling in januari over december is het **standaard** januari van het nieuwe jaar, tenzij de instelling "december in januari" aan staat (§6.2, HB26 §9.2.1). Bij 4-wekenverloning met maandaangifte (of omgekeerd) volgt het aangiftetijdvak uit de betaaldatum, niet uit de loonperiode. **Uitzonderingen:** bij soort `correctie` het aangiftetijdvak van de **vervangen** verloning (loon-over binnen het jaar); bij fictief loon van een DGA het tijdvak waarin 31 december of de einddatum valt (§12.9, SF-19). **Datum aanvang inkomstenperiode** in de aangifte = max(begin IKV of loonperiode, begin aangiftetijdvak) (HB26 r. 11729–11731, SF-14) |
| Soort | `regulier` \| `correctie` \| `extra` (bijv. losse bonus in hetzelfde tijdvak, P1) \| `proef` (nooit definitief) |
| Vervangt verloning | Bij `correctie`: de verloning waarvan de uitkomst wordt vervangen (`vervangt_verloning_id`) |
| Status (intern) | `concept` → `berekend` → `gecontroleerd` → `goedgekeurd` → `definitief` → `betaald`, plus `geannuleerd` (alleen vanuit `concept`…`goedgekeurd`) (§8.2). `geboekt` is geen aparte status: boeken gebeurt in dezelfde transactie als definitief |
| Status (zichtbaar) | Vier toestanden voor de gebruiker: **Concept** (concept, berekend), **Klaar voor akkoord** (gecontroleerd, goedgekeurd — met vier-ogen staat erbij "Goedgekeurd door <naam>, wacht op definitief"), **Definitief**, **Betaald** (§17.4). Daarnaast de labels **Geannuleerd** en **Proef** (niet in de vier stappen) |
| Parameterset | Jaar + versie + **inhoudshash** van de set waarmee berekend; vastgelegd bij `berekend` |
| Aangemaakt door, goedgekeurd door | Gebruikers met tijdstip |
| Invoerhash | SHA-256 over de **canonieke** invoer: alle mutaties, de geldende stamgegevens per IKV, de parameterhash en de cumulatieven tot de vorige periode, geserialiseerd als JSON met gesorteerde sleutels (`BTreeMap`) en `Decimal` in vaste notatie (geen exponent, geen nullen achteraan). Wijzigt de hash na goedkeuren, dan gaat de verloning terug naar `concept` |

### 6.6a Welke datum geldt voor welke regel

**Besluit SF-10 (op onderzoek, akkoord operator SB-20), met SF-14 en SF-21.** De citaten staan in
`docs/BESLUITEN-FISCAAL.md` §13 SF-10.

| Regel | Peildatum | Bron | Zekerheid |
|---|---|---|---|
| Loonbelastingtabel en heffingskortingen | Moment van inhouden = **genietingsmoment** (betalen, verrekenen, ter beschikking stellen, rentedragend, vorderbaar en inbaar) | HB26 §9.2 r. 8896–8911 | HOOG |
| Premiepercentages en maximum premieloon (werknemersverzekeringen, Zvw) | Jaar van het genietingsmoment | HB26 §6.2 f, §6.7.6 | HOOG (maximum); MIDDEL (percentages) |
| VCR-jaar en cumulatieven | Kalenderjaar van het genietingsmoment, over alle IKV's van dezelfde werknemer (ook subnummers) | HB26 §6.2 b, e, f, i | HOOG |
| Aangiftetijdvak | De officiële tijdvakcode (maand of 4 weken, `tijdvakken-<jaar>.csv`) waarin het genietingsmoment valt; uitzonderingen: correctie (tijdvak van de vervangen verloning), fictief loon DGA (31 december of einddatum, SF-19), instelling "december in januari" (laatste tijdvak vorig jaar) | HB26 §9.2, §13.1; SF-14 | HOOG |
| **Loon over december betaald in januari** (correctie 1) | Standaard januari van het nieuwe jaar (hoofdregel); met de instelling uit §6.2 het laatste aangiftetijdvak van het vorige jaar | HB26 §9.2.1 r. 8956–8960 | HOOG |
| **Loon-oversystematiek** (aanvulling 1) | Niet in P0 (alleen loon-in; "Dat mag altijd"); "Hoe wij rekenen" (§17.6a) meldt het | HB26 §9.2.1 r. 8985–9047 | HOOG / LAAG (productkeuze) |
| **AOW: tabelkolom en premievrijstelling** (correctie 2) | Vanaf de **1e dag van de kalendermaand** waarin de AOW-leeftijd wordt bereikt, getoetst op het genietingsmoment | HB26 §9.3.1, §18.21 | HOOG |
| **AOW: verzekeringsindicaties** (correctie 2) | WW en WAO/IVA/WGA 'N' vanaf de **exacte datum** van het bereiken (nieuwe IKV of tweede inkomstenperiode); ZW blijft 'J' (§6.4) | GS27 1314/1315; HB26 §18.21 vb. 1 | HOOG |
| AOW: Zvw bij loon uit **vroegere** dienstbetrekking | Werkgeversheffing tot en met de maand van het bereiken; inhouding vanaf de maand erna | HB26 §8.2.1 r. 8507, §8.2.2 r. 8525 | HOOG |
| Jonger dan 21 voor AWf laag | Leeftijd **bij aanvang van het aangiftetijdvak** (of de eerste datum aanvang inkomstenperiode als de IKV in het tijdvak begint); uren over **alle IKV's** in dat aangiftetijdvak; ≤ 52 uur (maand) of ≤ 48 uur (4 weken) | HB26 §7.2 r. 6339–6347; GS27 2201 | HOOG |
| **Contractindicaties (AWf laag/hoog)** (correctie 3) | Per inkomstenperiode, dagprecies; voor de AWf-premie de stand op de datum aanvang van het aangiftetijdvak; een wijziging werkt pas vanaf het eerste genietingsmoment in het eerstvolgende aangiftetijdvak | HB26 §29.5 Let op 5; GS27 2201 | HOOG |
| Stamgegevens IKV overig (korting, codes) | P0: versie op de laatste dag van de verloningsperiode, met de waarschuwing uit §6.4; **behalve** contractindicaties en AOW-indicaties | Productkeuze, §6.4 | LAAG |
| WML (uurloon) | De gewerkte periode; bedrag wisselt per 1 januari en 1 juli; bij een wissel binnen de periode §7.8 (SF-6) | WML art. 7 lid 1, art. 14 | MIDDEL |
| **WML: leeftijd** (correctie 4) | Peildatum van de leeftijd voor het minimumjeugdloon: `ONBEKEND`; volg de behoudende variant van SF-6 | — | ONBEKEND |
| Boekingsdatum journaalpost | Laatste dag van de **verloningsperiode** (bij 4 weken: laatste dag van de 4-wekenperiode) (besluit SB-7b, SF-21); bij een gesloten periode de eerste open periode met melding (§8.2) | BW 2:362 lid 3 en 5 | HOOG (wet) / MIDDEL (toepassing) |

**Tests (SF-10, SAL-030):** (1) betaaldatum 2 januari voor december → januari nieuw jaar, tabellen nieuw jaar;
(2) instelling "december in januari" aan → december oud jaar, tabellen oud jaar (P1); (3) AOW op 18 januari → tabelkolom
AOW en premievrij voor al het loon genoten vanaf 1 januari, indicaties WW/WAO 'J' t/m 17 januari; (4) 20-jarige met
52 uur in de maand → AWf laag, 53 uur → hoog, uren van twee IKV's opgeteld.

### 6.7 Resultaatregels en rekenpad

Elke berekende regel per IKV bewaart: component, grondslag, tarief of tabelregel, uitkomst, en **het rekenpad** als
gestructureerde lijst stappen (bijvoorbeeld `{"stap":"jaarloon","formule":"floor(tvl*F/Lv)*Lv","waarden":{...},
"uitkomst":"35964"}`). Het rekenpad voedt de uitleg per regel (D2) en de audit. Het is JSON-tekst, net als
memoriaalregels (`026_memoriaal_concept.sql`).

### 6.8 Saldi en cumulatieven

**Afgeleid, niet opgeslagen** (één bron van waarheid, `CLAUDE.md` §3.2): een cumulatief is de som over de
**geldende verloning per verloningsperiode** (de laatste definitieve verloning van die periode: een correctie
vervangt de verloning die zij vervangt) plus de **beginstanden**. De loonstaat is een query over hetzelfde. De
VCR-cumulatieven zijn **per werknemer** (over alle IKV's bij deze werkgever, HB26 §6.2 uitgangspunt i), in **drie
reeksen** (besluit SF-1, niet per IKV en niet per fonds); de overige per IKV. Bij 50 dienstverbanden is dit snel genoeg;
materialiseren mag pas na een meting (§19.1).

| Cumulatief | Gebruik |
|---|---|
| Loon LB/PH, SV, Zvw (cumulatief) | Jaaropgaaf, VCR, aangifte |
| **VCR-reeks werknemersverzekeringen** (loon SV, kolom 8): `cum_loon`, `cum_max`, `cum_grondslag` per werknemer; de fondsen AWf, Aof, Wko en Whk delen dezelfde aanwas (SF-1) | Premies (§7.5) |
| **VCR-reeks Zvw-werkgeversheffing** en **VCR-reeks Zvw-inhouding** (kolom 12), elk apart en elk cumulatief ≥ 0; bij overgang van de ene naar de andere begint de nieuwe reeks op € 0 (HB26 r. 5000–5014, SF-1) | Zvw (§7.5) |
| Aanwas per IKV per fonds (uitkomst van de verdeling, opgeslagen in de resultaatregels, niet als cumulatief) | Aangifte (rubrieken per IKV, GS27 r. 5687–5770) |
| Ingehouden LB/PH (per IKV, cumulatief per jaar **≥ 0**, SF-15), Zvw, verrekende arbeidskorting | Jaaropgaaf, aangifte |
| Verloonde uren | AWf-herziening, LKV, WML |
| Jaarloon vorig jaar (voor bijzondere beloningen) | §7.6 |
| Reservering vakantiegeld, 13e maand | §12.3 |
| Vakantiedagen wettelijk / bovenwettelijk per opbouwjaar | §12.4 |
| Pensioengrondslag en premies | §12.7 |

**Regel:** cumulatieven worden **niet** handmatig gewijzigd. Beginstanden zijn een aparte, auditeerbare invoer die
alleen kan vóór de eerste definitieve verloning van die IKV in dat jaar (**P0**, handmatig per dienstverband; CSV-import
P1, §11.6).

### 6.9 Parameterset

De parameters staan in `data/loon/` als CSV (contract §7.9) en worden in de app gecompileerd, net als
`SCHEMA_ZZP` (`crates/boekhoud-app/src/boekhouding.rs:23`). Elke rij heeft `jaar`, `versie` (bijvoorbeeld
`2027-prinsjesdag`, `2027-definitief`), `geldig_van`, `geldig_tot`, `bron`, `verificatie`. Per `(jaar, versie)` is er
een `publicatiestatus` (§7.9). Een verloning legt de versie en de inhoudshash vast. Een nieuwere versie in hetzelfde
jaar leidt **niet** stil tot herberekening: zie §7.9.

### 6.10 Opslag van percentages en tussenwaarden

`*_e4` is voor geldbedragen. **Percentages, factoren en tussenwaarden** (Whk-beschikking, `arko1 = 0,08324`,
5-decimale tussenstappen) gaan als **decimale tekst** (zoals `rust_decimal` ze serialiseert), nooit als `*_e4` of
float. Een round-trip-test (opslaan → lezen → gelijk) is verplicht voor elk zulk veld.

---

## 7. Rekenkern: van bruto naar netto

Dit hoofdstuk is het hart. Het beschrijft **in welke volgorde** de kern rekent en **welke officiële regel** bij
elke stap hoort. De officiële formules staan in RV26 (en straks RV27); dit document vat ze samen. **Bij verschil
geldt RV van het jaar** (`CLAUDE.md` §9).

### 7.1 Plaats in de architectuur

**Besluit SB-3 (na sceptische expert-review, `CLAUDE.md` §0.9 punt 7):** een nieuwe crate `crates/boekhoud-loon`,
zonder I/O, alleen rekenen en berichten opbouwen. De crate bestaat sinds 20-10-2026 met de modules `parameters`
(SAL-003), `codes` (SAL-002) en `transitievergoeding`; de loonheffingsrekenkern volgt in SAL-020 e.v.

| Laag | Wat | Waarom zo |
|---|---|---|
| `boekhoud-loon` (nieuw) | Parameters lezen uit gecompileerde CSV, rekenkern, rekenpad, loonaangiftebericht (XML) opbouwen, betalingskenmerk | Rekenkern blijft deterministisch en los testbaar; past bij "de rekenkern bepaalt de cijfers" (I5); de bestaande `boekhoud-core` blijft overzichtelijk |
| `boekhoud-core` | Ongewijzigd, behalve: `NieuweBoeking` hergebruiken voor de loonjournaalpost | Grootboekregels blijven op één plek |
| `boekhoud-infra` | Opslag (nieuwe migraties; op 20-10-2026 bestaan 001–036, het nummer wijst de regisseur toe bij de bouw), versleuteling, export, archief | Bestaand patroon |
| `boekhoud-app` | Werkstromen, rechten, audit, statusovergangen | Bestaand patroon (`Praktijk::…`) |
| `apps/desktop`, `apps/web`, `packages/contracts` | Tauri-commando's, schermen, contracttypen | Bestaand patroon |
| `boekhoud-bank` | `pain001.rs` hergebruiken voor nettolonen en afdracht | Al gebouwd, nog niet aangeroepen |

Afhankelijkheden van `boekhoud-loon`: alleen crates die al in de workspace zitten. Gebouwd (SAL-003, 20-10-2026):
`rust_decimal`, `csv`, `chrono`, `sha2` en `thiserror`, in dezelfde versies als de rest van de workspace. Later voor
het loonaangiftebericht: `quick-xml` 0.42.0 (al in `boekhoud-bank`, `-bronwacht`, `-efactuur`, `-sync`); `serde` alleen
als een taak het nodig heeft. **Geen nieuwe
dependency** zonder besluit (`docs/ROUTE-1.0.md` §5.0). Er is geen XSD-validator in de workspace; XSD-validatie
gebeurt alleen in een aparte controle (§19.2). Alternatief zonder nieuwe crate: module `loon` in `boekhoud-core`. Verworpen
omdat de kern al groot is en de loonaangifte een eigen berichtformaat met jaarversies heeft.

### 7.2 Afronding (afwijking van I2, besluit SB-2b)

`CLAUDE.md` I2 zegt: HALF_UP per regel, nooit op totalen. De Rekenvoorschriften schrijven op bepaalde plaatsen
**andere** afrondingen voor (naar beneden op hele euro's, naar boven, op 5 decimalen) en die zijn wettelijk
bindend, want de tabellen zijn bindend. Voorstel: **I2 blijft gelden, behalve waar een officieel rekenvoorschrift
een andere afronding voorschrijft; dan geldt het voorschrift, en de stap noemt het voorschrift.** Besloten door de
operator (SB-2b, optie C uit SF-20): de officiële tabellen zijn per jaar en versie een verplicht testorakel over het
volledige bereik. De lijst van alle 27 voorgeschreven afrondingen staat in `docs/BESLUITEN-FISCAAL.md` §13 SF-20; de
tekst van de uitzondering op I2 in `docs/BESLUITEN.md` §10.1; sinds 20-10-2026 staat zij in `CLAUDE.md` §0.6 (SB-2c).

Afrondingsfuncties die de kern MOET hebben, op **één plek** in `crates/boekhoud-loon` (uitzondering I2: "De
afrondingsfuncties staan op één plek"). De kolom "SF-20" verwijst naar de stap in de lijst van 27 voorschriften in
`docs/BESLUITEN-FISCAAL.md` §13 SF-20; elke afwijkende stap noemt in de code en in het rekenpad het voorschrift
(document, versie, paragraaf).

| Functie | Betekenis | Gebruikt bij | SF-20 stap |
|---|---|---|---|
| `naar_beneden(x, d)` | afkappen richting −∞ op `d` decimalen | X1, X (L ≤ Lmax); c (schijventarief, hele euro's); xboven (2 dec., ook handmatig boven de tabel); {…·bmax/100} (systematiek 2) | 3, 6, 7, 8, 9 |
| `naar_boven(x, d)` | richting +∞ | AHK, OUK, ARK (jaar, hele euro's); tabelloon ℓ (2 dec.) | 4, 5, 11 |
| `rekenkundig(x, d)` | HALF_UP (bij negatieve getallen weg van nul, `MidpointAwayFromZero`) | tijdvakbedragen x, ahk, ouk, aok, ark (2 dec.); tussenstappen op 5 dec. (ARK-deelproducten, L > Lmax, X > Lmax, Y en Xboven); premies en bijdrage Zvw per fonds per IKV (SF-2); verdeling aanwas over IKV's (SF-1); inhouding bijzondere beloningen (SF-3); jonggehandicaptenkorting AOW+ per tijdvak (RV boven HB, SF-20 stap 14); contracturen (2 dec.); verdeling LB over IKV's (P1, SF-18); collectieve totalen op hele euro's (§9.3) | 2, 5, 7, 8, 10, 14, 17, 19, 20, 21, 22, 25 |
| `veelvoud_beneden(x, v)` | `naar_beneden(x / v, 0) × v` | L ≤ Lmax (veelvoud van Lv) | 1 |
| `naar_boven(uren, 0)`, `naar_beneden(pct, 0)` | AWf-herziening: gemiddelde arbeidsomvang naar boven op hele uren, percentage naar beneden op heel procent | §7.7 (P1, SAL-061) | 23 |
| — | Tijdvakmaxima premieloon (naar beneden, 2 dec.) en jaarmaximum (naar beneden, hele euro's) worden **niet** berekend: zij komen als parameter uit `data/loon/premies.csv` (SF-1, SF-9) | §7.5 | 16, 27 |

Waar een voorschrift een keuze laat (premies "mag in het voordeel van de premieplichtige", werknemersgegevens "in het
voordeel van u of uw werknemer", methode 1 of 2 bij dagtijdvakken), kiest de kern **één vaste variant**: rekenkundig,
en methode 2 (SB-2b; SF-20 stappen 17–20, 25). Stap 13 (formule ≠ tabel): de tabellen zijn leidend; boven het
maximumtabelloon is € 0,01 verschil toegestaan.

**Negatieve bedragen.** Een **correctie** van een fout rekent de kern als **verschil tussen twee volledige
berekeningen** (§8.6), nooit door een negatief loon door de tabel te halen. **Negatief loon** (terugbetaling door de
werknemer, P1, SF-15) is een eigen pad: negatieve loonkolommen en negatieve premies zijn toegestaan in het tijdvak van
terugbetaling (premies symmetrisch afgerond, SF-2), maar de Zvw-grondslag en de cumulatief ingehouden LB/PH per IKV per
jaar worden nooit negatief (§7.5, SC-52).

### 7.3 Volgorde van de berekening per IKV per tijdvak

De kern rekent per IKV in deze vaste volgorde. Elke stap schrijft een stap in het rekenpad (§6.7).

| Stap | Wat | Uitkomst |
|---|---|---|
| R1 | **Instellingen bepalen** volgens de peildata van §6.6a (SF-10): tabel, kortingen en premiepercentages van het jaar van het genietingsmoment; leeftijdsgroep (AOW per 1e van de maand, getoetst op het genietingsmoment); overige stamgegevens op de laatste dag van het tijdvak; **contractindicaties** volgens de stand op de datum aanvang van het aangiftetijdvak; **AOW-indicaties** dagprecies (§6.4); jonger dan 21 met de uren van alle IKV's in het aangiftetijdvak | Context |
| R2 | **Bruto-componenten** verzamelen: vaste componenten (pro rata bij in/uit dienst, §7.10), mutaties, automatische componenten (vakantiegeld bij uitbetaling, bijtelling, ziektekorting) | Lijst regels |
| R3 | **Grondslagen** per kolom: loon in geld (kol 3), natura (kol 4), aftrekposten (kol 7: componenten met de vlag `aftrekpost_alle_heffingen`, SF-8), loon SV (kol 8), loon Zvw (kol 12), loon LB/PH (kol 14) — elk als som van componenten met de juiste vlag (§6.5). Kolom 8, 12 en 14 zijn elk "kolom 3 + 4 + 5 − 7" (HB26 r. 11473–11507, SF-8); kolom 7 mag tot een negatief kolom 8/12/14 leiden als er geen loon is (SF-8 punt 4) | Grondslagen |
| R4 | Splits loon LB/PH in **tijdvakloon** (tabel `tijdvak`) en **bijzonder loon** (tabel `bijzondere_beloning`) | Twee bedragen |
| R5 | **Premies werknemersverzekeringen** met VCR **per werknemer** over alle IKV's, daarna verdeeld over de IKV's (§7.5, SF-1): AWf, Aof, Wko, Whk. Alleen werkgeverslasten, geen inhouding | Premiebedragen |
| R6 | **Zvw** met VCR: werkgeversheffing of inhouding, elk in een eigen reeks (SF-1) | Zvw |
| R7 | **LB/PH tijdvakloon** volgens RV §2 (§7.4) | x, ark |
| R8 | **LB/PH bijzonder loon** volgens HB26 §9.3.6 (§7.6) | inhouding bb |
| R9 | **Jonggehandicaptenkorting** per tijdvak aftrekken, niet onder € 0 (RV26 h5) | |
| R10 | **Netto-componenten in vaste volgorde**: (1) netto vergoedingen (WKR-vrij, buiten de beslaggrondslag); (2) wettelijke inhoudingen en pensioen (die zijn al in R3/R7–R9 verwerkt); (3) **loonbeslag** over het deel boven de beslagvrije voet (§12.5); (4) overige netto-inhoudingen (eigen bijdrage auto, verrekening voorschot) **alleen voor zover er na het beslag ruimte is** (Rv 475a; BW 7:632) | |
| R11 | **Kolom 17 (uitbetaald bedrag volgens het model loonstaat)** = kolom 3 − kolom 7 − kolom 15 − kolom 16. **Te betalen aan de werknemer** = kolom 17 + netto plus − netto min, waarbij **netto min alle netto-inhoudingen omvat, inclusief beslag** (beslag is een component `netto_min` van soort `beslag`, §6.5); dit bedrag wordt apart vastgelegd en is wat op rekening 2202 komt | Kol 17; betaalbedrag |
| R12 | **WML-toets** (§7.8) | Controle |
| R13 | **Werkgeverslasten en reserveringen** (vakantiegeld, vakantiedagen, 13e maand, pensioen werkgever) | Kosten |
| R14 | **Controles** uit §14 die per IKV gelden | Meldingen |

### 7.4 Loonbelasting/premie volksverzekeringen over tijdvakloon (RV26 hoofdstuk 2)

Symbolen en waarden: Bijlage A.1–A.3 (per jaar, per leeftijdsgroep).

1. **Jaarloon L** (RV26 §2.2.1): als `tvl × F ≤ 0` dan `L = 0`; als `tvl × F ≤ Lmax` dan
   `L = veelvoud_beneden(tvl × F, Lv)`; anders `L = rekenkundig(tvl × F, 5)`.
2. **X1** (RV26 §2.2.4): als `L ≤ Lmax`: `X1 = naar_beneden((L − a) × b/100 + c, 0)`, minimaal 0, met a, b, c uit
   tabel 2 voor de leeftijdsgroep (jonger dan AOW; AOW+ geboren ≤ 1945; AOW+ geboren ≥ 1946).
   Als `L > Lmax`: `X1 = Y + Xboven` met de rekenregel uit RV26 §2.2.4 systematiek 2 (zie Bijlage A.3; de kern
   implementeert **systematiek 2** en test de grensgevallen uit RV26 §2.2.5).
3. **Kortingen** (alleen als loonheffingskorting = ja; RV26 §2.2.3):
   - AHK: `L ≤ ahkg1 → ahkm1`; `L ≤ a3 → naar_boven(ahkm1 − (L − ahkg1) × ahka1, 0)`, min. 0; anders 0.
   - OUK (alleen AOW+): idem met oukm1/oukg1/oukg2/ouka1.
   - AOK (alleen AOW+ en alleen bij keuze): vast bedrag aok1.
   - ARK (**alleen witte tabel**): `L ≤ arkg4 → arko1·L + arko2·(L−arkg1) + arko3·(L−arkg2) − arka1·(L−arkg3)`, met
     elk verschil minimaal 0, elk product `rekenkundig(…, 5)`, de **cumulatieve** maxima arkm1/arkm2/arkm3, ARK
     minimaal 0 en `naar_boven(ARK, 0)`; anders 0.
4. **X** (RV26 §2.2.4): als `X1 ≥ som kortingen`: `X = X1 − som`, naar beneden op hele euro's als `L ≤ Lmax`,
   rekenkundig op 5 decimalen als `L > Lmax`. Anders `X = 0` en de kortingen worden afgetopt in de volgorde
   **AOK, ARK, OUK, AHK** tot hun som X1 is. De afgetopte ARK is wat op de loonstaat komt.
5. **Tijdvakbedragen** (RV26 tabel 8): `x = rekenkundig(X/F, 2)`, `ark = rekenkundig(ARK/F, 2)`,
   tabelloon `ℓ = naar_boven(L/F, 2)`.
6. **Groene tabel**: dezelfde berekening zonder ARK.
7. **Testregel:** voor elke combinatie (jaar, tijdvak, kleur, leeftijdsgroep, korting) MOET de uitkomst gelijk zijn
   aan de officiële tabel over het **hele** tabelbereik (§19.3). Boven Lmax mag het verschil maximaal € 0,01 zijn.

**Anoniementarief.** Als BSN, naam, adres of woonplaats ontbreekt, de identiteit niet is vastgesteld of een
vereiste verblijfs- of tewerkstellingsvergunning ontbreekt: geen tabel, geen kortingen,
`inhouding = rekenkundig(loon LB/PH × 52%, 2)` (percentage uit parameters; RV26 §4.3), en **geen** maximumpremieloon
of maximumbijdrageloon Zvw (HB26 §2.6, h8). De IKV krijgt de bijbehorende code loonbelastingtabel (GS27). Wordt het
gegeven binnen hetzelfde jaar aangevuld, dan mag het product de eerdere tijdvakken corrigeren (§8.6).

**Marge rond Lmax.** De tijdvaktabellen zijn leidend: een tijdvakloon dat na afronding nog binnen `Lmax/F` valt (RV26
§2.2.5: dagloon € 511,97 bij Lmax € 133.110) volgt de tabel, ook al is `tvl × F > Lmax`. De kern toetst daarom op het
afgeronde tijdvakbedrag `naar_boven(Lmax/F, 2)`, niet alleen op `tvl × F`.

**Jonggehandicaptenkorting AOW+**: jaarbedrag / F **rekenkundig** op 2 decimalen (RV26 §5.1 r. 889–891). HB26
r. 9216–9217 zegt "naar boven"; volgens **SF-20 stap 14** gaat RV voor (RV27x bevestigt "rekenkundig" voor 2027).
Voor 2026: € 462 → € 38,50 per maand, € 35,54 per 4 weken, € 8,88 per week (naar boven zou € 8,89 geven; bevinding
LOW, REPORTED). De tijdvakbedragen onder de AOW-leeftijd komen letterlijk uit `data/loon/loonheffing-overig.csv`;
die voor AOW+ leidt de kern af uit het jaarbedrag (§13.6 van `docs/BESLUITEN-FISCAAL.md`). Bedragen 2027: `ONBEKEND`.

### 7.5 Premies werknemersverzekeringen en Zvw met VCR

**Voortschrijdend cumulatief rekenen — besluit SF-1** (W-WFSV art. 17 lid 3; HB26 §6.1–6.7; citaten en alle
voorbeelden in `docs/BESLUITEN-FISCAAL.md` §13 SF-1). De eerdere formule "maximum × aantal verloonde tijdvakken" was
onvolledig (bevinding MEDIUM) en vervalt.

**VCR-reeksen per werknemer per kalenderjaar** (jaar van het genietingsmoment, §6.6a), elk over **alle** IKV's en
subnummers van deze werkgever (HB26 §6.2 i):

| Reeks | Loon | Ondergrens cumulatief | Fondsen |
|---|---|---|---|
| Werknemersverzekeringen | loon SV (kolom 8) | geen (negatief mag, SF-15) | AWf, Aof, Wko, Whk delen dezelfde aanwas; het percentage verschilt per fonds |
| Zvw-werkgeversheffing | loon Zvw (kolom 12) | **€ 0** | Zvw werkgever |
| Zvw-inhouding | loon Zvw (kolom 12) | **€ 0** | Zvw ingehouden; bij overgang tussen werkgeversheffing en inhouding begint de nieuwe reeks op € 0 (HB26 r. 5000–5014) |

**Per genietingsmoment g** (een verloning met betaaldatum in jaar J):

```
1. T(g)            = de loontijdvakken van jaar J waarover op g tijdvakloon wordt genoten
                     (alleen bijzondere beloning → geen tijdvak; zonder tijdvakloon geen heffingsruimte, HB26 §6.2 d)
                     soort: maand / 4 weken / week / dag / kwartaal volgens het loontijdvak (Wet LB art. 25);
                     fulltimer met in- of uitdienst of onbetaald verlof in de periode: volle weken × weekmaximum
                     + resterende werkdagen × dagmaximum, samen hooguit 21,67 dagtijdvakken per maand (HB26 §5.1.1);
                     parttimer: het uitbetalingstijdvak (Wet LB art. 25 lid 4)
2. cum_max(g)      = min(jaarbedrag, cum_max(vorige g) + Σ tijdvakmaxima van de nog niet meegetelde delen van T(g))
                     (overlap telt niet dubbel, HB26 §6.7.4; niet verzekerd op g → geen tijdvak voor die reeks;
                      anoniementarief → geen maximum)
3. cum_loon(g)     = cum_loon(vorige g) + Σ loon SV (resp. Zvw-loon) van alle IKV's op g (ook bijzonder loon)
4. cum_grondslag(g)= min(cum_loon(g), cum_max(g));   voor Zvw daarna max(0, …)
5. aanwas(g)       = cum_grondslag(g) − cum_grondslag(vorige g)
6. aanwas_ikv      = rekenkundig(aanwas × loonSV_ikv(g) / Σ loonSV(g), 2); het afrondingsverschil gaat naar de IKV
                     met het grootste aandeel, zodat Σ aanwas_ikv = aanwas (HB26 §6.7.2; productkeuze, LAAG).
                     Is Σ loonSV(g) ≤ 0 terwijl aanwas ≠ 0, of heeft een IKV negatief loon SV: blokkerend SC-53
                     "Verdeling over dienstverbanden niet automatisch mogelijk" (behoudend, G4)
7. premie          = rekenkundig(aanwas_ikv × percentage, 2) per fonds per IKV (SF-2); samenloop AWf hoog/laag
                     of Aof laag/hoog binnen één aanwas: eerst evenredig splitsen (HB26 §6.7.2), dan per deel premie
```

Regels die de bouw MOET volgen:

- **Tijdvakmaxima en jaarbedrag** komen als parameter uit `data/loon/premies.csv` (`max_premieloon_dag` … `_jaar`,
  CB26 tabel 11); de kern leidt ze **niet** zelf af (SF-1, SF-9; SF-20 stappen 16 en 27). Het premie-dagbedrag
  (€ 305,41) is een **andere** grootheid dan het maximumdagloon voor uitkeringen (€ 304,25; §12.6, SF-9).
- **Laatste tijdvak:** geen automatische ophoging naar het jaarbedrag. 12 maandtijdvakken geven € 79.408,92
  (12 × € 6.617,41); 13 vierwekentijdvakken € 79.408,94. Alleen een **extra** tijdvak (53e week, extra loontijdvak) kan
  tot het jaarbedrag aanvullen (HB26 §6.7.3, SF-1, SF-14).
- **53e week** (4-wekenverloning, P1, SF-14): standaard apart verlonen met het weekmaximum; als 5-weekperiode samen met
  periode 13 (instelling) tot het jaarbedrag.
- **Nabetaling** (SF-12): tijdvakken van het lopende jaar waarover nu voor het eerst tijdvakloon wordt betaald, worden
  aan `cum_max` toegevoegd; tijdvakken van een vorig jaar niet; het hele bedrag telt in `cum_loon` van de
  betaalverloning.
- **Correctie** van een eerder tijdvak: de hele reeks vanaf het gecorrigeerde genietingsmoment opnieuw doorrekenen;
  verschillen per tijdvak (§8.6 B).
- **Negatief loon** (P1, SF-15): negatieve aanwas en negatieve premies werknemersverzekeringen mogen; de Zvw-grondslag
  wordt cumulatief nooit negatief (geen negatieve bijdrage of werkgeversheffing).
- **Methode bij meerdere dagtijdvakken:** methode 2 ("totaal"), vast (SF-1; HB26 r. 5407–5426).
- AWf: percentage laag of hoog per IKV volgens de contractindicaties op de datum aanvang van het aangiftetijdvak
  (§6.6a, SF-10). Aof: laag of hoog per werkgever per jaar. Wko: opslag op de Aof-grondslag. Whk: beschikkingspercentage.
- **Afronding premies (besluit SF-2):** `rekenkundig(aanwas_ikv × percentage, 2)` per fonds per IKV, zonder
  tussenafronding van de aanwas; afronden "in het voordeel" gebruikt het product niet; negatieve premies symmetrisch.
  In de collectieve aangifte is het totaal de afgeronde som van de **onafgeronde** IKV-bedragen (GS27 r. 1982–1989, §9.3).
- **Tests (SAL-021, verwachting letterlijk uit HB26, niet zelf berekend — H11):** Vb 2 (4.300 / 5.500 / 5.500 → aanwas
  4.300 / 5.500 / 5.200); Vb 3 Zvw; Vb 4 negatief loon; Vb 5 (alleen vakantiebijslag in mei); Vb 6 en 7 (geen
  tijdvakloon, inhaaleffect); §6.7.4 Vb 3 (overlap); §6.7.2 samenloop AWf en Aof (bedragen F–J); §6.7.3 53e week;
  §6.7.5 Vb 2 en 3, §6.7.6 Vb 2; echte 2026-waarden 12 × 6.617,41 = 79.408,92 en 13 × 6.108,38 = 79.408,94. De
  regelnummers staan in SF-1.

### 7.6 Bijzondere beloningen (HB26 §9.3.6, RV26 h3)

1. **Jaarloon voor de tabel** = loon LB/PH (kolom 14) over het **hele vorige kalenderjaar** bij deze werkgever, voor
   alle IKV's van deze werknemer samen. Werkte de werknemer een deel van het vorige jaar: herleiden naar een
   jaarloon (voorbeeld HB26: in dienst 15 november, cumulatief € 3.000 → € 3.000 / 1,5 × 12 = € 24.000).
   Nieuw dit jaar: herleiden op basis van het lopende jaar, alsof de werknemer het hele jaar loon krijgt.
   Bij overstap: jaarloon vorig jaar is een **beginstand** (§11.6). Mee tellen ook: loon onder een ander subnummer,
   doorbetaald loon van een andere werkgever of uitkeringsinstantie, de UWV-uitkering bij een aanvulling en het loon
   van een werkgever in dezelfde samenhangende groep (HB26 §9.3.6 "Loon bij elkaar optellen", Let op 3 en 4). Het
   **aantal maanden** voor de herleiding geeft de gebruiker op: de bron geeft alleen het voorbeeld (15 november =
   1,5 maand), geen telregel voor een deel van een maand. De herleiding wordt rekenkundig op centen afgerond (I2;
   de bron noemt geen afronding). Gebouwd in SAL-022 (`bepaal_jaarloon`).
2. **Percentage** opzoeken in de officiële tabel bijzondere beloningen: het **lagere** tabelbedrag dat het
   dichtst bij het jaarloon ligt; kolom op leeftijdsgroep en korting. Met loonheffingskorting: standaardtarief **plus**
   verrekeningspercentage loonheffingskorting (kan negatief zijn).
3. **Inhouding (besluit SF-3)** = `rekenkundig(bijzonder loon × (standaardtarief + verrekeningspercentage), 2)`: **één**
   vermenigvuldiging met het opgetelde percentage (HB26 r. 9939–9940 staat optellen toe), dan HALF_UP op centen. Een
   machtiging lager percentage vervangt de som. Test (SAL-022): HB26-voorbeeld jaarloon € 70.000 → tabelregel € 58.876 →
   37,48% + 12,85% = 50,33%. De bedragen en percentages van dat voorbeeld zijn volgens het Handboek zelf **fictief**
   (HB26 r. 10050); de test gebruikt daarom het tabeldeel uit het voorbeeld, niet de officiële tabel (die geeft voor
   2026 regel € 59.783 → 37,56% + 12,91% = 50,47%).
4. **Machtiging lager percentage** van de Belastingdienst: het percentage uit de machtiging overschrijft de tabel
   voor dat jaar; kopie van de machtiging als document verplicht (HB26 §9.3.6). Een machtiging voor een ander jaar
   wordt geweigerd; is het percentage niet lager dan de tabel, dan geldt de tabel met een melding (de machtiging
   staat alleen een **lager** percentage toe).
5. **Vrijwillig hogere inhouding**: alleen met toestemming van de werknemer (document), P2.
6. Bron van de percentages: de officiële tabelbestanden (belastingdienst.nl/tabellen) staan in
   `data/loon/bijzondere-beloningen.csv` (één bestand, versie per rij, zoals `loonheffing-parameters.csv`; bevinding
   F942/F953). **De kern rekent de percentages niet zelf uit.**
7. **Tabel bijzondere beloningen of tijdvaktabel** (HB26 §9.3.5 en §9.3.6): verplicht de tabel bijzondere
   beloningen voor gratificaties, tantièmes, transitievergoedingen en andere schadeloosstellingen, vakantiebijslag,
   eindejaarsuitkering en uitbetaling van niet-opgenomen vakantiedagen; **keuze** (tabel bijzondere beloningen, of
   tijdvaktabel met de herberekeningsmethode) voor beloningen over een ander tijdvak en nabetalingen over een vorig
   kalenderjaar; **alleen de tijdvaktabel** voor vakantiebijslag per loontijdvak (Let op 1), een nabetaling van
   tijdvakloon zonder eerder betaald tijdvakloon, en bij 2 of meer lonen uit vroegere dienstbetrekking met
   verschillende loontijdvakken. Bij een keuze kiest de werkgever; het Handboek kent geen voordeelregel en de kern
   kiest niet zelf. De herberekeningsmethode zelf en de afkoopsom van een lijfrente (grens € 5.429, niet in
   `data/loon/`) zijn nog niet gebouwd.

### 7.7 AWf laag of hoog, en herziening

| Situatie | Uitkomst | Moment |
|---|---|---|
| Schriftelijk contract onbepaalde tijd, geen oproep, contractdocument aanwezig | Laag | Stand op de datum aanvang van het aangiftetijdvak; een wijziging werkt vanaf het eerste genietingsmoment in het **volgende** aangiftetijdvak (SF-10 correctie 3) |
| Eén van die drie ontbreekt | Hoog | Idem |
| < 21 jaar **bij aanvang van het aangiftetijdvak**, ≤ 52 uur (maand) of ≤ 48 uur (4 weken) **over alle IKV's** in dat aangiftetijdvak | Laag | Per aangiftetijdvak (SF-10) |
| BBL zonder uitzendbeding | Laag | Elk tijdvak |
| Einde dienstbetrekking binnen 2 maanden na aanvang | **Herzien**: alle tijdvakken hoog, rubriek "AWf herzien" | Bij uitdienst (§11.4) |
| Meer dan 30% extra verloonde uren in het kalenderjaar, berekend volgens de stappen van HB26 (percentage naar beneden afgerond op een heel procent, herzien vanaf **31%**; contracturen per maand × 13/3 (stap van HB26 voor de herziening; niet de WML-toets, die volgt SF-11); gemiddelde arbeidsomvang naar boven afgerond op hele uren; weken in kalenderdagen; afrondingen volgens SF-20 stap 23), en gemiddeld contract ≤ 30 uur/week. **Niet** bij BBL en jonger dan 21 | **Herzien** | Bij jaareinde of bij uitdienst; SAL-061 neemt de stappen van HB26 r. 6496, 6570–6619 letterlijk over |

Herziening is een **correctie** in de aangifte (§9.6) en een extra werkgeverslast; de kern rekent het verschil en
toont het vóór de gebruiker akkoord geeft.

### 7.8 WML-toets (WML art. 7–13; Rijksoverheid "opbouw minimumloon")

```
wml_uurloon      = parameter(leeftijd, datum)                                  // per 1-1 en 1-7; peildatum §6.6a
wml_loon         = som van componenten met telt_mee_voor_wml = ja
betaalde_uren    = uren in de verloningsperiode waarover loon is betaald (gewerkt, overwerk, verlof, ziekte)
toets            = wml_loon / betaalde_uren ≥ wml_uurloon  (op 2 decimalen vergelijken)
```

- **Uren per periode.** Zijn de uren voor de periode ingevoerd (uurloners, mutaties), dan gebruikt de toets die.
  Bij een vast maandloon met een vaste weekduur geldt **besluit SF-11** (W-WML art. 11 lid 1, SZW-FAQ vraag 11):
  `uren_per_maand = jaaruren volgens het weekrooster / 12`, onafgerond, met het uurloon dat in die maand geldt. Het
  dienstverband krijgt daarvoor een **weekrooster** (uren per weekdag, §6.4). Zonder rooster rekent de toets met
  `weekuren × 53 / 12` als bovengrens en geeft zij alleen een **waarschuwing** "Mogelijk onder het minimumloon; vul het
  werkrooster in". De eerdere factor `13/3` vervalt: die onderschat in jaren met 261 of 262 werkdagen.
- Uitkomst onder het minimum met ingevoerde uren: **blokkerend** voor goedkeuren, met het tekort per uur en in totaal.
  Ook bij ziekte in het eerste jaar (BW 7:629: minimaal WML).
- **Verjaardag of 1 juli binnen het tijdvak (besluit SF-6):** uren vóór de datum tegen het oude uurloon, vanaf de datum
  tegen het nieuwe. Bij een vast maandloon mag het hogere uurloon voor de hele maand (standaard; instelling per
  loonregeling). Een week- of 4-wekenperiode zonder uren per dag: het **hoogste** uurloon voor de hele periode
  (behoudend, zekerheid LAAG). De peildatum van de leeftijd zelf is `ONBEKEND` (§20.3).
- **In of uit dienst in de loop van het jaar of de maand** (SF-11): de wet en de FAQ geven geen regel → `ONBEKEND`;
  behoudend: toets op de roosteruren van de werkelijk in dienst doorgebrachte dagen van die maand, alleen als
  waarschuwing (SC-20a).
- **Tests (SAL-024):** SZW-FAQ voorbeeld 4 en 5 (SF-6), voorbeeld 6 en 7 met de onafgeronde tussenwaarde (SF-11), en
  een test dat 2024 ma–vr 40 uur 174 2/3 uur per maand geeft.
- Inhoudingen mogen het loon niet onder het WML brengen (WML art. 13): controle SC-21 (§14). **Pensioenpremie**
  (fonds of verzekeraar/PPI) mag wel onder het WML (WML art. 13 lid 2, BW 7:631 lid 3; SF-8 punt 5).

### 7.9 Parameters: contract, versies en jaarwissel

**Bestanden** (taken SAL-001 en SAL-003; contract volgt `data/README.md` en D5: `;`, UTF-8 met BOM, gelijke kolommen,
geen `;` in tekst). De bestanden met de stand "gegenereerd" maakt `tools/loon/genereer_parameters.py` uit de officiële
bronnen in `tools/loon/bronnen.json`; de generator controleert elk citaat letterlijk tegen de bron. Niet met de hand
bewerken: een wijziging is een nieuwe versie (zie hieronder).

| Bestand | Inhoud | Sleutel | Stand 20-10-2026 |
|---|---|---|---|
| `data/loon/versies.csv` | Versies met publicatiestatus en SHA-256 van de bron | `versie` | gegenereerd (2026-definitief, 2027-prinsjesdag) |
| `data/loon/loonheffing-parameters.csv` | Symbolen RV per woonland, leeftijdsgroep, kleur (wit/groen) en herleidingskolom (Std, AG, BH, CI, DJ, EK, FL van de bijlage RV26); algemene symbolen (Lv, F) met `alle` | `jaar;versie;woonland;leeftijdsgroep;kleur;herleiding;symbool` | gegenereerd: 2026 uit de bijlage RV26, 2027 uit blad 'Parameters' van de Prinsjesdag-werkmap (zelfde vorm); een lege cel (n.v.t.) geeft geen rij |
| `data/loon/herleiding-parameters.csv` | Substitutiewaarden RV h7–9 (P1). Of de herleidingskolommen van de bijlage RV26 deze al dekken, stelt P1 vast (`TE VALIDEREN`) | `jaar;versie;situatie;symbool` | nog niet |
| `data/loon/bijzondere-beloningen-<jaar>.csv` | Officiële tabel bijzondere beloningen | `jaar;versie;kleur;jaarloon_vanaf` | nog niet; de officiële tabellen staan als fixture in `crates/boekhoud-loon/tests/fixtures/` (SAL-019) |
| `data/loon/premies.csv` | AWf laag/hoog, Aof laag/hoog, Wko, Ufo, Zvw, gemiddeld premieloon, grenzen werkgeversgrootte, maximum premieloon per tijdvak | `jaar;versie;soort` | gegenereerd (2026) |
| `data/loon/sectorpremies-whk.csv` | Sectorpremie kleine werkgever per sector | `jaar;versie;sector` | nog niet |
| `data/loon/minimumloon.csv` | WML-uurloon per leeftijd met `geldig_van`/`geldig_tot` (1-1, 1-7); "21" betekent 21 jaar en ouder | `jaar;versie;geldig_van;leeftijd` | gegenereerd (2026); 2027 `ONBEKEND` |
| `data/loon/situaties.csv` | Beslistabel situatie → GS-codes voor de indienstwizard (§11.1), besluit SF-13 | `jaar;situatie` | met de hand (SAL-004): S1–S9 voor 2027, prioriteit SB-22, alle rijen `te-valideren`; codes gecontroleerd tegen de codelijst van het jaar (`boekhoud_loon::situaties`) |
| `data/loon/wkr.csv` | Vrije ruimte, grens, eindheffing, gerichte vrijstellingen (km, thuiswerk, verhuizing), normbedragen | `jaar;versie;soort` | gegenereerd (2026; 2027 alleen vrije ruimte schijf 1) |
| `data/loon/loonheffing-overig.csv` | Anoniementarief, jonggehandicaptenkorting, gebruikelijk loon | `jaar;versie;soort` | gegenereerd (2026). **Ontbreekt nog:** de drempel fictief loon zonder loon (€ 5.000 in 2026, HB26 §18.1; SF-19, nodig voor SAL-080; 2027 `ONBEKEND`) en het maximumdagloon voor uitkeringen met `geldig_van` (01-01-2026 € 304,25; 01-07-2026 € 309,91 `te-valideren`; SF-9, P1) |
| `data/loon/auto-bijtelling.csv` | Bijtellingspercentages, korting en cap nul-emissie | `jaar;versie;soort` | gegenereerd (2026) |
| `data/loon/lkv.csv` | LKV-bedragen per soort (P2) | `jaar;soort` | nog niet |
| `data/loon/tijdvakken-<jaar>.csv` | Officiële tijdvakcodes en uiterste aangifte- en betaaldatums | `jaar;tijdvakcode` | gegenereerd (2026, 2027) |
| `data/loon/codes-*.csv` | Codelijsten uit GS27 (besluit SF-13, T1–T6) | per lijst | zie SAL-002 |
| `data/loon/looncomponenten.csv` | Systeemcatalogus looncomponenten (§6.5) | `code` | met de hand (SAL-004): 13 P0-systeemsoorten, alle `te-valideren` (`boekhoud_loon::componenten`). `VOORSCHOT` en `VOORSCHOT_VERREKENING` ontbreken bewust: HB26 r. 8930–8932 behandelt een voorschot op het loon als loon bij uitbetaling, wat afwijkt van de netto-opzet in §6.5 (open punt) |
| `data/loon/controles.csv` | Controles (§14) met bron | `code` | met de hand (SAL-004): de 47 P0-controles met gebruikerstekst en herstelactie (concept, nog te beoordelen in SAL-059), SB-26 en SB-29 als kolom, alle `te-valideren` (`boekhoud_loon::controles`) |
| `data/loon/transitievergoeding.csv` | Vast maximumbedrag 2026 (`maximum_vast_bedrag`) als **bevroren** deel van de uitgebrachte versie `2026-definitief`; de kern leest het maximum sinds besluit D-F800 uit `civiele-bedragen.csv` | `jaar;versie;soort` | gegenereerd (2026), geen nieuwe rijen |
| `data/loon/civiele-bedragen.csv` | Civiele bedragen met geldigheidsdatum, los van de loonheffingsversies (besluit D-F800): vast maximum transitievergoeding per einddatum (BW 7:673 lid 2 en 3; dit bedrag of het loon over twaalf maanden als dat hoger is — die keuze maakt de kern) | `soort;geldig_van` | gegenereerd (2020–2026 uit de Staatscourant); 2027 `ONBEKEND` |

Elke datarij heeft `bron` (document, plaats en URL), `citaat` (letterlijke tekst uit de bron; leeg bij een xlsx-cel,
want daar is de plaats de cel) en `status` (`te-valideren` \| `geverifieerd`). De kolom heet `status`, zoals in de rest
van `data/` (de eerdere naam `verificatie` in dit ontwerp vervalt). Getallen staan met een punt als decimaalteken. Eenheden in `loonheffing-parameters.csv` volgen de Rekenvoorschriften: `b1`–`b3` en
`bmax` in procenten (35.75 = 35,75%); de factoren `arko`, `arka`, `ahka`, `ouka`, `flb*` en `fph*` als fractie (0.08324);
de overige symbolen in euro's per jaar; `Lv` in euro's; `F_*` is een aantal tijdvakken per jaar.
`geverifieerd` alleen als de waarde letterlijk tegen de bron is gecontroleerd door een tweede controle (D8); die controle is
herhaalbaar met `tools/loon/tweede_controle_lezer.py` (besluit D-F801, andere lezers dan de generatoren). Los
daarvan heeft elke `(jaar, versie)` een **`publicatiestatus`** in `data/loon/versies.csv`: `voorlopig` (bijvoorbeeld
Prinsjesdag), `definitief` of `ingetrokken` (vervangen door een correctie).

| publicatiestatus | verificatie van alle rijen | Berekenen | Definitief maken |
|---|---|---|---|
| `voorlopig` | elk | ja | **nee** (SC-02) |
| `definitief` | `te-valideren` | ja | **Besluit SB-16: instelling.** Standaard: ja, met een waarschuwing bij definitief maken en het label "Rekenregels nog niet extra gecontroleerd" op de loonstrook en de pagina "Hoe wij rekenen". De gebruiker kan kiezen voor "eerst de tweede controle" (dan nee) |
| `definitief` | `geverifieerd` | ja | ja |
| `ingetrokken` | elk | nee | nee |

De verificatie onder SB-16 geldt voor alle databestanden waarmee een verloning rekent, ook
`data/loon/bijzondere-beloningen.csv` (SAL-020; nu nog `te-valideren`, F942). `Parameterset::verificatie` telt dat
bestand niet mee; de rekenkern geeft daarom in de uitkomst en het rekenpad een melding "Waarde te valideren: …" bij
elke gebruikte rij of parameter die `te-valideren` is, en "Voorlopige parameters …" bij een voorlopige versie
(`waarschuwingen`, `versie`, `publicatiestatus` in `Tijdvakuitkomst` en `Bijzonderuitkomst`). Het definitief maken
(SAL-032) neemt die meldingen mee in het oordeel.

**Onveranderlijke versies.** Een uitgebrachte versie wordt nooit in-place gewijzigd (zoals RV26 versie 1 → 2): een
correctie is een **nieuwe** versie, de oude wordt `ingetrokken`. De verloning slaat de inhoudshash van de set op; een
test faalt als de inhoud van een uitgebrachte versie verandert.

**Versies binnen een jaar.** De Belastingdienst publiceert per jaar een structuurversie, een Prinsjesdagversie,
een Tweede Kamerversie en soms correcties gedurende het jaar (RV26 versie 2; CB26 uitgave 4 met terugwerkende
kracht voor de km-vergoeding). Regels:

1. Een verloning legt de parameterversie vast bij `berekend`.
2. Een **definitieve** verloning wordt nooit stil herberekend. Komt er een nieuwe versie die een definitieve
   verloning raakt, dan toont het product: "Er is een nieuwe versie van de loonheffingstabellen 2027. Dit raakt
   3 verloningen. Bekijk het verschil." De gebruiker kan een **correctierun** maken (§8.6).
3. Een verloning met een versie met status `voorlopig` (bijvoorbeeld Prinsjesdag) kan **niet** definitief worden
   gemaakt voor een tijdvak in dat jaar. Melding: "De definitieve tabellen voor 2027 zijn nog niet in deze versie
   van het programma. Installeer de update." (blokkerend, SC-02).
4. Updates zijn handmatig (release 0.1, §0.4). Het product toont vanaf 1 november een melding (aandacht) en vanaf
   1 december een blokkerende melding als de parameters voor het volgende jaar ontbreken.
5. Omdat de definitieve tabellen pas half december komen en het minimumloon per 1 juli rond mei, is een app-release
   als enige leverweg een risico op te late salarissen. **Besluit SB-8 (P1):** een **ondertekend parameterpakket**
   los van de app-release (Ed25519, zelfde sleutelbeheer als de fiscale feed, `docs/LARAVEL-BACKEND.md` §12, met een
   nieuwe `soort`; taak SAL-088). Tot dat pakket bestaat: vaste releases in december en juni, en de melding vanaf
   1 november.

### 7.10 Pro rata bij in- en uitdiensttreding

**Besluit SB-6:** vaste maandcomponenten worden bij in- of uitdienst gedurende het tijdvak naar rato van
**werkdagen** berekend: `bedrag × werkdagen_in_dienst / werkdagen_in_maand`, rekenkundig op 2 decimalen. Werkdagen
zijn maandag t/m vrijdag; of erkende feestdagen meetellen is een tweede instelling (standaard: tellen mee als werkdag,
VOORSTEL). De methode is een **instelling per loonregeling** (werkdagen of kalenderdagen), standaard werkdagen. Er is
geen wettelijke regel gevonden; dit is een productkeuze.

### 7.11 Rekenpad en uitleg (D2)

Voor elke regel op de loonstrook bouwt de kern een rekenpad met: de stappen R1–R14 die de regel raakten, de
parameters met bron en versie, en het verschil met het vorige tijdvak met de oorzaak (nieuw tarief, andere uren,
andere tabel, VCR-maximum bereikt, korting afgebouwd). Het scherm "Waarom dit bedrag?" (§17.4) toont dit **zonder
AI**. AI mag het in gewone taal herformuleren (§16), nooit de bedragen.

---

## 8. Verloning: de maandelijkse cyclus

### 8.1 Het proces in één oogopslag: twee sporen

De verloning en de aangifte hebben elk een eigen ritme en een eigen deadline. Het product toont ze als **twee
sporen** (D11, maandafsluitkaart):

```
Spoor 1 — Verlonen en uitbetalen (bij de loondatum)
  Mutaties → Berekenen en controleren → Akkoord en definitief → Betaalbestand → Loonstroken opslaan

Spoor 2 — Aangifte en afdracht (per aangiftetijdvak, uiterlijk de datum uit de officiële lijst)
  Aangifte opbouwen → Aansluiten → Indienen (invulhulp/XML) → Kenmerk invoeren → Afdracht betalen → Afletteren
```

Betalen hoeft niet te wachten op de aangifte. Het advies "loonstroken vrijgeven na de aangifte" (§13.1.6) geldt
alleen voor de *verstrekking* van de loonstrook, niet voor de betaling.

### 8.2 Statussen en overgangen

| Van | Naar | Wie | Voorwaarde | Terug mogelijk? |
|---|---|---|---|---|
| — | `concept` | Verloning:S | Geen andere reguliere verloning voor deze verloningsperiode in `concept`…`definitief` (**partiële unieke index** op `(administratie_id, verloningsperiode)` voor soort `regulier` en status ≠ `geannuleerd`); eerste periode of vorige periode `definitief` | — |
| `concept` | `berekend` | Verloning:S | Parameters voor het jaar aanwezig en niet `ingetrokken` | Ja, naar `concept` |
| `berekend` | `gecontroleerd` | systeem | Alle controles gedraaid (§14); geen blokkerende | Ja |
| `gecontroleerd` | `goedgekeurd` | Verloning:A | Gebruiker heeft de samenvatting gezien; `bevestigd: true` | Ja, intrekken goedkeuring (audit) |
| `goedgekeurd` | `definitief` | Verloning:A | Publicatiestatus en verificatie volgens §7.9; invoerhash ongewijzigd; boekingsperiode open | **Nee** (H4) — alleen correctierun |
| `definitief` | `betaald` | systeem bij afletteren, of gebruiker met datum | Alle netto-betalingen gekoppeld; **gedeeltelijk betaald** is een afgeleide weergave (x van y medewerkers), geen status | Ja, ontkoppelen |
| `concept`…`goedgekeurd` | `geannuleerd` | Verloning:S | Reden verplicht; auditregel | Nee |
| `berekend`…`goedgekeurd` | `concept` | systeem | (a) invoerhash wijzigt (nieuwe mutatie, stamgegevens, cumulatieven door een correctie van een eerdere periode); (b) nieuwe parameterversie voor het jaar; melding "Opnieuw berekenen nodig: …" | — |

**Eén gebruiker.** Op een desktop met één gebruiker (of als de instelling "vier-ogen" uit staat, standaard uit) zijn
goedkeuren en definitief maken **één handeling** met één bevestiging: "Na definitief maken kunt u deze verloning niet
meer wijzigen; een fout herstelt u met een correctie." Met vier-ogen aan: goedkeuren en definitief door twee
verschillende gebruikers.

**Definitief maken is één transactie** (§8.8): verloning `definitief`, journaalpost geboekt, koppeling
`verloning_boeking`, auditregel — alles of niets.

**Periode gesloten.** Valt de boekingsdatum (§6.6a) in een gesloten grootboekperiode, dan weigert de kern (bestaande
regel `niet-in-gesloten-periode`). Het product zegt: "De periode maart 2027 is afgesloten. Heropenen kan niet; boek
deze verloning in een open periode." met keuze voor een boekingsdatum in de eerste open periode (auditregel).

### 8.3 Mutaties (variabele invoer)

| Soort | Invoer | Bron |
|---|---|---|
| Gewerkte uren, overuren, toeslaguren | Per IKV: aantal × tarief of percentage uit de loonregeling | Handmatig, plakken uit spreadsheet en CSV-import (P1), urenmodule (na V122) |
| Eenmalige bedragen | Bonus, gratificatie, voorschot, netto vergoeding, nabetaling | Handmatig |
| Reiskosten en thuiswerken (P0) | Kilometers of dagen, of een vast bedrag | Handmatig (§12.1) |
| Bruto correctie | Bedrag + verplichte reden (ontsnappingsroute voor wat nog niet als component bestaat) | Handmatig; auditregel |
| Declaraties | Netto vergoeding met WKR-soort en bijlage | Handmatig, P2 uit Bon scannen |
| Verlof opgenomen | Uren of dagen | Verlofmodule (§12.4, P1) |
| Ziekte | Uit de verzuimregistratie (§12.6, P1) | Automatisch |
| Wijziging vaste gegevens | Nieuw salaris, uren, korting | Via de medewerker (met `geldig_van`), niet als mutatie |

**"Kopieer vorige maand"** zet alle mutaties van de vorige periode klaar (met markering "gekopieerd"), zodat de
gebruiker alleen afwijkingen aanpast (D10).

**Mutatieoverzicht** vóór berekenen: per IKV wat er anders is dan vorige maand. Dit is ook de basis voor de
controle "afwijking > x% ten opzichte van vorige maand" (§14).

### 8.4 Samenvatting vóór akkoord

Het akkoordscherm toont minimaal: aantal IKV's, totaal bruto, totaal netto, totaal LB/PH, totaal premies en Zvw,
werkgeverslasten, te betalen aan medewerkers, te betalen aan de Belastingdienst (voorlopig; de aangifte bepaalt het
bedrag), de journaalpost (rekeningen en bedragen), de top-5 grootste verschillen met vorige maand, en alle
waarschuwingen. Knop: **"Akkoord en definitief maken"** (één gebruiker) of **"Goedkeuren"** (vier-ogen).

### 8.5 Proefverloning

Een verloning met soort `proef` doorloopt `concept`→`gecontroleerd`, wordt nooit definitief, boekt nooit en telt
nergens mee. Gebruik: overstap vergelijken (§11.6), scenario's (D7), "wat verandert er per 1 januari" (D8).
Proefverloningen worden **na 90 dagen** verwijderd (VOORSTEL), met een melding 14 dagen vooraf en de keuze "Bewaren".
Het opruimen gebeurt bij het openen van de administratie (er is geen planner), niet in een gearchiveerde
administratie. Een proefverloning wordt **niet geannuleerd**: zij telt nergens mee en
verdwijnt vanzelf (besluit SAL-WERKSTROOM-9). Vier-ogen (§8.2) kan niet worden uitgezet zolang er een goedgekeurde
verloning openstaat (SAL-WERKSTROOM-9).

### 8.6 Nabetaling, correctie en terugwerkende kracht

Er zijn **twee verschillende situaties**; het product vraagt welke van de twee het is.

**A. Loonwijziging met terugwerkende kracht (géén fout).** Bijvoorbeeld een cao-verhoging per januari die in april
bekend wordt. Bij de standaardsystematiek **loon-in** (§6.2) is de nabetaling loon van het tijdvak waarin zij wordt
betaald (HB26 h9). Het product (**besluit SF-12**):
1. berekent per verstreken periode het verschil (bruto) en zet het als component `NABETALING` in de **lopende**
   verloning;
2. kiest de tabel:
   - **over tijdvakken waarover al eerder tijdvakloon is betaald:** de instelling uit §6.2: standaard de **tabel
     bijzondere beloningen**, of de **herberekeningsmethode** van HB26 r. 9678–9696: (1) loon van het langste tijdvak plus
     de andere lonen in dat tijdvak; (2) de tabel van dat tijdvak die geldt op het moment van uitbetalen; (3) dezelfde
     tabel over het andere loon; (4) het verschil is de inhouding, idem de arbeidskorting. Bestaat er geen tabel voor
     dat tijdvak, dan herleiden naar de maand-, week- of dagtabel × n (HB26 r. 9542–9568). De eerdere tekst "per
     verstreken periode herberekenen" vervalt (bevinding LOW);
   - **over tijdvakken zonder eerder tijdvakloon** (achterstallig loon, aanloop, in één keer betaald): **verplicht de
     tijdvaktabel** × aantal tijdvakken, met de tabel die op het moment van betalen geldt; de tabel bijzondere beloningen
     is dan niet beschikbaar (blokkerend SC-59, HB26 r. 9753–9766);
3. voegt de tijdvakken van het lopende jaar waarover nu voor het eerst tijdvakloon wordt betaald toe aan het
   VCR-maximum; tijdvakken van een vorig jaar niet (§7.5);
4. geeft het aan in het aangiftetijdvak van betaling. Geen correctie van eerdere aangiften.

Tests (SAL-035, P0 voor de verplichte tijdvaktabel en de bb-tabel; SAL-037 voor de herberekening): HB26 Vb 6
(kwartaaltabel € 220,00 − € 155,00 = € 65,00), Vb 7 (€ 2.800 over 2 maanden → € 78,00, arbeidskorting € 230,00) en
Vb 8 (6 × € 2.500 in april → 6 × € 300,00 = € 1.800,00); bedragen in HB26 zijn fictief, de verwachting komt uit HB26.

Bij **loon-over** (alleen binnen hetzelfde kalenderjaar, als bestendige gedragslijn, P1) wordt de nabetaling als
correctie van de eerdere tijdvakken verwerkt (zie B), verzonden tegelijk met de aangifte van het tijdvak van betaling.
Een nabetaling over een **vorig jaar** is altijd loon-in, ook bij loon-over (HB26 r. 9022–9026). Loon dat in januari
wordt betaald over het vorige jaar mag alleen met de instelling "december in januari" in de laatste aangifte van dat
jaar (P1, SF-12).

**B. Fout herstellen (correctie).** Bijvoorbeeld een verkeerd ingevoerd uurloon in maart. Een definitieve verloning
wordt nooit gewijzigd. Een correctie is een nieuwe verloning van soort `correctie` voor **dezelfde
verloningsperiode** met `vervangt_verloning_id`; de kern rekent de volledige nieuwe uitkomst en het verschil.

| Gevolg | Hoe |
|---|---|
| Doorwerking | Een correctie in maart raakt via VCR ook april en mei als die al definitief zijn. De kern maakt voor elke latere definitieve periode van dat jaar automatisch een correctieverloning en toont de verschillen per periode. De gebruiker keurt de **hele reeks** in één keer goed; definitief maken is één transactie. Latere verloningen die nog niet definitief zijn, gaan terug naar `concept` (§8.2) |
| Grootboek | **Eén verschilboeking per correctiereeks**. **Boekingsdatum:** de laatste dag van de **laatste** gecorrigeerde verloningsperiode als die grootboekperiode open is; anders de eerste dag van de eerste open periode **ná** die periode (nooit ervóór). Per rekening het saldo van alle verschillen. Een negatief verschil wordt een regel aan de andere kant (de kern accepteert alleen bedragen > 0, `grootboek.rs:546`). Koppeling via `verloning_boeking` met rol `verschil` voor elke verloning in de reeks; omschrijving "Correctie salarissen maart–mei 2027" |
| Medewerker | Netto verschil als regel "Correctie <periode>" op de volgende loonstrook, of apart betaald: een **instelling** van de administratie (zie *Keuzes bij de correctie* onder deze tabel; besluit SAL-CORR-KEUZE-1). Een terugvordering bij de werknemer (negatief netto) is P1 (negatief loon, **SF-15**): het product vraagt welk van drie paden het is, nooit stil — (a) *gemeld en binnen redelijke termijn terugbetaald*: de betaling geldt als niet gedaan, correctie van de oorspronkelijke verloning; (b) *zelfde jaar*: bij loon-in negatieve kolom 3 in het tijdvak van terugbetaling, het brutobedrag via bruteren van het teruggevraagde netto, negatieve loonheffingen in dat tijdvak toegestaan; (c) *later jaar*: geen correctie van het oude jaar; keuze "verrekenen met positief loon (saldo ≥ 0 per tijdvak)" of "niet verrekenen → negatieve jaaropgaaf, niets in de loonaangifte". Een teruggevorderde vergoeding volgt de soort van de oorspronkelijke vergoeding (belast → negatief loon; eindheffingsloon → negatief eindheffingsloon; gericht vrijgesteld → niets) |
| Aangifte | Een klaargezette aangifte van het tijdvak gaat bij het vaststellen van de correctie terug naar `concept` (§9.5a). Binnen de aangiftetermijn: nieuwe volledige aangifte, die de ingediende aangifte vervangt zodra de gebruiker haar zelf heeft ingediend (I7). Na de termijn, zelfde jaar: correctie in de eerstvolgende aangifte (correctieblok met de nieuwe stand van het hele tijdvak en in het werknemersdeel alleen de gewijzigde dienstverbanden; een al gemelde correctie gaat niet nog eens mee). **Vorig jaar (SF-16, P1):** zolang de uiterste aangiftedatum van het laatste tijdvak van dat jaar niet voorbij is, via (een nieuwe volledige) aangifte over dat laatste tijdvak met correctieblokken; daarna een losse correctie, binnen 8 weken na ontdekking (§9.6) |
| Loonstrook | Een nieuwe loonstrook voor de gecorrigeerde periode met "Gecorrigeerd op <datum>"; de oude blijft bewaard |
| Beslag | Beslag op het nabetaalde deel alleen voor zover het bij tijdige betaling zou hebben gegolden (Rv 475b lid 2) (P1) |

**Fictief loon van de DGA in de reeks (SAL-CORR-FICTIEF-1, `docs/BESLUITEN-FISCAAL.md`).** Raakt de reeks een
verloning met fictief loon (soort `extra` of een correctie in haar keten), dan krijgt die als **laatste schakel** een
correctie in hetzelfde aangiftetijdvak: fictief loon = gebruikelijk loon − herberekend genoten loon (kolom 14 uit de
geldende verloningen met de reeks; de keten van het fictieve loon telt niet mee), nooit negatief. Bij nul of minder is
het een **nihilcorrectie** (alle bedragen nul) die via de ene verschilboeking de heffing op de R/C DGA terugdraait. In
de correctiekaart bevestigt de gebruiker het gebruikelijk loon opnieuw (of vult een nieuw bedrag in), bevestigt hij
het bij een hoger gecorrigeerd jaarloon van een andere werknemer uitdrukkelijk (art. 12a lid 1 onder b) en bevestigt
hij dat de correctie loon van dat kalenderjaar betreft (HB26 §9.2.1). Geweigerd blijven: een dienstbetrekking die in
de loop van het jaar begint of eindigt, een genoten loon dat nul wordt (art. 12a lid 4), meer dan één fictief loon in
één reeks, een reguliere verloning ná het fictieve loon en het rechtstreeks corrigeren van de verloning met fictief
loon. Het individualiseerbaar eindheffingsloon telt mee zoals het op het moment van de correctie per DGA per jaar is
vastgelegd (SAL-EINDHEFFINGSLOON-1, §12.9); de correctie legt het gebruikte bedrag vast als invoerregel.
**Losse correctie van het fictieve loon (SAL-EINDHEFFINGSLOON-2 (c)).** Wijzigt na het vaststellen van de verloning met
fictief loon (soort `extra` of een correctie in haar keten) het individualiseerbaar eindheffingsloon van dat jaar of het
genoten loon, dan corrigeert de gebruiker die verloning los, zonder correctiereeks, via *Correctie maken* op die
verloning. De berekening is die van de reeks: bevestiging van het gebruikelijk loon en van het kalenderjaar, maatstaf
(b), hetzelfde aangiftetijdvak, verschil of nihilcorrectie (nooit negatief) en bij boeken de verschilboeking op de R/C
DGA; de invoerregels (gebruikelijk loon, genoten loon, eindheffingsloon) worden opnieuw vastgelegd en een correctie in
de keten telt niet als genoten loon. Geweigerd: ongewijzigde invoer (een andere fout loopt via de reeks van de reguliere
verloning), een latere vastgestelde verloning in het aangiftejaar, een al vastgestelde correctie op deze verloning, een
loonaangifte die verder is dan concept, een deeljaar en een genoten loon van nul. De opslag schrijft de auditregel bij
het bewaren van de correctie.
**Aangifte van een nihilcorrectie (SAL-NIHIL-AANGIFTE-1).** De inkomstenverhouding van de DGA blijft bestaan en wordt
niet ingetrokken: intrekken is alleen voor een ten onrechte aangegeven inkomstenverhouding (HB26 §14.1.1). De
inkomstenverhouding komt met al haar gegevens van het decembertijdvak (of het tijdvak van de einddatum) in de
correctie: de reguliere loongegevens van dat tijdvak plus het fictieve loon nul. Binnen de aangiftetermijn een nieuwe
volledige aangifte van dat tijdvak (HB26 §14.2.1); daarna een losse correctie, omdat er in hetzelfde jaar geen later
tijdvak is (HB26 §14.2.4). De app volgt dit met de bestaande aangifteroute; de veldregels van de Gegevensspecificaties
2026 zijn niet geraadpleegd (open punt).

**Keuzes bij de correctie (besluiten SAL-CORR-KEUZE-1 t/m 3 en 5, 28-11-2026).** Drie instellingen per administratie op
*Salaris › Instellingen* (kaart *Correcties*), opgeslagen in `salaris_correctie_instelling`. Zonder vastgelegde keuze
geldt de standaard. Lezen: leesrecht op *Salaris — Verloning* of *Salaris — Instellingen*; wijzigen: schrijfrecht op
*Salaris — Instellingen*, met een auditregel (oude en nieuwe keuze). Een keuze geldt voor wat daarna gebeurt; wat al
is betaald of verrekend, verandert niet. De boeking blijft in alle gevallen de bestaande verschilboeking: de keuzes
maken geen journaalbedragen. Elk bedrag komt uit de rekenkern (nieuw netto min oud netto, I5).

| Instelling | Keuzes | Werking |
|---|---|---|
| Netto verschil betalen (SAL-CORR-KEUZE-1) | **Regel op de volgende loonstrook** (standaard) \| Apart betalen | *Regel:* alleen voor een correctie die **op of na het ingangsmoment** van deze keuze is vastgesteld (SAL-CORR-KEUZE-5, zie *Ingangsdatum* hieronder): bij het vaststellen van de **eerste reguliere verloning van dat dienstverband ná de correctie** legt de app in dezelfde transactie de koppeling correctie → verloning vast (`salaris_correctie_afhandeling`, één rij per correctie en dienstverband). De loonstrook van die verloning toont onder *Netto te betalen* de informatieve regel "Correctie <periode>" met het netto verschil en het totaal dat wordt overgemaakt; het betaalbestand van die verloning betaalt het netto plus het verschil. Het loon, de heffingen en de cumulatieven van die periode veranderen niet. Daarna wordt het losse betaalbestand voor dat verschil **geweigerd**, met de periode van de loonstrook in de melding. Bij een correctiereeks komt er per gecorrigeerde periode een regel. *Apart:* er komt geen regel op de loonstrook; de gebruiker maakt het losse betaalbestand |
| Uitvoeringsdatum betaalbestand correctie (SAL-CORR-KEUZE-2) | **Vandaag** (standaard) \| Zelf kiezen (standaard vandaag) | *Vandaag:* het bestand krijgt de datum van de dag waarop het wordt gemaakt; een andere datum wordt geweigerd. *Zelf kiezen:* het bevestigingsvenster toont een datumveld met vandaag als standaard. Een datum in het verleden wordt bij beide keuzes geweigerd, in het venster en in de applicatielaag |
| Betaalbestand bij een correctiereeks (SAL-CORR-KEUZE-3) | **Eén voor de hele reeks** (standaard) \| Eén per correctie | *Reeks:* één pain.001 met **één regel per medewerker** met de som van zijn nabetalingen van alle correcties van de reeks, exact opgeteld; de omschrijving noemt de eerste tot en met de laatste periode. Het bestand is aan **elke** correctie van de reeks gekoppeld (`salaris_correctie_afhandeling`), zodat voor geen van de leden een tweede bestand kan worden gemaakt, ook niet nadat de instelling is gewijzigd. De reeks is de verzameling correcties die één verschilboeking delen. *Per correctie:* elke correctie krijgt haar eigen bestand met alleen haar eigen verschil |

Wat voor alle keuzes geldt:

- **Precies één keer.** Een netto verschil wordt per correctie en dienstverband één keer afgehandeld: op een loonstrook
  óf in een betaalbestand. De primaire sleutel van `salaris_correctie_afhandeling` en de bestaande regel "één actief
  betaalbestand per verloning" bewaken dat; een rij verandert niet en wordt niet verwijderd.
- **Geen volgende verloning.** Komt er voor een medewerker na de correctie geen reguliere verloning meer (bijvoorbeeld
  uit dienst), dan blijft het verschil **open** en blijft het losse betaalbestand mogelijk. Het scherm zegt dat. Maakt
  de gebruiker het losse bestand vóórdat de volgende verloning is vastgesteld, dan komt het verschil niet meer op de
  loonstrook.
- **Alleen de eerste verloning.** Een correctie waarna al een reguliere verloning van dat dienstverband is vastgesteld
  zonder dat het verschil is verrekend (bijvoorbeeld omdat de instelling toen *Apart betalen* was), komt niet alsnog
  op een latere loonstrook; het bedrag blijft open voor het losse bestand.
- **Ingangsdatum van de regel (SAL-CORR-KEUZE-5).** *Regel op de volgende loonstrook* geldt alleen voor een correctie
  waarvan het moment van vaststellen (`definitief_utc`) op of na het ingangsmoment `regel_ingang_utc` van de instelling
  ligt. Een oudere vastgestelde correctie, waarvan het verschil al buiten de app kan zijn betaald, komt nooit op een
  loonstrook: zij blijft open en houdt het losse betaalbestand. Het ingangsmoment is een tijdstip (geen kalenderdatum)
  en wordt gezet (a) bij het bewaren van de regel terwijl die nog niet gold (geen rij of tot dan *Apart*): het moment
  van bewaren; (b) zonder rij bij het eerste vaststellen van een verloning of correctie: de app legt dan de rij met de
  standaardwaarden vast, met dat moment, in dezelfde transactie en met een auditregel. Opnieuw bewaren terwijl de regel
  al gold, verschuift het niet; bij *Apart* is het leeg, en weer terug naar de regel geeft het nieuwe moment, zodat heen
  en weer wisselen een oudere correctie nooit achteraf meeneemt. De invoer kan het moment niet zetten. De kaart
  *Correcties* toont het alleen-lezen (datum en tijd), of meldt dat het nog niet is vastgelegd; de uitleg bij het netto
  verschil van een correctie noemt de voorwaarde. In de transactie van het vastleggen controleert de opslag het opnieuw.
- **Terugvordering.** Een negatief netto verschil wordt **niet verrekend**, ook niet met een nabetaling van dezelfde
  medewerker in een andere periode van de reeks (negatief loon is P1 en tot dan blokkerend, SF-15, SC-22). Het staat
  niet op een loonstrook en niet in een bestand en wordt bij de correctie getoond als *Niet verrekend; blijft
  openstaan*.
- **DGA via de rekening-courant en medewerker zonder IBAN.** Een DGA met nettoloon via de R/C DGA wordt niet via de bank
  betaald en krijgt geen regel; een medewerker zonder IBAN staat niet in een betaalbestand en wordt met reden gemeld.
- **Verzenden blijft menselijk (I7).** De app maakt het bestand pas na bevestiging en verstuurt niets naar de bank.

**Medewerkerportaal (Q-SALCORR-3).** De loonstrook in het medewerkerportaal is dezelfde HTML als de loonstrook in de
app (één opmaakbron, §16.3 van het portaalontwerp) en toont dus ook de regel "Correctie <periode> (nabetaling netto)" en
de rij "Totaal over te maken". De koppeling ligt vast bij het vaststellen van de verloning, vóór elke publicatie; een
eerder gepubliceerde loonstrook wordt niet herschreven. De samenvatting van de publicatie (het netto in de kopkaart en
het inkomensoverzicht) blijft het netto loon van de periode. Het publicatieformaat verandert niet.

**Niet gebouwd:** het intrekken van een betaalbestand (en daarmee het opnieuw openzetten van een afhandeling) bestaat
niet in de app.

### 8.7 Extra verloning in hetzelfde tijdvak (P1)

Bijvoorbeeld een losse bonus na de reguliere run. Soort `extra`; de kern rekent met de tabel bijzondere beloningen
of met de herberekeningsmethode van HB26 r. 9678–9696 (langste tijdvak; zie §8.6 A, **SF-12**), en het verschil is de
extra uitbetaling. Voor de aangifte telt het hele aangiftetijdvak samen. **Meer dan 13 betalingen met tijdvakloon** in
één kalenderjaar (4-wekenverloning met verschoven betaaldatums): elke betaling met tijdvakloon is een tijdvak; het
VCR-maximum blijft begrensd door het jaarbedrag; melding "14e betaling in dit jaar: extra loonheffingskorting"
(SF-14, zekerheid MIDDEL).

### 8.8 De transactie "definitief maken"

Niet via `Praktijk::boek_met_voorwaarde` (die doet een eigen rechtencontrole op `BoekhoudingBoeken`, maakt een
`ConceptBoeking` via `stel_samen` en commit zelf, `boeken.rs:403–442`). In plaats daarvan een nieuwe infrafunctie
naar het patroon van `Opslag::bewaar_afschrijvingen_met_grootboek` (`crates/boekhoud-infra/src/activa.rs:836`):

```
Praktijk::maak_verloning_definitief(verloning_id, bevestigd)      // boekhoud-app
  1. controleer_en_log(Salaris—Verloning, Aanmelden)                // de enige rechtencontrole
  2. weiger als !bevestigd
  3. neem grootboekslot
  4. laad grootboek; herbereken invoerhash; weiger bij verschil
  5. bouw NieuweBoeking uit de uitkomst (boekhoud-loon)
  6. grootboek.boek(...)                                            // valideert balans, periode, rekeningen
  7. Opslag::bewaar_verloning_met_grootboek(tx):                    // boekhoud-infra, één transactie
       grootboek + Grootboekhandeling::Geboekt(id)
       verloning.status = definitief, parameterhash, invoerhash
       verloning_boeking(verloning_id, boeking_id, rol)
       auditregel
```

Bij een fout in stap 6 of 7: niets is veranderd; de foutmelding noemt de oorzaak (periode gesloten, rekening
inactief, ongelijk). Voor een correctiereeks gebeurt hetzelfde met alle verloningen van de reeks in één transactie.

**Gebouwd (SAL-032, 02-12-2026), voor een reguliere of extra verloning.** `Praktijk::stel_verloning_vast_en_boek`
doet stap 1 t/m 6 in de applicatielaag (rechten, bevestiging, vier-ogen, herberekening met invoerhash, de boeking
bouwen en tegen het grootboek valideren) en roept dan `Opslag::stel_verloning_vast_en_boek` aan: één transactie met
de status `definitief` (inclusief het terugzetten van een klaargezette aangifte met haar tegenboeking), het grootboek
met `Grootboekhandeling::Geboekt`, de koppeling `verloning_boeking` en de auditregels. De opslagfunctie hergebruikt
`stel_vast_in` en `koppel_salarisboeking_in` (dezelfde code als `stel_verloning_vast` en
`boek_verloning_met_grootboek`). **Afwijking van de namen in het schema hierboven:** er zijn geen functies
`maak_verloning_definitief` en `bewaar_verloning_met_grootboek`; de bestaande `stel_verloning_vast` en
`boek_verloning_met_grootboek` blijven bestaan (correcties, bestaande aanroepers). **Niet gebouwd:** de correctie en
de correctiereeks in één transactie met haar verschilboeking.

---

## 9. Loonaangifte

### 9.1 Doel

Elke maand (of 4 weken) een **volledige, juiste en tijdige** aangifte loonheffingen, die aansluit op de loonstaat en
het grootboek, en die de gebruiker zelf verstuurt (I7).

### 9.2 Inhoud van het bericht

Het bericht volgt de **gegevensspecificaties en de XSD van het aangiftejaar** (GS27 + `Loonaangifte2027v2.0.xsd`;
voor 2026-correcties de 2026-versies). De bouwagent haalt de structuur uit de XSD, niet uit dit document.

| Deel | Inhoud | Bron |
|---|---|---|
| Bericht | Identificatie, datum en tijdstip aanmaak, contactpersoon, softwarepakket en -versie | GS27 §3.1 |
| Administratieve eenheid | Loonheffingennummer, naam | GS27 §3.2 |
| Tijdvak | Begin- en einddatum (toegestane combinaties uit GS27 0019.1) | GS27 §3.3 |
| Collectieve aangifte | Totalen in **hele euro's**: loon LB/PH, loon SV, premies AWf/Aof/Wko/Whk, Zvw, ingehouden LB/PH, eindheffingen (WKR), afdrachtverminderingen, LKV, saldo; correcties voorgaande tijdvakken | GS27 §4.1–4.2 |
| Werknemersgegevens | Per IKV: identificatie (BSN of personeelsnummer + nummer IKV), adres, inkomstenperiode(n) met codes, en per tijdvak de bedragen met **2 decimalen**. **Datum aanvang inkomstenperiode** ligt nooit vóór het begin van het aangiftetijdvak; anders de 1e datum van het aangiftetijdvak (HB26 r. 11729–11732, SF-14). Aanwas per fonds per IKV uit de VCR-verdeling (SF-1) | GS27 §5 |
| IKV met SrtIV 62 (P1) | **Besluit SF-17b/SF-17c:** tabelcode 020; Zvw K (t/m de maand van de AOW-leeftijd) of M; verzekeringsindicaties WW/ZW/WAO: bij betaling vóór of op de einddatum dezelfde waarde als de witte IKV op die datum, bij betaling erna N/N/N (afgeleid, MIDDEL, `TE VALIDEREN`, te overschrijven met waarschuwing); Loon SV € 0 en alle aanwassen € 0; aard, invloed verzekeringsplicht, contractindicaties, cao, reden einde, incidentele inkomstenvermindering en LKV-indicaties niet aanleveren; verloonde uren 0; begin en einde = betaaldatum (of begin en einde van het aangiftetijdvak); termijnen na de einddatum in een nieuwe 62-IKV | GS27 1823–1825, 1906, 2208, 2336–2340; HB26 §17.2.6; Regeling gegevensuitvraag art. 1a.3 lid 5 |
| Intrekking | Een IKV intrekken (bijvoorbeeld verkeerd BSN) | GS27 §5.8 |

**Consistentieregels.** GS27 bevat genummerde controles (bijvoorbeeld 0001: "Totaal loon LB/PH gelijk aan de
afgeronde som van Loon LB/PH van alle werknemers"). De bouwagent implementeert **alle** validatie- en
consistentieregels van GS van het jaar als lokale controles met hun nummer (taak SAL-031c), zodat de gebruiker de
fout vóór verzending ziet in plaats van na een terugmelding.

### 9.3 Afronding collectief deel

Het collectieve deel is in hele euro's en "mag in het voordeel van de werkgever worden afgerond" (HB26 r. 12009–12015).
**Besluit SB-2b / SF-20 stap 21:** de kern telt eerst **alle onafgeronde werknemersbedragen** per rubriek op en rondt
die som daarna af op hele euro's (GS27 r. 1884–1899, 1982–1989; bijvoorbeeld 0001: "afgeronde som"), **rekenkundig**
(HALF_UP), binnen de marge van € 1 die GS27 noemt. Afronden "in het voordeel van de werkgever" vervalt: waar een
voorschrift een keuze laat, geldt HALF_UP (uitzondering loonheffingen op I2, `CLAUDE.md` §0.6). Het eindbedrag is gelijk
aan het betaalbedrag en aan de boeking (HB26 r. 12021–12024). Het verschil tussen het afgeronde aangiftebedrag en de som
op centen kan pas worden bepaald als de aangifte
bestaat (zij combineert reguliere, extra en correctieverloningen). Daarom is er een aparte **aangifteboeking**:

| Eigenschap | Regel |
|---|---|
| Moment | Bij de overgang van de aangifte naar `klaar` (§9.5a) |
| Boeking | Saldo tussen 2200/2210 en 5025 "Afrondingsverschillen loonaangifte"; **beide richtingen** mogelijk (rekenkundig afronden kan de aangifte hoger of lager maken dan de som op centen). In dezelfde aangifteboeking: een in de aangifte opgenomen **WKR-eindheffing** (debet 5022, credit 2200, §12.2) |
| Koppeling | Tabel `loonaangifte_boeking (administratie_id, loonaangifte_id, boeking_id UNIQUE)` |
| Vervangen aangifte | Wordt de aangifte vervangen door een nieuwe volledige aangifte, dan wordt de aangifteboeking tegengeboekt (`storneer`) en maakt de nieuwe aangifte een eigen aangifteboeking |
| Rechten | Salaris — Loonaangifte:S; zelfde transactiepatroon als §8.8 |
| Test | Property-test: na de aangifteboeking is mutatie(2200 + 2210) door deze aangifte = saldo van de aangifte |
| Verdeling (**AUDIT-ONAF-P9-B**, 25-11-2026) | Per rubriek zoals de loonjournaalpost: afgeronde `IngLbPh` min de som op centen naar **2200**; afgeronde premies werknemersverzekeringen, opslag Wko, `IngBijdrZvw` en `TotWghZvw` min de som op centen naar **2210**; het saldo tegen **5025**. Positief verschil: credit 2200/2210. Nul: geen boeking |
| Correctieblok | De verandering van het afrondingsverschil van het gecorrigeerde tijdvak: nieuw verschil (alle IKV's van dat tijdvak) min het verschil van de laatste ingediende melding over dat tijdvak (vastgelegd in het collectieve deel als `afronding`; een melding van vóór deze bouw telt als nul, want toen is niets geboekt). Ook in een losse correctie |
| Boekdatum | Einde van het tijdvak (losse correctie: 31 december van het jaar), of de eerste dag van de eerste open maand daarna. De tegenboeking op de datum van de aangifteboeking, of in de eerste open maand daarna |
| Eindheffing | Een eindheffing of afdrachtvermindering in het collectieve deel wordt **niet** geboekt: de app weigert dan het klaarzetten. Of de WKR-eindheffing in de aangifte komt, is open (het collectieve deel is leeg) |

### 9.4 Soorten aangifte

| Soort | Wanneer | Product |
|---|---|---|
| Volledige aangifte | Elk tijdvak met loon | P0 |
| Nulaangifte | Werknemers in dienst (er loopt een IKV), maar geen loon in het tijdvak — **ook een DGA met een jaarloon in de maanden zonder uitbetaling** (HB26 r. 11973–11985). Met alle werknemersgegevens en nullen | P0 |
| Nihilaangifte | **Geen** werknemers in dienst (geen lopende IKV) | P0 |
| Nieuwe volledige aangifte | Correctie binnen de termijn | P0 |
| Aanvulling op de aangifte | Binnen de termijn, als de software dat ondersteunt (GS27 §2.3.2) | Niet in v1 (nieuwe volledige aangifte volstaat) |
| Correctie in volgende aangifte | Zelfde jaar, na de termijn | P0 |
| Correctie vorig jaar via het laatste tijdvak | Correctie over jaar J−1 zolang de uiterste aangiftedatum van het laatste tijdvak van J−1 (december of periode 13, uit `tijdvakken-<J−1>.csv`) niet voorbij is: (een nieuwe volledige) aangifte over dat laatste tijdvak met correctieblokken per gecorrigeerd tijdvak, specs van J−1 (HB26 §14.4.2, **SF-16**) | P1 |
| Losse correctie | Daarna: met GS, berichtspecificatie, XSD, tabellen, percentages en kortingen van dat jaar; **één bericht per jaar** met alle gecorrigeerde tijdvakken; collectief deel = nieuwe totalen van **alle** IKV's, werknemersdeel = alleen de gewijzigde IKV's; **geen saldo** (de Belastingdienst berekent het; het product toont een indicatief verschil, gelabeld als schatting); doorwerking via VCR in latere tijdvakken van dat jaar gaat in hetzelfde bericht (GS27 §2.4.2–2.4.6, HB26 §14.2.4, **SF-16**) | P1 |

### 9.5 Verzenden: drie kanalen, eerlijk beschreven

| Kanaal | Wat het product doet | Status |
|---|---|---|
| **A. Invulhulp Mijn Belastingdienst Zakelijk** | Scherm en PDF met de rubrieken per IKV in **GS-volgorde**, met een kopieerknop per veld; standaard alleen wat **afwijkt van vorige maand** (D10), alles tonen met één knop; de gebruiker typt over en verstuurt zelf; daarna voert hij het **ontvangstbewijs** (datum, kenmerk) en het **betalingskenmerk** uit het portaal in. Werkt tot **10 IKV's** (HB26 §13.2.1); bij meer: blokkerende melding met de andere kanalen | P0. Label in de UI: "Volgorde van het portaal niet vastgesteld; zoek de rubriek op naam." De volgorde van het portaal vaststellen is een **aparte taak voor de operator** (SAL-033x, `EXTERN`: inloggen met eHerkenning/DigiD kan de bouwagent niet). Zonder die taak bouwt niemand een "portaalvolgorde" |
| **B. XML-bestand** | Het volledige bericht als XML volgens de XSD, gevalideerd tegen de XSD, voor upload door de gebruiker naar een intermediair, of om te testen in de ValidatieTestService | P0 |
| **C. Digipoort** | Rechtstreeks verzenden over Digipoort (WUS), met statusopvraag en terugmeldingen | Onderzoek **P1** (kosten, eisen, rol als intermediair), bouwen P2, **EXTERN**: vraagt een PKIoverheid-servercertificaat per gebruiker of een eigen intermediairrol, aansluiting bij Logius en een test in de preproductieomgeving (eisen `ONBEKEND`). Vraagt besluit SB-10. **Dit is de grootste achterstand op de concurrentie** (§4.1) |

### 9.5a Statussen van de aangifte

| Status | Betekenis | Wie zet hem | Kanaal |
|---|---|---|---|
| `concept` | Opgebouwd uit definitieve verloningen; wijzigt mee als er een definitieve verloning bijkomt | systeem | alle |
| `klaar` | **Eén transactie:** aangifteboeking maken (§9.3) → SC-41…SC-45 toetsen → bij een fout alles terugdraaien en `concept` blijven | Loonaangifte:S | alle |
| `klaar` → `concept` | Er komt vóór verzenden een definitieve of correctieverloning bij, of de gebruiker trekt "klaar" in: aangifteboeking tegenboeken (`storneer`), status terug naar `concept`. Gebouwd (AUDIT-ONAF-P9-B): bij vaststellen van een verloning van het tijdvak, opnieuw opstellen van een klaargezette aangifte, en de use-case `trek_loonaangifte_klaar_in` (reden verplicht; nog zonder knop). Bij het indienen van een nieuwe volledige aangifte wordt de aangifteboeking van de vervangen aangifte tegengeboekt | systeem / Loonaangifte:S | alle |
| `verzonden` | Gebruiker bevestigt dat hij hem heeft ingediend (A), het XML heeft overgedragen (B), of het systeem heeft hem verzonden (C) | Loonaangifte:A met `bevestigd: true` | alle |
| `ontvangen` | Ontvangstbevestiging met kenmerk en datum is ingevoerd (A/B) of de terugmelding is ontvangen (C) | gebruiker (A/B), systeem (C) | alle |
| `afgewezen` | Terugmelding met fouten (alleen C) | systeem | C |
| `vervangen` | Er is een nieuwe volledige aangifte voor hetzelfde tijdvak | systeem | alle |

Een aangifte vanaf `verzonden` is onveranderlijk; een wijziging is een nieuwe volledige aangifte (binnen de termijn)
of een correctie. Een status "verwerkt door de Belastingdienst" bestaat niet: het product kan dat bij kanaal A en B
niet weten.

**Zonder bevestiging wordt niets verzonden** (I7). Bij kanaal C: knop "Aangifte verzenden" met tweede bevestiging en,
bij tweestapsverificatie, een verse code (sluit aan bij de backendregel "verse TOTP-code per gevoelige handeling";
besluit SB-5, als instelling).

### 9.6 Correcties

| Situatie | Wat het product doet | Bron |
|---|---|---|
| Fout ontdekt vóór verzenden | Verloning terugzetten is niet mogelijk na definitief; correctierun (§8.6) en de aangifte opnieuw opbouwen | — |
| Fout ontdekt na verzenden, binnen de termijn | Nieuwe volledige aangifte voor dat tijdvak (vervangt de vorige) | GS27 §2.3.1 |
| Na de termijn, zelfde jaar | Correctieblok in de eerstvolgende aangifte; saldo correcties in het collectieve deel | GS27 §2.4.1 |
| Vorig jaar, termijn van het laatste tijdvak loopt nog | Via (een nieuwe volledige) aangifte over het laatste tijdvak van dat jaar, met correctieblokken per tijdvak (**SF-16**; ontbrak in het eerdere ontwerp, bevinding MEDIUM) | HB26 §14.4.2 r. 12989–13030 |
| Vorig jaar, daarna | Losse correctie (§9.4): specs, tabellen en percentages van dat jaar, één bericht per jaar, geen saldo, **binnen 8 weken na ontdekking** (melding; bij een correctieverzoek of -verplichting van de Belastingdienst de datum uit de brief, als invoerveld). Melding "Corrigeer vóór 1 april om belastingrente te voorkomen" voor correcties over het vorige jaar (HB26 §14.5.1). **Verjaring:** jaar J−6 tot en met 31 maart van jaar J (in 2027: 2021–2026; 2021 technisch tot en met 31-03-2027); daarna blokkerend (SC-55). De algemene regel is afgeleid (MIDDEL); de jaartallen per jaar komen uit de GS van dat jaar (**SF-16**) | GS27 §2.4.2–2.4.6; HB26 §14.2.4, §14.4, §14.5.1. "Wet LB art. 28a" is niet nagelezen en geen grondslag (SF-16) |
| Verkeerd BSN | Intrekken van de IKV + nieuwe IKV | GS27 §5.8 |
| Datum aanvang/einde IKV fout | Specifieke correctieregels | GS27 §2.4.7–2.4.8 |
| Naheffing of teruggaaf in plaats van een correctiebericht | Kan alleen op **schriftelijk verzoek** onder voorwaarden; "€ 15 per werknemer per kalenderjaar" is in HB26 een voorbeeld, geen zelfstandige regel. **Het product corrigeert altijd via een bericht**; het biedt deze route niet aan (**SF-16**) | HB26 §14.1.2 r. 12603–12651 |

**Stand van de bouw (AUDIT-ONAF-P9, 25-11-2026).** Gebouwd in `boekhoud-app` (`stel_losse_correctie_op`): de
losse correctie zoals hierboven, alleen als elk maandtijdvak van het jaar is ingediend en de aangiftetermijn voorbij
is; loopt de termijn van een later tijdvak (ook december) nog, dan gaat de correctie mee in de (nieuwe volledige)
aangifte van dat tijdvak. De meldingen "8 weken na ontdekking", "vóór 1 april" en het indicatieve verschil zijn
waarschuwingen bij het opstellen; de ontdekkingsdatum en de datum uit een brief van de Belastingdienst worden nog
niet ingevoerd. SC-55 (verjaring) weigert. Scherm: kaart *Losse correctie over een vorig jaar* op Salaris › Loonaangifte (Stitch
`loonaangifte-losse-correctie-01`, ACCEPTED WITH NOTES). De aangifteboeking van §9.3 en het tegenboeken ervan zijn
gebouwd volgens besluit AUDIT-ONAF-P9-B (25-11-2026).

**Specs van het jaar.** Het product moet voor elk jaar waarin het heeft verloond de gegevensspecificaties en
parameters **blijven** meeleveren, zodat losse correcties mogelijk blijven tot de verjaring uit SF-16 (jaar J−6 tot en
met 31 maart van jaar J). **Doeljaar P0:**
verloningen met een genietingsmoment in **2027** of later (GS27). Een 2026-module (GS26) wordt alleen gebouwd als
de eerste release vóór december 2026 uitkomt; dat is niet te verwachten. Een jaar waarvoor het
product nooit heeft verloond, corrigeert het niet (melding: "Correcties over 2025 kunt u niet met dit programma
doen; u verloonde toen elders.").

### 9.7 Betalen van de aangifte

1. Bedrag = saldo van de aangifte (inclusief correcties). Uiterste betaaldatum uit `tijdvakken-<jaar>.csv`.
2. **Betalingskenmerk** (16 cijfers) volgens de officiële "Specificatie betalingskenmerk" (in ODB27
   Servicedocumenten): positie 1 controlecijfer (gewogen modulus 11 met gewichten 2, 4, 8, 5, 10, 9, 7, 3, 6, 1 van
   rechts, herhalend; C = 11 − rest; 10 → 1; 11 → 0), positie 2–9 de eerste 8 cijfers van het fiscaal nummer,
   positie 10 = `6` (loonaangifte), positie 11 = laatste cijfer van het jaar, positie 12–13 subnummer (de twee cijfers na `L` in het loonheffingennummer; `TE VALIDEREN` tegen de testset), positie 14–15
   tijdvak (maand 01–12; 4 weken 71–83; jaar 40), positie 16 = `VOLGLBOB` (positie 7 van `JAVO`; in het loonvoorbeeld
   `0`). **Geverifieerd** tegen de testsets van versie 1.0 (2005) en tegen *Betalingskenmerk bepaling* versie 1.5
   (20-04-2023, ODB): het loonvoorbeeld en de controlecijfers van alle 27 voorbeelden kloppen (besluit KENMERK-1).
   De vierwekencodes 71–83 en het jaartijdvak 40 hebben daar geen voorbeeld.
   Het geldige kenmerk staat ook op de aangiftebrief en in Mijn Belastingdienst Zakelijk (HB26 §13.1). Het product
   vraagt de gebruiker bij het ontvangstbewijs het kenmerk uit het portaal in te voeren, vergelijkt het met het
   berekende en **blokkeert het betaalbestand bij een verschil** ("Het betalingskenmerk wijkt af van wat het
   programma berekende. Gebruik het kenmerk uit Mijn Belastingdienst Zakelijk en meld dit.").
3. Betaalopdracht in een **eigen** pain.001-bestand (één betaalopdracht = één bestand = één bron; de afdracht volgt
   spoor 2 en kan pas na de aangifte en het portaalkenmerk), met het kenmerk als
   **gestructureerde referentie** (`RmtInf/Strd/CdtrRefInf`). `pain001.rs` schrijft nu alleen `RmtInf/Ustrd`
   (`crates/boekhoud-bank/src/pain001.rs:164–166`) en `Overschrijving` heeft geen veld voor een gestructureerde
   referentie of `CtgyPurp`: dat is een uitbreiding van een publieke struct (SAL-041, expert-review). **Welk IBAN** de Belastingdienst gebruikt is een parameter (NB26 §14: nieuw
   rekeningnummer per 1-5-2026; het oude blijft bruikbaar voor 2026). Het IBAN staat in `data/loon/` met bron;
   de bouwagent haalt het letterlijk uit de bron en zet het op `te-valideren`.
4. Nooit automatisch betalen: het bestand wordt gemaakt na `bevestigd: true` en de gebruiker uploadt het bij zijn
   bank.
5. De eerste aangifte van het jaar kan niet vóór 1 februari worden betaald (HB26 §13.2.2); de uitvoeringsdatum wordt
   daarop gecontroleerd.

### 9.8 Aansluiting en controle

Na elke aangifte toont het product de **aansluiting** (D5):

| Regel | Bedrag |
|---|---|
| Saldo aangifte (incl. correcties) | A |
| Mutatie "Loonheffingen te betalen" (2200 + 2210, Bijlage B) door deze verloning(en) | B |
| Verschil (moet 0 zijn, behalve het geboekte afrondingsverschil) | A − B |
| Betaald volgens bank (na afletteren) | C |
| Openstaand | A − C |

Een verschil ≠ 0 is een blokkerende controle voor het verzenden (SC-41).

---

## 10. Integratie met de boekhouding

Dit is waar wij ons onderscheiden: salaris is geen koppeling maar een module van dezelfde kern.

### 10.1 Overzicht van de koppelvlakken

| Met | Wat | Richting | Prioriteit |
|---|---|---|---|
| Grootboek | Loonjournaalpost per verloning; correcties; reserveringen | Salaris → grootboek | P0 |
| Bank (betalen) | pain.001 nettolonen, afdracht loonheffingen, beslag, pensioen | Salaris → bestand | P0 (lonen + afdracht), P1 (rest) |
| Bank (afletteren) | Batchbetaling nettolonen en afdracht herkennen en koppelen | Bank → salaris | P0 |
| Btw-aangifte | Privégebruik auto (btw-correctie), personeelsvoorzieningen (P13) | Salaris → btw | P1 |
| Rapportage | Personeelskosten in W&V; toelichting jaarrekening (lonen, sociale lasten, pensioen, gemiddeld aantal werknemers) | Salaris → rapport | P1 |
| Dashboard | Loonkosten deze maand, volgende afdracht, openstaande acties | Salaris → dashboard | P0 |
| Meldingscentrum | Deadlines en acties (§15) | Salaris → meldingen | P0 |
| Inkoop / Bon scannen | Declaraties (P2), facturen die onder de WKR vallen (P1) | Inkoop → salaris | P1–P2 |
| Relaties | Pensioenfonds, deurwaarder, arbodienst als crediteur | Gedeeld | P1 |
| Uren/projecten | Uren als mutatie; loonkosten per project | Uren → salaris → projecten | Na V122 |
| Vaste activa | Auto van de zaak als activum ↔ bijtelling | Gedeeld gegeven (kenteken, cataloguswaarde) | P1 |
| Jaarafsluiting | Reserveringen per 31-12 controleren | Salaris → jaarwerk | P1 |
| Export / back-up / archief | Alle salaristabellen | — | P0 |
| Cloudsync | Datadomein Payroll | — | Na CS-1 |
| Telefoon-metgezel | Kerncijfers salaris, goedkeuren (alleen akkoord) | Salaris → telefoon | P2 |

### 10.2 Loonjournaalpost

**Eén journaalpost per definitieve verloning**, opgebouwd door `boekhoud-loon` als `NieuweBoeking`
(`crates/boekhoud-core/src/grootboek.rs:182`), geboekt in de transactie van §8.8 (niet via
`Praktijk::boek_met_voorwaarde`). Een eigen tabel `verloning_boeking (administratie_id, verloning_id, boeking_id,
rol ∈ regulier|verschil)` legt de koppeling, zoals `activum_afschrijving` (`017_vaste_activa.sql`); uniek op
`(verloning_id, rol)`. Voor de cloudsync hoort deze koppeltabel in het **Ledger**-domein (niet Payroll), zodat de
weigering hieronder ook werkt op een apparaat zonder het salarisdomein. Een correctie is een **verschilboeking**
(§8.6), nooit een overschrijving.

**Regels van de journaalpost (standaardmapping, Bijlage B):**

| Regel | Debet | Credit | Bedrag |
|---|---|---|---|
| Brutoloon (tijdvakloon + bijzonder loon in geld) | 5000 Lonen (of rekening per component) | | Som componenten bruto_plus |
| Premies werknemersverzekeringen werkgever (AWf, Aof, Wko, Whk) | 5010 | | Som premies |
| Werkgeversheffing Zvw | 5012 (nieuw) | | Zvw werkgever |
| Pensioenpremie werkgever | 5015 (nieuw) | | |
| Vrije vergoedingen (WKR gericht/nihil) | 5021 (nieuw) of per component | | |
| Netto lonen te betalen | | 2202 (nieuw) | Te betalen aan de werknemers (R11) |
| Loonheffing (LB/PH) te betalen | | 2200 | Ingehouden LB/PH |
| Premies en Zvw te betalen | | 2210 | Premies werkgever + Zvw (werkgever en ingehouden) |
| Pensioenpremie te betalen | | 2208 (nieuw) | Werkgever + werknemer |
| Loonbeslag / overige inhoudingen te betalen | | 2209 (nieuw) | Beslag, overige netto inhoudingen aan derden |
| Eigen bijdrage auto | | 5130 *Eigen bijdrage auto van de zaak* (OPEN-14; de keuze "of opbrengst" is nog niet gebouwd) | Ingehouden eigen bijdrage (`AUTO_EIGEN_BIJDRAGE`) |
| Reservering vakantiegeld (opbouw) | 5300 | 2204 (nieuw) | Per tijdvak |
| Uitbetaling vakantiegeld | 2204 | (in brutoloon, niet als kosten) | Bij uitbetaling: brutoloon vakantiegeld debet 2204 i.p.v. 5000 |
| Reservering vakantiedagen | 5301 (nieuw) | 2206 (nieuw) | Optioneel (instelling, P1) |
| Reservering 13e maand | 5310 | 2207 (nieuw) | P1 |
| Afrondingsverschil aangifte (aparte aangifteboeking, beide richtingen) | 2200/2210 of 5025 | 5025 of 2200/2210 | §9.3 |

**Privacy in het grootboek (VOORSTEL):** standaard één **verzamelde** journaalpost per verloning met omschrijving
"Salarissen maart 2027" en geen namen of BSN. Per regel kan de rekening per kostenplaats of per component worden
gesplitst; per medewerker splitsen is een instelling (standaard uit), omdat het grootboek voor meer rollen
zichtbaar is dan salaris (§5.1).

**Btw.** Loonregels hebben **geen** btw-code (`RegelBtw::Geen`); dat volgt RA-03 in `docs/BESLUITEN-FISCAAL.md`
("lonen en premies" klasse A). De CSV-kolom `standaard_btw_inkoop = INKOOP-21` op loonrekeningen
(`grootboekschema-zzp.csv:84` e.v.) is daarmee in strijd en wordt in taak SAL-005 gecorrigeerd (BV49).

**Handmatig tegenboeken van een salarisboeking** (`Praktijk::storneer`, `boeken.rs:505–545`, de algemene
tegenboekfunctie) is niet toegestaan, net als bij facturen: de kern weigert met "Deze boeking hoort bij de verloning
van maart 2027. Corrigeer via Salaris → Verloningen → Correctie." (nieuwe `verloning_bij_boeking`-controle, taak
SAL-040). De salarismodule zelf tegenboekt alleen een **aangifteboeking** (§9.3) via een interne functie die deze
controle niet gebruikt. **Memoriaalboekingen op 2202, 2200, 2210, 2204, 2208 en 2209** geven een waarschuwing
("Deze rekening wordt door de salarisadministratie bijgehouden; een handmatige boeking verstoort de aansluiting").

**Boekingsdatum (besluit SB-7b, SF-21).** De journaalpost krijgt als datum de **laatste dag van de verloningsperiode**
(bij 4 weken: de laatste dag van de 4-wekenperiode), zodat de last in het boekjaar van de arbeid valt (BW 2:362 lid 5).
Boeken op de betaaldatum is verworpen. De bedragen zijn die van de verloning zoals berekend (tabel en premies van het
jaar van het genietingsmoment); dat december-kosten met de percentages van het nieuwe jaar zijn berekend, is juist.

**Toegewezen loon over het boekjaar heen (SF-21).**
1. December-loon dat in januari wordt betaald, komt in het juiste boekjaar; 2202, 2200 en 2210 staan dan per 31-12 open
   en dat is correct (schuld per balansdatum).
2. De **aansluiting** van 2200/2210 met de loonaangifte (§9.8, SC-41) loopt via de koppeling `verloning_boeking` en het
   **aangiftetijdvak** van de verloning (betaaldatum, of december bij de instelling "december in januari"), **niet**
   via de boekingsdatum.
3. **Bijzondere beloningen die op een eerder boekjaar slaan** (bijv. bonus over 2026, betaald in maart 2027) vallen met
   deze regel in de verloningsperiode van betaling. Toerekening aan het eerdere jaar vraagt een **reservering per
   31-12**; het product meldt bij de jaarafsluiting "Zijn er beloningen over dit jaar die pas volgend jaar worden
   betaald? Boek een reservering." Geen automatische reservering (bedrag onbekend, G4; zekerheid LAAG).
4. **Periode gesloten:** de regel uit §8.2 (boekingsdatum in de eerste open periode, met auditregel) blijft; het product
   toont daarbij "De loonkosten komen nu in <periode> in plaats van in de periode waarin gewerkt is" (SC-46).

**Fictief loon DGA (SF-19, VOORSTEL boeking):** debet R/C DGA (2300, taak 5 c van `docs/MVP-TAKENLIJST.md`), credit
2200/2210 voor de ingehouden heffingen; werkgeverslasten (alleen bij een verzekerde aanmerkelijkbelanghouder) debet
5010/5012, credit 2200/2210; het fictieve loon zelf wordt niet als kosten of schuld geboekt (§12.9). Het inrichten van
salaris maakt 2300 aan (`grootboekschema-salaris.csv`); zonder die rekening weigert het boeken.

### 10.3 Betalen: nettolonen en afdracht

1. Na `definitief` biedt het product **"Betaalbestand maken"** voor de nettolonen (recht Salaris — Verloning:A); de
   afdracht aan de Belastingdienst is een eigen betaalopdracht vanuit de aangifte (recht Salaris — Loonaangifte:A,
   §9.7); beslag en pensioen zijn eigen opdrachten vanuit de verloning (P1). Elk is één pain.001-bestand (`schrijf_pain001`,
   `crates/boekhoud-bank/src/pain001.rs:75`); het nettolonenbestand bevat per medewerker een overschrijving (naam,
   IBAN, bedrag, omschrijving "Salaris maart 2027").
2. **Categorie salaris**: ISO 20022 kent een `CategoryPurpose` `SALA` (de testfixture
   `crates/boekhoud-bank/tests/camt.rs:114` toont `PMNT/ICDT/SALA` in een afschrift). `pain001.rs` ondersteunt dit
   veld **niet** (de struct `Overschrijving` heeft er geen veld voor); toevoegen is een wijziging van een publieke
   struct met tests en expert-review (SAL-041). Of banken bij `SALA` de afzonderlijke posten verbergen, verschilt per
   bank (`ONBEKEND`; geen claim in de UI).
3. Uitvoeringsdatum: standaard de betaaldatum van de verloning; waarschuwing als die in het verleden ligt.
4. Het bestand wordt pas gemaakt na `bevestigd: true` (I7). Het product verstuurt niets naar de bank.
5. Een medewerker zonder IBAN: blokkeert het bestand niet, maar die regel ontbreekt en het product meldt het.
6. **Opslag van betaalopdrachten** (nieuw; er wordt nu niets opgeslagen, want `schrijf_pain001` heeft geen aanroeper
   en V088b is `OPEN`): tabel `betaalopdracht (id, administratie_id, soort ∈ nettolonen|afdracht|beslag|pensioen,
   bron (verloning_id of loonaangifte_id), bestandshash, aangemaakt_door, aangemaakt_op, status ∈ actief|ingetrokken)`
   en `betaalopdracht_regel (opdracht_id, ontvanger, iban, bedrag_e4, referentie)`. SAL-041 bouwt deze opslag, de
   opslagdialoog en de bevestiging zelf; als V088b eerder klaar is, hergebruikt SAL-041 diens onderdelen.
7. **Nooit twee keer betalen.** Per bron en soort is er hooguit één `actief` betaalopdracht (**partiële unieke
   index**). Opnieuw maken kan alleen na intrekken van de vorige (reden + auditregel), met de waarschuwing "Er is al
   een betaalbestand gemaakt op <datum>. Hebt u dat al bij de bank ingediend? Dan betaalt u dubbel." Test verplicht.

### 10.4 Afletteren in de bank

- **Batchboeking** (één afschrijving voor alle nettolonen): het afschrift markeert een batch al (`batch_aantal`,
  `is_batch()`, `crates/boekhoud-bank/src/model.rs:257, :280`), maar **koppelen aan een betaalopdracht bestaat
  nog niet**. SAL-042 bouwt dat: een batchmutatie met hetzelfde totaal en een datum binnen 5 werkdagen na de
  uitvoeringsdatum van een actieve betaalopdracht wordt als voorstel getoond; de gebruiker bevestigt (bestaand
  patroon in `bankverwerking.rs`).
- **Losse posten** (bank toont elke overschrijving): koppelen per medewerker via IBAN + bedrag; alle posten samen
  sluiten 2202 af.
- **Afdracht**: herkennen op betalingskenmerk + bedrag → rekening 2200/2210 (bestaande splitsing over meerdere
  rekeningen, V083).
- Saldo 2202 na afletteren moet 0 zijn; zo niet, melding "Er staat € … aan nettolonen open".

### 10.5 Btw-koppelingen (P1)

| Onderwerp | Wat | Bron |
|---|---|---|
| Privégebruik auto van de zaak | **Besluit SF-5.** Salaris levert per auto per kalenderjaar: kenteken, datum ingebruikname, catalogusprijs incl. btw en bpm, periode ter beschikking, medewerker, som eigen bijdragen en de "geen privégebruik"-verklaring. De btw-module rekent in de **laatste aangifte van het kalenderjaar** in rubriek **1d** standaard het **forfait**: 2,7% (1,5% vanaf het 5e kalenderjaar na ingebruikname, of bij aankoop zonder btw-aftrek) × catalogusprijs × maanden ter beschikking / 12 × aandeel belaste omzet; omzetkolom 0. Begrenzing tot "afgetrokken btw onderhoud en gebruik van het jaar + 1/5 aftrek bij aankoop" alleen als die per auto uit het grootboek herleidbaar is, anders de melding "maximum niet gecontroleerd". **Eigen bijdrage:** de gebruiker kiest per auto "forfait" (standaard) of "btw over de (kostendekkende) vergoeding"; bij forfait geen btw over de bijdragen. **Werkelijk gebruik** (kilometeradministratie): keuze per auto, bedrag handmatig (rekenwijze per kostensoort `ONBEKEND`). Een "geen privégebruik"-verklaring voor de loonheffing geeft **geen** automatische nul voor de btw: "Voor de btw telt woon-werkverkeer als privégebruik." Instellingen per auto: "Btw-privégebruik" ∈ {forfait, vergoeding, werkelijk} en "Btw bij aanschaf afgetrokken". Btw-wijziging (`btw_aangifte.rs`, controlepunt P12) → expert-review (SAL-052) | `docs/BESLUITEN-FISCAAL.md` §13 SF-5; BD-PGA; RA-23, C11 |
| Personeelsvoorzieningen (P13) | Het controlepunt P13 (€ 227 per werknemer) is **nog niet gebouwd** (`btw_aangifte.rs:1932–1938` geeft `Onbekend`). SAL-052 bouwt het, met het **aantal werknemers** uit het personeelsregister volgens de telling van RA-16 (niet automatisch het fte-getal van SF-4) | `crates/boekhoud-core/src/btw_aangifte.rs:1932–1938`; besluit RA-16 |

### 10.6 Rapportage en jaarrekening (P1)

- **W&V**: personeelskosten komen vanzelf uit het grootboek.
- **Toelichting jaarrekening**: lonen en salarissen, sociale lasten, pensioenlasten, en het **gemiddeld aantal
  werknemers** (`data/sjablonen/jaarrekening-bijschriften.md:117–120`). Het gemiddeld aantal wordt berekend uit het
  personeelsregister volgens **besluit SF-4**: eenheid **fte** (instelling, §6.2; fte = contracturen / voltijdnorm,
  standaard 40 uur per week), alleen dienstverbanden met een arbeidsovereenkomst; middeling **tijdsgewogen per
  kalenderdag** over het boekjaar (som van fte × dagen in dienst / dagen in het boekjaar). Het eerdere VOORSTEL
  "gemiddelde van maandeindstanden" vervalt (negeert in- en uitdienst binnen een maand; bevinding LOW). Het product
  toont **altijd beide** getallen (fte en personen) en waarschuwt als de grootteklasse bij telling in personen anders
  uitvalt: "Telt u in personen, dan valt uw onderneming in een andere grootteklasse. De wet zegt niet welke telling
  geldt; leg uw keuze vast." Kleine rechtspersonen: alleen het totaal (BW 2:396 lid 5); anders ook de indeling naar
  bedrijfsinrichting en het aantal buiten Nederland (BW 2:382). Of een DGA zonder arbeidsovereenkomst meetelt:
  `ONBEKEND`; standaard meetellen als er een IKV met arbeidsovereenkomst is, met toelichting.
- **Grootte-indeling** (BW 2:395a/396/397) gebruikt hetzelfde getal; twee opeenvolgende balansdata en
  groepsmaatschappijen doet het product **niet** automatisch (groepsgegevens ontbreken) en dat meldt het (SF-4).
- Controlepunt P13 (btw, € 227-grens) gebruikt een **ander** getal (aantal werknemers per jaar); niet automatisch
  hetzelfde getal zonder eigen besluit (RA-16, SF-4).
- **`bedrijfsgegevens.medewerkers`** (migratie 011) wordt afgeleid zodra er een register is, met een waarschuwing
  als de handmatige waarde afwijkt (lost F166 deels op).

### 10.7 Dashboard

Kaart **"Salaris"** (alleen met salarisrecht): volgende verloning (tijdvak, status), volgende aangifte (bedrag,
uiterste datum), loonkosten deze maand vs. vorige maand, openstaande acties (aantal). Zonder salarisrecht ziet een
gebruiker de kaart niet. Kerncijfers zonder namen.

### 10.8 Meldingscentrum

Nieuwe categorie **Salaris** in `docs/MELDINGSCENTRUM.md` (§15 van dit document). Bouwt op V024/V025 (afgeleide
meldingen); deadlines komen uit `data/loon/tijdvakken-<jaar>.csv`, zodat V092 ("geen datumregel in `data/`") voor
salaris is opgelost.

### 10.9 Extern salarispakket blijft mogelijk

Wie bij Nmbrs, Loket of een salarisverwerker blijft, kan de **loonjournaalpost importeren** (`docs/KOPPELINGEN.md`
§3, open punt 5). Dat is een aparte, kleinere functie (P2, SAL-090): CSV-import van een journaalpost met
rekeningmapping, als memoriaal. Zo houden we de belofte uit FD §1.2 ("aansluiting op payroll-partners").

### 10.10 Export, back-up, archief

- **Volledige export (I11):** alle salaristabellen, inclusief loonstaten, aangifteberichten (XML) en documenten
  (`documenten/`). De export van BSN en ID-kopieën gebeurt alleen na een extra bevestiging: "Deze export bevat
  burgerservicenummers en kopieën van identiteitsbewijzen. Bewaar hem veilig." (besluit SB-12: de export
  ontsleutelt na een extra bevestiging).
- **Zonder salarisbevoegdheid (besluit DG-B18, 05-11-2026; gebouwd):** wie geen leesrecht op *Salaris — Medewerkers*
  heeft volgens de salariscontrole (rol en `salaris_bevoegd`, SB-34), krijgt een volledige export (en een archivering)
  **zonder** de 24 salaristabellen van de migraties 080 en 081 (`boekhoud_infra::SALARISTABELLEN`: werkgeverinstelling,
  werkgever_grootboekmapping, medewerker, dienstverband, pensioenregeling(_versie), ikv_versie/contract/weekrooster/
  component/beginstand, medewerker_document(_verwijdering), medewerker_beginstand_vcr, verloning(_mutatie,
  _resultaatregel, _boeking), loonaangifte(_bericht, _ontvangst, _boeking), betaalopdracht(_regel)). De koppeltabellen
  `verloning_boeking` en `loonaangifte_boeking` gaan mee weg, omdat zij met een foreign key naar een verloning of
  aangifte verwijzen; de loonjournaalposten zelf blijven in `journaalpost` (§5.1, §10.2), het auditlog blijft volledig
  (het noemt bij salaris alleen nummers). Het verslag, `LEESMIJ.txt` en `manifest.json` (`salarisgegevens`) melden:
  "Salarisgegevens zijn niet meegenomen: u heeft geen salarisbevoegdheid voor deze administratie." De controle gebeurt
  één keer per export en staat in het auditlog; de exportregel in het auditlog noemt "zonder salarisgegevens (DG-B18)".
  Wie bevoegd is, krijgt alles. De extra bevestiging van SB-12 hierboven is nog niet gebouwd.
- **Met tweestapsverificatie aan (besluit DG-B22, 07-11-2026; gebouwd):** de volledige export en het archiveren vragen
  dezelfde verse code als het openen van salaris (stap-omhoog, SB-5, §5.2) voordat de salaristabellen meegaan, ook
  voor de eigenaar. Zonder geldige stap-omhoog laat de export dezelfde tabellen weg als hierboven, en melden het
  verslag, `LEESMIJ.txt` en `manifest.json` (`salarisgegevens.melding`): "Salarisgegevens zijn niet meegenomen: voer
  eerst een verse code van uw tweede factor in en exporteer opnieuw." (`boekhoud_infra::MELDING_SALARIS_STAP_OMHOOG`).
  De controle is die van het openen van salaris (`Praktijk::controleer_salaris_en_log`): één geweigerde leespoging op
  *Salaris — Medewerkers* met de reden "Verse code van de tweede factor nodig (SB-5)" in het auditlog; de exportregel
  noemt "zonder salarisgegevens, geen verse code (DG-B22)". Wie geen salarisrecht heeft, krijgt ook met
  tweestapsverificatie aan de melding van DG-B18. Zonder tweestapsverificatie blijft DG-B18 ongewijzigd (rol en
  `salaris_bevoegd`). De **volledige back-up** valt niet onder DG-B22 en vraagt geen verse code (rol en
  `salaris_bevoegd`, BACKUP-1). Besluit DG-B26 (07-11-2026) laat de volledige back-up ongewijzigd: ook met tweestapsverificatie aan neemt hij salarisgegevens mee op rol en `salaris_bevoegd`, zonder verse code.
- **Loonadministratie-export** voor een nieuwe salarisverwerker of de Belastingdienst: loonstaten per IKV (CSV + PDF),
  jaaropgaven, aangiften. Auditfile Salaris (XAS 2027 v1.0 bestaat; verplichting `ONBEKEND`) is P3.
- **Back-up:** automatisch mee (hele database).
- **Archief:** archieftriggers op elke tabel (`027_memoriaal_archief.sql`-patroon).

### 10.11 Cloudsync

Het datadomein `Payroll` bestaat al in het syncontwerp ("standaard niet gedeeld"). Salaristabellen worden aan dat
domein toegewezen, behalve de koppeltabellen naar het grootboek (`verloning_boeking`, `loonaangifte_boeking`), die
in het Ledger-domein horen. Apparaten en accountants krijgen het domein alleen als de eigenaar dat expliciet deelt.
Dit is pas relevant na de cloudbesluiten (CS-1); tot dan lokaal. Voorwaarden voordat salaris via sync mag:

1. **Geen gelijktijdige verloning op twee apparaten (besluit SB-18; waar mogelijk een instelling, bijvoorbeeld welk
   apparaat verloont).** Definitieve verloningen en aangiften zijn onveranderlijk en
   niet samen te voegen. Salaris vraagt een **vergrendeling** (één apparaat verloont per administratie) of een
   nummerblok per apparaat, in het syncontwerp vast te leggen vóór CS-1 voor salaris geldt (SB-18).
2. **Opslagaanbieder is (sub)verwerker** (AVG art. 28), mogelijk met doorgifte buiten de EU. Het salarisdomein gaat
   alleen naar een aanbieder na een melding met het vestigingsland, en alleen versleuteld vóór verzending (zoals het
   syncontwerp voorschrijft).

### 10.12 Telefoon-metgezel (P2)

Alleen lezen en akkoord, in lijn met §0.8 (geen schrijfrecht op boekingen): kaart "Verloning maart klaar voor
akkoord" met totalen (geen individuele lonen, VOORSTEL), knop "Akkoord" die op de desktop de status `goedgekeurd`
zet via het bestaande ondertekende koppelprotocol. **Definitief maken en verzenden blijft op de desktop.** Vraagt
uitbreiding van het koppelprotocol: expert-review (SAL-095).

---

## 11. Levenscyclus van de medewerker

### 11.0 Werkgever worden (begeleide stap, P0)

Vóór de eerste medewerker toont het product een checklist met doorlooptijden en uitleg:

| Stap | Wat de gebruiker doet | Wat het product doet |
|---|---|---|
| Aanmelden als werkgever | Formulier "Melding Loonheffingen Aanmelding Werkgever" bij de Belastingdienst | Uitleg; het loonheffingennummer volgt binnen ongeveer een week (HB26 §2.1: 5 werkdagen), de sector- en Whk-brieven later |
| Inloggen voor de aangifte | eHerkenning (BV, met het juiste niveau en de machtiging voor loonheffingen) of DigiD (eenmanszaak) regelen | Vinkje in de checklist; melding bij de eerste verloning als het niet is afgevinkt |
| Brieven ontvangen | Sectorbrief, Whk-beschikking (komt in november voor het volgende jaar) | Invoeren zodra ze er zijn |
| Verplicht pensioenfonds, cao | Nagaan | Geschiktheidscheck (§2.2) |

**Zonder nummer en brieven kan het eerste loon al worden berekend en betaald**: SC-03 (loonheffingennummer) blokkeert
pas bij de **aangifte**, en een kleine werkgever zonder Whk-beschikking rekent met de sectorpremie (SC-05). Als de sector nog
onbekend is, kan het product de Whk-premie niet bepalen: dan blokkeert SC-04 het definitief maken, met de uitleg
"Vul de sector in uit de brief van de Belastingdienst; als die er nog niet is, kies de sector die u bij de aanmelding
hebt opgegeven" (VOORSTEL; de sector bij aanmelding is het enige wat vóór de brief bekend is).

### 11.1 In dienst (wizard, P0)

Stap voor stap, met per stap uitleg wat de wet vraagt:

| Stap | Invoer | Controle |
|---|---|---|
| 1 Persoon | Naam, geboortedatum, adres, BSN, IBAN | Elfproef BSN, IBAN-controle; leeftijd onder 13: waarschuwing (arbeidsrecht, geen loonregel) |
| 2 Identiteit | Upload ID-kopie (voor- en achterkant), soort document, nummer, geldig tot; vinkje "identiteit vastgesteld op <datum> door <naam>" | Zonder: anoniementarief en rode melding; document vervallen: waarschuwing |
| 3 Verblijf en werk (alleen bij een vreemdeling die dat nodig heeft) | Soort document (verblijfsvergunning met "arbeid vrij toegestaan", TWV, GVVA), nummer, geldig tot, **afschrift** | Ontbreekt of verlopen: **anoniementarief** (HB26 §2.6) en rode melding |
| 4 Opgaaf gegevens | Het product drukt het **ingevulde model** "Opgaaf gegevens voor de loonheffingen" af (ODB27); de werknemer ondertekent het zelf; de gebruiker uploadt het ondertekende exemplaar en de datum | Zonder ondertekend exemplaar: loonheffingskorting = nee. (Een akkoord "in het product" bestaat niet in v1: de werknemer heeft geen toegang, dus de werkgever zou voor hem tekenen) |
| 5 Contract | Soort (onbepaald/bepaald), schriftelijk ja/nee + upload, oproep ja/nee, uren per week en **weekrooster** (uren per weekdag; voorstel gelijk verdeeld over ma–vr, de gebruiker bevestigt — SF-11), startdatum, einddatum, proeftijd, functie, loonregeling, schaal/trede | AWf-indicaties; ketenteller (§11.3); zonder rooster bij een vast maandloon alleen een WML-waarschuwing (SC-20a) |
| 6 Loon | Salaris per maand of uurloon, vaste componenten (ook reiskosten en thuiswerken) | WML-toets direct (§7.8) |
| 7 Situatie | **Gewone vragen** in plaats van codes: "Is dit een gewone werknemer, een oproepkracht, een stagiair of BBL'er, een scholier met een bijbaan, of de DGA?", "Is dit de enige of de belangrijkste baan?" (loonheffingskorting), "Woont de werknemer in Nederland?" | Het product kiest de GS-codes (SrtIV, aard arbeidsverhouding, invloed verzekeringsplicht, verzekeringsindicaties, Zvw, tabel, contractindicaties, AWf) uit de beslistabel `data/loon/situaties.csv` (§7.9, met bron per regel, `te-valideren`) volgens **besluit SF-13** (situaties S1–S9, zie hieronder). De codes staan onder **Uitgebreid** en zijn daar wijzigbaar met uitleg en een verplichte reden in het auditlog. Een situatie die niet in de tabel staat: "Deze situatie ondersteunen we nog niet" |
| 8 Pensioen | Deelname ja/nee en regeling (§12.7) | Melding als de werkgever een verplicht fonds heeft en "nee" is gekozen |
| 9 Samenvatting | Alles op één scherm + "In dienst nemen" | — |

**Beslistabel situaties (besluit SF-13; volledig met bron in `docs/BESLUITEN-FISCAAL.md` §13 SF-13).** Maandaangifte
aangenomen (tabelcode 3e cijfer 2; bij 4 weken 4). Contract = onbepaald / schriftelijk / oproep.

| # | Situatie | SrtIV | Aard | Invloed vpl | WW / ZW / WAO | Zvw | Tabel | Contract | AWf | Vraag aan de gebruiker | Prio (VOORSTEL) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| S1 | Gewone werknemer, schriftelijk, onbepaalde tijd | 15 | 1 | leeg | J/J/J | K | 012 | J/J/N | laag | Getekend of aantoonbaar aanvaard? Zo niet → schriftelijk N, AWf hoog | P0 |
| S2 | Idem, bepaalde tijd | 15 | 1 | leeg | J/J/J | K | 012 | N/J of N/N | hoog (tenzij < 21 met urennorm) | Schriftelijk ja/nee (informatief) | P0 |
| S3 | Oproepkracht / nulurencontract | 15 | 1 | E (met verschijningsplicht) of D (zonder) | J/J/J | K | 012 | J of N / J of N / **J** | hoog (tenzij < 21) | Verschijningsplicht? Zonder: nieuwe IKV per oproep; min-max of jaarurennorm? | P1 |
| S4a | Stagiair zonder echte dienstbetrekking | 15 | **7** | niet invullen | **N/J/N** | K | 012 | niet aanleveren | geen premie | Reële beloning? Vergoeding aan school/stagefonds → niet ondersteund | P1 |
| S4b | Stagiair met reële beloning | 15 | 1 | leeg | J/J/J | K | 012 | per contract | per contract | als S1/S2 | P1 |
| S5 | BBL-leerling | 15 | **83** (alleen bij erkend leerbedrijf, ondertekende praktijkovereenkomst, geen uitzendbeding), anders 1 | leeg | J/J/J | K | 012 | per contract | laag bij 83 | Drie voorwaarden; tweede baan = aparte IKV aard 1 | P1 |
| S6 | Scholier met bijbaan | 15 | 1 | leeg (E/D bij oproep) | J/J/J | K | 012; 011 bij de studenten- en scholierenregeling (afgeleid, MIDDEL) | per contract | laag bij J/J/N of < 21 met ≤ 52 uur | Schriftelijk verzoek studenten- en scholierenregeling? | P1 |
| S7 | **DGA, niet verzekerd** | **17** | niet aanleveren | niet aanleveren | **N/N/N** | **M** | 012 (010/020 bij uitsluitend bijzondere beloning; fictief loon SF-19) | niet aanleveren | geen | De gebruiker kiest zelf "niet verzekerd" op grond van HB26 §18.1.1; cao-code 9999 als geen cao | **P0** |
| S8 | DGA / directeur, **wel** verzekerd | **13** | **1** | niet aanleveren | J/J/J | **K** | 012 | **verplicht** | volgens contract | Waarom verzekerd (document of UWV-beoordeling)? | **P0** |
| S9 | Werknemer met AOW-leeftijd | 15 | 1 | leeg | **N/J/N** vanaf de AOW-datum | K | 012 (kolom AOW) | per contract | geen premies | Nieuwe IKV vanaf de AOW-datum (voorkeur) | P0 (alleen als blokkade + nieuwe IKV, §6.4) |

**Prioriteit per situatie is een VOORSTEL van de regisseur** (SAL-007): MVP-4 vraagt alleen de loonadministratie voor
de DGA; §21.1 noemt voor P0 ook "een eerste werkgever of een klein bedrijf". Of S3–S6 in de eerste salarisrelease
horen, beslist de operator (open vraag in `docs/onderzoek/SALARIS-P0-BOUWPLAN.md`). Tot dat besluit geeft een niet
gebouwde situatie in de wizard "Deze situatie ondersteunen we nog niet" (SC-14).

Algemeen: loonheffingskorting 'J' alleen met een ondertekend verzoek; code cao verplicht bij SrtIV 11, 13, 15 en 17
(geen cao → 9999); wonen buiten Nederland → "Deze situatie ondersteunen we nog niet" (P0). **Altijd een vraag** (GS27
beslist het niet): verzekeringsplicht DGA, reële beloning stagiair, verschijningsplicht oproepkracht, schriftelijk en
aanvaard, BBL-voorwaarden; familie van de eigenaar of DGA zonder gezagsverhouding (code A/B) is **buiten P0**.

**Schriftelijke informatie (BW 7:655), P1.** Het product toont een **checklist van BW 7:655 lid 1 a–s** met per
onderdeel "aanwezig" of "ontbreekt", en een termijnmelding (lid 3: binnen 1 week of 1 maand na aanvang). Een
gegenereerde brief heet "Gegevens voor de schriftelijke opgave"; zolang er onderdelen ontbreken staat erop "Dit is
geen volledige opgave volgens art. 7:655 BW". De brief moet worden ondertekend (een gewone e-handtekening volstaat
niet; dat is aan de gebruiker).

### 11.2 Wijzigingen tijdens het dienstverband

Elke wijziging (salaris, uren, functie, korting, adres, IBAN) heeft een `geldig_van` en komt in het auditlog (voor
BSN, ID- en verblijfsdocumenten alleen "gewijzigd", §18.4). Een wijziging met terugwerkende kracht in een periode die
al definitief is, leidt tot de vraag uit §8.6: **nabetaling** (loonwijziging, standaard) of **correctie** (fout).
Een verzoek van de werknemer om aanpassing van de arbeidsduur (Wet flexibel werken) is een gewone wijziging met
`geldig_van`; de beslistermijn (1 maand, anders ingewilligd) is een melding (P2).

### 11.3 Contracten, ketenregeling en aanzegging (P1)

- **Contractregister** per medewerker: alle contracten met soort, begin, eind.
- **Ketenteller**: aantal opvolgende contracten en totale duur, met tussenpozen ≤ 6 maanden samengeteld
  (BW 7:668a). Melding bij het 3e contract en bij nadering van 36 maanden. Let op: de **Wet meer zekerheid
  flexwerkers** wijzigt dit per 1-1-2028; de tussenpoos is in de bronnen tegenstrijdig (3 of 5 jaar) → regels als
  parameters met `geldig_van`, waarde voor 2028 `ONBEKEND` tot het Staatsblad is nagelezen.
- **Aanzegtermijn**: melding 6 weken en 1 maand + 1 week vóór het einde van een contract van ≥ 6 maanden
  (BW 7:668: uiterlijk 1 maand vooraf schriftelijk). **Gemist of te laat:** de werknemer heeft recht op een
  **aanzegvergoeding** van één maandloon of naar rato (BW 7:668 lid 3); component `AANZEGVERGOEDING`, fiscaal als
  loon uit vroegere dienstbetrekking (code 62, §11.4).
- **Oproepkracht na 12 maanden**: melding "Bied binnen een maand een vaste arbeidsomvang aan" (BW 7:628a lid 5);
  zolang dat niet is gedaan, heeft de werknemer recht op loon over die uren (lid 8): mutatiesoort
  "loonaanspraak oproepkracht" (P2). Intrekken of wijzigen van een oproep binnen 4 dagen: mutatiesoort
  "ingetrokken oproep" (lid 3, P2). Minimaal 3 uur loon per oproep (lid 1): controle (P2).

### 11.4 Uit dienst en eindafrekening

**P0 (minimaal, nodig voor een juiste aangifte):**

| Onderdeel | Hoe |
|---|---|
| Datum einde + code reden einde | Codelijst uit GS (`codes-reden-einde.csv`, **SF-13** T6), verplicht bij einde van een IKV met SrtIV 11, 13 of 15 (GS27 2501), niet aanleveren bij andere SrtIV (2024). Vanaf 2026: 32 pensioen, 33 overlijden, 34 andere; **31** alleen in een **losse correctie over 2025 of eerder** (specs van dat jaar), niet bij een nabetaling in 2027 ("gebruik de code van 2026 als die ook gegolden zou hebben", HB26 r. 26487–26489); 50/51 alleen bij aard 18 of 83 (2307); 92 ook bij een arbeidsovereenkomst aansluitend op een stage. De ingangsdatum van de meeste codes is `ONBEKEND` (SF-13) |
| Laatste salaris | Pro rata (§7.10) |
| Vakantiegeld | Gereserveerd saldo uitbetalen (tabel bijzondere beloningen) |
| Vakantiedagen | **Handmatige invoer** van het aantal uit te betalen dagen en het bedrag per dag (de verlofmodule is P1); tabel bijzondere beloningen; vakantiebijslag ook over dit bedrag |
| Open verzuim op de einddatum | **Blokkerende melding**: "<naam> is ziek uit dienst. Meld dit uiterlijk op de laatste werkdag bij het UWV (ZW art. 38 lid 2); bij 6 weken of langer ziek ook een re-integratieverslag met afschrift aan de werknemer." (P0 als vraag "Is de werknemer op de einddatum ziek?", P1 uit de verzuimregistratie) |
| Bewaartermijnen | Start de klok van 5 jaar voor ID, opgaaf en verblijfsdocument (§18.4) |

**P1 (volledig):**

| Onderdeel | Hoe |
|---|---|
| Vakantiedagen uit de verlofmodule | Resterende wettelijke + bovenwettelijke dagen × **vakantieloon per dag** (componenten met vlag "telt mee voor vakantieloon", inclusief structureel variabel loon) |
| Verklaring resterend verlof | PDF (BW 7:641 lid 2) |
| 13e maand | Pro rata uitbetalen als de regeling dat zegt |
| Transitievergoeding — bedrag | **Rekenkern gebouwd** (`boekhoud_loon::transitievergoeding`, 20-10-2026; onderzoek in `docs/BESLUITEN-FISCAAL.md` §13.6): `regel_jaren = 1/3 × M × hele jaren`, `regel_rest = (S_rest / M) × (M / 3 / 12)` (MvT Wab), elk HALF_UP op centen zonder tussentijdse afronding. `M` volgens het Besluit loonbegrip vergoeding aanzegtermijn en transitievergoeding art. 2–4 en de Regeling looncomponenten en arbeidsduur art. 4–5: basis + provisie (12 mnd) + 1/12 vakantiebijslag en vaste eindejaarsuitkering + vaste componenten (overwerk, ploegentoeslag; 12 mnd) + variabele componenten (bonus, winstuitkering, variabele eindejaarsuitkering; drie kalenderjaren / 36), naar rato bij kortere duur; contract korter dan een maand: het totale brutoloon (art. 4). Niet: werkgeversdeel pensioen, auto van de zaak, onkostenvergoedingen, werkgeversbijdrage Zvw, niet overeengekomen gratificaties. **Gedeeltelijk ontslag:** eerst het percentage urenvermindering over het bedrag (besluit D-F807, 21-10-2026; volgorde niet geregeld, LAAG, als aanname in de uitkomst). **Maximum:** daarna het hoogste van het vaste bedrag dat op de einddatum geldt (`data/loon/civiele-bedragen.csv`, besluit D-F800; 2020–2026 met bron; ontbreekt het, dan blokkeert de berekening; een einddatum vóór 1-1-2020 valt onder de oude rekenregel en wordt geweigerd; vóór 2026 meldt de uitkomst dat overgangsrecht en eerdere versies van het Besluit loonbegrip niet zijn beoordeeld) en 12 × `M` ("loon over twaalf maanden", afgeleid). Dan de aftrek (lid 5: eerdere vergoeding in de keten vóór kostenaftrek; lid 6: kosten die volgens de gebruiker aan de voorwaarden voldoen); nooit negatief. **Duur:** keten volgens lid 4b (tussenpoos ≤ 6 maanden; overgangsrecht Wwz art. XXII lid 8: meer dan 3 maanden breekt de keten als de eerdere overeenkomst vóór 1-7-2012 eindigde, of vóór 1-7-2015 en gevolgd door onbepaalde tijd), inclusieve telling; bij tussenpozen met losse dagen is de rekenwijze niet geregeld en vult de gebruiker de hele jaren en `S_rest` in. Lid 4a (maanden vóór 18 jaar met ≤ 12 uur per week) en opvolgend werkgeverschap beoordeelt de gebruiker. Elke keuze zonder letterlijke bron staat in de uitkomst als aanname. **Of er recht is, beslist de gebruiker** (lid 1, 7, 7:673b, 7:673c). Nog te bouwen: het scherm en de koppeling met de loonadministratie (voorstel `S_rest` en `M` uit de componenten met de vlag "telt mee voor transitievergoeding") |
| Transitievergoeding en aanzegvergoeding — bedrag | **SF-17:** de aanzegvergoeding gebruikt alleen art. 2 van het Besluit loonbegrip vergoeding aanzegtermijn en transitievergoeding (zonder de verhoging van art. 3); contract korter dan een maand: art. 4 (totaal over de duur). Vast of variabel per component volgens de Regeling looncomponenten en arbeidsduur (`TE VALIDEREN`). Of er recht is, beslist de gebruiker |
| Transitievergoeding en aanzegvergoeding — fiscaal | **Besluit SF-17, SF-17b, SF-17c.** **Loon uit vroegere dienstbetrekking**: een **eigen IKV** met SrtIV **62**, ook als het samen met het laatste loon of vóór het einde wordt betaald; tabelcode **020** (groen, uitsluitend tabel bijzondere beloningen); **geen premies werknemersverzekeringen** (Loon SV € 0, aanwassen AWf/Aof/Whk € 0); **Zvw K** (werkgeversheffing) als betaald tot en met de maand waarin de AOW-leeftijd wordt bereikt, daarna **M** (inhouding); niet Wlz-verzekerd: A (of I). **Verzekeringsindicaties WW/ZW/WAO:** standaard afgeleid (MIDDEL, `TE VALIDEREN`): betaald vóór of op de einddatum → dezelfde waarde als de witte IKV op die datum (gewone werknemer J/J/J; na AOW N/J/N; niet verzekerde DGA of code A/B N/N/N); betaald na de einddatum → N/N/N. De gebruiker kan overschrijven, met de waarschuwing "afwijkend van de verzekeringsstatus op de betaaldatum"; de eerdere blokkade vervalt (SF-17b punt 8). **Niet aanleveren:** aard, invloed verzekeringsplicht (1906), contractindicaties, cao, contractloon en -uren, reden einde (2024), incidentele inkomstenvermindering (2207), LKV-indicaties; verloonde uren 0 (1713). **Datums:** de 62-IKV begint en eindigt op de betaaldatum (of op begin en einde van het aangiftetijdvak); de witte IKV eindigt op de werkelijke einddatum. **Termijnen:** liggen termijnen aan beide kanten van de einddatum, dan krijgen de termijnen erna een **nieuwe** 62-IKV met N/N/N (Regeling gegevensuitvraag art. 1a.3 lid 5 a, SF-17c); elke 62-IKV loopt van de eerste tot de laatste termijn erin. **RVU en excessieve vertrekvergoeding:** vraag in de uitdienstflow; bij "ja" of "weet ik niet" blokkerend "neem contact op met een adviseur". Tests: (a) samen met het laatste loon → twee IKV's (15 wit, 62 groen), 62 J/J/J, Loon SV 0, aanwas 0, werkgeversheffing Zvw wel; (b) een maand na het einde → N/N/N; (c) boven de AOW-leeftijd → N/J/N en Zvw M; (d) niet verzekerde DGA → N/N/N; (e) invloed verzekeringsplicht gevuld bij 62 → geweigerd; (f) Loon SV ≠ 0 bij 62 → geweigerd; (g) termijnen vóór en na de einddatum → twee 62-IKV's |
| AWf-herziening | Als einde ≤ 2 maanden na aanvang: alle tijdvakken hoog (§7.7), correctie in de aangifte |
| Beslag | Melding aan de deurwaarder; derdenverklaring bijwerken (§12.5) |
| Pensioen | Afmelding bij het fonds: overzicht |
| Uitbetaling na einde | Loon over gewerkte tijd dat na de einddatum wordt betaald (nabetaling) blijft loon uit tegenwoordige dienstbetrekking (wit) en blijft premieplichtig (HB26 §7.7.2 r. 8074–8081: "De nabetaling is loon uit tegenwoordige dienstbetrekking. … Het gaat hier niet om ontslagvergoedingen of transitievergoedingen", geciteerd in SF-17). De codering van de IKV voor zo'n nabetaling (verzekeringsindicaties na het einde, GS26 r. 7505) blijft `TE VALIDEREN` in SAL-061 |

### 11.4a Bevestiging van de UWV-melding bij ziek uit dienst (SC-38)

**Besluit:** *Bevestiging UWV-melding bij ziek uit dienst (SC-38), door delegatie (30-11-2026)* in `docs/BESLUITEN.md`.
**Status:** gebouwd in opslag, applicatielaag, verloning, loonaangifte, Tauri-commando's en scherm (30-11-2026). Het
scherm is de dialoog *UWV-melding* (Stitch-scherm `6d1449683c9148cd9c8bcdd825f614a4`, UWV-MELDING-16): op *Salaris ›
Medewerkers* bij een geëindigd dienstverband (knop *UWV-melding*) en vanuit de SC-38-regel in de verloning (knop
*Bevestiging vastleggen*, de controle draagt het dienstverband). Besluiten UWV-MELDING-1 t/m 16.

**Wettelijke plicht (bronnen, gelezen 30-11-2026).**
- Ziektewet art. 38 lid 2 (geldende tekst vanaf 08-10-2026, BWBR0001888): "doet de werkgever van de verzekerde,
  bedoeld in artikel 29, tweede lid, onderdeel c, aangifte van de ongeschiktheid tot werken van die verzekerde aan het
  Uitvoeringsinstituut werknemersverzekeringen, op de laatste dag van de dienstbetrekking." Bij ten minste zes weken
  ongeschiktheid stelt de werkgever die geen eigenrisicodrager is "uiterlijk op die laatste dag van de dienstbetrekking
  in overleg met de werknemer een reïntegratieverslag op en verstrekt … hiervan een afschrift aan de werknemer". Lid 3:
  bestuurlijke boete "van ten hoogste € 455" als de plicht van lid 1 of de eerste zin van lid 2 niet of niet behoorlijk
  is nagekomen.
- uwv.nl, *Werknemer gaat ziek uit dienst* (zonder datum; gelezen 30-11-2026): "De werkgever meldt de werknemer op de
  laatste dag van het dienstverband ziek bij ons." Valt die dag op een feestdag of in het weekend: "Dan moeten wij de
  ziekmelding op de eerstvolgende werkdag ontvangen hebben." Kanaal: het werkgeversportaal, anders het formulier
  *Ziektewet-uitkering aanvragen werkgever*. Volgens de zoekresultaten van uwv.nl kan het ook via Digipoort vanuit de
  eigen loonadministratie en kan een melding niet eerder, "omdat UWV deze dan niet in behandeling kan nemen" (secundair
  citaat uit een zoeksamenvatting, `TE VALIDEREN`).
- uwv.nl, *De UWV Verzuimmelder gebruiken* (zonder datum; gelezen 30-11-2026): "U krijgt van elke melding een
  ontvangstbevestiging in het werkgeversportaal." Of die bevestiging een kenmerk draagt, staat er niet: daarom is het
  kenmerk in de app **optioneel**.
- Eigenrisicodrager Ziektewet: andere termijn (volgens een zoeksamenvatting van uwv.nl binnen 6 weken na de laatste
  dag; `TE VALIDEREN`). De app kent de status eigenrisicodrager ZW nog niet; zie *Open* hieronder.

**Wat de app doet.** De app **meldt niets** bij het UWV (I7). De gebruiker meldt zelf en legt daarna in de app vast dat hij
heeft gemeld. Zolang de werknemer op de einddatum ziek is volgens de verzuimregistratie (§12.6) en er geen geldige
bevestiging is, staat SC-38 in de verloning waarin het dienstverband eindigt.

**Ernst (UWV-MELDING-6).** SC-38 is een **waarschuwing** bij vaststellen vóór de einddatum, zodat het laatste loon op tijd
kan worden betaald (BW 7:623). SC-38 is **blokkerend** bij vaststellen op of na de einddatum (ook voor een correctie of
een correctiereeks) en bij het opstellen van de **loonaangifte** over het tijdvak waarin het dienstverband eindigt. SC-38
telt niet mee in de invoerhash (UWV-MELDING-8): een later vastgelegde of ingetrokken bevestiging laat een vastgestelde
verloning herberekenbaar.

| Onderdeel | Regel |
|---|---|
| Per wat | Per **eindigend dienstverband** (IKV; ZW art. 38 lid 2 "op de laatste dag van de dienstbetrekking", UWV-MELDING-14); hoogstens één geldende bevestiging per dienstverband (partiële unieke index in SQLite, gegenereerde kolom met `UNIQUE` in MySQL, UWV-MELDING-13) |
| Velden | Datum van de melding bij het UWV (verplicht); kanaal: `werkgeversportaal`, `loonadministratie` (Digipoort) of `formulier` (verplicht); kenmerk van de ontvangstbevestiging (optioneel, hoogstens 40 tekens: letters, cijfers, spatie, punt, streepje, schuine streep); wie en wanneer (automatisch) |
| Geen toelichting | Geen vrij tekstveld, net als de ziekmelding (H9, §18; AVG art. 9, UAVG art. 30): een toelichting zou medische informatie kunnen bevatten |
| Weigeringen | Onbekend dienstverband; dienstverband zonder einddatum; meldingsdatum vóór de einddatum (het UWV neemt een eerdere melding niet in behandeling) of in de toekomst; onbekend kanaal; kenmerk met andere tekens of langer dan 40 tekens; al een geldende bevestiging |
| Wanneer telt zij | Alleen een geldende (niet ingetrokken) bevestiging van **hetzelfde dienstverband** met een meldingsdatum **op of na** de einddatum. Een te late melding telt wel (de boete is een zaak tussen werkgever en UWV) |
| Ziek op de einddatum | Een ziekmelding van de medewerker met eerste ziektedag op of vóór de einddatum en zonder herstel op of vóór de einddatum. `hersteld_op` is de dag van herstel: wie op de einddatum hersteld is, is op die dag niet ziek (interpretatie, MIDDEL). Verwijdert of herstelt iemand de ziekmelding, dan verdwijnt SC-38; dat is een bekende eigenschap, gelijk aan de ziekmelding zelf (UWV-MELDING-12) |
| Melding bij vaststellen | De controles worden niet opgeslagen; zijn zij sinds het berekenen veranderd, dan noemt het vaststellen de codes en vraagt opnieuw te berekenen (UWV-MELDING-9) |
| Alleen de laatste verloning | SC-38 alleen in de verloning waarvan de periode de einddatum bevat (einddatum ≤ einde periode); een latere einddatum maakt een eerdere maand niet onvaststelbaar |
| Intrekken | Eén keer, met een reden uit een vaste lijst: `vergissing`, `gegevens_onjuist`, `niet_ontvangen_door_uwv`. Daarna is een nieuwe bevestiging mogelijk; de oude blijft zichtbaar. Een vastgelegde bevestiging verandert niet (trigger) |
| Rechten | Lezen en schrijven met *Salaris — Medewerkers* (salarisbevoegdheid en stap-omhoog), zoals het einde van het dienstverband; elke poging in het auditlog |
| Auditlog | Entiteit `uwv_melding_bevestiging`; bewerkingen `vastgelegd` (dienstverband, datum, kanaal; niet het kenmerk), `ingetrokken` (reden) en `verwijderd_bewaartermijn` |
| Bewaartermijn | De bevestiging zegt dat de werknemer op de einddatum ziek was én bewijst de melding. Zij wordt opgeruimd (*HR → verlopen verzuimgegevens opruimen*) als de verzuimgegevens van de medewerker verlopen zijn (§18.4) **en** de melding vijf jaar of langer geleden is: de vervaltermijn van de boete van ZW art. 38 lid 3 (Awb art. 5:45 lid 1 met 5:53 lid 1, UWV-MELDING-10, MIDDEL). De voorvertoning en de uitkomst noemen het aantal bevestigingen (UWV-MELDING-11). Een gearchiveerde administratie blijft alleen-lezen |
| Export en back-up | De tabel is een salaristabel (`SALARISTABELLEN`): zonder salarisbevoegdheid niet in de export; wel in de cloudexport van de werkomgeving |
| Opslag | Tabel `uwv_melding_bevestiging` (migratie `NNN_salaris_uwv_melding_bevestiging.sql`, 703, op de werktak eerst 701), SQLite en MySQL, tenantsleutel `administratie_id` |

**Niet gebouwd (open):**
- **De P0-vraag "Is de werknemer op de einddatum ziek?"** zonder verzuimregistratie (§11.4) is niet gebouwd; SC-38 volgt
  alleen de ziekmeldingen.
- **Eigenrisicodrager ZW** (andere termijn, ander re-integratieverslag): de app kent die status niet; SC-38 blokkeert dan
  ook tot de bevestiging is vastgelegd.
- **Re-integratieverslag** (bij ≥ 6 weken ziek): alleen genoemd in de tekst van SC-38; niet vastgelegd.

### 11.5 Overlijden (P2)

Code reden einde 33; overlijdensuitkering (BW 7:674) en de fiscale behandeling zijn niet onderzocht → `ONBEKEND`;
het product meldt "Overlijdensuitkering: neem contact op met een adviseur" en blokkeert de automatische eindafrekening.

### 11.6 Overstap van een ander pakket

| Wat | Hoe | Prioriteit |
|---|---|---|
| Beste moment | 1 januari: dan zijn alleen jaarloon vorig jaar, saldi en reserveringen nodig. Het product raadt dit aan | P0 |
| **Beginstanden, handmatig** | Per IKV: cumulatief loon LB/PH, SV, Zvw, premieloon per fonds en Zvw-bijdrageloon (sleutel: **werknemer**, niet IKV, §6.8), ingehouden LB/PH en Zvw, verrekende arbeidskorting, verloonde uren, aantal tijdvakken met loon, reservering vakantiegeld en 13e maand, jaarloon vorig jaar. Alleen vóór de eerste definitieve verloning van die IKV in dat jaar; auditregel. Ook voor een DGA die dit jaar al loon kreeg | **P0** |
| Identiteit IKV | Nummer IKV en datum aanvang **overnemen** uit het oude pakket (HB26 §13.2.1) | P0 |
| Vakantiedagen per opbouwjaar | Beginstand | P1 (met de verlofmodule) |
| Proefverloning | Eerste maand: proefverloning en vergelijking met de loonstrook van het oude pakket, regel voor regel, met verschillen gemarkeerd (D7) | P1 |
| Import | CSV-sjabloon voor medewerkers en beginstanden; AI-hulp bij kolommapping zoals de migratie-agent | P1 / P2 |

---

## 12. Bijzondere regelingen

### 12.1 Reiskosten en thuiswerken (P0 componenten, P1 controles)

- Componenten `REISKOSTEN_VRIJ` (per km, max. het vrijgestelde bedrag van het jaar; meer = loon of vrije ruimte) en
  `THUISWERK_VRIJ` (per dag) zijn **P0**: het zijn alleen vlaggen en een maximum, en zonder deze componenten zou een
  gebruiker reiskosten als onbelaste netto vergoeding invoeren.
**Besluit SF-7** (HB26 r. 18997–19080, 19702–19880; km-bedrag CB26 uitgave 4):

1. **Per dag:** een dag is óf "thuiswerkdag" óf "reisdag vaste plaats"; beide op één dag → blokkerende controle bij
   invoer (SC-54, P1). Thuiswerkdag + dienstreis-km op dezelfde dag → toegestaan. Geen thuiswerkvrijstelling op een dag
   met daadwerkelijk gebruik van OV-abonnement, mobiliteitskaart of auto of fiets van de zaak voor een reis naar een
   vaste plaats.
2. **Vaste plaats:** per werknemer per kalenderjaar een lijst werkplekken; een plek wordt "vaste plaats" zodra er
   meer dan 40 werkdagen in het kalenderjaar zijn gewerkt; de gebruiker kan een plek ook vooraf als vast markeren
   (40 is een ondergrens van zekerheid, geen definitie; LAAG).
3. **Vaste vergoeding** (instelling per medewerker: geen, methode 1, methode 2, thuiswerk vast; plus afgesproken
   dagen per week): dagen = 214 × (dagen per week / 5), **naar boven** op hele dagen (129, 86, 43 in de HB26-voorbeelden);
   bedrag per maand = dagen × (km retour × km-bedrag) / 12, of dagen × thuiswerkbedrag / 12, per regel op 2 decimalen;
   voorwaarde in het kalenderjaar ≥ 128 × (dagen / 5) dagen, pro rata naar tijdsgelang, het minimum **naar beneden**
   (51, 76, 85 in de voorbeelden); beide afrondingen afgeleid (MIDDEL). Methode 1: 214 dagen bij ≥ 36 weken op 5 dagen;
   nacalculatie verplicht bij een enkele reisafstand > 75 km.
4. **Herrekenen** naar tijdsgelang bij start of stop, gewijzigde afstand of gewijzigde vergoeding; signaal "niet meer in
   de regel" na meer dan 2 aaneengesloten maanden zonder reis of thuiswerk (per aanleiding, per kalenderjaar). Bij de
   jaareinde-controle: haalt de werknemer het pro-rata minimum niet, dan een melding met verwijzing naar correctie of
   eindheffingsloon (HB26 r. 19843–19847); het product kiest niet.
5. **Parameters per jaar** met bron: km-bedrag 2026 = **€ 0,25** (CB26 uitgave 4, met terugwerkende kracht; de € 0,23
   in HB26 is achterhaald), thuiswerken 2026 = € 2,45; 214, 128, 40, 268, 75 km en 2 maanden. De HB26-voorbeelden in
   §23.1.2 rekenen met € 2,40 (bevinding LOW): geen golden test op die voorbeelden baseren.

- **P0** bouwt alleen de componenten `REISKOSTEN_VRIJ` en `THUISWERK_VRIJ` per mutatie (km of dagen) met het
  jaarmaximum per eenheid; de vaste vergoeding (punt 3), de dagcontrole (punt 1) en de herrekening (punt 4) zijn
  **P1** (SAL-071). Zonder vaste vergoeding in P0 voert de gebruiker km of dagen per maand in.
- WKR-soort `gerichte_vrijstelling`; per werknemer vastgelegd (HB26 §3.3.2). De parameters 214, 128, 40, 268, 75 en
  2 staan nog niet in `data/loon/` (P1).

### 12.2 Werkkostenregeling (P0 minimaal, P1 volledig)

**P0:** de vrije ruimte berekend uit de loonsom (formule hieronder), een melding in januari "Controleer uw
WKR-vrije ruimte over <jaar>" met dat bedrag, en de mogelijkheid het **bedrag aan eindheffing** (dat de gebruiker
zelf bepaalt) in de aangifte op te nemen. Dat bedrag komt in de collectieve rubriek én in de **aangifteboeking**
(debet 5022, credit 2200), zodat SC-41 blijft aansluiten (SAL-033). De berekening uit het grootboek is P1 (SAL-072).

| Functie (P1) | Hoe |
|---|---|
| WKR-soort per component | §6.5 |
| WKR-soort per grootboekrekening | Rekeningen voor personeelsvoorzieningen (bijv. 5100, 5110, 5020) krijgen een WKR-kenmerk; boekingen daarop tellen mee in de vrije ruimte (D4) |
| Per inkoopfactuur | Bij boeken op een WKR-rekening: vraag "Valt dit onder de vrije ruimte, een gerichte vrijstelling, of is het geen loon?" (standaard per rekening) |
| Vrije ruimte | `2% × min(fiscale loonsom, grens) + 1,18% × max(0, loonsom − grens)` (percentages per jaar uit parameters); loonsom = totaal loon LB/PH van het jaar (prognose gedurende het jaar, definitief na december) |
| Monitor | Scherm: vrije ruimte (prognose), gebruikt, over; per categorie; per maand. Waarschuwing bij 80% en 100% |
| Eindheffing | 80% over het meerdere; aangifte uiterlijk in het 2e tijdvak van het volgende jaar; het product berekent het en zet het in de aangifte die de gebruiker kiest (standaard februari) |
| Boeking eindheffing | Debet 5022 (nieuw) / credit 2200 |
| Gebruikelijkheidstoets | Tot € 2.400 per persoon per jaar geldt als gebruikelijk (parameter, HB26 r. 3127–3136). Daarboven: waarschuwing en een vinkje "Ik heb de gebruikelijkheid beoordeeld" (maximaal 30% afwijking); **het product kan "gebruikelijk" verder niet bepalen** |

### 12.3 Vakantiegeld (P0) en 13e maand / eindejaarsuitkering (P1)

- **Opbouw** per tijdvak: `percentage (min. 8%, of hoger uit de regeling) × grondslag` (componenten met vlag
  `telt_mee_voor_vakantiegeldgrondslag`), geboekt als reservering (Bijlage B).
- **Uitbetalingsmoment**: standaard juni over de periode juni vorig jaar t/m mei (WML art. 17); instelbaar per
  regeling: maandelijks (dan hoort het bij het maandloon en geldt de tijdvaktabel, HB26 §9.3.6 "Let op 1"), of een
  andere maand. Bij uitdienst altijd het saldo.
- **Tabel**: bij jaarlijkse uitbetaling de tabel bijzondere beloningen.
- **Minimum voor lage lonen** (WML art. 16 lid 2: loon + vakantiebijslag ≥ 108% WML): controle bij uitbetaling (P1).
- **Grondslag** omvat ook Wazo- en ZW-uitkeringen die via de werkgever lopen (WML art. 15 lid 1), zodra §12.12 bestaat.
- **13e maand / eindejaarsuitkering**: zelfde patroon met eigen percentage, grondslag en moment (regeling).

### 12.4 Verlof (P1)

| Functie | Regel |
|---|---|
| Opbouw | Wettelijk: 4 × arbeidsduur per week per jaar, pro rata; bovenwettelijk: uit de regeling. **Opbouwregel per afwezigheidssoort**: volledig tijdens ziekte, zwangerschaps- en bevallingsverlof en betaald ouderschapsverlof (BW 7:635 lid 1–2); niet tijdens onbetaald ouderschapsverlof (7:634 lid 2); bovenwettelijke opbouw tijdens ziekte kan schriftelijk worden beperkt (7:635 lid 5, vlag in de regeling) |
| Ziek tijdens vakantie | Ziektedagen gelden alleen als vakantie met instemming of een schriftelijk beding (BW 7:637, 7:638 lid 8) |
| Verlofsoorten Wazo | Geboorteverlof (1 week, 100%), kortdurend zorgverlof (70%, min. WML), calamiteitenverlof (100%), onbetaald ouderschapsverlof; zwangerschapsverlof en betaald/aanvullend geboorteverlof alleen als "geen loon / UWV-uitkering" tot §12.12 bestaat. Codes in de aangifte: `ONBEKEND`, uitzoeken in SAL-070 |
| Twee potten | Wettelijk (vervalt 6 maanden na het opbouwjaar, BW 7:640a) en bovenwettelijk (verjaart 5 jaar na het opbouwjaar, BW 7:642) |
| Volgorde opnemen | VOORSTEL: **eerst wat het eerst vervalt of verjaart** (een oude bovenwettelijke dag die eerder verjaart, gaat dus voor een wettelijke dag van het lopende jaar). De wet regelt geen volgorde; afwijken alleen met een schriftelijke regeling. De memorie van toelichting (Kst. 32 465) is niet nagelezen: `ONBEKEND` |
| Verval | Melding 3 maanden en 1 maand vóór 1 juli: "<naam> heeft nog x wettelijke dagen uit 2026. Die vervallen op 1 juli 2027, **tenzij <naam> ze redelijkerwijs niet kon opnemen**. Informeer <naam> schriftelijk en spoor aan om ze op te nemen." Het product genereert een gedateerde brief en legt vast dat die is verstrekt (bewijs; HvJ EU C-684/16). **Geen automatisch verval** als de werknemer in die periode ziek was of de brief niet is verstrekt: het product vraagt de gebruiker te bevestigen |
| Uitbetalen tijdens dienstverband | Alleen bovenwettelijke dagen, alleen met schriftelijke afspraak (BW 7:640) |
| Aanvragen en goedkeuren | P2 (alleen de werkgever voert in; medewerkersaanvraag na portaal P3) |
| Vakantieloon per dag | Voor uitbetaling bij einde: componenten met vlag "telt mee voor vakantieloon" (inclusief structureel variabel loon, HvJ EU C-155/10, C-539/12), plus vakantiebijslag over de uitbetaling |
| Reservering in de balans | Instelling (P1): waarde openstaande dagen × vakantieloon per dag |

### 12.5 Loonbeslag (P1)

| Functie | Regel |
|---|---|
| Registratie | Deurwaarder (relatie), dossiernummer, datum beslag, **vastgestelde beslagvrije voet** (bedrag per maand, van de deurwaarder), geldig tot (12 maanden, Rv 475d), rangorde, coördinerende deurwaarder ja/nee, maximumbedrag vordering |
| Grondslag | Netto loon na wettelijke inhoudingen en pensioen; **zonder** onkostenvergoedingen (Rv 475a lid 3; vlag per component) |
| Inhouding | Het deel boven de beslagvrije voet, maximaal het restant van de vordering; **vóór** verrekening van voorschotten, eigen bijdragen en andere netto-inhoudingen, die alleen worden ingehouden voor zover er na het beslag ruimte is (Rv 475a lid 2; BW 7:632 lid 2–3; stap R10). Betalen aan de werknemer in weerwil van het beslag kan niet tegen de beslaglegger worden ingeroepen (Rv 475h) |
| Nabetaling | Beslag op een nabetaling alleen voor zover het bij tijdige betaling zou hebben gegolden (Rv 475b lid 2) |
| Samenloop | Alleen aan de coördinerende deurwaarder betalen (Rv 478); meerdere beslagen worden niet zelf verdeeld |
| Vervallen beslagvrije voet | Na 12 maanden melding: "Vraag de deurwaarder om een nieuwe beslagvrije voet" |
| Wijziging loon | Melding "Informeer de deurwaarder" |
| Informatieverzoek vóór beslag | Rv 475g: de deurwaarder kan vooraf gegevens vragen; het product levert een overzicht met de gegevens uit 475g lid 2–3 |
| **Derdenverklaring na beslag** | **Binnen 2 weken** na de beslaglegging, gedagtekend en ondertekend, met de inhoud van Rv 476a lid 2 (a–f). Zonder verklaring kan de werkgever worden veroordeeld tot betaling van het hele beslagen bedrag (Rv 477a). Het product maakt de verklaring als PDF en meldt de termijn op dag 1, 10 en 14 (**P1**, zelfde pakket als de inhouding) |
| Belastingdienst (art. 19 Invorderingswet) | Zelfde registratie met soort `vordering_belastingdienst`; ook hier geldt de beslagvrije voet. De procedure van art. 19 is niet nagelezen → `ONBEKEND` tot SAL-075 de wettekst leest; de gebruiker voert het bedrag in |
| Loonstrook | Aparte regel "Loonbeslag" (HB26 h12) |
| Boeking | Credit 2209, betaling aan de deurwaarder via het betaalbestand |
| WML | Beslag wordt begrensd door de **beslagvrije voet** (Rv 475b, 475da), niet door de WML; SC-21 toetst beslag daarom niet aan de WML |

### 12.6 Ziekte en verzuim (P1)

**Privacy eerst (H9):** de registratie bevat **alleen** de velden die de AP-beleidsregels toestaan:

| Veld | Toegestaan |
|---|---|
| Eerste ziektedag, hersteldatum, percentage arbeidsongeschikt per periode | Ja (nodig voor loon en termijnen) |
| Telefoonnummer en (verpleeg)adres tijdens ziekte | Ja |
| Verwachte duur | Ja |
| Lopende afspraken en werkzaamheden | Ja |
| Valt onder een vangnetregeling ZW (ja/nee, niet welke) | Ja |
| Bedrijfsongeval ja/nee | Ja |
| Verkeersongeval met aansprakelijke derde ja/nee | Ja |
| Diagnose, aard, oorzaak, medicatie, vrij tekstveld | **Bestaat niet** |

**Loon tijdens ziekte:**
- **Wachtdagen** alleen als ze zijn **bedongen** (0, 1 of 2; max. 2, BW 7:629 lid 9); bij samentelling (minder dan
  4 weken tussen twee ziekteperiodes, ook met een aansluitend zwangerschapsverlof) gelden ze **niet opnieuw** (lid 10).
- Percentage jaar 1 en jaar 2 (min. 70%; jaar 1 min. WML; hogere cao-percentages als instelling).
- **Maximum dagloon voor uitkeringen** (Wfsv art. 17 lid 1, tweede volzin; **besluit SF-9**): parameter
  `max_dagloon_uitkering` met `geldig_van`: 01-01-2026 **€ 304,25** (1/261 van het onafgeronde maximumpremieloon
  € 79.409,25; REG26 toelichting, HOOG); 01-07-2026 € 309,91 (afgeleid uit de herziening 1,86% in MED-JUL26 en een
  secundaire bron, MIDDEL, `te-valideren`); 2027 `ONBEKEND` (verlaging voorgenomen). **Alleen** voor de
  ziekte-/aanvullingsberekening en de waarschuwing "loon boven maximumdagloon"; **nooit** voor de premieberekening
  (daarvoor het premie-dagbedrag € 305,41 uit CB26 tabel 11, §7.5).
- **Duur**: standaard 104 weken; **6 weken** bij een werknemer met de AOW-leeftijd (lid 2) en bij huishoudelijk
  personeel < 4 dagen; **langer** bij een loonsanctie (WIA art. 25 lid 9), een vrijwillige verlenging (WIA art. 24) of
  een te late WIA-aanvraag (lid 11). De einddatum is een veld met reden, standaard berekend.
- **Opschorten of weigeren** van loon (lid 3, 6) is een toestand met datum en de verplichte schriftelijke
  kennisgeving (lid 7) als document.
- **Vangnet Ziektewet**: de ZW-uitkering die via de werkgever loopt, vermindert het loon (lid 5) — pas met §12.12
  (P1). De **meldtermijn** verschilt per soort vangnet; om niet te registreren *welke* soort het is, kiest de
  gebruiker alleen de termijn: "melden binnen 4 dagen" of "melden binnen 6 weken" (ZW art. 38a; `TE VALIDEREN`).
- Component `ZIEKTE_KORTING` rekent het verschil tussen het normale loon en het doorbetaalde loon.

**Termijnmotor poortwachter** (meldingen, §15), **relatief aan ingevoerde data**: probleemanalyse binnen 6 weken na
de eerste ziektedag; plan van aanpak binnen 2 weken **na de datum van het oordeel van de bedrijfsarts** (ingevoerd;
standaard week 8 als die datum er nog niet is); ziekmelding UWV uiterlijk na 42 weken (ZW art. 38); eerstejaars-
evaluatie; week 89 bericht UWV aan werknemer (informatief); de **werknemer** vraagt uiterlijk in week 93 WIA aan —
melding "Help <naam> met de WIA-aanvraag en lever het re-integratieverslag" (WIA art. 64); einde loondoorbetaling
volgens de berekende einddatum. Termijnen mogen gemotiveerd afwijken (Regeling procesgang art. 5): elke melding kan
met reden worden verschoven. Alle termijnen zijn parameters met bron.

**Toegang:** verzuimgegevens alleen met het recht Salaris — Medewerkers. Bewaartermijn max. 2 jaar na einde
dienstverband; daarna worden de verzuimrecords **gewist** en blijft alleen de financiële looncomponent in de
verloningen bestaan (§18.4).

### 12.7 Pensioen (P0 minimaal, P1 volledig)

**P0:** een minimale pensioeninhouding zodat werkgevers met een (verplicht) pensioenfonds niet zonder inhouding
verlonen: per regeling premie werknemer % en werkgever % over `max(0, pensioengrondslag − franchise)`, met de
franchise en het maximum pensioengevend loon als invoer uit het reglement. Werknemersdeel als aftrekpost (kolom 7) voor
**LB/PH, werknemersverzekeringen én Zvw** (**besluit SF-8**), alleen als de gebruiker bij de regeling bevestigt "Deze
regeling voldoet aan de fiscale regels voor pensioen (Wet LB hoofdstuk IV)" (instelling "fiscaal zuivere
pensioenregeling", verplicht in te vullen); anders geen kolom 7. WML-uitzondering: inhouding van pensioenpremie (fonds
of verzekeraar/PPI) mag ook onder het WML (WML art. 13 lid 2, BW 7:631 lid 3). Geen pensioenaangifte. **Geen**
aftrekpost: nettopensioen (boven € 137.800, uit het nettoloon; werkgeversbijdragen daarin bruteren) en bijdragen aan
fondsen (HB26 §21.2.2).

> **Stand 23-11-2026 (SAL-026/SAL-074).** De P0-minimuminhouding is gebouwd: `pensioenregeling` en
> `pensioenregeling_versie` (migraties 080/081) worden via `crates/boekhoud-app/src/salaris_pensioen.rs`
> vastgelegd en aan een dienstverband gekoppeld (`ikv_versie.pensioenregeling_id`); de verloning leest de
> versie die op het einde van de periode geldt en de kern berekent `PENSIOEN_WN`/`PENSIOEN_WG`. Het scherm
> is kaart 4 *Pensioenregeling* onder *Salaris › Instellingen* (Stitch
> `salaris-pensioenregeling-01-licht`). Een versie met terugwerkende kracht in een al definitief verloonde
> periode wordt geweigerd, en een correctie mag de regeling van een dienstverband niet wijzigen. Nettopensioen
> wordt geweigerd; de pensioenaangifte/UPA en de Wtp-transitie blijven P1 (SAL-074).

**P1:**

- **Pensioenregeling** als object per werkgever met `geldig_van`: naam fonds/verzekeraar (relatie), grondslag
  (componenten met vlag), franchise (bedrag per jaar), maximum pensioengevend loon, premie werkgever %, premie
  werknemer %, eventuele vaste bedragen. Alle waarden voert de gebruiker in uit het reglement; het product kent geen
  fondsparameters (geen bron).
- **Werknemersdeel** is een aftrekpost voor alle heffingen (kolom 7) volgens **SF-8**, ook voor vrijwillige modules,
  PAWW en het werknemersdeel van ZW/WAZO/WW/WIA-overeenkomstige regelingen; het eerdere "`TE VALIDEREN` per
  regeling-soort" vervalt. Negatieve kolom-7-saldi (geen loon, wel bijdrage) zijn toegestaan, met de VCR-regels van
  SF-15.
- **Wtp**: de regeling wijzigt op een transitiedatum (uiterlijk 1-1-2028); dat is een nieuwe versie van de regeling
  met `geldig_van`. Het product rekent niets uit over de transitie zelf.
- **Pensioenaangifte**: overzicht per fonds per tijdvak (medewerkers, grondslag, premies) om over te nemen in het
  portaal van het fonds; UPA-koppeling niet (§2.4).
- **Verplicht bedrijfstakpensioenfonds**: het product beslist niet of een verplichtstelling geldt; vraag bij
  inrichting "Valt u onder een verplicht bedrijfstakpensioenfonds?" met uitleg en waarschuwing bij "weet ik niet".
- **Maximaal pensioengevend loon** € 137.800 (2026, CB26 tabel 12; bevriezing 2027–2032 voorgesteld in BP2027):
  parameter, alleen voor de waarschuwing "loon boven het maximum pensioengevend loon". De franchise van het fonds komt
  uit het reglement (CB26 noemt € 19.172 als fiscale minimumfranchise; dat is geen standaard voor een fonds).

### 12.8 Loonregeling (cao-light, P1)

Een loonregeling bundelt wat een cao of een eigen personeelsregeling vastlegt, **ingevuld door de gebruiker**:

| Onderdeel | Inhoud |
|---|---|
| Naam, cao-code (CBS-lijst) | Voor de aangifte |
| Loonschalen | Schaal × trede → bedrag per maand of per uur, met `geldig_van` (cao-verhogingen als nieuwe versie) |
| Periodieken | Datum (bijv. 1 januari of datum indiensttreding) en regel (+1 trede tot maximum) — P2 automatisch voorstel |
| Toeslagen | Overwerk %, ORT % per tijdvenster, ploegentoeslag — als componenten met percentage |
| Vakantiegeld % en moment, 13e maand % en moment | §12.3 |
| Bovenwettelijke vakantiedagen | §12.4 |
| Ziekte: wachtdagen, % jaar 1 en 2 | §12.6 |
| Pensioenregeling | §12.7 |
| Pro rata-methode | §7.10 |

**Waarschuwing bij inrichting:** "Wij leveren geen cao-tabellen. Controleer de bedragen in uw cao. Afspraken die
ongunstiger zijn dan een algemeen verbindend verklaarde cao gelden niet (Wet AVV art. 3). Bent u lid van een
werkgeversorganisatie die de cao heeft afgesloten, dan geldt de cao ook zonder algemeen verbindend verklaring."

**Onderscheidend (P3):** een cao-bibliotheek via de ondertekende feed met bron en reviewer (zoals de fiscale feed).
Vraagt een bron en een beheerder: **BESLUIT SB-8**.

### 12.9 DGA (P0)

| Functie | Regel |
|---|---|
| DGA-vlag per IKV | Schakelt de DGA-functies in |
| Verzekeringsplicht | Een DGA is vaak niet verzekerd voor de werknemersverzekeringen, maar **het product beslist dat niet**: de gebruiker kiest met uitleg (de gevallen van HB26 §18.1.1) en een verwijzing naar het UWV (beoordeling verzekeringsplicht). Zonder keuze: blokkerend (SC-07). De keuze bepaalt de codes (**SF-13**): **niet verzekerd → S7**: SrtIV 17, geen aard, geen invloed verzekeringsplicht, indicaties N/N/N (verplicht, GS27 1823–1825), Zvw **M**, geen contractindicaties; **wel verzekerd → S8**: SrtIV 13, aard 1 (verplicht, 1903), geen invloed verzekeringsplicht, J/J/J, Zvw **K**, contractindicaties verplicht, met de vraag waarom (document of UWV-beoordeling). Cao-code verplicht (geen cao → 9999) |
| Zvw | Een DGA die **niet** verzekerd is voor de werknemersverzekeringen: geen premies werknemersverzekeringen en **inhouding** van de bijdrage Zvw (4,85%), niet de werkgeversheffing (HB26 r. 13853–13855, §8.2.2). Het product zet dat standaard en controleert het (SC-37) |
| Toetsgrondslag | Loon LB/PH (kolom 14) **plus** individualiseerbaar eindheffingsloon, dus **inclusief** de bijtelling auto en na wettelijke vrijstellingen zoals pensioenpremie (HB26 §18.1, r. 13774–13777) |
| Individualiseerbaar eindheffingsloon (**SAL-EINDHEFFINGSLOON-1**) | Eindheffingsloon staat niet in de loonstaat (HB26 §4.6), dus legt de gebruiker per DGA-dienstverband per kalenderjaar het bedrag vast dat aan deze DGA is toe te rekenen (tabel `dga_eindheffingsloon`; bedrag ≥ 0 op hele centen; zonder vastlegging **nul**). Schrijfrecht *Salaris — Verloning*, auditregel zonder bedrag. Scherm: kaart *Gebruikelijk loon en DGA* op *Salaris › Verloning*, met hulptekst en een melding als het bedrag nul is. Het telt mee in de toets gebruikelijk loon (zonder ingevuld bedrag het vastgelegde), in het fictieve loon (verloning `extra`) en in de correctie daarvan; de verloning legt het gebruikte bedrag vast als invoerregel `EINDHEFFINGSLOON_INVOER`. Niet in maatstaf (b): de bron noemt het alleen voor het loon van de aanmerkelijkbelanghouder zelf |
| Gebruikelijk loon (D3) | Toets per jaar: verwacht loon (toetsgrondslag, prognose) ≥ **het hoogste** van (a) loon uit de meest vergelijkbare dienstbetrekking, (b) het hoogste loon van de andere werknemers bij de BV of verbonden lichamen, (c) het normbedrag van het jaar (2026: € 58.000, CB26). Een lager bedrag mag als de BV aannemelijk maakt dat de meest vergelijkbare dienstbetrekking lager is; **deeltijd** geeft niet automatisch een lager bedrag (HB26 §18.1, r. 13719–13740). (a) voert de gebruiker in met onderbouwing (document); (b) berekent het product uit het register; (c) uit parameters. Uitkomst: "voldoet" / "onder de norm: verschil € …" en een voorstel "verhoog het maandloon vanaf <maand> met € …" |
| **Fictief loon** (**besluit SF-19**) | Is het genoten loon lager dan het gebruikelijk loon, dan is het verschil **fictief loon**: loonheffingen berekenen, niet uitbetalen. Genietingsmoment: **31 december** of het einde van de dienstbetrekking in de loop van het jaar; loontijdvak = **jaar** (HB26 §5.1.7, r. 13744–13758). Het product maakt het fictieve loon na bevestiging als **eigen verloning van soort `extra`**; het aangiftetijdvak is het tijdvak waarin 31 december valt (maand december, of de 13e 4-wekenperiode, die altijd op 31 december eindigt) of waarin de einddatum valt, niet een betaaldatum (§6.6). Er wordt niets uitbetaald: het netto is negatief (de ingehouden heffing); SC-22 maakt hiervoor een uitzondering. **Heffing:** LB/PH; bij de niet-verzekerde DGA (SrtIV 17) **bijdrage Zvw (inhouding, M)** en geen premies werknemersverzekeringen; bij een verzekerde aanmerkelijkbelanghouder (SrtIV 13) ook premies werknemersverzekeringen en werkgeversheffing Zvw (K). **Wie draagt het:** de ingehouden heffingen (LB/PH, bijdrage Zvw) zijn van de DGA; premies WV en werkgeversheffing Zvw zijn altijd werkgeverslasten en worden **nooit** verhaald. Het product vraagt bij het maken (instelling §6.2): "Verhalen op de DGA via de rekening-courant (standaard) / later verhalen / niet verhalen". **Niet verhalen** → het bedrag is nettoloon en moet worden **gebruteerd** (HB26 §9.4); tot de bruteerfunctie bestaat (P1, SAL-079) blokkeert die keuze. **Later verhalen** → melding dat het rentevoordeel loon kan zijn (HB26 §23.3.8); geen berekening in v1. **Boeking (VOORSTEL, productkeuze, LAAG):** debet R/C DGA (2300), credit 2200/2210 voor de ingehouden heffingen; werkgeverslasten (indien van toepassing) debet 5010/5012, credit 2200/2210; het fictieve loon zelf niet als kosten of schuld. R/C DGA (2300) staat in `grootboekschema-salaris.csv`, zodat het inrichten van salaris de rekening aanmaakt (dezelfde rekening als in de MKB-uitbreiding, V207 taak 5c); zonder die rekening blokkeert het boeken met een Nederlandse melding. Vpb- en jaarrekeningbehandeling: `ONBEKEND`. **Grens € 5.000:** geen fictief loon als (a) de DGA in het jaar **geen** loon voor zijn werkzaamheden kreeg **en** (b) het gebruikelijk loon over **alle** werkzaamheden (niet per onderneming) niet hoger is dan € 5.000; is er wel loon betaald (ook < € 5.000), dan gelden de gewone regels. De toets "alle werkzaamheden" is een verklaring van de gebruiker (vinkje met datum, auditlog). Drempel als parameter met `geldig_van` (2026 € 5.000 HOOG; 2027 `ONBEKEND`). **Tests (SAL-080):** DGA zonder loon met gebruikelijk loon € 4.000 → geen fictief loon; DGA met € 1.000 loon en gebruikelijk loon € 58.000 → fictief loon € 57.000 op 31 december in de decemberaangifte, bijdrage Zvw ingehouden, boeking op R/C DGA; einddatum 30 juni → fictief loon in de aangifte over juni, bedrag pro rata `TE VALIDEREN` (HB26 noemt geen pro-rataregel). Partner en kinderen met aandelen: zelfde regeling (HB26) — P1 |
| Maandelijks of jaarlijks | DGA-loon kan per maand. Een DGA met een jaarloon krijgt in de maanden zonder uitbetaling een **nulaangifte** (zijn IKV loopt door), geen nihilaangifte (HB26 r. 11973–11985) |
| Aangifte vooraf | Alleen als er geen ander personeel is **en** de DGA's niet verzekerd zijn voor de werknemersverzekeringen (HB26 §13.2.2) → P2 "Aangifte voor het hele jaar vooraf" |
| R/C DGA | Netto loon kan in plaats van per bank via de rekening-courant DGA lopen (instelling); het inrichten van salaris maakt 2300 aan (dezelfde rekening als in de MKB-uitbreiding, V207 taak 5c) |
| Auto van de zaak DGA | Zelfde als werknemer (§12.10) |

### 12.10 Auto en fiets van de zaak (P1)

| Functie | Regel |
|---|---|
| Registratie | Kenteken, datum eerste toelating (DET), cataloguswaarde, brandstof (nul-emissie ja/nee, waterstof/zonnecel), eigen bijdrage per maand, periode ter beschikking, "geen privégebruik"-verklaring ja/nee met document |
| Bijtelling | Percentage per DET-jaar uit `auto-bijtelling.csv`: 22% (DET ≥ 2017), 25% (< 2017), 35% van de waarde in het economisch verkeer bij auto's **ouder dan 16 jaar** in 2026 (youngtimer, CB26; NB26 §10 met overgangsrecht voor auto's die in 2025 al youngtimer waren). Leeftijdsgrens 2027: NB26 zegt 25 jaar, het Belastingplan 2027 stelt 17 jaar (2027) en 20 jaar (2028) voor → `ONBEKEND` tot het Belastingplan 2027 is aangenomen; nul-emissie: korting tot de cap van het DET-jaar, 60 maanden vast |
| Per tijdvak | `bijtelling = cataloguswaarde × % / 12` (maand) als natura (kolom 4), min eigen bijdrage (die wordt netto ingehouden en vermindert de bijtelling, niet onder 0 per **kalenderjaar**, HB26 §23.3.7) |
| Geen privégebruik | Verklaring geen privégebruik van de Belastingdienst als document; dan geen bijtelling |
| Pseudo-eindheffing fossiele auto 2027 | **12% van de cataloguswaarde per jaar**; elke (gedeeltelijke) maand telt als 1/12 (€ 30.000 → € 3.600 per jaar); ouder dan 25 jaar: waarde in het economisch verkeer; geldt voor auto's die na 31-12-2026 **voor het eerst** ter beschikking worden gesteld, ook hybrides, en ook zonder bijtelling (woon-werkverkeer, ≤ 500 km privé); betalen uiterlijk met de 2e aangifte van het volgende jaar; collectieve rubriek `EhFossAutos` (NB26 r. 575–590; GS27 r. 2377–2384); overgangsrecht voor auto's die vóór 2027 ter beschikking zijn gesteld — einddatum tegenstrijdig (16-09-2030 vs. voorstel 31-12-2030) → parameter met status. P2 |
| Bestelauto | Eindheffing-forfait (CB26 tabel 12) — P2 |
| Fiets van de zaak | 7% van de consumentenadviesprijs per jaar; nihil als hij niet of incidenteel (≤ 10%) thuis wordt gestald (NB26 §3) |
| Koppeling met vaste activa | Een auto die als activum in de boekhouding staat, kan aan een medewerker worden toegewezen; kenteken en cataloguswaarde worden dan gedeeld |
| Btw | §10.5 |

### 12.11 Andere regelingen

| Regeling | Prioriteit | Kern |
|---|---|---|
| **LKV** (loonkostenvoordelen) | P2 | Doelgroepverklaring per soort (document, aangevraagd binnen 3 maanden) — **niet** meer voor de doelgroep banenafspraak (2026, A.7); soort, start; verloonde uren per jaar; aanvraag per IKV in de aangifte (uiterlijk de aangifte voor 1 mei volgend jaar); voorlopige berekening van de Belastingdienst invoeren; boeking als vordering. Bedragen per uur en maximum uit `lkv.csv` |
| **30%-regeling** (expatregeling) | P2 | Beschikking (document), ingangsdatum, einddatum (max. 5 jaar), salarisnorm-toets, maximum (WNT-norm), 27% vanaf 2027 met overgangsrecht. Vergoeding als WKR-gerichte vrijstelling |
| **Jonggehandicaptenkorting** | P1 | §7.3 R9 |
| **Herleidingsregels** (gedeeltelijke heffingsplicht, buitenlandse woonplaats binnen de landenkring) | P1 | RV h7–9; alleen de situaties die de gebruiker kiest; buiten landenkring niet ondersteund |
| **Groene tabel** (loon uit vroegere dienstbetrekking, bijv. aanvulling op uitkering) | P1 | Tabelkleur per component/IKV. De **samenvoegbepaling 2027** geldt alleen voor de uitkeringen uit de NB27-lijst (WAO, WAZ, Wajong, IVA, WGA, ZW na einde dienstverband, Wamil, BNO, WTV, Toeslagenwet): twee IKV's, geen arbeidskorting over het uitkeringsdeel. **Niet** voor Wazo en ZW uit het lopende dienstverband (**SF-18**, §12.12) |
| **Voorschotten en leningen aan medewerkers** | P1 | Netto voorschot, terugbetaling via netto inhouding; lening met rente is een WKR/loonvraag → `ONBEKEND`, alleen renteloos voorschot in v1 |
| **Loontransparantie** | P3 | Voor alle werkgevers: **informatie op verzoek** binnen 2 maanden (eigen loonniveau en gemiddelde per categorie naar geslacht, art. 10b) en een jaarlijkse kennisgeving van dat recht. Velden geslacht (met de waarde X naast man/vrouw), functiecategorie, fte. Het loonkloofrapport (art. 10c) geldt pas vanaf 100 werknemers en valt buiten de doelgroep. **Pas bouwen na inwerkingtreding** van wetsvoorstel 36.949 en de AMvB (inhoud `ONBEKEND`). Geen veld voor vorig salaris van sollicitanten |
| **Nettoloonafspraak (bruteren)** en **netto-naar-bruto-calculator** | P1 | **Besluit SF-15:** component "nettoloonafspraak" (netto per tijdvak). De kern lost het bruto op met de **eigen** bruto-netto-berekening (alle componenten, pensioen, natura, Zvw-variant van de IKV) door iteratie (HB26 §9.4; bisectie mag) tot netto = afgesproken netto op de cent. Is er door sprongen in tabel en afronding geen exacte oplossing: het **kleinste bruto met netto ≥ afgesproken netto** en de melding "Netto wijkt € x af door afronding" (LAAG); maximaal aantal iteraties met een foutmelding, nooit een stille uitkomst. Golden test: HB26 r. 10469–10480 (netto € 400 per week, witte weektabel, kolom 3 → bruto € 411,77 in 4 stappen). Bruteren van bijzondere beloningen en van eindheffing: `ONBEKEND`; tot onderzoek alleen via dezelfde iteratie over de volledige verloning. Ook in de indienstwizard en de scenario's |
| **Negatief loon** (terugbetaling door de werknemer) | P1 | **Besluit SF-15:** drie paden als keuze bij een terugvordering (§8.6 B); SV-premies mogen negatief, Zvw-grondslag cumulatief nooit < 0, cumulatief ingehouden LB/PH per IKV per jaar ≥ 0 (SC-52). Eigen bijdrage aan natura is nooit negatief loon. Tot P1: blokkerend (SC-22) |
| **Eerstedagsmelding** | P3 | Alleen als opgelegd; anders niet |
| **Concernregeling WKR** | P3 | Meerdere administraties |
| **Uitbetaling aan erfgenamen, lijfrente-afkoop** | Niet | §2.4 |

### 12.12 UWV-uitkeringen via de werkgever en de samenvoegbepaling 2027 (P1)

Kleine werkgevers krijgen regelmatig een Wazo-uitkering (zwangerschaps- en bevallingsverlof) of een
Ziektewet-vangnetuitkering die zij aan de werknemer doorbetalen. **P0 blokkeert dit** (§2.4). P1 bouwt het:

**Besluit SF-18.** De eerdere regel "twee IKV's voor alle uitkeringen" was te ruim (bevinding MEDIUM).

| Onderdeel | Regel | Bron |
|---|---|---|
| Rubrieken | Aparte rubrieken voor de AWf-uitkering (**laag**) en de Aof-uitkering (**hoog**) over het uitkeringsdeel; de aanvulling in "Verstrekte aanvulling op uitkering werknemersverzekering" en in het reguliere loon (AWf volgens contract) | HB26 §7.2 Let op 4–5, §7.5 Let op 3, §9.6.2 vb. 2 |
| **Wazo** (zwangerschaps- en bevallingsverlof) via werkgeversbetaling | **Valt niet** onder de gewijzigde samenvoegbepaling: **witte tabel** over loon + aanvulling + uitkering samen, **met** arbeidskorting; productkeuze **één IKV** met de code van het loon (meestal 15) (aparte IKV met SrtIV 31 mag ook). Code incidentele inkomstenvermindering K en O niet gebruiken bij Wazo-verlof (HB26 §29.7) | NB27-lijst; HB26 §9.3.2, §29.12 code 31; Stcrt. 2026, 25913 voetnoot 4 (MIDDEL) |
| **ZW via de werkgever**, ontstaan in het lopende dienstverband | Idem als Wazo (wit, één IKV, rubrieken uitkering) | HB26 §9.3.2; GS27 r. 422–424 |
| **Samenvoegbepaling vanaf 2027** (WAO/WIA (IVA, WGA), Wajong, WAZ, ZW na einde dienstverband, Toeslagenwet via de werkgever, samen met loon) | **Twee IKV's:** IKV1 loon (SrtIV 15, wit, arbeidskorting alleen hier); IKV2 uitkering (SrtIV 32, 37, 36, 38, 39, 40, 31 of 46 naar soort; groen). Rekenmethode NB27 stap 1–3: inhouding = groene tabel over het totaal − witte arbeidskorting over het loondeel; inhouding verdelen volgens de instelling (§6.2, standaard evenredig), cumulatief nooit negatief per IKV; verrekende arbeidskorting alleen in IKV1. Geen overgangsrecht; melding aan de werknemer bij de eerste verloning in 2027 (nettoverschil kan groot zijn). Test: NB27-voorbeeld WGA € 2.000 + loon € 1.000 met de 2027-tabellen | Stcrt. 2026, 25913; NB27 r. 25–203 |
| **WW** via de werkgever samen met loon | `ONBEKEND` of de NB27-methode geldt: **blokkeren** ("neem contact op met een adviseur") tot het HB27 er is | SF-18 punt 4 |
| Instantiebetaling | Niet in P1: blokkeren met uitleg | SF-18 punt 5 |
| Vakantiebijslag | Ook over de uitkering (WML art. 15 lid 1) | WML |
| Verrekening met loon | De uitkering vermindert het loon dat de werkgever verschuldigd is (BW 7:629 lid 5) | BW 7 |

---

## 13. Documenten en uitvoer

Alle documenten gebruiken **één opmaakbron** en de Chromium-print (§0.4, `apps/web/src/app/route.ts` met
afdrukroutes): `#/salaris/loonstrook/<id>/afdruk`, enz. De desktop opent het printvenster; de gebruiker slaat op als
PDF (bestaand patroon, `apps/desktop/src-tauri/src/verkoop.rs:3–8`).

### 13.1 Loonstrook (P0)

**13.1.1 Verplichte inhoud** (BW 7:626 lid 1–2; HB26 h12):

| Inhoud | Bron |
|---|---|
| Naam werkgever en werknemer | 7:626 lid 2 |
| Tijdvak waarover betaald wordt | 7:626 lid 2 |
| Bedrag van het loon en de **gespecificeerde** bestanddelen | 7:626 lid 1 |
| **Gespecificeerde** inhoudingen (LB/PH, Zvw-inhouding, pensioen, beslag, eigen bijdrage, …) | 7:626 lid 1; HB26 h12 |
| Het **minimumuurloon** dat voor de werknemer geldt (leeftijd) | 7:626 lid 1 |
| Overeengekomen arbeidsduur | 7:626 lid 2 |
| Of het een schriftelijk contract voor onbepaalde tijd is | 7:626 lid 2 |
| Of het een oproepovereenkomst is | 7:626 lid 2 |

**13.1.2 Aanvullend (productkeuze):** BSN (gemaskeerd: alleen laatste 4 cijfers, VOORSTEL — HB26 h12 noemt het niet
verplicht; `TE VALIDEREN`), personeelsnummer, functie, bankrekening (gemaskeerd), cumulatieven dit jaar,
reservering vakantiegeld, toegepaste tabel en loonheffingskorting ja/nee, verrekende arbeidskorting, uren (gewerkt,
verlof, ziek), werkgeverslasten (optioneel, standaard uit). **Saldo vakantiedagen** pas vanaf P1 (verlofmodule);
in P0 staat het veld niet op de loonstrook.

**Indeling:** de loonstrook krijgt een **referentieontwerp uit Google Stitch** (besluit operator **STITCH-1**,
20-10-2026; vervangt "Claude Design" als standaard; werkwijze in `STITCH_POLICY.md`: prompt in `design/prompts/`,
verdict in `design/REVIEW.md`, budget in `VOORTGANG.md` §4.7): een ontwerp met voorbeeldregels (koptekst, bruto,
inhoudingen, netto, vergoedingen, cumulatieven, uitleg; varianten voor correctie- en extra-loonstrook) **vóór** SAL-050
begint (SAL-059). Stitch levert een ontwerp, geen productcode. De bouwagent ontwerpt de indeling niet zelf. Ontbreekt
de omgevingsvariabele `STITCH_API_KEY`, dan stopt het ontwerpwerk en wordt dat gemeld; er wordt geen layout verzonnen
(`CLAUDE.md` Chapter 4, G4).

**13.1.3 Uitleg (D2):** onderaan of als bijlage: "Wat is er anders dan vorige maand?" met de verschillen uit het
rekenpad, in gewone taal, deterministisch gegenereerd volgens §17.4a (vaste oorzakenlijst en tekstsjablonen).

**13.1.4 Wanneer:** bij elke betaling; mag worden overgeslagen als niets is veranderd (7:626 lid 1), maar het
product maakt hem altijd (eenvoudiger, en de werknemer verwacht hem).

**13.1.5 Elektronisch:** alleen na **uitdrukkelijke instemming** (7:626 lid 4), vastgelegd met datum; de werknemer
moet hem kunnen opslaan en later inzien, ook na uitdienst (7:626 lid 3). **Verspreiding per e-mail (besluit SB-9):**
er komt een eigen e-mailkanaal. Dat vraagt een **eigen ontwerp** (SAL-063): verzendroute (eigen SMTP van de gebruiker
of een dienst; geen bedrijfsgegevens naar de centrale backend, §0.4), afzender, onderwerp en tekst, de loonstrook als
**PDF met wachtwoord** (een sterk wachtwoord dat de app maakt en dat de werkgever buiten de e-mail aan de werknemer
geeft; besluit EK-B2, vervangt "afgesproken met de werknemer"; uitwerking in
`docs/EMAIL-KANAAL-FUNCTIONEEL-ONTWERP.md` §10.3), bevestiging vóór verzenden (I7),
logboek per verzending, foutafhandeling, en alleen bij vastgelegde instemming. Het kanaal is dan ook bruikbaar voor
facturen en herinneringen. Prioriteit P1. Tot dan (P0): **"Alle loonstroken afdrukken"** als één
afdrukroute met alle loonstroken van de verloning (paginascheiding per medewerker), zodat de gebruiker maar **één**
printdialoog ziet; per loonstrook een registratie **"verstrekt op <datum>"** die de gebruiker zet. Bij verzending per e-mail (P1) zet de
status `aanvaard` (aangenomen door de mailserver) deze registratie met de herkomst "per e-mail — aangenomen door uw
mailserver; aflevering niet bevestigd"; `onzeker` zet niets en "Kwam niet aan" trekt haar in
(`docs/EMAIL-KANAAL-FUNCTIONEEL-ONTWERP.md` §9.4). Losse PDF-bestanden
per medewerker zonder dialoog vragen rechtstreeks PDF maken uit de WebView (`PrintToPdf`), dat nu niet is gebouwd
omdat `unsafe` verboden is (`apps/desktop/src-tauri/src/verkoop.rs:3–8`). **Besluit SB-19b:** dit wordt toch
onderzocht (SAL-065, P1), omdat de e-mail een bijlage vraagt; één opmaakbron blijft;
dan ook bestandsnamen zonder BSN of naam (`<jaar>-<periode>_<personeelsnummer>.pdf`). Een PDF met wachtwoord hoort
bij hetzelfde besluit.

**13.1.6 Moment (best practice):** loonstroken pas vrijgeven **na** de aangifte, zodat de digitale verzekeringsbericht
(UWV) aansluit (HB26 h12, aanbeveling). Het product toont dit als advies, niet als blokkade.

### 13.2 Jaaropgaaf (P0)

Verplichte velden (HB26 §15.3): naam werkgever en werknemer, BSN, loon LB/PH (kol 14), ingehouden LB/PH (kol 15),
verrekende arbeidskorting (kol 18), ingehouden bijdrage Zvw (kol 16), werkgeversheffing Zvw, totaal premies
werknemersverzekeringen (zonder verhaalde WGA). Afgeleid uit de cumulatieven. **Termijn:** "na afloop van het jaar";
een vaste wettelijke datum is niet gevonden (`ONBEKEND`); het product meldt vanaf januari en adviseert "vóór 1
maart" **niet** als wettelijke eis. Opmaak volgens het model jaaropgaaf (ODB27).

*Gebouwd (20-11-2026, besluit MP-13):* `crates/boekhoud-app/src/salaris_jaaropgaaf.rs` stelt de jaaropgaaf per
dienstverband op uit de opgeslagen resultaatregels van de geldende vastgestelde verloningen van het aangiftejaar (kolom 14,
15 en 16, `ARBEIDSKORTING`, `WERKGEVERSHEFFING_ZVW`), alleen na afloop van het jaar en zonder openstaande verloning, als
afdrukbare HTML met het volledige BSN. *Totaal premies werknemersverzekeringen (zonder verhaalde WGA)* is `ONBEKEND`: de
opgeslagen `PREMIES_WV` is de werkgeverslast en een verhaalde WGA-premie kent het datamodel niet.

*Bijgewerkt (20-11-2026, besluiten JAAROPGAAF-S1, -Q2 en -P2):* de verplichte gegevens zijn letterlijk nagelopen tegen het
Handboek Loonheffingen 2026, versie maart 2026, §15.3 (blz. 258,
https://download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t61fd.pdf) en het Model jaaropgaaf
vanaf 2022 (https://download.belastingdienst.nl/belastingdienst/docs/jaaropgaaf_lh0121z3pl.pdf): het zijn precies de negen
gegevens hierboven. Loonheffingskorting (met ingangsdatum), de periode van het dienstverband en het adres van de werknemer
staan niet in §15.3 en niet op het model en worden daarom niet als verplicht toegevoegd. Een ontbrekend verplicht gegeven
krijgt geen plaatshouder meer (de regel *Niet beschikbaar* is vervallen): het staat niet op het document en wordt bovenaan in
een waarschuwing genoemd. Of zo'n jaaropgaaf naar het medewerkerportaal gaat, is een keuze per administratie
(`medewerkerportaal_instelling.jaaropgaaf_onvolledig`, SQLite-migratie 420): standaard *overslaan* (niet publiceren,
medewerker met reden overgeslagen), of *waarschuwen* (publiceren met de waarschuwing). Omdat de premies
werknemersverzekeringen `ONBEKEND` zijn, is elke jaaropgaaf nu onvolledig en wordt zij met de standaardkeuze niet
gepubliceerd. De opmaak volgt het model ODB27 nog niet letterlijk.

### 13.3 Loonstaat (P0)

Per IKV per jaar, kolommen volgens het **model loonstaat** (ODB27): 1 tijdvak, 2 nummer IKV, 3 loon in geld, 4 loon
anders dan in geld, 5 fooien en uitkeringen uit fondsen, 7 aftrekposten voor alle heffingen, 8 loon SV, 12 loon Zvw,
14 loon LB/PH, 15 ingehouden LB/PH, 16 ingehouden Zvw, 17 uitbetaald, 18 verrekende arbeidskorting; plus de
persoonsgegevens en de indicatoren loonheffingskorting / jonggehandicaptenkorting / alleenstaande-ouderenkorting met
ingangsdatum. Afgeleid, nooit handmatig bewerkt. Export CSV en PDF. **Afwijken van het model vraagt toestemming** van
de Belastingdienst (HB26 §3.2.1): het product houdt zich aan het model.

### 13.4 Overige rapporten

| Rapport | Inhoud | Prioriteit |
|---|---|---|
| Loonjournaal | Per verloning per IKV alle componenten en totalen; aansluiting op de journaalpost | P0 |
| Verzamelloonstaat | Totalen per kolom per tijdvak over alle IKV's; aansluiting op de aangifte | P0 |
| Aangifteoverzicht | Per tijdvak: aangifte, correcties, betaald, open | P0 |
| Betaaloverzicht | Per verloning: netto per medewerker, afdracht, beslag, pensioen | P0 |
| Reserveringen | Vakantiegeld, vakantiedagen, 13e maand per medewerker en totaal; aansluiting op de balans | P1 |
| WKR-overzicht | §12.2 | P1 |
| Loonkosten per medewerker / afdeling / project | Bruto, werkgeverslasten, totaal | P1 |
| Verzuimoverzicht | Verzuimpercentage, frequentie (zonder diagnose) | P2 |
| Personeelsoverzicht | Wie, sinds wanneer, contract, uren (zonder BSN) | P0 |
| Jaarwerk-checklist | §15.3 | P1 |
| Loonkloofrapport | §12.11 | P3 |

---

## 14. Controles vóór en na de verloning

Controles staan als data in `data/loon/controles.csv` (D9) met: `code`, `omschrijving`, `ernst`
(`blokkerend` \| `waarschuwing` \| `info`), `moment` (`berekenen` \| `definitief` \| `aangifte` \| `betalen` \|
`jaarwerk`), `bron`, `prioriteit`, **`gebruikerstekst`** en **`herstelactie`**. De logica zit in de kern; de CSV is
de catalogus en de UI-tekst.

**Gebruikerstekst** volgt UI-UX §6 (wat is er mis, wat betekent het, wat doet u nu) en is voor elke blokkerende
controle door de regisseur geschreven vóór SAL-060 (SAL-059). Voorbeeld voor SC-09:

| Veld | Tekst |
|---|---|
| gebruikerstekst | "Voor <naam> staat loonheffingskorting aan, maar er is geen ondertekende opgave van gegevens. Zonder die opgave mag u geen loonheffingskorting toepassen; de werknemer betaalt dan meer belasting." |
| herstelactie | knop "Opgave toevoegen" (naar het tabblad Documenten) of "Loonheffingskorting uitzetten" |

| Code | Controle | Ernst | Moment | Bron | Prio |
|---|---|---|---|---|---|
| SC-01 | Parameters voor het jaar van het genietingsmoment aanwezig en niet ingetrokken | blokkerend | berekenen | §7.9 | P0 |
| SC-02 | Publicatiestatus en verificatie van de parameters staan definitief maken toe (tabel §7.9) | blokkerend | definitief | §7.9 | P0 |
| SC-03 | Loonheffingennummer aanwezig en geldig (elfproef, formaat) | blokkerend | **aangifte** | GS27 0014.1, 0313 | P0 |
| SC-04 | Sectorcode ingevuld en ondersteund | blokkerend | definitief (nodig voor Whk); niet-ondersteunde sector al bij inrichting | §2.4, §11.0 | P0 |
| SC-05 | Whk-percentage voor het jaar: beschikking ingevuld; zo niet en kleine werkgever: sectorpremie met melding "Beschikking nog niet ontvangen"; anders blokkerend | blokkerend / info | definitief | CB26; HB26 §7.6.7 | P0 |
| SC-06 | BSN aanwezig en elfproef geldig | waarschuwing (anoniementarief) | berekenen | HB26 §2.3.1 | P0 |
| SC-07 | Verzekeringsindicaties en Zvw-code ingevuld | blokkerend | berekenen | GS27 | P0 |
| SC-08 | ID-kopie aanwezig; datum vastgesteld ≤ datum aanvang | waarschuwing (anoniementarief) | berekenen | Wet LB art. 28 lid 1f | P0 |
| SC-09 | Loonheffingskorting = ja zonder ondertekende opgaaf gegevens | blokkerend | berekenen | HB26 §24.1 | P0 |
| SC-10 | Loonheffingskorting bij meer dan één IKV van dezelfde persoon bij deze werkgever | waarschuwing | berekenen | HB26 | P0 |
| SC-11 | AWf laag zonder contractdocument | info (wordt automatisch hoog) | berekenen | HB26 §7.2 | P0 |
| SC-12 | Contract bepaalde tijd is verlopen, medewerker wordt nog verloond | waarschuwing | berekenen | — | P0 |
| SC-13 | Vreemdeling zonder geldige verblijfs- of tewerkstellingsvergunning (afschrift) | waarschuwing (anoniementarief) | berekenen | HB26 §2.6; Wet LB art. 29 | P0 |
| SC-14 | Situatie of uitkering via de werkgever die nog niet wordt ondersteund (§2.4) | blokkerend | berekenen | §2.4 | P0 |
| SC-20 | WML-toets met ingevoerde uren | blokkerend | definitief | WML; §7.8 | P0 |
| SC-20a | WML-toets zonder weekrooster (bovengrens weekuren × 53 / 12) of bij in/uit dienst in de loop van de maand (`ONBEKEND`, behoudend) — met rooster rekent de toets jaaruren / 12 (SF-11) | waarschuwing | definitief | §7.8; SF-11 | P0 |
| SC-21 | Inhoudingen brengen het loon onder het WML, **behalve** soorten `pensioen`, `voorschot_schriftelijk` en `wettelijk`; beslag wordt hier niet getoetst | blokkerend | definitief | WML art. 13; BW 7:632 | P0 |
| SC-22 | Netto negatief (negatief loon pas P1, SF-15); **niet** bij de verloning met fictief loon van een DGA (§12.9) | blokkerend | definitief | HB26 §4.9 | P0 |
| SC-23 | Netto wijkt > 20% af van vorige maand (drempel instelbaar) | waarschuwing | definitief | best practice | P0 |
| SC-24 | Bruto wijkt > 20% af zonder mutatie | waarschuwing | definitief | best practice | P0 |
| SC-25 | Medewerker in dienst maar geen loon in het tijdvak (wordt een nulregel in de aangifte) | info | definitief | HB26 §13.2.3 | P0 |
| SC-26 | Medewerker uit dienst maar wel loon (na einddatum) | waarschuwing | definitief | — | P0 |
| SC-27 | Verloonde uren naderen de AWf-herziening (stappen §7.7) | waarschuwing | definitief | HB26 §7.2 | P1 |
| SC-28 | Jonger dan 21 bij aanvang van het aangiftetijdvak met ≤ 52/48 uur over alle IKV's in dat aangiftetijdvak: AWf laag automatisch (SF-10) | info | berekenen | HB26 §7.2; GS27 2201 | P0 |
| SC-29 | AOW-leeftijd bereikt dit tijdvak: tabelkolom en premievrijstelling vanaf de 1e van de maand; indicaties WW en WAO 'N' vanaf de exacte datum (SF-10); loondoorbetaling bij ziekte 6 weken. **P0 (VOORSTEL):** blokkerend tot de nieuwe IKV vanaf de AOW-datum is aangemaakt (§6.4) | blokkerend (P0) / info | berekenen | HB26 §9.3.1, §18.21; GS27 1314/1315; BW 7:629 lid 2 | P0 |
| SC-30 | Vakantiegeldreservering negatief | blokkerend | definitief | — | P0 |
| SC-31 | Wettelijke vakantiedagen vervallen binnen 3 maanden (P1) | info | definitief | BW 7:640a | P1 |
| SC-32 | Beslag zonder geldige beslagvrije voet (> 12 mnd) (P1) | waarschuwing | definitief | Rv 475d | P1 |
| SC-33 | Gebruikelijk loon DGA onder norm (prognose) | waarschuwing | definitief | HB26 §18.1 | P0 |
| SC-34 | Auto zonder cataloguswaarde of DET (P1) | blokkerend | berekenen | HB26 h23 | P1 |
| SC-35 | Medewerker zonder IBAN | waarschuwing | betalen | — | P0 |
| SC-36 | Betaaldatum in het verleden of na de afgesproken uiterste betaaldag (risico wettelijke verhoging) | waarschuwing | betalen | BW 7:623, 7:625 | P0 |
| SC-37 | DGA niet verzekerd maar Zvw-code ≠ inhouding | blokkerend | berekenen | HB26 §8.2.2 | P0 |
| SC-38 | Open verzuim op de einddatum van een dienstverband (ziekmelding open op de einddatum, zonder geldige bevestiging van de UWV-melding, §11.4a) | blokkerend (tot de melding is bevestigd) | definitief | ZW art. 38 lid 2 | P0 |
| SC-39 | Beginstanden ontbreken voor een IKV die dit jaar al loon had bij een vorige verwerker | waarschuwing | berekenen | §11.6 | P0 |
| SC-40 | Grootboekmapping volledig en rekeningen actief | blokkerend | definitief | §10.2 | P0 |
| SC-41 | Aansluiting aangifte ↔ grootboek (na de aangifteboeking) | blokkerend | aangifte | §9.3, §9.8 | P0 |
| SC-42 | Alle GS-validatie- en consistentieregels van het jaar | blokkerend | aangifte | GS27 §2.6 | P0 |
| SC-43 | Meer dan 10 IKV's bij kanaal A (portaal) | blokkerend | aangifte | HB26 §13.2.1 | P0 |
| SC-44 | Aangifte na de uiterste datum | waarschuwing | aangifte | ODB tijdvakken | P0 |
| SC-45 | Een eerder aangiftetijdvak **vanaf het eerste aangiftetijdvak** (§6.2) is niet aangegeven | blokkerend | aangifte | GS27 0076/0077 | P0 |
| SC-46 | Grootboekperiode van de boekingsdatum gesloten: keuze voor de eerste open periode met de tekst "De loonkosten komen nu in <periode> in plaats van in de periode waarin gewerkt is" en een auditregel (SF-21 punt 5) | blokkerend | definitief | grootboekregel; BW 2:362 lid 5 | P0 |
| SC-47 | Betalingskenmerk uit het portaal wijkt af van het berekende | blokkerend | betalen | §9.7 | P0 |
| SC-48 | Er is al een actieve betaalopdracht voor deze verloning en soort | blokkerend | betalen | §10.3 | P0 |
| SC-49 | Uitvoeringsdatum afdracht eerste tijdvak vóór 1 februari | waarschuwing | betalen | HB26 §13.2.2 | P0 |
| SC-50 | Saldo netto lonen te betalen ≠ 0 na afletteren | waarschuwing | jaarwerk / maand | §10.4 | P0 |
| SC-51 | Cumulatief loon jaar ≠ som aangiften jaar | blokkerend | jaarwerk | best practice | P0 |
| SC-52 | Cumulatief ingehouden LB/PH van een IKV in het jaar wordt negatief, of de cumulatieve Zvw-grondslag wordt negatief | blokkerend | definitief | HB26 §11.2.10, §6.3; SF-15 | P0 |
| SC-53 | Verdeling van de VCR-aanwas over de IKV's niet automatisch mogelijk (Σ loon SV ≤ 0 bij aanwas ≠ 0, of een IKV met negatief loon SV): "Verdeling over dienstverbanden niet automatisch mogelijk" | blokkerend | berekenen | SF-1 (LAAG) | P0 |
| SC-54 | Thuiswerkvrijstelling en reis naar een vaste plaats op dezelfde dag (gebouwd per periode als **waarschuwing**: thuiswerk- plus reisdagen boven de werkdagen in dienst, besluit LOONVERG-2; de blokkade per kalenderdag is niet gebouwd) | blokkerend (per dag) · waarschuwing (per periode) | berekenen | HB26 r. 19004–19015; SF-7 | P1 |
| SC-55 | Losse correctie over een verjaard jaar (na 31 maart van het zesde jaar) | blokkerend | aangifte | GS27 §2.4.2; SF-16 | P1 |
| SC-56 | IKV met SrtIV 62: indicaties afwijkend van de verzekeringsstatus op de betaaldatum (overschreven door de gebruiker) | waarschuwing | aangifte | SF-17b | P1 |
| SC-57 | Meer dan 13 betalingen met tijdvakloon in een kalenderjaar (4-wekenverloning): extra loonheffingskorting | info | berekenen | HB26 r. 9768–9774; SF-14 (MIDDEL) | P1 |
| SC-58 | Contractindicatie gewijzigd midden in een aangiftetijdvak: de AWf-premie wijzigt pas vanaf het volgende aangiftetijdvak | info | berekenen | HB26 §29.5; SF-10 | P0 |
| SC-59 | Nabetaling over tijdvakken zonder eerder tijdvakloon met de tabel bijzondere beloningen: niet toegestaan, tijdvaktabel × aantal tijdvakken verplicht | blokkerend | berekenen | HB26 r. 9753–9766; SF-12 | P0 |

Een waarschuwing kan worden **geaccepteerd** met een reden (auditregel); een blokkerende controle niet.

---

## 15. Meldingen en salariskalender

### 15.1 Categorie *Salaris* in het meldingscentrum

| Melding | Ernst (M-niveau) | Wanneer | Prio |
|---|---|---|---|
| "Verloning <maand> staat klaar om te berekenen" | Actie | 5 werkdagen vóór de gebruikelijke betaaldatum (instelling) | P0 |
| "Loonaangifte <tijdvak> moet uiterlijk <datum> binnen zijn" | Actie → Blokkerend op de dag zelf | 10 dagen vooraf | P0 |
| "Betaal € … loonheffingen vóór <datum>" | Actie | Na verzenden, tot afgeletterd | P0 |
| "Tabellen voor <jaar> ontbreken — installeer de update" | Aandacht vanaf 1 november, Blokkerend vanaf 1 december | §7.9 | P0 |
| "Nieuwe versie van de tabellen <jaar> beschikbaar; <n> verloningen geraakt" | Aandacht | Na update | P0 |
| "Contract van <naam> eindigt op <datum>; aanzeggen vóór <datum>" | Actie | §11.3 | P1 |
| "<naam> is 6 weken ziek: probleemanalyse bedrijfsarts" e.v. (relatief aan ingevoerde data) | Actie | §12.6 | P1 |
| "Derdenverklaring loonbeslag <naam> uiterlijk <datum>" | Actie → Blokkerend op dag 14 | §12.5 (P1) | P1 |
| "<naam> is ziek uit dienst: meld dit vandaag bij het UWV" | Blokkerend | §11.4 | P0 |
| "Schriftelijke opgave (art. 7:655 BW) voor <naam> uiterlijk <datum>" | Actie | §11.1 (P1) | P1 |
| "Losse correctie <jaar> binnen 8 weken na ontdekking" | Actie | §9.6 (P1) | P1 |
| "Corrigeer vóór 1 april om belastingrente te voorkomen" (correctie over het vorige jaar, SF-16) | Aandacht | Januari–maart, bij een open correctie over het vorige jaar | P1 |
| "Zijn er beloningen over <jaar> die pas volgend jaar worden betaald? Boek een reservering." (SF-21) | Aandacht | Jaarafsluiting | P1 |
| "Vanaf 2027 geen arbeidskorting meer over uitkeringen via de werkgever: informeer <naam>" (SF-18) | Actie | Eerste verloning in 2027 met een uitkering uit de NB27-lijst | P1 |
| "<naam> werkt niet meer 'in de regel' thuis of op de vaste plaats: herreken de vaste vergoeding" en jaareinde-controle 128-dagenregel (SF-7) | Aandacht | Na meer dan 2 aaneengesloten maanden; december | P1 |
| "Regel eHerkenning of DigiD voor de loonaangifte" | Actie | Eerste verloning zonder vinkje (§11.0) | P0 |
| "Gebruikelijk loon <jaar>: fictief loon verwerken in de december-verloning" | Actie | November (§12.9) | P0 |
| "Proefverloning <periode> wordt over 14 dagen verwijderd" | Info | §8.5 | P0 |
| "Ziekmelding UWV voor <naam> uiterlijk <datum> (week 42)" | Blokkerend | Week 40 | P1 |
| "Wettelijke vakantiedagen van <naam> vervallen op 1 juli, tenzij … — informeer <naam> schriftelijk" | Aandacht | §12.4 (P1) | P1 |
| "Vakantiegeld uitbetalen in juni" | Actie | Mei | P0 |
| "WKR-eindheffing <jaar> uiterlijk in de aangifte over februari" | Actie | Januari | P0 |
| "Jaaropgaven <jaar> maken" | Actie | Januari | P0 |
| "Beslagvrije voet van <naam> verloopt" | Aandacht | §12.5 | P1 |
| "Aangiftetijdvak wijzigen? Formulier vóór 14 december" | Info | November | P1 |
| "Whk-beschikking <jaar> invoeren" | Actie | November–januari (de beschikking komt in november) | P0 |
| "Doelgroepverklaring LKV aanvragen binnen 3 maanden" (niet bij doelgroep banenafspraak) | Actie | Bij indiensttreding met een mogelijk LKV | P2 |

**Namen in meldingen** alleen voor gebruikers met salarisrecht; anderen zien de melding niet.

### 15.2 Salariskalender

Een kalenderweergave (P1) met per maand: verloning, aangifte- en betaaldatum (uit `tijdvakken-<jaar>.csv`),
vakantiegeld, jaarwerk, contractdata, verzuimtermijnen. Bij 4-wekenverloning toont de kalender **loonperiode én
aangifteperiode** naast elkaar (ISO-weken; periode 1 begint altijd op 1 januari en periode 13 eindigt op 31 december;
de 53e week, SF-14). Exporteerbaar als iCal (P2).

### 15.3 Jaarwerk (checklist, P1)

Volgorde in december en januari, als begeleide stappen:

1. Tabellen nieuw jaar geïnstalleerd (SC-01).
2. Whk-beschikking en Aof-klasse nieuw jaar ingevuld.
3. Minimumloon per 1 januari en jeugdstaffel (2027: nieuwe staffel) gecontroleerd — automatisch.
4. Cao-/regelingverhogingen per 1 januari ingevoerd.
5. "Wat verandert er per 1 januari" (D8) per medewerker bekeken.
6. December-verloning definitief en aangegeven.
7. Cumulatieven jaar = som aangiften (SC-51).
8. WKR afrekenen (aangifte januari of februari).
9. Jaaropgaven gemaakt en verstrekt.
10. Reserveringen per 31-12 aangesloten op de balans (P1).
11. Vakantiedagen: verval per 1 juli gemeld.
12. AWf-herziening over het jaar gecontroleerd (30%-regel).
13. LKV-aanvragen vóór 1 mei (P2).
14. Pensioen jaaropgave fonds (fondsspecifiek, overzicht).

---

## 16. AI in de salarisadministratie

**Grenzen (onverkort):** I5 (AI noemt nooit een bedrag), I6 (AI boekt nooit), I7 (AI verstuurt niets), A1–A7 uit
`ai/AGENTEN.md`. Alles werkt zonder AI. **Cloudmodel (besluit SB-11):** salarisgegevens mogen naar een cloudmodel
**alleen met toestemming**, en dan zo:
- **Zeer duidelijke uitleg vóór de toestemming**: welke gegevens per functie worden meegestuurd (lonen, componenten,
  verschillen), naar welke aanbieder en welk land, wat de aanbieder ermee mag (`ai/modellen.md`), en dat lokaal of
  geen AI ook kan.
- **Toestemming per functie** (AI-1 … AI-6), niet één schakelaar voor alles; standaard uit.
- **Altijd te wijzigen** in Salaris → Instellingen, met de datum van de laatste toestemming; intrekken werkt direct.
- **Nooit mee:** BSN, ID-documenten, verblijfsdocumenten, verzuim en adressen. Namen worden vervangen door een
  personeelsnummer vóór verzending (pseudonimiseren).
- Vóór elke verzending de bestaande regel uit FD §15.6: tonen wat er wordt meegestuurd.

| # | Functie | Door | Wat de AI doet | Wat de AI níét doet | Prioriteit |
|---|---|---|---|---|---|
| AI-1 | Uitleg loonstrook in gewone taal | 🧠 lokaal | Herformuleert het deterministische rekenpad (§7.11) voor de werknemer of werkgever | Bedragen noemen die niet in het rekenpad staan; elk bedrag in de tekst MOET letterlijk in het rekenpad staan (zelfde regel als OCR, §0.4) | P2 |
| AI-2 | Afwijkingen signaleren | ⚙️ + 🧠 | ⚙️ vindt afwijkingen (SC-23/24); 🧠 vat ze samen ("Jan heeft dit jaar 40% meer overuren dan vorig jaar") | Oordelen of iets fout is | P2 |
| AI-3 | Vraag over de eigen regeling | 🧠 lokaal | Beantwoordt vragen uit de loonregeling en het personeelshandboek dat de gebruiker uploadt, met bronvermelding | Juridisch of fiscaal advies; antwoorden zonder bron in de eigen documenten | P3 |
| AI-4 | Declaratie uitlezen | 🔍 + 🧠 | Bon scannen (bestaand) → voorstel WKR-soort | Bedragen verzinnen (OCR-regel geldt) | P2 |
| AI-5 | Kolommapping bij overstap | 🧠 | Stelt koppeling kolom → veld voor bij CSV-import (zoals de migratie-agent) | Beginstanden invullen | P2 |
| AI-6 | Categorie WKR voor inkoopregel | 🧠 | Voorstel uit omschrijving | Boeken zonder akkoord | P2 |

Prompts komen in `ai/prompts/` volgens D7 (prompt + JSON-schema + afkeurgronden + worked example) met een evalset in
`ai/evals/`. Een nieuwe agent "Salarisassistent" in `ai/AGENTEN.md` (alleen lezen) is P2.

---

## 17. Schermen en gebruikerservaring

Sluit aan op `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` (linkerzijbalk, contextzijbalk, statusbalk) en
`docs/TOEGANKELIJKHEID.md` (WCAG 2.1 AA). Layout en ontwerp: **Google Stitch** (besluit operator STITCH-1, 20-10-2026;
`CLAUDE.md` Chapter 4; `STITCH_POLICY.md`), vóór de bouw (taak SAL-059); de geaccepteerde ontwerpen worden verwerkt in
`ui-ux/UI-UX-ONTWERPSPECIFICATIE.md`. Dit hoofdstuk geeft de functionele inhoud. (Een eerdere versie noemde "Claude
Design"; dat is sinds STITCH-1 niet meer de standaard.)

### 17.1 Navigatie

Nieuwe groep **"Salaris"** in de zijbalk tussen *Bank & Geld* en *Rapporten* (VOORSTEL), alleen zichtbaar met een
salarisrecht (`apps/web/src/app/Frame.tsx` `navItems`; rechtenvlag in `packages/contracts`).

| Menu-item | Route (voorstel) | Inhoud |
|---|---|---|
| Overzicht | `#/salaris` | Kaarten: volgende verloning, aangifte, betalen, acties, kalender |
| Medewerkers | `#/salaris/medewerkers` | Lijst, zoeken, filter (in dienst / uit dienst), wizard "Medewerker toevoegen" |
| Verloningen | `#/salaris/verloningen` | Lijst per tijdvak met status; "Nieuwe verloning" |
| Loonaangiften | `#/salaris/aangiften` | Per tijdvak status, bedrag, uiterste datum, aansluiting |
| Verlof en verzuim | `#/salaris/verlof` | P1 |
| Rapporten | `#/salaris/rapporten` | §13.4 |
| Instellingen | `#/salaris/instellingen` | Werkgever, loonregelingen, componenten, grootboekmapping, pensioen |

### 17.2 Overzicht (startscherm salaris)

Bovenaan de **maandafsluitkaart** (D11) met de twee sporen uit §8.1 naast elkaar ("Verlonen en uitbetalen" met de
loondatum; "Aangifte en afdracht" met de uiterste datum), elk met de huidige stap en de primaire actie ("Verloning
maart berekenen", "Aangifte februari opbouwen"). Daaronder kaarten: openstaande acties, aansluiting (§9.8),
kalender.

**Lege toestand** bij een nieuwe werkgever: eerst de **geschiktheidscheck** (§2.2), dan "Nog geen
salarisadministratie. Begin met uw werkgeversgegevens." met knop en de checklist uit §11.0 (aanmelding als
werkgever, loonheffingennummer, eHerkenning of DigiD, sector- en Whk-brief, bankrekening). Ontbrekende brieven
blokkeren het eerste loon **niet**, zolang de sector (uit de aanmelding) is ingevuld (§11.0).

### 17.3 Medewerkerdossier

Tabbladen: Persoon · Dienstverband (IKV's, contracten) · Loon (componenten met geldigheid) · Fiscaal · Verlof (P1) ·
Verzuim (P1) · Documenten · Historie (auditlog van wijzigingen) · Loonstroken. BSN en IBAN gemaskeerd met een knop
"Tonen" die een auditregel schrijft: wie, welk veld en welke medewerker, **nooit de waarde** (besluit DG-B44,
08-11-2026). De GS-codes staan op het tabblad Fiscaal onder **Uitgebreid**.

**Gebouwd in het personeelsregister (08-11-2026, review-opvolging van `VOORTGANG.md` §4.122).** De lijst
*Salaris › Medewerkers* krijgt van de desktop alleen wat zij toont: nummer, naam, dienstverbanden en IBAN en e-mail
**gemaskeerd in de desktop** (`NL•• •••• •••• ••43 00`, `j•••@v•••.nl`); geboortedatum, adres, postcode, woonplaats,
woonland, tenaamstelling en BSN gaan niet mee (dataminimalisatie). *Tonen* haalt één veld van één medewerker op met het
commando `toon_medewerkerveld`, langs dezelfde rechten (`salaris_bevoegd`) en verse code (SB-5) als de lijst, met de
auditregel van DG-B44 (entiteit `medewerker`, bewerking `veld_getoond`, de veldnaam in de reden); zonder auditregel komt
de waarde niet terug. De lijst draagt het einde van de verse code mee (`stapOmhoogTot`, `null` als er geen verse code
geldt); het scherm noemt dat tijdstip alleen als er een verse code geldt, en haalt de gegevens (ook getoonde waarden)
weg op dat tijdstip en bij elk slot (vergrendelen, afschermen, of een commando dat de desktop op slot weigert). Het
openen van het scherm telt mee in de app-gebruiksstatistiek als `salaris_medewerkers`, zonder gegevens (DG-B45).

**Melding bij vaak tonen (besluit DG-B50, 08-11-2026; gebouwd 08-11-2026).** Toont dezelfde gebruiker in dezelfde
administratie binnen 10 minuten 20 keer een IBAN of e-mailadres (*Tonen*), dan krijgt de **eigenaar** van de
administratie één melding in het meldingscentrum (`beveiliging.medewerkerveld_vaak_getoond`, ernst *Aandacht*): wie
(gebruikersnummer), hoe vaak en in welke administratie, **nooit** de getoonde waarden of de medewerker. Er is geen
blokkade. De telling leest de auditregels `veld_getoond` van DG-B44 (dus ook na een herstart); het venster is de laatste
10 minuten tot en met de laatste *Tonen* (een regel van precies 10 minuten geleden telt niet). Per gebruiker komt er
hoogstens één melding per 10 minuten; dat legt de auditregel `veld_getoond_gemeld` vast. Mislukt de controle, dan komt
de waarde toch terug (zij is al geaudit) en staat de fout in het log. Code: `Praktijk::meld_vaak_getoond`
(`crates/boekhoud-app/src/personeel.rs`, `TONEN_DREMPEL`, `TONEN_VENSTER_MINUTEN`); tests in
`tests_personeel_vaak_getoond.rs` (19 keer geen melding, 20 keer één, 40 keer binnen het venster nog steeds één, de
grens van precies 10 minuten, een tweede melding pas na het venster, over een herstart heen).

### 17.4 Verloning

- **Statussen:** de gebruiker ziet vier toestanden (Concept, Klaar voor akkoord, Definitief, Betaald; §6.6), met
  tekst en icoon, niet alleen kleur.
- **Mutatiescherm:** tabel medewerkers × mutatiesoorten, knop **"Kopieer vorige maand"** (D10), sneltoetsen;
  plakken uit spreadsheet en import CSV (P1).
- **Resultaatscherm:** tabel per medewerker (bruto, LB/PH, netto, werkgeverslasten, verschil met vorige maand),
  regel uitklappen tot de loonstrook, per bedrag **"Waarom dit bedrag?"** (§17.4a). Scherm én loonstrook: **P0**.
- **Controles:** lijst gegroepeerd op ernst; blokkerend bovenaan; per controle de gebruikerstekst en de
  herstelactie uit `controles.csv` (§14); waarschuwing accepteren met reden.
- **Akkoord en definitief:** §8.2, §8.4.
- **Na definitief:** spoor 1 gaat door met "Betaalbestand maken" en "Loonstroken afdrukken"; spoor 2 ("Aangifte
  opbouwen") staat op de maandafsluitkaart met zijn eigen datum.

### 17.4a "Waarom dit bedrag?" en "Wat is er anders?" (P0)

De uitleg is **deterministisch**: een vaste lijst oorzaken, elk met een i18n-sjabloon. Geen AI nodig.

**Oorzaken van een verschil met de vorige periode** (in deze volgorde getoond; drempel: elk verschil ≥ € 1,00 per
regel wordt uitgelegd, kleinere verschillen samen als "afronding"):

| Code | Oorzaak | Sjabloon (nl) |
|---|---|---|
| V-UREN | Ander aantal uren | "U werkte {uren_nu} uur, vorige maand {uren_vorig} uur." |
| V-TARIEF | Nieuw salaris of uurloon | "Uw salaris is per {datum} {oud} → {nieuw}." |
| V-COMPONENT | Component erbij of eraf | "Deze maand {erbij_of_eraf}: {component} ({bedrag})." |
| V-BB | Bijzondere beloning (vakantiegeld, bonus) | "Over {component} wordt een ander percentage ingehouden ({percentage}) dan over uw maandloon; dit hangt af van uw loon in {jaar_vorig}." |
| V-TABEL | Nieuwe tabellen (jaarwissel, nieuwe versie) | "Sinds {datum} gelden nieuwe belastingtabellen." |
| V-KORTING | Loonheffingskorting aan/uit of afgebouwd | "De heffingskorting is {aan_uit}; daardoor wordt er {meer_minder} ingehouden." |
| V-LEEFTIJD | AOW-leeftijd of WML-leeftijd | "U hebt de leeftijd van {leeftijd} bereikt; daardoor {gevolg}." |
| V-VCR | Maximum premieloon bereikt | "U hebt het maximum bereikt waarover premies worden betaald; daarom betaalt uw werkgever deze maand minder premie." |
| V-AWF | AWf laag ↔ hoog | (alleen werkgeversweergave) "De WW-premie is {laag_hoog} omdat {reden}." |
| V-CORRECTIE | Correctie of nabetaling | "Er is een {correctie_nabetaling} over {periode} verwerkt: {bedrag}." |
| V-AFRONDING | Kleine verschillen | "Kleine verschillen door afronding: {bedrag}." |

**Uitwerking in de bouw (17-11-2026, `crates/boekhoud-app/src/salaris_loonstrook.rs`).** Vergeleken wordt met de vorige
geldende vastgestelde verloning van hetzelfde dienstverband in hetzelfde aangiftejaar (bij een correctie: de vervangen
verloning; een verloning met fictief loon alleen met een eerdere van die soort). Aanvullende vaste sjablonen:
V-COMPONENT bij een gewijzigd bedrag "{component}: vorige maand {oud}, deze maand {nieuw}." (niet voor `SALARIS` als
V-TARIEF al geldt en niet voor `UURLOON` als V-UREN al geldt); **V-GEEN** "Geen vorige loonstrook om mee te
vergelijken." (eerste periode van het jaar of nieuwe medewerker); **V-GELIJK** "Er is niets veranderd ten opzichte van
de vorige loonstrook.". V-TABEL geldt ook bij een andere code loonbelastingtabel in de loongegevens; V-KORTING en
V-TARIEF komen uit de loongegevens die op de laatste dag van elke periode golden; V-CORRECTIE noemt het verschil in
netto. **Gebouwd 18-11-2026**, alleen uit opgeslagen uitkomsten van de kern: **V-LEEFTIJD** voor de AOW-leeftijd (de
AOW-datum van besluit SALARIS-APP-3 valt na het einde van de vorige en uiterlijk op het einde van deze periode, en de
kern legde vorige periode wel en nu geen AWf-premieplicht vast; gevolg: "worden over uw loon geen premies
werknemersverzekeringen meer berekend"); **V-VCR** (deze periode is de aanwas van de AWf-grondslag lager dan kolom 8 en
de vorige niet, en de werkgeverspremies werknemersverzekeringen dalen); **V-AWF** (andere AWf-klasse; reden uit de
contractindicaties van de loongegevens, zijn die gelijk gebleven dan zegt de tekst dat) staat alleen in de
werkgeversweergave en dus niet op de loonstrook of in het medewerkerportaal. **Niet gebouwd:** **V-BB** (het toegepaste
percentage van de tabel bijzondere beloningen wordt door de kern berekend maar niet opgeslagen of teruggegeven; alleen
de inhouding), V-LEEFTIJD voor de **WML-leeftijd** (de minimumloontoets staat niet in de opgeslagen resultaten). Een
werkgeversweergave van de uitleg bestaat nog niet.

**"Waarom dit bedrag?"** per regel toont: de grondslag, de tabel of het percentage, de bron (document en versie) en,
voor de loonheffing, in gewone taal: "Uw maandloon van € {tvl} komt overeen met een jaarloon van € {L}. Daarover is
de belasting € {X1} per jaar. Daar gaan uw heffingskortingen af (€ {kortingen}). Per maand is dat € {x}." De
technische stappen (Lv, Lmax, afrondingen) staan onder "Details voor de boekhouder".

**Uitgewerkt voorbeeld (alleen illustratie, géén testverwachting — H11):** maandloon € 3.000, vorige maand € 2.900:
"Uw salaris is per 1 maart € 2.900 → € 3.000. Daardoor is uw bruto € 100 hoger en uw netto € {verschil} hoger. Over
de extra € 100 wordt meer belasting ingehouden dan gemiddeld, omdat de heffingskorting met uw loon afneemt." De
bedragen tussen accolades komen uit het rekenpad.

### 17.5 Loonaangifte

Per tijdvak: status (§9.5a: concept, klaar, verzonden, ontvangen, vervangen), kanaal, bedrag, uiterste datum,
**aansluiting** (§9.8). Invulhulp (kanaal A) als stap-voor-stap met kopieerknoppen per veld, standaard alleen
afwijkingen; na indienen "Ontvangstbevestiging en betalingskenmerk invoeren".

### 17.6 Verplichte toestanden (FD §17.4, UI-UX §9)

Elke salarispagina heeft ontworpen toestanden voor: leeg, laden, fout, geen recht, archief (alleen lezen), offline
(alles werkt behalve kanaal C), synchroniseren / verouderde gegevens (pas na CS-1; tot dan n.v.t.), geen AI-model
(uitleg werkt zonder AI; alleen AI-1 ontbreekt), **parameters ontbreken** (blokkerend met uitleg en update-link),
**voorlopige tabellen** (gele band "Voorlopige tabellen 2027 — u kunt berekenen maar niet definitief maken"),
**parameters nog niet gecontroleerd** (§7.9, SB-16).

### 17.6a "Hoe wij rekenen" (P0)

Een pagina onder Salaris → Instellingen die zegt: tegen welke officiële tabellen de kern is getoetst (jaar, versie,
aantal rijen, datum), of de aangifteberichten door de ValidatieTestService zijn gehaald (ja / nee / niet uitgevoerd,
met datum), welke situaties niet worden ondersteund (§2.4), en dat fiscale keuzes "beoordeeld op onderzoek" zijn
(`CLAUDE.md` §6.1 punt 6). Verder in gewone taal: dat de kern rekent volgens de Rekenvoorschriften van het jaar met de
voorgeschreven afrondingen en dat de uitkomst per versie over het volledige bereik gelijk is aan de officiële tabellen
(SB-2b, SF-20); dat alleen **loon-in** wordt ondersteund en geen loon-over (SF-10); welke keuzes het product maakte waar
de bron een keuze liet (rekenkundig afronden, methode 2 bij dagtijdvakken, standaard tabel bijzondere beloningen bij
nabetaling; SF-1, SF-2, SF-12). Er komen geen aparte voorwaarden over aansprakelijkheid (besluit SB-15).

### 17.7 Medewerkersportaal

Eigen loonstroken, jaaropgaven, verlofsaldo en voorstellen van de medewerker (adres, IBAN, verlof). Vraagt cloudidentiteit (CS-1). Sinds besluit MP-9 (14-11-2026) wordt het portaal gebouwd en is het niet langer P3; in productie pas samen met de cloud-API. Uitgewerkt in [`MEDEWERKERPORTAAL-FO.md`](MEDEWERKERPORTAAL-FO.md) (`ONTWERP`, 14-11-2026).

### 17.8 Taal en begrippen

Gebruikerstermen (I10): "loonstrook" (niet "salarisstrook"), "loonaangifte", "loonheffingen", "werkgeverslasten",
"netto uit te betalen", "vakantiegeld", "verloning". Afkortingen (WKR, AWf, Zvw, IKV) altijd met een tooltip
die de volledige naam geeft. "IKV" wordt in de UI "dienstverband" genoemd, behalve in de aangifte-invulhulp.

---

## 18. Privacy, beveiliging en bewaartermijnen

### 18.1 Grondslag en doel

Verwerking van persoonsgegevens van medewerkers gebeurt op grond van een wettelijke plicht (loonheffingen,
arbeidsrecht) en de arbeidsovereenkomst. Het product verwerkt **alleen** wat daarvoor nodig is (§6.3: geen vrije
tekst, geen geslacht in P0, geen nationaliteit tenzij nodig).

### 18.2 Versleuteling en toegang

- De database is al versleuteld (SQLCipher). **Daarbovenop (besluit SB-12): altijd** veldversleuteling van BSN,
  ID-kopieën en verblijfsdocumenten met een aparte sleutel per administratie, zodat ze niet in leesbare vorm in een
  export, een sync-snapshot of een CSV terechtkomen zonder bewuste stap. Het sleutelbeheer (waar de sleutel staat,
  hoe hij in de back-up meegaat, herstel) is een ontwerpstap met een beveiligingsreview in SAL-010/SAL-014; het
  gebruikt alleen bestaande cryptobibliotheken in de workspace (AES-256-GCM via `ring`, zoals de back-ups). Gevolg
  voor de volledige export (`uitvoer.rs` exporteert elke tabel generiek): de export ontsleutelt die velden **na een
  extra bevestiging** (anders zou de export onbruikbaar zijn, I11). Dit gedrag hoort bij SAL-012.
- BSN nooit in logs, foutmeldingen, meldingsteksten, bestandsnamen of de journaalpost.
- Elke weergave van een volledig BSN of een ID-kopie schrijft een auditregel (wie, wanneer).

### 18.3 Rechten

§5. Salarisgegevens zijn alleen zichtbaar met het salarisrecht. Totalen in het grootboek zijn zichtbaar voor wie het
grootboek mag zien (zonder namen).

### 18.4 Bewaartermijnen (motor)

| Gegeven | Termijn | Start | Na de termijn | Bron |
|---|---|---|---|---|
| Loonadministratie (verloningen, loonstaten, aangiften, journaalposten) | 7 jaar | Einde boekjaar | Blijft (boekhouding, I4); geen automatische verwijdering | HB26 §3.5.2; AWR art. 52 |
| ID-kopie, opgaaf gegevens (ook vervangen exemplaren), beschikkingen en verklaringen | 5 kalenderjaren | Einde van het jaar van uitdienst | **Voorstel tot verwijderen** aan de eigenaar; na bevestiging het document vernietigen, auditregel "document verwijderd wegens bewaartermijn" (zonder inhoud) | HB26 §3.5.2 |
| Verzuimregistratie | Max. 2 jaar (5 jaar bij eigenrisicodrager ZW, parameter) | Einde dienstverband | Voorstel tot verwijderen; na bevestiging worden **alle** verzuimrecords gewist. De financiële gevolgen staan al in de definitieve verloningen (component `ZIEKTE_KORTING`) en blijven daar 7 jaar; het rekenpad bevat geen verzuimvelden, alleen bedragen en dagen | AP-beleidsregels §6.1 |
| Re-integratiedossier | Niet in het product | — | — | — |
| Afschrift verblijfs- of tewerkstellingsvergunning | 5 kalenderjaren | Einde van het jaar van uitdienst | Zoals ID-kopie | Wet LB art. 29; HB26 §3.5.2 |
| Proefverloningen | 90 dagen | Aanmaak | Verwijderd bij het openen na een melding 14 dagen vooraf (§8.5) | Productkeuze |
| Overige persoonsgegevens na 7 jaar | — | — | **Besluit SB-13 (P2):** **standaard** een voorstel tot pseudonimiseren (naam, adres, IBAN → personeelsnummer; BSN wissen) na 7 jaar, met bevestiging en een gedocumenteerde uitzondering bij een lopend geschil | AVG art. 5 lid 1e, art. 25 |

**Wat "verwijderen" wel en niet betekent (eerlijk, `CLAUDE.md` §3.11):**

| Plaats | Wat er gebeurt |
|---|---|
| De database | Het document of record wordt gewist; auditregel zonder inhoud |
| Gearchiveerde administratie | Archieftriggers blokkeren elke wijziging. **Uitzondering:** de verwijdering wegens bewaartermijn is de enige toegestane handeling op de documenttabel en de verzuimtabel in een archief, via een aparte, geauditeerde functie (trigger met uitzondering voor die tabel en die soort handeling; expert-review) |
| Back-ups en exports van vóór de verwijdering | **Bevatten het gegeven nog.** Het product kan oude back-ups niet wijzigen. Het toont daarom: "Oudere back-ups bevatten dit document nog. Ze worden opgeruimd volgens het bewaarbeleid van de back-upbestemming." met de datum waarop de laatste back-up met het gegeven vervalt (bewaarbeleid per bestemming bestaat al, besluit PERDEST). Een technische oplossing (versleuteling per document met een sleutel die niet in de back-up staat) is een open punt binnen SB-12 |
| Sync-snapshots | Pas relevant na CS-1; de verwijdering wordt als mutatie gesynchroniseerd, oude snapshots volgen het bewaarbeleid van het syncontwerp |

**Spanning met I4 en het onuitwisbare auditlog.** Boekingen en het auditlog worden nooit verwijderd. Daarom staan
persoonsgegevens **niet** in journaalposten en staan in het auditlog bij salaris alleen id's en veldnamen, geen
inhoud van ID-kopieën of verzuimvelden (VOORSTEL; `auditlog_veld` slaat oude/nieuwe waarde op — voor de velden BSN,
ID-document en verzuim wordt alleen "gewijzigd" vastgelegd, niet de waarde).

### 18.5 Rechten van betrokkenen

Inzage en kopie (AVG art. 15): export "Alle gegevens van deze medewerker" (PDF + CSV), P1. Correctie: via de
medewerker met `geldig_van`. Verwijdering: alleen binnen de wettelijke grenzen (§18.4).

### 18.6 Niets naar buiten

Salarisgegevens gaan **nooit** naar de centrale backend, ook niet geaggregeerd voor partnertriggers (§0.4,
"de backend krijgt geen bedrijfsgegevens"). De partnertriggers TR-17/18/19 (`docs/LARAVEL-BACKEND.md` §15.3)
mogen het register **lokaal** lezen (de app beoordeelt lokaal); dat is een aparte beslissing, buiten dit ontwerp.

### 18.7 DPIA

Of een DPIA verplicht is, hangt af van de lijst van de AP; die is in dit onderzoek niet gelezen (`ONBEKEND`, taak
SAL-006). Omdat het product BSN en gezondheidsgegevens verwerkt, levert het in **P1** een **verwerkingsbeschrijving**
voor het verwerkingsregister van de werkgever (AVG art. 30) en een **privacyverklaring voor medewerkers** als sjabloon
(AVG art. 13), met de gegevens, het doel, de grondslag en de termijnen uit dit hoofdstuk.

---

## 19. Niet-functionele eisen en teststrategie

### 19.1 Niet-functioneel

| Eis | Doel | Meten |
|---|---|---|
| Rekentijd | Verloning van 50 IKV's berekenen < 2 s op de referentie-pc (VOORSTEL) | Benchmark in de testsuite |
| Determinisme | Zelfde invoer + parameters → bitgelijke uitkomst en rekenpad | Property-test |
| Offline | Alles behalve kanaal C werkt zonder netwerk | E2E zonder netwerk |
| Precisie | Geen afrondingsverschil tussen loonstrook, loonstaat, aangifte en journaalpost anders dan het geboekte afrondingsverschil | Aansluittest |
| Toegankelijkheid | WCAG 2.1 AA | axe in Playwright |
| Taal | 100% Nederlands, i18n-sleutels | Bestaande i18n-test |

### 19.2 Testpiramide voor salaris

| Soort | Wat | Tool |
|---|---|---|
| Unit | Elke afrondingsfunctie, elke kortingsformule, VCR, WML, betalingskenmerk, elfproeven | `cargo test` |
| **Tabeltest (orakel), verplicht per (jaar, parameterversie) — besluit SB-2b / SF-20** | De kern MOET voor elke rij van de **officiële tabellen** (witte en groene tijdvaktabellen maand en 4 weken, alle leeftijdsgroepen, met en zonder korting; en de tabellen bijzondere beloningen voor de percentage-opzoeking) dezelfde inhouding en arbeidskorting geven over het **volledige** bereik: afwijking 0 tot en met Lmax/F, maximaal € 0,01 erboven (RV26 r. 713–716). Een verschil blokkeert de release van die parameterversie (geen release zonder deze test). Let op: de jaartabellen lopen vijf stappen Lv voorbij Lmax; de tijdvaktabellen stoppen bij Lmax/F (§13.6 BESLUITEN-FISCAAL). Bron: ODB `LH2026v09.zip` en, voor 2027, `LH2027v1.5.zip` (Prinsjesdag), als fixture (SAL-019) | `cargo test` met fixtures in `crates/boekhoud-loon/tests/fixtures/` |
| Property | `te betalen = kolom 17 + netto plus − netto min` en `kolom 17 = kolom 3 − 7 − 15 − 16` (§7.3 R11); premieloon cumulatief ≤ cum. maximum; ARK ≤ arkm3; X ≥ 0; journaalpost in balans; aangiftetotaal = som IKV's (afgerond) | `proptest` |
| Golden master | Vaste voorbeeldwerkgevers met een vast ID, **alleen P0-inhoud**: **GM-1** DGA alleen (niet verzekerd, Zvw-inhouding, maanden zonder loon → nulaangifte, fictief loon in december); **GM-2** drie medewerkers met maandloon, uurloon, vakantiegeld in juni, reiskosten, één uit dienst in september, één correctie; **GM-3** overstap per 1 april met beginstanden. P1-voorbeelden (ziekte, auto, beslag, pensioen volledig) krijgen eigen ID's (GM-11 e.v.) in P1. Over een heel jaar: loonstroken, loonstaten, aangiften (XML), journaalposten, jaaropgaven. **Verwachte waarden uit een onafhankelijke bron** (H11): handberekening van de regisseur in een reviewverslag, voorbeelden uit HB26, de officiële tabel, of de VTS-uitkomst. De bouwagent mag een snapshot niet zelf accepteren; zonder onafhankelijke bron is de status `ONBEKEND` | `insta` + reviewverslag |
| XSD | Elk gegenereerd aangiftebericht valideert tegen de XSD van het jaar (XSD als fixture gecommit) | **Aparte, benoemde controle** (`tools/`, `xmllint`), niet in `cargo test`. Ontbreekt `xmllint` (bijvoorbeeld op de Windows-ontwikkelomgeving), dan rapporteert de controle **NIET UITGEVOERD**, nooit "overgeslagen = geslaagd" |
| VTS | Handmatig: de golden-master-aangiften door de ValidatieTestService van de Belastingdienst; uitkomst in een reviewverslag | Handmatig, per jaarrelease |
| Negatief | Ontbrekende parameters, voorlopige versie, gesloten periode, WML-tekort, negatief netto, beslag boven netto, AWf zonder contract | `cargo test` + app-tests |
| Rechten | Elke salarisopdracht zonder recht → geweigerd + auditregel `geweigerd` (`docs/WERKVOORRAAD.md` §1) | app-tests |
| Migratie | Nieuwe tabellen in SQLite en MySQL, archieftriggers, export, aantallen-constanten | bestaande migratietests |
| UI | Vitest per scherm; Playwright: medewerker toevoegen → verloning → definitief → aangifte (invulhulp) → betaalbestand → loonstrook | Vitest, Playwright |

**Anti-vals-groen (Chapter 6):** de tabeltest MOET falen als je één afronding verandert (mutatietest: vervang
`naar_beneden` door `rekenkundig` bij X1 → test rood). De bouwagent toont dat in het reviewverslag.

### 19.3 Testorakel en bronbestanden

- **2026:** de officiële loonbelastingtabellen 2026 (maand, 4 weken; wit en groen; bijzondere beloningen), vastgesteld
  in SAL-019: ODB `LH2026v09.zip`, Nederland standaard, met SHA-256 in `crates/boekhoud-loon/tests/fixtures/manifest.csv`.
  Tests downloaden nooit (H12).
- **2027:** Prinsjesdagversie uit ODB27 (`lht_OSWO_prinsjesdagversie 2027.zip`); vervangen door de definitieve versie
  zodra gepubliceerd.
- Fixtures zijn **gegenereerd uit de officiële bestanden** met een script in `tools/` (Python of Node, buiten het
  product), nooit met de hand overgetypt.

---

## 20. Besluiten, open vragen en risico's

### 20.1 Besluiten van de operator (genomen 20-10-2026)

Uitkomst van de beslispagina (https://claude.ai/artifact/PLxhsZs286q9WBryfvWWAc) en de verduidelijkingen in de chat;
vastgelegd in `docs/BESLUITEN.md` §10. "Afwijkend" = anders dan de aanbeveling van de regisseur.

| Nr | Vraag | Besluit | Gevolg in dit ontwerp |
|---|---|---|---|
| **SB-1** | Salarisadministratie in scope? | **Ja**, gefaseerd (P0 eerst) | FD §1.2 en KOPPELINGEN §8 aangepast; taken vrijgegeven |
| **SB-2** | Officieel rekenvoorschrift boven I2? | **Ja, met voorbehoud:** eerst grondig uitzoeken, nog niet in de code | Voorbehoud opgeheven door **SB-2b** (zie hieronder) |
| **SB-3** | Nieuwe crate `boekhoud-loon` | **Ja**, na expert-review | §7.1 |
| **SB-4** | Rechten | **Afwijkend:** boekhouder standaard toegang; nieuwe rol Salarisadministratie; fijnmazig RBAC voor de hele software als eigen ontwerp (RBAC-1) | §5.1; SAL-010, SAL-012 |
| **SB-5** | Verse TOTP bij openen salaris | **Ja**, als 2FA aan staat, als instelling | §5.2 |
| **SB-6** | Pro rata | **Afwijkend:** werkdagen standaard, instelling | §7.10 |
| **SB-7** | Boekingsdatum journaalpost | **Laatste dag van de verloningsperiode, met voorbehoud:** nogmaals uitzoeken vóór de code | Voorbehoud opgeheven door **SB-7b** (zie hieronder) |
| **SB-8** | Tabellen los van de app | **Ja**, P1; tot dan releases in december en juni | §7.9; SAL-088 vrij |
| **SB-9** | Loonstroken per e-mail | **Afwijkend:** ja, met een eigen e-mailkanaal | §13.1.5; SAL-063, SAL-064 |
| **SB-10** | Digipoort | **Onderzoek P1, bouwen P2** | §9.5 |
| **SB-11** | Cloud-AI voor salaris | **Afwijkend:** toegestaan met toestemming, zeer duidelijke uitleg en altijd te wijzigen | §16 |
| **SB-12** | Extra veldversleuteling | **Afwijkend:** altijd | §18.2 |
| **SB-13** | Pseudonimiseren na 7 jaar | **Ja**, standaardvoorstel (P2) | §18.4 |
| **SB-14** | Rekeningen Bijlage B | **Ja**; de gebruiker kiest per soort boeking vrij een rekening, maakt eigen rekeningen en past naam en RGS-code aan; nummer en soort blijven vast | §6.2, §10.2, Bijlage B; SAL-005 vrij |
| **SB-15** | Voorwaarden aansprakelijkheid | **Afwijkend:** geen aparte voorwaarden | §17.6a |
| **SB-16** | Definitief met `te-valideren` parameters | **Afwijkend:** instelling; standaard toestaan met waarschuwing en label, keuze "eerst tweede controle" | §7.9 |
| **SB-17** | Salarisrekeningen afschermen | **Onderzoeken in P1**; tot dan de waarschuwing; meegenomen in RBAC-1 | §5.2a |
| **SB-18** | Vergrendeling bij cloudsync | **Ja**, waar mogelijk als instelling | §10.11 |
| **SB-19** | PDF rechtstreeks uit de app | Eerst "niet doen", daarna **vervangen door SB-19b: toch onderzoeken** (voor de e-mailbijlage) | §13.1.5; SAL-065 |
| **SB-2b** | Afronding na onderzoek SF-20 | **Optie C:** RV-formule met voorgeschreven afrondingen; officiële tabellen als verplicht testorakel; uitzondering op I2 (`docs/BESLUITEN.md` §10.1) | §7.2; SAL-020 vrij |
| **SB-7b** | Boekingsdatum na onderzoek SF-21 | **Laatste dag van de verloningsperiode** bevestigd | §6.6a, §10.2; SAL-040 vrij |
| **SB-20** | Besluiten op onderzoek SF-1…SF-19 | **Akkoord**, geen overrule | §20.2; verwerkt in dit ontwerp door SAL-007 |
| **SB-2c** | Toestemming om de uitzondering loonheffingen in `CLAUDE.md` §0.6 I2 te zetten | **Ja**; verwerkt op 20-10-2026 | §7.2, H2 |
| **STITCH-1** | Ontwerptool voor layout en design | **Google Stitch** is de standaard (vervangt Claude Design) | §13.1, §17, SAL-059 |
| **MVP-4** | Loonadministratie DGA in de MVP | **Ja**: de MVP wacht op de eerste salarisrelease (P0) | §21; `docs/onderzoek/SALARIS-P0-BOUWPLAN.md` |

### 20.2 Fiscale besluiten op onderzoek (naar `docs/BESLUITEN-FISCAAL.md`, taak SAL-006)

Onderzocht op 20-10-2026 en vastgelegd in [`docs/BESLUITEN-FISCAAL.md`](BESLUITEN-FISCAAL.md) §13. **Taak SAL-007
(20-10-2026) heeft dit ontwerp bijgewerkt naar alle besluiten**; de kolom "Verwerkt in" noemt waar. **Bij verschil
tussen dit ontwerp en een besluit daar geldt nog steeds het besluit.** Onderdelen met zekerheid `ONBEKEND` blijven
`ONBEKEND`; de rapportstatus van de bevindingen in §13.3 van BESLUITEN-FISCAAL blijft `REPORTED` tot gebouwd.

| Nr | Vraag | Stand (20-10-2026) | Verwerkt in (SAL-007) |
|---|---|---|---|
| [SF-1](BESLUITEN-FISCAAL.md#sf-1) | VCR per werknemer, tijdvakken, maximum laatste tijdvak | BESLOTEN op onderzoek: drie VCR-reeksen; geen ophoging naar € 79.409 in december (12 × € 6.617,41 = € 79.408,92) | §3.2, §6.8, §7.2, §7.3, §7.5, SC-53 |
| [SF-2](BESLUITEN-FISCAAL.md#sf-2) | Afronding premies | BESLOTEN op onderzoek: rekenkundig op 2 decimalen per fonds per IKV | §7.2, §7.5 |
| [SF-3](BESLUITEN-FISCAAL.md#sf-3) | Afronding inhouding bijzondere beloningen | BESLOTEN op onderzoek: één vermenigvuldiging met standaard + verrekeningspercentage, rekenkundig op centen | §7.6 |
| [SF-4](BESLUITEN-FISCAAL.md#sf-4) | Gemiddeld aantal werknemers (BW 2:382) | BESLOTEN op onderzoek: fte (instelling), tijdsgewogen per dag | §6.2, §10.6 |
| [SF-5](BESLUITEN-FISCAAL.md#sf-5) | Btw-correctie privégebruik auto | BESLOTEN op onderzoek: forfait in 1d van de laatste aangifte; btw-wijziging vraagt expert-review | §10.5 |
| [SF-6](BESLUITEN-FISCAAL.md#sf-6) | WML bij verjaardag of 1 juli in de periode | BESLOTEN op onderzoek (§7.8) | §7.8 (al eerder) |
| [SF-7](BESLUITEN-FISCAAL.md#sf-7) | Reiskosten en thuiswerken op dezelfde dag; vaste vergoeding | BESLOTEN op onderzoek | §12.1, SC-54, §15.1 |
| [SF-8](BESLUITEN-FISCAAL.md#sf-8) | Pensioenpremie werknemer als aftrekpost | BESLOTEN op onderzoek: aftrekpost voor LB/PH, SV én Zvw | §6.5, §7.3, §7.8, §12.7 |
| [SF-9](BESLUITEN-FISCAAL.md#sf-9) | Maximum (premie)dagloon | BESLOTEN op onderzoek (2026); 2027 `ONBEKEND` | §7.5, §7.9, §12.6, A.9 |
| [SF-10](BESLUITEN-FISCAAL.md#sf-10) | Peildata per regel (§6.6a), aangiftetijdvak | BESLOTEN op onderzoek, met vier correcties op §6.6a | §6.2, §6.4, §6.6, §6.6a, §7.3, §7.7, SC-28/29/58 |
| [SF-11](BESLUITEN-FISCAAL.md#sf-11) | Contracturen per week → uren per maand (WML) | BESLOTEN op onderzoek: jaaruren volgens rooster / 12 (§7.8) | §6.4, §7.8, §11.1, SC-20a |
| [SF-12](BESLUITEN-FISCAAL.md#sf-12) | Nabetalingen | BESLOTEN op onderzoek | §6.2, §7.5, §8.6, §8.7, SC-59 |
| [SF-13](BESLUITEN-FISCAAL.md#sf-13) | Situatie → GS-codes; codelijsten | BESLOTEN op onderzoek: beslistabel S1–S9, codelijsten T1–T6 | §6.4, §11.1, §11.4, §12.9 |
| [SF-14](BESLUITEN-FISCAAL.md#sf-14) | 4-wekenverloning en 53e week | BESLOTEN op onderzoek | §6.6, §7.5, §8.7, §9.2, §15.2, SC-57 |
| [SF-15](BESLUITEN-FISCAAL.md#sf-15) | Bruteren en negatief loon | BESLOTEN op onderzoek (bruteren bijzondere beloningen `ONBEKEND`) | §6.8, §7.2, §8.6, §12.11, SC-22, SC-52 |
| [SF-16](BESLUITEN-FISCAAL.md#sf-16) | Losse correctie vorig jaar | BESLOTEN op onderzoek | §3.1, §3.3, §8.6, §9.4, §9.6, SC-55, §15.1 |
| [SF-17](BESLUITEN-FISCAAL.md#sf-17) | Transitie- en aanzegvergoeding | BESLOTEN op onderzoek; indicaties 62-IKV in SF-17b en SF-17c (eigen 62-IKV voor termijnen na de einddatum): afgeleide standaard (zekerheid MIDDEL, `TE VALIDEREN`), te overschrijven, geen blokkade | §3.5, §6.4, §6.5, §9.2, §11.4, SC-56 |
| [SF-18](BESLUITEN-FISCAAL.md#sf-18) | UWV-uitkeringen en samenvoegbepaling 2027 | BESLOTEN op onderzoek (WW `ONBEKEND`) | §6.2, §12.11, §12.12, §15.1 |
| [SF-19](BESLUITEN-FISCAAL.md#sf-19) | Fictief loon DGA | BESLOTEN op onderzoek | §6.2, §10.2, §12.9 |
| [SF-20](BESLUITEN-FISCAAL.md#sf-20) | Afrondingen per stap en I2 (voorbehoud SB-2) | **BESLOTEN door de operator (SB-2b):** optie C — RV-formule met voorgeschreven afrondingen + officiële tabellen als verplicht testorakel; uitzondering op I2 besloten (`docs/BESLUITEN.md` §10.1) en in `CLAUDE.md` §0.6 verwerkt (SB-2c) | §7.2, §7.4, §9.3, §19.2, §17.6a |
| [SF-21](BESLUITEN-FISCAAL.md#sf-21) | Boekingsdatum journaalpost (voorbehoud SB-7) | **BESLOTEN door de operator (SB-7b):** laatste dag van de verloningsperiode (BW 2:362 lid 5) | §6.6a, §10.2, SC-46, §15.1 |

### 20.3 `ONBEKEND` (niet invullen)

- WML per 1-1-2027 (bedrag; de jeugdstaffel 2027 is wel bekend, Stb. 2026, 279).
- Premies werknemersverzekeringen 2027, maximum premieloon 2027, gebruikelijk loon 2027, LKV-bedragen 2027 (`data/loon/premies.csv` heeft alleen 2026; SAL-001b).
- Definitieve loonbelastingtabellen 2027 (alleen Prinsjesdagversie). De officiële tabellen 2026 zijn vastgesteld: ODB
  `LH2026v09.zip` (SHA-256 in `tools/loon/bronnen.json`).
- Youngtimer-leeftijd 2027 (NB26 vs. BP2027).
- Wettelijke termijn jaaropgaaf.
- Status jeugd-LIV (LIV is per 2025 afgeschaft).
- Eisen Digipoort-preproductie voor softwareleveranciers; verplichting Auditfile Salaris.
- Schermvolgorde Mijn Belastingdienst Zakelijk (invulhulp) — taak voor de operator (SAL-033x).
- Eigenrisicodragerschap ZW/WGA; pensioenaangifte-formaten.
- Ketenregeling-tussenpoos per 2028 (3 of 5 jaar).
- Inhoud AMvB loontransparantie en definitieve inwerkingtreding.
- DPIA-plicht voor deze verwerking.
- Code incidentele inkomstenvermindering bij Wazo-verlof (de overige Wazo-codes geeft HB26 §29.12, §7.2, §7.5; SF-18);
  procedure art. 19 Invorderingswet; memorie van toelichting volgorde vakantiedagen.
- Peildatum van de leeftijd voor het minimumjeugdloon (SF-6, SF-10).
- **Uit het SF-onderzoek (`docs/BESLUITEN-FISCAAL.md` §13.4):** ingangsdata van de meeste codes reden einde (SF-13);
  de letterlijke ODB-documenten over de 62-IKV (inlog; de indicaties zijn afgeleid, MIDDEL, SF-17b/c); de indeling
  vast/variabel volgens de Regeling looncomponenten en arbeidsduur (SF-17); WW via de werkgever samen met loon in 2027
  (SF-18); de tekst van art. 22a lid 3 Wet LB 1964 (SF-18); Vpb- en jaarrekeningbehandeling van fictief loon en de
  drempel fictief loon 2027 (SF-19); "Wet LB art. 28a" als grondslag (SF-16); maximumdagloon 2027 en het officiële
  bedrag per 1-7-2026 (SF-9); bruteren van bijzondere beloningen en eindheffing (SF-15); rekenwijze werkelijk
  privégebruik auto per kostensoort en de btw-woon-werkregeling (SF-5); letterlijke tekst RJ 271 en RJ 315 (SF-4,
  SF-21); of een DGA zonder arbeidsovereenkomst meetelt in het gemiddeld aantal werknemers (SF-4).
- Tijdvakbedragen jonggehandicaptenkorting 2027 en bijtelling auto 2027 (§13.6 BESLUITEN-FISCAAL).
- Pro-rataregel voor fictief loon bij een einddatum in de loop van het jaar (SF-19, `TE VALIDEREN`).
- Of banken bij `SALA` de afzonderlijke posten verbergen.

### 20.4 Risico's

| Risico | Kans | Impact | Beheersing |
|---|---|---|---|
| Rekenfout in de kern → verkeerde inhouding bij echte werknemers | Middel | Hoog | Tabeltest tegen het volledige officiële bereik; golden masters met onafhankelijke verwachting (H11); VTS; proefverloning naast het oude pakket; SB-16 |
| Tabellen niet op tijd (handmatige updates) | Hoog | Hoog | SC-01/SC-02; melding vanaf 1 november; vaste releases december en juni; SB-8 in P1 |
| Overtypen in het portaal is foutgevoelig en tijdrovend | Hoog | Middel | Invulhulp met afwijkingen en kopieerknoppen; aansluitcontrole; SB-10 onderzoek in P1 |
| Gebruiker denkt dat cao en pensioen automatisch kloppen | Hoog | Hoog | Geschiktheidscheck; minimale pensioeninhouding in P0; expliciete waarschuwing |
| Aansprakelijkheid bij een fout | Middel | Hoog | Eerlijk over wat niet ondersteund wordt (§2.4); "Hoe wij rekenen" (§17.6a); voorwaarden SB-15 |
| Dubbele betaling van nettolonen | Laag | Hoog | Eén actieve betaalopdracht per verloning (§10.3, SC-48) |
| Verkeerd betalingskenmerk | Laag | Middel | Vergelijken met het kenmerk uit het portaal (SC-47) |
| Kanaal A (portaal) met > 10 IKV's onbruikbaar | Zeker bij > 10 | Middel | SC-43; Digipoort (SB-10) |
| Jaarlijkse wijziging van specificaties (XSD per jaar) | Zeker | Middel | Berichtopbouw per jaarversie |
| Privacy-incident (BSN, ID, verzuim) | Laag | Hoog | §18; SB-12; geen BSN in logs; verzuim alleen toegestane velden |
| Scope-uitbreiding vertraagt release 1.0 | Hoog | Middel | Salaris als aparte reeks na 1.0 (§21) |

---

## 21. Opdeling in bouwpakketten en prioriteiten

### 21.1 Prioriteiten

| Prioriteit | Betekenis |
|---|---|
| **P0 — Eerste salarisrelease** | Een DGA, een eerste werkgever of een klein bedrijf **zonder cao-loonschalen en zonder UWV-uitkeringen via de werkgever** kan legaal verlonen (ook na een overstap gedurende het jaar), een medewerker uit dienst laten gaan, aangeven (invulhulp), betalen en boeken |
| **P1 — Klein MKB compleet** | Wat bij de meeste kleine werkgevers binnen het eerste jaar voorkomt: verlof, ziekte, Wazo, beslag, auto, WKR volledig, loonregeling, 4 weken, bruteren, accountantoverzicht, parameterpakket, onderzoek Digipoort |
| **P2 — Groei en gemak** | Digipoort, LKV, 30%-regeling, AI, telefoon, import loonjournaalpost |
| **P3 — Later / afhankelijk van besluit of wet** | Portaal, loontransparantie, cao-feed, concern-WKR |

### 21.2 Pakketten

| Pakket | Naam | Prio | Inhoud | Taken |
|---|---|---|---|---|
| **PK-0** | Besluiten, onderzoek en ontwerp | P0 | SB-besluiten; SF-besluiten op onderzoek; schermontwerp, referentieloonstrook en tekstenlijst; portaalvolgorde | SAL-000, SAL-006, SAL-059, SAL-033x |
| **PK-1** | Data | P0 | Parameterbestanden, codelijsten, componenten, controles, situaties, rekeningen | SAL-001, SAL-002, SAL-004, SAL-005 |
| **PK-2** | Rekenkern | P0 | Parameterlezer, tabelfixtures, LB/PH, bijzondere beloningen, premies/Zvw (VCR per werknemer), WML, netto-opbouw, minimale pensioen- en reiskostencomponenten | SAL-003, SAL-019, SAL-020, SAL-021, SAL-022, SAL-024, SAL-026 |
| **PK-3** | Opslag en rechten | P0 | Migraties, `salaris_bevoegd`, export/archief/back-up, rechten en audit | SAL-010, SAL-011, SAL-012 |
| **PK-4** | Werkgever en medewerker | P0 | Werkgeverinstellingen, geschiktheidscheck, indienstwizard, beginstanden | SAL-013, SAL-014 |
| **PK-5** | Verloning | P0 | Verloningskern, werkstroom met transactie, correctiereeks en nabetaling, minimale uitdienst | SAL-030, SAL-032, SAL-035, SAL-038 |
| **PK-6** | Loonaangifte | P0 | Bericht 2027, aangifte-app (invulhulp, XML, statussen, aangifteboeking, aansluiting), betalingskenmerk | SAL-031a–d, SAL-033, SAL-034 |
| **PK-7** | Boeken, betalen, afletteren | P0 | Journaalpost, betaalopdrachten, afletteren | SAL-040, SAL-041, SAL-042 |
| **PK-8** | Documenten | P0 | Loonstrook met uitleg, loonstaat, jaaropgaaf, overzichten | SAL-050, SAL-051 |
| **PK-9** | DGA | P0 | Zvw-inhouding, nulaangifte, gebruikelijkloontoets, fictief loon | SAL-080 |
| **PK-10** | Schermen en meldingen | P0 | UI, "Hoe wij rekenen", meldingen, dashboard, WKR-jaarmelding | SAL-060, SAL-062 |
| **PK-11** | Uit dienst volledig, contracten | P1 | Transitie- en aanzegvergoeding (IKV code 62), AWf-herziening, ketenteller, aanzegging, ziek uit dienst | SAL-061 |
| **PK-12** | Verlof, verzuim, Wazo, UWV-uitkeringen | P1 | §12.4, §12.6, §12.12 | SAL-070, SAL-073, SAL-078 |
| **PK-13** | WKR en vergoedingen | P1 | §12.1 controles, §12.2 | SAL-071, SAL-072 |
| **PK-14** | Pensioen volledig, beslag, auto, loonregeling | P1 | §12.5, §12.7, §12.8, §12.10 | SAL-074, SAL-075, SAL-076, SAL-077 |
| **PK-15** | Rekenkern P1 | P1 | 4 weken, groene tabel, herleiding, jonggehandicaptenkorting, AOK, bruteren, negatief loon | SAL-025, SAL-079 |
| **PK-16** | Overstap en correcties P1 | P1 | CSV-import, proefvergelijking, losse correctie vorig jaar, extra verloning | SAL-036, SAL-037 |
| **PK-17** | Integraties en rapporten P1 | P1 | Btw (auto, P13), jaarrekening, reserveringen, kalender, jaarwerk, accountantoverzicht, privacydocumenten | SAL-052, SAL-053, SAL-089 |
| **PK-18** | Levering en kanalen | P1 | Ondertekend parameterpakket (SB-8), onderzoek Digipoort (SB-10) | SAL-088, SAL-084 |
| **PK-19** | Groei | P2 | Digipoort, LKV, 30%-regeling, pseudo-eindheffing, AI, telefoon, import loonjournaalpost | SAL-085, SAL-086, SAL-087, SAL-090, SAL-091, SAL-095 |
| **PK-20** | Later | P3 | Portaal, loontransparantie, cao-feed, concern-WKR | — (pas na besluit of wet) |

### 21.3 Volgorde en afhankelijkheden (P0)

De tabel in §22.2 is leidend; dit diagram is een samenvatting (pijl = "daarna").

```
SAL-000 (besluiten SB) ─┬─ SAL-006 (SF-besluiten) ── nodig voor alle FISCAAL-SF-taken
                        ├─ SAL-059 (ontwerp + teksten) ── nodig voor SAL-050, SAL-060
                        ├─ SAL-002 (codes) ───────────────────────────────┐
                        ├─ SAL-005 (rekeningen; SB-14, BV49) ─────────────┼──────────────┐
                        ├─ SAL-001 (parameters) ─ SAL-003 (lezer) ─┬─ SAL-004 (componenten, controles, situaties; SF-13)
                        │                                          ├─ SAL-019 (fixtures) ─ SAL-020 ─ SAL-022
                        │                                          └─ SAL-021 ─┐
                        │                     SAL-020 + SAL-021 ─ SAL-024 ─ SAL-026
                        │  SAL-001 + SAL-019 ─ SAL-001b (definitieve parameters 2027)
                        └─ SAL-010 ─ SAL-011 ─ SAL-012 ─ SAL-013 ─ SAL-014 (ook na SAL-004)

SAL-030 (na SAL-022, SAL-026, SAL-004, SF-10, SB-6)
  ├─ SAL-040 (na SAL-011, SAL-005; SB-7b) ─ SAL-032 (na SAL-014; SB-16) ─┬─ SAL-035 (SF-12)
  │                                                                      ├─ SAL-038
  │                                                                      ├─ SAL-050 (na SAL-059), SAL-051
  │                                                                      └─ SAL-041 (na SAL-034) ─ SAL-042
  └─ SAL-031a ─ b ─ c ─ d (na SAL-002) ─ SAL-033 (na SAL-032) ─┬─ SAL-034
                                                                ├─ SAL-080 (SF-19, R/C DGA)
                                                                └─ SAL-060 (na SAL-050, SAL-059) ─ SAL-062
```

**Omvang:** P0 telt 39 taken in §22.2 (waarvan 4 voor de regisseur of de operator). Er is geen meting van de
bouwsnelheid voor dit soort werk; een planning in tijd wordt daarom niet gegeven.

---

## 22. Bouwtaken voor de bouwagent

### 22.1 Werkwijze

- Deze taken volgen **dezelfde werkwijze** als `docs/ROUTE-1.0.md` §5.0 (branch, commit, logblok, beginmeting,
  poorten, "Klaar als", statussen `OPEN · BEZIG · KLAAR (te beoordelen) · HERSTEL NODIG · GEBLOKKEERD · GOEDGEKEURD`).
- **Grens van een taak:**

| Grens | Betekenis |
|---|---|
| `VRIJ` | Bouwen na SB-1 |
| `FISCAAL-PARAM` | Waarden **letterlijk** uit de officiële bron overnemen, bij voorkeur via een script uit het officiële bestand; daarna een tweede controle door de regisseur. Geen enkele waarde uit dit document overtypen |
| `FISCAAL-SF` | Bouwen alleen met de besluitwaarde van het genoemde SF-nummer uit `docs/BESLUITEN-FISCAAL.md` (vastgelegd door SAL-006). Ontbreekt het besluit: `GEBLOKKEERD`. **De bouwagent neemt het fiscale besluit niet zelf** |
| `BESLUIT` | Wacht op een besluit van de operator |
| `REGISSEUR` | Werk van Claude (onderzoek, ontwerp, review), niet van de bouwagent |
| `EXTERN` | Vraagt een externe partij of de operator (inloggen, certificaat) |

- **Uitzondering op de nachtmodus** (`docs/ROUTE-1.0.md` §5.0, "KLAAR (te beoordelen) telt als vervulde
  afhankelijkheid"): voor salaristaken telt een afhankelijkheid met grens `FISCAAL-PARAM` of `FISCAAL-SF`, en een
  afhankelijkheid op SAL-010, SAL-011 of SAL-012 (migraties en rechten), **alleen als `GOEDGEKEURD`**.
- **SB-1 is genomen (20-10-2026).** De taken zijn vrijgegeven volgens hun grens. De voorbehouden zijn opgeheven:
  SAL-020 mag beginnen (SB-2b, SB-2c) en SAL-040 ook (SB-7b). SF-1…SF-21 zijn besloten (SB-20); de FISCAAL-SF-taken
  bouwen met die besluitwaarden. Het geordende bouwplan staat in `docs/onderzoek/SALARIS-P0-BOUWPLAN.md`.
- **Eén eigenaar per artefact:** `controles.csv`, `looncomponenten.csv` en `situaties.csv` horen bij SAL-004;
  de gebruikersteksten in `controles.csv` vult SAL-059; export, archief en back-up van nieuwe tabellen horen bij de
  migratietaak die de tabel maakt (SAL-010/SAL-011); het exportgedrag (extra bevestiging) bij SAL-012.
- **Expert-review verplicht** (sceptische review vóór mergen, `CLAUDE.md` §0.9 punt 7) bij: nieuwe crate, migratie,
  contractwijziging (`packages/contracts`, publieke structs zoals `Overschrijving`), `data/`-contract, rechtenmodel,
  beveiliging. Dat staat per taak bij "Let op".
- **Migraties:** het nummer wijst de regisseur toe bij de start van de taak (op 20-10-2026 bestaan 001–036 in
  `migrations/sqlite/`; andere takken kunnen nummers bezetten). SQLite én MySQL. Nooit een bestaande migratie wijzigen.
- **Geen nieuwe dependency** zonder besluit. **Tests downloaden nooit** (H12). **Snapshots accepteert de reviewer**
  (H11).
- **Poorten** per taak: `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings`,
  `cargo test --workspace --no-fail-fast`, en bij UI `pnpm -r typecheck`, `lint`, `test`, `build` en Playwright.
- **Rapporteren:** alleen wat in de sessie is uitgevoerd (`CLAUDE.md` §6.2). Een controle die niet is gedraaid is
  `NIET UITGEVOERD`, geen "geslaagd".

### 22.2 Takenlijst

| Id | Pakket | Prio | Taak | Bron | Afhankelijk van | Grens | Status |
|---|---|---|---|---|---|---|---|
| SAL-000 | PK-0 | P0 | Besluiten SB-1…SB-19b vastgelegd in `docs/BESLUITEN.md` §10 (20-10-2026); FD §1.2, `docs/KOPPELINGEN.md` §8, `GENERATIE-CATALOGUS.md` §13, `USER-STORIES.md` epic L, `docs/MELDINGSCENTRUM.md` §2 en `docs/ROUTE-1.0.md` §5.8 bijgewerkt. `docs/RECHTEN-MATRIX.md` volgt in SAL-012 (de test houdt CSV en document gelijk) | §20.1 | — | REGISSEUR | KLAAR (te beoordelen) |
| SAL-006 | PK-0 | P0 | Fiscale besluiten op onderzoek SF-1…SF-13 vastleggen in `docs/BESLUITEN-FISCAAL.md` met citaat; AP-lijst DPIA nalezen | §20.2 | SAL-000 | REGISSEUR | DEELS (20-10-2026): SF-1…SF-21 besloten (`docs/BESLUITEN-FISCAAL.md` §13; operator SB-2b, SB-7b, SB-20); indicaties IKV 62 afgeleid in SF-17b; de AP-lijst DPIA is nog niet nagelezen |
| SAL-007 | PK-0 | P0 | Dit ontwerp bijwerken naar de SF-besluiten (`docs/BESLUITEN-FISCAAL.md` §13, "Wijzigingen" per punt) | §20.2 | SAL-006 | REGISSEUR | KLAAR (te beoordelen), 20-10-2026: SF-1…SF-21, SF-17b en SF-17c verwerkt; per besluit de paragrafen in §20.2 kolom "Verwerkt in"; elke wijziging noemt het SF- of SB-nummer. Bij verschil geldt nog steeds het besluit |
| SAL-059 | PK-0 | P0 | **Google Stitch** (besluit STITCH-1; `STITCH_POLICY.md`; voorheen "Claude Design"): ontwerp P0-schermen en referentieloonstrook, prompts in `design/prompts/`, verdict in `design/REVIEW.md`; daarna verwerken in `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md`; tekstenlijst (i18n-sleutels met tekst) incl. gebruikerstekst en herstelactie per blokkerende controle (ook SC-52, SC-53, SC-59) | §13.1, §14, §17 | SAL-000; `STITCH_API_KEY` in de omgeving | REGISSEUR | GEBLOKKEERD, 21-10-2026: nieuw Stitch-project (SB-33) met ontwerpsysteem; elke Flash-aanroep afgebroken door de time-out van 60 s van de koppeling (`design/REVIEW.md` §72, F2447); wacht op `STITCH_API_KEY` |
| SAL-033x | PK-0 | P0 | Volgorde en namen van de velden in Mijn Belastingdienst Zakelijk vastleggen (inloggen nodig) | §9.5 | — | EXTERN | OPEN |
| SAL-001 | PK-1 | P0 | Parameterbestanden 2026 en 2027-prinsjesdag in `data/loon/` + `versies.csv` | §7.9, Bijlage A | SAL-000 | FISCAAL-PARAM | KLAAR (te beoordelen), 20-10-2026: gegenereerd door `tools/loon/genereer_parameters.py` (§7.9, stand per bestand); na de onafhankelijke tweede controle zijn alle parameterrijen 2026 en 2027 `geverifieerd` (`tools/loon/tweede-controle.csv`). Nog niet: herleiding-parameters, bijzondere beloningen als data, sectorpremies Whk, LKV |
| SAL-001b | PK-1 | P0 | **Definitieve** parameters en tabelfixtures 2027 (Tweede Kamerversie, WML per 1-1-2027, premies 2027) laden en verifiëren zodra ze gepubliceerd zijn; zonder deze taak kan P0 niets definitief maken (SC-02) | §7.9, §19.3 | SAL-001, SAL-019, publicatie Belastingdienst | FISCAAL-PARAM | OPEN |
| SAL-002 | PK-1 | P0 | Codelijsten uit GS27 (en GS26 voor de vervallen codes) naar `data/loon/codes-*.csv` + CBS-cao-codes | §6.4, §9.2 | SAL-000 | VRIJ | KLAAR (te beoordelen), 20-10-2026: zes codelijsten 2026 en 2027 door `tools/loon/genereer_codes.py`, gecontroleerd tegen het XSD; lezer `boekhoud_loon::codes`; `geverifieerd` behalve de 120 samengestelde omschrijvingen van de tabelcodes en code 63 (tekst na de controle gecorrigeerd). Nog niet: CBS-cao-codes (bron niet in de ODB-pakketten) |
| SAL-004 | PK-1 | P0 | `looncomponenten.csv`, `controles.csv` (structuur + alle P0-rijen), `situaties.csv` + lezers | §6.5, §14, §11.1 | SAL-003, SAL-006 (SF-13) | FISCAAL-SF | GEBOUWD (te-valideren), 21-10-2026: drie catalogi met lezers; situaties 2026 in SAL-030; expert-review data-contract in de PR van golf 1 |
| SAL-005 | PK-1 | P0 | Grootboekrekeningen Bijlage B; btw-code van loonrekeningen corrigeren (RA-03); bevinding 5900 melden | Bijlage B, §10.2 | SB-14, BV49 | VRIJ | GEBOUWD, 21-10-2026: seed en `voeg_salarisrekeningen_toe`; koppeling aan het inrichten van salaris in SAL-013; RGS-codes toegekend 30-11-2026 (F2407; 5025 bewust leeg) |
| SAL-003 | PK-2 | P0 | Crate `boekhoud-loon` + parameterlezer (versies, publicatiestatus, verificatie, inhoudshash) | §7.9 | SAL-001, SB-3 | VRIJ | KLAAR (te beoordelen), 20-10-2026: `crates/boekhoud-loon` (`parameters`), na sceptische expert-review (SB-3) |
| SAL-019 | PK-2 | P0 | Tabelfixtures: officiële tabellen 2026 (bestand vaststellen) en 2027-prinsjesdag één keer downloaden, SHA-256 vastleggen, script in `tools/` dat fixtures maakt | §19.3 | SAL-003 | VRIJ | KLAAR (te beoordelen), 20-10-2026: officiële tabellen 2026 (ODB `LH2026v09.zip`) en 2027-Prinsjesdag (`LH2027v1.5.zip`), Nederland standaard, wit en groen, maand, 4 weken en bijzondere beloningen, byte voor byte met SHA-256 in `crates/boekhoud-loon/tests/fixtures/manifest.csv` (`tools/loon/genereer_fixtures.py`). Andere tijdvakken en woonlanden: toevoegen in `KEUZE` als SAL-020 ze nodig heeft |
| SAL-020 | PK-2 | P0 | Rekenkern LB/PH tijdvakloon wit/groen maand, kortingen, anoniementarief, Lmax-marge, rekenpad + tabeltest maandtabellen | §7.2–7.4, §7.11 | SAL-019, SB-2b, SB-2c, SAL-006 (SF-20) | VRIJ | KLAAR (te beoordelen), 20-10-2026: `boekhoud_loon::loonheffing` en `afronding`, alle vijf de tijdvakken wit/groen; tabeltest 2026-definitief en 2027-prinsjesdag exact gelijk over het volledige bereik (`VOORTGANG.md` §3, F940–F946). Nog niet: herleidingen, woonlanden buiten Nederland, 2027-definitief |
| SAL-021 | PK-2 | P0 | Premies AWf/Aof/Wko/Whk en Zvw met VCR **per werknemer** | §7.5, §7.7 | SAL-003, SAL-006 (SF-1, SF-2) | FISCAAL-SF | KLAAR (te beoordelen), 21-10-2026: module `premies` (VCR SF-1, premies SF-2, HB26 §6.3 vb. 2–7 en §6.7.2–6.7.6 als tests); niet: urennorm AWf jongeren (F2403), tijdvakbepaling (SAL-030) |
| SAL-022 | PK-2 | P0 | Bijzondere beloningen (tabel, jaarloon vorig jaar, verrekeningspercentage, machtiging) + tabeltest | §7.6 | SAL-020, SAL-006 (SF-3) | FISCAAL-SF | KLAAR (te beoordelen), 21-10-2026: jaarloon, tabelkeuze, percentages, machtiging, tabeltest; open: herberekeningsmethode (F2401, SAL-030), afkoopsom lijfrente (F2402), telregel maanden `ONBEKEND` (F2400) |
| SAL-024 | PK-2 | P0 | WML-toets (met en zonder ingevoerde uren) en netto-opbouw R10–R13 (volgorde inhoudingen, kolom 17) | §7.3, §7.8 | SAL-020, SAL-021, SAL-006 (SF-6, SF-11) | FISCAAL-SF | OPEN |
| SAL-026 | PK-2 | P0 | Componenten P0: minimale pensioeninhouding, `REISKOSTEN_VRIJ`, `THUISWERK_VRIJ`, `BRUTO_CORRECTIE` | §12.1, §12.7 | SAL-024, SAL-006 (SF-8) | FISCAAL-SF | OPEN — pensioeninhouding gebouwd 23-11-2026; de overige componenten open |
| SAL-010 | PK-3 | P0 | Migratie: werkgever, medewerker, IKV, contract, componenten, documenten, beginstanden; `salaris_bevoegd` op de toewijzing | §5.2, §6.2–6.5, §6.10 | SAL-000 | VRIJ | GEBOUWD (status gecorrigeerd 05-11-2026): `migrations/sqlite/080_salaris_stamgegevens.sql` en `migrations/mysql/080_salaris_stamgegevens.sql` bestaan, met `tests_salaris_migratie` (SQLite) en de MySQL-test in `tests_mysql`; de rij stond nog op OPEN. Veldversleuteling van BSN en documentnummers: alleen het BLOB-formaat, geen sleutelbeheer (SB-12, open); schemaherstel B1-B11 in `702_salaris_schemaherstel.sql` (30-11-2026, op de salaristak eerst 700; B2, B6, B10-terugmelding en B12 deels REPORTED, zie `VOORTGANG.md`); review van 700 hersteld (AOW-terugval 67 jaar, B5/B6 volgens SCHEMAHERSTEL-700-1 t/m -5, MariaDB 11.8 getest) |
| SAL-011 | PK-3 | P0 | Migratie: verloning, mutaties, resultaatregels, loonaangifte, `verloning_boeking`, `loonaangifte_boeking`, betaalopdracht(regel); unieke indexen | §6.6–6.8, §8.2, §9.3, §10.2–10.3 | SAL-010 | VRIJ | GEBOUWD (status gecorrigeerd 05-11-2026): `migrations/sqlite/081_salaris_verloning.sql` en de MySQL-tegenhanger bestaan, met `tests_salaris_migratie`; de rij stond nog op OPEN; schemaherstel B1-B11 in `702_salaris_schemaherstel.sql` (30-11-2026, op de salaristak eerst 700; B2, B6, B10-terugmelding en B12 deels REPORTED, zie `VOORTGANG.md`); review van 700 hersteld (AOW-terugval 67 jaar, B5/B6 volgens SCHEMAHERSTEL-700-1 t/m -5, MariaDB 11.8 getest) |
| SAL-012 | PK-3 | P0 | Rechten: vijf modules, nieuwe rol Salarisadministratie, boekhouder standaard toegang, evaluatie `salaris_bevoegd` (beperken), auditregels (zonder waarde voor BSN/ID/verzuim), exportbevestiging en ontsleuteling | §5, §10.10, §18 | SAL-011, SB-4, SB-12 | VRIJ | DEELS, 21-10-2026: rechten, rol, `salaris_bevoegd` (SB-34/SB-35), audit en TOTP-regel in de kern; sinds 05-11-2026 ook de database (migratie 080, `Opslag::salaris_bevoegd`) en de app-laag (`Praktijk::controleer_salaris_en_log`, gebruikt door het personeelsregister, F2444); sinds 07-11-2026 ook de stap-omhoog met een verse TOTP-code (SB-5, `crates/boekhoud-app/src/salaris_stap_omhoog.rs`; hing niet af van SAL-013, §5.2); sinds de review-opvolging van 07-11-2026 vergeet vergrendelen van de desktop de stap-omhoog; open: de instelling om SB-5 per administratie uit te zetten, exportbevestiging SB-12, UI; sinds 07-11-2026 vragen de volledige export en het archiveren met tweestapsverificatie aan een geldige stap-omhoog voordat salarisgegevens meegaan (DG-B22, §10.10), de volledige back-up niet |
| SAL-013 | PK-4 | P0 | Werkgeverinstellingen (jaarversies, eerste aangiftetijdvak, systematiek, Whk-terugval), geschiktheidscheck | §2.2, §6.2, §11.0 | SAL-012 | VRIJ | DEELS, 02-12-2026 (zonder scherm, geen migratie: de kolommen bestonden in 080): `Opslag::bewaar_werkgeverinstelling_met_regeling` / `werkgever_regeling_op` / `eerste_aangiftetijdvak` / `werkgeverinstelling_versies` (`crates/boekhoud-infra/src/salaris_werkgever.rs`, `WerkgeverRegeling`) en `Praktijk::bewaar_werkgeverinstelling_volledig` / `werkgever_regeling` / `werkgeverinstelling_versies` (`crates/boekhoud-app/src/salaris_werkgever.rs`, `WerkgeverRegelingInvoer`), rechten *Salaris — Instellingen* met `salaris_bevoegd` en stap-omhoog, één transactie en één auditregel met veldnamen zonder waarden. Gebouwd: loonheffingennummer met vorm, GS27 0313 en de elfproef van GS27 0014.1; sector 52 en sectoren buiten 1–69 geweigerd (§2.4); aangiftetijdvak (alleen `maand`, `vier_weken` met uitleg geweigerd; wijzigen alleen per volgend jaar); eerste aangiftetijdvak (opgegeven, anders dat van de oudste versie, anders uit de ingangsdatum; was: elke versie overschreef het); genietingssystematiek (alleen `loon_in`), december-in-januari (alleen nee) en jaarkeuzes alleen per 1 januari, ook bij overschrijven; nabetaling van tijdvakloon; verhaal fictief loon (`via_rc_dga` of `later`; `niet` geweigerd tot bruteren, P1); starter met startjaar; reden van de Aof-klasse (verplicht); inlogmiddel; bankrekening voor salarissen (moet bij de administratie horen); een nieuwe versie behoudt de regeling van de vorige. `beoordeel_geschiktheid` (`crates/boekhoud-app/src/salaris_geschiktheid.rs`): de geschiktheidscheck van §2.2 met uitkomst *ondersteund* / *later ondersteund* / *niet ondersteund* en reden, zonder opslag. **Open:** de Whk-terugval op de sectorpremie (vraagt `data/loon/sectorpremies-whk.csv`, nog niet), het afleiden van de Aof-klasse uit de verloningen van jaar t−2, sectorlijst CB26 tabel 10 en cao-lijst CBS (niet in `data/loon/`), SC-04/SC-05 bij de werkgeverinstelling, de melding vóór 14 december, telling werknemers/voltijdnorm en verdeling inhouding (P1), grootboekmapping per boekingssoort als keuze van de gebruiker, scherm en Tauri-opdrachten; zie `VOORTGANG.md` *SAL-013 werkgeverinstellingen* |
| SAL-014 | PK-4 | P0 | Medewerker, IKV, documenten, indienstwizard (situatievragen), beginstanden | §6.3–6.4, §11.1, §11.6 | SAL-013, SAL-004 | VRIJ | DEELS, 05-11-2026 (besluit DG-B3, vóór SAL-013): personeelsregister zonder scherm: `Opslag::registreer_medewerker`/`medewerkers`/`medewerker`/`beeindig_dienstverband` (`crates/boekhoud-infra/src/personeel.rs`) en `Praktijk::neem_medewerker_in_dienst`/`medewerkers`/`zet_uit_dienst` (`crates/boekhoud-app/src/personeel.rs`): persoon (§6.3, zonder BSN) en eerste dienstverband met datum in dienst, uit dienst met code reden einde uit `codes-reden-einde.csv` van het jaar, rechten *Salaris — Medewerkers* met `salaris_bevoegd`, auditregels zonder persoonsgegevens, evenement `MedewerkerInDienst`. Open: BSN (wacht op het sleutelbeheer van SB-12), identiteit en verblijf, `ikv_versie` (SrtIV en de andere GS-codes, situatievragen S1–S9), contract, rooster, documenten, wijzigen en verwijderen van een medewerker, een tweede IKV, de verplichting van de code reden einde per SrtIV (GS27 2501) en 50/51 per aard (GS27 2307). **08-11-2026 (scherm en commando's):** vijf Tauri-commando's (`apps/desktop/src-tauri/src/personeel.rs`: `personeelsregister_rechten`, `medewerkers`, `neem_medewerker_in_dienst`, `zet_uit_dienst`, `codes_reden_einde`; de gebruiker uit de sessie, nooit uit de frontend) en het scherm *Salaris › Medewerkers* (`#/salaris/medewerkers`, `apps/web/src/paginas/MedewerkersPagina.tsx`, ontwerp `design/REVIEW.md` PERS-1) met de verse code van SB-5; de indienstwizard van §11.1 is nog één formulier met alleen de velden van het register (stap 2–9 open). **02-12-2026 (beginstanden, §6.8 en §11.6; zonder scherm):** `Opslag::bewaar_ikv_beginstand`/`ikv_beginstanden` en `bewaar_vcr_beginstand`/`vcr_beginstanden` (`crates/boekhoud-infra/src/salaris_beginstand.rs`, op het bestaande schema van 080, geen migratie) en `Praktijk::zet_ikv_beginstand`/`zet_vcr_beginstand`/`beginstanden` (`crates/boekhoud-app/src/salaris_beginstand.rs`): rechten *Salaris — Medewerkers* met `salaris_bevoegd`, alleen vóór de eerste definitieve verloning van dat jaar (eigen weigering met uitleg; de triggers van 081 blijven het laatste woord), auditregel `beginstand_vastgelegd` zonder bedragen. Gebruik in de berekening: de VCR-beginstand per werknemer start de drie reeksen van de kern (`premies::bereken_jaar_met_begin`, `Verloningsinvoer::beginstand_vcr`), de ingehouden loonheffing en verrekende arbeidskorting gaan naar `cum_lbph_ingehouden` en `cum_arbeidskorting`, het beginsaldo vakantiegeld is het saldo van de reservering tot er een verloning van dat jaar is, het jaarloon vorig jaar is de basis voor de tabel bijzondere beloningen (§7.6), SC-39 vervalt als de tijdvakken met loon van de beginstand samen met de eigen verloningen de eerdere maanden van dat jaar dekken (anders blijft zij staan), het cumulatieve VCR-maximum wordt bij het vastleggen tegen het jaarbedrag gecontroleerd, het loon LB/PH telt als genoten loon voor het fictieve loon van de DGA, en de loonstrook en de jaaropgaaf tellen loon, ingehouden loonheffing, bijdrage Zvw en arbeidskorting erbij. Open: scherm en Tauri-opdrachten, CSV-import (SAL-036), en de velden zonder bekende bestemming (verloonde uren, tijdvakken met loon, reservering 13e maand, werkgeversheffing Zvw), zie `VOORTGANG.md` *SAL-014 beginstanden* |
| SAL-030 | PK-5 | P0 | Verloningskern R1–R14, peildata, vakantiegeld, controles P0, rekenpad, invoerhash | §6.6–6.6a, §7.3, §12.3, §14 | SAL-022, SAL-026, SAL-004, SAL-006 (SF-10), SB-6 | FISCAAL-SF | OPEN (statuskolom niet herzien). **30-11-2026 (regressieherstel, VOORTGANG §4.NIEUW *Regressie a7e57b2a*):** de koppeling van de vakantiegeldregeling (VAKBIJ-1/2/3), het arbeidscontract (VERLONING-10, LOON-CONTRACT-1) en de ingevulde AOW-datum (VERLONING-9) aan de rekenkern, weggevallen in de samenvoeging `a7e57b2a`, is hersteld met regressietests. Open verzuim op de einddatum (SC-38) is nooit gekoppeld: er is geen bevestiging van de UWV-melding (SAL-038/SAL-061); **gekoppeld op 30-11-2026** (§11.4a, VOORTGANG §4.NIEUW *Bevestiging UWV-melding*) **30-11-2026 (review golf 2, VOORTGANG §4.NIEUW *Review golf 2 salaris afgehandeld*):** cumulatief verrekende arbeidskorting nooit negatief (B-04), invoergrens 10⁸ (B-11), correctiejaar getoetst (B-13), melding franchise niet naar rato (B-15), NL-notatie (B-10); open: `LnOwrk` met opslag (B-02), uren van andere verloningen in het tijdvak (B-09 deel 2). **30-11-2026 (golden master GM-2, VOORTGANG §4.NIEUW *SAL-030 golden master GM-2*):** `crates/boekhoud-loon/tests/gm2_handberekening.rs` toetst drie werknemers over heel 2026 (maandloon, uurloon, vakantiegeld in juni, reiskosten, uitdienst in september, correctie februari, collectieve aangifte per maand) tegen de onafhankelijke handberekening `docs/onderzoek/SALARIS-GM2-HANDBEREKENING-2026.md` (H11); gevonden en hersteld: de uitbetaling in juni nam de opbouw van juni zelf mee (nu alleen het saldo tot en met de vorige periode; bij uitdienst blijft de opbouw van de laatste periode meegaan). Open: de handberekening neemt het effect van de correctie op de vakantiegeldreservering niet mee (zie VOORTGANG). |
| SAL-040 | PK-7 | P0 | Loonjournaalpost (verschilboeking bij correctie), koppeling, weigering handmatig tegenboeken, waarschuwing memoriaal | §10.2 | SAL-030, SAL-011, SAL-005, SB-7b, SAL-006 (SF-21) | VRIJ | OPEN |
| SAL-032 | PK-5 | P0 | Werkstroom verloning: statussen, één gebruiker / vier-ogen, transactie §8.8, proefverloning, terug naar concept | §8.2–8.5, §8.8 | SAL-040, SAL-014, SB-16 | VRIJ | DEELS, 01-12-2026 (tak `sal-032-werkstroom`, besluiten SAL-WERKSTROOM-1 t/m 7): controleren, goedkeuren met vier-ogen (ook in de transactie van het definitief maken), intrekken, terug naar concept (ook bij gewijzigde invoer), annuleren, proefverloning met opruimen na 90 dagen, *Bewaren* (migratie 727, op de tak 962) en melding. **02-12-2026 (tak `sal-032-transactie`):** vaststellen en boeken van een reguliere of extra verloning in **één transactie** (§8.8; `Praktijk::stel_verloning_vast_en_boek` met `Opslag::stel_verloning_vast_en_boek`); bewezen: gesloten periode wijzigt niets, een fout in de schrijfstap draait het definitief maken terug, dezelfde bedragen als de twee stappen, vier-ogen in de transactie. **Open (REPORTED):** de correctie en de correctiereeks blijven twee stappen (de verschilboeking hangt af van de vastgestelde stand van de reeks); de gecombineerde route is nog niet aan een Tauri-opdracht en scherm gekoppeld, dus de bestaande knoppen doen nog twee stappen; de schermen en de Tauri-opdrachten (Stitch) |
| SAL-035 | PK-5 | P0 | Correctiereeks met doorwerking + nabetaling loon-in | §8.6 | SAL-032, SAL-006 (SF-12) | FISCAAL-SF | OPEN |
| SAL-038 | PK-5 | P0 | Minimale uitdienst: einddatum + reden, pro rata, vakantiegeld, handmatige vakantiedagen, ziek-uit-dienst-vraag | §11.4 (P0) | SAL-032 | VRIJ | OPEN. **30-11-2026 (VOORTGANG §4.NIEUW *Bevestiging UWV-melding*):** bevestiging van de UWV-melding gebouwd (opslag, use-cases, §11.4a) en SC-38 gekoppeld aan de ziekmeldingen; de losse vraag "ziek op de einddatum?" zonder verzuimregistratie en het scherm (Stitch) zijn open |
| SAL-031a | PK-6 | P0 | Aangiftebericht 2027: structuur, identificatie, tijdvak, collectief deel met afronding | §9.2–9.3 | SAL-030, SAL-002 | VRIJ | OPEN |
| SAL-031b | PK-6 | P0 | Nominatief deel, nul- en nihilaangifte | §9.2, §9.4 | SAL-031a | VRIJ | OPEN |
| SAL-031c | PK-6 | P0 | GS27-validatie- en consistentieregels als lokale controles (per regelgroep; lijst regelnummers in het logblok) | §9.2 | SAL-031b | VRIJ | OPEN |
| SAL-031d | PK-6 | P0 | Correctieblokken zelfde jaar, intrekking IKV | §9.6 | SAL-031c | VRIJ | OPEN |
| SAL-033 | PK-6 | P0 | Aangifte-app: opbouwen, statussen, aangifteboeking (incl. afrondingsverschil en WKR-eindheffingsbedrag), aansluiting, invulhulp (GS-volgorde, afwijkingen), XML-export | §9.3, §9.5–9.5a, §9.8 | SAL-031d, SAL-032 | VRIJ | DEELS, 02-12-2026 (tak `sal-033-aangifte`, zonder migratie): opbouwen, statussen, aangifteboeking met afrondingsverschil, XML (XSD 2026/2027) en GS-validatie bestonden al (SAL-031, AUDIT-ONAF-P9-B); nieuw in `crates/boekhoud-app/src/salaris_aangifte_invulhulp.rs` en `crates/boekhoud-loon/src/aangifte/invulhulp.rs`: `Praktijk::loonaangifte_invulhulp` (rubrieken in XSD-volgorde met afwijkingen ten opzichte van het vorige tijdvak; blokkeert boven tien inkomstenverhoudingen, SC-43) en `Praktijk::loonaangifte_aansluiting` (§9.8 met SC-41); beide lezen alleen, recht *Salaris — Loonaangifte* (aansluiting ook *Afdracht*). **Nog open:** WKR-eindheffingsbedrag in de aangifte en de aangifteboeking (wacht op SAL-072 en een besluit, §9.3); het XML is alleen direct na het opstellen beschikbaar (niet opgeslagen, migratie nodig); SC-41, SC-44 en SC-45 draaien niet in de klaar-transactie; geen invulhulp voor een aangifte met correctieblok of een losse correctie; geen scherm (Stitch eerst); details in `VOORTGANG.md`, kop *SAL-033 aangifte-invulhulp* |
| SAL-034 | PK-6 | P0 | Betalingskenmerk berekenen en vergelijken met het portaalkenmerk | §9.7 | SAL-033 | FISCAAL-PARAM | OPEN **30-11-2026 (review golf 2, B-07):** de regel is getoetst aan de officiële testset van de *Specificatie betalingskenmerk* (GEVERIFIEERD); nog niet aan een echte aangiftebrief. Status niet herzien. |
| SAL-041 | PK-7 | P0 | Betaalopdrachten: opslag, `Overschrijving` uitbreiden (`Strd`, `CtgyPurp`), één actieve per bron, nettolonen + afdracht | §9.7, §10.3 | SAL-032, SAL-034 | VRIJ | OPEN; deel gebouwd 30-11-2026: intrekken met reden, bevestiging en auditregel (`Praktijk::trek_betaalopdracht_in`, SCHEMAHERSTEL-700-2), zonder Tauri-opdracht en scherm; de opdracht voor alleen het verschil na een betaalde afdracht was REPORTED (geen status *uitgevoerd*); **02-12-2026 (tak `sal-041-betaalopdrachten`, besluiten SAL-041-VERSCHIL-1 en -2):** gebouwd: migratie 762 (voorlopig nummer) vervangt de trigger van 704 zodat een tweede afdrachtopdracht van een tijdvak alleen nog wordt geweigerd als een eerdere opdracht niet is afgeletterd; `Praktijk::maak_betaalbestand_afdracht_verschil` maakt de opdracht voor saldo min betaald (alleen als elke eerdere afdracht van het tijdvak is afgeletterd, VERSCHIL-2; nul of negatief: geen opdracht en een melding; de opslag controleert het bedrag in de transactie), en de opdracht voor het volle saldo na een betaalde afdracht wordt geweigerd. Nog niet: Tauri-opdracht en scherm (Stitch). Status OPEN tot de review en de merge. **30-11-2026 (review golf 2):** namen via `naar_sepa_tekst` (B-05), `Issr` `CUR` bij het betalingskenmerk (B-06, Betaalvereniging NL IG SCT 2023). Status niet herzien. |
| SAL-042 | PK-7 | P0 | Afletteren: batch en losse posten tegen betaalopdrachten, afdracht op kenmerk | §10.4 | SAL-041 | VRIJ | OPEN **30-11-2026 (tak `sal-042-aflettering`, nog niet in `main`):** voorstel en bevestiging gebouwd zonder migratie: `Praktijk::aflettervoorstellen_betaalopdrachten` (alleen lezen: batch op totaal en termijn van 5 werkdagen, losse posten op IBAN en bedrag, afdracht op betalingskenmerk en bedrag) en `Praktijk::bevestig_aflettervoorstel` (boekt met het bestaande `boek_bankmutatie` tegen 2202, bij de afdracht tegen 2200/2210 met een verdeling van de gebruiker); SC-50 als melding. **Niet gebouwd:** de opgeslagen koppeling opdracht-mutatie en de status *uitgevoerd* (vraagt een migratie; "al afgeletterd" wordt nu afgeleid uit de bankmutaties), de camt.053-golden met een echte batch met details en het scherm (Stitch). Zie `VOORTGANG.md` §4.NIEUW *SAL-042 aflettering betaalopdrachten* en `docs/BESLUITEN.md` *SAL-042*. **Aanvulling 30-11-2026 (tak `sal-042-koppeling`, migratie 704, besluit AFLETTER-8 door delegatie):** de opgeslagen koppeling is gebouwd: tabel `betaalopdracht_aflettering` (alleen-toevoegen, SQLite en MySQL), door `bevestig_aflettervoorstel` in dezelfde transactie als de boeking geschreven; *uitgevoerd* is afgeleid uit de koppeling (elke regel afgeletterd); "al afgeletterd" wordt gelezen uit de koppeling in plaats van geraden; `trek_betaalopdracht_in` weigert een opdracht met een werkzame koppeling. Nog niet: het opdrachtverschil bij een betaalde afdracht, de camt.053-golden en het scherm. |
| SAL-050 | PK-8 | P0 | Loonstrook (afdrukroute volgens referentieontwerp), uitleg §17.4a, "Alle loonstroken afdrukken", verstrekt op | §13.1, §17.4a | SAL-032, SAL-059 | VRIJ | OPEN |
| SAL-051 | PK-8 | P0 | Loonstaat, jaaropgaaf, loonjournaal, verzamelloonstaat, personeelsoverzicht, aangifte- en betaaloverzicht | §13.2–13.4 | SAL-032 | VRIJ | DEELS, 02-12-2026 (tak `sal-051-overzichten`): de app-laag is gebouwd in `crates/boekhoud-app/src/salaris_overzichten.rs`, zonder migratie: `Praktijk::loonstaat`, `loonjournaal`, `verzamelloonstaat`, `personeelsoverzicht`, `aangifteoverzicht` en `betaaloverzicht`, allemaal op opgeslagen resultaatregels van de geldende vastgestelde verloningen (geen herberekening, `Decimal`) en met leesrecht op *Salaris — Rapporten* (aangifte- en betaaloverzicht ook *Loonaangifte* en *Afdracht*). De jaaropgaaf bestond al (`salaris_jaaropgaaf.rs`, MP-13) en is hergebruikt. **Nog open:** geen schermen, geen Tauri-commando's en geen afdrukroutes (eerst een Stitch-ontwerp, §4.12); geen CSV- of PDF-export; kolom 5 van de loonstaat, de indicatoren jonggehandicaptenkorting en alleenstaande-ouderenkorting met ingangsdatum en de betaling van beslag en werknemerspensioen hebben geen opgeslagen bron en staan als `niet_beschikbaar` in het overzicht; de opmaak volgt het model loonstaat (ODB27) nog niet letterlijk; details in `VOORTGANG.md`, kop *SAL-051 overzichten* |
| SAL-060 | PK-10 | P0 | UI: navigatie, overzicht met maandafsluitkaart, medewerkers, verloning, aangifte, instellingen, "Hoe wij rekenen" | §17 | SAL-033, SAL-050, SAL-059 | VRIJ | DEELS, 08-11-2026: de groep *Salaris* in de zijbalk (alleen met leesrecht op *Salaris — Medewerkers* volgens rol en `salaris_bevoegd`, alleen in de desktop) met het item *Medewerkers* (`#/salaris/medewerkers`): lijst met status in en uit dienst, IBAN en e-mail gemaskeerd met *Tonen* per rij, filter achter *Filteren*, in dienst nemen (formulier), uit dienst zetten (dialoog met code reden einde van het jaar), toestanden leeg, fout, geen recht en *Verse code nodig* (SB-5). Sinds de review-opvolging van 08-11-2026: de lijst gemaskeerd vanuit de desktop, *Tonen* per veld met de auditregel van DG-B44, het einde van de verse code in de lijst en verbergen bij verlopen of slot, en het scherm in de app-gebruiksstatistiek (DG-B45). Open: overzicht met maandafsluitkaart, verloning, aangifte, instellingen, "Hoe wij rekenen" en het medewerkerdossier met tabbladen (§17.3) |
| SAL-062 | PK-10 | P0 | Meldingen categorie Salaris (P0-set), dashboardkaart, WKR-jaarmelding | §10.7, §12.2 (P0), §15.1 | SAL-060 | VRIJ | DEELS, 30-11-2026 (tak `sal-062-meldingen`): backend van de meldingen gebouwd in `meldingen/bronnen_salaris.rs`: `salaris.loonaangifte_nadert`, `tabellen_jaarwissel`, `tabellen_nieuwe_versie`, `uwv_ziek_uit_dienst`, `dga_fictief_loon`, `vakantiegeld_uitbetalen`, `wkr_vrije_ruimte`, `wkr_eindheffing`, `jaaropgaven_maken` en `whk_beschikking`. Open: de dashboardkaart (UI, Stitch); *Verloning staat klaar* (geen instelling gebruikelijke betaaldatum), *Betaal loonheffingen* (afletteren SAL-042), *eHerkenning of DigiD* (het vinkje §11.0 bestaat niet) en *Proefverloning wordt verwijderd* (§8.5, opruimen en *Bewaren* niet gebouwd) wachten op een bron |
| SAL-080 | PK-9 | P0 | DGA: Zvw-inhouding, nulaangifte, gebruikelijkloontoets, fictief loon | §12.9 | SAL-033, SAL-006 (SF-19), rekening R/C DGA (V207 taak 5c) | FISCAAL-SF | DEELS, 21-10-2026: rekendeel `boekhoud_loon::dga` (gebruikelijkloontoets, fictief loon, SF-19b); 29-11-2026: verloning `extra` (SAL-030), boeking (SB-25) en de rekening R/C DGA in het salarisbestand gebouwd, met een end-to-end test (O4, `docs/MVP-ONZEKERHEDEN.md`); open: de scherminvoer voor de verhaalkeuze (§6.2: alleen "via de R/C DGA"), de verklaring over alle werkzaamheden (SF-19 punt 5) en het deeljaarbedrag bij een begin of einde in de loop van het jaar, de 4-wekenaangifte in de app en het scherm zelf; 2027 `ONBEKEND` (F2431, F2432) |
| SAL-025 | PK-15 | P1 | 4-wekenverloning (loon- vs aangifteperiode), groene tabel, herleidingsregels, jonggehandicaptenkorting, AOK | §7.4, §12.11 | SAL-020, SAL-006 (SF-14) | FISCAAL-SF | OPEN |
| SAL-079 | PK-15 | P1 | Bruteren (netto-naar-bruto) en negatief loon | §12.11 | SAL-030, SAL-006 (SF-15) | FISCAAL-SF | OPEN |
| SAL-036 | PK-16 | P1 | Overstap: CSV-import, proefvergelijking | §11.6 | SAL-032 | VRIJ | OPEN |
| SAL-037 | PK-16 | P1 | Losse correctie vorig jaar (8 weken); extra verloning in hetzelfde tijdvak | §8.7, §9.6 | SAL-035, SAL-006 (SF-12, SF-16) | FISCAAL-SF | OPEN |
| SAL-052 | PK-17 | P1 | Btw-koppelingen (auto, P13 bouwen), jaarrekeningtoelichting, gemiddeld aantal werknemers | §10.5–10.6 | SAL-051, SAL-006 (SF-4, SF-5) | FISCAAL-SF | OPEN |
| SAL-053 | PK-17 | P1 | Rapporten P1, reserveringen, salariskalender, jaarwerk-checklist, overzicht over administraties voor de accountant | §13.4, §15.2–15.3 | SAL-051 | VRIJ | OPEN |
| SAL-089 | PK-17 | P1 | Verwerkingsbeschrijving en privacyverklaring medewerkers; inzage-export per medewerker | §18.5, §18.7 | SAL-014 | VRIJ | OPEN |
| SAL-061 | PK-11 | P1 | Uit dienst volledig: transitie- en aanzegvergoeding (IKV code 62), AWf-herziening, contractregister, ketenteller, aanzegging, ziek uit dienst uit verzuim | §11.3–11.4, §7.7 | SAL-038, SAL-073, SAL-006 (SF-17) | FISCAAL-SF | OPEN. **30-11-2026:** onderdeel *ziek uit dienst uit verzuim* gebouwd (SC-38 uit de ziekmeldingen met bevestiging van de UWV-melding, §11.4a); scherm open (Stitch) |
| SAL-070 | PK-12 | P1 | Verlof: opbouw per afwezigheidssoort, twee potten, verval met brief, uitbetaling, Wazo-verlofsoorten, 13e maand | §12.3–12.4 | SAL-030 | VRIJ | OPEN |
| SAL-073 | PK-12 | P1 | Verzuim (alleen toegestane velden), loon bij ziekte, poortwachtertermijnen relatief | §12.6 | SAL-030, SAL-006 (SF-9) | FISCAAL-SF | OPEN |
| SAL-078 | PK-12 | P1 | UWV-uitkeringen via de werkgever en samenvoegbepaling 2027 | §12.12 | SAL-073, SAL-006 (SF-18) | FISCAAL-SF | OPEN |
| SAL-071 | PK-13 | P1 | Controle reiskosten/thuiswerken per dag | §12.1 | SAL-026, SAL-006 (SF-7) | FISCAAL-SF | OPEN |
| SAL-072 | PK-13 | P1 | WKR volledig: kenmerk per rekening, monitor, eindheffing en boeking | §12.2 | SAL-071, SAL-040 | FISCAAL-PARAM | OPEN |
| SAL-074 | PK-14 | P1 | Pensioenregeling volledig, overzicht per fonds | §12.7 | SAL-026, SAL-006 (SF-8) | FISCAAL-SF | OPEN |
| SAL-075 | PK-14 | P1 | Loonbeslag + derdenverklaring (Rv 476a) | §12.5 | SAL-030 | VRIJ | OPEN |
| SAL-076 | PK-14 | P1 | Auto en fiets van de zaak | §12.10 | SAL-030 | FISCAAL-PARAM | OPEN |
| SAL-077 | PK-14 | P1 | Loonregeling (cao-light) | §12.8 | SAL-030 | VRIJ | OPEN |
| SAL-084 | PK-18 | P1 | Onderzoek Digipoort (kosten, eisen, intermediairrol) voor SB-10 | §9.5 C | SB-1 | REGISSEUR | OPEN |
| SAL-088 | PK-18 | P1 | Ondertekend parameterpakket (SB-8) | §7.9 | SAL-003 | VRIJ | OPEN |
| SAL-063 | PK-18 | P1 | Ontwerp e-mailkanaal (verzendroute, afzender, PDF met wachtwoord, instemming, bevestiging, logboek, fouten; ook voor facturen) met sceptische review | §13.1.5 | SAL-065 | REGISSEUR | OPEN |
| SAL-064 | PK-18 | P1 | E-mailkanaal bouwen volgens SAL-063; loonstroken per e-mail | §13.1.5 | SAL-063, SAL-050 | VRIJ | OPEN |
| SAL-065 | PK-18 | P1 | Onderzoek PDF rechtstreeks uit de app (één opmaakbron, zonder `unsafe` of met besluit), PDF met wachtwoord | §13.1.5 | — | REGISSEUR | OPEN |
| RBAC-1 | — | P1 | Ontwerp fijnmazige rechten voor de hele software (rechten per handeling, rollen als bundels; onderzoek bestaande RBAC-bibliotheek; afscherming salarisrekeningen SB-17) | §5.1 | — | REGISSEUR | OPEN |
| SAL-085 | PK-19 | P2 | Digipoort-verzending | §9.5 C | SB-10 | EXTERN | OPEN |
| SAL-086 | PK-19 | P2 | LKV | §12.11 | SAL-033 | FISCAAL-PARAM | OPEN |
| SAL-087 | PK-19 | P2 | 30%-regeling en pseudo-eindheffing fossiele auto | §12.10–12.11 | SAL-076 | FISCAAL-PARAM | OPEN |
| SAL-090 | PK-19 | P2 | Import loonjournaalpost uit een extern salarispakket (CSV → memoriaal) | §10.9 | — | VRIJ (ook vóór SB-1) | OPEN |
| SAL-091 | PK-19 | P2 | AI-uitleg loonstrook en afwijkingen (prompts + evals) | §16 | SAL-050 | VRIJ | OPEN |
| SAL-095 | PK-19 | P2 | Telefoon: kerncijfers en akkoord verloning | §10.12 | SAL-032 | BESLUIT | OPEN |

### 22.3 Taakdetails P0

Elke taak: **Bron** (lees die eerst helemaal), **Bouwen**, **Klaar als** (toetsbaar), **Let op**.

#### SAL-001 — Parameterbestanden 2026 en 2027-prinsjesdag

**Bron:** Bijlage A en D (RV26 versie 2 + bijlage-xlsx, CB26 uitgave 4, HB26, ODB27-rekenvoorschriften
Prinsjesdagversie, Rijksoverheid WML, Stb. 2026, 279, ODB27 `TijdvakCodesAangifteBetaalDatums 2027.xlsx`).
**Bouwen:**
1. De bestanden uit §7.9 behalve `herleiding`, `bijzondere-beloningen`, `lkv`, `situaties`, `controles`,
   `looncomponenten` (die horen bij andere taken), plus `versies.csv` met de publicatiestatus per `(jaar, versie)`.
2. Waarden **via een script in `tools/`** uit het officiële xlsx waar dat bestaat; anders letterlijk uit de pdf met
   paginanummer in `bron`. `verificatie = te-valideren`.
3. Wat Bijlage A als `ONBEKEND` noemt, komt **niet** in het bestand.
4. `data/README.md`: contract van `data/loon/`.
5. Integriteitstest: BOM, `;`, gelijke kolommen, unieke sleutels, geen overlappende geldigheid per sleutel, elke
   `(jaar, versie)` staat in `versies.csv`.
**Klaar als:** bestanden en test groen; de regisseur heeft **alle** waarden tegen de bron gehouden en de rijen op
`geverifieerd` gezet (tweede controle). Pas dan is de taak `GOEDGEKEURD`.
**Let op:** RV26 **versie 2** (schijf 2 = 37,56%), CB26 **uitgave 4** (km € 0,25; arkg4 € 132.920). Expert-review:
ja (`data/`-contract).

#### SAL-002 — Codelijsten

**Bron:** GS27 (ODB27), voor vervallen codes GS26; CBS cao-codelijst. **Bouwen:** één CSV per codelijst met `jaar`,
`code`, `omschrijving`, `geldig_van`, `geldig_tot`, `bron`; vervallen codes (reden einde 31; cao-codes 1094, 3779,
3806, 8034) blijven met `geldig_tot`. **Klaar als:** een test vergelijkt elke enumeratie in
`Loonaangifte2027v2.0.xsd` met de CSV. **Let op:** expert-review ja.

#### SAL-003 — Crate en parameterlezer

**Bron:** §7.1, §7.9, §6.10; patroon `SCHEMA_ZZP` (`crates/boekhoud-app/src/boekhouding.rs:23`). **Bouwen:** crate
`crates/boekhoud-loon` (alleen `rust_decimal`, `serde`, `serde_json`, `quick-xml`); `Parameterset { jaar, versie,
publicatiestatus, inhoudshash }`; opvraagfuncties per symbool en leeftijdsgroep; fout `ParameterOntbreekt`;
canonieke JSON-serialisatie (gesorteerde sleutels, vaste `Decimal`-notatie) voor hashes. **Klaar als:** tests voor
ontbrekend jaar/symbool, twee versies, `voorlopig`, `ingetrokken`, grenzen 31-12/1-1 en 30-6/1-7, en een test die
faalt als de inhoud van een uitgebrachte versie verandert. **Let op:** nieuwe crate → expert-review ja.

#### SAL-004 — Componenten, controles, situaties

**Bron:** §6.5, §14, §11.1, SF-13. **Bouwen:** de drie CSV's met lezers. `controles.csv` krijgt alle P0-rijen van §14
met lege `gebruikerstekst`/`herstelactie` (SAL-059 vult ze), inclusief SC-52, SC-53, SC-58 en SC-59.
`situaties.csv` alleen met regels die SF-13 met bron vastlegt (S1–S9, status `te-valideren`; de 62-situatie volgens
SF-17b in P1). **Klaar als:** een eigen component van soort `REISKOSTEN_VRIJ` kan niet meetellen voor loon LB/PH; elke
situatie heeft een bron. **Let op:** expert-review ja.

#### SAL-005 — Grootboekrekeningen

**Bron:** Bijlage B; RA-03; BV49. **Bouwen:** rekeningen toevoegen (plaats volgens SB-14), `rgs_code` alleen als die
letterlijk in het RGS staat; btw-kolommen van loonrekeningen leeg maken; bevinding over 5900 in `VOORTGANG.md`.
**Klaar als:** rekeningen komen alleen bij het inrichten van salaris in een administratie; test op uniek nummer.

#### SAL-010 en SAL-011 — Migraties

**Bron:** §5.2, §6, §8.2, §9.3, §10.2–10.3; conventies `migrations/sqlite/001_basis.sql`; `docs/ROUTE-1.0.md` punt 5.
**Bouwen:**
1. Tabellen voor alle entiteiten (Nederlandse namen), elk met `administratie_id`, STRICT, geld `*_e4`, percentages
   als decimale tekst (§6.10), datums als tekst.
2. Geldigheid (`geldig_van`, `geldig_tot`) waar §6 die noemt.
3. `salaris_bevoegd` op de toewijzing (SAL-010).
4. **Onveranderlijkheid** via triggers: verloning vanaf `definitief` en haar resultaatregels; aangifte vanaf
   `verzonden`.
5. **Partiële unieke indexen**: één reguliere verloning per verloningsperiode (status ≠ `geannuleerd`); één actieve
   betaalopdracht per bron en soort; `verloning_boeking` uniek op `(verloning_id, rol)`.
6. Archieftriggers per tabel, met de uitzondering voor verwijderen wegens bewaartermijn op de documenttabel en de
   verzuimtabel (§18.4).
7. MySQL-variant, `omzetting.rs`, back-up, volledige export (BLOB's naar `documenten/`), aantallen-constanten in de
   migratietests.
**Klaar als:** migratietests SQLite en MySQL groen; triggertests (definitieve verloning wijzigen faalt; tweede
reguliere verloning faalt; tweede actieve betaalopdracht faalt); export bevat alle nieuwe tabellen.
**Let op:** expert-review **ja**. Afhankelijke taken wachten op `GOEDGEKEURD` (§22.1).

#### SAL-012 — Rechten, audit, export

**Bron:** §5, §10.10, §18. **Bouwen:** modules in `toegang.rs`, `data/rechten/rechtenmatrix.csv`,
`docs/RECHTEN-MATRIX.md` §3; evaluatie `salaris_bevoegd` (§5.2); elke salarisfunctie roept `controleer_en_log` aan;
weigering → auditregel `geweigerd`; voor BSN, ID-, verblijfsdocument en verzuimvelden alleen "gewijzigd" in
`auditlog_veld`; extra bevestiging bij export met salaristabellen (en ontsleuteling als SB-12 dat vraagt).
**Klaar als:** per module een rechtentest (toegestaan + geweigerd met auditregel); test dat een lezer geen salaris in
het menu krijgt (contractvlag); test dat `salaris_bevoegd = nee` een boekhouder de salarismodules ontneemt, de eigenaar niet, en buiten salaris niets verandert (SB-34, SB-35).
**Let op:** rechtenmodel en beveiliging → expert-review **ja**.

#### SAL-013 — Werkgeverinstellingen en geschiktheidscheck

**Bron:** §2.2, §6.2, §11.0. **Bouwen:** instellen en wijzigen met `geldig_van` en jaarversies; eerste
aangiftetijdvak; systematiek loon-in/loon-over; Aof-klasse (berekend uit t−2 of invoer met reden); Whk-terugval;
geschiktheidscheck als data (welke antwoorden blokkeren). **Klaar als:** tests: elfproef loonheffingennummer
(geldig, ongeldig, drie nullen); sector 52 geweigerd; kleine werkgever zonder beschikking rekent met de sectorpremie
en krijgt de melding; grote werkgever zonder beschikking blokkeert definitief maken.

#### SAL-014 — Medewerker, IKV, documenten, wizard, beginstanden

**Bron:** §6.3–6.4, §11.1, §11.6. **Bouwen:** aanmaken/wijzigen met geldigheid; documenten (opslag volgens SB-12);
BSN-elfproef; IKV-nummering; situatievragen → codes uit `situaties.csv`; wizard als één transactie "In dienst
nemen"; beginstanden per IKV alleen vóór de eerste definitieve verloning in dat jaar. **Klaar als:** tests: BSN
ongeldig; geen ID → anoniementarief-vlag; vreemdeling zonder vergunning → anoniementarief-vlag; loonheffingskorting
zonder ondertekende opgaaf geweigerd; beginstand na een definitieve verloning geweigerd; wijziging met terugwerkende
kracht geeft de vraag nabetaling/correctie.

#### SAL-019 — Tabelfixtures

**Bron:** §19.3. **Bouwen:** stel de officiële bestanden van de loonbelastingtabellen 2026 vast (maand en 4 weken,
wit en groen, alle kolommen; bijzondere beloningen) en die van 2027-prinsjesdag (ODB27 `lht_OSWO…zip`); download één
keer; leg URL, datum en SHA-256 vast; script in `tools/` dat ze omzet naar fixtures in
`crates/boekhoud-loon/tests/fixtures/`; commit de fixtures. **Klaar als:** het script reproduceert de fixtures
byte-gelijk uit de bronbestanden; de hashes staan in het logblok. **Let op:** kun je het officiële bestand voor 2026
niet vinden: `GEBLOKKEERD` en melden; nooit zelf een tabel genereren.

#### SAL-020 — Rekenkern LB/PH

**Bron:** RV26 h2, h4.3, h5 (letterlijk); §7.2–7.4, §7.11. **Bouwen:** afrondingsfuncties; L; X1 (incl. systematiek 2
boven Lmax en de marge rond Lmax/F); AHK, OUK, AOK, ARK met cumulatieve maxima en aftopvolgorde AOK→ARK→OUK→AHK;
tijdvakbedragen; groene tabel; anoniementarief; rekenpad. **Klaar als:** de tabeltest over **alle** rijen van de
maandtabellen wit en groen 2026 en 2027-prinsjesdag (fixtures SAL-019) is groen; boven Lmax max. € 0,01 verschil;
mutatietest aangetoond (één afronding veranderen → rood). **Let op:** gebruik geen getal uit dit document als
verwachting; expert-review ja.

#### SAL-021 — Premies en Zvw

**Bron:** HB26 h5–7, §14.1.2; CB26 tabel 9–12; SF-1, SF-2; §7.5, §7.7. **Bouwen:** VCR per werknemer over alle IKV's,
aanwas verdelen over de IKV's; jaarmaximum absoluut; geen heffingsruimte zonder tijdvakloon; Zvw cumulatief niet
negatief; AWf laag/hoog per tijdvak (zonder herziening); Aof, Wko, Whk; Zvw werkgever/inhouding; anoniem zonder
maximum. Volgens **SF-1** (algoritme §7.5: drie reeksen, tijdvakken per soort, overlap niet dubbel, plafond zonder
ophoging, evenredige verdeling over IKV's met SC-53) en **SF-2** (rekenkundig per fonds per IKV). **Klaar als:** tests
met alle voorbeelden die §7.5 noemt (verwachting letterlijk uit HB26, niet zelf berekend); daarnaast indiensttreding in
juli en halverwege de maand (10 × dagmaximum); twee IKV's bij één werknemer; < 21 jaar met 50 uur over twee IKV's;
AWf zonder contract = hoog; contractindicatie gewijzigd midden in het aangiftetijdvak (SF-10).

#### SAL-022 — Bijzondere beloningen

**Bron:** HB26 §9.3.6, RV26 h3, SF-3; fixtures SAL-019. **Bouwen:** `bijzondere-beloningen-<jaar>.csv` via het
script; jaarloon vorig jaar (alle IKV's samen, herleiding, nieuw in dienst); lager tabelbedrag; standaard +
verrekeningspercentage; machtiging lager percentage. **Klaar als:** tabeltest over alle rijen; de drie
jaarloonsituaties van HB26 (incl. 15 november / € 3.000 / € 24.000).

#### SAL-024 — WML en netto-opbouw

**Bron:** §7.3 R10–R13, §7.8; WML art. 6–13; SF-6, SF-11. **Bouwen:** WML-toets met parameters per leeftijd en datum;
blokkerend met ingevoerde uren, waarschuwing zonder; volgorde netto-inhoudingen; kolom 17 volgens het model;
betaalbedrag apart; werkgeverslasten. **Klaar als:** tests: precies op het minimum; 1 cent eronder met uren
(blokkerend) en zonder uren (waarschuwing); 1 juli-wissel; verjaardag in de periode; vakantiegeld telt niet mee;
voorschotverrekening alleen binnen de ruimte; kolom 17 = 3 − 7 − 15 − 16; SZW-FAQ voorbeeld 4–7 (SF-6, SF-11, met de
onafgeronde tussenwaarde); 2024 ma–vr 40 uur = 174 2/3 uur per maand; pensioeninhouding onder het WML toegestaan
(SF-8).

#### SAL-026 — P0-componenten

**Bron:** §12.1, §12.7 (P0-deel), SF-8. **Bouwen:** minimale pensioeninhouding (werknemer/werkgever % over grondslag
− franchise, max. pensioengevend loon; aftrekpost kolom 7); `REISKOSTEN_VRIJ` en `THUISWERK_VRIJ` met jaarmaximum per
eenheid; `BRUTO_CORRECTIE` met verplichte reden. **Klaar als:** tests voor elk component, inclusief WML-uitzondering
voor pensioen en "meer dan het vrijgestelde bedrag = loon".

#### SAL-030 — Verloningskern

**Bron:** §6.6–6.8, §7.3, §12.3, §14; SF-10. **Bouwen:** pure functie `bereken_verloning(invoer, parameters) ->
Uitkomst` met R1–R14, peildata uit §6.6a, aangiftetijdvak afgeleid uit de betaaldatum, vakantiegeld (reservering en
uitbetaling), P0-controles uit `controles.csv`, rekenpad, invoerhash. **Klaar als:** golden masters GM-1 t/m GM-3
(§19.2) met verwachte waarden uit een onafhankelijke bron; property-tests §19.2; de vier SF-10-tests uit §6.6a
(december betaald in januari: tabellen nieuw jaar, aangiftetijdvak januari, boekingsdatum 31 december; AOW op
18 januari; < 21 met 52/53 uur); SC-52 (cumulatief LB/PH per IKV ≥ 0).

#### SAL-040 — Loonjournaalpost

**Bron:** §10.2. **Bouwen:** `NieuweBoeking` uit de uitkomst met de mapping; verschilboeking voor een correctiereeks
(negatief verschil naar de andere kant); geen btw; geen namen; `verloning_bij_boeking`-weigering in
`Praktijk::storneer`; waarschuwing bij memoriaal op salarisrekeningen. **Klaar als:** property: altijd in balans;
correctiereeks geeft één verschilboeking met de boekingsdatum uit §8.6 (test: laatste gecorrigeerde periode open →
die periode; gesloten → eerste open periode erna); handmatige tegenboeking geweigerd met de tekst uit §10.2.

#### SAL-032 — Werkstroom verloning

**Bron:** §8.2–8.5, §8.8. **Bouwen:** statusmachine met rechten; één gebruiker / vier-ogen; `maak_verloning_definitief`
en `Opslag::bewaar_verloning_met_grootboek` volgens §8.8; invoerhash; terug naar concept bij gewijzigde invoer of
nieuwe parameterversie; annuleren; proefverloning met opruimen en melding. **Klaar als:** tests: definitief in een
gesloten periode faalt zonder enige wijziging; fout in stap 7 rolt alles terug; tweede reguliere verloning geweigerd;
na definitief niets te wijzigen (trigger én app); proefverloning raakt grootboek en cumulatieven niet.

#### SAL-035 — Correctiereeks en nabetaling

**Bron:** §8.6, SF-12. **Bouwen:** vraag nabetaling/correctie; nabetaling loon-in in de lopende verloning met de
tabelkeuze uit SF-12 (P0: tabel bijzondere beloningen en de verplichte tijdvaktabel × n met SC-59; de
herberekeningsmethode mag in P1, SAL-037); VCR-toevoeging van tijdvakken (§7.5); correctie met `vervangt_verloning_id`, automatische correcties van latere definitieve
perioden, één transactie, verschilboeking, correctieblok of nieuwe aangifte. **Klaar als:** golden masters:
(a) loonsverhoging per januari ontdekt in april als nabetaling; (b) fout uurloon in maart als correctie met
doorwerking naar april en mei; HB26 Vb 8 (6 × € 2.500 in april → 6 × € 300,00, verwachting uit HB26).

#### SAL-038 — Minimale uitdienst

**Bron:** §11.4 (P0), SF-13 (T6). **Bouwen:** einddatum + reden uit `codes-reden-einde.csv` (verplicht bij SrtIV 11, 13,
15; 2026 en later: 32/33/34, geen 31), pro rata, vakantiegeldsaldo, handmatige
vakantiedagen (bijzondere beloning + vakantiebijslag), vraag "ziek op de einddatum?" met blokkerende melding (SC-38),
start bewaartermijnklok. **Klaar als:** golden master GM-2 (uitdienst september) en de aangifte bevat datum en reden
einde.

#### SAL-031a–d — Aangiftebericht 2027

**Bron:** GS27 volledig, `Loonaangifte2027v2.0.xsd`. **Bouwen:** een module per aangiftejaar (alleen 2027 in P0);
a: structuur, identificatie, tijdvak, collectief deel met afronding §9.3; b: nominatief deel, nul- en nihilaangifte;
c: alle genummerde validatie- en consistentieregels als lokale controles, per regelgroep, met de lijst regelnummers in
het logblok; d: correctieblokken zelfde jaar en intrekking IKV. **Klaar als:** golden-master-aangiften valideren
tegen de XSD (aparte controle; zonder `xmllint`: NIET UITGEVOERD); per GS-regel minstens één negatieve test; het
reviewverslag noemt of de aangiften door de VTS zijn gehaald of dat dat niet is uitgevoerd.

#### SAL-033 — Aangifte-app

**Bron:** §9.3–9.5a, §9.8. **Bouwen:** aangifte opbouwen uit definitieve verloningen (per aangiftetijdvak); statussen
§9.5a; aangifteboeking (beide richtingen, tegenboeken bij vervanging); aansluiting; invulhulp in GS-volgorde met het
label uit §9.5 (geen "portaalvolgorde" zonder SAL-033x); XML opslaan; ontvangstbewijs en kenmerk invoeren.
Een door de gebruiker ingevoerd bedrag aan WKR-eindheffing gaat in de collectieve rubriek en in de aangifteboeking.
**Klaar als:** app-test: verloning → aangifte → aangifteboeking → XML → verzonden → onveranderlijk; vervangen
aangifte tegenboekt de aangifteboeking; `klaar` → `concept` bij een nieuwe definitieve verloning; property: mutatie
2200 + 2210 = saldo aangifte, ook met een eindheffingsbedrag.

#### SAL-034 — Betalingskenmerk

**Bron:** "Specificatie betalingskenmerk" (ODB27 Servicedocumenten); HB26 §13.1. **Bouwen:** kenmerk volgens §9.7;
test met de testset uit het document (loonaangifte-deel); vergelijking met het ingevoerde portaalkenmerk (SC-47);
IBAN van de Belastingdienst als parameter met bron. **Klaar als:** testset geslaagd; fout controlecijfer herkend;
afwijking blokkeert het betaalbestand. **Let op:** ontbreekt de testset voor de loonaangifte: `GEBLOKKEERD`, melden.

#### SAL-041 en SAL-042 — Betaalopdrachten en afletteren

**Bron:** §9.7, §10.3–10.4. **Bouwen:** opslag betaalopdracht(regel); `Overschrijving` uitbreiden met
`RmtInf/Strd/CdtrRefInf` en `PmtTpInf/CtgyPurp` (met tests); één actieve opdracht per bron en soort; intrekken met
reden; afletteren van batch en losse posten tegen opgeslagen opdrachten; afdracht op kenmerk. **Klaar als:** golden
pain.001; poging tot tweede opdracht geweigerd met de waarschuwing; afletteren via een camt.053-fixture met batch.
**Let op:** publieke struct in `boekhoud-bank` wijzigt → expert-review **ja**.

#### SAL-050 en SAL-051 — Documenten

**Bron:** §13, §17.4a; referentieontwerp en teksten uit SAL-059. **Bouwen:** afdrukroutes; loonstrook volgens het
ontwerp met de verplichte inhoud en de uitleg (oorzakenlijst en sjablonen); "Alle loonstroken afdrukken"; "verstrekt
op"; loonstaat en jaaropgaaf volgens de modellen; overige overzichten. **Klaar als:** test per document dat elk
verplicht veld aanwezig is (lijst §13.1.1 en §13.2 als testdata); test dat elke oorzaak uit §17.4a een tekst geeft;
Playwright-schermafdruk.

#### SAL-060 en SAL-062 — UI en meldingen

**Bron:** §15, §17, ontwerp en tekstenlijst uit SAL-059. **Bouwen:** routes, schermen, toestanden §17.6, "Hoe wij
rekenen", i18n; meldingen via het V024-patroon; dashboardkaart; WKR-jaarmelding. **Klaar als:** Vitest per scherm;
Playwright: geschiktheidscheck → werkgever → medewerker → verloning → definitief → betaalbestand → aangifte
(invulhulp) → loonstroken; axe zonder A/AA-fouten. **Let op:** contractwijziging → expert-review ja. Geen tekst of
indeling verzinnen die niet in SAL-059 staat.

#### SAL-080 — DGA

**Bron:** §12.9; HB26 §18.1, r. 11973–11985, 13719–13777, §8.2.2; SF-13 (S7, S8), SF-19. **Bouwen:** DGA-vlag;
verplichte verzekeringskeuze met de codes van S7/S8; Zvw-inhouding (SC-37); nulaangifte in maanden zonder loon;
gebruikelijkloontoets op de juiste grondslag; voorstel loonsverhoging; fictief loon als verloning `extra` op
31 december (of de einddatum), loontijdvak jaar, met de € 5.000-drempel (parameter met `geldig_van`, eerst in
`data/loon/`), de verhaalkeuze (§6.2; "niet verhalen" blokkeert tot SAL-079) en de boeking op R/C DGA. **Klaar als:**
golden master GM-1; de drie SF-19-tests uit §12.9; tests voor de drie maatstaven, deeltijd en de 13e
4-wekenperiode als aangiftetijdvak.

### 22.4 Taakdetails P1 en P2

De P1- en P2-taken krijgen hun detail (Bron, Bouwen, Klaar als, Let op) **na** de review van de P0-taken, zodat ze
op de gebouwde werkelijkheid aansluiten. De tabel in §22.2 en de hoofdstukken waarnaar ze verwijzen zijn tot dan de
specificatie. SAL-090 (import loonjournaalpost, `VRIJ`) heeft wel nu al detail:

#### SAL-090 — Import loonjournaalpost uit een extern salarispakket

**Bron:** §10.9; `docs/KOPPELINGEN.md` §3, §9 punt 5. **Bouwen:** CSV-import (kolommen: rekening, omschrijving,
debet, credit; optioneel kostenplaats) met een mappingtabel extern rekeningnummer → eigen rekening die per
administratie wordt bewaard; voorbeeldweergave; boeken als memoriaal na akkoord; controle debet = credit; dezelfde
import twee keer wordt herkend (hash van het bestand).
**Klaar als:** tests: ongelijke post geweigerd, onbekende rekening vraagt mapping, dubbele import herkend.
**Let op:** geen persoonsgegevens importeren; alleen totalen per rekening. Migratie voor de mappingtabel →
expert-review ja.

---

## Bijlage A — Parameters 2026 en 2027 met bron

**Status van alle waarden: `TE VALIDEREN`.** Ze zijn op 20-10-2026 door onderzoeksagenten letterlijk in de genoemde
officiële bron gelezen, maar nog niet door een tweede controle gegaan (`CLAUDE.md` §6.1 punt 3). Ze worden in
SAL-001 vanuit de bron (bij voorkeur het officiële xlsx) in `data/loon/` gezet — **niet** uit deze tabel
overgetypt. "Letterlijk" = de waarde staat zo in de bron.

### A.1 Tariefschijven loonbelasting/premie volksverzekeringen 2026 (RV26 tabel 2; CB26 tabel 1)

| Groep | Schijf 1 | Schijf 2 | Schijf 3 | c2 / c3 |
|---|---|---|---|---|
| Jonger dan AOW | € 0 – 38.883: 35,75% | € 38.884 – 78.426: 37,56% | > € 78.426: 49,50% | 13.900 / 28.752 |
| AOW+, geboren ≤ 1945 | € 0 – 41.123: 17,85% | € 41.124 – 78.426: 37,56% | > € 78.426: 49,50% | 7.340 / 21.351 |
| AOW+, geboren ≥ 1946 | € 0 – 38.883: 17,85% | € 38.884 – 78.426: 37,56% | > € 78.426: 49,50% | 6.940 / 21.792 |

Samenstelling schijf 1 (< AOW): LB 8,10%, AOW 17,90%, Anw 0,10%, Wlz 9,65% (CB26). AOW-leeftijd 67 voor 2024–2027
(HB26 §2.3.2). Lv = € 54; Lmax = € 133.110; F: kwartaal 4, maand 12, 4 weken 13, week 52, dag 260 (RV26 tabel 1a/1b).
**Let op:** RV26 versie 1 had een typefout in schijf 2 (35,76); versie 2 is 37,56.

### A.2 Heffingskortingen 2026 (RV26 tabel 3–6, 13; CB26 tabel 2a/2b)

| Symbool | < AOW | AOW+ |
|---|---|---|
| ahkm1 / ahkg1 / a3 / ahka1 | € 3.115 / € 29.736 / € 78.426 / 0,06398 | € 1.556 / € 29.736 / € 78.426 / 0,03195 |
| oukm1 / oukg1 / oukg2 / ouka1 | n.v.t. | € 2.067 / € 46.002 / € 59.782 / 0,15000 |
| aok1 | n.v.t. | € 540 |
| arko1 / arko2 / arko3 / arka1 | 0,08324 / 0,31009 / 0,01950 / 0,06510 | 0,04156 / 0,15483 / 0,00974 / 0,03250 |
| arkg1 / arkg2 / arkg3 / arkg4 | € 11.965 / € 25.845 / € 45.592 / € 132.920 | idem |
| arkm1 / arkm2 / arkm3 (cumulatief) | € 996 / € 5.300 / € 5.685 | € 498 / € 2.647 / € 2.840 |
| Jonggehandicaptenkorting (jaar; maand; 4 weken) | € 923; € 76,92; € 71,00 | € 462; € 38,50; € 35,54 (462/F rekenkundig, RV26 §5.1) |

**Let op:** CB26 noemt de opbouwmaxima van de arbeidskorting **per traject** (996 / 4.304 / 385), RV26 **cumulatief**;
gebruik RV26 in de formule. arkg4 was in CB26 uitgave 1 abusievelijk € 132.290.

### A.3 Bijzondere tarieven 2026 (RV26 h4; CB26)

| Soort | Waarde |
|---|---|
| Anoniementarief | 52% |
| Eindheffing enkelvoudig / tabeltarief (< AOW, belasting- en premieplichtig, eerste schijf) | 35,75% / 55,60%; bij toegepaste loonheffingskorting en een jaarloon tot € 8.714: 0% (CB26 tabel 5.1). 52% / 108,30% alleen bij anonieme werknemers (tabel 5.5). Alle tabellen 5.x–6.x komen als parameter |
| Eindheffing WKR (vrije ruimte overschreden) | 80% |

### A.4 Premies werknemersverzekeringen en Zvw 2026 (CB26 tabel 9–12; HB26 h7–8)

| Soort | 2026 |
|---|---|
| AWf laag / hoog | 2,74% / 7,74% |
| Aof laag (kleine werkgever) / hoog | 6,27% / 7,63% |
| Opslag Wko | 0,50% |
| Ufo (overheid, niet ondersteund) | 0,68% |
| Whk | Per werkgever (beschikking); sectorpremie kleine werkgever CB26 tabel 10 |
| Gemiddeld premieloon (grens kleine werkgever = 25 ×) | € 43.300 → klein ≤ € 1.082.500 (premieloon 2024) |
| Maximum premieloon / maximum bijdrageloon Zvw | jaar € 79.409,00; maand € 6.617,41; 4 weken € 6.108,38; kwartaal € 19.852,25; week € 1.527,09; dag € 305,41 (premie-dagbedrag; **niet** het maximumdagloon voor uitkeringen, SF-9) |
| Zvw werkgeversheffing / ingehouden bijdrage | 6,10% / 4,85% |

### A.5 WKR en vrijstellingen 2026 (CB26 tabel 12–13, uitgave 4; HB26 h10, h22)

| Soort | 2026 |
|---|---|
| Vrije ruimte | 2,00% tot € 400.000 loonsom; 1,18% daarboven |
| Vrije ruimte 2027 (eerste schijf) | 2,16% (NB26 §16.5, Belastingplan 2025) |
| Reiskosten | € 0,25 per km (met terugwerkende kracht per 1-1-2026; was € 0,23) |
| Thuiswerkvergoeding | € 2,45 per dag |
| Verhuiskosten | € 7.750 |
| Producten eigen bedrijf | 20%, max. € 500 (afschaffing 2027 voorgesteld in BP2027) |
| Maaltijd / huisvesting (normbedragen) | € 4,05 per ontbijt, lunch of diner / € 7,00 per dag |

### A.6 Auto, fiets, DGA, expat 2026 (CB26; NB26)

| Soort | 2026 |
|---|---|
| Bijtelling DET ≥ 2017 / < 2017 / ouder dan 16 jaar (waarde economisch verkeer) | 22% / 25% / 35% |
| Nul-emissie DET 2026 | 4 procentpunt korting tot een cap van € 30.000 (waterstof/zonnecel geen cap); DET 2027: 2% korting (NB26) |
| Fiets van de zaak | 7% van de consumentenadviesprijs |
| Gebruikelijk loon (minimum) | € 58.000 |
| 30%-regeling | max. 30%, max. 5 jaar; salarisnorm € 48.013 (< 30 jaar met master € 36.497); grondslag tot WNT-norm € 262.000; **27% vanaf 2027** |
| Pseudo-eindheffing fossiele auto (vanaf 2027) | 12% van de cataloguswaarde **per jaar**, per (gedeeltelijke) maand 1/12 (NB26 §16.2, r. 575–590; overgangsrecht einddatum tegenstrijdig) |

### A.7 LKV 2026 (CB26 tabel 15)

| LKV | Per verloond uur | Max. per jaar | Max. jaren |
|---|---|---|---|
| Arbeidsgehandicapte werknemer | € 3,05 | € 6.000 | 3 |
| Herplaatsen arbeidsgehandicapte | € 3,05 | € 6.000 | 1 |
| Doelgroep banenafspraak | € 1,01 | € 2.000 | zolang in dienst en in het register; geen doelgroepverklaring meer (2026) |
| Oudere werknemer (alleen overgangsrecht, in dienst vóór 1-1-2024) | € 3,05 | € 6.000 | 3 |

### A.8 Minimumloon (Rijksoverheid; WML art. 8; Stb. 2026, 279)

| Leeftijd | per 1-1-2026 | per 1-7-2026 |
|---|---|---|
| 21+ | € 14,71 | € 14,99 |
| 20 | € 11,77 | € 11,99 |
| 19 | € 8,83 | € 8,99 |
| 18 | € 7,36 | € 7,50 |
| 17 | € 5,81 | € 5,92 |
| 16 | € 5,07 | € 5,17 |
| 15 | € 4,41 | € 4,50 |

Jeugdstaffel per 1-1-2027 (Stb. 2026, 279): 20 jaar 87,5%; 19 jaar 75%; 18 jaar 62,5%; 17 jaar 50%; 16 jaar 40%;
15 jaar 30%. Bedrag 21+ per 1-1-2027: `ONBEKEND`. Minimumvakantiebijslag 8% (WML art. 15).

### A.9 Overige

| Soort | Waarde | Bron |
|---|---|---|
| Transitievergoeding maximum 2026 | € 102.000 of één jaarsalaris als dat hoger is | BW 7:673 lid 2 |
| Boete ontbreken ID-kopie | tot € 6.709 | HB26 §2.2 |
| Boete te late ziekmelding UWV | tot € 455 | ZW art. 38 lid 3 |
| Maximaal pensioengevend loon | € 137.800 (bevriezing 2027–2032 voorgesteld in BP2027) | CB26 tabel 12 |
| Fiscale minimumfranchise pensioen | € 19.172 (geen standaard voor een fonds) | CB26 tabel 12 |
| Gebruikelijkheidstoets WKR | tot € 2.400 per persoon per jaar | HB26 r. 3127–3136 |
| Fictief loon DGA: drempel | geen fictief loon bij geen loon en gebruikelijk loon ≤ € 5.000 | HB26 §18.1 |
| Maximum dagloon voor uitkeringen (Wfsv art. 17 lid 1, tweede volzin) | 01-01-2026 € 304,25 (HOOG, 1/261 × € 79.409,25); 01-07-2026 € 309,91 (MIDDEL, `te-valideren`); 2027 `ONBEKEND` (**SF-9**). Niet hetzelfde als het premie-dagbedrag € 305,41 (A.4) | REG26 art. III en toelichting; MED-JUL26 |

### A.10 Voorlopig 2027 (Prinsjesdagversie ODB27, 15-09-2026 — **niet definitief**)

Schijf 1 36,23% tot € 39.247; schijf 2 38,16% tot € 78.426; schijf 3 49,50%; AOW+ schijf 1 18,33%; AHK € 3.154
(afbouw vanaf € 30.910, 6,638%); arbeidskorting max. € 5.929 (arkg4 € 138.910); ouderenkorting € 1.993
(€ 46.577–€ 59.864); AOK € 547; jonggehandicaptenkorting € 935; Lmax € 139.050. Bron: `1_rekenvoorschriften LH
2027_prinsjesdagversie_15sept2026.xlsx` in ODB27. Deze waarden worden alleen als versie `2027-prinsjesdag` met status
`voorlopig` opgenomen (§7.9 regel 3).

---

## Bijlage B — Voorgestelde grootboekrekeningen

Bestaande rekeningen (geen wijziging behalve de btw-kolom): 2200 Loonbelasting te betalen · 2210 Premies
werknemersverzekering · 2490 Voorzieningen pensioenverplichtingen · 5000 Lonen - brutosalaris · 5010 Premies sociale
verzekeringen werkgever · 5020 Overige personeelskosten · 5100 Eten/drinken/verzorging personeel · 5110
Bedrijfskantine en representatie personeel · 5200 Uitkeringen ziekteverzuim · 5300 Vakantiegeld - opbouw · 5310
Eindejaarsuitkeringen.

**Bestaand nummer met een nieuwe betekenis (besluit OPEN-14, 13-11-2026):** 5130 heette in de MKB-uitbreiding
*Personeelskosten - bedrijfsauto regeling* (bijtelling); het heet nu **Eigen bijdrage auto van de zaak** (kosten, RGS
`WBedAut`, `te-valideren`) en ontvangt credit de eigen bijdrage van de werknemer (looncomponent `AUTO_EIGEN_BIJDRAGE`)
als vermindering van de autokosten, niet meer op 2209. De bijtelling zelf is loon in natura en wordt niet geboekt
(§10.2). 5130 staat daarom ook in `grootboekschema-salaris.csv`, zodat het inrichten van salaris de rekening aanmaakt
in een administratie zonder MKB-uitbreiding. Staat 5130 er al onder de oude naam, dan legt het inrichten de rekening
ter beoordeling voor (SB-14). De keuze "of opbrengst" van §10.2 is nog niet gebouwd.

**Bestaand nummer dat het salarisbestand meeneemt (SB-25, SALARIS-APP-8):** **2300 Rekening-courant DGA (schuld)**
(passief) staat in de MKB-uitbreiding (V207 taak 5c) met RGS-code `BSchOvsRcb`; die code staat niet letterlijk in
`data/rgs/` en blijft daarom in het salarisbestand leeg (`ONBEKEND`). Het salarisbestand neemt de rekening op onder
dezelfde naam en soort, zodat het inrichten van salaris haar aanmaakt in een administratie zonder MKB-uitbreiding en
een MKB-administratie haar niet opnieuw krijgt. De rekening ontvangt het nettoloon van een DGA die via de
rekening-courant wordt betaald (SB-27) en, aan de debetzijde, de heffing over fictief loon (SB-25, §12.9). Zonder
2300 weigert het boeken van die posten met een Nederlandse melding.

**Nieuw (besluit SB-14; nummers vrij gecontroleerd in beide schema's op 20-10-2026; RGS-code `ONBEKEND` tot SAL-005
die letterlijk uit referentiegrootboekschema.nl haalt):**

| Nr | Naam | Soort | Gebruik |
|---|---|---|---|
| 2202 | Netto lonen te betalen | passief | §10.2–10.4 |
| 2204 | Reservering vakantiegeld | passief | §12.3 |
| 2206 | Reservering vakantiedagen | passief | §12.4 (instelling) |
| 2207 | Reservering eindejaarsuitkering / 13e maand | passief | §12.3 |
| 2208 | Pensioenpremies te betalen | passief | §12.7 |
| 2209 | Loonbeslag en overige inhoudingen te betalen | passief | §12.5 |
| 5012 | Werkgeversheffing Zvw | kosten | §10.2 |
| 5015 | Pensioenpremie werkgever | kosten | §12.7 |
| 5021 | Vrijgestelde vergoedingen (WKR gericht en nihil) | kosten | §12.1–12.2 |
| 5022 | Eindheffing werkkostenregeling | kosten | §12.2 (P0: bedrag via de aangifteboeking) |
| 5025 | Afrondingsverschillen loonaangifte | kosten | §9.3 |
| 5301 | Vakantiedagen - opbouw | kosten | §12.4 |
| 5130 | Eigen bijdrage auto van de zaak | kosten | §10.2, OPEN-14: in het salarisbestand opgenomen; bestaand nummer in de MKB-uitbreiding (zie hierboven) |

**Opmerking:** 5900 "Laden socialezekerheidspremies werknemers" heeft een onduidelijke naam en dezelfde
RGS-hoofdgroep als 5010; SAL-005 meldt dit als bevinding (niet stil wijzigen).

---

## Bijlage C — User stories

Format zoals `USER-STORIES.md`. Voorstel voor een nieuwe epic **L — Salaris** (na SB-1 over te nemen).

### US-L1 — Eerste werknemer inrichten
> *"Ik neem voor het eerst iemand in dienst en wil weten wat ik moet regelen, zodat ik niets vergeet."*

**Acceptatiecriteria:**
1. Het product legt uit hoe ik me aanmeld als werkgever en welke brieven ik krijg; zonder loonheffingennummer kan ik
   het eerste loon wel berekenen en betalen, maar nog geen aangifte doen.
2. De wizard vraagt ID-kopie, opgaaf gegevens en contract, en zegt per document waarom het nodig is.
3. Zonder ID-kopie zie ik dat het anoniementarief (52%) geldt.
4. Een salaris onder het minimumuurloon wordt geweigerd met het tekort per uur als de uren zijn ingevoerd; bij een vast
   maandloon zonder uren krijg ik een waarschuwing (§7.8).

### US-L2 — Maandelijks verlonen
> *"Ik wil elke maand in een paar minuten de salarissen klaarzetten, zodat iedereen op tijd betaald wordt."*

**Acceptatiecriteria:**
1. Ik zie per medewerker wat er anders is dan vorige maand en waarom.
2. Blokkerende controles houden goedkeuren tegen; waarschuwingen kan ik met reden accepteren.
3. Na definitief maken staat de journaalpost in het grootboek en is de verloning niet meer te wijzigen.
4. Ik krijg één betaalbestand voor alle nettolonen; de afdracht aan de Belastingdienst volgt apart, na de aangifte.

### US-L3 — Loonaangifte doen
> *"Ik wil de loonaangifte juist en op tijd doen, zodat ik geen boete krijg."*

**Acceptatiecriteria:**
1. Het product toont de uiterste datum per tijdvak uit de officiële lijst.
2. De aangifte sluit aan op het grootboek; bij een verschil kan ik niet verzenden.
3. Met de invulhulp kan ik de aangifte in Mijn Belastingdienst Zakelijk overnemen (tot 10 dienstverbanden).
4. Het product verstuurt niets zonder mijn bevestiging.

### US-L4 — Fout herstellen
> *"Ik ontdek in april dat ik in maart een verkeerd uurloon heb ingevoerd, en wil dat netjes herstellen."*

**Acceptatiecriteria:**
1. Ik maak een correctie voor maart; het product rekent maart opnieuw (en april als die al definitief is) en toont de
   verschillen. (Een loonsverhoging met terugwerkende kracht is geen fout maar een nabetaling, §8.6 A.)
2. Het grootboek krijgt een verschilboeking met verwijzing; niets wordt overschreven.
3. De correctie komt in de eerstvolgende aangifte (of een nieuwe aangifte als de termijn nog loopt).
4. De medewerker krijgt het verschil op de volgende loonstrook.

### US-L5 — Directeur-grootaandeelhouder
> *"Als DGA wil ik mijn eigen salaris verlonen en weten of het voldoet aan het gebruikelijk loon."*

**Acceptatiecriteria:**
1. Het product vraagt mijn verzekeringssituatie en kiest die niet voor mij.
2. Ik zie de toets op de drie maatstaven met het normbedrag van het jaar en de bron.
3. In een maand zonder loon maak ik met één klik een nulaangifte (mijn dienstverband loopt door).
4. Ligt mijn loon onder het gebruikelijk loon, dan stelt het product in november voor het loon te verhogen, en verwerkt
   het in december het fictieve loon na mijn bevestiging.

### US-L6 — Loonstrook begrijpen
> *"Als werkgever wil ik een medewerker kunnen uitleggen waarom zijn netto lager is dan vorige maand."*

**Acceptatiecriteria:**
1. Bij elk bedrag zie ik "Waarom dit bedrag?" met de tabel, de grondslag en de bron.
2. Het verschil met vorige maand staat in gewone taal op de loonstrook.
3. Geen AI nodig; met AI aan is de tekst vriendelijker, maar staan er geen andere bedragen in.

### US-L7 — Ziekte
> *"Als een medewerker ziek is, wil ik het loon goed doorbetalen en geen termijn missen, zonder medische gegevens
> vast te leggen."*

**Acceptatiecriteria:**
1. Er is geen veld voor diagnose of reden.
2. Het loon volgt de regeling (wachtdagen, percentage, minimaal WML in jaar 1).
3. Ik krijg meldingen voor week 6, 8, 42, 52 en 93.

### US-L8 — Jaarwerk
> *"Ik wil het salarisjaar goed afsluiten, zodat januari zonder verrassingen begint."*

**Acceptatiecriteria:**
1. Een checklist leidt me door tabellen, beschikkingen, WKR, jaaropgaven en aansluitingen.
2. Ik zie per medewerker wat er per 1 januari verandert (bruto en netto).
3. Zonder definitieve tabellen voor het nieuwe jaar kan ik geen januari-verloning definitief maken.

---

## Bijlage D — Bronnen

### D.1 Officieel (fiscaal)

| Code | Document | URL |
|---|---|---|
| RV26 | Rekenvoorschriften geautomatiseerde loonadministratie 2026, uitgave januari 2026, versie 2 | https://download.belastingdienst.nl/belastingdienst/docs/rekenvoorschriften_voor_geautomatiseerde_loonadministratie_lh991z62fd.pdf |
| RV26-bijlage | Bijlage parameters (pdf, xlsx) | https://download.belastingdienst.nl/belastingdienst/docs/bijlage_rekenvoorschr_voor_geauto_loonadm_pdf_lh991b61fd.pdf |
| CB26 | Tarieven, bedragen en percentages loonheffingen vanaf 1 januari 2026, uitgave 4 (25-06-2026) | https://download.belastingdienst.nl/belastingdienst/docs/bijlage-nieuwsbrief-loonheffingen-2026-lh2091b64fd.pdf |
| HB26 | Handboek Loonheffingen 2026 (maart 2026) | https://download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t61fd.pdf |
| NB26 | Nieuwsbrief Loonheffingen 2026, uitgave 2 (24-12-2025) | https://download.belastingdienst.nl/belastingdienst/docs/nieuwsbrief-loonheffingen-2026-lh2091t62fd.pdf |
| NB27 | Nieuwsbrief Loonheffingen 2027, uitgave 1 (19-08-2026) | https://download.belastingdienst.nl/belastingdienst/docs/nieuwsbrief-loonheffingen-2027-lh2091t71fd.pdf |
| ODB27 | Loonheffingen Aangifte 2027 v1.5 (GS27 v2.0, XSD, rekenvoorschriften Prinsjesdagversie, tijdvakdatums, model loonstaat, model jaaropgaaf, model opgaaf gegevens, specificatie betalingskenmerk, VTS) | https://odb.belastingdienst.nl/documentatie/loonheffingen-aangifte-2027v1-5/ |
| VTS | ValidatieTestService | https://vts.belastingdienst.nl/TestWeb |
| Tabellen | Loonbelastingtabellen (download) | belastingdienst.nl/tabellen (index via de Belastingdienst) |

### D.2 Officieel (wet en overheid)

| Code | Document | URL |
|---|---|---|
| Wet LB | Wet op de loonbelasting 1964 | https://wetten.overheid.nl/BWBR0002471/ |
| BW7 | Burgerlijk Wetboek Boek 7 (626, 629, 634–642, 655, 668, 668a, 673, 628a, 646, 692) | https://wetten.overheid.nl/BWBR0005290/ |
| WML | Wet minimumloon en minimumvakantiebijslag | https://wetten.overheid.nl/BWBR0002638/ |
| WML-bedragen | Bedragen minimumloon 2026 | https://www.rijksoverheid.nl/onderwerpen/minimumloon/bedragen-minimumloon/bedragen-minimumloon-2026 |
| Stb. 2026, 279 | Jeugdstaffel per 1-1-2027 | https://zoek.officielebekendmakingen.nl/stb-2026-279.html |
| ZW | Ziektewet (art. 29, 38) | https://wetten.overheid.nl/BWBR0001888/ |
| WIA | Wet WIA (art. 64) | https://wetten.overheid.nl/BWBR0019057/ |
| Procesgang | Regeling procesgang eerste en tweede ziektejaar | https://wetten.overheid.nl/BWBR0013540/ |
| AP-beleidsregels | Verwerking persoonsgegevens gezondheid zieke werknemers | https://wetten.overheid.nl/BWBR0037896/ |
| UAVG | Uitvoeringswet AVG | https://wetten.overheid.nl/BWBR0040940/ |
| Rv | Wetboek van Burgerlijke Rechtsvordering (475a–475h, 475da, 476a, 476b, 477a, 478) | https://wetten.overheid.nl/BWBR0001827/ |
| Wav | Wet arbeid vreemdelingen | https://wetten.overheid.nl/BWBR0007149/ |
| WFW | Wet flexibel werken | https://wetten.overheid.nl/BWBR0011173/ |
| Wet AVV | Wet op het algemeen verbindend verklaren van cao's | https://wetten.overheid.nl/BWBR0001987/ |
| Wet Bpf | Wet verplichte deelneming in een bedrijfstakpensioenfonds 2000 | https://wetten.overheid.nl/BWBR0012092/ |
| Wtp | Pensioentransitie | https://www.rijksoverheid.nl/actueel/nieuws/2026/07/02/belangrijke-periode-voor-pensioentransitie-breekt-aan |
| Transitievergoeding | Rijksoverheid vraag en antwoord | https://www.rijksoverheid.nl/documenten/vraag-en-antwoord/ontslag/hoe-hoog-is-de-transitievergoeding-als-ik-word-ontslagen |
| Flexwerk | Wet meer zekerheid flexwerkers | https://www.rijksoverheid.nl/actueel/nieuws/2026/07/08/meer-zekerheid-voor-mensen-met-een-flexcontract |
| Loontransparantie | Wetsvoorstel 36.949 | https://www.eerstekamer.nl/wetsvoorstel/36949_wet_implementatie_richtlijn ; https://zoek.officielebekendmakingen.nl/kst-36949-2.html |
| Opbouw minimumloon | Wat telt mee | https://www.rijksoverheid.nl/documenten/vraag-en-antwoord/minimumloon/opbouw-mininumloon |

### D.3 Secundair (alleen voor 2027-voorstellen; geen basis voor een waarde in `data/`)

TaxLive (https://www.taxlive.nl/nl/documenten/nieuws/prinsjesdag-2026-wijzigingen-in-de-loonbelasting/), Loyens &
Loeff, Grant Thornton, Salaris Vanmorgen (Belastingplan 2027).

### D.4 Concurrentie (C-nummers in §4)

C1 https://www.employes.nl/tarieven/ · C2 https://www.employes.nl/salarisadministratie/ · C3 https://www.employes.nl/
· C4 https://www.nmbrs.com/nl · C5 https://www.nmbrs.com/nl/business/tarieven · C6 https://www.loket.nl/functionaliteiten/salaris
· C7 https://bedrijfssoftwaregids.nl/blog/beste-loonadministratie-software-2026/ · C8 https://www.jortt.nl/salarisadministratie/
· C9 https://www.exact.com/nl/producten/salaris/salarisadministratie · C10 https://www.exact.com/nl/accountancy/salaris/features-en-prijzen
· C11 https://www.afas.nl/payroll · C12 https://www.snelstart.nl/boekhouders-en-accountants/functies/salarisadministratie
· C13 https://www.snelstart.nl/koppelingen/loket · C14 https://bedrijfssoftwaregids.nl/blog/loket-nl-review-2026/
· C15 https://bedrijfssoftwaregids.nl/blog/nmbrs-vs-afas-payroll-2026/ · C16 https://www.e-boekhouden.nl/koppelingen/salarissoftware
· C17 https://www.moneybird.com/features/integrations/payroll/ · C18 https://helpcenter.moneybird.nl/nl/articles/207386-salarisadministratie
· C19 https://rompslomp.nl/koppelingen · C20 https://www.moneymonk.nl/ · C21 https://www.loon.nl/
· C22 https://support.nmbrs.nl/hc/nl/articles/31036578717714-Nmbrs-aanpassingen-2026 · C23 https://www.employes.nl/koppelingen/
· C24 https://www.informer.nl/koppelingen/salarisadministratie/nmbrs · C25 https://nl.trustpilot.com/review/employes.nl
· C26 https://www.salarisvanmorgen.nl/2019/06/25/de-salarisadministratie-koppelen-of-integreren-met-de-boekhouding/
· C28 https://www.accountancyvanmorgen.nl/?p=15749 · C34 https://nl.trustpilot.com/review/www.nmbrs.com
· C36 https://www.ordio.com/nl/insights/ratgeber/payroll-software

Concurrentieclaims zijn **marketing van de leverancier** tot ze getest zijn; niets is getest.

---

## Bijlage E — Woordenlijst

| Term | Betekenis |
|---|---|
| AWf | Algemeen Werkloosheidsfonds; premie laag of hoog (WW) |
| Aof | Arbeidsongeschiktheidsfonds (WAO/WIA); premie laag (kleine werkgever) of hoog |
| Bijzondere beloning | Eenmalige of jaarlijkse beloning (vakantiegeld, bonus, 13e maand); eigen tabel |
| DGA | Directeur-grootaandeelhouder |
| GS | Gegevensspecificaties aangifte loonheffingen (per jaar) |
| IKV | Inkomstenverhouding: de eenheid in de loonaangifte; in de UI "dienstverband" |
| LB/PH | Loonbelasting/premie volksverzekeringen |
| LKV | Loonkostenvoordeel |
| Loonheffingen | LB/PH + premies werknemersverzekeringen + Zvw |
| Loonstaat | Verplichte administratie per IKV per jaar (model loonstaat) |
| Rekenpad | Vastgelegde stappen waarmee de kern een bedrag berekende |
| VCR | Voortschrijdend cumulatief rekenen |
| Whk | Werkhervattingskas (WGA + ZW-flex), gedifferentieerde premie |
| Wko | Wet kinderopvang, opslag op Aof |
| WKR | Werkkostenregeling |
| WML | Wettelijk minimumloon (per uur) |
| Zvw | Zorgverzekeringswet: werkgeversheffing of ingehouden bijdrage |


---

## Bijlage F — Verslag van de reviews

Op 20-10-2026 hebben vier aparte, sceptische review-agenten het concept van dit document gelezen (alleen lezen, geen
wijzigingen): **technisch** (architectuur, code-verwijzingen, bouwbaarheid door een AI-bouwagent), **fiscaal**
(loonheffingen, getoetst aan RV26, CB26, HB26, NB26/27, GS27 en de ODB-bestanden), **arbeidsrecht en privacy**
(getoetst aan de wetteksten van wetten.overheid.nl) en **gebruiksgemak en product**. Alle bevindingen volgden het
format van `CLAUDE.md` §8.4. De regisseur heeft ze daarna verwerkt.

### F.1 Wat de reviewers bevestigden

Dit zijn uitspraken van review-agents, niet van een tweede, onafhankelijke controle. **Alle waarden in Bijlage A
blijven `te-valideren`** (`CLAUDE.md` §6.1 en §0.7 D8) tot ze bij de bouw letterlijk tegen de bron zijn gecontroleerd;
een getal wordt nooit uit deze tabel overgetypt (SAL-001).

- **Fiscaal:** volgens de review-agents komen de waarden in Bijlage A.1, A.2, A.4–A.7 en A.10 en de rekenregels van
  §7.4 overeen met de bronnen (gelezen, niet als `geverifieerd` vastgelegd); de definitie kleine werkgever, de grens van 10 IKV's, de bewaartermijnen, de jaaropgaafvelden, de drie
  maatstaven van het gebruikelijk loon, de eigen bijdrage auto en het betalingskenmerk (posities, gewichten, 4-weken-
  codes 71–83, nog geldig in 2027) kloppen.
- **Arbeidsrecht:** BW 7:626, 7:629 lid 1/9/10, 7:640–642, 7:668, 7:668a, 7:673 lid 2, WML art. 15–17, Rv 475d en 478,
  ZW art. 38, WIA art. 64, de Regeling procesgang, de AP-veldenlijst en de bewaartermijnen kloppen.
- **Technisch:** alle code-verwijzingen (`grootboek.rs:182`, `storneer`, `boeken.rs:403`, `activa.rs:836`,
  `pain001.rs:75`, `domain.rs:26`, `camt.rs:114`, `toepassing.rs:37`, `boekhouding.rs:23`, `verkoop.rs:3–8`,
  `Frame.tsx`, `route.ts`, migratie 031 als eerste vrije nummer) kloppen; `quick-xml` 0.42.0 zit al in de workspace.

### F.2 Bevindingen en verwerking

Ernst: C = CRITICAL, H = HIGH, M = MEDIUM, L = LOW. Status: `RESOLVED` = verwerkt in dit document; `REPORTED` = als
open punt of besluit vastgelegd (§20).

| # | Review | Ernst | Bevinding (kort) | Status | Waar verwerkt |
|---|---|---|---|---|---|
| 1 | Gebruik | C | Eerste loon geblokkeerd zonder loonheffingennummer en Whk-beschikking | RESOLVED | §11.0, §14 SC-03/04/05 |
| 2 | Fiscaal + Gebruik | H | Nul- en nihilaangifte verwisseld voor de DGA | RESOLVED | §9.4, §12.9, US-L5 |
| 3 | Fiscaal | H | DGA zonder verzekeringsplicht: Zvw-inhouding ontbrak | RESOLVED | §3.2, §12.9, SC-37 |
| 4 | Fiscaal | H | Fictief loon DGA niet verwerkt; toetsgrondslag onjuist | RESOLVED | §12.9, SAL-080 |
| 5 | Fiscaal + Recht | H | Ontbrekende verblijfs-/tewerkstellingsvergunning moet tot anoniementarief leiden; verkeerde grondslag Wav | RESOLVED | §3.1, §6.3, §11.1, SC-13, §18.4 |
| 6 | Fiscaal | H | VCR per IKV in plaats van per werknemer; jaarmaximum, Zvw niet negatief | RESOLVED | §3.2, §6.8, §7.5, SAL-021 |
| 7 | Fiscaal + Recht | H | Transitie- en aanzegvergoeding: groene tabel, eigen IKV code 62, geen premies | RESOLVED | §3.5, §6.4, §11.3, §11.4 |
| 8 | Fiscaal | H | Terugwerkende loonwijziging is nabetaling (loon-in), geen correctie | RESOLVED | §3.1, §6.2, §8.6, SF-12 |
| 9 | Fiscaal | H | Pseudo-eindheffing fossiele auto 12× te hoog (per jaar, niet per maand) | RESOLVED | §12.10, A.6 |
| 10 | Fiscaal + Recht | H | UWV-uitkeringen via de werkgever (Wazo, ZW) en samenvoegbepaling 2027 ontbraken | RESOLVED (P0 blokkade, P1 bouwen) | §2.4, §12.12, SAL-078 |
| 11 | Techniek | H | Twee onverenigbare boekingspaden voor "definitief + boeken" | RESOLVED | §8.8, §10.2 |
| 12 | Techniek | H | Correctiemodel tegenstrijdig (tegenboeking vs. verschilboeking) | RESOLVED | H4, §8.6, §10.2, datamodel |
| 13 | Techniek | H | Verloningsperiode, genietingsmoment en aangiftetijdvak niet gescheiden | RESOLVED | §6.6, §6.6a, SF-10 |
| 14 | Techniek | H | Golden masters zonder onafhankelijk orakel | RESOLVED | H11, §19.2 |
| 15 | Techniek | H | Circulaire afhankelijkheid SAL-020 ↔ SAL-023 | RESOLVED | SAL-019 ervoor, SAL-023 vervallen |
| 16 | Techniek | H | Grens FISCAAL hier anders dan in ROUTE; bouwagent zou zelf fiscaal beslissen | RESOLVED | §22.1 (FISCAAL-PARAM, FISCAAL-SF, SAL-006) |
| 17 | Techniek | H | Eén statuskolom met twee betekenissen (verificatie vs. publicatie) | RESOLVED | §7.9, §6.9 |
| 18 | Techniek | H | WML-toets zonder regel voor uren per maand | REPORTED (SF-11) | §7.8: waarschuwing zonder uren |
| 19 | Techniek | H | Afrondingsverschil aangifte niet te boeken op het beschreven moment | RESOLVED | §9.3 aangifteboeking |
| 20 | Techniek | H | Invulhulp "portaalvolgorde" zou worden verzonnen | RESOLVED | §9.5, SAL-033x (EXTERN) |
| 21 | Techniek | H | Afletteren steunde op een herkenning die niet bestaat | RESOLVED | §10.4, SAL-042 |
| 22 | Techniek | H | Geen bescherming tegen dubbel betalen | RESOLVED | §10.3, SC-48, unieke index |
| 23 | Recht | H | Volgorde loonbeslag fout (beslag gaat vóór voorschotten) | RESOLVED | §7.3 R10, §12.5 |
| 24 | Recht | H | Derdenverklaring: verkeerd artikel (475g i.p.v. 476a), te lage prioriteit | RESOLVED | §12.5, §15 |
| 25 | Recht | H | Ziek uit dienst: UWV-melding en re-integratieverslag ontbraken | RESOLVED | §3.5, §11.4, SC-38 |
| 26 | Recht | H | Loondoorbetaling vast op 104 weken | RESOLVED | §12.6 |
| 27 | Recht | H | Wet arbeid en zorg ontbrak | RESOLVED (P1) | §3.5, §12.4, §12.12 |
| 28 | Recht + Techniek | H/M | Verwijderen werkt niet door in archief, back-up, export | RESOLVED (eerlijk beschreven) / REPORTED (SB-12) | §18.4 |
| 29 | Recht | H | SC-21 blokkeerde toegestane inhoudingen; verkeerde onderbouwing beslag/WML | RESOLVED | §3.5, §12.5, SC-21 |
| 30 | Gebruik | H | Kanaal A enige aangifteweg; pariteit overschat | RESOLVED / REPORTED (SB-10 onderzoek P1) | §4.1, §9.5 |
| 31 | Gebruik | H | Uit dienst, beginstanden, reiskosten en pensioen ontbraken in P0 | RESOLVED | §11.4, §11.6, §12.1, §12.7, §21 |
| 32 | Gebruik | H | Cao en pensioenfonds verzwegen in de P0-belofte | RESOLVED | §2.2 geschiktheidscheck, §12.7 |
| 33 | Gebruik | H | "Waarom dit bedrag?" niet bouwbaar zonder verzinnen | RESOLVED | §17.4a |
| 34 | Gebruik | H | Fiscale codes in de wizard zonder beslistabel | RESOLVED | §11.1, `situaties.csv`, SF-13 |
| 35 | Gebruik | H | Tabellen en WML afhankelijk van handmatige updates | RESOLVED / REPORTED (SB-8) | §7.9 |
| 36 | Techniek | M | Cumulatieven zowel afgeleid als bijgewerkt | RESOLVED (afgeleid) | §6.8 |
| 37 | Techniek | M | Correctie bij niet-definitieve latere perioden; invoerhash niet gedefinieerd | RESOLVED | §6.6, §8.2 |
| 38 | Techniek | M | Concurrency en sync | RESOLVED / REPORTED (SB-18) | §8.2, §10.11 |
| 39 | Techniek | M | `salaris_bevoegd` past niet in het rechtenmodel | RESOLVED | §5.2, SAL-010, SAL-012 |
| 40 | Techniek | M | Opslag percentages en tussenwaarden | RESOLVED | §6.10 |
| 41 | Techniek | M | Parameterversies niet onveranderlijk | RESOLVED | §7.9 |
| 42 | Techniek | M | Definitief maken op `te-valideren` parameters | REPORTED (SB-16) | §7.9 |
| 43 | Techniek | M | Boekingsdatum = betaaldatum verschuift kosten naar het volgende jaar | RESOLVED (SB-7 aanbeveling gewijzigd) | §6.6a, §10.2 |
| 44 | Techniek | M | Golden masters met P1-inhoud in P0 | RESOLVED | §19.2 GM-1…3 |
| 45 | Techniek | M | XSD-test afhankelijk van `xmllint` | RESOLVED | §19.2 |
| 46 | Techniek | M | Bron tabeltest 2026 niet concreet; tests mogen niet downloaden | RESOLVED / REPORTED (bestandsnaam ONBEKEND) | H12, §19.3, SAL-019 |
| 47 | Techniek | M | Claim P13 bestaat onjuist | RESOLVED | §1.2, §10.5 |
| 48 | Techniek | M | pain.001 zonder gestructureerde referentie en `CtgyPurp` | RESOLVED | §9.7, §10.3, SAL-041 |
| 49 | Techniek | M | Veldversleuteling botst met generieke export | RESOLVED / REPORTED (SB-12) | §18.2 |
| 50 | Techniek | M | SAL-031 te groot; doeljaren onduidelijk | RESOLVED | §9.6, SAL-031a–d |
| 51 | Techniek | M | Privacy bij één medewerker | RESOLVED / REPORTED (SB-17) | §5.2a |
| 52 | Techniek | M | SC-45 zonder startpunt | RESOLVED | §6.2, SC-45 |
| 53 | Fiscaal | M | AWf-herzieningsregel onnauwkeurig | RESOLVED | §7.7 |
| 54 | Fiscaal | M | Kolom 17 is niet het uit te betalen bedrag | RESOLVED | §7.3 R11 |
| 55 | Fiscaal | M | Anoniementarief onvolledig | RESOLVED | §3.1, §7.4 |
| 56 | Fiscaal | M | Verkeerd eindheffingstarief in A.3 | RESOLVED | A.3 |
| 57 | Fiscaal | M | 4-wekentermijnen en loon- vs. aangifteperiode | RESOLVED | §3.3, SAL-025 |
| 58 | Fiscaal | M | Bruteren en negatief loon ontbraken | RESOLVED (P1) | §12.11, SAL-079 |
| 59 | Fiscaal | M | Gebruikelijkheidstoets WKR € 2.400 | RESOLVED | §3.4, §12.2 |
| 60 | Recht | M | Transitievergoeding-calculator onvolledig | RESOLVED | §11.4 |
| 61 | Recht | M | Aanzegvergoeding ontbrak | RESOLVED | §11.3 |
| 62 | Recht | M | Oproepkrachten: looneffecten | RESOLVED (P2) | §3.5, §11.3 |
| 63 | Recht | M | Wachtdagen en samentelling | RESOLVED | §12.6 |
| 64 | Recht | M | Vangnet Ziektewet: termijnen en verrekening | RESOLVED (P1) | §12.6, §12.12 |
| 65 | Recht | M | Vervalmelding vakantiedagen te stellig | RESOLVED | §12.4, §15 |
| 66 | Recht | M | Vakantiedagen uitbetalen tegen alleen "dagloon" | RESOLVED | §12.4, §11.4 |
| 67 | Recht | M | Vakantieopbouw tijdens afwezigheid te grof | RESOLVED | §12.4 |
| 68 | Recht | M | Volgorde opnemen vakantiedagen | RESOLVED / REPORTED (MvT ONBEKEND) | §12.4 |
| 69 | Recht | M | Informatiebrief 7:655 onvolledig | RESOLVED | §11.1 |
| 70 | Recht | M | Te late loonbetaling niet bewaakt | RESOLVED | §3.5, SC-36 |
| 71 | Recht | M | Pseudonimiseren alleen op verzoek | RESOLVED | §18.4, SB-13 |
| 72 | Recht | M | Verzuimpercentages 7 jaar bewaard | RESOLVED | §12.6, §18.4 |
| 73 | Recht | M | Sync: subverwerkers en doorgifte | RESOLVED | §3.6, §10.11 |
| 74 | Recht | M | DPIA, verwerkingsregister, privacyverklaring | RESOLVED (P1) / REPORTED (DPIA-lijst) | §18.7, SAL-089 |
| 75 | Recht | M | Loontransparantie: verkeerd zwaartepunt | RESOLVED | §3.5, §12.11 |
| 76 | Gebruik | M | Te veel statussen en klikken | RESOLVED | §6.6, §8.2 |
| 77 | Gebruik | M | Aangifte vóór betalen in de stappenbalk | RESOLVED | §8.1, §17.2 |
| 78 | Gebruik | M | Loonstroken verspreiden kost veel handwerk | RESOLVED / REPORTED (SB-19) | §13.1.5 |
| 79 | Gebruik | M | eHerkenning en machtigingen ontbraken | RESOLVED | §6.2, §11.0 |
| 80 | Gebruik | M | Berekend betalingskenmerk niet controleerbaar | RESOLVED | §9.7, SC-47 |
| 81 | Gebruik | M | WKR helemaal P1 | RESOLVED | §12.2 (P0 minimaal) |
| 82 | Gebruik | M | Netto-naar-bruto ontbrak | RESOLVED (P1) | §12.11 |
| 83 | Gebruik | M | "In-product akkoord" opgaaf gegevens juridisch zwak | RESOLVED | §11.1 |
| 84 | Gebruik | M | Onderscheidende claim D3 niet geverifieerd; D6/D10 weinig waard | RESOLVED | §4.3 |
| 85 | Gebruik | M | Accountant pas in P2 | RESOLVED | §4.1, SAL-053 |
| 86 | Gebruik | M | Controles zonder gebruikerstekst | RESOLVED | §14, SAL-059 |
| 87 | Gebruik | M | Geen ontwerp loonstrook | RESOLVED | §13.1.2, SAL-059 |
| 88 | Gebruik | M | Geen "Hoe wij rekenen" en geen voorwaarden | RESOLVED / REPORTED (SB-15) | §17.6a |
| 89 | Gebruik | M | Te veel open punten om zonder verzinnen te bouwen | RESOLVED | SAL-006, SAL-059, SAL-033x als voorwaarden |
| 90 | Techniek | L | Beschrijving tegenboek-guard en memoriaal op salarisrekeningen | RESOLVED | §10.2 |
| 91 | Techniek + Gebruik | L/M | Kapotte interne verwijzingen (Bijlage F, §13.4, §12.10) | RESOLVED | — |
| 92 | Techniek | L | Diagram en eigenaarschap artefacten | RESOLVED | §21.3, §22.1 |
| 93 | Techniek | L | Regel H2 gold vóór besluit | RESOLVED | §0.3 |
| 94 | Techniek | L | Sleutel `minimumloon.csv` | RESOLVED | §7.9 |
| 95 | Techniek | L | Gaten in de statusmachine | RESOLVED | §8.2, §8.5 |
| 96 | Techniek | L | Determinisme vraagt canonieke JSON | RESOLVED | §6.6, SAL-003 |
| 97 | Fiscaal | L | Reiskosten/thuiswerken-regel te breed | RESOLVED | §12.1 |
| 98 | Fiscaal | L | Maaltijden per maaltijd | RESOLVED | A.5 |
| 99 | Fiscaal | L | Bron aftoppingsgrens | RESOLVED | §12.7, A.9 |
| 100 | Fiscaal | L | ONBEKEND-punten die al te beantwoorden waren (SF-1, SF-2, jonggehandicaptenkorting AOW+) | RESOLVED | §7.4, §7.5, §20.2, A.2 |
| 101 | Fiscaal | L | Whk-beschikking november; losse correctie 8 weken; betalen 1 februari; aangifte vooraf; Lmax-marge | RESOLVED | §3.2, §9.6, §9.7, §12.9, §7.4 |
| 102 | Recht | L | Tekst AVV-waarschuwing misleidend | RESOLVED | §12.8 |
| 103 | Recht | L | Grondslag WML: art. 6 | RESOLVED | §3.5 |
| 104 | Recht | L | 7:626 lid 3 | RESOLVED | §3.5, §13.1.5 |
| 105 | Recht | L | Beslag op nabetaling | RESOLVED | §8.6, §12.5 |
| 106 | Recht | L | Poortwachter te star; WIA-aanvraag door werknemer | RESOLVED | §3.5, §12.6 |
| 107 | Gebruik | L | Toestanden onvolledig; verlofsaldo P0/P1; status "verwerkt"; geschiktheidscheck; proefverloning | RESOLVED | §17.6, §13.1.2, §9.5a, §2.2, §8.5 |

### F.3 Wat na deze ronde nog openstaat

- Alle besluiten in §20.1 (SB-1 voorop) en de fiscale besluiten op onderzoek in §20.2 (SAL-006). **Stand 20-10-2026:**
  SB-1…SB-20 genomen; SF-1…SF-21 besloten en door SAL-007 in dit ontwerp verwerkt. Een nieuwe sceptische review van
  de SAL-007-wijzigingen (samenhang met BESLUITEN-FISCAAL §13) is aan te raden vóór SAL-007 `GOEDGEKEURD` wordt.
- De `ONBEKEND`-punten in §20.3.
- Een **tweede ronde** (één reviewer, alleen samenhang en steekproef van Bijlage F) is op 20-10-2026 gedaan: 29
  bevindingen (4 HIGH: boekingsdatum van de verschilboeking, fictief loon DGA niet bouwbaar, WKR-eindheffing brak de
  aansluiting, geen taak voor de definitieve parameters 2027). Alle 29 zijn verwerkt (o.a. §6.6, §8.6, §9.5a, §9.7,
  §10.3, §12.2, §12.9, §14 en §15.1 met prioriteitskolom, §20.2 SF-14…SF-19, SAL-001b, diagram §21.3). Een nieuwe
  volledige review met de vier invalshoeken is aan te raden vóór SAL-000 wordt afgerond.
