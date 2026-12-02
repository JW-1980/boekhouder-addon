# Functioneel ontwerp — privé-belastingaangifte (inkomstenbelasting)

**Status:** `ONTWERP` · **Datum:** 21-10-2026 · **Eigenaar:** regisseur (gemachtigd door de operator, zie `docs/BESLUITEN.md` §19b)
**Scope:** de aangifte inkomstenbelasting (IB) van de natuurlijke persoon, inclusief de ondernemersdelen die uit
de administratie(s) van deze software komen. Dit document gaat alleen over de IB; aanpalende
onderwerpen hebben een **eigen** ontwerp en zijn niet uitgesloten van het product (besluiten PART-1, PART-5,
PART-13): toeslagen (`docs/TOESLAGEN-FUNCTIONEEL-ONTWERP.md`), erf- en schenkbelasting
(`docs/ERF-SCHENK-FUNCTIONEEL-ONTWERP.md`), fiscale partners (`docs/FISCAAL-PARTNER-FUNCTIONEEL-ONTWERP.md`).
De vennootschapsbelasting volgt de fiscale winstberekening en krijgt een eigen ontwerp.

Dit document beschrijft **gedrag**, niet de implementatie. Waar een fiscale waarde nodig is, staat de bron
of de status `TE VALIDEREN`/`ONBEKEND`; er wordt niets verzonnen (Chapter 1 §1.3 G4, Chapter 9).

---

## 1. Doel en probleem

Een ondernemer die aangifte inkomstenbelasting doet, moet nu drie werelden samenbrengen:

1. zijn **privéleven** (loon, uitkering, pensioen, eigen woning, partner, vermogen, aftrekposten);
2. zijn **onderneming** (winst, urencriterium, ondernemersaftrek, investeringen, stakingswinst);
3. de **vooraf ingevulde gegevens (VIA)** van de Belastingdienst.

De eerste twee kunnen wij grotendeels zelf berekenen; de derde kan de Belastingdienst alleen leveren aan
software die via Digipoort is aangesloten en waarvoor de klant een machtiging heeft afgegeven. Deze software
is local-first en heeft in release 1.0 geen Digipoort-aansluiting. Het ontwerp lost dat op met **twee
indienroutes** en een **eerlijke scheiding** tussen wat wij weten, wat de gebruiker aanlevert en wat de
Belastingdienst al weet.

**Doel:** de gebruiker doorloopt één wizard, ziet per veld waar de waarde vandaan komt, krijgt de berekening
en de controle vóór verzending, en houdt de regie over het indienen (I7). De aangifte is **100% voorbereid**
wanneer alle bronnen beschikbaar zijn; zonder Digipoort is zij **100% voorbereid en kopieerbaar**, maar dient
de gebruiker zelf in via Mijn Belastingdienst.

**Niet-doel:** de aangifte automatisch indienen zonder menselijke bevestiging; DigiD-imitatie; het schrapen
van Mijn Belastingdienst; het opslaan van DigiD-inloggegevens.

---

## 2. Onderzochte feiten (met bron)

| # | Feit | Bron | Status |
|---|---|---|---|
| O1 | Een ondernemer voor de IB **moet** digitaal aangifte doen: via Mijn Belastingdienst, met fiscale software, of via een fiscaal intermediair | [Belastingdienst — Aangifte IB voor ondernemers](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/inkomstenbelasting/inkomstenbelasting_voor_ondernemers/aangifte_inkomstenbelasting_voor_ondernemers) | `GEVERIFIEERD` (letterlijk) |
| O2 | De VIA is alleen bruikbaar met **SBR-geschikte** aangifte- en administratiesoftware; de klant moet per klant en per jaar toestemming geven; de klant stuurt het activeringsformulier **binnen 13 weken** terug (letterlijk op de bronpagina); sinds 1-9-2021 bestaat een doorlopende machtiging | [Belastingdienst — VIA voor intermediairs](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/intermediairs/aangifte_doen/gegevens_vooraf_ingevulde_aangifte/gegevens_vooraf_ingevulde+aangifte_voor_intermediairs), [registraties aanvragen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/intermediairs/aangifte_doen/gegevens_vooraf_ingevulde_aangifte/hoe_registraties_gegevens_vooraf_ingevulde_aangifte_aanvragen) | `GEVERIFIEERD` (letterlijk) |
| O3 | Voor SBR is een **PKIoverheid services servercertificaat** nodig; de aanvraag gebeurt met een OIN | [Belastingdienst — Aansluiten op SBR](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/intermediairs/aangifte_doen/standard_business_reporting/aansluiten_op_sbr_wat_moet_u_doen/aansluiten_op_sbr_wat_moet_u_doen), [SBR-NL — certificaten](https://www.sbr-nl.nl/werken-met-sbr/aan-de-slag/certificaten) | `GEVERIFIEERD` |
| O4 | De berichtuitwisseling met de Belastingdienst loopt via **Digipoort**; specificaties, dialoogmodellen, testvoorzieningen (VTS) en de Aansluit Suite staan bij het ODB | [ODB — leeswijzer productoverzicht](https://odb.belastingdienst.nl/leeswijzer-productoverzicht/) | `GEVERIFIEERD` |
| O5 | Digipoort is vernieuwd; sinds 1-11-2025 konden gebruikers overstappen. De **oude WUS-omgeving wordt voor de Belastingdienst op 1-12-2026 uitgezet**; berichten via de oude omgeving worden daarna niet meer aangenomen | [Logius — Digipoort](https://www.logius.nl/onze-dienstverlening/gegevensuitwisseling/digipoort) | `GEVERIFIEERD` |
| O6 | De Nederlandse Taxonomie (XBRL) is de basis voor de berichten aan de Belastingdienst; de Belastingdienst publiceert eigen taxonomie-onderdeel | [ODB — leeswijzer](https://odb.belastingdienst.nl/leeswijzer-productoverzicht/) | `GEVERIFIEERD` |
| O7 | Met een aangiftebrief geldt de datum in die brief (meestal **1 mei** van het volgende jaar); **zonder brief vóór 14 juli** (correctie review 30-11-2026, Belastingdienst-pagina *Aangifte doen*, inkomstenbelasting); C12 gebruikt daarom de datum uit de brief als invoer, standaard 1 mei; uitstel kan tot 1 september; fiscaal dienstverleners gebruiken de becon-regeling met een inleverschema | [Belastingdienst — uitstel](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/themaoverstijgend/programmas_en_formulieren/aanvraag-uitstel-aangifte-inkomstenbelasting), [becon-uitstel](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/intermediairs/aangifte_doen/uitstel-aanvragen-voor-fiscaal-dienstverleners-becon-uitstel/uitstel-aanvragen-voor-fiscaal-dienstverleners-becon-uitstel) | `GEVERIFIEERD` |
| O8 | Box 3 2026: heffingsvrij vermogen € 59.357 (€ 118.714 met partner), tarief 36%, overige bezittingen 6,00% (definitief), spaargeld 1,28% en schulden 2,70% (voorlopig), schuldendrempel € 3.800 | [Belastingdienst — box 3 2026](https://www.belastingdienst.nl/wps/wcm/connect/nl/box-3/content/berekening-box-3-inkomen-2026) | `GEVERIFIEERD`, maar **voorlopig** waar genoemd |
| O9 | De VIA bevat onder meer loon, WOZ-waarde, hypotheekgegevens en banksaldi | [Belastingdienst — VIA voor intermediairs](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/intermediairs/aangifte_doen/gegevens_vooraf_ingevulde_aangifte/gegevens_vooraf_ingevulde+aangifte_voor_intermediairs) | `GEVERIFIEERD` |
| O10 | De **G1 Private- en G3-certificaten van PKIoverheid vervallen uiterlijk 12-11-2028**; zonder tijdige overstap naar **G4** werken de veilige verbindingen met DigiD, Digipoort en SBR na november 2028 niet meer. Of Digipoort of SBR zelf een opvolger krijgt, is niet vastgesteld | [Logius — overstappen op G4](https://www.logius.nl/onze-dienstverlening/toegang/pkioverheid), [Logius — nieuwe generatie PKIoverheid-certificaten](https://www.logius.nl/actueel/nieuwe-generatie-pkioverheid-certificaten) | `GEVERIFIEERD` (G4-verval); opvolger `ONBEKEND` |
| O11 | Box 1 2026 (niet-AOW): schijven tot en met € 38.883 en € 78.426; tarieven 35,75%, 37,56% en 49,50% | [Belastingdienst - Box 1](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/inkomstenbelasting/heffingskortingen_boxen_tarieven/boxen_en_tarieven/box_1/box_1) | GEVERIFIEERD |
| O12 | Heffingskortingen 2026: algemene heffingskorting € 3.115 met 6,398% afbouw vanaf € 29.736; arbeidskorting in vijf tariefdelen; IACK 11,45% met maximum € 3.032 | [Belastingdienst - Voorlopige aanslag 2026](https://www.belastingdienst.nl/wps/wcm/connect/nl/voorlopige-aanslag/content/voorlopige-aanslag-tarieven-en-heffingskortingen) | GEVERIFIEERD |
| O13 | Box 2 2026: tot € 68.843 24,5%, daarboven 31% | [Belastingdienst - Box 2](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/inkomstenbelasting/heffingskortingen_boxen_tarieven/boxen_en_tarieven/box_2/box_2) | GEVERIFIEERD |
| O14 | AOW 2026: schijf tot € 41.123 tegen 17,85%; algemene heffingskorting € 1.556 met 3,195% afbouw; ouderenkorting € 2.067 met 15% afbouw boven € 46.002 | [Belastingdienst - algemene heffingskorting 2026](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/inkomstenbelasting/heffingskortingen_boxen_tarieven/heffingskortingen/algemene_heffingskorting/tabel-algemene-heffingskorting-2026) | GEVERIFIEERD |
| O15 | Giften 2026: drempel 1% (minimaal 60 euro), maximum 10%; periodiek maximum 1.500.000 euro; culturele ANBI 25% extra, maximaal 1.250 euro | [Belastingdienst - giften](https://www.belastingdienst.nl/wps/wcm/connect/nl/aftrek-en-kortingen/content/gift-aftrekken) | GEVERIFIEERD |
| O16 | Zorgkosten 2026: drempel 166/332 euro, 1,65%, daarna 848 euro + 5,75%; verhoging 40% of 113% tot een drempelinkomen van 41.123 euro | [Belastingdienst - drempel 2026](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/relatie_familie_en_gezondheid/gezondheid/aftrek_zorgkosten/hoe_berekent_u_uw_aftrek/drempelbedrag_berekenen/drempelbedrag-2026) | GEVERIFIEERD |
| O17 | Studie 2026: alleen de overgangsregeling voor een prestatiebeurs van voor 1 juli 2015; drempel 250 euro | [Belastingdienst - studiekosten 2026](https://www.belastingdienst.nl/wps/wcm/connect/fisin/fisin2026/aftrek_studiekosten) | GEVERIFIEERD |
| O18 | Partneralimentatie is aftrekbaar, kinderalimentatie niet; boven 78.426 euro geldt een aftrektarief van maximaal 37,56% | [Belastingdienst - alimentatie](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/relatie_familie_en_gezondheid/relatie/alimentatie/alimentatie) | GEVERIFIEERD |
| O19 | 30-jaarstermijn: vanaf het afsluiten van de lening; voor leningen van voor 1-1-2001 vanaf 1-1-2001; een verhoging krijgt een nieuwe termijn | [Belastingdienst - hypotheekrente](https://www.belastingdienst.nl/wps/wcm/connect/nl/koopwoning/content/hypotheekrente-aftrekken) | GEVERIFIEERD |
| O20 | Bijleenregeling: reserve = netto verkoopopbrengst min eigenwoningschuld; maximale eigenwoningschuld = aankoopprijs + kosten - reserve; aftrekbare rente naar verhouding; reserve vervalt na 3 jaar | [Belastingdienst - bijleenregeling](https://www.belastingdienst.nl/wps/wcm/connect/fisin/fisin2026/eigen_woning_met_overwaarde_verkocht) | GEVERIFIEERD |

**Conclusie uit O1–O5:** een ondernemer voor de IB moet digitaal aangifte doen, maar kan dat **niet** via
willekeurige software rechtstreeks bij de Belastingdienst. Dat kan alleen via (a) Mijn Belastingdienst met
DigiD, (b) een fiscaal intermediair met een PKIoverheid-certificaat, een Digipoort-aansluiting en een
machtiging per klant (per jaar of doorlopend), of (c) commerciële aangiftesoftware die zelf als intermediair
optreedt. Alles wat wij bouwen moet dus **de voorbereiding** perfect maken en het **indienen** als een aparte,
vervangbare laag behandelen.

---

## 3. Wat er al in de codebase zit

| Onderdeel | Bewijs | Hergebruik |
|---|---|---|
| Fiscale winstberekening (IB/Vpb-indicatie), inclusief markeringen en invoer | `crates/boekhoud-app/src/winstberekening.rs`, `apps/web/src/paginas/WinstberekeningPagina.tsx` | **Ja** — levert de winst uit onderneming per administratie |
| KIA-indicatie | `crates/boekhoud-core/src/kia.rs` | **Ja** |
| Vaste activa en afschrijvingen | `crates/boekhoud-core/src/vaste_activa.rs`, app + scherm | **Ja** — afschrijvingen en boekwaarde |
| Jaarafsluiting, balans, W&V, proefbalans | `crates/boekhoud-core`, `apps/web` | **Ja** — vermogen en resultaat |
| Urencriterium | **niet gevonden** in de code | **Nee** — nieuw |
| Ondernemersaftrek, MKB-winstvrijstelling, stakingswinst | **niet gevonden** als IB-rekenkern | **Nee** — nieuw |
| FOR (fiscale oudedagsreserve) | **niet van toepassing**: de FOR is vervallen voor boekjaren die aanvangen op of na 1-1-2023 ([FOR-1](BESLUITEN-FISCAAL.md#for-1)); alleen de afwikkeling van een bestaande FOR is een zelf-invulpost | **Nee** — geen berekening |
| Box 3 2026 | **bestaat**: rekenkern en rekenhulp-scherm (`ib_box3.rs`, `IbBox3Pagina.tsx`), inclusief tegenbewijs | **Ja** - vier officiële voorbeelden en een tegenbewijstest |
| Box 1 2026 (niet-AOW) | **bestaat als rekenkern** (`crates/boekhoud-core/src/ib_box1.rs`), zonder eigen scherm, gebruikt in de IB-wizard; algemene heffingskorting, arbeidskorting en IACK | **Ja** - zes tests, inclusief het officiële € 80.000-voorbeeld |
| Box 2 2026 | **bestaat als rekenkern** (`crates/boekhoud-core/src/ib_box2.rs`), zonder eigen scherm, gebruikt in de IB-wizard | **Ja** - drie tests, inclusief het € 70.000-voorbeeld |
| AOW/ouderenkorting | **bestaat in `ib_box1.rs`**, zonder eigen scherm, gebruikt in de IB-wizard | **Ja** - AOW-test met schijf en kortingen |
| Eigen woning 2026 | **bestaat als kern** (`ib_eigen_woning.rs`): forfait 0,35%, rente, Hillen en saldo; zonder eigen scherm, gebruikt in de IB-wizard | **Ja** - vier tests; 0,35% in plaats van het onjuiste 0,40% uit het ontwerpvoorbeeld |
| Partnerverdeling | **bestaat** (`crates/boekhoud-core/src/ib_partner.rs`), gebruikt door `crates/boekhoud-app/src/ib_berekeningen.rs` | **Ja** |
| Alleenstaande-ouderkorting | **bestaat niet meer**: sinds 2015 vervangen door de alleenstaande-ouderkop in het kindgebonden budget (Wet hervorming kindregelingen; bedrag 2026 € 3.416 volgens de Belastingdienst, *Berekening kindgebonden budget 2026*) | **Ja** - als toeslag in `toeslagen.rs`, niet als heffingskorting |
| IB-wizard (dertien stappen) | **bestaat** (`apps/web/src/paginas/IbWizardPagina.tsx`); de berekening loopt via `ib_berekeningen.rs` (box 1, 2, 3, eigen woning, aftrek en partnerverdeling) | **Ja** |
| VIA-import | **bestaat**: tekstimport (`apps/web/src/paginas/viaImport.ts`) en lokale PDF-lezing in de desktop (`apps/desktop/src-tauri/src/via.rs`) | **Ja** |
| Digipoort/SBR-client | **niet gevonden** | **Nee** — nieuw, gedeeld met de btw-aangifte |
| Autosave/kladblad | **niet gevonden** (zie `docs/AUTOSAVE-FUNCTIONEEL-ONTWERP.md`) | **Nee** — voorwaarde |
| RBAC | `crates/boekhoud-core/src/toegang.rs`, `data/rechten/rechtenmatrix.csv` | **Ja** — uitbreiden |
| Auditlog | `auditlog`, `auditlog_veld`, `crates/boekhoud-infra/src/toegang.rs` | **Ja** |
| VIA-PDF | `pdf-extract` + `acroform` in de desktop, lokaal | **Ja** - paginatekst en invulvelden; een scan zonder tekst valt terug op tekstplak |

**Belangrijk:** de fiscale winstberekening is een *indicatie* voor de IB/Vpb-aangifte, geen aangifte. De
uitkomst mag alleen als bron voor de IB worden gebruikt als de berekening compleet is (geen regel met
status *invoer nodig*, zie `docs/BESLUITEN.md` D-F2058) en de gebruiker de uitkomst bevestigt.

---

## 4. Indienroutes (het hart van het ontwerp)

De aangifte kent één **voorbereidingsproces** en drie **indienmethoden**. De methode is een eigenschap van
de aangifte, niet van het scherm.

| Route | Wat de app doet | Wat de gebruiker doet | Wanneer beschikbaar |
|---|---|---|---|
| **A. Zelf indienen (standaard)** | Stelt een **invulblad** samen: per box en per rubriek de waarde, met een kopieerbare samenvatting en een printbare PDF die de volgorde van Mijn Belastingdienst volgt | Logt zelf in met DigiD en neemt de waarden over; bevestigt daarna in de app dat de aangifte is ingediend (met datum en eventueel ontvangstnummer) | Altijd |
| **B. Digipoort met eigen certificaat** | Leest het PKIoverheid-**G4**-certificaat uit de Windows-certificaatopslag, bouwt het SBR-bericht, verstuurt het via de **nieuwe** Digipoort, leest de status en bewaart het verzendbewijs | Verleent een machtiging (per aangiftejaar of doorlopend) en bevestigt de verzending (I7) | Alleen als de administratie een **fiscaal dienstverlener** is met certificaat, OIN en een actieve machtiging |
| **C. Via een fiscaal intermediair** | Exporteert een **dossierpakket** (PDF + JSON + bijlagen) dat de accountant in zijn eigen pakket importeert | Levert het pakket aan bij de accountant | Altijd |

**Waarom geen route "wij dienen namens de gebruiker in" in release 1.0?** Dat zou betekenen dat deze
leverancier zelf intermediair wordt: PKIoverheid-certificaat, OIN, Digipoort-contract, machtigingenregister,
verwerkersovereenkomst en een cloudcomponent. Dat is in strijd met local-first en met §0.4 (geen
bedrijfsgegevens naar de backend). Het is een **strategisch besluit** dat de operator apart moet nemen; het
staat als open punt in §14. Route A blijft altijd werken, ook zonder internet.

**Digipoort-details (route B).** De koppeling wordt achter één trait gebouwd
(`AangifteVerzender`) zodat de IB en de btw dezelfde transportlaag gebruiken en een toekomstige opvolger van
Digipoort/SBR (O10) alleen die trait raakt. De client:

- gebruikt de **nieuwe** Digipoort-endpoints (O5), niet WUS; de migratie van WUS naar de nieuwe omgeving is
  een **harde mijlpaal vóór 1-12-2026**;
- eist een **G4**-certificaat (O10) en weigert een G1/G3-certificaat, ook als het nog geldig is;
- gebruikt mTLS met een **niet-exporteerbare** private sleutel uit de Windows-certificaatopslag (CNG/NCrypt);
  als de sleutel exporteerbaar is, weigert de client en legt uit waarom;
- valideert het **servercertificaat** (vertrouwde keten, hostnaam, PKIoverheid-policy) en controleert het
  **eigen** certificaat op intrekking (CRL/OCSP) vóór elke verzending;
- weigert een `http`-endpoint en een verlopen certificaat;
- verstuurt nooit zonder `bevestiging: true` (vergelijk `docs/API-ONTWERP.md`);
- doet **maximaal drie** pogingen met exponentiële backoff en een idempotentiesleutel, zodat een time-out
  geen dubbele aangifte oplevert;
- bewaart het volledige antwoord (ontvangstbevestiging, status, tijdstip) in `ib_indiening`;
- heeft een **teststand** tegen de VTS/Aansluit Suite (O4) en een productiestand;
- logt certificaatonderwerp en serienummer, **nooit** de private sleutel of het wachtwoord.

**De machtigingsketen.** Route B is alleen mogelijk als de belastingplichtige een machtiging heeft gegeven aan
de partij die indient. Die partij is de werkomgeving (of de leverancier, zie §14). De keten is:

1. de belastingplichtige machtigt de intermediair (DigiD of het formulier van de Belastingdienst);
2. de intermediair registreert de machtiging per klant en per aangiftejaar, of gebruikt een **doorlopende
   machtiging** (sinds 1-9-2021);
3. de registratie wordt actief met de activeringscode die de klant binnen 13 weken terugstuurt (O2);
4. de intermediair ziet en beëindigt de machtiging in het **Machtigingenregister Digipoort** van Logius
   (inloggen met eHerkenning op KVK-nummer of RSIN);
5. de app bewaart alleen het **bewijs** van de machtiging (datum, soort, referentie), nooit de DigiD- of
   eHerkenning-gegevens.

De app bouwt **geen** eigen machtigingsregister; zij toont de status en een link naar het register. Een
ontbrekende of verlopen machtiging is een **harde blokkade** voor route B en een waarschuwing voor route A.

---

## 5. Het wizardontwerp

Een wizard verlaagt de cognitieve last: de gebruiker beantwoordt één vraag per keer, ziet waarom de vraag
gesteld wordt en kan altijd terug. De wizard is **de standaard**, maar geen gevangenis: een "ervaren modus"
toont alle stappen als één lange pagina met dezelfde velden en dezelfde berekening.

### 5.1 Stappen

| Stap | Titel | Kernvraag | Bronnen |
|---|---|---|---|
| 0 | **Start** | Voor welk jaar, welke onderneming(en), alleen of met partner? | administraties, rechtsvorm |
| 1 | **Persoon** | Naam, geboortedatum, BSN, adres, burgerlijke staat, landsituatie | gebruiker; BSN gemaskeerd |
| 2 | **Partner** | Fiscale partner ja/nee, verdeling van inkomsten en aftrek | gebruiker |
| 3 | **Inkomen** | Loon, uitkering, pensioen, buitenlands inkomen, overige inkomsten | VIA of handmatig |
| 4 | **Eigen woning** | WOZ-waarde, hypotheek, rente, aflossing, Hillen, bijleenregeling; **aftrekvoorwaarden** (eigenwoningstatus, eigenwoningschuld), de **30-jaarstermijn** en het **negatieve saldo eigen woning** (onderdeel van box 1, geen aparte verliesbegrenzing, zie §7.2) | VIA of handmatig |
| 5 | **Onderneming** | Per administratie: winst, **urencriterium**, ondernemersaftrek, MKB-vrijstelling, investeringen, staking, afwikkeling van een bestaande FOR (zelf invullen) | **onze rekenkern**; FOR-afwikkeling zelf invullen |
| 6 | **Aanmerkelijk belang** | Aandelen, vervreemding, dividend | gebruiker |
| 7 | **Sparen en beleggen** | Bezittingen en schulden op 1 januari, peildatumarbitrage | bankmutaties, gebruiker |
| 8 | **Aftrekposten** | Giften, zorgkosten, lijfrente, studie, alimentatie | gebruiker |
| 9 | **Heffingskortingen** | Alg. heffingskorting, arbeidskorting, IACK, ouderen (de alleenstaande-ouderkorting bestaat sinds 2015 niet meer; zie de ALO-kop bij de toeslagen) | rekenkern |
| 10 | **Voorheffingen** | Ingehouden loonheffing, voorlopige aanslag, dividendbelasting | VIA of handmatig |
| 11 | **Controle** | 21-puntenachtige controle, vergelijking met vorig jaar, samenvatting per box | rekenkern |
| 12 | **Dien in** | Route A, B of C; bevestiging; ontvangstbewijs | gebruiker |

Elke stap heeft de toestanden **leeg, gedeeltelijk, compleet, aandacht nodig, fout, offline**. De wizard
telt **dertien stappen (0 t/m 12)**, waarvan stap 0 de start is; de voortgang toont "stap x van 12" voor de
inhoudelijke stappen en "Start" apart. De wizard
slaat na elke wijziging op (zie `docs/AUTOSAVE-FUNCTIONEEL-ONTWERP.md`) en hervat bij de eerste onvolledige
stap. Een stap mag worden overgeslagen als hij niet van toepassing is; de wizard toont dan "niet van
toepassing" met de reden, nooit een stille nul.

### 5.2 Per veld: herkomst en zekerheid

Elk veld toont één van deze labels:

- **Uit uw administratie** (met de naam van de administratie en de peildatum);
- **Vooraf ingevuld door de Belastingdienst** (alleen bij een geslaagde VIA-import, met datum);
- **Door u ingevuld**;
- **Berekend** (met een link naar de berekening);
- **Aanname** (met een uitleg en een knop om te wijzigen);
- **Onbekend** (het veld is leeg en de app vraagt erom; nooit een verzonnen waarde).

De gebruiker kan een bron altijd openen en overschrijven. Een overschrijving wordt als **afwijking** bewaard
met een reden, zodat de controle later kan uitleggen waarom de aangifte afwijkt van de VIA.

**Gebouwd (IB-5, 30-11-2026, besluit Q-ZES-1).** De herkomst per veld staat in de JSON van
`ib_aangifte.gegevens` als `herkomstVelden` (pad → `via`, `administratie`, `handmatig`, `gewijzigd_na_via`).
De VIA-import zet `via`, *Winst ophalen* zet `administratie`, een eigen wijziging `handmatig`, en een wijziging van
een VIA-veld `gewijzigd_na_via`. De wizard toont het label als hulptekst bij de twintig velden die de VIA kan
vullen. C06 waarschuwt na een gecontroleerde VIA met de **namen** (nooit de bedragen) van de velden die na de VIA
zijn gewijzigd. Nog niet gebouwd: de labels *Berekend*, *Aanname* en *Onbekend*, een reden per afwijking en de
naam van de administratie met peildatum.

### 5.3 Voortgang en hervatten

- De voortgang staat in `ib_aangifte_voortgang` (stap, laatste veld, tijdstip) en wordt bij elke wijziging
  bijgewerkt.
- Na een crash of stroomuitval opent de app met "U was bezig met de aangifte 2026, stap 5" en drie keuzes:
  doorgaan, naar het begin, of de kladversie verwijderen.
- Er is nooit meer dan één actieve kladversie per (administratie, jaar, gebruiker); een tweede wordt pas
  aangemaakt na expliciete bevestiging.

**Gebouwd (IB-3, IB-4, 30-11-2026).** De voortgang staat in `gegevens.stap` (er is geen tabel
`ib_aangifte_voortgang`, Q-ZES-1). Bij het openen van een lopend concept (stap > 0, niet ingediend) vraagt een
`Dialoog`: *Doorgaan waar u was* (naar de opgeslagen stap), *Opnieuw beginnen* (naar Start, de invoer blijft) of
*Concept verwijderen* (alleen met schrijfrecht op persoonsgegevens; daarna de bestaande bevestiging). De autosave
(900 ms) stuurt `autosave: true`: dan komt er geen auditregel `gewijzigd` en wordt een ongewijzigde inhoud niet
opnieuw geschreven. Expliciet bewaren, een stapwissel en *Later verder* schrijven wel een regel; `bsn_vastgelegd`
komt alleen bij een nieuw versleuteld BSN. **Bijgewerkt 30-11-2026 (IB-3, tak `zes2/undo-ib`):** een concept dat
nog niet is ingediend staat in *Onafgemaakt* (`klad_lijst`, regel *IB-aangifte <jaar>*, stap 1–13, route
`belasting/ib-aangifte?jaar=<jaar>`), alleen voor wie *IB — Aangifte opstellen* mag lezen; weggooien gaat via de
wizard, niet via de lijst (`magVerwijderen` is onwaar), en `vervaltUtc` is leeg omdat het concept niet vervalt.

---

## 6. 100% voorinvulling: wat kan, wat niet

De ambitie "100% vooraf ingevuld" is alleen haalbaar als alle bronnen beschikbaar zijn. De app maakt per
bron zichtbaar of hij is gebruikt.

| Bron | Wat wij kunnen vullen | Voorwaarde | Zekerheid |
|---|---|---|---|
| **Eigen administratie** | winst uit onderneming, omzet, kosten, afschrijvingen, boekwaarde, KIA, btw-saldo, privéopnamen | administratie is bijgewerkt en afgesloten | `HOOG` (onze eigen cijfers) |
| **Vaste activa** | afschrijving, restwaarde, desinvestering | activaregister | `HOOG` |
| **Salarisadministratie** (indien gebouwd) | loon, loonheffing, pensioenpremie | `boekhoud-loon` + loonjournaal | `HOOG` |
| **Bankmutaties** | saldi op 1 januari, rente, schulden | bankimport | `MIDDEL` (saldi kunnen onvolledig zijn) |
| **Facturen** | omzet per tarief, ICP, buitenland | verkoopfacturen | `HOOG` |
| **VIA via Digipoort** | loon, WOZ, hypotheek, banksaldi, pensioen, uitkeringen | certificaat + machtiging + SBR | `HOOG` |
| **VIA handmatig** | dezelfde velden | gebruiker downloadt het VIA-overzicht uit Mijn Belastingdienst en importeert de PDF of typt over | `MIDDEL` (overtypen) |
| **Voorlopige aanslag** | voorheffingen | gebruiker | `MIDDEL` |
| **Vorige aangifte** | terugkerende posten, partnergegevens | vorige aangifte in de app | `MIDDEL` (alleen als voorstel, nooit stil) |

**Wat wij nooit doen:** inloggen op Mijn Belastingdienst namens de gebruiker, DigiD-gegevens opslaan,
VIA-gegevens van iemand anders zonder machtiging ophalen, of een bron "aanvullen" met een aanname zonder
label.

**Praktische brug zonder Digipoort.** In Mijn Belastingdienst kan de burger zijn vooraf ingevulde gegevens
inzien en downloaden. De app ondersteunt:

1. **PDF-import** van dat overzicht in de desktop: lokaal met `pdf-extract` (paginatekst) en
   `acroform` (invulvelden), met een controle per veld; C06 waarschuwt zolang de VIA-gegevens niet
   zijn bevestigd. Een scan zonder tekst geeft een expliciete fout en verwijst naar tekstplak;
2. **plakken als tekst** (een vaste, gedocumenteerde volgorde) of een tekstbestand;
3. **handmatig** met een checklist per bron.

De import is een **voorstel**, geen waarheid: de controlelijst toont per overgenomen veld het bronlabel en
de waarde, en de gebruiker bevestigt de VIA-gegevens; C06 waarschuwt zolang dat niet is gebeurd. Het
bronbestand wordt nog niet als bijlage bij de aangifte bewaard.

---

## 7. Rekenmodel

De rekenkern is deterministisch, gebruikt `Decimal` (I1), rondt per regel HALF_UP af (I2) en kent geen
floating point. Zij bestaat uit:

1. **Winst uit onderneming** per onderneming: omzet − kosten + bijzondere baten − afschrijvingen ±
   investeringsaftrek ± desinvesteringsbijtelling − ondernemersaftrek − MKB-winstvrijstelling.
   Fiscale reserves en de afwikkeling van een bestaande FOR zijn zelf-invulposten; de FOR is vervallen
   voor boekjaren die aanvangen op of na 1-1-2023 (FOR-1).
2. **Box 1**: belastbaar inkomen uit werk en woning = inkomen − aftrekposten − eigenwoningverlies;
   daarna de progressieve schijfberekening en de heffingskortingen, in de wettelijke volgorde.
3. **Box 2**: reguliere voordelen en vervreemdingsvoordelen, met het bijbehorende tarief.
4. **Box 3**: rendementsgrondslag op 1 januari, heffingsvrij vermogen, forfaitaire rendementen per
   categorie, schuldendrempel, en de **tegenbewijsregeling** (werkelijk rendement) als de gebruiker die
   kiest.
5. **Heffingskortingen** en **voorheffingen**, met de wettelijke beperkingen (afbouw, geen negatieve
   uitkomst).
6. **Partnerverdeling** volgens de toerekeningsregels van **art. 2.17 Wet IB 2001**. Niet verdeelbaar zijn
   onder meer de belastbare winst uit onderneming, loon, uitkering en pensioen, inkomsten uit overig werk,
   inkomsten uit ter beschikking gestelde vermogensbestanddelen, ontvangen alimentatie, uitgaven voor
   inkomensvoorzieningen en de negatieve persoonsgebonden aftrek. Wel verdeelbaar zijn onder meer het saldo
   van de eigen woning, het voordeel uit aanmerkelijk belang, de gezamenlijke grondslag sparen en beleggen,
   betaalde partneralimentatie, specifieke zorgkosten en giften. Zonder schriftelijke overeenkomst geldt de
   **standaardtoerekening**; wijkt de gebruiker daarvan af, dan legt de app de grondslag vast (overeenkomst
   met datum) en controleert zij dat de som 100% is. De bedrijfswinst wordt dus **nooit** meeverdeeld: elke
   onderneming houdt haar eigen winst bij de eigenaar die haar drijft.

**Geen enkel tarief, bedrag of grens staat in de code.** Alles komt uit
`data/belasting/ib-parameters-<jaar>.csv` (nieuw) met kolommen `parameter;waarde;eenheid;geldig_van;
geldig_tot;bron;status`. De eerste versie wordt gevuld uit de officiële bronnen en krijgt status
`te-valideren` tot een tweede controle (Chapter 6 §6.1) elk bedrag heeft bevestigd. Ontbreekt een parameter,
dan weigert de kern de berekening met een Nederlandse foutmelding — geen stille nul.

**Parameterinventaris (minimaal).** De bouw mag pas beginnen als deze lijst compleet is:

| Groep | Parameters (zonder waarden) | Grondslag |
|---|---|---|
| Box 1 | schijfgrenzen en tarieven; heffingskortingen en afbouw; arbeidskorting; IACK; ouderenkorting (de alleenstaande-ouderkorting bestaat sinds 2015 niet meer) | Wet IB 2001, jaarlijkse aanpassing |
| Eigen woning | maximale aftrek, aftrektermijn (30 jaar), Hillen-regels (geen verliesbegrenzing, §7.2) | art. 3.119a, 3.120 lid 2, 10bis.10 |
| Onderneming | urencriterium (drempel en uitzonderingen), zelfstandigenaftrek, startersaftrek, MKB-vrijstellingspercentage, KIA-tabel, stakingsaftrek | art. 3.6, 3.74, 3.76, 3.77, 3.78, 3.79, 3.41 |
| Box 2 | tarief en drempel | Wet IB 2001 |
| Box 3 | heffingsvrij vermogen, tarief, forfaits per categorie, schuldendrempel, groene vrijstelling | art. 5.2, 5.3, 5.5 |
| Partner | standaardtoerekening en de lijst verdeelbaar/niet-verdeelbaar | art. 2.17 |
| Termijnen | aangifte-, uitstel- en becon-termijn | Belastingdienst (O7) |

De FOR is vervallen voor boekjaren die aanvangen op of na 1-1-2023; er bestaan geen FOR-percentage of
FOR-maximum. Een bestaande FOR wordt alleen als zelf-invulpost afgewikkeld (FOR-1); de app berekent haar
niet en heeft er geen parameter voor.

Voor 2026 zijn de box 3-waarden uit O8 bekend; zij worden als **voorlopig** gemarkeerd waar de
Belastingdienst dat zegt. De overige parameters (schijven, heffingskortingen, ondernemersaftrek,
MKB-vrijstelling, drempels) worden bij de bouw per jaar vastgelegd; dit ontwerp noemt bewust **geen**
bedragen die niet zijn gecontroleerd.

### 7.1 Persoonsgebonden aftrek 2026 (aanvulling)

Deze waarden zijn op 22-10-2026 tegen de officiële bron gecontroleerd en in de rekenkern vastgelegd; de
lijfrenteparameters zijn op 27-11-2026 gecontroleerd en toegevoegd:

| Post | Regel | Bron |
|---|---|---|
| Gewone giften | drempel 1% van het drempelinkomen, minimaal € 60; maximum 10% van het drempelinkomen | [Belastingdienst - giften](https://www.belastingdienst.nl/wps/wcm/connect/nl/aftrek-en-kortingen/content/gift-aftrekken) |
| Periodieke giften | geen drempel; maximum € 1.500.000 per jaar (2026) | idem |
| Giften aan culturele ANBI | extra aftrek 25% van de gift, maximaal € 1.250 | idem |
| Specifieke zorgkosten | drempel zonder partner: € 166 tot € 9.680; 1,65% tot € 51.411; daarboven € 848 + 5,75% van het meerdere. Met partner: € 332 tot € 19.360; daarna gelijk | [Belastingdienst - drempel 2026](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/relatie_familie_en_gezondheid/gezondheid/aftrek_zorgkosten/hoe_berekent_u_uw_aftrek/drempelbedrag_berekenen/drempelbedrag-2026) |
| Verhoging zorgkosten | 40% van de te verhogen uitgaven bij een drempelinkomen tot en met € 41.123; 113% bij AOW-leeftijd | [Belastingdienst - verhoging](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/relatie_familie_en_gezondheid/gezondheid/aftrek_zorgkosten/hoe_berekent_u_uw_aftrek/verhoging_specifieke_zorgkosten) |
| Lijfrente | de app berekent de jaarruimte uit de premiegrondslag (loon, winst vóór ondernemersaftrek, overige werkzaamheden en periodieke uitkeringen), het pensioenregime (geen/oud/WTP-vlak/A2), factor A of UPO-bedrag en de tienjaarshistorie, begrenst op de officiële maxima en op de premie; de handmatige invoer blijft als fallback; de app toont ook de niet-aftrekbare premie en de herberekende jaarruimte, benutting en het onbenutte deel per jaar. A2 gebruikt `A = Y/X × B + Z`; de app leest een UPO-PDF op de desktop lokaal uit. De gebruiker legt de aanbieder en de productsoort vast en bevestigt de wettelijke voorwaarden | [Belastingdienst - jaarruimte](https://www.belastingdienst.nl/wps/wcm/connect/nl/aftrek-en-kortingen/content/hoe-bereken-ik-mijn-jaarruimte) |
| Studie | in 2026 alleen aftrekbaar in de overgangsregeling voor een prestatiebeurs van vóór 1 juli 2015; drempel € 250 | [Belastingdienst - studiekosten 2026](https://www.belastingdienst.nl/wps/wcm/connect/fisin/fisin2026/aftrek_studiekosten) |
| Partneralimentatie | betaalde partneralimentatie is aftrekbaar; kinderalimentatie niet; boven € 78.426 geldt een aftrektarief van maximaal 37,56% | [Belastingdienst - alimentatie](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/relatie_familie_en_gezondheid/relatie/alimentatie/alimentatie) |

**Gevolg voor de bouw.** `data/belasting/ib-parameters-2026.csv` (met bron en status) is de bron:
`crates/boekhoud-core/build.rs` leest de CSV bij de build en genereert de `Decimal`-constanten voor
`ib_box1`, `ib_box2`, `ib_box3`, `ib_eigen_woning` en `ib_aftrek`. Een ontbrekende of ongeldige rij stopt
de build; een integriteitstest bewaakt BOM en kolomaantal. De kern berekent de lijfrentejaarruimte uit de
premiegrondslag, het pensioenregime (geen/oud/WTP-vlak/A2), factor A of het UPO-bedrag, het nettopensioen
en de tienjaarshistorie; de gepubliceerde maxima worden apart toegepast. A2 gebruikt
`A = Y/X × B + Z`; de historische jaren 2016–2025 worden opnieuw berekend met
`data/belasting/lijfrente-jaarruimte-historie.csv` en alleen onbenutte bedragen tellen mee. Voor
A2-historie leidt de app X en B af uit `data/belasting/lijfrente-a2-percentages.csv` (38r-staffel en
het vlakke 18a-percentage) en de pensioengrondslag; Y komt uit het UPO. De UPO-import leest tekst,
een tekstbestand of — op de desktop — een lokaal uitgelezen PDF. Zijn de invoer onvolledig of ongeldig,
dan toont de app geen aftrekconclusie, is het totaal voorlopig en blijft indienen geblokkeerd (G4). De app
toont de aftrekbare en de niet-aftrekbare lijfrentepremie naast elkaar; de gebruiker legt de aanbieder
en de productsoort vast en bevestigt dat het product aan de wettelijke voorwaarden voldoet. De app
controleert de aanbieder en de productvoorwaarden niet bij een derde.
Zie
[LIJF-2](BESLUITEN-FISCAAL.md#lijf-2) en het
[onderzoek van 27-11-2026](onderzoek/LIJFRENTE-JAARRUIMTE-2026.md).

### 7.2 Eigen woning: 30-jaarstermijn, bijleenregeling en verlies

| Onderdeel | Regel | Bron |
|---|---|---|
| 30-jaarstermijn | de rente is maximaal 30 jaar aftrekbaar; de termijn begint bij het afsluiten van de lening. Voor leningen van vóór 1-1-2001 begint de termijn op 1-1-2001. Een verhoging van de lening krijgt een nieuwe termijn van 30 jaar | [Belastingdienst - hypotheekrente](https://www.belastingdienst.nl/wps/wcm/connect/nl/koopwoning/content/hypotheekrente-aftrekken) |
| Bijleenregeling | eigenwoningreserve = netto verkoopopbrengst min de eigenwoningschuld van de verkochte woning; de maximale eigenwoningschuld van de nieuwe woning is aankoopprijs plus aankoopkosten min de reserve; de aftrekbare rente is rente × (maximale schuld / totale lening). De reserve vervalt na 3 jaar | [Belastingdienst - bijleenregeling](https://www.belastingdienst.nl/wps/wcm/connect/fisin/fisin2026/eigen_woning_met_overwaarde_verkocht) |
| Verlies | een negatief saldo van de eigen woning is onderdeel van box 1; een box 1-verlies is verrekenbaar met de 3 voorafgaande en 9 volgende jaren. Er is geen aparte wettelijke "verliesbegrenzing" die de aftrek zelf tot nul brengt | [Belastingdienst - box 1](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/inkomstenbelasting/heffingskortingen_boxen_tarieven/boxen_en_tarieven/box_1/box_1) |

**Gevolg voor de bouw.** De 30-jaarstermijn en de bijleenregeling zijn invoercontroles en
verhoudingsberekeningen, geen nieuwe tarieven. De app blokkeert de rente-aftrek niet stilzwijgend: zij
noemt de reden (geen eigenwoningstatus, geen eigenwoningschuld, termijn verstreken) en laat de gebruiker
de uitkomst bevestigen. Het box 1-verlies wordt als verlies gemeld, niet als negatieve belasting.

**Controle vóór indienen** (vergelijkbaar met de 21 punten van de btw):

| # | Controle | Ernst |
|---|---|---|
| C01 | Elk verplicht veld is ingevuld of expliciet "niet van toepassing" | blokkade |
| C02 | De winst uit onderneming komt overeen met de fiscale winstberekening (of de afwijking is toegelicht) | blokkade |
| C03 | De grondslag voor het urencriterium is vastgelegd: de uren zijn volgens de regels geteld en de uitkomst is herleidbaar | blokkade |
| C04 | De som van de boxen klopt met de samenvatting | blokkade |
| C05 | De partnerverdeling voldoet aan art. 2.17 Wet IB 2001: niet-verdeelbare posten blijven bij de eigenaar, de som is 100% en de grondslag (standaard of overeenkomst) is vastgelegd | blokkade |
| C06 | De VIA-waarden zijn gecontroleerd; elke afwijking heeft een reden | waarschuwing |
| C07 | Box 3: peildatum 1 januari, geen negatieve grondslag, schuldendrempel toegepast | blokkade |
| C08 | Eigen woning: de aftrekvoorwaarden (eigenwoningstatus, eigenwoningschuld, 30-jaarstermijn) zijn getoetst; een negatief saldo telt mee in box 1 (§7.2) | waarschuwing |
| C09 | De uitkomst wijkt meer dan 20% af van vorig jaar zonder verklaring | waarschuwing |
| C10 | Dubbele inkomsten (dezelfde loonstrook twee keer) | waarschuwing |
| C11 | Een bijlage ontbreekt bij een post die er een vereist | blokkade |
| C12 | De aangifte is ouder dan de deadline | waarschuwing met deadline |

De controle is **uitlegbaar**: elke bevinding noemt het veld, de reden, de herkomst (uw administratie, de VIA
of uw invoer) en de actie.

---

> **Vervangen door besluit Q-ZES-1 (30-11-2026, `docs/BESLUITEN.md`).** Het gebouwde model blijft: één
> `ib_aangifte` per administratie en jaar met JSON `gegevens` en de alleen-toevoegen `ib_aangifte_momentopname`
> (migraties 099, 102, 429–431, 692). De tabellen hieronder worden **niet** gebouwd; herkomst per veld en bijlagen
> komen in de JSON en de bestaande documentopslag. D-IB-2 (aparte crate) vervalt; de kern blijft in `boekhoud-core`.
> De tekst hieronder blijft als achtergrond staan.

## 8. Gegevensmodel (nieuwe migratie, SQLite + MySQL)

Nieuwe tabellen, alle met `administratie_id` en een koppeling naar de natuurlijke persoon. Bedragen
`DECIMAL(18,4)`, datums `DATE`, tijdstippen `TEXT`/`DATETIME(6)` UTC.

| Tabel | Kernkolommen | Bijzonderheden |
|---|---|---|
| `ib_aangifte` | `id`, `administratie_id`, `jaar`, `soort` (definitief/verzoek), `status` (klad/berekend/gecontroleerd/ingediend), `indienroute`, `aangemaakt_utc`, `gewijzigd_utc`, `ingediend_op`, `ontvangstnummer` | één actieve klad per jaar per persoon; **unieke index** op (`administratie_id`, `jaar`, `persoon_id`, `status = 'klad'`) via een partiële index |
| `ib_aangifte_versie` | `aangifte_id`, `versie`, `momentopname_json`, `tijdstip_utc`, `gebruiker_id` | append-only; elke berekening en elke indiening |
| `ib_antwoord` | `aangifte_id`, `sleutel`, `waarde`, `soort` (tekst/bedrag/datum/bool), `herkomst` (administratie/via/handmatig/berekend/aanname), `bron_id`, `bevestigd`, `gewijzigd_utc` | één rij per veld; `sleutel` is een stabiele code |
| `ib_afwijking` | `aangifte_id`, `sleutel`, `via_waarde`, `eigen_waarde`, `reden`, `tijdstip_utc` | voor C06 |
| `ib_onderneming` | `aangifte_id`, `administratie_id`, `winst`, `uren`, `urencriterium`, `ondernemersaftrek_json`, `mkb_vrijstelling`, `stakingswinst` | koppelt meerdere administraties aan één aangifte |
| `ib_bijlage` | `aangifte_id`, `naam`, `soort`, `sha256`, `pad`, `tijdstip_utc` | bewijsstukken, nooit buiten de versleutelde opslag |
| `ib_indiening` | `aangifte_id`, `route`, `kanaal`, `certificaat_serie`, `verzonden_utc`, `status`, `antwoord_json`, `bewijs_sha256` | alleen bij route B |
| `ib_aangifte_voortgang` | `aangifte_id`, `stap`, `laatste_veld`, `bijgewerkt_utc` | hervatten |
| `ib_parameter_versie` | `jaar`, `versie`, `hash`, `status` | welke parameters zijn gebruikt (I3) |

Een bestaande FOR wordt niet in `ib_onderneming` opgeslagen; de afwikkeling is een handmatige post in
`ib_antwoord` (zelf invullen, FOR-1).

**Onwijzigbaarheid:** een ingediende aangifte en haar versies zijn alleen-toevoegen (triggers, zoals
`btw_aangifte_momentopname`). Een correctie na indiening is een **nieuwe versie** met een reden, nooit een
overschrijving (I4).

**Scheiding van administraties:** de persoonsgegevens hangen aan de **aangifte**, niet aan de administratie.
Een persoon kan meerdere administraties hebben (eenmanszaak + VOF); de aangifte verwijst naar alle
administraties die zijn gebruikt. De rechten worden per administratie gecontroleerd; de aangifte is
zichtbaar voor wie op **alle** gekoppelde administraties leesrecht heeft (fail closed).

---

## 9. Rechten (RBAC)

Vandaag bestaat er **geen** IB-module in de matrix (`docs/RECHTEN-MATRIX.md`, 47 modules). Daarom worden drie
modules toegevoegd, in dezelfde stijl als de btw:

| Module | Eigenaar | Boekhouder | Accountant | Lezer | Auditor | Verkoop | Uren |
|---|---|---|---|---|---|---|---|
| **Inkomstenbelasting — Aangifte** | L,S,A | L,S,A | L,S,A | — | L | — | — |
| **Inkomstenbelasting — Persoonsgegevens** | L,S | L,S | L,S | — | — | — | — |
| **Inkomstenbelasting — Indienen** | A | A | A | — | — | — | — |

Toelichting:

- **Opstellen** dekt de wizard, de berekening, de controle en de export (route C).
- **Persoonsgegevens** dekt BSN, geboortedatum, adres, partner en inkomen. Dit is een apart recht zodat een
  rol de aangifte mag opstellen zonder de persoonsgegevens te zien (bijvoorbeeld een stagiair of een
  administratief medewerker). Zonder dit recht toont de wizard de velden **gemaskeerd** en kan hij niet
  worden ingediend.
- **Indienen** is dezelfde `A`-handeling als bij de btw: `A ⇒ S ⇒ L`, dus wie mag indienen mag ook lezen.
- De **auditor** krijgt alleen leesrecht op de aangifte (geen persoonsgegevens, geen indienen), passend bij
  de bestaande auditorregels.
- Een ingediende aangifte is niet te wijzigen; een correctie vraagt opnieuw **Opstellen** én **Indienen**.

**Stand 20-11-2026.** `data/rechten/rechtenmatrix.csv` wijkt voor de drie IB-modules af van de tabel hierboven
(gemeld in `VOORTGANG.md` §4.596, `REPORTED`). De correctie uit N88a (PR #1248) is niet overgenomen zolang N88a de
vervallen sleutelkluis-route gebruikt; een rechtenwijziging vraagt een eigen besluit (`docs/BESLUITEN.md` §275
REGIE-1248-3, bevestigd in §277 IB-RECHTEN-N88A-1).

**Implementatie-checklist** (uit `docs/RECHTEN-MATRIX.md` §3 en de bestaande werkwijze):

1. `docs/RECHTEN-MATRIX.md` §3 + §8 bijwerken en het aantal modules ophogen.
2. `data/rechten/rechtenmatrix.csv` — dezelfde regels, zelfde volgorde, UTF-8 met BOM.
3. `crates/boekhoud-core/src/toegang.rs` — drie varianten in de `modules!`-macro.
4. `crates/boekhoud-app/src/weergave.rs` — `ib_aangifte_lezen`, `ib_aangifte_schrijven`,
   `ib_persoonsgegevens_lezen`, `ib_persoonsgegevens_schrijven`, `ib_indienen`; `alleen_lezen` bijwerken.
5. `packages/contracts/src/index.ts` — dezelfde vijf velden (contracttest faalt anders).
6. Elke use-case roept `controleer`/`controleer_en_log` vóór de handeling; de leesactie van
   persoonsgegevens wordt altijd gelogd.
7. Tests per rol (eigenaar, boekhouder, accountant, lezer, auditor) plus een test dat een lezer geen BSN ziet.

### 9a. Bewaren, BSN en zorgkosten (IB-17, IB-18, IB-19; gebouwd 30-11-2026, tak `zes2/undo-ib`)

Grondslag: `docs/BESLUITEN-FISCAAL.md` Q-ZES-3.1 t/m 3.4 (beoordeeld op onderzoek).

- **Bewaarprofiel (IB-17).** De app leidt het profiel af uit de opgeslagen aangifte
  (`crates/boekhoud-app/src/ib_bewaren.rs`, `bepaal_ib_bewaarprofiel`). *Administratieplichtig* als de aangifte
  winst uit onderneming bevat (een bedrag ongelijk aan nul), als de gebruiker in de stap *Dien in* aangeeft dat hij
  administratieplichtig is (bijvoorbeeld resultaat uit overige werkzaamheden; de wizard kent daar geen eigen veld
  voor), als de werkomgevingsmodus aanstaat (een aangifte voor een klant), of als de gegevens niet te lezen zijn
  (behoudend). Dan geldt zeven jaar (art. 52 lid 4 AWR), behoudend gerekend tot en met 31 december van het jaar van
  indiening plus zeven (zonder indiening: het belastingjaar plus acht); binnen die termijn weigert wissen met
  *bewaarplicht*. Anders *particulier*: geen wettelijke bewaarplicht; het advies is bewaren tot en met 31 december
  van het belastingjaar plus vijf (twaalf als de gebruiker een buitenlands bestanddeel aangeeft), de navorderings-
  termijn van art. 16 lid 3 en 4 AWR. Wissen mag dan na een bevestiging van de waarschuwing; na de termijn stelt de
  wizard wissen voor. Wissen (`wis_ib_aangifte`) haalt het concept én de momentopname van dat jaar weg in één
  transactie, met één auditregel `gewist` zonder inhoud; de onveranderlijkheidstrigger van de momentopname laat dat
  alleen toe met een tijdelijke wisvergunning in dezelfde transactie (migratie `960_ib_bewaren_zorgkosten.sql`,
  plaatshouder). Recht: S op *IB — Aangifte opstellen* én *IB — Persoonsgegevens*. **Niet gebouwd:** een melding in
  het meldingscentrum wanneer de termijn voorbij is (alleen in de wizard), en de bewaartermijn in MySQL (de IB staat
  alleen lokaal).
- **BSN (IB-18).** Test `crates/boekhoud-app/src/tests_ib_bsn_routes.rs` loopt elke route van de wizard langs
  (bewaren, autosave, lezen, controle, bewaarprofiel, ongeldig BSN, tonen zonder tweede factor, indiening en een
  tweede indiening) en zoekt een geldig en een ongeldig BSN in het volledige auditlog, de foutmeldingen, de
  foutcodes van de telemetrie en de weergave; daarnaast weigert de AI-poort een prompt met een BSN op elk niveau.
  `apps/web/src/paginas/IbWizardBewaren.test.tsx` bewaakt dat de wizardbestanden niet loggen en geen AI-, assistent-
  of Hubmodule importeren.
- **Zorgkosten (IB-19).** In de werkomgevingsmodus weigert de kern een aangifte (bewaren én indiening vastleggen)
  met zorgkosten zonder uitdrukkelijke toestemming van de klant. De toestemming is per administratie (klant) en
  alleen-toevoegen (`ib_zorgkosten_toestemming`, laatste keuze geldt); vastleggen of intrekken vraagt S op
  *IB — Persoonsgegevens* en schrijft een auditregel zonder inhoud. Intrekken haalt de zorgkosten in dezelfde
  transactie uit elk niet-ingediend concept. De wizard houdt de velden dicht en toont de knop
  *Toestemming van de klant vastleggen*. Buiten de werkomgevingsmodus geldt de huishoudelijke exceptie en is er
  geen toestemming nodig.
- **Vier ogen (bijlage F punt 1 van `docs/DEEPSEEK-OPDRACHT-ZES-FO.md`, "voor btw en IB").** De instelling *Indienen
  door een andere gebruiker dan de opsteller* is dezelfde als bij de btw (Instellingen → BTW, standaard uit). In de
  stap *Controle* legt de opsteller de controle vast (de wizard bewaart eerst); de app bewaart wie en de SHA-256 van
  de inhoud zonder BSN en zonder de velden van de stap *Dien in* (`ib_aangifte_controle`, migratie
  `961_ib_vier_ogen.sql`, plaatshouder). Staat vier ogen aan, dan weigert *indiening vastleggen* zonder controle, na
  een wijziging van de inhoud of als de indiener de controle zelf vastlegde; de weigering staat in het auditlog
  (`vier_ogen_geweigerd`). Recht: controle vastleggen S op *IB — Aangifte opstellen*. Wissen (IB-17) haalt ook de
  controle weg.

**Privacy in de rechten:** het recht op persoonsgegevens is niet hetzelfde als het recht op de aangifte.
Zonder `ib_persoonsgegevens_lezen` geeft de **kern** (niet de UI) alleen een gemaskeerde waarde terug
(`BSN: ••••••123`); de volledige waarde verlaat de app-laag nooit. Een contracttest controleert dat de JSON
voor een rol zonder recht de maskerdruk bevat en geen BSN, geboortedatum of volledig adres. Dezelfde regel
geldt voor partnergegevens.

**Uitvoer en persoonsgegevens.** Het invulblad (route A) en het dossierpakket (route C) bevatten
persoonsgegevens. Daarom:

- het invulblad toont alleen de **laatste vier cijfers** van het BSN (genoeg om te controleren, niet genoeg
  om te misbruiken);
- het dossierpakket voor de accountant is een **versleuteld** archief (AES-GCM, wachtwoord via een apart
  kanaal) of bevat geen BSN; de gebruiker kiest en ziet wat er meegaat;
- in de volledige export en archivering (I11) komen de afgeleide kolommen `bsn_persoon` en `bsn_partner` in
  `tabellen/ib_aangifte.csv` en `tabellen/ib_aangifte_momentopname.csv` alleen ontsleuteld mee wanneer de
  uitvoerder leesrecht op *IB — Persoonsgegevens* heeft én — zodra TOTP actief is — een geldige stap-omhoog
  (*BSN tonen*) voor die administratie; anders blijven de kolommen leeg, wordt eventueel nog aanwezig plat
  BSN uit `gegevens` geschrapt en vermelden `manifest.json`, `LEESMIJ.txt` en het auditlog de reden. De
  veldsleutel zelf (`salaris_veldsleutel`) verlaat de database nooit (BSN-SLEUTEL-1);
- in de wizard kan een eerder bewaard BSN expliciet worden gewist (*BSN wissen*) en wist het verwijderen van
  de fiscale partner automatisch het opgeslagen partner-BSN;
- tijdelijke bestanden worden in een `finally` opgeruimd; de export wordt gelogd (aantal, route, tijdstip,
  geen inhoud);
- een crashdump of log bevat **nooit** de payload; de app schrijft alleen een vaste foutcode en het veld-id.

**Gebouwd (IB-1, IB-2, 30-11-2026).** De kern maskeert op een veldlijst (`PERSOONSVELDEN` in
`crates/boekhoud-app/src/ib_aangifte.rs`): zonder leesrecht op *IB — Persoonsgegevens* verlaten naam,
geboortedatum, BSN, adres, postcode, plaats, land en burgerlijke staat van persoon en partner, de
overeenkomstdatum van de partner, `inkomen.heeftKind`, zorgkosten, te verhogen zorgkosten, partner- en
kinderalimentatie en de geboortedatum van de lijfrente de app-laag niet; ook hun VIA-velden en herkomst niet. De
JSON krijgt `afgeschermd` met de paden; de weergave krijgt `afgeschermd` en `afgeschermdeTotalen` (belasting per
box, persoonsgebonden aftrek als totaal, verzamelinkomen, voorheffingen, te betalen), door de kern berekend op de
opgeslagen aangifte. De wizard toont *Afgeschermd* en rekent dan niet zelf. Persoonsgegevens schrijft alleen wie
lees- én schrijfrecht heeft; zonder dat recht mag een gebruiker met *Opstellen S* (bijvoorbeeld een accountant
binnen een koppeling: *IB — Persoonsgegevens* is `nooit_extern`) de overige velden bewaren en behoudt de kern de
opgeslagen persoonsgegevens en de fiscale partner; een poging een BSN te zetten of te wissen wordt geweigerd en
gelogd. Een ongemaskeerde lezing schrijft een auditregel `lezen` (module via de entiteit `ib_aangifte`, jaar, zonder
inhoud); de rechtenvraag schrijft geen `geweigerd`-regel meer. Een gift met de naam van de ontvanger bestaat in de
wizard niet (alleen totalen per soort). Contracttest per rol: `tests_ib_afscherming.rs`.

---

## 10. Schermen (ontwerp door Google Stitch)

| Scherm | Doel | Belangrijkste toestanden |
|---|---|---|
| **IB-overzicht** | per jaar: status, deadline, laatste activiteit, doorgaan-knop | leeg, klad, gecontroleerd, ingediend, te laat, geen recht |
| **Wizardstap** (13 stuks, 0 t/m 12) | één vraag per keer, met herkomstlabel en hulp | leeg, gedeeltelijk, compleet, aandacht, fout, offline |
| **Samenvatting per box** | controle van de cijfers, doorklikbaar naar de post | normaal, afwijking, onvolledig |
| **Controle** | de 12 controles met ernst en actie | alles groen, blokkade, waarschuwing |
| **Invulblad** | kopieerbaar overzicht in de volgorde van Mijn Belastingdienst | normaal, print, PDF |
| **Indienen** | route kiezen, bevestigen, ontvangstbewijs | route A/B/C, niet beschikbaar, certificaat verlopen, fout |
| **Hervatten** | na crash: doorgaan/opnieuw/verwijderen | normaal |
| **Persoonsgegevens** | BSN en partner, met maskering | geen recht, wel recht |

Ontwerpregels: één primaire actie per scherm, "Volgende" nooit actief zonder geldige stap, "Opslaan en
sluiten" altijd, voortgang zichtbaar (stap x van 12), geen modale dialogen voor gewone invoer, en een
help-icoon dat de uitleg van **dit** scherm opent (zie `docs/HULPFUNCTIE-FUNCTIONEEL-ONTWERP.md`).

De Stitch-opdrachten staan in `design/prompts/ib-*.txt` (te maken bij de bouw) en de beoordeling in
`design/REVIEW.md`. Zonder `STITCH_API_KEY` stopt het ontwerpwerk; er wordt geen layout verzonnen.

---

## 11. Foutpaden en herstel

| Situatie | Gedrag |
|---|---|
| Parameterbestand ontbreekt of is ongeldig | berekening weigert met `ib_parameter_ontbreekt`; geen nul, geen schatting |
| VIA-import mislukt | wizard blijft op de stap, toont de reden, biedt handmatige invoer |
| Certificaat verlopen of niet gevonden | route B uitgeschakeld met uitleg; route A blijft |
| Digipoort niet bereikbaar | concept blijft, verzending is **niet** gelukt, knop "opnieuw proberen"; nooit "verzonden" zonder bewijs |
| Stroomuitval tijdens invoer | kladversie hersteld; maximaal 1 seconde of het laatst bewerkte veld verlies (autosave) |
| Twee vensters/open tabs | optimistische vergrendeling op `gewijzigd_utc`; de tweede krijgt "intussen gewijzigd" |
| Aangifte na de deadline | duidelijke melding met datum en gevolgen; indienen blijft mogelijk |
| Verkeerde persoon gekozen | expliciete wissel met bevestiging; nooit stil wisselen |

---

## 12. Acceptatiecriteria en tests

Een oplevering is pas compleet als **alle** punten aantoonbaar zijn:

- [ ] De wizard doorloopt alle 13 stappen (0 t/m 12), slaat elke wijziging op en hervat na een kill van het
      proces.
- [ ] Elke waarde heeft een herkomstlabel; geen enkel veld toont een waarde zonder bron.
- [ ] De berekening is exact voor ten minste drie golden masters (eenmanszaak zonder personeel, eenmanszaak
      met partner en eigen woning, VOF met twee vennoten), inclusief de afronding per regel.
- [ ] De 12 controles blokkeren of waarschuwen zoals gespecificeerd; een geblokkeerde aangifte kan niet
      worden ingediend.
- [ ] Route A levert een invulblad dat veld voor veld overeenkomt met de berekening.
- [ ] Route B verstuurt in de teststand, weigert zonder bevestiging, en bewaart het ontvangstbewijs.
- [ ] Route B faalt veilig bij een verlopen certificaat en bij een onbereikbare server.
- [ ] Een lezer ziet geen BSN en kan niet indienen; een auditor ziet de aangifte maar geen persoonsgegevens.
- [ ] Een rol zonder persoonsgegevensrecht krijgt uit de kern een gemaskeerde waarde, niet alleen in de UI.
- [ ] Het invulblad bevat geen volledig BSN; het dossierpakket is versleuteld of bevat geen BSN.
- [ ] Een crashdump of log bevat geen aangifte-inhoud (test op verboden velden).
- [ ] Een ingediende aangifte is niet te wijzigen; een correctie maakt een nieuwe versie met auditregel.
- [ ] De auditlog bevat elke stap (aanmaken, wijzigen, berekenen, controleren, indienen) met actor en reden.
- [ ] De volledige export bevat de aangifte, de bijlagen en de auditregels.
- [ ] Geen enkele fiscale waarde in de code; alle waarden komen uit `data/belasting/ib-parameters-<jaar>.csv`.
- [ ] De VIA-import is gecontroleerd tegen een echte PDF (geanonimiseerd) en tegen een tekstplak.
- [ ] De hulp is per stap en per veld aanwezig en opent met één klik.

Testsoorten: unit (rekenkern), property-based (boxen, partnerverdeling, afronding), golden master
(volledige aangiften), integratie (opslag, rechten, audit), UI (Vitest) en end-to-end (Playwright).

**Gebouwd (IB-13, 30-11-2026).** Drie golden masters in `crates/boekhoud-app/src/tests_ib_golden.rs`
(eenmanszaak; loon met partner en eigen woning; vennoot in een vof met giften), met de handberekening per stap
uit `data/belasting/ib-parameters-2026.csv`. De bedragen zijn zo gekozen dat alleen geverifieerde parameters
meetellen (arbeids- en algemene heffingskorting nul, box 3 nul). Zonder ondernemersaftrek (IB-8 niet gebouwd);
de VOF-casus is één vennoot met zijn winstaandeel, niet de verdeling over twee vennoten.

**Gebouwd (IB-9, 30-11-2026, O7).** C12 gebruikt de datum uit de aangiftebrief (invoer in stap Start; leeg = 1 mei
van het jaar erna, `ib_deadline_dag/maand`) of, met *Ik heb geen aangiftebrief ontvangen*, 14 juli
(`ib_deadline_zonder_brief_dag/maand`, status `te-valideren`). De proactieve melding op de desktop gebruikt nog
1 mei; zij leest de brief niet.

---

## 13. Fasering

| Fase | Inhoud | Afhankelijkheid |
|---|---|---|
| **F0** | Parameterbestand 2026 + tweede controle; geen code | bronnen |
| **F1** | Rekenkern `boekhoud-ib` (boxen, ondernemersaftrek, heffingskortingen) + tests | F0 |
| **F2** | Opslag, versies, audit, rechten | F1 |
| **F3** | Wizard + autosave + hervatten + controle | F2 |
| **F4** | Invulblad/PDF + export dossierpakket (route A en C) | F3 |
| **F5** | VIA-import (PDF/tekst) | F3 |
| **F6** | Digipoort-adapter (route B), teststand, bewijs | F4, certificaat, besluit |
| **F7** | Stitch-ontwerpen, hulpteksten, toegankelijkheid | F3 |

F1–F4 leveren een bruikbare aangifte zonder Digipoort. F6 is een apart besluit (zie §14).

---

## 14. Open punten en besluiten

**Besluiten die dit ontwerp voorstelt (op te nemen in `docs/BESLUITEN.md` §19b):**

| Nr | Besluit | Gevolg |
|---|---|---|
| D-IB-1 | De IB-aangifte wordt **voorbereid en gecontroleerd** in de app; elektronisch indienen gebeurt via Digipoort **met een G4-certificaat van de praktijk/intermediair** of via Mijn Belastingdienst. De leverancier wordt in release 1.0 **geen** intermediair | route A/B/C zoals §4 |
| D-IB-2 | De rekenkern komt in een **nieuwe crate** `boekhoud-ib`, na een sceptische expertreview (§0.9 punt 7) | architectuur |
| D-IB-3 | VIA wordt **nooit** geschraapt; alleen via Digipoort of door de gebruiker aangeleverde PDF/tekst | privacy en voorwaarden |
| D-IB-4 | BSN wordt **nooit** gelogd, altijd gemaskeerd en alleen opgeslagen in de versleutelde database; een apart recht beschermt de persoonsgegevens | §9 |
| D-IB-5 | De wizard is de standaard; de "ervaren modus" blijft bestaan als één pagina | §5 |

**Open / `ONBEKEND`:**

1. De **opvolger van Digipoort/SBR** na 2028. Vast staat alleen dat G1/G3-certificaten uiterlijk 12-11-2028
   vervallen (O10); onderzoek de opvolger vóór F6. De adapter isoleert het risico.
2. Of de **leverancier** zelf gemachtigde partij wordt (route B voor iedereen). Dat vraagt een certificaat,
   een Digipoort-aansluiting, een verwerkersovereenkomst en een besluit van de operator; tot dat besluit is
   route B voorbehouden aan een werkomgeving met een eigen G4-certificaat.
3. De **exacte VIA-velden** en hun volgorde in het SBR-bericht: op te halen uit de bericht- en
   gegevensspecificatie van het ODB op het moment van bouwen (versiegebonden).
4. ~~De partnerverdeling bij een VOF met ongelijke winstverdeling~~ — **beslecht**: de winst uit onderneming
   is niet verdeelbaar (art. 2.17 Wet IB 2001); elke vennoot geeft zijn eigen winstaandeel aan.
5. De **bewaartermijn** van een niet-ingediende kladversie: **30 dagen**, gelijk aan het kladblad
   (`docs/AUTOSAVE-FUNCTIONEEL-ONTWERP.md` §6). De gebruiker kan het klad eerder verwijderen; na 30 dagen
   ruimt de app het op met een melding in het meldingscentrum.

---

## 15. Bronnen

- Belastingdienst — Aangifte IB voor ondernemers (O1).
- Belastingdienst — VIA voor intermediairs en registratieprocedure (O2).
- Belastingdienst — Aansluiten op SBR; SBR-NL — certificaten (O3).
- ODB Belastingdienst — leeswijzer productoverzicht, bericht- en gegevensspecificaties, VTS (O4, O6).
- Logius — Digipoort en de migratie naar de nieuwe omgeving (O5, O10).
- Belastingdienst — uitstel en becon (O7).
- Belastingdienst — box 3 2026 (O8).
- `docs/BTW-AANGIFTE-BEREKENING.md` — bestaande btw-rekenkern en controlesystematiek.
- `docs/RECHTEN-MATRIX.md` — bestaande rechtenstructuur.
