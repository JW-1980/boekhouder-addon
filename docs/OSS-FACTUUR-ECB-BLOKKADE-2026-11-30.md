# OSS-factuuraanmaak en ECB-koppeling — onderzoeksuitkomst en blokkades (30-11-2026)

**Status:** onderzoek afgerond, **geen productiecode gebouwd**. Beide gevraagde routes stuiten op een
datamodel dat de OSS-factuurregel niet kan dragen. Dit document legt het exacte probleem, het bewijs, de
kleinste veilige migratie en de gevolgen vast. Geen commit gemaakt.

**Opdracht:** bouw een echte OSS-factuuraanmaak (factuur + factuurregels + OSS-regels + precies één
OSS-post in één transactie) en de ECB-koppeling, zonder dubbele boeking en zonder verzonnen btw-code of
koers. Bronnen: `docs/OSS-KASSTELSEL-ICP-FO.md` §5, `docs/BESLUITEN-FISCAAL.md` OSS-B1/B2,
`crates/boekhoud-app/src/verkoop.rs`, `crates/boekhoud-app/src/oss.rs`, `crates/boekhoud-core/src/oss.rs`,
`crates/boekhoud-infra/src/oss.rs`, `migrations/sqlite/005_relaties_facturen.sql`, `migrations/sqlite/676_oss.sql`
en de bestaande koersen/ECB-code.

## 1. Conclusie

1. **De bestaande OSS-route boekt dubbel.** `Praktijk::boek_oss_factuur` maakt een **tweede** journaalpost
   (`1200` / `4190` / `2102`) bovenop de gewone factuurpost die `maak_factuur_definitief` al heeft geboekt.
   Een gemeten testcase met een gewone 21%-factuur van € 100,00 + € 21,00 en een OSS-regel van € 100,00 +
   € 19,00 gaf: **`1200` debet € 240,00** en **omzet credit € 200,00** (€ 100,00 op `4010` en € 100,00 op
   `4190`). Dat is dubbele debiteuren en dubbele omzet. Bewijs staat in §2.
2. **Er bestaat geen veilige bestaande route.** De gewone factuurregel eist een `btw_code` (`NOT NULL`) en
   een foreign key naar `btw_code_versie`; de gewone factuurpost zet die code op de omzetregel; de
   grootboekcontrole weigert juist een btw-code op `4190`. Een OSS-factuur met omzet op `4190` kan dus niet
   door de gewone factuurroute. Een Nederlandse btw-code gebruiken zou de factuur, de btw-aangifte en de
   ICP-onjuist maken; een 0%-ICP-code is fiscaal een andere prestatie (OSS staat er expliciet buiten).
   `factuurregel_buiten_btw` is geen uitweg: die tabel heeft geen btw-bedrag en de totalentrigger telt btw
   alleen uit `factuurregel`.
3. **Daarom is dit een datamodelblokkade, geen codeeropdracht.** De kleinste veilige vorm volgt het
   bestaande precedent van migratie 609: één OSS-factuurregeltabel met de gewone factuurvelden én de
   OSS-velden, en de factuurtotalen/regelnummers laten meetellen. §3 beschrijft die migratie; zij is
   **niet** gebouwd.
4. **De ECB-koppeling kan zinvol noch testbaar worden gebouwd zonder valutagegevens op de OSS-regel.**
   `oss_regel` heeft geen `valuta`, geen koers en geen bedrag in vreemde valuta; `oss_kwartaal` heeft alleen
   `ecb_peildatum`, geen koers. De bestaande `haal_ecb_koers` haalt wel een ECB-koers op, maar heeft geen
   valutacode uit de OSS-regel en geen injecteerbare bron voor een test zonder netwerk. §4 bevat het bewijs
   en de kleinste aanvulling.

## 2. Bewijs van de dubbele boeking

### 2.1 De twee routes naast elkaar

- **Gewone factuur.** `Praktijk::maak_factuur_definitief_intern` beoordeelt het concept, kent het volgende
  nummer toe en boekt de gewone factuurpost met
  `grootboek.boek(journaalpost(b, intern_nummer, &afnemer.partij.naam))`
  (`crates/boekhoud-app/src/verkoop.rs:3527-3529`). Die post is debet `1200` voor het factuurtotaal en
  credit de omzetrekening per regel plus credit de btw-rekening (standaard `2100`):
  `crates/boekhoud-core/src/factuur.rs:2021-2093`.
- **OSS-route.** `Praktijk::boek_oss_factuur` (`crates/boekhoud-app/src/oss.rs:425-478`) maakt met
  `kern_oss::journaalpost` een **aparte** post (`crates/boekhoud-core/src/oss.rs:694-799`) en bewaart die
  met `Opslag::bewaar_oss_factuur` (`crates/boekhoud-infra/src/oss.rs:295-337`). De functiedocumentatie zegt
  zelf: *“De factuur en de factuurregels waar de OSS-regels naar verwijzen, moeten al in de administratie
  staan”* (`crates/boekhoud-app/src/oss.rs:417-418`). De use-case maakt dus **geen** factuur en **geen**
  factuurregels; zij voegt een tweede post toe aan een factuur die al een post heeft.

### 2.2 Waarom de bestaande tests dit niet zagen

De OSS-tests maken eerst een gewone factuur met de helper `definitief`, die een `HOOG-21`-concept van
€ 100,00 definitief maakt (`crates/boekhoud-app/src/tests_verkoop.rs:186-207`), en roepen daarna
`boek_oss_factuur` aan (`crates/boekhoud-app/src/tests_oss.rs`, onder meer de test
`de_use_case_boekt_de_post_en_bewaart_de_regels_met_audit`). Die test controleert alleen de **nieuwe**
OSS-post en niet het saldo van `1200` of de omzet over beide posten.

Een tijdelijke meettest in dezelfde module (na de meting weer verwijderd; geen onderdeel van de
levering) gaf met een factuur van € 100,00 + 21% en een OSS-regel van € 100,00 + 19%:

```
post 1 "Factuur 1 Klant NL" regels=3
  1200 Debet 121.00
  4010 Credit 100.00
  2100 Credit 21.00
post 2 "OSS-factuur 1" regels=3
  1200 Debet 119.00
  4190 Credit 100.00
  2102 Credit 19.00
TOTAAL 1200 debet=240.00 4010 credit=100.00 2100 credit=21.00 4190 credit=100.00 2102 credit=19.00
```

Dat is precies de dubbele boeking: € 240,00 debiteuren en € 200,00 omzet voor één verkoop van € 100,00.

### 2.3 Waarom de gewone factuurroute niet kan worden hergebruikt

1. **`factuurregel.btw_code` is verplicht.** `migrations/sqlite/005_relaties_facturen.sql:235-264` legt
   `btw_code TEXT NOT NULL` vast, met een foreign key naar `btw_code_versie (administratie_id, code,
   geldig_van)`. Een OSS-regel heeft geen Nederlandse btw-code; de tabel kan dus geen OSS-regel opslaan.
2. **De gewone post zet de btw-code op de omzetregel.** `factuur::journaalpost` geeft de omzetregel
   `RegelBtw::Grondslag(versie(r))` (`crates/boekhoud-core/src/factuur.rs:2045-2059`). De grootboekcontrole
   weigert een btw-code op `4190` met `BoekFout::OssRekeningMetBtwCode`
   (`crates/boekhoud-core/src/grootboek.rs:288-291` en `:794-808`). Een gewone factuur met omzet op `4190`
   wordt dus door de rekenkern geweigerd. Dat is ook zo bedoeld: `4190` blijft zonder Nederlandse btw-code
   (RA-01; `docs/OSS-KASSTELSEL-ICP-FO.md` §5.3).
3. **Er is geen OSS-btw-code in de bron.** `data/grootboekschema/grootboekschema-mkb-uitbreiding.csv:40`
   zegt bij `4190` letterlijk: *“BTW-code voor OSS ontbreekt nog in btw-codes-2026.csv”*. De bestaande
   `NUL-ICP-GOED` en `NUL-ICP-DIENST` zijn 0%-ICP-codes; `NUL-ICP-DIENST` sluit OSS juist uit
   (`data/btw/btw-codes-2026.csv`, toelichting bij `NUL-ICP-DIENST`). Een Nederlandse 21%-code op een
   OSS-regel zou de factuur en de btw-aangifte onjuist maken. Een nieuwe code verzinnen is verboden (G4).
4. **`factuurregel_buiten_btw` draagt geen btw.** Die zijtabel bestaat juist omdat SQLite
   `factuurregel.btw_code NOT NULL` niet kan versoepelen (`migrations/sqlite/609_buiten_de_btw_regels.sql:3-9`).
   Zij heeft geen `btw_e4` en de totalentrigger telt btw alleen uit `factuurregel`
   (`609_buiten_de_btw_regels.sql:189-208`). Een OSS-factuur met buitenlandse btw kan daar dus niet in.
5. **Een zelfgemaakte post als `factuur.boeking` lost het niet op.** De factuurregels moeten nog steeds
   bestaan en hun netto/btw moeten aansluiten op de factuurtotalen (`factuurregel_totalen`,
   `005_relaties_facturen.sql:289-304`). Zonder OSS-regeltabel ontbreken de btw-regels; met een gewone
   `factuurregel` is er een btw-code nodig en weigert de kern de `4190`-regel. De post en de factuur
   zouden uit elkaar lopen (debiteuren € 119,00 tegenover factuurtotaal € 100,00).

## 3. Kleinste veilige migratie voor de OSS-factuur

**Uitgangspunt:** laat `factuurregel.btw_code NOT NULL` ongemoeid. Dat is bestaande, bewezen
onwijzigbaarheid en zij houdt gewone facturen en de btw-aangifte intact. Volg het precedent van migratie
609: een aparte regeltabel voor regels die `factuurregel` niet kan dragen.

### 3.1 Vorm

Breid `oss_regel` in een **nieuwe** migratie (SQLite én MySQL) uit tot de OSS-factuurregeltabel. Eén tabel
voorkomt een derde kopie van dezelfde fiscale gegevens. De tabel krijgt naast de bestaande OSS-kolommen
(`land`, `regio`, `tariefsoort`, `tarief_e4`, `tarief_bron`, `grondslag_e4`, `btw_e4`, `kwartaal`) de
gewone factuurregelvelden:

- `omschrijving`, `aantal_e4`, `eenheid`, `prijs_e4`, `omzetrekening`, `soort`
  (`levering`/`dienst`), en — voor de versleutelingspariteit met 609/416 — `rij_uuid` plus een
  `oss_regel_gevoelig`-zijtabel voor de vrije tekst.
- De primary key blijft `(administratie_id, factuur_nummer, regelnummer)`.
- De foreign key gaat van `factuurregel (administratie_id, nummer, regelnummer)` naar
  `factuur (administratie_id, nummer)`. Dat is nodig: de OSS-regel is zelf de factuurregel en kan niet
  pas bestaan nadat een gewone `factuurregel` bestaat.
- `grondslag_e4` blijft het nettobedrag; `btw_e4` het buitenlandse btw-bedrag. Beide in euro, zoals de
  boekhouding (I1).

Omdat SQLite een kolom met `NOT NULL` niet kan toevoegen zonder constante standaardwaarde en de foreign key
niet kan wijzigen, is dit een **tabelrebuild** in de nieuwe migratie: nieuwe tabel, bestaande rijen
overnemen (zie §3.3), oude tabel laten vallen, nieuwe naam, indexen en triggers opnieuw aanmaken. De
bestaande migraties 005, 609 en 676 blijven ongewijzigd (`docs/ONTWIKKELING.md` §7).

### 3.2 Triggers en totalen

De bestaande triggers van 005 en 609 tellen alleen `factuurregel` en `factuurregel_buiten_btw`. Zij moeten
worden vervangen door varianten die **drie** regeltabellen kennen:

- `factuurregel_invoegen` en een nieuwe `oss_regel_invoegen`: het regelnummer is de som van de regels in
  `factuurregel`, `factuurregel_buiten_btw` en `oss_regel`, plus één, en mag niet boven
  `factuur.aantal_regels` komen.
- `factuurregel_totalen` en `oss_regel_totalen`: `sum(netto)` over alle drie de tabellen is
  `factuur.totaal_netto_e4`; `sum(btw)` over `factuurregel` plus `oss_regel` is `factuur.totaal_btw_e4`
  (regels buiten de btw hebben geen btw). De bestaande afrondingsuitzondering van KV-B4 blijft gelden.
- `oss_regel` wordt na het definitief maken **onwijzigbaar**: geen `UPDATE`, geen `DELETE`, archiefcontrole
  zoals de andere factuurregels. De huidige `oss_regel` staat een update in een open kwartaal toe
  (`676_oss.sql:64-70`); dat is voor een factuurregel onjuist en moet vervallen. De bestaande
  upsert `Opslag::bewaar_oss_regel` (`crates/boekhoud-infra/src/oss.rs:280-293`) kan dan niet blijven.
- De OSS-kwartaaltriggers (`oss_regel_kwartaal_open_invoegen` en `-wijzigen`) blijven gelden: een
  ingediend kwartaal is alleen lezen.

### 3.3 Route en gevolgen

Een nieuwe app-use-case (werktitel `maak_oss_factuur_definitief`) kan daarna de bestaande route volgen:

1. rechten: `controleer_en_log` op *Verkoop — Facturen* en *Boekhouding — Boeken*, precies zoals
   `maak_factuur_definitief_intern` (`crates/boekhoud-app/src/verkoop.rs:3455-3473`);
2. nummer: dezelfde `volgend_factuurnummer`/`DefinitiefNummer`-route als de gewone factuur
   (`verkoop.rs:3523` en `:3644-3654`);
3. één transactie: de OSS-post uit `kern_oss::journaalpost` boeken en in dezelfde transactie de `factuur`,
   de `oss_regel`-regels, de auditregels en de outbox vastleggen. Dat is dezelfde vorm als
   `Opslag::bewaar_oss_factuur`, maar dan met de factuur erbij in plaats van erna.

**Gevolgen en aandachtspunten (waarom dit niet even tussendoor kan):**

- **Alle lezers van factuurregels.** Factuurweergave, samenvatting, UBL/e-factuur, PDF, PDF-rapportage,
  export, syncpayload en cloud-API lezen nu `factuurregel` (en soms `factuurregel_buiten_btw`). Zij moeten
  de OSS-regels meetellen of expliciet overslaan; anders verdwijnt de OSS-regel uit het scherm of uit de
  export, of verschijnt zij dubbel.
- **Btw-aangifte en ICP.** OSS is geen Nederlandse btw en geen ICP. De btw-aangifte en de opgaaf ICP
  mogen `oss_regel` niet als 1a/1b/3b tellen. Dat moet met een test worden vastgelegd.
- **Sync, cloud en tenant.** `oss_regel` staat al in de allowlists
  (`crates/boekhoud-infra/src/cloud_export.rs`, `mysql.rs`, `toegang.rs`), maar de nieuwe kolommen moeten in
  de payload, de cloud-API en de tenanttest. De cloud-API rekent niet (SA-REKEN-1); zij neemt de bedragen
  over.
- **Creditnota's.** Een OSS-creditnota is een aparte route. De gewone `factuur`-credit heeft
  `aantal_regels = 0` (`005_relaties_facturen.sql:174-178`) en gebruikt `creditnota`/`creditnotaregel`.
  De voorgestelde `oss_regel`-route dekt alleen een gewone OSS-factuur. Een OSS-creditnota vraagt een eigen
  ontwerp en besluit; dat is buiten deze migratie.
- **Bestaande rijen.** `oss_regel` is nieuw (676). Zijn er al rijen, dan horen die bij een gewone
  `factuurregel` en niet bij een OSS-factuurregel. De migratie moet zo'n rij **luid weigeren** of naar een
  legacy-tabel verplaatsen; stil omzetten zou een verkeerde factuurregel maken.
- **Rechten en nummering.** De route hergebruikt de bestaande rechten en nummering; er komt geen tweede
  teller en geen tweede factuurnummerreeks.

## 4. ECB-koppeling: wat ontbreekt

### 4.1 Bewijs dat `oss_regel` geen valuta of koers heeft

- `migrations/sqlite/676_oss.sql:11-25` definieert `oss_regel` met `land`, `regio`, `tariefsoort`,
  `tarief_e4`, `tarief_bron`, `grondslag_e4`, `btw_e4` en `kwartaal`. Er is **geen** `valuta`, **geen**
  `koers_e8`, **geen** `koersdatum` en **geen** bedrag in vreemde valuta. De MySQL-tegenhanger
  (`migrations/mysql/676_oss.sql:4-30`) is gelijk.
- `oss_kwartaal` (`676_oss.sql:29-39`) heeft alleen `ecb_peildatum`. Er is **geen** koerskolom, geen
  valutakolom en geen verwijzing naar `valuta_koers`. De infrastructuur leest en schrijft alleen die datum
  (`crates/boekhoud-infra/src/oss.rs:31-44` en `:383-411`).
- `crates/boekhoud-core/src/oss.rs:448-476` heeft wel `grondslag_in_euro(bedrag, valuta, koers)`, maar de
  aanroeper moet valuta en koers aanleveren; de functie bewaart niets. `OssRegel`
  (`crates/boekhoud-core/src/oss.rs:478-501`) heeft geen valutaveld.
- De algemene valutaregisters bestaan wel: `valuta_koers` (`migrations/sqlite/300_valuta.sql:19-29`) en
  `valuta_document` (`:43-55`). `valuta_document` hoort bij **één factuur** (`soort`, `nummer`) en bevat
  één totaalbedrag in valuta en één koers op de factuurdatum; het is geen bedrag per OSS-regel en geen
  kwartaal-eindkoers.
- `docs/OSS-KASSTELSEL-ICP-FO.md` §5.4 eist juist de **ECB-koers van de laatste dag van het kwartaal**,
  per kwartaal vastgelegd. Zonder valutabedrag per OSS-regel en zonder kwartaal-eindkoers per valuta is
  die omrekening niet te maken. Een factuur-brede koers of een pro-rata-verdeling over regels zou een
  verzonnen toerekeningsregel zijn (G4).
- OSS-B1 en OSS-B2 (`docs/BESLUITEN-FISCAAL.md`) beslissen de rekening (`2102`) en de drempel; zij zeggen
  niets over valuta of koers en geven dus geen grondslag voor een valutaveld. De enige eis over vreemde
  valuta staat in FO §5.4.

### 4.2 Waarom de bestaande `haal_ecb_koers` niet zonder meer kan worden ingezet

`Praktijk::haal_ecb_koers` (`crates/boekhoud-app/src/valuta.rs:1921-2003`) doet precies wat de naam zegt:
zij vraagt een valutacode, roept `Koersclient::wisselkoers` aan en bewaart de uitkomst in `valuta_koers`.
Zij is bruikbaar als bouwsteen, maar:

- zij heeft een **valutacode** nodig die `oss_regel` niet levert;
- zij bewaart de koers in het algemene `valuta_koers`-register, niet in `oss_kwartaal`/`oss_regel`;
- zij maakt zelf een `Koersclient::nieuw()` aan (`valuta.rs:1953-1961`); er is geen injecteerbare bron.
  De bestaande tests zijn daarom live en `#[ignore]` (`crates/boekhoud-app/src/tests_valuta.rs:1184`,
  `:1252-1255`). Een test zonder netwerk kan pas nadat het ophalen en het vastleggen zijn gesplitst of de
  client achter een trait/closure zit.

### 4.3 Kleinste veilige aanvulling

1. **Op de OSS-regel:** `valuta` (drie letters, `EUR` of een vreemde valuta) en
   `grondslag_valuta_e4` (het oorspronkelijke bedrag in die valuta). `grondslag_e4` blijft het eurobedrag
   dat is geboekt. Zonder het oorspronkelijke valutabedrag is een kwartaal-eindkoers niet toe te passen.
2. **Per kwartaal en per valuta:** een nieuwe tabel `oss_kwartaal_koers` met
   `(administratie_id, kwartaal, valuta)`, `peildatum`, `koers_e8`, `koersbron` (`ecb`/`handmatig`) en
   `vastgelegd_utc`, met een foreign key naar `oss_kwartaal`. `oss_kwartaal.ecb_peildatum` blijft de
   gemeenschappelijke peildatum; de koers staat per valuta. Zo kan één kwartaal meerdere valuta's hebben.
3. **Ophalen en vastleggen splitsen:** een pure stap `leg_oss_kwartaal_koers_vast(kwartaal, valuta,
   Koersantwoord)` die een al opgehaald antwoord valideert en vastlegt, en een dunne stap die
   `haal_ecb_koers`/`Koersclient` aanroept. De test gebruikt een vaste `Koersantwoord`-fixture (geen
   netwerk, geen verzonnen productiekoers); de productiecode gebruikt de echte ECB-bron.
4. **Overzicht:** per OSS-regel `grondslag_valuta / koers` (HALF_UP per regel, I2) en daarna sommeren;
   zonder koers geen overzicht maar de bestaande melding *Koers ontbreekt*
   (`crates/boekhoud-core/src/oss.rs:201-209`). Het eurobedrag in `oss_regel` blijft de controle tegen de
   geboekte post.

**Gevolg:** ook dit is een datamodelwijziging (nieuwe kolommen op `oss_regel`, nieuwe tabel
`oss_kwartaal_koers`) plus een kleine refactor van de koersaanroep. Zonder die wijziging is de
ECB-koppeling niet zinvol en niet testbaar; met een verzonnen koers of een factuur-brede benadering zou zij
fiscaal onjuist zijn.

## 5. Uitgevoerde controles in deze sessie

| Commando | Uitkomst |
|---|---|
| tijdelijke meettest `tijdelijk_bewijs_dubbele_boeking` (na de meting verwijderd) | **geslaagd**; uitvoer in §2.2: `1200` debet € 240,00, omzet credit € 200,00 |
| `cargo test -p boekhoud-app tests_oss` | **14 geslaagd, 0 mislukt** (inclusief de bestaande OSS-tests en de door een andere sessie toegevoegde CSVs) |
| `cargo test -p boekhoud-infra tests_oss` | **4 geslaagd, 0 mislukt** |
| `cargo test -p boekhoud-core oss` | **55 geslaagd, 0 mislukt** (lib-tests die op `oss` filteren; integratietests 0 uitgevoerd door de filter) |
| `cargo fmt --all -- --check` | **rood**, maar uitsluitend in `crates/boekhoud-app/src/tests_controle_fiscaal.rs:580`, een bestand van een andere sessie; niet door deze opdracht gewijzigd |

Geen productiecode, migratie of test van deze opdracht is achtergebleven. De worktree bevat daarnaast
gewijzigde bestanden van andere sessies (onder meer OSS-export en desktop/web); die zijn niet van deze
opdracht en niet aangeraakt.

## 6. Aanbeveling aan de regisseur

1. **OSS-factuur:** laat de migratie en de route door de regisseur/architect beslissen. De kleinste veilige
   vorm is §3 (bestaande `oss_regel` uitbreiden tot factuurregeltabel, `factuurregel.btw_code` blijft
   `NOT NULL`, totalen/regelnummers over drie tabellen, OSS-creditnota apart). Bouw daarna één
   transactieroute die de bestaande nummering en rechten hergebruikt; geen tweede boeking.
2. **ECB:** besluit eerst of een OSS-factuur in vreemde valuta mag en waar het oorspronkelijke valutabedrag
   per regel staat. Zonder dat besluit geen ECB-koppeling bouwen. De aanbeveling is §4.3: `valuta` +
   `grondslag_valuta_e4` op de OSS-regel en `oss_kwartaal_koers` per kwartaal/valuta, met een gesplitste,
   testbare koersstap.
3. **Geen fiscale waarde verzinnen.** Er is geen OSS-btw-code en geen kwartaal-eindkoers in de bron; die
   zijn niet aangemaakt. `2102`/`4190` en de OSS-tarieven komen uit de bestaande besluiten en data.
