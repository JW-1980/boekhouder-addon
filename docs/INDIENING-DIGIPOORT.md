# Indienen via Digipoort: ontwerp, wat er is gebouwd en de stappen naar productie

**Status: GEBOUWD tot aan de grens van wat zonder aansluiting kan, `NIET GETEST` tegen de echte dienst.**
Stand 09-11-2026. Besluiten INDIEN-NW-1 t/m INDIEN-NW-7 en DIGIPOORT-1 t/m DIGIPOORT-10 (`docs/BESLUITEN.md`, sectie 110-DIGIPOORT). Dit document is
het functioneel en technisch ontwerp (D10) van de indiening; het vervangt `docs/DIGIPOORT-ROUTE-B.md`
voor zover dat stelde dat er geen transportlaag mocht komen: de operator heeft in INDIEN-NW-1 t/m
INDIEN-NW-4 besloten dat de app wél voorbereid wordt op indienen. Het verzenden zelf blijft een
menselijke handeling (I7) en een aangifte geldt nooit als ingediend zonder ontvangstbewijs (G3).

## 1. Wat het onderzoek van 08/09-11-2026 vond (en wat niet)

| Vraag | Bevinding | Bron | Status |
|---|---|---|---|
| Gaat Digipoort van SOAP naar JSON? | **Niet gevonden.** De bronnen zeggen het tegenovergestelde: de *nieuwe Digipoort* is een nieuw platform voor dezelfde koppelvlakken. "Nieuwe WUS- en ebMS-aansluitingen zijn alleen nog mogelijk via de nieuwe Digipoort." Het Digikoppeling-REST-API-profiel bestaat (versie 4.0.1, vastgesteld 21-04-2026), maar de architectuur zegt: "De Provider bepaalt welk koppelvlak (REST API, WUS of ebMS) van toepassing is op de door haar geleverde dienst." Een REST/JSON-koppelvlak waarmee **Digipoort** aanlevering aanbiedt is nergens gepubliceerd. De operator heeft dit bevestigd (Q-DIG-1 beantwoord): Digipoort gaat **niet** volledig naar JSON. | [Logius, migratie naar de nieuwe Digipoort](https://www.logius.nl/onze-dienstverlening/gegevensuitwisseling/digipoort/diensten/digipoort/migratie-naar-nieuwe-digipoort); [Digikoppeling Architectuur 2.1.0](https://gitdocumentatie.logius.nl/publicatie/dk/architectuur/2.1.0/) (§1, §4.5, §5.1, §6.1, §6.3) | `GEVERIFIEERD` (afwezigheid is niet te bewijzen; geen aanwijzing gevonden) |
| Het koppelvlak voor bedrijven | **WUS 2.0 voor Bedrijven**: SOAP 1.1, WS-Addressing, WS-Security met een X.509-token, services *Aanleverservice* en *Statusinformatieservice*. Officieel pakket v1.2 met WSDL's, schema's en voorbeeldberichten. | [Logius, Koppelvlak WUS voor bedrijven](https://www.logius.nl/ondersteuning/gegevensuitwisseling/koppelvlak-wus-bedrijven/), pakket [WUS-2.0-voor-bedrijven-v1.2-1_0.zip](https://www.logius.nl/sites/default/files/bestanden/website/WUS-2.0-voor-bedrijven-v1.2-1_0.zip) (gedownload 08-11-2026) | `GEVERIFIEERD` |
| Overstap oude naar nieuwe Digipoort | De oude Digipoort (WUS) wordt voor berichten van de Belastingdienst op **1 december 2026** definitief uitgezet (FTP uitgezonderd, FTP volgt later). Aansluiten op het nieuwe endpoint was verplicht vóór 30 april 2026; Logius noemt drie stappen: vertrouwensrelatie instellen, endpointinstellingen wijzigen, firewall aanpassen. Een eerdere melding van de Belastingdienst zette de overstap tijdelijk stil vanwege een probleem met .NET 4.5/4.8 en WS-Security (daar speelt de app niet: zij is Rust). | [Logius, WUS-aanleveraars: migratie](https://www.logius.nl/onze-dienstverlening/gegevensuitwisseling/digipoort/diensten/digipoort/migratie-naar-nieuwe-digipoort-0/digipoort-wusaanleveraars-migratie), [Logius, Digipoort](https://www.logius.nl/onze-dienstverlening/gegevensuitwisseling/digipoort), [ODB, migratie WUS](https://odb.belastingdienst.nl/en/digipoort-migration-information-for-wus-users/), [ODB, final reminder](https://odb.belastingdienst.nl/en/final-reminder-migration-of-wus-connection-to-the-new-digipoort/) | `GEVERIFIEERD` (de datum 01-12-2026 staat letterlijk op de Logius-pagina) |
| De adressen van de **nieuwe** Digipoort | Staan in de *Aansluit Suite Digipoort* (`aansluiten.procesinfrastructuur.nl`), onderdeel *nieuwe Digipoort > migratie*. Die site gaf bij het onderzoek HTTP 503 en een TLS-keten die niet te verifiëren was. Op 17-11-2026 leverde de operator via ODB/Aansluit Suite het pakket *WUS 2.0 voor bedrijven v1.2* aan; de WSDL's en servicebeschrijvingen (§4.2) noemen `https://preprod-dgp.procesinfrastructuur.nl/wus/2.0/{aanleverservice,statusinformatieservice}/1.2` (pre-productie) en `https://dgp.procesinfrastructuur.nl/…` (productie). De releasenotes van dat pakket noemen als laatste adreswijziging 22-04-2015 en als laatste update 28-08-2019, en zeggen niets over de migratie van 2025/2026; of dit de adressen van de **nieuwe** Digipoort zijn, is dus niet uit het pakket vast te stellen. De code kent ze als expliciet te kiezen omgeving (`BOEKHOUD_INTERMEDIAIR_OMGEVING`, `WusConfig::uit_pakket_v1_2`), nooit als stille standaard. | pakket WUS 2.0 voor bedrijven v1.2 (ODB, 17-11-2026), `Releasenote Koppelvlakspecificatie WUS 2 0 Bedrijven 1 2.txt` | adressen `GEVERIFIEERD` tegen het pakket; nieuwe Digipoort: **`ONBEKEND`** |
| Of de WSDL/namespaces van de nieuwe Digipoort gelijk zijn aan v1.2 | Logius beschrijft de overstap als een wijziging van endpoints, vertrouwensrelatie en firewall voor WUS-gebruikers, niet als een nieuw berichtformaat; een eerdere ODB-melding noemt "verschillen in aanleveren en ondertekenen" tussen oud en nieuw. Of v1.2 ongewijzigd geldt, is niet bevestigd. | ODB-meldingen hierboven | **`ONBEKEND`** |
| Welk PKIoverheid-certificaat de nieuwe Digipoort accepteert | Logius: G1/G3 vervallen uiterlijk november 2028; voor "mTLS voor SBR en Digipoort" noemt de vertaaltabel van Logius voor G4 *G4 Private Other Generic Legal Persons Organization Validated Authentication* (OID 2.16.528.1.1003.1.2.44.16.25.8). Dezelfde Logius-pagina zei bij het onderzoek dat Digipoort "momenteel nog geen G4-certificaten" ondersteunt, terwijl de Belastingdienst (20-08-2026) schrijft dat de overstap naar G4 voor Digipoort verplicht is. Deze tegenstrijdigheid is niet opgelost. | [Logius, nieuwe generatie PKIoverheid-certificaten](https://www.logius.nl/english/pkioverheid/new-generation-pkioverheid-certificates), [Logius, PKIoverheid](https://www.logius.nl/onze-dienstverlening/toegang/pkioverheid), [ODB, G4 voor Digipoort](https://odb.belastingdienst.nl/en/?p=2856) | **`ONBEKEND`** welk certificaattype nu geldt; vraag aan Logius |
| Berichtsoort, type identiteit en rol voor een btw-aangifte en een opgaaf ICP | Het officiële voorbeeld gebruikt berichtsoort `Omzetbelasting`, identiteit type `Fi` en rol `Bedrijf`. De berichtsoort van de opgaaf ICP en de eisen van de Belastingdienst staan in de ODB-documentatie en zijn niet vastgesteld. | voorbeeldbericht in het pakket | `ONBEKEND`; de app **vult ze niet in**, de gebruiker stelt ze in |
| Het berichtformaat zelf | Een XBRL-instantie volgens de Nederlandse Taxonomie (SBR) voor de btw-aangifte en de opgaaf ICP. De app genereert die **niet**. | [SBR Nederland](https://www.sbr-nl.nl), [Belastingdienst, SBR](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/intermediairs/aangifte_doen/standard_business_reporting) | niet gebouwd |

## 2. Wat er is gebouwd

```
Webscherm "Indienen" (apps/web, IndienenPagina)
  → Tauri-commando's (apps/desktop/src-tauri/src/indiening.rs, pki.rs)
    → use-cases met rechten en audit (crates/boekhoud-app/src/indiening.rs)
      → opslag + onwijzigbare bewijzen (crates/boekhoud-infra/src/indiening.rs, migratie 240)
      → regels en statusmachine (crates/boekhoud-core/src/aangifte_indiening.rs, aangiftemiddel.rs)
    → transport (crates/boekhoud-indiening): WUS-client (nieuw) en de generieke Transport (bestaand)
```

### 2.1 De vier stappen (I7)

1. **Klaarzetten.** `bereid_indiening_voor` bewaart het overzicht dat de app al maakt
   (`btw_aangifte_export`, `btw_icp_export`, CSV) als onwijzigbaar bericht met SHA-256; `importeer_sbr_bericht`
   bewaart een SBR-bericht (XBRL) dat de gebruiker elders maakte, na een controle op goedgevormd XML zonder
   DTD. Er wordt niets verzonden.
2. **Laten zien.** `indiening_bericht` geeft de exacte bytes (als tekst), de SHA-256, de grootte en de
   **blokkades**. De knop *Indienen bij Digipoort* is uit zolang er een blokkade is.
3. **Bevestigen.** `bevestig_indiening` is de **enige** functie die de bytes aan de transportlaag
   vrijgeeft. Zij eist `bevestigd = true` (het vinkje), de SHA-256 die de gebruiker zag, het recht
   *BTW — Aangifte indienen* (aanmelden) en geen blokkades; ze zet de status in één transactie van
   `voorbereid` naar `bevestigd` met wie en wanneer, en schrijft een auditregel. Een tweede bevestiging
   (dubbel klikken, herstart) kan niet: er is geen route om hetzelfde bericht nog eens te verzenden.
4. **Uitkomst.** De desktop legt vast wat er gebeurde (`leg_indiening_uitkomst_vast`): status, kenmerk
   van Digipoort en bewijzen (onwijzigbaar, met SHA-256), in één transactie met een auditregel. Gaat er
   iets mis tussen bevestigen en vastleggen (certificaat onleesbaar, geen netwerk, crash), dan staat de
   indiening op `onbekend` of blijft zij `bevestigd`: beide betekenen "niet zeker" en geen van beide
   verzendt automatisch opnieuw.

### 2.2 Statusmachine

`voorbereid → bevestigd → {aangeleverd, ontvangen, afgekeurd, onbekend}`; `aangeleverd → {ontvangen,
afgekeurd, onbekend}`; `onbekend → {aangeleverd, ontvangen, afgekeurd}`. Nooit terug naar `voorbereid` of
`bevestigd`; `ontvangen` en `afgekeurd` zijn definitief. Dezelfde overgangen staan in
`boekhoud_core::aangifte_indiening::IndieningStatus::mag_naar` én in triggers in migratie 240, zodat
een fout in de applicatie geen stap kan overslaan. Een indiening wordt pas `ontvangen` als er minstens één
vastgelegd bewijs is (trigger). Het bericht, de SHA-256 en de kenmerken zijn na het aanmaken onwijzigbaar;
bewijzen kunnen niet worden gewijzigd of verwijderd; een bevestigde indiening kan niet worden verwijderd
(bewaarplicht art. 52 AWR).

| Status | Betekenis | Wanneer |
|---|---|---|
| `voorbereid` | Klaargezet, niets verzonden | na klaarzetten |
| `bevestigd` | Een mens bevestigde; verzending loopt of is onzeker | na bevestigen |
| `aangeleverd` | Digipoort nam het bericht aan en gaf een kenmerk (`aanleverResponse`) | **geen** bewijs dat de Belastingdienst het aannam |
| `ontvangen` | De uitvragende partij valideerde het bericht (statuscode 500) | alleen met bewijs |
| `afgekeurd` | SOAP-fault van de aanleveraar, of een foutstatus (bijv. 311, 510) | met reden |
| `onbekend` | Time-out, netwerkfout, fault van de dienst zelf, onleesbaar antwoord | nooit succes |

### 2.3 Het WUS-koppelvlak (`crates/boekhoud-indiening/src/wus.rs`)

Alles letterlijk uit het officiële pakket v1.2 (WSDL's `Aanleverservice_…_v1.2_prod.wsdl` en
`Statusinformatieservice_…`, `digipoort-koppelvlak-1.2.xsd`, `Koppelvlakbeschrijving WUS 2.0 Bedrijven_v1.2.pdf`
hoofdstuk 5, voorbeeldberichten):

| Onderdeel | Waarde | Bron in het pakket |
|---|---|---|
| Envelop | SOAP 1.1, `http://schemas.xmlsoap.org/soap/envelope/` | WSDL `soap11:binding`; koppelvlakbeschrijving §6.2 |
| Namespace koppelvlak | `http://logius.nl/digipoort/koppelvlakservices/1.2/` | XSD `targetNamespace` |
| `SOAPAction` en `wsa:Action` aanleveren | `http://logius.nl/digipoort/wus/2.0/aanleverservice/1.2/AanleverService/aanleverenRequest` | WSDL `soap11:operation soapAction` |
| `SOAPAction` en `wsa:Action` status | `http://logius.nl/digipoort/wus/2.0/statusinformatieservice/1.2/StatusinformatieService/getStatussenProcesRequest` | WSDL Statusinformatieservice |
| Aanleververzoek | `aanleverRequest`: `berichtsoort`, `aanleverkenmerk`, `identiteitBelanghebbende` (`nummer`, `type`), `rolBelanghebbende`, optioneel ontvanger en `autorisatieAdres`, `berichtInhoud` (`mimeType`, `bestandsnaam`, `inhoud` base64) in de volgorde van de XSD | XSD |
| Lengtes | berichtsoort 80, aanleverkenmerk 40, nummer 35, type 20, rol 40, mimeType 255, bestandsnaam 80, inhoud 20.971.520 base64-tekens | XSD `maxLength` |
| WS-Security | `BinarySecurityToken` (X509v3, Base64Binary), `ds:Signature` met exc-c14n, digest **SHA-1**, handtekening **RSA-SHA1**, over `Timestamp`, alle `wsa`-elementen en de `Body`; `wsu:Timestamp` met `Created` (verplicht) en `Expires` | WSDL-documentatie; koppelvlakbeschrijving §5.1 |
| WS-Addressing | `To` = endpoint, `Action`, `MessageID`, `ReplyTo` = anonymous | WSDL-documentatie |
| Transport | TLS met clientcertificaat (PKIoverheid) | koppelvlakbeschrijving §1.2.1 |
| Antwoord | `aanleverResponse` met `kenmerk`; fouten als SOAP-fault met `foutcode`/`foutbeschrijving` (`ALS100`…`ALS400`) | XSD; [Statussen en foutcodes](https://www.logius.nl/domeinen/gegevensuitwisseling/digipoort/documentatie/statussen-en-foutcodes-digipoort) |
| Status | `getStatussenProces(kenmerk)` → `StatusResultaat` (`statuscode`, `tijdstempelStatus`, `statusomschrijving`, `statusFoutcode`, `statusdetails`) | XSD, voorbeeldresponse |

**Eerlijk over de uitvoering.** De envelop is zelf opgebouwd; de ondertekende onderdelen staan in exclusieve
canonieke vorm in de tekst. Bewezen: (a) 19 unit- en wiremock-tests, waaronder dat elke digest
de SHA-1 is van het element zoals het in de envelop staat en dat de RSA-SHA1-handtekening met de publieke
sleutel van het certificaat controleert; (b) een **onafhankelijke** controle met libxml2/lxml
(`exclusive=True`): alle zes digests en de canonieke `SignedInfo` waren gelijk aan wat de crate schreef
(uitgevoerd op 09-11-2026, eenmalig, niet als testbestand opgenomen omdat het een extern programma vraagt).
**Niet bewezen:** dat Digipoort de envelop accepteert; dat de nieuwe Digipoort v1.2 ongewijzigd
gebruikt; dat de SOAPAction met aanhalingstekens (SOAP 1.1-conventie) is wat de server verwacht; MTOM en de
"enveloping signature" om de berichtinhoud (optioneel per berichtsoort, voor de Belastingdienst niet
vastgesteld); SHA-1/RSA-SHA1 is wat het koppelvlak voorschrijft, maar SHA-1 is cryptografisch verouderd (zie §5).

**De handtekening van Digipoort in het antwoord** (`wus_handtekening.rs`, DIGIPOORT-10). Het koppelvlak
schrijft voor dat Digipoort het antwoord ondertekent (SOAP-faults niet). De app controleert dat (1) elke
`ds:Reference` naar precies één element met dat `wsu:Id` wijst en de SHA-1-digest klopt, (2) de
RSA-SHA1-handtekening over de canonieke `SignedInfo` klopt met de sleutel uit het `BinarySecurityToken`,
(3) `Body`, `MessageID`, `RelatesTo` en `Timestamp` ondertekend zijn en `RelatesTo` ons `MessageID` is, en
leest daarna **alleen uit de ondertekende `Body`** (geen XML signature wrapping). Een antwoord dat dit niet
doorstaat is `onbekend`, nooit `aangeleverd`. **Wat dit niet bewijst:** dat het certificaat van Digipoort is.
Zonder keten tot een PKIoverheid-root en zonder het OIN van Digipoort (beide `ONBEKEND`) bewijst een geldige
handtekening alleen dat het antwoord door de houder van *een* sleutel is ondertekend die in het token zit; de
TLS-verbinding is de binding aan Digipoort. De app legt de SHA-256 en de naam van het ondertekenende
certificaat als bewijs vast met de zin dat de keten niet is vastgesteld. De canonicalisatie is getoetst met
(a) de vier ongewijzigde onderdelen van het officiële voorbeeldantwoord van Logius en (b) een document met
libxml2/lxml berekende canonieke vormen (`tests/fixtures/wus/c14n_*`). De officiële voorbeeldantwoorden van
Logius zijn voor publicatie bewerkt (digests en handtekening kloppen niet) en worden daarom terecht niet vertrouwd.

## 3. Wat er ontbreekt (`ONBEKEND` of niet gebouwd) en wat dat betekent

| Punt | Gevolg |
|---|---|
| Endpoints van de nieuwe Digipoort (test en productie) | Geen verbinding mogelijk; de app blokkeert met een duidelijke reden. Stap 4 in §4. |
| SBR/XBRL-generatie voor de btw-aangifte en de opgaaf ICP | Gebouwd in `boekhoud-core::btw_xbrl` (NT20, Belastingdienst-release 20251210.b) en aangesloten op *Indienen* (`bereid_xbrl_indiening_voor`: concept, bedragen uit de kern, het bericht wordt onwijzigbaar bewaard). **Niet gedaan:** validatie van het gegenereerde bericht tegen de XSD of taxonomie van de Belastingdienst (Digipoort voert zelf filing rules uit); het vroegste inzenddatum-controlepunt BR-BD-03.2.04 is niet in de blokkades opgenomen; het OSWO-relatienummer van de softwareleverancier moet in de bouw staan. |
| Berichtsoort `ICP`, identiteittype en rol voor de Belastingdienst | De gebruiker stelt ze in; de app weigert te verzenden zolang ze ontbreken. |
| Welk PKIoverheid-type Digipoort nu accepteert (G3 of G4) | Zie §1; vraag aan Logius vóór aanschaf. |
| Keten en OIN van het ondertekenende certificaat van Digipoort | De handtekening in het antwoord wordt gecontroleerd (§2.3), maar dat het certificaat van Digipoort is, niet. De serverketen van de TLS-verbinding beoordeelt het platform (op Windows het certificaatarchief) of de instelbare extra root (`BOEKHOUDER_DIGIPOORT_TLS_ROOT`). |
| Dat code 500 de bevestiging van de Belastingdienst is | Tot dat bekend is, eindigt een indiening op `aangeleverd` met de ruwe statusregels als bewijs. |
| Vennootschapsbelasting (VPB) | Alleen voorbereid (soort `vpb` bestaat in de statusmachine); de aangifte Vpb is niet gebouwd. |
| De dienst van de operator | Gebouwd (`server/intermediair`, §7), niet uitgerold en niet tegen de echte Digipoort getest; het kanaal staat in de app uit tot de build een adres kent (`BOEKHOUDER_INTERMEDIAIR_URL`). |
| Verse tweede factor (TOTP) vóór het verzenden | Gebouwd (INDIEN-NW-5): bij een aan grendel en de instelling *Verse code per handeling* voor *Btw-aangifte* is een verse code naast de bevestiging verplicht. Standaard staat de instelling uit. |
| MySQL-migratie 240 | Niet tegen een echte MySQL uitgevoerd. |
| Windows-runtime, sleutelkluis, echte certificaten | Niet uitgevoerd (de sessie draaide op Linux). |

## 4. Stappen naar productie

1. **PKIoverheid-servicescertificaat aanschaffen** (G4, circa € 245 per jaar volgens de operator). Kies bij
   een certificaatverstrekker (TSP) het type uit de vertaaltabel *Welk type certificaat heb ik nodig?* van Logius
   voor "mTLS voor SBR en Digipoort". Het certificaat moet het **OIN** van de organisatie dragen (afgeleid van het
   KvK-nummer). Vraag aan Logius (Digipoortaansluitteam@Logius.nl) of Digipoort op dit moment G3 of G4 accepteert.
   [Logius, PKIoverheid aanschaffen](https://www.logius.nl/diensten/pkioverheid/aanschaffen/);
   [vertaaltabel](https://www.logius.nl/english/pkioverheid/new-generation-pkioverheid-certificates).
2. **Aansluiten bij Logius.** Digipoort aanvragen of wijzigen
   ([Logius, Digipoort aanvragen of wijzigen](https://www.logius.nl/onze-dienstverlening/gegevensuitwisseling/digipoort/aanvragen-wijzigen));
   de aansluitprocedure loopt via technische test, ketentest en productie
   ([Aansluiten op Digipoort](https://www.logius.nl/sites/default/files/bestanden/website/Aansluiten%20op%20Digipoort.pdf)).
   Voor een softwareleverancier: ook de gebruiksvoorwaarden WUS voor bedrijven
   ([Logius](https://www.logius.nl/domeinen/gegevensuitwisseling/digipoort/documentatie/gebruiksvoorwaarden-digipoort-wus-bedrijven)).
3. **Toestemming en machtiging.** Een echte verbinding vraagt toestemming van Logius (INDIEN-NW-3). Voor een
   aangifte namens een klant (intermediair, accountant) is een machtiging nodig (Machtigen & Mededelen; de
   precieze vorm per berichtsoort staat in de ODB-documentatie en is niet vastgesteld). Voor de eigen aangifte van
   de ondernemer volstaat het certificaat op zijn eigen OIN, voor zover de Belastingdienst dat accepteert (`ONBEKEND`).
4. **Testomgeving.** Vraag de adressen van de *nieuwe* Digipoort (PreProductie en Productie) uit de
   [Aansluit Suite Digipoort](https://aansluiten.procesinfrastructuur.nl/) (nieuwe Digipoort → migratie) en een
   testcertificaat ([Logius, G4-testcertificaten](https://www.logius.nl/english/pkioverheid/new-generation-pkioverheid-certificates)).
   Stel de adressen in bij *Indienen → Instellingen aanpassen*. Zet de vertrouwensrelatie (root- en
   intermediate-certificaten van PKIoverheid en van Digipoort) in het Windows-certificaatarchief en open de
   firewall naar het Digipoort-IP-adres op poort 443 (Logius, migratie, stap 1 en 3).
5. **Berichtgegevens vaststellen.** Berichtsoort (btw: het officiële voorbeeld gebruikt `Omzetbelasting`; ICP:
   `ONBEKEND`), identiteittype en rol uit de documentatie van de Belastingdienst
   ([ODB](https://odb.belastingdienst.nl/), [Belastingdienst, SBR](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/intermediairs/aangifte_doen/standard_business_reporting)).
6. **SBR-bericht maken.** Een XBRL-instantie volgens de Nederlandse Taxonomie van het jaar; de app kan die nu
   klaarzetten, niet genereren. Dit is het grootste ontbrekende stuk (§3).
7. **Eerste proef in de testomgeving**, met een testcertificaat en zonder echte aangifte. Controleer in de
   audit: aanlevering → kenmerk → `getStatussenProces` → statuscodes. Leg de uitkomst vast in `VOORTGANG.md`; pas
   daarna mag het woord "getest" voor Digipoort worden gebruikt.
8. **Productie**: dezelfde stappen met het productiecertificaat en de productieadressen. De deadline van de
   Belastingdienst: 1 december 2026 voor het uitzetten van de oude Digipoort (zie §1).
9. **Daarna**: de G1/G3-deadline november 2028 volgen; het certificaat vóór het verlopen vernieuwen (de app
   waarschuwt 60 dagen vooraf).

## 5. Bijzonderheden, risico's en review-punten

* **Nieuwe afhankelijkheid** `rsa` 0.10.0 (RustCrypto) in `boekhoud-indiening`, voor RSA-SHA1 (PKCS#1 v1.5):
  `ring` en `aws-lc-rs` ondertekenen niet met SHA-1. Versie 0.10 is gekozen omdat 0.9 de bekende
  timing-kwetsbaarheid RUSTSEC-2023-0071 (Marvin) heeft zonder gepubliceerde oplossing; de lokale
  ondertekening zonder orakel is daar in elk geval niet kwetsbaar voor. **Een sceptische review van deze
  nieuwe afhankelijkheid is nog niet gedaan** (CLAUDE.md §0.9 punt 7); levenscyclus, onderhoud en licentie zijn niet
  uitgebreid onderzocht.
* **SHA-1** is wat het koppelvlak voorschrijft (WSDL-documentatie, koppelvlakbeschrijving 5.1). De app kiest het
  niet; zodra Logius een sterker algoritme voorschrijft volgt de app dat.
* **Het certificaat staat samen met de sleutel in de sleutelkluis** (zie §2.4). Bestaande middelen hebben
  nog alleen de sleutel in de kluis; zij krijgen certificaat en sleutel samen bij de eerstvolgende keer dat de
  gebruiker het certificaat kiest. Tot dan meldt het verzenden dat het certificaat niet in de kluis staat.
* **Geen automatische herhaling.** Na `bevestigd` of `onbekend` verzendt de app nooit opnieuw; de gebruiker
  vraagt eerst de status op of zet een nieuwe indiening klaar.
* **Privacy.** Het bericht staat in de versleutelde lokale database en gaat bij het verzenden naar Digipoort
  (of de dienst van de operator). Het auditlog bewaart de handeling, de SHA-256 en het kenmerk, niet de inhoud.

## 5a. De envelopgegevens vallen onder de bevestiging (DIGIPOORT-8)

De gebruiker bevestigt niet alleen de bytes van het bericht maar ook de gegevens waarmee ze worden aangeleverd.
Bij het klaarzetten legt de app deze onwijzigbaar vast als JSON met SHA-256 (`indiening.envelop_gegevens`):
kanaal, het gekozen certificaat met zijn vingerafdruk, de identiteit van de belanghebbende (nummer en type),
de rol, de berichtsoort, de adressen van Digipoort en bij het praktijkkanaal de machtiging. Het
bevestigvenster toont ze. Bij het bevestigen, nogmaals vlak vóór het vrijgeven en bij het opvragen van de
status geldt het vastgelegde; wijken instelling of certificaat in de kluis af, dan blokkeert de app met de
melding de aangifte opnieuw klaar te zetten.

## 7. De dienst van de operator (INDIEN-NW-6)

`server/intermediair` (plain PHP 8.3; zie `server/intermediair/README.md` voor het contract, de installatie en de
tests). De desktop stuurt de ruwe bytes met de envelopgegevens als koppen (`X-Berichtsoort`,
`X-Belanghebbende-Nummer`, `-Type`, `X-Rol-Belanghebbende`, `X-Aanleverkenmerk`; `Transport::indienen_met_koppen`
laat alleen die vijf toe) en een bearer-token; de dienst bouwt en ondertekent de WUS-envelop met het certificaat
van de operator, levert aan, controleert de handtekening van het antwoord en geeft kenmerk en status terug. Zij
rekent niet en wijzigt het bericht niet, levert nooit twee keer aan met dezelfde idempotentiesleutel en meldt
nooit "ontvangen". Certificaat en sleutel staan buiten de webroot (sleutel `0600`), nooit in de repository of een
database. De adressen komen uit `BOEKHOUD_INTERMEDIAIR_OMGEVING` (`preproductie` of `productie`, de adressen van het
pakket v1.2) of uit eigen adressen; zonder een van beide start de dienst niet. Het statusverzoek neemt
`BOEKHOUD_INTERMEDIAIR_AUTORISATIEADRES` mee: volgens de servicebeschrijving (Aanleveren §3.3.11) en de XSD is het
autorisatieadres verplicht zodra de belanghebbende niet de opvrager is, en dat is bij de intermediair altijd zo; de
waarde is `ONBEKEND` (§9, vraag 12). **Niet getest tegen de echte Digipoort** (geen certificaat); PHPUnit is niet
gebruikt: de tests zijn twee scripts zonder Composer (de dienst is zonder Composer opgezet, zoals `server/koppel`).

## 8. Indienen als intermediair namens de klant (INDIEN-NW-7)

**Wat de bronnen zeggen** (Logius, onderzoek 09-11-2026; geen aparte bron-URL per bewering vastgelegd, zie de
aansluitpagina's in §4): een intermediair dient in met zijn eigen PKIoverheid-certificaat; de klant geeft zijn
intermediair een **machtiging in het Machtigingenregister van Digipoort** (per type bericht en per jaar, door de
klant in te trekken); een nieuw certificaat van de intermediair vraagt nieuwe machtigingen. De exacte identiteit en
rol van de intermediair in het bericht (identiteittype/rol `Intermediair`, BSN of RSIN van de belastingplichtige
tegenover het certificaat van de intermediair) staan in de ODB-documentatie en zijn **niet vastgesteld**
(`ONBEKEND`, §9): de gebruiker stelt ze in, de app vult ze niet in.

**Wat de app doet.** Het certificaat van de praktijk staat in de sleutelkluis; de database bewaart alleen de
openbare gegevens (`praktijk_aangiftemiddel`, alleen in de SQLite van de professional). Per administratie en
stroom kiest de gebruiker welk certificaat geldt (`indiening_stroom_middel`); voor de Belastingdienst bepaalt
het kanaal in de instelling het certificaat. Het kanaal *Certificaat van de praktijk* vraagt de praktijkmodus en
een **geldige vastgelegde machtiging** voor de soort aangifte op de dag van verzenden; zonder die vastlegging, na
intrekking, na afloop of voor een andere soort blokkeert de app. De machtiging en het certificaat staan in de
onwijzigbare envelop van de indiening (wie namens wie). Dit is een **administratieve** vastlegging en geen
vervanging van het Machtigingenregister.

## 9. Te vragen aan Logius en de Belastingdienst

| # | Vraag | Waarom |
|---|---|---|
| 1 | Zijn `preprod-dgp.procesinfrastructuur.nl` en `dgp.procesinfrastructuur.nl` (pakket v1.2, ODB 17-11-2026) de adressen van de **nieuwe** Digipoort, of gelden andere adressen uit de Aansluit Suite? Welk productieadres geldt na 01-12-2026: `dgp` (pakket v1.2) of `dgp2` (aansluitformulier 2016)? Zie *Adressen per omgeving*. | de omgeving uit het pakket is alleen expliciet te kiezen; geen standaardwaarde |
| 2 | Is WUS 2.0 v1.2 (namespaces, `wsa:Action`, `SOAPAction`) ongewijzigd op de nieuwe Digipoort, en zijn de "verschillen in aanleveren en ondertekenen" uit de ODB-melding van invloed? | de app volgt v1.2 letterlijk |
| 3 | Berichtsoort van de **opgaaf ICP** | alleen die van de btw-aangifte (`Omzetbelasting`) staat in het officiële voorbeeld |
| 4 | Identiteittype en rol voor een belanghebbende (BSN/RSIN/fiscaal nummer) en voor een **intermediair** in het bericht | bepaalt de envelop bij indienen namens een klant |
| 5 | Betekent statuscode **500** de bevestiging van de Belastingdienst? | tot dan eindigt een indiening op `aangeleverd` |
| 6 | Accepteert de nieuwe Digipoort G3 én G4 (antwoord operator: ja) en tot wanneer G3? | de datum in de waarschuwing mag alleen met een officiële bron |
| 7 | Het OIN en de PKIoverheid-keten van het ondertekenende certificaat van Digipoort, en de vingerafdrukken van de roots (cert.pkioverheid.nl) | maakt het mogelijk de handtekening van het antwoord aan Digipoort te binden (WIP-2) |
| 8 | De precieze eisen aan een **machtiging** van een klant aan een intermediair (per berichtsoort, per jaar, via het Machtigingenregister) en of een certificaat op OIN van de praktijk volstaat | bepaalt of de vastlegging in de app volstaat als voorwaarde |
| 9 | Welke Digipoort-stromen voor **KvK-deponering** en voor UWV/CBS bestaan, met welke berichtsoorten | alleen de keuze van het certificaat per stroom is gebouwd |
| 10 | Het vroegste inzenddatum-controlepunt (BR-BD-03.2.04) en het OSWO-relatienummer van de softwareleverancier | voor de SBR-berichten |
| 11 | **Aan de operator:** mag een van buiten geïmporteerd SBR-bericht via de app worden ingediend (nu: alleen downloaden; DIGIPOORT-11)? Komt er een apart praktijkrecht in de rechtenmatrix? | besluiten, geen vraag aan Logius |
| 12 | Berichtsoort, identiteittype en rol voor de **loonaangifte** (aangifte loonheffingen) op de nieuwe Digipoort | de app vult ze niet in (K4-4); zonder berichtsoort blokkeert het verzenden |
| 13 | Welk **autorisatieAdres** moet de intermediair meegeven bij `getStatussenProces` voor een belanghebbende die niet de opvrager is (het voorbeeld van het pakket gebruikt `http://geenausp.nl`; de betekenis staat niet in het pakket)? | zonder het verplichte adres weigert Digipoort het statusverzoek mogelijk; de app vult het niet zelf in |

## 10. De loonaangifte via dezelfde route (K4-1 t/m K4-5, 15-11-2026)

**Status: GEBOUWD tot aan de grens van wat zonder aansluiting kan, `NIET GETEST` tegen de echte dienst.**

- **Klaarzetten.** Op *Salaris > Loonaangifte* staat na het opstellen van een aangifte zonder blokkerende bevinding
  (status *klaar*) de kaart *Indienen via Digipoort*. De knop *Klaarzetten voor Digipoort* stuurt het XML-bericht dat
  het scherm net van de app kreeg naar `Praktijk::bereid_loonaangifte_indiening_voor`. Die vergelijkt de SHA-256 met
  `collectief.xmlSha256` van de vastgelegde aangifte en weigert elk ander bericht; daarna gelden de stappen van §2.1
  ongewijzigd (soort `loon`, berichtvorm `loonaangifte_xml`, onwijzigbaar bewaard).
- **Envelop.** De envelop draagt het loonheffingennummer en het type identiteit van de inhoudingsplichtige en de
  berichtsoort voor de loonaangifte uit de instelling (K4-4), niet het omzetbelastingnummer. Staat er een
  loonheffingennummer in de instelling, dan moet het gelijk zijn aan `<LhNr>` in het bericht.
- **Rechten.** *Salaris — Loonaangifte* met de salariscontrole en de stap-omhoog (K4-2, K4-3). De lijst op *Indienen*
  toont een loonindiening alleen aan wie de loonaangifte mag lezen.
- **Na de verzending.** Heeft Digipoort de aangifte aangenomen (`aangeleverd` of `ontvangen`), dan kan de gebruiker op
  *Salaris > Loonaangifte* vastleggen dat zij *via Digipoort* is ingediend (K4-5); eerder weigert de app.
- **Transport.** WUS (eigen of praktijkcertificaat) met MIME `application/xml`; via de dienst van de operator als
  `IndieningSoort::Loonheffing` met inhoudstype XML.
- **Niet gedaan.** Validatie van het bericht tegen het XSD van de Belastingdienst buiten de controles van
  `boekhoud-loon`; een echte aanlevering; de berichtsoort en rol (`ONBEKEND`, vraag 12 in §9); de KvK-deponering
  (geen XBRL-generator, MVP-61 B3 t/m B11).

## 6. Tests (uitgevoerd in de sessie van 09-11-2026, Linux)

Zie `VOORTGANG.md` §4.140-DIGIPOORT voor de commando's en aantallen.

## Adressen per omgeving (besluit operator 18-11-2026, ODB-3)

Alle adressen zijn alleen te gebruiken na een expliciete keuze (`BOEKHOUD_INTERMEDIAIR_OMGEVING`, `WusConfig::uit_pakket_v1_2`); er is geen standaardwaarde.

| Omgeving | Aanleverservice / Statusinformatieservice | Bron en datum | Status |
|---|---|---|---|
| Pre-productie | `https://preprod-dgp.procesinfrastructuur.nl/wus/2.0/{aanleverservice,statusinformatieservice}/1.2` | WSDL's `…_preprod.wsdl` van het pakket WUS 2.0 voor bedrijven v1.2 (levering operator 17-11-2026; releasenotes: laatste update 28-08-2019) | adres `GEVERIFIEERD` tegen het pakket; nieuwe Digipoort `ONBEKEND` |
| Aansluit Suite (Logius) | `https://cs-bedrijven.procesinfrastructuur.nl/cpl/{aanleverservice,statusinformatieservice}/1.2` | WSDL's `…-cs-bedrijven.wsdl` en formulier *Technische gegevens formulier (bedrijven)* van 8 juni 2016, aansluitpakket DWT (levering operator 18-11-2026). Clientcertificaat: Logius-testcertificaat of PKIoverheid. Geen productie | adres `GEVERIFIEERD` tegen de WSDL's; geldigheid in 2026 `ONBEKEND` (formulier van 2016) |
| Productie, volgens het pakket v1.2 | `https://dgp.procesinfrastructuur.nl/wus/2.0/{aanleverservice,statusinformatieservice}/1.2` | WSDL's `…_prod.wsdl` van het pakket v1.2 (17-11-2026) | adres `GEVERIFIEERD` tegen het pakket; nieuwe Digipoort `ONBEKEND` |
| Productie, volgens het aansluitformulier | `https://dgp2.procesinfrastructuur.nl/wus/2.0/{aanleverservice,statusinformatieservice}/1.2` | formulier van 8 juni 2016 (aansluitpakket DWT); alleen als tekst van het formulier gelezen, geen WSDL | `ONBEKEND` of dit nog geldt |

**Tegenstrijdigheid, open:** het pakket v1.2 noemt voor productie `dgp`, het formulier van 2016 `dgp2`. Welk adres geldt na de
uitschakeling van de oude Digipoort op 01-12-2026, is uit deze bronnen niet vast te stellen (`ONBEKEND`; vraag 1 hierboven). De
bestaande `productie`-adressen (`dgp`) zijn niet gewijzigd. Beide hosts gelden als productie: `server/intermediair` vraagt voor
beide `BOEKHOUD_INTERMEDIAIR_PRODUCTIE_BEVESTIGD=1` (`Config::PRODUCTIE_HOSTS`).
