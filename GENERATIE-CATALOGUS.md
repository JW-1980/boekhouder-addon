# Generatiecatalogus — wat dit product zelf opstelt

Volledige inventaris van alles wat de software zelf genereert (rekenkundig, via OCR of via AI,
inclusief lokaal model zoals Google Gemma). Uitgangspunt: **de gebruiker hoeft zo weinig
mogelijk zelf te typen, te lezen of uit te zoeken.**

> **Bouwstatus (20-10-2026).** Dit document is het **doelbeeld**. Er is **geen** kolom `Bouwstatus`; een
> aparte kolom per rij is nog niet gemaakt. De bouwstand staat alleen waar een rij zelf een vermelding
> **Gebouwd:** of **Niet gebouwd** draagt. Een rij zonder zo'n vermelding heeft status `ONTWERP` of
> `ONBEKEND`; dat betekent "niet als gebouwd vastgesteld", niet "bewezen niet gebouwd". De rijen met een
> vermelding zijn **niet** de volledige lijst van wat er gebouwd is: ook voor bijvoorbeeld inkoop, bank,
> kas, vaste activa, offertes en herinneringen bestaat code die hier niet per rij is vermeld. De actuele
> gebouwde stand per onderdeel staat in `CLAUDE.md` §0.2 en `VOORTGANG.md` §1. Bewijs voor "gebouwd" is
> een test of een aantoonbaar draaiend pad met vindplaats, niet een bestand of commit op zich.

**Legenda**
- ⚙️ **Rekenkundig** — deterministisch, door de rekenkern (exact, geen AI)
- 🔍 **OCR/Visie** — document of afbeelding uitlezen
- 🧠 **AI (lokaal model)** — tekst of classificatie genereren
- 🔌 **Open Banking** — bankmutaties, saldo's en betaalstromen ophalen en verwerken
- 🤝 **Mens akkoord** — gebruiker keurt; nooit stilzwijgend verwerken

> **Geen nieuwe generatiefunctie (24-10-2026).** De klikmeting bij selfserviceadvertenties
> (besluit KLIK-FP-1) stelt niets op: zij vergelijkt opgaven van de pagina met transportbewijs en
> komt tot een band. Er is dus geen rij in deze catalogus bijgekomen; de functie staat in
> `docs/LARAVEL-BACKEND.md` §26.4 en in `FUNCTIONEEL-DESIGN.md` §5.17.

> **Geen nieuwe generatiefunctie (2-11-2026).** Het dagbericht (één telemetriebericht per computer per dag;
> besluiten BATCH-1 t/m BATCH-11) stelt niets voor de gebruiker op: het telt gebeurtenissen en verstuurt
> aantallen zonder bedrijfsgegevens. Er is dus geen rij bijgekomen. De functie staat in
> `docs/TELEMETRIE-DAGBERICHT-FO.md` en in `FUNCTIONEEL-DESIGN.md` §5.17; de gebruiker kan het bericht
> inzien onder *Instellingen → Privacy en tellingen*.

> **Geen nieuwe generatiefunctie (7-11-2026).** De doelgroepen, plekken en de afrekening per duizend vertoningen van
> selfservice-advertenties (bevinding B-2, besluiten DG-B1 t/m DG-B17) stellen voor de gebruiker van de boekhouding niets
> op: de backend zet vaste keuzes om in regels en rekent vertoningen af voor de adverteerder. Er is dus geen rij
> bijgekomen; de functie staat in `docs/ADVERTENTIES-DOELGROEPEN-FO.md` en `docs/LARAVEL-BACKEND.md` §26.3.8.

> **Geen nieuwe generatiefunctie (8-11-2026).** Banners met plaatshouders (besluit DG-B29) genereren niets: de app toont
> een vaste afbeelding uit haar eigen bundel bij een advertentie die de feed levert, en de backend rekent de vertoningen af
> zoals bij B-2. Er is dus geen rij bijgekomen; de functie staat in `docs/ADVERTENTIES-DOELGROEPEN-FO.md` §6.5 en
> `docs/LARAVEL-BACKEND.md` §26.3.9.

> **Geen nieuwe generatiefunctie (12-11-2026, DG-B53 t/m DG-B63).** De overige doelgroepregels (rechtsvorm, buffer,
> crediteuren boven saldo, aanmaning, omzetdaling, seizoensdip, winstdrempel, openstaande debiteuren, geen bankimport,
> investering, btw-aangifte net klaar, uitgaven internet en telefonie, gemeente) stellen voor de gebruiker niets op: de
> rekenkern beoordeelt lokaal of een advertentie zichtbaar is (⚙️), de app leest daarvoor bestaande gegevens en de
> backend zet vaste keuzes om in regels. Er is dus geen rij bijgekomen; de functie staat in
> `docs/ADVERTENTIES-DOELGROEPEN-FO.md` §4.4 en `docs/LARAVEL-BACKEND.md` §15.2 en §26.3.8.

> **Geen nieuwe generatiefunctie (8-11-2026, DG-B31 t/m DG-B43).** Eén advertentie per scherm, de zichtbaarheidsregel van
> een bannervertoning, het minimale dagbudget van 100 vertoningen, de beheeractie *Beëindigen en terugbetalen* en de
> bovengrens van 120 minuten voor de stoplijst genereren niets nieuws: de terugbetaling en haar creditfactuur gebruiken de
> bestaande `TerugbetalingService`. Zie `docs/ADVERTENTIES-DOELGROEPEN-FO.md` §11.

> **Geen nieuwe generatiefunctie (12-11-2026, ADV-OPTIN-1).** Advertenties zien is opt-in per lokaal profiel: de vraag op
> het dashboard en de schakelaar *Advertenties tonen* bewaren alleen een keuze (met een auditregel) en zetten bestaande
> functies uit; er wordt niets gegenereerd. Zie `docs/ADVERTENTIES-DOELGROEPEN-FO.md` §9.1 en `FUNCTIONEEL-DESIGN.md` §5.17.

> **Geen nieuwe generatiefunctie (18-11-2026, DOCB-1).** Documentbeheer per module bewaart een bestaand bestand
> (PDF, PNG of JPEG) bij een declaratie, inkooporder of project. Het kiezen, bewaren, tonen en opnieuw opslaan van dat
> bestand genereert niets: er is geen model, geen OCR en geen voorstel. Er is dus geen rij bijgekomen; het ontwerp staat in
> `docs/DOCUMENTBEHEER-FO.md` en de bouw in `VOORTGANG.md` §4.NIEUW (nummer onbekend).

> **Geen nieuwe generatiefunctie (19-11-2026, LEASE-1).** De leaseadministratie rekent een lesschema uit vaste
> invoer (bedrag, rente, looptijd, restwaarde en btw). Dat is een deterministische berekening, geen model en geen
> gegenereerde tekst. De app classificeert niet en vult geen rente of restwaarde in; het ontwerp staat in
> `docs/LEASE-FO.md` en de bouw in `VOORTGANG.md` §4.NIEUW (nummer onbekend).

> **Geen nieuwe generatiefunctie (19-11-2026, RP-1).** Resourceplanning telt vaste inschattingen en
> capaciteit per week op. Dat is een deterministische berekening, geen model, geen matchscore en geen
> automatische toewijzing. De planner houdt de beslissing; het ontwerp staat in
> `docs/RESOURCEPLANNING-FO.md` en de bouw in `VOORTGANG.md` §4.NIEUW (nummer onbekend).

> **Geen nieuwe generatiefunctie (20-11-2026, BALDOS-1).** Het balansdossier stemt een door de gebruiker ingevoerde
> specificatie af met het grootboeksaldo: een exacte aftrekking in de rekenkern, geen model en geen automatisch
> voorstel voor regels. De opsteller en de tweede persoon houden de beslissing; het ontwerp staat in
> `docs/BALANSDOSSIER-FO.md` en de stand in `VOORTGANG.md` §4.NIEUW (nummer onbekend). Stand 20-11-2026: alleen het ontwerp, de
> rekenkern en het migratieontwerp bestaan (fase 1); opslag, use-cases en pagina zijn `ONTWERP`.

> **Geen nieuwe generatiefunctie (28-11-2026, TERMIJN-1).** Voorschot- en termijnfacturen verdelen de regels van een
> geaccepteerde offerte over termijnen in percentages (⚙️ rekenkundig, `boekhoud_core::termijnschema`; HALF_UP per
> regel, de slottermijn is de rest) en zetten per termijn een conceptfactuur klaar (🤝 akkoord: de gebruiker maakt het
> concept zelf definitief). Er is geen AI, er wordt niets geboekt en niets verzonden. Het ontwerp staat in
> `docs/TERMIJNFACTUREN-FO.md`; de catalogus groeit hier niet omdat het factuurdocument zelf de bestaande
> generatiefunctie van de verkoopfactuur blijft.
>
> **Geen nieuwe generatiefunctie (20-11-2026, BETREG-1).** Betalingsregelingen rekenen een termijnschema en de stand
> per termijn uit een vaste afspraak en de bestaande betalingen (⚙️ rekenkundig, `boekhoud_core::betalingsregeling`).
> Er is geen AI, er wordt niets geboekt en niets verzonden. Het ontwerp staat in `docs/BETALINGSREGELING-FO.md` en de
> stand in `VOORTGANG.md` §4.NIEUW (nummer onbekend). Stand 20-11-2026: alleen het ontwerp, de rekenkern en het migratieontwerp bestaan
> (fase 1); opslag, use-cases en pagina zijn `ONTWERP`.

> **Geen nieuwe generatiefunctie (20-11-2026, GIFT-1).** De giftenadministratie telt vastgelegde giften op per
> donateur, soort, bestemming en periode en vergelijkt ontvangen bedragen met een toegezegd jaarbedrag. Dat is een
> deterministische optelling, geen model en geen gegenereerde tekst. De app kwalificeert niet fiscaal, boekt niet en
> verstuurt niet; het ontwerp staat in `docs/GIFTENADMINISTRATIE-FO.md` en de stand in `VOORTGANG.md` §4.NIEUW (nummer onbekend). Stand
> 20-11-2026: alleen het ontwerp, de rekenkern en het migratieontwerp bestaan (fase 1); opslag, use-cases en pagina
> zijn `ONTWERP`.

> **Vervallen bij het samenvoegen (20-11-2026): F20-14 is niet overgenomen; reserves en fondsen komen uit SV-2.** **Geen nieuwe generatiefunctie (20-11-2026, FONDS-1).** Het register van bestemmingsreserves en -fondsen telt
> ingevoerde mutaties op tot een verloopoverzicht en een afstemming met het grootboek (⚙️ rekenkundig,
> `boekhoud_core::bestemmingsfonds`). De voorstelgegevens voor de resultaatbestemming gaan als memoriaalconcept langs
> de bestaande route (🤝 akkoord); er is geen AI. Ontwerp: `docs/BESTEMMINGSFONDSEN-FO.md`. Stand 20-11-2026: alleen
> het ontwerp, de rekenkern en het migratieontwerp bestaan (fase 1); opslag, use-cases en pagina zijn `ONTWERP`.

> **Geen nieuwe generatiefunctie (20-11-2026, WBSO-1).** De S&O-administratie voor de WBSO telt vastgelegde uren,
> kosten en uitgaven op per project, persoon, maand en verklaring. Dat is een deterministische som (⚙️ rekenkundig),
> geen model en geen berekening van belastingvoordeel; de app dient niets in. Het ontwerp staat in `docs/WBSO-FO.md`;
> alleen de rekenkern en het migratieontwerp bestaan (`ONTWERP` voor de rest).

> **Geen nieuwe generatiefunctie (20-11-2026, VERPL-1).** De verplichtingenadministratie telt vaste bedragen, leidt de
> openstaande verplichting van inkooporders en contracten af en rekent de vrije ruimte per kostenplaats en budgetpost
> uit (`boekhoud_core::verplichting`); zij genereert geen tekst en boekt niets. Het ontwerp staat in
> `docs/VERPLICHTINGEN-FO.md` en de stand in `VOORTGANG.md` §4.NIEUW (nummer onbekend). Stand 20-11-2026: alleen het ontwerp, de
> rekenkern en het migratieontwerp bestaan (fase 1); opslag, use-cases en pagina zijn `ONTWERP`.

> **Geen nieuwe generatiefunctie (20-11-2026, SUBSIDIE-1).** Subsidie- en projectverantwoording telt toegerekende
> kostenregels en uren per kostensoort op en rekent de subsidie als het laagste van percentage × subsidiabel totaal en
> het maximum. Dat is een deterministische berekening, geen model en geen gegenereerde tekst. Percentage, maximum en
> uurtarieven zijn invoer van de gebruiker; de voorwaarden van een regeling worden niet getoetst. Het ontwerp staat in
> `docs/SUBSIDIE-FO.md` en de stand in `VOORTGANG.md` §4.NIEUW (nummer onbekend). Stand 20-11-2026: alleen het ontwerp, de rekenkern en
> het migratieontwerp bestaan (fase 1); opslag, use-cases en pagina zijn `ONTWERP`.
> **Fase 2 (02-12-2026):** migratie 760, opslag `boekhoud_infra::subsidie`, use-cases `boekhoud_app::subsidie` (recht
> *Projecten*), Tauri-commando's, contract en pagina *Boekhouding → Subsidies*; nog steeds geen generatiefunctie en geen AI
> (`docs/SUBSIDIE-FO.md` §15). MySQL/MariaDB, desktop en Playwright `NOT EXECUTED`.

> **Geen nieuwe generatiefunctie (23 en 24-11-2026, VOLG-1 t/m VOLG-7).** De dashboardkaart, de bovenbalkknop en
> de eerste rij van het commandopalet kiezen één openstaande taak en tonen de titel en de toelichting die het
> meldingscentrum, de signalering of het proactief voorstel al bevat. De volgorde is een begrensde,
> deterministische weging; er komt geen taalmodel aan te pas en er wordt geen tekst gegenereerd. De drie plekken
> delen één leesronde en maken geen nieuwe opslag aan (de bestaande bronnen kunnen hun eigen lokale toestand
> bijwerken). Ontwerp en besluiten: `docs/SCHERM-ANALYSE-2026-11-23.md` en `docs/BESLUITEN.md` (VOLG-1 t/m VOLG-7).

> **Geen nieuwe generatiefunctie (02-12-2026).** De uitbreiding van `data/sjablonen/catalogus.json` (789 statische
> sjablonen over alle 28 sectoren inclusief `uitzend`, 4 regio's en 7 documenttypen), de herkomst- en
> verificatiemarkering (`herkomst`, `status`), de filtertellers met terugval op het regionale basissjabloon en het
> overnemen van `SjabloonLayoutConfig` als voorinstelling in `SjabloonEditor` (SJ-11) gebruiken statische catalogusdata
> zonder AI-model of nieuwe rekenfunctie; de rijen 1.4 en 1.5 blijven ongewijzigd. Zie `docs/SJABLONEN-HUISSTIJL-FO.md`
> §2 en §6.

---

## 1. Installatie & inrichting

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 1.1 | **Compleet rekeningschema** bij een nieuwe administratie | ⚙️🧠 | Op basis van rechtsvorm, branche en omzet. Rekeningen, RGS-koppeling, standaard BTW-codes. |
| 1.2 | **BTW-codes en tarieven** | ⚙️ | Uit de actuele tabel met geldigheidsdata. |
| 1.3 | **Nummerreeksen** (factuur, offerte, project, order, crediteur, debiteur) | ⚙️ | Met JA-nummering en voorbeeld. **Gebouwd:** factuur (aaneengesloten) en offerte (O-<jaar>-<volgnummer>, nooit hergebruikt: gaten na verwijderen toegestaan, MVP-taak 14); project/order/crediteur/debiteur volgen. |
| 1.4 | **Factuur- en offertehuisstijl** | 🧠 | Logo, kleuren, typografie, betaalvoorwaarden, standaardtekst. |
| 1.5 | **Factuur-/offertesjabloon** (PDF + UBL) | ⚙️🧠 | Voldoet aan de verplichte NL-factuurvelden. |
| 1.6 | **Bankkoppeling-voorstel** | 🔌 | Rekeningen koppelen op basis van eerdere mutaties. |
| 1.7 | **Boekingsregels** (automatische koppelingen) | ⚙️🧠 | Uit de branche: vaste kosten, btw, btw-aangifte. |
| 1.8 | **Omslagboekingen** (periodiek) | ⚙️ | Huur, abonnementen, afschrijvingen per maand. |
| 1.9 | **Kostenplaatsen en kostendragers** | ⚙️🧠 | Structuur uit branche/omzet. |
| 1.10 | **Voorbeeldadministratie** | ⚙️ | Om te oefenen en als sjabloon te kopiëren. |
| 1.11 | **Concept uit begeleid vastleggen** (*Iets anders vastleggen*, besluit BEGIN-1) | ⚙️🤝 | Uit drie antwoorden (geld in/uit, waarvoor, btw-percentage) maakt de rekenkern de boeking via de controle van een kasmutatie; de gebruiker legt haar zelf vast, of bij eigen geld wordt het een memoriaalconcept dat hij in *Nieuwe boeking* boekt. Geen AI. |
| 1.12 | **Rekeningvoorstel** (crediteuren, voorbelasting, afdracht, kas, bank, privé; BEGIN-1 V3) | ⚙️ | De vorige keuze in deze administratie, anders de enige actieve rekening met de RGS-code van de rol, anders geen voorstel. Altijd zichtbaar en te wijzigen. |
| 1.11 | **Onboarding-stappen op maat** | 🧠 | Op basis van gekozen pakket en branche. |
| 1.12 | **Importmapping** uit een bestaand systeem | 🧠 | Kolom → veld, met voorbeeldwaarden. |

## 2. Bank, betalen & incasso (Open Banking)

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 2.1 | **Mutaties ophalen** van alle gekoppelde rekeningen | 🔌 | CAMT.053/054, automatisch volgens schema. **Gebouwd als bestandsimport ⚙️ (geen koppeling):** camt.053, MT940, MT942 (`TE VALIDEREN`) en ING-CSV (`TE VALIDEREN`), met saldocontrole waar het bestand saldi heeft en de dubbelinvoerregel; dezelfde boeking uit een ander formaat gaat ter controle 🤝. |
| 2.2 | **Saldo's en mutatie-overzicht** | 🔌⚙️ | Per dag/maand; automatisch. |
| 2.3 | **Bankmutatie → grootboek/relatie-voorstel** | 🧠⚙️ | Op basis van eerdere boekingen; bulkbaar. **Gebouwd (sprint 14), regelgebaseerd ⚙️:** voorstel uit eerdere gekoppelde mutaties met dezelfde tegenpartij-IBAN/-naam, de gebruiker accepteert altijd (I6). AI-bron 🧠 en bulkverwerking nog niet gebouwd. |
| 2.3a | **Bankmutaties laten klaarzetten in de AI-werkvoorraad (A03)** | 🧠⚙️🤝 | **Gebouwd (web, 07-11-2026; AI-UITVOER-2, 4, 7, 8):** scherm *Bank › AI-werkvoorraad*. De AI zet per onverwerkte bankmutatie (hoogstens 25 per ronde, oudste eerst) een boeking klaar met dezelfde A03-route en dezelfde context als *Bankmutatie verwerken* (`apps/web/src/paginas/bankAiContext.ts`); een onleesbaar of onzeker antwoord wordt een actie *hulp nodig*. De AI boekt niets: de gebruiker boekt per stuk of in één keer (`ai_actie_uitvoeren`, `ai_acties_uitvoeren`), wijst af zonder effect op het grootboek (`ai_actie_afwijzen`; één knop sinds de review van 07-11-2026, AI-UITVOER-8-R). Een batch vraagt eerst een bevestiging met aantal en som. Een afgewezen mutatie komt niet terug in een volgende ronde (`ai_mutaties_voor_ronde`). Het bedrag is altijd dat van de mutatie (I5). **Autopilot (11-11-2026, AI-UITVOER-12 t/m 14):** per handeling, aanbieder en model te verdienen (laatste 25 afgehandelde acties, ten minste 24 zonder wijziging goedgekeurd), standaard uit, scherm *Instellingen › AI-autopilot* in elke build; aan maakt hij van een klare actie met zekerheid hoog een **concept** (niet in het grootboek), dat de gebruiker definitief boekt of afwijst (kaart *Concepten van de autopilot*); zakt de score, dan zet de app hem uit met een melding. Runtime op Windows niet geverifieerd. |
| 2.4 | **Automatische betalingskoppeling** aan openstaande facturen | ⚙️🤝 | Exact bedrag, referentie, datumvenster. Bij een lager bedrag (gebouwd 17-10-2026): deelbetaling (restant open) of betalingsverschil afboeken op een resultaatrekening; bedragen uit de rekenkern (`boekhoud_core::betaling::bepaal_betaalbesluit`), keuze en bevestiging door de mens; zonder btw-correctie (RA-34). |
| 2.5 | **Omschrijving opschonen** ("PM4JSB.4931" → "webshop bestelling") | 🧠 | Alleen bij niet-matchbare mutaties. |
| 2.6 | **Duplicaat- en dubbele-betalingscontrole** | ⚙️ | Bij betaalpakket. |
| 2.7 | **Betaalpakket** (SEPA-overschrijving) | ⚙️ | Selectie, volgorde, controlebestand. |
| 2.8 | **Incassopakket** (SEPA Incasso / e-DOM) | ⚙️ | Machtigingen, dossier, eerste/recurrent. |
| 2.9 | **Betaalverzoek** bij ontvangen factuur | ⚙️🧠 | Rekening, kenmerk, QR-code. |
| 2.10 | **Rekening-courant-verwerking** (creditcard/PSP) | 🔌⚙️ | Maandelijkse afschrijving naar debiteur. |
| 2.11 | **Cashflowprognose** op basis van openstaand + schema | ⚙️🧠 | 4–12 weken vooruit. |
| 2.12 | **Verplichtingen- en liquiditeitsoverzicht** | ⚙️ | Komende betalingen en ontvangsten. |
| 2.12a | **Liquiditeitsprognose 90 dagen** (dagsaldo, laagste punt, tekort; scenario's *Verwacht* en *Voorzichtig*) | ⚙️ | Gebouwd (LIQ90-B1, 30-11-2026): `treasury::negentig_dagen` (dagreeks, weken afgeleid, herhalende eigen posten, btw ingediend `Zeker`/concept `Onderhanden` op de uiterste betaaldatum, abonnementen alleen in *Verwacht*), `Praktijk::liquiditeit_90_dagen`, Tauri `liquiditeit_90_dagen`, scherm *Bank → Liquiditeit*; migratie 699 (herhaling). Voorlopige aanslagen alleen als eigen post (geen termijnen in de opslag). Geen AI in de bedragen (I5). Desktop-runtime niet geverifieerd. |
| 2.13 | **Uitbetaling van een betaalprovider of marktplaats uitsplitsen en aansluiten** (Mollie, Stripe, PayPal, Shopify Payments, bol) | 🔌⚙️🤝 | **Gebouwd** (22-10-2026, WP-KV-B5; FO §7.6 N3 en §9.2): de gesloten lijst van regeltypen en de aansluiting tot op de cent in `boekhoud_core::uitbetaling`; de app boekt één samenhangende post per uitbetaling (vereffeningen via N2, terugbetalingen, chargebacks, kosten naar "Nog te ontvangen kostenfactuur"), uniek per bronidentiteit, koppelt de bankmutatie en vereffent de kostenfactuur van de provider tegen die balansrekening. **Sinds 23-10-2026 (M4):** de kostenfactuur wordt op crediteur en tijdvak gecontroleerd en moet exact gelijk zijn aan de kosten van dat tijdvak; **H7:** een providerbetaling of uitbetaling kan met `draai_vereffening_terug` worden gestorneerd, waarna de debiteur opent en een volledige credit mogelijk is. **Geen connector en geen netwerk** (Deel D/E); de namen per provider zijn `TE VALIDEREN`. |
| 2.14 | **Aansluitingsoverzicht per tussenrekening** | ⚙️ | **Gebouwd** (24-10-2026, WP-KV-B5; FO Deel H2 en §9.2): `boekhoud_core::uitbetaling::sluit_periode` rekent begin + bewegingen = eind per soort (betalingen, terugbetalingen, chargebacks, teruggedraaide chargebacks, kosten, uitbetalingen). De opslag levert de eerdere uitbetalingen (met hun bewaarde aansluiting), de periodebewegingen zonder teruggedraaide vereffeningen en de open verschillen (uitbetaling zonder bankmutatie met leeftijd, kosten zonder vereffende kostenfactuur, teruggedraaide vereffening). De app toont per verbinding en periode de saldi van de tussenrekening en van "Nog te ontvangen kostenfactuur" uit het grootboek, met CSV-export via de bestaande exporthelpers. Rechten: **Rapportage L** voor het overzicht (een lezer ziet het rapport en niet de inbox), **Koppelingen L** voor de lijst. Het overzicht toont één verbinding per keer; een teruggedraaide vereffening telt niet mee in de bewegingen en verschijnt als open verschil. |
| 2.15 | **Verbindingen, bronrecords en de inbox van verkoopkanalen beheren** (koppelingskader) | ⚙️🤝 | **Gebouwd** (21-10-2026, WP-KV-B4; besluit KV-B2): de crate `boekhoud-verkoopkanaal` (connector-interface, redactie, normalisatie, netwerkregels en de sleutelkluis), migratie 056 met vier tabellen en append-only bronrecords, de app-stroom met handmatig ophalen (10 minuten overlap, wekelijkse afstemming), de inbox met vier tabbladen (*te beoordelen*, *hulp nodig*, *goedgekeurd*, *geboekt*) en de rechtenmodule *Koppelingen*. **Geen connector in productiecode**: de productieleverancier meldt dat de connector van Deel C/D/E volgt; de boekingsfuncties N1-N3 zijn in WP-KV-B5 gebouwd (2.16). **Sinds 24-10-2026:** de voorstelbouwer B8 (order wordt voorstel met btw-controle), het **mappingscherm** B7 (tabblad *Mapping* per verbinding, alleen bestaande btw-codes en omzetrekeningen) en het **vastgelegde voorstel** (migratie 153, waarmee het boeken vergelijkt wat de mens goedkeurde). De voorstelbouwer blokkeert een consumentenorder naar een ander EU-land tot OSS (WP10) bestaat, eist bij 0% een geldige VIES-status en volgt het btw-bedrag van de partij als de andere afrondingsmethode het volledig verklaart (KV-B4 punt 3). Het scherm *Koppelingen - Verkoopkanalen* heeft sinds de integratie van B7 en H2 **vijf** tabbladen: *Externe facturen*, *Vereffenen*, *Uitbetalingen*, *Mapping* en *Instellingen*; een gebruiker met alleen Rapportage-leesrecht ziet uitsluitend *Uitbetalingen* (het aansluitingsoverzicht). **De ophaalplanner B4 (automatisch ophalen bij openen en op een interval) bestaat nog niet.** |
| 2.16 | **Externe verkoopfactuur boeken, crediteren en open posten via de tussenrekening vereffenen** | ⚙️🤝 | **Gebouwd** (22-10-2026, WP-KV-B5; FO §7.6 N1, N2 en B11): een eigen factuurtabel met een uniek extern nummer per verbinding (de eigen nummerreeks blijft ongemoeid), dezelfde rekenkern, onwijzigbaarheid en periodecontrole; een volledige creditfactuur die naar het externe nummer verwijst (alleen zolang er geen betaling op de factuur staat; anders eerst de betaling terugdraaien); de vereffening debet tussenrekening / credit debiteur met de bestaande deelbetalingsregels; de tussenrekeningen per partij, door de gebruiker gekozen of aangemaakt (RGS `ONBEKEND`, seedrij `te-valideren`). De debiteuren, de ouderdomsanalyse, het dashboard, de herinnering en de btw-aangifte lezen dezelfde externe factuur. **Sinds 23-10-2026:** het externe nummer wordt als reeks (prefix, numeriek deel, breedte) bewaard en op gaten/andere prefix gecontroleerd (waarschuwing, geen blokkade; een dubbel nummer blokkeert); een externe ICP-factuur telt mee in rubriek 3b en de opgaaf ICP en een credit verlaagt beide. **Sinds dezelfde datum:** een externe ICP-goederenfactuur kan een vervoersbewijs krijgen (migratie 151, `icp_vervoer_extern` en `icp_vervoersbewijs_extern`); P21 blokkeert zonder bewijs en haalt met geldig bewijs, met dezelfde beoordeling uit `boekhoud_core::icp_vervoer`. **Sinds 23-10-2026 is M6 gebouwd:** het scherm *Koppelingen - Verkoopkanalen* met de tabbladen (externe facturen met detail, reekswaarschuwing en ICP-bewijs; vereffenen met de bankstand; uitbetalingen met de aansluiting; mapping; instellingen per verbinding) en de Tauri-commando's/poortmethoden N1-N3, de tussenrekeningen en het ICP-bewijs. Het scherm toont het openstaande bedrag en de betaalstand uit dezelfde open-postbron als de debiteuren. **Sinds 24-10-2026** bestond de opslag voor de herinnering van een externe factuur (migratie 152), maar weigerde de app haar (F2853). **Sinds 25-10-2026 gebouwd:** een externe factuur krijgt via *Debiteuren* een herinnering, aanmaning en ingebrekestelling met dezelfde kern; bij een particulier gaat zij samen met de eigen vervallen facturen in één veertiendagenbrief (art. 6:96 lid 7 BW); de brief bij de externe herinnering staat in migratie 157; het scherm toont het nummer van de webshop zonder link naar de eigen factuurpagina en de brief noemt dat nummer. Het aansluitingsoverzicht H2 is gebouwd (2.14). De providerconnectors (Deel D/E) blijven buiten scope. |

## 3. Inkoop & kosten

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 3.1 | **Document uitlezen**: leverancier, factuurnr, datum, bedragen, tarief | 🔍🧠 | Scan, foto, PDF, e-mail. **Gebouwd (sprint 18, "Bon scannen"), ⚙️🔍 regelgebaseerd:** een foto of scan (PNG/JPEG) wordt met Windows-OCR (`nl-NL`, lokaal, op een werkthread) gelezen; vaste regels leveren leverancier, btw-nummer, KvK, factuurnummer, datum, totaal, grondslag en btw, elk met de letterlijke bronspan (ADR-0012). Een bedrag zonder letterlijke bron bestaat niet; het totaal moet door de rekenkern kloppen, anders *Hulp nodig* met redenen en kandidaten (niets stilzwijgend ingevuld). De gebruiker kijkt na naast het document en neemt over in het inkoopformulier, waar de kern de btw opnieuw berekent en het totaal exact moet kloppen; de gescande afbeelding wordt bij het boeken het origineel. **Sinds 21-11-2026 (IMAP-1 t/m IMAP-9):** ook een PDF en een UBL/XML uit een lokaal IMAP-postvak worden zo gelezen; het documenttype (factuur, bon, creditnota, betaalverzoek, herinnering, overig) komt regelgebaseerd uit de tekst en A130 zet alleen een factuur of bon klaar. **Sinds 24-11-2026:** prompt, lezer, Boekhoudbot, opslag (migratie 527) en de kaart in de scaninbox voor A132 (betaalverzoek of herinnering) zijn gebouwd. Er wordt niets betaald of geboekt; de gebruiker handelt zelf af. **Sinds 30-11-2026 (SCAN-NAKIJKEN-1, ontwerp inspiratie-01):** het nakijkscherm heeft drie kolommen: de wachtrij uit Binnengekomen (alleen bij een inbox-scan), het document en het paneel *Wat de app las* met per veld *Letterlijk gevonden* (de bronspan staat letterlijk in de OCR-tekst) of *Hulp nodig* zonder waarde, de *Controle van de bedragen* (in het ontwerp *Controle door de rekenkern*; de taaltest weert het woord rekenkern in schermtekst) uit de controles van `boekhoud-ocr`, en het AI-concept met het label *Voorstel van AI, nog niet geboekt*. Markeringen op het document en zoomen ontbreken (geen beeldcoördinaten uit de OCR; geen documentviewer in `packages/ui`). Kwaliteit op echte bonnen (ONBEKEND); een live IMAP-aanmelding bij een provider is niet uitgevoerd. |
| 3.1a | **Documenten uit een lokaal IMAP-postvak** (besluit IMAP-1 t/m IMAP-9) | 🔍⚙️ | **Gebouwd 21-11-2026:** hoogstens tien accounts, server/poort/TLS/gebruikersnaam/wachtwoord, mappenkeuze (standaard INBOX), terugkijken (standaard 3 dagen), verbindingstest, ophalen op een knop of schema, alleen-lezen (`EXAMINE`, `BODY.PEEK[]`), PDF/JPEG/PNG/UBL tot 10 MB naar de scaninbox, dubbelen op SHA-256 geweigerd. Wachtwoord in Referentiebeheer. Ontwerp `docs/IMAP-POSTVAK-FO.md`; ontbrekend: live provider-test, Google-OAuth en automatisch een leverancier aanmaken. |
| 3.2 | **Bon categorisatie** naar grootboek | 🧠⚙️ | Met zekerheidsscore. |
| 3.3 | **Crediteur aanmaken** uit BTW-nummer/IBAN/naam | 🧠⚙️ | + VIES-controle. |
| 3.4 | **Grootboekverdeling** voorstellen (meerdere regels) | 🧠 | |
| 3.5 | **BTW-beoordeling**: tarief, aftrekbaarheid, verlegging, KOR | 🧠⚙️ | Bij twijfel → gebruiker. |
| 3.6 | **Kostenplaats/project toewijzen** | 🧠 | Uit document of uit eerdere regels. |
| 3.7 | **Duplicaatfacturen herkennen** | ⚙️🧠 | |
| 3.8 | **Bestelbon → inkoopfactuur-match** (3-way match) | ⚙️ | |
| 3.9 | **Onkostenverwerking** uit declaraties | ⚙️🧠 | |
| 3.10 | **Betaling van facturen uit de bankstroom** (QR) | 🔌🧠 | Herkende factuur direct betalen. |
| 3.11 | **Leveranciersprofiel opbouwen** | 🧠 | Uit verzameling facturen. |
| 3.12 | **Betalingstermijn en inkoopgedrag** analyseren | ⚙️🧠 | |
| 3.13 | **Wtta-signaal bij inkoop van arbeidskrachten** | ⚙️🤝 | **Gebouwd 28-10-2026 (WTTA-1)** ([`docs/WTTA-FO.md`](docs/WTTA-FO.md) F3): waarschuwing bij het beoordelen van een inkoopfactuur op of na 01-01-2027 van een als uitlener gemarkeerde leverancier of op een rekening met RGS `WBedOvpUik`, als geen toelating is vastgelegd, de laatste controle *niet toegelaten* zegt of verouderd is; boeken blijft mogelijk; datums uit `data/belasting/wtta-parameters.csv`. |
| 3.14 | **Indicatie inlenersaansprakelijkheid per uitlener** | ⚙️ | **Gebouwd als indicatie (K5-5; 18-11-2026 bijgewerkt):** gefactureerd en op de G-rekening gestort per jaar; het risico volgens het 35%-vermoeden (art. 34a IW 1990) alleen als de gebruiker de grondslag kiest. Geen betaling, geen vrijwaringsclaim. De gebruikers teksten noemen de bron nog niet; zie `docs/onderzoek/OPEN-PUNTEN-2026-11-18.md` §5. |
| 3.14b | **Goedkeuringsroute van een inkoopfactuur** (vier-ogen) en de uitsluiting uit de betaalrun | ⚙️🤝 | **Gebouwd** (punt 40, 11-11-2026, migratie 387): `boekhoud_bedrijfsvoering::inkoopgoedkeuring` kiest de regel (drempel inclusief btw, kostenplaats) en leidt de stand af uit de besluiten; de mens keurt goed, af of stuurt door. Goedkeuren boekt en betaalt niets (I6, I7). Standaard uit. Zie `FUNCTIONEEL-DESIGN.md` §5.4. |
| 3.14c | **Goedkeuringsroute van een inkooporder** (vier-ogen, stappen met gebruikers of eigen rollen Teamleider/Directie, drempel exclusief of inclusief btw) | ⚙️🤝 | **Laag onder het scherm gebouwd** (AUDIT-ONAF-R10-D, 21-11-2026, migratie 448 op de tak): de regels van 3.14b (`kies_regel`, `stand`, `controleer_besluit`); bij *inclusief btw* rekent de rekenkern de btw per orderregel (HALF_UP per regel, `orderbedrag_inclusief_btw`). De mens vraagt aan en keurt goed, af of stuurt door; de aanvrager nooit. Boekt en bestelt niets (I6, I7). Zonder regel of met de instelling *geen* uit. Scherm gebouwd (21-11-2026, `#/inkoop/orders/goedkeuren`, Stitch R10). Sinds AUDIT-ONAF-R10-E: ontvangst en drie-wegcontrole bij een wachtende of afgekeurde order standaard geweigerd, instelbaar als *toestaan met zichtbare waarschuwing* (migratie 449 op de tak); goedkeurders krijgen de melding `crediteuren.inkooporder_goedkeuren`. Zie `docs/BEDRIJFSVOERING-FO.md` §2.4. |
| 3.15 | **Betaalvoorstel met G-rekeningdeel** | ⚙️🤝 | **Gebouwd als voorstel (K5-5):** de gebruiker voert het percentage zelf in; het G-deel is HALF_UP op centen en de rest het verschil. Geen betaalbestand en geen boeking; de koppeling met de betaalrun ontbreekt nog. |

## 4. Verkoop & facturatie

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 4.1 | **Offerte uit opdracht** (mail, telefoonnote, scan) | 🧠 | Regels, bedragen, voorwaarden. |
| 4.2 | **Offerte naar verkooporder naar factuur** | ⚙️ | Een klik overnemen. **Gebouwd:** offerte naar conceptfactuur; sinds 11-11-2026 (punt 50, migratie 385) ook offerte naar verkooporder, levering (met voorraadafgifte bij een voorraadartikel) en conceptfactuur van alleen het geleverde en nog niet gefactureerde; bedragen uit de kern (btw per regel HALF_UP), nooit definitief of verzonden (I7). Ordernummer uit de nummerreeks `VO-JJJJ-`. |
| 4.2a | **Pakbon, deellevering en backorder** (F20-05, 20-11-2026) | ⚙️🤝 | Vanuit een bevestigde verkooporder een levering als concept voorbereiden, verzenden met een doorlopend pakbonnummer (PB-JJJJ-NNNN), afdrukken en zo nodig annuleren met een tegenlevering; het restant per orderregel staat in het backorderoverzicht. Nooit meer dan besteld minus geleverd (rekenkern en database). Conceptfactuur van wat geleverd en nog niet gefactureerd is, met de pakbonnummers; nooit definitief of verzonden (I7). **Stand 28-11-2026 (fase 2):** migratie 670 (SQLite en MySQL), opslag, use-cases met rechten en audit, Tauri-commando's, contract en de pagina *Leveringen* met pakbonafdruk gebouwd; annuleren brengt een voorraadartikel terug tegen de kostprijs van de afgifte (LEVER-11). Geen cloudroute (zoals de verkooporders). Testuitkomsten met datum en omgeving: `VOORTGANG.md` (`docs/LEVERINGEN-FO.md`, LEVER-1 t/m LEVER-11). |
| 4.3 | **Factuurregel-omschrijvingen** | 🧠 | "Uren frontend-ontwikkeling". |
| 4.4 | **Uurtarief-factuur uit urenregistratie** | ⚙️ | Regels uit uren + kosten. |
| 4.4a | **Werkbon naar conceptfactuur** (F20-08, 20-11-2026) | ⚙️🤝 | Van een gereedgemelde werkbon (uren, materiaal, voorrijkosten) één conceptfactuur maken met één regel per werkbonregel; bedragen exclusief btw uit de kern (`aantal × prijs` HALF_UP per regel). Btw-code, omzetrekening en levering/dienst kiest de gebruiker op het concept; nooit definitief of verzonden (I7). **Stand 20-11-2026 (fase 1):** rekenkern `boekhoud_core::werkbon` gebouwd en migratieontwerp 427 geschreven (niet aangesloten); opslag, use-cases en pagina `ONTWERP` (`docs/WERKBONNEN-FO.md`, WERKBON-1 t/m WERKBON-13). **Stand 25-11-2026 (fase 2, tak `ccr-f9d346e4-f20-08`):** migratie 600, opslag, conceptkoppeling (gedeelde teller, terugzetten bij een verwijderd concept, factuurnummer bij definitief), use-cases met de module *Werkbonnen* en "alleen eigen bonnen" (FEAT20-6), Tauri-commando's en de pagina gebouwd; wat niet is gebouwd staat in FO §14. |
| 4.NIEUW | **Werkbonplanning, tijdvakken en live volgen** (WERKBON-ROUTE-1 t/m 18, 29-11-2026) | ⚙️🔌 | Bezoeken per dag en per klant plannen, de route lokaal optimaliseren, een tijdvak per bezoek instellen, de afspraakmail automatisch via de cloud versturen (smalle uitzondering WERKBON-ROUTE-1), een publieke volgpagina met een locatiecel van ongeveer 1 km en een teller "nog te gaan". De financiële werkbon blijft lokaal; de cloud bewaart alleen de planningsvelden (WERKBON-ROUTE-6). **Stand 29-11-2026:** ontwerp `docs/WERKBON-ROUTEPLANNING-FO.md` en de besluiten zijn `GESCHREVEN`; de routekern `packages/route` is gebouwd met 15 tests; de cloudplanning-API met migraties 937/938, de publicatieactie met vaste afspraakmail, de publieke volg-API en volgpagina, de trackingupdate en de webplanning (desktop/browser) zijn gebouwd en getest (12 featuretests, 304 asserties; web-tests en build groen). De native mobiele planning met device grant/DPoP (aanvraag, goedkeuring, lijst, nieuw, bewerken, verwijderen, status, publiceren, locatie en route-suggestie), de cloudinstellingen (migratie 940) en CORS met allowlist zijn gebouwd en getest; de DPIA en medezeggenschap staan als concept en de Android-debug-APK is gebouwd. Nog niet gedaan: installatie op een toestel/emulator, de volledige end-to-end run tegen een echte cloudomgeving en de overige Stitch-toestanden. |
| 4.4b | **Werkbon vastleggen op de telefoon** (WERKBON-MOB-1, 28-11-2026) | ⚙️🤝 | De Android-metgezel legt een werkbon vast en vult hem aan (uren, materiaal, voorrijkosten, foto's, status, akkoord met handtekening) via ondertekende verzoeken aan de eigen computer; de rekenkern daar bepaalt de bedragen en de overgangen, de telefoon rekent en boekt niet en maakt geen factuurconcept. Rechtstreeks via de use-cases, niet via een conceptinbox zoals WERKBON-MOB-1 beschrijft: voorstel WERKBON-MOB-3, nog te beslissen. Gebouwd: de use-cases en de routes op de computer en het scherm *Meer → Werkbonnen* in de app; niet op een toestel geprobeerd (`docs/WERKBONNEN-FO.md` §16). |
| 4.5 | **PDF/UBL-e-factuur** met huisstijl | ⚙️🧠 | Alle verplichte NL-velden. |
| 4.5a | **Conceptinkoopfactuur uit ontvangen UBL-e-factuur** | ⚙️🤝 | Gebouwd 08-11-2026 (UBL-IN-1 t/m 5, `docs/BESLUITEN.md` §113a): het formulier wordt gevuld, de rekenkern beoordeelt, boeken alleen na akkoord; XML als origineel. Geen Peppol-ontvangst. |
| 4.6 | **Factuur-e-mail met iDEAL/QR** | ⚙️🧠 | |
| 4.7 | **Periodieke facturen** uit een abonnement/sjabloon | ⚙️ | **End-to-end gebouwd** (V120/P-03): abonnementen, MRR, proefperiode, pauze en per moment één concept; route `verkoop/abonnementen`. Een sjabloon als bron is nog niet gebouwd |
| 4.7s1 | **Contributieronde** (stichting en vereniging): per lid en lidsoort één conceptfactuur voor een periode, met pro rata (hele periode of naar tijd) en uitsluitingen met reden | ⚙️🤝 | Gebouwd zonder scherm 20-11-2026 (SV-3, `docs/STICHTING-VERENIGING-FO.md` §4.4): kern `leden`, migratie 424, opslag, use-case en Tauri; concepten pas na uitdrukkelijke bevestiging van aantal en totaal, nooit definitief of verzonden (I6, I7); idempotent per lid, lidsoort en periode. Scherm *Verkoop → Leden en contributie* gebouwd 21-11-2026 (ontwerp sv3-05). Geen AI. |
| 4.7s2 | **Ledenverloop** per lidsoort (begin, instroom, uitstroom, eind; uitstroom per reden) | ⚙️ | Gebouwd 20-11-2026 (SV-3, FO §4.6); scherm 21-11-2026 (ontwerp sv3-06). |
| 4.7s3 | **Lidnummer** per relatie, door de app uitgegeven en nooit hergebruikt | ⚙️ | Gebouwd 20-11-2026 (SV-3, FO §4.3); in het scherm in de ledentabel en bij lid toevoegen (ontwerpen sv3-01, sv3-03). |
| 4.7s4 | **ANBI-publicatielijst met termijn** (stichting en vereniging): de acht onderdelen van art. 1a lid 7 AWR-regeling per boekjaar met markering en de uiterste datum zes maanden na het boekjaar | ⚙️🤝 | Gebouwd 21-11-2026 (SV-6, FO §7.2): de app publiceert niets. |
| 4.7s5 | **Signaal standaardformulier ANBI**: baten of lasten tegenover de grens, met waarschuwing vanaf de strengere lezing | ⚙️ | Gebouwd 21-11-2026 (SV-6, FO §7.3); waarden uit `data/belasting/stichting-vereniging-parameters.csv`, buiten 2025-2026 `ONBEKEND`. |
| 4.7s6 | **Signaal vrijstelling Vpb** (art. 6 Wet Vpb 1969) op de winst die de gebruiker opgeeft | ⚙️ | Gebouwd 21-11-2026 (SV-9, FO §8.3): de app dient niets in en bepaalt de winst niet. |
| 4.7s7 | **Register van uitkeringen** van een stichting (art. 2:290 BW) | ⚙️ | Gebouwd 21-11-2026 (SV-9, FO §8.3): boekt niets, berekent de 25 procent niet, kent geen verwijderen. |
| 4.7s8 | **Toets van vrijwilligersvergoedingen** (stichting en vereniging): per vrijwilliger per maand en per kalenderjaar tegenover de maxima van de vrijwilligersregeling (2026: € 220 en € 2.200, uurgrens € 5,75 en € 3,40), met signalen | ⚙️ | Gebouwd 21-11-2026 (SV-7, FO §8): kern `vrijwilligers`, `data/belasting/vrijwilligersregeling.csv`, migratie 480, opslag, use-case, Tauri en het scherm *Relaties → Vrijwilligers*; een overschrijding is een waarschuwing, geen blokkade; jaren zonder bekende bedragen zijn `ONBEKEND` en niet getoetst; geen loonadministratie. Geen AI. |
| 4.7s9 | **Register van vrijwilligersvergoedingen** met intrekken en, voor geld, een conceptboeking die pas na akkoord boekt en met een tegenboeking terug te draaien is | ⚙️🤝 | Gebouwd 21-11-2026 (SV-7, FO §8.1.3 en §8.1.6): onveranderlijk register (bewaarplicht), de gebruiker kiest kosten- en betaalrekening (geen RGS-code bekend), I4, I6. |
| 4.7s11 | **Signaal gift van een bedrijf: tegenprestatie** (stichting en vereniging): melding zolang een gift van een relatie met soort *bedrijf* in het lopende jaar niet is beoordeeld; per gift legt een mens vast of er een tegenprestatie is (dan sponsoring) | ⚙️ 🤝 | Gebouwd 28-11-2026 (GIFT-TEGENPRESTATIE-1; soort `belasting.gift_tegenprestatie`, migratie 690). Boekt niets; geen AI. |
| 4.7s10 | **Signaal fondswervingsgrenzen** (stichting en vereniging): ontvangsten per jaar uit fondswervende leveringen en diensten tegenover de grenzen van art. 11 lid 1 onderdeel v | ⚙️ | Kern gebouwd 21-11-2026 (SV-8, `boekhoud_core::btw_fondswerving`); aangesloten op het meldingscentrum 21-11-2026 (soort `belasting.fondswerving_grens`, SV-48), met de instelling *sportorganisatie* voor de dienstengrens van € 50.000 (SV-47, zonder scherm). Geen AI. |
| 4.7s11 | **Transactienummer periodieke gift** (cijfers, ten hoogste vijftien, nooit hergebruikt) en stand per jaar (toekomstig, loopt, achter, afgelopen) | ⚙️ | Gebouwd 21-11-2026 (SV-4, `docs/STICHTING-VERENIGING-FO.md` §5.2): kern `giften`, migratie 484 (op de tak plaatshouder 441), opslag, use-case, Tauri en de pagina Giften en donateurs. Geen AI. |
| 4.7s12 | **Jaaroverzicht van giften** per gever (geen voorgeschreven model, D6; contant apart met voetnoot) | ⚙️🤝 | Gebouwd 21-11-2026 (SV-4, FO §5.3), met afdrukken; CSV-export niet gebouwd. De app verstuurt niets (I7). Geen AI. |
| 4.7a | **Contributiefacturen** per lid en periode uit de ledenadministratie van SV-3 (`docs/STICHTING-VERENIGING-FO.md` §4, SV-23 t/m SV-43); F20-12 (LEDEN-1 t/m LEDEN-12) is ingetrokken (LEDEN-INTREK-1, 25-11-2026) | ⚙️🤝 | De contributieronde van SV-3 maakt conceptfacturen per lid en periode (maand, kwartaal, jaar); de mens keurt. Halfjaarperioden en een zelf gekozen eerste maand zijn een mogelijke latere uitbreiding van SV-3, niet gebouwd. De ongebruikte rekenkernmodule `boekhoud_core::ledenadministratie` van F20-12 is verwijderd. |
| 4.8 | **Creditnota** bij retour of fout | ⚙️🧠 | |
| 4.9 | **Betalingsherinneringen** (3 stappen) | ⚙️🧠🤝 | Zie `data/sjablonen/`. Stadium, incassokosten en rente: rekenkern (`boekhoud_core::herinnering`, gebouwd sprint 21); tekst: sjabloon; vastleggen en versturen: mens. Sinds 07-11-2026 (batch 2 van AI-UITVOER, rij 18.8) kan A06 (prompt 30, hersteld na F87) in de briefeditor een **persoonlijke alinea** voorstellen naast de wettelijke tekst; termijn (14 dagen na ontvangst bij een particulier), bedrag, kosten en rente blijven uit de kern komen. |
| 4.10 | **Incassobrief** | ⚙️🧠🤝 | Standaard conform art. 6:96 BW. Gedekt door 4.9: het stadium *ingebrekestelling* (veertiendagenbrief), de incassokosten (WIK) en de rente uit de rekenkern, het wettelijke sjabloon en de persoonlijke alinea van A06; vastleggen en versturen: mens (I7). Een aparte AI-functie is niet gebouwd (besluit §156 AI-INCASSO-1 in `docs/BESLUITEN.md`, open vraag aan de operator). |
| 4.10a | **Eén veertiendagenbrief voor meer facturen** van een particulier, met één vergoeding over het totaal | ⚙️🤝 | Gebouwd (WP4b): rekenkern `wik_bundel` (art. 6:96 lid 7 en 8 BW, art. 2a Besluit); vastleggen en versturen: mens. |
| 4.10b | **Signaal en voorstel: btw terugvragen bij een oninbare factuur**, en de correctie bij een latere ontvangst | ⚙️🤝 | Gebouwd (WP4b): rekenkern `boekhoud_core::oninbaar` (art. 29 Wet OB 1968); boeken pas na akkoord (I6). |
| 4.10c | **Voorziening dubieuze debiteuren en boekingsvoorstel** (dotatie of vrijval) | ⚙️🤝 | **Gebouwd** (punt 39, 11-11-2026): rekenkern `boekhoud_core::dubieus` (openstaand × percentage, HALF_UP per regel, vijf ouderdomsklassen, specifieke beoordeling); de percentages en rekeningen kiest de gebruiker zelf (geen standaard, G4); het voorstel is een memoriaalconcept en boeken pas na akkoord (I6). Zie `FUNCTIONEEL-DESIGN.md` §5.2. |
| 4.10d | **Melding bij een overschreden kredietlimiet** van een relatie (`debiteuren.kredietlimiet`) | ⚙️ | **Gebouwd** (punt 17, 11-11-2026): `boekhoud_core::relatie::boven_kredietlimiet` (strikt groter, zonder afronding) op het openstaande bedrag uit de ouderdomsanalyse; de planner van het meldingscentrum maakt en lost de melding op; alleen een melding, **nooit een blokkade**. Telefoon, contactpersonen, kredietlimiet en incassotype zijn velden van de relatiekaart (migratie 384). `FUNCTIONEEL-DESIGN.md` §5.2. |
| 4.10e | **Vertrouwensscore** per klant en leverancier (percentages uit de eigen administratie, band en harde signalen, met uitleg per telling) | ⚙️ | **Gedeeltelijk gebouwd** (02-12-2026): rekenkern `boekhoud-bedrijfsvoering/src/vertrouwen.rs`, use-cases `boekhoud-app/src/vertrouwen.rs` (score per rol met rechten per bron, instellingen), tabel `vertrouwen_instelling` (migratie 728, plaatshouder), Tauri-commando's en contract; de cloud rekent niet. **Schermen, melding bij verslechtering (§7.4) en de hernoeming naar *Leverprestatie* nog niet gebouwd.** Ontwerp: `docs/VERTROUWENSSCORE-FO.md`, `design/ontwerp-vertrouwensscore/`; geen model, geen opgeslagen score, nooit een blokkade. |
| 4.11 | **Debiteurenstatus opvolgen** (agent) | ⚙️🔌 | Automatisch volgens beleid. |
| 4.12 | **Korting/btw-correcting** bij foutboeking | ⚙️ | |
| 4.13 | **Verkoopvoorstel uit een webshoporder** (WooCommerce, Shopify, CSV-import) | 🔌⚙️🤝 | **Ontwerp** (`docs/KOPPELINGEN-VERKOOPKANALEN-FO.md` Deel C en E): order ophalen, btw per regel door de rekenkern, voorstel in de inbox "Binnengekomen verkopen", akkoord door de mens. **Kader en boekingsfunctie gebouwd** (WP-KV-B4 en WP-KV-B5): de inbox, de bronrecords, de redactie, de cursor, de rechten en N1 (de externe verkoopfactuur) staan; de connector zelf (Deel C/E) volgt. **Sinds 24-10-2026:** de voorstelbouwer B8 bouwt uit een order een echt voorstel met btw-controle (mapping, rekenkern en `verklaar_btw`) en de inbox boekt een goedgekeurd record als externe factuur (B2); de mapping stelt de gebruiker in op het tabblad *Mapping*. |
| 4.14 | **Creditnota bij een retour uit de webshop**: volledig, of gedeeltelijk met het tarief van de oorspronkelijke regel | 🔌⚙️🤝 | **Ontwerp** (`docs/KOPPELINGEN-VERKOOPKANALEN-FO.md` §5.5 en N4; besluit KV-E4). **Gebouwd** (21-10-2026, WP-KV-B3): de volledige creditering blijft ongewijzigd en de gedeeltelijke creditnota per regel staat in `boekhoud_core::creditnota` met migratie 054, de app-functie `leg_creditnota_vast` en een dialoog op de factuurpagina. **Sinds 25-11-2026 (AUDIT-ONAF-P12-B1):** ook na een (deel)betaling; het al betaalde deel gaat ⚙️ naar een gekozen passiefrekening (`credit_overschotrekeningen`); de keuze in de dialoog is nog niet gebouwd (ontwerp `creditnota-overschot-01-licht`, ACCEPTED WITH NOTES). **AUDIT-ONAF-P12-C2/C3:** ook de volledige creditfactuur van een betaalde factuur (`crediteer_betaalde_factuur`, migratie 530) en de externe factuur; Tauri-commando `credit_overschotrekeningen`. |
| 4.15 | **Betaallink op de verkoopfactuur** (Mollie) | 🔌⚙️🤝 | **Ontwerp** (idem H1). Bedrag uit de rekenkern, verzenden door de mens. Niet gebouwd. |
| 4.16 | **Mappingvoorstel** (categorie → omzetrekening, tarief → btw-code, CSV-kolom → veld) | 🧠🤝 | **Ontwerp** (idem H3). Geen bedragen, alleen bestaande codes; zonder model handmatig. Niet gebouwd. |
| 4.17 | **Huisstijlpakket per branche** (factuur, offerte, briefpapier, envelop, visitekaartje in drie uitvoeringen, offertemap, notitieblok, pen, bedrijfskleding) met aanpasbare stijl en een schakelaar voor de QR-betaalcode | ⚙️🤝 | **Ontwerp** (`docs/SJABLONEN-HUISSTIJL-FO.md`, SJ-1 t/m SJ-6). **Deels gebouwd:** sinds 05-11-2026 de QR-betaalcode op de factuur (`boekhoud_core::betaalcode`, commando `factuur_betaalcode`, weergave en keuzevakje in de huisstijlwizard; `VOORTGANG.md` §4.108), sinds 01-11-2026 de **experimentele Stitch-BYOK-wizard** met een bewaarbare huisstijlversie (besluit STITCH-BYOK-1, `docs/BESLUITEN.md` §66; migratie 195), en sinds 02-12-2026 de uitgebreide deterministische sjablonencatalogus (`tools/genereer-catalogus.mjs` → `data/sjablonen/catalogus.json`, 789 sjablonen over alle 28 `SjabloonSector`-waarden inclusief `uitzend`, 4 regio's en 7 documenttypen inclusief `brief`, elk met `herkomst` en `status` conform D8 en fiscale grenzen uit `data/belasting/btw-parameters.csv`), filtertellers en regionale terugval in `SjablonenCatalogus`, starter-voorinstelling in `SjabloonEditor` (SJ-11) en sectorspecifieke voorvertoning via `kiesSectorFactuurSjabloon` in `StitchHuisstijlWizard`. |
| 4.18 | **Drukwerk bestellen bij een drukker uit de partnergids** met drukklare pdf en bevestiging door de gebruiker | 🔌🤝 | **Ontwerp** (idem §7). Drukker en doorgeefroute `ONBEKEND`; niets gebouwd. |
| 4.19 | **Onboardinglijst nieuwe medewerker** (administratie, werkplek, gereedschap, mobiliteit, verzekering) met aanbieders uit de partnergids en optionele AI-suggesties | ⚙️🧠🤝 | **Ontwerp** (`docs/MEDEWERKER-ONBOARDING-FO.md`, OB-1 t/m OB-5). Niet gebouwd. |

## 5. Projecten, uren & ritten

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 5.1 | **Projectaanmaak** uit offerte/opdracht | 🧠⚙️ | |
| 5.2 | **Urentiket naar klant** | 🧠 | Per week/maand. |
| 5.3 | **Rittenregistratie** uit locatiegegevens | 🔍🧠 | Foto → datum/bestemming. |
| 5.3a | **Ritregistratie en rittenstaat** (afstand uit de kilometerstanden, totaal per soort, aansluitcontrole, CSV-export) | ⚙️ | **Gebouwd** (punt 26, 11-11-2026): rekenkern `boekhoud_core::ritten` (afstand = eindstand − beginstand, aansluiting van de kilometerstand, totalen per soort); de gebruiker legt de ritten zelf vast (geen AI, geen locatiegegevens); de grens voor privékilometers komt alleen uit `data/belasting/winst-parameters.csv`; zie `FUNCTIONEEL-DESIGN.md` §5.10. 5.3 (uit foto of locatie) blijft **Ontwerp**. |
| 5.4 | **Projectrapport** (omzet vs. uren vs. budget) | ⚙️🧠 | |
| 5.5 | **Fictieve loonkosten IB-ondernemer** berekenen | ⚙️ | Urenwaarde → winst uit arbeid. |
| 5.6 | **Werkplekbezetting** plannen | ⚙️ | |

## 6. Btw & belasting

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 6.1 | **BTW-aangifte** (maand/kwartaal/jaar, kolom 1 & 2) | ⚙️ | Uit de boekingen. Rubrieken 2a, 4a en 4b sinds MVP-5 uit verlegde inkoop; 1c, 1d en 3c nog niet berekend (`docs/BTW-AANGIFTE-BEREKENING.md` §6). |
| 6.2 | **21-puntencontrole** + rapport | ⚙️ | Bij afwijking: punt + toelichting. |
| 6.3 | **ICP-aangifte** uit 0%-facturen | ⚙️ | Met aansluitcontrole op rubriek 3b. De VIES-status per afnemer (P08) komt sinds MVP-6 uit de handmatig vastgelegde controle (6.17). De opgaaf is op de pagina Btw-aangifte per afnemer zichtbaar (met facturen en VIES-uitkomst) en als CSV te exporteren. |
| 6.4 | **OSS-rapportage** | ⚙️🧠 | Cross-border B2C. **Gebouwd:** kwartaaloverzicht, drempel, correcties en de CSV-export (30-11-2026; UTF-8 BOM, `;`, decimale komma, totaalregel, geen export bij een leeg kwartaal). PDF-export, ECB-koersophaler en factuuraanmaak zijn nog `ONTWERP`; zie `docs/OSS-KASSTELSEL-ICP-FO.md` §1.5 en §5.4. |
| 6.5 | **KOR-aangifte** + statusbeheer + melding | ⚙️ | |
| 6.6 | **Fiscale memo** bij afwijkende post | 🧠 | "Waarom 9%?" in gewone taal. |
| 6.7 | **Betaalverzoek** (kenmerk + bedrag) | ⚙️ | |
| 6.8 | **BTW-aangifte elektronisch verzenden** | 🤝 | Na bevestiging. |
| 6.9a | **Dividend bv in vier stappen** | ⚙️ 🤝 | Memoriaalconcepten voor vaststelling, terbeschikkingstelling met inhouding (15%, `data/belasting/dividendbelasting-parameters.csv`), betaling en afdracht; instelling "netto op 2310" (R4-7b); taak met uiterste datum en invulhulp aangifte dividendbelasting; boekt en verzendt niets zelf (I6, I7). Gebouwd: R4-7, tak `mvp-dividend` (te beoordelen). |
| 6.9 | **IB/Vpb-aangifte-grondslagen** | ⚙️ | Jaarrekening-aangifte; fiscale winstberekening (indicatie) met R1–R11 (RA-39 t/m RA-47; naam volgens besluit R3-1, geen "IB-forfait"); memoriaalvoorstel last Vpb als concept na bevestiging (RA-46). Gebouwd: MVP-taak 24. |
| 6.10 | **Verleggingsregel-check** (EU, Rijk, bouw/ABC) | ⚙️🧠 | Waarschuwt bij twijfel. |
| 6.11 | **BTW-correcties** verwerken | ⚙️🤝 | Latere perioden. **Gebouwd 21-10-2026 (taak 27):** toewijzen aan het gecorrigeerde tijdvak, meting S11 zonder salderen (P17). |
| 6.12 | **Teruggaaf bij oninbaarheid** (art. 29 Wet OB): signaal per open vordering en voorstel voor een negatieve regel 1a/1b; bij latere ontvangst een positieve regel | ⚙️🤝 | **Ontwerp** (`docs/KOPPELINGEN-VERKOOPKANALEN-FO.md` §9.2; besluit KV-D2). Niet bij het kasstelsel. **Gebouwd (WP4b nalevingsaudit, migratie 087; één route bij Debiteuren sinds de merge van 21-10-2026):** signaal per open vordering (vervaldatum + 1 jaar of de dag waarop vaststond dat niet wordt betaald), voorstel per codeversie, boeken na akkoord met registratie, en de positieve correctie bij latere ontvangst. Het memoriaalvoorstel van taak 27 (SUP-14) op de suppletiepagina is vervallen; die pagina verwijst naar Debiteuren. Zie 4.10b. |
| 6.13 | **Verdeling van verzendkosten over btw-tarieven** naar verhouding van de vergoedingen | ⚙️ | **Gebouwd 21-10-2026 (WP-KV-B2; besluit KV-B5).** `boekhoud_core::verdeling::verdeel`: een regel van het soort *verzendkosten* valt bij de berekening uiteen in een deelregel per tarief van de goederenregels, naar verhouding van hun vergoeding exclusief btw; elk deel HALF_UP op centen en het restcent naar de grootste tariefgroep (bij gelijke grootte het hoogste tarief). De factuur, de journaalpost en de btw-aangifte krijgen zo per tarief de juiste rubriek. Een gemengde order met 0% of een vrijstelling wordt geweigerd met een Nederlandse reden (*Hulp nodig*). Migratie 082 (`factuurconceptregel.regelsoort`), het contract en het factuurscherm zijn meegewerkt. De voorstelbouwer van de verkoopkanalen (WP-KV-C) bestaat nog niet; elke voorstelbouwer die een `Concept` opbouwt, krijgt de verdeling via `boekhoud_core::factuur::beoordeel`. |
| 6.14 | **Afrondingscontrole per regel of per factuurtotaal per tarief** | ⚙️ | **Gebouwd 21-10-2026 (WP-KV-B1; besluit KV-B4, uitzondering op I2).** De administratie kiest één methode (instelling met ingangsdatum, migratie 055); de factuur legt de gebruikte methode vast (I3), de factuur toont haar tariefsubtotaal met de afronding per tarief en de aangifte rekent haar per post na (P01 en P05, dat de nettobedragen per codeversie groepeert). `verklaar_btw` verklaart een opgegeven btw-bedrag uit de regels (per regel, per tarief of geen van beide) voor de verkoopkanalen (Deel C/D/E, nog niet gebouwd). |
| 6.15 | **Vervoersbewijs ICP**: vastleggen en beoordelen per intracommunautaire levering van goederen, als onderdeel van controlepunt P21 | ⚙️🤝 | **Gebouwd 21-10-2026 (WP-KV-ICP; besluit KV-E3, optie 1; migratie 083).** Per levering: vervoerswijze, bewijsstukken (lid 3 a / 3 b / verklaring afnemer / ander bewijs) en een menselijk oordeel; de kern beoordeelt (vermoeden, beoordeeld voldoende, te beoordelen, ontbreekt, onvoldoende) volgens art. 45 bis Uitv.vo. 282/2011 en de tiende-dagregel. P21 keurt de aangifte af bij ontbrekend of onvoldoende bewijs (boeken blijft mogelijk) en signaleert te beoordelen bewijs; de opgaaf ICP toont de status per afnemer. Een dienst en een creditfactuur vragen geen bewijs. **Sinds 23-10-2026** geldt dezelfde route voor een **externe** ICP-goederenfactuur: bewijs en oordeel staan in `icp_vervoer_extern`/`icp_vervoersbewijs_extern` (migratie 151), de app voert beide bronnen samen en P21 blokkeert alleen zonder geldig bewijs. De schermen (`docs/FO-ICP-VERVOERSBEWIJS.md` §8), de M6-schermen voor externe facturen, vereffenen en uitbetalingen zijn gebouwd; de ICP-schermen en de herinneringen (§5.4) zijn **niet** gebouwd. |
| 6.16 | **Suppletie btw** (concept per rubriek, termijn, verplichting, CSV-export, zelf ingediend vastleggen) en de **afrekening** na beschikking of naheffingsaanslag als voorgestelde boeking | ⚙️🤝 | **Gebouwd 21-10-2026** (taak 27, MVP-7; `docs/BTW-AANGIFTE-BEREKENING.md` §11). Geen verzending (I7). |
| 6.17 | **VIES-status per btw-id voor P08 en de 0%-factuur** uit de VIES-controles | ⚙️🤝 | **Gebouwd 20-10-2026 (MVP-6, V075, migratie 038); netwerkcontrole 21-10-2026 (KV-V177, WP-KV-A2).** De gebruiker legt de uitkomst vast (🤝) of laat de app het btw-id op verzoek bij de officiële EU-dienst controleren (⚙️ netwerk, rechtstreeks van de pc, nooit op de achtergrond; `crates/boekhoud-vies` is workspace-lid); de kern bepaalt de status: de laatste controle beslist, een geldige controle telt voor een aangiftetijdvak vanaf de eerste dag van dat tijdvak (behoudende keuze, open vraag F922). Een storing wijzigt de status nooit. Geen controle bij het opslaan van een relatie of bij verzenden, geen caching en geen schema. De netwerkroute is alleen met wiremock getest; de live-dienst is niet getest (NOT EXECUTED, `VOORTGANG.md` F2742). `FUNCTIONEEL-DESIGN.md` §5.2. |
| 6.18 | **Proactief voorbereide belastingaangifte** (btw, opgaaf ICP, inkomstenbelasting) kort vóór de uiterste datum, met een melding op het dashboard | ⚙️🧠 | **Gebouwd 24-10-2026** (besluit AI-PRO-1): de rekenkern berekent het concept; het lokale model schrijft alleen een toelichting zonder bedragen (I5). Standaard uit, experimenteel; alleen met lokaal AI. Er wordt niets ingediend (I7). |
| 6.19 | **Anonieme kostenschatting van AI-werk** (soort werk en tokens, geaggregeerd; gemiddelde en eventueel een bedrag) | ⚙️ | **Gebouwd 24-10-2026** (besluit AI-TEL-1): alleen soort werk en tokens, zonder identificatie; de backend toont een gemiddelde vanaf een drempel en geen bedrag zonder ingestelde prijs. `docs/LARAVEL-BACKEND.md` §17.8. |
| 6.20 | **Aandachtspunten** (P1 betaling zonder inkoopfactuur; P2 mogelijk dubbele betaling of inkoopfactuur) met termijnen per apparaat | ⚙️ | **Gebouwd 25-10-2026** (besluiten SIG-1 t/m SIG-3): deterministisch, lokaal, zonder AI; de app boekt of wijzigt niets. `docs/AI-PROACTIEF-VOORSTELLEN.md`, `docs/BESLUITEN.md` §49. Sinds 16-11-2026 met *Waarom zie ik dit?* per punt (RESTB-2). |
| 6.21 | **Wtta-taken voor uitleners** (aanmelden overgangsregeling, toelating aanvragen, handhaving, ontheffing jaarlijks onderbouwen) | ⚙️🤝 | **Gebouwd 28-10-2026 (WTTA-1)** ([`docs/WTTA-FO.md`](docs/WTTA-FO.md) F1, F6): meldingssoort `boekhouding.wtta_taak` met de uiterste datum in de titel, ook de vraag of de administratie personeel in- of uitleent; de app vraagt niets aan en verstuurt niets (I7). |

## 7. Rapportage & jaarrekening

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 7.1 | **Balans & V&W** | ⚙️ | Real-time, elk moment. De W&V toont sinds 20-10-2026 *Resultaat vóór belastingen*, de belastingen (RGS `WBel…`) apart en *Resultaat na belastingen* (REK-03, art. 2:377 lid 1 BW), ook in vergelijking, CSV en afdruk. |
| 7.2 | **Kasstroomoverzicht** | ⚙️ | Indirecte methode. Gebouwd voor de jaarrekening van de bv (MVP-taak 25, 21-10-2026): als **aanvullend overzicht dat niet wettelijk verplicht is** (R2-JR-08), alleen opgenomen na bevestiging; de som van de stromen moet gelijk zijn aan de mutatie liquide middelen. |
| 7.3 | **BTW-overzicht** (aansluiting grootboek ↔ aangifte) | ⚙️ | |
| 7.4 | **Debiteuren-/crediteurenveroudering** | ⚙️ | |
| 7.5 | **Budget-vs-werkelijk** | ⚙️ | |
| 7.6 | **KPI-dashboard** | ⚙️🧠 | Widgets op maat. |
| 7.7 | **Tekstuele samenvatting** van cijfers | 🧠 | "De marge daalde door…". |
| 7.8 | **Natuurlijke-taalvraag beantwoorden** | 🧠⚙️ | Assistent; met cijfers. |
| 7.9 | **Jaarrekening** (regime-afhankelijk) | ⚙️ | Balans, V&W, toelichting. **Gebouwd voor de bv, micro en klein (MVP-taak 25, 21-10-2026, tak `mvp-jaarrekening`):** regime met de tweejaarsregel, balans model D en W&V model I vóór resultaatbestemming, verplichte toelichting (statische teksten, geen AI), termijnen met bron, afronding centen of hele euro's (R3-7), afdruk als PDF via de printroute en een invulhulp voor het KVK-portaal. Niet gebouwd: middelgroot/groot, model C/J, verlengd of afwijkend boekjaar (taak 28), bestuursverslag. |
| 7.10 | **Toelichtingen/bijschriften** in zakelijk Nederlands | 🧠 | Per post; concept. |
| 7.11 | **Bestuursverslag-opzet** | 🧠 | |
| 7.12 | **RGS-XBRL-export** | ⚙️ | Voor accountant/benchmark. |
| 7.13 | **iXBRL/SBR-opbouw + validatie** | ⚙️ | Voor KvK-deponering. **Gebouwd 15-11-2026 (cluster K8, besluiten K8-B1 t/m K8-B6):** XBRL-bestand van het publicatiestuk micro of klein (NT20/NT21) uit een definitieve jaarrekening (`boekhoud-core::kvk_deponering`), eigen controle (`boekhoud-app::kvk_validatie`), scherm op de tab *Invulhulp KVK*. B8 is op 19-11-2026 als handmatig Arelle-hulpmiddel uitgevoerd (SBR-B8-1); geen volledige formula-validatie in de app. |
| 7.14 | **Deponeringspakket** bij KvK | 🤝 | Na bevestiging. De app deponeert niet zelf (I7); de gebruiker deponeert bij KVK. |
| 7.15 | **Cashflowprognose & budgetvoorstellen** | ⚙️🧠 | |
| 7.16 | **Afsluitboeking jaarafsluiting** (resultaat naar eigen vermogen) | ⚙️🤝 | Voorstel door de kern, boeken na bevestiging; `FUNCTIONEEL-DESIGN.md` §5.7.1. Volgt het boekjaar van de boekjaarindeling (7.16c). |
| 7.16a | **Afsluitlijst met AI** (A131): checklist voor de jaarafsluiting met per punt de status uit de app en een uitleg van AI | ⚙️🧠🤝 | Gebouwd 14-11-2026 (besluit AI-AFSLUITLIJST-1, `docs/BESLUITEN.md` §156): de app telt open debiteuren en crediteuren, afschrijvingen, voorraad en privégebruik en controleert de perioden; overlopende posten en btw-suppletie zijn `onbekend`. De AI ordent en legt uit zonder cijfers; vinkjes worden niet bewaard. Prompt 131. |
| 7.16b | **Betaalverzoek of herinnering uit een scan** (A132): tegenpartij, IBAN, bedrag, vervaldatum, referentie en een kandidaat-inkoopfactuur | ⚙️🧠👁️ | Gebouwd 24-11-2026 (besluit A132-1, `docs/A132-BETAALVERZOEK-FO.md`): de Boekhoudbot leest alleen scans met documentscope `crediteuren`/`alles`, de lezer controleert letterlijkheid en IBAN-mod-97, de app bewaart een voorstel in `ai_betaalverzoek` en de inbox toont het. Er wordt niets betaald of geboekt; de gebruiker handelt zelf af. Prompt 132; migratie 527. |
| 7.16b | **Documentenarchief per boekjaar** (B22): één ZIP met de bewaarde originelen van een boekjaar (inkoopfacturen en bonnen, ICP-vervoersbewijzen), `overzicht.csv`, `manifest.json` met SHA-256 per bestand en `LEESMIJ.txt` | ⚙️ | Gebouwd 16-11-2026 (DOCARCH-1 t/m 5, `docs/DOCUMENTENARCHIEF-FO.md`): kaart op *Perioden*, recht *Export & Exit*, auditregel; een beschadigd origineel geeft geen archief. Windows-runtime niet uitgevoerd. |
| 7.16c | **Boekjaarindeling** (gebroken of verlengd boekjaar; welk boekjaar een datum heeft) | ⚙️🤝 | Kern `boekhoud_core::boekjaar` (hele maanden, 1–24 maanden, aaneengesloten, afgeleide boekjaren van twaalf maanden buiten de vastgelegde); vastleggen na bevestiging van de grondslag (BJ-01) met auditregel. Btw-tijdvakken blijven kalendertijdvakken (BJ-04). Gebouwd 12-11-2026 (punt 47) zonder scherm; `FUNCTIONEEL-DESIGN.md` §5.1. |
| 7.16s1 | **Bestemmingsboeking van het saldo** (stichting en vereniging): de bronrekening tegenover de rekeningen van reserves en fondsen, per rekening en kant samengenomen | ⚙️🤝 | Gebouwd 20-11-2026 (SV-2, `docs/STICHTING-VERENIGING-FO.md` §3.3): de kern controleert de verdeling (som, geen post onder nul, aansluiting, bevestiging bij overschrijding) en stelt de post op; boeken pas na *Goedkeuren en boeken*. Geen AI. |
| 7.16s2 | **Aansluiting reserves en fondsen met het grootboek**: per rekening grootboeksaldo, som van de posten, nog te bestemmen en verschil | ⚙️ | Gebouwd 20-11-2026 (SV-2, FO §3.4). Een onverklaard verschil blokkeert een nieuwe bestemming op die rekening. |
| 7.16s3 | **Verloopoverzicht reserves en fondsen** per boekjaar (beginstand, toevoegingen, onttrekkingen, eindstand; subtotaal per soort), ook als CSV | ⚙️ | Gebouwd 20-11-2026 (SV-2, FO §3.5). |
| 7.16s5 | **Verantwoording stichting en vereniging**: staat van baten en lasten met werkelijk, begroot en vorig jaar; balans; wettelijke termijn; titel-9-signaal; afdruk voor bestuur of algemene vergadering | ⚙️ | Gebouwd 21-11-2026 (SV-5, `docs/STICHTING-VERENIGING-FO.md` §6): alle bedragen uit de rekenkern; de app tekent niets. Aangevuld 21-11-2026: controlepakket en lege verklaring van de kascommissie, toelichting met het verloop van reserves en fondsen, taak `boekhouding.verantwoording_termijn` en vastgelegde verlenging (migratie 441). Geen AI. |
| 7.16s4 | **Tegenboeking van een bestemming** met tegenmutaties per post | ⚙️🤝 | Gebouwd 20-11-2026 (SV-2, FO §3.3): na een reden van de gebruiker; de kern weigert als een post onder nul zou komen. |
| 7.17 | **Verdeling van het resultaat over de vennoten** (vof) en **privé naar kapitaal** | ⚙️🤝 | Memoriaalvoorstel door de kern volgens de verdeelsleutel die de gebruiker vastlegt (voorafverdeling, winst- of verliessleutel, HALF_UP per regel, restregel hoogste percentage/laagste vennoot-id); boeken na bevestiging; correctie met tegenboeking en nieuwe sleutelversie. Geen fiscale berekening (MVP-1). Gebouwd 20-10-2026 (MVP-taak 6); `docs/VOF-FUNCTIONEEL-ONTWERP.md`. |
| 7.18 | **Kapitaalverloop per vennoot** (vof) | ⚙️ | Rapport en CSV uit de kern, met toerekening van de jaarboekingen aan hun boekjaar en een aansluitcontrole op het grootboek. Gebouwd 20-10-2026 (MVP-taak 6). |
| 7.19 | **Rapporten en statistieken: rapportbouwer en standaardrapporten** | ⚙️ | Gebouwd 09-11-2026 (`docs/RAPPORTAGE-FO.md`, RAP-1 t/m RAP-6): twaalf bronnen via de gegevenspoort met RBAC per bron, zes vastgestelde koppelingen, dimensies, metingen (exact opgeteld), filters, relatieve periode en vergelijking; 36 standaardrapporten (9 uit de kern, 27 in de bouwer) en 3 als `ONTWERP`; 21 grafieksoorten (17 × 2D, 4 × 3D) met tabel, kleurkiezer en 2D-schakelaar; bewaren per administratie, CSV, afdrukken. |
| 7.20 | **Rapportsjabloon delen** (bestand) | ⚙️🤝 | Gebouwd 09-11-2026: export en import van een rapportsjabloon (formaatversie 3, JSON-schema), zonder gegevens; versie 2 en 1 worden omgezet met melding; bij import valt weg wat de ontvanger niet mag lezen. Sjabloonmarkt in de Hub: `ONTWERP`. |
| 7.21 | **Controle-analyses op het grootboek** (F20-03, 20-11-2026): mogelijke dubbele facturen en betalingen, ronde bedragen, posten in het weekend en rond een periodegrens, gaten en dubbelen in nummerreeksen en de eerste-cijferverdeling; elke bevinding is een signaal dat de gebruiker beoordeelt (*Verklaard* / *Nader onderzoek*) | ⚙️🤝 | `GEBOUWD` 21-11-2026 (CTRL-1 t/m CTRL-17, `docs/CONTROLE-ANALYSES-FO.md`): rekenkern `boekhoud_core::controle_signaal`, migratie 451 (SQLite en MySQL), opslag, use-cases, Tauri-commando's en de pagina *Controle-analyses* onder Rapportage; MySQL, desktop en Playwright niet uitgevoerd (`VOORTGANG.md`). Geen AI; er wordt niets geboekt. |
| 7.22 | **Maandrapport** (28-11-2026): per kalendermaand opbrengsten, kosten en resultaat naast de vorige maand, boekjaar tot nu, liquide middelen, openstaande debiteuren en crediteuren per ouderdom en de btw-stand; als scherm en via de printroute als PDF | ⚙️ | `GEBOUWD` 28-11-2026 (MR-1 t/m MR-9, `docs/MAANDRAPPORT-FO.md`): rekenkern `boekhoud_core::maandrapport` (voegt bestaande berekeningen samen, rekent niets opnieuw), use-case `Praktijk::maandrapport`, Tauri-commando `maandrapport`, contract `packages/contracts/src/maandrapport.ts`, scherm *Rapportage → Maandrapport*. Niets wordt bewaard, geboekt of verzonden; wat niet berekend is, is `null` met een reden. Geen AI-tekst. Niet in de cloudpoort |
| 7.23 | **Kwaliteitsmonitor** (28-11-2026): zeven indicatoren (inkoopfacturen zonder bijlage, niet-verwerkte bankmutaties, relaties met onvolledige adresgegevens, de btw-tijdvakcontrole, open bevindingen van de controle-analyses, debiteuren en crediteuren met posten ouder dan 90 dagen) met een score, de aandachtspunten per indicator en meldingen in het meldingscentrum | ⚙️🤝 | `GEBOUWD` 28-11-2026 (KM-1 t/m KM-12, `docs/KWALITEITSMONITOR-FO.md`): scores in `boekhoud_core::kwaliteit` (100 alleen zonder aandachtspunt; geen drempels), use-cases `Praktijk::kwaliteitsmonitor` en `Praktijk::meld_kwaliteit`, meldingssoort `boekhouding.kwaliteit_aandachtspunt`, scherm *Rapportage → Kwaliteitsmonitor*. Telt alleen met bestaande controles; boekt en wijzigt niets; geen AI. Meldingen alleen na een klik van de gebruiker (🤝) |
| 7.24 | **Pro-rata-aftrek: register van gemengde kosten en jaarherziening** (28-11-2026): per boekjaar de aftrek van gemengd gebruikte kosten opnieuw berekend met de verdeelsleutel van het hele boekjaar (omzetverhouding of onderbouwd werkelijk gebruik), per tarief met rubriek (5b, 1a of 1b) en herzieningscode | ⚙️🤝 | `GEBOUWD` 28-11-2026 (PRORATA-1 t/m PRORATA-12, `docs/PRO-RATA-FO.md`; fiscaal R4-9, R4-12, RA-12, RA-37, PRO-08 t/m PRO-10): rekenkern `boekhoud_core::pro_rata` (exacte breuk, HALF_UP per post), migratie `pro_rata` (SQLite en MySQL; onwijzigbaar, intrekken met reden), use-cases in `boekhoud-app/src/pro_rata.rs`, scherm *Belasting → Pro-rata-aftrek*. De gebruiker voert de posten en de verdeelsleutel in en bevestigt (🤝); de app boekt niets en dient niets in. Geen AI. Investeringsgoederen en het afleiden van de omzet vallen erbuiten |

## 8. Vastgoed & voorraad

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 8.1 | **Afschrijvingsschema** per activum | ⚙️ | Lineair, degressief, eenmalig, naar productie, niet afschrijven (grond); drie startconventies (VB1) vanaf de ingebruikname (standaard) of de aanschafdatum; laatste maand neemt de rest; niet-blokkerende fiscale signalen (20% per jaar naar rato, bodemwaarde gebouw, onder € 450 ineens). Gebouwd: kern (`boekhoud_core::vaste_activa::schema`, 17-10-2026), migratie 017, applicatielaag, desktop en web (schema per activum). Fiscaal parallel schema `ONTWERP`. |
| 8.2 | **Boekwaarde & restwaarde** | ⚙️ | Grondslag excl. aftrekbare btw (VB2); nooit onder de restwaarde. Gebouwd in de kern (`boekwaarde`) en als rapport **boekwaarde per groep** in de webpagina. |
| 8.3 | **Winst/verlies bij verkoop** | ⚙️🤝 | Inhaalafschrijving, boekresultaat en afboekingspost met btw over de verkoopprijs (VB6). Voorstel door de kern (`afstoten`), boeken pas na bevestiging. De btw-herziening wordt nooit automatisch geboekt; de gebruiker boekt haar apart na bevestiging (8.8). |
| 8.4 | **Voorraadwaarde** (FIFO/gemiddeld) | ⚙️ | Rekenkern `boekhoud_bedrijfsvoering::voorraad::verwerk_bewegingen`; opslag (migratie 240), use-case en Tauri-commando's gebouwd (VOORRAAD-1 t/m 7, 08-11-2026): waarde per artikel op een peildatum, ontvangst, afgifte, telling, overnemen van een inkooporderontvangst. Boekt niets. Webscherm gebouwd op 09-11-2026 (*Inkoop › Voorraad*, `apps/web/src/paginas/VoorraadPagina.tsx`, naar Stitch-project 11071477978599368369, scherm ec7322c7eeed4ef19bad3240b964b170; VOORTGANG §4.153). |
| 8.5 | **Margegoederen (art. 28b Wet OB)** | ⚙️🤝 | Gebouwd 09-11-2026 (K2-MARGE-2): *Inkoop › Margegoederen*. Inkoop met herkomst (art. 28b lid 2) en verkoop; de rekenkern (`boekhoud_core::margeverkoop`) berekent marge en btw en boekt marge excl. btw (1a/1b links), btw (rechts) en de inkoopprijs zonder btw. Niet gekoppeld aan een verkoopfactuurregel; de factuur met de vermelding maakt de gebruiker zelf. Windows-runtime niet uitgevoerd. |
| 8.6 | **Invoer met vergunning artikel 23** | ⚙️🤝 | Gebouwd 09-11-2026 (K2-INVOER-2): *Inkoop › Invoer (artikel 23)*. Douanedocument (MRN, datum, douanewaarde) vastleggen en boeken in 4a en 5b (`boekhoud_core::invoerboeking`); niet onder de KOR; toevoegingen art. 19 lid 2 `ONBEKEND`. |
| 8.5 | **Bestelvoorstel** (min/max) | ⚙️ | |
| 8.6 | **Voorraadkosten** naar product | ⚙️ | |
| 8.7 | **Afschrijvingsvoorstel per periode** (met inhaal) | ⚙️🤝 | Eén post: debet afschrijvingskosten, credit cumulatieve afschrijving (VA3). Kern gebouwd (`afschrijvingsvoorstel`); boeken na bevestiging. |
| 8.8 | **Voorstel btw-herziening** bij verkoop binnen de herzieningstermijn | ⚙️🤝 | Art. 13/13a Uitvoeringsbeschikking OB 1968, ook voor investeringsdiensten (vijf jaar) en overbrengen naar privé; aandachtspunten worden bewaard en bij boeken bevestigd; wat de bron niet regelt is `ONBEKEND` (RA-36 t/m RA-38). Wordt nooit automatisch geboekt: na bevestiging één memoriaalpost op de afstootdatum met een btw-regel zonder grondslag in rubriek 5b, 1a of 1b (RA-37, `TE VALIDEREN`). |
| 8.9 | **Indicatie KIA en desinvesteringsbijtelling** | ⚙️ | Voor de aangifte IB/Vpb, geen boeking (VB4). Tabel `data/belasting/kia-tabel.csv` (2025, 2026; `geverifieerd`), RA-35/RA-41. Jaar kiesbaar; een onbekend jaar is "onbekend", geen fout. Investeringsjaar volgens de verplichting, aftrek tot het betaalde bedrag zolang niet in gebruik; desinvesteringsbijtelling bij afstoten (WP8). |

## 9. Documenten & dossier

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 9.1 | **Documentstructuur** (mappen per jaar/relatie/project) | ⚙️ | |
| 9.2 | **Naamgeving opslagbestanden** | ⚙️ | Consistent, zoekbaar. |
| 9.3 | **Duurzame opslag & export** voor de bewaarplicht | ⚙️ | 7 jaar. |
| 9.4 | **Dossierstuk samenstellen** (jaarrekening + onderliggende stukken) | ⚙️🧠 | Deel *dossiermemo* (A25, `ai/prompts/14-accountant-dossiermemo.md`) sinds 22-10-2026 aangesloten in *Werkomgeving → Brief en dossiermemo* (alleen in de werkomgevingsmodus; de desktop weigert A25 daarbuiten). De professional typt de reviewpunten met status; AI vat samen, de app keurt een punt of status buiten de lijst en meer dan zes punten af. De reviewpunten zijn K3 (besluit D-F2894, 23-10-2026): via internet vervangt de app namen, bedragen en nummers door schuilnamen en bevestigt de gebruiker elke verzending. Zonder AI: geen memo, de lijst is het overzicht. Het samenstellen van het dossierstuk zelf is niet gebouwd (er zijn nog geen klantdossiers aan de kant van de professional, VOORTGANG F2882). |
| 9.5 | **Mail-in-adres** voor Scan & Herken | ⚙️ | |

## 10. Migratie & import

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 10.1 | **Importmapping** uit CSV/XLSX/ledger | 🧠 | Kolom → veld. |
| 10.2 | **Migratie uit concurrent** (e-Boekhouden, Exact, Twinfield, SnelStart, AFAS, Moneybird, Rompslomp, Jorrt, MoneyMonk) | 🔌🧠 | Relaties, grootboek, openstaand, boekingen. |
| 10.3 | **RGS-brugstaat** opbouwen | 🧠⚙️ | Voor accountants met meerdere administraties. |
| 10.4 | **Openingsbalans** importeren | ⚙️ | |
| 10.5 | **Controle op volledigheid** na import | ⚙️ | Totalen, BTW, debiteuren/crediteuren. |
| 10.6 | **Universele bestandsimport** (elk bestand dat de app herkent; AI ordent tekst) | ⚙️🧠🤝 | Sinds 05-11-2026 gebouwd (V171, besluit AI-IMPORT-1 t/m 5): CSV/TSV, XLSX/XLS/ODS, JSON/JSONL, XML, HTML, DOCX, PDF/OCR, afbeeldingen en ZIP worden op inhoud herkend; een lokaal model zet tekst om in regels. Elk record noemt de bronregels waaruit het komt, elke niet-lege bronregel hoort bij een record of is bewust overgeslagen, een waarde moet letterlijk op die regel staan, bedragen gaan door de rekenkern, en er wordt niets geboekt zonder bevestiging. Het bronbestand staat in de versleutelde database. Prompt `ai/prompts/91-universele-import.md`, `crates/boekhoud-app/src/{bronimport,ai_extractie}.rs`, `crates/boekhoud-infra/src/import_bron.rs`, `apps/desktop/src-tauri/src/gegevensimport.rs`, `apps/web/src/paginas/GegevensImportPagina.tsx`. |

**Stand 21-10-2026 (tak `agent/import-export`, golf A).** Van 10.1, 10.2 en 10.5 bestaat de **regelgebaseerde** basis: de XAF 4.0-lezer en -schrijver, het tussenmodel, de herkenning op inhoud, de aansluitcontroles A6-A16 en de opslag (migraties 120-121). De wizard, de AI-koppelvoorstellen (de derde kolom van 10.1 en 10.2), de RGS-brugstaat (10.3) en het importeren zelf zijn **niet** gebouwd; zie `VOORTGANG.md` §4.35 en `docs/IMPORT-EXPORT-MIGRATIE-FO.md` §19.

**Stand 22-10-2026 (golf B, na de merges van `agent/meldingscentrum` en `agent/ai-centrum`).**
- **10.2 rekeningen koppelen (⚙️🧠🤝):** de regels van §9.2 voor rekeningen zijn gebouwd (gelijke geverifieerde RGS-code, eerder goedgekeurde koppeling uit een ander project van dezelfde administratie, gelijk nummer + soort + omschrijving). Wat overblijft kan het **lokale** model voorstellen (functie A11, prompt 90 taak `rekeningen`, via de router van het AI-centrum, met verzendgeschiedenis en een validator die een bedragveld, een getal, een onbekende of dubbele bron, een onbekend doel, een andere soort of een onbekende schuilnaam afkeurt). Vóór verzending vervangt de app namen, IBAN's, e-mailadressen, adressen, kenmerken, bedragen en andere getallen in de omschrijvingen door schuilnamen van het AI-centrum en zet ze in het antwoord terug (F1320); A11 volgt de router; sinds besluit A11-K3-1 (29-11-2026) is A11 K3 (geen K4-loon) en mag zij met toestemming, schuilnamen en vastlegging ook naar Europees, eigen sleutel of Gratis (niet de proxy van de Hub); een BSN in de bron blijft geweigerd. Elk voorstel wacht op een klik (I6); zonder model werkt de stap volledig. Sinds 16-11-2026 (B50, OVERSTAP-AI-1 t/m 4) kan het model ook btw-soorten voorstellen (prompt 90 taak `btw`, 🧠🤝): alleen soorten in één richting zonder voorstel van de regels, alleen bestaande boekbare codes van die richting, *zekerheid laag* nooit vooraf ingevuld, vastleggen na een klik met herkomst `ai`. Dagboeken en relaties krijgen volgens §9.2 van het ontwerp geen AI. Sinds 08-11-2026 (IMP-TAB-1) kan de wizard ook een spreadsheet of document inlezen: de kolommen van CSV, XLSX, XLS, ODS, JSON of XML worden aan de velden van een openingsbalans of relatielijst gekoppeld (⚙️🤝, met eerder goedgekeurde kolommen als voorstel), met AI via het kolomadvies van prompt 90 (🧠, zekerheid per kolom, laag = *Hulp nodig*) en bij Word, PDF of tekst via de AI-ordening van prompt 91; bedragen blijven letterlijk uit het bestand (I5). Sinds besluit A11-SPLITS-1 (30-11-2026) is die AI-ordening van prompt 91 een eigen functie, **A242 Documentimport** (K4 `loon`): de volledige documenttekst gaat alleen naar een model op deze computer en ook dan alleen met toestemming; het kolomadvies van prompt 90 blijft A11 (K3). Sinds besluit A11-GEVOELIG-1 (30-11-2026) gaat het kolomadvies van een gegevenstabel met loon-, BSN- of verzuimgegevens (herkend aan de kolomnaam, zoals loon, salaris, brutoloon, bsn, sofinummer, ziekte of verzuim, of aan een BSN volgens de elfproef in de voorbeeldwaarden) automatisch alleen naar een model op deze computer, met de klasse en de toestemming van A242 (K4 `loon`); zonder lokaal model koppelt de gebruiker zelf, met een Nederlandse melding. Namen van grootboekrekeningen (zoals *Lonen en salarissen*) tellen niet mee: een rekeningschema bevat geen persoonsgegevens. Sinds 09-11-2026 (IMP-TAB-5) koppelt de app bij een foto of scan elke geordende regel aan het OCR-kader van haar bronregel (🔍⚙️), herkent zij tussentotalen en saldi regelgebaseerd (⚙️) en rekent de rekenkern ze per pagina na; elke regel wordt door de gebruiker bevestigd of gecorrigeerd (🤝, correctie = bron *gebruiker*, met auditregel). Het scherm met de uitsnede is gebouwd op 09-11-2026 (`apps/web/src/paginas/OverstapRegelcontrole.tsx`, naar Stitch-project 8987775166702691311, scherm a570d3d9f8da460aa9ab6435d8ee2303; VOORTGANG §4.153); de Windows-runtime ervan is niet uitgevoerd.
- **10.2 importeren:** de wizard (web + desktop, Tauri-commando's) loopt stap 1–10 door: bron, uitleg, uploaden, herkennen, manier, koppelen, aansluiten, proefimport, importeren met back-up en nacontrole, plus terugdraaien. **Vrijgeven** (stap 10, 22-10-2026, F1311): de app herhaalt de nacontrole, sluit na een bevestiging de volledig geïmporteerde historische perioden (standaard aan, uit te zetten; `sluit_periode`-regels, één auditregel per periode, I4) en zet het project op `vrijgegeven`; daarna kan terugdraaien alleen zolang er niets nieuws is geboekt of afgeletterd en geen periode met geïmporteerde posten dicht is (DS-import-export-23 t/m 26).
- **10.5 (⚙️):** een afwijkende totalencontrole (A6–A10, A16) wordt een melding `systeem.totalencontrole` in het meldingscentrum; een onderbroken import `systeem.import_onderbroken`; een geslaagde import `systeem.import_klaar`. Terugdraaien en vrijgeven lossen ze op.
- 10.1 (kolomkoppeling met AI) en 10.3 (RGS-brugstaat) blijven `ONTWERP`.

## 11. Automatisering & AI-agents

| # | Agent | Wat hij doet | Door |
|---|---|---|---|
| 11.1 | **Scan & Herken-agent** | Documenten lezen en voorstellen | 🔍🧠🤝 |
| 11.2 | **Boekhoudbot** | Dagelijkse administratie voeren | ⚙️🧠🤝 | Sinds 18-11-2026 (AI-UITVOER-12 t/m 14) bestaat de **autopilot** voor bankmutaties: binnen de ingestelde grenzen zet zij een **concept** klaar (nooit een boeking), verdiend per handeling, aanbieder en model (25 acties, ten minste 95% goedgekeurd), met het scherm *Instellingen › AI-autopilot*. Sinds dezelfde dag is elke ronde **één handeling** met een geschiedenis en terugdraaien per stuk of in één keer (migratie 406); sinds 23-11-2026 kan de gebruiker ook een **zelfgekozen groep** acties in één keer terugdraaien, met dezelfde bundel in de geschiedenis. De scope is daarbij expliciet (de hele ronde of een niet-lege selectie) en migratie 487 laat de trigger ook een gezette bundel beschermen. De dagelijkse run zonder gebruiker (V171) is `ONTWERP`. |
| 11.3 | **BTW-agent** | Aangifte klaarzetten en controleren | ⚙️🤝 |
| 11.4 | **Jaarrekening-agent** | Jaarrekening opstellen en valideren | ⚙️🧠🤝 |
| 11.5 | **Debiteuren-agent** | Openstaand opvolgen, herinneren | ⚙️🔌🧠🤝 |
| 11.6 | **Relatie-agent** | Relaties aanvullen, VIES, duplicaten | 🧠🤝 |
| 11.7 | **Migratie-agent** | Bestaande data inlezen en mappen | 🧠🤝 |
| 11.8 | **Assistent** | Vragen in gewone taal beantwoorden | 🧠⚙️ |
| 11.9 | **Automatiseringsregels** ("alle facturen van Nuon → rekening 4610") | Regels uit gewone taal | 🧠⚙️🤝 |
| 11.10 | **AI-modelbeheer** | Model kiezen/installeren/status | ⚙️ | Gebouwd (Ollama-status, model kiezen en downloaden in de desktop). Sinds WP-KV-A3 (K-05, 21-10-2026) ook de cloudsleutels per provider in Referentiebeheer van Windows (opslaan, lezen, verwijderen; de sleutel komt niet in log, export of back-up). Een cloudmodel wordt nog niet aangeroepen (K-06). Sinds 25-10-2026 (AI-LOK-1/2/3, UPD-2): keuze uit vijf lokale modellen (`ai/lokale-modellen.json`, Gemma 4 E4B standaard), één doorlopende installatie zonder venster met voortgang en statusregel, en Ollama en de modellen bijwerken vanuit *Over en bijwerken*; Google Gemini als cloudaanbieder op *Eigen sleutel* (AI-GEM-1). Geen generatie: de modellen zelf maken in deze stap niets. `FUNCTIONEEL-DESIGN.md` §15.4a-b |
| 11.11 | **Uitleg bij een controlepunt van de btw-aangifte** | 🧠 | Nieuw in `docs/AI-CENTRUM-FO.md` §13 (A19). De bevinding komt van de 21-puntencontrole; het model legt haar uit in gewone taal en noemt geen nieuw getal. Prompt nog niet geschreven (`ai/functies.json`, `nieuw`). |
| 11.12 | **Meldingen samenvatten en ordenen** | 🧠 | Nieuw in `docs/AI-CENTRUM-FO.md` §13 (A20); hangt aan `docs/MELDINGSCENTRUM-FO.md`. De volgorde is een advies; deadlines komen uit de kern. Prompt nog niet geschreven. |
| 11.13 | **Brief aan de klant met open vragen (accountant)** | 🧠 | Nieuw in `docs/AI-CENTRUM-FO.md` §13 (A24); hangt aan `docs/ACCOUNTANT-BOEKHOUDER-FO.md`. Alleen Lokaal of Europa (regel R4); verzenden blijft menselijk (I7). Prompt `ai/prompts/13-accountant-brief-open-vragen.md` met evalset. Sinds 22-10-2026 aangesloten in *Werkomgeving → Brief en dossiermemo* via de bestaande AI-route (verzendpoort, "Wat wordt verstuurd", eenmalige bevestiging, verzendgeschiedenis); alleen in de werkomgevingsmodus. De lijst gaat via internet als K3: namen, bedragen en nummers worden schuilnamen en elke verzending vraagt een bevestiging, ook na *Altijd toestaan* (review R1, F2893). De app controleert alleen de vorm (onderwerp en tekst) en de lengte (een brief van meer dan 150 woorden wordt afgekeurd) en meldt de punten uit de lijst die niet letterlijk in de brief staan; of alles goed genoemd is en niets is verzonnen, controleert de gebruiker (review R6, F2899); de brief wordt pas na *Overnemen* in het tekstvak gezet en de gebruiker kopieert en verstuurt zelf. Zonder AI: een sjabloonbrief met één vraag per opgegeven stuk of post. De lijst typt de professional zelf (nog geen klantdossiers, VOORTGANG F2882). |
| 11.14 | **Zoeken in gewone taal** | 🧠 | Nieuw in `docs/AI-CENTRUM-FO.md` §13 (A27). Het model maakt alleen een filter; de app zoekt en de kern rekent. Prompt `ai/prompts/16-zoeken-in-gewone-taal.md`. Sinds 07-11-2026 (batch 1 van AI-UITVOER, rij 18.7) in het commandopalet: alleen het veld `scherm`, met een waarde die letterlijk in de zin staat en in het palet iets vindt; *Overnemen* zet de zoekterm in het zoekveld en de gebruiker kiest zelf. Journaal en auditlog hebben nog geen zoekveld met filters. |
| 11.15 | **Foutmelding uitleggen (SBR, UBL, bankbestand)** | 🧠 | Nieuw in `docs/AI-CENTRUM-FO.md` §13 (A29). De blokkade blijft; de uitleg verandert niets aan de uitkomst. Prompt nog niet geschreven. |
| 11.16 | **Antwoord op een e-mail van een klant over een factuur** | 🧠 | Nieuw in `docs/AI-CENTRUM-FO.md` §13 (A30). Status en bedragen voegt de app in, niet het model; verzenden blijft menselijk (I7). Prompt `ai/prompts/19-antwoord-factuur-e-mail.md` met evalset. |
| 11.17 | **Factuursjabloon ontwerpen** | 🧠🤝 | Nieuw in `docs/AI-CENTRUM-FO.md` §13 (A57); ontwerp `docs/AI-SJABLOONONTWERP.md` §14.5. Het model levert alleen vorm en twee korte teksten; de app valideert elk veld, de rekenkern bepaalt het beeld en de gebruiker keurt goed (I5, I6). Prompt `ai/prompts/57-factuursjabloon-ontwerpen.md` met evalset en afkeurgronden; sinds 05-11-2026 aangesloten via de taakverdeling (AI-VERDELING-1) en de AI-modus van de huisstijlwizard. |

Rijen 11.11–11.17 zijn toegevoegd omdat `docs/AI-CENTRUM-FO.md` §13 ze noemt en `CLAUDE.md` §0.7 D10 een rij per functie vraagt. De volledige catalogus van 57 AI-functies staat in `ai/functies.json`; alle 57 hebben een promptbestand in `ai/prompts/`.

---

## 12. Hub (chatdienst)

Hub (in de code: chat, voorheen Gemeenschap) is de zichtbare naam van de chatdienst; Werkomgeving (in de code: praktijk/tenant) die van de tenant.

De chat (`FUNCTIONEEL-DESIGN.md` §5.19) genereert **geen boekhoudkundige uitvoer** voor de administratie. Rijen 12.1–12.5
zijn deterministisch (⚙️) en bevatten nooit berichtinhoud of boekhoudgegevens; ze staan hier
volledigheidshalve (`CLAUDE.md` §0.7 D10). Status: beschreven na de bouw (19-10-2026). Rij 12.6 is de
boekhoudassistent (besluit ASSIST-1, 20-10-2026): een cloudmodel (Claude), geen lokaal model. Rijen 12.7–12.13 horen bij
Experthulp en de onboarding van organisaties (besluiten EXP-1 en ORG-1, 22-10-2026; `docs/EXPERTHULP-FO.md`,
`docs/ONBOARDING-ORGANISATIES-FO.md`); geen enkele rij gebruikt een taalmodel.

| # | Wat | Door | Opmerking |
|---|---|---|---|
| 12.1 | **Melding in de inbox** bij een nieuw privébericht of een vermelding | ⚙️ | Vaste tekst; `server/chat/app/Notifications/`. |
| 12.2 | **Web push** bij een nieuw privébericht of een vermelding | ⚙️ | Vaste titel en tekst plus een link; `server/chat/app/Services/Chat/PushNotifier.php`. |
| 12.3 | **Linkpreview** (titel en omschrijving van de eerste link in een bericht) | ⚙️ | Opgehaald van de externe pagina, niet door een model; `server/chat/app/Services/Chat/LinkPreviewService.php`. |
| 12.4 | **Automatische controle en melding** van verdachte berichten (phishing, betaalverzoeken, nieuwe accounts met links) en **vlaggen in ruimtes** (uitbarsting, herhaling, apparaat) | ⚙️🤝 | Regelgebaseerd, geen AI; een beheerder beslist; `server/chat/app/Services/Chat/SafetyScanner.php`. |
| 12.5 | **Systeemberichten in een ruimte** (vastgezet, gedempt, verbannen, vergrendeld, gesloten) | ⚙️ | `server/chat/app/Services/Chat/RoomService.php` (`systemMessage`). |
| 12.6 | **Antwoord van de boekhoudassistent** op een vraag over Nederlandse boekhouding, btw of belastingen, met het scherm en de kenmerken van de administratie als context | 🧠 (cloud, Claude) | **Gebouwd (21-10-2026):** `server/chat/app/Services/Assistant/`, `apps/web/src/gemeenschap/AssistentPage.tsx`; prompt `ai/prompts/85-boekhoudassistent.md`. Alleen informatie: geen bedrag voor de administratie, geen boeking, niets verzenden. Toestemming vooraf; maandlimiet met de sleutel van de dienst (standaard 10), eigen sleutel zonder limiet. Niet live getest met een echte sleutel. `FUNCTIONEEL-DESIGN.md` §5.19.11. |
| 12.7 | **Voorstel van de boekhoudassistent voor een actie** (scherm openen, relatie aanmaken) dat het lid bevestigt | 🧠🤝 (cloud, Claude; uitvoering ⚙️ door de app) | **Gebouwd (23-10-2026):** `AssistantActions`, `ActieKaart.tsx`; niet live getest met een echte sleutel. Alleen een voorstel uit een vaste lijst; vier sloten (beheerder, lid, Windows-app, verzoek), standaard uit; de app voert na bevestiging uit met de rechten van het lid; geen boeken, verzenden of verwijderen (I5–I7). Besluit ASSIST-2; `FUNCTIONEEL-DESIGN.md` §5.19.11 |
| 12.7a | **Antwoord en voorstel in stappen van de assistent in de app** (besluiten ASSIST-4, ASSIST-5, AI-PROTOCOL-1): het model dat de gebruiker heeft ingesteld (lokaal of via internet) geeft een antwoord en hoogstens drie stappen uit de vaste actielijst; de app schrijft de stappen in gewone taal en voert ze na *Uitvoeren* uit | 🧠🤝 (functie A09; uitvoering ⚙️ door de app) | **Gebouwd (25-11-2026), zonder live model getest:** `apps/web/src/assistent/` (protocol, actieregister, delen, gesprek, `AssistentAppPagina`), `ai/prompts/80-assistent.md`. Geen server nodig; alleen de Windows-app (de browser heeft de route `aiVoerUit` nog niet). Ontwerp: `docs/AI-ASSISTENT-ACTIES-FO.md` |
| 12.7b | **Voorstelvenster bij een AI-knop** (besluit AI-KNOP-3): *Dit wil ik doen* in gewone taal met *Akkoord* en *Annuleren* | 🧠🤝 | **Gebouwd (25-11-2026):** `apps/web/src/paginas/AiVoorstelVenster.tsx` in de gedeelde knoplaag `useAiTaakKnop` |
| 12.7c | **Splitsen en samenvoegen van een te groot AI-verzoek** (besluit AI-SPLITS-1, vult AI-BUDGET-1 aan) | ⚙️🧠 | **Gebouwd (25-11-2026):** `apps/web/src/assistent/delen.ts`; de schatting is behoudend (geen tokenizer in de webinhoud), de desktop telt echt. De assistent gebruikt het; **geen bestaande AI-knop zet de keuze `delen` al aan** (de meeste knoppen sturen ingesprongen JSON, die per regel knippen zou breken) |
| 12.7 | **Afrekening van een Experthulp-sessie**: betaalde duur, bedrag excl. btw, btw (HALF_UP op één regel) en incl. btw, nooit boven het plafond | ⚙️ | **Gebouwd (22-10-2026):** `server/chat/app/Services/Support/Billing.php` (hele centen), `SessionEngine.php` (de server meet de tijd, terug naar de laatste hartslag). Eigenschapstest: bedrag ≤ plafond. `docs/EXPERTHULP-FO.md` §11. |
| 12.8 | **Specificatie** van een sessie (geen factuur) met betalingen, terugbetalingen en providerreferenties | ⚙️ | **Gebouwd (22-10-2026):** `SupportPresenter::session`; de expert maakt zelf de factuur en markeert *Factuur verstuurd* (EXP §14.4–§14.5). PDF nog niet. |
| 12.9 | **Betaling, reservering, afschrijving, vrijgave, terugbetaling en betaallink** bij de Mollie- of Stripe-rekening van de expert | ⚙️🤝 | **Gebouwd (22-10-2026):** `PaymentService.php` met de officiële SDK's; de hulpvrager betaalt zelf op de gehoste pagina; afschrijven alleen het berekende bedrag; controle achteraf (§14.2). Alleen testsleutels tot besluit EXP-B2/B3/B11; niet live getest. |
| 12.10 | **Systeemberichten in een Experthulp-sessie** (kennismaking begonnen, match, pauze, plafond, verbinding weg, einde) | ⚙️ | **Gebouwd (22-10-2026):** `SessionEngine::systemMessage`. |
| 12.11 | **Checklist van de onboarding** van een organisatie (wat klaar is, wat in controle staat, wat nog moet) | ⚙️ | **Gebouwd (22-10-2026):** `OrganisationService::checklist`; `docs/ONBOARDING-ORGANISATIES-FO.md` §6.5. |
| 12.12 | **Volgorde van de gids** (nu beschikbaar eerst, daarna een dagelijks wisselende willekeurige volgorde; niet te koop) en de **uitleg** daarvan | ⚙️ | **Gebouwd (22-10-2026):** `DirectoryController::index`. P2B art. 5 `TE VALIDEREN`. |
| 12.13 | **Tijdelijke TURN-gegevens** voor een gesprek, gebonden aan lid en sessie | ⚙️ | **Gebouwd (22-10-2026):** `SessionChannelService::iceServers`; alleen als een TURN-server is ingesteld (EXP-B6). |
| 12.14 | **Conceptfactuur na een Experthulp-sessie**: verkoper, koper (momentopname van het hulpvragerprofiel), kenmerk en regels zó opgesteld dat de btw per regel (I2) precies het afgerekende bedrag geeft; in de desktop een factuurconcept in de eigen administratie van de expert | ⚙️🤝 | **Gebouwd (07-11-2026):** `server/chat/app/Services/Support/InvoiceDraftService.php`; omzetting `apps/web/src/gemeenschap/experthulp/factuurOvername.ts`. De expert past de factuur aan in de bestaande factuureditor en verstuurt haar zelf (I7, besluit B5: geen self-billing). `docs/EXPERTHULP-2-FO.md` §9. |
| 12.15 | **Profielsterkte en checklist** van een expertprofiel (verplichte en aanbevolen punten met hints) | ⚙️ | **Gebouwd (07-11-2026):** `server/chat/app/Services/Support/OfferChecklist.php`; activeren kan pas met alle verplichte punten. `docs/EXPERTHULP-2-FO.md` §3.2. |
| 12.16 | **Beoordelingssamenvatting** (gemiddelde in tienden met HALF_UP, aantal, nieuwste toelichtingen zonder naam); blind tot beide hebben beoordeeld | ⚙️ | **Gebouwd (07-11-2026):** `server/chat/app/Services/Support/RatingService.php`. `docs/EXPERTHULP-2-FO.md` §8. |
| 12.17 | **Systeemberichten bij onderbreken en hervatten** (gesprek weg, onderbroken, hervat vanaf de opgebouwde tijd) | ⚙️ | **Gebouwd (07-11-2026):** `SessionEngine::suspend`/`resumeSuspended`, `SupportService::callState`. `docs/EXPERTHULP-2-FO.md` §7. |
| 12.18 | **Live transcript van een Experthulp-gesprek**: spraakherkenning (Nederlands en Engels) op het eigen apparaat van elke deelnemer, alleen tekst naar de server, spreker volgt uit het ingelogde account; beide deelnemers lezen live mee | 🔍🧠 lokaal spraakmodel (Parakeet TDT 0.6B v3 int8) · ⚙️ server (hashketen, spreker uit auth) | **Gebouwd (08-11-2026):** `crates/boekhoud-spraak` (sherpa-onnx + Silero-VAD), `apps/web/src/gemeenschap/experthulp/spraak/` (Web Worker, ONNX Runtime Web), `server/chat/app/Services/Support/TranscriptService.php`; verplicht bij elk spraak- of videogesprek (besloten, EXP-3-11). Het model wordt pas bij gebruik van Experthulp gedownload. Geen opname, geen AI over de inhoud (I5, I6). `docs/experthulp/TRANSCRIPTIE-FO.md`. |
| 12.19 | **Downloadbaar transcript**: verzegeld tekstbestand met spreker, tijd, gatmeldingen en de SHA-256 van de hashketen, beschikbaar voor beide deelnemers na afloop; tekst wordt na de bewaartermijn gewist | ⚙️ server (hashketen, verzegeling, retentie) | **Gebouwd (08-11-2026):** routes `GET …/transcript`, `GET …/transcript/download` en `GET …/transcript/verificatie` (`server/chat/routes/api.php`); in de app lezen, downloaden en het controlebestand in `TranscriptKaart.tsx` (lezen sinds 15-11-2026, EXP-TRANS-14). Doel: bewijs van afspraken bij een geschil. `TRANSCRIPTIE-FO.md` §8, §9, §11. |
| 12.20 | **E-mail met veilige link naar het transcript**: eenmalig aan hulpvrager en expert na verzegeling; link vereist inloggen als deelnemer; de mail bevat de SHA-256 maar nooit de inhoud | ⚙️ server (`ExperthulpMelding`) | **Gebouwd (08-11-2026):** `TranscriptService::mailOnce`; link 30 dagen (EXP-3-14). EXP-TRANS-6 ("nooit gemaild") is op 12-11-2026 vervallen door EXP-3-17: de e-mail met link blijft. `TRANSCRIPTIE-FO.md` §10. |
| 12.21 | **Regels "wat de expert bekeek of deed"** bij meekijken in een Experthulp-sessie: per scherm of handeling een auditregel bij de hulpvrager en een transcriptregel zonder inhoud (MEEKIJK-7) | ⚙️ | **ONTWERP (11-11-2026):** `docs/experthulp/MEEKIJKEN-FO.md` §7. Niet gebouwd. |

---

## 13. Salarisadministratie

In scope sinds besluit SB-1 (20-10-2026); `docs/SALARIS-FUNCTIONEEL-ONTWERP.md`. **Gebouwd sinds 09-11-2026** (SALARIS-APP-1 t/m 8): 13.1, 13.2 (zonder uitleg-oorzaken), 13.4 (opstellen, valideren, XML; zelf indienen), 13.5 (alleen de loonjournaalpost), 13.6 (alleen nettolonen), 13.9 en **13.14** (pensioenpremie, 23-11-2026); de rest niet.
Alle bedragen komen uit de rekenkern met officiële, gedateerde parameters (I3, I5); AI legt hooguit uit.

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 13.1 | **Verloning**: bruto–netto per medewerker per periode | ⚙️🤝 | Rekenvoorschriften van de Belastingdienst; definitief pas na akkoord. Ontwerp §7–§8 |
| 13.2 | **Loonstrook** met uitleg "Wat is er anders dan vorige maand?" | ⚙️ | Vaste oorzakenlijst en sjablonen; ontwerp §13.1, §17.4a |
| 13.3 | **Loonstaat, jaaropgaaf, loonjournaal, verzamelloonstaat** | ⚙️ | Volgens de modellen van de Belastingdienst; ontwerp §13.2–13.4 |
| 13.4 | **Loonaangifte** (invulhulp, XML en klaarzetten voor Digipoort, K4-1) | ⚙️🤝 | Nooit verzonden zonder bevestiging over de SHA-256 (I7); ontwerp §9; `docs/INDIENING-DIGIPOORT.md` §10. Ook correcties (§9.6): nieuwe volledige aangifte binnen de termijn, correctieblok in een later tijdvak, en sinds AUDIT-ONAF-P9 de **losse correctie** over een jaar zonder saldo (SF-16; kaart op Salaris › Loonaangifte, Stitch-ontwerp `loonaangifte-losse-correctie-01`). **Invulhulp en aansluiting (SAL-033, 02-12-2026, alleen backend):** de rubrieken van een opgestelde aangifte in XSD-volgorde (GS-volgorde) met de afwijkingen ten opzichte van het vorige tijdvak (`Praktijk::loonaangifte_invulhulp`, blokkeert boven tien inkomstenverhoudingen, SC-43), en de aansluiting van de aangifte op het grootboek met SC-41 (`Praktijk::loonaangifte_aansluiting`); beide lezen alleen en verzenden niets (I7); nog geen scherm (Stitch eerst) |
| 13.5 | **Loonjournaalpost, verschilboeking bij correctie, aangifteboeking** | ⚙️ | Ontwerp §10.2, §8.6, §9.3. Aangifteboeking gebouwd (AUDIT-ONAF-P9-B): afrondingsverschil per rubriek op 2200/2210 tegen 5025, ook voor correctieblokken; tegenboeking (I4) bij terugzetten, opnieuw opstellen en vervangen |
| 13.6 | **Betaalbestanden** nettolonen en afdracht met betalingskenmerk | ⚙️🤝 | pain.001; nooit dubbel; ontwerp §9.7, §10.3 |
| 13.7 | **Controles** vóór definitief en vóór de aangifte | ⚙️ | `data/loon/controles.csv`; ontwerp §14 |
| 13.8 | **Meldingen en salariskalender** (aangifte, betalen, contracten, verzuimtermijnen, jaarwerk) | ⚙️ | Ontwerp §15 |
| 13.9 | **Gebruikelijkloontoets DGA** en fictief loon | ⚙️🤝 | Ontwerp §12.9 |
| 13.10 | **WKR-monitor** uit het grootboek | ⚙️ | P1; ontwerp §12.2 |
| 13.11 | **Transitievergoeding** (calculator) | ⚙️🤝 | P1, uitkomst `TE VALIDEREN`; ontwerp §11.4. Rekenkern gebouwd (`boekhoud_loon::transitievergoeding`, 20-10-2026); scherm nog niet |
| 13.12 | **Uitleg loonstrook in gewone taal**, samenvatting van afwijkingen | 🧠 | P2; alleen bedragen uit het rekenpad; cloudmodel alleen met toestemming (SB-11); ontwerp §16 |
| 13.13 | **Loonstrook per e-mail** | ⚙️🤝 | P1 na het ontwerp van het e-mailkanaal (SB-9, SAL-063) |
| 13.14 | **Pensioenpremie** werknemer en werkgever uit de pensioenregeling, met pensioengrondslag, franchise en maximum | ⚙️🤝 | Ontwerp §12.7; P0 gebouwd 23-11-2026 (SAL-026/SAL-074). De waarden komen uit het reglement van de gebruiker; nettopensioen wordt geweigerd, de pensioenaangifte/UPA blijft P1 |

## 14. Samenwerking met een accountant of externe boekhouder

Ontwerp `docs/ACCOUNTANT-BOEKHOUDER-FO.md`; besluiten ACC-B1 t/m ACC-B14 (`docs/BESLUITEN.md` §20).
Niets in deze sectie komt van een taalmodel: de rekenkern bepaalt, de klant beslist (I5, I6, I7).

| # | Wat | Door | Opmerking |
|---|---|---|---|
| 14.1 | **Voorinstelling per rol** (accountant of externe boekhouder) per categorie C1–C16 | ⚙️ | Vaste tabel in `boekhoud-core/src/toegang.rs` (`voorinstelling`); nooit meer dan het plafond. |
| 14.2 | **Plafond** van wat een externe partij kan krijgen | ⚙️ | `plafond(rol, categorie)`; de matrix blijft de eerste poort (`controleer_met`). |
| 14.3 | **Verificatiecode** van zes cijfers uit de uitnodigings-id en beide publieke sleutels | ⚙️ | `boekhoud-sync/src/samenwerking.rs::verificatiecode`; 20 bits, aan beide kanten gelijk. |
| 14.4 | **E-mailmelding** (HTML + tekst, RFC 8058-afmeldkoppen) | ⚙️ + 🛠️ | **Gebouwd** (MC-5): eigen SMTP-route met opgeslagen instellingen, een bevestigingscode voor het meldingsadres (hoogstens 5 pogingen) en de wachtrij met het herhaalbeleid van 1, 5 en 30 minuten. Zonder bevestigd adres of verbinding gaat de route niet aan. |
| 14.5 | **Samenvatting per dag, week of maand** | 🛠️ | De instelling (moment, inhoudsniveau, stille uren) bestaat en is bewaard; de verzending volgt nadat de wachtrij van 14.4 in de release is beoordeeld. **Niet gebouwd.** |
| 14.6 | **Afmeldlink met één klik** (RFC 8058) | 🛠️ | **Gebouwd** (MC-5): elke meldingsmail draagt `List-Unsubscribe` en `List-Unsubscribe-Post` met een Ed25519-token per bereik (deze soort, de categorie, alle e-mail), twaalf maanden geldig en zonder persoonsgegevens. Het **afmeldpunt** staat in `server/backend` (MC-5b); het ophalen en toepassen van de afmeldingen door de app is nog open. |
| 14.7 | **Mobiel postvak** (ophalen, status, voorkeuren, afmelden) | 🛠️ | **Gebouwd** (MC-6, koppelprotocol v2): `GET /v1/meldingen?sinds=`, `POST /v1/meldingen/{id}/status` (en `/v1/meldingen/status` in bulk), `GET/PUT /v1/meldingsvoorkeuren` en `POST /v1/meldingen/afmelden`; versleutelde opslag op de telefoon (Keystore), hoogstens 500 berichten of 90 dagen, wachtrij voor statuswijzigingen en de schermen postvak, detail en voorkeuren in `apps/mobiel`. |
| 14.8 | **Pushmelding op de telefoon** (FCM of UnifiedPush/ntfy, end-to-end versleuteld) | ⚙️ + 🛠️ | **Gebouwd** (MC-7, besluit MC-B4): de payload `{v, melding_id, soort, ernst}` wordt met AES-256-GCM verzegeld onder de bij het koppelen afgesproken ECDH/HKDF-sleutel; de dienst ziet alleen ciphertext. De telefoon kiest het Android-kanaal op basis van `soort`, toont de vaste soortnaam met `VISIBILITY_PRIVATE` en de publieke tekst "Boekhouder AI - nieuwe melding". Niet uitgevoerd: een echt FCM-project, een echte ntfy-server en de Android-build (`VOORTGANG.md` §4.64). |

## 15. Uitbreidingen (pluginsysteem) en MCP

Besloten op 22-10-2026 (PLG-B1 t/m PLG-B18, `docs/BESLUITEN.md` §24); **ontworpen, niet gebouwd**
(`docs/UITBREIDINGEN-FO.md`). Een uitbreiding rekent geen bedragen (U2) en boekt nooit stil (I6); de rekenkern
controleert alles wat binnenkomt.

**Aanvulling 08-11-2026 (PLT-0).** De beleidskern in `crates/boekhoud-plugin` is uitgebreid (uitstroombudget
volgens PLG-B27, de rechten `scherm:<plaats>` en `gebeurtenissen:<naam>`, en de echte JSON-Schema- en
GraphQL-controle). Dat levert **geen nieuwe gegenereerde uitvoer** op: de functies in deze tabel blijven
`ONTWERP` tot de host (PLT-1) bestaat. Daarom groeit de tabel niet.

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 15.1 | **Toestemmingsscherm** per installatie: wat de uitbreiding mag zien en doen, waar gegevens naartoe gaan (bestemming, partij, land, veldklassen), wie verantwoordelijk is; bij een update alleen het verschil | ⚙️ | Door de host gerenderd uit het manifest, nooit door de uitbreiding; FO §7.2, §13.2 |
| 15.2 | **Bronrecords en voorstellen** uit een uitbreiding (orders, betalingen, relaties, conceptfacturen, memoriaalvoorstellen) | 🔌🤝 | Via de host-API; de rekenkern berekent btw en totalen en vergelijkt met de bron; een verschil is *Hulp nodig*; FO §6.2, §11 |
| 15.3 | **Revisiejournaal** met voor/na per handeling, en het **terugdraaivoorbeeld** met afhankelijkheden en terugdraaiklassen | ⚙️ | Tegenboeking via `storneer`; in hetzelfde btw-tijdvak, anders *Hulp nodig*; FO §8 |
| 15.4 | **Declaratieve panelen** van uitbreidingen (kop, tekst, tabel, kerncijfer, knop) met herkomstrand | ⚙️ | Alleen declaratief (PLG-B14); nooit als schermcontext naar de assistent; FO §13.3 |
| 15.5 | **Uitgaand logboek, leeslogboek en afwijkingsmelding** per installatie | ⚙️ | Besmettingslabel per installatie; pauze bij een sterke afwijking; FO §9.6, §9.8 |
| 15.6 | **Intrekkingslijst, catalogus-tijdstempel en registerverklaring** (offline ondertekend) | ⚙️ | Sleutelhiërarchie met wortel- en tussensleutels; FO §9.7, §10.2 |
| 15.7 | **Antwoorden van MCP-tools** aan een externe AI-client (relaties, facturen, proefbalans, kerncijfers, btw-overzicht; lezen) en **concepten** uit voorsteltools | ⚙️🧠 (cloud, model van de client) | Standaard uit; tot gegevensklasse K2 (PLG-B15); gemaskeerd; een bedrag van een AI-client valt onder de uitzondering op I5 (PLG-B13), wordt door de rekenkern gecontroleerd en nooit zonder akkoord geboekt; elke aanroep gelogd, elke schrijvende aanroep een revisie (PLG-B19, FO §12.6); FO §12.3 |
| 15.8 | **Compensatiebevestiging**: wat er extern gebeurt bij terugdraaien, uit het uitgaande logboek van de host | ⚙️🤝 | Geldverkeer is nooit een compensatie; FO §8.4 |
| 15.9 | **Controleverslag van een ingediende versie** (vormcontrole van het portaal en inhoudscontrole door `bh-plugin keur`) | ⚙️ | Gebouwd 15-11-2026 (PLT-PORT-1, PLT-PORT-7); `server/backend/app/Uitbreidingen/PakketControle.php`, `McpControle.php`, `sdk/bh-plugin` |
| 15.10 | **AI-advies voor de beoordelaar** (samenvatting en bevindingen bij een ingediende versie) | 🧠🤝 | Gebouwd 15-11-2026 (PLT-PORT-3); alleen advies, keurt nooit goed (PLG-B26); prompt `ai/prompts/uitbreiding-beoordeling.md` |
| 15.11 | **Voorbeeld van het toestemmingsscherm en de winkelkaart** in de webspeelplaats | ⚙️ | Gebouwd 15-11-2026 (PLT-PORT-8); zonder code of gegevens |
| 15.12 | **Privacylabel, winkelkaart, toestemmingsscherm, updateverschil en intrekkingsmelding in de app** | ⚙️ | App-laag gebouwd 16-11-2026 (PLT-PORT-9, zonder UI): uit het manifest met `vat_samen` en `vergelijk_update`, uit de geverifieerde catalogus en de intrekkingslijst; `crates/boekhoud-app/src/uitbreidingen/`. Niet gebouwd: het label als tekstbestand (PLATFORM-FO §9.2), het toestemmingsbewijs als bijlage (§9.3) en de gegevensstroomkaart (§9.4). 15.1 is hiermee voor het installeren uit de winkel gebouwd; zonder partij en land per host in het manifest (`ONBEKEND`) geen label voor een uitbreiding met een netwerkrecht |
| 15.13 | **Export van een installatie bij verwijderen** (installatie, verleende rechten, eigen opslag als JSON) | ⚙️ | Gebouwd 16-11-2026 (FO §10.4 punt 1); het revisiejournaal en de logboeken staan er niet in (de volledige export van de administratie neemt de tabellen van migratie 227 mee volgens `boekhoud-infra::uitvoer`; dat is in deze levering niet opnieuw getest) |

---

## 16. Beleggingen en koersen (24-10-2026, besluit BELEG-1)

| # | Wat wordt gegenereerd | Door | Toelichting |
|---|---|---|---|
| 16.1 | **Marktwaarde en resultaat per positie** | ⚙️ | `aantal × koers` zonder tussenafronding; het eurobedrag HALF_UP op twee decimalen. Een ontbrekende koers blijft leeg en telt niet mee. **Gebouwd:** `crates/boekhoud-core/src/belegging.rs`. |
| 16.2 | **Koers, bron en peildatum** | ⚙️🔌 | De app haalt de koers op bij Yahoo, ECB/Frankfurter, Kraken, CoinGecko, een sleutelbron of de proxy en bewaart haar als onveranderlijke waarneming. **Gebouwd:** `crates/boekhoud-koersen` en `belegging_koers`; de proxy in `server/backend`. |
| 16.3 | **ECB-omrekening naar euro** | ⚙️ | Delen door de ECB-referentiekoers (eenheden per euro); zonder koers geen eurobedrag. **Gebouwd.** |
| 16.4 | **Koppeling met 1770 of box 3** | ⚙️ | **Niet gebouwd.** Vraagt eerst een besluit over de waarderingsgrondslag. |
| 16.5 | **Koersalarm (melding bij overschrijding van een grens)** | ⚙️ | De kern vergelijkt een nieuwe koerswaarneming exact met de onder- of bovengrens (nominaal of procent van de aankoopkoers); één melding per overschrijding in de categorie *Koersalarmen*. **Gebouwd:** `crates/boekhoud-core/src/koersalarm.rs`, `crates/boekhoud-app/src/belegging/koersalarm.rs` (besluit KOERSALARM-1). |

## 17. Computertest voor lokale AI (31-10-2026, besluit AI-HW-1)

| # | Functie | Verantwoordelijke | Toelichting |
|---|---|---|---|
| 17.1 | **Uitslag computertest** (werkgeheugen, processor, videokaart, geheugensnelheid) | ⚙️ | `crates/boekhoud-hardwaretest` (`detect`, `measure_bandwidth`); geen AI. **Gebouwd.** |
| 17.2 | **Verwachte snelheid per lokaal model** (woorden per seconde, *vlot*/*bruikbaar*/*traag*/*te traag*, past ruim/goed/krap/niet) | ⚙️ | `assess` met de ijking uit `ai/lokale-modellen-ijking.json`; een echte proefzin van een geïnstalleerd model (Ollama, antwoord niet bewaard) vervangt de schatting. **Gebouwd.** |
| 17.3 | **Label *Aanbevolen voor dit apparaat*** | ⚙️🤝 | Regel AI-HW-1a; het model wordt voorgekozen, de gebruiker kiest en installeert zelf. **Gebouwd.** |

## 18. Werkomgevingswerk en AI-hulp voor de accountant en externe boekhouder (05-11-2026, besluit PRAKTIJK-1 t/m PRAKTIJK-9 en ACC-AI-1)

Ontwerp `docs/PRAKTIJK-WERK-FO.md`. De werkruimte hoort bij de professional, staat in de versleutelde
lokale database (migratie 201) en gaat niet naar de cloud of naar de klant. Zij telt minuten en
aantallen en noemt geen bedrag (I5); de 25 AI-functies schrijven alleen tekst (I6) en de app
verstuurt niets (I7).

| # | Wat | Door | Toelichting |
|---|---|---|---|
| 18.1 | **Dossierregister, klantwisselaar, statusmachine, controlelijst, machtigingen, tijd, sjablonen, werkvoorraad, agenda, signalen, portefeuille, zoeken, overdrachtsverslag, dubbelcontrole, vergelijking en export** (P1–P25) | ⚙️ | `crates/boekhoud-app/src/praktijk_werk.rs`; FO §5–§6. De agenda bevat de planning van de professional, geen wettelijke termijn. |
| 18.2 | **Modusbalk, randmarkering en documenttitel** die de werkomgevingsmodus zichtbaar maken | ⚙️ | FO §8; `apps/web/src/app/Modusbalk.tsx`; Stitch `acc-22`. Geen beveiligingsmaatregel. |
| 18.3 | **AI-functies A31–A55** (dossierreview, prioriteren, toelichten, vragen, risico's, duiden, brieven, weekbrief, suppletie, profiel, seizoen, impact, bundel, reviewvragen, herinnering en verslag) | 🧠 | Alle K3; catalogus `ai/functies.json` (versie 7), prompts `ai/prompts/31-…` t/m `55-…`, evalsets en `boekhoud-ai/src/taak.rs`; FO §7. |
| 18.4 | **Controleverslag bij de btw-aangifte** (A58) | 🧠 | K2; prompt `ai/prompts/58-voorstel-btw-aangifte.md`, evalset, catalogusregel en het scherm `AangiftevoorstelAi` naast de 21-puntencontrole. Geen bedrag in de context; de gebruiker dient zelf in (I5, I7, I9). Besluit AI-BELASTING-1 (`docs/BESLUITEN.md` §84a, correctieregel A58). |
| 18.5 | **Toelichting bij een balanspost** (A62) | 🧠 | K2; prompt `ai/prompts/62-toelichting-balanspost.md`, evalset, catalogusregel en het scherm `BalanspostToelichtingAi` op het tabblad Cijfers van de jaarrekening. De context bevat geen bedrag: alleen de post, de rekeningen en of zij dit en vorig boekjaar een bedrag hadden. Afgekeurd worden een bedrag, percentage of datum, een vreemde rekening, een oordeel over de continuïteit en meer dan 120 woorden (I5). |
| 18.6 | **AI-functies A63–A112** (vijftig professionele functies: dossier en review, btw en fiscaal, jaarrekening, analyse en controle, kantoor en samenwerking) | 🧠 | Alle K3; catalogus `ai/functies.json` (versie 9), prompts `ai/prompts/63-…` t/m `112-…`, evalsets, `boekhoud-ai/src/praktijk_taken.rs`, rechten `data/rechten/ai-functies.csv`, scherm `Praktijk → AI-hulp`; besluit ACC-AI-2 en ACC-RBAC-1, `docs/PRAKTIJK-AI-50.md`. |
| 18.7 | **Bestaande AI-functies op meer schermen** (batch 1 van AI-UITVOER, `docs/AI-UITVOERING-FO.md` §8; gebouwd 07-11-2026) | 🧠🤝 | Geen nieuwe code of prompt. A07 (prompt 40) geeft een concepttekst bij elk tekstveld van het invoerformulier van de jaarrekening (T4–T19, resultaatbestemming, consolidatie, motivering regime, reden verlenging), zonder bedrag in de context; elk getal in het antwoord moet letterlijk in de meegestuurde gegevens staan. A27 in het commandopalet (rij 11.14). A14 bij *Nieuwe leverancier* in het inkoopformulier (`CrediteurUitDocument`). A28 in de overstapwizard, stap Relaties (`DubbeleRelatiesAiKnop`). A03 en A04 bij de kas en *Iets anders vastleggen* (`geldAi.tsx`; het bedrag blijft dat van de gebruiker). A05 naast de tegenrekening bij een bankmutatie (`useBtwCodeAi`). A13 bij de binnenkomende scans van de telefoon (`DocumentveldenAi.tsx`; *Overnemen* opent het nakijkscherm met de velden, de scancontrole blijft vóór het boeken). Overal geldt: *Overnemen* vult alleen velden; boeken, toevoegen, goedkeuren en bewaren doet de gebruiker (I5, I6, AI-UITVOER-7). |
| 18.8 | **Nieuwe AI-functies op schermen van de ondernemer** (batch 2 van AI-UITVOER, `docs/AI-UITVOERING-FO.md` §8; gebouwd 07-11-2026) | 🧠🤝 | Zeven nieuwe codes, elk de "twin" van een werkomgevingsfunctie die buiten de werkomgevingsmodus wordt geweigerd, met eigen prompt (`ai/prompts/113-…` t/m `119-…`), evalset van negen cases, catalogusregel (`ai/functies.json` versie 10), taaktabel, rechtenregel (`data/rechten/ai-functies.csv`) en lezer (`apps/web/src/paginas/aiLezersOndernemer.ts`); alle K3. **A113** memoriaal uit één zin op *Boeken*: rekening en omschrijving per regel uit het rekeningschema, **zonder bedrag of kant** (twin A48 + A02). **A114** concepttekst voor de reden van een tegenboeking in het journaal (twin A48). **A115** per btw-rubriek uitleggen wat erin staat, met de bedragen van de kern (twin A73). **A116** concepttoelichting bij een suppletie, met kopieerknop (twin A78). **A117** grondslagen voor de jaarrekening: AI kiest per balanspost een code uit `data/jaarrekening/grondslagen.csv` (`te-valideren`) en de tekst in het veld komt uit die lijst (twin A89). **A118** controle vóór de PDF: elk punt verwijst naar een blokkade, melding, toelichtingspunt of veld, en elke blokkade moet terugkomen (twin A90/A91). **A119** debiteurenouderdom duiden met hoogstens vijf klanten om eerst te benaderen (twin A96). Daarnaast **A06** op de briefeditor (rij 4.9) en prompt 60 (A03) beperkt tot precies één regel (bevinding 3). Overal: elk getal staat letterlijk in de meegestuurde gegevens; *Overnemen* vult alleen velden; boeken, bewaren, indienen, afdrukken en versturen doet de gebruiker (I5, I6, I7, AI-UITVOER-7). Runtime op Windows en een live model niet uitgevoerd. |
| 18.9 | **AI bij rapportbouwer en widgets** (09-11-2026, `docs/AI-ACTIES-OVERZICHT.md` §2a) | 🧠🤝 | **A121** rapport beschrijven in gewone taal → voorstel voor de rapportinstellingen (bron, koppelingen, dimensies, metingen, filters, periode, grafiek), zonder cijfers, alleen uit bronnen met leesrecht (K2). **A122** kasstroomprognose duiden in de widget, met de bedragen van de kern, ook planbaar (K3). **A123** widgets voorstellen in *Widgets aanpassen* uit de zichtbare, niet geplaatste widgets (K2). Prompt, evalset, catalogus (`ai/functies.json` versie 11), taaktabel, rechtenregel en lezer (`apps/web/src/paginas/aiLezersRapport.ts`). *Overnemen* vult alleen instellingen; rekenen en bewaren doet de app of de gebruiker (I5, I6). Runtime met een live model niet uitgevoerd. |
| 18.10 | **Kengetallen duiden en externe geheugenextractie** (09-11-2026, `docs/AI-ACTIES-OVERZICHT.md` §2a) | 🧠🤝 | **A125** kengetallen duiden (liquiditeit, DSO/DPO, kasstroom, MRR) in de rapportbouwer bij de bronnen kengetallen en MRR, met alleen de cijfers van de kern en zonder financieel advies; planbaar (K3). **A124** voorkeuren onthouden via een externe aanbieder (prompt 120): alleen met AI-geheugen aan, opt-in `externAan` (desktop weigert anders) en de toestemming per functie, gepseudonimiseerd (K3); *Onthouden* na een klik, de kern keurt opnieuw (AI-GEHEUGEN-3a). Runtime met een live model niet uitgevoerd. |
| 18.11 | **Fouten aanwijzen met een correctievoorstel** (12-11-2026, `docs/AI-UITVOERING-FO.md` §4) | ⚙️🧠🤝 | De rekenkern wijst zonder AI dubbele posten, boekdatums in de toekomst, btw-codes van de verkeerde soort en een negatief kassaldo aan; **A126** legt uit en kiest een correctie uit een vaste lijst (tegenboeking, verplaatsen, omboeken, geen), zonder bedrag (K3). *Omboeken* (NIEUW-FOUT-5): tegenboeking plus dezelfde post op een rekening of btw-code die de kern aanbiedt; de kern rekent de btw opnieuw en weigert als het btw-bedrag of de btw-rekening zou veranderen. Uitvoeren is een tegenboeking na een klik en een bevestiging; afwijzen raakt het grootboek niet. Runtime met een live model niet uitgevoerd. |
| 18.12 | **Inkoopfactuur klaarzetten uit een scan** (12-11-2026, `docs/AI-UITVOERING-FO.md` §10, AI-INKOOP-SCAN-1) | 🔍🧠⚙️🤝 | **A130** zet uit de OCR-tekst van een scan uit de inbox een concept-inkoopfactuur klaar (leverancier, datum, regels met grootboekrekening en btw-code). Elk bedrag staat letterlijk in de OCR-tekst van de desktop en de rekenkern rekent het totaal na, anders *Hulp nodig*; het concept komt in de AI-werkvoorraad en de gebruiker boekt of wijst af (K3). Runtime met een live model niet uitgevoerd. |
| 18.16 | **Terugkerende kosten herkennen als abonnement of contract** (14-11-2026, `docs/AI-RELATIES-BANK-ABONNEMENT-FO.md` §4, AI-RELBANKAB-4) | ⚙️🧠🤝 | De kern (`terugkerend`) vindt reeksen per tegenpartij (maand, kwartaal, jaar; bedrag binnen 10 %); **A135** geeft een naam en kiest abonnement of contract zonder bedragen te zien (K3). Toevoegen is een klik. Gebouwd: kern, prompt, app-laag, opslag, Tauri en kaart in de AI-werkvoorraad; toevoegen maakt een contract met de leverancier (AI-RELBANKAB-5). |
| 18.NIEUW | **Memoriaalboeking klaarzetten uit een berekende post** (25-11-2026, `docs/AI-UITVOERING-FO.md`, AI-MEMO-1) | ⚙️🧠🤝 | De kern berekent de termijnen van transitorische posten; **A136** kiest termijn, rekening en omschrijving zonder het bedrag te zien (K3). Boeken is een klik; autopilot alleen concept. Gebouwd: app-laag, opslag, Tauri, contract, prompt; kaart `ONTWERP`. |
| 18.NIEUW-a | **Opgaaf ICP voorbereiden** (25-11-2026, `docs/AI-UITVOERING-FO.md` §5a, AI-AANGIFTEN-1) | ⚙️🧠🤝 | De kern stelt de opgaaf per afnemer op en controleert I8 (3b = totaal opgaaf), VIES en vervoersbewijs; **A240** legt uit en zet een controlelijst klaar zonder bedragen (K3). Indienen blijft menselijk (I7). |
| 18.NIEUW-b | **Btw-suppletie voorbereiden** (25-11-2026, `docs/AI-UITVOERING-FO.md` §5a, AI-AANGIFTEN-1) | ⚙️🧠🤝 | De kern stelt de suppletie op (eerder, correctie, juist per rubriek, ook 1c/1d uit de invoer, SUP-1C1D); **A241** legt uit en zet een controlelijst klaar zonder bedragen (K3). Vastleggen en indienen blijven menselijk (I7). |
| 18.NIEUW-c | **Loonaangifte voorbereiden** (02-12-2026, `docs/AI-UITVOERING-FO.md` §5a, AI-AANGIFTEN-2) | ⚙️🧠🤝 | De kern stelt de loonaangifte van een maand op en valideert haar tegen de GS-regels zonder iets vast te leggen; **A243** legt de bevindingen uit en zet een controlelijst klaar zonder bedragen (K4 loon, op deze tak alleen lokaal). Opstellen en indienen blijven menselijk (I7). Runtime met een live model niet uitgevoerd. |
| 18.NIEUW-d | **Vpb-aangifte voorbereiden** (02-12-2026, `docs/AI-UITVOERING-FO.md` §5a, AI-AANGIFTEN-2) | ⚙️🧠🤝 | De kern bouwt de opbouw met de officiële rubrieken en meldt een bèta-specificatie (`BETA`); **A244** legt uit en zet een controlelijst klaar zonder bedragen (K3). Indienen blijft menselijk (I7). Runtime met een live model niet uitgevoerd. |
| 18.NIEUW-e | **IB-aangifte voorbereiden** (02-12-2026, `docs/AI-UITVOERING-FO.md` §5a, AI-AANGIFTEN-2) | ⚙️🧠🤝 | De kern rekent de opgeslagen aangifte door (zonder BSN) met de twaalf controles; de ingevoerde winst is zichtbaar als `WINST` naast C02; **A245** legt uit zonder bedragen (K4 loon, op deze tak alleen lokaal). Indienen blijft menselijk (I7). Runtime met een live model niet uitgevoerd. |
| 18.13 | **Huishoudcategorie voorstellen** (A232, N114; 18-11-2026, `docs/AI-PARTICULIER-50-VOORSTEL.md`) | 🧠🤝 | K3, elk niveau naar keuze (besluit AI-VRIJ-1; de oorspronkelijke beperking tot lokaal is bij de samenvoeging van 20-11-2026 vervallen); prompt `ai/prompts/124-huishoudcategorie.md`, evalset van negen cases en zeven afkeurgronden, catalogusregel (`ai/functies.json` versie 12), taaktabel, rechtenregel (`data/rechten/ai-functies.csv`, `Huishoudboekje;schrijven`) en lezer `aiLezersHuishoud.ts`. Het AI-paneel `HuishoudCategorieAi` staat per open mutatie in het huishoudboekje: de AI kiest één **bestaande** categorie of `null` bij twijfel; na een bevestigingsstap loopt *Categorie goedkeuren* via de bestaande use-case `keur_huishoud_categorie_goed`, de app boekt niets (I5, I6). Een onbekende categorie, een extra veld, een bedrag in de reden, een te lange reden of lage zekerheid met een categorie gaat naar *Hulp nodig*. Niet geteld in de app-gebruiksstatistiek (STAT-7-K). Runtime met een live model niet uitgevoerd. **Op 19-11-2026:** het intrekken van een akkoord is gebouwd (migratie 419 (op de tak 306), `trek_huishoud_categorie_in`, lijst *Deze maand goedgekeurd* en dialoog *Categorie intrekken?*); Stitch `huishoud-ai-categorie-undo-licht` is **ACCEPTED WITH NOTES** (`design/REVIEW.md` §241). |
| 18.14 | **Factuur- en betaallegitimiteit** (A233, N01; 18-11-2026, `docs/AI-FUNCTIES-75-VOORSTEL.md`) | 🧠 | K3; prompt `ai/prompts/127-factuurlegitimiteit.md`, evalset van negen cases en acht afkeurgronden, catalogusregel (`ai/functies.json` versie 13), taaktabel, rechtenregel (`Inkoop — Facturen;lezen`) en lezer `aiLezersFactuur.ts`. De **app** berekent de deterministische signalen (IBAN op het document versus de leverancier, dubbele of lagere nummerreeks, datum in de toekomst of vóór de laatste factuur, ontbrekend btw-id, onbekende leverancier); de AI legt alleen een meegegeven signaal uit en mag geen nieuw signaal noemen. Het optionele veld *IBAN op de factuur* is alleen voor deze controle en wordt niet opgeslagen. Onbekende code, een code buiten de meegegeven signalen, bedrag/datum in de tekst, te veel bevindingen of ontbrekende gegevens gaan naar *Hulp nodig*. De app boekt en blokkeert niets (I5, I6); de gebruiker beslist. Niet geteld in de app-gebruiksstatistiek (STAT-7-K). Ontwerp **ACCEPTED WITH NOTES** in `design/REVIEW.md` §240; runtime met een live model niet uitgevoerd. **Eerste slice:** KvK-API, opmaak, spoed, bijna-gelijke domeinen en inkomende e-mail zijn nog niet gebouwd. **Op 19-11-2026 gebouwd:** IBAN-bevestiging (migratie 307, status op de relatiekaart, `bevestig_iban` met verplichte reden en audit, blokkade in de betaalrun) en een handmatige aanhouding van een inkoopfactuur (migratie 308, append-only, reden en audit, `houd_inkoopfactuur_aan`/`geef_inkoopfactuur_vrij`, overslaan in de betaalrun). Beide zijn een klik van de gebruiker; de AI blokkeert of aanhoudt nooit zelf. |
| 18.15 | **Prijsbewaking inkoop: artikel-, aantal- en eenheidsprijsmodel** (N03a; 19-11-2026, `docs/AI-FUNCTIES-75-VOORSTEL.md`) | ⚙️ | Nog geen AI-functie: dit is de gegevensfundering voor N03. Migratie 420 (op de tak 310) voegt aan `inkoopfactuurregel` een optionele `artikel_id` (foreign key naar `voorraad_artikel`), `aantal_e4`, `eenheid` en `eenheidsprijs_e4` toe, met de CHECK dat aantal en prijs samen leeg of samen gevuld zijn. De rekenkern rekent aantal × prijs HALF_UP op twee decimalen en weigert een afwijkend bedrag; de app, infra, contracten en het inkoopscherm geven de velden door. De UBL-lezer neemt aantal, eenheidscode en eenheidsprijs over; de cloud-API en de MySQL-schrijfroute dragen de velden ook. **N03b** (prijslijst, contractprijs en kortingsafspraak met geldigheidsdatum) en de prijscontrole zelf zijn nog niet gebouwd. |
| 18.17 | **Zestig accountantsfuncties** (F1–F60: werkpapieren, journaalpostanalyse, materialiteit, steekproef, bevestigingen, reviewnotities met vierogenprincipe als instelling, jaarwerk, fiscale termijnen en posities, Wwft, declareren, kantoor) en **AI-V1–AI-V30** (20-11-2026, besluit ACC-60-1 t/m ACC-60-5) | ⚙️🧠🤝 | `ONTWERP`, `docs/ACCOUNTANT-FUNCTIES-FO.md`. De kern rekent en selecteert; AI duidt zonder bedrag (I5); niets wordt verstuurd (I7). Fiscale waarden `ONBEKEND` tot onderzoek (FO §11). Aangevuld met F61–F100 en AI-V31–AI-V55 (FO §16). Gebouwd: de kern `boekhoud_core::controle` (F2, F3, F4, F7, F48, F49, F50); de app-laag van F2, F3, F4, F6, F7, F23, F24, F86 en F92 met desktop-commando's, contracten en (F2, F4, F7 en het controledossier) schermen; de registers (F25, F29, F57, F74, F83, F89, F93, F94, F98); en als use-case in `boekhoud-app` met scherm sinds 21-11-2026 (Werkomgeving → Controle: F14, F33, F47, F48, F49, F50, F8, F64, F65, F52, F53, F34, F35; Werkvoorraad en agenda: F26, F87, F88, F90, F96, F99). **Zonder scherm** (voor de gebruiker `INCOMPLETE`): F31, F46, F70, F19, F36, F54, F61, F62, F69 (alleen overlopende passiva), F1 (werkpapieren), F21 (termijnkalender, alleen termijnen uit `data/belasting/accountant-termijnen.csv`, allemaal `te-valideren`; btw, loon, ICP en deponering zonder bron), F41 (maandafsluiting) en F63 (bevroren controlestand); sinds 21-11-2026 hebben F1, F21, F41 en F63 een scherm (Stitch acc60-17 t/m 20). Als use-case zonder scherm gebouwd op 21-11-2026: F5 (saldobevestigingen; de app verstuurt niets), F44 (herinnering openstaande vraag), F66 (kastelling), F67 (controle voorraadtelling) en F97 (sjablonen met versies). De exportwaarschuwing vóór de export van de werkruimte is gebouwd (ACC-60-14 punt 12). F8 heeft sinds 20-11-2026 een eigen instelling per administratie (migratie 436: vraag- en kruisposten) met drie desktopcommando's, contracten en, sinds 21-11-2026, de aanduiding in het scherm Afsluitcontroles. F56 is niet gebouwd. De tests zijn op 20-11-2026 en 21-11-2026 gedraaid (de gecombineerde run na de samenvoegingen van F1, F21, F41 en F63: 220 geslaagd, 0 gefaald; de desktopcommando's zijn `ONBEKEND` omdat de desktopcrate in die omgeving niet compileert); de uitkomsten staan in `VOORTGANG.md`. **Prompts geschreven (25-11-2026, status `GESCHREVEN`, niet aangesloten):** AI-V1 t/m AI-V7 en AI-V9 als `ai/prompts/143` t/m `150`, elk met evalset en afkeurgronden; AI-V8 en AI-V10 zijn gedekt door bestaande prompts (`67`, `53`, `13`). |

## 19. Bedrijfsvoering: CRM, voorraad, projecten, inkoop, declaraties, abonnementen, budget, consolidatie, kostprijs en treasury (08-11-2026, besluit BEDRIJF-1 t/m BEDRIJF-5)

Ontwerp `docs/BEDRIJFSVOERING-FO.md`; inventarisatie `docs/AUDIT-BOEKHOUDCOMPLETETIE-2026-11-08.md`.
De **rekenkern is gebouwd** in `crates/boekhoud-bedrijfsvoering` en met 108 tests bewezen. **CRM is
end-to-end gebouwd** (migratie 225 en 226, opslag, use-case, Tauri, webpagina; BEDRIJF-6). De **opslag,
de schermen en de migraties van de andere negen modules zijn `ONTWERP`** (BEDRIJF-4); die functies
zijn dus nog niet voor de gebruiker zichtbaar. De module rekent uitsluitend met `Decimal` (I1),
rondt per regel HALF_UP af (I2) en verzoekt geen fiscale waarde: btw, tarieven en koersen komen van
de aanroeper (BEDRIJF-3).

| # | Wat | Door | Toelichting |
|---|---|---|---|
| 19.1 | **CRM**: kansen, pijplijn, gewogen omzet, conversie en offerteaanzet | ⚙️ | **Kansen, pijplijn en de aanzet naar verkoop zijn end-to-end gebouwd** (BEDRIJF-6, CRM-VERKOOP-1 t/m 3): `boekhoud-bedrijfsvoering::crm`, migratie 225, 226 en 232, `boekhoud-infra/src/crm.rs`, `boekhoud-app/src/crm.rs`, de CRM-Tauri-commando's, `CrmPagina` en route `verkoop/crm`. Sinds 28-11-2026 is de **leadscore** als uitlegbare berekening op de CRM-pagina aangesloten (`crm_leadscore`, `LeadscoreKaart`); dit is geen AI-taak (besluit CRM-LEADSCORE-1) en er wordt niets bewaard of voorgesteld. **Segmentatie, dubbele relaties, conversie per herkomst, postcode- en e-mailcontrole zijn alleen rekenkern** (geen aanroeper). Sinds 19-11-2026 (CRM-DOSSIER-1) ook het **CRM-dossier per relatie**: de tijdlijn van drie jaar met contactvolume, de volledige historie van zeven jaar, de koppeling van een kans aan haar relatie en vrije notities (migratie 421; het scherm wacht op een Stitch-ontwerp, `docs/BESLUITEN.md` §275). |
| 19.2 | **Voorraad**: partijen, FIFO, gemiddelde kostprijs, afgifte en restwaarde | ⚙️ | `voorraad`; kleine functies gemiddelde kostprijs, eenheidomzetting, telverschil en dubbele serienummers |
| 19.3 | **Projecten**: nacalculatie, urengo goedkeuring, mijlpaalfacturatie en onderhanden werk | ⚙️ 🤝 | `projecten`; inclusief taaksjabloon naar een gedateerde planning. Sinds 28-11-2026 is het taaksjabloon op de projectpagina aangesloten: de gebruiker vult taken en een startdatum in en ziet de berekende planning; die wordt niet opgeslagen. Sinds AUDIT-ONAF-R11-B (21-11-2026): urengrens per registratie zonder standaard (leeg = alles naar beoordeling), beoordelen nooit door de invoerder, afkeuren met reden; een mijlpaal (vast bedrag of percentage van de begroting) wordt één keer een **factuurconcept** met de btw van de rekenkern, nooit verzonden (I7) |
| 19.4 | **Inkooporders**: drie-wegcontrole, goedkeuringsrol, leveranciersscore en dubbele factuur | ⚙️ | `inkooporder`; openstaande orders houdt deels ontvangen orders bij. Sinds 08-11-2026 end-to-end (migratie 233, `inkoop/inkooporders`); sinds 21-11-2026 ook de goedkeuringsroute (3.14c) en de leveranciersscore in het orderdetail (Stitch R10) |
| 19.5 | **Declaraties**: btw-terug, kilometer- en dagvergoeding en beleidscontrole | ⚙️ | `declaraties`; maximum per categorie, bewijs vanaf een drempel en totalen per categorie |
| 19.6 | **Abonnementen**: factuurmomenten, pro rata, proefperiode, pauze en MRR-beweging | ⚙️ | `abonnementen`; **end-to-end gebouwd** (V120/P-03): migratie 229, opslag, use-case, Tauri, `AbonnementenPagina` en route `verkoop/abonnementen`. MRR splitst in nieuw, uitbreiding, inkrimping, opzegging en herstart |
| 19.7 | **Budget**: variantieanalyse, rolling forecast, scenario en drempelmelding | ⚙️ | `budget`; een opbrengst onder budget en een kost boven budget zijn ongunstig |
| 19.8 | **Consolidatie**: zeggenschap, valutaomzetting, minderheidsbelang en intercompany-eliminatie | ⚙️ | `consolidatie`; een belang boven 50 procent wordt geconsolideerd |
| 19.9 | **Kostprijs**: kostenverdeling, ABC, productkostprijs, contributiemarge en break-even | ⚙️ | `kostprijs`; de laatste ontvanger krijgt het afrondingsverschil |
| 19.10 | **Treasury**: dertienweekse kasstroomprognose, DSO, DPO, DIO, liquiditeit en cash runway | ⚙️ | `treasury`; elke post draagt een zekerheid en het tekort staat expliciet in de uitkomst |
| 19.11 | **Vreemde valuta**: omrekenen per regel, gerealiseerd koersverschil bij betaling, herwaardering van open posten als voorstel | ⚙️ | `valuta` (K7); koers per 1 euro met bron; de gebruiker bevestigt elk koersverschil en elke herwaardering; verkoop gebouwd, inkoop deels (`docs/VALUTA-FO.md`) |
| 19.12 | **Leningen met aflossingsschema** (punt 49, 11-11-2026): schema voor annuïteit, lineair en aflossingsvrij per maand, kwartaal of jaar; kortlopend deel op een peildatum; boekingsvoorstel per termijn | ⚙️ + 🤝 | **End-to-end gebouwd**: `boekhoud-core::lening` (rente per termijn = restschuld × jaarrente / termijnen per jaar, HALF_UP per termijn; de laatste termijn sluit exact af; property-tests), migratie 383 (SQLite én MySQL), `boekhoud-infra/src/lening.rs`, `boekhoud-app/src/lening.rs`, vier Tauri-commando's, `LeningenPagina` en route `boekhouding/leningen`. Een termijn wordt een **memoriaalconcept** dat een mens boekt (I6); koppelen aan een bankmutatie via de bestaande koppelroute na het boeken. De rente is invoer van de gebruiker zonder standaard (G4); een lening aan of van de DGA loopt via de rekening-courant DGA |
| 19.13 | **Inkoopaanvragen en offerteaanvragen** (F20-06, 20-11-2026): offertes van leveranciers naast elkaar, totaal per leverancier, laagste prijs en kortste levertijd gemarkeerd, keuze met verplichte reden bij een meerprijs, orderregels voor een inkooporder | ⚙️🤝 | **Fase 1**: `boekhoud_core::inkoopaanvraag` (per regel HALF_UP, daarna sommeren; alleen ontvangen, volledige en niet-verlopen offertes doen mee; property-test). **Fase 2 (28-11-2026)**: migratie 675 (SQLite en MySQL), opslag `boekhoud_infra::inkoopaanvraag`, use-cases `boekhoud_app::inkoopaanvraag` (recht *Inkoop — Facturen*; doorzetten maakt de inkooporder in dezelfde transactie), Tauri-commando's, contract en pagina *Inkoop → Inkoopaanvragen* met het document *Offerteaanvraag*; herkomst zichtbaar bij de inkooporder en in het goedkeuringsscherm van de inkoopfactuur (`docs/INKOOPAANVRAAG-FO.md` §15, INKAANV-1 t/m INKAANV-14). MySQL/MariaDB, desktop en Playwright `NOT EXECUTED`. Boekt en verstuurt niets; geen AI |

## 20. Digitaal dossier: documenten veilig delen met de klant (08-11-2026, besluit DOSSIER-1 t/m DOSSIER-11)

Ontwerp `docs/DIGITAAL-DOSSIER-FO.md`. De professional zet documenten klaar in een dossier per klant; de
cloud-API controleert en versleutelt ze en verstuurt na een klik van de professional de link (I7). Geen
AI: elke stap is een vaste regel.

| # | Wat | Door | Toelichting |
|---|---|---|---|
| 20.1 | **Voorcontrole van gekozen bestanden**: soort, grootte, dubbel, resterende ruimte | ⚙️ | In de app, met de grenzen die de server meldt (`GET /v1/dossiers/limieten`) |
| 20.2 | **Controle en versleuteling bij binnenkomst**: extensie, inhoud (magische bytes, zip-structuur, macro's), ruimte; per bestand een eigen sleutel | ⚙️ | `server/cloud`; DOSSIER-3, DOSSIER-4, DOSSIER-5 |
| 20.3 | **Beveiligde link en e-mail *Nieuwe documenten*** | ⚙️ 🤝 | Pas na *Uploaden en versturen* of *Link opnieuw versturen*; zonder bestandsnamen in de e-mail |
| 20.4 | **Inlogcode van zes tekens** voor de klant | ⚙️ | Eenmalig, tien minuten, vijf pogingen; DOSSIER-7 |
| 20.5 | **Downloadmarkering per ontvanger** | ⚙️ | Klant ziet *Nieuw* of *Gedownload op*; de professional ziet wie wat heeft gedownload |

## 21. Widgets op het startscherm (09-11-2026, besluiten WIDGET-ONLINE-1/2, ANIMATIE-STANDAARD-1, GRAFIEK-3D-1)

Ontwerp `docs/WIDGETS-FO.md`. Elke widget toont een cijfer dat de rekenkern al berekende; de widget telt
geen bedragen op. Geen AI.

| # | Wat | Door | Toelichting |
|---|---|---|---|
| 21.1 | **31 standaardwidgets**: KPI's (omzet, kosten, winst, liquiditeit, kasstroom, balanstotaal, debiteuren, crediteuren, btw), herinneringen (vervallen facturen, volgende btw-aangifte, meldingen, concepten, offertes) en grafieken (omzet en resultaat per maand, kosten per RGS-groep, ouderdom, urencriterium) | ⚙️ | Bestaande poortaanroepen; per widget het leesrecht van de bron |
| 21.2 | **Indeling plaatsen zonder overlap** (first fit, vier kolommen, twaalf rijen) | ⚙️ | `indeling.ts`; bewaard per administratie |
| 21.3 | **Eigen widget** uit eigen gegevens, een openbare online API (alleen desktop) of een vaste waarde | ⚙️ 🤝 | De gebruiker kiest bron, weergave en maat; online alleen https-GET zonder boekhoudgegevens |
| 21.4 | **Kasstroomprognose 13 weken** | ⚙️ | `treasury::dertien_weken` via het poortcommando `kasstroomprognose` (desktop) |
| 21.5 | **Vrije filters** bij een eigen widget | ⚙️ 🤝 | Selecteren op velden van de meting; exacte vergelijking |

## Ontlastingsoverzicht — vóór vs. met dit product

| Processtap | Handmatig (vandaag) | Met dit product | Bespaart |
|---|---|---|---|
| Nieuwe administratie inrichten | Uren aan schema, codes, sjablonen | **1 klik**: schema + codes + sjablonen + regels | uren |
| Bankafschrift | Downloaden + converteren + importeren | **Open Banking** haalt het op | ~5 min/dag |
| Mutaties categoriseren | Per regel | AI voorstelt in bulk; 1 klik akkoord | ~1 uur/week |
| Bon/factuur inboeken | 2–5 min per stuk | **Scan & Herken**; nakijken | ~70% |
| BTW-aangifte | 1–3 uur | Rekenkern + AI; alleen verzenden | ~2 uur/kwartaal |
| ICP | Overtypen | Automatisch uit facturen | ~1 uur/kwartaal |
| Jaarrekening | Dagen (Excel) | Generator + AI-notities; SBR | dagen → uren |
| Herinneringsbrieven | Zelf schrijven | Sjabloon + AI | ~1 uur/week |
| Rapport interpreteren | Cijfers zoeken | Assistent in gewone taal | ad hoc |
| Migratie | Dagen handmatig mappen | Migratie-agent | dagen → uren |

**K3 (09-11-2026): documenten per e-mail.** Het bericht bij een factuur, creditnota of herinnering (⚙️ rekenkundig, geen AI): onderwerp en tekst komen uit de standaardsjablonen (`data/sjablonen/betalingsvoorwaarden-en-reminders.md` §2) of uit de brief van het briefscherm; de MIME-bytes, de vingerafdruk en het verzendlogboek zijn deterministisch (`docs/DOCUMENT-VERZENDEN-FO.md`). De samenvatting van meldingen per dag, week of maand (⚙️, `samenvatting.periodiek`) telt alleen aantallen en is een lokale melding in het postvak (besluit K3-6).

---

*Zie ook: `FUNCTIONEEL-DESIGN.md` (hoofdstuk 15/16/17), `ai/modellen.md`, `ai/prompts/`, `data/`.*

## Aanvulling 09-11-2026: geplande AI-taken, AI-geheugen en gewoonten (`ONTWERP`)

| Functie | Verantwoordelijke | Uitkomst | Ontwerp |
|---|---|---|---|
| Geplande AI-taak (elke AI-functie die ophaalt of een concept voorbereidt, op schema) | 🧠 AI + 🤝 akkoord | voorstel in de AI-werkvoorraad, nooit boeken of verzenden | `docs/AI-GEPLANDE-TAKEN-FO.md` |
| AI-geheugen (voorkeuren en werkwijze onthouden) | 🧠 AI + 🤝 akkoord | herinnering pas bewaard na bevestiging; nooit bedragen | `docs/AI-GEHEUGEN-FO.md` |
| Gewoonte-suggestie ("Wilt u … ?") | ⚙️ rekenkundig (telwerk op het auditlog) | suggestie, alleen voor handelingen met recht | `docs/AI-GEHEUGEN-FO.md` §3 |

## Aanvulling 17-11-2026: crypto-uitbreiding (CRYPTO-1, `ONTWERP`)

| Functie | Verantwoordelijke | Uitkomst | Ontwerp |
|---|---|---|---|
| Import cryptotransacties van een aanbieder (CSV of uitbreiding) | ⚙️ rekenkundig + 🤝 akkoord | bronrecords in CARF-categorieën; boekt niets; CSV-import gebouwd 18-11-2026 (desktop), uitbreiding `ONTWERP` | `docs/CRYPTO-FO.md` C2 |
| Aansluiting jaaroverzicht aanbieder met eigen transacties | ⚙️ rekenkundig | verschillenlijst per cryptoactivum en categorie; gebouwd 18-11-2026 met handmatig ingevoerde totalen van de aanbieder (inlezen van een jaaroverzicht-bestand `ONTWERP`) | `docs/CRYPTO-FO.md` C3 |
| Koppelvoorstel fiat bij aanbieder ↔ bankmutatie | ⚙️ rekenkundig + 🤝 akkoord | koppelvoorstel | `docs/CRYPTO-FO.md` C4 |
| Posities uit cryptotransacties | ⚙️ rekenkundig + 🤝 akkoord | voorstel van lots | `docs/CRYPTO-FO.md` C5 |
| Box 3-waardering crypto op 1 januari | ⚙️ rekenkundig + 🤝 akkoord | voorstel per post (BELEG-6/7) | `docs/CRYPTO-FO.md` C6 |
| Boekingsvoorstel crypto in de onderneming | ⚙️ rekenkundig + 🤝 akkoord | memoriaalconcept voor aankoop, realisatie op door de gebruiker toegewezen aankopen, ontvangen betaling (CARF506) en afwaardering naar lagere marktwaarde (CRYPTO-8); al het andere *Hulp nodig*; kern, opslag en app gebouwd 20-11-2026, scherm `ONTWERP` | `docs/CRYPTO-FO.md` C7, §13 |
| Kolomkoppeling onbekende export | 🧠 AI + 🤝 akkoord | kolomvoorstel, nooit bedragen | `docs/CRYPTO-FO.md` C9 |

## Aanvulling 20-11-2026: fiscale kennisbank (KENNIS-1 t/m KENNIS-4, `ONTWERP`)

| Functie | Verantwoordelijke | Uitkomst | Ontwerp |
|---|---|---|---|
| Kennisvraag over wet, Belastingdienst, EU of de eigen software beantwoorden met bronnen, door de AI-agents en de assistent (geen eigen pagina; alleen geregistreerde gebruikers, KENNIS-17/18) | 🧠 AI (samenvatting) + ⚙️ zoeken in de index | (`ONTWERP`) antwoord met citaat per bewering, geldigheidsperiode en indexversie, of de melding dat er geen bron is; een bedrag alleen als letterlijk citaat of uit een `data/`-rij via de app (I5); boekt en verstuurt niets | `docs/KENNISBANK-FISCAAL-ONTWERP.md` §5 |
| Kennisbank bijwerken na een gesignaleerde bronwijziging | ⚙️ bronwachter + 🤝 ondertekening door de operator | (`ONTWERP`) nieuwe, ondertekende indexversie | `docs/KENNISBANK-FISCAAL-ONTWERP.md` §5.2 en §5.6 |

## Aanvulling 20-11-2026: prijslijsten en kortingsafspraken (PRIJS-1)

| Functie | Verantwoordelijke | Uitkomst | Ontwerp |
|---|---|---|---|
| Prijsvoorstel voor klant, artikel, aantal en datum | ⚙️ rekenkundig | stukprijs, korting en regelbedrag exclusief btw met herleiding (lijst, regel, staffel, korting); gebouwd 20-11-2026 als opvraagscherm in de desktop; boekt niets en rekent geen btw; aanhaking op offerte- en factuurregel `ONTWERP` | `docs/PRIJSLIJSTEN-FO.md` §3 en §9 |

## Aanvulling 20-11-2026: retouren en garantie (RETOUR-1)

| Functie | Verantwoordelijke | Uitkomst | Ontwerp |
|---|---|---|---|
| Retourbeoordeling en creditvoorstel | ⚙️ rekenkundig + 🤝 akkoord | bewaakt het retourneerbare aantal per factuur- of orderregel (ook over order en factuur samen), leidt de status af uit de beoordeling en levert regelnummers en aantallen voor een creditnotaconcept; rekent geen bedrag en geen btw en boekt niets; migratie 671, opslag, use-cases, Tauri-commando's, contract en de pagina *Retouren en garantie* gebouwd 28-11-2026 (fase 2); testuitkomsten in `VOORTGANG.md` | `docs/RETOUREN-FO.md` |
| Garantie op datum | ⚙️ rekenkundig | laatste garantiedag uit de leverdatum en de door de gebruiker ingestelde termijn per artikel; zonder instelling *Geen garantietermijn ingesteld*, zonder artikel geweigerd; migratie 671, opslag, use-cases, Tauri-commando's, contract en de pagina *Retouren en garantie* gebouwd 28-11-2026 (fase 2); testuitkomsten in `VOORTGANG.md` | `docs/RETOUREN-FO.md` |
| Retouroverzicht per reden en artikel | ⚙️ rekenkundig | telling van regels en aantallen (gevraagd, goedgekeurd, terug in voorraad, afgekeurd); migratie 671, opslag, use-cases, Tauri-commando's, contract en de pagina *Retouren en garantie* gebouwd 28-11-2026 (fase 2); testuitkomsten in `VOORTGANG.md` | `docs/RETOUREN-FO.md` |

## Aanvulling 20-11-2026: verkoopprovisie (PROVISIE-1)

| Functie | Verantwoordelijke | Uitkomst | Ontwerp |
|---|---|---|---|
| Voorstel provisieafrekening per verkoper en periode | ⚙️ rekenkundig + 🤝 akkoord (vaststellen) | per factuurregel de regeling, grondslag, delen met percentage en provisie (HALF_UP per regel), correctieregels na creditnota's, signalen *zonder regeling* en *wacht op betaling*; rekenkern gebouwd 20-11-2026 (fase 1), opslag en scherm `ONTWERP`; boekt en betaalt niets | `docs/VERKOOPPROVISIE-FO.md` §3 |

## Aanvulling 20-11-2026: verhuur van artikelen (VERHUUR-1)

| Functie | Verantwoordelijke | Uitkomst | Ontwerp |
|---|---|---|---|
| Huurprijs van een verhuurperiode | ⚙️ rekenkundig | regels per maand, week, dag en extra dag (exclusief btw, HALF_UP per regel) met het tarief van de eerste huurdag; rekenkern gebouwd 20-11-2026 (fase 1); opslag (migratie 457), use-cases en pagina gebouwd op tak `ccr-f9d346e4-f20-16` (25-11-2026), nog niet in `main` | `docs/VERHUUR-FO.md` §4.3–§4.5 |
| Beschikbaarheid van een verhuurobject | ⚙️ rekenkundig | weigering met de eerste dag van het tekort, en een kalender met vrij, bezet, overbezet en te laat per dag; rekenkern gebouwd 20-11-2026 (fase 1); opslag (migratie 457, met vangnettriggers), use-cases en pagina gebouwd op tak `ccr-f9d346e4-f20-16` (25-11-2026), nog niet in `main` | `docs/VERHUUR-FO.md` §4.2 |
| Regels voor een factuurconcept van een verhuurperiode | ⚙️ rekenkundig + 🤝 akkoord | conceptregels `aantal × prijs` zonder btw-code en omzetrekening (die kiest de gebruiker); gaat door de bestaande conceptroute, boekt en verzendt niets; rekenkern gebouwd 20-11-2026 (fase 1); aangehaakt via de conceptkoppeling (VERHUUR-14) op tak `ccr-f9d346e4-f20-16` (25-11-2026), nog niet in `main` | `docs/VERHUUR-FO.md` §4.8 |

## Aanvulling 20-11-2026: verbruiksfacturatie met meterstanden (VERBRUIK-1)

| Functie | Verantwoordelijke | Uitkomst | Ontwerp |
|---|---|---|---|
| Factuurconcept uit meterstanden | ⚙️ rekenkundig + 🤝 akkoord | de kern (`boekhoud_core::verbruiksfacturatie`) rekent per meter en periode het verbruik uit als verschil van de standen, berekent een ontbrekende grensstand lineair naar dagen (zichtbaar als schatting), splitst op een tariefwijziging en geeft regels voor één factuurconcept met herleiding; geen btw, geen energiebelasting; rekenkern gebouwd 20-11-2026 (fase 1) en migratieontwerp 438 geschreven (niet aangesloten), opslag, use-cases en pagina `ONTWERP` | `docs/VERBRUIKSFACTURATIE-FO.md` (VERBRUIK-1 t/m VERBRUIK-12) |

> **Geen nieuwe generatiefunctie (21-11-2026, F20-17 fase 2, WBSO-1).** De S&O-administratie voor de WBSO is gebouwd
> (migratie 452, opslag, use-cases, pagina *S&O-administratie (WBSO)*). Zij telt vastgelegde uren, kosten en uitgaven op per
> project, persoon, maand en verklaring: een deterministische som (⚙️ rekenkundig), geen model, geen berekening van
> belastingvoordeel en geen indiening (I5, I6, I7). Ontwerp: `docs/WBSO-FO.md`.

> **Geen nieuwe generatiefunctie (21-11-2026, VERPL-1).** De verplichtingenadministratie telt vaste bedragen,
> leidt de openstaande verplichting van inkooporders en contracten af en rekent de vrije ruimte per kostenplaats
> en budgetpost uit (`boekhoud_core::verplichting`); zij genereert geen tekst en boekt niets. Het ontwerp staat in
> `docs/VERPLICHTINGEN-FO.md` en de bouw in `VOORTGANG.md` §4.NIEUW (nummer onbekend).
## Aanvulling 21-11-2026: aanmelden met Firebase en passkeys (FIREBASE-1 t/m FIREBASE-4, `ONTWERP`)

Geen nieuwe generatiefunctie voor de gebruiker. De auth hub maakt per passkey-aanmelding of desktopoverdracht een
Firebase custom token (⚙️, regelgebaseerd, zonder AI); er wordt niets geboekt, verzonden of berekend. Ontwerp:
[`docs/FIREBASE-INLOG-FO.md`](docs/FIREBASE-INLOG-FO.md).

## Aanvulling 25-11-2026: productie, MRP en magazijnbeheer (SCOPE-MRP-1, SCOPE-MAG-1, `ONTWERP`)

Niets hiervan is gebouwd. De catalogusregels 8.5 (*Bestelvoorstel*) en 8.6 (*Voorraadkosten naar product*) hierboven worden door dit ontwerp gedekt.

| Functie | Verantwoordelijke | Uitkomst | Ontwerp |
|---|---|---|---|
| Benodigde hoeveelheid per component bij een orderaantal | ⚙️ rekenkundig | per component `HALF_UP₄(n × aantal ÷ basisaantal × (1 + uitval))`, meerdere niveaus, cyclus geweigerd | `docs/PRODUCTIE-FO.md` §5 |
| Kostprijs van een productieorder | ⚙️ rekenkundig | materiaal (uit de voorraadkern), arbeid, machine en overhead, stukprijs en afrondingsverschil; HALF_UP per regel | `docs/PRODUCTIE-FO.md` §8 |
| Boekingsvoorstel bij het afronden | ⚙️ rekenkundig + 🤝 akkoord | debet voorraad van het gemaakte artikel, credit voorraad van de componenten en toegerekende productiekosten; nooit zonder akkoord; vervaardigingsprijsregel `TE VALIDEREN` | `docs/PRODUCTIE-FO.md` §9 |
| MRP-uitdraai: bestel- en productievoorstellen | ⚙️ rekenkundig + 🤝 akkoord | deterministisch per week en niveau; alleen voorstellen; een inkoop wordt pas een order als de gebruiker opslaat | `docs/PRODUCTIE-FO.md` §10 |
| MRP toelichten | 🧠 AI (nummer is een plaatshouder tot de regisseur nummert) | de knelpunten in gewone taal, zonder een aantal, datum of bedrag te bepalen (I5) | `docs/PRODUCTIE-FO.md` §15 |
| Voorstel van locatie en volgorde bij een picklijst | ⚙️ rekenkundig | deterministisch op voorkeur, pickvolgorde en beschikbaar aantal; geen AI | `docs/MAGAZIJN-FO.md` §6 |
| Telverschil per locatie en per artikel | ⚙️ rekenkundig + 🤝 akkoord | verschil en waarde HALF_UP per regel, via de bestaande voorraadtelling | `docs/MAGAZIJN-FO.md` §9 |
| Melding *Magazijn wijkt af* | ⚙️ rekenkundig | som van de locatiesaldi tegen de voorraad | `docs/MAGAZIJN-FO.md` §8 |

## Aanvulling 25-11-2026: toeslagen per jaar en alimentatie (TOESLAG-JAAR-1, ALIMENTATIE-1)

| # | Functie | Verantwoordelijk | Stand |
|---|---|---|---|
| PART-5a | **Toeslagenindicatie 2025 of 2026** (zorgtoeslag, kindgebonden budget, huurtoeslag, kinderopvangtoeslag) met jaarkeuze | ⚙️ | **Gebouwd** (25-11-2026): `boekhoud_core::toeslagen::P2025`/`P2026`, huurtoeslag 2025 met servicekosten en basishuurformule, kinderopvangtabel 2025; contract `ToeslagenInvoer.jaar` (ontbrekend 2026); scherm *Toeslagen* met radiogroep. Bronnen in `docs/BESLUITEN-FISCAAL.md` (TOESLAG-JAAR-1-FISC). |
| PART-5b | **Partneralimentatie in het toetsingsinkomen** (ontvangen telt mee, betaalde alleen als aftrekpost; ook afkoopsom; kinderalimentatie niet) | ⚙️ | **Gebouwd** (25-11-2026) in de toeslagenrekenhulp; de IB-wizard had de aftrek al (`ib_aftrek::bereken_alimentatie`) en kreeg hulpteksten. Een rekenmodel voor de **hoogte** van alimentatie (alimentatienormen) is `ONTWERP`/open vraag. |
