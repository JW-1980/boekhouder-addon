# FO — OSS, kasstelsel en de ICP-vierkwartalenregel (19-11-2026)

**Status:** gedeeltelijk **GEBOUWD**. De OSS-kern, opslag, migratie 707 (op de tak 676), de drempel, het kwartaaloverzicht,
de correcties, de journaalpost `1200/4190/2102`, de app-use-case `boek_oss_factuur`, het kwartaaloverzicht op
route/scherm en de **CSV-export** zijn gebouwd en getest. De PDF-export, de ECB-koersophaler en de
factuuraanmaak zijn nog **ONTWERP**. De kasberekening is als kern gebouwd (§6); de app-koppeling en de
betalingenopslag ontbreken nog. De besluiten staan
in `docs/BESLUITEN-FISCAAL.md` (SCOPE-OSS-1; OSS-B1 t/m OSS-B4).

## 1. Wat is gebouwd

### 1.1 OSS: de 4190-poort

Besluit RA-01 zegt: zolang de OSS-boekingsstroom niet bestaat, is `4190` zonder btw-code
toegestaan en wordt een btw-code op `4190` geweigerd. Dat is nu in de kern afgedwongen:

- `boekhoud_core::grootboek::OSS_OMZETREKENING = "4190"`;
- `BoekFout::OssRekeningMetBtwCode` met een Nederlandse melding die naar RA-01 verwijst;
- de controle staat in `Grootboek::valideer_met`, dus elke nieuwe boeking en elke herstelde post
  gaat erlangs;
- tests: een code op `4190` wordt geweigerd, dezelfde boeking zonder code is toegestaan.

Dit is de volledige, besloten maatregel. De OSS-stroom zelf (land, tarief, `oss_regel`, de
balansrekening voor te betalen OSS-btw en het kwartaaloverzicht) is **niet** gebouwd; zie §3.

### 1.2 ICP: de vier-kwartalenregel en de splitsing

De Belastingdienstregel is: per kwartaal mag alleen wie in dít kwartaal én in elk van de vier
voorafgaande kalenderkwartalen niet meer dan € 50.000 aan **goederen** heeft geleverd. De kern
berekende alleen het lopende kwartaal. Nu:

- `IcpOpgaaf::goederen()` telt de goederenleveringen exact;
- `btw_concept::icp_frequentie(facturen, tijdvak)` beoordeelt het lopende kwartaal en de vier
  voorafgaande kalenderkwartalen uit dezelfde facturen als de opgaaf;
- `maandplicht` is waar zodra één van die vijf kwartalen boven de bestaande
  `ICP_DREMPEL_GOEDEREN` (€ 50.000) uitkomt;
- `IcpSplitsing` legt vast hoe het kwartaal waarin de drempel wordt overschreden, wordt gesplitst:
  overschrijding in maand 1 geeft drie maandopgaven, in maand 2 één opgaaf over de eerste twee
  maanden plus één over de laatste maand, en in maand 3 één opgaaf over het hele kwartaal waarna
  maandopgaven volgen. `maandbedragen` bevat de goederen per maand van het beoordeelde kwartaal;
- de uitkomst reist mee in `Samengesteld`, de app (`BtwAangifteWeergave.icp.maandplicht`), het
  gedeelde btw-contract, de wasm en de cloud-API;
- tests: precies vijf kwartalen, grens boven/onder (€ 50.000 is niet méér), diensten tellen niet
  mee, maand 1/2/3, en een maand- of jaaraangifte heeft geen kwartaalperiodiciteit.

**Bron (geraadpleegd 19-11-2026):** Belastingdienst, *Tijdvak opgaaf intracommunautaire prestaties
(ICP)*, <https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_naar_andere_eu_landen/opgaaf_icp/tijdvak_opgaaf_icp/tijdvak_opgaaf_icp>.
De pagina noemt letterlijk de drie splitsingen en de terugkeerregel na vier kwartalen. De wettelijke
grondslag staat in art. 37a, derde lid, Wet OB en art. 33b Uitvoeringsbeschikking OB 1968
(€ 50.000).

**Basis van de historie:** de bedragen worden **berekend uit de facturen** (boekdatum, dezelfde
regel als de opgaaf). Het is dus geen opgeslagen of ingediende kwartaalhistorie. Dat is bewust: de
goedgekeurde historie bestaat nog niet. De waarschuwing zegt daarom wat zij is; zij doet geen
uitspraak over de vraag of een eerder kwartaal al is ingediend.

### 1.3 Rubriek 3c: de codes van OPEN-4

Rubriek 3c wordt in `main` al berekend met de codes `EU-INSTALL` en `EU-AFSTAND-ZONDER-OSS` (OPEN-4, met de
grondslag in de Wet OB 1968). De code `3C-EU` die op de tak `agent/ai-autopilot-ronde-2026-11-18` voor
hetzelfde doel werd toegevoegd, is bij de samenvoeging op 20-11-2026 **niet** overgenomen
(`docs/BESLUITEN.md` §275): twee codes voor dezelfde rubriek zouden een dubbele keuze geven.

### 1.4 OSS-tarieven: RA-17-lange-vorm en de kernlezer

De EU-tarieventabel is op 24-11-2026 naar de lange vorm uit RA-17 omgezet:
`land;tariefsoort;tarief;toepassing;regio;geldig_van;geldig_tot;bron;status;opmerking`.
De tabel heeft 88 rijen voor 27 landen. De 28 standaardtariefrijen (Estland heeft twee historische
perioden) zijn `geverifieerd`: de 27 actuele tarieven tegen de EC-tabel, de historische Estse 22
tegen EMTA en de nationale startdatums van NL, FI en EE tegen de nationale bron. `geldig_van` is de
nationale ingangsdatum waar bekend, anders de TEDB-peildatum 2026-10-18. Voor FI-verlaagd, EE 9 en
LT 9 is de datum de oudste gecontroleerde toestand; dat staat ook in de rij. Vóór 18-10-2026 geeft
de lezer voor de EC-rijen geen automatisch voorstel: de gebruiker kiest het tarief dan zelf
(fail-closed). De verlaagde, superverlaagde en parkeertarieven zijn `te-valideren`, behalve de
nationale rijen van NL en FI. Het in RA-17 genoemde Oostenrijkse tarief van 4,9% staat niet in de
EC-tabel van 24-11-2026, maar is wel door de Oostenrijkse BMF bevestigd (Budget report 2027/2028:
4,9% vanaf 1 juli 2026). Het staat als `te-valideren`-rij in de tabel; de producttoepassing is niet
per product gecontroleerd.

`boekhoud_core::eu_btw::EuBtwTarieven` leest de tabel streng. De lezer weigert een verkeerde kop,
een onbekende tariefsoort of status, een ongeldige of omgekeerde geldigheidsperiode, een dubbele
rij, een puntkomma in een veld en overlappende standaardtarieven voor hetzelfde land en dezelfde
regio. `standaardtarief(land, regio, datum)` geeft **alleen** een `geverifieerd` standaardtarief
terug; `voorstel(land, regio, datum)` laat de status zien, zodat de gebruiker bij `te-valideren`
zelf kiest. De regio is verplicht: `nationaal` is het nationale tarief en sluit bijzondere regio's
zoals de Azoren en de Canarische Eilanden uit. Een verlaagd tarief is nooit een standaardtarief en
wordt dus nooit automatisch voorgesteld (C6).

### 1.5 OSS: de CSV-export van het kwartaaloverzicht

De export is op 30-11-2026 gebouwd en gebruikt het bestaande kwartaaloverzicht; er is geen tweede berekening.

- `Praktijk::exporteer_oss_kwartaal` vraagt dezelfde leesrechten en tenant als `Praktijk::oss_kwartaaloverzicht`
  (*BTW — Aangifte opstellen*, lezen) en geeft een `RapportExport` met bestandsnaam en inhoud terug.
- Het bestand is UTF-8 met BOM, `;` als scheidingsteken, CRLF en een decimale komma. De kop is
  `land;landnaam;tariefsoort;tarief;grondslag;btw`; daarna volgt per overzichtsregel één regel en ten slotte
  een `Totaal`-regel met `totaal_grondslag` en `totaal_btw` uit hetzelfde overzicht.
- De bestandsnaam is `oss-kwartaal-<jjjj>-k<n>.csv`. Een leeg kwartaal geeft geen bestand en geen lege CSV:
  de use-case weigert met de Nederlandse melding dat er niets te exporteren is en dat ook dan een melding
  nodig is.
- De desktop schrijft het bestand via de bestaande `kies_en_schrijf`-route (systeemvenster *Opslaan als*);
  het Tauri-commando is `exporteer_oss_kwartaal`. De webpagina gebruikt de bestaande `DataPort`-methode
  `exporteerOssKwartaal` en de bestaande `Knop`/`Melding`-componenten. De cloudpoort weigert de methode,
  net als het kwartaaloverzicht.
- De export schrijft een auditregel `oss_kwartaal`/`geexporteerd` met het kwartaal, het aantal regels en de
  bestandsnaam, in aanvulling op de leescontrole van het overzicht.
- Tests: de CSV-kop, de totaalregel, het escapen van tekst en formules, de inhoud uit het echte overzicht,
  de lege toestand, het leesrecht en de tenant; daarnaast het Tauri-commando en de webknop.

## 2. Wat bewust niet is gebouwd

| Onderdeel | Waarom niet |
|---|---|
| PDF-export en ECB-koersophaler | De **CSV-export** is op 30-11-2026 gebouwd (UTF-8 met BOM, `;`, CRLF, decimale komma, een kop, een regel per land en tarief en een totaalregel; een leeg kwartaal geeft geen bestand maar een Nederlandse melding). PDF vraagt een eigen ontwerp en opmaakbron. De ECB-koersophaler vraagt de bestaande koersbron en de kwartaalvastlegging van de koers; zonder koers blijft het overzicht geweigerd (`KoersOntbreekt`). |
| OSS-drempelteller | De drempel van € 10.000 en de ingangsdatum 1 juli 2021 zijn uit de officiële bron bekend (Belastingdienst, *Ik lever goederen van het ene EU-land naar het andere EU-land*, en de Unieregeling sinds 1 juli 2021). Een teller is zonder de OSS-boekingsstroom echter niet betrouwbaar te vullen: `4190` bevat nu geen land- of tariefgegevens. |
| Kasstelsel in de aangifte | De per-ontvangst-primitief bestaat (`peilmoment::verschuldigdheid`). De officiële pagina bevestigt dat de btw over **daadwerkelijk ontvangen** bedragen gaat en dat bij goederen met meerdere tarieven drie forfaitaire methoden bestaan (Besluit administratieve verplichtingen OB 1968 §5). De overgang factuur↔kas, creditnota's, verlegde diensten, eigen gebruik en de verdeling van een deelbetaling over meerdere tarieven zijn daarmee nog niet besloten; V01 blijft daarom blokkeren. |

## 3. Besluiten die nodig waren om verder te bouwen (beslist 25-11-2026)

De vier punten hieronder zijn beslist op onderzoek: OSS-B1 (rekening), OSS-B2 (drempel), OSS-B3 (kasstelsel-overgang en
creditnota) en OSS-B4 (deelbetaling), in `docs/BESLUITEN-FISCAAL.md`. De oorspronkelijke vragen blijven staan als herkomst.

1. **OSS-rekening:** welk nummer en welke RGS-code krijgt “Te betalen btw eenloketsysteem (OSS)”?
   RA-01 noemt beide `TE VALIDEREN`.
2. **OSS-drempel:** de drempel is € 10.000 per kalenderjaar; de pagina zegt dat na een volledig
   kalenderjaar onder de drempel vanaf 1 januari van het volgende jaar weer Nederlandse btw mag
   worden berekend. De teller wacht op de OSS-boekingsstroom (land en tarief per regel).
3. **Kasstelsel-overgang:** wat gebeurt met een factuur van vóór het kasstelsel die daarna wordt
   betaald, en omgekeerd? En met een creditnota in een kasstelselperiode?
4. **Deelbetaling over meerdere tarieven:** de evenredige verdeling is een technische keuze zonder
   fiscale bron; de bestaande `oninbaar::verdeel` is alleen een precedent. Voor goederen noemt de
   Belastingdienst drie forfaitaire methoden, maar die vragen inkoop-/winkelwaardegegevens die de
   app niet heeft.

## 4. Bewijs

- `cargo test -p boekhoud-core --lib eu_btw` — **21 tests geslaagd**, inclusief alle 27
  standaardtarieven, de historische EE- en FI-perioden, de periodegrenzen, de regiokeuze, de
  weigering van een `te-valideren`-rij en de foutpaden van de lezer.
- `cargo test -p boekhoud-core --test seed_data` — **41 tests geslaagd**, inclusief de CSV-integriteit
  (BOM, kolommen, unieke sleutel) en de statuscontrole.
- `cargo test -p boekhoud-core` — **2000 lib-tests en alle integratietests geslaagd, 0 mislukt**.
- `cargo clippy -p boekhoud-core --lib --tests -- -D warnings` — schoon.
- `cargo fmt --all -- --check` — schoon.
- `cargo check -p boekhoud-app --lib` — geslaagd.

**Bewijs 30-11-2026 (CSV-export; uitgevoerd in de worktree `gategroen-2026-11-28`):**

- `cargo test -j 1 -p boekhoud-app --lib tests_oss -- --test-threads=1` — **14/14 geslaagd** (inclusief de
  CSV-kop, de totaalregel, het escapen, de inhoud uit het overzicht, het lege kwartaal, het leesrecht, de
  tenant en de export-auditregel). Een eerdere run met twee testthreads stopte abnormaal (omgeving); de
  single-threadrun is de bewijzende run.
- `cargo test -j 1 -p boekhoud-desktop --lib tests_commando_slot` — **7/7 geslaagd** (het nieuwe commando
  `exporteer_oss_kwartaal` staat in de geregistreerde lijst en de slotcontrole blijft groen).
- `cargo clippy -j 1 -p boekhoud-app -p boekhoud-desktop --all-targets -- -D warnings` — **schoon**.
- `cargo fmt --all -- --check` — **schoon**.
- `pnpm --filter @boekhouder/contracts typecheck` en `pnpm --filter @boekhouder/web typecheck` — **schoon**.
- `pnpm --filter @boekhouder/web exec vitest run src/paginas/ossKwartaal.test.tsx src/data/tauriPoortOss.test.ts`
  — **2 bestanden, 11 tests geslaagd** (de webknop, de lege melding en de Tauri-poort).

De volledige workspace-poorten en Playwright zijn niet in deze sessie gedraaid; die blijven de regisseurspoort.

## 5. OSS-boekingsstroom (ONTWERP, te bouwen)

### 5.1 Doel en grens

Een verkoop aan een niet-ondernemer in een ander EU-land boven de drempel (of met de vrijwillige keuze, OSS-B2 punt 5) krijgt
het btw-tarief van het land van de klant. De app legt per factuurregel land, tariefsoort en tarief vast, boekt de grondslag op
`4190` en de buitenlandse btw op `2102` (OSS-B1), en maakt per kwartaal een **overzicht** voor de melding. **Indienen doet de
gebruiker zelf** in Mijn Belastingdienst Zakelijk (I7). De rekenkern bepaalt elk bedrag (I5); geen AI in deze stroom.

### 5.2 Gegevens en tariefkeuze

- Per verkoopregel: `land` (ISO 3166-1 alfa-2, alleen EU-lidstaten behalve NL), `regio` (`nationaal` of een bijzondere regio
  uit de tarieventabel), `tariefsoort`, `tarief` (Decimal), `tarief_bron` (`voorstel` of `door_gebruiker`), grondslag en btw.
- Het voorstel komt alleen uit `EuBtwTarieven::standaardtarief` (status `geverifieerd`, C6). Bij `te-valideren`, een verlaagd
  tarief of een datum vóór de peildatum kiest of typt de gebruiker het tarief en bevestigt; het scherm toont *Te valideren — door
  u gekozen*.
- Btw per regel HALF_UP op twee decimalen (I2), of op het factuurtotaal per tarief als de administratie die methode heeft gekozen
  (KV-B4); dezelfde methode als de rest van de administratie.

### 5.3 Boeken

| Moment | Debet | Credit |
|---|---|---|
| Verkoopfactuur OSS | `1200` Debiteuren (factuurtotaal) | `4190` (grondslag), `2102` (OSS-btw) |
| Creditnota OSS | `4190`, `2102` | debiteuren |
| Betaling melding | `2102` | bank |

- `4190` blijft zonder Nederlandse btw-code (RA-01); de bestaande poort `OssRekeningMetBtwCode` blijft gelden.
- Een factuur onder de drempel blijft Nederlandse btw (rubriek 1a/1b) en raakt `2102` niet.
- De drempelteller (OSS-B2) staat op het OSS-scherm en geeft bij overschrijding een melding in het meldingscentrum; de eerste
  levering boven de drempel valt al onder het land van de klant.

### 5.4 Kwartaaloverzicht

- Per kwartaal, per land en per tarief: grondslag en btw in euro. Facturen in vreemde valuta worden omgerekend tegen de
  **ECB-koers van de laatste dag van het kwartaal** (BD-OSS); de koers komt uit de bestaande koersbron en wordt per kwartaal
  vastgelegd. Zonder koers: geen overzicht, melding *Koers ontbreekt*.
- Ook een kwartaal zonder OSS-verkopen geeft een (leeg) overzicht met de tekst dat een melding toch nodig is.
- **Correcties** van eerdere kwartalen staan apart, per oorspronkelijk kwartaal en land; ouder dan drie jaar na de oorspronkelijke
  meldtermijn wordt geweigerd met een Nederlandse melding.
- Export als CSV (gebouwd 30-11-2026) en PDF (**ONTWERP**). De CSV gebruikt de kolommen `land`, `landnaam`,
  `tariefsoort`, `tarief`, `grondslag`, `btw` en een `Totaal`-regel; UTF-8 met BOM, `;`, CRLF en een decimale
  komma. Een kwartaal zonder OSS-verkopen geeft wel het lege overzicht met de tekst dat een melding nodig is,
  maar **geen exportbestand**: de knop meldt eerlijk dat er niets te exporteren is. Knop *Markeren als ingediend*: legt datum, gebruiker en de SHA-256 van het geëxporteerde overzicht vast;
  daarna is het kwartaal alleen lezen. Een latere wijziging in een al gemarkeerd kwartaal wordt een correctieregel in het
  eerstvolgende open kwartaal.
- Termijn in het meldingscentrum: laatste dag van de maand na het kwartaal.

### 5.5 Rechten, audit en bewaren

- Lezen en de CSV-export: rol met leesrecht op *Btw* (in de app *BTW — Aangifte opstellen*). Tarief kiezen en
  markeren: schrijfrecht op *Btw* (`docs/RECHTEN-MATRIX.md`). De export volgt bewust het leesrecht van het
  overzicht (opdracht 30-11-2026); dit wijkt af van de eerdere regel dat ook exporteren schrijfrecht vraagt.
- Elke tariefkeuze, export en markering in het auditlog.
- Bewaartermijn OSS: **tien jaar** vanaf het einde van het jaar van de levering (BD-OSS), langer dan de algemene zeven jaar; de
  archieftriggers en de bewaarcontrole volgen die termijn voor `oss_*`-tabellen.

### 5.6 Foutgevallen

| Situatie | Gedrag |
|---|---|
| Tarief `te-valideren` of ontbreekt | Geen voorstel; de gebruiker kiest en bevestigt |
| Land buiten de EU of NL | Weigering: *OSS geldt alleen voor leveringen naar een ander EU-land* |
| Koers ontbreekt | Geen overzicht; melding met de ontbrekende datum |
| Kwartaal gemarkeerd als ingediend | Alleen lezen; wijzigen via correctie |
| Correctie ouder dan drie jaar | Weigering met de termijn |
| OSS-instelling uit | Scherm toont *OSS staat uit* en de weg naar Instellingen |

### 5.7 Schermen

Stitch: `design/REVIEW.md` (sectie *NIEUW. Intercompany, klantportaal en OSS*). Geaccepteerd met opmerkingen: telefoon
(oss09) en de toestanden in donker (oss10). Het desktopoverzicht is in de tweede ronde (GEMINI_3_8_FLASH, scherm
`df1e70eb3a984d5d9a377485840127f6`) geaccepteerd met opmerkingen.

### 5.8 Gegevensmodel

`docs/f20/migratie-ontwerp/{sqlite,mysql}/NNN_oss.sql`: `oss_regel` (per factuurregel), `oss_kwartaal` (koers, export, markering)
en `oss_correctie`.

> **Blokkade (30-11-2026).** Dit model kan een OSS-factuur nog niet dragen. `factuurregel.btw_code` is
> `NOT NULL` en de gewone factuurpost zet die code op de omzetregel; de grootboekcontrole weigert juist een
> btw-code op `4190`. `oss_regel` verwijst naar `factuurregel` en heeft geen valutacode of koers;
> `oss_kwartaal` heeft alleen `ecb_peildatum`. De bestaande `boek_oss_factuur` boekt daarom een tweede post
> bovenop de gewone factuurpost. Zie `docs/OSS-FACTUUR-ECB-BLOKKADE-2026-11-30.md` voor het bewijs, de
> kleinste veilige migratie en de ECB-aanvulling. Er is niets van dit model gebouwd of gewijzigd.

### 5.9 Tests (te bouwen)

Property: btw per land = HALF_UP(grondslag × tarief) per regel; som van het overzicht = saldo-mutatie `2102` in het kwartaal.
Eenheid: drempel precies € 10.000 (niet overschreden) en € 10.000,01; vorig jaar overschreden; overschrijdende levering;
vrijwillige keuze binnen twee jaar uitzetten (weigering); valuta zonder koers; correctie na drie jaar; markeren maakt alleen lezen.
CSV-export: de kop, de totaalregel, het escapen van `;`, `"` en een formulebegin, de inhoud uit het echte
kwartaaloverzicht, een leeg kwartaal (geen bestand), het leesrecht en de tenant.

## 6. Kasstelsel (ONTWERP, te bouwen)

### 6.1 Overgang en creditnota (OSS-B3)

- Factuur vóór de ingangsdatum, betaald erna: niet opnieuw belast; markering *aangegeven onder het factuurstelsel*.
- Openstaand bij het einde van het kasstelsel: in de eerste aangifte daarna, als aparte post met een blokkerende bevinding tot
  de gebruiker bevestigt.
- Creditnota op een niet-betaalde factuur: geen btw-effect (`MIDDEL`, afgeleid uit art. 26 en art. 29 lid 1 Wet OB, "voldane belasting"; geen bron noemt de creditnota onder het kasstelsel). Alleen voor een creditnota die niet hoger is dan het openstaande bedrag; een hogere creditnota volgt voor het meerdere de terugbetaling hieronder.
- Terugbetaling van een al ontvangen bedrag: vermindering in het tijdvak van **de latere van** de datum van de creditnota (art. 29 lid 2 en 4) en de datum van de terugbetaling (art. 26); zo wordt nooit te vroeg afgetrokken (OSS-B3-V2, `MIDDEL`).
- Inkoop blijft op factuurbasis.
- De blokkerende bevinding bij *kas → factuur* zegt: *Voor de overgang van kasstelsel naar factuurstelsel is geen gepubliceerde regel gevonden. De app neemt de btw over de nog openstaande bedragen op in deze aangifte. Stem een andere verwerking af met uw belastingkantoor.*
- Het scherm waar het kasstelsel wordt aangezet, noemt voor wie het geldt (art. 26 Uitvoeringsbeschikking OB 1968; ten minste 80% aan niet-ondernemers, Besluit administratieve verplichtingen omzetbelasting 2025 §5.1) en dat een ondernemer buiten onderdeel a en b een beschikking van de inspecteur nodig heeft. De app controleert dat niet.

Onderzoek 28-11-2026 (OSS-B3-V2, `docs/BESLUITEN-FISCAAL.md`, sectie *Vervolgonderzoek kasstelsel, productie en magazijn*): een overgangsregel staat in geen van de gelezen officiële bronnen. De twee overgangsregels blijven daarom de behoudende variant (*factuur → kas* `MIDDEL`, *kas → factuur* `LAAG`); alleen de Belastingdienst kan het tijdvak bevestigen. De eerdere aanbeveling om een fiscalist te laten bevestigen is vervallen.

### 6.2 Deelbetaling (OSS-B4)

Instelling S31a: *hoogste tarief eerst* (standaard) of *evenredig* (via `oninbaar::verdeel`); handmatige toerekening per betaling
als de som klopt. Property-test: som van de delen = betaling; btw van een deel ≤ btw van de regel.

### 6.3 V01

V01 blijft blokkeren tot §6.1 en §6.2 gebouwd en getest zijn.
