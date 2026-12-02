# Bronnenregister van de fiscale kennisbank

**Stand:** 20 november 2026, versie 3 (versie 2 na review door twee sceptische agents; versie 3 voegt cao's, UWV, CAK, overige overheid en rechtspraak toe, KENNIS-10). **Status:** `GESCHREVEN`. Hoort bij
[`docs/KENNISBANK-FISCAAL-ONTWERP.md`](KENNISBANK-FISCAAL-ONTWERP.md) en besluit KENNIS-9 in
[`docs/BESLUITEN.md`](BESLUITEN.md). Er is niets opgehaald voor een index en niets gebouwd.

**Aanleiding.** De operator vroeg op 20-11-2026 de codebase en de handleiding te gebruiken als bron voor wat de software
kan, en veel meer bronnen te zoeken: de Belastingdienst, de KVK, nieuws, en alles over fiscaliteit, boekhouding,
accountancy, ondernemen en wetgeving, ook nieuwssites en websites van grote kantoren.

**Werkwijze en bewijs.**
- Vier onderzoeksagents (Sonnet) lazen voorwaarden, `robots.txt` en feeds.
- De regisseur haalde zelf `robots.txt` en `/.well-known/tdmrep.json` van 54 domeinen op. De uitkomst staat in
  [`docs/onderzoek/KENNISBANK-ROBOTS-2026-11-20.md`](onderzoek/KENNISBANK-ROBOTS-2026-11-20.md). Daarnaast las de
  regisseur de belangrijkste voorwaarden opnieuw.
- Twee review-agents (Opus juridisch, Sonnet beleid) beoordeelden versie 1. Hun bevindingen zijn verwerkt (§7).
- Kolom *Status*:
  - `GEVERIFIEERD`: de regisseur las de bron zelf op 20-11-2026.
  - `TE VALIDEREN`: alleen een agent las de bron; nalezen vóór opname (BRON-3).
  - `ONBEKEND`: niet te lezen of niet gevonden.
- Dit is **geen juridisch advies**.

---

## 1. Juridisch kader

| Regel | Inhoud | Gevolg | Status |
|---|---|---|---|
| Art. 11 Auteurswet | Geen auteursrecht op wetten, besluiten en verordeningen, rechterlijke uitspraken en administratieve beslissingen. | Wettekst en uitspraken zijn vrij. Kamerstukken als memories van toelichting en Kamerbrieven vallen hier **niet** onder (zie art. 15b). | `TE VALIDEREN` |
| Art. 15b Auteurswet | Openbaar gemaakte werken van de overheid mogen verder worden verspreid, tenzij het auteursrecht is voorbehouden. | Grond voor overheidsteksten zonder CC-verklaring. Bijlagen van derden vallen er niet onder. | `TE VALIDEREN` |
| Art. 15o Auteurswet (tekst- en datamining) | Reproduceren voor tekst- en datamining is toegestaan bij rechtmatige toegang, tenzij uitdrukkelijk en op passende wijze voorbehouden. De kopie mag bewaard worden zolang dat nodig is. | Dekt alleen het reproduceren voor analyse, **niet** het tonen van passages aan gebruikers. | `TE VALIDEREN` |
| Art. 15a Auteurswet (citaatrecht) | Citeren met een gerechtvaardigd doel en omvang, met bron en maker. | Hoogstens grond voor een kop met link. Of een AI-zoekfunctie een "vergelijkbaar doel" heeft, is niet getoetst. | `TE VALIDEREN` |
| Art. 15 Auteurswet (persexceptie) | Alleen voor nieuwsmedia. | **Niet** bruikbaar voor een boekhoudapp. | `TE VALIDEREN` |
| Art. 7b Wet op de naburige rechten (persuitgeversrecht, DSM art. 15) | Uitgevers van perspublicaties krijgen een eigen recht; hyperlinks en "afzonderlijke woorden of zeer korte fragmenten" vallen erbuiten. | Vakbladen zijn vermoedelijk perspublicaties. Of een kop een "zeer kort fragment" is, is open. | `ONBEKEND` (wettekst niet gelezen) |
| Voorwaarden als contract | Gebruiksvoorwaarden van een site of feed kunnen contractueel binden, ook buiten het auteursrecht (HvJ C-30/14, Ryanair). | Een verbod op commercieel hergebruik of opslag weegt mee, ook als het auteursrecht het niet verbiedt. | `TE VALIDEREN` |

Wetsteksten: `https://wetten.overheid.nl/BWBR0001886` (Auteurswet) en `https://wetten.overheid.nl/BWBR0005921`
(Wet op de naburige rechten). Een agent las art. 11, 15, 15a en 15o op 20-11-2026. De regisseur kon wetten.overheid.nl
vanuit deze omgeving niet bereiken; daarom staat deze tabel op `TE VALIDEREN`.

---

## 2. Drie lagen

| Laag | Wat in de index | Wanneer |
|---|---|---|
| **A: volledige tekst** | Passages met citaatcontrole (ontwerp §5.5), met de vereiste vermelding per antwoord | Een open licentie (CC0, CC-0, Public Domain Mark, CC BY) of een uitdrukkelijk "mag hergebruiken", **en** geen machineleesbaar voorbehoud voor tekst- en datamining (`tdmrep.json`, TDM-header of een uitdrukkelijk verbod in de voorwaarden), **en** geen actieve blokkade, **en** geen persoonsgegevens buiten de positieve lijst (§3.1) |
| **B: kop en link** | Alleen titel, link en datum. De parser gooit `description`, `content:encoded` en afbeeldingen weg **vóór opslag**, en een test bewijst dat | Alleen met **schriftelijke toestemming** van de bron, of nadat een jurist het criterium heeft vastgesteld (BRON-1). Tot dan is laag B **leeg**. |
| **A-velden** | Alleen een vaste lijst velden per item, met bron en link; geen passagetekst en geen vrije tekst behalve waar de lijst dat noemt | Een bron met persoonsgegevens waarvoor de operator een beperkte opname besloot, en pas na de toets van de FG |
| **C: uitgesloten** | Niets. Hoogstens een vaste verwijzing "Zie ook …" die een mens heeft gekozen | Elk ander geval, waaronder: een expliciet verbod op tekst- en datamining of AI; een verbod op commercieel hergebruik, opslag of linken; auteursrecht voorbehouden zonder licentie; betaalde inhoud; een actieve blokkade; onbekende voorwaarden |

Rangorde in een antwoord: wet en Belastingdienst gaan boven alles (PART-9). Actieve blokkades (firewall, botcontrole,
403) worden nooit omzeild.

**`robots.txt` (KENNIS-14).** De `robots.txt` bepaalt de laag niet meer en wordt bij het ophalen niet gevolgd. Wel
gelden vaste beleefdheidsregels:
- hoogstens één verzoek per seconde per host, of trager als de host een `Crawl-delay` noemt;
- `Retry-After` en HTTP 429 of 503 respecteren, met oplopende wachttijd;
- voorwaardelijke verzoeken (`If-None-Match`, `If-Modified-Since`);
- ophalen buiten kantooruren waar mogelijk;
- een beschrijvende `User-Agent` met de naam van het project en een algemeen contactadres van de vorm `kennisbank@` op
  het eigen domein, geen persoonlijk adres (KENNIS-21). Het domein is nog `ONBEKEND`: de operator legt het vast vóór
  het eerste ophalen.

Een machineleesbaar voorbehoud voor tekst- en datamining (art. 15o Auteurswet) is iets anders dan de `robots.txt` en
blijft gelden.

**Vermelding per antwoord.**
- CC BY: bronlabel, link naar de licentie en "bewerkt".
- Belastingdienst, CBS en de EU: de vaste regel "niet gecontroleerd of goedgekeurd door [bron]".
- Tweede Kamer: de bron vermelden.
- Douane: "bron: Douane" en het letterlijke citaat in het antwoord, omdat de voorwaarde wijzigingen verbiedt die de betekenis aantasten.
- Hof van Justitie EU: bron "Court of Justice of the European Union", "niet authentiek".
- Arbeidsinspectie en rijksoverheid.nl: de Rijksoverheid is het niet automatisch eens met de rest van de tekst.

**Gedocumenteerde API's van KOOP (KENNIS-13).** De SRU en de repository van KOOP worden gebruikt op de hosts uit de
officiële handleidingen (`zoekservice.overheid.nl`, `repository.overheid.nl`, en voor bestanden
`repository.officiele-overheidspublicaties.nl`). Er wordt niet uitgeweken naar ongedocumenteerde hosts. Sinds
KENNIS-14 speelt de `Disallow: /` daar geen rol meer.

---

## 3. Register

### 3.1 Overheid en EU

| Bron | Relevant voor | Voorwaarden (kern) | Laag | Status |
|---|---|---|---|---|
| belastingdienst.nl (paginatekst) | Alle belastingen voor ondernemers | CC0 op tekst, beeld uitgesloten, geen schijn van goedkeuring; per pagina controleren op "tenzij anders vermeld"; `robots.txt` volgen | **A** | `GEVERIFIEERD` |
| kennisgroepen.belastingdienst.nl | Standpunten van de kennisgroepen | CC0 op tekst, zelfde clausule (pagina van 16-11-2023); `robots.txt` zonder uitsluitingen | **A** | `GEVERIFIEERD` |
| Belastingdienst RSS *Actueel voor werkgevers* | Nieuws voor werkgevers | CC0; feed bestaat (HTTP 200, `application/xml`); niet op `Disallow` | **A**: nieuws als passage, met de publicatiedatum als geldigheid | `GEVERIFIEERD` |
| download.belastingdienst.nl (PDF's) | Handboeken, toelichtingen, brochures | Licentie niet vastgesteld; de CC0-verklaring noemt "de tekst van belastingdienst.nl". Grond voor hergebruik: art. 15b Auteurswet (overheidswerk, geen voorbehoud gevonden), `TE VALIDEREN`. De `robots.txt` sluit `/belastingdienst/docs/` uit, maar speelt sinds KENNIS-14 geen rol | **A** (KENNIS-14; vervangt het voorbehoud voor PDF's uit KENNIS-3), per document controleren op een afwijkende vermelding | `TE VALIDEREN` (licentie), risico aanvaard |
| BWB-dataset | Wetteksten met geldigheid | CC-0 (1.0), eigenaar KOOP (data.overheid.nl). Ophalen via de gedocumenteerde SRU en repository van KOOP (KENNIS-13); data.overheid.nl zelf (AI-crawlers en `/data/` uitgesloten) alleen als handmatige catalogus | **A** | `GEVERIFIEERD` (licentie), route volgens besluit KENNIS-13 |
| wetten.overheid.nl (website) | Wetteksten | Volgens een agent sluit de `robots.txt` AI-crawlers volledig uit; speelt sinds KENNIS-14 geen rol | Niet nodig: wetteksten komen gestructureerd uit de BWB via de SRU en repository van KOOP | `TE VALIDEREN` |
| rijksoverheid.nl | Beleid, Kamerbrieven, nieuws | "Voor deze website geldt de Creative Commons zero-verklaring (CC0 1.0)"; tekst met auteursrechtvermelding en beeld uitgesloten | **A** | `GEVERIFIEERD` |
| Tweede Kamer | Wetsvoorstellen, memories van toelichting, Kamerbrieven | Website: "Tenzij anders vermeld, mag tekst … worden gebruikt door derden. De Tweede Kamer moet worden vermeld als bron." (R). Open-data-API: CC0 1.0 "tenzij anders vermeld" (agent) | **A** via de open-data-API, alleen overheidsstukken; bijlagen van derden (`blg-…`) uitgesloten | `GEVERIFIEERD` (website), `TE VALIDEREN` (API) |
| officielebekendmakingen.nl (SRU) | Staatsblad, Staatscourant | Art. 11; `/noindex/` respecteren; SRU in plaats van crawlen | **A** alleen voor een **positieve lijst** (wetgeving in het Staatsblad, beleidsbesluiten van Financiën en de Belastingdienst); al het andere uitgesloten | `TE VALIDEREN` |
| rechtspraak.nl (open data), rechtsgebieden `bestuursrecht_belastingrecht` en `civielRecht_ondernemingsrecht` | Uitspraken en conclusies over fiscaal recht en ondernemingsrecht (Hoge Raad, Parket, gerechtshoven, rechtbanken; Ondernemingskamer via Gerechtshof Amsterdam met "OK" in het zaaknummer, `TE VALIDEREN`) | data.overheid.nl: "Publiek domein", webservice CC-0; de feed meldt "Copyright 2026 Rechtspraak." (jurist). Hoogstens 10 aanroepen per seconde. Pseudonimisering (richtlijn 16-11-2026): natuurlijke personen altijd; rechtspersonen in belastingzaken wel, in civiel recht niet; rechters, advocaten en adviseurs blijven staan. Inhoudsindicaties in ondernemingsrecht noemen bedrijven en bestuurders (review 20-11-2026). Intrekking via `deleted="doc"`/`"ecli"`. Volume 2024: 13.756 ECLI's belastingrecht, 421 ondernemingsrecht | **A-velden** (KENNIS-11), pas na BRON-5: ECLI, instantie, datum, zaaknummer, rechtsgebied, inhoudsindicatie en link; dagelijkse synchronisatie met verwijdering; namen van rechtspersonen in ondernemingsrecht vervangen. Of dat vervangen voldoende werkt, moet met een gemeten recall worden aangetoond vóór de FG beslist | `GEVERIFIEERD` (richtlijn, API), rest `TE VALIDEREN` |
| Hof van Justitie EU (curia) | EU-btw-arresten | "The texts available on this site may be reproduced provided the source is acknowledged as well as the fact that they are not authentic and are free of charge." | **A** met bronvermelding en de melding "niet authentiek" | `TE VALIDEREN` |
| CBS | Cijfers, CPI, indexcijfers | "Tenzij anders vermeld, is op de inhoud van deze website de Creative Commons Naamsvermelding (CC BY 4.0) van toepassing … mits CBS als bron wordt vermeld" (door de regisseur gelezen 20-11-2026); beeld en logo uitgesloten; geen `tdmrep.json` | **A**, met vermelding per antwoord | `GEVERIFIEERD` |
| Your Europe en Europese Commissie (btw, OSS) | EU-btw | CC BY 4.0 volgens de EU-*legal notice*; dekking van deze pagina's niet bevestigd | **C** tot validatie, daarna A | `TE VALIDEREN` |
| KVK (kvk.nl paginatekst) | Inschrijven, rechtsvormen, deponeren | "Niet toegestaan … te kopiëren, te downloaden of … openbaar te maken … zonder voorafgaande schriftelijke toestemming" | **C**. Route: Ondernemersplein-API (BRON-2) | `GEVERIFIEERD` |
| Ondernemersplein (KVK, RVO, Belastingdienst) | Ondernemen, inschrijven, regels, subsidies | De **website** verbiedt kopiëren zonder toestemming van KVK. De **content-API** is er juist voor: "Heeft u een website of platform voor ondernemers, dan kunt u de informatie van Ondernemersplein ook daar plaatsen. Automatisch …" en "Gebruikmaken van de content van Ondernemersplein brengt geen kosten met zich mee." (gelezen 20-11-2026); licentie volgens data.overheid.nl CC BY 4.0 (metadata 2022) | **A via de content-API** (KENNIS-15), niet via de website; aansluiten volgens de developerdocumentatie (nog te lezen) | `GEVERIFIEERD` (API-pagina), `TE VALIDEREN` (API-voorwaarden) |
| RVO.nl | Subsidies, WBSO, MIA/Vamil, energie-eisen | "Wilt u informatie van de Rijksdienst voor Ondernemend Nederland (RVO) op uw eigen website plaatsen? Dat kan met onze open data. De informatie van RVO is namelijk openbaar. U mag deze hergebruiken." Bronvermelding alleen verplicht waar dat bij de datasets en webservices staat; beeld uitgesloten (`rvo.nl/onderwerpen/over-ons/auteursrecht/open-data`, pagina van 09-07-2026, door de regisseur gelezen 20-11-2026) | **A** voor tekst en open data; geen beeld | `GEVERIFIEERD` |
| UWV | Premies, ziekte, WW, WIA, loonkostenvoordeel | Geen leesbare hergebruikverklaring gevonden; `robots.txt` zonder AI-regels | Zie §3.1e: **A** op grond van art. 15b (bevestigd, KENNIS-21) | `ONBEKEND` (voorwaarden) |
| CAK | Eigen bijdrage Wlz en Wmo, zorgpremie bij betalingsachterstand | Alleen een proclaimer, geen hergebruikregel; grond: art. 15b Auteurswet (overheidswerk zonder voorbehoud), `TE VALIDEREN`. Praktijkverhalen met namen niet indexeren | **A** (KENNIS-15), risico op de licentie aanvaard | `TE VALIDEREN` |
| SVB | AOW, Anw, kinderbijslag, werkgevers | Vanuit deze omgeving niet te lezen (HTTP 403, ook met een beschrijvende `User-Agent`); volgens een zoekresultaat "U mag onderdelen van de teksten … overnemen … dat de bron wordt vermeld" | **A** (KENNIS-15), met bronvermelding "SVB"; ophalen vanaf de productieserver, zonder een blokkade te omzeilen; blijft het 403, dan niet | `TE VALIDEREN` |
| Nederlandse Arbeidsinspectie | Arbeidstijden, arbo, minimumloon, uitzendkrachten | "Voor deze website geldt de Creative Commons zero-verklaring (CC0 1.0)"; beeld uitgesloten; `robots.txt` zonder regels; geen `tdmrep.json` | **A** voor een positieve lijst van paden met uitleg en regels; nieuws en handhavingsberichten (bedrijfsnamen, eenmanszaken) uitgesloten op pad | `GEVERIFIEERD` |
| Douane | Invoer, uitvoer, accijns, btw bij invoer | "De informatie op deze website valt onder de Wet hergebruik van overheidsinformatie. U mag de inhoud hergebruiken …" op voorwaarde van bronvermelding en zonder de betekenis of integriteit aan te tasten; geen `tdmrep.json`. PDF's op `download.belastingdienst.nl/douane/docs/` zijn uitgesloten in de `robots.txt` | **A** voor paginatekst, met "bron: Douane" en het letterlijke citaat in het antwoord; **C** voor PDF's | `GEVERIFIEERD` |
| Lokale regelgeving (CVDR) | OZB, toeristen-, precario- en afvalstoffenheffing | Dataset *Lokale regelingen*: "Licentie CC-0 (1.0)" (datasetpagina, door de regisseur gelezen 20-11-2026); SRU en repository van KOOP (KENNIS-13); in- en uitwerkingtredingsdatum in de metadata | **A** voor een positieve lijst van belasting- en tariefverordeningen, zonder bijlagen | `GEVERIFIEERD` |
| overheid.nl (website) | Portaal | Sluit AI-crawlers uit (volgens een agent); speelt sinds KENNIS-14 geen rol; geen eigen inhoud van belang | Niet nodig; regelgeving via de SRU | `TE VALIDEREN` |
| Toeslagen | Toeslagen (indirect) | Website stuurt door naar belastingdienst.nl; `/toeslagen/docs/` op de downloadserver uitgesloten | **A** voor paginatekst onder de Belastingdienst-regels, **C** voor PDF's | `TE VALIDEREN` |
| Waarderingskamer | WOZ-stelsel | Geen hergebruikregel; WOZ-waarden per adres zijn persoonsgegevens | **C**; nooit WOZ-waarden per adres | `ONBEKEND` |
| Logius/SBR, RGS, Raad van State, EUR-Lex, government.nl | Diverse | Voorwaarden niet gevonden of niet te lezen; government.nl is een Engelse kopie van rijksoverheid.nl (niet nodig) | **C** | `ONBEKEND` |

### 3.1c Burgerlijk Wetboek (positieve lijst)

Uit de BWB, via de SRU en repository van KOOP (KENNIS-13). De nummers, artikelen en de laatste versie zijn op
20-11-2026 door de regisseur uit de officiële XML gehaald. Elk fragment draagt de geldigheid van zijn versie (I3).

| Boek | BWB-nummer | Laatste versie | Artikelen | Waarom |
|---|---|---|---|---|
| Boek 2 | BWBR0003045 | 01-07-2026 | 2:10 (administratie en bewaarplicht rechtspersoon); Titel 9 *De jaarrekening en het bestuursverslag*, art. 2:360 t/m 2:455 (116 artikelen), waaronder 2:361, 2:362, 2:394 (openbaarmaking), 2:395a, 2:396, 2:397 (grootteklassen) en 2:403 | Jaarrekening, deponeren, grootteklassen |
| Boek 3 | BWBR0005291 | 01-07-2025 | 3:15i (administratieplicht ondernemer); 3:307 t/m 3:310 (verjaring) | Administratie, verjaring van vorderingen |
| Boek 6 | BWBR0005289 | 16-07-2026 | 6:96 (schade, buitengerechtelijke kosten); 6:119, 6:119a, 6:119b (wettelijke rente en handelsrente); 6:127 t/m 6:141 (verrekening) | Debiteurenbeheer, herinneringen, rente |
| Boek 7 | BWBR0005290 | 08-10-2026 | 7:610 (arbeidsovereenkomst); 7:626 (loonstrook); 7:634 t/m 7:645 (vakantie); 7:655 (schriftelijke opgave); 7:668a (ketenregeling); 7:670 (opzegverboden); 7:673 (transitievergoeding) | Salarisadministratie en personeel |

Laag **A** (art. 11 Auteurswet; BWB-dataset CC-0). Uitbreiden per onderwerp kan zonder nieuw besluit; de lijst is een
startpunt, geen grens. Bedragen uit deze artikelen komen in een antwoord alleen als letterlijk citaat; de rekenkern
haalt ze uit `data/` (I5).

### 3.1d Europese Unie (KENNIS-16)

De nummers en titels zijn op 20-11-2026 door de regisseur opgehaald bij het Publicatiebureau
(`publications.europa.eu/resource/celex/…`, Nederlandse titel). EUR-Lex zelf gaf een botcontrole (HTTP 202) en wordt niet
omzeild; teksten komen via de Cellar-dienst van het Publicatiebureau.

| Bron | Wat | Voorwaarden | Laag | Status |
|---|---|---|---|---|
| Europese Commissie en EU-portaal (onder meer taxation-customs, Your Europe) | Uitleg over btw, OSS en IOSS, grensoverschrijdend ondernemen | "content owned by the EU on this website is licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) licence … reuse is allowed, provided appropriate credit is given and changes are indicated" (`commission.europa.eu/legal-notice_en` en `european-union.europa.eu/legal-notice_en`) | **A**, met bron, licentie en "bewerkt" per antwoord | `GEVERIFIEERD` |
| Commissiedocumenten via het Publicatiebureau | Toelichtingen, uitleg, mededelingen van de Commissie | Besluit 2011/833/EU, art. 1 en 2: hergebruik van documenten van de Commissie, ook als het Publicatiebureau ze namens haar publiceert | **A**, met bronvermelding | `GEVERIFIEERD` |
| EU-wetgeving van Raad en Parlement | Zie de lijst hieronder | Niet uitdrukkelijk gedekt door Besluit 2011/833/EU; officiële rechtshandelingen zijn in de praktijk vrij herbruikbaar met bronvermelding, maar dat is niet bij de bron bevestigd | **A**, met CELEX-nummer en link, en de melding dat alleen het Publicatieblad authentiek is | `TE VALIDEREN` |
| Hof van Justitie (curia) | Btw-arresten | Zie §3.1 | **A** | `TE VALIDEREN` |
| TEDB, VIES | Btw-tarieven per lidstaat, controle btw-nummer | TEDB-voorwaarden niet gelezen; VIES alleen op verzoek (bestaand besluit) | **C** voor de kennisbank | `ONBEKEND` |

**Positieve lijst EU-rechtshandelingen** (titels uit Cellar, Nederlands):

| CELEX | Titel (verkort) | Waarom |
|---|---|---|
| 32006L0112 | Richtlijn 2006/112/EG betreffende het gemeenschappelijke stelsel van belasting over de toegevoegde waarde | Btw-richtlijn |
| 32011R0282 | Uitvoeringsverordening (EU) nr. 282/2011 ter uitvoering van Richtlijn 2006/112/EG | Plaats van dienst, vaste inrichting |
| 32025L0516 | Richtlijn (EU) 2025/516 tot wijziging van Richtlijn 2006/112/EG wat betreft de btw-regels voor het digitale tijdperk | E-facturatie en digitale rapportage (ViDA) |
| 32013L0034 | Richtlijn 2013/34/EU betreffende de jaarlijkse financiële overzichten | Basis van BW 2 Titel 9 |
| 32011L0007 | Richtlijn 2011/7/EU betreffende bestrijding van betalingsachterstand bij handelstransacties | Basis van de handelsrente |
| 32016R0679 | Algemene verordening gegevensbescherming (AVG) | Persoonsgegevens in de administratie |
| 32022L2464 | Richtlijn (EU) 2022/2464 (duurzaamheidsrapportage) | Grote ondernemingen, raakvlak jaarrekening |

Elke passage draagt de geconsolideerde versie en datum; een richtlijn werkt via de Nederlandse wet, en het antwoord
noemt dat. Uitbreiden per onderwerp kan zonder nieuw besluit.

### 3.1e ZBO's en overige organisaties (KENNIS-20)

Volledige tabellen per organisatie en bewijs: [`docs/onderzoek/KENNISBANK-ZBO-2026-11-20.md`](onderzoek/KENNISBANK-ZBO-2026-11-20.md).
Organisaties die daar als *geen* relevantie staan, worden niet opgenomen; de reden staat per rij in de bijlage.
Machineleesbaar voorbehoud voor tekst- en datamining: niet gevonden bij de gelezen domeinen; bij 38 van de 126 domeinen
niet vastgesteld (doorverwijzing of niet te lezen).

**Art. 15b Auteurswet (voorstel van de regisseur, te bevestigen door de operator).** Voor een overheidsorgaan zonder
hergebruikvoorwaarden is art. 15b de grond: de openbare macht is maker, en het auteursrecht is niet uitdrukkelijk
voorbehouden. Dit dekt alleen de eigen tekst van het orgaan: geen beeld, geen logo, geen inhoud van derden, en geen
databankrecht. De operator aanvaardde dit risico voor CAK en SVB (KENNIS-15). Voor de rijen hieronder met
"15b, te bevestigen" geldt laag A pas na bevestiging; tot dan zijn ze voorwaardelijk.

| Organisatie | Relevantie | Voorwaarden (kern) | Laag | Status |
|---|---|---|---|---|
| NVWA | middel (warenwet, claims, webwinkels) | CC0 op tekst; foto, video en logo uitgesloten; geen schijn van instemming | **A** | `GEVERIFIEERD` |
| Huis voor Klokkenluiders | middel (meldprocedure vanaf 50 werknemers) | CC0 op tekst; foto's uitgesloten | **A** | `GEVERIFIEERD` |
| College voor de Rechten van de Mens | middel (gelijke behandeling bij werving, loon, ontslag) | "hergebruik van de inhoud van deze site is toegestaan", bronvermelding gevraagd; beeld uitgesloten; oordelen bevatten persoonsgegevens | **A** voor uitleg en regels, oordelen uitgesloten | `GEVERIFIEERD` |
| ACM | hoog (consumentenregels webwinkels) | Onder *Copyright* alleen: "U mag het logo van de ACM alleen gebruiken met onze toestemming. U mag wel linken naar onze pagina's." De zin "Onze teksten geven u geen rechten." staat onder *Teksten* en gaat over het ontlenen van rechten aan de uitleg, niet over auteursrecht (regisseur, 20-11-2026) | **A** (art. 15b, bevestigd door de operator, KENNIS-21) | `GEVERIFIEERD` (voorwaarden) |
| RDW | middel (bedrijfsauto's, BPM, vervoersvergunningen) | Geen voorwaardenpagina gevonden | **A** (art. 15b, bevestigd, KENNIS-21) | `ONBEKEND` (voorwaarden) |
| UWV | hoog | De voorwaardenpagina's tonen zonder JavaScript geen tekst; zie ook §3.1 | **A** (art. 15b, bevestigd, KENNIS-21) | `ONBEKEND` (voorwaarden) |
| SBB | middel (leerbedrijven) | Stichting; of art. 15b geldt, is niet vastgesteld; de disclaimer bevat geen auteursrechtregel | **C** tot dat vaststaat | `ONBEKEND` |
| Huurcommissie, LBIO, Emissieautoriteit | laag | CC0 (Huurcommissie, Emissieautoriteit); "overname … uitsluitend toegestaan met bronvermelding" (LBIO) | **A**, lage prioriteit | `TE VALIDEREN` (alleen een agent las) |
| NIWO | middel (vergunning goederenvervoer) | "Alle rechten zijn voorbehouden." | **C** | `GEVERIFIEERD` |
| Stichting Milieukeur | laag | "Except for personal and non-commercial use, no part of these websites … may be reproduced, stored …" | **C** | `GEVERIFIEERD` |
| Skal Biocontrole | laag | "Het is gebruikers niet toegestaan om informatie … te bewerken …, te vermenigvuldigen of te verkopen" | **C** | `GEVERIFIEERD` |
| BFT, AFM | laag | Auteursrecht voorbehouden (volgens een agent) | **C** | `TE VALIDEREN` |
| Kadaster, NZa, CBR, Waarderingskamer, Raad voor Rechtsbijstand, KVK Bonaire en KVK Sint Eustatius en Saba, Register Sociale Hygiëne, CEA, KCB, RvA, Naktuinbouw, NAK, COKZ | laag | Geen hergebruikregel gevonden of niet te lezen; NZa noemt een pagina "AI-gebruik" die niet is gelezen | **C** | `ONBEKEND` |
| DNB | laag | HTTP 403 vanuit deze omgeving, ook met een beschrijvende `User-Agent` | **C** | `ONBEKEND` |
| SVB, CAK | hoog, laag | Zie §3.1 (KENNIS-15) | **A** | `TE VALIDEREN` |
| Thuiswinkel.org | hoog (webshopregels) | Geen hergebruikvoorwaarden gevonden; private branchevereniging, art. 15b geldt niet; toestemming verkregen volgens de operator (20-11-2026) | **A** op toestemming (KENNIS-21); pas serveren als de toestemming ook zonder login geldt (KENNIS-22, KENNIS-O1) | toestemming `TE VALIDEREN` (schriftelijk bewijs en voorwaarden archiveren) |
| Stichting Reclame Code | middel (Reclame Code, influencers) | "© Copyright Stichting Reclame Code"; geen licentie (volgens een agent); toestemming verkregen volgens de operator (20-11-2026) | **A** op toestemming (KENNIS-21); pas serveren als de toestemming ook zonder login geldt (KENNIS-22, KENNIS-O1) | toestemming `TE VALIDEREN` (schriftelijk bewijs en voorwaarden archiveren) |
| Stichting BREIN, Buma/Stemra | laag | Geen hergebruikvoorwaarden; rechtenorganisaties | **C** | `ONBEKEND` |
| KVK | hoog | Zie §3.1 | **C**; route via de Ondernemersplein-API | `GEVERIFIEERD` |
| Bedrijfstakpensioenfondsen | middel | Geen ZBO-website in het register; private fondsen, art. 15b geldt niet | Niet beoordeeld; per fonds een URL nodig | `ONBEKEND` |

### 3.1b Cao's

Er is geen open, volledige en machineleesbare bron van **alle** cao-tabellen. Wel open zijn de algemeen verbindend
verklaarde (avv) bepalingen, een overzicht van cao's en een lijst met laagste loonschalen.

| Bron | Wat er staat | Voorwaarden (kern) | Laag | Status |
|---|---|---|---|---|
| Staatscourant, avv-besluiten (bijv. Stcrt. 2026 nr. 11596, Afbouw) | Het besluit "Verklaart algemeen verbindend de navolgende bepalingen" en daarna de **volledige tekst** van die bepalingen, met "BIJLAGE 2 LOONTABELLEN" en de looptijd van de avv; als XML, HTML en PDF | Het besluit valt onder art. 11 Auteurswet. Of de overgenomen cao-tekst van sociale partners daarmee ook vrij is, is niet vastgesteld; de operator aanvaardt dat risico (KENNIS-12, tegen het advies) | **A** (KENNIS-12), via de SRU van KOOP (KENNIS-13) en een positieve lijst van avv-besluiten; loontabellen alleen als passage met bron, nooit als waarde in de rekenkern zonder eigen besluit | `GEVERIFIEERD` (inhoud), rechten: risico aanvaard |
| cao.minszw.nl (Directie Cao, SZW) | Overzicht van aangemelde cao's en avv-besluiten; geen cao-teksten. "Per januari 2026 telt Nederland 661 aangemelde cao's" | Volgens een agent: hergebruik toegestaan, naamsvermelding niet verplicht; de pagina vraagt JavaScript en kon de regisseur niet lezen | **A** voor het overzicht | `TE VALIDEREN` |
| SZW open data "Cao-afspraken" (data.overheid.nl) | XLSX met onder meer de **laagste** loonschaal per cao (177 cao's in de versie 2024); geen volledige schalen | CC-0 (1.0) volgens een agent | **A**; alleen als plausibiliteitscontrole, niet als loontabel | `TE VALIDEREN` |
| CBS, codelijst cao's (loonaangifte, regel 0098) | Cao-naam, -nummer, begin- en einddatum; jaarlijks per 1 januari; alleen PDF | CC BY 4.0 volgens de copyrightpagina van CBS | **A**; ook bruikbaar voor `data/loon/` (eigen taak) | `TE VALIDEREN` |
| Belastingdienst, cao-beoordelingen | Fiscale beoordelingen van cao's voor de loonheffingen | CC0-regel van belastingdienst.nl, per pagina te controleren | **A** | `TE VALIDEREN` |
| FNV | Veel cao-PDF's | "Het scrapen van de FNV-website en tools op de website voor commercieel gebruik en/of AI-doeleinden is niet toegestaan, zonder voorafgaande schriftelijke toestemming van de FNV." | **C** | `GEVERIFIEERD` |
| CNV, werkgeversorganisaties, sociale fondsen | Cao-pagina's | Geen hergebruikregel gevonden | **C** | `ONBEKEND` |
| Commerciële cao-databases (bijv. Brightmine) | Duizenden cao's, betaald | Betaald abonnement | **C** (licentie mogelijk) | `TE VALIDEREN` |
| Autoriteit Persoonsgegevens | AVG, personeelsgegevens, cameratoezicht, datalekken | Citeren en grote delen gebruiken met bronvermelding mag; "Wilt u de informatie nog verder gebruiken, zoals doorleveren aan derden of commercieel verwerken? Neem dan contact op met de AP" (door de regisseur gelezen 20-11-2026); `robots.txt` weert GPTBot; geen `tdmrep.json`; toestemming verkregen volgens de operator (20-11-2026) | **A** op toestemming (KENNIS-21); pas serveren als de toestemming ook zonder login geldt (KENNIS-22, KENNIS-O1) | voorwaarden `GEVERIFIEERD`; toestemming `TE VALIDEREN` (schriftelijk bewijs archiveren) |
| AFM, DNB | Toezicht, statistiek | Auteursrecht voorbehouden | **C** | `TE VALIDEREN` |

### 3.2 Beroepsorganisaties en standaarden

| Bron | Voorwaarden (kern) | Laag | Status |
|---|---|---|---|
| NBA en accountant.nl | `robots.txt` sluit GPTBot uit; RSS bevat volledige alinea's | **C** | `GEVERIFIEERD` (robots), rest `TE VALIDEREN` |
| Raad voor de Jaarverslaggeving | Richtlijnen betaald via Wolters Kluwer; `robots.txt` sluit GPTBot uit | **C** | `GEVERIFIEERD` (robots), rest `TE VALIDEREN` |
| SRA, NOAB, Register Belastingadviseurs, NOB | Inhoud achter inlog, auteursrecht voorbehouden of onbekend | **C** | `TE VALIDEREN` |
| MKB-Nederland, VNO-NCW | Auteursrecht voorbehouden; RSS aangeboden | **C** (kandidaat voor B met toestemming) | `TE VALIDEREN` |

### 3.3 Vakpers en nieuws

| Bron | Voorwaarden (kern) | Laag | Status |
|---|---|---|---|
| Taxlive (Wolters Kluwer) | "Tekst en datamining en training van AI en vergelijkbare technologieën is niet toegestaan." | **C** | `GEVERIFIEERD` |
| Rendement | Algemene voorwaarden art. 4.4: Werken niet verwerken in AI-systemen of tekst- en dataminingapplicaties | **C** | `GEVERIFIEERD` |
| Het Financieele Dagblad | `tdm-reservation: 1`; AI-crawlers op `Disallow` | **C** | `GEVERIFIEERD` |
| NOS, NU.nl | AI-crawlers op `Disallow`; NOS-voorwaarden verbieden bots | **C** | `GEVERIFIEERD` (robots) |
| Taxence (Lefebvre Sdu) | Feed bevat volledige artikeltekst (20 keer `content:encoded`); leveringsvoorwaarden niet gelezen | **C** (kandidaat voor licentie) | `GEVERIFIEERD` (feed) |
| Accountancy Vanmorgen | IE-rechten bij de uitgever; vermoedelijk perspublicatie | **C** (kandidaat voor licentie) | `TE VALIDEREN` |

### 3.4 Grote kantoren

Geen enkel kantoor heeft een `tdmrep.json`. Bijna alle voorwaarden verbieden commercieel hergebruik, reproductie of
opslag. EY en Forvis Mazars staan AI-crawlers in de `robots.txt` toe, maar een `Allow` is geen licentie.

| Kantoor | Voorwaarden (kern) | Laag | Status |
|---|---|---|---|
| Deloitte, KPMG, Meijburg & Co | Alleen niet-commercieel of persoonlijk gebruik | **C** | `TE VALIDEREN` |
| EY | Feeds alleen voor persoonlijk, niet-commercieel gebruik en voor directory's van aggregators; al het andere verboden | **C** | `TE VALIDEREN` |
| Flynth | Alleen persoonlijk gebruik; "Het aanbrengen van een hyperlink … is toegestaan na schriftelijke toestemming van Flynth." | **C** | `GEVERIFIEERD` |
| Grant Thornton | Verboden "op te slaan in een geautomatiseerd gegevensbestand" | **C** | `TE VALIDEREN` |
| BDO, De Brauw, Houthoff | Vermenigvuldigen of hergebruik buiten persoonlijk gebruik verboden | **C** | `TE VALIDEREN` |
| Loyens & Loeff, Baker Tilly, Forvis Mazars, Borgen (Taxand) | Geen hergebruikclausule gevonden | **C** | `ONBEKEND` |
| PwC, RSM, AAFF (ABAB, Alfa) | Automatisch ophalen actief geblokkeerd | **C**; blokkades worden niet omzeild | `TE VALIDEREN` |

### 3.NIEUW Educatieve bronnen

Verzoek operator 21-11-2026: gratis educatieve boeken en cursussen over boekhouden, ondernemen, rekenen, economie,
ondernemingsrecht, belastingen en belastingontduiking. Bewijs, citaten en jaartallen:
[`docs/onderzoek/KENNISBANK-EDUCATIEF-2026-11-21.md`](onderzoek/KENNISBANK-EDUCATIEF-2026-11-21.md) (nummers E1 t/m
E23). Gelezen door één onderzoeksagent op 21-11-2026, nog niet door de regisseur en nog zonder review. `GEVERIFIEERD`
betekent hier dat de agent de tekst zelf las; bij WebFetch staat dat erbij. De besluiten die nog nodig zijn, staan in
BRON-9.

**Grens bij belastingontduiking.** Wel: wat strafbaar is, hoe het wordt opgespoord, de gevolgen (boetes, vervolging)
en de weg terug (vrijwillige verbetering, inkeren). Niet: hoe iemand belasting ontduikt of opsporing ontloopt, en geen
uitgewerkte constructies uit nieuws, persberichten of uitspraken. Uitwerking in het onderzoek §5; besluit in BRON-9 e.

| Bron | Relevant voor | Voorwaarden (kern) | Laag | Status |
|---|---|---|---|---|
| FIOD (paginatekst) | Opsporing van fiscale fraude | "Op de tekst van deze website is de Creative Commons Zero verklaring (CC0 Public Domain) van toepassing" (copyrightpagina van 16-07-2021); geen schijn van goedkeuring; portret- en privacyrecht blijven gelden | **A** voor uitlegpagina's; nieuws en persberichten uitgesloten op pad (persoonsgegevens, werkwijze van daders) | `GEVERIFIEERD` |
| Openbaar Ministerie (paginatekst) | Strafbaarheid en vervolging van fiscale fraude | "Voor deze website geldt de Creative Commons zero-verklaring (CC0 1.0)"; tekst met auteursrechtvermelding en beeld uitgesloten; Rijksoverheid-regel bij hergebruik | **A** voor uitlegpagina's; nieuws uitgesloten op pad | `GEVERIFIEERD` |
| Rijksoverheid, thema *Aanpak belastingontwijking en belastingontduiking* | Verschil ontwijken en ontduiken, inkeren | Bestaande rij rijksoverheid.nl (CC0) | **A**, positieve lijst van de themapagina en drie subpagina's | `GEVERIFIEERD` |
| Belastingdienst: boete, navorderingsaanslag, fraude melden | Gevolgen van een onjuiste aangifte, melden | Bestaande rij belastingdienst.nl (CC0) | **A**, positieve lijst | `GEVERIFIEERD` |
| Wetgeving fraude en boetes (BWB) | Strafbaarheid, boetes, inkeer, opsporing | Art. 11 Auteurswet, BWB CC-0, via de SRU en repository van KOOP (KENNIS-13): AWR (BWBR0002320, versie 01-10-2026) art. 67a t/m 67r en 68 t/m 72 en 80; Besluit Bestuurlijke Boeten Belastingdienst (BWBR0038145, versie 01-11-2026) § 1 t/m § 28; Wetboek van Strafrecht (BWBR0001854, versie 01-07-2026) art. 225 en 420bis t/m 420quater.1 | **A** | `GEVERIFIEERD` (XML) |
| Wikiwijs, arrangementen met CC BY (per item; bijvoorbeeld *Boekhouden MBO niveau 2* en *niveau 3 en 4*, *Financiële Rekenvaardigheid*, *Eenvoudig boekhouden in Excel*) | Basis boekhouden, rekenen met rente, btw en korting | Platform: "Tenzij anders vermeld … onder de Creative Commons Naamsvermelding of Creative Commons Naamsvermelding-Gelijkdelen licentie" (disclaimer versie 1.0, 20-06-2017); licentie per item gelezen (CC BY 3.0 NL of 4.0). `robots.txt` weert negen AI-crawlers (speelt sinds KENNIS-14 geen rol); de verbinding werd vanuit deze omgeving verbroken; ingesloten video's en quizzen van derden; items van 2016 tot 2021 | **A, voorwaardelijk**: per item na menselijke keuring (licentie, herkomst, inhoud van derden, actualiteit), peildatum = laatst gewijzigd; alleen als ophalen zonder blokkade lukt (BRON-9 d) | licentie per item `GEVERIFIEERD` (WebFetch); bereikbaarheid `ONBEKEND` |
| Belastingdienst, lesbrief (maart 2013) en Academie-PDF's (2018) | Algemene uitleg over belasting | Geen vermelding in de PDF's; art. 15b, risico aanvaard bij KENNIS-14; inhoud verouderd | **A** volgens KENNIS-14; aanbeveling niet opnemen (BRON-9 f) | `TE VALIDEREN` |
| TAXEDU (Europese Commissie) | Belastingonderwijs voor jongeren | Verwijst naar de algemene juridische kennisgeving van europa.eu (CC BY 4.0, §3.1d); eigen kennisgeving niet gevonden | **A-kandidaat**, lage prioriteit | `TE VALIDEREN` |
| Wikipedia NL | Begrippen | "De tekst is beschikbaar onder de licentie Creative Commons Naamsvermelding/Gelijk delen"; API gaf HTTP 429 bij snel opvragen | **A-SA** (BRON-9 a, 25-11-2026): letterlijke passage met naam, bron-URL en licentie; elk AI-antwoord dat zo'n passage gebruikt draagt het label CC BY-SA 4.0 | `GEVERIFIEERD` |
| Wikibooks NL | *Economie*, *Rekenen*; niets over boekhouden of belasting gevonden | "Creative Commons Naamsvermelding-GelijkDelen licentie" | **A-SA** (BRON-9 a, 25-11-2026): letterlijke passage met naam, bron-URL en licentie; elk AI-antwoord dat zo'n passage gebruikt draagt het label CC BY-SA 4.0 | `GEVERIFIEERD` |
| OpenStax, huidige edities (onder meer *Principles of Accounting*, *Principles of Economics 3e*, *Business Law I Essentials 2e*) | Boekhouden, economie, recht (Amerikaans) | API: CC BY-NC-SA 4.0; "Commercial use requires permission"; zin tegen het trainen van taalmodellen zonder toestemming | **C** (NC, Engelstalig) | `GEVERIFIEERD` (licentie), `TE VALIDEREN` (zin over taalmodellen) |
| OpenStax, oude edities met CC BY (*Principles of Economics 2e*, *Introduction to Business* 1e, *Statistics*, *Introduction to Intellectual Property*) | Economie, ondernemen | API: CC BY 4.0; op de boekpagina tegenstrijdig (voorwoord CC BY, voettekst CC BY-NC-SA) | **C** tot schriftelijke bevestiging door OpenStax | `ONBEKEND` |
| Khan Academy | Rekenen, economie | CC BY-NC-SA, alleen persoonlijk niet-commercieel gebruik, scrapen verboden (via zoekresultaten) | **C** | `TE VALIDEREN` |
| edX | MOOC's | Voorwaarden (bijgewerkt 03-11-2025) art. 11.6 verbieden "spiders, robots, crawlers, and data mining tools" | **C** | `GEVERIFIEERD` |
| Coursera, NTI, LOI | MOOC's en betaalde opleidingen | Betaalde inhoud of achter inlog; voorwaarden niet gelezen | **C** | `ONBEKEND` |
| Nibud | Huishoudfinanciën | HTTP 403 vanuit deze omgeving | **C** (blokkade) | `ONBEKEND` |
| Wijzer in geldzaken en Geldlessen.nl (onder meer *Laat geen geld liggen*) | Financiële educatie | "© 2026 Wijzer in geldzaken"; geen hergebruikregel; publiek-private samenwerking, art. 15b niet vastgesteld | **C** | voorwaarden `ONBEKEND` |
| Het Juridisch Loket | Uitleg over recht | "Als u ze wilt kopiëren of delen voor professioneel of commercieel gebruik, dan heeft u onze schriftelijke toestemming nodig" (zoekresultaat); subpagina's gaven 403 | **C** | `TE VALIDEREN` |
| Open Universiteit (open cursussen), edusources (SURF), rechtspraak.nl (uitlegpagina's) | Hbo- en wo-leerstof, procedures | Geen licentie per cursus, item of pagina vastgesteld | **C** | `ONBEKEND` |

KVK-leerpaden, NBA, RJ en Wolters Kluwer staan al als laag C in §3.1, §3.2 en §3.3; daar verandert niets.

---

## 4. Onze eigen software als bron

Uit de code geschreven en voor eindgebruikers bedoeld. Bij verschil tussen een tekst en de app geldt de app (I12).

| # | Bron | Pad | Opmerking | Bewerking |
|---|---|---|---|---|
| 1 | Websitehandleiding (20 hoofdstukken, al openbaar op `/handleiding`) | `server/backend/resources/handleiding/` | Al publiek; `WebsiteHandleidingTest.php` bewaakt de opbouw, niet de inhoud | Geen |
| 2 | Helpteksten per scherm | `apps/web/src/i18n/nl-help.ts` | Bewaakt door `help.test.ts` (bestaat per scherm, kort, geen URL's) | Export van TypeScript naar JSON bij de bouw |
| 3 | Begrippen en bankinstructies | `apps/web/src/hulp/begrippen.ts`, `apps/web/src/hulp/bankinstructies.ts` | Voor eindgebruikers geschreven; een vergelijkbare inhoudsbewaking is niet aangetoond | Zelfde export |
| 4 | AI-functies | `ai/functies.json` (velden `naam`, `watAiDoet`, `terugval`) | Het bestand heeft **geen** veld voor bouwstatus | Alleen functies waarvan de bouw apart is vastgesteld (open punt BRON-4); het element `deepseek_proxy` uit `niveaus` niet tonen |
| 5 | Interne gebruikershandleiding | `docs/handleiding/gebruiker/` | Uit de code geschreven | Statusregels, commitverwijzingen, interne links en de privé-repository-URL weghalen |

Welke van de twee handleidingen in fase 1 leidend is, staat nog open. Aanbeveling: de websitehandleiding, omdat die al
openbaar is.

**Niet gebruiken:**
- de broncode zelf (er staan sleutelachtige strings in getrackte testbestanden en de repository is privé);
- `docs/handleiding/onderdelen/`, `BEHEER.md`, `CODEBASE.md`, `DOCUMENTENKAART.md`, `WEBSITE-VERSIE.md`;
- `docs/BESLUITEN*.md`, reviews en beveiligingsanalyses;
- `packages/contracts/product.json`;
- `GENERATIE-CATALOGUS.md` en `docs/RECHTEN-MATRIX.md` zonder filter op bouwstatus.

Bij de bouw controleert een geheimenscan dat er geen sleutel of interne hostnaam in een fragment staat.

---

## 5. Nieuws

Nieuws geeft actualiteit, geen regel. Alleen nieuws uit laag A (Belastingdienst-werkgeversfeed, rijksoverheid.nl,
Tweede Kamer) mag als passage dienen, met de publicatiedatum als geldigheid. De feed *Actueel voor ondernemers* staat
op `Disallow` en wordt voor de kennisbank niet gebruikt (KENNIS-7 geldt alleen voor de bronwachter). Ander nieuws
(vakpers, kantoren) kan pas meedoen met een licentie of toestemming (BRON-2).

---

## 6. Open punten

| # | Punt | Wie | Prioriteit | Status | Aanbeveling |
|---|---|---|---|---|---|
| BRON-1 | Juridische toets op de volgende vragen: auteursrecht op koppen en art. 7b Wnr; contractuele binding van voorwaarden; de reikwijdte van art. 15b voor Kamerstukken; onze eigen databankrechten; de AVG-grondslag en de doorgifte van passages naar AI-aanbieders | operator (jurist) | HIGH | open | Vóór fase 2; tot dan blijft laag B leeg |
| BRON-2 | Aansluiten op de Ondernemersplein-API en de developerdocumentatie lezen (KENNIS-15); toestemming of licentie vragen aan: RVO (webservices), en eventueel Wolters Kluwer, Lefebvre Sdu (Taxence), FD, een nieuwsbureau en kantoren (kop en link) | operator | MEDIUM | open | Eerst Ondernemersplein: dat beantwoordt de wens voor KVK-informatie het snelst |
| BRON-3 | Rijen met status `TE VALIDEREN` laten nalezen | regisseur of operator | MEDIUM | open | Vóór opname in de index |
| BRON-4 | Bouwstatus van AI-functies vaststellen (code en tests, niet `ai/functies.json`) | regisseur | LOW | open | Bij de bouw van fase 1 |
| BRON-5 | Toets van de FG voor rechtspraak: gepseudonimiseerde uitspraken als persoonsgegevens, namen in inhoudsindicaties (bedrijven, bestuurders), gemeten recall van het vervangen van namen, reputatieschade in enquête- en wanbeleidzaken, grondslag, doorgifte aan AI-aanbieders buiten de EU, snelheid van verwijdering, DPIA, en "Copyright … Rechtspraak" in de feed tegenover CC-0 | operator (FG) | HIGH | open | Vóór opname van rechtspraak |
| BRON-6 | Jurist: valt de cao-tekst in een avv-besluit onder art. 11 Auteurswet? | operator (jurist) | LOW | open | Geen voorwaarde meer (KENNIS-12); wel aanbevolen vóór verspreiding aan gebruikers |
| BRON-7 | Vragen aan UWV, SVB en CAK of hun tekst met bronvermelding in een AI-zoekfunctie mag | operator | LOW | open | Na KENNIS-15 en KENNIS-20 geen voorwaarde meer; wel aanbevolen vóór verspreiding |
| BRON-8 | Toestemming vragen aan de AP (commercieel verwerken), Thuiswinkel.org en Stichting Reclame Code | operator | MEDIUM | gesloten (KENNIS-21) | Toestemming verkregen volgens de operator. Rest: de schriftelijke toestemmingen met hun voorwaarden (reikwijdte, bronvermelding, intrekking) bewaren buiten de repository en hier per bron vastleggen; tot dan blijven de rijen `TE VALIDEREN` |
| BRON-9 | Besluiten over educatieve bronnen (§3.NIEUW) | **Besloten 25-11-2026** (`docs/BESLUITEN.md`, BRON-9a t/m BRON-9g): a ja nu (tegen de aanbeveling), b nee tenzij schriftelijke toestemming, c nee in fase 1, d nee (tegen de aanbeveling), e ja, f nee, g ja zonder nieuws en persberichten |

---

## 7. Review van versie 1 (20-11-2026)

**Beleidsreview (Sonnet).**
- De lagen waren niet consistent toegepast; NBA, Taxence, EY en Flynth stonden ten onrechte in laag B.
- Het ontwerp gaf laag B vrij zonder voorbehoud.
- KENNIS-9 noemde niet wat het van KENNIS-1 beperkt.
- R-bewijs ontbrak in de repository.
- De werkgeversfeed was tegenstrijdig beschreven.
- Het filter op bouwstatus was niet uitvoerbaar.
- Nummers van open punten botsten met bestaande.

**Juridische review (Opus).**
- Flynth verbiedt links zonder toestemming; EY staat feeds alleen toe voor aggregators.
- Het B-criterium toetste op het verkeerde punt.
- Feeds bevatten volledige tekst.
- AI-`Disallow` werd ongelijk behandeld.
- De Ondernemersplein-API was gemist.
- Kamerstukken vallen onder art. 15b, niet onder art. 11; bijlagen van derden zijn niet vrij.
- De licentie en de pseudonimisering van rechtspraak waren onvolledig beschreven.
- CC BY vraagt een vermelding per antwoord.
- Een positieve lijst voor bekendmakingen ontbrak.

Alles is verwerkt in deze versie. De regisseur controleerde zelf de clausule van Flynth en de volledige tekst in de
Taxence-feed.
