# Functioneel Design — Nederlandse Boekhoudsoftware

**Projectcodenaam:** *Boekhouder v3*
**Documentversie:** 1.0 (concept); §5.20 toegevoegd op 20-10-2026
**Datum:** 15 oktober 2026
**Status:** Functioneel ontwerp t.b.v. scope-, offerte- en roadmapbesluitvorming
**Taal van gebruikersinterface (UI):** Nederlands (nl-NL) — 100%

---

## Inhoudsopgave

1. [Doel, scope en uitgangspunten](#1-doel-scope-en-uitgangspunten)
2. [Doelgroepen, gebruikers en rollen](#2-doelgroepen-gebruikers-en-rollen)
3. [Wettelijk en fiscaal kader (Nederland)](#3-wettelijk-en-fiscaal-kader-nederland)
4. [Concurrentenanalyse en feature-parity](#4-concurrentenanalyse-en-feature-parity)
5. [Functionele modules](#5-functionele-modules)
6. [Platform: browser + native Windows, lokaal en cloud](#6-platform-browser--native-windows-lokaal-en-cloud)
7. [Datamodel, opslag en sync](#7-datamodel-opslag-en-sync)
8. [Beveiliging, privacy en compliance (AVG)](#8-beveiliging-privacy-en-compliance-avg)
9. [Interfaces, import/export en koppelingen](#9-interfaces-importexport-en-koppelingen)
10. [Rapportage, dashboards en analyse](#10-rapportage-dashboards-en-analyse)
11. [Niet-functionele eisen](#11-niet-functionele-eisen)
12. [Roadmap en MVP-afbakening](#12-roadmap-en-mvp-afbakening)
13. [Acceptatiecriteria en user stories](#13-acceptatiecriteria-en-user-stories)
14. [Open vragen en risico's](#14-open-vragen-en-risicos)
15. [AI & Generatieve Functionaliteit (lokaal-first)](#15-ai--generatieve-functionaliteit-lokaal-first)
16. [Self-service generatie (functioneel)](#16-self-service-generatie-functioneel)
17. [Gebruikersinterface (UI/UX)](#17-gebruikersinterface-uiux)
18. [Voortgang & status](#18-voortgang--status)
19. [Technische realisatie (samengevat)](#19-technische-realisatie-samengevat)

---

## 1. Doel, scope en uitgangspunten

### 1.1 Doel

Een volwaardig, Nederlandstalig boekhoudpakket dat de **volledige financiële administratie** van een onderneming in Nederland ondersteunt: van offerte en factuur tot en met jaarrekening, BTW-aangifte en belastingaangifte — en dat zowel:

- **in de browser** werkt (webapp, moderne browsers, ook op tablet), **als**
- **als native standalone-applicatie voor Windows 10 en hoger (win32)**,
- met de keuze om data **lokaal op te slaan** (local-first, offline bruikbaar) en **daarna in de cloud te synchroniseren**.

Het product moet **feature parity** bereiken met de volgende software: **e-Boekhouden.nl, SnelStart (inKaart), Exact Online, Twinfield, Jorrt, Rompslomp, MoneyMonk, Moneybird en AFAS SB+** — en waar relevant die zelfs overtreffen (o.a. lokale/offline werking, windows32- desktop app met `win32` runtime-opties, en accountantoor-multi-administratie).

### 1.2 Scope — wat valt erbinnen

| In scope | Out of scope (v1) |
|---|---|
| Dubbel boeksysteem, dagboeken, boekingsregels en -sjablonen | ~~Loonverwerking / salarisadministratie~~ — sinds 20-10-2026 **in scope** (besluit SB-1), zie de noot onder deze tabel |
| Facturatie, e-facturatie (UBL/Peppol), debiteurenbeheer | Echt kassasysteem met bonprint (kassakoppelingen wél) |
| Inkoop, crediteuren, Scan & Herken (OCR) | ~~Manufacturing/MRP~~ — sinds 25-11-2026 **in scope** (besluit SCOPE-MRP-1), zie de noot onder deze tabel |
| Bankkoppeling NL (PSD2/AISP), betaal- en incassopakket | Buitenlandse btw-aangiften buiten NL (wel OSS/ICP) |
| BTW-aangifte (maand/kwartaal/jaar), ICP, OSS, KOR | ~~Belastingaangifte voor particulieren~~ — sinds 08-11-2026 **in scope** (besluit PART-1): IB (box 1/2/3), toeslagen (indicatie) en huishoudboekje, zie `docs/PARTICULIER-PROGRAMMA.md`. De lijfrente-jaarruimte wordt sinds LIJF-2 (27-11-2026) in de IB-aangifte berekend en sinds LIJF-3 uitgebreid met A2, UPO-tekstimport, de wettelijke premiegrondslag en historische herberekening; het ontwerp staat in `docs/IB-AANGIFTE-FUNCTIONEEL-ONTWERP.md` §7.1 |
| Jaarrekening, SBR/XBRL-deponering, rapportages, dashboards | Auditorsrapport / controleverklaring |
| Vaste activa, voorraad, projecten, uren & ritten | Bankzaken als volwaardig bankhuis (betaalrekening-light wel) |
| Subadministraties, kostenplaatsen/kostendragers | Uitgebreide ERP-functies voorbij productie/MRP en magazijnbeheer: MRP2 met eindige capaciteit van machines en werkplekken, en een volledig WMS met scanners en aanvulopdrachten (het magazijnbeheer zelf is sinds 25-11-2026 **in scope**, besluit SCOPE-MAG-1) |
| Multi-administratie, samenwerking accountant, rollen & rechten | Telefonie/CRM-kampagnes op grote schaal (basis wél) |
| API & Marketplace-koppelingen | |

> **Salarisadministratie (besluit SB-1, 20-10-2026):** een eigen salarisadministratie is **in scope**, gefaseerd
> (P0 eerste salarisrelease, daarna P1–P3). Het functioneel ontwerp staat in
> [`docs/SALARIS-FUNCTIONEEL-ONTWERP.md`](docs/SALARIS-FUNCTIONEEL-ONTWERP.md) (status `ONTWERP`, niet gebouwd); de
> besluiten in [`docs/BESLUITEN.md`](docs/BESLUITEN.md) §10. Import van een loonjournaalpost uit een extern pakket blijft
> daarnaast mogelijk.

> **Productie/MRP en magazijnbeheer (besluiten SCOPE-MRP-1 en SCOPE-MAG-1, 25-11-2026):** stuklijsten, productieorders, materiaalverbruik,
> kostprijsopbouw met een boekingsvoorstel, en een planningsuitdraai (MRP) zijn **in scope**, evenals locaties, verplaatsingen, picklijsten en
> telling per locatie, bovenop de bestaande voorraad. Het functioneel ontwerp staat in
> [`docs/PRODUCTIE-FO.md`](docs/PRODUCTIE-FO.md) en [`docs/MAGAZIJN-FO.md`](docs/MAGAZIJN-FO.md) (status `ONTWERP`, niet gebouwd);
> het migratieontwerp staat in `docs/f20/migratie-ontwerp/{sqlite,mysql}/NNN_productie.sql` en `NNN_magazijn.sql` (niet aangesloten). **Nog buiten scope:**
> eindige capaciteitsplanning, nevenproducten en deelopbrengsten, standaardkostprijs, herleidbaarheid per partij en scannerondersteuning
> (open punten in beide documenten). Een voorraadmutatie boekt nog steeds niets (VOORRAAD-2); alleen het afronden van een productieorder geeft een voorstel dat een mens boekt.

> **Wachtrijfeatures (19-11-2026).** De integratiecontrole per feature — diepe koppeling, AI-taak, instellingen en
> wizard of meerstapsformulier — staat in
> [`docs/INTEGRATIE-WACHTRIJ-FEATURES.md`](docs/INTEGRATIE-WACHTRIJ-FEATURES.md). Die controle is een analyse, geen
> bouwbesluit: elke feature blijft `ONTWERP`, `DEELS GEBOUWD` of `UITGESTELD` tot een eigen ontwerp, een besluit van de
> operator en een geaccepteerd Stitch-ontwerp bestaan.

### 1.3 Uitgangspunten (designprincipes)

| # | Principe | Betekenis |
|---|---|---|
| P1 | **Nederlands is de taal, ook in het product** | Alle UI-teksten, foutmeldingen, validaties, helpteksten, e-mails en rapporten in het Nederlands. Meertaligheid (EN/DE) is architectonisch mogelijk maar geen v1-vereiste. |
| P2 | **NL-first compliance** | De fiscale logica is ontworpen op de Nederlandse wetgeving: BTW, BW Boek 2, KOR, ICP, OSS, verrekeningsregels. |
| P3 | **Local-first, cloud-optional** | De desktop-app werkt volledig offline met lokale data. Cloud is een optie die functionaliteit toevoegt (samenwerking, back-up, toegang vanaf andere apparaten), geen voorwaarde. |
| P4 | **"Zo makkelijk als het kan, zo compleet als het moet"** | Progressieve complexiteit: standaard-simpele keuzes, geavanceerde opties uitklapbaar ("Geavanceerd"). |
| P5 | **Boekhoudkundige correctheid boven snelheid** | Er wordt nooit een boeking geaccepteerd die de BTW- of grootboekintegriteit breekt; controles en warnings zijn blokkerend waar de wet dat vraagt. |
| P6 | **Rekeningschema-agnostisch, RGS-compatibel** | Elk grootboek kan aan een RGS-code gekoppeld worden; RGS-dataset meegeleverd. |
| P7 | **Accountant is een eersteklas burger** | Multi-administratie, dossier-view, beveiligde accountant-toegang en review-&-akkoord-workflow zijn kernfuncties, geen add-on. |
| P8 | **Automatisering is aantoonbaar** | Elke automatische boeking/voorstelling is herleidbaar tot bron, regel en model; gebruiker kan accepteren, corrigeren of afwijzen. |

---

## 2. Doelgroepen, gebruikers en rollen

### 2.1 Doelgroepen (klantsegmenten)

| Segment | Typische rechtsvorm | Typische omzet | Aandachtspunten |
|---|---|---|---|
| **IBO / ZZP'er** | Eenmanszaak, eenpersoons-BV, vof, eenpersoonsvennootschap | < € 250k | Factureren, bonnen, BTW-aangifte, jaarresultaat. Minimale installatie. |
| **Klein MKB** | BV/VOF/NV | € 250k – € 5 mln | Uren, projecten, voorraad, vaste activa, debiteuren, accountantportaal. |
| **Midden- en groot MKB** | BV/NV/Stichting/Vereniging | € 5 mln – € 100 mln | Multi-vestiging, kostenplaatsen, budget & forecast, consolidatie, SBR. |
| **Holding / beheermaatschappij** | BV (vaak met één DGA) | weinig eigen omzet; inkomsten uit deelneming en/of managementfee | Deelnemingen, dividend, jaarrekening, Vpb; profiel in [`docs/PROFIELEN-FO.md`](docs/PROFIELEN-FO.md) (`ONTWERP`) |
| **Accountant / boekhouder** | Werkomgeving (in de code: praktijk/tenant; ZZP of kantoor) | n.v.t. | Multi-administratie, dossierstatus, bulkacties, review, export naar eigen systeem, API. |
| **Advocatuur / vrije beroepen** | Eenmanszaak, BV | wisselend | Urenregistratie, declarabiliteit, vertrouwelijkheid, kostenplaats per dossier. |

### 2.2 Gebruikersrollen (RBAC)

| Rol | Korte omschrijving | Kernrechten |
|---|---|---|
| **Eigenaar / directeur** | Alles zien en beheren | Volledige toegang; rollen- en abonnementsbeheer; verwijderen administratie |
| **Boekhouder** | Dagelijkse administratie | Facturen, inkoop, bank, boekingen, BTW; geen rollen-/tariefbeheer |
| **Medewerker (uren)** | Registreert uren/kosten | Uren, ritten, dossiers; alleen eigen gegevens; geen finance-overzichten |
| **Medewerker (verkoop)** | Offertes en relaties | CRM, offertes, orders; geen kostengegevens, geen bank |
| **Accountant (extern)** | Beheert meerdere administraties | Dossier-read/write, voorstellen indienen, review, export; geen tarief-/contractbeheer |
| **Lezer / Adviseur** | Alleen inzien | Alleen rapportages, geen mutaties; alle toegang gelogd |
| **Auditor (extern, op afroep)** | Onderzoeksrecht | Tijdelijke, gelimiteerde read-only toegang met waterval; alles gelogd |

> **NL-specifiek:** voor de accountant worden gegevensverwerking en bewaartermijnen in lijn gebracht met de fiscale bewaarplicht (zie §3.9). De accountantportaal-view is een kernfeature (pariteit met Exact Online, Twinfield, AFAS).

---

## 3. Wettelijk en fiscaal kader (Nederland)

Dit hoofdstuk vertaalt de Nederlandse wetgeving en fiscale praktijk naar **functionele eisen**. Elk punt wordt later in §5 uitgewerkt in concrete functionaliteit.

### 3.1 Boekhouding & jaarrekening — Titel 9 Boek 2 BW

| Wet / norm | Functionele eis |
|---|---|
| **BW Boek 2, art. 360 & Titel 9 (art. 395 t/m 397)** — opbouw en inrichting jaarrekening | Jaarrekening-generator die uit de boekhouding een balans, resultatenrekening en toelichting opstelt, toegespitst op het juiste regime. |
| **Regime micro-, klein-, middelgrote en grote rechtspersoon** | Software bepaalt automatisch het toepasselijke regime op basis van de **groottecriteria** (totale activa, baten, gemiddeld aantal werknemers op twee opeenvolgende balansdata) en past de verplichte onderdelen en vrijstellingen automatisch toe. |
| **Art. 2:395a BW (micro)** | Micro-regime: verkorte balansinformatie; geen verplicht bestuursverslag; jaarrekening mag bestaan uit "microjaarrekening". Software biedt een aparte, snelle microjaarrekening-template. |
| **Art. 2:396 BW (klein)** | Kleine BV: meer toelichting dan micro, maar met vrijstellingen (o.a. beperkte toelichting). Een kasstroomoverzicht is voor geen enkel regime wettelijk verplicht; de app biedt het aan als aanvullend overzicht (`docs/BESLUITEN-FISCAAL.md` JR-08). |
| **Art. 2:203–2:204b BW (BV in oprichting)** | Ondersteuning voor de fase "BV in oprichting": verplichte bekrachtiging van handelingen, aandelenuitgifte, splitsing. |
| **Richtlijnen voor de Jaarverslaggeving (RJ)** | Toelichtingen en keuzevrijheden conform RJ 2019 (o.a. RJ 214 financiële vaste activa, RJ 217 consolidatie, RJ 240 samengestelde jaarrekening, RJ 245 RJ-beperkingen, RJ 250 risicomeldingen). Software biedt keuzepanelen "toelichting opnemen/uitsluiten" per omvang. |
| **Grondslagkeuze: fiscale continuïteit vs. waarderingsbeginselen** | Jaarrekening op NL GAAP (waarde op historische kosten / actuele waarde) óf fiscale waardering conform art. 2:248a/8 BW en de fiscale aftrekbeperkingen. Keuze per administratie, met overbruggingsrekeningen. |
| **Kas- vs. accrualstelsel** | Zzp'ers mogen kassenstelsel/NCV (mits voldaan aan criteria) gebruiken voor de resultatenbepaling. Software ondersteunt **beide** stelsels per boekjaar. |
| **IFRS** | Basis-ondersteuning IFRS-toelichtingenstructuur (niet als kernbelofte in v1; wel toekomstbestendig in datamodel). |

### 3.2 Omzetbelasting (BTW)

| Wet / norm | Functionele eis |
|---|---|
| **BW Titel 9, art. 5–29 (heffing)** | Volledige BTW-tarieven (hoog 21%, laag 9%, 0%) met tariefafhankelijke Nederlandse BTW-codes. |
| **Art. 2 lid 5, art. 11, 12, 19 BW (tarieven)** | Standaardtarief 21%, verlaagd tarief 9%; 0%-tarief voor intracommunautaire leveringen en specifieke goederen (boeken, medische-, voedings- en geneesmiddelen, kunst, tentoonstellings-, sinds 1 juli 2025 ook batterijen/voertuigen onder condities, etc.). Software beheert een **BTW-code-tabel** met omschrijving en geldigheidsdata. |
| **BTW-vrijstellingen** | Vrijgestelde omzet (o.a. zorg, onderwijs, financiële diensten, notariële diensten, sociale woningbouw, boeken) als aparte BTW-codes, uitgesloten van omzetbelasting. Correcte opname in rubriek 3a vs. aftrek in rubriek 5/7a. **Tweedehands voertuigen en andere gebruikte goederen zijn geen vrijstelling**: zij kunnen onder de margeregeling vallen (Wet OB art. 28b–28h), waarbij de btw over de winstmarge in rubriek 1a of 1b hoort. Die berekening is gebouwd (K2-MARGE-2, scherm *Inkoop → Margegoederen*); in een gewone boeking of factuur is een margecode niet te kiezen (besluit RA-08). |
| **Verleggingsregel (Wet OB art. 12 lid 5 voor de bouw; zie `docs/BTW-REGELINGEN.md`, overige wetsverwijzingen TE VALIDEREN)** | Diensten aan buitenlandse klanten waarbij BTW verlegd wordt naar de klant; intakevragen ("vestiging van de klant") in de relatiebeheer. |
| **Verlegging bij bouw (besluit 2023) / ABC-transacties** | Detectie en waarschuwing bij projectfacturen in de bouw; een bedragsgrens is ONBEKEND (geen bron gevonden, `docs/BTW-REGELINGEN.md` B8) en wordt niet toegepast; ketenregeling. |
| **Kleine Ondernemersregeling (KOR)** | Met de KOR is in principe geen btw-aangifte nodig (alleen incidenteel bij EU-handel; `docs/BTW-REGELINGEN.md` B7); aansluiting en **melding (aan/afmelden) bij Belastingdienst**, aanmelding uiterlijk 4 weken vóór het belastingtijdvak waarin de KOR moet ingaan (bij kwartaalaangifte: uiterlijk 3 december voor 1 januari; Wet OB art. 25a lid 5, Belastingdienst "aanmelden KOR"). Software bewaart KOR-status per periode. |
| **BTW-aangifte** | Volledige **digitale BTW-aangifte** voor ondernemers (en kolom 2), **periode: maand / kwartaal / jaar**; genereren van het juiste aangifteformulier; **elektronisch indienen via Belastingdienst (Mijn Belastingdienst/GVK)**; **direct betalen** (bankrekening/kennetal); uiterste aangifte- en betaaldatum per tijdvak, met reminders (pariteit aan "Btw-Alert"). |
| **Zelf ingediende btw-aangifte** *(gebouwd 19-10-2026, V090)* | De ondernemer dient zelf in via Mijn Belastingdienst Zakelijk en legt daarna in de app vast **wanneer** hij dat deed, met een expliciete bevestiging. De app bewaart een **onveranderlijke momentopname** van de berekende rubrieken en het totaal, met een auditregel. Een latere boeking verandert die momentopname niet. P15 vergelijkt de vastgelegde aangifte van het **vorige tijdvak** met een verse berekening en waarschuwt bij een verschil; de app stelt voor de periode af te sluiten, maar doet dat nooit automatisch. Elektronisch verzenden blijft buiten scope. **Nihilaangifte** *(gebouwd 03-11-2026, besluit BTW-NIH-1)*: een tijdvak **zonder posten** wordt niet als gewone aangifte vastgelegd (de melding verwijst naar de nihilaangifte), maar kan via *Nihilaangifte vastleggen* met een bevestigingsvenster ("Ik heb op ‘Hebt u in dit tijdvak iets aan te geven?’ Nee geantwoord", RA-31) worden vastgelegd: hetzelfde recht (*BTW — Aangifte indienen*) en dezelfde datumcontrole, alleen als de 21-puntencontrole niets blokkeert; de momentopname heeft nul in elke berekende rubriek en een totaal van nul, draagt het kenmerk *nihil* (afgeleid uit de momentopname: totaal berekend en nul, elke rubriek met een bedrag nul) en een eigen auditregel `btw_nihilaangifte_vastgelegd`. De app verstuurt niets (I7). Een niet vastgelegde aangifte wordt gemeld voor elk tijdvak vanaf de start in de app, hoogstens het lopende kalenderjaar plus vijf jaren terug (BTW-ACH-1, `docs/MELDINGSCENTRUM-FO.md`). |
| **BTW-aangifte per jaar** | Alleen als aan **alle vier** voorwaarden van de Belastingdienst is voldaan: minder dan € 1.883 btw per jaar; geen vergunning artikel 23; natuurlijk persoon of samenwerkingsverband van uitsluitend natuurlijke personen; per jaar minder dan € 10.000 aan elk van intracommunautaire leveringen, intracommunautaire diensten, intracommunautaire verwervingen en afgenomen intracommunautaire diensten (wettelijke grondslag: `TE VALIDEREN`, `docs/RA-REVIEWLIJST.md`). Software signaleert wanneer jaaraangifte is toegestaan en waarschuwt wanneer de drempel door de Belastingdienst structureel wordt overschreden (verplichte overgang naar kwartaal/maand). |
| **Aangifte als Reverse Charge-opdrachtgever** | Rapportage-aangifte opgenomen als rol. |
| **BTW-EUR** | Boekingen in BTW-EUR en andere valuta met wettelijke koersregels en wisselresultaatafhandeling. |
| **BTW-aangiftecontrole** | **"BTW-aangifte op 21 punten gecontroleerd"** (pariteit Jorrt): software voert vóór verzending een automatische controle uit op de 21 kwaliteits-/consistentiepunten (o.a. sluiting totalen, rubriek 3b vs. ICP, verhouding 5/7a vs. 3a/3b, BTW-bedrag = tarief × nettoprincip, teruggaaf grondslag). |

### 3.3 Intracommunautaire handel en EU (ICP / OSS / overdrachtsbelasting)

| Wet / norm | Functionele eis |
|---|---|
| **BTW Richtlijn 2006/112/EC art. 138 (vrijstelling intracommunautaire levering)** | 0% BTW-code voor intracommunautaire leveringen van goederen; verplicht klant-BTW-nummer. |
| **Opgaaf ICP** | Eigen opgave ICP die aansluit op rubriek 3b van de BTW-aangifte (totaal moet gelijk zijn); periodiek per maand/kwartaal/jaar (bij > € 50.000 goederen per kwartaal: verplicht per maand); **elektronisch indienen**; fictieve intracommunautaire leveringen (overbrenging eigen goederen naar buitenland, afroep-vervoer) opnemen. |
| **VIES-validatie** | Automatische controle van EU-BTW-nummers via VIES (EU-Commission) bij opslaan van relatie en bij facturatie; groene/rode statusindicator. |
| **Verleggingsregel intracommunautaire diensten (art. 196 BTW)** | 0%-BTW-code voor intracommunautaire diensten; omzet verleggen naar klant; opnemen in ICP. |
| **OSS (One Stop Shop, BTW-richtlijn art. 358a e.v.)** | OSS-aangifte en rapportage; Cross Border B2C; opgenomen in Exact Online ("OSS-rapportage") — wordt gepariteerd. |
| **Overdrachtsbelasting** | Aangifte overdrachtsbelasting onroerende zaken: schatting, melding en aangifte; btw-verlegging bij overdracht. |

### 3.4 UBL / e-facturatie / Peppol / ViDA

| Wet / norm | Functionele eis |
|---|---|
| **Factuurvermeldingen (art. 35a Wet OB)** | Verplichte factuurgegevens: factuurnummer, datum, prestatie-/leverdatum, gegevens verkoper én klant (naam, adres, btw-nummer), omschrijving, hoeveelheid, eenheidsprijs, nettoprijs, btw-bedrag + tarief, totaalbedrag. **Software blokkeert het definitief maken van de factuur zolang een verplicht gegeven ontbreekt; verzending gebeurt buiten het programma.** |
| **Factuurdatum vs. prestatiedatum** | Beide zijn op de factuur; BTW- en ICP-periodisering wordt per type prestatie bepaald (leveringen → factuurdatum; diensten → moment van levering; overbrenging → start vervoer). |
| **Structuureisen e-factuur (EN 16931 / Peppol BIS Billing 3.0 / UBL 2.1)** | Genereren en versturen van **UBL 2.1** e-facturen via **Peppol Access Point** en rechtstreeks naar klanten; ontvangen van UBL/Peppol-e-facturen; PDF als fallback. Pariteit met e-Boekhouden.nl ("elektronische facturen met eigen huisstijl als PDF e-mailen"). |
| **ViDA (VAT in the Digital Age), verplichting vanaf 2030** | Architectonische ondersteuning voor grensoverschrijdende B2B-e-facturatie; digital reporting. Roadmap-item. |
| **België: Peppol-verplichting B2B per 1 januari 2026** | Peppol als uitvoerkanaal is een must-have, zodat NL-ondernemers met Belgische klanten compliant kunnen factureren. |
| **QR-code op factuur voor betaling** | Snel betalen: NL betaalverzoek-standaard (o.a. Betaalverzoek 2.0 / QR-codes voor SEPA-overboeking) wordt ondersteund; ook "directe incasso" en split-facturen. |

### 3.5 Rapportage en deponering (SBR / XBRL)

| Wet / norm | Functionele eis |
|---|---|
| **SBR (Standard Business Reporting) / iXBRL — Besluit elektronische deponering handelsregister** | **Micro- en kleine rechtspersonen deponeren hun jaarrekening sinds boekjaar 2016 langs elektronische weg bij KvK** (SBR; Besluit elektronische deponering handelsregister art. 2, art. 19a Handelsregisterwet 2007), via SBR-software of via het KVK-portaal *Zelf Deponeren Jaarrekening*; een eenmanszaak of vof deponeert niet (`docs/BESLUITEN-FISCAAL.md` JR-12). De app deponeert nooit zelf (I7). Software: (a) jaarrekening in RGS-XBRL opbouwen, (b) **validatie tegen de SBR-taxonomie**, (c) **deponeren bij KvK** via de SBR-aansluiting, (d) import van externe jaarrekeningen (XBRL) voor verwerking. |
| **RGS — Referentie Grootboekschema** | Standaard RGS-dataset meegeleverd; **brugstaat**: elk lokaal grootboek gekoppeld aan een RGS-code; dataset voor benchmark/accountant-samenstelling; synchronisatie van de RGS-structuur naar administraties. |
| **Consolidatie** | Geconsolideerde jaarrekening over meerdere administraties/vennootschappen met eliminatie van onderlinge verhoudingen. |


**Stand in de app (15-11-2026, cluster K8).** De app maakt van een definitieve jaarrekening van een micro- of kleine bv een
XBRL-deponeringsbestand voor het publicatiestuk micro of klein van de KVK-taxonomie die hoort bij het beginjaar van het boekjaar
(NT20 voor 2025, NT21 voor 2026), in hele euro's, en controleert het met een eigen controle (filing rules en de formula-regels
uit MVP-61 §6.2). Het bestand wordt opgeslagen, **niet verzonden** (I7); deponeren doet de gebruiker of zijn intermediair.
Grenzen: geen iXBRL, geen import van externe XBRL, geen afwijkend boekjaar, geen middelgroot/groot, geen volledige
XBRL-processor (zie `docs/BESLUITEN.md` K8-B1 t/m K8-B6 en `docs/onderzoek/MVP-61-XBRL-DEPONERING.md`).

### 3.6 Winstbelasting en fiscale aangiften

| Wet / norm | Functionele eis |
|---|---|
| **IBR/Vpb, vennootschapsbelasting** | Aangiften (jaarrekening-gedeelte), **fiscale afschrijving** en **restwaarde** i.p.v. boekhoudkundige, investeringsaftrek-integratie. |
| **Misbruik van rechtsmiddelen** | Software signaleert niet-toegestane aftrekposten (bijv. § 3a?). Praktisch: kosten aftrekbaar/toetsbaar, kennelijk niet-deductible posten markeren. |
| **Vennootschapsbelasting aangifte** | Aangifte toevoegen/aanleveren in het belastingaangifteformulier (online portal). |
| **Fiscale winstberekening (indicatie)** | Van het commerciële resultaat naar een indicatie van de fiscale winst (R1–R11, `docs/BESLUITEN-FISCAAL.md` RA-39 t/m RA-47): correcties art. 3.14 en 3.15, bijtelling auto, KIA; IB: zelfstandigen- en startersaftrek en MKB-winstvrijstelling (per vennoot bij een vof); bv: Vpb-indicatie vóór verliesverrekening. Altijd door een mens te controleren (R2-WO-O2); boekt niets. De eerdere term "forfait" is vervallen (besluit operator R3-1, 20-10-2026): er bestaat geen forfaitaire winstbepaling voor ondernemers (RA-45). Gebouwd in MVP-taak 24 (`crates/boekhoud-core/src/winstoverzicht.rs`). |
| **BTW-correcties** | Boekingen in latere perioden (bijv. § 10/2 en correcties) met correctie-effect op de BTW-aangifte van het nieuwe tijdvak. |

### 3.7 Gegevensbescherming — AVG / GDPR

| Eis | Functionele eis |
|---|---|
| **AVG — privacyverklaring, verwerkingsregister** | Verwerkingsregister (ROPA) in product; inzichtelijk welke persoonsgegevens (relaties, medewerkers, bankrekeningen) worden verwerkt. |
| **AVG — toegang & beveiliging** | Authenticatie, autorisatie, encryptie in rust en in transit, auditlogs, 2FA. |
| **AVG — dataportabiliteit & recht op wissing** | Export van alle persoonsgegevens (machine-readable); afsluiting/logisch verwijderen met bewijs (let op fiscale bewaarplicht). |
| **AVG — verwerkers / subverwerkers** | Hosting binnen/EU-dataresidency; in de privacyverklaring een actuele lijst van subverwerkers. |

### 3.8 Archief- en bewaarplicht

| Eis | Functionele eis |
|---|---|
| **Fiscale bewaarplicht (7 jaar, art. 52 AWR)** | Facturen, boekhoudgegevens, bankafschriften en correspondentie minimaal **7 jaar** bewaarbaar en reproduceerbaar (o.a. via export- en dossierfunctie). |
| **Elektronisch bewaren** | "Scan & Herken"-bonnen en gescande facturen worden duurzaam opgeslagen samen met de bijbehorende boeking; bewijs is reproduceerbaar. |

### 3.9 Overige NL-conventies

| Eis | Functionele eis |
|---|---|
| **KvK-inschrijving / RSIN** | Bedrijfsgegevens ophalen en voorinvullen bij het aanmaken van een administratie (RSIN, KvK-nummer, vestigingsgegevens, BTW-nummers) — pariteit met Exact ("Relaties aanmaken via KvK") en SnelStart ("Koppel Handelsregister KVK"). |
| **Rekening-courant** | Verwerken van creditcard-/betaalafrekeningen (bijv. bij webshops) als RC-saldi per debiteur. |
| **Urenadministratie (Tarief werken)** | Urenregistratie en – voor de IB-ondernemer – verwerking als fictieve loonkosten (winst uit arbeid). |
| **Rittenregistratie** | Rittenadministratie t.b.v. BTW (auto-ondernemer) en MOSS/aangifte; aftrekbaarheid privé/zakelijk. |

---

## 4. Concurrentenanalyse en feature-parity

### 4.1 Overzicht: wat de concurrenten uniek doen

| Concurrent | Prijsniveau (Zzp / MKB) | Positionering | Unieke/sterke punten (voor parity) |
|---|---|---|---|
| **e-Boekhouden.nl** | ~€ 9,95 / ~€ 14,50 | Allround best-seller, 400k+ gebruikers, populairst bij starters | Scan & Herken; automatische koppeling betalingen→openstaande facturen; BTW + ICP 1-klik naar Belastingdienst; KVK-koppeling; **subadministraties** (debiteuren/crediteuren/voorraad); telebankieren; consolidatie; budget; vaste activa; inkoop/verkoop/offertes; uren- & rittenregistratie. |
| **SnelStart (inKaart)** | ~€ 13,50 / ~€ 35,50 | Mix prijs-functie, sterke dashboards & koppelingen | Scan & Herken; **bankkoppeling toont betaalde factuur direct bij inboeken**; KVK-koppeling; uitgebreide voorraad- & ordermodules; rapportages; doelgroeppakketten. |
| **Exact Online** | ~€ 48+ (MKB) | Volwaardig ERP voor MKB | AI-agents; (e-)facturatie; **automatische debiteurenbeheer / betalingen koppelen**; BTW+ICP digitaal indienen; **OSS-rapportage**; vaste & vlottende activa + automatische afschrijving; dashboards; kostenplaats/kostendrager; budget; multi-company finance; **CRM (offertes, verkoopkansen, e-mailcampagnes)**; add-ons: Abonnementen, Salaris, HR; App Store / 1000+ koppelingen; accountant-portaal (10.000+ accountants). |
| **Twinfield** | ~€ 55,50 / ~€ 75 | Professioneel & transparant, accountants | **Vaste activa**; **consolidatie**; budgetteren; Scan & Herken; **500+ koppelingen**; API (SOAP + XML); accountantdemo; Twinfield Analysis (rapport naar Excel); BW/IFRS-ondersteuning. |
| **Jorrt** | v.a. ~€ 22,50 | Maximale automatisering ("boekhoudbot") | **Boekhoudbot** (tot ~99% automatisering); **BTW-aangifte gecontroleerd op 21 punten**; gratis automatische bankkoppeling; AI Scan & Herken; periodieke facturen; QR-betalen vanuit herkende factuur; open API. |
| **Rompslomp** | ~€ 12,50 / ~€ 25 | Eenvoud & lage prijs, vooral facturatie | Facturen, offers, e-facturatie; **rompslomp Betaalrekening**; koppelingen; kosten & bonnen; urenregistratie; rittenregistratie; klantbeheer; btw-aangifte; iOS/Android-app; doelgroepfocus bouw & zorg; webshops. |
| **MoneyMonk** | ~€ 7,50 | Dienstverlenende zzp'ers | Sterke **urenregistratie**; projecten; ritten; onkosten; offertes; **BTW-overzicht per kwartaal**; scan & herken; 4,9/5 support; 15 maanden gratis voor starters. |
| **Moneybird** | ~€ 14 | Gebruiksgemak & community | **Kassa**; **Betaalrekening**; online verkopen/betaalpagina & **abonnementen**; AI-documentanalyse ("fouten? weg ermee"); urenregistratie; BTW-aangifte; klantbeheer. |
| **AFAS SB+** | ~€ 59 | Automatisering voor MKB/accountants | **Scan & Herken (Scanbox, OCR)**; uitgebreide **automatiseringen** (regel-gebaseerd); geavanceerde vaste activa & consolidatie; accountantsfocus; tax & audit-trail. |

### 4.2 Feature-parity matrix (moet allemaal "Ja")

Legenda: ✅ = vereist voor parity · ⭐ = onze differentiator (waar relevant boven concurrent)

| # | Functionaliteit | eBH | SnelStart | Exact | Twinfield | Jorrt | Rompslomp | MoneyMonk | Moneybird | AFAS | **Wij (v1/v2)** |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **A. Kern-boekhouding** |
| A1 | Dubbel boeksysteem, dagboeken | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| A2 | Boekingsregels & automatische koppelingen | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ ✅ |
| A3 | Omslagboekingen (periodiek) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| A4 | Grootboekschema + RGS-koppeling | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| A5 | Proefbalans, controle, foutcontrole | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| A6 | Boekjaar afsluiten & locken | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| A7 | Beheer rekeningschema (eigen rekeningen) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **B. Facturatie** |
| B1 | Facturen maken (huisstijl, logo, PDF) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| B2 | E-facturatie (UBL/PDF) & versturen | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅* |
| B3 | Peppol / UBL BIS 3.0 | ⭐ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅* |
| B4 | Offertes & verkoopkansen (CRM) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| B5 | Orderbevestiging / verkooporder | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| B6 | Creditnota's & correctiefacturen | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| B7 | Periodieke / terugkerende facturen | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| B8 | Facturen per project/uren | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| B9 | Betalingskorting / incassokosten / split | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| B10 | Debiteurenbehering + betalingsherinnering (email/SMS) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| B11 | Automatische koppeling bankbetaling→factuur | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ ⭐ |
| **C. Inkoop & kosten** |
| C1 | Inkoopfacturen & crediteurenbeheer | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| C2 | Scan & Herken (OCR AI) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ ⭐ |
| C3 | Auto-herkenning leverancier + BTW-correctie | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| C4 | Bestelbonnen & inkooporders | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| C5 | Kostenverdeling, kostenplaatsen/kostendragers | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| C6 | Onkostenregistratie & declaraties | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **D. Bank & betaal** |
| D1 | Automatische bankkoppeling (PSD2/AISP, CAMT.053) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| D2 | Import CAMT.053/054, MT940/942, CSV | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| D3 | Bankboekingen, koppelingen, reconciliatie | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| D4 | Betaalpakket (SEPA-overschrijving) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| D5 | Incassopakket (SEPA-incasso, e-DOM) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| D6 | Betaalrekening (eigen rekening) | — | — | ✅ | — | — | ✅ | — | ✅ | — | ✅ ⭐ |
| D7 | Kassa (punt-of-sale / online verkopen) | — | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | — | ✅ |
| **E. BTW & belasting** |
| E1 | BTW-aangifte (maand/kwartaal/jaar) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| E2 | E-indienen + betalen via Belastingdienst | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| E3 | ICP-aangifte | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| E4 | OSS-rapportage | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| E5 | KOR-beheer + melding | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| E6 | BTW-controle vóór verzending (21-puntencontrole) | ✅ | ✅ | ✅ | ✅ | ✅* | ✅ | ✅ | ✅ | ✅ | ✅ ⭐ |
| E7 | Belastingaangifte (IB/Vpb) & IB-ondernemer | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| E8 | BTW-overzicht per kwartaal/maand | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **F. Rapportage & jaarrekening** |
| F1 | Balans & resultatenrekening (live) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| F2 | Jaarrekening-generator (BW/regime) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ ⭐ |
| F3 | SBR/XBRL-opbouw, validatie & KvK-deponering | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ ⭐ |
| F4 | Kasstroomoverzicht | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| F5 | Budgetten & budget-vs-werkelijk | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| F6 | Dashboards & KPI's | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| F7 | RGS-XBRL export & benchmark | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **G. Vaste activa, voorraad, projecten** |
| G1 | Vaste activa & afschrijving (meerdere methoden) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| G2 | Voorraadbeheer | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| G3 | Projecten & offertes→project | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| G4 | Urenregistratie | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| G5 | Ritten-/kilometerregistratie | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| G6 | Kas-, krediet- en abonnementenbeheer | — | — | ✅ | ✅ | — | ✅ | — | ✅ | — | ✅ |
| **H. Relaties, gebruikers, samenwerking** |
| H1 | Relatiebeheer (klant/leverancier) + KVK-import | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| H2 | VIES BTW-nummercontrole | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| H3 | Multi-administratie & accountantportaal | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ ⭐ |
| H4 | Rollen & rechten | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| H5 | Audit trail / logging | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ ⭐ |
| **I. Platform, data, integraties** |
| I1 | **Native Windows-desktop-app (win32)** | — | — | — | — | — | — | — | — | ✅ | ✅ ⭐ |
| I2 | **Webbrowser-app (pariteit)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| I3 | **Lokale opslag + optionele cloudsync** | — | — | — | — | — | — | — | — | — | ✅ ⭐ |
| I4 | **Offline boekhouden (verplicht)** | — | — | — | — | — | — | — | — | — | ✅ ⭐ |
| I5 | API / open koppelingen (webshop, kassa, CRM, payroll) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ ⭐ |
| I6 | Data-eigendom & exit (migratie/export) | ⭐ | — | — | — | — | — | — | — | — | ✅ ⭐ |

> **Conclusie parity (gecorrigeerd 8-11-2026).** De matrix hierboven beschrijft het **ontwerp**,
> niet de stand van de code. De kolom "Wij" stond op ✅ voor functies die in werkelijkheid alleen
> als rekenkern bestaan of nog ontbreken. De bron van waarheid is sinds 8-11-2026
> [`docs/PARITEIT-CONCURRENTEN-2026-11-08.md`](docs/PARITEIT-CONCURRENTEN-2026-11-08.md): daarin
> staat per capability `GEBOUWD`, `DEELS`, `KERN` of `ONTBREEKT`, met bewijs in de code. De
> onderscheidende as blijft **I1–I4 en I6** (native Windows + web + lokale/offline opslag met cloud
> als keuze, en een open data-model met migratiepad vanuit andere pakketten), maar "alles van de
> markt" is op 8-11-2026 **niet** waargemaakt.
>
> **E-facturatie (B2/B3), stand 8-11-2026.** De app maakt een UBL 2.1/Peppol BIS 3.0-document van
> een definitieve verkoopfactuur of creditnota en biedt dat als download aan
> (`crates/boekhoud-app/src/efactuur.rs`, Tauri-commando `e_factuur`, knop op `FactuurPagina`).
> **Verzenden en ontvangen via Peppol zijn niet gebouwd**; de ✅ in B2/B3 betekent dus "het document
> kan worden gemaakt", niet "de app verstuurt het". Zie P-02 in het pariteitsdocument.
>
> **Ontvangen e-factuur inlezen (UBL-IN-1 t/m UBL-IN-5, 8-11-2026).** Op het inkoopformulier leest
> *E-factuur (UBL) inlezen* een UBL-XML-bestand van een leverancier: het formulier wordt gevuld
> (leverancier alleen bij een eenduidige match, btw-code alleen bij categorie S/Z met precies één
> aftrekcode), de rekenkern beoordeelt btw en totaal (KV-B4, anders *Hulp nodig*) en pas *Boeken*
> legt vast, met het XML-bestand ongewijzigd als origineel. Een creditnota wijst naar de
> gecrediteerde factuur. Ontvangen via Peppol is niet gebouwd.

---

## 5. Functionele modules

Elke module heeft: **Doel · Kernfuncties · NL-specifieke regels · Afhankelijkheden · Pariteit.**

### 5.1 Module: Start & Instellingen (Administratiebeheer)

**Doel:** Het beheer van één of meer administraties (boekhoudingen), inclusief opzet, fiscaliteit en rechten.

| Functie | Beschrijving |
|---|---|
| **Startkeuze (werkwijze)** | **Gebouwd (STARTMODUS-1, 30-10-2026).** Vóór de administratiewizard kiest de gebruiker hoe hij werkt, in gewone taal: (1) **alleen op deze computer** met één gebruiker en meerdere administraties, (2) **op deze computer, met cloud** (account nodig), (3) **samenwerken op deze computer** met meerdere gebruikers, account per persoon en rechten, of (4) **alleen in de browser** met een account per persoon en rechten. Alleen werkwijze 1 is kiesbaar; 2, 3 en 4 staan zichtbaar met "Nog niet beschikbaar" en de reden. De keuze wordt nog niet bewaard en vraagt bij werkwijze 1 geen account. |
| **Administratie aanmaken** | Wizard: naam, KvK-nummer/RSIN (optioneel automatisch ophalen), rechtsvorm, vestiging, branche, startdatum boekhouding, BTW-nummer(s), contactgegevens, huisstijl. **Gebouwd (stand 25-10-2026):** stap 1 naam, soort (onderneming of particulier), rechtsvorm en bij een vof het aantal vennoten; stap 2 startdatum, btw-tijdvak (verplicht) en aantal medewerkers; stap 3 branche, werkwijze en diepte van het rekeningschema; stap 4 klanten en kenmerken; **stap 5 (alleen een onderneming, besluit IKWIL-1) de bedrijfsgegevens, alle optioneel**: adres, postcode, plaats, KvK-nummer, btw-identificatienummer, IBAN en e-mailadres. Stap 5 wordt na de inrichting bewaard als de rol *Instellingen — Bedrijf* S heeft; de kern controleert elk veld. Mislukt alleen dat bewaren, dan kan de gebruiker de bedrijfsgegevens aanpassen (de inrichting zelf is dan niet meer te wijzigen, zodat een gewijzigd voorstel nooit stil niet wordt toegepast) of zonder doorgaan. **Niet gebouwd:** KvK-gegevens automatisch ophalen, vestiging, huisstijl. Branche, werkwijze, klanten en aantal medewerkers worden gevraagd maar door de regelgebaseerde inrichting niet gebruikt (`VOORTGANG.md` F3104). |
| **Eerste start zonder administratie** | **Gebouwd (besluit IKWIL-1, 25-10-2026).** Bij de eerste start toont de app eerst de wizard, met op stap 1 de knop **Overslaan — later een administratie aanmaken**: een administratie is niet verplicht. Na overslaan opent de app (ook bij de volgende start) het **startscherm** met een beperkt menu (*Startscherm*, *Hub* als de chatdienst is ingesteld, *Box 3*, *Back-up terugzetten*, *Over*) en vier tegels: *Administratie aanmaken* (hoofdactie), *Oefenadministratie openen*, *Back-up terugzetten* en *Box 3 berekenen* (Stitch-ontwerpen `design/REVIEW.md` §143–§146). Zonder administratie bestaan geen rechten en dus geen module-items. Na het aanmaken van een administratie is *Overslaan* niet meer te zien. |
| **Snelle acties en veelgebruikt** | **Gebouwd (besluit IKWIL-1, 25-10-2026).** Het dashboard toont "Ik wil …" met tegels voor de vaakst gedane taken, en het menu de groep *Veelgebruikt* (`ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` §3.1 en §5.1). De app telt daarvoor lokaal hoe vaak de gebruiker een actie of menu-item kiest: alleen in de opslag van de webview op deze computer (al per Windows-gebruiker), alleen sleutels (actie-id of route), hoogstens 100 per soort en 10.000 per sleutel, nooit naar een server. Elke tegel en elk item bestaat alleen met het recht dat de doelpagina eist. |
| **Tiles aanpassen** | **Gebouwd (besluit TILES-1, 09-11-2026, ter bevestiging).** Een knop *Tiles aanpassen* bij "Ik wil …" opent een venster met de schakelaar *Automatisch ordenen* (standaard aan: volgorde op gebruik). Uit: de gebruiker sleept tiles tussen *Op het startscherm* (6 plekken) en *Beschikbare tiles* (elke snelle actie en elke menupagina waarop hij recht heeft), of gebruikt de min- en plusknoppen of het toetsenbord; elke handeling wordt meteen bewaard, per gebruiker en per administratie, alleen op deze computer. *Maak Tile* koppelt een icoon uit een vaste set aan een bestaande actie; de tekst volgt uit de actie. Ontwerp: `docs/IKWIL-TILES-FO.md`. |
| **Rechtsvorm & fiscaliteit** | Keuze: eenmanszaak / eenpersoons-BV / VOF / BV / NV / stichting / vereniging. Het **btw-tijdvak** kiest de gebruiker verplicht in de intake en wordt nooit afgeleid (F70). Uit de rechtsvorm volgen (nog niet gebouwd) KOR-toepasbaarheid, IB/Vpb, RGS-profiel en jaarrekeningregime. Voor **stichting en vereniging** is sinds 20-11-2026 fase SV-1 gebouwd (eigen rekeningschema met reserves en fondsen, jaarafsluiting, *Staat van baten en lasten*); de volgende fasen staan in [`docs/STICHTING-VERENIGING-FO.md`](docs/STICHTING-VERENIGING-FO.md). |
| **Meerdere administraties** | Accountant-view met portfolio-overzicht, snel wisselen tussen administraties, status per dossier (zie H3). |
| **Boekjaren & perioden** | Aanmaken en afsluiten, verplichte velden per periode. Een afgesloten periode wordt **niet** heropend: correcties lopen via een tegenboeking in een open periode (invariant I4, `CLAUDE.md` §0.6; gecorrigeerd 16-10-2026). **Boekjaarindeling (gebouwd 12-11-2026, punt 47; besluiten BJ-01 t/m BJ-06):** het kalenderjaar is de standaard; een administratie kan een gebroken boekjaar van hele maanden vastleggen (bijvoorbeeld 1 juli t/m 30 juni) en een verlengd of verkort eerste of laatste boekjaar van 1 t/m 24 maanden. Een rechtspersoon bevestigt dat het boekjaar in de statuten staat (art. 2:10a BW), een eenmanszaak of vof dat de aard van de onderneming het rechtvaardigt (art. 3.66 Wet IB 2001); de app beoordeelt dat niet. Een boekjaar heet naar het kalenderjaar waarin het eindigt ("boekjaar 2025/2026 (1-7-2025 t/m 30-6-2026)"). Perioden blijven kalendermaanden; de jaarafsluiting, de balans (resultaat lopend boekjaar) en het jaar van de rapportperioden volgen het boekjaar. **Btw-tijdvakken blijven maand, kwartaal of kalenderjaar** (BJ-04). Een boekjaar met een gesloten maand of jaarafsluiting wordt niet heringedeeld (I4; kern en databasetriggers). Twee boekjaren die in hetzelfde kalenderjaar eindigen (bijvoorbeeld bij een omzetting) zijn toegestaan (BJ-06, besluit R2-BJ-O3 van 20-10-2026, bevestigd door de operator op 12-11-2026; migratie 390): de sleutel van een boekjaar en van zijn jaarafsluiting is de **einddatum**, het nummer (het eindjaar) is alleen de naam. De naam onderscheidt zulke boekjaren uit de bron met begin en einde ("boekjaar 2025 (1-1-2025 t/m 31-3-2025)" en "boekjaar 2025 (1-4-2025 t/m 31-12-2025)"); een volgnummer is niet nodig, want twee boekjaren met hetzelfde eindjaar zijn nooit allebei een kalenderjaar. *Boekjaar afsluiten* toont en sluit beide afzonderlijk af (op einddatum); boekjaren worden op volgorde afgesloten. De vof-verdeling, het kapitaalverloop en de winstberekening kennen het boekjaar alleen op nummer: eindigen er in dat jaar twee boekjaren, dan **weigeren** zij met een Nederlandse melding in plaats van over het verkeerde boekjaar te rekenen, en de databasetrigger van de vof-jaarboeking eist de afsluiting van het laatste boekjaar met dat nummer (migratie 390). De winstbestemming en de jaarrekening kiezen nog op nummer (`REPORTED`, `docs/BESLUITEN-FISCAAL.md`). Voor een IB-ondernemer blijft het fiscale gevolg van twee einden in één jaar `ONBEKEND` (O28). Boven twaalf maanden meldt de app bij een eenmanszaak of vof dat de IB het boekjaar splitst (art. 3.66 lid 3) zonder dat te berekenen. Rechten: *Boekhouding — Perioden afsluiten* (L lezen, S vastleggen), met auditregel. **Niet gebouwd:** 52/53-wekenboekjaren (BJ-02), het scherm om de indeling in te stellen (vraagt een Stitch-ontwerp; de desktop heeft de commando's `boekjaarindeling` en `stel_boekjaarindeling_in`), de markering "laatste tijdvak van het boekjaar" in de btw-aangifte (BJ-05, BJ-08), de KIA-weigering in de kern (BJ-07) en de jaarrekening over een afwijkend boekjaar (blijft "onvolledig"). |
| **Instellingen-dialoogvensters** | Bedrijfsgegevens, factuursjablonen, belastingen, BTW, betalingsvoorwaarden, nummerreeksen, NAW-t/PERSON-nummerreeks voor bankmutaties, vaste catalogi. **Nummerreeksen (gebouwd, IW-S01a, 1 november 2026):** één reeks per administratie voor elk van de vijf documentsoorten die het product kent — verkoopfactuur, creditnota, offerte, inkoopfactuur en herinnering — met per reeks een voorvoegsel (`JJJJ` wordt het jaar van het document), een volgend nummer, een startnummer en de keuze of de reeks elk jaar opnieuw begint. Er is één reeks per documentsoort, niet meer: reeksen voor projecten of orders bestaan niet in het product en zijn uit het inrichtingsvoorstel verwijderd. **Termijnen (gebouwd, 6 november 2026):** onder *Instellingen → Meldingen* stelt de gebruiker per computer de termijnen van het meldingscentrum in (back-up 7/30 dagen, vervallende inkoopfactuur 3 dagen, naderende btw-aangifte 7 dagen, opslagwaarschuwing 1024 MB en het plannerinterval van 15 minuten) en onder *Bank → Afschrift importeren* hoe vaak de downloadmap automatisch wordt gecontroleerd (standaard 30 seconden, 10–300). De standaardwaarden zijn het gedrag van vóór deze instelling; de app berekent of boekt niets anders door een gewijzigde termijn. |
| **Bevestigingen per handeling** (besluit BEVESTIG-1, 05-11-2026) | **Gebouwd in de webclient en de desktop.** Bij negen handelingen kiest de gebruiker of de app het de volgende keer opnieuw vraagt: periode afsluiten, boekjaar afsluiten, vaste activa afstoten, btw-herziening boeken, een belegging verwijderen, een offerte verwijderen, een cloudadministratie archiveren, de configuratie terugzetten en een koppeling verwijderen. Een offerte **verzenden** blijft altijd een menselijke bevestiging vragen (I7); die staat daarom niet in deze lijst. De keuze staat per computer in `localStorage` (`boekhouder.bevestigingen`), is standaard *blijven vragen* en is op *Instellingen → Bevestigingen* per handeling en met *Alles weer op vragen zetten* terug te zetten. Beveiligings- en wettelijke bevestigingen (gegevens naar China, herstel met wachtwoord, inlogcode, privéadres) blijven altijd. |
| **Automatisch bewaren, geschiedenis en menu Bestand** (06-11-2026) | **Gebouwd (ontwerpen `docs/AUTOSAVE-FUNCTIONEEL-ONTWERP.md`, `docs/UNDO-REDO-FUNCTIONEEL-ONTWERP.md`, `docs/BESTAND-MENU-FUNCTIONEEL-ONTWERP.md`).** Formulierinvoer wordt tijdens het typen in de versleutelde database bewaard (debounce 800 ms, maximaal 2 s) en na een crash of het verlaten van het scherm aangeboden; de statusbalk van de desktop noemt de stand en het tijdstip van de laatste geslaagde opslag. Een formulier heeft invoer-undo (256 stappen, Ctrl/Cmd+Z, Ctrl/Cmd+Shift+Z, Ctrl+Y) en een geschiedenispaneel met een knop per stap en selectievakjes voor meerdere stappen tegelijk. Bewerkbare stamgegevens (bedrijfsgegevens en relatie) hebben een **revisiehistorie**: per versie wie, wanneer, de reden en de gewijzigde velden; herstellen schrijft een **nieuwe** versie met een verplichte reden en een auditregel (I4). Het menu **Bestand** heeft *Bewaren* (Ctrl+S, dezelfde weg als de knop Opslaan), *Bewaren als…* (Ctrl+Shift+S; de volledige export als het formulier geen eigen export heeft), *Openen…* (Ctrl+O → gegevens importeren; een back-up terugzetten blijft een eigen procedure), *Nieuwe administratie* en *Afdrukken*. Automatisch bewaren boekt, dient in of verzendt niets (I6, I7). Nog niet aangesloten: de overige P0-formulieren (factuur, memoriaal, inkoop, bank, activa, btw- en IB-wizard, administratie-intake). |
| **Snelle schermknoppen in de bovenbalk** (26-11-2026) | **Gebouwd in de gedeelde client van de webclient en de desktop; de Windows-runtime is in deze sessie niet geprobeerd.** Rechts in de bovenbalk, naast de meldingenbel (en de autopilotknop zodra die er is), staan drie vierkante pictogramknoppen van 44 × 44 px: **Vorig scherm** (pijl naar links), **Scherm afdrukken** (printer) en **Hulp** (vraagteken in een cirkel). *Vorig scherm* gebruikt de browserhistorie (`history.back()`) met een index in `history.state`, bewaart de volledige hash (dus ook een relatie-id) en staat uit zolang er geen vorig scherm is. *Scherm afdrukken* roept `window.print()` aan en is de enige globale afdrukknop: de commandobalk houdt *Bestand*, de formulieropdrachten en de tekstlink naar het helpcentrum. *Hulp* opent het bestaande contextuele hulppaneel van het scherm met *Meer uitleg*, Escape en focusbeheer; de tekstlink *Hulp* blijft naar `#/hulp/begrippen` gaan. Na een schermwiseling gaat de focus naar het hoofdgebied (`#hoofdinhoud`), tenzij een invoerveld of een open venster de focus heeft. Geen van de knoppen verzendt, boekt of wijzigt gegevens (I6, I7). Ontwerp: Stitch `bovenbalk-01-actieknoppen-licht`, **ACCEPTED WITH NOTES** (`design/REVIEW.md` §252). |
| **Weergavethema** | De gebruiker kiest in *Instellingen → Over* tussen **systeem**, **licht**, **donker** en **hoog contrast**. De keuze geldt per computer en wordt lokaal bewaard; de systeemkeuze volgt de instelling van het besturingssysteem. Het thema wordt al vóór de eerste schildering toegepast, zodat het scherm niet eerst licht flitst. Afdrukken en rapporten blijven altijd de lichte, afdrukbare opmaak houden. |
| **Extra thema's en tabellen** (besluit THEMA-1, 25-10-2026; aangevuld met THEMA-2a en THEMA-2b, 02-11-2026) | Daarnaast **kleurenblindvriendelijk**, **marine en amber**, **levendig** (kleurverlopen en korte animaties, uit bij verminderde beweging), **verloop (licht)** en **verloop (donker)** (sinds THEMA-3f opgegaan in **Verloop Licht** en **Nocturne Ledger**, zie de volgende rij) en een **eigen thema** waarin de gebruiker elk kleurtoken kiest, met een contrastmeting die tekorten noemt. Tabellen tonen standaard afwisselende rijkleuren (zebra); de gebruiker zet dat uit of kiest per thema eigen rijkleuren. Ook deze keuzes gelden per computer en worden vóór de eerste schildering toegepast; papier blijft licht en zonder gekleurde rijen. UI-spec §2.2. |
| **Verloop Licht, Nocturne Ledger en lettertypen** (besluiten THEMA-3 en LETTER-1, 02-11-2026; neemt Verloop van THEMA-2a/2b op, THEMA-3f) | Twee thema's uit Google Stitch met kleurverlopen op pagina, zijbalk, actief menu-item, hoofdknop en kerncijfers, de verloophero en micro-animaties op aanmeldscherm en onboarding (uit THEMA-2a/2b) en een fijn raster op de achtergrond: **Verloop Licht** (licht) en **Nocturne Ledger** (donker). Elk thema heeft eigen lettertypen voor **tekst**, **koppen** en **bedragen en nummers**, met een korte uitleg waarom; de gebruiker kiest per onderdeel een ander meegeleverd lettertype (Inter, Manrope, Hanken Grotesk, JetBrains Mono of het systeemlettertype; voor bedragen alleen lettertypen met cijfers van gelijke breedte). Dezelfde thema's en lettertypen in browser, desktop en mobiele app (zonder eigen thema op mobiel); keuze per apparaat. Ontwerp `docs/THEMA-MOBIEL-FO.md`. |
| **Tekstgrootte** | De gebruiker kiest in *Instellingen → Over* tussen **Standaard (100%)**, **Groot (115%)**, **Groter (130%)** en **Grootst (150%)** (besluit TEKST-1). De hele interface schaalt mee (tekst, regelhoogtes en afstanden); de keuze geldt per computer, wordt lokaal bewaard en vóór de eerste schildering toegepast. Afdrukken blijven op de standaardgrootte. Geldt voor de webclient en de desktop. De mobiele app heeft geen eigen keuze; of zij de tekstgrootte van Android volgt, is **ONBEKEND** (niet getest). |
| **Werkplek** (09-11-2026) | In *Instellingen → Over* kiest de gebruiker per computer: **regels per lijst** (25/50/100/200), **agenda vooruit** (14/30/60/90 dagen), **tijdregistratie** (15/30/45/60 minuten) en de **rol van een nieuwe praktijkklant** (accountant/boekhouder). De standaard blijft het gedrag van vóór de instelling (200/30/30/accountant). De keuze geldt voor de lange lijsten van Relaties, Praktijk → Klanten en Praktijk → Werk, het beginbereik van de praktijkagenda, de standaardminuten bij het boeken van tijd en de vooraf gekozen rol bij *Klant toevoegen*; zij verandert geen recht, berekening of opgeslagen boekhoudkundig gegeven. |
| **Eenvoudige weergave** (besluit BEGIN-1, 23-10-2026) | Een voorkeur per computer naast het thema: **eenvoudig** (standaard voor een eenmanszaak en een particulier) of **volledig**. De eenvoudige weergave ordent het menu naar taak, in gewone taal, en zet schermen voor vakmensen onder *Meer — voor gevorderden*; zij verandert geen rechten. De onboarding vraagt in gewone taal (uitleg per rechtsvorm, *Weet ik niet* bij het tijdvak met de plek waar het staat, de KOR als vraag die bij *ja* wordt vastgelegd) en kiest de diepte van het rekeningschema uit de werkwijze. Hulp: de pagina *Begrippen* en uitleg bij vaktermen; *Waar vind ik mijn bankafschrift?* per bank, alleen met stappen van de officiële hulppagina van die bank. **Iets anders vastleggen:** drie vragen (geld in of uit; waarvoor; btw-percentage op de bon); de rekenkern controleert en rekent via de controle van een kasmutatie; met een bank- of kasrekening legt de gebruiker het zelf vast, met eigen geld wordt het een memoriaalconcept dat hij in *Nieuwe boeking* boekt (I5, I6). Uitwerking: `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` §5.13. |
| **Leningen met aflossingsschema** (punt 49, 11-11-2026) | **Gebouwd.** Scherm *Boekhouding → Leningen* (ontwerp `design/REVIEW.md`, *Leningen en aflossingsschema*). Een opgenomen of verstrekte lening legt naam, tegenpartij (relatie, optioneel), hoofdsom, ingangsdatum, looptijd in maanden, rente per jaar, aflossingsvorm (annuïteit, lineair, aflossingsvrij), frequentie (maand, kwartaal, jaar) en drie door de gebruiker gekozen grootboekrekeningen vast (lening, rente, bank). De rekenkern maakt het schema: rente per termijn = restschuld × jaarrente / termijnen per jaar, HALF_UP op centen per termijn (I2); een annuïteit heeft een vast, op centen afgerond termijnbedrag; de laatste termijn lost de restschuld exact af. Het **kortlopende deel** is de aflossing in de twaalf maanden na de peildatum. De rente heeft geen standaard (G4). De voorwaarden zijn onwijzigbaar; een lening kan worden vervallen verklaard en wordt nooit verwijderd (bewaarplicht). *Boekingsvoorstel maken* maakt van de komende termijn een **memoriaalconcept** op de vervaldatum (opgenomen: debet lening en rente, credit bank; verstrekt: omgekeerd); er wordt niets geboekt tot een mens het concept boekt (I6). De status per termijn (open, concept, geboekt) volgt uit de omschrijving `Lening <nr> termijn <n>/<N>`. Koppelen aan een bankmutatie gaat na het boeken via de bestaande koppelroute van de bank. Rechten: *Boekhouding — Boeken* (lezen, schrijven). Een lening aan of van de DGA loopt via de rekening-courant DGA; de module rekent daar geen afwijkende rente voor. Niet gebouwd: de cloudroute (de cloudpoort meldt *niet beschikbaar*) en een btw-markering van de renteregel. |
| **Rekeningschema-beheer** | Eigen rekeningen aanmaken; koppelen aan RGS; type (activ/passiva/kosten/opbrengst); BTW-codelink; inactief; "wijzigingen vastleggen na" voor geboekte periode. Meegeleverde rekeningen per rechtsvorm (V207, `docs/BESLUITEN-FISCAAL.md` REK-01): eenmanszaak privé-opnamen/-stortingen, vof rekeningen per vennoot 2–5 (aantal bij het inrichten; vijf is het maximum van RGS 3.7), bv rekening-courant DGA, Vpb en dividend. Actie "meegeleverde rekeningen bijwerken" voegt nieuwe meegeleverde rekeningen toe aan een bestaande administratie zonder iets te wijzigen of te verwijderen; rekeningen die niet meer worden meegeleverd (`9500`/`9501`, `2440`) krijgen een waarschuwing en de gebruiker zet ze zelf inactief. |
| **Gebruikers & rechten** | Rollen uit §2.2; per rol per module rechten; extra-meisrestrictie per administratie; gast-/API-toegang beperken. |
| **Audit & beveiliging** | Auditlog van wijzigingen (wie/wat/wanneer/van-waar); inlogpogingen; sessiebeheer; 2FA; back-up/herstel. |
| **Automatisch vergrendelen (desktop)** | **Gebouwd (V262, 20-10-2026; besluiten LOCK, LOCK-2, M8, HELLO en MVP-10):** na een tijd zonder invoer vergrendelt de desktop. Instelbaar in *Instellingen › Beveiliging* op 1, 5, 15, 30 of 60 minuten, standaard 15; "nooit" is geen keuze. De tijd geldt per computer (`instellingen.json`). **Inactiviteit** is: geen toets, klik, scroll, aanraking of focuswissel (Tab, schermlezer) in het venster, en geen muisbeweging terwijl het venster de focus heeft; achtergrondverzoeken tellen niet. **Waarschuwing vooraf** (WCAG 2.2.1): 60 seconden voor het vergrendelen (bij 1 minuut 30 seconden) een melding met de knop "Ik ben er nog"; elke invoer verlengt. De tijd is de grootste van de monotone klok en de wandklok, zodat de slaapstand meetelt en een teruggezette klok niets uitstelt; na het hervatten opent de invoer waarmee de computer wordt gewekt niets. **Met de tweefactorgrendel** gaat de sessie in de desktop zelf op slot: elk werkomgevingscommando weigert tot een geldige code of herstelcode, en als vangnet vergrendelt de desktop ook zelf na de ingestelde tijd plus 30 seconden als het venster niets meldt. Ook een gescande bon wordt dan vergeten en zijn afbeelding geweigerd. Een structurele test controleert dat elk geregistreerd commando het slot raakt of bewust is uitgezonderd. Wat niet was opgeslagen, komt na het ontgrendelen uit het kladblad terug (automatisch bewaren, sinds 06-11-2026 voor bedrijfsgegevens en relaties; de overige formulieren volgen). Op slot of afgeschermd toont het venster een neutrale titel. **Zonder grendel** verschijnt een afschermscherm dat alle gegevens verbergt, met één klik opent en zegt dat dit geen beveiliging is; de invoer blijft dan staan. Eén venster (`main`). Het ontwerp volgt het bestaande vergrendelscherm; de Stitch-ontwerpen van 20-10-2026 staan in `design/stitch/afschermscherm-licht-normaal.png`, `beveiliging-vergrendelen-licht-normaal.png`, `beveiliging-vergrendelen-licht-fout.png` en `waarschuwing-vergrendelen-licht-normaal.png` (beoordeeld in `design/REVIEW.md` §41–§44). Niet gebouwd: de appbrede vergrendeling van de mobiele app (§5.20.8 P1-T2). |
| **Beveiligingsoverzicht (desktop)** | **Gebouwd (30-11-2026, eerste bouwstap van besluit BN-B9):** tab *Overzicht* op *Instellingen → Beveiliging*, alleen voor wie gebruikers beheert. Toont zonder iets te wijzigen: open punten (waarschuwing van de sleutelkluis, ontbrekende of mislukte back-up), de stand van dit apparaat met de laatste back-up van de installatie, gekoppelde telefoons, per lokaal profiel de rollen, het aanmelden en de tweede factor, en per administratie MCP-server en externe toegang. Een onleesbaar onderdeel staat als "Onbekend". De beveiligingsniveaus zelf zijn `ONTWERP` (`docs/BEVEILIGINGSNIVEAUS-FO.md`) |

**Afhankelijkheden:** alle overige modules.

---

### 5.2 Module: Relatiebeheer (CRM & debiteuren/crediteuren)

**Doel:** Centraal beheer van klanten, leveranciers, prospects en contactpersonen, inclusief fiscale en commerciële attributen.

| Functie | Beschrijving |
|---|---|
| **Relatiekaart** | **Gebouwd (migratie 007):** naam, adres, e-mail, btw-nummer, KvK, betaaltermijn en bankrekening (IBAN). **Gebouwd 11-11-2026 (punt 17, migratie 384, SQLite én MySQL; Stitch-ontwerp `golf4-relatiekaart`, `design/REVIEW.md` *Golf 4*):** op dezelfde kaart (stap *Contact en betaling* van het relatieformulier, geen nieuw scherm) de secties *Contact* (e-mailadres voor facturen, telefoon en een lijst contactpersonen met naam, functie, e-mailadres en telefoon; hooguit twintig, de naam is verplicht) en *Betalen en incasso* (IBAN, betalingstermijn, **kredietlimiet** en **incassotype** *Geen*, *SEPA Core* of *SEPA B2B*, met een knop naar de machtigingen op dezelfde kaart). De kredietlimiet is een bedrag boven 0 met hoogstens twee decimalen (opgeslagen als hele centen, I1); **leeg is geen limiet**. **Een overschreden kredietlimiet geeft alleen een melding** (`debiteuren.kredietlimiet`, `docs/MELDINGSCENTRUM-FO.md` §7.3): zodra het openstaande bedrag van de relatie **strikt boven** de limiet ligt (zelfde bron als de ouderdomsanalyse: eigen en externe facturen, vereffeningen, beginposten, creditnota's verrekend) ontstaat er één melding per relatie met een verwijzing naar haar kaart, zonder bedrag of naam in de tekst; de melding lost op zodra het bedrag tot of onder de limiet zakt of de limiet vervalt. **Er wordt niets geblokkeerd**: facturen blijven te maken. Het incassotype is een gegeven van de kaart; het incassobestand van de app kent alleen SEPA Core, dus een relatie met *SEPA B2B* komt niet in een incassovoorstel (de factuur staat dan bij *Overgeslagen* met die reden); *Geen* houdt een bestaande machtiging gewoon werkend. **Persoonsgegevens (AVG):** de contactpersonen en het telefoonnummer staan niet in het auditlog (daar blijkt alleen *dat* en hoeveel er wijzigde), staan niet in de antwoorden van de MCP-tools en niet in het samenwerkingspakket (die kiezen hun velden uitdrukkelijk), maken wel deel uit van de volledige export en van de end-to-end-versleutelde sync. **Niet gebouwd:** de nieuwe velden in de cloud-API en de cloudclient (de PHP-server schrijft ze niet; een cloudrelatie heeft ze dus leeg), mutatievoordeel, kostenplaats en fiscaliteit (V065 en later). |
| **Rechtsvorm** | **Gebouwd 15-11-2026 (A26, F9969, besluiten A26-1 t/m A26-6; migratie 341, alleen in de desktop).** In stap 1 van het relatieformulier kiest de gebruiker de rechtsvorm: onbekend (standaard, ook voor elke bestaande relatie), particulier, eenmanszaak, vof, maatschap, cv, rederij, of een rechtspersoon (bv, nv, stichting, vereniging, coöperatie, onderlinge waarborgmaatschappij, kerkgenootschap, overheid of publiekrechtelijk lichaam, buitenlandse rechtspersoon; BW 2:1-2:3). Een particulier kan alleen *Particulier* of *Onbekend* zijn. De rechtsvorm bepaalt alleen of een gekoppelde AI-client (MCP) de naam ziet: bij een rechtspersoon wel, anders een schuilnaam `[RELATIE_nummer]`; het scherm toont welke. Facturen, btw en boekingen veranderen er niet door. Wijzigen vraagt *Relatiebeheer* S en geeft een auditregel (oud → nieuw). |
| **CRM-dossier en tijdlijn** | **Kern, opslag (migratie 421), use-case en Tauri-commando's gebouwd 19-11-2026 (CRM-DOSSIER-1); het scherm staat nog niet in `main` en wacht op een geaccepteerd Stitch-ontwerp (`docs/BESLUITEN.md` §276).** Het dossier bundelt alle interacties: verkoopfacturen en hun betalingen, herinneringen, inkoopfacturen en hun betalingen, contracten (abonnementen), offertes, aan de relatie gekoppelde kansen en vrije notities. De tijdlijn toont de laatste **drie jaar** en het contactvolume per maand, met groen (positief), rood (negatief) en grijs (neutraal); de tabel toont de volledige bewaartermijn van **zeven jaar**, inclusief de jaren op de tijdlijn. Oudere interacties blijven in hun bron opgeslagen en verschijnen niet in het dossier. De vrije notitie (datum, tekst, ervaring) is de enige nieuwe gegevenssoort en is de vrije tekst bij de relatie. Rechten: *Relatiebeheer* **L** voor het dossier, **S** voor een notitie vastleggen of wijzigen en **V** voor verwijderen. De cloudclient kent het dossier niet; daar blijft de kaart weg met een eerlijke melding. |
| **Relaties aanmaken via KvK** | Automatisch ophalen van bedrijfsgegevens via RSIN/KvK; opslaan met bevestiging. |
| **VIES BTW-nummercontrole** | Automatische check op EU-BTW-nummer bij opslaan én bij verzenden factuur; groen/rood/oranje status; caching en hercontrole. **Sinds 21-10-2026 (besluit KV-V177, WP-KV-A2): de controle bij VIES op verzoek van de gebruiker is gebouwd** (knop *Controleren bij VIES* op de relatiekaart; `crates/boekhoud-vies` is workspace-lid). **Niet gebouwd:** de controle bij het opslaan van een relatie, bij het verzenden van een factuur, caching en hercontrole op een schema; de app controleert alleen op een handeling, nooit op de achtergrond. |
| **VIES-controle vastleggen** | **Gebouwd 20-10-2026 (MVP-6, V075); netwerkcontrole gebouwd 21-10-2026 (KV-V177).** Op de relatiekaart (alleen bij een opgeslagen btw-id) kan de gebruiker met *Controleren bij VIES* de officiële EU-dienst rechtstreeks vanaf de pc laten controleren; het resultaat wordt met datum vastgelegd en er komt een auditregel bij. Een storing, time-out of limiet wijzigt de status nooit: de melding zegt "VIES is niet bereikbaar" en de vorige status blijft staan. Daarnaast kan de gebruiker de uitkomst van zijn eigen controle op de VIES-site vastleggen: datum (niet in de toekomst), geldig of ongeldig, het raadplegingsnummer als VIES dat gaf (optioneel; letters, cijfers, spaties, streepjes) en wie de controle deed. Het adres van de VIES-site staat als tekst en link op het scherm (desktop: *Openen in de browser*). Een controle is **append-only** (nooit wijzigen of verwijderen; een vergissing herstelt de gebruiker met een nieuwe controle) en krijgt een auditregel; een relatie met een vastgelegde controle wordt niet verwijderd. De VIES-status van de relatie is de **laatst vastgelegde** controle (volgorde van vastleggen, niet de datum: zo herstelt een nieuwe vastlegging ook een vergissing met een te late datum). Een nieuwe relatie begint altijd als "niet gecontroleerd" (ook bij een import). Rechten: lezen en vastleggen als *Relatiebeheer* L en S. **Gevolgen:** een uitkomst *ongeldig* in de laatst vastgelegde controle van het **huidige** btw-id blokkeert een nieuwe 0%-factuur (intracommunautaire prestatie) aan die relatie (`CLAUDE.md` hoofdstuk 5), ook als het btw-id tussendoor is gewijzigd en teruggezet; "niet gecontroleerd" blokkeert de factuur niet (alleen een waarschuwing; P08 blokkeert wel het gereedmelden; F937); controlepunt **P08** in de btw-aangifte slaagt per afnemer alleen met een **geldige laatste controle die op of na de eerste dag van het aangiftetijdvak** is gedaan (behoudende keuze: er is geen wettelijke termijn vastgesteld; vraag aan de operator, `VOORTGANG.md` F922). Zo kan een tijdvak met ICP "gereed" worden. |
| **Debiteurenbeheer** | Openstaande facturen, ouderdomsanalyse (30/60/90+), betalingsherinneringen (e-mail/SMS/PDF) — templates & automatische herinnering; incassostappen. **Gebouwd (MVP): ouderdomsanalyse per klant** op een kiesbare peildatum in vijf klassen (niet vervallen, 1–30, 31–60, 61–90, meer dan 90 dagen na de vervaldatum), door de rekenkern verdeeld uit het openstaande bedrag per factuur. |
| **Crediteurenbeheer** | Openstaande inkoopfacturen, betaalstatus, betaalvoorstel; herkende facturen met suggestie. **Gebouwd (MVP): ouderdomsanalyse per leverancier** met dezelfde vijf klassen en kiesbare peildatum. |
| **Debiteuren-/crediteurenconversatie & e-mail** | E-mailhistorie bij relatie; PDF/factuur meesturen vanuit de relatie. |
| **Relatietypes** | Klant, leverancier, kl én leverancier, prospect; btw-prijzen; per-relatie tarief. |
| **Import/export relaties** | CSV/XLSX-import (met mapping), RGS-relatie, KvK-bulk. |
| **Vertrouwensscore per klant en leverancier** | **`ONTWERP` (opdracht operator 21-11-2026; `docs/VERTROUWENSSCORE-FO.md`).** Per rol een score uit de eigen administratie: voor een klant het percentage facturen op tijd betaald, zonder herinnering en zonder correctie; voor een leverancier de bestaande leveranciersscore (op tijd, volledig, juiste prijs) plus facturen zonder afwijking en zonder correctie. Ongewogen gemiddelde van de onderdelen met een noemer, met de band *Betrouwbaar*, *Let op*, *Risico* of *Te weinig gegevens*; harde signalen (ongeldig btw-id, kredietlimiet, vervallen post ouder dan 90 dagen, ingebrekestelling of oninbaar, onbevestigde IBAN-wijziging, mogelijk dubbel document) verlagen de band en verhogen hem nooit. Getoond als kenteken met uitleg in relaties, relatiekaart, factuur, debiteuren, incasso, inkoopfacturen, inkooporders, crediteuren en betaalrun. Leesmodel zonder opgeslagen score, geen automatische handeling, geen model; standaard uit voor particulieren. Elk deel vraagt de rechten van zijn bron. Besluiten VERTROUWEN-1 t/m VERTROUWEN-6 (25-11-2026); externe bronnen pas na een eigen onderzoek en besluit. Schermen wachten op Stitch. |

**Herinneringen — wat er gebouwd is (sprint 21, migratie 013).** Het stadium (herinnering → aanmaning →
ingebrekestelling → overdragen aan incasso), de wettelijke incassokosten (staffel van het *Besluit
vergoeding voor buitengerechtelijke incassokosten*, BWBR0031432; verschuldigd volgens art. 6:96 lid 4/6 BW)
en de wettelijke rente komen uit de rekenkern (`crates/boekhoud-core/src/herinnering.rs`, invariant I5);
de briefeditor toont die bedragen alleen en rekent niets na. De wettelijke rente (niet-handel) gebruikt
4 % vanaf 01-01-2026 (BWBR0047640); de handelsrente wordt sinds WP4b berekend (zie de aanvulling
hieronder); de dagtelling (365 dagen) en het tijdschema van de brieven staan als
`TE VALIDEREN` zichtbaar in de editor; samengestelde rente na een jaar is niet gebouwd (bedrag onbekend).
Met *Vastleggen en afdrukken* (Debiteurenbeheer **S**) wordt per brief onveranderlijk bewaard: administratie,
factuurnummer, stadium, datum, openstaand bedrag, incassokosten (en of ze verschuldigd waren), rente
(of onbekend), gebruiker en tijdstip, met een auditregel; het hoogste vastgelegde stadium bepaalt de
volgende stap. Verzenden blijft menselijk (I7): de app drukt af of bewaart als PDF en verstuurt niets
(geen e-mail of SMS). Automatische herinneringen en de debiteuren-agent zijn niet gebouwd.

**Aanvulling WP4b (nalevingsaudit 20-10-2026, migratie 041).**
- *Veertiendagenbrief:* de sjablonen noemen de termijn "vanaf de dag nadat deze brief bij u is bezorgd"
  (HR 25-11-2016, ECLI:NL:HR:2016:2704 rov. 3.6.1), nooit "na dagtekening". De kern telt de termijn
  vanaf de dag na **ontvangst**: een bevestigde ontvangstdag, of anders de bezorging op de tweede dag na
  verzending zonder zondag, maandag en erkende feestdagen (rov. 3.5.3; Algemene termijnenwet art. 3).
- *Tekst bewaard:* bij vastleggen wordt de afgedrukte tekst met SHA-256, de termijn, de aangenomen
  bezorgdag en een eventuele bevestigde ontvangst onveranderlijk bewaard (`herinnering_brief`).
- *Eén aanmaning voor meer facturen:* heeft een particulier meer vervallen facturen zonder
  veertiendagenbrief, dan legt de ingebrekestelling ze allemaal vast in één aanmaning met één
  vergoeding over de opgetelde hoofdsommen (art. 6:96 lid 7 BW); bij termijnen van één overeenkomst
  (aan te vinken) het hoogste bedrag per termijn (art. 6:96 lid 8 BW, art. 2a Besluit).
- *Zakelijke termijn:* instelbaar bij Debiteuren, 1 tot en met 30 dagen, standaard 14 (S16).
- *Herinneringsschema:* instelbaar op *Instellingen → Administratie* (IW-S11, 18-11-2026): dagen tot de
  eerste herinnering (0–30, standaard 1) en dagen tussen twee brieven (1–90, standaard 14). De grenzen zijn
  productkeuzes; de wettelijke termijnen van de brieven zelf (veertien dagen voor een consument, art. 6:96
  lid 6 BW) blijven in de rekenkern. Een waarde van 0 volgt de letterlijke sjablonen (0/14/28/42), maar op
  de vervaldatum zelf is de betalingstermijn nog niet verstreken; het scherm noemt die kanttekening. Lezen
  vraagt *Debiteurenbeheer* L (de waarden staan ook in het voorstel), wijzigen *Instellingen — Bedrijf* S.
  **Herstel standaard** zet het schema terug naar 1 en 14 dagen en laat de zakelijke betaaltermijn staan.
- *Handelsrente:* wordt berekend met `data/belasting/wettelijke-rente.csv` (10,15 % vanaf 01-07-2025 en
  01-01-2026, 10,40 % vanaf 01-07-2026). Een zakelijke betaaltermijn van meer dan 60 dagen geeft een
  kanttekening (art. 6:119a lid 5 BW).
- *Btw terugvragen bij niet-betaling (art. 29 Wet OB 1968, KV-D2):* Debiteuren toont per vervallen
  factuur de uiterste dag (één jaar na de vervaldatum) en een signaal als die voorbij is. *Oninbaar…*
  geeft een voorstel van de kern (boekdatum = de dag waarop het recht ontstaat; per oorspronkelijke
  codeversie omzet en btw omlaag in dezelfde rubriek, HALF_UP per regel; het verlies zonder btw op een
  gekozen kostenrekening); boeken pas na akkoord. *Toch ontvangen…* draait de afboeking voor het
  ontvangen deel terug in het tijdvak van ontvangst (art. 29 lid 5); daarna wordt de bankbetaling
  gewoon gekoppeld. Bij het kasstelsel is de functie uit. Is de periode van de rechtsdatum afgesloten,
  dan weigert de app met uitleg (corrigeer de aangifte over dat tijdvak).
- *Voorziening dubieuze debiteuren (punt 39, gebouwd 11-11-2026, migratie 381;
  scherm Boekhouding → Dubieuze debiteuren, Stitch-ontwerp `da25ca228e4c48979ebf2741aa52d1bb`):*
  per openstaande verkoopfactuur (het openstaande bedrag **inclusief btw**; geen creditfacturen; dezelfde bron als de ouderdomsanalyse,
  inclusief externe facturen en vereffeningen) een voorziening van `openstaand × percentage / 100`,
  per regel HALF_UP op centen afgerond (I2) en daarna gesommeerd. De ouderdom is het aantal dagen na
  de vervaldatum op de peildatum, in vijf klassen: 0-30 (een nog niet vervallen post telt als 0
  dagen), 31-60, 61-90, 91-180 en meer dan 180. **De percentages zijn van de gebruiker**: er is geen
  bron voor een standaardpercentage, dus de velden zijn leeg (*Kies zelf*), worden per administratie
  bewaard (`dubieus_instelling`, met auditregel) en een klasse waarin een post valt zonder gekozen
  percentage geeft de fout *Kies een percentage voor de ouderdom …* in plaats van een nulpercentage
  (G4). Per factuur kan de gebruiker *Specifiek beoordelen* met een eigen percentage dat het
  klassepercentage vervangt (alleen voor de huidige berekening; niet bewaard). De rekening van de
  voorziening (een passiefrekening) en de kostenrekening kiest de gebruiker zelf: in het
  meegeleverde schema bestaat wel een RGS-code voor de kosten (`WBedVkkDvd`, rekening 7720 in het
  mkb-uitbreidingsschema) maar geen balansrekening voor een voorziening op debiteuren, en de app
  verzint geen RGS-code. De samenvatting vergelijkt de berekende voorziening met het grootboeksaldo
  van de voorzieningsrekening op de peildatum (creditzijde positief). *Boekingsvoorstel maken
  (concept)* bewaart het verschil als memoriaalconcept (I6): een **dotatie** (berekend hoger)
  boekt de kosten dubieuze debiteuren aan de voorziening, een **vrijval** (berekend lager) de
  voorziening aan de kosten; bij geen verschil weigert de app. Een mens boekt het concept daarna bij
  Boeken. *Exporteren* geeft een CSV (regel per debiteur plus totaalregel). Rechten: lezen en
  exporteren vragen leesrecht op *Debiteurenbeheer*; percentages en rekeningen bewaren vraagt
  schrijfrecht daarop; het voorstel vraagt daarbovenop schrijfrecht op *Boekhouding — Boeken*. De
  fiscale aftrekbaarheid van een voorziening beoordeelt de gebruiker zelf (`ONBEKEND`, geen bron
  vastgelegd); het scherm zegt dat. Niet in de cloudpoort (de browser heeft geen boekhouding).
  Een peildatum vóór vandaag wordt geweigerd: het openstaande bedrag volgt de betalingen,
  creditnota's en vereffeningen zoals nu vastgelegd, niet die van de peildatum. Een tweede voorstel
  naast een niet-geboekt voorstel wordt geweigerd (herkenning op het vaste voorvoegsel van de
  omschrijving; de concepttabel kent geen apart kenmerk). De regelomschrijving van het concept
  legt vast waarover en met welke percentages is gerekend (bedrag incl. btw, percentage per
  ouderdom, specifieke beoordelingen), afgekapt op 200 tekens. Voorstel en export bewaren niet
  stil: alleen *Opnieuw berekenen* bewaart gewijzigde percentages en rekeningen.

---

### 5.3 Module: Verkoop — Offertes, Orders, Facturatie

**Doel:** Van offerte tot en met (e-)factuur, met automatische koppeling aan projecten, voorraad en debiteuren.

| Functie | Beschrijving |
|---|---|
| **Offerte** | Opbouw met regels, btw-tarieven, geldigheidsdatum, verzenden als PDF/UBL; acceptatie door klant via link (digitaal ondertekenen); omzetten naar verkooporder/project. |
| **Verkooporder / orderbevestiging** | Orderregels, koppeling aan voorraad (beschikbaarheid), omzetten naar factuur of project. |
| **Factuur** | Nummering, datumvelden (factuurdatum & prestatiedatum), regels met omschrijving, eenheid, prijs, BTW-code; **BTW-totalsen per tarief**; huisstijl/branding (ontwerp: [`docs/HUISSTIJL-FUNCTIONEEL-DESIGN.md`](docs/HUISSTIJL-FUNCTIONEEL-DESIGN.md), `ONTWERP`); meerdere sjablonen; opmaak-overrides; verjaardagsverjaardagingen; PDF-uitvoer. |
| **Automatische BTW-berekening** | Tarief→BTW-code-validatie; verboden tarieven op grond van vrijstelling/KOR; waarschuwing bij gemengde tarieven. |
| **E-facturatie** | UBL 2.1 XML + PDF; versturen per e-mail of via **Peppol Access Point**; statusvervolging (verzonden/afgeleverd/geweigerd). |
| **Herhaldende/periodieke facturen** | Sjabloon met interval (maand/kwartaal/week); automatisch genereren & verzenden; snooze/uitsluiten. |
| **Creditnota & correctiefactuur** | Koppeling aan oorspronkelijke factuur; negatieve regels; eigen nummerreeks. Is de factuur al (deels) betaald en crediteert de creditnota meer dan er openstaat, dan gaat het al betaalde deel naar een passiefrekening die de gebruiker kiest (besluit AUDIT-ONAF-P12-B1); de terugbetaling is een gewone bankboeking op die rekening. Een volledige creditfactuur van een betaalde factuur mag sinds besluit AUDIT-ONAF-P12-C2 (migratie 530) via dezelfde route; ook een externe factuur (C3). Een vereffening of betaling daarna terugdraaien wordt geweigerd. |
| **Korting per factuurregel** *(besluit AUDIT-ONAF-P12-C1)* | Per regel een percentage óf een vast bedrag. Bruto = aantal × prijs HALF_UP; een percentage geeft een korting HALF_UP op twee decimalen; een vast bedrag boven het regelbedrag wordt begrensd tot het regelbedrag met een zichtbare melding (zoals PRIJS-6). Btw over het nettobedrag na korting, HALF_UP per regel. Een regel die zo op € 0,00 komt, boekt niets; een factuur van € 0,00 wordt niet definitief. **Gebouwd:** de rekenkern (`boekhoud_core::factuur::regelkorting`). **Niet gebouwd:** opslag, app-invoer, wasm, PDF, UBL en scherm (ontwerp `factuurregel-korting-03-licht`, ACCEPTED WITH NOTES). |
| **Factuurdecoraties** | Betaalverzoek/QR-code, incassovoorwaarden, iDEAL-link, directe-incassemachtiging, split-facturatie, betalingskorting. **Gebouwd (K1B-3):** betalingskorting (percentage en dagen) en de verwijzing naar de incassomachtiging, als twee regels op de definitieve factuur; de rest niet. |
| **Factuuropvolging** | Openstaand, deels betaald, te laat; herinneringen; automatische koppeling van inkomende bankbetaling (zie D3). |
| **Naamsvermelding & verplichte gegevens** | Validatie van factuurmustieven (§3.4); blokkade bij ontbrekende verplichte gegevens. |

**Status offertes (17-10-2026).** Gebouwd als verticale slice: bewaren, beoordelen, verzenden,
accepteren/weigeren (de status *verlopen* is afgeleid uit de geldigheidsdatum), verwijderen en één
keer omzetten naar een conceptfactuur. De offerte heeft een eigen reeks `O-<jaar>-<volgnummer>`,
een statusfilter, een editor en een afdrukweergave; de bedragen en de toegestane overgangen
beslist de kern. Sinds MVP-taak 14 (V012, 20-10-2026) wordt een volgnummer **nooit hergebruikt**: ook na het
verwijderen van het hoogste concept krijgt de volgende offerte een hoger nummer (gaten zijn toegestaan; de database
houdt per administratie het hoogste uitgegeven nummer bij). De editor zet verzenden, accepteren, weigeren, omzetten
en afdrukken uit zolang er niet-opgeslagen wijzigingen zijn, vraagt bevestiging bij weggaan en vraagt bij
verwijderen een tweede bevestiging. **Niet gebouwd:** het live oordeel van de kern in de editor (V012 punt 3), PDF/UBL-verzending, digitale acceptatie via een link,
verkooporders, projecten en e-facturatie (verkooporders: zie hieronder).

**Status verkooporders (11-11-2026, punt 50, migratie 385).** Gebouwd van begin tot eind, op het ontwerp
*golf4-verkooporders* (`design/REVIEW.md`, Golf 4): een lijst met statusfilter (*Concept*, *Bevestigd*, *Deels
geleverd*, *Geleverd*, *Gefactureerd*) en een detailpaneel met regels (besteld, geleverd, gefactureerd) en totalen.
Een order is geen boeking. Het ordernummer `VO-<jaar>-<volgnummer>` komt uit de nummerreeks-infrastructuur
(documentsoort *verkooporder*; nog niet instelbaar in *Instellingen → Nummerreeksen*, omdat de databasecontrole van
migratie 193 de soort niet kent); een nummer wordt **nooit hergebruikt**, ook niet na het verwijderen van het hoogste
concept (teller `verkooporder_teller`; gaten zijn toegestaan). De bedragen rekent de kern met dezelfde berekening als offerte en factuur (netto en
btw per regel HALF_UP, daarna gesommeerd; I1, I2). Een concept mag worden gewijzigd of verwijderd; **bevestigen**
weigert een order met fouten in de regels en legt de order daarna vast. Een order kan ontstaan uit een
**geaccepteerde offerte** (herkomst zichtbaar); zo'n offerte wordt dan niet ook nog direct een conceptfactuur, en
omgekeerd; die uitsluiting dwingt ook de database af (triggers op `verkooporder` en `offerte`). **Levering registreren** legt per regel het geleverde aantal vast (deellevering mag, overlevering weigeren
kern en database); heeft de regel een voorraadartikel, dan wordt in dezelfde transactie een voorraadafgifte met de
bestaande voorraadberekening vastgelegd (een afgifte boven de voorraad weigert de hele levering), anders alleen de
hoeveelheid. **Factuur maken** maakt via de bestaande factuurconceptroute een **conceptfactuur** met alleen het
geleverde en nog niet gefactureerde deel (leverdatum = laatste leverdatum van die regels), in één transactie met de
koppeling aan de order; een regel komt nooit twee keer op een factuur. Wordt dat concept verwijderd (lokaal of via
sync), dan worden de aantallen weer factureerbaar; een definitief gemaakt concept blijft gefactureerd; definitief maken en verzenden blijven de factuurstroom met menselijke bevestiging (I7).
**Orderbevestiging** is een afdrukweergave (Chromium-print, één opmaakbron). Rechten: *Verkoop — Orders* (lezen,
schrijven, verwijderen); een levering met voorraadartikel vraagt ook schrijfrecht op *Voorraad*, een factuur ook
schrijfrecht op *Verkoop — Facturen*. **Niet gebouwd:** verzenden van de orderbevestiging per e-mail, omzetten naar
een project, een beschikbaarheidscontrole van de voorraad vóór bevestigen, en het terugdraaien van een levering.

**Leverdatum en afronding bij deelfacturen (verkooporders).** Een conceptfactuur uit meerdere leveringen krijgt als
leverdatum de laatste leverdatum van de gefactureerde regels; bij een btw-tariefwijziging tussen leveringen splitst de
gebruiker de facturering per levering. De order rekent de btw per regel over het volle aantal en elke deelfactuur over
het deelaantal (I2); de som van de deelfacturen kan daardoor een cent afwijken van het ordertotaal. De factuur is
leidend en de pagina toont dit verschil niet als fout.

**Snelle factuur (Q1, Q3, Q5; gebouwd 25-11-2026, PR #1647 uit #1495).** Een compacte modus van de bestaande
factuureditor op `#/verkoop/facturen/snel`, te openen vanaf de facturenlijst en het commandopalet. Er is geen eigen
geldlogica: dezelfde use-cases (`bewaarFactuurconcept`, `maakFactuurDefinitief`) en dezelfde beoordeling door de
rekenkern als de gewone editor.
- **Q1 — één scherm:** klant, één regel (omschrijving, aantal, prijs, btw-code, omzetrekening) en het totaal dat de
  rekenkern berekent. De rekeningen en de btw-code zijn zichtbaar en te wijzigen. Als voorstel staat de btw-code op het
  algemene tarief (`HOOG-21`); bestaat die code niet, dan blijft de keuze leeg en weigert de rekenkern de regel tot de
  gebruiker kiest. Een bewuste keuze *Kies een btw-code* blijft leeg. Definitief maken gebeurt pas na een bevestiging.
- **Q3 — vorige factuur overnemen:** na het kiezen van de klant kan de gebruiker met een expliciete klik de regels van
  de laatste factuur van die klant overnemen. Eén regel blijft in het snelle scherm; meer regels worden als concept
  bewaard en openen in de volledige editor, waar elke regel zichtbaar en te wijzigen is. Er worden geen prijzen
  verzonnen; voorinvullen vanuit een artikel of prijslijst is niet gebouwd.
- **Q5 — terugkerend:** de regel(s) kunnen als terugkerend sjabloon worden bewaard met periode, eerste factuurdatum en
  optionele einddatum (`bewaarTerugkerendeFactuur`); het genereren en verzenden van de facturen volgt de bestaande
  terugkerende facturen en vraagt daar een eigen bevestiging (I7).

---

### 5.4 Module: Inkoop & Kosten

**Doel:** Inkoopfacturen, crediteuren, kosten en de koppeling naar Scan & Herken.

| Functie | Beschrijving |
|---|---|
| **Inkoopfacturenboek** | Crediteur, factuurnummer, datum, netto/BTW, BTW-correctie (bijv. auto-correktie bij verlegging, onjuist tarief), grootboekverdeling. |
| **Scan & Herken (OCR/AI)** | Upload/scans/mail-in/PDF; AI-herkenning leverancier, factuurnummer, datum, bedragen, BTW; voorstellen voor grootboek & BTW; herkende bonnen doorzoekbaar; bulkverwerking. **Sinds 21-11-2026 (IMAP-1 t/m IMAP-9):** ook de eigen IMAP-postvakken, lokaal en alleen-lezen, met mappenkeuze, terugkijken (standaard 3 dagen) en een knop of schema; bijlagen naar de scaninbox, niets geboekt. Ontwerp `docs/IMAP-POSTVAK-FO.md`. |
| **Betaald-factuurkoppeling** | Bij gekoppelde bankrekening wordt een reeds betaalde factuur herkend bij inboeken (pariteit SnelStart). |
| **Bestelbonnen & inkooporders** | Aanvraag → goedkeuring → order; ontvangst; koppeling voorraad. |
| **Kostenboek** | Directe kosten per datum/bon; toewijzing aan project, kostenplaats, kostendrager, auto-categorisatie via regels. |
| **Auto-leverancierherkenning** | Op basis van IBAN/btw-nummer/naam; aanvullen van crediteur. |
| **Onkosten** | Medewerkers declareren kosten; goedkeuringsworkflow; projecttoewijzing. |
| **Inkoopfacturen goedkeuren (vier-ogen)** *(gebouwd 11-11-2026, punt 40, migratie 387)* | Scherm *Inkoop → Goedkeuren* naar het Stitch-ontwerp golf4-goedkeuren: tabbladen *Wacht op mij*, *Alles in behandeling* en *Afgehandeld*, een tabel, een detailpaneel met de route en de besluiten, een opmerking en de knoppen *Goedkeuren*, *Afkeuren* (met verplichte reden) en *Doorsturen*. **Standaard uit per administratie**; uit (of aan zonder passende regel) is het oude gedrag. Een inkoopfactuur is bij het invoeren al geboekt: goedkeuren verandert de boeking niet en boekt of betaalt niets (I6, I7); het bepaalt alleen of de factuur in de betaalrun mag. Staat de goedkeuring aan, dan slaat het betaalvoorstel een factuur die wacht of is afgekeurd over met de reden (*wacht op goedkeuring (stap x van y)* of *afgekeurd: reden*). **Regels:** vanaf een drempel (totaal inclusief btw, `>=`) en eventueel voor één kostenplaats (uit de toekenning van de journaalregels), met 1 tot 5 stappen en per stap een of meer goedkeurders; een regel met kostenplaats gaat voor een algemene, daarna de hoogste drempel, bij gelijke drempel het laagste regelnummer. **Vier-ogen:** wie de factuur invoerde (de gebruiker van de auditregel *inkoopfactuur geboekt*), mag geen besluit over haar nemen, en wie een stap goedkeurde, keurt geen latere stap goed. Stappen gaan in volgorde; één goedkeuring van een aangewezen goedkeurder sluit de stap. *Doorsturen* vervangt de goedkeurders van de lopende stap door één andere gebruiker met schrijfrecht. *Afkeuren* stopt de route. De route wordt vastgelegd zodra de factuur wordt ingevoerd (als de goedkeuring aan staat en een regel past) en, bij het aanzetten, voor alle openstaande facturen; een vastgelegde route blijft gelden, ook als de schakelaar later uit gaat of de regel verandert of verdwijnt: de factuur blijft uit de betaalrun tot zij is goedgekeurd (review punt 40). Is de invoerder onbekend (een geïmporteerde factuur, bijvoorbeeld van een ander apparaat of uit een overstap, zonder auditregel *geboekt*), dan beslissen alleen de eigenaar of de gebruiker die de import deed (besluit GOEDK-2, vervangt de eerdere weigering): in elke stap van de route staan alleen zij, de vier-ogenregel tegenover eerdere goedkeurders blijft, en doorsturen mag alleen naar een andere beslisser. De vier-ogenregel tegenover de invoerder geldt hier bewust niet: de importeur mag zijn eigen import goedkeuren, omdat niet elk bedrijf meerdere mensen op de administratie heeft (besluit operator). Er is op dit moment geen import- of overstaproute die inkoopfacturen aanmaakt (de XAF-overstap, de UBL-ontvangst en de spreadsheetimport maken boekingen of concepten die via het gewone boeken een auditregel *geboekt* krijgen; alleen sync en een teruggezette kopie leveren een factuur zonder invoerder). Tot er een importroute is, beslist de eigenaar. De importeur is de gebruiker van de eerste auditregel *inkoopfactuur aangemaakt* of *geimporteerd* met een echte gebruiker; staat die niet vast (een factuur van een ander apparaat draagt gebruiker 0), dan beslist alleen de eigenaar. Bij het vastleggen van de route komen die beslissers in de route. Zo'n factuur staat na de import ook op *wacht op goedkeuring* en blijft uit de betaalrun; het scherm toont *geïmporteerd*, de importeur en wie mag beslissen. **Kostenplaats:** een factuur zonder toegekende kostenplaats valt alleen onder algemene regels (zonder kostenplaats); stel daarom altijd een algemene vangregel in (bijvoorbeeld vanaf € 0,00), anders kan een factuur zonder kostenplaats zonder goedkeuring in de betaalrun komen. Elk besluit is een onwijzigbare rij met auditregel (entiteit *inkoopgoedkeuring*); regels en de schakelaar hebben ook een auditregel. **Rechten:** lezen met *Inkoop — Facturen* L; besluiten met *Inkoop — Facturen* S; goedkeurders zijn gebruikers met dat schrijfrecht. De regels en de schakelaar vragen *Instellingen — Inkoopgoedkeuring* S (besluit GOEDK-1; standaard alleen de eigenaar); zonder dat recht toont het scherm het beheer niet of uitgeschakeld. **Melding:** de goedkeurders van de lopende stap (bij een geïmporteerde factuur de eigenaar en de importeur) krijgen in het meldingscentrum `crediteuren.inkoopfactuur_goedkeuren`, alleen voor henzelf. Niet in de cloud- of browserclient. **Niet gebouwd:** opnieuw indienen na afkeuren, een melding aan de invoerder bij afkeuren. Een factuur die via sync van een ander apparaat binnenkomt, legt haar route pas vast (met melding) bij het aanzetten van de goedkeuring; tot dan volgt zij de regels en staat zij wel op *wacht op goedkeuring*. De route bij het invoeren wordt in **dezelfde transactie** als de boeking vastgelegd (besluit operator 12-11-2026): faalt het vastleggen van de route, dan wordt ook de boeking teruggedraaid en is er niets bewaard; de melding aan de goedkeurders volgt na het vastleggen. De cloud-API (MySQL) neemt dezelfde route in dezelfde transactie mee als de aanroeper er een geeft; de cloudroute bepaalt zelf nog geen route (de goedkeuring zit niet in de cloud- of browserclient). **Eén beslisser (GOEDK-4, gebouwd 13-11-2026, migratie 393):** is er bij het vastleggen van een route maar één gebruiker met schrijfrecht op *Inkoop — Facturen*, dan wordt een route van meer stappen één stap met die beslisser; reden en oorspronkelijke stappen staan als JSON in de route (`vereenvoudiging`) en in de auditregel, het scherm toont *Eén beslisser: route vereenvoudigd*. De ene stap vraagt nog steeds een expliciet besluit (niets wordt automatisch goedgekeurd); een vastgelegde route verandert niet, en met een tweede beslisser geldt de ingestelde route weer voor nieuwe facturen. Bij zo'n vereenvoudigde route vervalt ook de vier-ogenregel tegenover de invoerder (GOEDK-5): de enige beslisser mag een eigen factuur goedkeuren; het scherm toont *Eén beslisser: vier-ogenregel vervalt*, het auditlog en de melding aan de eigenaar (`crediteuren.goedkeuringsroute_vereenvoudigd`, in dezelfde transactie als de route) noemen het. De beslissers worden geteld op de datum van de handeling. |
| **Duplicaatdetectie** | Waarschuwing bij vrijwel identieke inkoopfactuur (leverancier+nummer+bedrag). |
| **Wtta: in- en uitlenen van arbeidskrachten** | **Gebouwd 28-10-2026 (besluit WTTA-1, migratie 183):** Wtta-profiel van de administratie (*Instellingen → Wtta*), uitlener met toelatingsstatus en G-rekening op de relatiekaart, niet-blokkerende waarschuwing bij een inkoopfactuur van een niet als toegelaten vastgelegde uitlener en taken voor uitleners in het meldingscentrum. **F4/F5 (K5-5):** indicatie inlenersaansprakelijkheid en betaalvoorstel G-rekening zijn gebouwd als indicatie/voorstel; de betaalrunkoppeling en het register van ingeleende krachten (F7) zijn nog niet gebouwd. Ontwerp: [`docs/WTTA-FO.md`](docs/WTTA-FO.md). |
| **Downloadgeschiedenis van een origineel (D8)** *(gebouwd 25-11-2026, PR #1647 uit #1495)* | Elke keer dat de gebruiker in de desktop het bewaarde origineel van een inkoopfactuur of bon **als bestand opslaat**, komt er een regel `gedownload` in het auditlog met gebruiker, rol, tijdstip, apparaat en client. De regel wordt pas geschreven nadat het bestand is opgeslagen; annuleren of een schrijffout is geen download, en alleen het tonen van het origineel ook niet. De kaart *Origineel document* toont de geschiedenis per document, nieuwste eerst, alleen-lezen (hoogstens 100 regels). Leesrecht op de module van het document is genoeg om tijdstip en aantal te zien; wie, met welke rol, op welk apparaat en vanaf welk IP-adres downloadde, zijn auditgegevens en staan er alleen met leesrecht op *Auditlog* in (`data/rechten/rechtenmatrix.csv`). Originelen zijn onveranderlijk; een versiemodel is daarom niet nodig. |
| **Tarief rond een tariefwijziging** | De btw-tariefversie volgt standaard de factuurdatum; ligt er een tariefwijziging rond die datum, dan toont het scherm een waarschuwing met het gekozen tarief en de wijziging. De gebruiker kan per document "Tarief volgens: datum van levering of dienst" kiezen (vraagt een leverdatum). Met een leverdatum toont het scherm ook het tarief volgens het verschuldigdheidsmoment en de overgangsregel, en een extra waarschuwing als de keuze daarvan afwijkt. Verandert alleen de btw-behandeling bij hetzelfde tarief, dan heet de melding zo. De boekdatum blijft de factuurdatum; de geboekte regel bewaart de gekozen versie en het auditlog de keuze met de getoonde waarschuwing (besluit D-F984, `docs/BESLUITEN-FISCAAL.md` RA-48). |

---

### 5.5 Module: Bank & Betalingen

**Doel:** Automatische bankkoppeling, mutatieverwerking, betaal- en incassopakketten en (lichte) eigen betaalrekening.

| Functie | Beschrijving |
|---|---|
| **Rekeningbeheer** | Meerdere (zakelijke + privé) rekeningen; type: betaal, spaar, gezamenlijk, vreemd vermogen; op IBAN. |
| **Automatische bankkoppeling** | PSD2/AISP via een **Payment Initiation Service Provider/AISP-partner**; periodiek ophalen van mutaties en/of saldi; **handmatig ophalen** ("verversen"); statusbewaking; foutafhandeling bij token-expiratie. |
| **Import mutaties** | CAMT.053 (preferred), CAMT.054, MT940/MT942 (fallback), CSV/XLSX; automatische NAW-t/PERSON-herkenning. *Gebouwd: camt.053 (16-10-2026), MT940, MT942 en de CSV-export van ING (19-10-2026, migratie 029; MT942 en ING-CSV `TE VALIDEREN`; een MT940 met een voorkop van een andere bank wordt geweigerd). Een MT942 en een CSV zonder saldokolom hebben geen saldi: de mutaties worden ingelezen, de aansluiting niet gecontroleerd. Dezelfde boeking uit een ander formaat (zelfde bedrag en richting, boek- of valutadatum binnen 3 dagen) gaat ter controle. Niet gebouwd: camt.054, XLSX en CSV van andere banken (`crates/boekhoud-bank/README.md` §10).* |
| **Waarschuwing bij een rekening van een andere administratie** *(gebouwd 23-11-2026, besluit IBAN-ELDERS-1; desktop en cloud)* | Registreert de gebruiker een IBAN die al bij een **andere** administratie van dezelfde gebruiker hoort, dan toont de app vóór de registratie de naam van die administratie, de naam van de rekening daar en bij hoeveel andere administraties dezelfde IBAN staat, en vraagt zij om een expliciete bevestiging. Dat gebeurt op drie plekken: bij de knop *Rekening registreren en importeren* na een geweigerd afschrift met een onbekende IBAN, op *Bank › Bankrekeningen*, en bij *Bankrekening registreren* in de cloudregistratie. De app **verhindert de registratie niet** — dezelfde rekening mag bewust bij twee administraties horen (privé en zakelijk) — maar zonder bevestiging blijft de knop uitgeschakeld. De hint is alleen beschikbaar voor wie in de huidige administratie een bankrekening mag registreren (*Bank — Rekeningen* **S**); in de andere administraties is *Bank — Rekeningen* **L** genoeg en een privérekening blijft voor een auditor weg (RECHTEN-MATRIX §4.2). Zij schrijft niets en legt geen auditregel vast, net als de andere leesacties (`docs/RECHTEN-MATRIX.md` §6); de desktop doet één gebundelde leesactie en de cloud leest per andere administratie de rekeningen, beide met een tijdslimiet van vier seconden. Mislukt of vertraagt het zoeken, dan gaat de registratie gewoon door zonder waarschuwing; de import en haar weigering blijven ongewijzigd. |
| **Bewaking van de downloadmap** *(gebouwd 05-11-2026, besluit BANKMAP-1 t/m BANKMAP-3)* | Naast *Bestand kiezen* bewaakt de desktop één map: standaard de downloadmap van de gebruiker (Windows `%USERPROFILE%\Downloads`, macOS en Linux `$HOME/Downloads`, Linux met `XDG_DOWNLOAD_DIR` voor), te wijzigen met het systeemvenster. Een bestand wordt pas gelezen als het tien seconden niet meer is veranderd en sinds de vorige ronde dezelfde grootte en wijzigingstijd heeft. Vóór het lezen weigert een zeef alles wat geen bankafschrift kan zijn (verkeerde extensie, restant van een download, koppeling, programma, archief, document, binaire inhoud, stuurtekens, andere tekencode, `DOCTYPE`, oneindig lange regel, groter dan 64 MiB); daarna beslist de strikte lezer. Dezelfde inhoud wordt nooit twee keer geïmporteerd en elke mutatie komt maar één keer in de boekhouding. **Automatisch controleren staat standaard uit** en loopt alleen als er een administratie open is, de app niet vergrendeld is en de gebruiker schrijfrecht op *Bank — Mutaties* heeft; de knop *Nu controleren* werkt altijd. De app verplaatst of verwijdert niets uit de map en leest niet recursief. |
| **Import terugdraaien** *(gebouwd 07-11-2026, besluit BANKTERUG-1 t/m BANKTERUG-5)* | *Bank › Afschrift importeren* toont in de kaart *Eerdere imports* de ingelezen afschriften, nieuwste eerst, met status en per import de knop *Terugdraaien*. Die werkt alleen zolang er niets met de import is gedaan: geen mutatie beoordeeld, gekoppeld, geboekt of in een betaling gebruikt, geen mutatie in een afgesloten periode, niet uit of in de synchronisatie en geen latere import op dezelfde rekening (terugdraaien gaat alleen in omgekeerde volgorde), niet gedeeld met of voorgesteld door de accountant; anders staat de reden onder de uitgeschakelde knop. Na een bevestiging met bestand, datum en aantal mutaties verdwijnen de mutaties uit de boekhouding; de volledige inhoud blijft onuitwisbaar vastgelegd met een auditregel (bewaarplicht). Daarna kan het bestand opnieuw worden gekozen; de bewaking van de downloadmap leest het niet vanzelf opnieuw in. Schrijfrecht op *Bank — Mutaties*, zoals importeren. |
| **Open banking met de eigen API-sleutel** *(gebouwd 05-11-2026, besluit OPENBANKING-1 t/m OPENBANKING-4)* | De gebruiker die een account bij een open-bankingdienst heeft, vult het **adres en de eigen API-sleutel** in die bij dat account horen. Beide staan in één vermelding in Referentiebeheer van Windows, nooit in de boekhouding; de webinhoud ziet alleen of er een sleutel is, het adres en de laatste vier tekens. De app haalt de rekeningen op, en per rekening de mutaties over een zelf gekozen periode (hoogstens 366 dagen per keer). Die gaan door **dezelfde importweg** als een bestand: dezelfde identiteit, dubbelenregel, aansluiting, auditregel (`openbanking_import`) en melding. Een selectie heeft geen saldi, dus er wordt niet op saldo aangesloten; een versleutelde IBAN (zero-knowledge-modus) en een niet-geboekte mutatie worden geweigerd. De app boekt en verstuurt niets. **De beheerde koppeling waarin wij de AISP-partij zijn, is niet gebouwd:** die partnerkeuze (Q4) staat open en vraagt een contract, een verwerkersovereenkomst en een DPIA. De echte koppeling met een account is niet uitgevoerd (geen sleutel in deze omgeving), dus de live status is `ONBEKEND`; de bestandsimport blijft altijd beschikbaar. |
| **Mutatiewerk** | Mutatie koppelen aan debiteur/crediteur/rekening; **splitsen over meer tegenrekeningen** (gebouwd 19-10-2026, V083; elke regel met een eigen bedrag en optioneel een btw-code; de regels tellen met teken exact op tot het mutatiebedrag, en een negatief regelbedrag komt aan dezelfde kant als de bank, zodat bijvoorbeeld een btw-betaling `2100` en `1300` tegelijk afboekt); in bulk "Regel voor regel"; voorstellen op basis van eerdere boekingen; verwerken. |
| **Betalingsherkenning → factuur** | Automatische matching van inkomende betalingen op openstaande facturen (exact bedrag, op referentie, op datumvenster); **"Factuur is betaald"-flow** (pariteit e-Boekhouden & Exact). |
| **Deelbetaling en betalingsverschil** *(gebouwd 17-10-2026, migratie 014)* | Is een bij- of afschrijving **lager** dan wat er op een verkoop- of inkoopfactuur openstaat, dan kiest de gebruiker bij het koppelen: **deelbetaling** (alleen het betaalde bedrag; het restant blijft openstaan en staat bij Debiteuren/Crediteuren en op de factuur) of **betalingsverschil afboeken** (het verschil gaat in dezelfde boeking naar een gekozen kosten- of opbrengstrekening; de factuur is daarna voldaan). De rekenkern bepaalt de bedragen; afboeken vraagt een rekening en een expliciete bevestiging van het verschil dat de kern toonde. **Zonder btw-correctie** op het verschil (`TE VALIDEREN`, RA-34). Bij een verkoopfactuur vraagt de app eerst de aard (WP4b): alleen *bankkosten, afronding of ander klein verschil* mag zo worden afgeboekt (de aard staat in de boekingsregel); *korting achteraf* verwijst naar een creditfactuur en *klant betaalt de rest niet* naar deelbetaling plus btw terugvragen bij oninbaarheid. Niet: een numerieke grens voor het afboeken (niet in een bron vastgelegd; RA-34 vraag 3); de vraag naar de aard bij inkoop. |
| **Verzamelbetaling en overbetaling** *(gebouwd 19-10-2026, V087, migratie 030)* | Eén bijschrijving betaalt een of meer open verkoopfacturen van dezelfde relatie. De gebruiker kiest de facturen; de rekenkern verdeelt het bedrag op volgorde van vervaldatum (daarna factuurnummer). Is de betaling lager dan wat de gekozen facturen samen openstaan, dan krijgt de laatste factuur die aan de beurt komt een deelbetaling en blijft de rest openstaan. Een restant is een **overbetaling** en gaat naar een actief- of passiefrekening die de gebruiker kiest (niet de bankrekening en niet de debiteuren- of crediteurenrekening van een opgeslagen factuur); zonder die keuze wordt niets geboekt. Eén gezamenlijke boeking (bank aan debiteuren per factuur en aan de restantrekening), met per betaalde factuur een betaalregel en een auditregel. Ongedaan maken is één tegenboeking en zet alle betrokken facturen weer open. Niet: facturen van verschillende relaties. |
| **Verzamelbetaling van inkoopfacturen** *(gebouwd 14-11-2026, besluit AUDIT-ONAF-R13, migratie NNN_inkoop_verzamelbetaling)* | Dezelfde regels aan de inkoopkant: één **afschrijving** betaalt een of meer open inkoopfacturen van dezelfde leverancier (scherm *Koppelen aan inkoopfactuur*, blok *Eén betaling voor meer facturen*). Geweigerd: een bijschrijving, geen of een dubbele keuze, een creditnota, een gecrediteerde of al betaalde inkoopfactuur, een inkoopfactuur met valutagegevens, verschillende leveranciers en een crediteurenrekening gelijk aan de bankrekening. De rekenkern verdeelt op vervaldatum (oudste eerst); een overbetaling gaat naar een gekozen actief- of passiefrekening (niet de bank-, debiteuren- of crediteurenrekening). Eén boeking (crediteuren per factuur en restantrekening aan bank), betaalregels, koppeling en auditregel per inkoopfactuur in één transactie; de database controleert de verdeling opnieuw. Rechten zoals de enkelvoudige inkoopbetaling (bank boeken en *Inkoop — Betalingen* schrijven). Ongedaan maken is één tegenboeking en zet alle inkoopfacturen en de mutatie weer open. Grens: in syncmode wordt deze betaling geweigerd (nog niet gesynchroniseerd, zoals de beginposten, B4-14). |
| **Betaalpakket** | Selectie van openstaande crediteuren; SEPA-overschrijving (CT); conceptbestand genereren en importeren naar bank (of via PISP); status volgen. **Stand 19-10-2026:** de writer voor `pain.001.001.03` bestaat als bibliotheek in `boekhoud-bank` (V088a; de voorbeeldfixture is op 19-10-2026 met een extern XSD gevalideerd, het XSD staat niet in de repository) en heeft nog geen aanroeper in de app; het selecteren van facturen, het concept, de status en het aanbieden aan de bank (V088b) zijn niet gebouwd. |
| **Incassopakket** | SEPA Incasso (Core, B2B), e-DOM, first/recurrent; machtigingsbeheer per debiteur; dossier. **Gebouwd (K1B-2, Windows niet getest):** SEPA Core (`pain.008.001.02`), machtigingen per klant, FRST/RCUR/FNAL/OOFF, afletteren na de bankimport; geen B2B, geen e-DOM, geen verzending (I7). |
| **Eigen betaalrekening** | Aanvraag-integratie bij partner (bv. Bunq); inkomende SEPA-inkomsten automatisch verwerken (incl. iDEAL); uitgaande betalingen; tegoed/kosten. |
| **Rekening-courant & creditcards** | Saldo per creditcard-aanbieder (bv. creditcard); verwerken van afschrijving; RC-verrekening. |
| **Kassa (licht)** | Verkooppunten (punkt-of-sale) & online verkoop; dagafslag; koppeling aan voorraad. |

---

### 5.6 Module: BTW & Belastingaangiften

**Doel:** BTW-totalsen, BTW-aangifte (kolom 1 & 2), ICP, OSS, KOR, BTW-correcties, en aangiften aan de Belastingdienst.

| Functie | Beschrijving |
|---|---|
| **BTW-code-tabel** | NL-codes met omschrijving, tarief (21/9/0/vrijgesteld), verwijzing naar wetgeving, geldigheidsperiode. Wordt gevuld vanuit de Btw-codetabel van de Belastingdienst (actualiseerbaar). |
| **Btw-totalsen (per tijdvak)** | Automatische opbouw van omzetbelasting per tarief; inkoop-BTW; aftrek; saldering. |
| **BTW-aangifte opstellen** | Periodiek (maand/kwartaal/jaar); invullen van het juiste aangifteformulier (kolom 1/2); **21-puntenconsistentiecontrole** vóór verzending (zie pariteit Jorrt). |
| **Aangiftetijdvak per administratie** *(gebouwd; F31, F70)* | De gebruiker kiest in de onboarding het tijdvak dat de Belastingdienst toekende (maand/kwartaal/jaar; nooit afgeleid). Bij het inrichten legt de app het vast als instelling met ingangsdatum: de eerste dag van het tijdvak waarin de opgegeven startdatum valt (zonder startdatum 1 januari van dit jaar), afronding rekenkundig. Een ander tijdvak is een nieuwe versie met eigen ingangsdatum in Instellingen → Administratie → Btw-aangifte (met audit; eerdere versies worden nooit herschreven, I3); de onboarding overschrijft een vastgelegd tijdvak niet. De pagina Btw-aangifte begint bij het tijdvak dat op vandaag geldt; de gebruiker kan per concept anders kiezen. |
| **Elektronisch indienen** | **Ontbreekt (stand 07-11-2026).** De app berekent, controleert en exporteert de btw-aangifte en de opgaaf ICP, en legt een zelf ingediende aangifte vast met een onwijzigbare momentopname. Er is geen Digipoort-/SBR-client en geen XBRL-bericht; de WSDL's van de nieuwe Digipoort vragen een PKIoverheid-certificaat en een aansluiting bij Logius. Zie `docs/AANGIFTEN-AUDIT-2026-11-07.md`. |
| **Aangiftemiddelen** *(gebouwd 07-11-2026, besluit AANGIFTE-1)* | *Instellingen → Aangiftemiddelen* bewaart de toegang voor een aangifte of deponering: PKIoverheid-certificaat met private sleutel, eHerkenning (niveau en organisatie), Digipoort-account, API-sleutel, OAuth-client, gebruikersnaam met wachtwoord of *Anders*. De app leest het certificaat en weigert een verlopen of niet-PKIoverheid-certificaat, een onvolledige eHerkenning-aansluiting, een API-sleutel zonder geheim en een adres dat niet met `https://` begint. De geheimen staan in de Windows-sleutelkluis, nooit in de database. De app verstuurt nog niets met een middel; zie `docs/AANGIFTEMIDDELEN.md`. |
| **Direct betalen** | Aangifte + betaling in één (kenmerkbetalingsverzoek). |
| **Herinneringen & Btw-Alert** | Automatische melding voor uiterste aangifte- en betaaldatum; S-naams-/SMS-achtige reminders. |
| **ICP-aangifte** | Aansluitend op rubriek 3b; goederen/diensten/fictieve leveringen; tijdvakregels; automatische opbouw uit facturen met 0%-codes; **validatie gelijkheid ICP ↔ rubriek 3b**. |
| **OSS** | Cross-border B2C; OSS-aangifte & rapportage; tarieven van land van afnemer. |
| **KOR** | Statusbeheer per periode; de app blokkeert btw op verkoopfacturen en aftrekbare btw op inkoopfacturen, blokkeert het gereedmelden van een tijdvak dat geheel onder de KOR valt en waarschuwt bij de omzetgrens. Met **KOR intern beëindigen** legt de gebruiker een ingangsdatum vast; vanaf die datum geldt gewone btw. In- en uitmelden bij de Belastingdienst blijft handmatig; de app verstuurt dat niet. Met de KOR doet u in principe geen btw-aangifte, behalve bij EU-handel (besluit T4-KOR, B7). Staat er in een tijdvak dat de KOR helemaal dekt btw die naar de ondernemer is verlegd (2a, 4a, 4b), dan meldt de app de aangifte van dat tijdvak toch, zolang zij niet is vastgelegd (besluit BTW-KOR-1, voorstel 03-11-2026). |
| **Urenregistratie** *(gebouwd 26-10-2026, integratie `int-pw2`)* | Uren per dag met omschrijving onder *Boekhouding → Uren*, per jaar getoetst aan het urencriterium uit de parameters (art. 3.6 Wet IB 2001); meer dan 24 uur op één dag wordt geweigerd. Rechten op de module *Urenregistratie* (lezen en schrijven). De app toont of het jaartotaal het criterium haalt; zij boekt niets |
| **Aandeelhoudersregister (bv)** *(gebouwd 26-10-2026, `int-pw2`)* | Register van aandeelhouders en aandelen (art. 2:85 BW) onder *Instellingen → Aandeelhouders*, met CSV-export; rechten van *Instellingen — Bedrijf*. Administratieve vastlegging, geen boeking |
| **Synchronisatiestatus** *(vervallen 28-11-2026, RELAY-REMOVED-1)* | Pagina *Instellingen → Synchronisatie* meldt eerlijk dat de synchronisatiedienst niet beschikbaar is: de relay is verwijderd. Er is geen outbox, conflictinbox of relaynummer meer en de pagina toont geen knop die niets doet. De lokale boekhouding en de directe cloudkoppeling blijven werken. |
| **BTW-correcties** | Correctieboekingen in latere perioden (bijv. § 10/2 — btw op herstel); effect op aangifte. |
| **Suppletie** *(gebouwd 21-10-2026, taak 27, MVP-7; te beoordelen)* | De gebruiker wijst een correctiepost toe aan het tijdvak dat zij corrigeert, met verwerking *eerstvolgende aangifte*, *suppletie* of *brief*. Een post voor de suppletie telt niet in de lopende aangifte (geen dubbeltelling). P17 meet alle correcties tegen de grens uit `data/belasting/btw-parameters.csv` volgens S11 (standaard zonder salderen) en blijft een waarschuwing (R2-SUP-OP2). De suppletie toont per rubriek eerder aangegeven, correctie en juist bedrag, met 5a, 5b, eindtotaal en verschil, de termijn (56 dagen na de bevestigde ontdekkingsdatum; vóór 2025 "zo spoedig mogelijk") en of zij verplicht is. Export als CSV; *zelf ingediend vastleggen*; geen verzending (I7). Handmatige invoer van een eerder ingediende aangifte (R2-SUP-OP3), afrekening na beschikking of naheffingsaanslag als voorgestelde boeking (R2-SUP-OP7) en oninbare vorderingen (R2-SUP-OP8; sinds de merge van 21-10-2026 één route bij Debiteuren, WP4b, de suppletiepagina verwijst daarheen). Pro rata na taak 55. Zie `docs/BTW-AANGIFTE-BEREKENING.md` §11. |
| **BTW-EUR & valuta** | Boeken in BTW-EUR; koersverschillen; specifieke wettelijke berekening. *(Grotendeels gebouwd 09-11-2026, K7; inkoop sinds MERGE-1130-2 met valutagegevens en betaling. Koers per 1 euro met bron, betaling met koersverschil in één post, herwaardering als voorstel, scherm Verkoop → Vreemde valuta dat verkoop en inkoop verwerkt. Open: herwaardering van een gedeeltelijk betaalde inkoopfactuur, de schermkeuze voor de crediteurenherwaarderingsrekening (K7-31), de herwaardering van het bank-/kasvalutasaldo en de OSS-koers; zie `docs/VALUTA-FO.md`.)* |
| **Verleggingsregels** | Intake & controle: BTW verleggen naar klant bij buitenlandse diensten; ABC/bouw (een bedragsgrens is ONBEKEND en wordt niet toegepast). |
| **Belastingaangifte (IB/Vpb)** | Fiscale winstberekening (indicatie, R3-1); Vpb-aangifte (incl. jaarrekening); aangifte als kopieerblok naar het portaal. |
| **Aangiftegrenzen & -verplichtingen** | Jaaraangifte alleen bij alle vier voorwaarden (§3.2, waaronder minder dan € 1.883 btw per jaar); signalering overschrijding; maandverplichting. |

---

### 5.7 Module: Rapportage, Jaarrekening & Dashboards

**Doel:** Inzicht (balans, V&W, KPI, budgetten) en het opstellen + digitaal deponeren van de jaarrekening.

| Functie | Beschrijving |
|---|---|
| **Balans & Resultatenrekening** | Real-time, per datum/periode/boekjaar; drill-down tot boekingen; vergelijking met vorig jaar. **W&V met belastingen apart (gebouwd 20-10-2026, REK-03, besluit R2-REK-O9; art. 2:377 lid 1 BW):** na opbrengsten en kosten het subtotaal *Resultaat vóór belastingen*, dan het blok *Belastingen over het resultaat* en dan *Resultaat na belastingen*. Een rekening hoort bij de belastingen op grond van haar **RGS-code** (begint met `WBel`, RGS 3.7 "Belastingen"; in de seed `8900` `WBelBgrBgr` en `8910` `WBelBgrBuv`), niet op haar nummer; het bedrag staat aan de kostenzijde (een teruggaaf is negatief). Ook in de vergelijkingskolom, de CSV-export (onderdelen `resultaat_voor_belastingen`, `belastingen`, `totaal_belastingen`, `resultaat`) en de afdruk/PDF. Het resultaat na belastingen is gelijk aan het resultaat van vóór deze indeling (eigenschapstest). |
| **Winstverlies per kwartaal/maand** | Tijdreeksen; trendgrafieken. |
| **Kasstroomoverzicht** | Indirecte methode (kort & lang); af te leiden uit dagboeken. |
| **BTW-overzicht** | Per tarief; aangifte-totaal vs. grootboek; controleverschillen (pariteit MoneyMonk "btw-overzicht"). |
| **Jaarrekening-generator** | Opbouw volgens het toepasselijke regime (micro/klein/middelgroot/groot); balans, V&W, toelichting; kasstroomoverzicht als aanvullend, niet wettelijk verplicht overzicht (JR-08); bestuursverslag (optioneel, met sjablonen). |
| **Regime-autodetectie** | Automatisch bepalen regime obv. 2:395a BW (twee opeenvolgende balansdata); waarschuwing + override. |
| **Grondslagkeuzes** | Kas- vs. accrualstelsel; fiscale continuïteit; keuzepaneel "toelichting opnemen/uitsluiten" per RJ-regime. |
| **SBR/XBRL** | Jaarrekening exporteren als RGS-XBRL/iXBRL; validatie tegen SBR-taxonomie; **deponeren bij KvK** (Besluit elektronische deponering, vanaf boekjaar 2025); import van externe XBRL. |
| **Budgetten & ramingen** | Budget per grootboek/kostenplaats/maand; budget-vs-werkelijk; afwijkingen; herijken. |
| **Dashboards** | Aanpasbare widgets: liquiditeit, omzet/marge, debiteuren/crediteuren, openstaand per ouderdom, btw-stand, cashflow-prognose, projectvoortgang. |
| **KPI's** | Omzet, marge, omslag, DSO/DPO, personeelsratio, marge per klant. |
| **Export rapportages** | PDF (huisstijl), Excel/XLSX, CSV; accountantsexport. Een afdruk of PDF kan een digitaal of fysiek watermerk dragen (besluit WATERMERK-1, 05-11-2026; zie hieronder). |

**Dashboard (gebouwd, V097).** Naast de bestaande kerncijfers toont het dashboard kaarten met het
openstaande bedrag van debiteuren en crediteuren per ouderdomsklasse. De totalen komen uit de
bestaande ouderdomsanalyse (`boekhoud_core::ouderdom`), dezelfde berekening als op de debiteuren-
en crediteurenpagina; er is geen tweede verouderingsregel. De btw-standkaart toont het totaal van
het lopende aangiftetijdvak uit de bestaande btw-aangifte; kan die stand niet worden berekend, dan
noemt de kaart de reden en toont zij geen nul. Elke kaart vraagt het leesrecht van haar module
(*Debiteurenbeheer*, *Crediteurenbeheer*, *BTW — Overzicht*, `docs/RECHTEN-MATRIX.md`); zonder dat recht toont zij
"niet berekend" met de reden (F219). Zie [V097](docs/ROUTE-1.0.md).

**Jaarrekening micro en klein voor de bv (gebouwd 21-10-2026, MVP-taak 25, tak `mvp-jaarrekening`; JR-01 t/m JR-15 in
`docs/BESLUITEN-FISCAAL.md` §15).** Onder **Rapportage** → **Jaarrekening** (alleen bij een bv, recht *Jaarrekening* L;
bewaren vraagt S):

- **Regime:** micro of klein met de tweejaarsregel (art. 2:395a en 2:396 BW), grensbedragen per boekjaarbegin uit
  `data/jaarrekening/grensbedragen.csv`; nieuwe grenzen ook op de vorige balansdatum (S35, instelling, standaard aan) en
  de grenzen van 2023 (S13, standaard uit). Ontbreekt een jaar, dan vult de gebruiker de waarden in of kiest het regime zelf
  met motivering. Participatieonderneming is nooit micro; groep, organisatie van openbaar belang en beleggingsinstelling
  blokkeren. Groter dan klein: geen jaarrekening in de app.
- **Balans model D en W&V model I** (Besluit modellen jaarrekening), vóór resultaatbestemming; rekeningen worden ingedeeld
  via een opgeslagen indeling per rekening of een voorstel uit de RGS-code (`data/jaarrekening/rgs-modelpost.csv`); niet
  salderen (een tegenpost per rekening), niet-ingedeelde rekeningen blokkeren.
- **Toelichting** T1–T20 voor klein, T1/T2 en de afrondingsgrondslag voor micro; statische teksten met invoer van de
  gebruiker, geen taalmodel. Ontbrekende punten blokkeren de definitieve versie.
- **Termijnen** opmaken, vaststellen en deponeren met bron (art. 2:210 en 2:394 BW).
- **Afronding** (R3-7): centen (standaard) of hele euro's per regel HALF_UP; totalen zijn de som van de getoonde posten;
  een afrondingsverschil is zichtbaar en de grondslag staat in de toelichting.
- **Kasstroomoverzicht** als aanvullend overzicht dat niet wettelijk verplicht is (R2-JR-08), alleen na bevestiging.
- **Afdruk als PDF** via de bestaande printroute (ADR-0007), met watermerk CONCEPT zolang er blokkades zijn.
- **Invulhulp KVK-portaal** (R3-5): de waarden per veld om over te nemen; de app deponeert niets (I7). Het SBR-bestand
  is sinds 15-11-2026 gebouwd (B3-B7, B9-B11; `docs/onderzoek/MVP-61-XBRL-DEPONERING.md`); B8 (Arelle) en de
  NT21-RGS-controle zijn op 19-11-2026 afgerond. De NT21-RGS-taxonomie is nog niet gepubliceerd; de 40 regels zijn
  tegen NT20 gecontroleerd (`docs/onderzoek/SBR-B8-EN-NT21-2026-11-19.md`). De app verstuurt het bestand niet.
- **Niet ondersteund:** een boekjaar dat geen kalenderjaar is (verlengd of afwijkend; MVP-taak 28) geeft "onvolledig";
  model C/J, balans na resultaatbestemming, middelgroot/groot en een bestuursverslag zijn niet gebouwd.

#### 5.7.1 Jaarafsluiting en beginbalans (gebouwd, MVP — behoudende variant)

Een boekjaar (het kalenderjaar, of een gebroken of verlengd boekjaar volgens de boekjaarindeling van §5.1) wordt afgesloten als alle maanden van dat boekjaar zijn afgesloten. De rekenkern
(`crates/boekhoud-core/src/jaarafsluiting.rs`) boekt dan één **afsluitboeking**: elke
resultaatrekening (soort kosten of opbrengst) met een saldo uit dat boekjaar gaat met een
tegengestelde regel naar nul, en het verschil - het resultaat - gaat naar een
**eigen-vermogensrekening die de gebruiker kiest of bevestigt**. De rekening moet passief zijn en
een RGS-code voor eigen vermogen hebben (`BEiv...`); `0100` is uitgesloten (RA-32).
Bedragen per regel HALF_UP op twee decimalen, de vermogensregel is de som van de regels (I2).

| Regel | Gedrag |
|---|---|
| Boekdatum | **Niet** op 31 december: dat valt in een gesloten periode en zou I4 schenden. De afsluitboeking staat op de eerste dag van de eerste open maand na het boekjaar (normaal 1 januari van het volgende jaar) en wordt aan het afgesloten jaar **toegerekend** |
| Rapportage | W&V slaat afsluitboekingen over: het nieuwe jaar begint op nul, het afgesloten jaar houdt zijn resultaat. In de balans tellen de resultaatregels van de afsluitboeking bij "resultaat voorgaande boekjaren", dat daardoor nul wordt; het resultaat staat op de gekozen rekening. De balans per 31 december van het afgesloten jaar verandert niet |
| Btw en dashboard | Een afsluitboeking (zonder btw) telt niet mee in de btw-aangifte en in het maandresultaat |
| Eenmalig | Eén afsluiting per boekjaar; niet heropenen; de afsluitboeking wordt nooit tegengeboekt (kern én databasetriggers, migratie 012) |
| Volgorde | Een boekjaar met resultaatboekingen moet zijn afgesloten voordat een later boekjaar kan worden afgesloten |
| Rekening | Passief én een RGS-code voor eigen vermogen (`BEiv...`); `0100` wordt geweigerd. Voorselectie uit de rechtsvorm: eenmanszaak `3000`; bv en eenpersoons-bv `2460` (ontbreekt die, dan een melding en geen voorselectie); vof geen voorselectie. De gebruiker bevestigt. Bij een bv is de bestemming na het besluit van de algemene vergadering een aparte memoriaalboeking; sinds 26-10-2026 (`int-pw2`) maakt de kaart *Winstbestemming na de AVA* op de pagina *Perioden* die post naar `2420` of `2450`, alleen na bevestiging en met een boekdatum na de balansdatum |
| Bevestiging | Voorstel van de kern (regels en bedragen) in de pagina *Perioden*, daarna een expliciete bevestiging; de app weigert zonder bevestiging (I7) |
| Rechten en audit | Module *Boekhouding — Perioden afsluiten* (L: overzicht; S: voorstel en afsluiten). Post en jaarafsluiting krijgen elk een auditregel in dezelfde transactie |

**Vof: verdeling per vennoot (gebouwd 20-10-2026, MVP-taak 6, besluit MVP-1; VOF-01 t/m VOF-05).** De afsluitboeking
blijft ongewijzigd (RA-32). Daarna verdeelt een **aparte memoriaalpost** het resultaat van de verzamelrekening over de
kapitaalrekeningen van de vennoten volgens de verdeelsleutel die de gebruiker per boekjaar vastlegt: eerst de
voorafverdeling (S40), dan de rest met de winst- of verliessleutel (S39), HALF_UP per regel, het afrondingsverschil naar
de vennoot met het hoogste percentage (bij gelijkheid het laagste vennoot-id). Optioneel boekt een tweede post de
privérekeningen naar kapitaal. Beide posten staan op de datum van de afsluitboeking (of de eerste open maand daarna) en
worden aan het boekjaar toegerekend; een correctie is een tegenboeking plus een nieuwe post met een nieuwe sleutelversie.
Geen fiscale berekening en geen wettelijke verdeling zonder afspraak. Ontwerp en stand van de bouw:
[`docs/VOF-FUNCTIONEEL-ONTWERP.md`](docs/VOF-FUNCTIONEEL-ONTWERP.md).

**Dividend van een bv (besluit R4-7 en R4-7b, `docs/BESLUITEN.md` §16; REK-04; onderzoek
[`docs/onderzoek/MVP-56-DIVIDENDBELASTING.md`](docs/onderzoek/MVP-56-DIVIDENDBELASTING.md)).** Een wizard *Dividend*
(alleen bij rechtsvorm bv; elke andere rechtsvorm krijgt een Nederlandse weigering) legt per aandeelhouder een
dividendtraject vast in vier stappen: (1) vaststelling bruto (`2451` aan `2310`) op de dag van de goedkeuring door het
bestuur (art. 2:216 lid 2 BW), (2) terbeschikkingstelling met inhouding van dividendbelasting (`2310` aan `2250`) op de
datum die de gebruiker vastlegt (R3-4), (3) betaling netto en (4) afdracht. Vallen goedkeuring en terbeschikkingstelling
op één dag, dan zijn stap 1 en 2 één boeking (REK-04). **Instelling (R4-7b):** per administratie "vier stappen"
(standaard) of "netto op 2310": dan zijn stap 1 en 2 altijd één boeking op de dag van de goedkeuring; een vastgelegd
traject houdt zijn methode. De rekenkern berekent de dividendbelasting (tarief uit
`data/belasting/dividendbelasting-parameters.csv`, 15%, art. 5 Wet DB 1965; HALF_UP per regel). Elke stap wordt een
**memoriaalconcept** dat de gebruiker in het memoriaal boekt (I6); de wizard herkent een geboekte stap alleen aan een
post met dezelfde datum, omschrijving en bedragen, anders is de status *onbekend*. De taak "aangifte dividendbelasting
doen en betalen" met de uiterste datum (één maand na de terbeschikkingstelling, art. 19 lid 3 en 5 AWR) staat in de
wizard zolang het meldingscentrum niet bestaat; een invulhulp toont de gegevens voor de aangifte; de app verzendt niets
(I7). De wizard controleert de vrije reserves niet: een melding zegt dat de bestuurder de uitkeringstoets (art. 2:216 BW)
zelf doet. Geen voorstel (*Hulp nodig*) bij een aandeelhouder met deelnemingsvrijstelling of fiscale eenheid of bij
"weet ik niet"; geen brutering (art. 6 lid 1). Rechten: *Boekhouding — Boeken* (L lezen, S vastleggen); de methode
vraagt *Instellingen — Bedrijf* S.

**Niet gebouwd en niet vastgesteld** (`docs/RA-REVIEWLIJST.md` RA-32): resultaatbestemming en
winstverdeling van een bv (reserves; het dividend zelf staat hierboven), fiscale reserves
en de vraag of de boekhoudkundige verwerking van het resultaat door een registeraccountant moet
worden goedgekeurd. Een gebroken boekjaar is een instelling per administratie (§5.1, punt 47); de afsluitboeking staat dan op de dag na het einde van het boekjaar.

---

### 5.8 Module: Vaste Activa

**Doel:** Beheer van materiële en immateriële vaste activa met afschrijving.

| Functie | Beschrijving |
|---|---|
| **Activaregistratie** | Aanschaf, datum, bedrag (incl. BTW), restwaarde, locatie, verantwoordelijke, kostendrager. |
| **Afschrijvingsmethoden** | **Lineair**, **degressief**, **eenmalig**, **naar productie**; per activum/groep. |
| **Afschrijvingsstart** | In gebruikname, aanschafdatum; gehele/maand-methode. |
| **Restwaarde** | Behoud of op nul. |
| **Groepsregistratie** | Groepen (bijv. ICT, voertuigen, machines); beheernummering. |
| **Boekhoudkundige vs. fiscale afschrijving** | Fiscale regels (bijv. investeringsaftrek → restwaarde = 31,5%/35,5%); keuze en parallel verloop. |
| **Verkoop / vervanging** | Boekwaarde bepalen; winst/verlies op verkoop. |
| **Rapportage** | Boekwaarde per groep; aanschafjaar; totale investering; verplichte vaste-activa-toelichting in jaarrekening. |

#### 5.8.1 Besluiten van de operator (17-10-2026) en wat gebouwd is

Status per onderdeel: **gebouwd** = kern, opslag (migratie 017), applicatielaag, desktopcommando's en webpagina, met tests;
**`ONTWERP`** = nog niet gebouwd. De kern doet geen I/O en boekt niets: zij rekent en stelt voor, een mens bevestigt
(§0.6 I6). Technische samenvatting van de API: `TECHNIEK-ONTWERP.md` §2.1.1.

| # | Besluit | Uitwerking | Status |
|---|---|---|---|
| VA1 | Volledige functionaliteit volgens deze paragraaf | Methoden, startconventies, restwaarde, groepen, afstoten, KIA-indicatie | gebouwd; jaarrekeningtoelichting `ONTWERP` |
| VA2 | Afschrijving vanaf de **aanschafdatum** | De startconventie (VB1) werkt vanaf de aanschafdatum; de datum van ingebruikname telt alleen voor de btw-herziening en de KIA-aandachtspunten | kern gebouwd; **voor nieuwe activa vervangen door AUD-8 (F-03, 20-10-2026):** keuze per activum, standaard de datum van ingebruikname (art. 3.30 lid 1 Wet IB 2001; Belastingdienst: alleen afschrijven over het deel van het jaar dat u het gebruikt). Activa van vóór migratie 045 houden de aanschafdatum |
| VA3 | **Indirect**: cumulatieve afschrijvingsrekening | Afschrijving debet afschrijvingskosten, credit cumulatieve afschrijving; de activarekening blijft op de grondslag tot het afstoten | kern gebouwd |
| VA4 | **Verkoop en afstoten** volledig | Inhaalafschrijving tot de afstootdatum, boekresultaat, afboekingspost, herzieningsvoorstel; vervanging = afstoten + nieuw activum | kern gebouwd |
| VB1 | Startconventie **per activum**: (a) **volle maand** (standaard), (b) **per dag naar rato** in de eerste (en laatste) maand, (c) **vanaf de maand na aanschaf** | Bij afstoten telt elke conventie precies de bezitsduur: (a) de maand van afstoten telt niet, (b) de afstootmaand naar rato tot de afstootdatum (de afstootdag zelf niet), (c) de maand van afstoten telt volledig. Eenmalig en naar productie kennen geen dagfractie | kern gebouwd; de regel bij afstoten is een ontwerpkeuze, ter bevestiging (RA-38) |
| VB2 | Grondslag = aanschafwaarde **exclusief aftrekbare btw**; inclusief btw alleen voor het deel dat de gebruiker als **niet aftrekbaar** markeert (geheel of een percentage) | `grondslag = aanschaf excl. btw + HALF_UP(btw × niet-aftrekbaar %)` | kern gebouwd; RA-38 (grondslag), RA-35 (KIA-bedrag bij gedeeltelijke aftrek) |
| VB3 | Degressief: de gebruiker voert het **percentage** per activum in; geen standaard, geen fiscale toets | Per kalenderjaar het percentage van de boekwaarde aan het begin van dat jaar, verdeeld over twaalf maanden. Zodra een maandbedrag afgerond nul wordt (of na 1.200 maanden) neemt die maand de rest | kern gebouwd; de eindregel is een ontwerpkeuze, ter bevestiging (RA-38) |
| VB4 | **KIA** (kleinschaligheidsinvesteringsaftrek) gewenst | Indicatie per boekjaar voor de aangifte IB en Vpb (art. 8 lid 1 Wet Vpb; geen boeking): investeringen ≥ € 450, niet uitgesloten, tabel art. 3.41 Wet IB 2001 (`data/belasting/kia-tabel.csv`, 2025 en 2026). Ook een indicatie van de desinvesteringsbijtelling (art. 3.47). Wat de bron niet regelt is `ONBEKEND` | kern gebouwd; RA-35. **WP8 (20-10-2026):** het KIA-jaar is kiesbaar (standaard het laatste investeringsjaar, niet de klok) en een jaar zonder tabel toont "onbekend" zonder dat het scherm uitvalt (F-01a); tabel `geverifieerd` (F-01b); investeringsjaar = datum van de verplichting en bij niet in gebruik op 31 december de aftrek tot het betaalde bedrag, het meerdere schuift door (S27/S28, art. 3.43/3.44; F-05a); grond automatisch uitgesloten; helptekst uitsluitingen art. 3.45/3.46 (F-05b); bij een nv/bv de vraag over art. 8 lid 8 en 9 Wet Vpb (F-12); desinvesteringsbijtelling bij afstoten met drempel alleen voor goederen met KIA en percentage S30 (F-06), aandachtspunten ongedaan maken (art. 3.47 lid 5–6, S-FG-3); vaste regel MIA/Vamil/EIA zelf invullen (F-13) |
| VB5 | Standaardrekeningen **per groep** uit het zzp-schema, elke rekening wijzigbaar | `data/grootboekschema/activagroepen.csv`: gebouwen, machines, inventaris, vervoermiddelen, IT, software; afschrijving `7400`/`7401`, boekwinst `4902`, boekverlies `8400` | data gebouwd (`te-valideren`); bevindingen F89–F91 |
| VB6 | Btw bij verkoop via een verkoopfactuurachtige post, **btw-code** uit de codetabel (standaard `HOOG-21`); herziening volgens art. 13 Uitvoeringsbeschikking OB 1968 | Btw over de verkoopprijs naar de rubriek van de code (via het memoriaal). Herziening: in één keer, per resterend jaar 1/5 (roerend) of 1/10 (onroerend) van de in rekening gebrachte btw × verschil in aftrekpercentage; te weinig afgetrokken → 5b, te veel → rubriek 1. **Boeken (18-10-2026, besluit op basis van research RA-37, `TE VALIDEREN`):** na bevestiging één memoriaalpost op de afstootdatum (art. 13a lid 2 UB: tijdvak van de levering) met een btw-regel zonder grondslag (codes `HERZIENING-VOORBELASTING` → 5b, `HERZIENING-AFDRACHT-21` → 1a, `HERZIENING-AFDRACHT-09` → 1b; subrubriek volgens het tarief van de oorspronkelijke aftrek, instelling per administratie; 1d is privégebruik en geen keuze); tegenkant op de winst- of verliesrekening; niet terug te boeken, correctie via een memoriaalpost met een herzieningscode | kern, aangifte, opslag (migratie 022), app, desktop en UI gebouwd. **WP8 (20-10-2026, migratie 045):** overbrengen naar privé als onttrekking tegen de waarde in het economische verkeer, voor de btw een levering (S-FG-1, F-07b); vrijgestelde verkoop met aftrekrecht (S22); afstoten zonder levering: "mogelijk geen herziening; niet vastgesteld" (art. 14 UB); herzieningssoort investeringsdienst (art. 13 lid 1 c, vijf jaar, vanaf 1-1-2026 in gebruik genomen en vanaf € 30.000 exclusief btw; F-09); aandachtspunten van de herziening worden bewaard en moeten bij boeken worden bevestigd (F-07a); btw-code als keuzelijst en signaal bij verkoop van een gebouw na twee jaar met een tarief (F-10); groep grond (niet afschrijven, geen KIA; F-02b), signalen 20% per jaar, bodemwaarde en onder € 450 (F-02a, F-04), groepen uit de tabel (F-11) |
| VB7 | Rechten: nieuwe module **Boekhouding - Vaste activa**, gelijk aan *Boekhouding - Boeken* | `docs/RECHTEN-MATRIX.md` §3, `data/rechten/rechtenmatrix.csv`, `Module::BoekhoudingVasteActiva` | gebouwd (matrix, kern en applicatielaag) |

**Niet gebouwd (`ONTWERP`):** locatie/verantwoordelijke/kostendrager, het fiscaal parallelle schema (de oude
regel "restwaarde = 31,5%/35,5%" heeft geen bron in de repository en is niet gebouwd) en de
vaste-activa-toelichting in de jaarrekening. De btw-herziening wordt na bevestiging als één
memoriaalpost op de afstootdatum geboekt, met een btw-regel zonder grondslag in rubriek 5b, 1a of 1b
(RA-37, `TE VALIDEREN`); bij afstoten zonder levering is de herziening `ONBEKEND` en wordt niets geboekt.

---

### 5.9 Module: Voorraad & Productie (basis)

**Doel:** Voorraadbeheer voor handelsbedrijven. Sinds besluit SCOPE-MRP-1 en SCOPE-MAG-1 (25-11-2026) komen daar productie/MRP ([`docs/PRODUCTIE-FO.md`](docs/PRODUCTIE-FO.md)) en magazijnbeheer ([`docs/MAGAZIJN-FO.md`](docs/MAGAZIJN-FO.md)) bij; beide `ONTWERP`.

| Functie | Beschrijving |
|---|---|
| **Artikelenbeheer** | Artikelnummer, naam, eenheid, verkoopprijs, inkoopprijs, BTW-code, voorraadrekening, min/max. |
| **Voorraadmutaties** | Inkoop, verkoop, retour, correctie, telling; in/uit op basis van order. |
| **Waardering** | Gemiddelde kostprijs, FIFO; herwaardering; voorraadwaarde in jaarrekening. |
| **Bestelpunt & voorraadalert** | Min/max; bestelvoorstel. |

---

### 5.10 Module: Projecten, Uren- & Rittenregistratie

**Doel:** Projectadministratie, tijdsregistratie en declarabiliteit — met facturatie per uurtarief.

| Functie | Beschrijving |
|---|---|
| **Projectbeheer** | Projectnummer/-naam, klant, begindatum, omslag (uren, uren-materials, eenmalig), budget, tarieven, status. |
| **Offertes → Project** | Eénknopsovergang met overname van regels/tarieven. |
| **Urenregistratie** | Per project/medewerker/datum, duur, omschrijving, declarabel (j/n); week- & maandrapport; **factuur maken uit uren**. |
| **Werkplekbeheer** | Bij uren op basis van medewerker → bezetting/ planning; goedkeuringsworkflow uren. |
| **Kosten per project** | Toewijzen van kosten; projectresultaat = opbrengst − uren − kosten. |
| **Projectrapportage** | Voortgang (omzet vs. uren vs. budget), resterende uren, declarabele/niet-declarabele; naamsvermelding. |
| **Rittenregistratie** | Datum, begin/eind, bestemming, reden, km; BTW-aftrek auto-ondernemer; MOSS; rapport. |
| **Verwerking als loonkosten (IB)** | IB-ondernemer: urenwaarde → fictieve loonkosten in resultatenrekening (winst uit arbeid). |

- *Ritregistratie (punt 26, gebouwd 11-11-2026, migratie 386; scherm Boekhouding → Ritregistratie,
  Stitch-ontwerp `58d7136b944c4190adf0b4aee192c627`):* per voertuig en kalenderjaar de ritten met
  datum, vertrek, bestemming, doel, soort (zakelijk, privé of woon-werk), de kilometerstand bij
  vertrek (beginstand) en bij aankomst (eindstand) en eventueel de bezochte relatie. Een voertuig is
  een kenteken: de kentekens uit het privégebruik van een auto (§5.6, rubriek 1d) en uit de ritten
  zelf, samengevoegd op hoofdletters, letters en cijfers (`ab-123-c` en `AB 123 C` zijn één
  voertuig); er is geen aparte voertuigentabel. **De afstand** is `eindstand − beginstand`, een
  geheel aantal kilometers, door de rekenkern (`boekhoud_core::ritten`) berekend en niet bewaard;
  een eindstand onder de beginstand is de fout *De eindstand (…) mag niet lager zijn dan de
  beginstand (…)* en de database weigert het ook (CHECK). Het overzicht toont de zakelijke, privé-,
  woon-werk- en totale kilometers en de begin- en eindstand van het jaar. **Aansluiting:** gerangschikt
  op datum, beginstand en volgorde van invoer sluit elke rit aan op de vorige (beginstand = eindstand
  van de vorige rit); wijkt dat af, dan toont het scherm *Kilometerstand sluit niet aan* met het
  verschil (een gat is een mogelijk ontbrekende rit, een negatief verschil een overlap). De ritten
  blijven bewaard; er wordt niets geblokkeerd of aangepast. *Rit toevoegen* vult de beginstand in
  met de laatste eindstand en toont de afstand terwijl de gebruiker typt. *Rittenstaat exporteren*
  geeft een CSV (UTF-8 met BOM, `;`) van het gekozen voertuig en jaar, met een totaal per soort. Een
  rit corrigeren is verwijderen en opnieuw vastleggen (geen wijzigen); toevoegen en verwijderen
  staan in het auditlog (rit-id en datum, geen kenteken, vertrek of bestemming). Ritten zijn
  bewaarplichtig (art. 52 AWR): in een gearchiveerde administratie zijn ze alleen-lezen
  (archieftriggers). Rechten (`docs/RECHTEN-MATRIX.md`, module *Rittenregistratie*): lezen en
  exporteren vragen leesrecht, een rit vastleggen schrijfrecht en een rit verwijderen verwijderrecht
  (volgens de matrix alleen de externe boekhouder); de bezochte relatie is alleen te zien en te
  kiezen met leesrecht op *Relatiebeheer*. **Fiscale grens:** de zin over de grens van de
  bijtelling voor privékilometers toont het getal en de bron uit `data/belasting/winst-parameters.csv`
  (`bijtelling_auto_privekm_grens`, Wet IB 2001 art. 3.20, `geverifieerd`), alleen als die rij voor het
  jaar bestaat; anders een neutrale zin zonder getal (G4). De app berekent geen bijtelling en rekent
  geen kilometers toe aan die grens. Niet in de cloudpoort (de browser heeft geen boekhouding).
  Niet gebouwd: wijzigen van een rit, ritten uit locatiegegevens of een foto (`GENERATIE-CATALOGUS.md`
  5.3), automatische routeberekening en een koppeling met een kilometervergoeding (de
  kilometerdeclaratie in `boekhoud-bedrijfsvoering` blijft een eigen handeling).

---

### 5.11 Module: Kassa, Verkopen & Abonnementen

**Doel:** Pariteit met Moneybird/Kassa en Exact/SnelStart op verkoop via kassa en online, plus terugkerende diensten.

| Functie | Beschrijving |
|---|---|
| **Kassa (POS)** | Artikelen, prijzen, btw, contant/pin/kaart/mobiel; dagafslag; kassabon. |
| **Online verkopen** | Betaalpagina (iDEAL/kaart) via betaalprovider; automatische order→factuur→boeking. |
| **Abonnementen** | Terugkerende diensten/abonnementen: interval, bedrag, BTW, automatische facturatie, opzegging. |

---

### 5.12 Module: Documenten & Digros (Dossier)

**Doel:** Digitale dossiers & opslag van documenten, gekoppeld aan boekhouding.

| Functie | Beschrijving |
|---|---|
| **Scan & Herken opslag** | Originele scan/PDF van bonnen & facturen, duurzaam opgeslagen bij de boeking. |
| **Documentkluis / dossier** | Mapstructuur; relatie-, project-, boekjaardossiers; opslag van jaarrekening, contracten, verplichtingen. |
| **Duurzaam bewaren** | Conform fiscale bewaarplicht (7 jaar); exporteerbaar. |
| **E-mailkoppeling** | Documenten per e-mailadres inboeken (bv. scan@uwbedrijf.nl) voor Scan & Herken. |

---

### 5.13 Module: Automatisering & AI

**Doel:** Vrijwel foutloze, geautomatiseerde verwerking — het "parity-punt" van Jorrt/AFAS — met **generatieve functionaliteit** die lokaal draait (bv. Google Gemma) of cloud. Zie **Hoofdstuk 15** voor het volledige AI-ontwerp en de generatiecatalogus.

| Functie | Beschrijving |
|---|---|
| **Scan & Herken (AI-OCR/vision)** | Zie §5.4; leverancier, bedragen, BTW, grootboeksuggestie; leren van eerdere correcties. |
| **Automatische koppelingen (mutaties)** | Voorstellen op basis van eerdere boekingen; regels op tegenpartij/BTW-code/rekening. |
| **Boekhoudbot / "Autopilot"** | Voert de repetitieve administratie uit: voorstellen genereren, BTW-aangifte klaarzetten, herinneringen; gebruiker keurt. |
| **21-punten BTW-controle** | Consistentiecontrole vóór verzending (§5.6). |
| **Meldingscentrum** | Alles wat aandacht vraagt: openstaand, te laat, BTW-deadline, project overschreden. |
| **Aandachtspunten (P1/P2)** | Op het dashboard: een onverwerkte afschrijving met een tegenpartij-IBAN na een instelbare termijn (standaard 30 dagen) met de vraag of er nog een inkoopfactuur bij hoort, en een mogelijk dubbele betaling of inkoopfactuur binnen een instelbare termijn (standaard 7 dagen). Deterministisch, lokaal en zonder AI; de app wijzigt niets (besluiten SIG-1 t/m SIG-3, 25-10-2026). Elk punt heeft een uitklapbare uitleg *Waarom zie ik dit?* met de regel, de ingestelde termijn en de gelezen gegevens; een partnertip toont daar de open en gedragsregels die waar waren, nooit een gevoelige regel (RESTB-2, `docs/WAAROM-ZIE-IK-DIT-FO.md`). |
| **AI-agents** | Scan & Herken, Boekhoudbot, BTW, Jaarrekening, Debiteuren, Relatie, Migratie, Assistent (Hoofdstuk 15). |
| **Generatieve tekstfuncties** | Omschrijvingen, factuurbegeleiding, herinneringsbrieven, jaarrekening-toelichtingen, rapportinterpretatie — **lokaal** (Gemma) of sjabloon-fallback (Hoofdstuk 15–16). |
| **Assistent (nl. taal)** | "Toon debiteuren ouder dan 60 dagen", "Waarom daalt mijn marge?" → tekstueel antwoord + cijfers, read-only. |
| **Modelbeheer** | Lokaal model kiezen/downloaden (Gemma 4/3 1B–31B), licentie weergeven, AI-functies aan/uit per onderdeel. |
| **Proactief voorbereiden (experimenteel)** | Alleen met lokaal AI en alleen als de gebruiker het zelf aanzet: kort vóór de uiterste datum berekent de rekenkern het concept van de btw-aangifte (met opgaaf ICP) en rond 1 mei een voorbereiding voor de inkomstenbelasting. Het model schrijft alleen een toelichting **zonder bedragen**. Het dashboard toont een melding; de app dient niets in (besluit AI-PRO-1, 24-10-2026). |
| **Anonieme kostenschatting** | De app meldt alleen de soort werk en het aantal tokens aan de backend, zonder enige identificatie, en toont een gemiddelde vanaf een drempel. Een bedrag verschijnt alleen als de beheerder een prijs per 1000 tokens instelt (besluit AI-TEL-1, 24-10-2026; `docs/LARAVEL-BACKEND.md` §17.8). |

---

### 5.14 Module: Samenwerking & Accountantportaal

**Doel:** Multi-user, multi-administratie samenwerking met accountant — kernpariteit met Exact/Twinfield/AFAS.

| Functie | Beschrijving |
|---|---|
| **Multi-administratie** | Portfolio van administraties; rol per administratie. |
| **Dossierstatus** | Kolom "status": bij accountant / bij ondernemer / afgerond; dossiervoortgang. |
| **Suggestie & review** | Accountant doet correcties/boekingsvoorstellen; ondernemer ziet diff en accepteert. |
| **Rechten & audit** | Per gebruiker per rechten; volledig auditlog; "extern accountant" beperkte rechten. |
| **Meerdere gebruikers** | Gelijktijdige boeking; vergrendeling ("bezet") bij conflict; optimistisch vergrendelen. |
| **Controle- en kantoorfuncties** | Zestig functies voor werkpapieren, controle, jaarwerk, fiscale termijnen, Wwft en kantoor (`ONTWERP`, besluit ACC-60; [`docs/ACCOUNTANT-FUNCTIES-FO.md`](docs/ACCOUNTANT-FUNCTIES-FO.md)). |

---

### 5.15 Module: Rapportage-uitvoer & Integraties (overzicht)

**Doel:** Data in- en uitstroom voor accountant, Belastingdienst, KvK, bank en partners.

| Kanaal | Wat |
|---|---|
| Belastingdienst | BTW-aangifte (maand/kwartaal/jaar), ICP, OSS, betaalverzoek; IB/Vpb-aangiftegrondslag |
| KvK / SBR | Jaarrekening elektronisch deponeren (iXBRL), import |
| Bank | CAMT.053/054 import, SEPA CT/Incasso export/import |
| Peppol Access Point | UBL BIS 3.0 e-facturen uit/in |
| Export | Ledger (boekingen), proefbalans, verantwoording, debiteuren/crediteuren, RGS-XBRL |
| Import | CSV/XLSX, bankbestanden, RGS-brugstaat, openingbalans, migratie andere software |
| API | Open REST API (bijv. Exact/Twinfield/Jorrt-pariteit) met API-sleutels + scopes |
| Marketplace | Webshop-, kassa-, CRM-, payroll-koppelingen |

**Exportcentrum (D12; gebouwd 25-11-2026, PR #1647 uit #1495).** Scherm *Rapportage → Exportcentrum*
(`#/rapportage/export`, recht *Rapportage* lezen) met de exports die de gebruiker met een exportknop van de app heeft
opgeslagen (`useBestandExport`: rapporten, lijsten en back-ups): naam, soort, tijdstip, grootte, status (*Bezig*, *Klaar*,
*Mislukt* of *Onbekend*), de foutmelding en, in de desktop, het pad dat bij opslaan is gekozen. *Opnieuw* opent het
bronscherm; de app bewaart de bestanden zelf niet en kan een oude export dus niet opnieuw downloaden. Een export die bij
het openen van de app nog *bezig* was, heet *Onbekend*: de app is gesloten of vastgelopen voordat hij klaar was.
- De geschiedenis staat lokaal in de browseropslag, per lokaal profiel (databasebestand), werkomgeving en gebruiker,
  hoogstens 50 regels en 30 dagen.
- Back-upexports staan er alleen in voor wie het back-upscherm mag zien (*Export en exit* lezen).
- PDF's (de knop PDF, PDF-BRUG-1) en originele documenten staan er niet in.
- Zoeken en filteren staan achter een knop die standaard dicht is (`CLAUDE.md` §4.14).

**Watermerk op een afdruk of PDF (gebouwd 05-11-2026, besluit WATERMERK-1, `docs/BESLUITEN.md` §91).**
Elke afdrukweergave — rapportage (balans, winst-en-verliesrekening), jaarrekening, factuur, offerte en brief —
heeft naast *Afdrukken of PDF* een keuze **Watermerk** met drie standen:

| Stand | Op het scherm | In de PDF | In de afdruk |
|---|---|---|---|
| Geen (standaard) | nee | nee | nee |
| Digitaal | ja | ja | ja |
| Fysiek | **nee** | ja (de PDF komt uit het afdrukvenster) | ja |

De tekst is vrij (maximaal 40 tekens, bijvoorbeeld VERTROUWELIJK of KOPIE) en staat diagonaal over elke
pagina, licht genoeg om de cijfers eronder leesbaar te houden. De keuze geldt per computer en wordt
bewaard; zij staat nooit op de afdruk zelf. Het watermerk is opmaak en verandert geen bedrag, boeking,
btw-regel of recht. **Een CSV-export krijgt geen watermerk:** die blijft machineleesbaar en ongewijzigd
(I11, volledige export en exit). Het is zichtbaar, geen kopieerbeveiliging.

Het watermerk staat op 6 cm van boven, draait +30° (het statuswatermerk CONCEPT staat op −30°) en is
kleiner dan dat statusmerk, zodat de twee niet op elkaar liggen. De lage dekking — 10% op het scherm,
8% in de afdruk — is wat de cijfers eronder leesbaar houdt. De kleur is zwart en geen thematoken,
omdat een document ook in het donkere thema een wit vel houdt. Van de afdrukglaag is sinds 06-11-2026
in een echte Chromium gemeten dat zij in printmedia `fixed` staat en dat een lang rapport een PDF met
meer dan één pagina oplevert (`apps/web/e2e/watermerk.spec.ts`); dat de browser haar op elke pagina
ook tekent, is een eigenschap van Chromium en is niet apart aangetoond. De briefweergave en de
Windows-runtime zijn niet op die manier gemeten. Lukt het bewaren van de keuze niet, dan zegt de app
dat en geldt de keuze alleen voor deze sessie.

**Uitbreidingen en MCP** (`ONTWERP`): het pluginsysteem waarmee wij en derden koppelingen (webshops, betaalproviders, CRM, data-analyse, crypto-exchanges) en andere functionaliteit toevoegen, met fijnmazige rechten, een revisiegeschiedenis met terugdraaien en een MCP-server voor externe AI-clients, staat in [`docs/UITBREIDINGEN-FO.md`](docs/UITBREIDINGEN-FO.md). De operator nam de besluiten PLG-B1 t/m PLG-B18 op 22-10-2026 (`docs/BESLUITEN.md` §24): WebAssembly-componenten op wasmtime plus recepten zonder code, vier nieuwe rechtenmodules, een lokale MCP-server (standaard uit, tot gegevensklasse K2) en geen eigen wekdienst meer (webhooks via de uitgever of polling). Gegenereerde uitvoer: `GENERATIE-CATALOGUS.md` §15.

### 5.16 Module: Migratie & exit

**Doel:** In- en uitstroom zonder dat de gebruiker alles opnieuw hoeft te typen, en zonder dat hij vastzit aan dit pakket. Mappings: [`data/koppelingen/migratie-veldmappings.csv`](data/koppelingen/migratie-veldmappings.csv) · Agent: `ai/prompts/90-migratiemapping.md`.

| Functie | Beschrijving |
|---|---|
| **Bron herkennen** | Bronpakket of bestandsformaat automatisch detecteren (9 concurrenten + CSV/XLSX + CAMT). |
| **Mapping genereren** | Kolom → doelveld, grootboekvertaling, BTW-codevertaling; twijfelgevallen uitgelicht. |
| **Preview** | Eerste 20 regels ter goedkeuring; **nooit stilzwijgend importeren**. |
| **Totalencontrole** | Boekingssom, debiteuren-, crediteuren- en BTW-totalen vergelijken met de bron. |
| **Hervatbare import** | Onderbroken import hervat; er wordt niets verwijderd; voortgang zichtbaar. |
| **Openingsbalans** | Handmatig invoeren in een administratie zonder boekingen: alleen balansrekeningen, zonder btw-code, debet gelijk aan credit (V203). De datum komt uit de eerste dag van het eerste boekjaar van de administratie (boekjaarindeling; anders 1 januari) en is niet te wijzigen. De pagina toont de totalen en het verschil live uit de kern, bewaart de invoer als klad en toont de beginposten pas nadat er een boeking is. Importeren kan sinds 24-10-2026 via *Gegevens importeren* (V130): eerst een voorbeeld en totalen, dan een expliciete bevestiging. |
| **Volledige export** | Eigen formaat én open formaten (CSV, XLSX, UBL, RGS-XBRL, JSON); exporteerbaar zonder dit programma. |
| **Cloudback-up** | Naast de lokale back-up kan de gebruiker een extra kopie naar **Amazon S3** of **Backblaze B2** (en Cloudflare R2, Wasabi en MinIO) sturen, of naar de **synchronisatiemap** van Google Drive, OneDrive of Dropbox. De cloudkopie is een extra kopie: de lokale back-up blijft de bron. De app test de verbinding vóór het bewaren, bewaart de sleutels in Referentiebeheer, houdt per bestemming een bewaaraantal aan en kan een back-up uit de cloud terughalen voor de bestaande controle en terugzetting. De computer moet online zijn; bij de drive-synchronisatiemap kan de app het synchronisatieresultaat niet zien (besluiten CLOUDBACKUP-1 t/m CLOUDBACKUP-4). |
| **Exit** | Geen beperking aan plannen of abonnementen; export kost niets. |
| **Alle lokale gegevens verwijderen** | Eén expliciete knop op *Instellingen → Back-up en export* en op het startscherm zonder administratie. Alleen de lokale eigenaar; met meer dan één lokaal profiel is tweefactorauthenticatie verplicht, en met een ingeschakelde grendel is altijd een verse code nodig. De gebruiker typt `VERWIJDEREN`; de app sluit de database en start opnieuw, waarna de volgende start de gegevensmap, de webviewgegevens en alle vermeldingen van deze app in Referentiebeheer verwijdert. Back-ups buiten de app, een kopie in de cloud en het lokale AI-model blijven staan. De de-installatie van de app raakt de gegevensmap nooit aan (besluiten GEGEVENS-1 en GEGEVENS-2). |

**Stand 25-10-2026 (besluit MT-14(a)):** de volledige export van één werkomgeving uit de gedeelde clouddatabase bestaat als bibliotheekfunctie (`CloudOpslag::exporteer_praktijk`, zelfde formaat als de lokale export, met de werkomgevingsidentiteit in het manifest; `docs/ONTWIKKELING.md` §7); er is nog geen scherm of route die haar aanroept, en herstel en verwijderen per werkomgeving zijn `ONTWERP`. Sinds 30-11-2026 (besluit operator SYNC-EXPORT-1) bevat die export de werkgeschiedenis van de directe cloudsync (`cloud_sync_*`) niet meer; het auditlog gaat wel mee en volstaat (I11).

**Stand 05-11-2026 (besluiten GEGEVENS-1 en GEGEVENS-2, gebouwd):** de de-installatie laat de gegevensmap
`%LOCALAPPDATA%\Boekhouder` staan. De knop *Alle gegevens op deze computer verwijderen* is gebouwd in
`apps/desktop/src-tauri/src/gegevensverwijderen.rs` en opgenomen in het contract en de webclient; de
Windows-runtime en een echte de-installatie zijn niet uitgevoerd.

**Stand 24-10-2026 (V130 en V170, gebouwd):** de desktop leest een CSV-, TSV- of tekstbestand met
kolommen, laat de gebruiker de kolommen koppelen en toont eerst een voorbeeld van 20 regels en de
totalen. Zonder model komt de koppeling uit vaste naamherkenning; met een lokaal model stelt prompt
`ai/prompts/90-migratiemapping.md` de koppeling en een bestaande grootboekrekening voor. Het model
berekent of verzint geen bedrag: elk bedrag komt letterlijk uit het bestand en de rekenkern
controleert de totalen. De import gaat pas door na een expliciete bevestiging; het bronbestand wordt
bij de administratie bewaard. Doelen zijn **relaties** (naam, adres, e-mail, IBAN, btw-nummer, klant
en leverancier) en een **openingsbalans** (grootboek, debet en credit; alleen als eerste boeking).
Niet gebouwd: XLSX, boekingen importeren (V131), een hervatbare import en de totalen voor
debiteuren, crediteuren en btw bij een boekingen-import. De oude opmerking "Importeren is V130"
bij de openingsbalans vervalt daarmee.

**Stand 23-11-2026 (openingsbalans, gebouwd):** de datum komt uit de eerste dag van het eerste
boekjaar van de administratie (boekjaarindeling; anders 1 januari), zodat een gebroken boekjaar niet
per vandaag begint. De pagina beoordeelt het concept kort na elke wijziging met de rekenkern en toont
de totalen, het verschil en *In balans* of *Niet in balans*; de totalen en het verschil komen uit de
kern. Een verschil blokkeert boeken. De invoer wordt als klad bewaard, leesbaarheidsfouten staan bij
het veld, de focus gaat naar het eerste foute veld en de totalen worden als live-regio voorgelezen.
Sorteren en zoeken op de invoertabel zijn verwijderd: wat de gebruiker ziet, is wat hij boekt. Na het
boeken blijft de pagina staan en verschijnt de beginpostenkaart; een administratie die al een boeking
heeft, ziet een uitleg met een verwijzing naar de eerste journaalpost in plaats van een formulier dat niet kan
slagen. De beginposten hebben geen vaste 1200/2000-standaard, een lege verplichte factuurdatum, een
doorzoekbare relatiekeuze en totalen openstaand debiteuren en crediteuren. De pagina verwijst naar
*Gegevens importeren* en heeft een eigen hulptekst.

### 5.17 Module: Partneraanbiedingen (tips)

**Status:** `ONTWERP`. Dit hoofdstuk legt de beschrijving van de operator van 17-10-2026 vast, samen
met de besluiten uit ADR-0015 (V1–V5) en P1–P9. Voor livegang zijn een juridische toets (P1, P4, P5)
en echte partnerovereenkomsten (V4) nodig. Bouwen kan; aanzetten pas daarna. De bestaande code uit PR #58/#60/#61 (`server/recommendations`, `event_bus.rs`) is een eerste
versie zonder dit ontwerp (`VOORTGANG.md` §4.9 F60 en F63) en wordt hierop aangepast.

**De desktop-app bevat geen beheer van partnerzaken** (ADR-0015 V3, doorgevoerd op 17-10-2026): de
pagina *Partnerbeheer*, de desktopcommando's voor campagnes, noodstop en omzetrapportage, de
module `partner.rs` en de rol *partnerbeheer* (met haar drie rechten) zijn uit de app en uit de
rechtenmatrix verwijderd (F61, F62). Beheer, noodstop en rapportage horen uitsluitend in de
centrale Laravel-backend (ADR-0017, die het PHP-beheerpaneel van ADR-0015 vervangt). De app krijgt alleen de lokale **evaluatie** van de campagnes uit het paneel en
toont de tip via `TipPromptKaart`; die evaluatie is er nog niet en wordt gebouwd volgens dit
hoofdstuk zodra het paneel bestaat. Tot dan toont de app geen enkele tip: de catalogus in
`packages/contracts/src/campaigns.ts` staat volledig uit (`enabled: false`) en bevat geen echte
merknamen. **Stand 20-10-2026 (T13, productiepad gebouwd, herstel `int-u2`):** de app haalt de ondertekende
partnerfeed op in een achtergrondtaak (bij de start en daarna eens per etmaal, na een fout eens per
uur), controleert hem ook bij elk laden uit de cache opnieuw, beoordeelt de regels lokaal met de
anti-inferentieregels van `docs/LARAVEL-BACKEND.md` §15.1 en alleen met gegevens die de kijker zelf mag
lezen, en het dashboard toont hoogstens één tip met het label "Partneraanbod", de bestemming en een
knop die de systeembrowser opent. Frequentie en cooldown uit de feed gelden; de telemetriekeuze (P1)
wordt met datum bewaard onder Instellingen → Over. **Er is nog geen productiefeed** (geen URL en geen
publieke sleutel, `VOORTGANG.md` F580): een gewone build haalt niets op en toont dus geen tip. De desktop
telt sinds 2-11-2026 een vertoning, klik of weggeklikt van een tip lokaal en verstuurt per gebeurtenis niets meer: de
tellers gaan, met opt-in (P1) als telemetrie met dagpseudoniem en zonder opt-in als anonieme telling, mee in het ene
**dagbericht** per computer per dag (zie het blok *Telemetrie in één dagbericht* onder de besluiten van deze module en
`docs/TELEMETRIE-DAGBERICHT-FO.md`); zonder adres in de build of zonder toestemming gaat er niets weg. Het
lokale geheim voor het dagpseudoniem staat in de sleutelkluis van het besturingssysteem (ADV-GEHEIM; een oud bestand
wordt eenmalig overgenomen en verwijderd) en wordt bij intrekken gewist. Geeft de feed voor een campagne een
`klik_parameter`, dan voegt de desktop bij het doorklikken met toestemming een klik-ID toe aan de link en meldt hij
hetzelfde ID in het klik-event (ADV-KLIKID); zonder toestemming blijft de link ongewijzigd. Een campagne zonder
begin- of einddatum in de feed geldt als open aan die kant.
**Stand 22-10-2026 (besluiten ADV-TIPSTAAT en ADV-RAPPORT, `docs/BESLUITEN.md` §25):** "Tip verbergen", "Deze
partner niet meer tonen", "Alle tips uitzetten", de vertoningen (frequentie en cooldown) en de gerapporteerde tips
staan per gebruiker en administratie in de versleutelde lokale database (migratie 090, alleen SQLite, zoals de andere lokale
gegevens van deze installatie); de webview bewaart ze niet meer in localStorage. Oude waarden uit localStorage worden
bij het openen van het dashboard eenmalig overgenomen (samenvoegen; een oude stand zet tips nooit weer aan) en daarna
gewist; mislukt de overname, dan blijven ze staan en gelden ze die sessie toch. De desktop laat wat verborgen,
uitgezet, gerapporteerd of door frequentie en cooldown tegengehouden is al in Rust weg, vóór het lezen van gegevens
voor de beoordeling; de webclient past dezelfde regels nog eens toe. Lezen en wijzigen van deze keuzes vragen
*Partneraanbiedingen — Lezen* (de rechtenmatrix kent voor deze module alleen L; een verborgen tip wijzigt geen
boekhoudgegevens en geldt alleen voor de gebruiker die hem verbergt). "Alle tips uitzetten" is terug te draaien met
de schakelaar "Partnertips tonen op het dashboard" onder Instellingen → Over. Een gearchiveerde administratie toont
geen tips. Een **rapport (P8c)** gaat sinds ADV-RAPPORT **zonder telemetrietoestemming** en zonder
dagpseudoniem naar de backend (een willekeurig rapport-id, de ids uit de gecontroleerde feed en het partner-id uit de
feed). Sinds 2-11-2026 (BATCH-1, BATCH-2) gaat het rapport niet meer met een eigen verzoek naar `POST /api/v1/rapport`:
het staat eerst in de database (één per campagne; nogmaals klikken verstuurt niets opnieuw), telt in de lokale dagteller
(aantal per campagne, variant, partner, plaatsing en ISO-week) en gaat mee in de sectie `rapporten` van het dagbericht;
het vervalt niet meer na een aantal pogingen. Een rapport geldt per administratie; een tweede gebruiker die dezelfde tip
meldt, krijgt "al gemeld". De gebruiker kan een wachtend rapport wissen (*Instellingen → Privacy en tellingen*). Zonder
adres voor het dagbericht in de build blijft het rapport op de computer en zegt de tipkaart
dat. De telemetrie stuurt geen event `rapport` meer (anders telt hetzelfde rapport twee keer en hangt het aan een
dagpseudoniem); daarmee vervalt de eerdere lezing "alleen met telemetrietoestemming" (F423). Er is nog geen
productie-meldpunt (hosting, N-04): een gewone build verstuurt dus geen rapporten. Status van dit hoofdstuk blijft
`ONTWERP` voor livegang (partnerovereenkomsten, ADV-Q13; de juridische toets vervalt volgens ADV-Q9).

**Stand 12-11-2026 (besluit ADV-OPTIN-1, `docs/BESLUITEN.md`): advertenties zien is opt-in.** (Het keuzescherm is op 14-11-2026 opnieuw gebouwd na het geaccepteerde Stitch-ontwerp, besluit STITCH-MCP-4; vormgeving in `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` §5.9c.) Partnertips
(*Partneraanbod*), selfservice-tekstadvertenties en banners zijn allemaal advertenties en verschijnen alleen voor een
lokaal profiel dat "ja" koos. Het dashboard vraagt het één keer, onder de kaarten op de plek waar anders een tip staat:
*"{product} is gratis, mogen we advertenties tonen?"* (de productnaam uit `packages/contracts/product.json`), met twee
even zware knoppen *Ja, toon advertenties* en *Nee, liever niet* en zonder standaardkeuze; nooit een pop-up. De vraag
verschijnt alleen als de build een partnerfeed heeft (zonder feed verschijnt er nooit een advertentie). Na een keuze
komt zij niet terug; "Nee" wordt niet opnieuw gevraagd (er is geen besluit over opnieuw vragen). De keuze geldt per
lokaal profiel, in alle administraties, en is te herzien met de schakelaar *Advertenties tonen* onder Instellingen →
Over. Standaard uit, ook voor wie de app vóór dit besluit gebruikte: geen stille toestemming. Zonder "ja" leest de app
voor die kijker de feed, de stoplijst en de tipstaat niet, beoordeelt zij geen regels (geen momentopname, geen
trekking, geen auditregel), legt zij geen vertoning vast, telt zij geen vertoning of klik in het dagbericht, opent zij
geen kliklink en kan er niets worden gerapporteerd. De achtergrondtaak haalt de partnerfeed en de stoplijst alleen op
zolang minstens één profiel op deze computer "ja" koos, en onthoudt alleen dan gedragsgebeurtenissen (anders wordt dat
geheugen gewist); de fiscale feed en de andere diensten staan hier los van. De keuze staat met tijdstip en plek
(dashboard of instellingen) in de versleutelde lokale database (tabel `advertentie_toestemming`, alleen toevoegen,
migratie `333_advertentie_toestemming.sql`), met per wijziging een regel in het auditlog van de praktijk. Gebouwd in
`crates/boekhoud-app/src/advertentie_toestemming.rs`, `partnertip.rs`, `apps/desktop/src-tauri/src/partnertips.rs`,
`apps/web/src/paginas/DashboardPagina.tsx` en `PartnertipsKaart.tsx` (`VOORTGANG.md`, levering ADV-OPTIN-1). De
schakelaar *Partnertips tonen op het dashboard* (P2, per administratie) en *Geen advertenties meer tonen* (P8a) blijven
bestaan; zij werken alleen binnen een gegeven "ja".

**Partnergids (besluit ADV-T14, 22-10-2026).** Naast de tips komt een aparte, alleen-lezen pagina *Partnergids* met
redactionele profielen in 22 categorieën, zoeken, en recensies en waarderingen van ingelogde leden van Hub (in de code: chat, voorheen Gemeenschap)
(ADV-N09B), direct geplaatst en achteraf gemodereerd (ADV-Q4). De gids is geen advertentie, toont nooit een tip en
gebruikt het recht *Partneraanbiedingen — Lezen* (P7). Het ontwerp met de contracten staat in
[`docs/PARTNERGIDS-FO.md`](docs/PARTNERGIDS-FO.md) (`ONTWERP`, niet gebouwd).

**Opdracht van de operator (letterlijk, 17-10-2026):**

> Architect a PHP/MySQL based backend-configurable, event-driven recommendation engine that delivers
> targeted partner (financial) services offers (advertisements) based on, amongst others, region,
> turnover, employee count, and bank balance triggers. Strict guardrails mandate that campaigns
> remain disabled by default and render strictly as unobtrusive, tip-style prompts that never disrupt
> core bookkeeping workflows. Comprehensive administrative controls, click tracking and granular
> backend telemetry drive sustainable ecosystem revenue while safeguarding user trust and operational
> efficiency.

**Doel.** Gerichte aanbiedingen van partners voor financiële diensten (financiering, verzekeringen en
dergelijke) tonen als een rustige tip. De aanbiedingen leveren omzet op voor het ecosysteem, zonder
het vertrouwen van de gebruiker of de boekhouding te schaden.

| Onderdeel | Eis | Bron |
|---|---|---|
| **Beheer** | Campagnes, partners, triggerregels en de noodstop beheer je in de centrale Laravel-backend op de webhosting (ADR-0017; het eerdere PHP-beheerpaneel is achterhaald). Inloggen gaat met gebruikersnaam, wachtwoord en verplichte TOTP | Operator; ADR-0015 V1, V3, V5 |
| **Standaard uit** | Een nieuwe campagne staat altijd **uit**, tot een beheerder haar uitdrukkelijk aanzet | Operator |
| **Triggers** | Er zijn regels op onder meer regio (provincie), omzet, aantal medewerkers en banksaldo, met minimum- en maximumwaarden per regel. Ze zijn uitbreidbaar met andere kenmerken | Operator |
| **Beoordeling** | De app haalt de actieve campagnes en regels op en beoordeelt ze **lokaal** tegen de eigen administratie. Er gaan **geen** bedrijfsgegevens (omzet, saldo, medewerkers, regio) naar de server | ADR-0015 V2; `CLAUDE.md` §0.8 |
| **Event-driven** | Gebeurtenissen in de app (zoals een gewijzigd saldo of een nieuwe omzetstand) laten de lokale beoordeling opnieuw lopen (`event_bus.rs`). De drempels komen uit de campagneregels, nooit uit de code | Operator; F63 |
| **Weergave** | Een aanbieding verschijnt alleen als **onopvallende tipkaart**, met de bestaande component `TipPromptKaart`. Er komen geen pop-ups en geen dialogen, en ze blokkeren nooit een boekings-, factuur-, bank- of btw-stroom | Operator |
| **Merknamen** | Zolang er geen overeenkomst met een partner is: geen echte merknamen in voorbeeld- of standaarddata | ADR-0015 V4 |
| **Klik- en weergavetelemetrie** | Vertoning, klik, wegklikken en conversie per campagne gaan naar het beheerpaneel. Rapportages tonen tellingen pas boven de k-anonimiteitsdrempel | Operator (k-drempel) |
| **Klikmeting en klikfraude** | Bij selfserviceadvertenties meet de backend per klik of de pagina en het transport elkaar tegenspreken (apparaatvingerafdruk). Een klik telt niet mee bij de band *blok*, bij een geblokkeerd apparaat of bij te veel klikken vanaf hetzelfde apparaat op dezelfde campagne. De bezoeker wordt **altijd** doorgestuurd; een weigering staat met haar reden in het meetjournaal van het beheer (niet in het auditlog: dat mag niet van buitenaf te vullen zijn). Rekenkern en browserverzamelaar komen uit het privépakket `jw-1980/device-id`. Dezelfde meting kan ook bij het contactformulier en het inloggen van de backend draaien, elk met de stand `uit`, `meten` of `afdwingen` (`docs/BEKENDE-BEPERKINGEN.md` §10). Alles staat standaard **uit** tot de DPIA en de juridische toets zijn afgerond | Besluiten KLIK-FP-1 (24-10-2026), VINGERAFDRUK-2 en VINGERAFDRUK-3 (04-11-2026); LB §26.4 |
| **Klik- en weergavetelemetrie** | Vertoning, klik, wegklikken en conversie per campagne gaan naar het beheerpaneel. Rapportages tonen tellingen pas boven de k-anonimiteitsdrempel. Een anonieme kliktelling en vertoningstelling zonder opt-in (ook voor advertenties, de partnergids en installaties van uitbreidingen) is voorgesteld in [`docs/KLIKTELLING-FO.md`](docs/KLIKTELLING-FO.md) (`ONTWERP`; besloten in `docs/BESLUITEN.md` §34) | Operator (k-drempel) |
| **Noodstop** | Eén centrale schakelaar in het paneel zet alle aanbiedingen direct uit. De app respecteert de noodstop, ook als die alleen nog in de cache staat | Operator; F61 |
| **Geld** | Omzet- en conversiewaarden zijn exacte decimalen (`DECIMAL`, `Decimal`), nooit floats | `CLAUDE.md` §0.6 I1 |
| **Taal** | Alle tekst is Nederlands, ook in het paneel | I10 |

**Besluiten van de operator (17-10-2026, besluitenbord P1–P9):**

| # | Besluit | Uitwerking |
|---|---|---|
| P1 | Telemetrie werkt **opt-in** (herzien door de operator op 17-10-2026; eerst opt-out) | Er wordt **geen PII** opgeslagen of verzonden. Het enige kenmerk is een willekeurige installatie-id zonder koppeling aan een administratie, een bedrijf of een persoon. De vraag om toestemming staat **niet vooraf aangevinkt**, en "Nee" is even makkelijk te kiezen als "Ja" (AVG: vrij gegeven toestemming). De tekst mag de gebruiker uitnodigen, maar niet misleiden. **Voorstel voor de tekst** (TE VALIDEREN): *"Help Boekhouder beter worden. We tellen alleen hoe vaak een tip wordt getoond, aangeklikt of weggeklikt. Uw boekhouding, uw bedrijfsgegevens en uw naam blijven op deze computer. U kunt dit altijd weer uitzetten bij Instellingen."* De knoppen zijn "Ja, help mee" en "Nee, liever niet". Intrekken kan altijd, in de instellingen. **Aanvulling 20-10-2026 (F585):** de gebouwde vraag zegt ook dat een melding "tip getoond" laat zien dat het bedrijf aan de voorwaarden van die tip voldeed; de oorspronkelijke tekst onderschatte dat. Hoort bij de juridische toets (Q9, P1) |
| P2 | Alle aanbiedingen zijn met **één klik uit te zetten**; de instelling staat standaard aan | Campagnes zelf staan standaard uit (Opdracht). **Aanvulling 12-11-2026 (ADV-OPTIN-1):** daarboven geldt dat advertenties zien opt-in is per lokaal profiel; zonder "ja" toont de app niets, ook als deze schakelaar aan staat (zie *Stand 12-11-2026* hierboven) |
| P3 | Elke tip draagt het label **"Partneraanbod"** | — |
| P4 | **Terugmelding per conversie** (postback met klik-id) van de partner naar het paneel, met **toerekening per tipvariant** | De operator: "Meet zoveel mogelijk zolang het geen privacygevoelige informatie betreft (eventueel geanonimiseerd); bij datadiefstal moet de informatie geen waarde hebben voor aanvallers." Daarom bevat een klik-id alleen willekeurige gegevens, zonder koppeling aan een bedrijf. Elk telemetrie-event en elke conversie draagt: campagne-id, **variant-id** (welke tiptekst), **partner-id**, **plaatsing** (op welk scherm de tip stond, bijvoorbeeld `dashboard`), het soort event en het tijdstip, plus eventueel de conversiewaarde als `DECIMAL`. Het paneel rapporteert de conversie per variant, partner en plaatsing, met de k-anonimiteitsdrempel. Er worden geen bedrijfsgegevens of PII opgeslagen. Dataminimalisatie en een bewaartermijn horen bij de juridische toets |
| P5 | **Alleen doorverwijzen**: een link naar de partner, zonder advies of aanvraag in de app. Een juridische toets is nodig vóór livegang | — |
| P6 | Het **grootboeksaldo** én het **banksaldo uit geïmporteerde afschriften** (herzien door de operator op 18-10-2026; eerst alleen het grootboeksaldo), uitsluitend **lokaal** verwerkt | Toestemming voor gerichte tips wordt bij de installatie gevraagd (**opt-in**) en is altijd in te trekken. Geen van beide saldi verlaat het apparaat. Een live PSD2-koppeling (AISP) blijft uitgesloten tot de juridische toets over doelbinding (open punt P6 hieronder) |
| P7 | **Iedereen met toegang tot de administratie, behalve externe partijen** (herzien door de operator op 17-10-2026) | Interne rollen zien de tips: *Eigenaar/directeur*, *Boekhouder*, *Medewerker verkoop* en *Medewerker uren*. Externe rollen zien ze **nooit**: *Accountant (extern)*, *Auditor (extern)*, *Lezer/adviseur*. Een accountant werkt via het accountantportaal (§5.14). Dat portaal en de toegang via een klantadministratie tonen geen partnertips, zodat beide werelden gescheiden blijven. Een accountant kan zelf een partner of adverteerder zijn. De scheiding loopt via de rol in de rechtenmatrix (`docs/RECHTEN-MATRIX.md`), niet via de UI alleen |
| P8 | **Eén tip tegelijk**; een weggeklikte tip komt **nooit meer** terug | Eén tip mag **meerdere partners** bevatten om naar door te klikken. In de tip kan de gebruiker: (a) tips van één partner niet meer tonen, (b) alle tips uitzetten (P2), en (c) de tip **rapporteren**. Een melding gaat naar het paneel |
| P9 | Ophalen bij het opstarten en daarna eens per 24 uur. Offline komen er geen nieuwe tips, en een gecachte noodstop blijft gelden | — |

**Telemetrie in één dagbericht (besluiten BATCH-1 t/m BATCH-11, 2-11-2026; `docs/TELEMETRIE-DAGBERICHT-FO.md`, `docs/BESLUITEN.md` §57a).**
De app stuurt hoogstens **één bericht per computer per dag** naar `POST /api/v1/dagbericht`, in plaats van één verzoek per
vertoning, klik, rapport, AI-keuze of foutbatch. Het bericht bevat alleen tellingen: partnertip- en advertentietellingen
(`tellingen`), anonieme tiprapporten (`rapporten`), de laatst gewijzigde AI-keuze (`ai_keuze`), met opt-in (P1) de telemetrie met
dagpseudoniem en klik-id's (`telemetrie`) en de fouttelling zonder vaste vingerafdruk (`fouten`); nooit bedragen, namen,
administratie-id's, een IP-adres of een tijdstip fijner dan de dag. Wat niet verstuurd kon worden, blijft versleuteld op de computer
bewaard en gaat bij de eerstvolgende gelegenheid mee; een dag zonder verbinding verschuift niets. Alles gaat eerst door de
PII-poort. *Instellingen → Privacy en tellingen* toont de status, het bericht dat nu zou gaan en de laatste 30 verstuurde berichten
(inzien is **optioneel** en vraagt geen goedkeuring per bericht; die twee leesschermen staan achter het slot van de TOTP-grendel) en laat
de gebruiker de verzending **altijd stoppen** (schakelaars *Anonieme tellingen* en *Anonieme foutentelling*, opt-in intrekken, wachtende
tellingen en geschiedenis wissen). Een afgewezen bericht (`400`/`422`) blokkeert de verzending tot een andere appversie of zeven
dagen, zonder iets te wissen. Een conversie die vóór haar klik binnenkomt, wacht op de server (BATCH-5). **Stand:** gebouwd voor de
desktop en de backend (Linux, SQLite; Windows-runtime en MySQL niet uitgevoerd, `VOORTGANG.md` §4.92); BATCH-4 t/m BATCH-7, BATCH-9
en BATCH-10 wachten op bevestiging van de operator. De **mobiele app** wordt omgezet naar het dagbericht (in aanbouw, niet gebouwd);
tot dan stuurt zij haar fouttelemetrie nog per start. De privacytekst van het scherm is `TE VALIDEREN`.
**Gebruik van de app (besluit STAT-7, 2-11-2026):** statistieken over het gebruik van de app zelf komen er alleen met opt-in (standaard uit), als een
eigen sectie in hetzelfde dagbericht met een vaste lijst toegestane gebeurtenissen; ontwerp in [`docs/APPGEBRUIK-STATISTIEK-FO.md`](docs/APPGEBRUIK-STATISTIEK-FO.md) (`ONTWERP`, niet gebouwd).

**Oorspronkelijke open punten** (beantwoord hierboven):

| # | Vraag | Waarom |
|---|---|---|
| P1 | Toestemming voor telemetrie: opt-in of opt-out, en welke identificatie? Bijvoorbeeld geen id, een willekeurige installatie-id, of een id per administratie | AVG en de Telecommunicatiewet (cookie- en trackingregels gelden ook voor apps) |
| P2 | Mag de gebruiker alle aanbiedingen met één instelling uitzetten? | Vertrouwen en zeggenschap |
| P3 | Krijgt een aanbieding een zichtbaar label zoals "Partneraanbod"? | Herkenbaarheid van reclame (Nederlandse Reclame Code) |
| P4 | Hoe wordt een conversie gemeten: via een terugmelding van de partner of via de klik? En wat gebeurt er met een conversiewaarde? | Verdienmodel en de gegevens die daarvoor nodig zijn |
| P5 | Is het tonen van een financieel product verwijzen of bemiddelen? | Bemiddelen in financiële producten kan een AFM-vergunning vereisen (Wft). Juridische toets nodig |
| P6 | Mag het banksaldo uit bankkoppelingen (PSD2/AISP) voor aanbiedingen worden gebruikt? | Doelbinding: rekeninginformatie is verkregen voor de boekhouding. Bij CAMT-import gaat het om eigen gegevens van de gebruiker, maar ook dan geldt het AVG-doel |
| P7 | Wie ziet de tips: alleen de eigenaar, of ook een boekhouder of accountant die de administratie van een klant opent? | Rollen (`docs/RECHTEN-MATRIX.md`) en een professionele context |
| P8 | Hoe vaak mag een tip terugkomen nadat hij is weggeklikt (frequentiegrens)? | De eis "onopvallend" |
| P9 | Hoe vaak haalt de app campagnes op, en wat gebeurt er als hij offline is? | Local-first: zonder netwerk geen tips, maar de boekhouding werkt gewoon door |

---

### 5.18 Module: Mobiele metgezel (Android, ADR-0016)

**Doel:** bonnen en facturen scannen op de telefoon en ze naar de juiste administratie brengen,
zonder de boekhouding naar de telefoon te verplaatsen. Daarnaast werkt de app als
TOTP-authenticator.

| Functie | Gedrag |
|---|---|
| **Koppelen** | De computer toont een QR-code. De telefoon koppelt met een eenmalig token en een eigen sleutel in de Android Keystore. Er gaat geen wachtwoord over de lijn. De computer kan de telefoon intrekken. |
| **Bestemming** | De app kent de administraties van de koppeling. De gebruiker kiest een actieve administratie; elke scan toont de bestemming en vraagt om bevestiging. De computer weigert een scan voor een andere administratie. |
| **Scannen** | ML Kit Document Scanner (één pagina per scan, bijsnijden en belichting) en Text Recognition v2, lokaal op het toestel. Ook een bestaande foto uit de galerij is toegestaan. |
| **Inbox** | Een scan komt in de inbox van de computer, niet in het grootboek. De computer leest de bon opnieuw met Windows-OCR; de kern controleert de bedragen; de gebruiker boekt. Dezelfde bytes worden niet dubbel bewaard. |
| **Kerncijfers** | Het dashboard van de gekozen administratie: resultaat deze maand, aantal boekingen, proefbalans in balans, debet/credit en de peildatum. Geen boekingen, geen rapportopbouw. |
| **2FA** | TOTP (RFC 6238) voor andere diensten, en voor de **optionele TOTP-grendel van de desktop** (Instellingen › Beveiliging, migratie 024, F102). Aanzetten: de desktop toont één keer een QR-code, dezelfde sleutel als Base32 voor handmatige invoer en acht eenmalige herstelcodes; de grendel gaat pas aan na een geldige code. Het instelscherm legt in drie stappen uit dat elke TOTP-app werkt (de mobiele Boekhouder-app is niet verplicht), geeft per app (Google Authenticator, Microsoft Authenticator, Authy, Bitwarden, 1Password en KeePassXC) de route om een account of sleutel toe te voegen, en zegt dat de gebruiker de sleutel én de herstelcodes los van deze computer bewaart. De QR-code en de sleutel zijn hetzelfde geheim; de sleutel staat alleen tijdens de registratie op het scherm. Daarna vraagt de desktop bij elke start en na automatisch vergrendelen (§5.1, V262) een code (of een herstelcode) en weigert hij elk werkomgevingscommando, ook back-up terugzetten, tot die klopt. Elke code werkt één keer; na vijf onjuiste codes volgt een blokkade die verdubbelt van 30 seconden tot 15 minuten en een herstart overleeft. Aanzetten, uitzetten, nieuwe herstelcodes en een nieuwe telefoon registreren vragen S op *Instellingen — Gebruikers* in elke administratie (de eigenaar) en een geldige code; voor uitzetten, nieuwe herstelcodes en een nieuwe telefoon geldt ook een herstelcode (wie de telefoon kwijt is, raakt dan niet buitengesloten). Annuleren van het aanzetten wist het wachtende geheim; alles komt in het auditlog, het geheim en de codes nooit. Het geheim staat alleen in de versleutelde desktopdatabase en gaat niet mee in de volledige export; een back-up bevat de grendel wel, maar bij het terugzetten blijven de grendel (aan of uit), het geheim en de herstelcodes van deze computer gelden, en het resultaatscherm meldt het als de back-up afweek (TOTP-HANDELING-10; na een opstartfout zonder huidige database blijft de stand van de back-up). **Verse code per handeling** (besluit TOTP-HANDELING-1, kaart op dezelfde pagina): met de grendel aan kiest de eigenaar per handeling of ook een verse code nodig is als de app al ontgrendeld is. Altijd (niet uit te zetten): de grendel beheren, alle gegevens verwijderen en deze keuzes wijzigen. Standaard aan: back-up terugzetten, volledige export en archiveren, gebruikers/rollen/toegang, AI-clients (MCP), telefoon koppelen, cloudkoppeling, IBAN wijzigen, salaris openen, sleutels en e-mailverbinding. Standaard uit: perioden en boekjaar afsluiten, btw-aangifte vastleggen (dagelijks werk met een eigen bevestiging). Een geaccepteerde code geldt 15 minuten voor dezelfde handeling en gebruiker; vergrendelen laat haar vervallen. Wijzigen vraagt altijd een code en komt in het auditlog. De eigenaar kan het recht om deze keuzes te wijzigen aan andere gebruikers geven, na een waarschuwing en met een code (TOTP-HANDELING-8); zo'n gebruiker kan het niet doorgeven. De eerste telefoon koppelen vraagt nooit een code, want daarmee worden de codes juist gemaakt (TOTP-HANDELING-7). Een teruggezette back-up zet geen ingetrokken recht en geen zwakkere keuze terug: elk gegeven recht om de keuzes te wijzigen vervalt, en per handeling geldt de strengste keuze van de huidige installatie en de back-up; het resultaatscherm van het terugzetten meldt beide (TOTP-HANDELING-9). Sleutels staan versleuteld op de telefoon (AES-256-GCM met een Keystore-sleutel) en worden nooit verstuurd. Optioneel scherm/biometrische grendel. |
| **Privacy** | Geen cloud-OCR, geen analytics, geen advertenties, geen automatische systeem- of cloudback-up van appgegevens (`allowBackup=false`, `data_extraction_rules.xml`). Wel kan de gebruiker in *Instellingen › Lokale back-up* zelf een met wachtwoord versleuteld `.mbbackup`-bestand met 2FA-sleutels en lokale toestelvoorkeuren exporteren en importeren via de bestandskiezer van Android (SAF, Argon2id en AES-256-GCM; besluit MOB-BACKUP-1); de apparaatsleutels in de Android Keystore verlaten het toestel nooit (ADR-0016). De enige netwerkbestemming voor de boekhouding is de gekoppelde computer. |

**Niet in de app:** boekingen maken of wijzigen, grootboek, rapporten opbouwen, facturen
versturen, bankbestanden importeren, meerbladige PDF's als één document. De app is een metgezel,
geen derde volledige client.

**Beoogde uitbreiding:** het onderzoek van 20-10-2026 (concurrentie, wettelijk kader, telefoon en
tablet) en de onderdelen op prioriteit staan in §5.20. Meerbladige PDF's staan daar als P1-S2.

**Account en cloudopslag:** of de app een gebruikersaccount nodig heeft, wat dat betekent voor de
koppeling en welke rol cloudopslag speelt, staat in
[`docs/ONDERZOEK-ACCOUNT-EN-CLOUDOPSLAG.md`](docs/ONDERZOEK-ACCOUNT-EN-CLOUDOPSLAG.md). Dat document
is onderzoek en advies. Lokale profielen met een pincode zijn gebouwd (A2, 25-10-2026); Windows Hello
is alleen voor de lokale eigenaar. Een account, cloudopslag en de koppeling van een lokaal profiel aan
een account zijn nog niet gebouwd.

**Toestanden die de app kent:** niet gekoppeld, gekoppeld maar computer onbereikbaar, lege inbox,
scan gelukt, scan zonder tekst, dubbel ontvangen, verlopen koppelcode, ingetrokken apparaat,
biometrie niet beschikbaar, geen Play-services. Elke toestand zegt wat er aan de hand is en wat de
gebruiker kan doen.

**Responsive op telefoon en tablet (P1-R1, gebouwd 21-10-2026).** De app kiest drie breedtes:
compact (< 600 dp), medium (600–839 dp) en expanded (≥ 840 dp). Compact heeft een onderbalk met vijf
items; medium en expanded een navigatierail links. Op expanded staan lijst en detail naast elkaar:
bij Scannen de inbox links en de scan rechts, bij Codes de lijst links en de grote code rechts, bij
Hub het postvak links en het gesprek rechts. Het scanresultaat toont beeld en herkende velden
naast elkaar. De kerncijfers staan in 2, 3 of 4 kolommen. De vaste kolom van 460 px en
`maximum-scale=1` zijn vervallen; de Android-TV-declaratie is verwijderd (F328). Bewijs:
`apps/mobiel/screenshots/` en de test `apps/mobiel/src/Navigatie.test.tsx`.

### 5.19 Module: Hub (chatdienst)

> **Status:** beschreven na de bouw (19-10-2026); gedrag uit de code, nog niet tegen
> gebruikersbehoeften getoetst. Besluit van de operator: `docs/BESLUITEN.md` CHAT-1. Elke
> bewering hieronder verwijst naar het bestand waarin het gedrag staat; wat niet uit de code of een
> besluit blijkt, staat als **ONBEKEND** of als open punt. Dit is geen ontwerp vooraf: het product
> zoals het nu gebouwd is, niet zoals het zou moeten zijn (§0.2 van `CLAUDE.md`: de status van de
> dienst is *gebouwd en lokaal geverifieerd*, niet in productie).

**Doel:** leden van de Hub kunnen elkaar privéberichten sturen en deelnemen aan geplande
discussieruimtes, binnen dezelfde Nederlandstalige app (`apps/web/src/gemeenschap/`,
`apps/mobiel/src/Gemeenschap.tsx`). De dienst is een aparte Laravel-applicatie (`server/chat`:
Laravel 12, Sanctum, Reverb, web push; `server/chat/README.md`) met een gedeelde API-client
(`packages/chat-client`).

**Afbakening ten opzichte van de boekhouding.** De chat is geen boekhoudfunctie en valt buiten
de local-first-belofte (§1.3 P3): zonder de chatserver werkt alleen de chat niet, de boekhouding
blijft werken. In de code is geen aanroep van boekhoudgegevens gevonden in `server/chat`,
`packages/chat-client` en de schermen (zoekopdracht op factuur, grootboek, btw, administratie,
boeking en Tauri-`invoke`: alleen een navigatielink naar de instellingen,
`apps/web/src/gemeenschap/ChatShell.tsx`). De chat heeft eigen accounts en een eigen database
(`server/chat/database/migrations/`) en stuurt geen bedrijfsgegevens naar of uit de boekhouding. Dat
sluit aan op §0.4 ("Gegevens naar de backend"), maar is geen afgedwongen eigenschap: er is geen test
die het bewijst (zie open punten).

#### 5.19.1 Accounts en toegang

| Functie | Gedrag | Bron |
|---|---|---|
| **Registreren en aanmelden** | Gebruikersnaam (3-30 tekens, letters, cijfers, `_`), e-mailadres en wachtwoord (minstens 12 tekens bij registratie, met bevestiging). Er is geen leeftijdscontrole bij registratie. Gereserveerde namen zoals `admin`, `beheer`, `support` zijn niet beschikbaar. Aanmelden geeft een Sanctum-token; afmelden verwijdert het huidige token. De browser bewaart het token in `localStorage` (daar is geen sleutelkluis); de desktop bewaart het in Referentiebeheer van Windows en wist het bij afmelden (F510); de Android-metgezel volgt F325. Registratie en aanmelden zijn beperkt tot 10 pogingen per minuut. | `server/chat/app/Http/Controllers/Api/AuthController.php`, `server/chat/config/chat.php` (`reserved_usernames`), `server/chat/routes/api.php` |
| **E-mailbevestiging** | Registratie stuurt een bevestigingsmail met een ondertekende link; opnieuw sturen kan. Zonder bevestigd e-mailadres kan een lid niet schrijven. | `AuthController.php`, `server/chat/app/Services/Chat/EligibilityService.php` |
| **Wachttijd voor nieuwe accounts** | Een account mag pas schrijven na `min_account_age_hours` (standaard 24 uur); ook de ontvanger van een nieuw gesprek moet zo oud zijn, tenzij er een bevoorrechte relatie bestaat. | `EligibilityService.php`, `DirectMessageService.php` (`start`), `config/chat.php` |
| **Weergave van leden** | Een verwijderd of geanonimiseerd lid verschijnt als "voormalig lid" zonder gebruikersnaam. | `server/chat/app/Services/Chat/ChatPresenter.php` (`userSummary`) |
| **Eigen gegevens exporteren** | Een lid kan de eigen verzonden berichten, leesmarkeringen, reacties en blokkades als JSON ophalen. | `AccountController.php`, `AccountErasureService.php` (`export`) |
| **Account verwijderen** | Na bevestiging met het wachtwoord en, als tweestapsverificatie is ingericht, een verse code uit de authenticator-app worden de tokens en het account verwijderd en wordt het account geanonimiseerd (`Voormalig lid`); een auditregel `account.erased` blijft. De eigen berichten in privégesprekken én in discussieruimtes worden gewist (tekst, reacties, previews, bewerkingen); gebruikersnamen in systeemregels worden geschrapt. Berichten van anderen, afrekeningen, transcripten en het auditlog blijven volgens de bewaartermijn. Dit kan in de mobiele app (onder **Account**) en op de publieke pagina `/account/verwijderen` van de chatdienst. | `AccountController.php`, `AccountDeletionController.php`, `AccountErasureService.php`, `resources/views/account/verwijderen.blade.php` |
| **Wachtwoord vergeten** | Werkt via `POST /api/v1/auth/password/forgot`: het antwoord is altijd hetzelfde en bij een actief account volgt een Nederlandse e-mail met een herstellink naar de webclient. Het token is 60 minuten geldig en werkt één keer; `POST /api/v1/auth/password/reset` wijzigt het wachtwoord en trekt alle Sanctum-tokens in. De mobiele app vraagt de link aan en opent het herstel in de browser. | `PasswordResetController.php`, `ResetWachtwoord.php`, `WachtwoordHerstellen.tsx`, `Gemeenschap.tsx`, `server/chat/README.md` |

#### 5.19.2 Privéberichten

| Functie | Gedrag | Bron |
|---|---|---|
| **Gesprek starten** | Tussen twee leden, op gebruikersnaam. Niet met jezelf, niet met een geblokkeerd of niet-bereikbaar lid, niet met een lid zonder bevestigd e-mailadres. Een nieuw gesprek is een **verzoek** (`pending`); bij een bevoorrechte relatie is het meteen geaccepteerd. | `DirectMessageService.php` (`start`), `server/chat/app/Models/PrivilegedRelationship.php` |
| **Verzoek accepteren of weigeren** | De ontvanger accepteert of weigert. De afzender mag in een open verzoek maar één bericht sturen; een weigering sluit het gesprek. Antwoordt de ontvanger, dan wordt het gesprek automatisch geaccepteerd. | `DirectMessageService.php` (`accept`, `decline`, `send`) |
| **Berichten** | Maximaal 2000 tekens (instelbaar), antwoord op een eerder bericht, zes emoji-reacties (👍 ❤️ 😂 😮 😢 🙏), zoeken binnen een gesprek (2–100 tekens), lees- en gedempt-markering, ongelezen-teller, hartslag voor het bijwerken. | `config/chat.php`, `DirectMessageService.php`, `DirectConversationController.php`, `DirectMessageController.php` |
| **Bewerken en verwijderen** | Alleen de auteur; bewerken binnen 15 minuten (instelbaar) met bewaarde bewerkingsgeschiedenis; verwijderen is een zachte verwijdering. | `DirectMessageService.php` (`edit`, `delete`), `server/chat/app/Models/MessageEdit.php` |
| **Blokkeren** | Een lid kan een ander blokkeren en deblokkeren (`/dm/blocks`); blokkeren verwijdert volg-relaties en voorkomt nieuwe berichten. | `DirectBlockController.php`, `DirectMessageService.php` (`block`) |
| **Dempen** | Per gesprek; een gedempt gesprek geeft geen melding en geen push. | `DirectMessageService.php` (`mute`, `notifyRecipient`) |
| **Automatische controle** | Elk bericht gaat vóór bezorging langs een regelgebaseerde scanner (geen AI): geweigerd bij phishing (om inloggegevens of codes vragen), betaalverzoeken (nieuw IBAN, cadeaubon, crypto), verwijzing naar een andere app, domeinen op de weigerlijst of die lijken op beschermde domeinen (banken, Belastingdienst, DigiD), te veel nieuwe gesprekken in korte tijd (fan-out) of urgentie in combinatie met een verdacht signaal. **Vastgehouden** (zie §5.19.4) bij linkverkorters, losse domeinnamen, een link van een nieuw account zonder geaccepteerd gesprek, hetzelfde bericht naar meerdere gesprekken, of een apparaat dat als risicovol is gemarkeerd. Bij een onverwachte fout in de scanner wordt het bericht geweigerd (fail-closed). Een geweigerd bericht toont de signaalcodes, nooit een verwijzing naar andermans tekst. | `server/chat/app/Services/Chat/SafetyScanner.php`, `config/chat.php`, `server/chat/tests/Feature/SafetyScannerTest.php` |
| **Linkpreview** | De eerste URL in een bericht wordt op de achtergrond opgehaald (titel en omschrijving) door een SSRF-veilige client: DNS-resolutie met IP-vastzetting, privé- en gereserveerde adressen geweigerd, hoogstens drie omleidingen, 5 seconden, 512 kB. Een mislukte preview krijgt de status `failed`; het bericht blijft gewoon staan. Alleen een `http`- of `https`-adres zonder gebruikersnaam of wachtwoord wordt een klikbare link; de browser opent die in een nieuw tabblad, de desktop via een eigen commando in de standaardbrowser (F511). | `server/chat/app/Services/Chat/LinkPreviewService.php`, `SafeHttpClient.php`, `server/chat/app/Jobs/FetchLinkPreview.php`, `apps/web/src/gemeenschap/Linkvoorbeeld.tsx`, `apps/desktop/src-tauri/src/gemeenschap.rs` |
| **Versleuteling** | De inhoud van een privébericht staat met Laravel `encrypted` versleuteld in de database; de API geeft een verwijderd of verborgen bericht nooit met tekst terug aan een niet-beheerder. | `server/chat/README.md` ("Beveiliging en privacy"), `ChatPresenter.php` |

#### 5.19.3 Discussieruimtes

De ruimtes zijn **geplande** sessies: een beheerder maakt ze aan met een geplande opening en
optioneel een sluitingstijd. (De README noemt ze "geplande discussieruimtes"; de code bevat de
volledige levenscyclus en de moderatie, `server/chat/app/Services/Chat/RoomService.php`.)

| Onderdeel | Gedrag | Bron |
|---|---|---|
| **Levenscyclus** | Status `scheduled` → `live` → `closed`, of `cancelled`. Een minuutlijkse taak (`chat:tick`) opent en sluit ruimtes op tijd; ook bij het openen van een ruimte wordt de status bijgewerkt. Deelnemen of schrijven kan alleen als de ruimte `live` is; een gesloten ruimte is alleen leesbaar als het transcript openbaar is. | `server/chat/app/Services/Chat/RoomLifecycleService.php`, `server/chat/routes/console.php`, `RoomAccessService.php` |
| **Toegang** | Een ruimte kan bij een categorie horen: openbaar, of alleen voor de leden van die categorie; een categorie en een ruimte kunnen een minimale accountleeftijd vragen en een ruimte een maximum aantal deelnemers (standaardgrens 10.000). | `RoomAccessService.php`, `server/chat/app/Models/Category.php`, `config/chat.php` |
| **Schrijven** | Elke deelnemer die mag schrijven (zie §5.19.1) kan een bericht plaatsen, een reactie geven, antwoorden, of anderen vermelden (hoogstens 10 vermeldingen per regel). Een ruimte kan **vergrendeld** zijn, **alleen aankondigingen** toestaan of een **vertraagde modus** (seconden tussen berichten, maximaal 3600) hebben. | `RoomService.php` (`postingState`, `post`), `RoomMessageController.php` |
| **Rollen** | `member`, `moderator`, `host` (gastheer) en `staff` (beheerder), met een rang; wie een gelijke of hogere rang heeft kan niet worden aangepakt, en alleen gastheer of beheerder mag degraderen. | `server/chat/app/Models/RoomParticipant.php`, `RoomService.php` (`moderate`, `rankOf`) |
| **Moderatie** | Moderator en hoger: dempen, verwijderen uit de ruimte (kick), verbannen, opheffen, stem geven of afnemen, bevorderen of degraderen; duur 10 minuten, 1 uur, 1 dag of tot het einde van de ruimte; reden maximaal 500 tekens; ruimte vergrendelen, sluiten of annuleren; hoogstens drie vastgezette berichten; berichten doorsturen naar een ruimte met hetzelfde of kleiner publiek. Elke handeling krijgt een systeembericht en een auditregel, en een verbannen lid wordt uit de realtimeverbinding gezet. | `RoomModerationController.php`, `RoomService.php`, `server/chat/app/Jobs/TerminateRoomAccess.php`, `RealtimeTerminator.php` |
| **Aanwezigheid** | Wie er in een ruimte is, wordt via een presencekanaal getoond; zonder realtimeverbinding werkt een hartslag met inhalen. | `server/chat/routes/channels.php`, `RoomController.php` (`heartbeat`, `presence`) |
| **Zoeken** | Binnen een ruimte, 2–100 tekens. | `RoomService.php` (`search`) |

#### 5.19.4 Meldingen en moderatie

| Onderdeel | Gedrag | Bron |
|---|---|---|
| **Een bericht melden** | Elk lid kan een privébericht of ruimtebericht melden met een reden (`spam`, `abuse`, `off_topic`, `illegal`, `other`) en een toelichting tot 2000 tekens. | `config/chat.php` (`report_reasons`), `DirectMessageService.php` (`report`), `RoomService.php` (`report`) |
| **Automatisch vastgehouden bericht** | Een bericht dat de scanner vasthoudt, wordt niet bezorgd maar komt als *systeemmelding* in de wachtrij van de beheerders. Afwijzen van de melding geeft het bericht alsnog vrij; handhaven houdt het vast. | `DirectMessageService.php` (`send`), `server/chat/app/Services/Chat/ReportService.php` (`dismiss`, `uphold`) |
| **Beperkte inzage** | Een beheerder heeft geen algemene inzage in privégesprekken. Per melding ziet hij alleen het gemelde bericht en de vijf berichten daarvoor (nul bij een systeemmelding); elke inzage wordt vastgelegd in `staff_access_logs` en in het auditlog, en kan niet meer na afhandeling van de melding. | `ReportService.php` (`stretchRead`), `server/chat/app/Models/StaffAccessLog.php` |
| **Verbergen** | Een beheerder kan een privébericht of ruimtebericht verbergen en weer zichtbaar maken, los van een melding. | `AdminReportController.php`, `ReportService.php` (`hideMessage`, `unhideMessage`) |
| **Automatische signalen in ruimtes** | De dienst legt een vlag vast (`room_flags`) bij een uitbarsting van berichten (standaard 5 regels in 10 minuten), een herhaald identiek bericht, een als risicovol gemarkeerd apparaat of een apparaat met meer dan één account. Beheerders lossen een vlag op. | `RoomService.php` (`evaluateAutomatedFlags`), `AdminRoomController.php` (`resolveFlag`), `server/chat/app/Http/Middleware/TrackDevice.php` |
| **Apparaatvingerafdruk** | Sinds 04-11-2026 (VINGERAFDRUK-2/-3) met het privépakket `jw-1980/device-id`. Vóór registreren en inloggen vraagt de web- en mobiele client een eenmalige nonce (`POST /api/v1/device/challenge`, 2 minuten geldig), meet de browserverzamelaar van het pakket het apparaat en stuurt de kenmerken met die nonce in (`POST /api/v1/device/claims`); de nonce gaat als `device_nonce` mee. De server berekent een gesleutelde apparaatsleutel en een oordeel (band, score, regelcodes) en bewaart alleen die, met een netwerksleutel onder een dagelijks wisselend geheim, 30 dagen (ongebruikt: 10 minuten); nooit een IP-adres of de kenmerken zelf. De AVG-export bevat ze. Vier eigen standen, elk `uit` (standaard), `meten` (alleen vastleggen) of `afdwingen`: **registreren** (band `block`, een vierde account per apparaat binnen 30 dagen of meer dan 10 nieuwe apparaatsleutels per netwerk per dag wordt geweigerd met een neutrale melding; zonder apparaatsleutel alleen een ruime emmer per netwerk per dag, nooit kleiner dan de limiet per apparaat, zodat een gedeeld adres niet wordt buitengesloten), **inloggen** (band `block` geeft dezelfde fout als een verkeerd wachtwoord; extra limiet per apparaat), **apparatenlijst** (in `afdwingen` telt alleen de sleutel die de server bij het inloggen aan het token bond; de kop `X-Device-Fingerprint` wordt dan genegeerd, in `uit` en `meten` werkt hij als voorheen) en **assistent** (leden op één apparaat delen het gratis maandtegoed van de sleutel van de dienst; een eigen sleutel telt niet mee). Een mislukte of trage meting (hoogstens 4 seconden) blokkeert registreren en inloggen nooit. `afdwingen` zonder eigen geheim van minstens 32 tekens geldt als `meten`. Een productiebuild zonder het pakket faalt. Alles staat uit tot de DPIA en de juridische toets. Een beheerder kan een apparaat als risicovol markeren. Runtime in een echte browser, WebView2 en de Android-WebView: **niet uitgevoerd** | `server/chat/app/Services/Device/`, `DeviceController.php`, `TrackDevice.php`, `AdminDeviceController.php`, `packages/chat-client/src/apparaat.ts` |
| **Bewaring van moderatiegegevens** | Moderatie-acties staan in `moderation_audit_logs`. Hoe lang het auditlog en de meldingen worden bewaard, is **ONBEKEND** (niet in code of besluit vastgelegd; `AccountErasureService.php` verwijdert meldingen over berichten van een verwijderd lid). | `server/chat/app/Services/Chat/AuditService.php` |

#### 5.19.5 Beheer

Alleen voor accounts met `is_staff`; de API weigert anderen met `staff_only`
(`server/chat/app/Http/Middleware/EnsureStaff.php`). Het beheerscherm (`/gemeenschap/beheer`,
alleen zichtbaar voor beheerders) heeft zes tabbladen: **Meldingen**, **Ruimtes**,
**Categorieën**, **Signalen**, **Assistent** (§5.19.11) en **Instellingen**
(`apps/web/src/gemeenschap/AdminPage.tsx`). Daarnaast zijn er server-gerenderde Blade-beheerschermen
op `/beheer` met dezelfde rollen, rechten en TOTP-eis (`BladeAdminController.php`,
`resources/views/beheer/`); de API blijft de bron.

| Onderdeel | Gedrag | Bron |
|---|---|---|
| **Ruimtes** | Aanmaken (titel, onderwerp, gastheer, categorie, geplande opening, sluiting, maximum, minimale accountleeftijd, vergrendeld, vertraagde modus, alleen aankondigingen, transcript openbaar), wijzigen, annuleren, verwijderen en herstellen. | `AdminRoomController.php`, `server/chat/app/Services/Chat/AdminRoomService.php` |
| **Categorieën en leden** | Categorieën aanmaken en wijzigen, leden toevoegen en verwijderen. | `AdminCategoryController.php` |
| **Bevoorrechte relaties** | Twee leden koppelen zodat een gesprek zonder verzoekstap en zonder wachttijd van de ontvanger kan starten. | `AdminRelationshipController.php` |
| **Instellingen** | Alle numerieke grenzen (lengtes, tijden, limieten, snelheidsgrenzen) staan met standaardwaarden in `server/chat/config/chat.php` en zijn via `PUT /api/v1/admin/settings` of het scherm aan te passen; elke wijziging komt in het auditlog. | `AdminSettingController.php`, `server/chat/app/Services/Chat/SettingService.php` |
| **Rechten en extra beveiliging** | Beheer loopt via rollen en rechten (`spatie/laravel-permission`, rol `beheerder`, Gates per `/admin`-route) met verplichte TOTP en een verse bevestiging per token (8 uur). Web push gaat alleen naar een allowlist van pushdiensten (https, poort 443, openbaar IP). Bij accountverwijdering wordt het account een anonieme tombe: gesprekken, berichten van de ander, meldingen en het inzagelog blijven bestaan; eigen berichten worden gewist. Instellingen hebben per sleutel een minimum en maximum (ontwerpkeuze, geen wettelijke eis). Herstel en review: `VOORTGANG.md` F230–F249. | `server/chat/app/Support/Beheer.php`, `server/chat/README.md`, `CLAUDE.md` §0.8, `docs/BESLUITEN.md` CHAT-1 |

#### 5.19.6 Bewaartermijnen

| Gegeven | Termijn | Bron |
|---|---|---|
| **Privéberichten** | 365 dagen (instelbaar via `dm_retention_days`). Een dagelijkse taak (`chat:prune`, 03:15) verwijdert berichten en bijbehorende reacties, previews en bewerkingen definitief, **behalve** berichten met een openstaande melding; een gesprek zonder berichten wordt daarna verwijderd. | `server/chat/app/Services/Chat/RetentionService.php`, `server/chat/app/Console/Commands/PruneDirectMessages.php`, `server/chat/routes/console.php` |
| **Ruimteberichten** | Geen verwijdertaak gevonden: **ONBEKEND** welke termijn bedoeld is. | `RetentionService.php` (alleen privéberichten) |
| **Auditlog, meldingen, inzagelog** | **ONBEKEND** (zie §5.19.4). | — |
| **Bewaarplicht boekhouding** | Niet van toepassing: de chat bevat geen boekhoudgegevens (art. 52 AWR raakt de chat niet; juridische bevestiging is **ONBEKEND**). | §5.19 (afbakening) |

#### 5.19.7 Meldingen aan leden, web push en realtime

| Onderdeel | Gedrag | Bron |
|---|---|---|
| **Inbox met meldingen** | Een nieuw privébericht en een vermelding in een ruimte maken een databasemelding aan (vaste tekst, geen berichtinhoud); lezen en alles lezen via `/notifications`. | `server/chat/app/Notifications/NewDirectMessage.php`, `RoomMentionNotification.php`, `NotificationController.php` |
| **Web push** | Een browser of PWA schrijft zich in via een service worker (`apps/web/public/chat-sw.js`); de push bevat een vaste titel, korte vaste tekst en een link, nooit berichtinhoud. Zonder VAPID-sleutels (`php artisan chat:vapid`) wordt niets verstuurd en logt de dienst een waarschuwing; een verlopen inschrijving (404 of 410) wordt verwijderd. | `server/chat/app/Services/Chat/PushNotifier.php`, `PushSubscriptionController.php`, `ChatShell.tsx` |
| **Native push (Tauri, Android)** | De **serverkant** van FCM HTTP v1 bestaat (`/push/native`, `FcmNotifier`, het blok `chat.fcm`), maar **geen client registreert een token**: native chatpush is niet aangesloten en sinds 24-11-2026 geen harde eis (CHATPUSH-1, `docs/BESLUITEN.md`). De desktop heeft geen native pushdienst en gebruikt de meldingen in de app; web push blijft werken. | `FcmNotifier.php`, `NativePushController.php`, `packages/chat-client/src/api.ts`, `docs/BESLUITEN.md` (CHATPUSH-1) |
| **Realtime** | Reverb (Pusher-protocol): nieuwe berichten, wijzigingen, ruimtestatus en aanwezigheid via privé- en presencekanalen met autorisatie per deelnemer; de client ontdubbelt berichten en haalt na een verbroken verbinding precies één keer achterstand in. Bij een niet-beschikbare verbinding toont de client de status ("verbinding maken", "opnieuw verbinden", "niet beschikbaar"). | `server/chat/routes/channels.php`, `packages/chat-client/src/realtime.ts`, `apps/mobiel/src/Gemeenschap.tsx` |

#### 5.19.8 Schermen

Web en desktop (`apps/web/src/gemeenschap/`, route `gemeenschap/…` in `apps/web/src/app/App.tsx`,
menu-item "Hub" in `apps/web/src/app/Frame.tsx`; zonder `VITE_CHAT_API_URL` verdwijnen het menu-item en de knop "Vraag de assistent" en toont de route de melding uit `GeenChatdienst.tsx`, besluit D-F985): aanmelden en registreren
(`ChatAuth.tsx`), **Privéberichten** met postvak en verzoeken (`InboxPage.tsx`, `ThreadPage.tsx`),
**Discussieruimtes** met overzicht en ruimte (`RoomsPage.tsx`, `RoomPage.tsx`), **Assistent** met
instellingen (`AssistentPage.tsx`, `AssistentInstellingen.tsx`; §5.19.11), **Geblokkeerd**
(`BlockedPage.tsx`) en **Beheer** (`AdminPage.tsx`). Alle gebruikerstekst staat in
`apps/web/src/gemeenschap/teksten.ts` (Nederlands). De mobiele app heeft postvak, verzoeken, gesprek
met melden (privébericht en ruimtebericht), blokkeren en deblokkeren met een geblokkeerdenlijst onder
**Account**, ruimtes met zoeken, de volledige reden van een beperking en — voor een moderator — een
moderatorpaneel (stilzetten, verwijderen, verbannen, moderator maken, spreekrecht, ruimte stilzetten of
sluiten). Onder **Account** staan verder het verwijderen van het eigen account met wachtwoord (en een verse
TOTP-code als die is ingericht), de uitleg uit `/meta` en de link naar de publieke verwijderpagina op de
website. Onder **Account** staat ook **Mijn gegevens bewaren**: de app haalt de accountexport op en schrijft
die als JSON naar een bestand dat de gebruiker via de Android-documentkiezer kiest. Beheerders hebben in de
mobiele Hub **Beheer** met dezelfde TOTP-poort als `/admin`: meldingen (inzien, afwijzen, handhaven,
verbergen), beoordelingen (verbergen en tonen), signalen, ruimtes (sluiten, stilzetten, terugzetten),
categorieën (aanmaken en leden beheren), assistent (aan/uit, model, sleutel en limieten), organisaties
(inzien, schorsen, herstellen en controles vastleggen), gids (koppelingen en verbergen/tonen) en
instellingen (`apps/mobiel/src/Gemeenschap.tsx`, `apps/mobiel/src/HubActies.tsx`,
`apps/mobiel/src/HubBeheer.tsx`).

Zonder aanmelding toont `ChatApp.tsx` het aanmeldscherm (`ChatAuth.tsx`). De chat heeft een eigen
account en sessie per Windows-gebruiker en -apparaat: het token staat in `localStorage` van de WebView
(`ChatContext.tsx`) en hangt niet aan een administratie of gegevensmap. Aanmelden is daarmee eenmalig per
computer, ongeacht welke administratie open is; afmelden wist het token. De lege-, laad- en
foutteksten per scherm en de toestand bij een onbereikbare chatserver zijn **niet** nagelopen en
zijn niet in `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` beschreven: **ONBEKEND**.

#### 5.19.9 Openbare uitleg aan de gebruiker

De API levert vier vaste uitleg-teksten mee (privacy, controle, meldingen en bewaring) via
`GET /api/v1/meta`; de bewaartekst noemt 365 dagen als vaste tekst, niet als de ingestelde waarde
(`server/chat/app/Http/Controllers/Api/MetaController.php`). Een **privacyverklaring** of
verwerkingsregister voor de chat bestaat **niet** in deze repository (§3.7 verlangt dat voor het
product): **ONBEKEND/open**.

#### 5.19.10 Wat niet bestaat of open is

| # | Punt | Status |
|---|---|---|
| G1 | Privacyverklaring en verwerkingsregister voor de chat; verwerkersrelatie als de dienst op de hosting draait; leeftijds- of toestemmingsregels | **RESOLVED voor de tekst; geen leeftijdscontrole** (CHAT-5 en CHAT-7): `docs/archief/PRIVACY-GEMEENSCHAP.md`, `docs/archief/VERWERKINGSREGISTER-GEMEENSCHAP.md` en `#/gemeenschap/privacy`. Registratie vraagt geen leeftijd en slaat geen geboortedatum op (opdracht operator 24-10-2026). De beheerder vult zijn eigen identiteit, regio en verwerkersovereenkomsten in; die zijn niet verzonnen |
| G2 | Bewaartermijnen voor ruimteberichten, auditlog, meldingen en inzagelog | **RESOLVED** (CHAT-4, 21-10-2026): instelbaar in Beheer › Instellingen; standaard 365 dagen voor ruimteberichten, meldingen, afgehandelde meldingen en inzagelog, 3650 dagen voor het moderatie-auditlog. Een openstaande melding blokkeert verwijdering. Geen wettelijke termijn; de beheerder kan de waarden aanpassen |
| G3 | Is de chat inzetbaar in de Tauri-desktopclient? De CSP van de desktopclient staat alleen `connect-src 'self' ipc: http://ipc.localhost` toe (`apps/desktop/src-tauri/tauri.conf.json`), terwijl de chatclient standaard `http://127.0.0.1:8020` en een WebSocket aanroept (`apps/web/src/gemeenschap/ChatContext.tsx`). De desktopverificatie in `VOORTGANG.md` §4.12 betreft alleen het bouwen van de exe | **RESOLVED** (CHAT-2, 20-10-2026; runtime P-16, 20-10-2026): ja. De CSP staat het chat- en realtime-adres toe (`apps/desktop/scripts/csp.mjs`); web push staat niet in de desktop. In de echte WebView2 gecontroleerd met `apps/web/scripts/verifieer-chat.mjs`: aanmelden, postvak en een bericht versturen werken; een releasebuild met `VITE_CHAT_API_URL` is niet getest |
| G4 | Productiehosting, TLS en Reverb-schaalbaarheid; installatie op de webhosting; welke e-mailverzender | **GEDEELTELIJK RESOLVED** (21-10-2026): `server/chat/deploy/` bevat Docker Compose met Caddy/TLS, MySQL 8.4, Redis, Reverb met Redis-scaling, queue en scheduler; `docker compose config` is geslaagd. De Docker-daemon was in de meetomgeving niet bereikbaar, dus het image is niet gebouwd; niet op een publieke host met DNS/TLS uitgevoerd. Hosting, certificaat en e-mailverzender moeten nog worden ingevuld |
| G5 | Wachtwoordreset | **RESOLVED** (21-10-2026): aanvraag, Nederlandse e-mail, 60 minuten geldig token, eenmalig gebruik en intrekking van alle tokens; web- en mobiele ingang. Zie §5.19.1 |
| G6 | Rechtenmatrix: de chat staat niet in `docs/RECHTEN-MATRIX.md` en kent een eigen eenvoudig model (lid, gastheer, moderator, beheerder). Hoe dat zich verhoudt tot de rollen van de boekhouding is **ONBEKEND** | **RESOLVED als afbakening** (CHAT-3, 21-10-2026): de chat heeft een eigen account en eigen RBAC (`beheerder`); die rollen zijn niet de boekhoudrollen en geven geen recht op de administratie. De chat staat daarom bewust niet in `docs/RECHTEN-MATRIX.md`; de moderatie wordt door de chatbeheerder gedaan |
| G7 | Geen bewijs dat de chat geen boekhoudgegevens verwerkt buiten de zoekopdracht in de code; geen test die dat afdwingt | **RESOLVED als afbakening** (22-10-2026): de chat-API neemt alleen berichtvelden aan; onbekende velden als `bedrag`, `grootboek` en `btw_aangifte` worden genegeerd (`DirectMessageFlowTest::test_accounting_fields_on_a_chat_message_are_ignored`). De assistentcontext accepteert alleen de vaste allowlist (`AssistantTest::test_context_accepts_only_known_fields`). De chat gebruikt een eigen database en heeft geen koppeling met de boekhouddatabase |
| G8 | Of de chat bij het product hoort als standaardfunctie of als aparte, optionele dienst (zichtbaar menu-item voor iedereen, zie `Frame.tsx`), en wie de moderatie bemant | **RESOLVED** (CHAT-3, 21-10-2026): de chat blijft een standaardfunctie van web, desktop en mobiel; moderatie gebeurt door de rol `beheerder`, niet door de boekhoudrollen |
| G9 | Toetsing tegen gebruikersbehoeften en toegankelijkheid (`docs/TOEGANKELIJKHEID.md`) | niet uitgevoerd |
| G10 | Testbewijs: 188 PHPUnit-tests op SQLite en MySQL 8.4.11 (1.604/1.599 assertions), 860 frontendtests, 161 geslaagde en 4 mislukte Playwright-tests (de vier buiten de chat) en een echte Reverb-verbinding; zie `VOORTGANG.md` §4.12 | **GEVERIFIEERD** (24-10-2026) |

#### 5.19.11 Boekhoudassistent (besluit ASSIST-1, 20-10-2026)

> **Assistent in de app (25-11-2026, besluiten ASSIST-4 en ASSIST-5).** Naast de assistent in de Hub die deze paragraaf
> beschrijft, heeft de app een eigen pagina *Assistent*. Die praat rechtstreeks met de AI-aanbieder die de gebruiker
> heeft ingesteld (lokaal of via internet), zonder onze server en zonder Hub-account. Op een opdracht antwoordt hij met
> een voorstel in stappen in gewone taal; na *Uitvoeren* voert de app precies die stappen uit, met de rechten van de
> gebruiker. Hij boekt, verstuurt en verwijdert niets. Ontwerp en stand: `docs/AI-ASSISTENT-ACTIES-FO.md`.

> **Verwant (20-11-2026, `ONTWERP`):** een fiscale kennisbank met bronvermelding, `docs/KENNISBANK-FISCAAL-ONTWERP.md`
> (KENNIS-1 t/m KENNIS-8). De kennisbank draait op de server en is bruikbaar voor elke AI-aanbieder (KENNIS-5); een
> koppeling aan deze assistent is niet besloten.

> **Status:** gebouwd in `server/chat` en `apps/web/src/gemeenschap/` (21-10-2026); getest met
> PHPUnit en Vitest, **niet** met een echte Anthropic-sleutel (geen live-aanroep in deze omgeving).
> Niet in de mobiele app.

**Doel:** in Hub kan een lid een AI-assistent vragen stellen over Nederlandse boekhouding,
btw, belastingen en het gebruik van Boekhouder. De assistent weet op welk scherm het lid werkte en
een paar kenmerken van de administratie, zodat het antwoord past. Hij beantwoordt alleen; hij boekt,
verstuurt en rekent niets voor de administratie (§0.6 I5–I7 van `CLAUDE.md`).

| Onderdeel | Gedrag | Bron |
|---|---|---|
| **Openen** | Menu-item **Assistent** in Hub (`#/gemeenschap/assistent`) en de knop **Vraag de assistent** in de bovenbalk van de app. Het lid moet aangemeld zijn bij Hub. | `ChatShell.tsx`, `app/Frame.tsx`, `ChatApp.tsx` |
| **Context** | De app legt bij elke schermwissel vast: het scherm (route en menulabel), de soort administratie, de rechtsvorm, het btw-aangiftetijdvak, of het een oefenadministratie is, en het programma (Windows-app of browser). De server voegt de datum toe. **Geen** naam, KvK-nummer, bedragen, relaties of boekingen. De context staat in `sessionStorage` en verdwijnt met het venster. | `assistentContext.ts`, `AssistantContext.php` |
| **Vóór verzenden zichtbaar** | Het rechterpaneel **Meegestuurde context** toont precies wat meegaat, met twee schakelaars: *Huidig scherm meesturen* en *Kenmerken van de administratie meesturen* (standaard aan). De server stuurt een uitgezette groep ook niet mee als de client hem wel stuurt. Op een scherm smaller dan `xl` (paneel verborgen) staat dezelfde opsomming boven het invoerveld. | `AssistentPage.tsx`, `AssistantContext::build` |
| **Toestemming** | Vóór de eerste vraag legt een melding uit dat vraag en context via de server van Hub naar Anthropic (Claude) gaan en hoe lang ze worden bewaard; zonder toestemming geen vraag (409 `consent_required`). Intrekken kan in de instellingen. | `Toestemming` in `AssistentPage.tsx`, `AssistantService::decide` |
| **Sleutel van de dienst** | De beheerder met het recht `beheer.assistent` (en verse TOTP) slaat in **Beheer › Assistent** een Anthropic-sleutel op, kiest het model (Opus 5.5, Sonnet 5.5 of Haiku 5.5; standaard Opus 5.5) en zet de assistent aan of uit. De sleutel staat versleuteld in de database; alleen de laatste vier tekens zijn zichtbaar; het auditlog vermeldt alleen *sleutel gewijzigd*. | `AdminAssistantController.php`, `AdminAssistent.tsx` |
| **Maandlimiet** | Met de sleutel van de dienst mag een lid **standaard 10 vragen per kalendermaand** stellen (Nederlandse tijd). De beheerder wijzigt de standaard (0–10.000) en zet per lid een afwijkende limiet of zet die terug; 0 betekent geen toegang tot de sleutel van de dienst. Een vraag reserveert eerst een plaats; mislukt de AI-dienst, dan telt de vraag niet. Gesprek wissen zet de teller niet terug. Daarnaast hoogstens 6 vragen per minuut (instelbaar). | `AssistantQuota.php`, `config/chat.php` |
| **Eigen sleutel (BYOK)** | In **Instellingen van de assistent** slaat een lid een eigen Anthropic-sleutel op en kiest het model. Met de eigen sleutel geldt geen maandlimiet; de kosten komen op het eigen account. De sleutel wordt versleuteld bewaard en nooit meer getoond (alleen de laatste vier tekens); verwijderen kan altijd. Een lid kan de eigen sleutel ook tijdelijk uitzetten. | `AssistantController.php`, `AssistentInstellingen.tsx` |
| **Gesprek** | Vraag en antwoord worden versleuteld bewaard; de laatste 10 berichten gaan mee als gespreksgeschiedenis. Onder elk antwoord staat: *Algemene informatie, geen persoonlijk fiscaal advies.* Een weigering of een afgebroken antwoord krijgt een Nederlandse melding. | `AssistantService.php`, `AssistentPage.tsx` |
| **Fouten** | Geweigerde sleutel, te druk, ongeldig verzoek of niet bereikbaar geven elk een eigen Nederlandse melding; de vraag blijft in het invoerveld staan. | `AssistantService::providerRefusal` |
| **Bewaren en wissen** | Gesprekken met de assistent: standaard 365 dagen (`assistant_retention_days`), daarna verwijdert `chat:prune` ze. De export van het account bevat gesprek, instellingen en gebruik (zonder sleutel); accountverwijdering wist alles van de assistent. | `RetentionService.php`, `AccountErasureService.php` |
| **Prompt** | `ai/prompts/85-boekhoudassistent.md`, letterlijk gelijk aan `server/chat/resources/assistent/systeemprompt.txt`; evalset `ai/evals/85-boekhoudassistent.jsonl`. | — |

**Afwijking van de afbakening hierboven.** Met de assistent gaat er wél een kleine set kenmerken
van de administratie (rechtsvorm, btw-tijdvak, soort, oefenadministratie) en de vraag van het lid
naar de chatserver en Anthropic, alleen na toestemming en alleen voor de groepen die het lid deelt
(besluit ASSIST-1). Boekhoudcijfers gaan niet mee.

**Acties (besluit ASSIST-2, 23-10-2026).** Met een werkende AI-aanbieder kan de assistent een *voorstel*
doen dat lijkt op wat een gebruiker zelf doet. De assistent voert nooit zelf iets uit; het lid
bevestigt en de Windows-app voert uit met de rechten van het lid.

| Onderdeel | Gedrag | Bron |
|---|---|---|
| **Lijst van acties** | Alleen `open_scherm` (een van 15 vaste overzichts- en invoerschermen) en `maak_relatie` (naam, soort, e-mail, plaats, KvK-nummer, klant en/of leverancier; alleen wat het lid zelf noemde). Boeken, verzenden, verwijderen, afsluiten, aangifte, back-up, sleutels, beveiliging en rechten zitten er bewust niet in. | `AssistantActions.php`, `assistentActies.ts` |
| **Vier sloten** | Acties werken alleen als de beheerder ze aanzet (*Beheer › Assistent*, standaard uit, ook de noodschakelaar), het lid ze aanzet (*Instellingen van de assistent*, standaard uit), de client de Windows-app is met een open administratie en het verzoek erom vraagt. Is één slot dicht, dan krijgt het model geen hulpmiddelen. | `AssistantService::answerAndStore` |
| **Voorstel** | Onder het antwoord staat een kaart *Voorstel van de assistent* met precies de gegevens die worden gebruikt (uit een eigen controle, niet uit de tekst van het model) en de vraag *Wil je dat ik dit doe?* met de woorden *Ja* en *Nee* om aan te klikken; zonder Ja gebeurt er nooit iets. Een voorstel buiten de lijst, met extra of ongeldige velden of boven drie per antwoord wordt genegeerd. | `ActieKaart.tsx` |
| **Eenmalig** | Levensloop: voorgesteld → bevestigd → uitgevoerd of mislukt, of voorgesteld → geweigerd. Een voorstel verloopt na 10 minuten. De app bevestigt eerst bij de server en voert daarna uit; herladen of dubbelklikken voert nooit twee keer uit. Is de uitkomst niet gemeld, dan staat er *Bevestigd, maar de uitkomst is niet bekend* en komt er geen tweede uitvoering. | `AssistantService::decideAction` |
| **Rechten en log** | De uitvoering loopt via dezelfde DataPort-methode als het scherm: zonder schrijfrecht op relaties faalt het voorstel met een Nederlandse melding en staat de uitkomst als *mislukt*. De rekenkern logt de handeling zoals bij het gewone scherm. | `boekhoud-app` `maak_relatie` |
| **Privacy** | De assistent leest geen gegevens uit de administratie; er gaat niets extra naar Anthropic. De argumenten van een voorstel staan versleuteld en gaan weg met het gesprek. | `assistant_actions` |
| **Werkvoorraaditem openen (CHAT-ACTIE-2, 25-11-2026)** | De app stuurt bij elke vraag de open items van de AI-werkvoorraad van de actieve administratie mee als groep *Open werk* in de vaste contextlijst: alleen id, sectie en een kort label zonder cijfers (bijv. "Banktransactie KPN, oktober"; maand als woord, geen bedrag, IBAN, datum in cijfers of omschrijving), hoogstens 20. Alleen na toestemming en als het lid *administratie delen* aan heeft; het lid ziet de regel *Open werk* vóór verzenden. `open_werkvoorraaditem` mag dan naast `sectie` een `item` noemen; de server aanvaardt alleen een id uit de context van dezelfde vraag met de sectie van dat item, anders wordt het voorstel genegeerd. De app controleert opnieuw tegen de items die nu open staan, toont het label op de voorstelkaart en opent na *Ja* de werkvoorraad met de focus op precies dat item (staat het er niet meer, dan op de sectie). Items komen uit drie secties: bankvoorstellen (klaar, hulp nodig, concepten; label "Banktransactie <tegenpartij>, <maand>"), foutcorrecties A126 (open voorstellen; label "Fout <soort fout>", zonder tegenpartij of maand omdat het voorstel die niet kent) en concept-inkoopfacturen A130 (klaar en hulp nodig; label "Inkoopfactuur <leverancier>, <maand van de factuurdatum>"). De kaarten *Foutcorrecties* en *Concept-inkoopfacturen* zetten zelf de focus op de rij zodra hun lijst geladen is. | `AssistantContext.php`, `AssistantActions.php`, `assistentContext.ts`, `AiWerkvoorraadPagina.tsx` |

**Open:** acties in de mobiele app; uitgebreidere acties (factuurconcept, boekingsconcept) vragen elk een
eigen besluit; het auditlog kent de herkomst "assistent" nog niet; live-test met een echte sleutel.

**Open (ASSIST-1):** de assistent in de mobiele app; een verwerkersovereenkomst en privacytekst voor Anthropic
(hoort bij G1); KOR en kasstelsel als context (vraagt een extra opvraging in de app); een live-test
met een echte sleutel; toetsing van de antwoordkwaliteit met de evalset tegen het echte model.

**Pariteit:** niet onderzocht of een van de negen concurrenten uit §4 iets vergelijkbaars biedt
(**ONBEKEND**); de module volgt uit het besluit van de operator (CHAT-1), niet uit een
feature-parity-eis.

**Eén account voor Hub en cloud (besluiten ACCOUNT-1 t/m ACCOUNT-20, 20-11-2026) — status `ONTWERP`, niets gebouwd.** Volgens [`docs/CENTRALE-INLOG-ONTWERP.md`](docs/CENTRALE-INLOG-ONTWERP.md) (§16) krijgen de Hub en, na de harde poort van ACCOUNT-12 (route A), ook de cloud één identiteit en één inlog; de kennisbank vraagt geen login (KENNIS-22). Het gedrag wordt dan: registratie op de identiteitsdienst (de centrale backend, ACCOUNT-3), met een eigen sessie per dienst (ACCOUNT-8); een tweede factor die optioneel is zolang een identiteit geen cloudlidmaatschap heeft en verplicht wordt met cloudlidmaatschap (ACCOUNT-5, ACCOUNT-9); een passkey met gebruikersverificatie telt als tweede factor (ACCOUNT-13); een wachtwoord wordt bij registratie en wijziging gecontroleerd op lekken (Pwned Passwords-range-API, ACCOUNT-15); een nieuw lidmaatschap van een werkomgeving geeft pas rechten nadat het account het heeft aanvaard (ACCOUNT-19); en zijn alle apparaten van een cloudaccount verloren, dan is herstel alleen mogelijk doordat een andere beheerder het nieuwe apparaat goedkeurt, na minimaal 7 dagen lidmaatschap en zonder herstel per mail (ACCOUNT-17, ACCOUNT-20). Tot de omschakeling geldt de huidige beschrijving in dit document en blijft de cloud haar eigen aanmelding houden (ACCOUNT-12); de beschrijving hierboven is geen bestaande werking (§0.2 van `CLAUDE.md`).

**Aanmelden met Firebase en passkeys (besluiten FIREBASE-1 t/m FIREBASE-23, 21-11-2026) — e-mail en wachtwoord gebouwd in de Hub en de webclient, standaard uit; de overige methoden zijn `ONTWERP`.** De identiteit uit de alinea hierboven wordt een gebruiker van Firebase Authentication (FIREBASE-1); de eigen identiteitsdienst met Passport vervalt (FIREBASE-8). Een persoon meldt zich aan met een passkey, met e-mailadres en wachtwoord, met een e-maillink zonder wachtwoord, met Google of met Microsoft (FIREBASE-21); een account met alleen een passkey bestaat niet (FIREBASE-18). Een passkey met gebruikersverificatie telt als tweede factor (ACCOUNT-13). Een passkey toevoegen of verwijderen, of een desktop laten aanmelden, vraagt een aanmelding van hoogstens tien minuten geleden; vóór productie vraagt een nieuwe passkey ook bewijs in het verzoek zelf (FIREBASE-17). De desktop en de Android-app melden aan via de systeembrowser en krijgen hun eigen sessie (FIREBASE-19). Het domein van de passkeys is een instelling in het beheerpaneel (FIREBASE-13). De Hub gaat als eerste over, daarna desktop en Android, dan de webclient (FIREBASE-23); de cloud pas na de poort van ACCOUNT-12. Ontwerp: [`docs/FIREBASE-INLOG-FO.md`](docs/FIREBASE-INLOG-FO.md). Sinds 23-11-2026 wisselt de Hub een Firebase ID-token in voor zijn eigen Sanctum-sessie en gebruikt het bestaande aanmeld- en registratieformulier van de webclient daarvoor, achter `FIREBASE_INLOG`; de knoppen voor passkey, e-maillink, Google en Microsoft, de desktop, Android en de cloud zijn nog niet gebouwd.

### 5.20 Mobiele app: onderzoek, eisen en prioriteiten (20-10-2026)

> **Status:** `ONTWERP`. Dit is een onderzoek met eisen en een rangorde; er is in deze ronde geen
> code gewijzigd en niets gebouwd. Opdracht van de operator (chat, 20-10-2026; vastgelegd als
> MOB-1 t/m MOB-4 in `docs/BESLUITEN.md` §9). §5.18 beschrijft wat er **nu** is; deze paragraaf
> beschrijft wat er **moet komen** en in welke volgorde. Bij strijd geldt §5.18 voor de huidige
> werking en deze paragraaf voor de beoogde werking.
>
> **Zekerheid van de bronnen.** `HOOG` = letterlijk in de bron; `MIDDEL` = afgeleid; `LAAG` = geen
> bron (zelfde schaal als `CLAUDE.md` §6.1). Wat niet gevonden is, staat als **ONBEKEND**. Dit is
> geen juridisch advies: fiscale punten worden "beoordeeld op onderzoek" en vóór de bouw als besluit
> in `docs/BESLUITEN-FISCAAL.md` vastgelegd (`CLAUDE.md` §6.1).

#### 5.20.1 Opdracht en afbakening

De mobiele app (Tauri 2 met een Rust-kern voor koppeling, opslag en veldvoorstellen, een
React-scherm en een Kotlin-brug naar ML Kit en de Android Keystore) blijft een **metgezel**
(`CLAUDE.md` §0.8): zij boekt niets, heeft geen boekhoudkern en geen schrijfrecht op boekingen.
De operator heeft op 20-10-2026 bepaald:

| # | Opdracht | Gevolg in dit ontwerp |
|---|---|---|
| MOB-1 | Een **beperkt** aantal mogelijkheden. De hoogste prioriteit hebben: (1) **bonnen, facturen en andere stukken scannen met OCR**, (2) **2FA** en (3) **chatten** | Rangorde in §5.20.8: deze drie zijn P1; al het andere komt daarna of valt af |
| MOB-2 | De app werkt op **smartphones én tablets** en is **responsive** | Dwarsdoorsnijdende eis R1–R10 in §5.20.6; geldt voor elk scherm, ook voor de bestaande |
| MOB-3 | De AI coding agent houdt zich aan de richtlijnen en regels in **`CLAUDE.md`** | §5.20.9 |
| MOB-4 | De AI coding agent vraagt **Google Stitch** om het design en de layout van de app; de API-sleutel staat in de **Windows-omgevingsvariabelen** | §5.20.9 |

Onderzocht is ook wat er verder handig is om onderweg te doen, zoals het **tonen van
rapportages** (§5.20.7). Dat is een voorstel en geen opdracht. Waar een voorstel verder gaat dan
"scannen, koppelen, kerncijfers en TOTP" (`CLAUDE.md` §0.8), staat bij het voorstel dat er eerst
een besluit van de operator nodig is.

#### 5.20.2 Wat de app nu kan (inventaris van de code, 20-10-2026)

Gelezen in de code; er is in deze ronde **niets uitgevoerd** (geen build, geen test, geen
emulator). De tellingen van de tests komen uit de broncode, niet uit een run.

| Onderdeel | Wat er is | Bron |
|---|---|---|
| **Navigatie** | Vijf tabbladen: Overzicht, Scannen, Hub, Codes, Instellingen. Hub is alleen bereikbaar na het koppelen | `apps/mobiel/src/App.tsx` |
| **Koppelen** | QR-code scannen (Google Code Scanner), bevestigingskaart met werkomgeving, computer, adres en vingerafdruk van het certificaat; eenmalig token (120 s); ECDSA P-256 in de Keystore (StrongBox waar beschikbaar); ondertekende verzoeken; vastgezet TLS; ontkoppelen | `Onboarding.tsx`, `src-tauri/src/koppeling.rs`, `crates/boekhoud-koppeling/src/lib.rs`, `HulpPlugin.kt` |
| **Overzicht** | Actieve administratie met `Wisselen`; resultaat deze maand; aantal boekingen; in balans; totaal debet en credit; peildatum; laatste vier scans uit de inbox van de computer. Geen grafieken en geen rapporten | `Overzicht.tsx`, `api.ts` (`Samenvatting`) |
| **Scannen** | ML Kit Document Scanner (**één pagina**, JPEG) of een foto uit de galerij; ML Kit Text Recognition (Latijns schrift) op het toestel; veldvoorstellen (leverancier, datum, totaal, btw, tarief, document), die alleen letterlijke tekst uit de OCR gebruiken; bestemming bevestigen; versturen naar de inbox van de computer (`POST /v1/scans`, max. 10 MB); melding bij een dubbele scan; een onverstuurde scan blijft bewaard | `Scannen.tsx`, `src-tauri/src/commando.rs` (module `velden`), `HulpPlugin.kt` |
| **Codes (TOTP)** | RFC 6238 (SHA-1/256/512); toevoegen via QR of `otpauth://`; kopiëren; aftelbalk; geheimen versleuteld met AES-256-GCM met een Keystore-sleutel; optionele biometrische grendel (BIOMETRIC_STRONG of apparaatcode, 120 s), alleen voor dit scherm; `FLAG_SECURE` op het codescherm, fail-closed; opnieuw vergrendeld als de app naar de achtergrond gaat. Ook de authenticator voor de TOTP-grendel van de desktop (§5.18) | `Codes.tsx`, `src-tauri/src/codes.rs`, `crates/boekhoud-koppeling/src/totp.rs` |
| **Hub (chat)** | Aanmelden en wachtwoordherstel aanvragen; postvak met zoekfilter, verzoeken en ruimtes; gesprek met berichtstatussen, melden en blokkeren; ruimtegesprek met zoeken, deelnemers- en ruimtemoderatie; Meer-sheet met geblokkeerde leden, privacyuitleg, gegevensdownload en accountverwijdering; realtime via Reverb; native FCM-push wanneer de build met Firebase-opties is gemaakt, anders web push/in-app. | `Gemeenschap.tsx`, `FirebasePush.kt`, `packages/chat-client` |
| **Instellingen** | Verbonden computer; administratie; biometrische grendel aan/uit; privacyuitleg; koppeling verbreken; versie | `Instellingen.tsx` |
| **Platform** | Tauri 2.12, React 19, Vite 7; Android `minSdk` 26, `targetSdk` 37; `allowBackup=false`; alleen de permissie INTERNET; geen iOS | `src-tauri/gen/android/app/build.gradle.kts`, `AndroidManifest.xml` |
| **Tests (in de code geteld)** | 11 Vitest (formatters, fail-closed codes, aanmeldscherm en postvak chat); 9 Rust-tests in de app; 15 in `boekhoud-koppeling`; 37 testattributen voor de koppelserver op de desktop. Geen Android-instrumentatietests; geen tests voor Overzicht, Scannen, Instellingen en Onboarding | `apps/mobiel/src/*.test.ts(x)`, `src-tauri/src/`, `apps/desktop/src-tauri/src/tests_koppeling.rs` |

**Responsive: nu niet.** De layout is vast op een smalle kolom van hooguit 460 px
(`apps/mobiel/src/styles.css`: `.app`, `.sheet`, `.nav-inner`). Er zijn geen breedte- of
oriëntatie-breakpoints en er is geen donker thema; de enige `@media`-regel is
`prefers-reduced-motion`. Op een tablet of liggend toont de app een gecentreerde kolom.
`ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` §7b ontwerpt de app alleen voor 412 × 915 px.

**Gebreken die bij de inventaris zijn gevonden** (rapportformat in `VOORTGANG.md` §4.14):

| # | Gebrek | Ernst | Status |
|---|---|---|---|
| F324 | Het chataanmeldscherm vult vaste demo-inloggegevens in en toont ze als tekst (`Gemeenschap.tsx`: `jij@example.test` en `Wachtwoord123!`) | HIGH | REPORTED |
| F325 | Het chattoken (Sanctum) staat in `localStorage` en niet versleuteld met een Keystore-sleutel | MEDIUM | REPORTED |
| F326 | De onderbalk had vier kolommen voor vijf tabbladen; §7b noemde nog vier tabbladen | MEDIUM | **RESOLVED** (21-10-2026) — vijf kolommen en de tekst in §7b is gelijkgetrokken; op tablet wordt de onderbalk een rail |
| F327 | Het zoekveld in het chatpostvak deed niets | LOW | **RESOLVED** (21-10-2026) — het postvak filtert op gebruikersnaam en samenvatting; het gesprek en de ruimte hebben hun bestaande zoek-API |
| F328 | De app was niet responsive, `maximum-scale=1` blokkeerde zoomen en de manifest declareerde Android TV | MEDIUM | **RESOLVED in de code** (21-10-2026) - telefoon/tablet-breakpoints (840 px), navigatierail, tweepaneelschat, zoom toegestaan en de `leanback`-declaratie verwijderd; de APK bouwt, maar de weergave op een echt telefoon- of tablettoestel is **niet opnieuw gecontroleerd** |
| F247 | De CSP van de mobiele app staat geen verbinding met de chatserver of WebSocket toe; de chat werkt daardoor vermoedelijk niet in de app (niet op het toestel geverifieerd) | MEDIUM (bestaand) | REPORTED |
| F213 | Een ingetrokken telefoon houdt de laatst bekende cijfers en krijgt geen "opnieuw koppelen" | HIGH (bestaand) | REPORTED |
| F100 | Eén pagina per scan; geen meerpaginadocument of PDF | MEDIUM (bestaand) | REPORTED |
| F103 | De biometrische grendel is niet cryptografisch aan de TOTP-sleutel gebonden | MEDIUM (bestaand) | REPORTED |

#### 5.20.3 Wat concurrerende apps bieden

Alleen de mobiele app, niet het hele pakket. Bronnen: de Nederlandse App Store-pagina's en de
eigen pagina's van de leveranciers, opgehaald op 20-10-2026. **Google Play-pagina's waren niet op
te halen**, dus Android-beoordelingen en -functies zijn **ONBEKEND**. Een lege cel betekent "niet
gevonden", niet "bestaat niet".

| Pakket (app) | Scannen | Facturen maken | Overzicht / rapporten | Overig | Beoordeling iOS (NL) |
|---|---|---|---|---|---|
| e-Boekhouden.nl | Foto van bon of factuur uploaden | Facturen en offertes | W&V, openstaande posten, saldi | Uren per project; relaties; digitaal archief; ook iPad | 4,7 (~2,8K) |
| SnelStart | Bon scannen; inkoopfactuur automatisch geboekt | Ja, met betaallink en status | Grafieken: openstaand, topklanten, omzet | **Btw-aangifte berekenen en versturen**; Face ID/vingerafdruk; bankkoppeling; ook iPad | 4,6 (~8,7K) |
| Exact Online | Bonnen en facturen toevoegen | Eenvoudige verkoopfacturen | KPI's (omzet, banksaldi), openstaande posten | **Inkoopfacturen goedkeuren met een veeg**; uren; verlof en loonstrook; PSD2-toestemming verlengen; ook iPad | 4,4 (~6,9K) |
| Twinfield | Via de Basecone-app (camera, galerij, bulk) | — | — | **Wolters Kluwer Authenticator**: inlog goedkeuren, offline code | ONBEKEND |
| Jortt | Bonfoto naar de inbox (herkenning alleen in Plus) | Ja, ook via **Peppol** met afleverstatus | Openstaand, btw, kas en bank, W&V, balans | Urentimer; bank en btw-aangifte **alleen in de browser** | 2,9 (20) |
| Rompslomp | "Schoenendoos" (betaalde extra) | Ja | Dashboard | Uren, ritregistratie, btw-aangifte (volgens de leverancier "alle functies") | 4,8 (~2,9K) |
| MoneyMonk | Bonfoto met datum en bedrag | Ja | Omzet, kosten, winst, btw, openstaand | **Kilometers** met berekende afstand; uren; alleen iPhone | 4,6 (794) |
| Moneybird | Bon- en inkoopfactuurscanner; **EPC-QR → betaling klaarzetten** | Ja | Openstaande facturen | Btw-aangifte nakijken en versturen; uren; alleen iPhone | 4,5 (~3.000) |
| AFAS (Pocket, Link) | Declaratie met bonfoto; Link: bon naar de accountant | — | Signalen, open acties | **2FA-inlog** voor AFAS Online; HR-functies; QR-inlog | Link 3,3 (9) |

Ter referentie (buitenland of buiten de negen): **Yuki** heeft een offline wachtrij voor uploads,
taken en berichten aan de accountant (2,8 sterren, klachten over updates); **Tellow** stuurt na een
betaling een pushmelding met de vraag de bon te scannen en koppelt die aan de transactie; **Visma
Scanner** doet meerpaginascans en heeft berichten aan het kantoor; **Dext** heeft drie cameramodi
(enkel, meerdere, samengevoegd voor lange bonnen) en e-mail-in; **QuickBooks** en **Dext** doen
GPS-kilometers. Bronnen: `apps.apple.com/nl/app/id1477029045` (Yuki), `tellow.nl`,
`apps.apple.com/nl/app/id564141518` (Visma), `apps.apple.com/gb/app/id418327708` (Dext).

**Wat bijna iedereen heeft:** een bon of inkoopfactuur fotograferen (alle negen), een financieel
overzicht (zes van de negen), facturen maken en versturen (zeven van de negen) en uren (zeven van
de negen).

**Wat onderscheidt:** btw-aangifte vanuit de app (SnelStart, Moneybird); inkoopfacturen goedkeuren
(Exact, Basecone); een bon automatisch aan een betaling koppelen (Tellow; Jortt sinds oktober 2026);
kilometers (MoneyMonk); EPC-QR (Moneybird); een **ingebouwde authenticator** (alleen AFAS en
Wolters Kluwer, en dan als aparte app); **berichten aan de accountant** (alleen Yuki en Visma).
Geen van de Nederlandse zzp-apps biedt scannen, een TOTP-authenticator en een chat in één app:
dat is de plek van deze app.

**Terugkerende klachten in de reviews** (en wat dit ontwerp ertegen doet):

| Klacht | Bij | Antwoord in dit ontwerp |
|---|---|---|
| Crashes na een update of een nieuwe OS-versie | AFAS Link, Yuki, QuickBooks, MoneyMonk | Instrumentatietests en een rooktest op een echt toestel vóór elke release (P1-S, P0) |
| Steeds opnieuw inloggen; inlogfouten na herinstallatie | Jortt, SnelStart, MoneyMonk | Koppelen met een apparaatsleutel in plaats van een wachtwoord (bestaat); duidelijke herkoppelstroom (F213) |
| "Uitgeklede website": taken moeten alsnog naar de pc | Jortt, Xero, Exact | Bewust beperkte scope, maar elke taak die in de app begint, kan ook in de app eindigen; de app zegt eerlijk wat op de computer gebeurt |
| Traag | Exact (~1 minuut laden), Moneybird, Yuki | Laatst bekende cijfers direct tonen met peildatum; verversen op de achtergrond |
| Geen batchscan, trage scanstroom | Moneybird, SnelStart, Rompslomp | Meerdere bonnen achter elkaar en meerpagina (P1-S2, P1-S3) |
| Rekenafwijking van € 0,01 | SnelStart | De app rekent niet; de rekenkern op de computer rondt per regel HALF_UP af (I2, I5) |

#### 5.20.4 Wettelijk kader voor de app

| Onderwerp | Moet / mag niet | Bron | Zekerheid |
|---|---|---|---|
| **Bewaarplicht** | Zeven jaar bewaren (art. 52 lid 4 AWR); tien jaar voor stukken over onroerende zaken en voor OSS/IOSS | `wetten.overheid.nl/BWBR0002320/2026-01-01`; `belastingdienst.nl` › Uw facturen bewaren | HOOG |
| **Conversie papier → digitaal** | Mag, "mits de overbrenging geschiedt met juiste en volledige weergave der gegevens" en de gegevens de hele bewaartijd beschikbaar en binnen redelijke tijd leesbaar zijn (art. 52 lid 5 AWR). Balans en staat van baten en lasten mogen **niet** worden geconverteerd | idem | HOOG |
| **Voorwaarden conversie** | Alle gegevens, inhoudelijk juist, de hele termijn beschikbaar, controle binnen redelijke tijd, en **de uitkomsten van de interne controle bewaren** (afstemming met het origineel en verschillenanalyse). Dan hoeft het origineel niet bewaard te blijven | Brochure Belastingdienst "Geautomatiseerde administratie en fiscale bewaarplicht" (AL 040), §3.2 | HOOG (brochure zonder datum) |
| **Scannen van facturen en bonnen** | "U mag facturen en bonnetjes ook scannen en digitaal bewaren", als het een juiste en volledige weergave van het origineel is | `belastingdienst.nl` › Uw facturen bewaren | HOOG |
| **Kassabonnen** | Een gescande bon moet op echtheid te controleren zijn; ingescande contante kassabonnen zijn daar lastig voor; de pagina raadt aan het origineel te bewaren tenzij er afspraken met de Belastingdienst zijn. De pagina is geschreven voor stichtingen en verenigingen; of dit voor ondernemers even streng geldt, is **ONBEKEND** | `stichtingenvereniging.belastingdienst.nl` › De bewaarplicht | HOOG (tekst), MIDDEL (reikwijdte) |
| **Digitaal ontvangen facturen** | Bewaren "in de vorm waarin u ze hebt … ontvangen". Een pdf of UBL die met de app wordt gedeeld, is het origineel; een foto van een scherm is geen vervanging | `belastingdienst.nl` › Uw facturen bewaren | HOOG (regel), MIDDEL (gevolg) |
| **Factuurvereisten** | Naam en adres van leverancier en afnemer, btw-id leverancier, factuurdatum, opeenvolgend nummer, omschrijving, leverdatum, bedrag excl. btw per tarief, tarief en btw-bedrag. Vereenvoudigde factuur tot € 100 incl. btw. De letterlijke tekst van art. 35a Wet OB is **niet** opgehaald (**ONBEKEND**) | `belastingdienst.nl` › Factuureisen; › Vereenvoudigde factuur | HOOG (Belastingdienst) |
| **E-facturatie** | ViDA (Richtlijn (EU) 2025/516): intracommunautaire B2B-e-facturatie vanaf 1-7-2030. Kabinetsbesluit 11-09-2026: in Nederland ook binnenlands B2B vanaf 1-7-2030, rapportage vanaf 1-7-2031, KOR vrijgesteld; **nog geen wet**. Gevolg: een B2B-factuur is dan een gestructureerd bestand en een scan daarvan is geen origineel; de scanner blijft nodig voor bonnen, papieren en buitenlandse stukken | `taxation-customs.ec.europa.eu` (11-03-2025); `rijksoverheid.nl/actueel/nieuws/2026/09/11/…` | HOOG (data), MIDDEL (gevolg) |
| **AVG** | Dataminimalisatie en opslagbeperking (art. 5), privacy by design (art. 25), passende beveiliging (art. 32). Een **DPIA** is sterk aanbevolen: de AP-lijst noemt financiële gegevens, communicatiegegevens en biometrie | `autoriteitpersoonsgegevens.nl` › DPIA; Stcrt. 2019, 64418 | HOOG (normen), MIDDEL (toepassing) |
| **Toestemming jonger dan 16** | Bij toestemming als grondslag is ouderlijke toestemming nodig onder de 16 (art. 5 UAVG) | `wetten.overheid.nl/BWBR0040940` | HOOG |
| **Opslaan op het toestel (ePrivacy)** | Gegevens op het toestel opslaan of uitlezen vraagt toestemming, behalve als het strikt noodzakelijk is voor de gevraagde dienst (art. 11.7a Tw); dat geldt ook voor SDK's voor analytics en crashrapportage | `autoriteitpersoonsgegevens.nl` › Cookies | HOOG (norm), MIDDEL (app) |
| **Chat (DSA)** | Voor elke hostingdienst: meldmechanisme voor illegale inhoud (art. 16), motivering bij elke beperking (art. 17), melden van levensbedreigende strafbare feiten (art. 18). Openbare ruimtes met automatische toegang kunnen een online platform zijn; micro- en kleine ondernemingen zijn vrijgesteld van afdeling 3 (art. 19), niet van art. 16–18. Verplichtingen uit de Telecommunicatiewet voor een eigen chat: **ONBEKEND** | Verordening (EU) 2022/2065, `eur-lex.europa.eu` | HOOG (tekst), MIDDEL (classificatie) |
| **Cyber Resilience Act** | Een commercieel aangeboden app is een product met digitale elementen. Meldplicht voor actief misbruikte kwetsbaarheden en ernstige incidenten **sinds 11-09-2026**; volledige toepassing (CE, technisch dossier, kwetsbaarhedenbeheer, supportperiode) vanaf **11-12-2027**. Productcategorie en SBOM-eis: **ONBEKEND** | Verordening (EU) 2024/2847, `digital-strategy.ec.europa.eu` | HOOG (data), LAAG (categorie) |
| **Toegankelijkheid (EAA)** | De Implementatiewet toegankelijkheidsvoorschriften (sinds 28-06-2025) geldt voor e-commercediensten aan consumenten; micro-ondernemingen zijn uitgezonderd. Voor een B2B-app vermoedelijk niet van toepassing, wel als consumenten in de app een abonnement afsluiten. Bouwen volgens WCAG 2.2 AA dekt beide versies van EN 301 549 | `acm.nl` › Accessibility e-commerce; `accessible-eu-centre.ec.europa.eu` | HOOG (wet), MIDDEL (toepassing) |
| **Google Play** | Target API 36 voor nieuwe apps en updates sinds 31-08-2026 (de app staat op 37); Data safety-sectie juist en volledig; **account verwijderen in de app én via een weblink** als er in de app een account kan worden aangemaakt (de chat); voor incidenteel fotogebruik geen `READ_MEDIA_IMAGES` maar de systeemkiezer | `developer.android.com/google/play/requirements/target-sdk`; `support.google.com/googleplay/android-developer/answer/13327111` en `/14115180` | HOOG |
| **Apple App Store (alleen bij iOS)** | Account verwijderen in de app (5.1.1(v)); privacylabels en een privacymanifest; Xcode 26 en iOS 26 SDK sinds 28-04-2026; DSA-handelaarsstatus verplicht in de EU | `developer.apple.com` (Guideline 5.1.1(v), Privacy manifest, Upcoming requirements, DSA trader) | HOOG |

**Wat de app dus niet mag:** een scan presenteren als "papier mag weg" zonder dat de scan juist en
volledig is en de controle is vastgelegd; een balans of W&V als scan vervangen; gegevens zonder
doel verzamelen; tracking- of analytics-SDK's zonder toestemming; bedragen, namen of chatinhoud op
het vergrendelscherm tonen; zelf boeken of verzenden (I5–I7).

#### 5.20.5 Richtlijnen en goede gewoonten

| Gebied | Richtlijn | Bron | Zekerheid |
|---|---|---|---|
| **Beveiligingsmaatstaf** | OWASP MASVS v2 (STORAGE, CRYPTO, AUTH, NETWORK, PLATFORM, CODE, RESILIENCE, PRIVACY) en de OWASP Mobile Top 10 (2024) als toetslijst; NCSC verwijst inmiddels naar "Beleids- en beheersingsrichtlijnen voor de ontwikkeling van veilige software" (de oude richtlijn voor mobiele apps wordt niet meer onderhouden) | `mas.owasp.org/MASVS`; `owasp.org/www-project-mobile-top-10`; `ncsc.nl` | HOOG |
| **Sleutels** | Keystore met StrongBox waar beschikbaar (API 28+), anders TEE; TOTP-sleutel binden aan BIOMETRIC_STRONG of apparaatcode met een CryptoObject; geen Class 2-biometrie voor sleutels | `developer.android.com` › KeyGenParameterSpec.Builder; › Biometric auth | HOOG |
| **Schermbeveiliging** | `FLAG_SECURE` op codes, koppel-QR, kerncijfers en chat (blokkeert schermafbeeldingen, casting en de miniatuur in "recente apps") | `developer.android.com/security/fraud-prevention/activities` | HOOG |
| **Integriteit** | Play Integrity-oordeel als risicosignaal op de koppelserver, niet als blinde weigering (dat sluit oudere toestellen uit) | `developer.android.com/google/play/integrity/verdicts` | HOOG (API), MIDDEL (beleid) |
| **TOTP** | Geheim ≥ 128 bit (160 aanbevolen), per gebruiker, opgeslagen "in a secure area"; een geaccepteerde code niet nog eens aanvaarden; pogingen begrenzen; stap 30 s met hooguit één stap afwijking. Over back-up van seeds zegt de RFC niets: export alleen versleuteld, na biometrie, of geen export met herstelcodes | RFC 6238, RFC 4226 (`datatracker.ietf.org`) | HOOG (RFC), MIDDEL (export) |
| **Scannen** | ML Kit Document Scanner levert automatisch vastleggen, randdetectie, rechtzetten, meerdere pagina's met herordenen, PDF-uitvoer en import uit de galerij, **zonder camerapermissie** en op het toestel. De opschoonmodus (FULL) verandert het beeld: voor het bewaarstuk BASE of BASE_WITH_FILTER, of de onbewerkte versie apart bewaren | `developers.google.com/ml-kit/vision/doc-scanner` | HOOG (API), MIDDEL (bewaarstuk) |
| **Adaptieve layout** | Material 3-breakpoints: compact < 600 dp (navigatiebalk), medium 600–839 dp (navigatierail), expanded 840–1199 dp (rail, twee panelen), large ≥ 1200 dp; canonieke layouts List-Detail, Feed en Supporting Pane | `m3.material.io/foundations/layout/applying-layout`; `developer.android.com/codelabs/adaptive-material-guidance` | HOOG |
| **Kerncijfers** | Staaf- en lijndiagrammen lezen het best; vermijd taart, donut, meters en 3D; kleur voor categorie, niet voor grootte | `nngroup.com/articles/dashboards-preattentive` | HOOG (algemeen), MIDDEL (mobiel) |
| **Meldingen** | Toestemming (Android 13+) vragen op het moment dat een melding zinvol is, niet bij de eerste start; aparte kanalen per soort; op het vergrendelscherm alleen een geschoonde publieke versie; de pushdienst ziet de inhoud, dus alleen een signaal sturen en de inhoud daarna ophalen | `developer.android.com` › Notification permission; › Build a notification | HOOG (API), MIDDEL (signaal) |

#### 5.20.6 Telefoon en tablet: responsive eisen (MOB-2)

Deze eisen gelden voor **elk** scherm van de app. Een scherm is pas af als het aan R1–R10 voldoet
op een telefoon (staand en liggend) en op een tablet (staand en liggend).

| # | Eis |
|---|---|
| R1 | **Drie breedtes** volgens Material 3: compact (< 600 dp), medium (600–839 dp) en expanded (≥ 840 dp). De vaste kolom van 460 px vervalt; leesbare tekstblokken houden een maximale regelbreedte, de layout zelf niet |
| R2 | **Navigatie:** compact een onderbalk met icoon en tekstlabel voor alle tabbladen (F326); medium en expanded een **navigatierail** links |
| R3 | **Lijst en detail naast elkaar** op expanded: chat (gesprekken links, gesprek rechts), scans (inbox links, scan rechts) en codes (lijst links, grote code rechts). Op compact openen ze na elkaar, met een werkende terugknop van het systeem |
| R4 | **Oriëntatie** wordt niet vergrendeld; bij draaien en bij het wijzigen van de venstergrootte (splitscherm, vouwtelefoon, venstermodus op tablets) blijven invoer, de open scan en de scrollpositie behouden |
| R5 | **Scannen op een tablet:** de scanner van ML Kit is schermvullend; het resultaat toont beeld en herkende velden naast elkaar op expanded |
| R6 | **Aanraakdoelen** minstens 48 × 48 dp (Material) en nooit kleiner dan de 44 × 44 px uit §7b; toetsenbord en muis werken op een tablet (focusvolgorde, zichtbare focus) |
| R7 | **Tekstvergroting** tot 200% zonder afgesneden tekst of horizontaal scrollen; geen `maximum-scale=1` die zoomen blokkeert (WCAG 2.2 AA, `docs/TOEGANKELIJKHEID.md`) |
| R8 | **Veilige zones** (inkepingen, gebarenbalk) blijven gerespecteerd op alle breedtes |
| R9 | **Kerncijfers** in een raster dat meegroeit: 2 kolommen compact, 3 medium, 4 expanded; bedragen in NL-notatie en rechts uitgelijnd |
| R10 | **Bewijs:** schermafbeeldingen op een emulator voor telefoon (412 × 915) en tablet (bijv. 800 × 1280 en 1280 × 800) per scherm en per toestand, en een test die de navigatievorm per breedte controleert. Android TV wordt niet ondersteund: de `leanback`-declaratie vervalt of krijgt een eigen besluit (F328) |

#### 5.20.7 Wat ook handig is om onderweg te doen

Beoordeeld op drie vragen: past het bij een metgezel die niets boekt (`CLAUDE.md` §0.8, I5–I7),
doet de concurrentie het, en is het onderweg echt nuttig?

| Mogelijkheid | Nuttig onderweg? | Past het? | Uitkomst |
|---|---|---|---|
| **Rapportages bekijken** (W&V, balans, openstaande debiteuren en crediteuren, ouderdom) | Ja: "hoe sta ik ervoor" is na scannen de meest gebruikte mobiele functie bij de concurrentie (zes van de negen) | Ja, als **alleen lezen**: de rekenkern op de computer berekent, de telefoon toont met peildatum. Gaat verder dan "kerncijfers" | **P2, besluit operator nodig** |
| **Btw-overzicht en deadline** (te betalen of terug te vragen, vervaldatum) | Ja | Alleen lezen; de aangifte versturen blijft op de computer (I7) | P2, valt onder hetzelfde besluit |
| **Meldingen** (scan verwerkt, *Hulp nodig*, btw-deadline, nieuw chatbericht) | Ja | Ja, zonder inhoud op het vergrendelscherm | P2 (chat: P1-C) |
| **Bon koppelen aan een betaling** (melding na een bankmutatie: "scan de bon") | Ja (Tellow, Jortt) | De koppeling maakt de computer; de telefoon levert alleen de scan met een verwijzing | P3, vraagt cloudkoppeling of een bereikbare computer |
| **Kilometerregistratie** | Ja voor zzp'ers (MoneyMonk) | Een rit is invoer, geen boeking; GPS is privacygevoelig | P3, besluit operator nodig |
| **Inkoopfactuur goedkeuren** | Ja voor teams (Exact) | Een goedkeuring is een schrijfhandeling | P3, besluit operator nodig |
| **Factuur maken of versturen, btw-aangifte versturen, boeken, bank importeren** | — | **Nee**: in strijd met `CLAUDE.md` §0.8 en I7 | Valt af |
| **iOS** | Ja, voor iPhone- en iPad-gebruikers | §0.4 legt alleen Android vast (ML Kit); iOS vraagt een eigen OCR-keuze (VisionKit en Vision) | P3, besluit operator nodig |

#### 5.20.8 Onderdelen op prioriteit

Elk onderdeel is een bouwtaak met acceptatiecriteria. Een onderdeel is pas af als het op een
telefoon én een tablet werkt (R1–R10), in het Nederlands is (I10), en de poorten van `CLAUDE.md`
§6.3 groen zijn.

**P0 — Herstel vóór uitbreiding (blokkeert de rest)**

| # | Onderdeel | Acceptatiecriteria |
|---|---|---|
| P0-1 | Demo-inloggegevens uit de chat verwijderen (F324) | Lege velden; geen vaste e-mail of wachtwoord in de broncode; test die dat controleert |
| P0-2 | Chattoken in de Keystore (F325) | Token versleuteld zoals de TOTP-geheimen; weg bij afmelden en ontkoppelen; niet in `localStorage` |
| P0-3 | Chat bereikbaar vanuit de app (F247) | CSP staat precies de ingestelde chatserver (https/wss) toe en niets anders; op een emulator verzonden en ontvangen bericht als bewijs |
| P0-4 | Herkoppelen na intrekken (F213) | 401/403 onderscheiden van netwerkfouten; cijfers en scans wissen; scherm "Dit apparaat is ingetrokken" met `Opnieuw koppelen` |
| P0-5 | Eigen schermen voor de toestanden uit §5.18 (ingetrokken, Play-services ontbreken, biometrie niet beschikbaar) | Elke toestand zegt wat er is en wat de gebruiker kan doen; een test per toestand |
| P0-6 | Testbasis | Vitest voor Overzicht, Scannen, Instellingen en Onboarding; Android-instrumentatietests voor koppelen, scannen en codes; rooktest op een echt toestel vóór een release |

**P1 — De drie kerntaken (MOB-1) en responsive (MOB-2)**

*P1-S Scannen (eerste prioriteit)*

| # | Onderdeel | Acceptatiecriteria |
|---|---|---|
| P1-S1 | **Bewaarstuk volgens art. 52 AWR** | De computer bewaart het onbewerkte beeld of de PDF onwijzigbaar met hash en tijdstempel naast de OCR-tekst; wie de scan nakeek, wanneer en welke verschillen er waren, wordt vastgelegd (interne controle). Fiscaal besluit vooraf in `docs/BESLUITEN-FISCAAL.md` — **besloten op 22-10-2026 (D-MOB-SCAN, `docs/BESLUITEN.md` §29); migratie 095 en de desktop-inbox leggen het controleverslag vast** |
| P1-S2 | **Meerpagina en PDF** (F100) | Paginalimiet ruimer dan 1; herordenen en verwijderen in de scanner; één document met pagina's naar de inbox; voor- en achterkant als twee pagina's — **gebouwd 24-10-2026: ML Kit-scanner met 10 pagina's, de PDF als onwijzigbaar origineel in `binnenkomende_scan` (migratie 131), Windows-OCR over alle pagina's en de eerste pagina als beeld** |
| P1-S3 | **Meerdere bonnen achter elkaar** | Na versturen direct de volgende scan; een teller van verstuurde scans in deze sessie |
| P1-S4 | **Wachtrij zonder verbinding** | Een scan die niet kan worden verstuurd, blijft versleuteld op het toestel en gaat vanzelf mee zodra de computer bereikbaar is en de app open is (bij het openen van Scannen, bij terugkeer naar de app en bij het terugkomen van de verbinding; besluit MOB-S4: niet op de achtergrond); de status is zichtbaar; geen dubbele levering (de computer ontdubbelt al op inhoud) — **gebouwd** |
| P1-S5 | **Delen naar de app** | Een PDF, afbeelding of UBL uit een andere app (mail, bankapp) kan via "Delen" naar de inbox; een digitaal ontvangen factuur gaat ongewijzigd mee als origineel — **gebouwd 27-10-2026: Android-deelvenster voor PDF, afbeelding en UBL; PDF/afbeelding met voorbeeld en OCR, UBL ongewijzigd als origineel (de computer leest UBL nog niet automatisch); XML als inkoopbijlage via migratie 176** |
| P1-S6 | **Volledigheid en kwaliteit** | De computer controleert de factuurvereisten (§5.20.4) en zet een onvolledige factuur op *Hulp nodig* (I6); de telefoon waarschuwt bij een scan zonder herkende tekst of een te kleine afbeelding |
| P1-S7 | **Eerlijke uitleg over het origineel** | De app zegt niet onvoorwaardelijk dat papier weg mag: "Het origineel mag weg als de scan juist en volledig is en de controle is vastgelegd. Bewaar bij contante kassabonnen het origineel, tenzij u afspraken heeft met de Belastingdienst." De definitieve tekst volgt het fiscaal besluit uit P1-S1 — **sinds 22-10-2026 vastgelegd (D-MOB-SCAN)** |
| P1-S8 | **Status terug** | De telefoon ziet per scan: ontvangen, nagekeken, *Hulp nodig* of geboekt (alleen de status, geen boekingsdetails) — **gebouwd 23-10-2026: migratie 100, `uitkomst`, het controleverslag en de bewaarde inkoopbijlage (zelfde SHA-256)** |
| P1-S9 | **Lokale kopie opruimen** | Na een bevestigde ontvangst door de computer wist de telefoon zijn kopie; de administratie is de bewaarplaats |

*P1-T 2FA (tweede prioriteit)*

| # | Onderdeel | Acceptatiecriteria |
|---|---|---|
| P1-T1 | **Sleutel aan biometrie gebonden** (F103) | TOTP-sleutel onder een Keystore-sleutel met gebruikerscontrole (BIOMETRIC_STRONG of de apparaatcode), 120 seconden geldig na ontgrendelen (MOB-GRENDEL-1; besluit MOB-T1 van 02-11-2026: geen CryptoObject per code); een omzeilde UI-grendel geeft geen code — **gebouwd** |
| P1-T2 | **Appbrede vergrendeling** | De hele app vergrendelt na inactiviteit, naar de besluiten LOCK, LOCK-2 en M8 (`docs/BESLUITEN.md` §4, 20-10-2026): standaard 15 minuten, door de gebruiker in te stellen op 1, 5, 15, 30 of 60 minuten; "nooit" is geen keuze. LOCK-2 beantwoordt open punt M7: het besluit geldt ook voor de telefoon. Pincode toegestaan, Android 8 minimum (besluit AND). Status: **gebouwd** (`packages/vergrendelen`, sinds 30-10-2026; zie §0.2 van `CLAUDE.md`) |
| P1-T3 | **Herstel bij verlies en lokale back-up** | Uitleg en stroom voor een nieuwe telefoon via de herstelcodes per dienst en de herstelcodes van de desktopgrendel (gebouwd 02-11-2026 in het scherm Codes), aangevuld met een **handmatige, met wachtwoord versleutelde lokale back-up (`.mbbackup`)** via Android SAF in *Instellingen › Lokale back-up* en vanaf het koppelscherm (besluit MOB-BACKUP-1, gebouwd 02-12-2026: Argon2id `m=65536` KiB, `t=3`, `p=4` en AES-256-GCM, minimaal 12 tekens, integriteitscontrole vóór herstel met behoud van bestaande codes; `allowBackup=false` blijft actief en Keystore-apparaatsleutels worden nooit geëxporteerd) |
| P1-T4 | **Grenzen** | Geen schermafbeelding van codes (`FLAG_SECURE`); aftellen en kopiëren; klembord na 30 seconden leegmaken — **gebouwd 02-11-2026** (`apps/mobiel/src/klembord.ts`: alleen als de code er nog op staat, ook na terugkeer uit de achtergrond) |

*P1-C Chatten (derde prioriteit)*

| # | Onderdeel | Acceptatiecriteria |
|---|---|---|
| P1-C1 | **Native push** (C1) | Een melding zonder berichtinhoud; aparte kanalen voor privéberichten en vermeldingen; toestemming wordt pas gevraagd als de chat wordt geopend, niet bij het starten van de app. **Vervallen als eis op 24-11-2026 (CHATPUSH-1); niet aangesloten, de serverkant blijft staan.** |
| P1-C2 | **Melden, blokkeren, motivering** (DSA art. 16–17) | Een bericht melden en een lid blokkeren in de app; een beperking door de moderatie toont de reden |
| P1-C3 | **Account verwijderen in de app** (Google Play) | Verwijderen met bevestiging in de app en via een weblink; uitleg wat er met berichten gebeurt (§5.19.1) |
| P1-C4 | **Zoeken** (F327) | Zoeken in postvak en gesprekken, of het veld verwijderen |
| P1-C5 | **Uitleg** | Privacy- en moderatie-uitleg uit `/meta` zichtbaar in de app; geen leeftijdscontrole bij registratie |

**Stand 21-10-2026, bijgewerkt 24-11-2026:** P1-C2, P1-C3, P1-C4 en P1-C5 zijn gebouwd in
`Gemeenschap.tsx`. Er is geen leeftijdscontrole bij registratie (opdracht operator 24-10-2026). P1-C2 is
op 24-11-2026 afgemaakt: melden van een privébericht en een ruimtebericht met de redenen uit `/meta`,
blokkeren en deblokkeren met een geblokkeerdenlijst, de volledige reden van een beperking (inclusief de
resterende tijd van de langzame modus) en een moderatorpaneel voor een ruimte. P1-C3 is in de app en op de
website gebouwd: verwijderen met wachtwoord en, als tweestapsverificatie is ingericht, een verse code; een
uitleg over de **hele Boekhouder-account** (niet alleen de Hub; ook organisaties, Experthulp en de
assistentgeschiedenis); het wissen van het bewaarde token; en de publieke pagina `/account/verwijderen`
van de chatdienst. P1-C5 is gedekt: **Account → Uitleg over privacy en moderatie** toont
`meta.disclosure`. Beheerders hebben in de mobiele Hub **Beheer** met dezelfde TOTP-poort als `/admin`
(meldingen, signalen, ruimtes, categorieën en instellingen). Bij een verborgen privébericht toont de app
nog geen reden, omdat de server die niet levert (DSA art. 17). P1-C1 is **niet aangesloten**: de serverkant
van FCM HTTP v1 bestaat, maar geen client registreert een token; native chatpush is sinds 24-11-2026 geen
harde eis (CHATPUSH-1) en de runtime met echte Firebase-referenties is niet uitgevoerd. De desktop heeft
geen native pushdienst. De accountverwijdering vraagt het wachtwoord en wist daarna het token uit de
Keystore.

*P1-R Responsive*

| # | Onderdeel | Acceptatiecriteria |
|---|---|---|
| P1-R1 | **Telefoon en tablet** | R1–R10 uit §5.20.6 voor alle bestaande en nieuwe schermen, met de Stitch-ontwerpen uit §5.20.9 als basis |

**P2 — Inzicht onderweg (na P1; deels besluit operator nodig)**

| # | Onderdeel | Acceptatiecriteria |
|---|---|---|
| P2-1 | **Kerncijfers uitbreiden** | Omzet en opbrengsten, kosten en resultaat per maand en jaar tot nu, met een kleine staafgrafiek; banksaldo volgens de administratie; peildatum altijd zichtbaar; "niet berekend" in plaats van een nul (§7b) — **gebouwd 02-11-2026** (samenvatting van de koppelserver uitgebreid, achterwaarts compatibel; `apps/mobiel/src/Kerncijfers.tsx`) |
| P2-2 | **Rapportages alleen lezen** (besluit MOB-5, MOB-5a) | W&V en balans, openstaande debiteuren en crediteuren met ouderdom; door de rekenkern op de computer berekend; geen invoer, geen export naar derden vanaf de telefoon — **gebouwd 02-11-2026** (ondertekende leesroutes met recht per module; `Rapportages.tsx`, tablet met lijst en rapport naast elkaar) |
| P2-3 | **Btw-overzicht en deadline** (besluit MOB-5, MOB-5a) | Te betalen of terug te vragen over het lopende tijdvak met de uiterste datum (`docs/BESLUITEN-FISCAAL.md` §18); versturen kan alleen op de computer (I7) — **gebouwd 02-11-2026** (`Btw.tsx`); ook eerder gemiste, niet vastgelegde tijdvakken vanaf de start in de app en hoogstens het lopende kalenderjaar plus vijf jaren terug (besluit BTW-ACH-1, 03-11-2026; ook lege tijdvakken, BTW-NIH-1); een vastgelegde nihilaangifte heet "Nihilaangifte vastgelegd op …"; rubrieken, controle en vastlegging alleen voor een rol met *BTW — Aangifte opstellen* L; bij een vastgelegde aangifte de momentopname met eventuele verschillen |
| P2-4 | **Meldingen** | Scan verwerkt, *Hulp nodig*, btw-deadline; aparte kanalen; geen bedragen of namen op het vergrendelscherm — **btw-deadline gebouwd 02-11-2026** (`belasting.aangiftedatum_nadert`, 7 dagen vooraf, blokkerend op de dag zelf); de overige soorten volgen het meldingscentrum en het kanaal "Scans en hulp nodig"; echte push (FCM) niet getest |
| P2-5 | **Donker thema en hoog contrast** | Zelfde keuzes als de desktop (§5.1 Weergavethema); sinds 02-11-2026 gebouwd met negen thema's en de lettertypekeuze (THEMA-3, LETTER-1, `docs/THEMA-MOBIEL-FO.md`) |
| P2-6 | **Vraag van de accountant beantwoorden** (besluit ACC-B12b-MOBIEL; uitbreiding van de lijst van MOB-50-8, §5.20.20) | De klant ziet de open vragen van zijn gekoppelde kantoren en antwoordt met tekst of een voorgestelde keuze; het antwoord gaat over de ondertekende route naar de use-case `beantwoord_externe_vraag` op de computer, met rechtencontrole (schrijfrecht op *Boekhouding — Boeken*, geen externe rol) en auditregel; een ingetrokken of vreemde telefoon en een andere administratie worden geweigerd; de telefoon boekt en verstuurt niets — **routes op de computer gebouwd (02-12-2026); het mobiele scherm is NIET GEBOUWD en wacht op een geaccepteerd ontwerp (`CLAUDE.md` §4.12)** |

**P3 — Later, elk met een eigen besluit van de operator**

| # | Onderdeel | Waarom later |
|---|---|---|
| P3-1 | Koppelen via de cloud (F101) | Wacht op de cloudsync (§0.2: prototype) |
| P3-2 | Bon koppelen aan een betaling met een melding na de bankmutatie | Vraagt P3-1 of een altijd bereikbare computer |
| P3-3 | Kilometerregistratie | Invoer met privacygevolgen (GPS); scope |
| P3-4 | Inkoopfacturen goedkeuren | Schrijfhandeling; in strijd met "geen schrijfrecht" tenzij besloten |
| P3-5 | iOS en iPad | §0.4 kent alleen Android; eigen OCR-keuze (VisionKit en Vision) en App Store-eisen (§5.20.4) |

**Valt af:** boeken, facturen maken of versturen, btw-aangifte versturen, bankbestanden importeren
(`CLAUDE.md` §0.8, I5–I7).

#### 5.20.9 Werkwijze voor de AI coding agent (MOB-3, MOB-4)

1. **Regels.** De agent houdt zich aan de richtlijnen en regels in `CLAUDE.md`. Dat is de enige
   policy-bron; `AGENTS.md` is er een identieke kopie van (POL-1, 20-10-2026). Verwijzingen naar "`AGENTS.md` §x" of
   "`AGENTS.md` Chapter x" betekenen `CLAUDE.md` §x: de nummering is gelijk.
2. **Ontwerp en layout door Claude (ONTWERP-REGIE-1, 30-11-2026; vervangt het ontwerpdeel van MOB-4).**
   Voor elk scherm en elke toestand van de mobiele app maakt Claude eerst een ontwerp op het
   ontwerpsysteem, toont de operator schermafbeeldingen voor telefoon én tablet (§5.20.6), in
   licht en donker, en bouwt pas na akkoord (`CLAUDE.md` §4.12). Google Stitch is niet meer
   verplicht. Wat hieronder over Stitch staat, geldt alleen als Stitch als optioneel hulpmiddel
   wordt gebruikt (historie van MOB-4). Daarbij geldt `STITCH_POLICY.md`: Stitch levert ontwerpen, geen
   productcode; prompts in `design/prompts/` (Nederlandse tekst, NL-notatie, realistische data,
   één accentkleur, kleur nooit het enige signaal); een verdict per scherm in `design/REVIEW.md`;
   het budget en de registratie in `VOORTGANG.md` §4.7. Bij een verschil met
   `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` wint de specificatie tenzij de operator anders beslist; de
   agent werkt §7b van de specificatie bij met de geaccepteerde ontwerpen.
3. **API-sleutel.** De sleutel staat in de Windows-omgevingsvariabelen als `STITCH_API_KEY` (de
   naam die `tools/stitch/*.mjs` lezen). De agent leest hem uit de omgeving, print hem nooit,
   zet hem niet in een bestand of commit en geeft hem niet door aan andere diensten
   (`STITCH_POLICY.md`, `CLAUDE.md` §3.1). Ontbreekt de variabele (bijvoorbeeld in een omgeving
   buiten Windows), dan stopt de agent het ontwerpwerk en meldt hij dat; hij verzint geen layout.
4. **Strijd met de standaard.** `CLAUDE.md` Chapter 4 noemt Claude Design als standaard voor
   layouts. Voor de mobiele app geldt de opdracht van de operator (MOB-4: Stitch). Het aanpassen
   van `CLAUDE.md` zelf is een policyvoorstel (Chapter 11) en is in deze ronde niet gedaan.

#### 5.20.10 Open punten

| # | Punt | Wie beslist |
|---|---|---|
| M1 | Mogen rapportages en het btw-overzicht alleen lezen in de app (P2-2, P2-3)? Dat verruimt "kerncijfers" in `CLAUDE.md` §0.8 | **Besloten** 20-10-2026 (MOB-5, `docs/BESLUITEN.md`) |
| M2 | Fiscaal besluit over het bewaarstuk en de tekst over het origineel, in het bijzonder voor contante kassabonnen (P1-S1, P1-S7) | Onderzoek, `docs/BESLUITEN-FISCAAL.md` |
| M3 | DPIA voor scannen, chat en biometrie | Operator (uitvoering: onderzoek). Concept-opzet 05-11-2026: [`docs/archief/DPIA-MOBIEL.md`](docs/archief/DPIA-MOBIEL.md) §2–§7 (besluit operator nodig, §13) |
| M4 | Telecommunicatiewet-verplichtingen van de chat; CRA-productcategorie en SBOM | Juridisch onderzoek. Toets 05-11-2026: [`docs/archief/DPIA-MOBIEL.md`](docs/archief/DPIA-MOBIEL.md) §8–§10 (CRA-data geverifieerd; chat als communicatiedienst nog **ONBEKEND**) |
| M5 | P3-onderdelen en iOS | Operator, per onderdeel |
| M6 | Google Play-gegevens van de concurrentie (beoordelingen, Android-functies) | **ONBEKEND**; opnieuw proberen bij een volgende ronde |
| M7 | Geldt besluit LOCK (vergrendelen na 15 minuten) ook voor de telefoon (P1-T2)? | **Besloten** 20-10-2026 (LOCK-2, `docs/BESLUITEN.md`) |

#### 5.20.11 Werkomgevingsidentiteit en koppeling (besluit MT-6, 25-10-2026)

Sinds besluit MT-1 (`docs/BESLUITEN.md` §51) is de werkomgeving de tenant. Elke installatie heeft daarom een
**werkomgevingsidentiteit**: een stabiele uuid en een naam (`praktijk`-tabel, migratie 180; lokaal werkomgeving 1,
standaardnaam "Lokale werkomgeving"). De telefoon is aan één werkomgeving gekoppeld en mag niet stilzwijgend van werkomgeving wisselen.
De uuid is **geen geheim en geen beveiligingsanker**: hij staat in de QR en in het koppelantwoord. De controle op een andere
werkomgeving is een bescherming tegen vergissingen (verkeerde computer, oude wachtrij), geen bescherming tegen een aanvaller; het
vertrouwensanker van de koppeling blijft de QR met het vastgezette TLS-certificaat en het eenmalige token (voorheen ADR-0016).
Gegevens op de telefoon die bij een koppeling horen (wachtrij, postvak) worden bij ontkoppelen, intrekken en bij een
werkomgevingswissel gewist; een **onbekende** vorige werkomgeving telt als een andere werkomgeving (G3: onbekend wordt nooit "dezelfde").

| # | Eis | Acceptatiecriterium |
|---|---|---|
| PK1 | De desktop toont de werkomgevingsnaam en de uuid op de bestaande instellingenpagina van de werkomgevingsmodus en laat de eigenaar de naam wijzigen (1–120 tekens) | Wijzigen schrijft een auditregel; een andere rol krijgt de bestaande Nederlandse rechtenfout; een lege of te lange naam wordt geweigerd met een Nederlandse melding |
| PK2 | De koppel-QR en het koppelantwoord bevatten de echte werkomgevingsnaam en de `praktijk_uuid`; de vaste naam "Boekhouder" bestaat niet meer | Een QR van protocolversie zonder uuid wordt door de telefoon geweigerd met de melding de desktop bij te werken |
| PK3 | De telefoon bewaart de `praktijk_uuid` en toont de werkomgevingsnaam op de bestaande informatieplaatsen (onboarding, overzicht, instellingen) | De getoonde naam is de naam uit het laatste koppelantwoord of de laatste samenvattingen van dezelfde werkomgeving |
| PK4 | Opnieuw koppelen aan een desktop met een **andere** `praktijk_uuid` vraagt een uitdrukkelijke bevestiging ("andere werkomgeving koppelen"); zonder bevestiging blijft de oude koppeling staan | Dezelfde uuid koppelt zonder extra vraag; een andere uuid toont de bevestigingsdialoog met beide werkomgevingsnamen; annuleren wijzigt niets |
| PK5 | De bevestiging gebruikt de bestaande dialoogcomponent; de toestand is nieuw en valt onder STITCH-1/MOB-4 | Het Stitch-ontwerp ontbreekt nog (`STITCH_API_KEY` niet beschikbaar op 25-10-2026); openstaand punt in `VOORTGANG.md` |
| PK6 | Export en back-up bevatten de werkomgevingsidentiteit, zodat een herstel of een uitwijk de werkomgeving herkent | De logische export per werkomgeving uit de gedeelde clouddatabase (`CloudOpslag::exporteer_praktijk`, MT-14a) toont uuid en naam in het manifest; de back-up is een kopie van de hele lokale database en bevat de tabel `praktijk`; de **lokale** volledige export (I11) laat `praktijk`, `gebruiker`, `praktijk_auditlog` en `cloud_binding` als installatiestaat weg en noemt de werkomgevingsidentiteit nog niet in haar manifest: dat deel blijft `ONTWERP` (openstaand punt in `VOORTGANG.md` §4.94) |
| PK7 | **Cloudbinding** (besluit MT-12; de relayroute is op 28-11-2026 vervallen met RELAY-REMOVED-1 en de directe cloudroute staat in `docs/CLOUD-SYNC-IMPLEMENTATIEPLAN.md`): alleen de eigenaar koppelt de lokale werkomgeving aan één cloudwerkomgeving. Het eerste apparaat maakt de cloudwerkomgeving aan (de relay kiest het cloud-id; de lokale uuid blijft lokaal, MT-2); een volgend apparaat toont een aanvraag, een bevoegd apparaat geeft een ondertekende apparaatgrant voor één administratie (rol eigenaar, boekhouder of accountant) en het nieuwe apparaat voegt zich bij dezelfde cloudwerkomgeving. Eén binding per installatie; een andere binding alleen na uitdrukkelijk vervangen; ontkoppelen is lokaal en laat de relay ongemoeid | Vastleggen, vervangen en verwijderen van de binding schrijven in dezelfde transactie een regel in het auditlog van de werkomgeving (migratie 181, alleen lokaal); de passkey-aanmelding gebeurt in de webview en levert alleen een sessietoken van 15 minuten aan de Rust-laag; sync blijft uit (MT-11). Gebouwd als use-cases, Tauri-commando's en contracten (`docs/CLOUD-SYNC-IMPLEMENTATIEPLAN.md` §6.8); het scherm is `ONTWERP` tot er een Stitch-ontwerp is (STITCH-1); een echte passkey-aanmelding en de Windows-sleutelkluis zijn niet getest (`VOORTGANG.md` §4.94) |
| PK8 | **Accountant over werkomgevingsgrenzen** (besluit MT-13; de relayroute is op 28-11-2026 vervallen met RELAY-REMOVED-1): een professional van werkomgeving B bereikt een administratie van werkomgeving A via een lidmaatschap `lid` in A (uitgenodigd door een eigenaar van A en door de professional zelf aanvaard) plus een apparaatgrant per administratie met de rol `accountant` of `boekhouder`; zijn installatie blijft aan B gebonden en er ontstaat geen gebruiker over werkomgevingsgrenzen in de boekhouddatabase | Intrekken van het lidmaatschap in A weigert al zijn apparaten in A, terwijl hetzelfde apparaat in B doorwerkt; de stroom is end-to-end tegen de echte HTTP-relay getest op MySQL 8.4.11 (`crates/boekhoud-infra/src/tests_relay_client_http.rs`) en door de use-cases heen (`crates/boekhoud-app/src/tests_cloudbinding.rs`); zie ook `docs/ACCOUNTANT-BOEKHOUDER-FO.md` §10.4 |
| PK9 | **Korte code via de koppeldienst** (K11-KORT-1 t/m 5, 15-11-2026): klant en professional koppelen ook met een code van 8 tekens via `server/koppel`; de klant keurt de deelname goed (weigeren zet de code weer open), de bevestiging en het dossier gaan alleen na een klik van de klant (I7), een dossier wordt pas ingelezen na de telefonische vergelijking van de professional. De lange code en het bestand blijven | `docs/KOPPELDIENST-PRAKTIJK-FO.md` §7; desktoptests `praktijk_kort_*`, Vitest `praktijk-kort.test.tsx` (`VOORTGANG.md`, sectie K11) |

#### 5.20.12 Inzicht onderweg: 28 alleen-lezen inzichten en de 2FA-code vooraan (MOB-6, 05-11-2026; uitgebreid 19-11-2026 en 27-11-2026)

**Status:** gebouwd 05-11-2026 in `apps/mobiel`; de computerkant staat in
`crates/boekhoud-app/src/koppeling_mobiel.rs` en de leesroutes in `apps/desktop/src-tauri/src/koppeling.rs`.
Het besluit staat in `docs/BESLUITEN.md` §86.

De mobiele app blijft een metgezel (`CLAUDE.md` §0.8): geen boekhoudkern, geen schrijfrecht, geen
verzending. Binnen die grens toont het scherm **Meer** de inzichten die de desktop al heeft, elk met
de peildatum van de computer. De telefoon rekent niets; de computer past de rechtenmatrix toe en legt
elke lezing in het auditlog vast. Een rol met alleen eigen gegevens krijgt geen totalen of volledige
lijsten: de computer antwoordt met `geweigerd` en noemt de module.

| # | Inzicht | Bron op de computer | Wat de telefoon toont |
|---|---|---|---|
| 1 | Openstaand debiteuren | dashboard (`OuderdomKaart`) | totaal, ouderdomsklassen en aantal relaties; doorklik naar de ouderdomsanalyse per klant |
| 2 | Openstaand crediteuren | dashboard | idem voor leveranciers |
| 3 | Btw-stand en deadline | dashboard en `BtwOverzicht` | tijdvak, te betalen of terug te vragen, uiterste datum en rubrieken (MOB-5) |
| 4 | Recente activiteit | dashboard (`activiteit`) | de laatste wijzigingen, toegestaan en geweigerd; zonder recht een eerlijke melding |
| 5 | Betaling zonder inkoopfactuur | signaleringen | bedrag, datum, tegenpartij en de vraag die op de computer moet worden beantwoord |
| 6 | Mogelijk dubbele betaling | signaleringen | idem |
| 7 | Mogelijk dubbele inkoopfactuur | signaleringen | idem |
| 8 | Proefbalans | `proefbalans` | regels met debet, credit en saldo, totalen en `in balans` |
| 9 | Journaal | `journaal` | posten van een maand, met regels, totalen en of de periode gesloten is |
| 10 | Perioden | `perioden` | per jaar de maanden open of afgesloten, met het aantal boekingen |
| 11 | Jaarwerkcontrole | `jaarwerkcontrole` | de open punten vóór het afsluiten; wat niet gecontroleerd kon worden staat er eerlijk bij |
| 12 | Verkoopfacturen | `facturen` | concepten en definitieve facturen met betaalstatus |
| 13 | Offertes | `offertes` | nummer, afnemer, geldigheid, status en totaal |
| 14 | Inkoopfacturen | `inkoopfacturen` | leverancier, nummer, vervaldatum, totaal en betaalstatus |
| 15 | Vaste activa | `activa` | beheernummer, aanschafdatum, boekwaarde en aandachtspunten |
| 16 | Urenregistratie | `uren_overzicht` | uren en het urencriterium met de bron en status van de parameter |
| 17 | VIES-status | `relaties` | per relatie met een btw-id de laatste controle en de uitkomst |
| 18 | Rekeningschema | `rekeningschema` | nummer, naam, soort, RGS-code en of de rekening actief is |
| 19 | Btw-codes | `btw_codes` | code, tarief, rubriek, categorie en geldigheidsdata |
| 20 | Bedrijfsgegevens | `bedrijfsgegevens` | naam, adres, KvK, btw-id, IBAN en e-mail |
| 21 | Bankrekeningen en aansluiting | `bankrekeningen` | IBAN, laatst bekend saldo, grootboeksaldo, verschil en of het aansluit; privérekeningen bestaan voor de telefoon niet |
| 22 | Beginposten | `beginposten` | openstaand debiteuren en crediteuren en de posten zelf |
| 23 | Memoriaal | `memoriaal_overzicht` | bewaarde concepten en boekingssjablonen |
| 24 | Relaties | `relaties` | klanten en leveranciers met contactgegevens en VIES-status |
| 25 | Zoeken in het dossier | relaties, facturen, offertes en inkoopfacturen | één zoekveld over alle vier; een geweigerde lijst wordt als onvolledig gemeld |
| 26 | Contracten (sinds 19-11-2026, CONTRACT-MOB-1) | `contracten` | wederpartij, status, einddatum, uiterste opzegdatum, bedrag en signalen; alleen lezen |
| 27 | Documenten (sinds 19-11-2026, DOC-TOEGANG-5) | `documenten` | alleen de documenten die de computer voor dit apparaat vrijgeeft, zonder bytes |
| 28 | Resourceplanning (sinds 27-11-2026, RESOURCEPLANNING-MOB-1) | `resourceplanning` | per medewerker capaciteit, competenties, weekbezetting en overbezetting, met de peildatum; alleen lezen |

**De 2FA-code vooraan.** 2FA is een van de drie kerntaken (MOB-1). De code staat in het midden van de
navigatie met een gevuld vlak en als **snelcode** bovenaan het Overzicht. De snelcode vraagt met de
biometrische grendel eerst om ontgrendeling (nooit stil bij het openen van de app), verbergt de code
zodra de app naar de achtergrond gaat en toont niets als `FLAG_SECURE` niet echt aan staat. **Een tik
op de code zelf kopieert haar** (zowel op de snelcodekaart als op het codesscherm), naast de
kopieerknop. Kopiëren gaat via het bestaande klembord met wissen na 30 seconden (P1-T4). De volledige codepagina blijft
bereikbaar voor toevoegen, verwijderen en de hersteluitleg (P1-T3). Het codesscherm toont eerst een
neutrale wachtstand (`Schermbeveiliging instellen…`) en nooit een rode fout voordat de native kant
heeft geantwoord. Zonder administratie blijven `Instellingen` en het blok `Snel naar` op Meer
bereikbaar. Een detail begint bovenaan met de focus op de kop; terugkeer herstelt de hubpositie en de
rijfocus. Tijdens het zoeken toont de telefoon een laadstand in plaats van "Niets gevonden", en
interne auditcodes en statussen staan in het Nederlands op het scherm.

**Wat er niet is.** Geen knop die iets opslaat, goedkeurt, betaalt, exporteert of verstuurt; geen
tweede rekenkern; geen opslag van de inzichten op de telefoon. Een schrijfhandeling vanaf de telefoon
vraagt een eigen besluit en ontwerp.

#### 5.20.13 Vijftig metgezelfuncties: zoeken, ordenen, leeshulp en diagnostiek (MOB-50-1, 18-11-2026)

**Status:** gebouwd 18-11-2026 in `apps/mobiel`; het volledige ontwerp met acceptatiecriteria en bewijs
staat in [`docs/MOBIEL-50-FEATURES-FO.md`](MOBIEL-50-FEATURES-FO.md). Het besluit staat in
[`docs/BESLUITEN.md`](BESLUITEN.md) onder `## NIEUW. Vijftig metgezelfuncties`.

De operator vroeg vijftig aanvullingen die nog niet in de app zaten. Zij blijven binnen de metgezel:
lezen, zoeken, ordenen, scannen, 2FA en chatten. De app boekt niets, verstuurt geen aangifte of factuur
en krijgt geen tweede rekenkern. De vijftig vallen in zeven groepen:

| Groep | Aantal | Wat erbij kwam |
|---|---|---|
| Overzicht | 10 | trend bij het resultaat, bedragen verbergen, alle scans met zoeken/filteren/sorteren, scandetail, meelopende tijd, snelcodekeuze, foutcode kopiëren |
| Meer | 5 | schermen zoeken, alleen aandacht, vastzetten, recent bekeken, groepen inklappen |
| Scannen | 8 | tips, kwaliteitsindicatie, wachtrij sorteren en omvang, inbox verversen/zoeken/per dag, foutcode kopiëren |
| Codes | 7 | zoeken, sorteren, groeperen, afdekken, bulk-import, handmatige invoer, kopieerbevestiging |
| Meldingen | 6 | zoeken, filteren op ernst en categorie, sorteren, uitstelpresets, melding kopiëren |
| Hub | 10 | wachtwoord tonen/verbergen, Enter om in te loggen, meldingen dempen, reageren, bewerken, verwijderen, kopiëren, dagkoppen, alleen ongelezen en een nieuw gesprek starten |
| Instellingen en app | 12 | tekstgrootte, regelafstand, diagnostiek en rapport kopiëren, hulp, weergave terugzetten, sneltoetsen, wachtrijteller, offlinebalk, naar boven, dubbeltik, changelog |

**Grens en bewijs.** De telefoon rekent geen boekhoudkundig bedrag uit; de trend vergelijkt alleen twee
exacte teksten van de computer en de scankwaliteit kijkt alleen naar tekst, formaat en pagina's. Het
diagnostiekrapport bevat geen bedragen, namen, administraties, tokens of sleutels. In de sessie van
18-11-2026 zijn `tsc`, eslint, 283 Vitest-tests en de Vite-build groen; de Android-APK is niet gebouwd
omdat de SDK en NDK op die machine ontbreken. De Hub-acties zijn tegen een `fetch`-stub getest; een
echte Hub-server, een echte telefoon en de APK zijn **NIET UITGEVOERD**, niet "geslaagd".

#### 5.20.14 Tweede reeks van vijftig metgezelfuncties: commandopalet, inbox, bulk en leesbaarheid (MOB-50-2, 18-11-2026)

**Status:** gebouwd 18-11-2026 in `apps/mobiel`; het volledige ontwerp met acceptatiecriteria en bewijs
staat in [`docs/MOBIEL-50-FEATURES-2-FO.md`](MOBIEL-50-FEATURES-2-FO.md). Het besluit staat in
[`docs/BESLUITEN.md`](BESLUITEN.md) onder `## NIEUW. Tweede reeks metgezelfuncties`.

De tweede reeks blijft binnen dezelfde grens: lezen, zoeken, ordenen, scannen, 2FA en chatten. De
telefoon rekent geen boekhoudkundig bedrag uit en schrijft geen boeking. De vijftig vallen in zes
groepen:

| Groep | Aantal | Wat erbij kwam |
|---|---|---|
| Overzicht en appbreed | 11 | commandopalet (Alt+K), Vandaag-kaart, alles verversen, verouderde cijfers, administraties zoeken en recent, naam kopiëren, scrollpositie per tab, wachtrij openen, teller op de bel, scan-id kopiëren |
| Scannen | 8 | filter op documenttype en uitkomst, inbox sorteren, kwaliteit per regel, scanblad, dubbele bon melden, wachtrij per administratie, alles opnieuw proberen |
| Codes | 7 | vastzetten, eigen volgorde, dubbele code melden, alle codes wissen, account kopiëren, verloopt bijna, accountnamen verbergen |
| Meldingen | 6 | bulk uitstellen en vlag, open/opgelost, vandaag opvolgen, eigen uitsteldatum, vorige/volgende |
| Hub | 10 | alleen ongelezen, dempen, emoji-reactie, bewerken, verwijderen, kopiëren, datumscheidingen, nieuwe-berichtenlijn, concept bewaren, nieuw gesprek |
| Instellingen | 8 | compacte weergave, hoog contrast, welkomstuitleg opnieuw, voorkeuren kopiëren en wissen, sneltoetsen, tekstgewicht, nul als streepje |

**Grens en bewijs.** De Vandaag-kaart toont alleen wat de computer al berekende; het commandopalet en
de Hub-acties gebruiken de bestaande lees- en chatroutes. Concepten staan alleen op het toestel. In de
sessie van 18-11-2026 zijn `tsc`, eslint, **288 Vitest-tests in 32 bestanden** en de Vite-build groen;
de Android-APK is niet gebouwd omdat de SDK en NDK op die machine ontbreken. Dat is **NIET UITGEVOERD**.
Het Stitch-ontwerp (negen schermen, acht geaccepteerd met kanttekeningen en één afgekeurd) staat in
`design/REVIEW.md` §236.

#### 5.20.15 Derde reeks van vijftig metgezelfuncties: persoonlijk, toegankelijk en beheerbaar (MOB-50-3, 18-11-2026)

**Status:** gebouwd 18-11-2026 in `apps/mobiel`; het volledige ontwerp met acceptatiecriteria en bewijs
staat in [`docs/MOBIEL-50-FEATURES-3-FO.md`](MOBIEL-50-FEATURES-3-FO.md). Het besluit staat in
[`docs/BESLUITEN.md`](BESLUITEN.md) onder `## NIEUW. Derde reeks metgezelfuncties`.

De derde reeks blijft binnen dezelfde grens: lezen, zoeken, ordenen, scannen, 2FA en chatten. De
telefoon rekent geen boekhoudkundig bedrag uit en schrijft geen boeking. De vijftig vallen in zes
groepen:

| Groep | Aantal | Wat erbij kwam |
|---|---|---|
| Appbreed en persoonlijk | 9 | starttabblad, recente en vaste paletkeuzes, focusmodus, grote aanraakdoelen, altijd zichtbare focusring, `?`-sneltoetsenblad, extra tabbladsneltoetsen, bedragen tijdelijk tonen |
| Overzicht en Meer | 11 | snelle acties, sinds vorige bezoek, laatste activiteit, stil verversen, favorietenfilter, vastgezette volgorde, schermen verbergen, recente schermen wissen, laatst bekeken openen, groepstellers, zoekgeschiedenis |
| Scannen | 10 | scannotities, scanfavorieten, eigen inboxfilters, per maand groeperen, op kwaliteit sorteren, wachtrij zoeken en filteren, automatisch versturen pauzeren, dubbele inboxregel, zoeken in notities |
| Codes en Meldingen | 10 | codes automatisch verbergen, op verloop sorteren, groepen inklappen, volgorde herstellen, opgeslagen meldingsfilters, per categorie groeperen, op titel sorteren, alles in het filter gelezen, context kopiëren, categorie-tellers |
| Hub | 8 | gesprekken vastzetten en verbergen, zoeken in een gesprek, naar eerste ongelezen springen, concept wissen, verzenden opnieuw proberen, ruimtes zoeken, ongelezen eerst |
| Hulp | 2 | hulp doorzoeken, onderwerpchips met alles uit- en inklappen |

**Grens en bewijs.** De nieuwe bediening is lokaal of gebruikt de bestaande lees- en chatroutes. Het
starttabblad, de notities, favorieten, filters en verborgen schermen staan alleen op het toestel. In
de sessie van 18-11-2026 zijn `tsc`, eslint, **305 Vitest-tests in 36 bestanden** en de Vite-build
groen; de Android-APK is niet gebouwd omdat de SDK en NDK op die machine ontbreken. Dat is **NIET
UITGEVOERD**. Het Stitch-ontwerp (tien schermen, alle tien geaccepteerd met kanttekeningen) staat in
`design/REVIEW.md` §238.

#### 5.20.16 Vierde reeks van vijftig metgezelfuncties: profielen, tags, notities en filters (MOB-50-4, 19-11-2026)

**Status:** gebouwd 19-11-2026 in `apps/mobiel`; het volledige ontwerp met acceptatiecriteria en bewijs
staat in [`docs/MOBIEL-50-FEATURES-4-FO.md`](MOBIEL-50-FEATURES-4-FO.md). Het besluit staat in
[`docs/BESLUITEN.md`](BESLUITEN.md) onder `## NIEUW. Vierde reeks metgezelfuncties`.

De vierde reeks blijft binnen dezelfde grens: lezen, zoeken, ordenen, scannen, 2FA en chatten. De
telefoon rekent geen boekhoudkundig bedrag uit en schrijft geen boeking. De vijftig vallen in acht
groepen:

| Groep | Aantal | Wat erbij kwam |
|---|---|---|
| Instellingen en app | 9 | weergaveprofielen, voorkeuren importeren, per groep wissen, opslaggebruik, automatisch bedragen verbergen, sneltoetsen uitzetten, thema snel wisselen, koppelingsgegevens en appregel kopiëren |
| Overzicht | 7 | kerncijfers kiezen, signalen filteren, meldingsteller per ernst, scanzoekgeschiedenis, laatste scan openen, openstaande posten, scans per maand |
| Scannen | 9 | zoeken op scan-id, eigen tags, tagfilter, notitie kopiëren, wachtrij op grootte of naam sorteren, 10-MB-waarschuwing, favorieten wissen, wachtrij per administratie |
| Codes | 4 | codelabels, label-filter, aantal per dienst, dienstnaam kopiëren |
| Meldingen | 6 | administratiefilter, per ernst groeperen, op categorie sorteren, lokale notitie, ster in detail, notitie kopiëren |
| Hub | 7 | conceptenoverzicht, alle concepten wissen, filter op vastgezet, zoeken in laatste bericht, ruimtefilter live/afgelopen, sorteren op deelnemers, naar laatste bericht |
| Hulp | 5 | FAQ-favorieten, favorietenfilter, antwoord kopiëren, zoekgeschiedenis, categorie onthouden |
| Overige bediening | 3 | start en toegankelijkheid terugzetten, schermnaam kopiëren, sneltoetsen kopiëren |

**Grens en bewijs.** De nieuwe bediening is lokaal of gebruikt de bestaande lees- en chatroutes.
Profielen, tags, labels, notities, favorieten en zoekgeschiedenis staan alleen op het toestel. De
import accepteert alleen bekende `boekhouder.*`-sleutels en slaat tokens, sleutels en chatconcepten
over. In de sessie van 19-11-2026 zijn `tsc`, eslint, **314 Vitest-tests in 39 bestanden** en de
Vite-build groen; de Android-APK is niet gebouwd omdat de SDK en NDK op die machine ontbreken. Dat is
**NIET UITGEVOERD**. Het Stitch-ontwerp (tien schermen, alle tien geaccepteerd met kanttekeningen)
staat in `design/REVIEW.md` §239.

#### 5.20.17 Vijfde reeks van vijftig metgezelfuncties: controle, onderhoud en uitleg (MOB-50-5, 19-11-2026)

**Status:** gebouwd 19-11-2026 in `apps/mobiel`; het volledige ontwerp met acceptatiecriteria en bewijs
staat in [`docs/MOBIEL-50-FEATURES-5-FO.md`](MOBIEL-50-FEATURES-5-FO.md). Het besluit staat in
[`docs/BESLUITEN.md`](BESLUITEN.md) onder `## NIEUW. Vijfde reeks metgezelfuncties`.

De vijfde reeks blijft binnen dezelfde grens: lezen, zoeken, ordenen, scannen, 2FA en chatten. De
telefoon rekent geen boekhoudkundig bedrag uit en schrijft geen boeking. De vijftig vallen in zeven
groepen:

| Groep | Aantal | Wat erbij kwam |
|---|---|---|
| Verbinding en toegankelijkheid | 10 | verbindingsdiagnose, laatste controle, controlelog, foutcode kopiëren, hulp bij fout, klembord automatisch wissen, toegankelijkheidsvoorbeeld, sneltoetsen zoeken/filteren/tellen |
| Scannen | 10 | kwaliteitsfilter, zoekmarkering, tag hernoemen/verwijderen/tellen, groep opnieuw proberen/wissen, sorteren op foutcode, favorieten bovenaan, scan-id in de lijst |
| Codes | 5 | import uit tekstbestand, labelsuggesties, aantal labels, alle labels wissen, laatst gekopieerd |
| Meldingen | 8 | filter met notitie, bulk notities wissen, sorteren/groeperen per administratie, bulk ongelezen, notitie doorzoeken, volgende ongelezen, ongelezen per administratie |
| Hub | 7 | ruimte ongelezen, ruimte dempen, alleen ongelezen ruimtes, ongelezen eerst, zoekgeschiedenis, zoekmarkering, gesprek-info |
| Overzicht | 5 | kerncijfervolgorde, eerste signaal openen, wachtrij per administratie, meldingen per categorie, scanzoekgeschiedenis wissen |
| Hulp en vergrendeling | 5 | foutcodes, foutcodes filteren, hulpzoekgeschiedenis wissen, vergrendeltijd op het slot, koppelstatus op het slot |

**Grens en bewijs.** De nieuwe bediening is lokaal of gebruikt de bestaande lees- en chatroutes.
Notities, labels, zoekgeschiedenis, het controlelog en de klembordkeuze staan alleen op het toestel.
In de sessie van 19-11-2026 zijn `tsc`, eslint, **322 Vitest-tests in 40 bestanden** en de Vite-build
groen; de Android-APK is niet gebouwd omdat de SDK en NDK op die machine ontbreken. Dat is **NIET
UITGEVOERD**. Het Stitch-ontwerp (tien schermen, alle tien geaccepteerd met kanttekeningen) staat in
`design/REVIEW.md` §244.

#### 5.20.18 Zesde reeks van vijftig metgezelfuncties: nachtmodus, selecties en herstel (MOB-50-6, 19-11-2026)

**Status:** gebouwd 19-11-2026 in `apps/mobiel`; het volledige ontwerp met acceptatiecriteria en bewijs
staat in [`docs/MOBIEL-50-FEATURES-6-FO.md`](MOBIEL-50-FEATURES-6-FO.md). Het besluit staat in
[`docs/BESLUITEN.md`](BESLUITEN.md) onder `## NIEUW. Zesde reeks metgezelfuncties`.

De zesde reeks blijft binnen dezelfde grens: lezen, zoeken, ordenen, scannen, 2FA en chatten. De
telefoon rekent geen boekhoudkundig bedrag uit en schrijft geen boeking. De vijftig vallen in negen
groepen:

| Groep | Aantal | Wat erbij kwam |
|---|---|---|
| Instellingen | 5 | nachtmodus-schema, start/eindtijd, nu forceren en status |
| Scannen | 10 | metadata/scan-id/kwaliteit/notitie, snelle tag, selectiemodus, alles selecteren, bulkfavoriet, favorieten- en notitieteller |
| Codes | 5 | selectiemodus, alles selecteren, bulklabel, bulk vastzetten en losmaken |
| Meldingen | 9 | uitstel ongedaan, filter/sortering uitstel, bulksterren, alles selecteren, archief terug, notitiefilter en notities wissen |
| Hub | 11 | online deelnemers, roltelling, ruimte-info, slug en aantal kopiëren, deelnemers zoeken, alles/ruimte gelezen, zoekgeschiedenis wissen, ongelezen totaal en gesprek-info |
| Overzicht | 4 | activiteitenlijst en -kopie, signaal per soort openen, btw-tijdvak kopiëren |
| Scannen-filters | 3 | tagfilter, kwaliteitsfilter en wachtrij-administratiefilter wissen |
| Vergrendeling | 2 | nu vergrendelen en bij achtergrond vergrendelen |
| Overig | 1 | wachtrijmetadata kopiëren |

**Grens en bewijs.** De nieuwe bediening is lokaal of gebruikt de bestaande lees- en chatroutes.
Notities, labels, zoekgeschiedenis, selecties en het nachtmodus-schema staan alleen op het toestel.
De Hub toont alleen online deelnemers; het totale aantal komt uit `participant_count`. In de sessie
van 19-11-2026 zijn `tsc`, eslint, **325 Vitest-tests in 41 bestanden** en de Vite-build groen; de
Android-APK is niet gebouwd omdat de SDK en NDK op die machine ontbreken. Dat is **NIET UITGEVOERD**.
Het Stitch-ontwerp (tien schermen, alle tien geaccepteerd met kanttekeningen) staat in
`design/REVIEW.md` §245.

#### 5.20.19 Zevende reeks van vijftig metgezelfuncties: beheer, geschiedenis en kopieeracties (MOB-50-7, 19-11-2026)

**Status:** gebouwd 19-11-2026 in `apps/mobiel`; het volledige ontwerp met acceptatiecriteria en bewijs
staat in [`docs/MOBIEL-50-FEATURES-7-FO.md`](MOBIEL-50-FEATURES-7-FO.md). Het besluit staat in
[`docs/BESLUITEN.md`](BESLUITEN.md) onder `## NIEUW. Zevende reeks metgezelfuncties`.

De zevende reeks blijft binnen dezelfde grens: lezen, zoeken, ordenen, scannen, 2FA en chatten. De
telefoon rekent geen boekhoudkundig bedrag uit en schrijft geen boeking. De vijftig vallen in zeven
groepen:

| Groep | Aantal | Wat erbij kwam |
|---|---|---|
| Instellingen | 5 | kwaliteitsdrempel, ontgrendelgeschiedenis tonen/wissen, klembord nu wissen, alle zoekgeschiedenissen wissen |
| Scannen | 12 | presets verwijderen/hernoemen/overschrijven, tag vastzetten en met bevestiging verwijderen, wachtrij hervatten om een tijd, 24-uursmelding, type-/uitkomst-/groeperingfilter wissen, tagteller, wachtrijstatus kopiëren |
| Codes | 7 | label hernoemen/verwijderen, bulklabel wissen, labelfilter wissen, alles losmaken, aantal vastgezet, dienst+account kopiëren |
| Meldingen | 8 | filters verwijderen/hernoemen, zoekgeschiedenis, melding-id kopiëren, bulk-uitstel ongedaan, alle filters wissen, selectie omkeren |
| Hub | 8 | gesprekszoekgeschiedenis, onderwerp/status/deelnemer/online-aantal/rollen kopiëren, deelnemersaantal kopiëren |
| Overzicht | 7 | activiteit op module/resultaat filteren en sorteren, signaal-id en signaal kopiëren, btw-status en openstaand kopiëren |
| Hulp | 3 | bekeken vragen, de geschiedenis wissen en het aantal bekeken vragen |

**Grens en bewijs.** De nieuwe bediening is lokaal of gebruikt de bestaande lees- en chatroutes. De
kwaliteitsdrempel is een lokale indicatie; de computer beoordeelt de scan zelf. De
ontgrendelgeschiedenis bewaart alleen geslaagde ontgrendelingen. In de sessie van 19-11-2026 zijn
`tsc`, eslint, **327 Vitest-tests in 42 bestanden** en de Vite-build groen; de Android-APK is niet
gebouwd omdat de SDK en NDK op die machine ontbreken. Dat is **NIET UITGEVOERD**. Het Stitch-ontwerp
(tien schermen, alle tien geaccepteerd met kanttekeningen) staat in `design/REVIEW.md` §246.

#### 5.20.20 Achtste reeks: begrensde schrijfacties, 25 leesfuncties en WebRTC (MOB-50-8, 19-11-2026)

**Status:** **gedeeltelijk gebouwd**. Het volledige scope- en leveringsdocument staat in
[`docs/MOBIEL-50-FEATURES-8-FO.md`](docs/MOBIEL-50-FEATURES-8-FO.md); het besluit in
[`docs/BESLUITEN.md`](docs/BESLUITEN.md) onder `MOB-50-8`.

De operator heeft de alleen-lezen grens van de mobiele metgezel losgelaten voor een begrensde lijst.
De telefoon krijgt **geen** boekhoudkern en geen rechtstreekse databasetoegang: elke schrijfactie gaat
over het ondertekende koppelprotocol naar de bestaande use-case op de computer. De computer past de
rechtenmatrix toe (`Handeling::Schrijven`), valideert de invoer en schrijft een auditregel. De
telefoon rekent geen bedrag uit (I1–I5) en verstuurt, betaalt, sluit geen periode af en wijzigt geen
rechten of sleutels (I6, I7). De eerste vier schrijf routes zijn **gebouwd**: een nieuwe CRM-relatie,
een relatie wijzigen, een relatie zonder facturen/concepten verwijderen en het boeken van een bon of
inkoopfactuur, alle met een mobiel formulier. De overige 21 schrijvende en 25 lezende functies staan
met status in het FO-document; wat **NIET GEBOUWD** is, is niet als bestaand gemeld.

**Uitbreiding ACC-B12b-MOBIEL (besluit operator, sectie *Beslissingen vier aanvulstromen* in
`docs/BESLUITEN.md`).** De klant mag vragen van de accountant (`docs/ACCOUNTANT-BOEKHOUDER-FO.md` §15) ook op de
telefoon beantwoorden. Dit hoort bij de lijst van MOB-50-8 en gaat over dezelfde ondertekende route naar de
bestaande use-case op de computer, met rechtencontrole en auditregel; de telefoon boekt niets. **Gebouwd:** de
routes op de computer (`GET …/vragen`, `POST …/vragen/{vraag_id}/antwoord`). **NIET GEBOUWD:** het scherm in de
mobiele app; dat wacht op een geaccepteerd ontwerp (`CLAUDE.md` §4.12).

**WebRTC.** Experthulp-spraak en -video bestaan al in de web- en desktopclient. De signalering loopt
via `server/chat` en accepteert alleen deelnemers van de sessie; er is geen PSTN, extern nummer of
gast. Een algemene Hub-1-op-1-belroute en een mobiel belscherm zijn **NIET GEBOUWD**. Een echt
gesprek met een TURN-server is **NIET UITGEVOERD**.

### 5.21 Module: Experthulp — hulp van een expert via chat, spraak en video (besluit EXP-1, 22-10-2026)

> **Status:** gebouwd in `server/chat` en `apps/web/src/gemeenschap` (22-10-2026), standaard **uit** en alleen met
> testsleutels tot de besluiten B2, B3 en B11. Het volledige ontwerp, met vier reviews, staat in
> [`docs/EXPERTHULP-FO.md`](docs/EXPERTHULP-FO.md); dit is een samenvatting.

- **Wat:** een hulpvrager vindt in de gids een boekhouder, accountant, belastingadviseur of andere specialist, ziet
  specialismen, kanalen, prijs incl. btw en betaalvormen, en vraagt hulp. Na acceptatie en aanwezigheid van beiden
  volgt een gratis kennismaking; beide bevestigen de match; daarna betaalt of reserveert de hulpvrager en loopt de
  door de server gemeten teller.
- **Geld:** rechtstreeks naar de Mollie- of Stripe-rekening van de organisatie van de expert; het platform houdt
  geen geld vast. Fase 1: reservering op de kaart (standaard), vooruitbetaald tegoed, achteraf met betaallink (en
  optionele aanbetaling). Fase 2 (ontworpen): betalen per blok, doorlopende machtiging. Afrekenen in hele centen,
  btw HALF_UP op één regel, nooit boven het plafond; controle achteraf bij de provider met automatische schorsing
  bij een afwijking.
- **Gesprek:** sessiechat met een eigen scannerprofiel, WebRTC met signalering via de server en tijdelijke
  TURN-gegevens; geen opname, geen schermdeling.
- **Transcript:** van elk spraak- of videogesprek maakt de app verplicht een tekstueel transcript. Elk apparaat herkent
  lokaal de eigen microfoon (Parakeet TDT 0.6B v3, pas gedownload bij gebruik); alleen tekst gaat versleuteld naar
  `server/chat`, met hashketen, verzegeling en 2 jaar bewaartermijn. Beide deelnemers lezen live mee en kunnen het na
  afloop in de sessie lezen en downloaden; een open bezwaar houdt het wissen tegen. Geen AI over de inhoud, geen bedrag
  uit een transcript een boeking in (I5, I6). Zie [`docs/experthulp/TRANSCRIPTIE-FO.md`](docs/experthulp/TRANSCRIPTIE-FO.md)
  en `docs/EXPERTHULP-FO.md` §15.5; per apparaat (ook de browser) is bevestigd in EXP-3-17 (`docs/BESLUITEN.md` §146);
  de tekst staat onder een eigen sleutel met rotatiepad (EXP-TRANS-12); de rechtsgrond, de DPIA en de eigen meting staan
  open.
- **Administratie:** toegang geven aan de expert loopt via de wizard van ACC (§5.14 en
  `docs/ACCOUNTANT-BOEKHOUDER-FO.md`), zie §5.22.
- **Niet boekhoudkundig:** Experthulp boekt niets in de administratie (I5–I7); de expert maakt zelf de factuur.

### 5.22 Module: Organisaties, gids en onboarding (besluit ORG-1, 22-10-2026)

> **Status:** gebouwd in `server/chat` en `apps/web/src/gemeenschap` (22-10-2026); de koppeling met de werkomgevingsmodus
> in de desktop hangt af van ACC (PR #277). Volledig ontwerp, met sceptische review:
> [`docs/ONBOARDING-ORGANISATIES-FO.md`](docs/ONBOARDING-ORGANISATIES-FO.md).

- **Vier soorten** in één onboarding: alleen in de gids, hulp geven via Experthulp, accountant en externe
  boekhouder (werkomgevingsmodus). Eén vraag vooraf ("Wat wil je doen?") en daarna alleen de bouwstenen die nodig zijn:
  account, tweede factor, organisatiegegevens, zeggenschap aantonen, beroep (per persoon), gidsprofiel, aanbod,
  betaalrekening, leden, werkomgevingsmodus koppelen, voorwaarden, controle en publiceren.
- **Hergebruik:** één set organisatiegegevens voor gids, specificatie en kantoorgegevens; één controlewachtrij voor
  de beheerder; één betaalrekening per organisatie; rollen eigenaar, beheerder, expert en lid via Laravel Policies.
- **Vertrouwen:** de gids toont alleen wat de beheerder heeft gecontroleerd als *gecontroleerd*; een KvK-nummer is
  pas bezet na controle; zeggenschap via een domeinadres, een brief of een telefonische controle.
- **Toegang tot de administratie via een sessie:** de wizard *Toegang geven* vooraf ingevuld (alleen lezen, 7
  dagen), met een toezegging vooraf in de sessiechat en het vergelijken van de zes cijfers in het gesprek.

### 5.23 Publieke website (besluit WEB-1, 25-10-2026)

De Nederlandstalige website waar bezoekers lezen wat Boekhouder AI doet en de software downloaden. Zij is geen deel van
het product zelf (dat is `apps/web`), maar van de centrale backend `server/backend`, en wordt in het beheerpaneel
onderhouden: teksten van de homepage, functies (met probleem, oplossing en status *Beschikbaar* of *In ontwikkeling*),
pagina's zoals de privacyverklaring, downloads per platform (Windows, macOS, Linux, Android, iOS) en contactberichten.
De website beschrijft alleen gebouwde functies als beschikbaar (I12). Uitwerking, beveiliging en open punten:
[`docs/WEBSITE-FO.md`](docs/WEBSITE-FO.md). `GENERATIE-CATALOGUS.md` groeit niet: de website genereert niets voor de
administratie van de gebruiker.

---

### 5.21 Beleggingen: aandelen, ETF's, crypto en valuta (24-10-2026)

**Doel.** De gebruiker legt zijn posities vast en ziet de waarde en het resultaat op een peildatum.
De module is een **register en waardering**, geen boekhoudkundige boeking: de app boekt niets en
koppelt de posities niet automatisch aan grootboekrekening `1770` (Effecten) of aan box 3. Die
koppeling vraagt een apart besluit, omdat de waarderingsgrondslag per doel verschilt
(bedrijfseconomisch: kostprijs of lagere marktwaarde; box 3: waarde op de peildatum 1 januari).
Voor box 3 en de toeslagen bestaat sinds BELEG-6 en BELEG-7 (`docs/BESLUITEN.md`) een **voorstel** *Beleggingen
overnemen*: de posities op 1 januari van het jaar van de rekenhulp, gewaardeerd met bewaarde koersen die hoogstens
de **koersleeftijd** van de administratie (instelling, 1 t/m 31 dagen, standaard 7, `TE VALIDEREN`) vóór de
peildatum liggen; vreemde valuta wordt als banktegoed voorgesteld (art. 5.2 lid 3 Wet IB 2001). De gebruiker keurt
per post goed; er wordt niets geboekt of verzonden.

De toeslagenrekenhulp rekent sinds TOESLAG-JAAR-1 (25-11-2026) voor **2025 of 2026** (jaarkeuze, standaard 2026; huurtoeslag 2025 met servicekosten en de basishuurformule) en neemt **partneralimentatie** mee in het toetsingsinkomen (ALIMENTATIE-1: ontvangen telt mee, betaalde alleen als aftrekpost, kinderalimentatie niet); zie `docs/TOESLAGEN-FUNCTIONEEL-ONTWERP.md` §7.

**Positie = één aankoop (lot).** Meerdere aankopen van hetzelfde fonds zijn meerdere rijen. Een
verkoop legt de verkoopdatum en -koers vast; de rij blijft als historie staan. Soorten: aandeel,
ETF, obligatie, crypto, valuta en overig.

**Bedragen en aantallen.** Aantallen en koersen hebben hoogstens acht decimalen en zijn exacte
decimale tekst, nooit een floating point (I1). De marktwaarde is `aantal × koers` zonder
tussenafronding; alleen de weergave in euro rondt HALF_UP op twee decimalen (I2). Vreemde valuta
wordt gedeeld door de ECB-referentiekoers (eenheden per euro). Ontbreekt een koers of wisselkoers,
dan blijft het bedrag **leeg** en telt de positie niet mee in het totaal; de app toont nooit nul
(G3/G4).

**Koerswaarnemingen.** Elke opgehaalde of handmatig ingevoerde koers is een aparte, onveranderlijke
waarneming met bron, valuta en peildatum. De nieuwste waarneming op of vóór de peildatum geldt. Per
bron, symbool en dag bewaart de app **één** waarneming (de eerste); intraday-wijzigingen worden niet
bewaard. Een handmatige koers is een terugval en wordt nooit stilzwijgend door een bron overschreven.
Een verouderd antwoord van de proxy (de upstream was niet bereikbaar) houdt de oude peildatum en
krijgt in het scherm het label **Verouderd**. Twee posities mogen hetzelfde ISIN hebben (aparte
loten); de app markeert dat als **waarschuwing**, niet als blokkade.

**Aanbevolen exchanges.** De gebruiker kan drie eigen links vastleggen: per slot een tekst en een
https-adres. De app toont ze bij de beleggingen, opent ze in de browser en gebruikt ze **niet** bij
de waardering. Een leeg veld wist het slot; alleen https wordt geaccepteerd. De invoer hoort bij de
administratie en is na archiveren alleen-lezen (besluit EXCHANGE-1).

**Koersalarmen (besluiten KOERSALARM-1 t/m 5, 09-11-2026).** Per open positie stelt de gebruiker een
ondergrens en/of bovengrens in, elk als koers (in de valuta van de positie) of als percentage van de
**aankoopkoers** (daling resp. stijging). Zodra een **nieuwe** koerswaarneming wordt vastgelegd
(verversen of een handmatige koers), vergelijkt de rekenkern exact: onder bij koers ≤ grens, boven bij
koers ≥ grens. Elke overschrijding geeft **één** melding in het meldingscentrum (categorie
*Koersalarmen*, standaard via alle directe kanalen, per categorie aan te passen); pas nadat een latere
koers weer binnen de grens lag, kan de zijde opnieuw afgaan en wordt de oude melding opgelost. Een
ontbrekende, verouderde of oudere koers telt niet. De tabel toont per positie *Geen alarm*, *Ingesteld*
of *Onder de ondergrens*/*Boven de bovengrens* met de grenskoers; de dialoog *Koersalarm* stelt in en
verwijdert. Er wordt niets geboekt.

**Bronnen en limieten.** De app dwingt het minimum en het dagmaximum af en bewaart de laatste
poging en de dagteller in de database, zodat een herstart de limiet niet omzeilt. De app wacht
tussen verzoeken en gebruikt één vaste, herkenbare User-Agent; er worden **geen** User-Agents
geroteerd en blokkades worden niet omzeild.

| Bron | Sleutel | Soorten | Minimum per symbool | Dagmaximum |
|---|---|---|---|---|
| Yahoo Finance (v8 chart, onofficieel) | nee | alle | 15 minuten | geen |
| ECB via Frankfurter | nee | valuta | 60 minuten | geen |
| Kraken (publieke ticker) | nee | crypto | 5 seconden | geen |
| CoinGecko (publieke API) | nee | crypto | 60 seconden | geen |
| Alpha Vantage | ja | aandeel, ETF, obligatie (USD) | 60 seconden | 25 |
| Twelve Data | ja | alle | 8 seconden | 800 |
| Finnhub | ja | aandeel, ETF, obligatie (USD) | 1 seconde | geen (60/minuut) |
| Boekhouder-koersproxy | toegangstoken | alle | 10 minuten; keuze 10/20/30/60 | geen (behalve 60/min per token) |

Yahoo is ongedocumenteerd en de voorwaarden beperken geautomatiseerd en commercieel hergebruik; de
operator heeft dit risico op 24-10-2026 aanvaard (BELEG-1). De app meldt de bron en de peildatum
altijd bij de koers. De proxy is de nette route: de backend bewaart elke koers minstens vijf
minuten en geeft een genormaliseerd antwoord; sneller dan tien minuten kan alleen met een eigen
sleutel bij een aparte bron.

**Sleutels.** Een API-sleutel van een bron staat in Referentiebeheer van Windows, nooit in de
database, een logregel of de client. Het scherm toont alleen of een sleutel is ingesteld.

**Wat niet is gebouwd.** Geen boeking, geen automatische koppeling met `1770`, geen box
3-overdracht, geen dividend- of transactieregister, geen PDF- of brokerimport, en geen
elektronische opdracht. De koersen zijn indicatief en de app verstuurt niets (I7).

**Eisen.**

| # | Eis |
|---|---|
| B1 | Een positie zonder koers op de peildatum verschijnt als *Geen koers* en telt niet mee in het totaal |
| B2 | Een ontbrekende wisselkoers geeft geen eurobedrag en een waarschuwing |
| B3 | Een tweede verversing binnen het minimum doet geen netwerkverzoek |
| B4 | Een bron met een dagmaximum stopt bij dat maximum en meldt het |
| B5 | Een sleutelbron zonder sleutel geeft een fout per positie en geen verzoek |
| B6 | Een verkeerde valuta van de bron wordt geweigerd, niet omgerekend |
| B7 | Een handmatige koers is een nieuwe waarneming en overschrijft geen bestaande |
| B8 | Een lezer ziet het overzicht maar kan niets wijzigen of verversen |
| B9 | Een verouderd proxy-antwoord toont het label **Verouderd** en de oude peildatum |
| B10 | Per bron, symbool en dag staat er hoogstens één koerswaarneming |

---

### 5.24 Module: Werkomgevingswerk — de werkruimte van de accountant en de externe boekhouder (besluit PRAKTIJK-1, 05-11-2026)

De professional beheert de dossiers van zijn klanten in één lokale werkruimte: een dossierregister
met status, rol en boekjaar; een controlelijst per rol; machtigingen; notities, contactmomenten en
tijd; sjablonen; een klantwisselaar; een werkvoorraad; een agenda met **eigen streefdatums** (geen
wettelijke termijn); signalen; een portefeuille; zoeken; een overdrachtsverslag; een dubbelcontrole;
een vergelijking van twee dossiers en een volledige export. De werkruimte staat in de versleutelde
database van de professional (migratie 201), gaat mee in de back-up en in de export, en gaat niet
naar de cloud of naar de klant. Zij telt minuten en aantallen en noemt geen bedrag; elk bedrag komt
uit de bestaande routes van de rekenkern (I5).

Een dossierpakket van een klant inlezen aan de kant van de professional bestaat nog niet
(F2881/F2882); het scherm zegt dat en toont geen verzonnen klanten. De 25 AI-functies A31–A55
schrijven alleen tekst en zijn alle K3. De werkomgevingsmodus is op elk scherm zichtbaar met een
modusbalk, een randmarkering en de documenttitel; dat is een vergissingspreventie, geen
beveiligingsgrens. Ontwerp: `docs/PRAKTIJK-WERK-FO.md`.

## 6. Platform: browser + native Windows, lokaal en cloud

### 6.1 Uitgangspunt

Het is **één** boekhoudprogramma met **twee gelijkwaardige clients** op **één** applicatiekern (business logic, rekenkundige regels, fiscale validatie). Beide clients spreken dezelfde taal en werken met hetzelfde gegevensmodel. De keuze tussen *lokaal* en *cloud* is een runtime-keuze, geen aparte productlijn.

### 6.2 De twee clients

**Status (02-11-2026): de webclient is gedeeltelijk gebouwd; de WASM-kern is `ONTWERP` (V180 in
[`docs/ROUTE-1.0.md`](docs/ROUTE-1.0.md)).** Gebouwd is één React-frontend die in de Windows-app
draait. In een gewone browser toont zij zonder cloud een lege toestand ("de clouddienst nodig") met
een link naar de cloudmodus, en de Hub. De **cloudmodus** (`#/cloud/...`, CLOUD-1 fase 2 en 3)
heeft inloggen, administraties en een deel van de boekhouding: rekeningschema, journaal, perioden,
relaties, verkoop- en inkoopfacturen, bank (CAMT), proefbalans, balans, winst-en-verlies, btw-codes,
btw-aangifte en opgaaf ICP als concept, vaste activa en leden. De cloudmodus rekent met dezelfde kern,
maar **op de server** (`crates/boekhoud-cloud-api`, besluit INT-M2), werkt niet offline en staat niet in
productie. **Inloggen bij de cloud-API (04-11-2026, PK-1 t/m PK-6, `docs/BESLUITEN.md` §76):** eerst een
passkey of, als terugval, het wachtwoord; daarna altijd een code uit een authenticator-app (of een van de
herstelcodes, die na gebruik vervalt). Met alleen de eerste factor bestaat geen sessie: de eerste factor geeft
een staptoken van vijf minuten dat geen enkele andere route opent. De tweede factor wordt de eerste keer
ingesteld met een eenmalige inrichtcode van 24 uur van de beheerder, ook na verlies van de telefoon; een
wachtwoord alleen is daarvoor niet genoeg. Vijf onjuiste codes maken één inlogstap ongeldig en per account geldt een
grens van tien tweede-factorpogingen per kwartier; de blokkade met verdubbelende wachttijd van de desktop (PK-6) gebruikt
de cloud nog niet. Schrijven in de browser vraagt een
sessie met eerste én tweede factor en opent per scherm (`kanaal.rs`, CLOUDPOORT-5 t/m -7). Een passkey toevoegen
of verwijderen vraagt een verse code. **Het inlogscherm van de webclient voor de tweede factor en passkeys is nog
niet gebouwd** (ontwerp: `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` §5.15, `design/REVIEW.md` Deel Z). Wat er per
client wel en niet is, staat in
[`docs/PARITEIT-WEB-DESKTOP-2026-10-20.md`](docs/PARITEIT-WEB-DESKTOP-2026-10-20.md) §12. De tabel
hieronder beschrijft de beoogde eindtoestand, niet de huidige stand.

| Aspect | **Webclient** | **Native Windows-client (win32)** |
|---|---|---|
| **Platform** | Moderne browsers (Edge/Chrome/Firefox/Safari); responsive; ook tablet | **Windows 10 (1809+) en Windows 11**, x64 **en** ARM64; 32-bit (x86) optioneel als *compatibility build* |
| **Runtime** | Web (HTML/CSS/JS) in browser; geen installatie | **Tauri 2** met de systeem-WebView2 voor de UI; **.NET 8 (win32)** alleen voor de nog niet gebouwde brug naar scanners, kassa's en printers (ADR-0004) |
| **Installatie** | n.v.t. | Peruser-**MSI**/**MSIX** (geen admin-rechten vereist), **poortable** variant; **handmatig bijwerken** in 0.1 (UPD-1), **automatische updates** pas na een besluit; ondertekend (EV/Authenticode) |
| **Offline** | Beperkt: local storage/PWA-cache voor kijkven | **Volledig offline boekhouden**; alle boekhoudfuncties werken zonder internet |
| **Apparaatkoppelingen** | Camera/microfoon via browser-API; installatieprompt | Rechtstreeks: **WIA/TWAIN scanners, HID-kassasystemen, COM-koppelingen, USB-kaartlezers, printerdrivers** |
| **Bestandsdialogen & Office** | Beperkt (File System Access API) | Volledige integratie met **Word/Excel/PDF-printers**;Sleep/Drag-drop mappen |
| **Data-opslag** | Cloud (of gekoppeld aan lokale map via sync) | **Lokale SQLite-database** in `%APPDATA%`/`%LOCALAPPDATA%`, met **optionele cloud-sync** |

> **Waarom win32 + web tegelijk?** De win32-client onderscheidt zich in apparaat-integratie (bonprinters, kaartlezers, scanners, lokale netwerk-maps) en **volledige offline werking**; de webclient levert toegang vanaf elke plek en opent de deur naar samenwerking/accountantportaal. Beide delen 100% dezelfde functionaliteit — er is géén "lite webversie".

**Android-metgezel (ADR-0016).** Naast de twee gelijkwaardige clients is er één **aanvullende** Android-app: scannen, koppelen, kerncijfers en TOTP. Zij is geen volledige boekhoudclient, heeft geen boekhoudkern en geen schrijfrecht op boekingen. Zij koppelt met een eenmalige QR-code aan een administratie op de computer (of later in de cloud) en stuurt scans naar de inbox aldaar.

### 6.3 Data-opslag: local-first met cloud-optie

| Situatie | Gedrag |
|---|---|
| **Alleen lokaal (desktop)** | Volledige functionaliteit, alle data in lokale SQLite; automatische lokale back-ups (roterend); export/import voor migratie. |
| **Lokaal + cloud ingeschakeld** | Bidirectionele sync van administraties, documenten en instellingen; conflict-resolutie; meerdere apparaten. |
| **Alleen web/cloud** | Zelfde functionaliteit, data in de cloud; back-ups door de clouddienst. |
| **Synchroniseren met accountant** | Accountantportaal; administratie gedeeld met externe accountant; suggestie/review-stroom. |

**Wensenlijst functionaliteit (functioneel, niet technisch):**
1. Gebruiker kiest vrij: *Lokaal*, *Cloud*, of *Hybride*.
2. **Volledige offline werking** in lokale modus: inboeken, factureren, rapportages, jaarrekening — allemaal zonder verbinding.
3. **Verborgen back-up** — automatische, herstelbare back-ups (lokaal + cloud), met herstelpunt. Back-ups naar meerdere bestemmingen tegelijk (map, externe schijf, netwerkpad, sync-map) met voortgang per bestemming: [ADR-0021](docs/adr/ADR-0021-backupbestemmingen.md); status **ontwerp, fase 0–1 in bouw** (`docs/ROUTE-1.0.md` §5.6). **S3-compatibele opslag is besloten** (AWS S3, Cloudflare R2, Backblaze B2, Wasabi en MinIO; Object Lock aanbevolen, niet verplicht; `docs/BACKUP-S3.md`); WebDAV/Nextcloud volgt. OAuth-clouds zijn fase 3.
4. **Volledige exit** — exporteer al je data (eigen formaat + open formaten) en neem het mee; geen vendor-lock-in.
5. **Encryptie** in rust en in transit; **2FA**; veilige opslag van tokens.

Of voor cloudopslag een gebruikersaccount nodig is, en wat een hoofdgebruiker zonder account wel en
niet krijgt, staat in [`docs/ONDERZOEK-ACCOUNT-EN-CLOUDOPSLAG.md`](docs/ONDERZOEK-ACCOUNT-EN-CLOUDOPSLAG.md).
Dat is onderzoek en advies, geen besluit.

**Stand cloud (K10, 15-11-2026, besluiten K10-1 t/m K10-8 in `docs/BESLUITEN.md`; het aanmelden van K10-8 is vervangen door CLOUDLOGIN-A-1, 16-11-2026).**

| Functie | Gedrag | Acceptatie (afkeurgrond) |
|---|---|---|
| Veldversleuteling op de server (tussenstap van W4B-2) | Met `BOEKHOUD_CLOUD_VELD_VERSLEUTELING=1` slaat de cloud-API naam, adres, postcode, plaats, KvK-nummer, e-mailadres en IBAN van een relatie en de omschrijvingen van een memoriaalpost versleuteld op (één sleutel per administratie, in een aparte sleutelopslag); de API geeft ze leesbaar terug aan wie mag lezen. Het btw-id blijft leesbaar (K10-6) | Een dump van de boekhouddatabase bevat de waarde als bytes; een ciphertext op een andere rij opent; zonder sleutelbestand bedient de API toch verzoeken |
| Schrijven in de browser in productie | Een vrijgegeven groep gaat in productie pas open als al haar gevoelige kolommen versleuteld worden (`relaties`, `boekingen`, `facturen`, `instellingen`, `beheer`); `inkoop`, `bank`, `activa`, `btw` blijven dicht | Een niet-gedekte groep schrijft in productie |
| De desktop bij de cloud-API (kaart *Cloudaccount* op *Instellingen → Cloudbinding* en *Instellingen → Cloudaccount*) | **Sinds 16-11-2026 alleen via de systeembrowser** (CLOUDLOGIN-A-1, vervangt het aanmelden van K10-8; ontwerp `docs/DESKTOP-AANMELDEN-ONTWERP.md`): de app opent de webclient op het adres van de cloud-API, de gebruiker meldt zich daar aan en kiest *Toestaan*; de app krijgt via loopback met PKCE een sessie van 120 minuten die alleen in het geheugen staat; daarna account en administraties van het account in de cloud (alleen lezen); afmelden, vergrendelen en afsluiten trekken de sessie in. Alleen het laatst gebruikte adres staat in Referentiebeheer. Webclient en cloud-API op hetzelfde adres (geen pad). Er wordt niets gesynchroniseerd of gekoppeld | Het token staat in een bestand, Referentiebeheer, een log of het scherm; een onveilig adres (http naar een andere computer) of een adres met een pad wordt aanvaard; een webclientadres met een andere herkomst wordt gebruikt; op slot toont de app account of administraties; na vergrendelen blijft de sessie geldig |

### 6.4 Gebruikerservaring (consistent tussen web & desktop)

- **Nederlandse UI**, één ontwerpsysteem, één interactiepatroon; de desktop-app voelt als een native app (menubalk, sneltoetsen, contextmenu's), de webapp als een rijke webapp — functioneel identiek.
- **Sneltoetsen & productiviteit** (full-text zoeken met ⌘/Ctrl+K, commando-palette, bulkacties, kopiëren/plakken van boeking).
- **Onboarding** in het Nederlands met wizards; voorbeeldadministratie om te oefenen.
- **Toegankelijkheid** (WCAG 2.1 AA): contrast, schermlezers, toetsenbordbediening.

---

## 7. Datamodel, opslag en sync

### 7.1 Kernentiteiten (functioneel overzicht)

```
Organisatie
 └─ Administratie  (boekhouding; één of meerdere)
     ├─ Instellingen (fiscaliteit, nummerreeksen, huisstijl, catalogi)
     ├─ Relaties (klanten/leveranciers) & Contactpersonen
     ├─ Artikelen / Voorraad
     ├─ Projecten & Dossiers
     ├─ Grootboekrekeningen (→ RGS-koppeling) & BTW-codes
     ├─ Boekingen (Kop + Regels; Dagboek; Boekjaar/Periode)
     ├─ Documenten (bonnen/facturen; dossiers)
     ├─ Bankrekeningen & Bankmutaties
     ├─ Vastgoed (vaste activa)
     └─ Rapportages & Jaarrekeningen
```

### 7.2 Boekhoudkundige kern

| Concept | Toelichting |
|---|---|
| **Boekingsregel (Header)** | Datum, omschrijving, grootboek-dagboek, gerelateerde partij, btw-status, status (concept/geboekt), gebruiker. |
| **Boekingsregel-regel** | Grootboekrekening (debet/saldo), bedrag, BTW-code, kostenplaats/project, omschrijving. |
| **Verplichte dubbelzijdigheid** | Elke boeking heeft minimaal één debet- en één creditregel; **intern** (saldi op nul) bij "omslagboeking"/intern zonder BTW-plicht. |
| **Dagboek (V060, DAGBOEK-1 t/m DAGBOEK-5)** | Elke post hoort bij precies één dagboek: **Verkoop** (`VK`), **Inkoop** (`IK`), **Bank** (`BNK`), **Kas** (`KAS`) of **Memoriaal** (`MEM`). Het dagboek wordt bij het boeken vastgelegd, is onwijzigbaar en reist mee in de sync en de cloud-API; het is een attribuut, geen tweede nummerreeks. Een post van vóór de invoering houdt *Onbekend*. |
| **BTW-boeking** | Bij facturen: BTW-regels worden afgeleid uit tarief en codes; opslag als BTW-regels; aansluiting op aangifte. |
| **Boekjaar/Periode** | Periode heeft een "open/gesloten" status; gesloten perioden zijn onwijzigbaar; correcties lopen via een tegenboeking in een open periode (invariant I4). |
| **Vergrendeling & concurrency** | Optimistische vergrendeling; conflictmelding in het Nederlands. |
| **Concept en sjabloon (V058)** | Een memoriaalconcept is een werkversie met status concept: het telt nergens in mee en wordt pas een onveranderlijke post via de gewone boekroute. Een sjabloon bewaart rekeningen, omschrijving en btw-code; de bedragen mogen leeg blijven. |

### 7.3 RGS-koppeling (brugstaat)

- Meegeleverde **RGS-dataset** (basisreferentie) met codes; per grootboek een **RGS-code**.
- Toepassen als rekeningschema of als **brugstaat** boven een bestaand (eigen) schema.
- **Synchronisatie**: updates van RGS-dataset worden doorgezet naar gekoppelde administraties.

### 7.4 Sync & conflicten (functioneel)

| Aspect | Gedrag |
|---|---|
| **Richting** | Bidirectioneel (lokaal ↔ cloud). |
| **Granulariteit** | Per entiteit (boeking, relatie, document); timestamps + vector-/versie-mechanisme. |
| **Conflict** | Sinds CS-BESLUIT (20-10-2026) geldt voor de cloud **geen laatste-wijziging-wint** op boekhoudgegevens: grootboek en audit zijn append-only, drie-wegmerge geldt alleen voor niet-fiscale stamgegevens en elk ander conflict gaat naar de conflict-inbox met beide versies bewaard. De gebruiker kiest; er wordt nooit stilzwijgend overschreven. |
| **Verwijdering** | "Verwijderd"-vlag i.p.v. harde delete; herstelbaar; sync van tombstones. |
| **Werkt offline** | Queue lokaal; synchroniseert bij verbinding. |
| **Doelplatform** | Voldoet aan eisen om accountantportaal/cloud in gebruik te nemen. |

---

## 8. Beveiliging, privacy en compliance (AVG)

| Maatregel | Functionele eis |
|---|---|
| **Authenticatie** | **Passkey eerst, wachtwoord als terugval, tweede factor altijd verplicht** voor externe toegang: TOTP-app; sessiebeheer; "on-demand" herinnering op nieuwe apparaten; step-up met een verse code bij gevoelige handelingen. Een local-only eigenaar mag accountloos blijven (ACCOUNT-1). Zie [`docs/TOEGANG-EN-ROLLEN.md`](docs/TOEGANG-EN-ROLLEN.md). |
| **Samenwerken (account, kantoor, verlening)** | Eén account per mens, verplicht voor iedereen buiten de eigen organisatie. Een kantoor heeft leden en eigen rollen; de eigenaar geeft per administratie een **plafond** en een lidverlening blijft daarbinnen. De eigenaar blijft eigenaar. Minstens één permanente superuser per administratie. Uitwerking: [`docs/TOEGANG-EN-ROLLEN.md`](docs/TOEGANG-EN-ROLLEN.md); besluiten TOEGANG-1 t/m TOEGANG-5. |
| **Eigen rollen (app)** | De lokale eigenaar maakt, wijzigt en verwijdert in *Instellingen → Rollen en rechten* eigen rollen met per onderdeel lezen, schrijven, indienen en verwijderen, hoogstens de rechten van de vaste rol Boekhouder; toekennen per administratie bij de lokale profielen. Het nieuwe onderdeel *Wtta — toelating vastleggen* dekt elke Wtta-wijziging op een relatie. Uitwerking: [`docs/EIGEN-ROLLEN-FO.md`](docs/EIGEN-ROLLEN-FO.md); besluit ROL-1. |
| **Autorisatie** | RBAC (§2.2) per rol per administratie; extra-meisbeveiliging op salaris-/privégegevens. |
| **Encryptie** | TLS in transit; encryptie in rust op databasebestanden en cloud; sleutelbeheer. |
| **Audit trail** | Onwijzigbaar log van wie/wat/wanneer; inzichtelijk in UI en exporteerbaar. |
| **Privacy (AVG)** | Privacyverklaring in product; **verwerkingsregister**; dataportabiliteit (export); recht op inzage/verwijdering; **bewaarplicht vs. wissing** (§3.8) als beleid. |
| **Beveiliging van secrets** | Bank- en API-tokens versleuteld; API-sleutels per integratie intrekbaar. |
| **Resilience** | Automatische back-ups (lokaal dagelijks / cloud redundant); **herstelpunt**; encryptie. Meerdere bestemmingen en eerlijke status per bestemming: [ADR-0021](docs/adr/ADR-0021-backupbestemmingen.md) (ontwerp, fase 0–1 in bouw). |
| **Toezicht/updates** | Signatuur van updates (Authenticode); gecontroleerde update-kanalen; security-patches. |

---

**Metgezel-app (ADR-0016).** De mobiele app krijgt geen wachtwoord en geen langlevend token. Zij koppelt met een eenmalige QR-code, bewaart haar privésleutel in de Android Keystore en ondertekent elk verzoek. De computer kan het apparaat intrekken. De app is één van de 2FA-methoden (TOTP); de sleutels staan versleuteld op de telefoon. Zie §5.18.

## 9. Interfaces, import/export en koppelingen

### 9.1 Bankkoppeling (NL)

- **PSD2 / NextGen PSD2** met **AISP** (rekeninginformatie) en **PISP** (betaalinitiatie), via een **Nederlands/Europees partnerschap** (bv. een licentiedienstverlener); fallback naar bestandsimport.
- Ondersteunde NL-banken: ABN AMRO, ING, Rabobank, ASN/RegioBank/SNS (De Volksbank), Triodos, Van Lanschot, Bunq, en overige via de PSD2-API-landschap. **Creditcards**: waar beschikbaar via de partner.
- Formaten: **CAMT.053/054**, MT940/942, CSV.

### 9.2 Belastingdienst

- **BTW-aangifte** via Mijn Belastingdienst; **ICP**, **OSS**; betaalverzoek; **Btw-Alert**-achtige reminders.
- **KVK/SBR** voor jaarrekening-deponering; **VIES** voor EU-BTW-nummers.

### 9.3 Peppol / E-facturatie

- UBL 2.1 / **Peppol BIS Billing 3.0**; versturen via **Peppol Access Point**; ontvangen/verwerken; PDF-fallback.

### 9.4 Migratie (data in)

- Importeren van **e-Boekhouden.nl, Exact Online, Twinfield, SnelStart, AFAS, Moneybird, Rompslomp, Jorrt, MoneyMonk**: debiteuren/crediteuren, grootboek, openstaand, boekingen (CSV/XLSX/ledger); openingsbalans; RGS-brugstaat.
- **Opening balance**-import.

### 9.5 API & Marketplace (pariteit)

- Open **REST API** (authenticatie, scopes, rate-limitheaders) voor boekingen, relaties, facturen; voor integrators.
- **Kant-en-klare koppelingen** (webshops: WooCommerce/Shopify; kassa; CRM; payroll; e-mail; bank; accountants) — als in-app-module of via de API.
- Uitwerking voor webshops, betaalproviders, marktplaatsen en kassa's: [`docs/KOPPELINGEN-VERKOOPKANALEN-FO.md`](docs/KOPPELINGEN-VERKOOPKANALEN-FO.md) (status `ONTWERP`, 20-10-2026).

---

## 10. Rapportage, dashboards en analyse

| Rapport | Inhoud |
|---|---|
| **Dashboard (home)** | Liquiditeit, omzet/marge, openstaand, btw-stand, cashflow, taken. |
| **Balans (V)** | Activa/Passiva per grootboek; toelichting. |
| **Resultatenrekening** | Kosten/opbrengsten per grootboek; per maand/kwartaal/jaar. |
| **Kasstroom** | Indirect; operationeel/investeren/financieren. |
| **Debiteuren-/crediteurenveroudering** | Ouderdomsanalyse. |
| **Btw-overzicht & aangiftevergelijking** | Grootboek vs. aangifte. |
| **Voorraad** | Waarde per artikel/groep; omzetsnelheid. |
| **Vaste activa** | Boekwaarde/afschrijving per groep. |
| **Project** | Omzet vs. uren vs. budget; resultaat. |
| **Uren** | Per medewerker/project/week. |
| **Budget vs. werkelijk** | Per grootboek/kostenplaats/maand. |
| **Managementrapport (P&L per product/klant)** | Marge per klant/product; top-10. |
| **Break-evenpunt (R3)** | Aantal eenheden en omzet bij break-even uit de vaste kosten per jaar en de kostprijs per eenheid. |
| **Conversie per herkomst (R5)** | Gewonnen en verloren kansen per herkomst met het conversiepercentage. |
| **MRR-beweging (R7)** | Nieuw, uitbreiding, herstart, inkrimping en opzegging ten opzichte van dezelfde dag vorige maand. |
| **Cash runway (R8)** | Banksaldo gedeeld door de gemiddelde netto uitstroom per maand over 3, 6 of 12 volle kalendermaanden. |
| **Telverschil (R9)** | Geteld aantal tegen de administratieve voorraad, in aantal en waarde. |

De blokken R3, R5, R7 en R9 staan op hun eigen scherm (*Kostprijs*, *CRM*, *Abonnementen* en *Voorraad*); de cash runway staat
op *Liquiditeit* (besluiten `AUDIT-ONAF-R3`, `-R5`, `-R7`, `-R8`/`-R8-B` en `-R9`, 14-11-2026).
| **Jaarrekening** | Zie §5.7. |
| **RGS-XBRL export** | Voor accountant/benchmark. |

Elk rapport: **PDF (huisstijl)** · **Excel/XLSX** · **CSV** · **filteren/drill-down** · **periodiseren** · **vergelijken**.

---

## 11. Niet-functionele eisen

| Categorie | Eis |
|---|---|
| **Taal** | 100% Nederlandse UI, foutmeldingen, validaties, e-mails, rapporten (nl-NL). |
| **Beschikbaarheid** | Web 99,9%; lokale client werkt 100% offline. |
| **Prestaties** | Starttijd desktop < 3s; invoerreactie < 100ms; 1 mln+ boekingen soepel rapporteren. |
| **Schaal** | Van micro (1 administratie) tot accountant (honderden administraties) tot multi-company finance. |
| **Beveiliging** | Conform §8. |
| **Compatibiliteit desktop** | Windows 10 1809+ (x64, ARM64), optioneel x86; geen admin nodig; Unicode/IME NL. |
| **Compatibiliteit web** | Laatste 2 versies van Chrome/Edge/Firefox/Safari; responsive tot 1280px+; tablet. |
| **Toegankelijkheid** | WCAG 2.1 AA. |
| **Onderhoudbaarheid** | Nederlandstalige foutmeldingen; duidelijke modulegrenzen; uitbreidbaar. |
| **Data-eigendom** | Volledige export & exit; geen lock-in. |
| **Back-up & herstel** | Auto-back-ups; éénknopherstel; exportdump. |

---

## 12. Roadmap en MVP-afbakening

De MVP (v1) moet de **pariteit-kern** dekken — alles wat de meerderheid van de Nederlandse zzp'ers/MKB dagelijks gebruikt — en daarna de MKB/accountant-functies uitbreiden.

### Fase 0 — Fundament (v0, intern)
Applicatiekern, datamodel, NL-UI-taalframework, lokale SQLite-opslag, auth/RBAC, grootboek & BTW-codes, basis-boekingsmodule, RGS-import.

### Fase 1 — MVP ZZP (pariteit met e-Boekhouden/Jorrt/MoneyMonk/Moneybird/Rompslomp)
- A. Kern-boekhouding (dubbel, dagboeken, regels, omslag, proefbalans, locken).
- B. Facturatie + e-facturen (UBL/PDF) + offers + creditnota + herinneringen.
- C. Relatiebeheer + KvK + VIES + debiteuren/crediteuren.
- D. Inkoop + Scan & Herken (AI-OCR) + kosten.
- E. Bankkoppeling (PSD2) + mutatieverwerking + betaal/incassopakket.
- E. BTW-aangifte (maand/kwartaal/jaar) + 21-puntencontrole + ICP + e-indienen + betalen.
- F. Rapportage: balans, V&W, BTW-overzicht, dashboards.
- G. RGS-koppeling (brugstaat) + CSV/ledger-export.
- H. **Webclient + Native Windows-client** met **lokale opslag + optionele cloudsync** (de kernpariteit-as).
- I. AVG: privacyverklaring, auditlog, 2FA, back-ups, export/exit.

### Fase 2 — MKB
- Vaste activa, voorraad, projecten, uren & ritten, offertes→project→factuur.
- Kassa (POS) & online verkopen; abonnementen; betaalrekening.
- Budgetten; dashboard-KPI's; Peppol-e-facturatie.
- Belastingaangifte IB/Vpb (grondslagen).
- Migratietool voor concurrenten.

### Fase 3 — Jaarrekening & Accountant
- Jaarrekening-generator (BW, regime, toelichting), kasstroom, RGS-XBRL.
- **SBR/XBRL: opbouw, validatie & KvK-deponering** (verplichting boekjaar 2025).
- Multi-administratie & accountantportaal, dossierstatus, review/suggesties.
- OSS, KOR-melding, verrekeningsregels, verlegging bouw/ABC.
- Consolidatie.

### Fase 4 — Platform/AI
- Open API + Marketplace; Peppol volledig; AI-uitbreiding (voorspelling cashflow, categorisatie); IFRS-notities; extra jaarrekening-toelichtingen.

### Prioriteitsmatrix (pariteit vs. differentiator)

| | **Pariteit (moet)** | **Differentiator (uniek)** |
|---|---|---|
| Product | Zelfde functionaliteit als markt | **Eén programma, web + native win32, offline, lokale/cloud-keuze, data-eigendom** |
| Automatisering | Scan & Herken, koppelingen | Boekhoudbot met 21-punten BTW-controle + expliciete herleidbaarheid |
| Rapportage | Jaarrekening, rapportages | SBR-deponering ingebouwd (compliance-out-of-the-box) |

---

## 13. Acceptatiecriteria en user stories

### 13.1 Kern-user-stories

Volledige backlog met **35 stories in 12 epics (A–L)**: [`USER-STORIES.md`](USER-STORIES.md).
De vijf kernstories hieronder zijn de referentie voor het acceptatieproces.

**US-1 — Zzp'er verstuurt een e-factuur**
> *"Als zzp'er met een eenmanszaak wil ik een offerte omzetten naar een e-factuur in UBL, versturen naar mijn klant, zodat mijn klant sneller kan betalen."*

**Acceptatiecriteria:**
1. Ik kan vanuit een offerte één klik een factuur maken (regels/tarief overgenomen).
2. De factuur bevat alle verplichte NL-factuurvelden; ontbreekt er één (bv. klantbtw-nummer bij B2B), dan blokkeert het systeem verzenden met een Nederlandse foutmelding die zegt wat ontbreekt.
3. Ik kan de factuur versturen als PDF/UBL per e-mail of via Peppol; ik zie de status (verzonden/afgeleverd).
4. De factuur is opgenomen in het debiteurenoverzicht en (na BTW-aangifte) in de omzet.

**US-2 — Bankkoppeling koppelt automatisch**
> *"Als ik mijn bankrekening heb gekoppeld, wil ik dat inkomende betalingen automatisch aan mijn openstaande facturen worden gekoppeld."*

**Acceptatiecriteria:**
1. Na koppeling (via mijn bank) worden mutaties automatisch opgehaald (of op verzoek).
2. Een inkomende betaling die exact overeenkomt met een openstaande factuur wordt automatisch gematcht; de factuurstatus wordt "betaald".
3. Niet-matchbare mutaties komen in een "concept"-lijst met een suggestie (op basis van eerdere boekingen); ik kan accepteren of corrigeren.
4. De boeking is herleidbaar: ik kan zien waarom er zo gekoppeld is.

**US-3 — BTW-aangifte met 21-puntencontrole**
> *"Als ik als kwartaalaangifder mijn BTW-aangifte opstel, wil ik dat het systeem het voorstelt, controleert op 21 punten en elektronisch indient."*

**Acceptatiecriteria:**
1. Het systeem zet de aangifte klaar uit de boekingen (omzet, inkoop-BTW, aftrek, saldo).
2. Voor verzending draait de 21-puntencontrole; bij afwijkingen krijg ik per punt een Nederlandse toelichting en kan ik corrigeren.
3. ICP-totaal is gelijk aan rubriek 3b (gecontroleerd).
4. Ik kan de aangifte elektronisch indienen en direct betalen; ik zie de status en de uiterste datum.

**US-4 — Jaarrekening deponeren**
> *"Als ik een BV met een klein regime ben, wil ik mijn jaarrekening opstellen en digitaal bij de KvK deponeren."*

**Acceptatiecriteria:**
1. Het systeem bepaalt automatisch het regime (micro/klein/…) op basis van de groottecriteria en past de vereiste onderdelen aan.
2. Ik krijg balans, V&W, toelichting (en kasstroom indien vereist) in de juiste inrichting.
3. De jaarrekening wordt geëxporteerd als iXBRL en gevalideerd tegen de SBR-taxonomie.
4. Ik kan de jaarrekening bij de KvK deponeren vanuit de software.

**US-5 — Lokaal & offline**
> *"Als ik mijn laptop op de bouwplek gebruik zonder signaal, wil ik kunnen factureren en boeken."*

**Acceptatiecriteria:**
1. De desktop-app start en werkt volledig zonder internetverbinding.
2. Ik kan facturen maken, boeken invoeren, bankmutaties verwerken en rapportages bekijken.
3. Bij herstel van de verbinding synchroniseert mijn werk met de cloud (als ik cloud heb ingeschakeld).

### 13.2 Niet-functionele acceptatiecriteria (uitlichting)

- **NL-UI**: alle schermen, fouten en e-mails in Nederlands (geen Engels zichtbaar voor gebruiker).
- **Compatibiliteit**: Windows 10 build 1809+ en 11 (x64/ARM64); web in laatste 2 versies van de vier grootste browsers.
- **Offline**: kern-boekhouden werkt ≥100% offline in lokale modus.
- **Data-eigendom**: volledige export (eigen formaat + open formaten) & exit zonder kosten.
- **Toegankelijkheid**: WCAG 2.1 AA op kernschermen.
- **Security**: TLS, encryptie in rust, 2FA, auditlog, ondertekende updates.

---

## 14. Open vragen en risico's

### 14.1 Open productvragen
1. **Naam/merk**: hoe het pakket gaat heten (werktitel "Boekhouder v3").
2. **Prijsmodel**: abonnement per gebruiker vs. per administratie vs. omzetgerelateerd (zie markt: € 7,50–€ 59+/mnd); vrije proefperiode; startersactie (15 maanden gratis, zoals in de markt gebruikelijk).
3. **Doelgroep-focus**: primair ZZP/MKB, of ook de accountant-werkomgeving als primaire klant?
4. **Kassa/bank-integratie**: welke partners als eerste (bank-AISP/PISP, Peppol-AP, betaalprovider)?
5. **Belastingaangifte (IB/Vpb)**: zelf het formulier genereren of alleen de grondslagen aanleveren/kopiëren?
6. **RGS**: eigen RGS-implementatie vs. brugstaat via de officiële RGS-dataset.
7. **IFRS**: alleen notities of volledig IFRS-schema?

### 14.2 Risico's (functioneel)

| # | Risico | Impact | Mitigatie |
|---|---|---|---|
| R1 | **Scope-pariteit is zeer groot** (9 producten) | Tijds-/complexiteitsrisico | MVP gefaseerd (§12); pariteit-matrix als checklist per fase |
| R2 | **Wettelijke/fiscale wijzigingen** (BTW, SBR/ViDA, Peppol 2026/2030, Belastingplan) | Correctheid | Fiscaal **datamodel met geldigheidsdata**; Btw-codetabel actualiseerbaar; proces voor fiscale updates |
| R3 | **BTW-/ICP/aangifte** is juridisch risicovol | Boete/ naheffing | **21-puntencontrole**, waarschuwingen, "definitief indienen"-bewustheid, accountantportaal |
| R4 | **SBR-deponering** is wettelijk verplicht vanaf boekjaar 2025 | Niet voldoen = boete | Jaarrekening + iXBRL + KvK-deponering in MVP-2 (Fase 3), met validatie; alternatief: export iXBRL |
| R5 | **Win32-client + web = twee frontends** | Onderhoud | **Eén applicatiekern**; gedeelde UI-bibliotheek; functionele pariteit bewaakt door tests |
| R6 | **Lokale + cloud** = sync-conflicten | Dataverlies/verwarring | Timestamps+versies, conflict-waarschuwing, tombstones, back-ups |
| R7 | **Bank/Peppol/SBR** afhankelijk van externe partijen | Beschikbaarheid | Partnerabstractie, bestandsimport-fallback, duidelijke foutcommunicatie |
| R8 | **AI Scan & Herken** fouten | Verkeerde boeking | "Hulp nodig bij onzekerheid" (pariteit Moneybird); nooit stilzwijgend boeken; herleidbaar |
| R9 | **AVG & bewaarplicht** botsen (wissing vs. 7 jaar) | Compliance | Bewaarbeleid; verwijderen = logisch verwijderen of anonimiseren buiten fiscale termijn |
| R10 | **Doelgroep-diversiteit** (ZZP vs. accountant) | Prioriteitsconflict | Segmentgerichte fases (MVP ZZP → MKB → Accountant); gedeelde kern |

---

## Bijlage A — Referentiebronnen (uit onderzoek)

- [Belastingdienst — Omzetbelasting (BTW); tarieven, vrijstellingen, aangifteperioden, betaling](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/nl/btw/btw)
- [Belastingdienst — Opgaaf ICP](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_naar_andere_eu_landen/opgaaf_icp/opgaaf_icp)
- [Belastingdienst — Uiterste aangifte- en betaaldatums BTW](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/nl/btw/content/uiterste-aangifte-en-betaaldatums)
- [Burgerlijk Wetboek Boek 2 — Titel 9 (jaarrekening), art. 2:395a/2:396/2:203](https://wetten.overheid.nl/BWBR0003045/)
- [SBR — Uitbreiding elektronische deponering handelsregister (boekjaar 2025)](https://www.sbr-nl.nl/sbr-domeinen/handelsregister/uitbreiding-elektronische-deponering-handelsregister)
- [KvK — XBRL-jaarrekening opstellen en deponeren](https://www.kvk.nl/deponeren/een-xbrl-jaarrekening-opstellen-en-deponeren)
- [RGS — Referentie Grootboekschema](https://www.referentiegrootboekschema.nl)
- [Peppol / e-facturatie & ViDA — Wolters Kluwer](https://www.wolterskluwer.com/nl-nl/expert-insights/e-facturatie-peppol-en-vida-wat-verandert-er-de-volgende-jaren)
- Concurrentie-overzichten: [e-Boekhouden.nl](https://www.e-boekhouden.nl), [SnelStart](https://www.snelstart.nl), [Exact Online](https://www.exact.com/nl/software/exact-online), [Twinfield](https://www.wolterskluwer.com/nl-nl/solutions/twinfield-accounting), [Jorrt](https://www.jortt.nl), [Rompslomp](https://rompslomp.nl), [MoneyMonk](https://www.moneymonk.nl), [Moneybird](https://www.moneybird.nl), [AFAS SB](https://www.afas-sb.nl)

---

## 15. AI & Generatieve Functionaliteit (lokaal-first)

**Vrije keuze van AI-aanbieder (besluit AI-VRIJ-1, 14-11-2026).** De gebruiker mag elk AI-model en elke AI-aanbieder
voor elke functie gebruiken; geen functie of gegevensklasse is beperkt tot lokale, Europese of eigen-sleutelmodellen.
Lokaal blijft de standaard eerste keuze. De app toont waar de dienst draait (land of regio en aanbieder) of "Locatie
onbekend", en de gebruiker beslist; toestemming per functie, het vastleggen van elke prompt (AI-ZICHT-1) en pseudonimisering via
internet blijven (`docs/AI-CENTRUM-FO.md` §6.2). Dit geldt alleen voor AI, niet voor andere diensten.

### 15.1 Kernprincipe: *genereren wat genereren kan*

**Uitgangspunt van dit ontwerp: alles wat door het product machineel opgesteld kan worden, wordt door het product opgesteld — niet door de gebruiker.** De gebruiker levert *invoer* (document, bon, tekst, selects) en krijgt *een kant-en-klare uitkomst* terug: een boeking, een factuur, een aangifte, een jaarrekening, een analyse, een brief.

Drie niveaus van generatie, in volgorde van toepassing:

| Niveau | Wat | Wie doet het |
|---|---|---|
| **G1 — Rekenkundig** | BTW-bedragen, aansluitingen, totalen, BTW-aangifte-rubrieken, afschrijvingen, RGS/SBR-mapping, jaarrekening-opbouw | Deterministische rekenkern (geen AI nodig) — 100% exact |
| **G2 — Classificerend** | Herkennen van documenten, leveranciers, grootboekrekeningen, BTW-codes, kostenplaatsen, duplicaten | AI-model (lokaal) + deterministische regels + gebruikerscorrectie |
| **G3 — Generatief (tekst)** | Factuur-/offerteteksten, omschrijvingen, e-mailberichten, betaalherinneringen, toelichtingen in de jaarrekening, rapportinterpretatie, gesprekken met de administratie | LLM (lokaal, bijv. Google Gemma) of deterministische sjablonen als fallback |

> **Kernregel:** G1 doet het rekenwerk, G2 en G3 doen het *voorstellen*. **Het programma boekt nooit stilzwijgend.** Elke AI-uitkomst is herleidbaar (zie §15.6) en goed te keuren.

De volledige inventaris van generatiefuncties staat in **[`GENERATIE-CATALOGUS.md`](GENERATIE-CATALOGUS.md)** (~120 functies). Deze samenvatting beschrijft de structuur.

### 15.2 Generatiefuncties per proces (samenvatting)

| Proces | G1 Rekenkundig | G2 Classificerend | G3 Generatief (tekst) |
|---|---|---|---|
| **Verkoop** | BTW per tarief, verplichte nummering, betaaltermijn, incassokosten | Klant herkennen vanuit e-mailadres/IBAN/BTW-nr; offerte-lijnen naar artikelen; herhaalfactuur-identificatie | **Omschrijvingen per regel** ("uren webontwerp"), **factuurbegeleidend schrijven** ("Bedankt voor uw vertrouwen, betaling binnen 14 dagen"), **herinneringsbrief** (voortgangsrapport), **bezwaar-/incassobrief**, huisstijl-sjabloon, **catalogus/artikelbeschrijvingen** |
| **Inkoop** | BTW-aftrek, splitsing netto/BTW, BTW-correctie | **Scan & Herken**: leverancier, factuurnummer, datum, bedragen, tarief, grootboek, kostenplaats; duplicaatdetectie; crediteur aanmaken; **bon categorisatie** | Omschrijving normaliseren, "Vooruitbetaling"→"Betaling factuur 2026-0412", **standaardleveranciersprofiel opbouwen** |
| **Bank** | Saldi, saldo-obligo, automatische factuurkoppeling op exact bedrag | Mutatie→grootboek/relatie voorstellen; NAW-t/PERSON; creditcardtransacties | **Omschrijving opschonen**, **stortings-/opdrachtbijschrift** genereren, onbekende transactie identificeren |
| **Uren & ritten** | Optellen, tarief × uren, rittenbedrag, fictieve loonkosten IB | Route/bermel herkennen; projecttoewijzing; herkennen of rit zakelijk is | **Urentiket naar klant** ("6 uur frontend, 2 uur integratie"), **declaratie-opbouw per week** |
| **BTW & belasting** | **Volledige aangifte** uit boekingen; ICP; KOR; OSS; **21-puntencontrole**; betaalverzoek | Bepalen of prestatie vrijgesteld/0%/9% is; intracommunautair-detectie; KOR-status | **Fiscale positie-toelichting per afwijkende post** ("Waarom 9%? — kassabon kapsalon"), **aangifte-memo** voor de accountant |
| **Jaarrekening** | Balans, V&W, kasstroom, **regime-detectie**, verplichte posten, **SBR/iXBRL-export** & validatie | Vertalen van eigen rekeningnamen naar SBR-taxonomieconcepten; keuze van toelichtingen | **Bijschriften/toelichtingen** in zakelijk Nederlands, **bestuursverslag-opzet**, **verklaring bij afwijking** |
| **Rapportage** | Alle cijfers, budget-vs-werkelijk, ouderdomsanalyses | Afwijkingen detecteren, top-uitreieters vinden | **Natuurlijke-taalvraag**: "Waarom is mijn marge gedaald?" → tekstueel antwoord met cijfers; **maandrapport / bestuursrapportage**; **cashflow-prognose**; **koperspresentatie-kerncijfers** |
| **Onderneming** | Jaarrekening, V&A | — | **Offerte/opdracht**: offerte opbouwen uit e-mail/schriftelijke opdracht; **contractfragmenten**; **inkoopvergelijking** |
| **Automatisering** | Periodieke facturen, omslagboekingen | Voortstellen; volgorde van bewerkingen | **Natuurlijke taal → automatiseringsregel** ("alle facturen van Nuon inkoop 4610") |

### 15.3 AI-agents (zelfgenererende taken)

Elke agent is een **voorstellen-genererende, goedkeuringsplichtige taak** — geheel lokaal uitvoerbaar.
Volledige uitwerking (triggers, stappen, grenzen, escalatie) staat in **[`ai/AGENTEN.md`](ai/AGENTEN.md)**.

| Agent | Taak | Beslisgrens |
|---|---|---|
| **Scan & Herken-agent** | Documenten lezen, gegevens extraheren, grootboek/BTW/relatie voorstellen | Bij twijfel (vertrouwen < drempel) → "Hulp nodig"-scherm (pariteit Moneybird) |
| **Boekhoudbot** | Dagelijkse mutaties, inkoopfacturen en bankregels afhandelen; aangifte klaarzetten | Boekt alleen na expliciete goedkeuring; de Autopilot maakt per handeling en model (verdiend per functie en model met minstens 10 geslaagde proefdraaiingen en 90 % van de laatste 10, AUTO-PROEF-1; betalingen versturen nooit) alleen **concepten** die een mens definitief boekt (AI-UITVOER-12 t/m 15); nooit in een gesloten periode |
| **BTW-agent** | Aangifte opstellen, 21-puntencontrole, ICP-aansluiting controleren | Verzending altijd door gebruiker/accountant |
| **Jaarrekening-agent** | Jaarrekening opstellen, toelichtingen genereren, SBR-validatie, deponering voorbereiden | Deponering na bevestiging én accountant-review |
| **Debiteuren-agent** | Openstaande facturen opvolgen, herinneringen opstellen en versturen, escalatie | Versturen volgens ingesteld beleid; wettelijke 30-dagengrens |
| **Relatie-agent** | Relaties aanvullen vanuit KvK, BTW-nummer verifiëren, duplicaten samenvoen | Alleen aanvullen; samenvoegen bevestigen |
| **Migratie-agent** | Bestaande administratie inlezen (e-Boekhouden/Exact/Twinfield/…), voorstel-doen voor mapping | Review per mapping + totalencontrole |
| **Assistent** | Vragen in gewone Nederlandse taal over de eigen administratie ("toon debiteuren ouder dan 60 dagen") | **Alleen lezen**; schrijfacties verwijst het naar het gewone scherm |

**Gemeenschappelijke regels:** een agent boekt niet stilzwijgend; verzendt nooit; elke actie is
herleidbaar (model, prompt-versie, datum); alles staat in het auditlog — inclusief afgewezen voorstellen.

### 15.4 Modelkeuze & hardwareprofielen (functioneel)

Software ondersteunt een **modelinstelling: Lokaal (standaard), Lokaal+ cloud (optie), Alleen cloud**. Gemma is de referentie; elk lokaal model dat de aanroep-interface ondersteunt kan worden ingesteld.

| Profiel | Systeem | Aanbevolen lokaal model | Toepassingen |
|---|---|---|---|
| **Uitgebreid** | 32 GB RAM + GPU 16 GB+ VRAM | Gemma 4 31B / Gemma 3 27B (Q4) | G3 volledig; lange documenten; jaarrekening-notities |
| **Gemiddeld** | 16 GB RAM + GPU 8 GB | Gemma 4 12B / Gemma 3 12B (QAT) | G3 standaard; rapportinterpretatie; omschrijvingen |
| **Licht** | 8 GB RAM, CPU | Gemma 4 E4B / Gemma 3 4B (QAT) | G2 + lichte G3; categorisatie; omschrijvingen |
| **Zeer licht / cloudvrij (functioneel minimaal)** | 4 GB RAM | Gemma 3 1B / 270M (QAT) | Alleen G2; of volledig **deterministisch zonder AI** (sjablonen) |

#### 15.4a Lokale AI in de app (besluiten AI-LLAMA-1/2/3, AI-BUDGET-1, AI-SPIEGEL-1/2, UPD-2, AI-TEL-1; 23-11-2026)

- **Op de desktop: keuze uit vijf modellen** (GGUF-catalogus in `packages/contracts/ai-artefacten.json`, AI-LLAMA-3): Gemma 4 E4B,
  Qwen 3.5 9B, Llama 3.1 8B, Mistral NeMo 12B en Gemma 2 9B; de drie profielen klein (Gemma 3 1B, standaard), middel
  (Gemma 3 4B) en groot (Gemma 4 12B) blijven de keuze in de onboarding; die drie en de vijf
  vergelijkingsmodellen staan samen in de GGUF-catalogus. De oude Ollama-namen blijven alleen voor een
  gevonden Ollama-installatie. Elke kaart
  toont downloadgrootte, benodigde schijfruimte, maker en land, licentie, specialisme, voor- en nadelen, en de zin
  "Draait volledig op uw computer: bij deze keuze verlaten uw gegevens de computer niet." De Nederlandse kwaliteit per
  model is niet gemeten (`ONBEKEND`).
- **Eén doorlopende voorbereiding** zonder vensters: controle van schijf en geheugen met de echte modelgrootte, daarna
  het model downloaden, laden en een proefvraag. De AI-engine (llama.cpp) zit in de app en wordt niet apart
  gedownload of geïnstalleerd; een Ollama die al draait wordt na een expliciete keuze als eerste kandidaat en
  alleen-lezen hergebruikt, anders gebruikt de app de eigen llama.cpp. Eén voortgangsbalk, stappen met hun
  stand, en elke seconde een statusregel ("Nog bezig: …, laatste voortgang N seconden geleden"), ook als er even niets
  binnenkomt. Stoppen en hervatten; fouten met een Nederlandse uitleg en herstel.
- **Bijwerken**: de app controleert (hoogstens één keer per dag stil) bij de **officiële** bron of er een nieuwere
  modelversie is en werkt na een klik bij; de spiegel levert de download als hij het bestand heeft, maar bepaalt nooit
  welke versie de nieuwste is. *Verwijderen* kan met bevestiging (niet het actieve model). De engine gaat mee met een
  app-update (AI-LLAMA-1).
- **Taakgrens**: een taak wordt begrensd door het contextvenster van het model en een tokenbudget per functie
  (AI-BUDGET-1). Grote lijsten worden in delen verwerkt; een te grote taak geeft een Nederlandse melding met de
  getallen en de herstelactie ("verwerk minder regels" of "kies een model met een groter contextvenster"), geen ruwe
  providerfout.
- **Spraak**: de sherpa-onnx-bibliotheek gaat mee met de app (SPRAAK-1/2); alleen het spraakmodel wordt bij het eerste
  gebruik van transcriptie gedownload, met voortgang en annuleren.

**Stand 24-11-2026.** De llama.cpp-crate, de GGUF-catalogus en de downloadlaag zijn gebouwd;
`tauri.mjs` zet de desktopfeature `lokaal` aan voor desktopbuilds. De **webclient krijgt geen GGUF**
(WEB-AI-1): daar gaat AI uitsluitend naar een aanbieder via een API, volgens AI-EXTERN-1 en
AI-SLEUTEL-2. De webclient heeft sinds 24-11-2026 een eigen AI-instellingenscherm: de providersleutel
staat versleuteld in de browserkluis (pincode of passkey) en de browser stuurt rechtstreeks naar de
aanbieder. Het GGUF-keuzescherm hoort bij de desktop. De A11-import gebruikt nog de Ollama-route,
zodat een nieuwe desktopinstallatie nog geen model kan kiezen en de K4-import nog niet op deze motor
draait. Het keuzescherm, de A11-import en de rechten op de download zijn de eerstvolgende aansluiting.
- **Anonieme telling**: de gekozen AI-instelling wordt anoniem geteld (`docs/KLIKTELLING-FO.md` §9.7), uit te zetten met
  *Anonieme tellingen*. Sinds 2-11-2026 gaat alleen de laatst gewijzigde keuze mee in het dagbericht
  (`docs/TELEMETRIE-DAGBERICHT-FO.md`), niet meer als eigen bericht.

#### 15.4b Google Gemini (besluit AI-GEM-1, 25-10-2026)

Gemini is te kiezen op het niveau *Eigen sleutel* in de cloudwizard. De modellijst toont en verstuurt de naam zonder het
voorvoegsel `models/`. In de stap *Sleutel* staat feitelijk wat de Gemini API-voorwaarden zeggen (in de EER, Zwitserland
en het VK alleen betaalde diensten voor een toepassing aan gebruikers; bron ai.google.dev/gemini-api/terms, gelezen
25-10-2026), met het advies een sleutel uit een project met facturering te gebruiken. Niet live getest met een echte
sleutel.

#### 15.4c Bijwerken van de app (besluit UPD-1, 25-10-2026)

In *Instellingen › Over*: *Controleren op updates* → *Nu bijwerken* (met voortgang) → *Installeren en herstarten* (met
bevestiging). Een pakket waarvan de handtekening niet klopt of niet bij de aangekondigde versie hoort, wordt nooit
geïnstalleerd. Bij het starten controleert de app hoogstens één keer per dag stil en toont dan alleen een melding. Een
build zonder updateconfiguratie verwijst eerlijk naar de handmatige downloadpagina.

**Functionele eisen aan het AI-systeem:**
- **Volledig offline G2/G3** in lokaal-profiel; G1 altijd beschikbaar ongeacht AI-beschikbaarheid.
- **Graceful degrade:** als geen model aanwezig is, blijft 100% van de G1-functies en de sjabloon-gebaseerde G3 werken; de UI meldt welke AI-functies beschikbaar zijn.
- **Model roosteren:** download/keuze/beheer van modellen binnen de app (gewichtsgrootte, licentie checken).
- **AVG:** lokaal model = **geen persoonsgegevens of financiële data verlaat het apparaat**; dit is expliciet in de privacyverklaring en in de UI te zien.
- **Determinisme waar het telt:** BTW-bedragen, aangifte-rubrieken en jaarrekening-cijfers worden nooit door een LLM berekend.

### 15.5 Promptbibliotheek (functioneel)

- Elke G3-functie heeft een **Nederlandse system-prompt** in de bibliotheek (zie `ai/prompts/`), inclusief:
  - **Rol & context** (Nederlandse boekhoudsoftware, NL-belastingrecht).
  - **Contextblokken**: administratiegegevens, tegenpartij, grootboeklijst, BTW-tabel, RGS, eerdere correcties (in-context leren).
  - **Strikte outputvorm** (exacte structuur, aantallen, eenheid, Nederlands, geen uitleg).
  - **Verboden** (geen bedragen verzinnen, geen aangiftecijfers berekenen, geen juridisch advies, geen privacygegevens naar buiten).
- Gebruikers en beheerders kunnen prompts **aanpassen, versieren en terugzetten**; prompts zijn onderdeel van de back-up/migratie.
- **Prompt leren van correcties:** bij "dit is niet goed → ik koos rekening X" wordt de feedback opgeslagen als in-context voorbeeld voor volgende suggesties.

### 15.6 Herleidbaarheid, goedkeuring & veiligheid (governance)

| Eis | Uitwerking |
|---|---|
| **Herleidbaar** | Elke AI-uitkomst bevat: gebruikte prompt-versie, model, datum, invoergegevens, en (indien relevant) de bronregels uit regel-/boekingslogica. |
| **Goedkeuring** | Generatieve financiële mutaties (boeking, factuurstatus, aangifte) vereisen **menselijke goedkeuring**; alleen *presentatie* (sjabloon, toelichting, omschrijving) mag direct worden toegepast. |
| **Geen stilzwijgend boeken** | AI-suggesties landen in een "Voorstellen"-lijst; pas akkoord = boeken. Ook de door de gebruiker ingeschakelde "Autopilot" boekt niet: hij zet een concept klaar dat de gebruiker definitief boekt of afwijst (AI-UITVOER-12 t/m 15, `docs/AI-UITVOERING-FO.md` §3.5). |
| **Niet-aanbevolen-markering** | G3-teksten voor jaarrekening/aangifte dragen "concept — controleer" en kunnen niet zonder review gedeponeerd/verzonden worden. |
| **Privacy** | Lokaal = privacy; cloud-gebruik alleen na expliciete, optionele toestemming, met aanwijzing welke gegevens worden meegestuurd. |
| **Licentie & herkomst** | Gemma-achtige modellen hebben eigen voorwaarden; software toont de licentie bij modelkeuze en gebruikt de modellen conform die voorwaarden. |

---

## 16. Self-service generatie (functioneel)

De software heeft een expliciete **"Genereer"-actie** in vrijwel elk scherm. Een samenvattend overzicht (details in [`GENERATIE-CATALOGUS.md`](GENERATIE-CATALOGUS.md)):

| Scherm | Wat "Genereer" doet |
|---|---|
| **Nieuwe administratie** | Genereert een **compleet voorbeeld-/startschema**: grootboek (RGS-gekoppeld), BTW-codes, nummerreeksen, factuursjabloon, bankkoppeling-voorstel, inrichting per rechtsvorm/branche. |
| **Factuur** | Genereert regelomschrijvingen, begeleidende tekst, huisstijl-PDF, e-mail met iDEAL/QR. |
| **Offerte** | Genereert offerte-PDF en opvolgmail na verzending. |
| **Inkoopfactuur** | Genereert leveranciersprofiel, grootboekkeuze, BTW-beoordeling, omschrijving. |
| **Btw-aangifte** | Genereert de volledige aangifte + 21-puntenrapport + fiscal memo + betaalverzoek. |
| **Jaarrekening** | Genereert balans, V&W, kasstroom, regime, toelichtingen, SBR-bestand, deponeringspakket. |
| **Rapport/dashboard** | Genereert tekstuele samenvatting, afwijkingen, prognose, bestuursrapport. |
| **Import/migratie** | Genereert voorgesteld grootboek/BTW/relatie-mapping op basis van de ingelezen data. |
| **Assistent** | Beantwoordt vragen in gewone taal; genereert lijsten, rapporten en concept-boekingen op verzoek. |

---

## 17. Gebruikersinterface (UI/UX)

De volledige ontwerpspecificatie staat in **[`ui-ux/UI-UX-ONTWERPSPECIFICATIE.md`](ui-ux/UI-UX-ONTWERPSPECIFICATIE.md)**. Samengevat:

### 17.1 Uitgangspunten

| # | Uitgangspunt |
|---|---|
| U1 | **100% Nederlandse interface** — ook "Aanmelden" in plaats van "Login"; fouten, tooltips en hulp in het Nederlands |
| U2 | **Eén ontwerp, twee schillen** — web en desktop delen dezelfde schermen; desktop voegt sneltoetsen, contextmenu's en apparaatkoppelingen toe |
| U3 | **Niet typen, maar genereren** — elk invoerscherm heeft een *Scan*-, *Genereer*- of *Vul aan*-actie |
| U4 | **Progressief** — standaard eenvoudig; geavanceerd achter *Uitgebreid* |
| U5 | **Toetsenbord-eerst** — commandobal (`Ctrl`/`⌘`+`K`), sneltoetsen, bulkacties |
| U6 | **Cijfers herleidbaar** — elke cel opent de onderliggende boeking; *Waarom dit cijfer?* |
| U7 | **Rustig en professioneel** — kleur voor status, niet voor decoratie |

### 17.2 Vaste structuur

```
┌──────────────────────────────────────────────────────────────────────┐
│ Menu  [Zoeken… ⌘K]   Mijn bedrijf BV ⌄       [Meldingen]  [AI]      │
├─────────────┬────────────────────────────────────┬───────────────────┤
│ Dashboard   │                                    │  Zijbalk          │
│ Verkoop     │        Hoofdwerkgebied              │  · Details van de │
│ Inkoop      │        (lijst / detail /           │    selectie       │
│ Bank        │         rapport / wizard)           │  · AI-suggesties  │
│ Projecten   │                                    │  · Acties         │
│ Vastgoed    │                                    │                   │
│ Rapporten   │                                    │                   │
│ Belasting   │                                    │                   │
│ Instellingen│                                    │                   │
├─────────────┴────────────────────────────────────┴───────────────────┤
│ Status: sync ✓ · laatste back-up ✓ · AI: Gemma 12B (lokaal) · online │
└──────────────────────────────────────────────────────────────────────┘
```

### 17.3 Componenten & schermpatronen

| Patroon | Kern |
|---|---|
| **Dashboard** | Vier kerncijfers, takenlijst, recente activiteit, snelle acties |
| **Lijst/tabel** | Kernkolommen, bulkacties, snel bewerken, filters als bladwijzer |
| **Detail/formulier** | Status-kop, logische secties, *Uitgebreid*, historie |
| **Document** | Document links, gegevens rechts; scanstatus; AI-suggesties met zekerheid |
| **Rapport** | Herkomst en periode altijd zichtbaar; drill-down tot boekstuk; annotaties |
| **Wizard** | Voor administratie, btw-aangifte, jaarrekening, migratie |
| **Meldingscentrum** | Eén centrale plek: belasting, debiteuren, AI-voorstellen, projecten, systeem |
| **AI-paneel** | Genereer/Suggestie/Diff/Hulp nodig/Uitleg/Assistent, met privacy-indicator |

### 17.4 Verplicht ontworpen toestanden

Elk scherm wordt ontworpen voor: **laden · leeg · fout · offline · synchroniseren · geen AI-model ·
geen rechten · verouderde gegevens**. Elk leeg scherm heeft één duidelijke vervolgactie; elke
foutmelding zegt wat er mis is, wat het betekent en wat nu te doen is.

**Foutcodes en fouttelemetrie (besluit FOUT-TEL-1 t/m 4, 24-10-2026).** Elke foutmelding draagt een
willekeurige, stabiele code van acht tekens `[A-Z0-9]` (bijvoorbeeld `HPF4WLQW`). Die code staat
vooraf met de melding en het moment waarop de fout optreedt in `data/fouten/foutcatalogus.json` en
in de backend; de gebruiker kan hem aan support doorgeven. De app telt fouten lokaal en stuurt ze, voor
zover nog niet verstuurd, mee in de sectie `fouten` van het dagbericht (besluit BATCH-8, 2-11-2026; geen naam,
bedrijf, bedrag, pad, IP-adres of installatie-id); de desktop heeft geen eigen batch per start meer. De mobiele
app stuurt haar fouttelemetrie tot de omzetting (in aanbouw, niet gebouwd) nog per start. De gewone telling staat
standaard aan en is uit te zetten (*Instellingen → Privacy en tellingen*). Bij een gemiddelde van honderd keer per
foutsoort en een zeldzame uitbijter vraagt de app eenmalig om extra technische gegevens, met een
uitleg die precies zegt wat er wel en niet meegaat. Weigeren is een geldig antwoord.

### 17.5 Toegankelijkheid & NL-conventies

WCAG 2.1 AA (contrast, toetsenbord, schermlezers, 44×44 px aanraakbaar, `lang="nl"`).
Bedragen in NL-notatie, datums `dd-mm-jjjj`, naamvelden `Titel / Voorletters / Achternaam`,
geen modal waar een pagina beter werkt, niets verplicht om te wachten.

---

## 18. Voortgang & status

De voortgangsadministratie van het ontwerp zelf staat in **[`VOORTGANG.md`](VOORTGANG.md)**:
wat afgerond is, wat in uitwerking is, wat nog open staat, en de afnamechecklist voor de volgende
levering. Wordt bij elke levering bijgewerkt.

---

## 19. Technische realisatie (samengevat)

De bouwkeuzes staan volledig in **[`TECHNIEK-ONTWERP.md`](TECHNIEK-ONTWERP.md)**. Kern:

| Laag | Keuze |
|---|---|
| Boekhoudkern (fiscale rekenregels) | **Rust** — één deterministische implementatie, gedeeld door web en desktop via **WebAssembly** |
| Webclient | **TypeScript · React 19 · Vite 7 · Tailwind 4** |
| Desktop (win32) | **Tauri 2** — systeem-WebView, kleine installer, Rust-kern direct bruikbaar |
| Windows-native brug | **.NET 8 / C#** — alleen scanners (WIA/TWAIN), kassa-COM, printers, credential store |
| Databases | **SQLite** lokaal (local-first, offline) · **MySQL 8.4** in de cloud (één gedeelde database voor alle werkomgevingen met tenantsleutel; besluit MT-1, `docs/BESLUITEN.md` §51) |
| Bedragen | `Decimal` / MySQL `DECIMAL(18,4)` — **nooit** floating point |
| Tests | `cargo test` · `proptest` · `insta` (golden masters) · `Vitest` · `Playwright` · `axe-core` · `Pact` · `Schemathesis` |
| Kwaliteit | `clippy` · `cargo audit` · `osv-scanner` · `Semgrep` · `CodeQL` · `Gitleaks` · `SonarQube` |
| CI/CD | GitHub Actions · Turborepo · Tauri bundler (MSI/MSIX) · Authenticode · gefaseerde auto-update |

**Kernprincipe bij tests:** het grootste risico bij boekhouden is een *stille rekenfout*. Daarom ligt
het zwaartepunt op invarianten (`proptest`), **gouden bestanden** met geanonimiseerde maar
realistische administraties per branche, en een **wettelijk review-gate door een registeraccountant**
vóór elke release.

---

## Bijlage B — Meegeleverde gegenereerde datasets & promptbibliotheek

De volgende bestanden zijn al gegenereerd als startpunt (functioneel bruikbaar als seed-data; in product door de applicatie onderhouden):

| Bestand | Inhoud |
|---|---|
| [`GENERATIE-CATALOGUS.md`](GENERATIE-CATALOGUS.md) | Volledige inventaris van ~120 generatiefuncties per proces |
| [`data/grootboekschema/grootboekschema-zzp.csv`](data/grootboekschema/grootboekschema-zzp.csv) | Standaard NL-schema ZZP, RGS-gekoppeld |
| [`data/grootboekschema/grootboekschema-mkb-uitbreiding.csv`](data/grootboekschema/grootboekschema-mkb-uitbreiding.csv) | Uitgebreid schema MKB (kostenplaatsen, projecten, vaste activa) |
| [`data/btw/btw-codes-2026.csv`](data/btw/btw-codes-2026.csv) | NL-BTW-codes 2026 (21%, 9%, 0%, vrijstellingen) met geldigheid |
| [`data/rgs/rgs-taxonomie-structuur.csv`](data/rgs/rgs-taxonomie-structuur.csv) | Grootboek → RGS referentiecodes |
| [`data/sbr/sbr-mapping.csv`](data/sbr/sbr-mapping.csv) | Jaarrekeningposten → SBR/iXBRL-taxonomieconcepten |
| `data/koppelingen/migratie-veldmappings.csv` | Migratie: bronveld → doelveld per pakket (9 concurrenten + CAMT/MT940) |
| `data/sjablonen/betalingsvoorwaarden-en-reminders.md` | Nederlandse betalingsvoorwaarden + herinneringssjablonen |
| `data/sjablonen/factuur-offerte-sjablonen.md` | Verplichte NL-factuurvelden, factuur-/offerte-/creditnota-/bonsjabloon, UBL-vertaling |
| `data/sjablonen/jaarrekening-bijschriften.md` | Regimebepaling BW, toelichtingssjablonen per post, bestuursverslag-opzet, kasstroomsjabloon |
| `data/belasting/btw-aangifte-rubrieken.csv` | Rubriekmodel kolom 1 & 2 met berekening en toelichting |
| `data/belasting/btw-controlepunten.csv` | De 21 controlepunten als data, met afkeurgrond en ernst |
| [`ai/modellen.md`](ai/modellen.md) | Modelkeuze & hardwareprofielen (lokaal Gemma, cloud, fallback) |
| [`ai/AGENTEN.md`](ai/AGENTEN.md) | De 8 AI-agents: triggers, stappen, grenzen, escalatie |
| [`ai/ONBOARDING.md`](ai/ONBOARDING.md) | Onboarding: 4 routes, stap voor stap |
| [`ai/prompts/*.md`](ai/prompts/) | 11 Nederlandse system-prompts per generatiefunctie |
| [`USER-STORIES.md`](USER-STORIES.md) | 35 user stories in 12 epics met acceptatiecriteria |
| [`TECHNIEK-ONTWERP.md`](TECHNIEK-ONTWERP.md) | Talen, architectuur, MySQL-keuze, tests, tools, CI/CD |

---

*Einde functioneel design v1.1 (met AI/generatie-hoofdstuk)*
