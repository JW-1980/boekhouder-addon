# Bronnen voor fiscale wijzigingen — onderzoek en advies

**Status:** `GESCHREVEN` (onderzoeksrapport; geen ontwerpbesluit, geen ADR, geen wijziging van `data/`).
**Peildatum:** 2026-10-15 (alle "geraadpleegd"-data zijn deze dag, tenzij anders vermeld).
**Werkwijze:** echte requests uitgevoerd in deze sessie (SRU, repository, SOAP, RSS, CKAN) en primaire teksten
gelezen. Wat niet is gelukt of niet is gelezen staat als `ONBEKEND`. Secundaire bronnen (adviesfirma's,
nieuwssites) zijn als zodanig gemarkeerd en nooit de enige grond voor een wettelijke claim.

Statuslabels volgen CLAUDE.md §2.4: `GEVERIFIEERD` (gecontroleerd tegen een primaire bron in deze sessie) ·
`TE VALIDEREN` · `ONBEKEND`.

---

## 0. Kernconclusies (lees dit eerst)

| Deel | Conclusie |
|---|---|
| **A** | Er is **één** werkende, ongeauthenticeerde, machineleesbare bron met `geldig_van`/`geldig_tot` per wetsversie: de **BWB** (SRU + repository). Hij levert *wettekst*, geen tariefregel, en — waargenomen — de geconsolideerde versie verschijnt **op of kort na** de ingangsdatum (niet ervoor). Vooraf-signalering komt uit **Kamerstukken/Staatsblad via de OEP-SRU** (voorstel 37022 is nu al vindbaar). **TEDB** (EU) heeft een werkende SOAP-service met halfjaarlijkse snapshots vanaf 2016, geen toekomstdata, niet-bindend. De **Belastingdienst** biedt alleen RSS-nieuws en webpagina's; **data.overheid.nl** en **Rijksoverheid open data** bevatten geen btw-tarieven. |
| **B** | Het tarief volgt het moment waarop de btw **verschuldigd wordt** (art. 13 Wet OB), niet één vaste datum: factuurmoment (B2B), verrichtingsmoment (B2C), ontvangstmoment (vooruitbetaling/kasstelsel). **Elke tariefwijziging heeft eigen overgangsrecht** dat hiervan kan afwijken — 2012 koos het verrichtingsmoment, 2019 de normale regels, het voorstel voor 2028 weer het verrichtingsmoment. Eén hardgecodeerde regel is dus fout. |
| **C** | Tijdsafhankelijk zijn o.a. btw-tarieven (Wet OB art. 9), KOR-grens € 20.000 (art. 25a), jaaraangifte-grens € 1.883 (Belastingdienst; wettelijke grond `ONBEKEND`), jaarrekeninggrenzen (BW 2:395a/396/397) en de aangifterubrieken. Bij het controleren vond ik **6 afwijkingen in bestaande repo-data/-documenten** (zie §C.3), alle `REPORTED`, niet aangepast. |
| **D** | Gebruik de BWB-manifesten (hash) als goedkope wijzigingsdetector voor een **vaste lijst wetten**, de OEP-SRU voor wetsvoorstellen/Staatsblad als vroege waarschuwing, TEDB als EU-kruiscontrole, Belastingdienst-RSS als signaal. Een gevonden wijziging wordt **nooit automatisch een tariefregel**: een mens (bij voorkeur RA/btw-adviseur) bevestigt de vertaling van wettekst naar `btw-codes`-rij inclusief overgangsrecht. |

---

## A. Bronnen die software periodiek kan raadplegen

### A.0 Overzicht

| # | Bron | Levert | Formaat | Auth | Ingangsdatum machinaal? | Getest in sessie |
|---|---|---|---|---|---|---|
| A1 | **BWB** — SRU + repository (`zoekservice.overheid.nl`, `repository.officiele-overheidspublicaties.nl`) | Geconsolideerde wettekst per toestand (versie), geldigheids- en zichtperiode, manifest met hash | XML (SRU 1.2, BWB-toestand, manifest) | geen | **Ja** voor *inwerkingtreding*; **Nee** voor *toepasselijkheid* die in vrije tekst staat (zie A1.4) | **Ja** — HTTP 200 |
| A2 | **OEP/KOOP** — SRU 2.0 (`repository.overheid.nl/sru`) | Staatsblad, Staatscourant, Kamerstukken (ook wetsvoorstellen), metadata, links naar XML/HTML/PDF | XML (SRU 2.0) | geen | **Deels**: veld `w.inwerkingtredingsdatum` bestaat in de index, maar was **niet gevuld** in het geteste Staatsblad-record | **Ja** — HTTP 200 |
| A3 | **TEDB** (EU) — SOAP `VatRetrievalService` | Btw-tarieven per lidstaat (standaard/verlaagd/…), per categorie en CN-code, met `situationOn` | SOAP/XML (WSDL+XSD) | geen | **Deels**: halfjaarlijkse snapshotdatums, niet de wettelijke ingangsdatum | **Ja** — HTTP 200 |
| A4 | **Belastingdienst** | Webpagina's, PDF-toelichtingen, **RSS-nieuws** | HTML, PDF, RSS | geen | **Nee** — alleen vrije tekst | **Ja** (RSS) |
| A5a | **data.overheid.nl** (CKAN) | Datasetcatalogus | JSON | geen | n.v.t. | **Ja** — HTTP 200 |
| A5b | **Rijksoverheid.nl** open data/RSS | Nieuws, Belastingplan-pagina, 2 open datasets (geen fiscaal) | HTML, RSS | geen | **Nee** | Pagina gelezen |
| A5c | **EUR-Lex** (btw-richtlijn) | Richtlijntekst | HTML/PDF | geen | n.v.t. | **Geblokkeerd** (bot-challenge, HTTP 202) |

### A1. wetten.overheid.nl / Basiswettenbestand (BWB)

**Wat het is.** Twee ingangen op dezelfde data: de SRU-zoekdienst (metadata per *toestand*) en de repository met
de volledige toestand-XML plus `manifest.xml` en `.WTI` per wet. De pagina `wetten.overheid.nl` zelf is de
mens-interface.

**Gevonden en getest (`GEVERIFIEERD`):**

| Wat | Request (ingekort) | Werkelijk resultaat |
|---|---|---|
| Alle versies van Wet OB 1968 | `https://zoekservice.overheid.nl/sru/Search?version=1.2&operation=searchRetrieve&x-connection=BWB&query=dcterms.identifier==BWBR0002629&maximumRecords=100` | HTTP 200, `application/xml`, **85** toestanden (2002-01-01 t/m **2026-01-01**, die laatste met `geldigheidsperiode_einddatum` 9999-12-31). Per record: `toestand`-URI, `geldigheidsperiode_startdatum/-einddatum`, `zichtperiode_startdatum/-einddatum`, `locatie_toestand` (XML), `locatie_wti`, `locatie_manifest`. |
| Geldende versie op een datum | `…&query=dcterms.identifier==BWBR0002629 AND overheidbwb.geldigheidsdatum==2026-10-15` | 1 record: `…/2026-01-01/0`. |
| Historische datum (vóór 19→21%) | idem met `geldigheidsdatum==2012-09-30` | **2** records (`2012-07-18/0` en `2012-07-18/1`) met dezelfde geldigheidsperiode. |
| Combinatie geldigheid + zicht | `geldigheidsdatum==2012-09-30 AND zichtdatum==2026-10-15` | 1 record: `2012-07-18/1`. |
| Toekomstige datum | `geldigheidsdatum==2027-01-01` | Geeft `2026-01-01/0` terug (open einde). **Er bestaat nu geen toestand ná 2026-01-01.** |
| Datumfilter met `<=`/`>=` op `geldigheidsperiode_startdatum` | — | `diagnostic: Unsupported index`. Alleen de indexen uit `operation=explain` werken (o.a. `identifier`, `modified`, `type`, `titel`, `afkorting`, `geldigheidsdatum`, `zichtdatum`, `bekendmaking`, `dossiernummer`). |
| Toestand-XML | `https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002629/2026-01-01_0/xml/BWBR0002629_2026-01-01_0.xml` | HTTP 200, ~1,2 MB. Artikel 9: *"1 De belasting bedraagt 21 percent. 2 … a. 9 percent … b. nihil …"* |
| Manifest | `…/bwb/BWBR0002629/manifest.xml` | HTTP 200. Bevat `_latestItem`, `gegenereerd` (2026-10-10), per expressie `datum_inwerkingtreding`, `einddatum`, `zichtdatum_start/-eind`, `tijdstip_toegevoegd`, `tijdstip_laatste_wijziging`, en per XML een **`hashcode`** (SHA-512) en `size`. Ook HTTP `ETag`/`Last-Modified`. |
| Mens-URL | `https://wetten.overheid.nl/BWBR0002629/2026-01-01` | HTTP 200 (1,9 MB HTML). `…/2026-10-15` en `…/2027-01-01` gaven **HTTP 404**; de juiste URL-parameter voor "geldig op datum" in de UI is **`ONBEKEND`** (niet nodig: gebruik de SRU). |

**A1.1 Hoe vraag je de geldende versie op een datum op?** Via SRU met `dcterms.identifier==<BWB-id>` en
`overheidbwb.geldigheidsdatum==<ISO-datum>`; kies bij meerdere treffers het record waarvan de
**`zichtperiode`** de huidige dag omvat (combineer met `overheidbwb.zichtdatum==<vandaag>`). Haal daarna de XML via
`locatie_toestand`.

**A1.2 Hoe zie je toekomstige versies?** In de BWB bestaat nu voor Wet OB **geen** toestand na 2026-01-01
(`GEVERIFIEERD`). Een concreet voorbeeld van een in de toekomst startende toestand heb ik **niet** kunnen aantonen
→ het mechanisme voor toekomstige toestanden is `ONBEKEND`. Waargenomen in manifesten van Wet OB en BW Boek 2:
`tijdstip_toegevoegd` valt **op of enkele dagen na** `datum_inwerkingtreding` (Wet OB `2026-01-01_0`: inwerkingtreding
2026-01-01, toegevoegd 2026-01-03; BW 2 `2024-06-22_0`: toegevoegd 2024-06-25). **Gevolg: de BWB is geen
vroege-waarschuwingsbron** (steekproef: 2 wetten, 8 recente versies elk; geen garantie).

**A1.3 Valkuilen (waargenomen):**

1. **Meerdere versies met dezelfde geldigheidsperiode** (`/0`, `/1`): `/1` is een latere, met terugwerkende kracht
   gecorrigeerde weergave (andere `zichtperiode`). Naïef "pak het eerste record" levert een verouderde versie. De
   exacte betekenis van `zichtperiode` is niet in een bron gelezen die ik kon openen → **interpretatie `TE VALIDEREN`**
   (de waarneming zelf is `GEVERIFIEERD`).
2. **`dcterms:modified` in de SRU-metadata is onbetrouwbaar voor wijzigingsdetectie:** voor Wet OB stond 2024-07-13,
   terwijl er in 2025 en 2026 nieuwe toestanden zijn. Gebruik `manifest.xml` (`tijdstip_laatste_wijziging`, `hashcode`).
3. **Een bestaande toestand kan wijzigen zonder nieuwe toestand:** `2026-01-01_0` kreeg `tijdstip_laatste_wijziging`
   2026-04-18. Detecteer dus op **hash**, niet alleen op "nieuwe versie verschenen".
4. **`inwerkingtreding` ≠ `toepassing`.** Voorbeeld BW 2:395a: Stb. 2024, 52, `inwerkingtreding.datum` 2024-03-13, maar de
   vrije tekst `opmerkingen-inhoud` zegt dat het van toepassing is op boekjaren **vanaf 1 januari 2024**. Die tweede datum
   staat alleen als lopende tekst in het XML-veld; machinaal niet te bepalen.
5. **Bedragen staan soms inline als tekst** met datum: *"niet meer dan € 350.000 `<redactie type="extra">per 13 maart 2024:
   € 450.000</redactie>`"* (BW 2:395a lid 1 a/b, toestand 2026-07-01). Een parser moet dit herkennen; het is geen veld.
6. **Overgangsrecht staat in het wijzigingsblad, niet in de geconsolideerde tekst** (bv. Wet OB art. 25a: *"Artikel II
   van Stb. 2023/278 bevat overgangsrecht"*). De BWB geeft dat alleen als verwijzing.

| Eigenschap | Waarde |
|---|---|
| Frequentie van bijwerken | Per toestand op/na ingangsdatum (zie A1.2); de `manifest.xml` van Wet OB was `gegenereerd` 2026-10-10. Officiële service-level: `ONBEKEND`. |
| Betrouwbaarheid | Hoog voor tekst (officiële consolidatie); **niet** het gezag: de gezaghebbende tekst is het Staatsblad. Of een consolidatie-fout kan voorkomen: `ONBEKEND`. |
| Licentie/voorwaarden | Voor *officiële bekendmakingen* geldt Auteurswet art. 11 (geen auteursrecht op wetten/besluiten) — `overheid.nl/help/officiele-bekendmakingen/bestanden-en-hergebruik`. Expliciete licentie voor de **BWB-repository/SRU-metadata**: `ONBEKEND` (niet gelezen). |
| Rate limits | Niet gedocumenteerd in wat ik las → `ONBEKEND`. Test met `maximumRecords=100` was succesvol; hoger niet getest. |
| Documentatie | "Handleiding SRU 2.0" (PDF) is genoemd door overheid.nl; **niet geopend/gelezen** (PDF niet via de tool ophaalbaar). |

Bronnen: zoekservice-requests hierboven (2026-10-15); `https://www.overheid.nl/over-deze-site/informatie-hergebruiken` (2026-10-15).

### A2. officielebekendmakingen.nl / KOOP (Staatsblad, Staatscourant, Kamerstukken)

| Wat | Resultaat (`GEVERIFIEERD`) |
|---|---|
| Endpoint | `https://repository.overheid.nl/sru?version=2.0&operation=searchRetrieve&x-connection=oep&query=…` (de oudere `zoekservice.overheid.nl` met `x-connection=OEP` gaf *"Unsupported parameter value"*). |
| Indexen (via `operation=explain`) | o.a. `dt.title`, `dt.type`, `dt.modified`, `w.publicatienaam`, `w.jaargang`, `w.publicatienummer`, `w.dossiernummer`, `w.inwerkingtredingsdatum`, `w.uitwerkingtredingsdatum`, `w.terugwerkendekrachtdatum`, `w.geldigheidsperiode_startdatum`. |
| Staatsblad opvragen | `w.publicatienaam==Staatsblad AND w.jaargang==2018 AND w.publicatienummer==504` → 1 record, *"Wet van 19 december 2018 … (Belastingplan 2019)"*, met `behandeldDossier` 35026, links naar XML/HTML/PDF. **Het veld `inwerkingtredingsdatum` ontbrak in dit record.** |
| Wetsvoorstel volgen | `w.dossiernummer==37022` → **31** documenten (Belastingplan 2027), type *Kamerstuk*. Dit is dus een werkende vroege-waarschuwingsroute. |
| Zoeken op titel | `w.publicatienaam==Staatsblad AND dt.title any "Belastingplan 2026"` → 432 treffers; `dt.type==Staatsblad` en `w.titel` bestaan **niet** als index (diagnostic *Unsupported index*). Ruis: de zoekterm matcht ook niet-fiscale besluiten. |
| Inwerkingtreding via apart besluit | Gevonden: *"Besluit van 16 februari 2026, houdende vaststelling van het tijdstip van inwerkingtreding van … artikelen van het Belastingplan 2026 …"*. **De ingangsdatum van (delen van) een wet kan dus later bij Koninklijk Besluit worden vastgesteld** — de wet zelf is dan niet genoeg. |
| Permanente links | `https://zoek.officielebekendmakingen.nl/[blad]-[jaargang]-[nummer].html` (bv. `stb-2018-504.html`), PDF/A-1a is de authentieke versie; HTML/XML/ODT zijn service. Parlementaire documenten kunnen incidenteel wijzigen/verdwijnen. |
| Gebruik | Overheid.nl: bulkafname via de API verdient de voorkeur boven scraping. |
| Frequentie/SLA, rate limits | `ONBEKEND`. |

Bronnen: `https://www.overheid.nl/help/officiele-bekendmakingen/bestanden-en-hergebruik`, `https://data.overheid.nl/dataset/officiele-bekendmakingen` (2026-10-15); requests hierboven.

### A3. EU Taxes in Europe Database (TEDB) — btw-tarieven

| Eigenschap | Waarde (`GEVERIFIEERD` tenzij anders vermeld) |
|---|---|
| Status | **Actief.** Homepage "Taxes in Europe Database v5" (`v5.1.0-HF1`, "Funded by Fiscalis"); SOAP-service werkt. |
| Endpoint | `https://ec.europa.eu/taxation_customs/tedb/ws/` (de WSDL noemt `http://…`; `https` werkte). WSDL: `https://ec.europa.eu/taxation_customs/tedb/ws/VatRetrievalService.wsdl` (+ `…/VatRetrievalServiceMessage.xsd`, `…/VatRetrievalServiceType.xsd`). Operatie `retrieveVatRates`, `SOAPAction` `urn:ec.europa.eu:taxud:tedb:services:v1:VatRetrievalService/RetrieveVatRates`. |
| Request | Elementen in de **types-namespace**: `memberStates/isoCode`, `situationOn` **of** `from`+`to`, optioneel `categories`, `cnCodes`, `cpaCodes`. Een eerste poging met verkeerde namespace gaf `TEDB-ERR-2 … XSD validation failed` (HTTP 500). |
| Auth | Geen. |
| Formaat | SOAP/XML. Respons voor NL op één datum ≈ 75 kB (per CN-code/categorie); bereikvraag 2012–2026 gaf 669 rijen. |
| Resultaat NL, `situationOn=2026-10-15` | STANDARD 21,0 · REDUCED 9,0 (25 categorieën) · EXEMPTED 0,0 (1) · `situationOn` in respons: **2026-07-01**. |
| Resultaat NL, `situationOn=2018-12-31` / `2019-01-01` | REDUCED **6,0** (snapshot 2018-07-01) / **9,0** (snapshot 2019-01-01); STANDARD 21,0 in beide. |
| Bereik | Vroegste snapshot in een bereikvraag vanaf 2012: **2016-07-01**; vragen op 2012-09-30 en 2012-10-01 gaven **0 resultaten**. De 19→21%-wijziging van 2012 is dus **niet** uit TEDB te halen. |
| Snapshotdatums | Alle waargenomen `situationOn`-waarden zijn **1 januari of 1 juli**. Of een wijziging midden in een halfjaar met haar exacte ingangsdatum wordt vastgelegd: `ONBEKEND`. |
| Toekomst | `situationOn=2027-01-01` geeft de snapshot van 2026-07-01 terug → **geen toekomstdata zichtbaar**. |
| Betrouwbaarheid/juridische status | TEDB zelf: *"The information in the database is provided by the EU Member States. This information has a non-binding character and cannot produce legal effects."* → **kruiscontrole, geen bron van waarheid**. |
| Licentie | Verwijst naar de algemene Commission *legal notice* — **niet gelezen** → `ONBEKEND`. |
| Frequentie | Halfjaarlijkse snapshots waargenomen; update-latentie `ONBEKEND`. |
| Beperking | De homepage vermeldt zelf beperkingen bij zoeken op CN/CPA-codes: waar codes ontbreken komt alleen het standaardtarief terug. |
| Bruikbaar als | Controle op het **standaard- en verlaagd tarief** (NL) én op de buitenlandse tarieven in `data/belasting/eu-btw-tarieven.csv`. |

Bronnen: `https://ec.europa.eu/taxation_customs/tedb/` en de WSDL/XSD-URL's hierboven (2026-10-15).

### A4. Belastingdienst

| Wat | Resultaat |
|---|---|
| **RSS** "Actueel voor ondernemers" | `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/berichten/nieuws/rss/nieuwsfeed_actueel_zakelijk.xml` → HTTP 200, `application/xml`, **19 items**, nieuwste 2026-10-14. Titels o.a. *"Belastingplan 2027 - op rijksoverheid.nl staan de voorgestelde veranderingen"* (2026-09-15). Frequentie volgens de Belastingdienst: gemiddeld 1× per 2 weken. **Alleen koppen + links, geen gestructureerde tarieven of ingangsdata.** |
| Tarieven en vrijstellingen | Alleen als webpagina's (`…/btw/tarieven_en_vrijstellingen/…`, `…/btw_tarief/btw_tarief`). Geen API/feed met tarieven gevonden. Een gestructureerde "btw-codetabel" zoals `data/README.md` die noemt: **niet aangetroffen** (afwezigheid niet bewezen, G2). |
| Toelichting btw-aangifte | PDF per jaar (`…/toelichting_bij_btw_aangifte_ob0731t62fd.pdf` voor 2026) — **niet gelezen** (tool kan geen PDF ophalen) → `ONBEKEND` wat er letterlijk staat. |
| Open data | Pagina `…/open-data/open_data` bestaat; in mijn zoekresultaat betreft het bezoekcijfers/uitvoeringsstatistiek, **geen tarieven**. |
| Auth / licentie | Geen auth voor RSS. Copyright (gelezen 20-11-2026): de tekst van belastingdienst.nl valt onder CC0, beeld niet. De feed staat in de `robots.txt` onder `Disallow`, terwijl de helppagina RSS haar aanbiedt voor RSS-lezers; voorwaarden voor geautomatiseerd ophalen: `ONBEKEND`. Zie `docs/KENNISBANK-FISCAAL-ONTWERP.md` §3.1 en §4. |

Bronnen: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/standaard_functies/prive/help/rss/rss`; RSS-request (2026-10-15).

### A5. Overige

| Bron | Resultaat |
|---|---|
| **data.overheid.nl** | CKAN-API werkt (`/data/api/3/action/package_search?q=…` → JSON). Zoekopdracht `omzetbelasting` → **1** dataset (CBS-statistiek "Indirecte belastingen en bestedingen"), geen tarieventabel. De dataset "Officiële bekendmakingen" verwijst naar de SRU (A2). |
| **Rijksoverheid.nl open data** | Twee datasets (schoolvakanties, ontwikkelingssamenwerking) + RSS-feeds; **niets fiscaals**. Een geraden API-URL (`opendata.rijksoverheid.nl/v1/…`) gaf 404. |
| **Rijksoverheid Belastingplan-pagina** | `https://www.rijksoverheid.nl/themas/belastingen-uitkeringen-en-toeslagen/belastingplan` — HTML-nieuws (o.a. Prinsjesdag 2026-09-15). Geen machineleesbare maatregelenlijst gevonden. |
| **EUR-Lex** | Eerste request → HTTP 202 met AWS-WAF-challenge (geen inhoud). Richtlijntekst heb ik daarom via `legislation.gov.uk` (Brexit-versie van de richtlijn) gelezen; de actuele geconsolideerde tekst is `TE VALIDEREN` (zie B). Een automatische client voor EUR-Lex moet de bot-bescherming kunnen doorstaan of de Cellar-API gebruiken: `ONBEKEND`. |
| **Overige signalen** | Nederlandse Taxonomie/SBR (Logius) voor aangifteformaten: pagina's bestaan (`sbr-nl.nl`, `logius.nl`), **inhoud niet onderzocht** → zie C. |

---

## B. Welke datum bepaalt het btw-tarief?

### B.1 Hoofdregel

Het toe te passen tarief is het tarief dat geldt op het tijdstip waarop de btw **verschuldigd wordt**. Dat
tijdstip hangt af van de situatie (art. 13 Wet OB). De Nederlandse regering bevestigde dit bij de 6→9%-verhoging:
*"Het moment van verschuldigdheid is zowel voor ondernemers die het kasstelsel als het factuurstelsel toepassen
bepalend voor de vraag welk btw-tarief van toepassing is."*
(Nota naar aanleiding van het verslag Belastingplan 2019, Kamerstuk II 2018/19, 35026, nr. 13,
`https://zoek.officielebekendmakingen.nl/kst-35026-13.html`, geraadpleegd 2026-10-15.)

**Wettelijke grondslag** (`GEVERIFIEERD`; tekst gelezen uit BWB-toestand 2026-01-01):

| Bepaling | Inhoud (letterlijk of nauwgezet samengevat) |
|---|---|
| **Art. 13 lid 1 sub a Wet OB** | Als een factuur moet worden uitgereikt (art. 34b t/m 35): verschuldigd op het tijdstip van **uitreiking van de factuur**, of — indien niet tijdig — het tijdstip waarop zij **uiterlijk had moeten** worden uitgereikt. **Uitzondering:** diensten waarvoor de afnemer de btw verschuldigd is (art. 12 lid 2, verlegging): dan het tijdstip waarop de dienst **wordt verricht**. |
| **Art. 13 lid 1 sub b** | In andere gevallen: het tijdstip waarop de levering of dienst **wordt verricht**. |
| **Art. 13 lid 2** | In afwijking daarvan wordt de belasting (of het desbetreffende deel) **uiterlijk** verschuldigd op het tijdstip waarop de vergoeding **geheel of gedeeltelijk wordt ontvangen**. |
| **Art. 13 lid 4** | Diensten als bedoeld in art. 4 lid 2 (o.a. eigen gebruik): verschuldigd op de **laatste dag van het boekjaar**. |
| **Art. 13 lid 5** | Verlegde diensten die doorlopend > 1 jaar worden verricht zonder afrekeningen/betalingen: geacht voltooid bij afloop van elk **kalenderjaar**. |
| **Art. 13 lid 6** | Doorlopende goederenleveringen naar een andere lidstaat (tabel II, onderdeel a, post 6): geacht voltooid bij afloop van elke **kalendermaand**. |
| **Art. 13 lid 7** | Overige doorlopende leveringen/diensten: geacht **ten minste eenmaal per jaar** voltooid. |
| **Art. 34g** | Factuur uiterlijk op de **15e dag van de maand volgend op die waarin de levering/dienst is verricht**; bij vooruitbetalingen (art. 34c lid 1 d/e) vóór het tijdstip van **opeisbaarheid**. |
| **Art. 34c lid 1** | Factuurplicht voor leveringen/diensten aan andere ondernemers/rechtspersonen (sub a) en voor vooruitbetalingen daarvan (sub d, e). |
| **Art. 29** | Bij annulering, ontbinding, (gedeeltelijke) niet-betaling of prijsvermindering na de prestatie wordt de maatstaf van heffing verlaagd; recht op teruggaaf. |
| **EU-btw-richtlijn 2006/112/EG, art. 63** | Belastbaar feit/opeisbaarheid op het tijdstip van levering/dienst. |
| **idem, art. 64 lid 1** | Bij opeenvolgende afrekeningen of betalingen: geacht voltooid bij het verstrijken van de periode waarop zij betrekking hebben. |
| **idem, art. 65** | Vooruitbetaling: btw opeisbaar bij **ontvangst** van de betaling, over het ontvangen bedrag. |
| **idem, art. 66** | Lidstaten mogen opeisbaarheid koppelen aan factuuruitreiking/betaling (niet voor verlegde diensten art. 196). |
| **idem, art. 93** | *"The rate applicable to taxable transactions shall be that in force at the time of the chargeable event. However … the rate applicable shall be that in force when VAT becomes chargeable: (a) in the cases referred to in Articles 65 and 66 …"* |

Opmerking bij de richtlijntekst: gelezen via `https://www.legislation.gov.uk/eudr/2006/112/article/{63,64,65,66,93}/data.html`
(EU-recht zoals dat gold t/m 2020) omdat EUR-Lex geblokkeerd was; zoekresultaten uit de geconsolideerde versie 2025
(ndfr/EUR-Lex-PDF) bevestigen de eerste volzin van art. 93 (`GEVERIFIEERD`), de volledige actuele tekst van 63–66 blijft
`TE VALIDEREN`.

### B.2 Tabel per situatie

De kolom "Tijdstip" noemt het moment dat het tarief bepaalt. De kolom "Evidence" geeft de bron; **S** = secundaire bron.

| # | Situatie | Tijdstip dat het tarief bepaalt | Grondslag | Evidence |
|---|---|---|---|---|
| 1 | **B2B/rechtspersoon, factuurplicht, achteraf gefactureerd** | Uitreiking factuur, of de uiterlijke datum (15e dag volgende maand) — **het eerste** | Art. 13 lid 1 a + art. 34g | Wet OB (primair). Voorbeeld S: levering 10-12-2018, factuur 8-1-2019 → **9%**; levering 10-11-2018, factuur 8-1-2019 → **6%** (uiterlijke datum 15-12-2018) — `fiscaalvanmorgen.nl/dossier/welk-moment-is-beslissend-voor-toepassing/` (opgesteld op basis van de Nota n.a.v. verslag; **S**) |
| 2 | **Verlegde dienst (art. 12 lid 2), ook uit het buitenland** | Moment waarop de dienst wordt **verricht** (niet de factuur) | Art. 13 lid 1 a, uitzondering | Wet OB (primair); voorbeeld S: zelfde FV-pagina, voorbeeld 3 |
| 3 | **Levering/dienst aan particulier (geen factuurplicht)** | Moment van **verrichten** (factuurdatum irrelevant) | Art. 13 lid 1 b | Wet OB (primair); voorbeeld S: FV voorbeeld 4 |
| 4 | **Vooruitbetaling door particulier / zonder factuurplicht** | Moment van **ontvangst** van de betaling, voor het ontvangen deel; rest naar de normale regel | Art. 13 lid 2; richtlijn art. 65 + 93 | Kamerstuk 35026 nr. 13: *"Bij vooruitbetalingen is de btw op moment van ontvangst van de betaling verschuldigd."* (primair) |
| 5 | **Vooruitbetaling B2B (factuur vóór opeisbaarheid)** | Moment waarop de factuur is/had moeten zijn uitgereikt | Art. 34c lid 1 d/e + 34g; art. 13 lid 1 a | Kamerstuk 35026 nr. 13: *"Het btw-tarief dat geldt op het tijdstip dat deze factuur wordt uitgereikt of had moeten worden uitgereikt dient dan gehanteerd te worden."* (primair). Let op art. 13 lid 2 (ontvangst) kan eerder zijn. |
| 6 | **Kasstelsel** (btw verschuldigd bij ontvangst) | Moment van ontvangst; **per deelbetaling** het dan geldende tarief | Kamerstuk (kasstelsel) | Kamerstuk 35026 nr. 13: *"…over deelbetalingen die in 2018 worden ontvangen het oude btw-tarief … in 2019 het nieuwe."* **Wettelijke grondslag van het kasstelsel zelf: `ONBEKEND` (niet teruggevonden in de Wet OB-tekst die ik doorzocht).** |
| 7 | **Doorlopende prestatie / abonnement** | Einde van de periode waarover afgerekend wordt; ten minste **eenmaal per jaar** | Art. 13 lid 7; richtlijn art. 64 lid 1 | Wet OB + richtlijn (primair). Uitwerking "achteraf gefactureerd → tarief factuurmoment": FV (**S**). |
| 8 | **Termijnbetalingen (afrekeningen/betalingen)** | Per termijn: einde van de periode waarop de afrekening/betaling ziet; of ontvangstmoment bij vooruitbetaling (rij 4) | Richtlijn art. 64 lid 1; Wet OB art. 13 lid 2, 7 | Primair. Specifiek NL-regime voor termijnen bij **onroerende zaken/werken**: zie overgangsrecht 2012 (B.3), `ONBEKEND` voor de algemene regel. |
| 9 | **Eigen gebruik (art. 4 lid 2)** | Laatste dag van het boekjaar | Art. 13 lid 4 | Wet OB (primair) |
| 10 | **Creditnota / prijsvermindering / retour** | De btw wordt gecorrigeerd op basis van de oorspronkelijke prestatie; het tarief van de oorspronkelijke levering blijft staan | Art. 29 | Wet OB art. 29 (primair, *maatstaf verlaagd*). Dat het **oude** tarief gecrediteerd wordt: alleen FV (**S**) → `TE VALIDEREN`. |

### B.3 Overgangsrecht wijkt per tariefwijziging af (kritiek voor het ontwerp)

| Wijziging | Ingangsdatum | Wat het overgangsrecht bepaalt | Bron (primair) |
|---|---|---|---|
| **19% → 21%** | 1 oktober 2012 | **Verrichtingsmoment wint.** Art. XIX Stb. 2012, 321: belasting die na 30-09-2012 verschuldigd wordt voor prestaties verricht **tot en met 30-09-2012** → oude tarief (lid 1). Was de btw **vóór** 1-10-2012 al verschuldigd voor prestaties **op of na** 1-10-2012 (bv. vooruitbetaling), dan wordt het meerdere **alsnog verschuldigd op 1-10-2012** (lid 2). Aparte regels voor termijnen bij onroerende zaken/werken (lid 3–5). | `https://zoek.officielebekendmakingen.nl/stb-2012-321.html` (art. VIII A: *"19 percent" → "21 percent"* met ingang van 1-10-2012; art. XIX) |
| **6% → 9%** | 1 januari 2019 | **Geen aparte tariefovergangsbepaling aangetroffen** in Stb. 2018, 504 (alleen art. XXV voor sportaccommodaties; zoeken op *overgangs…*/*tijdstip waarop*). De regering verwees naar de **normale regels** → **moment van verschuldigdheid wint** (vooruitbetaling in 2018 = 6%; factuur in 2019 voor 2018-prestatie = 9%). Wel waarschuwing voor "kunstmatige constructies". | Stb. 2018, 504 (`stb-2018-504.html`, art. XXIV D: *"6 percent" → "9 percent"*); Kamerstuk 35026 nr. 13 |
| **9% → 21% (ballonvaarten; sierteelt)** — *voorstel, geen wet* | 1 januari 2028 (volgens voorstel) | **Verrichtingsmoment wint voor de dienst ballonvaart:** art. LXI lid 1: berekend *"in afwijking van artikel 13, tweede lid"* naar het tarief op het moment dat de dienst wordt verricht, voor diensten waarvoor de vergoeding geheel of gedeeltelijk vóór die datum is ontvangen en die op/na die datum worden verricht; lid 2: voucher voor enkelvoudig gebruik → tarief van de feitelijke dienstverrichting. Het overgangsrecht noemt **alleen diensten**; voor goederen (sierteelt) gelden dus de normale regels. | Kamerstuk 37022 nr. 2 (voorstel van wet Belastingplan 2027), art. XXII en LXI: `https://zoek.officielebekendmakingen.nl/kst-37022-2.html`. **Status:** wetsvoorstel; de stemming staat volgens een secundaire bron op 12-11-2026 (Van Lanschot Kempen) → niet als geldend gebruiken. De inhoud van `tabel I, onderdeel a, post 48` (sierteelt volgens Grant Thornton, **S**) is door mij **niet** geverifieerd. |

**Consequentie voor de software (voorstel, geen besluit):** leg per transactie vast: *prestatiedatum* (levering/dienst), *factuurdatum*,
*uiterlijke factuurdatum* (art. 34g), *ontvangstdatums per (deel)betaling*, *stelsel* (kas/factuur), *afnemertype*
(ondernemer/particulier/verlegd) en *doorlopend ja/nee*. Bereken daaruit de **verschuldigdheidsdatum** (art. 13) en zoek
het tarief op via `geldig_van`/`geldig_tot`. **Daarnaast** een door een mens bevestigde *overgangsregel* per
tariefwijziging die deze standaardregel kan overrulen (rijen 2012/2019/2028 hierboven laten drie verschillende uitkomsten zien).

---

## C. Welke fiscale waarden zijn tijdsafhankelijk, en waar staat de bron?

### C.1 Waarden en bronnen

| Waarde | Huidige waarde volgens primaire bron (peildatum) | Wettelijke grondslag / primaire bron | Machinaal bepaalbaar? | In de repo |
|---|---|---|---|---|
| **Btw-tarieven NL** | 21% (algemeen); 9% (lid 2 a, tabel I); nihil (lid 2 b, tabel II). `GEVERIFIEERD` tegen BWB-toestand 2026-01-01 (art. 9) en TEDB (snapshot 2026-07-01). | **Art. 9 Wet OB 1968** (BWBR0002629). Huidige tekst *ingevoerd* via Stb. 2018, 504, inwerkingtreding **2019-01-01** (metadata in de XML). Welke prestaties onder 9% vallen: **tabel I** bij de wet + Besluit omzetbelasting (`https://wetten.overheid.nl/BWBR0052086/`, genoemd door de Belastingdienst). | Tarief: ja (zinsdeel *"21 percent"* in art. 9). Reikwijdte (tabel I): alleen als tekst. | `data/btw/btw-codes-2026.csv` |
| **KOR-omzetgrens** | **€ 20.000** jaaromzet in Nederland (art. 25a lid 1); EU-ondernemer niet in NL gevestigd: € 100.000 jaaromzet in de Unie (lid 2). `GEVERIFIEERD`. Belastingdienst: grens geldt voor het jaar van aanmelding én het jaar ervoor. | **Art. 25a Wet OB**; artikel in deze vorm *nieuw* per **2025-01-01** (Stb. 2023, 278; Art. II daarvan bevat overgangsrecht). Definitie "jaaromzet": art. 25. | Bedrag: ja. Meetellende omzet (art. 25): tekst. | geen rij met de grens; KOR-codes in `btw-codes-2026.csv` |
| **Aanmelding KOR** | Vrijstelling geldt vanaf het eerstvolgende belastingtijdvak dat **minimaal vier weken na ontvangst** van de melding aanvangt (art. 25a lid 5). `GEVERIFIEERD`. | Art. 25a lid 5 | tekst | FD noemt "deadline 31 december" — zie F5 |
| **Jaaraangifte btw** | Voorwaarden volgens Belastingdienst: < **€ 1.883** btw per jaar **én** geen vergunning art. 23 **én** natuurlijk persoon/samenwerkingsverband van uitsluitend natuurlijke personen **én** < € 10.000 per jaar aan elk van: ICL, IC-diensten, IC-verwervingen, afgenomen IC-diensten. | **Wettelijke grond: `ONBEKEND`** (de Belastingdienst-pagina noemt geen artikel). Bron: `https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/wijziging-aangiftetijdvak-btw` (2026-10-15). | tekst | `FUNCTIONEEL-DESIGN.md` §3.2 en `ai/prompts/95-…` noemen alleen € 1.883 — zie F6 |
| **Jaarrekening: micro** (art. 2:395a BW) | 2 van 3 op twee opeenvolgende balansdata: activa ≤ **€ 450.000** (was € 350.000), netto-omzet ≤ **€ 900.000** (was € 700.000), < **10** werknemers. Toestand **2026-07-01**. `GEVERIFIEERD`. | BW Boek 2, **art. 395a**; Stb. 2024, 52, inwerkingtreding 2024-03-13, van toepassing op boekjaren ≥ **2024-01-01** (kan eerder vanaf 2023-01-01). | Bedragen als inline tekst (A1.3 #5); toepassingsdatum alleen in lopende tekst (A1.3 #4). | `data/sjablonen/jaarrekening-bijschriften.md` §1 — zie F2 |
| **Jaarrekening: klein** (art. 2:396) | activa ≤ **€ 7.500.000**, netto-omzet ≤ **€ 15.000.000**, < **50** werknemers. `GEVERIFIEERD` (toestand 2026-07-01). | BW 2:396 lid 1 | idem | idem |
| **Jaarrekening: middelgroot** (art. 2:397) | activa ≤ **€ 25.000.000**, netto-omzet ≤ **€ 50.000.000**, < **250** werknemers. `GEVERIFIEERD` (toestand 2026-07-01). | BW 2:397 lid 1 | idem | idem |
| **Wijzigingsroute grensbedragen** | Art. 2:398 lid 4: bedragen worden bij **AMvB** verlaagd (indien EU-recht verplicht) en **kunnen worden verhoogd** voor zover geoorloofd. `GEVERIFIEERD`. | BW 2:398 lid 4 | — | **Dus óók AMvB's monitoren**, niet alleen de BW-tekst. De AMvB zelf heb ik niet geïdentificeerd → `ONBEKEND`. |
| **Rubrieken btw-aangifte** | Zie C.2 — bron en structuur zijn **niet volledig** vastgesteld. | Belastingdienst "Toelichting bij de btw-aangifte 2026" (PDF, **niet gelezen**); Nederlandse Taxonomie/Digipoort (Logius). | Digipoort/NT: waarschijnlijk (taxonomie), **niet onderzocht** → `ONBEKEND`. | `data/belasting/btw-aangifte-rubrieken.csv` — zie F3 |
| **EU-btw-tarieven** | EC-RATES (24-11-2026): standaardtarieven van alle 27 lidstaten; verlaagde tarieven uit dezelfde tabel, alleen NL en FI nationaal gecontroleerd. | Europese Commissie, *VAT rules and rates*; nationale wetgeving per lidstaat. | ja (EC-pagina) | `data/belasting/eu-btw-tarieven.csv` in de RA-17-lange vorm — zie F4 |
| **Drempel IC-verwervingen / afstandsverkopen** | € 10.000 genoemd in art. 1a Wet OB (zoekresultaat, zelfde artikel niet volledig gelezen) en voor EU-afstandsverkopen door Moore DRV (**S**). | **`TE VALIDEREN`** | — | — |
| **Vpb/IB-tarieven, heffingskortingen** | Niet onderzocht (alleen secundaire vermelding: Vpb 19%/25,8% in 2026, box 2 → 24,5%/31%, 2027 voorstel 29,2% — Van Lanschot Kempen, **S**). | Wet Vpb 1969 / Wet IB 2001 | — | **Buiten dit onderzoek** → `ONBEKEND`. |

### C.2 Rubrieken van de btw-aangifte — wat ik kon vaststellen

Bronnen (geraadpleegd 2026-10-15): Belastingdienst *"Ik moet btw-aangifte doen – hoe vul ik die in?"*
(`…/btw/content/ik-moet-btw-aangifte-doen-hoe-vul-ik-die-in`); Goede Start Belastingdienst
(`goedestartbelastingdienst.nl/wiki/view/7494ecb4-…`, laatst bewerkt 20-03-2026); Knab (**S**); Moore DRV (**S**, 2022).

| Rubriek | Betekenis volgens deze bronnen |
|---|---|
| 1a | Leveringen/diensten belast met **hoog tarief** (21%) |
| 1b | **Laag tarief** (9%) |
| 1c | *(bestaat; inhoud niet vastgesteld)* |
| 1d | **Privégebruik** e.d. (laatste aangifte van het jaar) |
| 1e | Leveringen/diensten belast met **0% of niet bij u belast** (incl. verlegd naar afnemer) |
| 2a | **Verleggingsregeling binnenland** (btw naar u verlegd) |
| 3a / 3b / 3c | Prestaties naar of in het buitenland: 3a niet-EU; 3b binnen EU (ICP); 3c o.a. afstandsverkopen/EU-particulieren (**S**) |
| 4a / 4b | Prestaties **vanuit** het buitenland: 4a invoer-btw (art. 23) en diensten van niet-EU-ondernemers; 4b uit EU-lidstaten |
| 5a | **Verschuldigde btw** (rubrieken 1 t/m 4) |
| 5b | **Voorbelasting** |

**De volledige, gezaghebbende rubriekenlijst per aangiftejaar (en de SBR-/Digipoort-taxonomie-elementen) is `ONBEKEND`** tot
de Belastingdienst-PDF `toelichting_bij_btw_aangifte_ob0731t62fd.pdf` en de Nederlandse Taxonomie zijn gelezen.

### C.3 Bevindingen in bestaande repo-data en -documenten (alle `REPORTED`, niets aangepast)

Format conform CLAUDE.md §8.4. Status **REPORTED** voor alle punten.

| # | Beschrijving | Bewijs | Impact | Ernst | Voorgestelde actie |
|---|---|---|---|---|---|
| F1 | `basisregel` in `btw-codes-2026.csv` verwijst naar **"BW Titel 9 art. 2 / 9 / 12 / 17 …"** voor btw-regels. BW Boek 2 Titel 9 is de **jaarrekening**; de btw-bepalingen staan in de **Wet OB 1968** (art. 9 = tarieven, art. 25a = KOR). "Middelingsbesluit KOR" en "Verordening bouw" / "Besluit bouw" zijn niet als bestaande bron teruggevonden. | CSV regels 2–27; BWB-XML `bwb-ng-variabel-deel="/Boek2/Titeldeel9/Afdeling11/Artikel395a/…"`; Wet OB art. 9 en 25a (BWBR0002629). De exacte artikelnummers in de andere rijen (12, 17, 11 lid 1, …) heb ik **niet** per stuk gecontroleerd. | Onjuiste wettelijke herkomst bij een fiscale waarde (§4.3: fiscale grondslag zonder juiste verwijzing). | MEDIUM | Alle `basisregel`-waarden naar wet + artikel corrigeren en per rij `TE VALIDEREN` markeren tot gecontroleerd. |
| F2 | Tabel in `jaarrekening-bijschriften.md` §1 wijkt af van het BW: micro "≤ € 6,0 mln" (BW: € 450.000/€ 900.000/<10); middelgroot "≤ € 30 mln / ≤ € 100 mln" (BW 2:397: € 25 mln / € 50 mln / <250). Klein (7,5 mln/15 mln/<50) klopt. De tekst zegt dat de grenzen "uit de RGS/SBR-taxonomie" komen; dat is **niet geverifieerd** (de grensbedragen staan in het BW). | BWB BW Boek 2, toestand 2026-07-01, art. 395a/396/397 | Verkeerd regime bij grensgevallen; de waarschuwing "indicatief" beperkt het risico maar is geen bron. | MEDIUM | Tabel vervangen door BW-waarden met bron + toestandsdatum + toepassing ≥ boekjaar 2024; wijzigingsroute AMvB (2:398 lid 4) vermelden. |
| F3 | `btw-aangifte-rubrieken.csv` komt niet overeen met de rubrieken die de Belastingdienst gebruikt: CSV `1b` = "diensten 21%" (werkelijk 1b = laag tarief 9%), `1c` = "leveringen vanuit het buitenland", `3b = 1c + 1d`; CSV bevat rubrieken `7a`, `7b`, `8a–8d`, `9`, `10` die ik in geen enkele geraadpleegde bron terugvond; echte rubrieken `1e`, `2a`, `4a`, `4b`, `5a`, `5b` ontbreken of zijn anders gedefinieerd. | C.2-bronnen; CSV regels 2–24 | Aangifte (en ICP = 3b-controle, I8/I9) zou op onjuiste rubrieken rusten. | **HIGH** | Rubrieken opnieuw opbouwen uit de Belastingdienst-toelichting 2026 + Digipoort-taxonomie; tot dan het hele bestand `TE VALIDEREN`. |
| F4 | `eu-btw-tarieven.csv`: **EE normaal tarief 22** (opmerking "verhoogd per 1 juli 2025"); TEDB-snapshot 2026-07-01 en `europa.eu/youreurope` geven **24**. FI (25,5) en DE (19) kwamen overeen; de overige 24 lidstaten heb ik **niet** gecontroleerd → `ONBEKEND`. Alle rijen hebben `geldig_van = n.v.t.` en bron "EU-lidstaatbelasting" (strijdig met I3/D6: fiscale data heeft geldigheidsdatum). | TEDB-request (EE/FI/DE, 2026-10-15); `europa.eu/youreurope/business/finance-and-tax/vat/vat-rules-rates/index_nl.htm` (zoekresultaat) | Verkeerd tarief bij buitenlandse btw-controle/OSS. | MEDIUM | Alle 27 landen tegen TEDB controleren; `geldig_van` invullen; herkomst "TEDB, niet-bindend" noemen. |
| F5 | `FUNCTIONEEL-DESIGN.md` §5.6 en `ai/prompts/95-…` noemen voor de KOR een **melddeadline "31 december"**. Art. 25a lid 5 Wet OB zegt: vrijstelling geldt vanaf het eerstvolgende belastingtijdvak dat **minimaal vier weken na ontvangst** van de melding aanvangt. Een deadline van 31 december heb ik in de wettekst niet gevonden; de Belastingdienst-pagina *"Voorwaarden KOR"* heb ik niet volledig gelezen. | BWB Wet OB art. 25a lid 5 (toestand 2026-01-01) | Gebruiker wordt mogelijk verkeerd voorgelicht over aanmeldmoment. | MEDIUM (`TE VALIDEREN`) | Bij de Belastingdienst-bron verifiëren; tekst aanpassen. |
| F6 | Functioneel ontwerp en prompt 95 noemen jaaraangifte alleen bij "< € 1.883". De Belastingdienst noemt **vier** voorwaarden (natuurlijk persoon, geen art. 23-vergunning, < € 10.000 per IC-categorie). Een BV kan dus géén jaaraangifte doen. | Belastingdienst-pagina (2026-10-15) | Foutieve tijdvak-suggestie voor rechtsvormen. | MEDIUM | Voorwaarden aanvullen; wettelijke grond vaststellen (nu `ONBEKEND`). |

Aanvullend, **INFORMATIONAL:** `data/README.md` noemt als bron "de officiële btw-codetabel van de Belastingdienst". In dit
onderzoek is geen machineleesbare btw-codetabel van de Belastingdienst aangetroffen (afwezigheid niet bewezen, G2) — de
beschrijving van de updatecyclus moet daarom niet als bestaand mechanisme gelden.

> **Bijgewerkt 24-11-2026:** F4 is opgelost. `eu-btw-tarieven.csv` heeft de RA-17-lange vorm en
> 88 rijen. De 27 actuele standaardtarieven zijn tegen de officiële EC-tabel gecontroleerd; de
> historische Estse 22 komt uit EMTA en de nationale startdatums van NL, FI en EE uit de nationale
> bron. Alle 28 standaardtariefrijen zijn `geverifieerd`; de verlaagde tarieven blijven
> `te-valideren`, behalve NL en FI. De tabel wordt door
> `boekhoud_core::eu_btw::EuBtwTarieven` gelezen. Zie `docs/OSS-KASSTELSEL-ICP-FO.md` §1.4.

---

## D. Advies

### D.1 Welke bron(nen), met welke frequentie

De frequenties zijn **onderbouwde voorstellen**, niet gemeten service-levels (die zijn `ONBEKEND`). Rationale: wetsvoorstellen
verschijnen jaarlijks op Prinsjesdag (15-09-2026) en worden pas na Tweede/Eerste Kamer en Staatsblad-publicatie wet;
de BWB-consolidatie verschijnt niet vóór de ingangsdatum (A1.2).

| Laag | Bron | Wat te doen | Frequentie (voorstel) | Waarom |
|---|---|---|---|---|
| **1. Vroege waarschuwing** | OEP-SRU, `w.dossiernummer==<dossier Belastingplan>` + Staatsblad-zoekopdrachten op de gevolgde wetten | Nieuwe Kamerstukken/Staatsblad melden; bij Staatsblad-publicatie de wijzigingsartikelen + **overgangsrecht** + **inwerkingtreding** (ook latere KB!) uitlezen | Dagelijks van half september t/m 31 december; daarbuiten wekelijks | Enige bron die vóór de ingangsdatum iets toont (voorbeeld: dossier 37022 nu al vindbaar). |
| **2. Gezaghebbende tekst** | BWB-`manifest.xml` van een **vaste lijst BWB-id's** (Wet OB `BWBR0002629`, BW Boek 2 `BWBR0003045`, Besluit omzetbelasting `BWBR0052086`, later: Uitvoeringsbesluit/-regeling OB — id's `ONBEKEND`, AMvB's bij 2:398 `ONBEKEND`) | `ETag`/`Last-Modified` + `hashcode` per toestand vergelijken; bij verschil toestand-XML ophalen en **artikel-voor-artikel diff** (art. 9, 13, 25a, 34g; BW 2:395a–397) | Dagelijks (1 klein request per wet); bij start van de app en bij elke jaarwisseling/1 juli | Goedkoop; de hash vangt ook wijzigingen in een bestaande toestand op (A1.3 #3). |
| **3. EU-kruiscontrole** | TEDB-SOAP | Tarieven NL en alle lidstaten vergelijken met `eu-btw-tarieven.csv`/`btw-codes`; afwijking = melding | Maandelijks, plus direct na 1 januari en 1 juli | Halfjaarlijkse snapshots; **niet-bindend**; nooit zelfstandig bron van een tarief. |
| **4. Signaal** | Belastingdienst-RSS "Actueel voor ondernemers"; Rijksoverheid Belastingplan-pagina | Alleen tonen als nieuwsbericht in het meldingscentrum; **nooit** parsen naar waarden | Dagelijks | Geen gestructureerde data. |
| **5. Handmatige validatie** | Belastingdienst-pagina's/PDF's (rubrieken, jaaraangifte-grens), Digipoort-taxonomie | Mens (RA/btw-adviseur) beoordeelt jaarlijks vóór 1 januari | Jaarlijks + ad hoc | Voor waarden zonder machinebron (€ 1.883, rubrieken). |

**Alternatieven en waarom (niet) gekozen:**

| Alternatief | Voordeel | Nadeel | Oordeel |
|---|---|---|---|
| Alleen TEDB gebruiken | Eenvoudig, gestructureerd | Niet-bindend, halfjaarlijks, geen toekomst, geen overgangsrecht, geen vrijstellingen/KOR/rubrieken | Afgewezen als hoofdbron; **wel** als kruiscontrole |
| Alleen BWB gebruiken | Gezaghebbend, versies, hash | Pas op/na ingangsdatum zichtbaar; overgangsrecht en toepasselijkheid staan buiten de consolidatie | Onvoldoende; combineren met OEP |
| Alleen Belastingdienst-webpagina's scrapen | Praktijkgericht | Geen API, geen versies, wijzigt zonder bericht, voorwaarden onbekend | Afgewezen (§3.11, fragiel) |
| Commerciële regelgevingsfeed (bv. een fiscale uitgever) | Gestructureerd, onderhouden | Licentie, kosten, afhankelijkheid, **niet onderzocht** | `ONBEKEND` — alleen via aparte ADR beoordelen |
| Handmatig jaarlijks bijwerken, geen monitoring | Geen techniek | Mist ad-hoc wijzigingen (bv. KB met latere ingangsdatum) | Afgewezen als enige mechanisme |

### D.2 Hoe toont de software een gevonden wijziging ter goedkeuring

Voorstel dat aansluit op bestaande beginselen (README-regel 1: "diff tonen i.p.v. stil overschrijven"; §0.6 I3, I6, I7; ADR-0008:
AI suggereert, mens beslist). Dit is een **ontwerpvoorstel**, nog niet in `FUNCTIONEEL-DESIGN.md`/`GENERATIE-CATALOGUS.md`
verwerkt (D10 — bij overname daar vastleggen).

1. **Detectie** → een *wijzigingskandidaat* met: bron + URL + toestand-ID/hash, **gedetecteerd op**, **ingangsdatum volgens bron**
   (inwerkingtreding), **toepassingsdatum** (vrije tekst, mens vult aan), status (*voorstel* / *vastgesteld in Staatsblad* /
   *in werking*), en een **artikeldiff** (oud ↔ nieuw) uit de BWB-XML.
2. **Meldingscentrum** (`docs/MELDINGSCENTRUM.md`): kandidaat verschijnt als melding met ernst "Actie vereist" voor de rol die tarieven mag beheren
   (rechten: `docs/RECHTEN-MATRIX.md`). Wetsvoorstellen krijgen het label **"Voorstel — nog geen wet"** en wijzigen **nooit** data.
3. **Vertaalscherm** (mens): per kandidaat bevestigt een bevoegde gebruiker **(a)** de nieuwe `btw-codes`-rij (`geldig_van`,
   tarief, `basisregel` = wet + artikel + Stb-verwijzing), **(b)** de **overgangsregel** (verrichtingsmoment / verschuldigdheidsmoment /
   specifiek — B.3), **(c)** de rubriekkoppeling. Een tariefwijziging is een **nieuwe rij met nieuwe `geldig_van`**, nooit een
   overschrijving (I3, D6, README-regel 2).
4. **Herkomstlabel** op elke nieuwe/gewijzigde rij: bron-URL, hash, "bevestigd door <naam> op <datum>" (README-regel 6). Zonder bevestiging
   blijft de rij `TE VALIDEREN` en wordt hij niet gebruikt voor berekening.
5. **Terugblik:** na activering een lijst van reeds geboekte transacties rond de ingangsdatum (verschuldigdheidsdatum binnen ±45 dagen)
   waarvoor de overgangsregel tot een ander tarief leidt; correcties lopen als wijzigingsboeking (I4).
6. **Geen AI-bepaald tarief** (I5): een model mag de wijziging samenvatten en een conceptvertaling voorstellen, maar het getal en de datum komen
   uit de bron en de bevestiging van een mens.

### D.3 Beperkingen (eerlijk benoemd)

| Beperking | Toelichting |
|---|---|
| **Wettekst is geen gestructureerd tarief.** | Alleen *"21 percent"* in art. 9 is machinaal leesbaar; welke prestaties onder 9% vallen staat in tabel I en het Besluit omzetbelasting (tekst). Een mens moet de vertaling naar een `btw-codes`-rij bevestigen. |
| **Overgangsrecht is niet in de consolidatie.** | Het staat in het wijzigingsblad (Stb.) of in een apart KB (voorbeeld Belastingplan 2026); de BWB verwijst er hooguit naar (A1.3 #6). Zonder overgangsrecht is het "per wanneer" per transactie niet vast te stellen (B.3). |
| **Toepassingsdatum ≠ inwerkingtreding.** | BW 2:395a: inwerking 2024-03-13, toepassing boekjaren ≥ 2024-01-01 (A1.3 #4). |
| **Geen vroege waarschuwing uit de BWB.** | Waargenomen consolidatie op of na de ingangsdatum; vroege signalen komen uit OEP. |
| **Voorstel ≠ wet.** | Belastingplan 2027 (dossier 37022) wijzigt de Wet OB per 2028 *volgens het voorstel*; stemming en definitieve tekst kunnen anders uitvallen. |
| **Ingangsdatum kan later bij KB worden vastgesteld.** | Voorbeeld: Besluit 16 feb 2026 voor het Belastingplan 2026. |
| **TEDB is niet-bindend en halfjaarlijks, vanaf 2016.** | Geen historie voor 2012; geen toekomst. |
| **Waarden zonder machinebron.** | € 1.883-grens, jaaraangifte-voorwaarden, rubrieken: alleen webpagina/PDF → handmatige jaarlijkse validatie. |
| **Interpretatie van `zichtperiode`** | Waargenomen gedrag beschreven; officiële definitie niet gelezen. Implementatie moet de selectieregel (`geldigheidsdatum` + `zichtdatum==vandaag`) met een test tegen bekende gevallen (bv. 2012-09-30 → `/1`) vastleggen. |
| **Juridische afhankelijkheid** | Dit rapport is geen belastingadvies; het fiscale review-gate (RA) uit CLAUDE.md §6.1 blijft verplicht vóór een release. |

---

## E. Wat `ONBEKEND` is gebleven

| # | Onbekend | Waarom |
|---|---|---|
| 1 | Officiële betekenis van `zichtperiode` en het mechanisme voor **toekomstige** BWB-toestanden | Handleiding SRU 2.0 (PDF) niet leesbaar via de tool; geen concreet voorbeeld gevonden |
| 2 | Licentie/gebruiksvoorwaarden van BWB-repository, TEDB (Commission legal notice) en Belastingdienst-content; rate limits en SLA's van alle bronnen | Niet gelezen of niet gedocumenteerd in wat ik kon openen |
| 3 | Of TEDB midden-in-het-halfjaar-wijzigingen op exacte datum vastlegt | Alleen 1 jan/1 jul-snapshots waargenomen; 2012 niet beschikbaar |
| 4 | Wettelijke grondslag van het **kasstelsel** en van de **jaaraangifte-grens € 1.883** | Niet gevonden in de gelezen wettekst/Belastingdienst-pagina |
| 5 | Volledige, gezaghebbende **rubriekenlijst** van de btw-aangifte 2026 en de Digipoort/SBR-taxonomie-elementen | Belastingdienst-PDF niet leesbaar via de tool; Nederlandse Taxonomie niet onderzocht |
| 6 | Actuele geconsolideerde tekst van richtlijn-art. 63–66 | EUR-Lex geblokkeerd; gelezen via `legislation.gov.uk` (EU-recht t/m 2020) |
| 7 | Of `tabel I, onderdeel a, post 48` sierteelt is, en de definitieve uitkomst/stemming over Belastingplan 2027 | Alleen secundaire bronnen (Grant Thornton 16-09-2026; Van Lanschot Kempen) |
| 8 | De AMvB's op grond van BW 2:398 lid 4 en de BWB-id's van Uitvoeringsbesluit/-regeling OB | Niet opgezocht |
| 9 | Juistheid van `basisregel`-verwijzingen in `btw-codes-2026.csv` buiten de in F1 genoemde | Niet artikel-voor-artikel gecontroleerd |
| 10 | De verlaagde, superverlaagde en parkeertarieven per lidstaat in `eu-btw-tarieven.csv` | De 27 actuele **standaardtarieven** zijn op 24-11-2026 tegen de EC-tabel gecontroleerd; de overige tariefsoorten blijven `te-valideren`, behalve de nationale rijen van NL en FI |
| 11 | Vpb-/IB-tarieven en heffingskortingen | Buiten scope van dit onderzoek |

---

## F. Bronnenlijst (alle geraadpleegd op 2026-10-15)

| Bron | URL |
|---|---|
| BWB SRU (Wet OB 1968) | `https://zoekservice.overheid.nl/sru/Search?version=1.2&operation=searchRetrieve&x-connection=BWB&query=dcterms.identifier==BWBR0002629` |
| BWB SRU explain | `https://zoekservice.overheid.nl/sru/Search?version=1.2&operation=explain&x-connection=BWB` |
| BWB toestand Wet OB 2026-01-01 | `https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002629/2026-01-01_0/xml/BWBR0002629_2026-01-01_0.xml` |
| BWB toestand Wet OB 2012-10-01 | `…/bwb/BWBR0002629/2012-10-01_0/xml/BWBR0002629_2012-10-01_0.xml` (art. 9: 21% + 6%) |
| BWB manifest Wet OB / BW Boek 2 | `…/bwb/BWBR0002629/manifest.xml`, `…/bwb/BWBR0003045/manifest.xml` |
| BWB toestand BW Boek 2 2026-07-01 | `…/bwb/BWBR0003045/2026-07-01_0/xml/BWBR0003045_2026-07-01_0.xml` |
| wetten.overheid.nl | `https://wetten.overheid.nl/BWBR0002629/2026-01-01` |
| OEP SRU 2.0 | `https://repository.overheid.nl/sru?version=2.0&operation=searchRetrieve&x-connection=oep&query=…` |
| Hergebruik / SRU-handleiding (niet gelezen) | `https://www.overheid.nl/over-deze-site/informatie-hergebruiken`, `https://www.overheid.nl/help/officiele-bekendmakingen/bestanden-en-hergebruik`, `https://data.overheid.nl/dataset/officiele-bekendmakingen` |
| Stb. 2012, 321 | `https://zoek.officielebekendmakingen.nl/stb-2012-321.html` |
| Stb. 2018, 504 | `https://zoek.officielebekendmakingen.nl/stb-2018-504.html` |
| Kamerstuk 35026 nr. 13 | `https://zoek.officielebekendmakingen.nl/kst-35026-13.html` |
| Kamerstuk 37022 nr. 2 | `https://zoek.officielebekendmakingen.nl/kst-37022-2.html` |
| TEDB | `https://ec.europa.eu/taxation_customs/tedb/` · `…/tedb/ws/VatRetrievalService.wsdl` · `…/tedb/ws/VatRetrievalServiceType.xsd` |
| Btw-richtlijn art. 63–66, 93 (EU-recht t/m 2020) | `https://www.legislation.gov.uk/eudr/2006/112/article/93/data.html` (idem 63/64/65/66) |
| Belastingdienst RSS | `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/berichten/nieuws/rss/nieuwsfeed_actueel_zakelijk.xml` |
| Belastingdienst jaaraangifte/tijdvak | `https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/wijziging-aangiftetijdvak-btw` |
| Belastingdienst tarieven | `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/btw_berekenen/btw_tarief/btw_tarief` |
| Belastingdienst btw-aangifte invullen | `https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/ik-moet-btw-aangifte-doen-hoe-vul-ik-die-in` |
| Belastingdienst toelichting btw-aangifte 2026 (PDF, niet gelezen) | `https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t62fd.pdf` |
| data.overheid.nl CKAN | `https://data.overheid.nl/data/api/3/action/package_search?q=omzetbelasting` |
| Rijksoverheid open data / Belastingplan | `https://www.rijksoverheid.nl/opendata` · `https://www.rijksoverheid.nl/themas/belastingen-uitkeringen-en-toeslagen/belastingplan` |
| **S** Fiscaal Vanmorgen (6→9%, voorbeelden) | `https://www.fiscaalvanmorgen.nl/dossier/welk-moment-is-beslissend-voor-toepassing/` |
| **S** Grant Thornton (Belastingplan 2027 btw) | `https://www.grantthornton.nl/insights/themas/prinsjesdag/2026/belastingplan-2027-maatregelen-voor-btw-en-accijnzen/` |
| **S** Van Lanschot Kempen (stemdatum 12-11-2026) | `https://www.vanlanschotkempen.com/nl-nl/private-banking/inspiratie/vermogensregie/belastingplan-2027-wijzigingen-box-2-en-box-3` |
| **S** Moore DRV (rubrieken, 2022) | `https://www.moore-drv.nl/de-vijf-rubrieken-van-de-btw-aangifte/` |
| **S** Knab (rubrieken 1a/1b/5b) | `https://bieb.knab.nl/ondernemen/btw-aangifte-invullen-rubrieken` |

---

## G. Implementatie in de kern

**Status:** `GESCHREVEN` + geteste code in `crates/boekhoud-core` (module `peilmoment`). Dit is geen RA-review: het fiscale
review-gate (CLAUDE.md §6.1) blijft nodig.

**Wat gebouwd is.**

| Onderdeel | Inhoud |
|---|---|
| `peilmoment::verschuldigdheid` | Datum van verschuldigdheid **per deelbedrag** volgens art. 13 Wet OB: factuurplicht → het eerste van factuurdatum en uiterlijke factuurdatum (art. 34g: 15e van de volgende maand); verlegde dienst en geen factuurplicht → verrichtingsmoment; lid 2 → uiterlijk bij ontvangst, voor het ontvangen deel; lid 4 → einde boekjaar (of kalenderjaar bij een boekjaar langer dan een jaar); doorlopende prestatie → einde van de afgerekende periode (max. een jaar); kasstelsel → per deelbetaling de ontvangstdag, het onbetaalde deel is nog niet verschuldigd. Bedragen zijn `Decimal`, maatstaf exclusief btw. |
| `peilmoment::Peilregel` per tariefversie | `Verschuldigdheid` (normale regels, 2019), `Verrichting` (model Stb. 2012, 321 art. XIX lid 1–2) en `VerrichtingBijVooruitontvangst` (model wetsvoorstel 37022 art. LXI lid 1), elk met reikwijdte *alle prestaties* of *alleen diensten*. `TariefVoorstel`, `Beoordeling`, `AuditRegel` en `BtwCode` dragen de regel; `met_tariefwijziging` vraagt hem verplicht. |
| `peilmoment::tarieven` | Tarief per deelbedrag: de peilregel van de versie waarvan de ingangsdatum tussen verrichting en verschuldigdheid valt beslist; zonder zo'n versie geldt het tarief op de verschuldigdheidsdatum. Bij 2012-lid 2 wordt de dag waarop het meerdere verschuldigd wordt (de ingangsdatum) gemeld, niet geboekt. |

Bij het bouwen in deze sessie gelezen (wetten.overheid.nl, Wet OB geldig vanaf 2026-01-01): art. 13 lid 1–7, art. 26 en art. 34g;
en Stb. 2012, 321 art. XIX. Daaruit volgen twee preciseringen ten opzichte van onderdeel B:

1. **Art. 13 lid 2 geldt ook voor verlegde diensten** ("in afwijking in zover van het eerste lid", dus ook van de uitzondering in sub a).
2. **Het overgangsrecht van 2012 en dat van het voorstel 2028 zijn niet gelijk.** 2012 laat het verrichtingsmoment in beide
   richtingen winnen, maar lid 2 regelt alleen "hetgeen meer verschuldigd zou zijn" (verhoging). Het voorstel 2028 wijkt alleen af
   van art. 13 lid 2, voor diensten waarvan de vergoeding vóór de ingangsdatum is ontvangen; een dienst verricht vóór en
   gefactureerd na de ingangsdatum valt onder de normale regels. Daarom zijn het twee aparte varianten.
3. **Kasstelsel:** art. 26 Wet OB bevat een delegatiegrondslag (ministeriële regeling, "verschuldigd op het tijdstip waarop de
   vergoeding wordt voldaan"). De regeling zelf is niet gelezen → de grondslag blijft `TE VALIDEREN`.

**Expliciet geweigerd** (`PeilFout::NietOndersteund`, met status in de melding):

| Situatie | Status | Reden |
|---|---|---|
| Creditnota / prijsvermindering / retour | `TE VALIDEREN` | Oud tarief alleen secundair onderbouwd (B.2 rij 10) |
| Termijnen onroerende zaak/werk | `ONBEKEND` | Algemene regel niet vastgesteld (B.2 rij 8; 2012 lid 3–5 niet gemodelleerd) |
| Intracommunautaire levering/overbrenging | `ONBEKEND` | Art. 13 lid 3 en 6 niet gemodelleerd |
| Kasstelsel + verlegde dienst; kasstelsel + eigen gebruik | `ONBEKEND` | Geen bron voor de combinatie |
| Eigen gebruik met factuurplicht of verlegging | `ONBEKEND` | Lid 4 wijkt alleen af van lid 1 sub b |
| Eigen gebruik in een lang boekjaar waarvan het kalenderjaar na het boekjaar eindigt | `TE VALIDEREN` | Toepassing lid 4 derde volzin onduidelijk |
| Vooruitbetaling met factuurplicht, opeisbaar op/vóór factuur en ontvangst | `ONBEKEND` | "Vóór het tijdstip van opeisbaarheid" (art. 34g) is op dagniveau niet eenduidig; zonder opeisbaarheidsdatum: invoerfout |
| Meer dan één tariefwijziging met afwijkend overgangsrecht tussen verrichting en verschuldigdheid | `ONBEKEND` | Samenloop niet geregeld |
| Afwijkend overgangsrecht bij eigen gebruik | `ONBEKEND` | Verrichtingsmoment van eigen gebruik niet vastgesteld |
| `VerrichtingBijVooruitontvangst` + kasstelsel | `TE VALIDEREN` | Of het voorstel ook het kasstelsel raakt is onbekend |
| `Verrichting` bij een **verlaging** terwijl de btw vóór de ingangsdatum verschuldigd was; overgang met vrijstelling | `ONBEKEND` | 2012 lid 2 regelt alleen het meerdere |

**Aannames (gemeld, niet stilzwijgend).** (1) Rijen uit `data/btw/btw-codes-2026.csv` krijgen bij het inlezen `Verschuldigdheid`,
omdat de CSV geen kolom voor overgangsrecht heeft; dat geldt alleen voor bestaande rijen. Een historische rij met ander
overgangsrecht (bv. 2012) zou zo verkeerd worden ingelezen; een kolom toevoegen is een databeslissing (`data/README.md`).
(2) Eén factuur per transactie voor de hele vergoeding. (3) Het deelbedrag van een ontvangst is opgegeven als maatstaf; de omrekening
van een bruto betaling naar maatstaf gebeurt niet in deze module. (4) Een tariefwijziging die in de data als **nieuwe code** staat
(i.p.v. een nieuwe versie van dezelfde code) valt buiten dit mechanisme. Vouchers (voorstel 2028 lid 2) en platformleveringen
(art. 13a) zijn niet gemodelleerd.

> **Noot 2026-10-16 — aanname (1) vervalt (bevinding F10, operatorbesluit 16-10-2026).** `data/btw/btw-codes-2026.csv` heeft nu
> een verplichte kolom `peilregel`. Toegestane waarden (dezelfde teksten als de opslaglaag, samengevoegd tot `regel` of
> `regel:reikwijdte`): `verschuldigdheid`, `verrichting:alle_prestaties`, `verrichting:alleen_diensten`,
> `verrichting_bij_vooruitontvangst:alle_prestaties` en `verrichting_bij_vooruitontvangst:alleen_diensten`
> (`boekhoud_core::btw::PEILREGEL_WAARDEN`). `BtwCodeTabel::uit_csv` leest de waarde per rij; elke andere waarde is een
> `OngeldigeWaarde` in kolom `peilregel`, en een bestand **zonder** de kolom wordt geweigerd met "De kolom 'peilregel' ontbreekt in de
> BTW-codetabel." Een ontbrekende kolom wordt dus niet meer met de normale regels aangevuld: dat zou precies de stille aanname
> herintroduceren die deze noot opheft. Alle huidige rijen zijn de eerste versie van hun code (`geldig_van` 2026-01-01, geen voorganger
> in de tabel) en staan op `verschuldigdheid`; hun peilregel heeft pas effect bij een volgende versie. De tekst van aanname (1) hierboven
> blijft als geschiedenis staan.

*Dit rapport wijzigt geen enkel ander bestand. `VOORTGANG.md` is bewust niet bijgewerkt (opdracht: alleen dit rapport); bij overname van
bevindingen F1–F6 en van het ontwerpvoorstel D.2 volgen D3/D10 uit CLAUDE.md.*

---

## H. Implementatie: de bronwachter

**Status:** `GESCHREVEN` + geteste code in `crates/boekhoud-bronwacht` (peildatum 2026-10-15). Dit is geen RA-review en geen
scheduler: de crate levert `Bronwachter::voer_uit(nu)`; wie dat periodiek aanroept en de signalen in het meldingscentrum zet,
is nog niet gebouwd (`ONTWERP`).

**Wat gebouwd is.** De vaste lijst uit A en D.1, elke bron beleefd en sequentieel bevraagd (beschrijvende `User-Agent`,
time-outs, pauze tussen verzoeken, `Retry-After` en foutpauze bewaard in de toestand, antwoordgrootte begrensd):

| Bron | Endpoint en detectie | Interval (instelbaar) |
|---|---|---|
| BWB, `BWBR0002629` (Wet OB), `BWBR0003045` (BW 2), `BWBR0052086` (Besluit omzetbelasting) | `…/bwb/<id>/manifest.xml`: `hashcode` per toestand vergeleken met de vorige waarneming (nieuw, gewijzigd, verdwenen); alleen bij een verschil de versielijst uit `zoekservice.overheid.nl/sru/Search` (`dcterms.identifier==<id>`, gepagineerd). `dcterms:modified` wordt niet gelezen (A1.3 #2). | dagelijks |
| OEP | `repository.overheid.nl/sru` (SRU 2.0), drie queries: `w.dossiernummer==37022`; Staatsblad + `dt.title adj "Belastingplan"`; Staatsblad + `dt.title adj "wet op de omzetbelasting 1968"`. Nieuw = publicatie-id nog niet gezien. | dagelijks 15-09 t/m 31-12, anders wekelijks |
| Belastingdienst-RSS | feed uit A4; nieuw = link/guid nog niet gezien; altijd `Zekerheid::Ongeverifieerd`, nooit een waarde of datum uit de tekst | dagelijks |
| TEDB (optioneel, standaard uit) | SOAP `retrieveVatRates` volgens `VatRetrievalServiceType.xsd`; afwijking van de **door de aanroeper opgegeven** verwachting, `Zekerheid::NietBindend`, zonder ingangsdatum | maandelijks, dagelijks de eerste 7 dagen na 1-1 en 1-7 |

**Gemeten in deze sessie (echte bronnen, aantallen):** Wet OB 85 toestanden (gelijk aan A1), BW Boek 2 103, Besluit omzetbelasting 1
(manifest leesbaar); OEP: dossier 37022 = 31 publicaties (gelijk aan A2), Staatsblad-Belastingplan 89, Staatsblad-Wet OB 54; RSS 19 items
(gelijk aan A4); TEDB NL standaard 21 % en verlaagd 9 %, peildatum 2026-07-01 (gelijk aan A3). De BWB-repository en de feed antwoorden
`304` op `If-Modified-Since`, `If-None-Match` en beide samen; de wachter stuurt beide validators.

**Aanvullingen op het onderzoek.** (1) De OEP-query met `dt.title any` uit A2 is te ruim (matcht elk woord); `adj` (frase) geeft
`"Belastingplan 2026"` 2 treffers. (2) `dt.modified>=<datum>` werkt als filter in de OEP-SRU (6 van 31 voor dossier 37022 vanaf 2026-10-01);
de wachter gebruikt het niet en ontdubbelt op publicatie-id. (3) Het record-element `inwerkingtredingsdatum` bestaat (gezien in een
verdragsrecord met waarde `2026-01-01`) en ontbreekt in Stb. 2018, 504; de wachter vult de ingangsdatum alleen als het element een datum
bevat.

**Hoe een signaal een voorstel wordt.** De wachter maakt nooit een goedgekeurde wijziging. `VoorstelConcept::uit_signaal` vult alleen
`Bron` en een machinaal bekende ingangsdatum; `code`, `nieuw_tarief` en `peilregel` blijven leeg. `naar_voorstel` levert pas een
`TariefVoorstel` als alle velden gevuld zijn (anders `ConceptFout::Onvolledig` met de namen). Daarna volgen nog `beoordeel` en `keur_goed`
met een mens (ADR-0010 §6, D.2). De ingangsdatum uit de BWB is die van de consolidatie, niet de toepassingsdatum (A1.3 #4).

**Toestand en foutgedrag.** Een JSON-bestand, atomair geschreven (tijdelijk bestand + hernoemen); een beschadigd bestand stopt de ronde
(geen stille reset). De eerste waarneming van een bron legt alleen een basislijn vast (`Rapport::basislijn`): wat vóór die tijd al
bestond wordt niet als nieuw gemeld. Een mislukte bron (404, 5xx, 429, time-out, misvormd antwoord, SRU-diagnose) laat de toestand van
die bron staan, zet een wachttijd en verbergt de andere bronnen niet. Faalt het bewaren, dan staan de signalen wel in het rapport maar
kunnen ze bij de volgende ronde opnieuw verschijnen.

**Tests (uitgevoerd 2026-10-15):** 89 geslaagd (24 unit, 65 integratie met wiremock en tijdelijke mappen), 6 `#[ignore]`-livetests tegen de
echte bronnen geslaagd. Mutatietest: het negeren van hashverschillen, het niet wegschrijven van de toestand, niet-atomair schrijven, een
concept dat de `peilregel` niet controleert, het uitzetten van de basislijn en het negeren van `Retry-After` laten elk tests falen.

**Nog `ONBEKEND` of open.** Rate limits en SLA's van alle bronnen (geen limiet geraakt bij deze metingen; E punt 2 blijft staan);
de betekenis van `zichtperiode` en het mechanisme voor toekomstige BWB-toestanden (E punt 1; de wachter meldt alleen wat het manifest toont);
de BWB-id's van het Uitvoeringsbesluit/de Uitvoeringsregeling OB en de AMvB's bij BW 2:398 lid 4 (E punt 8; daarom niet gevolgd);
de dossiernummers van volgende Belastingplannen (de Staatsblad-query op titel dekt dat deels); gelijktijdig gebruik van één toestandsbestand
door twee processen (niet ondersteund); de gebruiksvoorwaarden van de bronnen (E punt 2); de koppeling met het meldingscentrum en de
planner.

---

## I. Vervolg 2026-10-16: data gecorrigeerd waar een primaire bron het bewijst

Operatorbesluit 16-10-2026: alleen corrigeren wat een primaire bron bewijst; de rest blijft staan en wordt `te-valideren`
gemarkeerd voor een registeraccountant. De beslispunten staan in [`docs/RA-REVIEWLIJST.md`](RA-REVIEWLIJST.md). De bevindingen in C.3
blijven als geschiedenis staan; deze noot vult ze aan.

| # | Uitkomst | Primaire bron (gelezen 2026-10-16) |
|---|---|---|
| F1 | **Deels gecorrigeerd.** `basisregel` verwijst nu naar de Wet OB 1968 waar het artikel uit de wettekst volgt (art. 9 lid 1 en lid 2, tabel I en II, art. 11 lid 1 onderdelen, art. 12 lid 5, art. 15 lid 1, art. 25a lid 1). Waar geen artikel vaststaat staat `TE VALIDEREN (was: ...)`. Nieuw gevonden: art. 12 heeft geen zesde lid, art. 11 lid 1 kent geen vrijstelling voor notariële diensten of voor "sociale woningbouw" als zodanig. | BWB-toestand Wet OB 2026-01-01 (`BWBR0002629_2026-01-01_0.xml`) |
| F2 | **Gecorrigeerd** in `data/sjablonen/jaarrekening-bijschriften.md` §1. | BWB-toestand BW Boek 2 2026-07-01, art. 395a, 396, 397, 398 |
| F3 | **Gecorrigeerd.** `btw-aangifte-rubrieken.csv` opnieuw opgebouwd (13 rubrieken 1a–5b, aangiftejaar 2026). `rubriek_btw_aangifte` in `btw-codes-2026.csv` aangepast waar eenduidig (21% → 1a, 9% → 1b, uitvoer → 3a, ICP → 3b, overig 0% → 1e, vrijgesteld → `-`). Controlepunten P11, P12, P18 en P19 verwezen naar niet-bestaande rubrieken (5/7a, 9) of naar 3a voor vrijgestelde omzet; aangepast. De Nederlandse Taxonomie (Digipoort-elementen) is **niet** geraadpleegd. | Belastingdienst, *Toelichting bij de btw-aangifte 2026* (OB 073-1T63FD, oktober 2026), `download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf`; webpagina *Ik moet btw-aangifte doen – hoe vul ik die in?* (rubriek 5a) |
| F4 | **Gecorrigeerd voor EE en NL.** EE 22 % geldig 2024-01-01 t/m 2025-06-30, nieuwe rij 24 % vanaf 2025-07-01 (I3: nieuwe rij, geen overschrijving). NL-opmerking "standaardtarief sinds 1 januari 2019" was onjuist: 21 % sinds 2012-10-01, 9 % sinds 2019-01-01. Overige 25 lidstaten niet gecontroleerd (`te-valideren`). | `emta.ee` (Estonian Tax and Customs Board), pagina's *Standard VAT rate* en *Value added tax*; BWB-toestanden Wet OB 2012-10-01 en 2019-01-01 (art. 9, `inwerking` 2012-10-01 resp. 2019-01-01) |
| F5 | **Bewezen, niet gecorrigeerd** (bestanden buiten de opdracht). De Belastingdienst noemt "uiterlijk 4 weken vóór de ingangsdatum", bij kwartaalaangifte 3 december voor 1 januari; geen 31 december. | `belastingdienst.nl/wps/wcm/connect/nl/btw/content/aanmelden-kor`; art. 25a lid 5 Wet OB |
| F6 | **Bewezen, niet gecorrigeerd** (bestanden buiten de opdracht). Vier cumulatieve voorwaarden bevestigd. Wettelijke grondslag blijft `ONBEKEND`. | `belastingdienst.nl/wps/wcm/connect/nl/btw/content/wijziging-aangiftetijdvak-btw` |
| F10 | **Opgelost**, zie de noot in G. | — |
| F11 | **Gecorrigeerd (20-10-2026).** De rij KOR-LAAG is uit btw-codes-2026.csv verwijderd op grond van RA-05/C2: de KOR is een vrijstelling (art. 25a lid 1 en 4 Wet OB), geen verlaagd tarief. KOR-VRIJ dekt de KOR. De afwijking van het operatorbesluit van 16-10-2026 is bevestigd met BV50; de operator kan overrulen. | W-OB art. 25a lid 1 en 4; BD-KOR; docs/BESLUITEN-FISCAAL.md RA-05/C2; docs/MVP-TAKENLIJST.md BV50 |

---

## J. Centrale feed (ADR-0011): PHP-implementatie en Rust-client

**Let op (18-10-2026):** ADR-0017 achterhaalt ADR-0011 §1 en §3: de centrale backend wordt Laravel in plaats van een PHP-script zonder framework, en de ondertekeningssleutel staat niet meer op de hosting maar wordt offline gebruikt. Wat hieronder staat beschrijft de bestaande PHP-implementatie en blijft tot de vervanging (T10/T11) het gedrag van `server/fiscale-feed/`.

**Status:** `GESCHREVEN` + getest (2026-10-16). Geen RA-review; het fiscale review-gate (CLAUDE.md §6.1) blijft nodig. Gedetailleerde
documentatie (indeling, mijn.host, cron, sleutel, herstel): [`server/fiscale-feed/README.md`](../server/fiscale-feed/README.md).

**Wat gebouwd is.** (1) `server/fiscale-feed/` (PHP 8.1+, geen framework, geen database): dezelfde bronregels als §H — BWB-manifest-hash per
toestand (niet `dcterms:modified`), OEP-publicatie-id's, RSS-items, optioneel TEDB, `Retry-After`/429, time-outs, één verzoek tegelijk met pauze,
beschrijvende `User-Agent` — via cron, met toestand in een JSON-bestand buiten de webroot (atomair schrijven, bestandsvergrendeling). Bronnen
toevoegen (bijv. een Staatscourant-query) is een regel in `config/lokaal.php`. (2) De feed: één `feed.json` met een envelop
(`payload` in base64 + Ed25519-handtekening over precies die bytes), een strikt oplopend volgnummer, `aangemaakt_op`, de signalen (dezelfde velden
als `Signaal`) en de status per bron. (3) `crates/boekhoud-bronwacht`, module `feed`: `FeedBron` haalt de feed op, controleert handtekening,
formaat, volgnummer en leeftijd en levert gewoon `Signaal`en, zodat `VoorstelConcept` ongewijzigd blijft. Een signaal is nooit een tarief.

**Wat de app afdwingt.** Ongeldige handtekening, onleesbare of onbekende inhoud, een lager volgnummer (terugrol) of hetzelfde volgnummer met andere
inhoud → geweigerd; hetzelfde volgnummer met dezelfde inhoud → ongewijzigd; een feed ouder dan de instelling (standaard 3 dagen; de server
publiceert minstens elke 20 uur) → aparte uitkomst *verouderd*, zonder de inhoud te verwerken; een aanmaaktijd verder in de toekomst dan de
klokafwijking (24 uur) → geweigerd. De bronstatus staat in de feed, zodat de app kan tonen dat een bron aan de serverkant faalt.

**Gemeten (echte bronnen, 2026-10-16).** De PHP-code gaf voor de standaardlijst dezelfde aantallen als de Rust-bronwachter in §H: Wet OB 85 toestanden,
BW Boek 2 103, Besluit omzetbelasting 1, dossier 37022 31 publicaties, Staatsblad-Belastingplan 89, Staatsblad-Wet OB 54, RSS 19 items; geen
bron faalde. Einde-tot-einde: `php -S` + `cron.php` + de Rust-client (`examples/haal_feed.rs`) → handtekening geldig, volgnummer 1 (basislijn); na een
teruggedraaide basislijn en `cron.php --forceer` volgnummer 2 met 3 nieuwe signalen (1 `Wetversie`, 1 `Kamerstuk`, 1 `Nieuws`).

**Beperking (ADR-0011 §3).** Eén sleutel op de hosting: wie de hosting overneemt, kan een vals signaal ondertekenen. Dit is bewust zo gekozen; de
maatregel is dat niets automatisch wordt doorgevoerd en dat elk signaal zijn vindplaats draagt. Sleutelrotatie vraagt een app-update
(`FeedConfig::met_extra_sleutel` voor de overgang).

**Nog `ONBEKEND` of open.** Draaien op mijn.host zelf (PHP-selector, extensies, `.htaccess`, cron-pad); PHP 8.1 als runtime; POSIX-rechten en `flock` op
Linux; de koppeling van de app met de planner en het meldingscentrum (alleen de client bestaat); of mijn.host uitgaand verkeer naar de overheidsbronnen
toestaat (niet getest op de host).
