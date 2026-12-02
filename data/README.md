# `data/` — Gegenereerde seed-datasets

Deze map bevat de **gegenereerde startdata** die het product bij de eerste installatie inricht en
die het product daarna zelf onderhoudt en actualiseert. Ze zijn bewust als losse,
machineleesbare bestanden (CSV, `;`-gescheiden) en markdown-sjablonen opgeleverd.

## Bestanden

### `btw/btw-codes-2026.csv`

**Inhoud.** NL-BTW-codes (21% / 9% / 0% / vrijgesteld / verlegging / KOR / btw-herziening met tarief `n.v.t.` en categorie `herziening`: alleen een btw-bedrag zonder grondslag, rubriek 5b, 1a of 1b, RA-37), inclusief koppeling naar BTW-aangifte-rubriek, aftrekbaarheid, geldigheidsdata, wettelijke basis, **peilregel** (overgangsrecht) en **status**

**Onderhoud.** Een tariefwijziging is een nieuwe rij met nieuwe `geldig_van`. Sinds besluit BV60 (V209) hebben acht codes ook een rij voor **2020-01-01 t/m 2025-12-31** met de waarden van de 2026-rij; die rijen zijn in latere rondes per jaar gecontroleerd en staan op `geverifieerd`. De actuele stand staat in `docs/BTW-CODES-VERIFICATIE.md`. Een code waarvan de rij 2020-2025 niet per jaar is onderzocht (`LAAG-BOUW-09`, `VRIJ-ZORG`, `VRIJ-SPORT`, `INKOOP-PARTICULIER`, `INKOOP-GEMOED`, `MARGE-21`, `MARGE-09` en de invoercodes) en de herzieningscodes krijgen bewust geen oude rij: de rij is onwijzigbaar, dus een niet-onderzochte waarde zou vastliggen. `NUL-ICP-DIENST`, `NUL-VISSERIJ`, `LAAG-SPORT-09` en `NUL-ZONNEPANELEN` hebben een gecontroleerde historische rij en staan op `geverifieerd`; `KOR-VRIJ` en `INKOOP-KOR` hebben historische rijen (2020-2024 op art. 25 en 2025 op art. 25a) en staan sinds 25-11-2026 op `geverifieerd`. Bij `INKOOP-KOR` is `vrijgesteld` de appmarkering voor “geen btw-berekening”, niet een juridische vrijstelling van de inkoop. **MVP-taak 3 (20-10-2026, BTWC-01, BV49):** de acht codes zonder grondslag zijn uit de tabel (`VRIJ-NOTARIS` RA-06, `VRIJ-WONING` RA-07, `NUL-GERECHT` RA-09, `HOOG-VERLEGGING-21` RA-10, `INKOOP-VERLEGGING-EU`/`-BOUW`/`-RIJKS` en `INKOOP-BUITEN-EU` RA-11); in een bestaande administratie blijft hun opgeslagen versie staan, ze zijn niet meer te kiezen en de app toont per code een melding met besluit en vervanger (R2-BTW-P1 optie A; lijst `VERVALLEN_CODES` in `crates/boekhoud-core/src/btw.rs`). De namen en basisregels van `LAAG-BOUW-09` (RA-13), `VRIJ-SPORT` (RA-14), `NUL-ICP-DIENST`, `NUL-VISSERIJ`, `VRIJ-ZORG`, `INKOOP-PARTICULIER` (basisregel, RA-12) en `INKOOP-EU-DIENST-21` (R2-BTW-P7) zijn in de rij gecorrigeerd (BV49); een bestaande administratie krijgt de nieuwe tekst bij *Meegeleverde rekeningen bijwerken* als **nieuwe versie vanaf de vaste releasedatum** van deze stand van het bestand, in elke administratie dezelfde `geldig_van`, ongeacht de dag van bijwerken (besluit D-F851; constante `BTW_CODES_RELEASEDATUM` in `crates/boekhoud-app/src/boekhouding.rs`, nu 2026-10-21; R2-BTW-P2: de oude tekst blijft bij de oude periode, tarief en rubriek zijn gelijk, auditregel `meegeleverd_tekst_gecorrigeerd`). **Wie de naam of basisregel van een bestaande rij wijzigt, zet die constante op de dag van de nieuwe seed-release** (de releasedatum is geen fiscale waarde; een test eist dat zij na elke `geldig_van` ligt). `INKOOP-EU-DIENST-21` heeft sindsdien ook een rij 2020-2025 (BTWC-03, F708). De opmerking van `KOR-VRIJ` noemt art. 25a lid 4 (RA-05). Naam en `gedeeltelijk` van `INKOOP-GEMOED` en de naam van `INKOOP-PARTICULIER` horen bij V035 (BTWC-05). 71 rijen: 42 vanaf 2026 en 29 voor eerdere jaren (stand 2-11-2026). **R4-10 (21-10-2026):** `NUL-ZONNEPANELEN` (0%, rubriek 1e) met twee rijen letterlijk uit `docs/onderzoek/MVP-57-NUL-ZONNEPANELEN.md` ZON-01: vanaf 2026-01-01 en **2023-01-01 t/m 2025-12-31** (het nultarief bestaat pas sinds 2023-01-01, Stb. 2022 532; geen rij vóór 2023, een boeking op 2022 wordt geweigerd); rubriek 2024-2026 1e afgeleid, rubriek 2023 gestaafd met de Toelichting 2023 (Web Archive); beide `te-valideren`. Of de code in de keuzelijst staat, is een instelling per administratie (R4-10b, standaard aan; migratie 168 `meegeleverd_keuze`). Migratie 031 bevat precies de rijen 2020-2025 van vóór MVP-5. Besluit BTWC-03 geeft 13 nieuwe codes en `INKOOP-VRIJGESTELD` (F644) één rij 2020-2025 met de waarden van de 2026-rij. De rubriek is voor 2024-2025 bevestigd en voor 2020-2023 sinds 5-11-2026 gestaafd met de Toelichting van dat jaar (O23 gesloten, `docs/BESLUITEN-FISCAAL.md` §15.11; `docs/btw-verificatie/2020-2025/`); de `opmerking` van de veertien bijgewerkte rijen noemt die bron (de dertien historische rijen die nog `ONBEKEND (O23)` zeiden en `NUL-ZONNEPANELEN` vanaf 2023-01-01; OA-04: alleen de opmerking aangevuld, geen migratie). Zes historische rijen noemen haar niet: `INKOOP-VRIJGESTELD`, `INKOOP-KOR` en `KOR-VRIJ` (elk twee rijen) en `NUL-ICP-DIENST`. De aangifte over 2020-2023 kan sinds besluit BTW-HIST-1 (`docs/BESLUITEN.md` §88) alleen na een uitdrukkelijke bevestiging van de gebruiker; de rubriekentabel van die jaren staat in `belasting/btw-aangifte-rubrieken.csv`; boeken en export kunnen altijd. Een bestaande administratie krijgt ontbrekende versies via de actie *Meegeleverde rekeningen bijwerken* (alleen toevoegen, nooit een bestaande rij wijzigen, een auditregel per code; F741). Sinds MVP-5 (20-10-2026) leest de kern de kolom **`btw_aangifte`** (verplicht; `betaald`, `aftrek`, `verlegd`, `marge`, `import` of `n.v.t.`) en het tarief **`verlegd`** (alleen verkoop, soort `n.v.t.`). Samenhang: `verlegd` hoort bij een inkoopcode met tarief > 0 in rubriek 2a, 4a of 4b (en omgekeerd), `marge` bij verkoop, `import` bij inkoop met rubriek `-`. De kolom **`grondslag`** (verplicht; `factuur` of `douanewaarde`) zegt waarover de btw wordt berekend: `import` heeft altijd `douanewaarde`, en `douanewaarde` hoort alleen bij inkoop met soort `import` of `verlegd`; een inkoopcode waarvan de basisregel "grondslag art. 19" noemt, moet `douanewaarde` hebben (anders weigert de kern de tabel). Tarief `verlegd` hoort in rubriek 1e. Marge-codes en codes met grondslag `douanewaarde` worden in de gewone boekingspaden door de kern geweigerd (Hulp nodig); een margecode boekt u via *Inkoop → Margegoederen* en een verlegde invoercode via *Inkoop → Invoer (artikel 23)*. Migratie 035 (eerst 038 genoemd, F740) slaat soort en grondslag per codeversie op. De bestandsnaam blijft `btw-codes-2026.csv`, ook al dekt de inhoud nu 2020-2026. Een machineleesbare btw-codetabel van de Belastingdienst is in het bronnenonderzoek **niet** aangetroffen (`docs/BRONNEN-FISCALE-WIJZIGINGEN.md` §C.3); bijwerken gebeurt via de bronwachter en menselijke goedkeuring. **Stand 5 november 2026 (`docs/btw-verificatie/`, `docs/BTW-CODES-VERIFICATIE.md`):** 25 rijen zijn `geverifieerd` (14 vanaf 2026 en 11 historisch) en er zijn vier historische rijen bijgekomen (`KOR-VRIJ` in twee periodes, `NUL-ICP-DIENST` en de splitsing van `INKOOP-KOR`); `MARGE-21` en `MARGE-09` krijgen geen historische rij (BTWC-03 voorwaarde 3, P12). De tabel heeft daardoor **71 datarijen** en 46 rijen blijven `te-valideren`. Op 2-11-2026 waren dat 23 en 48; op 5-11-2026 zijn de historische rijen van `VRIJ-FIN` en `INKOOP-VERLEGD-NL-09` alsnog gesloten.

### `bronnen/bronnenregister.csv`, `bronnen/bron-gebruik.csv`

**Inhoud.** **Nieuw (BRONNEN-REGISTER, 29-11-2026; `docs/BRONNENFORUM-FO.md` §1a en §8a.1):** het register van alle bronnen die in `data/` (kolom `bron`, `bronnen` of `bron_url`), in `docs/BESLUITEN-FISCAAL.md` en in `docs/KENNISBANK-BRONNEN.md` staan, met een stabiele sleutel per bron (`[a-z0-9-]`, hoogstens 120 tekens), en waar een bron wordt gebruikt. Sleutelschema en regels: [`bronnen/README.md`](bronnen/README.md)

**Onderhoud.** Gegenereerd, niet met de hand bewerken: `node tools/bronnen/genereer-register.mjs`; `--controleer` weigert een afwijking. Alleen letterlijk overgenomen waarden; wat de bron niet noemt is `onbekend` en `ONBEKEND`, `te-valideren` blijft staan. Draai de generator na elke wijziging van een bronkolom

### `grootboekschema/grootboekschema-zzp.csv`

**Inhoud.** Standaard NL-rekeningschema voor ZZP/MKB-basis (186 rekeningen), met RGS-koppeling en standaard BTW-codes inkoop/verkoop. Sinds V207 (20-10-2026, R2-REK-RIJEN, REK-01/REK-05): privé-opnamen `3010` en privé-stortingen `3020` (eenmanszaak en vennoot 1 van een vof), vijf privérekeningen op RGS-niveau 5 (`3011`–`3015`, R2-REK-O4; nummers en namen ter keuring door de operator), `3000` op `BEivKapOnd` (R2-REK-O6) en de RGS-codes van `2230`/`2250` gecorrigeerd (bestaande administraties via migratie 034). MVP-taak 3: `4400` heet "Omzet - cursus/training" (RA-04), de toelichting van `0100` is "Niet als doelrekening voor de jaarafsluiting (RA-32)", `7001` is binnenlands (RA-02) en de standaardcodes die naar een vervallen btw-code wezen, zijn leeg of vervangen volgens RA-03/RA-10/RA-11 (`7102` `INKOOP-EU-GOED-21`, `7103` `INKOOP-INVOER-21`; balansrekeningen zonder code). Sinds WP7 (nalevingsaudit E-12a/E-12c, D-07.1; F381) staat elke `rgs_code` in **RGS 3.8** (zie §Kolommen van de rekeningschema's; vervangt het RGS 3.7-herstel van MVP-taak 54, bestaande administraties via migratie 088 na 050) en volgen de standaard btw-codes de klassen van besluit RA-03 en RA-04 (kolom `btw_klasse`)

**Onderhoud.** Wordt uitgebreid bij requests; per administratie aanpasbaar. Sinds OPEN-18 (13-11-2026) staan de herwaarderingsrekeningen voor vreemde valuta er als twee losse posten in: `1205` *Herwaardering vreemde valuta debiteuren* (actief, RGS-code van de onderliggende post) en `2005` *Herwaardering vreemde valuta crediteuren* (passief, idem); de eerdere rekening `1795` is daarmee vervallen. Kolom `status_btw_koppeling`: alle rijen `te-valideren` — een standaardcode is alleen een voorstel en nooit waarheid (bevindingen B4–B6, B9; RA-03). Kolom `status_rgs`: `geverifieerd` of `te-valideren` met reden in `toelichting_rgs`

### `grootboekschema/grootboekschema-mkb-uitbreiding.csv`

**Inhoud.** **Uitbreiding** voor MKB (101 extra rekeningen; `7002` "Inkoop - diensten uit andere EU-lidstaat (btw verlegd)" sinds MVP-taak 3, RA-02, met de RGS-code van `7001` en voorstelcode `INKOOP-EU-DIENST-21`): project/WIP, productie, consolidatie, intercompany, verzuim, deelnemingen, en de bv-rekeningen van V207 (R2-REK-O13): rekening-courant DGA `1240`/`2300` (bestuurderspaar, REK-02) en `1241`/`2301` (aandeelhouderspaar, RGS `BVorOvrRca`/`BSchOvsSaa`, REK-02), te betalen dividend `2310` (netto, `BSchOvsTbd`; `BSchDhaDha` is een even geldige keuze die de operator nog kan maken), dividenduitkeringen `2451`, vennootschapsbelasting `8900`/`8910`. `9500`/`9501` (dividend als kosten) en `2440` (dubbel met `2411`) zijn bij V207 geschrapt; bestaande administraties houden ze met een waarschuwing (REK-04 O11 keuze A). Sinds WP7 geen vervallen verleggingscodes meer als standaard: `7102` `INKOOP-EU-GOED-21`, `7103` `INKOOP-INVOER-21` en `7002` `INKOOP-EU-DIENST-21` (RA-03 klasse S), `7001` `INKOOP-21` (RA-02, klasse B), `7104`/`7105` kiezen bij boeken. Dit bestand heeft één kolom meer dan de andere twee: `categorie` (alleen informatief)

**Onderhoud.** idem

### `grootboekschema/grootboekschema-salaris.csv`

**Inhoud.** **Nieuw (SAL-005, 21-10-2026; OPEN-14 13-11-2026):** de 12 nieuwe salarisrekeningen uit Bijlage B van `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` (2202, 2204, 2206-2209, 5012, 5015, 5021, 5022, 5025, 5301; besluit SB-14) plus 5130 *Eigen bijdrage auto van de zaak* (RGS WBedAut, zelfde rij als in de MKB-uitbreiding, OPEN-14), 8 kolommen (het basisschema heeft er sinds WP7 11). Bewust **niet** in de standaardinrichting: ze komen alleen bij het inrichten van salaris in een administratie (`voeg_salarisrekeningen_toe`, `boekhoud-app`). Sinds F2407 (30-11-2026) hebben 11 van de 12 salarisrekeningen een `rgs_code` die letterlijk in RGS 3.7 en 3.8 definitief staat en in `rgs/` is opgenomen (`tools/rgs/genereer_rgs.py` controleert dit nu ook voor dit schema); `5025` *Afrondingsverschillen loonaangifte* heeft bewust geen code (ONBEKEND: beide versies kennen geen post). De btw-kolommen zijn leeg: loonrekeningen hebben geen standaard btw-code (RA-03 klasse A).

**Onderhoud.** Alle rijen `te-valideren`. SAL-005 corrigeerde ook de btw-kolom van 2200, 2210, 2490, 5000, 5010, 5200, 5300, 5310 (basisschema) en 5130 (MKB-uitbreiding): `INKOOP-21` is leeg gemaakt (BV49).

### `grootboekschema/grootboekschema-vof.csv`

**Inhoud.** **Nieuw (V207):** per vennoot 2 t/m 5 van een vof een kapitaal-, privé-opname- en privéstortingsrekening (`3100` … `3420`, RGS `BEivKa2Ond` … `BEivKa5Prs`, 12 rijen; dezelfde 11 kolommen als het basisschema). **R4-4 (21-10-2026):** daarna de verzamelrekening `3500` *Te verdelen resultaat* (passief, RGS `BEivOreRvh`, `status_rgs` en `status_btw_koppeling` `te-valideren`) voor de vof als geheel: de jaarafsluiting van een vof boekt daarop, niet op een vennootrekening; de vennootrijen blijven vooraan (de app leest ze op positie, een test bewaakt dat). 13 rijen. Of een vof deze rekening gebruikt, is een instelling per administratie (R4-4b, standaard aan). Vennoot 1 gebruikt `3000`/`3010`/`3020`. RGS 3.8 kent (net als 3.7) geen zesde firmant; de standaardinrichting weigert dan (R2-VOF-OP2)

**Onderhoud.** Wordt alleen geladen bij een vof, voor het gekozen aantal vennoten. Alle rijen `te-valideren`

### `grootboekschema/grootboekschema-stichting-vereniging.csv`

**Inhoud.** **Nieuw (SV-1, 20-11-2026; `docs/STICHTING-VERENIGING-FO.md` §2.1):** de 14 rekeningen voor een stichting of vereniging, dezelfde 11 kolommen als het basisschema: eigen vermogen `3600` *Stichtingskapitaal* (alleen stichting), `3610` *Verenigingskapitaal* (alleen vereniging), `3620` *Continuïteitsreserve*, `3630` *Bestemmingsreserves*, `3640` *Bestemmingsfondsen* en `3650` *Overige reserves* (de rekening die de jaarafsluiting voorstelt), de baten `4610`–`4670` (contributies, donaties en giften, collecten, sponsoring, nalatenschappen, overheidssubsidies, overige subsidies) en de last `7880` *Verstrekte subsidies en giften*. De RGS-codes komen uit RGS 3.8 definitief (`BEivSev…`, `BEivOvr…`, `BEivBer…`, `BEivBef…`, `WOvbBue…`, `WOvbOrs…`, `WKprTvlVsg`); `tools/rgs/genereer_rgs.py` vond elke code actief in de bron. De btw-kolommen zijn leeg (klasse `A` op de balans, `C` op baten en lasten): of een bate belast, vrijgesteld of buiten de btw is, hangt af van de tegenprestatie en wordt per bate gekozen

**Onderhoud.** Wordt alleen geladen bij rechtsvorm stichting of vereniging (`richt_rekeningschema_in` en *Meegeleverde rekeningen bijwerken*); die rechtsvormen krijgen uit het basisschema `2410`, `2411`, `2421`, `3000`, `3010`–`3015` en `3020` niet. `status_rgs` **geverifieerd** (14 rijen: de code staat in RGS 3.8 en de officiële omschrijving dekt de rekening; de naam van de rekening wijkt bij `3630`, `4660`, `4670` en `7880` in formulering af van de officiële naam). `status_btw_koppeling` `te-valideren`

### `belasting/btw-aangifte-rubrieken.csv`

**Inhoud.** De rubrieken van de btw-aangifte per aangiftejaar (2020-2026: 1a–1e, 2a, 3a–3c, 4a–4b, 5a–5b) met wat er wordt ingevuld

**Onderhoud.** **Geverifieerd** (rubriek en naam) per jaar: 2026 tegen de *Toelichting bij de btw-aangifte 2026* (OB 073-1T63FD), 2024-2025 tegen de officiële PDF's van die jaren (`docs/btw-verificatie/2020-2025/RUBRIEKEN-2024-2025.md`), 2020-2023 tegen de bewaarde Toelichting van die jaren (Web Archive, `docs/btw-verificatie/2020-2025/`; besluit BTW-HIST-1). De kolom `wat_invullen` is een samenvatting. De btw/ICP-XBRL bestaat (`crates/boekhoud-core/src/btw_xbrl.rs`, NT20 BD-release 20251210.b); de NT21-elementnamen voor een tijdvak in 2026 zijn **nog niet** door de externe SBR-specialist geleverd of gecontroleerd. **Stand 07-11-2026: 91 datarijen, alle 91 `geverifieerd`** (rubriek 5a van 2020-2025 met de officiële *Toelichting bij de Suppletie btw*, januari 2025, p. 3; zie `docs/btw-verificatie/2020-2025/RUBRIEK-5A-2020-2025.md`). Nieuw aangiftejaar = nieuwe rijen met een nieuw `aangiftejaar`; 2027 volgt na publicatie van de officiële lijst

### `belasting/btw-controlepunten.csv`

**Inhoud.** De 21 controlepunten als data, met afkeurgrond, ernst en testrichtlijn

**Onderhoud.** Meegeleverd met de aangifte. Rubriekverwijzingen afgestemd op de rubrieken 2026. MVP-taak 3 (V017b, RA-16): namen en teksten van P05 ("Btw-totaal gelijk aan som btw-regels"), P11 ("Teruggaaf"), P13 ("Personeelsvoorzieningen en voorbelasting", € 227), P15 ("Aansluiting ingediende aangiften") en P21 ("Administratieplicht en brondocumenten") volgens het besluit; P01, P17 en P20 wachten op hun codewijziging (V040, V038), anders beschrijft de data gedrag dat er niet is. De set is beoordeeld op onderzoek, niet door een RA

### `belasting/wettelijke-rente.csv`

**Inhoud.** De wettelijke rente (`niet_handel`, art. 6:119 BW) en de wettelijke handelsrente (`handel`, art. 6:119a en 6:120 lid 2 BW) per `geldig_van`, percentage als procentgetal met komma (`10,40`), met bron en status. Gelezen door `boekhoud_core::herinnering::rentetabel_uit_csv` (app: `crates/boekhoud-app/src/herinnering.rs`). Een periode vóór de eerste rij heeft geen rentevoet: de rente is dan onbekend

**Onderhoud.** Niet-handel 4 % vanaf 2026-01-01 en handel 10,40 % vanaf 2026-07-01 `geverifieerd` (letterlijk Besluit vaststelling wettelijke rente en rijksoverheid.nl). Handel 10,15 % vanaf 2025-07-01 en 2026-01-01 `te-valideren`: letterlijk in het informatieblad van het KCBR (januari 2026) en afgeleid uit de ECB-rente plus acht procentpunten; niet op rijksoverheid.nl zelf gezien (WP4b, besluit AUD-WP4b-3). Een nieuw halfjaar is een nieuwe rij met nieuwe `geldig_van`

### `belasting/contante-betaling-grens.csv`

**Inhoud.** De grens voor een contante betaling (`soort;geldig_van;geldig_tot;bedrag;bron;status;opmerking`), bedrag met komma, per `geldig_van`. Gelezen door `crates/boekhoud-app/src/kas.rs` (`contante_grens_op`): het Kas-scherm waarschuwt vanaf dit bedrag en weigert niets (E-08c, besluit AUD-P3-1). Vóór de eerste rij geldt geen grens

**Onderhoud.** `handelaar_goederen` 3.000,00 vanaf 2026-01-01 `geverifieerd` (letterlijk Belastingdienst en Ondernemersplein, opgehaald 30-11-2026)

### `belasting/btw-parameters.csv`

**Inhoud.** Fiscale parameters van de suppletie (taak 27): correctiegrens (vanaf 24-01-2019 "minder dan", vanaf 01-01-2025 "ten hoogste" € 1.000), suppletietermijn (vanaf 2025 56 dagen; 2020–2024 zo spoedig mogelijk), aantal kalenderjaren en de grens personeelsvoorzieningen; per rij `geldig_van`, `geldig_tot`, `bron` en `status`

**Onderhoud.** Per rij: de rijen vanaf 2025 en het aantal jaren `geverifieerd`, de rij grens 2019–2024 en de termijn 2020–2024. De grens personeelsvoorzieningen is vanaf 2026-01-01 `geverifieerd` (BUA art. 4 lid 1 en Toelichting 2026 p. 16); vóór 2026 is zij onbekend. Een wijziging is een nieuwe rij (D6)

### `belasting/kia-tabel.csv`

**Inhoud.** Kleinschaligheidsinvesteringsaftrek per jaar (2020-2026): schijven (`van` exclusief, `tot` inclusief, `-` = onbegrensd; soorten `schijf_vast`, `schijf_percentage`, `schijf_afbouw_vast` + `schijf_afbouw_percentage`), `minimum_bedrijfsmiddel`, `desinvestering_drempel` en `desinvestering_termijn_jaren`

**Onderhoud.** 2025-2026 uit art. 3.41 lid 2, 3.45 lid 2 en 3.47 Wet IB 2001 en `geverifieerd`; 2020-2024 uit `data/historie-2020-2025/` (25 `bron-gecontroleerd`, 20 `te-valideren`). Nieuw jaar = nieuwe rijen met een nieuw `jaar`; een jaar zonder rijen is voor de kern `ONBEKEND`

### `belasting/dividendbelasting-parameters.csv`

**Inhoud.** Parameters van de dividendwizard (R4-7): `parameter;waarde;eenheid;geldig_van;geldig_tot;bron;citaat;zekerheid;status`. `tarief` 15 procent (art. 5 Wet DB 1965) en `afdrachttermijn` 1 maand (art. 19 lid 3 AWR)

**Onderhoud.** Beide rijen `geverifieerd` met citaat: op 21-10-2026 letterlijk gelezen in de BWB-XML van de Wet DB 1965 (toestand 2025-01-01) en de AWR (toestanden 2025-01-01 en 2026-01-01). `geldig_van` 2025-01-01 is de oudste gecontroleerde toestand, niet de ingangsdatum van de regel; vóór die datum is het tarief voor de kern `ONBEKEND` (geen voorstel). Een wijziging is een nieuwe rij (D6)

### `belasting/vrijwilligersregeling.csv`

**Inhoud.** De vrijwilligersregeling per periode (SV-7, besluit SV7-3, `docs/STICHTING-VERENIGING-FO.md` §8.1.2): `parameter;waarde;eenheid;geldig_van;geldig_tot;bron;citaat;zekerheid;status` met `maand_maximum`, `jaar_maximum`, `uur_21_of_ouder` en `uur_jonger_dan_21` (vier rijen per periode, bedragen met komma). Gelezen door `boekhoud_bedrijfsvoering::vrijwilligers::Regelingen::lees` (app: `crates/boekhoud-app/src/vrijwilligers.rs`); de lezer weigert een ontbrekende of dubbele parameter, een geverifieerde rij zonder citaat en overlappende periodes

**Onderhoud.** 4 rijen voor 2026 (2026-01-01 t/m 2026-12-31): € 220 per maand, € 2.200 per kalenderjaar, € 5,75 per uur vanaf 21 jaar en € 3,40 per uur jonger dan 21, alle `geverifieerd` met citaat (Belastingdienst, twee pagina's, op 21-11-2026 letterlijk gelezen, jaartal 2026). Andere jaren zijn `ONBEKEND` en worden niet getoetst; een nieuw jaar is een nieuwe rij (D6)

### `belasting/wtta-parameters.csv`

**Inhoud.** De datums van de Wtta en het aansprakelijkheidspercentage (besluit WTTA-1, `docs/WTTA-FO.md`): `parameter;waarde;eenheid;bron;citaat;zekerheid;status` (9 rijen): aanmelden voor de overgangsregeling (01-11 t/m 31-12-2026), inwerkingtreding (01-01-2027), toelating aanvragen (01-05 t/m 30-06-2027), openbaar register (01-07-2027), handhaving (01-01-2028), de jaarlijkse onderbouwing van een ontheffing (vóór 1 november, `maand-dag`) en het 35%-aansprakelijkheidsvermoeden (art. 34a IW 1990)

**Onderhoud.** 6 rijen `geverifieerd` (letterlijk citaat van de NAU of de wet), 3 `te-valideren` (aanvraagperiode niet letterlijk overgenomen; jaarlijkse onderbouwing alleen uit een ontwerpbesluit en de nieuwsbrief)

### `belasting/winst-parameters.csv`

**Inhoud.** Parameters van de fiscale winstberekening (indicatie, MVP-9, RA-39/RA-40): `regeling;parameter;waarde;eenheid;geldig_van;geldig_tot;bron;citaat;zekerheid;status`. IB: urencriterium, zelfstandigenaftrek (2020-2027), startersaftrek, MKB-winstvrijstelling, gemengde kosten (drempel en 80%), privévervoermiddel per km, bijtelling auto (22%/25%/35%, youngtimergrens, 500 km, CO2-verlaging); Vpb: tarieven, schijfgrens, gemengde kosten (0,4% loonsom, € 5.700, 73,5%); daarnaast de onderzoeksrijen Vpb-verliesverrekening, fiscale eenheid (Vpb en btw), deelneming, box 2 (excessief lenen) en DGA (rekening-courant) uit BESLUITEN-FISCAAL §26 en §27

**Onderhoud.** 2025-2026 letterlijk uit de BWB-XML en `geverifieerd`; 2020-2024 uit `data/historie-2020-2025/` (71 `bron-gecontroleerd`, 29 `te-valideren`, tijdelijk als operationele kopie); 2027 `aangekondigd`/`te-valideren` waar van toepassing. Sleutel (`regeling`, `parameter`, `geldig_van`) uniek, perioden overlappen niet; een tariefwijziging is een nieuwe rij (D6). Een ontbrekende rij is voor de kern `ONBEKEND`

### `jaarrekening/grensbedragen.csv`

**Inhoud.** Grensbedragen micro, klein en middelgroot voor de jaarrekening van een bv (JR-01, MVP-taak 25): `categorie;criterium;grens;vergelijking;geldig_vanaf_boekjaar_begin;geldig_tot_boekjaar_begin;bron;zekerheid;status`. Activa en netto-omzet "niet meer dan", werknemers "minder dan"; per categorie en criterium aaneensluitend van 0001-01-01 tot 9999-12-31 (15 rijen)

**Onderhoud.** Overgenomen uit JR-01 (`docs/BESLUITEN-FISCAAL.md` §15.6, onderzoek MVP-49 §3 en dubbele controle DC-BJ, letterlijk gelezen in BW 2 en Stb. 2024, 52): `geverifieerd`; de oude bedragen van klein en middelgroot (alleen via de nota van toelichting) `te-valideren`. In deze sessie niet opnieuw tegen de bron gelezen. Een verhoging is een nieuwe rij (D6)

### `jaarrekening/grondslagen.csv`

**Inhoud.** De vaste lijst met grondslagen van waardering en resultaatbepaling waaruit AI-functie A117 kiest (batch 2 van `docs/AI-UITVOERING-FO.md` §8): `code;post;naam;tekst;bron;status` (15 rijen). `post` is een modelpost uit `modelposten.csv` of `algemeen`/`resultaat`; `tekst` is de zin die de app in het veld *Grondslagen* zet (nooit tekst van het model)

**Onderhoud.** Eigen voorstel op 07-11-2026 met een verwijzing naar BW Boek 2 Titel 9 waar die er is; **de wetsartikelen zijn in deze sessie niet gelezen** (geen netwerk) en vier rijen hebben geen wetsartikel (gangbare praktijk): alle rijen `te-valideren`

### `jaarrekening/modelposten.csv`

**Inhoud.** Posten van balans model D en winst-en-verliesrekening model I (Besluit modellen jaarrekening; JR-05): `model;code;ouder;volgorde;naam;kant;toewijsbaar;saldo_andere_kant;kasstroom;herkomst;status` (37 rijen). `saldo_andere_kant` bepaalt of een saldo aan de andere kant in een tegenpost komt (JR-09); `kasstroom` is het voorstel voor het vrijwillige kasstroomoverzicht (JR-08, geen wettelijke bron)

**Onderhoud.** Namen uit MVP-49 §5 (de modelafbeeldingen zijn in het onderzoek bekeken, niet in deze sessie): alle rijen `te-valideren`

### `jaarrekening/rgs-modelpost.csv`

**Inhoud.** Voorstel RGS-code → modelpost (JR-07): `rgs;modelpost;blokkade;herkomst;status` (44 rijen); het langste passende voorvoegsel wint, en alleen voor een RGS-code die (of waarvan de eerste vier tekens) `geverifieerd` in `rgs/rgs-taxonomie-structuur.csv` staat. `blokkade` = ja: een rekening met saldo hoort niet in de jaarrekening van een bv

**Onderhoud.** MVP-49 §8.2, aangevuld met eigen voorstellen uit de RGS-naam (niveau 3 en 4, gemarkeerd in `herkomst`): alle rijen `te-valideren`; het voorstel wordt nooit automatisch toegepast (de gebruiker neemt het over)

### `belasting/btw-herzieningstermijnen.csv`

**Inhoud.** Herzieningstermijn voor de btw op investeringsgoederen: roerend 4 boekjaren na het jaar van ingebruikname (1/5 per jaar), onroerend 9 (1/10), investeringsdienst 4 (1/5, vanaf 2026-01-01, `minimum_vergoeding` 30000 exclusief btw), met `geldig_van`/`geldig_tot`

**Onderhoud.** Art. 13 en 13a Uitvoeringsbeschikking OB 1968, gelijk in de toestanden 2024-01-01, 2025-01-01 en 2026-04-01; `geldig_van` 2024-01-01 is de oudste gecontroleerde toestand, niet de ingangsdatum van de regel. Twee rijen `te-valideren` (roerend, onroerend; RA-36) en één `geverifieerd` (`investeringsdienst`). De kern eist `noemer = volgende_boekjaren + 1`

### `belasting/accountant-termijnen.csv`

**Inhoud.** Termijnen en regelingen voor de accountantsfuncties (ACC-60, besluit ACC-60-12): `onderwerp;parameter;waarde;eenheid;geldig_van;geldig_tot;bron;zekerheid;status`. Aangiftetermijnen IB en Vpb, becon-uitstel belastingjaar 2025, bezwaartermijn, EIA, MIA en Vamil, herinvesteringsreserve, verliesverrekening IB box 1 en 2, bezitseis fiscale eenheid 2025 en de wettelijke Wwft-bewaartermijn. **Alle rijen `te-valideren`**: de waarden komen uit het onderzoek van 20-11-2026 door een aparte agent en zijn door de regisseur niet zelf tegen de bron gelezen. Niet opgenomen: het EIA-maximum 2026 (wet en RVO spreken elkaar tegen) en het becon-inleverschema (uit een figuur afgeleid). Nog door geen code gelezen

### `btw/oss-parameters.csv`

**Inhoud.** De drempel van de Unieregeling (OSS): `parameter;waarde;eenheid;geldig_van;geldig_tot;bron;status`. Eén rij `oss-drempel;10000;EUR;2021-07-01;;BD-EUPART;geverifieerd` (OSS-B2, `docs/OSS-KASSTELSEL-ICP-FO.md` §5.3). Gelezen door `boekhoud_core::oss::OssParameters`; alleen een rij met status `geverifieerd` geldt

**Onderhoud.** De rij is letterlijk het besluit OSS-B2 (bron BD-EUPART) en `geverifieerd`. Een latere wijziging is een nieuwe rij met een nieuwe `geldig_van` (D6); zonder geldige rij is de drempel `ONBEKEND` en geeft de teller geen nul

### `belasting/eu-btw-tarieven.csv`

**Inhoud.** Btw-tarieven per EU-lidstaat in de RA-17-lange-vorm: `land;tariefsoort;tarief;toepassing;regio;geldig_van;geldig_tot;bron;status;opmerking` (88 rijen, 27 landen). Tariefsoorten: `standaard`, `verlaagd`, `super_verlaagd`, `parkeertarief`, `nultarief`. `regio` is `nationaal` (nationaal tarief, exclusief bijzondere regio's zoals de Azoren en de Canarische Eilanden)

**Onderhoud.** De 28 standaardtariefrijen (Estland heeft twee historische perioden) zijn `geverifieerd`: de 27 actuele tarieven op 24-11-2026 tegen de officiële EC-tabel, de historische Estse 22 tegen EMTA en de nationale startdatums van NL, FI en EE tegen de nationale bron. `geldig_van` is de nationale ingangsdatum waar bekend, anders de TEDB-peildatum 2026-10-18; voor FI-verlaagd, EE 9 en LT 9 is het de oudste gecontroleerde toestand, zoals de rij zegt. De LT-rijen komen uit RA-17, de EE-rijen uit EMTA, de FI-rijen uit Vero.fi en het Oostenrijkse 4,9%-tarief uit de BMF. Verlaagde, superverlaagde en parkeertarieven zijn `te-valideren`, behalve de nationale rijen van NL en FI. Een tariefwijziging is een nieuwe rij met een nieuwe `geldig_van`; de oude rij wordt alleen in `geldig_tot` gesloten, nooit in tarief of ingangsdatum (I3/D6)

### `rechten/rechtenmatrix.csv`

**Inhoud.** Rechten per rol per module (61 modules × 9 rollen; een test eist dat het aantal gelijk is aan `Module::ALLE.len()`), letterlijk uit `docs/RECHTEN-MATRIX.md` §3; sinds de integratie `int-relay` ook *Boekhouding - Beleggingen* (BELEG-1)

**Onderhoud.** Een test bewaakt dat CSV en document gelijk blijven; wijzigen = eerst het document. `boekhouder_extern` is de achtste kolom (ACC-B1) en de matrix is het maximum; de koppeling bepaalt de werkelijke rechten. `salarisadministratie` is de negende kolom (SB-4); de vijf *Salaris*-modules staan onderaan

### `grootboekschema/tussenrekeningen-betaalproviders.csv`

**Inhoud.** De tussenrekening "Onderweg - <partij>" en "Nog te ontvangen kostenfactuur - <partij>" per betaalprovider of marktplaats (B11, WP-KV-B5). **Geen rekeningnummer en geen RGS-code**: `rgs_code` is `ONBEKEND` en elke rij is `te-valideren`. De app maakt bij gebruik een vrije rekening aan in 1900-1999 en 2900-2999 (een implementatiekeuze, geen fiscale waarde) of gebruikt een bestaande balansrekening die de gebruiker kiest

**Onderhoud.** Ingericht als verwijzing; de rekeningnummers en de RGS-code zijn nog niet vastgesteld. Een gebruiker kan ze altijd zelf kiezen

### `rechten/categorieen-extern.csv`

**Inhoud.** De vaste vertaling van elke module naar categorie C1–C16 of *nooit extern* (`module;categorie;nooit_extern`), met UTF-8-BOM en `;`

**Onderhoud.** Een test controleert dat elke module precies één categorie heeft of nooit extern is; de kern leest het bestand en weigert bij een fout (fail closed). Niet extern: AI-assistent, AI-promptaanpassing, AI-modelbeheer, meldingscentrum, integraties en partneraanbiedingen. De vijf *Salaris*-modules horen bij C15, die nog niet beschikbaar is (ACC-B12): een externe partij krijgt daar geen toegang

### `grootboekschema/activagroepen.csv`

**Inhoud.** Activagroepen (gebouwen, grond, machines, inventaris, vervoermiddelen, IT, software) met de standaardrekeningen uit het zzp-schema (activa, cumulatieve afschrijving, afschrijvingskosten, boekwinst, boekverlies), de herzieningssoort (`roerend`, `onroerend`, `ONBEKEND`), `afschrijven` (`ja`/`nee`; grond `nee`) en `kia` (`ja`/`uitgesloten`; grond `uitgesloten`, art. 3.45 lid 1 b Wet IB 2001)

**Onderhoud.** Besluit operator VB5 (17-10-2026): de gebruiker kan elke rekening per activum wijzigen. Alle 7 rijen `te-valideren` (RA-38, F89–F91); een test controleert dat elke rekening in het zzp-schema bestaat met de juiste soort

### `belasting/afschrijving-grenzen.csv`

**Inhoud.** Fiscale grenzen voor de signalen bij de afschrijving: `max_jaarpercentage` 20 en `max_jaarpercentage_goodwill` 10 (art. 3.30 lid 2 Wet IB 2001, `geverifieerd`), `direct_kosten_grens` 450 (Belastingdienst *Wat is afschrijven?*, `te-valideren`; ingangsdatum niet onderzocht, daarom `geldig_van` 2026-01-01)

**Onderhoud.** Met `geldig_van`/`geldig_tot`; de app waarschuwt alleen, zij blokkeert niet (WP8). De twee percentages zijn `geverifieerd`, `direct_kosten_grens` is `te-valideren`

### `rechten/ai-functies.csv`

**Inhoud.** De rechtenindeling van alle AI-functies (`code;module;handeling`), met UTF-8-BOM en `;`; sinds ACC-RBAC-1 (07-11-2026)

**Onderhoud.** Elke functie uit `ai/functies.json` heeft precies één regel; de kern (`boekhoud-core::ai_rechten`) leest het bestand en weigert een functie zonder regel. Een functie vraagt naast *AI — Assistent* het recht op het onderdeel waar zij bij hoort; salarisfuncties gaan langs de salariscontrole

### `rechten/acties.csv`

**Inhoud.** De actiecatalogus van de samenwerkingslaag: 128 acties met code, module, soort, Nederlands label en risico

**Onderhoud.** **Gegenereerd** met `node tools/rechten/genereer.mjs` uit `rechtenmatrix.csv` en `rollen.json`; nooit met de hand bewerken. Een actiecode is stabiel; een nieuwe module krijgt een nieuwe sleutel. De backend-seeder leest `server/backend/database/data/acties.json` (besluit TOEGANG-3)

### `rechten/rollen.json`

**Inhoud.** De systeemrol-definities die niet uit de zevenkolomsmatrix komen: `accountant_assistent`, `externe_boekhouder`, `kantoorbeheerder` en `adverteerder`, met hun acties of hun differentie ten opzichte van een matrixrol

**Onderhoud.** Alleen via een besluit wijzigen; daarna `node tools/rechten/genereer.mjs` en de backend-seeder opnieuw uitvoeren. De assistent is de accountant **zonder** indienen, deponeren, betalen, perioden afsluiten, instellingen, import/export, integraties, AI-beheer, IB-persoonsgegevens en partnertips

### `koppelingen/migratie-veldmappings.csv`

**Inhoud.** Bronveld → doelveld per bronpakket (9 concurrenten + CAMT/MT940)

**Onderhoud.** Uitbreiden bij elke nieuwe bron

### `koppelingen/accountant-software.csv`

**Inhoud.** De onderzochte software voor accountants en externe boekhouders (`naam;categorie;api;koppelvorm;prioriteit;status;bron;toelichting`), met https-bron en status; sinds ACC-SOFTWARE-1 (07-11-2026)

**Onderhoud.** Een test bewaakt acht kolommen, unieke namen, prioriteit 1–5, een bekende status en een https-bron. Een onbekende API belooft geen koppelvorm. Geen live connector; het onderzoek staat in `docs/ACCOUNTANTSOFTWARE-KOPPELINGEN.md`

### `koppelingen/iban-lengtes.csv`

**Inhoud.** De vaste lengte van een IBAN per landcode (`landcode;land;lengte;bban_structuur;bron;status`), lengte = 4 + lengte van de BBAN uit het IBAN-register van SWIFT. Gelezen door `boekhoud_bank::iban_lengte` en, als gegenereerde tabel, `packages/ui/src/iban-lengtes.ts` (een test vergelijkt die met dit bestand); E-11a, besluit AUD-P3-2

**Onderhoud.** 89 landen, alle `te-valideren`: overgenomen uit een kopie van release 101 (python-stdnum); het register op swift.com was op 30-11-2026 niet bereikbaar

### `rgs/rgs-taxonomie-structuur.csv`

**Inhoud.** De RGS-codes die het product gebruikt, met `herkomst` en `status`

**Onderhoud.** **Gegenereerd** door `tools/rgs/genereer_rgs.py` uit de officiële **RGS 3.8 (definitief)** van referentiegrootboekschema.nl (`RGS 3.8-def.xlsx`, tabblad `Totaal-RGS3.8-def`, definitief sinds 10-12-2025, opgehaald 20-10-2026, SHA-256 `5c47edd7…e07a`; niet met de hand bewerken). Omdat de gebruiksvoorwaarden van de bron niet zijn vastgesteld, bevat het bestand niet de hele lijst (4.979 codes) maar: niveau 1–2 volledig, alle niveau-3-groepen onder `BEiv`, elke `rgs_code` uit `grootboekschema-*.csv` met al haar bovenliggende codes, en `BEivAgiAgi` (oude seedcode van de geschrapte `2440`). Naam (`Omschrijving (verkort)`), omschrijving en niveau zijn letterlijk uit de bron; `voorbeeld` is de eerste onderliggende code. Het script weigert een gebruikte code die niet in de bron staat, inactief is, dubbel voorkomt of niet bij het soort rekening past; `--controle` meldt of het bestand nog gelijk is aan de bron. **Fout in de bron:** `WKprKvg` komt in RGS 3.8 twee keer voor (ook als "Kosten van personeel", in 3.7 `WKprKvp`); de seed gebruikt die code niet. Verschil 3.7 → 3.8 volgens het tabblad `RGS3.8-versus-RGS3.7`: geen vervallen codes, vier nieuwe rentecodes, twee gewijzigde codes (`BVasCviVvpHcd` → `…Hnd`, `WKprKvp` → `WKprKvg`); geen ervan raakt de seed. **Eén controle:** `python3 -I tools/rgs/genereer_rgs.py <cachemap> --controle` (vervangt `tools/rgs/controleer_rgs.py` van MVP-taak 54, dat RGS 3.7 controleerde; de RGS 3.7-mapping in [`docs/onderzoek/RGS-HERSTEL-MAPPING.md`](../docs/onderzoek/RGS-HERSTEL-MAPPING.md) is sindsdien achtergrond bij migratie 050). Uitkomst 21-10-2026: 305 rijen, gelijk aan de bron De interne geheugencodes `NL…` zijn als `intern` gemarkeerd (geen RGS-code). `opname_jaarrekening` is afgeleid uit de hoofdgroep, niet uit een kolom van de bron

### `sbr/sbr-mapping.csv`

**Inhoud.** Jaarrekeningrubrieken → SBR/iXBRL-taxonomieconcepten. **Niet gebruiken voor het deponeringsbestand** (MVP-52 F-52-1: de conceptnamen bestaan niet in de taxonomie); daarvoor gelden sinds MVP-taak 26 B1/B2 de twee `sbr/kvk-*`-bestanden hieronder. Blijft staan als ontwerpmateriaal

**Onderhoud.** **TE VALIDEREN** tegen de actuele SBR-taxonomie (conceptnamen nog niet geverifieerd)

### `sbr/kvk-taxonomie-versies.csv`

**Inhoud.** **Deponering micro/klein (MVP-61 B1, 21-10-2026):** per NT-versie (NT20, NT21) de boekjaren waarvoor zij geldt (`geldig_van`/`geldig_tot` = begindatum van het boekjaar; het jaar waarin het boekjaar begint is leidend), de acceptatietermijn van KVK, de entrypoints micro en klein (volledig adres) en de namespaces van de standaardprefixen

**Onderhoud.** **Gegenereerd** door `tools/sbr/genereer_kvk_data.py` (zie §KVK-deponering); `geverifieerd` met letterlijk citaat uit de KvK Business Rules NT21 v1.1 §1.2; de vier entrypoints gaven HTTP 200 en staan in de taxonomiepakketten. Een nieuwe NT-versie is een nieuwe rij (D6); een boekjaar zonder rij is `ONBEKEND`

### `sbr/kvk-concepten-micro-klein.csv`

**Inhoud.** **Deponering micro/klein (MVP-61 B2):** per NT-versie en entrypoint elk rapporteerbaar concept uit de presentation-linkbases (NT20 micro 70, klein 579; NT21 micro 71, klein 607), met groep, Nederlands label, type, basistype, periodType, balance, balansrol (`post`/`totaal`), toegestane waarden en patroon, en voor de 13 (micro) en 27 (klein) balansconcepten de RGS-regel uit de RGS-taxonomie NT20

**Onderhoud.** **Gegenereerd** (zie §KVK-deponering). Concepten `geverifieerd` met de letterlijke declaratie als citaat. De RGS-regels zijn op 19-11-2026 alle 80 (NT20 én NT21) tegen de officiële NT20-mapping gecontroleerd; de 40 NT21-rijen blijven op `te-valideren` met als bron dat NT21-RGS nog niet is gepubliceerd. Zie `docs/onderzoek/SBR-B8-EN-NT21-2026-11-19.md`. De kern leest het bestand strikt (`crates/boekhoud-core/src/kvk_taxonomie.rs`)

### `belasting/ib-parameters-2026.csv`

**Inhoud.** Parameters van de inkomstenbelastingberekening (74 rijen; `parameter;waarde;eenheid;geldig_van;geldig_tot;bron;status`): box 1, box 2, box 3, heffingskortingen, giften, eigenwoning, bijleenregeling, lijfrenteruimte en dergelijke. Alle rijen gelden in 2026. `crates/boekhoud-core/build.rs` maakt er `Decimal`-constanten van (geen runtime-lezer)

**Onderhoud.** 72 rijen `geverifieerd`, 2 `te-valideren`; de nieuwe lijfrenterijen gebruiken ook de eenheid `factor`. Een tweede jaar in hetzelfde bestand met dezelfde `parameter`-naam overschrijft in `build.rs` stilzwijgend de eerdere waarde (de laatste rij wint)

### `belasting/lijfrente-jaarruimte-historie.csv`

**Inhoud.** Historische lijfrenteparameters 2016–2025 voor de herberekening van de reserveringsruimte (`jaar;percentage;franchise;max_premiegrondslag;max_jaarruimte;pensioenaangroei_factor;nettofactor;bron;status`), 10 rijen. De percentages, franchise, maximale premiegrondslag en maximale jaarruimte zijn per jaar gecontroleerd tegen *Belangrijkste wijzigingen belastingen* van het Ministerie van Financiën (tabel 38); de factor A volgt uit Wet IB 2001 art. 3.127 lid 4 en de nettofactor uit 1 minus het hoogste box 1-tarief van dat jaar. `max_premiegrondslag` is de premiegrondslag **na** franchise; de rekenkern telt de franchise daarom één keer op bij de inkomensgrens. `crates/boekhoud-core/src/ib_aftrek.rs` leest het bestand met `include_str!` en valideert de jaren in de rekenkern

**Onderhoud.** 10 rijen `geverifieerd` (2016–2025). De nettofactor is 0,48 voor 2016–2017, 0,4805 voor 2018, 0,4825 voor 2019 en 0,505 vanaf 2020. Een ontbrekend of ongeldig jaar geeft een Nederlandse fout. De 2026-waarden staan in `ib-parameters-2026.csv`

### `belasting/lijfrente-a2-percentages.csv`

**Inhoud.** Wettelijke A2-staffel (`leeftijd_vanaf;leeftijd_tot;percentage_38r;percentage_18a;vanaf;tot;bron;status`), 11 leeftijdsrijen. `percentage_38r` is de maximale premie uit artikel 38r lid 1 Wet LB; `percentage_18a` is het vlakke 30%-maximum uit artikel 18a lid 1 Wet LB. De tabel geldt vanaf 1 juli 2023 en is gebruikt voor de historische A2-berekening over 2025. `crates/boekhoud-core/src/ib_aftrek.rs` leest het bestand met `include_str!`

**Onderhoud.** 11 rijen `geverifieerd` tegen de wettekst; de tabel is sinds de invoering van de WTP niet gewijzigd. Een leeftijd onder 15 jaar of een ontbrekende pensioengrondslag geeft een Nederlandse fout

### `belasting/erf-schenk-parameters.csv`

**Inhoud.** Erf- en schenkbelasting: schijfgrens, tarieven per tariefgroep, vrijstellingen (26 rijen; zelfde kolommen als `ib-parameters-2026.csv`). Ook als constanten in `crates/boekhoud-core/src/erf_schenk.rs` (wijzig beide samen)

**Onderhoud.** 20 rijen 2026 `geverifieerd` tegen belastingdienst.nl; 6 rijen 2027 `te-valideren` (secundair, Belastingdienst nog niet gepubliceerd)

### `belasting/stichting-vereniging-parameters.csv`

**Inhoud.** Waarden voor stichting en vereniging (SV-6, SV-9): `regeling;parameter;waarde;eenheid;geldig_van;geldig_tot;bron;citaat;zekerheid;status`. Vpb: vrijstelling art. 6 (jaargrens € 15.000, grens van vijf jaar € 75.000); AWR: standaardformulier publicatieplicht (€ 50.000 baten bij fondsenwerving, € 100.000 lasten zonder) en de publicatietermijn van zes maanden. Ingelezen door `crates/boekhoud-core/src/stichting_fiscaal.rs` (`include_str!`); een rij die niet `geverifieerd` is of niet 10 kolommen heeft, doet niet mee

**Onderhoud.** 5 rijen, letterlijk gecontroleerd op 21-11-2026 tegen wetten.overheid.nl (versies 01-01-2025 en 01-01-2026) en de Belastingdienst (`docs/BESLUITEN-FISCAAL.md`, SV-6-9-FISC), `geverifieerd`, geldig 2025-01-01 t/m 2026-12-31; een jaar daarbuiten is `ONBEKEND` (de kern toetst dan niet). Het verschil tussen "ten minste" (regeling) en "meer dan" (Belastingdienst) is vastgelegd in het besluit

### `belasting/kinderopvangtoeslag-tabel-2026.csv`

**Inhoud.** Kinderopvangtoeslagtabel 2026 (69 rijen; `van;tot;percentage_eerste_kind;percentage_volgend_kind;geldig_van;geldig_tot;bron;status`), gelezen uit de Belastingdienst-publicatie *Berekening kinderopvangtoeslag 2026*. De tabel staat ook in `crates/boekhoud-core/src/kinderopvangtoeslag.rs` (wijzig beide samen)

**Onderhoud.** 69 rijen `geverifieerd`, aaneengesloten (test)

### `belasting/kinderopvangtoeslag-tabel-2025.csv`

**Inhoud.** Kinderopvangtoeslagtabel 2025 (69 rijen, zelfde kolommen als 2026; bron *Berekening kinderopvangtoeslag 2025*, `geverifieerd`; de rij 129.304-133.045 heeft voor het 2e kind 85,90%, zoals de bron)

### `belasting/toeslagen-parameters.csv`

**Inhoud.** Grenzen voor zorgtoeslag, huurtoeslag en kindgebonden budget 2025 (TOESLAG-JAAR-1, 42 rijen) en 2026 en de gepubliceerde vermogensgrenzen 2027 (86 rijen; zelfde kolommen als `ib-parameters-2026.csv`). De waarden staan als constanten in `crates/boekhoud-core/src/toeslagen.rs` (nog geen `build.rs`-koppeling; wijzig beide samen). Kinderopvangtoeslag ontbreekt (`ONBEKEND`)

**Onderhoud.** 44 rijen `geverifieerd` tegen de publicaties *Berekening … 2026* en de nieuwspagina 2027 van de Belastingdienst (hoofdbron, besluit PART-9)

### `migratie/`

**Inhoud.** Overstapwizard: `bron-instructies.csv` (menupad en uitleg per boekhoudpakket, 11 rijen, alle `te-valideren`) en `bronprofielen.csv` (kolomindeling per pakket en entiteit; alleen de kopregel, nog geen geverifieerd profiel); uitleg in `migratie/README.md`

**Onderhoud.** `te-valideren` tot een profiel tegen een echt exportbestand is gecontroleerd

### `gids/categorieen.csv`, `gids/categorie-afbeelding.csv`

**Inhoud.** **Nieuw (27-10-2026, besluit GS-B11):** de ene categorielijst van de gids (21 rijen: `sleutel;label;volgorde;status;herkomst`) en de afbeelding van alle 44 categorieën uit de triggercatalogus (`docs/LARAVEL-BACKEND.md` §15.2) op een gidscategorie (`triggercategorie;gidscategorie;zekerheid;status;herkomst`, zekerheid `HOOG`/`MIDDEL`/`LAAG`). Ingelezen in `server/chat` met `php artisan chat:gids-categorieen <categorieen.csv> <afbeelding.csv>` (alles of niets; een categorie die verdwijnt, wordt inactief)

**Onderhoud.** Alle rijen `te-valideren`: de lijst is overgenomen uit LB §26.2.1 en de oude `config/chat.php`; de afbeelding is een voorstel van de regisseur ter bevestiging door de operator (`docs/GIDS-SAMENVOEGING-FO.md` §6.6, GS-V1). Een test in `server/chat` faalt als een triggercategorie geen afbeelding heeft

### `uitbreidingen/categorieen.csv`

**Inhoud.** **Nieuw (08-11-2026, PLT-B6):** de startlijst van de winkel: 21 categorieën en 20 branches uit `docs/PLUGINPLATFORM-FO.md` §7.3, kolommen `sleutel;naam;soort;volgorde;status;herkomst`. Het manifest van een uitbreiding noemt `categorie` en `branches` met deze sleutels. De sleutel is **(soort, sleutel)**: `verhuur` en `overig` bestaan als categorie én als branche. Een subcategorie is een eigen sleutel uit dezelfde lijst (ten hoogste twee per uitbreiding)

**Onderhoud.** Alle rijen `te-valideren`: de lijst is letterlijk uit §7.3 overgenomen en nog niet door de redactie bevestigd. De redactie beheert haar in de backend (PLT-B10). Wijzigen = nieuwe rij of een nieuwe `status`, nooit stil een sleutel hergebruiken

### `uitbreidingen/wortelsleutels.json`

**Inhoud.** **Nieuw (16-11-2026, PLT-PORT-9):** de drie gepinde publieke wortelsleutels van het uitbreidingenregister (Ed25519, base64) en het laagste volgnummer van de sleutelverklaring (`docs/UITBREIDINGEN-TECHNISCH.md` §2.4, §2.5); in de app ingebakken (`boekhoud-app::uitbreidingen::config`)

**Onderhoud.** Status `ONBEKEND`: de sleutels en hun houders zijn niet bekend en de lijst is leeg. Zolang zij leeg is, weigert de app elke installatie uit de winkel met een Nederlandse melding. Een ander aantal dan drie of een ongeldige sleutel is een fout in de build. Een wortelwissel gaat via een app-update (TO §2.7)

### `uitbreidingen/rechtenafbeelding.json`

**Inhoud.** **Nieuw (16-11-2026, PLT-PORT-9):** de afbeelding van resource-rechten van uitbreidingen (bijvoorbeeld `meldingen:plaatsen`) op modules en handelingen (L/S/A/V) van de rechtenmatrix (`docs/UITBREIDINGEN-FO.md` §7.4, PLG-B7)

**Onderhoud.** Status `ONBEKEND`: er is geen besluit over de tabel; de lijst is leeg, dus elk resource-recht wordt bij het uitvoeren geweigerd (faalt gesloten). Een module heet zoals in `docs/RECHTEN-MATRIX.md`; een onbekende module of een niet-lezende handeling met alleen L weigert de app bij het laden

### `sjablonen/catalogus.json`

**Inhoud.** Statische catalogus van documentsjablonen over alle 28 sectoren (inclusief `notaris`, `catering`, `non_profit` en Wtta-sector `uitzend`), 4 regio's (`NL`, `BE`, `DE`, `EU`) en 7 documenttypen (`factuur`, `creditnota`, `offerte`, `herinnering`, `proforma`, `termijnfactuur`, `brief`) — 789 sjablonen met behoud van ID's `001`–`110` en `201`–`227`, elk voorzien van `herkomst` en `status` (`geverifieerd` of `te-valideren`, D8) en fiscale grenzen uit `data/belasting/btw-parameters.csv`; gegenereerd door `tools/genereer-catalogus.mjs` en gelezen via `packages/contracts/src/sjablonen.ts`

**Onderhoud.** Deterministisch en idempotent opnieuw genereren met `node tools/genereer-catalogus.mjs` (zie `docs/handleiding/onderdelen/overig/data.md` §9). Niet-geverifieerde vrijstellingsformuleringen en buitenlandse/2027-teksten staan op `te-valideren`

### `sjablonen/factuur-offerte-sjablonen.md`

**Inhoud.** Verplichte factuurvelden en sjablonen voor factuur, offerte, betaalverzoek, creditnota, UBL-uitvoer en kassabon

**Onderhoud.** Documentatie; niet ingebakken in de build

### `voorbeelden/zzp_dienstverlening.json`

**Inhoud.** Gegevens van de voorbeeldadministratie "ZZP Dienstverlening" (`crates/boekhoud-app/src/praktijk.rs`, `open_voorbeeld_administratie`)

**Onderhoud.** Verzonnen voorbeeld, `status` `te-valideren`

### `loon/*.csv` (28 bestanden)

**Inhoud.** Loonheffingsparameters 2026 (definitief) en 2027 (Prinsjesdag), premies, WKR, minimumloon, auto-bijtelling, transitievergoeding (bevroren rij van de versie 2026-definitief), de civiele bedragen met geldigheidsdatum (`civiele-bedragen.csv`: vast maximum transitievergoeding 2020–2026 uit de Staatscourant, besluit D-F800), tijdvakcodes, de tabellen bijzondere beloningen (`bijzondere-beloningen.csv`, door `genereer_bijzondere_beloningen.py`; nog `te-valideren`, F942) en de codelijsten van de loonaangifte (2026 en 2027; sinds SAL-031 ook fase F&Z, reden geen bijtelling, incidentele inkomstenvermindering en geslacht) en de genummerde regels van de Gegevensspecificaties 2026 en 2027 (`gs-regels.csv`, door `genereer_gs_regels.py`; `te-valideren`) voor de salarisadministratie; daarnaast drie **handgeschreven catalogi** (taak SAL-004): `looncomponenten.csv`, `controles.csv` en `situaties.csv`; en het handgeschreven `dga.csv` (taak SAL-080: drempel fictief loon zonder loon per periode, 2026 uit HB26 §18.1 met letterlijk citaat, `te-valideren` tot de tweede controle; 2027 `ONBEKEND`, dus geen rij); en het handgeschreven `awf-urennorm.csv` (besluit SF-10: urennorm AWf laag voor werknemers jonger dan 21, 52 uur per maandaangifte en 48 uur per vierwekenaangifte; 2026 uit HB26 §7.2 en 2027 uit GS27 terugkoppelcontrole 2201, met letterlijk citaat, `te-valideren`; los van de parameterversies)

**Onderhoud.** **Gegenereerd** uit officiële bronnen door `tools/loon/` (zie §Loonparameters); niet met de hand bewerken. Status per rij uit de tweede controle (`tools/loon/tweede-controle.csv`); zie §Loonparameters

### `onboarding/taken.csv`

**Inhoud.** Vaste takenlijst per branche voor een nieuwe medewerker (31 taken, zes groepen), kolommen `sleutel;groep;taak;branches;soort;partnergids_categorie;doorverwijzing;bron;status` (besluit OB-1, `docs/MEDEWERKER-ONBOARDING-FO.md`). Branchesleutels volgen `SjabloonSector`, categorieën volgen `docs/PARTNERGIDS-FO.md` §6

**Onderhoud.** Alle rijen `te-valideren`; `bron` is `redactie`, een bronnaam of `ONBEKEND` (arbo-voorlichting, BHV); `doorverwijzing` alleen waar de salarisadministratie de taak al uitvoert

### `sjablonen/betalingsvoorwaarden-en-reminders.md`

**Inhoud.** Nederlandse betalingsvoorwaarden, herinnerings- en incassobrieven

**Onderhoud.** Teksten zijn aanpasbaar per administratie

### `sjablonen/jaarrekening-bijschriften.md`

**Inhoud.** Bijschriften en toelichtingen per BW-regime (micro, klein, middelgroot, groot)

**Onderhoud.** **Status `ONTWERP`**: bouwmateriaal voor de jaarrekeninggenerator (Fase 3); het product bouwt de jaarrekening nog niet ([`docs/BEKENDE-BEPERKINGEN.md`](../docs/BEKENDE-BEPERKINGEN.md) §5 punt 2)

### `artefacten/README.md`

**Inhoud.** Register van de gedrukte layouten (factuur, offerte, rapport, jaarrekening, drukwerk): welke afdrukweergave in de app bij welke layout hoort en welke test haar pdf controleert (S7, besluit K12-5); geen losse layoutbestanden

**Onderhoud.** Documentatie

### `fouten/foutcatalogus.json`

**Inhoud.** Catalogus van foutmeldingen: een willekeurige, stabiele id van acht tekens `[A-Z0-9]` (nieuwe id's zonder O/0/I/1; drie bestaande id's zijn daarvan een vaste uitzondering), de stabiele code, wanneer de fout optreedt, de vaste Nederlandse melding en de ernst

**Onderhoud.** **Gegenereerd** met `node tools/fouten/genereer.mjs` naar Rust, TypeScript en de backend-seeder; nooit met de hand bewerken. Een id verandert **nooit**; een nieuwe fout krijgt een nieuwe id. Een fout die verdwijnt, wordt in de database op `actief = false` gezet en niet verwijderd. De `melding` is de vaste, algemene tekst; een commando mag een specifiekere melding tonen (`docs/LARAVEL-BACKEND.md` §17.9, FOUT-TEKST-1). `pnpm fouten:controleer` bewaakt de volledigheid (besluit FOUT-TEL-1)


## Regels voor deze datasets

1. **Seed, geen waarheid.** De codes en koppelingen zijn gegenereerd en dienen als startpunt.
   `rgs_code` in de grootboekschemabestanden is gekoppeld aan een bestaande code van RGS 3.8
   (datatest); een koppeling die niet zeker is, staat als `te-valideren` met de reden en wordt bij
   ingebruikname van de administratie afgestemd op de actuele RGS-release en op de
   SBR-taxonomie. Het product toont bij afwijkingen een diff in plaats van stil te overschrijven.
2. **Geldigheidsdata boven harde codes.** Fiscale gegevens (BTW-tarieven, KOR, tarieven,
   vrijstellingen) dragen `geldig_van`/`geldig_tot`. Boekingen houden de code + geldigheidsdatum vast,
   zodat een tariefwijziging nooit historie herschrijft.
3. **Deterministisch.** Getallen worden nooit door een AI-model bepaald; de AI levert alleen
   teksten, labels en classificatievoorstellen (zie `ai/prompts/`).
4. **Formaat.** CSV met `;` als scheidingsteken en **UTF-8 met BOM**, zodat een gebruiker het bestand
   in Excel (NL) zonder importdialoogvenster opent en de tekens met trema's (ë, č, é) correct ziet.
   Getallen in `NL`-notatie (decimale komma) in sjablonen, machine-leesbare getallen in CSV.
   **Elke rij heeft exact evenveel kolommen als de kop**, ook als het laatste veld leeg is.
5. **Geen puntkomma in vrije tekstvelden** — gebruik een komma of een streepje. Anders breekt de
   kolomtelling. Dit wordt bij elke CSV-wijziging gecontroleerd.
6. **Herleidbaar.** Elk gegenereerd gegeven heeft in de applicatie een herkomstlabel
   (bijv. "seed RGS 3.x" of "AI-suggestie, geaccepteerd door <naam> op <datum>").
7. **Foutcatalogus is JSON.** `fouten/foutcatalogus.json` is de enige uitzondering op de CSV-regel:
   het is een genest bestand met vaste id's dat door drie talen wordt gelezen. De id's zijn
   willekeurig en onveranderlijk; een run van de generator verandert ze nooit.

### Statuskolommen

Fiscale datasets dragen per rij een status volgens `CLAUDE.md` §2.4: `geverifieerd` (gecontroleerd tegen een
genoemde primaire bron) of `te-valideren` (nog niet gecontroleerd, of nog niet door een registeraccountant
beoordeeld). Een waarde die bewezen onjuist is maar waarvan de juiste waarde niet vaststaat, staat als
`ONBEKEND` of `TE VALIDEREN (was: ...)` in het veld zelf, zodat software die haar gebruikt faalt in plaats
van te raden. Wat een RA moet beslissen staat in [`docs/RA-REVIEWLIJST.md`](../docs/RA-REVIEWLIJST.md).
De waarde `intern` is géén fiscale status: zij markeert in `rgs/rgs-taxonomie-structuur.csv` de
geheugencodes die geen RGS-code zijn.

### Loonparameters (`loon/`)

Bron en bouwwijze: `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §7.9 en `docs/BESLUITEN-FISCAAL.md` §13.

- **Gegenereerd, niet getypt.** `tools/loon/download_bronnen.py` haalt de officiële bestanden op en controleert hun
  SHA-256 tegen `tools/loon/bronnen.json`. `genereer_parameters.py` maakt de parameterbestanden en controleert elk
  citaat letterlijk tegen de bron; xlsx-waarden komen uit de genoemde cel. `genereer_codes.py` maakt de codelijsten
  uit de Gegevensspecificaties en controleert de codes tegen het XSD van het jaar. Een correctie gebeurt in de bron
  of de generator, nooit in de CSV.
- **Versies.** Elke parameterrij hoort bij een versie in `loon/versies.csv` met publicatiestatus `voorlopig`,
  `definitief` of `ingetrokken`. Een uitgebrachte versie wijzigt nooit: een correctie is een nieuwe versie, de oude
  wordt `ingetrokken`. `crates/boekhoud-loon/tests/uitgebrachte_versies.rs` legt de inhoudshash per uitgebrachte versie
  vast (zonder de statuskolommen, zodat verificatie de hash niet verandert).
- **Kolommen.** `bron` (document, plaats, URL), `citaat` (letterlijk; leeg bij een xlsx-cel), `status`. Getallen met
  een punt als decimaalteken; percentages in procenten (35.75 = 35,75%).
- **Status `geverifieerd`** komt uit `tools/loon/tweede-controle.csv`: een onafhankelijke tweede controle (eigen lezer, zonder de generator) heeft die sleutel met precies die waarde letterlijk tegen de bron gelegd. Verandert een waarde bij een nieuwe generatie, dan valt de rij vanzelf terug naar `te-valideren`. Samengestelde omschrijvingen (codes loonbelastingtabel uit soort, kleur en tijdvak) blijven `te-valideren`, omdat de zin als geheel niet in de bron staat.
- **Tweede controle herhalen** (besluit D-F801): `python3 -I tools/loon/tweede_controle_lezer.py <cachemap> data/loon
  tools/loon/tweede-controle.csv` legt elke rij opnieuw tegen de bron met andere lezers dan de generatoren (openpyxl,
  pdfplumber/pdfminer, lxml; codes ook tegen het XSD) en schrijft de bevestigde rijen gesorteerd weg. Daarna de
  generatoren opnieuw draaien; de uitvoer van beide moet byte voor byte gelijk zijn aan wat in de repository staat.
- **Civiele bedragen** (`civiele-bedragen.csv`, besluit D-F800): `soort;geldig_van;geldig_tot;waarde;eenheid;bron;citaat;status`,
  los van de loonheffingsversies en buiten hun versiehash. Sleutel (`soort`, `geldig_van`); perioden per soort
  overlappen niet; een wijziging is een nieuwe rij (D6). Voor `transitievergoeding_maximum_vast_bedrag` gaan de data
  over de **einddatum** van de arbeidsovereenkomst (BW 7:673 lid 3); per jaar de regeling in de Staatscourant die het
  bedrag per 1 januari wijzigt. Een jaar zonder officiële bron staat er niet in: de kern meldt dan dat het maximum
  onbekend is (2027 tot de regeling verschijnt; vóór 2020 gold een andere rekenregel). `transitievergoeding.csv` blijft
  als bevroren deel van de uitgebrachte versie `2026-definitief` (de versiehash verandert niet) en krijgt geen nieuwe
  rijen; een test bewaakt dat beide voor 2026 hetzelfde bedrag noemen.
- **Codelijsten** gelden per specificatiejaar (kolom `jaar`); een code bestaat alleen in de jaren waarin zij in de
  Gegevensspecificaties staat.
- **Catalogi (taak SAL-004), niet gegenereerd.** `looncomponenten.csv` (systeemsoorten looncomponenten met de vlaggen
  van het ontwerp §6.5, incl. `aftrekpost_alle_heffingen` volgens besluit SF-8), `controles.csv` (alle P0-controles
  van ontwerp §14 met ernst, `ernst_dga` voor SB-29, `alleen_bij_premieplicht_wv` voor SB-26, moment(en) met `|`
  gescheiden, gebruikerstekst met plaatshouders `{naam}` e.d. en herstelactie) en `situaties.csv` (beslistabel S1–S9
  voor 2026 (10 rijen) en 2027 (10 rijen) volgens besluit SF-13, prioriteit SB-22; meerdere toegestane codes met `|`, `leeg` = optioneel gegeven
  leeg laten, `niet_aanleveren` = verboden gegeven) zijn met de hand uit het ontwerp en de besluiten overgenomen, met
  bron per rij. Alle rijen `te-valideren`: de combinaties zijn afgeleid (zekerheid MIDDEL) en niet door een tweede
  controle gegaan. De lezer weigert een onbekende code (tegen de codelijst van het jaar), tegenstrijdige vlaggen
  (kolom 8, 12 en 14 = kolom 3 + 4 + 5 − 7, HB26 §11.2.7–11.2.9) en een onbekende plaatshouder;
  `tests/stamdata.rs` toetst elke situatie aan de GS27-consistentieregels.
- **Bewaking.** `crates/boekhoud-loon` leest alle bestanden bij het compileren in en weigert het hele pakket bij één
  fout (kopregel, kolomaantal, getal, status, versie, dubbele sleutel). `tests/data_integriteit.rs` controleert BOM,
  regeleinden, aanhalingstekens en kolomaantallen, en dat elk bestand in de map ook wordt ingelezen.

### Kolom `peilregel` in `btw/btw-codes-2026.csv`

Het overgangsrecht van de tariefwijziging waarmee een rij begint: welk moment het tarief bepaalt als
verrichting en verschuldigdheid aan weerszijden van `geldig_van` liggen (`docs/BRONNEN-FISCALE-WIJZIGINGEN.md`
§B.3 en §G). De kolom is **verplicht**; de kern weigert een bestand zonder deze kolom en elke waarde buiten
deze vijf:

| Waarde | Betekenis | Model |
|---|---|---|
| `verschuldigdheid` | Normale regels: het tarief op het moment van verschuldigdheid (art. 13 Wet OB) | 6% → 9% per 2019-01-01 |
| `verrichting:alle_prestaties` | Het verrichtingsmoment wint, voor leveringen en diensten | Stb. 2012, 321, art. XIX |
| `verrichting:alleen_diensten` | Idem, alleen voor diensten | — |
| `verrichting_bij_vooruitontvangst:alle_prestaties` | Verrichtingsmoment wint alleen voor vóór `geldig_van` ontvangen vergoedingen | wetsvoorstel 37022, art. LXI |
| `verrichting_bij_vooruitontvangst:alleen_diensten` | Idem, alleen voor diensten | wetsvoorstel 37022, art. LXI |

Alle huidige rijen zijn de eerste versie van hun code (geen voorganger in de tabel) en staan op
`verschuldigdheid`; de waarde heeft pas effect wanneer er een volgende versie van dezelfde code bijkomt.

### Kolom `btw_aangifte` in `btw/btw-codes-2026.csv`

De rekenmethode van de code. In dit bestand is de kolom **verplicht**: elke rij heeft haar. De parser
accepteert een losse tabel zonder de kolom, maar controleert haar zodra zij er is. Zij accepteert deze
zes waarden: `betaald`, `aftrek`, `verlegd`, `import`, `n.v.t.` en `marge`. Een rij met `marge` hoort
bij een verkoopcode (`categorie = verkoop`) en wordt door de kern alleen geboekt via *Inkoop →
Margegoederen* (besluit RA-08, `docs/BESLUITEN-FISCAAL.md`); in de gewone boekingspaden weigert zij de code.
De andere waarden worden gecontroleerd en in de CSV bewaard; de berekening volgt uit tarief, rubriek en
categorie. Een rij waarin de kolom en de categorie elkaar tegenspreken, wordt geweigerd. De rekenmethode
staat per codeversie in de administratie (`btw_code_versie.aangiftesoort`) en wordt daaruit gelezen.

### Rekeningschema's: ZZP is het basis, MKB is de uitbreiding

`grootboekschema-zzp.csv` bevat het volledige basisschema. `grootboekschema-mkb-uitbreiding.csv`
voegt daar extra rekeningen aan toe en **hergebruikt geen nummers uit het basisschema**. Een
administratie laadt het basisschema en desgewenst de uitbreiding; het zijn dus geen twee losse,
botsende schema's. Dit wordt bij elke uitbreiding met een CI-controle afgedwongen:
rekeningnummers zijn uniek, binnen een bestand én over beide bestanden heen. Het vof-bestand
(`grootboekschema-vof.csv`) en het bestand voor stichting en vereniging
(`grootboekschema-stichting-vereniging.csv`, SV-1) vallen onder dezelfde regel: de test telt de
vier bestanden samen (314 unieke nummers: 186 + 101 + 13 + 14, met `3500` sinds R4-4).

### Kolommen van de rekeningschema's

De drie schemabestanden hebben dezelfde 11 kolommen (de MKB-uitbreiding heeft daarnaast de informatieve kolom
`categorie`, na `standaard_btw_verkoop`): `nummer`, `naam`, `type` (`actief`, `passief`,
`kosten`, `opbrengst`, `memo`), `rgs_code`, `standaard_btw_inkoop`, `standaard_btw_verkoop`,
`toelichting`, `status_btw_koppeling`, `btw_klasse`, `status_rgs` en `toelichting_rgs`. De kern leest
alleen de eerste vier; de rest is voor het voorstel bij het boeken (besluit RA-03, bouw in WP5) en voor
de review.

- **`rgs_code`** staat in RGS 3.8, op het meest passende niveau; bij twijfel een hoger niveau
  (bijvoorbeeld `WOmz` voor omzet die eigen productie of handelsgoederen kan zijn). Actief/passief
  heeft een `B…`-code, kosten/opbrengst een `W…`-code en een memorekening een interne `NL…`-code
  (geen RGS-code). `crates/boekhoud-core/tests/seed_data.rs` faalt als een gebruikte code niet in
  `rgs/rgs-taxonomie-structuur.csv` staat (dat bestand is letterlijk uit de bron gegenereerd).
- **`status_rgs`**: `geverifieerd` als de officiële omschrijving de rekening dekt; anders
  `te-valideren` met de reden in **`toelichting_rgs`** (verplicht). Telling 30-11-2026: 139
  geverifieerd, 175 te-valideren (314 rekeningen, met `7002`, de twee herwaarderingsrekeningen,
  `2102` en het aandeelhouderspaar `1241`/`2301`). Sinds SV-1 (20-11-2026) horen daar de 14
  rekeningen voor stichting en vereniging bij, alle `geverifieerd`.
- **`btw_klasse`** (RA-03/RA-04): `A` geen code (balans, memo, lonen, afschrijvingen, rente,
  verzekeringen, bankkosten, belastingen, boetes, niet-aftrekbare btw, opbrengsten zonder
  prestatie), `B` voorstel (`INKOOP-21` op kosten, de RA-04-code op opbrengst), `C` leeg en kiezen
  bij het boeken (huur, software, reizen, energie, inkoop goederen, PSP, contributies, de
  RA-04-lijst C4), `S` vaste code (`7102`, `7103`, `7002`). Structuurregel (datatest): een inkoopcode alleen
  op kosten, een verkoopcode alleen op opbrengst, nooit beide; `A` en `C` hebben geen code, `B` en
  `S` precies één. `4170` krijgt `LAAG-SPORT-09`, de standaard van instelling S07 (sportvrijstelling
  nee); bij de sportvrijstelling is het `VRIJ-SPORT`. De indeling per rekening is een voorstel
  (`status_btw_koppeling` blijft `te-valideren`); de code op de factuur wint.
- Bestaande administraties: migratie 088 (op de werktak 044) zet de RGS-code alleen om als de rekening
  nog precies het meegeleverde nummer, de soort en een eerdere meegeleverde code heeft (de seedcode
  van vóór 050, of de code die 050 of de seed van na 050 gaf, ook een lege), met een auditregel per
  rekening. De
  btw-kolommen worden niet in de administratie opgeslagen (nog geen migratie nodig).

### KVK-deponering (`sbr/kvk-*`)

Beide bestanden komen uit `tools/sbr/genereer_kvk_data.py` (MVP-taak 26, stappen B1 en B2 van
[`docs/onderzoek/MVP-61-XBRL-DEPONERING.md`](../docs/onderzoek/MVP-61-XBRL-DEPONERING.md) §9); niet met de hand
bewerken. Opnieuw genereren of controleren (alleen de standaardbibliotheek van Python):

```
python3 -I tools/sbr/genereer_kvk_data.py <bronmap> <cachemap> . [--download]
```

`<bronmap>` bevat de KVK-taxonomiepakketten NT20 en NT21, de twee mappingbestanden en `rgs-codes.xsd` van de
RGS-taxonomie NT20 (adressen in het script); het script weigert een bestand met een andere SHA-256 (uitgang 2).
De bestanden die de pakketten importeren maar niet bevatten (SBR-basistaxonomie, generieke NT-schema's, de
LEI-taxonomie) staan met SHA-256 in `tools/sbr/extern-sha256.txt`. Dezelfde bronnen geven byte voor byte
dezelfde bestanden.

- **Waarom het script stopt:** een RGS-regel die uitgerekend over `rgs-codes.xsd` niet precies de RGS-codes
  van de arcs geeft (alleen een hoofdletterverschil in een voorvoegsel wordt hersteld: `Beff*` wordt
  `BEff*` in `rgs_formule`, `rgs_regel` blijft letterlijk), een balansconcept van NT21 zonder NT20-regel,
  twee posten met dezelfde RGS-code, een onbekende presentatie-linkrole, of een veld met `;`, `"` of een
  regeleinde.
- **Tekens:** een `;` in een label staat als `%3B`, een `%` als `%25` (D5); de lezer zet ze terug. In het
  citaat staat `"` als `'` (in XML gelijkwaardig).
- **Balansrol:** `totaal` = het concept heeft in een balansrol van de presentatie een `totalLabel`; anders
  `post`. Een balansrekening valt op precies één post of het deponeringsbestand blokkeert (*Hulp nodig*).
  De kern test dat voor alle 115 balansrekeningen van de vier rekeningschema's (zzp, mkb, vof, salaris):
  7 rekeningen zonder RGS-code (zzp `0100`, salaris `2202`–`2209`) en in klein 21 kapitaal- en
  privérekeningen van eenmanszaak en vof (alleen onder Eigen vermogen) blokkeren expliciet (F2571).

### Waarom puntkomma als scheidingsteken

Omdat Excel in de Nederlandse taalinstelling `;` verwacht, zodat de gebruiker de bestanden zonder
importscherm kan openen. Daarom staat **geen puntkomma in vrije tekstvelden** — gebruik een komma
of een streepje. Deze regel wordt bij elke CSV-wijziging gecontroleerd.

## Voorgestane updatecyclus

| Bron | Frequentie | Verwerking |
|---|---|---|
| Btw-codetabel Belastingdienst | Jaarlijks + ad hoc (Prinsjesdag) | Diff tonen, gebruiker akkoord, `geldig_van` zetten |
| RGS-release | Per releasekalender | Brugstaat-diff per administratie |
| SBR-taxonomie | Per release | iXBRL-validatie herbieden |
| Peppol/BIS-standaarden | Per release | UBL-sjablonen bijwerken |
| Eigen seed-data | Door de gebruiker | Template-export/import per administratie |

## Koppelingen: geen seed voor externe reeksen of crediteuren

De reeksaanduiding van een externe factuur (prefix, numeriek deel en breedte) en de crediteur van
een betaalprovider of marktplaats zijn **geen seed-data**. De reeks wordt bij het boeken uit het
externe nummer afgeleid en per factuur bewaard; de crediteur is een instelling van de verbinding
(`crediteur`), die de gebruiker zelf invult. Er wordt geen naam, prefix of nummer in `data/`
verzonnen. Een waarschuwing over een gat of een andere prefix staat in de app, niet in een
CSV-bestand.
## `historie-2020-2025/` — fiscale waarden voor de jaren 2020 t/m 2025 (09-11-2026)

De software ondersteunt jaren terug tot 2020 vanwege de bewaartermijn van 7 jaar (art. 52 AWR). Deze map bevat de waarden voor die jaren die de repository niet had, opgezocht in officiële bronnen (Wet IB 2001, Wet Vpb 1969, Wet LB 1964, Wet DB 1965, Awr, Belastingdienst, rijksoverheid.nl, Staatscourant). De rekenkern leest de bestanden met de standaardkop in via `crates/boekhoud-core/src/historie.rs` (opzoeken per datum, mét status); **de bestaande berekeningen gebruiken ze nog niet**. Ze zijn verder naslag en invoer voor de expertreview (`docs/expertreview/`).

- **`ib-ondernemer.csv`** (rijen: 153): Zelfstandigenaftrek, startersaftrek, S&O, MKB-winstvrijstelling, urencriterium, gemengde kosten, privévervoermiddel, bijtelling auto, KIA
- **`vpb-rente-btw.csv`** (rijen: 165): Vpb-tarieven en gemengde kosten, dividendbelasting, wettelijke rente per halfjaar, KOR, suppletie, herzieningstermijnen, WIK
- **`loon.csv`** (rijen: 320): Premies, minimumloon, WKR, auto-bijtelling, DGA, anoniementarief, AWf-urennorm, transitievergoeding
- **`prive-box1-kortingen.csv`** (rijen: 198): Box 1 en heffingskortingen (algemeen, ouderen, arbeid, IACK)
- **`prive-box2-3-woning-aftrek.csv`** (rijen: 336): Box 2, box 3, eigen woning, persoonsgebonden aftrek, aangiftetermijnen
- **`toeslagen.csv`** (rijen: 283): Zorgtoeslag, huurtoeslag, kindgebonden budget, kinderopvangtoeslag en algemene toeslagbegrippen, 2020 t/m 2026
- **`loonheffing-2020-2022.csv`, `loonheffing-2023-2025.csv`** (rijen: 42, 55): Loonbelastingschijven (onder en boven AOW), anoniementarief en grenzen van de tabel bijzondere beloningen; de volledige tijdvaktabellen zijn niet overgenomen
- **`loonheffing-bronnen-2020-2022.csv`, `loonheffing-bronnen-2023-2025.csv`** (rijen: 53, 68): Bronnenregister van de officiële loonheffingstabellen en rekenvoorschriften: `jaar;soort;url;bestandsnaam;grootte_bytes;sha256;rijen;opmerking` (SHA-256 van de download van 09-11-2026; niet bereikbaar = foutmelding bij ophalen). Andere kolommen dan de overige bestanden; niet ingelezen door `historie.rs`
- **`overheidsrente.csv`** (rijen: 14): Wettelijke rente voor overheidshandelingen (art. 6:119b BW); veel halfjaren ONBEKEND

Kolommen: `onderwerp;parameter;waarde;eenheid;jaar;geldig_van;geldig_tot;bron;citaat;zekerheid;status;opmerking;controle` (`;`, UTF-8 met BOM, punt als decimaalteken). Eenheid `percentage` is een fractie, `procent` is al een percentage.

**Status (besluit HIST-8, `docs/BESLUITEN.md` §112a).** `bron-gecontroleerd` krijgt een rij na de onafhankelijke controle van `tools/expertdocumenten/verifieer.py` (citaat woord voor woord in de bron, bij een wet in elke toestand binnen de geldigheidsperiode; waarde naast een eenheid in het citaat; geen andere getallen in het citaat; geen gemelde afwijking). Die controle bewijst dat de waarde in de bron staat, niet dat zij bij de juiste parameter hoort; **`geverifieerd` vraagt daarnaast het schriftelijke oordeel van een expert** (nog geen enkele rij). `vervangen` markeert een rij die door een nieuwere met dezelfde periode is vervangen (HIST-11). Alle andere rijen zijn `te-valideren` (reden in `controle`) of `ONBEKEND`; `bestond_nog_niet` en `vervallen` zijn altijd `te-valideren`. Wat vóór deze controle `te-valideren` was, is niet stilzwijgend verheven.

`oordelen.csv` (ontstaat bij de eerste ronde) is het append-only logboek van het expertoordeel (`docs/EXPERTOORDEEL-PROCEDURE.md`); het heeft een andere kop dan de overige bestanden en wordt niet door `historie.rs` ingelezen.
