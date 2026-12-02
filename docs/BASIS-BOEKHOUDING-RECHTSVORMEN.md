# Basisboekhouding per rechtsvorm — zzp, vof en bv

| Veld | Waarde |
|---|---|
| Status | **GESCHREVEN en gedeeltelijk gebouwd** (24-10-2026). De matrix is tegen de broncode en de bestaande tests gecontroleerd; de in deze sessie uitgevoerde controles staan in §8 |
| Datum | 24-10-2026 |
| Vraag | Is alle **basisfunctionaliteit** voor de boekhouding van een Nederlandse eenmanszaak (zzp), vof en bv gebouwd? Wat ontbreekt, wat is nu toegevoegd en hoeveel werk resteert voor de geavanceerde functies? |
| Scope | Boekhouden en de fiscale jaarcyclus. Niet: salarisverwerking, chat, mobiele app, backend, marketing |
| Bronnen | `FUNCTIONEEL-DESIGN.md` §5 en §12, `docs/ROUTE-1.0.md` §5.5, `docs/VOF-FUNCTIONEEL-ONTWERP.md`, `docs/BEKENDE-BEPERKINGEN.md`, `docs/handleiding/HANDLEIDING.md`, de broncode en de tests |

**Leeswijzer bij de statussen.**

| Status | Betekenis |
|---|---|
| **JA** | De handeling kan end-to-end in de app worden uitgevoerd en is met een test of een eerdere runtimecontrole aantoonbaar |
| **JA, VIA MEMORIAAL** | De app kan het niet als gerichte functie, maar de gebruiker kan de juiste boeking zelf maken zonder iets te omzeilen |
| **DEELS** | Een deel ontbreekt (bijvoorbeeld wel boeken, geen berekening of geen overzicht) |
| **NEE** | Niet gebouwd |

Een **JA, VIA MEMORIAAL** is voor de basisboekhouding acceptabel zolang de boeking fiscaal juist is en
de app de gebruiker niet op een verkeerd spoor zet. Het is geen volledige functie; het staat daarom
ook in de lijst met resterend werk.

---

## 1. Conclusie

De **basisboekhouding is voor alle drie de rechtsvormen grotendeels gebouwd**. Een zzp'er, een vof en
een bv kunnen een volledig boekjaar doorlopen: inrichten, openingsbalans, relaties, verkoop- en
inkoopfacturen, bank en kas, memoriaal, btw, vaste activa, perioden sluiten, jaarafsluiting, balans,
winst-en-verliesrekening, back-up en export. Dat is met de jaarcyclustest per rechtsvorm
(`crates/boekhoud-app/src/tests_jaarcyclus.rs`) en eerder met de gebouwde Windows-app aangetoond.

De belangrijkste **basisgaten** waren:

1. **Bv-onboarding richtte standaard het smalle schema in.** De keuze *simpel* gaf geen
   `2460 Resultaat boekjaar`, `2450`, `8900` (last Vpb) en de rekening-courant DGA. De gebruiker
   moest dat zelf ontdekken en alsnog de MKB-uitbreiding inrichten. **Opgelost in deze sessie**
   (§4).
2. **Openstaande posten van vóór de start** (debiteuren en crediteuren) kunnen nog niet als beginpost
   per relatie worden vastgelegd en afgeletterd (V208). Het saldo kan wel in de openingsbalans; de
   facturen staan dan niet in Debiteuren/Crediteuren. **Niet opgelost**; zie §5. Dit is het enige
   basisgat dat een gewone startende ondernemer direct raakt.
3. **Een vof heeft geen meegeleverde verzamelrekening** voor het te verdelen resultaat. De gebruiker
   maakt die zelf aan. Dat is bewust: een RGS-code voor die rekening is niet vastgesteld. **Niet
   opgelost**; zie §5.
4. **De bv heeft geen aandeelhoudersregister en geen gerichte winstbestemming of dividendflow.** Dat
   kan via memoriaal, maar is voor een bv geen volledige basisfunctie. **Gedeeltelijk opgelost**
   (betere uitleg en schema); de rest staat in §5 en §6.

Voor de **geavanceerde** functies (jaarrekening, SBR-deponering, Vpb-aangifte, dividendbelasting,
rekening-courant DGA, KOR-berekening, vreemde valuta, voorraad, uren- en rittenregistratie,
loonintegratie, e-facturatie, PSD2) geldt: zij zijn niet nodig om een kloppende basisboekhouding te
voeren, maar zij zijn nodig voor volledige fiscale afhandeling en voor pariteit met de markt. De
inspanning staat per functie in §6.

---

## 2. Basisfunctionaliteit die voor alle drie de rechtsvormen geldt

| # | Functie | Status | Bewijs / waar |
|---|---|---|---|
| B01 | Administratie aanmaken, rechtsvorm kiezen, startdatum en btw-tijdvak | **JA** | `AdministratieFormulier.tsx`; `Praktijk::maak_administratie`; app-tests |
| B02 | Rekeningschema inrichten (basis, MKB, vennoten) | **JA** | `RekeningschemaPagina.tsx`; `richt_rekeningschema_in`; `tests_rekeningen.rs` |
| B03 | Openingsbalans als eerste boeking, sluitend, zonder btw | **JA** | `OpeningsbalansPagina.tsx`; `tests_openingsbalans.rs` |
| B04 | Relaties (klanten en leveranciers) | **JA** | `RelatiesPagina.tsx`; `verkoop.rs`; relatie-tests |
| B05 | Verkoopfacturen, creditfacturen, afdruk/PDF | **JA** | `FacturenPagina.tsx`, `FactuurDocument.tsx`; `factuur.rs` |
| B06 | Offertes en omzetten naar factuurconcept | **JA** | `OffertesPagina.tsx`; `offerte.rs` |
| B07 | Inkoopfacturen, bonnen, origineel document, creditnota | **JA** | `InkoopPagina.tsx`; `inkoop.rs` |
| B08 | Bankrekeningen, CAMT.053/MT940/MT942/ING-CSV-import | **JA** | `BankImportPagina.tsx`; `boekhoud-bank`; `tests_bank.rs`. CAMT.053 is de geteste route; MT940, MT942 en ING-CSV zijn in de documentatie `TE VALIDEREN` (zie `BEKENDE-BEPERKINGEN.md` §4) |
| B09 | Bankmutatie boeken, splitsen, koppelen aan factuur, ongedaan maken | **JA** | `BankMutatieVerwerking.tsx`; `tests_bankverwerking.rs` |
| B10 | Eén betaling voor meerdere facturen en overbetaling | **JA** | `tests_betaling.rs`; V087 |
| B11 | Kasontvangsten en -uitgaven met btw per regel | **JA** | `KasPagina.tsx`; `tests_kas.rs` |
| B12 | Memoriaal, concepten en eigen sjablonen | **JA** | `BoekenPagina.tsx`; `memoriaal.rs`; V058 |
| B13 | Boekingen tegenboeken en corrigeren | **JA** | `storneer`; grootboek-tests |
| B14 | Btw-codes met geldigheidsdatum en btw-aangifte (concept, export) | **JA** | `BtwAangiftePagina.tsx`; `btw_aangifte.rs`; 21-puntencontrole |
| B15 | Btw-totaal 5a − 5b, btw-overzicht en zelf ingediend vastleggen | **JA** | V090/V096/V202; `tests_btw.rs` |
| B16 | ICP-opgaaf en VIES-controle vastleggen | **JA** | `BtwIcpTabel.tsx`; `vies_controle.rs` |
| B17 | Vaste activa, afschrijving, btw-herziening, KIA-indicatie | **JA** | `VasteActivaPagina.tsx`; `tests_activa.rs` |
| B18 | Proefbalans, balans, winst-en-verliesrekening, journaal, rekeningkaart | **JA** | `Rapportage`-pagina's; `rapportage.rs` |
| B19 | Debiteuren, crediteuren en ouderdomsanalyse | **JA** | `DebiteurenPagina.tsx`, `CrediteurenPagina.tsx` |
| B20 | Betalingsherinnering en aanmaning vastleggen met brief | **JA** | `herinnering.rs`; `BriefEditor.tsx` |
| B21 | Perioden sluiten, jaarwerkcontrole, boekjaar afsluiten | **JA** | `PeriodenPagina.tsx`; `tests_jaarafsluiting.rs` |
| B22 | Back-up, herstel, volledige export, archiveren | **JA** | `BackupPagina.tsx`; `tests_backup.rs` |
| B23 | Rechten per rol en auditregel bij schrijven | **JA** | `toegang.rs`; `RECHTEN-MATRIX.md` |
| B24 | Jaarcyclus per rechtsvorm als integratietest | **JA** | `tests_jaarcyclus.rs` (zzp, vof, bv) |

---

## 3. Per rechtsvorm

### 3.1 Eenmanszaak / zzp

| Functie | Status | Toelichting |
|---|---|---|
| Privé-opnamen en -stortingen boeken | **JA** | Via de bank of memoriaal op `3000` (en `3010`/`3020`); de handleiding §3.7 beschrijft het |
| Eigen vermogen en privé-saldo zien | **DEELS** | De balans toont `3000`; er is geen apart *kapitaalverloop privé* zoals bij de vof. Boeken kan volledig |
| Jaarafsluiting naar `3000` | **JA** | Voorselectie uit de rechtsvorm; V052 |
| Winst uit onderneming en ondernemersaftrek | **JA** | *Fiscale winstberekening (indicatie)*: zelfstandigenaftrek, startersaftrek, MKB-winstvrijstelling, urencriterium, KIA-indicatie; `winstoverzicht.rs` |
| IB-aangifte (box 1, 2, 3, eigen woning, aftrek) | **JA** | `IbWizardPagina.tsx`; `ib_box1.rs`, `ib_box2.rs`, `ib_box3.rs`, `ib_eigen_woning.rs`, `ib_aftrek.rs`; indienen is menselijk |
| Urenregistratie voor het urencriterium | **NEE** | De gebruiker vult het totaal aantal uren per jaar in de winstberekening in; er is geen urenregistratie met bewijs per dag/week |
| KOR daadwerkelijk toepassen en bewaken | **DEELS** | KOR is een kenmerk met uitleg; de app berekent de KOR niet en bewaakt de omzetgrens niet. Boeken zonder btw kan wel |
| Jaarrekening volgens wettelijke indeling | **NEE** | Niet verplicht voor een eenmanszaak; de balans en W&V volstaan voor de basis |

**Oordeel:** de basisboekhouding van een zzp is **compleet** voor het voeren van de administratie en
de IB-aangifte. De twee gaten (urenregistratie, KOR-bewaking) zijn voor de basis niet blokkerend,
maar wel fiscaal relevant.

### 3.2 Vennootschap onder firma (vof)

| Functie | Status | Toelichting |
|---|---|---|
| Vennoten vastleggen met kapitaal- en privérekeningen | **JA** | `VennotenPagina.tsx`; `vof.rs`; migratie 036; V150 |
| Verdeelsleutel met voorafverdeling en aparte verliessleutel | **JA** | `VofVerdelingKaart.tsx`; `tests_vof.rs` |
| Resultaat verdelen als memoriaal met bevestiging en correctie | **JA** | `voorstel_vof_jaarboeking` / `boek_vof_jaarboeking` |
| Kapitaalverloop per vennoot | **JA** | `KapitaalverloopPagina.tsx`; export |
| Jaarafsluiting naar een verzamelrekening | **DEELS** | De app weigert terecht een vennootrekening, maar de seed bevat **geen** verzamelrekening; de gebruiker maakt die zelf aan. Een RGS-code is niet vastgesteld |
| Winstaandeel per vennoot voor de IB | **JA** | *Fiscale winstberekening* per vennoot; `winstoverzicht.rs` |
| Btw, facturen, bank, inkoop, activa | **JA** | Zelfde routes als bij de zzp |
| Aandeel per vennoot in de aangifte IB | **JA, VIA MEMORIAAL/HANDMATIG** | De wizard toont het aandeel; elke vennoot dient de eigen aangifte in |

**Oordeel:** de vof-basis is **compleet**, met één gebruiksonvriendelijk gat: het ontbreken van een
meegeleverde verzamelrekening. Dat is een bewuste blokkade (geen verzonnen RGS-code), geen fout.

### 3.3 Besloten vennootschap (bv en eenpersoons-bv)

| Functie | Status | Toelichting |
|---|---|---|
| Gestort kapitaal en agio | **JA** | `2410` en `2411` in het basisschema |
| Resultaat boekjaar en winstreserve | **JA** | `2460` en `2450` via de MKB-uitbreiding; sinds deze sessie richt een bv die automatisch mee in |
| Jaarafsluiting naar `2460` | **JA** | Voorselectie bij bv/eenpersoons-bv; V052 |
| Bestemming na het AVA-besluit | **JA, VIA MEMORIAAL** | `2460` naar `2420`/`2450`; de app legt het uit, doet het niet |
| Vpb-indicatie en voorstel last Vpb | **JA** | `winstoverzicht.rs`; voorstel `8900` aan `2230` als concept; bedrag door de gebruiker bevestigd |
| Vpb-aangifte | **NEE** | Geen officiële aangifte, geen verliesverrekening, geen latente belastingen |
| Dividend en dividendbelasting | **NEE** | Geen berekening, geen 15%-inhouding, geen "te betalen dividend"-rekening, geen aandeelhoudersregister. Alleen via memoriaal |
| Rekening-courant DGA | **DEELS** | `1240` (vordering) en `2300` (schuld) bestaan; geen gericht overzicht, geen rente- of excessberekening |
| Aandeelhoudersregister (art. 2:85 BW) | **NEE** | Niet aanwezig |
| Jaarrekening volgens wettelijke indeling | **NEE** | Alleen balans en W&V; geen model D/I, geen toelichting, geen PDF |
| Deponering bij KVK (SBR/XBRL) | **NEE** | Niet aanwezig |
| Btw, facturen, bank, inkoop, activa, loon | **JA** | Loon is een aparte crate; de koppeling met de boekhouding ontbreekt |

**Oordeel:** de bv-basis is **bijna compleet**. Wat een bv extra nodig heeft ten opzichte van de
zzp — kapitaal, resultaat boekjaar, Vpb-indicatie — is gebouwd. Wat nog ontbreekt is de **wettelijke
jaarrekening**, het **aandeelhoudersregister** en een **gerichte dividend-/DGA-flow**. Die staan in
§5 en §6.

---

## 4. Wat in deze sessie is gebouwd

### 4.1 Een bv krijgt de MKB-uitbreiding automatisch

**Probleem.** Koos de gebruiker bij het aanmaken van een bv de omvang *simpel* (de standaard), dan
richtte de app alleen het basisschema in. Daarin staat wel `2410`/`2411`/`2420`, maar **niet**
`2460 Resultaat boekjaar`, `2450`, `8900` (last Vpb) en de DGA-rekeningen. De jaarafsluiting kon dan
niet naar de gebruikelijke resultaatrekening en de gebruiker kreeg pas bij het afsluiten een melding.

**Wijziging.**

- `crates/boekhoud-app/src/inrichting.rs`: een kapitaalvennootschap (`bv`, `eenpersoons_bv`, `nv`)
  krijgt altijd de MKB-uitbreiding, ook bij *simpel*. De samenvatting zegt dan *volledig*, zodat de
  gebruiker ziet wat er gebeurt.
- Een nieuw aandachtspunt noemt `2410`, `2411`, `2450`, `2460`, `8900`/`2230` en zegt eerlijk dat de
  bestemming, de Vpb en het dividend via memoriaal gaan en dat de app geen Vpb-aangifte doet en geen
  dividendbelasting berekent.
- `crates/boekhoud-app/src/boeken.rs`: richt een bv of nv het schema **zonder** MKB in, dan geeft de
  app een waarschuwing (geen blokkade) die uitlegt wat er ontbreekt en dat de gebruiker alsnog kan
  bijwerken.
- `crates/boekhoud-app/src/praktijk.rs`: de hulpfunctie `is_kapitaalvennootschap`.
- Een **vof** krijgt bij het inrichten de uitleg dat zij zelf een verzamelrekening voor het te
  verdelen resultaat aanmaakt (passief, RGS-code die met `BEiv` begint).
- De onjuiste waarschuwing over de **ondernemersaftrek bij een eenpersoons-bv** is verwijderd; die
  aftrek geldt alleen voor een eenmanszaak.

**Tests.**

- `inrichting::tests::kapitaalvennootschap_krijgt_de_mkb_uitbreiding_ook_bij_simpel`
- `inrichting::tests::alleen_een_eenmanszaak_krijgt_de_ondernemersaftrek_uitleg`
- `inrichting::tests::een_vof_krijgt_de_uitleg_over_een_eigen_verzamelrekening`
- `tests_rekeningen::een_bv_zonder_mkb_krijgt_een_waarschuwing_bij_het_inrichten`

### 4.2 Documentatie

- Dit document.
- `docs/BEKENDE-BEPERKINGEN.md` §5: de verouderde tekst "het programma berekent geen Vpb" is
  gecorrigeerd naar de werkelijke stand (indicatie en voorstel wel, aangifte niet).
- `docs/handleiding/HANDLEIDING.md` §3.7: de bv-uitleg noemt de automatische MKB-uitbreiding en het
  onderscheid tussen de indicatie en de aangifte.
- `VOORTGANG.md`: logregel voor deze levering.

---

## 5. Resterende basisgaten (aan te bevelen vóór een release)

| # | Gat | Waarom basis | Status | Benodigd werk | Schatting |
|---|---|---|---|---|---|
| 1 | **Openstaande posten van vóór de start** (V208) | Een startende ondernemer heeft vaak al debiteuren en crediteuren. Het saldo staat wel in de openingsbalans, maar de facturen niet in Debiteuren/Crediteuren; een betaling kan niet worden afgeletterd | **OPEN**, besluit BV59 genomen | Datamodel beginpost per relatie, koppeling met bankbetaling zonder dubbele journaalpost, scherm, rechten, audit, tests, migratie | **5–8 werkdagen** |
| 2 | **Verzamelrekening vof in de seed** | Zonder die rekening kan een vof de jaarafsluiting niet afronden zonder zelf een rekening aan te maken | **OPEN**, wacht op een RGS-besluit | Onderzoek naar de juiste RGS-code (of bewust een eigen code), seed-rij, migratie, tests | **1–2 werkdagen** na besluit |
| 3 | **KOR toepassen en bewaken** | Een zzp onder de KOR mag geen btw op de factuur zetten en geen voorbelasting aftrekken; de app alleen waarschuwen is niet genoeg | **DEELS** | Verkoopcode forceren, inkoopaftrek blokkeren, omzetgrens bewaken, aangiftegedrag, tests | **4–6 werkdagen** |
| 4 | **Aandeelhoudersregister bv** | Wettelijke verplichting (art. 2:85 BW), nodig voor dividend en eigenaarschap | **NEE** | Datamodel, scherm, rechten, audit, export, tests | **3–5 werkdagen** |
| 5 | **Gerichte winstbestemming bv** | Na de AVA moet het resultaat naar reserves of dividend; nu alleen via memoriaal | **DEELS** | Voorstel uit `2460`, bevestiging, memoriaal, uitleg, tests | **2–4 werkdagen** |
| 6 | **Urenregistratie zzp** | Het urencriterium bepaalt de zelfstandigenaftrek; een ingevuld totaal is niet te onderbouwen | **NEE** | Registratie per dag/week, rapport, koppeling met de winstberekening | **4–6 werkdagen** |

Punt 1 is het enige dat een gewone starter direct blokkeert. Punt 2 is technisch klein maar mag niet
worden opgelost met een verzonnen RGS-code (G4). Punt 3 is fiscaal relevant maar de bestaande
besluiten (RA-05, S04) geven de regels al; het is vooral bouwwerk. Punt 4 en 5 horen bij een
volwaardige bv en kunnen desnoods met de hand worden bijgehouden; punt 6 is voor de IB-aangifte.

---

## 6. Geavanceerde functies: wat ontbreekt en hoeveel werk het is

De schattingen zijn **indicatief** (één ervaren ontwikkelaar, inclusief tests, documentatie en
Nederlandse foutpaden, exclusief wachttijd op een besluit of externe partij). Zij zijn geen
toezegging en niet in deze sessie gemeten.

| # | Functie | Huidige stand | Wat nog moet | Schatting | Afhankelijkheid |
|---|---|---|---|---|---|
| A01 | **Jaarrekening wettelijke indeling** (V147) | Niet gebouwd; alleen balans en W&V | Modellen D en I, postenmapping, toelichting, PDF, controles, tests | **15–20 dagen** | Besluiten JR-01…JR-15 zijn genomen; RGS-herstel (taak 54) |
| A02 | **SBR/XBRL-deponering** (V149) | Niet gebouwd | Taxonomieversie, mapping, validatie, bestand, route naar KVK | **15–25 dagen** | Formaat en taxonomie zijn `ONBEKEND`; onderzoek taak 52 |
| A03 | **Vpb-aangifte** | Indicatie en voorstel last Vpb bestaan | Officiële aangiftegegevens, verliesverrekening, latente belastingen, validatie, export | **10–15 dagen** | Geen aangifteformaat in de repository; fiscaal onderzoek |
| A04 | **Dividend en dividendbelasting** | Niet gebouwd | Aandeelhoudersregister, dividendbesluit, 15%-inhouding, "te betalen dividend", aangifte, betaling | **5–8 dagen** | Besluit over tarief/tijdstip en een rekening met RGS-code (taak 56) |
| A05 | **Rekening-courant DGA** | Alleen de rekeningen `1240`/`2300` | Overzicht, rente, excessregeling, signalering, memoriaalvoorstel | **4–6 dagen** | Fiscale regels voor rente en excess zijn niet in `data/` vastgelegd |
| A06 | **Openstaande posten bij start** (V208) | Niet gebouwd | Zie §5 punt 1 | **5–8 dagen** | Besluit BV59 is genomen |
| A07 | **Boekjaar anders dan kalenderjaar** (V061) | Alleen kalendermaanden | Gebroken boekjaar, 13 perioden, 52/53 weken, btw-tijdvakken | **6–10 dagen** | Besluiten BJ-01…BJ-08; 52/53 weken alleen voor rechtspersonen |
| A08 | **Vreemde valuta en koersverschillen** (V137) | Alleen euro | Valuta per factuur, koersdag, omrekening, koersverschil, rapportage | **10–15 dagen** | Productbesluit |
| A09 | **Voorraadwaardering** (V138) | Niet gebouwd | Artikelen, FIFO/gemiddelde kostprijs, voorraadmutaties, inkoopwaarde, rapportage | **15–20 dagen** | Toegestane methoden (BV28) |
| A10 | **Uren- en rittenregistratie** (V124) | Niet gebouwd | Uren per project/dag, ritten met kenteken en adressen, rapport, koppeling met IB | **5–8 dagen per onderdeel** | Eisen rittenregistratie (BV56) |
| A11 | **Loonadministratie in de boekhouding** | `boekhoud-loon` rekent, maar is niet aangesloten | Loonjournaalposten, loonheffing, premies, loonstrook, koppeling | **10–15 dagen** | Ontwerp salaris; geen scherm |
| A12 | **E-factuur UBL/Peppol** (V071) | UBL-bibliotheek bestaat, geen aanroeper | Verzenden, ontvangen, status, Peppol-koppeling | **6–10 dagen** | Kanaal- en providerbesluit |
| A13 | **PSD2-bankkoppeling** (Q4) | Alleen bestandsimport | Partnerkeuze, consent, token, camt-verwerking, herautorisatie | **12–20 dagen** | Partnerkeuze en contract |
| A14 | **Dagboeken en eigen nummering** (V060) | Memoriaal met één reeks | Dagboeken, nummering, overzichten | **5–8 dagen** | Indeling staat in geen bron (BV07) |
| A15 | **Kostprijsplaatsen en projecten als dimensie** (V135) | Niet gebouwd | Dimensie op boekingsregels, rapportage | **8–12 dagen** | Datamodel op onwijzigbare regels |
| A16 | **Kasstroomoverzicht** (V148) | Niet gebouwd | Indeling, berekening, rapport | **4–6 dagen** | Besluit R2-JR-08 |
| A17 | **Consolidatie** (V151) | Niet gebouwd | Groepsstructuur, eliminaties, geconsolideerde cijfers | **10–15 dagen** | Niet beschreven in het functioneel ontwerp |
| A18 | **Open API, OAuth en webhooks** (V174) | Niet gebouwd | API, sleutels, scopes, documentatie | **15–25 dagen** | Productbesluit over local-first |
| A19 | **Autopilot** (V172) | Niet gebouwd | Grenzen, voorstellen, akkoord, audit | **20+ dagen** | Besluit operator over de uitzondering op I6 |
| A20 | **Jaarrekening publiceren en bewaren** | Niet gebouwd | Onderdeel van A01/A02 | **inbegrepen** | — |

### 6.1 Wat "klaar" betekent per categorie

- **Jaarrekening en deponering (A01/A02):** pas klaar als een gegenereerd bestand door de
  Nederlandse Taxonomie en door de KVK-controle komt, met een test tegen de officiële XSD. Zonder
  die externe validatie is het een concept, geen deponering.
- **Vpb en dividend (A03/A04):** pas klaar als de berekening tegen de officiële tarieven en
  aangiftegegevens is getest en de gebruiker altijd zelf bevestigt (I7). Een indicatie is geen
  aangifte.
- **KOR (basisgat 3):** pas klaar als de app de KOR aan de bronkant afdwingt (geen btw op de
  factuur, geen voorbelasting) en de omzetgrens bewaakt, met een test per grensgeval.
- **Openstaande posten (basisgat 1):** pas klaar als een beginpost zonder dubbele journaalpost kan
  worden afgeletterd en de totalen aansluiten op `1200`/`2000`.

---

## 7. Hoeveel meer moet er nog gebeuren?

| Blok | Omvang | Opmerking |
|---|---|---|
| Basisfunctionaliteit (B01–B24) | **circa 95%** (schatting) | Alles wat een ondernemer dagelijks nodig heeft, is gebouwd en getest |
| Basisgaten (§5) | **15–27 werkdagen** | Vooral V208 (5–8), KOR (4–6), urenregistratie (4–6), aandeelhoudersregister (3–5), winstbestemming (2–4) || Belangrijkste geavanceerde blokken (A01–A05) | **50–70 werkdagen** | Jaarrekening, SBR, Vpb, dividend, DGA |
| Overige geavanceerde blokken (A06–A20) | **120–180 werkdagen** | Valuta, voorraad, loon, e-facturatie, PSD2, API, autopilot |
| **Totaal na de basis** | **ruwweg 6–9 maanden** | Eén ontwikkelaar, inclusief testen en documentatie; sterk afhankelijk van externe besluiten en koppelingen |

Deze getallen zijn een **planduiding**, geen meting. De werkelijke doorlooptijd wordt vooral bepaald
door de punten die op een besluit wachten: RGS-code voor de vof-verzamelrekening, het SBR-formaat,
het dividendtarief/tijdstip en de PSD2-partner.

---

## 8. Verificatie in deze sessie

**Uitgevoerd (Windows, 24-10-2026):**

- `cargo test -p boekhoud-core --lib` — **478 geslaagd, 0 mislukt**.
- `cargo test -p boekhoud-app --lib inrichting` — **11 geslaagd, 0 mislukt**.
- `cargo test -p boekhoud-app --lib een_bv_zonder_mkb` — **1 geslaagd**.
- `cargo test -p boekhoud-app --lib` — **350 geslaagd, 0 mislukt** (inclusief de vier nieuwe tests).
- `cargo clippy -p boekhoud-app --all-targets -- -D warnings` — schoon.
- `cargo fmt --all --check` — schoon.

**Niet uitgevoerd in deze sessie:**

- `cargo test --workspace --no-fail-fast` (de volledige workspace).
- `cargo clippy --workspace --all-targets -- -D warnings`.
- `pnpm -r typecheck`, `lint`, `test` en `build`.
- Playwright en de runtimecontrole met de gebouwde Windows-app.
- MySQL en de features `sqlcipher`, `relay` en `mysql`.

**Gevolg.** De uitspraken over de *bestaande* functionaliteit in §2 en §3 berusten op de broncode en
de bestaande tests, niet op een nieuwe volledige poortrun. Waar een functie alleen met een eerdere
runtimecontrole is aangetoond, staat dat erbij. De nieuwe wijziging is met gerichte tests aangetoond;
de volledige poortrun moet vóór een release opnieuw worden gedaan.

---

## 9. Bronnen en verwante documenten

- [`FUNCTIONEEL-DESIGN.md`](../FUNCTIONEEL-DESIGN.md) §5 (modules), §7 (datamodel), §12 (roadmap)
- [`docs/ROUTE-1.0.md`](ROUTE-1.0.md) §5.5 (golf 0: basisboekhouding per rechtsvorm)
- [`docs/VOF-FUNCTIONEEL-ONTWERP.md`](VOF-FUNCTIONEEL-ONTWERP.md)
- [`docs/BEKENDE-BEPERKINGEN.md`](BEKENDE-BEPERKINGEN.md)
- [`docs/handleiding/HANDLEIDING.md`](handleiding/HANDLEIDING.md) §3.7
- [`docs/BESLUITEN-FISCAAL.md`](BESLUITEN-FISCAAL.md) (RA-05, RA-32, RA-39…RA-47, VOF-01…VOF-05)
- [`docs/BESLUITEN.md`](BESLUITEN.md) (BV58–BV60, MVP-1, MVP-3, MVP-9)
- [`docs/IB-PROGRAMMA.md`](IB-PROGRAMMA.md)
- [`docs/WERKVOORRAAD.md`](WERKVOORRAAD.md)
