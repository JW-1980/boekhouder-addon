# Technisch ontwerp — talen, tests en tools

Onderdeel van het functioneel ontwerp. Dit document legt vast **welke programmeertalen,
frameworks, test- en toolingkeuzes** worden gebruikt, waarom, en welke alternatieven zijn
verworpen. Het is het bouwdocument naast [`FUNCTIONEEL-DESIGN.md`](FUNCTIONEEL-DESIGN.md).

**Status:** keuzes voorgesteld en onderbouwd · een significante keuze wordt een besluit van de operator in [`docs/BESLUITEN.md`](docs/BESLUITEN.md) en staat daarna in `CLAUDE.md` §0.4 en in dit document (de ADR's zijn vervallen sinds 18-10-2026, besluit F169)
**Datum:** 15 oktober 2026

**Termen:** Werkomgeving (in de code: praktijk/tenant; `praktijk_id`, `Praktijk` en migratie 180 behouden hun naam) en Hub (in de code: chat, voorheen Gemeenschap; `server/chat` behoudt zijn naam) zijn de zichtbare productnamen (besluit operator 08-11-2026).

---

## 1. Keuzes in één oogopslag

| Laag | Keuze | Versie | Waarom |
|---|---|---|---|
| **Applicatiekern (boekhoudregels)** | **Rust** | 1.8x (MSRV) | Eén deterministische implementatie, gedeeld door web én desktop; snel; geen GC; betrouwbaar geheugenbeheer |
| **Webclient + gedeelde UI** | **TypeScript** | 5.9 | Groot ecosysteem, type safety, één UI-taal voor beide clients |
| **Webframework** | **React 19** + **Vite 7** | | Componentmodel, enorme bibliotheek, snelle builds, SSR/SPA naar keuze |
| **Desktop-shell (win32)** | **Tauri 2** | | Systeem-WebView (Edge WebView2), ~100× kleinere installer dan Electron, Rust-kern direct bruikbaar, minder RAM |
| **Windows-native hulptools** | **.NET 8 (C#)** | | Alleen waar Windows-APIs het beste in .NET zijn: WIA/TWAIN-scanners, COM-kassa, DPI, printdrivers |
| **Database (lokaal)** | **SQLite** | 3.4x | Bestand-gebaseerd, transactioneel, geen server, ACID — ideaal local-first |
| **Database (cloud)** | **MySQL 8.4 LTS of MariaDB 11.8 LTS** (InnoDB; de hosting draait MariaDB 11.8, `11.8.9-MariaDB-cll-lve`, besluit MARIADB-9 van 18-11-2026, dat op dit punt MARIADB-1 (10.11) vervangt; de migratiebestanden blijven ongewijzigd en de runner vertaalt, MARIADB-2 en SEC-CLOUD-9; MariaDB 10.11 is hooguit een extra testdoel) | 8.4 / 11.8 | Beste beschikbaarheid op (vrijwel elke) beheerde hosting; `DECIMAL` met identieke geld-semantiek; lagere operationele drempel. Verschil om te onthouden: een `JSON`-kolom is op MariaDB tekst zoals geschreven, op MySQL genormaliseerd |
| **Data-validatie** | **SQLx + migraties** (dialect-per-bestand) | | Rust-native; ondersteunt zowel SQLite als MySQL |
| **Bedragen** | **`rust_decimal`** / MySQL `DECIMAL(18,4)` | | **Nooit** floating point voor geld |
| **API** | REST + OpenAPI 3.1 | | Pariteit Exact/Twinfield/Jorrt; goed documenteerbaar |
| **AI-runtime lokaal** | **llama.cpp via de in-process crate `boekhoud-llama`** (`llama-cpp-2` 0.1.161, bron meegeleverd), achter de desktopfeature `lokaal`; een bestaande Ollama wordt na een expliciete keuze als eerste kandidaat en alleen-lezen gekoppeld, LM Studio alleen gekoppeld; nooit geïnstalleerd of beheerd. **Stand 24-11-2026:** de feature staat nog niet in `tauri.conf.json`; de standaardbuild gebruikt de bestaande Ollama-route tot de GGUF-keuze in de client is aangesloten | | Gemma 1B–31B, volledig offline, geen framework-lock-in |
| **AI-orchestratie** | Rust-kern + eigen promptlaag | | Promptbibliotheek, JSON-schema-uitvoer, evals |
| **Vector-/zoekindex** | SQLite FTS5 (lokaal) + MySQL FULLTEXT (cloud) | | Full-text zoeken zonder extra dienst |
| **CI/CD** | **GitHub Actions** | | Multi-platform matrix, ondertekende artefacten |
| **Monorepo** | pnpm workspaces + Cargo workspace + Turborepo | | Eén commit, gedeelde types, parallelle taken |

---

## 2. Programmeertalen & runtime per laag

### 2.1 Rust — `crates/boekhoud-core`

De **enige** plek waar boekhoudregels worden geïmplementeerd.

| Module | Inhoud |
|---|---|
| `domain::ledger` | Boekingen, regels, dubbelzijdigheid, perioden, locken |
| `domain::vat` | BTW-tarieven, codes, aangifte-rubrieken, ICP, OSS, KOR, verrekening |
| `domain::accounts` | Rekeningschema, RGS-brugstaat |
| `domain::assets` | Afschrijvingen (lineair/degressief/eenmalig/naar productie), afstoten, btw-herziening, KIA-indicatie — gebouwd als `vaste_activa` en `kia` (§2.1.1); fiscale restwaarde `ONTWERP` |
| `domain::stock` | FIFO/gemiddelde-kostprijs-waardering |
| `domain::reports` | Balans, V&W, kasstroom, ouderdomsanalyses, budget-vs-werkelijk |
| `domain::yearend` | Jaarrekeningopbouw, regime-detectie, SBR/XBRL-generatie |
| `domain::rules` | Verwerkingsregels, omslagboekingen |
| `fiscal` | BTW-aangifteopbouw, 21-puntencontrole, belastingaangiften |
| `ai` | Prompt-uitvoering, JSON-schema-validatie, confidence-scoring |

**Kernregels voor dit crate:**
- Geen `f32`/`f64` voor geld — overal `Decimal` (`rust_decimal`).
- Afronden volgens **HALF_UP per regel**, daarna sommatie (geen afronding op totalen).
- Alle fiscaletermijnen hebben een **geldigheidsdatum**; een tariefwijziging herschrijft nooit historie.
- Geen netwerk-I/O. Deze crate is pure, deterministisch en volledig offline uitvoerbaar.
- Alle functies die een **getal** teruggeven krijgen een unittest met een **gouden verwachtingswaarde**.

### 2.1.0 Vof in de kern (`vof`) — gebouwd 20-10-2026 (MVP-taak 6)

Zuivere functies zonder opslag (`crates/boekhoud-core/src/vof.rs`): `controleer_vennoot` en `controleer_vennootwijziging`
(V-V*, V-K*), `beoordeel_sleutel`/`controleer_sleutel` (V-S*, waarschuwingen met bron), `verdeel` (HALF_UP per regel,
restregel hoogste percentage dan laagste vennoot-id; som exact), `bereken_resultaatverdeling` (voorafverdeling, dan winst-
of verliessleutel), `stel_resultaatverdeling_voor`, `stel_correctie_resultaatverdeling_voor`, `stel_prive_overboeking_voor`,
`stel_correctie_prive_voor`, `kapitaalverloop` (toerekening van afsluit- en jaarboekingen aan hun boekjaar) en
`controleer_opgeslagen` (herberekening bij het laden; nooit stil). Opslag: migratie 036 en `boekhoud-infra::vof`
(jaarboeking, grootboek, sleutelwissel en auditregels in één transactie). Rechten: `Module::BoekhoudingVennoten`.
Ontwerp en afwijkingen: `docs/VOF-FUNCTIONEEL-ONTWERP.md`.

### 2.1.1 Vaste activa in de kern (`vaste_activa`, `kia`) — API voor opslag, app en UI

Gebouwd 17-10-2026 (sprint 24); functioneel: `FUNCTIONEEL-DESIGN.md` §5.8.1. Pure functies, geen I/O, geen
opslag: de volgende laag (migratie, `boekhoud-app`, Tauri, UI) bewaart de invoer en roept deze functies aan.
Alle bedragen `Decimal`, HALF_UP per regel; fouten zijn Nederlandse meldingen (`ActivaFout`, `KiaFout`), altijd
alle gevonden fouten tegelijk (`Vec`).

**Invoer die de opslag moet bewaren** (`vaste_activa::Activum`): `id` (beheernummer), `omschrijving`, `groep`,
`aanschafdatum`, `ingebruikname`, `aanschaf_excl_btw`, `btw_aanschaf`, `niet_aftrekbaar_percentage` (0–100),
`restwaarde`, `methode` (`Lineair { looptijd_maanden }` · `Degressief { percentage }` · `Eenmalig` ·
`NaarProductie { verwachte_productie }`), `start` (`VolleMaand` standaard · `NaarRatoPerDag` · `MaandNaAanschaf`),
`rekeningen` (`activa`, `cumulatief`, `kosten`, `winst`, `verlies`), `herziening` (`Roerend` · `Onroerend` ·
`Onbekend`), `kia_uitgesloten`, `afgestoten_op`. Daarnaast per activum: **`geboekt_tot: Option<Periode>`** (laatste
maand waarover afschrijving is geboekt, inclusief inhaal bij afstoten) en bij naar productie de **productie per
maand** (`Productie { periode, hoeveelheid }`). Geld in MySQL als `DECIMAL(18,4)` (ADR-0002), percentages en
productie als `DECIMAL` met voldoende schaal.

| Functie | Doet | Let op |
|---|---|---|
| `Activum::valideer()` · `grondslag()` · `afschrijfbaar()` | Invoercontrole; grondslag = excl. btw + HALF_UP(btw × niet-aftrekbaar %) | `grondslag()` controleert niets: eerst `valideer` |
| `controleer_rekeningen(&Activum, &Rekeningschema)` | activa = actief, cumulatief = balans, kosten = kosten, winst/verlies = resultaat | Bij opslaan en bij wijzigen van een rekening aanroepen |
| `activagroepen_uit_csv(&str)` | Leest `data/grootboekschema/activagroepen.csv` (standaardrekeningen en herzieningssoort per groep) | Alle rijen `te-valideren`; de gebruiker mag elke rekening wijzigen (VB5) |
| `schema(&Activum, tot: Periode, &[Productie]) -> Vec<AfschrijvingsRegel>` | Maandschema (periode, bedrag, cumulatief, boekwaarde) tot en met `tot`; stopt bij `afgestoten_op` | Het schema tot een maand is altijd een prefix van het volledige schema (property-test) |
| `boekwaarde(&Activum, op: Periode, &[Productie])` | Boekwaarde na de afschrijving over `op`; nul na afstoten | |
| `afschrijvingsvoorstel(&[Voorstelinvoer], periode) -> Option<Afschrijvingsvoorstel>` | Eén `NieuweBoeking` op de laatste dag van `periode`: per activum debet kosten, credit cumulatief, inclusief inhaal van maanden na `geboekt_tot` | Boekt niets. De app laat bevestigen, roept `Grootboek::valideer`/`boek` aan (gesloten periode wordt daar geweigerd) en zet daarna `geboekt_tot = periode` per activum in `per_activum` |
| `afstoten(&Activum, &Afstootinvoer, &BtwCodeTabel, &Herzieningstermijnen) -> Afstootvoorstel` | `inhaalboeking` (optioneel) + `afboeking` (beide op de afstootdatum), `cumulatief`, `boekwaarde`, `btw`, `resultaat`, `herziening` | Btw via `memoriaal::stel_samen` (codecontrole, één tariefversie, `RegelBtw::Grondslag/Btw`). Na boeken: `afgestoten_op = datum` en `geboekt_tot = Periode::van(datum)`. Een tweede keer afstoten wordt geweigerd |
| `herziening_bij_levering(&Activum, datum, Levering, &Herzieningstermijnen) -> Herziening` | `Voorstel { bedrag (+ extra aftrek / − terug), rubriek (5b of rubriek 1, subrubriek ONBEKEND), resterende_jaren, noemer, aandachtspunten }`, `NietVanToepassing` of `Onbekend` | **Wordt niet geboekt**; de rekeningen voor een herzieningsboeking zijn `ONBEKEND`. Toon de aandachtspunten |
| `Herzieningstermijnen::uit_csv` | Leest `data/belasting/btw-herzieningstermijnen.csv` | |
| `kia::KiaTabel::uit_csv` · `aftrek(jaar, bedrag)` | Leest `data/belasting/kia-tabel.csv`; KIA bij een totaalbedrag | Jaar zonder tabel → `KiaFout::JaarOnbekend` (nu alleen 2025 en 2026) |
| `kia::kia_indicatie(&[KiaInvestering], jaar, &KiaTabel)` · `KiaInvestering::van_activum` | Indicatie per kalenderjaar met meegetelde en niet meegetelde investeringen en aandachtspunten | Indicatie voor de aangifte, geen boeking |
| `kia::desinvestering_indicatie(&[Vervreemding], jaar, &KiaTabel)` | Bijtelling per vervreemding (`Bedrag`, `BuitenTermijn`, `Onbekend`); totaal `None` als iets onbekend is | Het toegepaste percentage moet de gebruiker aanleveren; `KiaIndicatie::percentage` geeft het alleen bij de 28%-schijf |

**Rechten:** module `toegang::Module::BoekhoudingVasteActiva` (*Boekhouding — Vaste activa*, gelijk aan *Boekhouding —
Boeken*). Lezen voor schema/boekwaarde/voorstel, schrijven voor registreren, wijzigen en het boeken van een voorstel
(net als boeken: ook *Boekhouding — Boeken* S). Voorstel voor de applicatielaag, niet vastgesteld: verwijderen (V) alleen van een activum zonder boekingen, omdat geboekte posten onveranderlijk zijn (I4).

**Bewust aan de volgende laag:** de afboekingspost zet een debetregel zonder btw-code op de winstrekening (de
boekwaarde tegen de verkoopprijs); de btw-controle R05 *Omzet zonder btw-code* toont die post daarom als signaal
(F92). De aanschaf zelf wordt niet door deze module geboekt: dat is een inkoopfactuur of memoriaalpost op de
activarekening tegen de grondslag.

### 2.2 TypeScript — `apps/web`, `packages/ui`

- React 19 + Vite 7; Tailwind CSS 4 voor styling; Radix/shadcn voor accessible primitives.
- Gedeelde componentenbibliotheek in `packages/ui` — **dé** bron voor web én desktop, zodat beide
  clients er identiek uitzien (zie `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md`).
- i18n-ronder (voorlopig alleen `nl-NL`, maar architectonisch meertalig).
- Alle bedragen worden als **string in NL-notatie** doorgegeven en pas in de kern tot `Decimal` omgezet.

### 2.3 Rust ↔ Web: WebAssembly

**Status (03-11-2026): stap 1 gebouwd, niet aangesloten op een scherm.** Besluit WASM-1
(`docs/BESLUITEN.md` §74): `boekhoud-core` draait in de browser als WebAssembly, **alleen voor
voorbeelden** (een bedrag afronden tijdens het typen, een regelbedrag, de btw over een netto
bedrag). De server (cloudmodus, `crates/boekhoud-cloud-api`, INT-M2) of de desktop rekent bij het
opslaan altijd zelf na en **die uitkomst telt** (I5, advies SA-6). De browser bewaart geen eigen
boekhouding: geen IndexedDB, OPFS of localStorage als bron van waarheid.

**Correctie 04-11-2026 (GELIJK-1, GELIJK-2, `docs/BESLUITEN.md` §80):** SA-BROWSER-1 is vervangen. De browser
schrijft ook met bedragen, als client zoals de desktop: hij bouwt de wijziging met de rekenkern als WebAssembly en
ondertekent haar met een eigen apparaatsleutel; de desktops rekenen na en de server rekent niet. Daarvoor moet het deel
van `boekhoud-app` dat boekingen en facturen opbouwt, los van SQLite/sqlx naar WebAssembly compileren (`ONTWERP`).

**Sinds 04-11-2026** (`docs/BESLUITEN.md` §75a, SA-REKEN-1, SA-REKEN-2, SA-BROWSER-1) rekent de server op de
accountroute niet meer: de cloud-API wordt PHP op de webhosting, de rekenkern blijft uitsluitend Rust, en de
browser berekent de overzichten (balans, W&V, btw) zelf met de kern als WASM; de browser boekt geen bedragen.
De zin hierboven "de server (cloudmodus, `crates/boekhoud-cloud-api`, INT-M2) rekent bij het opslaan na" geldt
daarmee alleen tot die route is gebouwd; de verdere WASM-build is een **bouwtaak** (fase W van
`docs/SYNC-ACCOUNT-ONTWERP.md` §16). Stap 1 hieronder (alleen voorbeelden) blijft geldig.

**Sinds 25-11-2026** (`docs/BESLUITEN.md`, ES-B1 t/m ES-B9) kan dezelfde cloud-API met de webclient ook op de
hosting van de gebruiker staan (de *eigen server*), met een account bij die server zelf en met
end-to-end-versleuteling als harde voorwaarde. Status `ONTWERP`: `docs/EIGEN-SERVER-FO.md`. Technisch gevolg dat
nog gebouwd moet worden: de webclient leest het serveradres bij het starten in plaats van uit de build.

**Correctie van het eerdere ontwerp.** Hier stond dat WASM "een webclient die ook offline rekenen
kan (met WASM in de browsercache)" oplevert. Dat geldt niet: "offline" betekent alleen dat een
**voorbeeld** zonder serververzoek kan worden getoond. Opslaan, boeken en elke uitkomst die telt,
vragen de server of de desktop.

Wat er is (stap 1):

- `crates/boekhoud-wasm` (cdylib + rlib): een dunne laag rond `boekhoud-core` met vijf zuivere
  functies: `rond_af` (`geld::rond_half_up`), `regelbedrag` (`factuur::regelbedrag`), `btw_over`
  (`btw::Tarief::btw_over`, tarief als tekst van de codetabel via `Tarief::uit_tekst`),
  `bedrag_nl` (`geld::bedrag_nl`) en `verklaar_btw` (`afronding::verklaar_btw`). Geen
  `BtwCodeTabel` en geen rekeningschema.
- **Sinds 06-11-2026 (fase W, stap W4a-1): `grootboek_uit_json`.** Deze functie berekent geen cijfer:
  zij leest het aangeboden grootboek (rekeningen, posten met regels, afgesloten perioden en
  jaarafsluitingen) en bouwt het met `Grootboek::herstel` + `met_jaarafsluitingen` op, dezelfde weg als
  `laad_grootboek` in de opslaglaag. Het antwoord noemt alleen de aantallen; een onbekende rekening, een
  niet-aansluitend volgnummer, een fout bedrag of een onbekende btw-status geeft een `fout` en nooit een
  half grootboek. De invoer is begrensd op 8 MiB en op een maximum per lijst; die grens is een meting,
  geen schatting: in WebAssembly kost de eerste (koude) aanroep bij 40.000 posten 2,3 s en bij 200.000
  posten 134–270 s, tegen ongeveer 1 s native. De overzichten zelf
  (proefbalans, balans, W&V) volgen in W4a-2 en later en gebruiken dezelfde lezer.
- **Grens = JSON-tekst.** Elke functie neemt één JSON-tekst en geeft `{"ok": …}` of
  `{"fout": {"code", "melding"}}` met een Nederlandse melding. Bedragen gaan **als tekst** over de
  grens (`"12.50"`, punt als decimaalteken) en worden streng gelezen (geen plusteken, komma,
  spaties, exponent of `_`); een JSON-getal voor een bedrag wordt geweigerd (`bedrag_geen_tekst`,
  I1); een bedrag dat `Decimal` niet exact kan bevatten, geeft `bedrag_te_groot` in plaats van een
  stille afronding. Uitgaande bedragen zijn de exacte waarde van de kern als tekst (de schaal kan
  verschillen: `"21"` naast `"21.00"`). Geen `serde-wasm-bindgen`, geen `wasm-pack`, geen
  serde-derives in de kern.
- `wasm-bindgen` `=0.2.129` alleen voor `target_arch = "wasm32"`; de native build en tests hebben
  de JS-brug niet nodig. `wasm-bindgen-cli` moet exact dezelfde versie hebben.
- `apps/web`: `pnpm --filter @boekhouder/web build:wasm` (`scripts/bouw-wasm.mjs`) bouwt de module
  naar `src/wasm-pkg` (`--target web`, niet in git); `src/rekenkern/voorbeeld.ts` laadt haar lui
  via `import.meta.glob` en `init()`, zonder Vite-plugin. Zonder build meldt `laadRekenkern()`
  eerlijk dat de rekenkern niet beschikbaar is; er is geen stille JavaScript-terugval.
- Pariteit: `crates/boekhoud-wasm/tests/golden.rs` rekent gouden vectoren rechtstreeks met
  `boekhoud-core` uit en legt ze vast in `tests/golden.json`; `apps/web/src/rekenkern/pariteit.test.ts`
  stuurt dezelfde invoer door de echte `.wasm` en eist exact hetzelfde antwoord (overgeslagen met
  een zichtbare reden als de wasm niet gebouwd is).

Nog niet gebouwd: aansluiting op de factuur- en boekschermen van de cloudpoort, de
`BtwCodeTabel`, controle of een boeking sluit en de 21-puntencontrole in de browser. Het ontwerp voor de
overzichten in de browser (fase W: proefbalans, balans, W&V, btw en ICP) staat in
[`docs/FASE-W-ONTWERP.md`](docs/FASE-W-ONTWERP.md); daar staat ook welke gegevens de browser daarvoor
nodig heeft en welke besluiten nog openstaan.

Wat dit oplevert:
- Exact dezelfde rekenregels voor het voorbeeld in de browser als in de desktop en op de server —
  geen tweede implementatie in JavaScript.
- Dezelfde gouden vectoren bewijzen de pariteit tussen native en WebAssembly.

### 2.4 Tauri 2 — `apps/desktop`

- De desktop is een dunne schil: de commando's staan in `apps/desktop/src-tauri/src/` en de
  bedrijfslogica in de applicatielaag `crates/boekhoud-app` (zie §3). `toepassing.rs` bundelt de
  aanroepen; de rekenregels blijven in `boekhoud-core`. Er is dus wél een applicatielaag tussen de
  WebView en de kern, maar geen aparte server of extra protocollaag.
- Crate-lagen: `boekhoud-ai` en `boekhoud-mcp-client` mogen van `boekhoud-core` afhangen, maar alleen voor pure,
  I/O-vrije functies zoals de gedeelde BSN-scan in `salaris_toegang` (besluit C6-6, `docs/BESLUITEN.md`).
- Systeem-WebView op Windows (WebView2, vooraf aanwezig op Windows 10/11) — kleine installer.
- Sneltoetsen (Ctrl+K en `?`) staan in de webclient (`apps/web/src/app/Frame.tsx`); contextmenu's en
  verdere systeemintegratie zijn nog niet gebouwd en komen via Tauri's eigen API, niet via de webclient.
- **Bijwerken vanuit de app** (UPD-1, UPD-2; `docs/BESLUITEN.md` §39): de gebruiker controleert, downloadt en
  installeert zelf in *Instellingen → Over*, via de Tauri-updater met een verplichte minisign-handtekening en de
  eigen update-server; hoogstens één stille controle per dag, die alleen meldt. Zonder `BOEKHOUDER_UPDATER_PUBKEY`
  en `BOEKHOUDER_UPDATE_URL` in de build blijft bijwerken vanuit de app uit. De automatische variant van de tak
  `agent/parallel-werk-21-10` (UPDATE-1 t/m 5, installeren bij afsluiten met veiligheidskopie; `docs/BESLUITEN.md`
  §50) is bij de integratie `int-relay` op keuze van de operator **niet overgenomen**.

### 2.5 .NET 8 / C# — `apps/desktop-bridge` (klein, geïsoleerd)

Alleen voor zaken waarvoor Windows zelf het beste in .NET is:

| Component | Doel |
|---|---|
| Scanner-bridge | WIA/TWAIN voor bonnen- en factuurscanners (AFAS Link / SnelStart-pariteit) |
| Kassabridge | COM/USB-koppelingen met POS-systemen |
| Printbrug | Bonprinters, labelprinters, PDF-drivers, DPI-awareness |
| Credential-store | Windows Credential Manager voor bank-/Peppol-tokens |

**Afspraak:** dit blijft een **dunne, ongecompliceerde brug**. Boekhoudlogica komt nooit in .NET.

### 2.6 Python — `tools/` (buiten het product)

| Scriptdoel | Taak |
|---|---|
| `tools/migratie/` | Omvormers van exports van concurrenten naar ons importformaat |
| `tools/loon/` | Download en controle van de loonbronnen, generatoren voor `data/loon/` en de tweede controle (Python) |
| `tools/rgs/` | `genereer_rgs.py`: genereert `data/rgs/rgs-taxonomie-structuur.csv` uit de officiële RGS |

Daarnaast staan in `tools/` Node-scripts: `tools/migratie/corpus.mjs` (controle van het corpus in
`fixtures/migratie/`, geen omvormer van exports), `tools/notices/` (licentiebestand), `tools/genereer-catalogus.mjs`
(sjablooncatalogus), `tools/controleer-administratie.mjs`, `tools/handleiding/`, `tools/plugin-prototype/` en
`tools/stitch/` (sonde voor Google Stitch). De eerder voorgenomen mappen `tools/ocr/`, `tools/data/` en
`tools/bench/` bestaan niet: de seed-data wordt waar nodig per onderwerp gegenereerd (`tools/loon/`, `tools/rgs/`),
er zijn geen OCR-trainingsdatasets en geen benchmarkmap.

Python is **geen** runtime van het product.

### 2.7 SQL

- SQLite (lokaal) en **MySQL** (cloud) delen één **logisch** schema, maar krijgen **dialect-specifieke
  migratiebestanden** (`migrations/sqlite/` en `migrations/mysql/`). Zo blijven SQLite-eigenschappen
  (`PRAGMA`, WAL) én MySQL-eigenschappen (`ENGINE=InnoDB`, partitionering) behouden.
- Migraties zijn **genummerd, idempotent, herbreefbaar** en voorzien van een **checksum**. MySQL heeft
  geen transactionele DDL, dus elke migratiestap moet op zichzelf uitvoerbaar zijn en hervatbaar.
  Een gewijzigde checksum laat de CI falen.
- Databaseschema wordt bij elke release gemigrerd vóór het de gebruiker bereikt (expand/contract).

---

### 2.8 Kotlin + Rust - `apps/mobiel` (Android-metgezel, ADR-0016)

> **AI op de telefoon (AI-MOBIEL-1, besluit operator 28-11-2026, status `ONTWERP`).** De mobiele app gaat ook AI
> ondersteunen. Engine, modellen, ondergrens van het toestel en de functies zijn nog niet besloten en niet gemeten; zie
> `docs/BESLUITEN.md`. De telefoon krijgt geen boekhoudkern.

De mobiele app is **geen** boekhoudkern. Zij bestaat uit:

- **React 19 + Vite** voor de schermen (overzicht, scannen, codes, instellingen), met dezelfde
  ontwerptokens en Nederlandse teksten als de desktop;
- **Rust** voor het koppelprotocol, de ondertekende HTTP-verzoeken, het bewaren van de koppeling en
  de TOTP-berekening (`crates/boekhoud-koppeling` + `apps/mobiel/src-tauri`);
- **Kotlin** voor wat alleen Android kan: ML Kit Document Scanner, Text Recognition v2, Google
  Code Scanner, ECDSA P-256 in de Android Keystore, AES-256-GCM voor TOTP-sleutels en
  BiometricPrompt. De Kotlin-brug bevat **geen** boekhoudlogica.

De computer start bij het opstarten een HTTPS-server op poort **47821** met een zelfondertekend,
blijvend certificaat. De telefoon zet de vingerafdruk daarvan vast bij het koppelen. Elk verzoek
draagt een handtekening over methode, pad, apparaat, tijd, nonce en body-hash. De server weigert
een verlopen of hergebruikt token, een verkeerde handtekening, een klokafwijking boven 90 seconden,
een hergebruikte nonce en meer dan 120 verzoeken per minuut per apparaat.

De scan gaat als **document** naar de inbox (`binnenkomende_scan`, migratie 014) en niet naar het
grootboek. De desktop leest hem opnieuw met Windows-OCR; de kern controleert de bedragen.

**Begrensde schrijfacties (MOB-50-8).** Sinds 19-11-2026 heeft de telefoon een kleine, vaste lijst
schrijf routes (`POST /v1/administraties/{id}/relaties`,
`PUT`/`DELETE /v1/administraties/{id}/relaties/{relatie_id}` en
`POST /v1/administraties/{id}/inkoopfacturen/boeken`). Elke route:
1. controleert de koppeling en de administratie via `apparaat_mag_scannen`;
2. vraagt `Handeling::Schrijven` op de module (`Relatiebeheer` respectievelijk `Inkoop — Facturen`)
   en weigert een rol met alleen eigen gegevens;
3. roept de gewone use-case op de computer aan (`maak_relatie`, `boek_inkoopfactuur`), die de
   fijnere rechten, de invoer, de btw, de dubbelcontrole en het auditlog toepast;
4. geeft alleen het resultaat terug; de telefoon bewaart geen boekhoudkopie en rekent niets uit.

De body zit in de handtekening (SHA-256), dus een onderweg gewijzigd bedrag of een andere relatie
maakt het verzoek ongeldig. De telefoon heeft **geen** rechtstreekse databasetoegang, geen
boekhoudkern en geen route voor versturen, betalen, perioden afsluiten of rechten wijzigen. Een
mislukte of geweigerde schrijfactie laat geen gedeeltelijke boeking achter: de use-case werkt in één
transactie en schrijft de weigering in het auditlog.

**TOTP-grendel van de desktop (F102, migratie 024, alleen SQLite).** `tweefactor` (één rij: otpauth-adres,
laatst gebruikte teller, aan/uit, mislukte pogingen, blokkade tot) en `tweefactor_herstel` (SHA-256 van de
genormaliseerde herstelcode, gebruikt). Triggers houden replay (`laatste_teller` gaat bij hetzelfde geheim niet
terug) en hergebruik van een herstelcode tegen. De regels staan in `boekhoud-app::tweefactor` (rechten op
*Instellingen — Gebruikers* in elke administratie, pogingslimiet, audit met entiteit `tweefactor`); de desktop
(`Toepassing::praktijk`) weigert elk werkomgevingscommando met `tweefactor_vergrendeld` zolang de sessie niet is
ontgrendeld, en faalt dicht als de stand niet te lezen is. Het geheim gaat niet mee in de volledige export
(`NIET_EXPORTEREN` in `uitvoer.rs`); een back-up (het hele databasebestand) neemt het wel mee. MySQL heeft
geen tegenhanger: de grendel hoort bij deze installatie, net als de koppeltabellen van 015 en 018.

**Beperkingen:** één pagina per scan, geen PDF-documentmodel, geen cloud-API, geen iOS. De
Kotlin-brug is de enige plek met platformcode; de protocol- en opslagtests draaien op de host.
## 2b. Databasekeuze: MySQL — onderbouwing en aandachtspunten

**Keuze: MySQL 8.4 LTS of MariaDB 11.8 LTS in de cloud, SQLite lokaal.** Sinds 12-11-2026 (besluit MARIADB-1 t/m
MARIADB-5, `docs/BESLUITEN.md`) worden MySQL en MariaDB volledig ondersteund. De productiedatabase op de hosting is
**MariaDB 11.8** (`11.8.9-MariaDB-cll-lve`, gemeld door de operator; besluit MARIADB-9 van 18-11-2026, §249, dat de
versie 10.11 van MARIADB-1 vervangt); MariaDB 10.11 is hooguit een extra testdoel. Het besluit DB-MARIADB-1 t/m 3
(14-11-2026: MariaDB 11.8 in productie **en herschreven migratiebestanden**) blijft ingetrokken door SEC-CLOUD-9: de
migratiebestanden staan byte-gelijk aan het origineel en de runner vertaalt, met één vertaling voor 11.8 en 10.11. Een
regel van de bevroren lijst `dialect_vertaling.sha256` verandert alleen met een besluit van de operator (MARIADB-8,
dat MARIADB-6 op dat punt wijzigt; zo zijn de regels van 301 en 350 vervangen, en met MARIADB-10 van 21-11-2026 de
regel van 372, die een database met de oude CHECK van 350 eerst herstelt). De
migraties blijven MySQL 8-SQL; de migratierunner (Rust `crates/boekhoud-infra/src/dialect.rs`, PHP
`server/shared/src/Migraties/Dialect.php`) vertaalt ze op MariaDB bij het uitvoeren, met dezelfde checksum. Runtime-SQL
gebruikt alleen vormen die op beide servers werken (`SET SESSION TRANSACTION ISOLATION LEVEL`, `LOCK IN SHARE MODE`,
geen `CAST(… AS JSON)`). Op MariaDB is `JSON` een alias van `LONGTEXT` met een `JSON_VALID`-controle; de collatie
`utf8mb4_0900_ai_ci` wordt `utf8mb4_uca1400_nopad_ai_ci`. Tests en CI draaien tegen beide (`docs/ONTWIKKELING.md`).
De doorslaggevende reden voor MySQL-familie is **hosting**:
MySQL is beschikbaar op élke beheerde omgeving die we kunnen inzetten — van goedkope shared/VPS
tot AWS RDS/Aurora, Azure Database for MySQL, Google Cloud SQL en de Nederlandse aanbieders —
terwijl PostgreSQL op sommige goedkope of gedeelde omgevingen simpelweg niet beschikbaar is of
extra beheer vraagt.

**Beheerdershandeling bij een mislukte 372 (MARIADB-10).** Het herstelblok werkt alleen als 372 nog niet is
geprobeerd. Staat 372 al als mislukt in `_sqlx_migrations` (`success = 0`, na de fout 1267 van vóór MARIADB-10), dan
stoppen beide runners bewust bij die "vuile" versie en proberen haar niet stil opnieuw. De fout 1267 trad op in de
eerste `ALTER TABLE` van 372, die atomair is; er is dus niets van 372 toegepast. Stappen voor de beheerder:
1. Maak vooraf een back-up of snapshot van de database.
2. Stel vast dat de fout echt 1267 (*Illegal mix of collations … 'locate'*) was, uit het log van de runner; bij een
   andere fout geldt deze handeling niet en wordt die fout eerst onderzocht.
3. Zorg dat geen runner tegelijk draait: beide runners nemen `GET_LOCK('bh_migratie:' + MD5(database))`; controleer met
   `SELECT IS_USED_LOCK(CONCAT('bh_migratie:', MD5(DATABASE())))` dat die vrij is, en start geen tweede app of
   deploy.
4. Controleer dat de kolom `indiening.opstelling` en de trigger `indiening_opstelling_vast` ontbreken, verwijder met
   `DELETE FROM _sqlx_migrations WHERE version = 372 AND success = 0` de mislukte regel en start de runner opnieuw; de
   vertaalde 372 herstelt dan eerst de CHECK. Staat een van beide er toch, dan is 372 herhaalbaar (voorwaardelijke
   `ALTER`, `CREATE TRIGGER IF NOT EXISTS`) en geldt dezelfde handeling.
5. Faalt het herstelblok zelf (de `ALTER` die de CHECK vervangt), dan blijft 372 opnieuw als mislukt staan; omdat die
   `ALTER` atomair is, staat de oude CHECK er dan nog onveranderd. Herhaal niet blind: lees `CHECK_CLAUSE` uit
   `information_schema.CHECK_CONSTRAINTS`, meld de vorm (een vorm die het blok niet kent is een defect in de vertaling)
   en zet zo nodig de back-up terug.

Het herstel doet een **kopieer-`ALTER`** van `indiening` (de tabel wordt herschreven, met de berichten als LONGBLOB);
draai het daarom buiten werktijd. Op een database zonder de oude CHECK doet het blok niets (`DO 0`).

**Beheerdershandeling bij een mislukte 529 (MARIADB-10b, ID-UNIEK-1, MIG529-HERSTEL-2).** De oude
`mysql/529_voorstel_wijziging.sql` (vóór commit `18fa3c716`, 25-11-2026) faalt op elke MySQL- of MariaDB-database in haar
eerste opdracht, de `CREATE TABLE voorstel_wijziging` (*Duplicate key name 'voorstel_wijziging_bundel'*). Een database
waarop `cloud:migreer` of `migreer_mysql` met die oude versie draaide, heeft in `_sqlx_migrations` een regel 529 met
`success = 0` en de **oude** checksum; beide runners stoppen daar bewust (vuile versie) en herstellen dat niet zelf.
De handeling is gelijk aan die voor 372 hierboven:
1. Maak vooraf een back-up of snapshot van de database.
2. Stel vast dat de fout van 529 echt *Duplicate key name 'voorstel_wijziging_bundel'* (1061) was, uit het log van de
   runner; bij een andere fout geldt deze handeling niet.
3. Zorg dat geen runner tegelijk draait (`SELECT IS_USED_LOCK(CONCAT('bh_migratie:', MD5(DATABASE())))` is `NULL`).
4. Controleer dat de tabel `voorstel_wijziging` ontbreekt (`SELECT COUNT(*) FROM information_schema.TABLES WHERE
   TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'voorstel_wijziging'` geeft 0). Een mislukte `CREATE TABLE` laat in
   MySQL 8 en MariaDB geen tabel achter; staat zij er toch, dan geldt deze handeling **niet** en wordt eerst onderzocht
   hoe zij er kwam.
5. Verwijder alleen die regel: `DELETE FROM _sqlx_migrations WHERE version = 529 AND success = 0` (precies één rij) en
   start de runner opnieuw; hij past dan de huidige 529 toe met haar eigen checksum.

Er komt geen automatische reparatie in de runners: een vuile versie stil overschrijven zou ook een echte, andere fout
verbergen (MIG529-HERSTEL-2). De productiedatabase draait nog niet (sync staat uit); de handeling geldt voor test- en
proefservers.

### Wat MySQL wél goed doet voor boekhouden

| Eigenschap | Beoordeling |
|---|---|
| **Geld (`DECIMAL`)** | `DECIMAL(p,s)` heeft **identieke semantiek** aan Postgres `NUMERIC`. Afronding zoals verwacht. Geen enkel bezwaar. |
| **Transacties (InnoDB)** | Volwaardige ACID, row-level locking, crash-safe. Meer dan voldoende voor boekhoudmutaties. |
| **Beschikbaarheid** | Universeel; ook zelf te hosten op een gewone VPS met `mysqldump` en binaire replicatie. |
| **Online schema-migratie** | `gh-ost` en `pt-online-schema-change` zijn volwassen — een groot praktisch voordeel bij migraties op een live database. |
| **Rust-ondersteuning** | `sqlx` ondersteunt MySQL als eerste klas; de Rust-kern hoeft dus geen tweede datalayer te krijgen. |
| **JSON** | MySQL 8 heeft een native `JSON`-type, indexeerbaar via generated columns. |

### Aandachtspunten en hoe we ze mitigeren

| # | Aandachtspunt | Mitigatie |
|---|---|---|
| M1 | **Geen native Row-Level Security.** Postgres heeft RLS in core; MySQL niet. Voor het accountantportaal (multi-tenant: één werkomgeving, honderden administraties) is dit het belangrijkste verschil. | **Gedeeld schema met verplichte tenantsleutel** (besluit MT-1, 25-10-2026, `docs/BESLUITEN.md` §51; tot dan database-per-werkomgeving, voorheen ADR-0006). De webhost staat hoogstens 50 databases toe, dus de isolatie ligt in lagen (MT-4): elke cloudquery loopt via een `TenantContext` (`crates/boekhoud-infra/src/cloud.rs`), een test laat elk SQL-statement op een tenanttabel zonder tenantvoorwaarde falen (gesloten uitzonderingslijst met reden), MySQL-triggers weigeren rijen over tenantgrenzen (bijvoorbeeld een toewijzing van een gebruiker uit praktijk A aan een administratie van werkomgeving B), en de relay begrenst per werkomgeving. Grenzen (MT-4): de triggers zien geen SELECT, dus een vergeten tenantvoorwaarde in een leesopdracht wordt alleen door de test gevonden en alleen in letterlijke SQL van een gescande module; de triggers vragen het `TRIGGER`-recht op de hosting (Q19, `ONBEKEND`). Een vergeten `WHERE` in een leesopdracht blijft dus een mogelijk lek dat de test moet vangen, geen onmogelijkheid. Export, herstel en verwijdering per werkomgeving in de gedeelde database: `ONTWERP` (MT-9). |
| M2 | **Geen transactionele DDL** (losse DDL-stappen kunnen half toepassen). | Migraties idempotent en herbreefbaar maken; vóór elke migratie een automatische snapshot/back-up; `gh-ost` voor de risicovolle online wijzigingen. |
| M3 | **Geen `RETURNING` bij INSERT/UPDATE/DELETE.** | `ONTWERP`: in de repositorylaag komt één functie `insert_and_get()` die `LAST_INSERT_ID()` gebruikt, verborgen achter de laag. De repositorylaag is nu alleen SQLite; de cloudtenantlaag (`cloud.rs`) leest het nieuwe id na een INSERT met `LAST_INSERT_ID()`. |
| M4 | **Standaard isolatieniveau is `REPEATABLE READ`.** Voor boekhoud willen we `READ COMMITTED` om lockescalatie bij rapportagetransacties te vermijden. | `READ COMMITTED` als sessie-instelling op alle verbindingen; expliciet getest met gelijktijdige boekingen. |
| M5 | **`lower_case_table_names`** verschilt per platform (Linux `0`, Windows `1`). | Altijd `lower_case_table_names=1` op elke omgeving, uitsluitend kleine snake_case tabel- en kolomnamen, en een CI-check die hoofdletters in identifiers verbiedt. |
| M6 | **Stille truncatie bij te lange waarden** (klassieke MySQL-valkuil). | `sql_mode` met `STRICT_TRANS_TABLES`, `NO_ZERO_DATE`, `ERROR_FOR_DIVISION_BY_ZERO`; verboden op elke omgeving; integratietest die dit afdwingt. |
| M7 | **Geen identity-columns** (`GENERATED AS IDENTITY`), wel `AUTO_INCREMENT`. | Eén ID-strategie in de repositorylaag; UUID's voor administratie-entiteiten (die je offline moet kunnen aanmaken), `AUTO_INCREMENT` voor logtabellen. |
| M8 | **Upsert-syntax verschilt** (`ON DUPLICATE KEY UPDATE` vs. `ON CONFLICT`). | Repositorylaag; dialect-specifieke SQL in eigen bestanden. |
| M9 | **Geen `pgvector`**. | Onze zoekbehoefte is full-text (bonnen, relaties, projecten), geen semantische zoekindex. MySQL `FULLTEXT` met de **ngram-parser** voor Nederlands; embeddings alleen als optionele lokale feature. |
| M10 | **Collatie moet vastliggen** anders verandert sortering/samenvoegen van namen. | `utf8mb4_0900_ai_ci` overal; geëxporteerd en geïmporteerd zodat administraties tussen omgevingen identiek blijven. |

### Gevolgen voor de sync-keuze (T1)

Dit is belangrijk genoeg om expliciet te maken:

| Sync-engine | Backend-ondersteuning | Status |
|---|---|---|
| **PowerSync** | PostgreSQL (GA), MongoDB (GA), **MySQL (beta)**, SQL Server (alpha) | Beste dekking; client is altijd SQLite |
| ElectricSQL | **Alleen PostgreSQL** | Niet bruikbaar met MySQL. Bovendien: Electric is in augustus 2026 onderdeel geworden van Databricks en Electric Cloud wordt opgeheven — een leveranciersrisico op een kerncomponent. |
| Eigen implementatie (append-only changelog + tombstones) | Elke database | Volledige controle, passend bij onze eis dat geboekingen immuabel zijn. |

**Advies:** MySQL + **een eigen, eenvoudige changelog-sync** (append-only wijzigingslog op de
MySQL-server, client haalt op sinds cursor, schrijft terug met conflictbeleid per entiteit). Dat
verwijdert zowel de MySQL-beta-afhankelijkheid als het Electric-leveranciersrisico, en past
precies bij het conflictbeleid uit §4. PowerSync blijft als valkuil/vergelijkingspunt in beeld.
Dit wordt vastgelegd in **ADR-0002**.

---

## 3. Architectuur in lagen

```
┌─────────────────────────────────────────────────────────────┐
│  Presentatie                                                 │
│  apps/web (React)   apps/desktop (Tauri)   packages/ui     │
└───────────────────────────┬─────────────────────────────────┘
                            │  WASM / IPC
┌───────────────────────────▼─────────────────────────────────┐
│  Applicatielaag  (Rust)                                     │
│  use-cases: boeken, factureren, btw, jaar, sync, ai-orchestratie│
└───────────────────────────┬─────────────────────────────────┘
┌───────────────────────────▼─────────────────────────────────┐
│  Domein (Rust) — puur, deterministisch, geen I/O            │
│  ledger · vat · accounts · assets · stock · reports · fiscal│
└───────────────────────────┬─────────────────────────────────┘
┌───────────────────────────▼─────────────────────────────────┐
│  Infrastructuur (Rust)                                      │
│  sqlite · postgres · bestanden · crypto · pdf · ai · ocr    │
└─────────────────────────────────────────────────────────────┘
```

**Afhankelijkheidsregel:** de domeinlaag importt niets van de infrastructuurlaag. Dat maakt de
kern volledig testbaar zonder database, netwerk of UI.

---

## 4. Lokaal-first & sync

| Aspect | Keuze |
|---|---|
| **Lokale database** | SQLite in `%LOCALAPPDATA%\Boekhouder\`. WAL-standaard, `foreign_keys=ON`, encryptie aan. |
| **Cloud** | MySQL 8.4 of MariaDB 11.8 (InnoDB; MariaDB 11.8 op de hosting, MARIADB-9; 10.11 hooguit extra testdoel); **één gedeelde boekhouddatabase voor alle werkomgevingen** met `praktijk_id` als tenantsleutel (MT-1/MT-2; tot 25-10-2026 database-per-werkomgeving). Oorspronkelijk één schrijver per administratie (de accountant/eigenaar); sinds het besluit CS-BESLUIT (20-10-2026, `docs/BESLUITEN.md`) zijn meerdere schrijvende apparaten toegestaan en ordent de relay op haar eigen sequence (CS-3 §7). || **Sync-engine** | **Eigen changelog-sync**: append-only wijzigingslog op MySQL; de client haalt op sinds cursor en schrijft terug met conflictbeleid. PowerSync (MySQL in beta) blijft als vergelijkingspunt; ElectricSQL valt af (Postgres-only, en in augustus 2026 overgedragen aan Databricks met opheffing van Electric Cloud). Zie §2b. |
| **Protocolkern** | **`crates/boekhoud-sync` (prototype)**: ARK/domein-ADK's en ARK-enveloppen, apparaatgrants/ledenlijst, sleutelrotatie per domein, AES-256-GCM, HKDF, ECDSA P-256, HLC, versleutelde mutaties, snapshotmanifest/import, hash-keten, signed checkpoint met clientverificatie, conflictmerge, serialiseerbare conflict-inbox/outbox, periodeafsluiting met merkteken en nummerblokken. Daarnaast een providerneutrale opslaglaag met S3-compatibele opslag (AWS, R2, B2, MinIO, Wasabi, GCS), Azure Blob, WebDAV en de drives Dropbox, Google Drive, OneDrive en Box; zie `docs/CLOUD-SYNC-STORAGE.md`. Het relay- en accountmodel is sinds 25-10-2026 vastgelegd (RELAY-1, `docs/BESLUITEN.md` §43): cloudaccount met passkeys en DPoP-ondertekende apparaatverzoeken. Geen productieclient. Zie `docs/CLOUD-SYNC-FUNCTIONAL-DESIGN.md` en CS-1/CS-3. |
| **Syncpoort (besluit SYNC-AAN-1, 02-12-2026)** | De syncroutes `/v1/sync/...` en de routes van de sleuteldrager in `server/cloud` staan achter de middleware `Syncpoort`. Vóór productie staat zij **standaard open** (`cloud.sync_aan`, env `CLOUD_SYNC_AAN`, standaard aan); zij antwoordt `503 niet_beschikbaar` alleen met `CLOUD_SYNC_AAN=false` of met `CLOUD_PRODUCTIE` aan (productie vraagt DPIA, verwerkersovereenkomsten, hosting en een bewezen herstel- en verwijderingstest, §0.4). De poort is geen versleutelingscontrole: de eis dat de payload ciphertext is zit in `CloudMutatieV2` en `CloudSyncController::mutaties` (elke andere versie wordt geweigerd, SYNC-CIPHER-1, OPSLAG-B6) en blijft ongewijzigd, naast DPoP, grants per domein en tenantcontroles. De testmarkering van SYNC-CIPHER-3 is vervallen. Op de desktop blijft sync per administratie een gebruikersinstelling (`actief`) en vraagt zij een bewaarde DEK. | 
| **Syncpersistentie (besluit CS-BESLUIT, 20-10-2026)** | **De relay is op 28-11-2026 verwijderd (RELAY-REMOVED-1); de relaybeschrijving hieronder is historisch en geldt niet meer.** CS-1 en CS-3 zijn aanvaard. **Client:** de syncstaat van het apparaat (outbox, conflict-inbox, cursor, gepind checkpoint, HLC, metadata van de apparaatsleutels; nooit private sleutels) staat in de lokale SQLCipher-database, app-migratie 033 (alleen SQLite; MySQL slaat dit nummer over zoals 015/018/024; de code staat achter de feature `sync-client`, de migratie draait altijd). **Relay:** één gedeelde MySQL 8.4-relaydatabase voor alle werkomgevingen (MT-1; tot 25-10-2026 een eigen database per werkomgeving), los van de boekhouddatabase, met `relay_praktijk`, `relay_praktijk_lid` en `relay_administratie.praktijk_id` als tenantlaag (relaymigratie 007) en een eigen migratieset (`migrations/relay/mysql/`) en een opslaglaag in `crates/boekhoud-infra/src/relay.rs` achter de feature `relay` (standaard uit; de desktop- en webclient linken haar niet). De relay bewaart alleen ciphertext en minimale metadata (§7.5 van het functioneel ontwerp), sleutelt op de administratie-UUID, berekent zelf de hash-keten, verifieert elke apparaathandtekening tegen het geregistreerde apparatenregister, kent de sequence toe in één transactie met een rijvergrendeling per administratie en ordent alles op die sequence, nooit op tijdstempels van de aanroeper. De HTTP-relayserver bestaat als `crates/boekhoud-relayserver` (besluit MT-11); de clientzijde heeft `relay_client.rs` (HTTPS met DPoP, feature `relay-client`) en de lokale cloudbinding (SQLite-migratie 181, MT-12). Sinds 16-11-2026 (SYNC-STANDAARD-1, `docs/BESLUITEN.md`) staat sync met een account **standaard aan** en heeft prioriteit 1; de eerdere eis dat sync uit blijft tot CLOUD-1 fase 1 een sceptische review heeft doorstaan en is uitgerold, geldt niet meer als poort voor het aanzetten (DPIA en verwerkersovereenkomsten blijven wettelijk nodig). Ontwerp in `docs/CLOUD-SYNC-IMPLEMENTATIEPLAN.md` §6. Sinds 23-10-2026 (besluit CLOUD-1, `docs/BESLUITEN.md` §30; vervangt de bevriezing van CS-BESLUIT-2) wordt de cloudmodus in fasen gebouwd: (1) HTTP-relayserver met cloudaccount en apparaatbeheer, (2) cloudboekhouding-API en cloudmodus in de webclient, (3) browsermeldingen; E2E-versleuteling blijft verplicht; plan in `docs/CLOUDMODE-IMPLEMENTATIEPLAN.md`. Fase 1 is gebouwd maar niet uitgerold; fase 2 en 3 blijven `ONTWERP`. **Sinds 26-10-2026 (besluit CLOUD-2)** draait de relay op de webhosting als PHP/Laravel-programma `server/relay` (PHP ≥ 8.3 met opcache, `ext-bcmath`, `ext-openssl`, `ext-pdo_mysql`), met exact het contract en het schema van de Rust-relay; `crates/boekhoud-relayserver` blijft referentie- en testimplementatie. Gelijkwaardigheid: de vectoren uit `crates/boekhoud-sync/tests/relay_vectoren.rs` (de PHP-tests lezen dezelfde bestanden) en de Rust-client-e2e `tests_relay_client_http` met `BOEKHOUD_RELAY_URL` tegen de PHP-relay (`docs/ONTWIKKELING.md` §7). Eén PHP-proces per verzoek: geen geheugenbudget per proces, maar MySQL-sloten (`GET_LOCK` met HMAC-namen) voor de zware berekeningen, en opruimen via cron (`relay:opruimen`). Hostingeisen en verschillen in `server/relay/README.md`. **Samenvoeging met `main` (27-10-2026):** `main` bracht ook `crates/boekhoud-relay` (HTTP-relay T-01), `crates/boekhoud-relay-server` (bearer-token, relayregister in `migrations/relay-register/`) en `crates/boekhoud-cloud-api` (cloudboekhouding fase 2 met een MySQL-database per administratie, browsermeldingen fase 3). Volgens INT-M1 (operator, 26-10-2026) worden `boekhoud-relay` en `boekhoud-relay-server` uitgefaseerd en volgens INT-M2 wordt de cloud-API geporteerd naar het gedeelde schema; tot die vervolgstappen bestaan beide modellen naast elkaar (zie `VOORTGANG.md`). **Sinds 03-11-2026 (SYNC-ACCOUNT-1, `docs/BESLUITEN.md` §73):** met een account synchroniseert de desktop zijn lokale database met de boekhouding in de clouddatabase van de cloud-API (server leesbaar, zoals INT-M2; CS-1 geldt voor deze route niet), zodat desktop en browser dezelfde boekhouding tonen; zonder account alleen lokaal, geen sync. Transport en toepasser aan de serverzijde zijn `ONTWERP`. **Sinds 04-11-2026 (`docs/BESLUITEN.md` §75):** de cloud-API wordt een PHP/Laravel-programma op de webhosting (hostingonafhankelijk, zoals `server/relay`); `crates/boekhoud-cloud-api` wordt referentie- en testimplementatie. De server rekent niet: hij controleert inloggen, rechten met kanaal, apparaathandtekening, vorm, idempotentie, versies, verwijzingen, tenant en periodestatus; wijzigingen met bedragen komen alleen van ondertekende desktops, die elke opgehaalde wijziging met `boekhoud-core` narekenen en afwijkingen melden. Ontwerp: `docs/SYNC-ACCOUNT-ONTWERP.md` versie 3.0 (§6, §6A). **Sinds 08-11-2026 (OPSLAG-B6, `docs/BESLUITEN.md` §102):** ook de accountroute wordt end-to-end versleuteld (CS-1); dat vervangt het deel van SYNC-ACCOUNT-1 dat de boekhouding op de server leesbaar liet. Vervolgontwerp `ONTWERP` (`docs/OPSLAG-BEVEILIGING-FO.md` §7.6). **Sinds 17-11-2026 (SYNC-CIPHER-1, `docs/BESLUITEN.md`):** de sync van desktop naar cloud wordt meteen met ciphertext gebouwd (geen leesbare tussenvorm); de server bewaart ciphertext met metadata en voert voor gesynchroniseerde gebeurtenissen geen triggers en geen SA-24/SA-55 meer uit; de schrijvende client controleert en elke andere client rekent na; volgorde E-C → E-D → fase R en 5; de sync gaat aan zodra relatie en journaalpost end-to-end werken. Ontwerp: `docs/SYNC-ACCOUNT-ONTWERP.md` versie 4.0 (`ONTWERP`). |
| **Conflictbeleid** | *Cloudmodus sinds CS-BESLUIT (20-10-2026):* geen last-write-wins; per entiteitsklasse (CS-3 §2): grootboek en audit append-only, drie-wegmerge alleen voor niet-fiscale stamgegevens, anders de conflict-inbox; de relay ordent op haar eigen sequence en meerdere schrijvende apparaten zijn toegestaan (CS-3 §7). *Oorspronkelijk (voorheen ADR-0003, voor de lokale modus nog de beschrijving):* **Last-write-wins per entiteit** met vector-/versiemerk; bij conflict altijd waarschuwing en bewaard conflictversie; **verwijderingen als tombstone**. Nooit stilzwijend overschrijven van een geboekte regel. |
| **Accounting-specifiek** | Geboekingen zijn **immutabel** na afsluiting van een periode; correcties lopen via wijzigingsboekingen, nooit overschrijven. Sync respecteert dit. |
| **Beleggingen en koersen (besluit BELEG-1, 24-10-2026)** | `crates/boekhoud-core/src/belegging.rs` beoordeelt en waardeert (exacte decimalen; geen floats). `crates/boekhoud-koersen` haalt koersen op bij Yahoo (onofficieel, geen sleutel), ECB/Frankfurter, Kraken, CoinGecko en de sleutelbronnen Alpha Vantage, Twelve Data en Finnhub; het is de enige plek met marktdata en netwerk voor koersen. `crates/boekhoud-app/src/belegging.rs` controleert de rechten, bewaart de instellingen en dwingt het minimum-interval en het dagmaximum af; de laatste poging en de dagteller staan in de database. Koerswaarnemingen zijn append-only (migratie 058). De **koersproxy** staat in `server/backend` (`App\Koersen\Koersproxy`, `koersproxy_instellingen`, `koersproxy_cache`, `GET /api/v1/koers/{symbool}`) en bewaart elke koers minstens vijf minuten; de app kiest 10/20/30/60 minuten. API-sleutels staan in Referentiebeheer, nooit in de database. |
| **Computertest voor lokale AI (besluit AI-HW-1, 31-10-2026)** | `crates/boekhoud-hardwaretest` (zonder `unsafe`, alleen `sysinfo`, `serde` en `thiserror`) leest werkgeheugen, processor en videokaarten en meet de leessnelheid van het werkgeheugen met alle kernen (STREAM-achtig, controlesom per ronde, voortgang en stoppen per ronde). `assess` voorspelt per model `bandbreedte ÷ bytes per token` met een per model gemeten constante (`ai/lokale-modellen-ijking.json`) en kiest het aanbevolen model (regel AI-HW-1a). Kommagetallen zijn hier toegestaan: metingen, geen geld (I1). `apps/desktop/src-tauri/src/hardwaretest.rs` draait de test in `spawn_blocking`, meet als het kan één geïnstalleerd model echt via `OllamaClient::meet_snelheid` en bewaart de uitslag in `hardwaretest.json`. De crate kent geen gebruikerstekst en geen modelruntime; de app zet de statusregels in het Nederlands. **Nog niet omgezet:** de meting gebruikt de Ollama-route; een meting via de llama.cpp-crate volgt bij de activatie van de feature `lokaal`. |
| **Foutcatalogus en fouttelemetrie (besluit FOUT-TEL-1 t/m 4, 24-10-2026)** | `data/fouten/foutcatalogus.json` is de enige bron; `node tools/fouten/genereer.mjs` maakt de Rust-tabel (`crates/boekhoud-fouten/src/catalogus.rs`), de TypeScript-tabel (`packages/contracts/src/foutcatalogus.generated.ts`) en de kopie voor de backend. Elke fout heeft een willekeurige, stabiele id `[A-Z0-9]{8}`; de catalogus staat via de migratie en de seeder vooraf in `fout_catalogus`. De desktop en mobiel tellen lokaal alleen id, code, aantal, eerste/laatste dag en commandonaam (geen persoonsgegevens; op de desktop in `dagteller.bin`, op mobiel `foutentelling.json` in de gegevensmap) en houden ze in de versleutelde dagteller. De desktop stuurt ze sinds 2-11-2026 (BATCH-8) mee in de sectie `fouten` van het dagbericht (zie §17.7); de mobiele app stuurt nog één batch per start naar `POST /api/v1/foutmeldingen` en wordt omgezet (in aanbouw, niet gebouwd). Beide stoppen als de gebruiker de telling uitzet. De detailbatch voor een uitbijter gaat pas na een aparte toestemming. Er is geen installatie-id; de `batch_id` wisselt per batch. |
| **E-mailkanaal (loonstroken, facturen, herinneringen, meldingen)** | Eén kanaal in de desktop-app over de **eigen** mailverbinding van de gebruiker: SMTP met verplichte TLS (impliciet of STARTTLS vóór `AUTH`, minimaal TLS 1.2, certificaat- en hostnaamcontrole zonder bypass) met wachtwoord, of OAuth bij Microsoft (`SMTP.Send`); Google na besluit EK-B10. **Nooit via onze backend.** Geheimen in Referentiebeheer, nooit in database, back-up of sync. Elk zakelijk bericht pas na een bevestiging van een mens over precies de verzonden bytes (I7); geen automatische herhaling na een onzekere uitkomst, een herstart, een teruggezette back-up of op een ander apparaat. Webclient en mobiele app versturen niet. **Stand in de code (05-11-2026, uit de code gelezen, niet uitgevoerd):** gebouwd is alleen de SMTP-route (route A) voor de meldingen van het meldingscentrum (MC-5): `crates/boekhoud-infra/src/email.rs` (verbinding, wachtrij, uitkomst) en `apps/desktop/src-tauri/src/email.rs` (`lettre` met verplichte TLS, wachtwoord in Referentiebeheer). Niet gebouwd (`ONTWERP`): OAuth bij Microsoft (EK-9) en Google (EK-10), het versturen van facturen (EK-7), loonstroken en herinneringen over dit kanaal, en de overige taken van `docs/EMAIL-KANAAL-FUNCTIONEEL-ONTWERP.md` §19. Ontwerp: [`docs/EMAIL-KANAAL-FUNCTIONEEL-ONTWERP.md`](docs/EMAIL-KANAAL-FUNCTIONEEL-ONTWERP.md); aansluiting op `CLAUDE.md` §0.4 (bevinding F-10, besluit D-OPEN-59). Herkomst: besluiten operator 21-10-2026 (`docs/BESLUITEN.md` EK-B1…EK-B9); ontwerp `docs/EMAIL-KANAAL-FUNCTIONEEL-ONTWERP.md`; bevestigd door de operator 28-10-2026 (D-OPEN-44, D-OPEN-59) |
| **Toegang per rol** | Isolatie in **lagen binnen één gedeeld schema** volgens de canonieke lijst in MT-4 (`TenantContext`, tenanttest, MySQL-triggers op INSERT/UPDATE, rate limits per werkomgeving, passkey-accountsessie met lidmaatschap `eigenaar`/`beheerder`/`lid` bovenop de rollen per administratie), met de grenzen die MT-4 noemt. MySQL heeft geen RLS; de databasegrens per werkomgeving is op 25-10-2026 vervallen (MT-1), dus de lint en de triggers zijn verplicht, niet optioneel. |

**Multi-tenant als installatiekeuze (CLOUD-MT-1; vervallen op 25-10-2026, vervangen door MT-1/§51):** sinds het besluit MT-1 is het gedeelde schema met verplichte tenantsleutel de inrichting van de cloud; database-per-werkomgeving is vervallen. De oude keuze per shard geldt niet meer.

**ADR-0002** legt de definitieve sync-keuze vast (eigen changelog-sync vs. PowerSync).

---

## 5. AI-laag (lokaal-first)

| Aspect | Keuze |
|---|---|
| **Runtime** | **llama.cpp in-process** via de crate `boekhoud-llama` (AI-LLAMA-1, 23-11-2026): `llama-cpp-2`/`llama-cpp-sys-2` 0.1.161, de bron zit in de sys-crate en de versie staat vast in `Cargo.lock` (voor een offline release kan `cargo vendor` worden gebruikt); geen aparte engine-download en geen `llama-server`-proces. Een Ollama die al draait wordt alleen-lezen hergebruikt; LM Studio alleen koppelen (AI-B13). Cloud: OpenAI-compatibel (o.a. Google Gemini via de OpenAI-laag, AI-GEM-1) en Anthropic |
| **Modellen** | GGUF-catalogus met per bestand de exacte grootte, SHA-256, licentie en herkomst (`packages/contracts/ai-artefacten.json`, AI-LLAMA-3): de drie profielen klein/middel/groot en de vergelijkingsset. De oude Ollama-namen blijven alleen voor een gevonden Ollama-installatie. `ai/lokale-modellen.json` wordt in de bouwfase vervangen; tot dan blijven de bestaande namen voor die route werken. |
| **Installatie en bijwerken** | De engine gaat mee met de app (AI-LLAMA-1). Alleen modellen worden gedownload, hervatbaar en met voortgang, via `cdn.apparat.nl` en daarna de officiële bron (AI-SPIEGEL-1/2); een bestaande Ollama wordt niet bijgewerkt. De taakgrens is een tokenbudget per functie, binnen het contextvenster van het model (AI-BUDGET-1). |
| **Spraakherkenning** | sherpa-onnx 2.0.0 als **shared bibliotheek**. De DLL's worden niet met de app meegeleverd: het archief en het Parakeet-model worden samen gedownload wanneer de transcriptie voor het eerst nodig is (SPRAAK-3, vervangt de "geen download bij gebruik"-regel van SPRAAK-1). Het archief staat voor de bouw in `vendor/sherpa-onnx/`; de runtime haalt het van `cdn.apparat.nl` met de officiële GitHub-release als terugval, controleert grootte en SHA-256, pakt het in de app uit en controleert elke DLL (SPRAAK-2). De herkenner draait in een eigen kindproces naast de DLL's, zodat er geen `unsafe`-DLL-zoekpad, `PATH` of werkmap nodig is. De webclient gebruikt `onnxruntime-web` en verandert niet. |
| **Taal** | Modelcommunicatie in het **Nederlands** |
| **Promptlaag** | Eigen Rust-laag boven het model: templates, contextblokken, **JSON-schema-uitvoer**, retries, timeouts |
| **Uitvoervalidatie** | Elke AI-uitkomst wordt gevalideerd tegen een **JSON-schema**; ongeldige uitvoer → opnieuw of terugval op sjabloon |
| **Confidence** | Per veld een score; onder drempel → *Hulp nodig*-scherm, nooit stilzwijgend boeken |
| **Promptbibliotheek** | Versiebestanden in `ai/prompts/`, beheerd als code; prompts zijn reviewbaar en rolbackbaar |
| **Evalsets** | `ai/evals/` — per prompt een set invoer → verwachte uitvoer, plus tolerantie-eisen |
| **Fiscale kennisbank** (`ONTWERP`, KENNIS-1 t/m KENNIS-8) | Retrieval met bronvermelding (RAG), geen getraind model: openbare bronnen met licentie en geldigheidsperiode in een offline gebouwde en ondertekende index **op de server** (KENNIS-5); desktop en webclient vragen passages op en geven die aan het model dat de gebruiker koos; de server bewaart de vraagtekst niet. Trefwoord- plus semantisch zoeken met peildatum (KENNIS-8); elke bewering met een letterlijk citaat dat de app controleert. Opslag, zoekmethode en embedding zijn nog niet gekozen. `docs/KENNISBANK-FISCAAL-ONTWERP.md` |
| **Centrale inlog** (`ONTWERP`, ACCOUNT-2 t/m ACCOUNT-20) | De centrale backend wordt de OIDC-identiteitsdienst: `laravel/passport` 13 met `jeremy379/laravel-openid-connect`, eigen controllers op `web-auth/webauthn-lib`, en een eigen tabel en guard `identiteit` naast de beheerders. Hub, samenwerkingsportaal en daarna de cloud zijn relying party met een eigen sessie (ACCOUNT-8). Het id_token of inwisseltoken heeft `aud` per dienst, `acr`, `amr` en `auth_time`; de controle van JWT, `jti` en `logout_token` staat gedeeld in `server/shared` (`lcobucci/jwt` ^5.6). De webclients werken als BFF met `__Host-`-cookies, de native clients met loopback-PKCE (S256). Er is een back-channel-signaal voor afmelden, cloudrechten en e-mail. Externe dienst: de Pwned Passwords-range-API. Geen extra database (MT-3). De cloud stapt pas over na een tweede slot op elk cloudverzoek (ACCOUNT-12). `docs/CENTRALE-INLOG-ONTWERP.md` |
| **Aanmelden met Firebase en passkeys** (`ONTWERP`, eerste bouwstap; FIREBASE-1 t/m FIREBASE-4) | Vervangt in de rij hierboven de OIDC-identiteitsdienst met Passport (ACCOUNT-7): Firebase Authentication houdt de accounts en geeft de ID-tokens uit (RS256, controle lokaal met de sleutels van Google). `server/backend` is de auth hub van het onderdeel `jw-1980/passkey` (`web-auth/webauthn-lib` 5.3): passkeys per Firebase-`uid`, Firebase custom tokens met `login_method`/`login_mfa`/`login_auth_time`, desktopoverdracht met loopback-PKCE; Laravel-middleware `firebase` voor het inwisselen. Rust-crate `firebase-login` (REST-client, sessies, verificatie) voor desktop en Android. De rest van de rij hierboven (poort van ACCOUNT-12, cloudrechten, herstel) blijft. `docs/FIREBASE-INLOG-FO.md` |
| **Leren van correcties** | In-context voorbeelden in de database; geen retraining |
| **Privacy** | Lokaal = niets verlaat het apparaat; cloud alleen na expliciete toestemming met zichtbare payload |


### 5.1 MCP: server, client en de vertaallaag voor toolaanroepen

| Onderdeel | Keuze |
|---|---|
| **MCP-server** (`crates/boekhoud-mcp`) | De app als lokale MCP-server voor een externe AI-client: standaard uit, per administratie door de eigenaar aan te zetten; schrijvende tools maken alleen concepten (PLG-B13, MCPS-B1 t/m MCPS-B11; uitzondering op I5 alleen voor de voorsteltools van `docs/UITBREIDINGEN-FO.md` §12.3) |
| **MCP-client** (`crates/boekhoud-mcp-client`) | De desktop als client van connectoren uit de gids: verbinding, `tools/list`, `tools/call`, netwerkpoort, de poort met klassegrens en bevestiging van de exacte argument-bytes, logboek (`docs/MCP-CONNECTOREN-FO.md`; PLT-PORT-12, MCPC-T6). Nog zonder aanroeper |
| **Vertaallaag** (`crates/boekhoud-ai/src/tools.rs`, MCPC-4a) | Eén aanbieder-onafhankelijk toolformaat (`ToolDefinitie`, `ToolAanroep` met een app-eigen id en de argumenten als exacte JSON-bytes, `ToolBericht`, `ToolVerzoek`, `ToolAntwoord`) en twee adapters: het OpenAI-dialect met een eigenaardighedenprofiel per catalogusvermelding (`Toolaanbieder`: Mistral-id van 9 tekens, Ollama zonder `tool_choice`, `strict` alleen bij OpenAI en alleen binnen de gedeelde subset) en Anthropic native (`tool_use`/`tool_result`, `system` apart, `is_error`). Een `IdTabel` vertaalt interne en externe id's heen en terug. Elke aanroep van een model wordt strikt gecontroleerd (bekende tool, geldige JSON, object, `jsonschema` 0.60.0 tegen het invoerschema); terugval C vraagt een gestructureerd antwoord volgens een meegezonden schema en leest dat even strikt. Alleen `tool_choice: auto` (MCPC-T5). De ondersteuningslijst (`toolsteun`, `kies_route`) is de ondergrens van MCPC-T8 en staat nog voor elke combinatie op *niet ondersteund*. Geen agentlus en geen uitvoering: die volgen in MCPC-4b en MCPC-5. Besluiten MCPC-T1 t/m MCPC-T10 en het regisseursbesluit R-1 t/m R-4 (`docs/onderzoek/MCPC-4A-ROUTERS-EN-COMPATIBILITEIT.md` §7) |

---

## 6. Teststrategie

### 6.1 Visie: het grootste risico is een **stille rekenfout**

Bij boekhouden is een bug die niemand opvalt erger dan een crash. Daarom ligt het zwaartepunt
niet op UI-tests, maar op **invarianten, gouden bestanden en eigenschapstests**.

### 6.2 Testpiramide (met gewichten)

| Laag | Wat | Omvang (mening) | Tooling | Snelheid |
|---|---|---|---|---|
| **Domein (unit)** | Boekregels, BTW, afschrijvingen, waardering, rapportagetotalen | 60% | `cargo test` | ms |
| **Eigenschappen (property-based)** | Invarianten: dubbelzijdigheid, BTW = tarief × netto, saldo-continuïteit | 15% | `proptest` | ms–s |
| **Gouden bestanden (golden master)** | Volledige administratie → verwachte uitvoer (proefbalans, aangifte, jaarrekening) | 10% | `insta` snapshots | s |
| **Integratie** | SQLite + bestanden + migraties + encryptie + **MySQL-container** | 8% | `cargo test` + `testcontainers` | s |
| **API-contract** | OpenAPI-schema ↔ implementatie ↔ clients | 3% | `Pact`, `Schemathesis` | s |
| **Component/UI** | React-componenten, formulieren, toegankelijkheid | 3% | `Vitest` + `Testing Library` + `axe` | s |
| **End-to-end** | Kernstromen in browser én desktop-app | 1% | `Playwright` (+ `tauri-driver`) | min |

### 6.3 Tests per onderdeel

| Onderdeel | Verplichte tests |
|---|---|
| **BTW-berekening** | Per tarief (21/9/0/vrijgesteld/verlegging); randbedragen (€ 0,01, € 1.000.000, afrondingsgrenzen); gemengde tarieven; property-test: `btw == tarief × netto` binnen HALF_UP-tolerantie |
| **BTW-aangifte** | Rubriek-totals per kolom; **ICP-totaal == rubriek 3b** als invariant; 21 controlepunten elk één positieve en één negatieve test; aangifteperiode-maand/kwartaal/jaar |
| **KOR** | Omzetgrens; aan-/afmelden; tariefwissel binnen het jaar |
| **ICP** | Goederen vs. diensten; fictieve leveringen; > € 50.000 → maandaangifte; VIES-geldig/ongeldig |
| **Afschrijvingen** | Lineair/degressief/eenmalig/naar productie; gedeeltelijk jaar; restwaarde; volledig afgeschreven; property-test: som afschrijvingen ≤ aanschafwaarde |
| **Voorraad** | FIFO en gemiddelde-kostprijs; negatieve voorraad-waarschuwing; telling |
| **Rapportages** | Balans klopt met proefbalans; V&W-kruisverwijzingen; ouderdomsanalyse totalen; budget-vs-werkelijk |
| **Jaarrekening** | Regime-detectie op grensbedragen (2:395a/2:396 BW); verplichte posten per regime; kasstroom-indirect; **SBR/XBRL-validatie** |
| **Sync** | Round-trip lokaal↔cloud; conflict-scenario's; offline queuing; tombstones; **immutabiliteit van geboekte perioden** |
| **MySQL** | Migraties idempotent én herbreefbaar; `sql_mode` strict afgedwongen; `lower_case_table_names=1`; `READ COMMITTED`; gedeeld schema met tenantsleutel en triggers tegen cross-tenant-rijen (MT-1/MT-4); de dialect-abstractielaag (`insert_and_get()`, upsert, ID-strategie) is nog `ONTWERP`: de repositorylaag is SQLite, de cloudtenantlaag staat in `cloud.rs` |
| **Migratie** | Elk geïmplementeerd concurrentformaat: importeren → totalen gelijk aan bron |
| **AI/prompts** | JSON-schema-validatie; golden outputs met tolerantie; regressie bij promptwijziging; confidence-drempel werkt |
| **OCR** | Herkenningsnauwkeurigheid op gecureerde bonnen-dataset per branche; terugval bij onleesbare scan |
| **UI/toegankelijkheid** | `axe-core` op kernschermen; toetsenbordnavigatie; contrast in beide thema's |
| **Print/PDF** | Veldmatch met gouden PDF; NL-notatie; verplichte factuurvelden aanwezig |

### 6.4 Gouden bestanden (golden masters) — de kern

Een `fixtures/`-map met **geanonimiseerde maar realistische** administraties, per branche:

| Fixture | Inhoud |
|---|---|
| `zzp_dienstverlening_2026` | Offers, facturen, uren, BTW-aangifte Q1–Q4, jaarresultaat |
| `bouw_klein_2026` | Projecten, verlegging, omslagboekingen, ritten |
| `webshop_2026` | Duizenden orderregels, voorraad, PSP-bankenmutaties, RC |
| `zorg_vrijgesteld_2026` | Vrijgestelde omzet, BIG-persoonel |
| `accountant_portfolio` | Meerdere administraties, RGS-mapping, consolidatie |

Voor elke fixture ligt de **verwachte uitvoer** vast (proefbalans, aangifte-rubrieken,
jaarrekening-cijfers). Elke rekenwijziging is dan een diff in de review — geen "misschien".

### 6.5 Wettelijk review als quality gate

Fiscale uitkomsten in de fixtures worden **door een registeraccountant (RA) beoordeeld** en
goedgekeurd. Die goedkeuring is onderdeel van de release-definitie. Dit is de enige manier om
te garanderen dat "21-punten gecontroleerd" niet alleen op papier klopt.

---

## 7. Kwaliteits- en linttools

| Categorie | Tool |
|---|---|
| **Formatter** | `rustfmt`, Prettier |
| **Linter** | `clippy` (Rust, met `-D warnings` in CI), ESLint + typescript-eslint |
| **Typing** | `cargo clippy`/`miri` waar zinvol; TypeScript `strict`; `cargo-deny` |
| **Codekwaliteit** | SonarQube/SonarCloud (duplicaten, complexiteit, bugs) |
| **Dependency-hy's** | `cargo audit`, `cargo deny`, `osv-scanner`, Dependabot/Renovate |
| **Geheimen** | Gitleaks in pre-commit + CI |
| **OpenAPI** | Spectral (lint), Schemathesis (property-based uit de spec) |
| **SQL/migrations** | Migratiechecksum; `sqlfluff` |
| **Commit** | Conventional Commits; commitlint; **Husky** pre-commit |
| **Toegankelijkheid** | `axe-core` / `@axe-core/playwright` |

**Afhankelijkheidsbeleid:** alle runtime-dependencies worden gepin'd met een lockfile en een
bewezen-herkomstverklaring; licenties worden gecontroleerd (geen GPL-broncode in het product).

---

## 8. Build, CI/CD en distributie

> **Stand 02-12-2026 (CI-BUDGET-1):** `.github/workflows/ci.yml` draait op pull requests naar `main` (niet voor concept-PR's), wekelijks en handmatig, met een padfilter en annulering van verouderde runs; op een PR alleen de Linux-poorten, de dure poorten (Windows, MySQL, MariaDB, Playwright) wekelijks of met het label `volledige-ci`. Lokaal draaien is niet verplicht (`CLAUDE.md` §0.5 en §6.3). Wat hieronder staat over ondertekende artefacten en een multi-platform matrix is nog ontwerp.

| Aspect | Afspraak |
|---|---|
| **Monorepo-structuur** | `apps/web`, `apps/desktop`, `crates/boekhoud-core`, `packages/ui`, `tools/`, `fixtures/`, `ai/` |
| **Taakrunner** | Turborepo (JS) + Cargo (Rust); gedeelde cache |
| **CI (GitHub Actions)** | matrix over Windows-latest (desktop), Ubuntu/macOS (core), browsers (Playwright) |
| **CI-poorten** | 1) lint + format · 2) `cargo test` + `proptest` · 3) `insta` golden diff · 4) build alle clients · 5) Playwright E2E + axe · 6) `cargo audit`/`osv-scanner` · 7) API-contract |
| **Codekwaliteitspoort** | Coverage ≥ 85% domeinlaag; dekkingsdrempel in CI |
| **Desktop-build** | Tauri bundler → **MSI/MSIX** per gebruiker (geen admin) + portable zip |
| **Web-build** | Statische output + CDN; versiehash in cachebust |
| **Ondertekening** | Authenticode (EV-certificaat) voor Windows; ondertekende update-manifesten |
| **Auto-update** | Bijwerken vanuit de app op verzoek van de gebruiker (UPD-1, 25-10-2026): `tauri-plugin-updater` (minisign, `requireSignedVersion`) tegen `boekhoud-updateserver`; publieke sleutel en adres uit de bouwomgeving (`BOEKHOUDER_UPDATER_PUBKEY`, `BOEKHOUDER_UPDATE_URL`), privésleutel offline. Gefaseerde uitrol met een lokaal afgeleide uitrolemmer; geen stille installatie. Werkwijze: `docs/ONTWIKKELING.md` §9.2 |
| **Databasemigraties** | Release-notes vermelden elke migratie; automatisch bij start; terugval via snapshot |
| **Release** | SemVer voor code, `CalVer` voor seed-data; changelog in het Nederlands |

---

## 9. Security-tooling

| Maatregel | Tool / werkwijze |
|---|---|
| **SAST** | CodeQL (Rust + TypeScript), Semgrep |
| **DAST** | ZAP-baseline op de webclient |
| **Supply chain** | `cargo audit`, `osv-scanner`, SBOM (CycloneDX) per release |
| **CI-beveiliging** | `zizmor` voor GitHub Actions; minimale rechten; pinbare acties |
| **Geheimbeheer** | Gitleaks; tokens in OS-keychain/Windows Credential Manager, nooit in de database in platte tekst |
| **Encryptie** | SQLCipher (SQLite); TLS 1.3; sleutelrotatie |
| **Pen test** | Jaarlijkse externe pen test vóór GA |

---

## 10. Observability

| Aspect | Keuze |
|---|---|
| **Logging** | Gestructureerd (`tracing` in Rust, OpenTelemetry); Nederlands in de UI, machine-keys in het Engels |
| **Foutmonitoring** | Sentry (opt-in bij de gebruiker; lokaal alternatief mogelijk) |
| **Productiviteit** | "Waar klikte u als het misging?" — anonieme, lokaal uit te schakelen |
| **Audit** | Eigen auditlog (onwijzigbaar), bewaarplicht 7 jaar; **geen** derde partij |
| **Crashrapport** | Minidumps lokaal; de gebruiker beslist of verzonden mag worden |

---

## 11. Documentatie & code-documentatie

| Wat | Tool |
|---|---|
| **Rustdocs** | `cargo doc`; `#![deny(missing_docs)]` op de kern |
| **API-docs** | OpenAPI 3.1 → automatisch gegenereerde referentie |
| **Besluiten** | `docs/BESLUITEN.md` (besluiten van de operator), `docs/BESLUITEN-FISCAAL.md` (fiscaal) en `docs/BACKEND-TAKEN.md` (open punten van de backend); de voormalige ADR's in `docs/adr/` zijn achtergrond |
| **Ontwerpspecificatie** | `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` |
| **Functioneel ontwerp** | `FUNCTIONEEL-DESIGN.md` |
| **Voortgang** | `VOORTGANG.md` |
| **Ontwikkelaarshandleiding** | `docs/ONTWIKKELING.md` (nog te schrijven — **S1** in VOORTGANG) |

---

## 12. Ontwikkelomgeving

| Aspect | Afspraak |
|---|---|
| **Versiebeheer** | Git, trunk-based, Conventional Commits |
| **Rust** | stable toolchain via `rust-toolchain.toml` |
| **Node** | pnpm, `packageManager` vastgezet; `engines` in `package.json` |
| **Lokaal opstarten** | `pnpm dev` (web) · `pnpm tauri dev` (desktop) · `cargo test` (kern) |
| **Seed-data** | Wordt uit `data/` geladen bij eerste start; aanpasbaar per administratie |
| **Fixtures** | `fixtures/` laadt via `cargo test --features fixtures` |

---

## 13. Belangrijkste conventies

| # | Conventie | Reden |
|---|---|---|
| C1 | **Nederlands in de UI**, Engels in code-identifiers | Zoekbaarheid in de codebase; herkenbaar voor de gebruiker |
| C2 | **Geld is `Decimal`**, nooit `float` | Boekhoudkundige juistheid |
| C3 | **Afronden HALF_UP per regel**, dan sommatie | Overeenkomst met fiscale praktijk |
| C4 | **Geldigheidsdata op alle fiscale gegevens** | Tariefwijziging herschrijft nooit historie |
| C5 | **Boekingen zijn immutabel** na periodsluiting; correcties via wijzigingsboekingen | Audit, fiscale bewaarplicht, sync-veiligheid |
| C6 | **AI-output is altijd JSON-schema-gevalideerd** en heeft een confidence | Voorkomt stille fouten |
| C7 | **Externe calls hebben een timeout en een retry-beleid** | Bank/Peppol/SBR zijn derden |
| C8 | **Nederlandse foutmeldingen met herstelactie**, nooit "er is een fout opgetreden" | UX |
| C9 | **Feature flags** voor alles wat niet backwards-compatible is | Grote administraties |
| C10 | **Migraties zijn idempotent en herbreefbaar** met checksum, geen transactionele-DDL-aanname | MySQL heeft geen transactionele DDL |
| C11 | **SQLite en MySQL delen een logisch schema, geen tekstueel schema** | Dialectverschillen (types, DDL, upsert) worden in de repositorylaag afgevangen |
| C12 | **Elke rij heeft een tenantsleutel** (`administratie_id`, `gebruiker_id` of `praktijk_id`) met verplichte filter | MySQL heeft geen RLS; de tenanttest en de MySQL-triggers dwingen dit af (MT-4). De tenanttest (`tests_tenant`) scant elke module die tegen de gedeelde clouddatabase draait (nu `cloud.rs` en `cloud_export.rs`) en faalt op elke andere module in `src/` (ook in submappen) die MySQL of de cloudopslag noemt en niet met een reden op een gesloten lijst van concrete bestandsnamen staat; de relaydatabase (`relay.rs`) valt onder haar eigen test `tests_relay_tenancy`. Een nieuwe module buiten de scan is een defect; de gesloten uitzonderingslijst in de testcode noemt elke globale tabel met reden en een toevoeging vraagt review (§0.9.7). De bouw heeft MT-4 op dit punt verfijnd: één tenanttest per database, niet één test voor cloud en relay samen (tegensprekende review 25-10-2026) |

---

## 14. Wat we bewust níét kiezen (en waarom)

| Niet gekozen | Reden |
|---|---|
| **Electron** | Veel grotere installer en meer RAM; de Rust-kern is toch al de kern. Tauri gebruikt bovendien de systeem-WebView, die op Windows al aanwezig is. |
| **PostgreSQL** | MySQL is op (vrijwel) elke betaalbare en beheerde hosting beschikbaar; Postgres niet. Voor onze behoeften aan geld, transacties en full-text is MySQL 8.4 gelijkwaardig. De enige echte concessie is RLS; die lossen we op met een gedeeld schema plus lint en triggers (MT-4), omdat de hosting hoogstens 50 databases toestaat (MT-1). |
| **PowerSync als sync-engine** | MySQL-steun is daar in 2026 nog beta; een kernfunctie op een bèta-afhankelijkheid leggen is niet verstandig. Eigen changelog-sync geeft bovendien volledige controle over het conflictbeleid, wat bij immutabele boekingen essentieel is. |
| **ElectricSQL** | Postgres-only, en Electric Cloud wordt opgeheven (overdracht aan Databricks, augustus 2026). |
| **NoSQL** | Boekhoud is sterk relationeel (perioden, regels, afsluitingen). SQL geeft transacties, consistentie en een klare audit. |
| **Hele app in TypeScript** | De fiscale rekenkern verdient een taal met geen GC en expliciete typen; anders is "exacte berekening" niet af te dwingen. |
| **TypeScript-fractie als kern** | Zie hierboven. De kern blijft Rust; TypeScript is de UI- en orkestratielaag. |
| **Kubernetes/microservices** vanaf dag 1 | Te zwaar voor een ZZP-product. Een modulaire monoliet met duidelijke grenzen kan later worden opgesplitst. |
| **Verplichte cloud** | In strijd met het local-first-uitgangspunt (§6 functioneel ontwerp). |
| **Een aparte LLM-server als verplichte dienst** | De engine is een in-process crate en geen aparte server of installatie; een bestaande Ollama of LM Studio mag worden gekoppeld. Het product blijft model-neutraal. |
| **Patroon: "AI boekt zelfstandig"** | Onacceptabel voor financiële data. Alleen voorstellen + akkoord (§15 functioneel ontwerp). |

---

## 15. Open technische punten

| # | Punt | Besluit vóór |
|---|---|---|
| T1 | ~~Sync-engine~~ → **advies: eigen changelog-sync**. Nog te bevestigen: schaal en productie-ervaring bij grote werkomgevingen | Start implementatie |
| T1b | ~~Multi-tenancy-model bevestigen~~ → **besloten 25-10-2026 (MT-1): gedeeld schema + tenantsleutel + lint + triggers**; database-per-werkomgeving vervallen | Gesloten |
| T2 | Of de Windows-bridge in .NET blijft of naar Rust gaat (Tauri/plugins) | MVP-1 |
| T3 | Wiskundebibliotheek: `rust_decimal` vs. eigen implementatie met vaste komma | Begin kern |
| T4 | Hoeveel de AI in de cloud mag (privacy/README) | Lancering |
| T5 | PDF-generator: eigen vs. Chromium print vs. dedicated lib (product: Chromium-print, §0.4; uitzondering backend: advertentiefacturen met dompdf, besluit ADV-PDF 22-10-2026) | MVP-1 |
| T6 | Frontend: React vs. Svelte (beide haalbaar; React heeft het grootste ecosysteem voor datatabellen en formulieren) | Start frontend |
| T7 | Migratie-formaat voor concurrenten-imports | Migratie-fase |
| T11 | **MySQL-versie en hostingpartners** vastleggen (8.4 LTS; welke EU-omgevingen) | Eerste release |
| T12 | **Online schema-migratie** (`gh-ost`) in de releaseprocedure opnemen of MySQL `INPLACE`/`INSTANT` volstaat | Migratie-fase |

---

## 16. Samenvatting van de testtools in één regel

> **Rust:** `cargo test` · `proptest` · `insta` · `criterion` · `testcontainers` ·
> **Web:** `Vitest` · `Testing Library` · `Playwright` · `axe-core` ·
> **Contracten:** `Pact` · `Schemathesis` · `Spectral` ·
> **Kwaliteit:** `rustfmt` · `clippy` · `cargo audit` · `osv-scanner` · `Semgrep` · `CodeQL` · `Gitleaks` · `SonarQube` ·
> **CI/CD:** GitHub Actions · Turborepo · Tauri bundler · Authenticode.

---

## 17. Centrale backend (Laravel)

Sinds **ADR-0017** (18-10-2026) heeft het product één centrale backend in **Laravel** onder
`server/backend/`. Het volledige ontwerp staat in [`docs/LARAVEL-BACKEND.md`](docs/LARAVEL-BACKEND.md);
deze paragraaf legt de plaats in de architectuur vast en vat de keuzes samen. Er is **geen code**
geschreven; de status is `GESCHREVEN`.

### 17.1 Waarom een backend, en wat hij niet doet

De backend levert twee **ondertekende statische bestanden**: de fiscale feed (wijzigingen die de
fiscaal reviewer heeft goedgekeurd) en de partnerfeed (campagnes en de noodstop). De app haalt die
op bij het opstarten en daarna eens per 24 uur, controleert de handtekening, het volgnummer en
`geldig_tot`, en beoordeelt de inhoud **lokaal**. De backend is **geen boekhouding**: hij kent geen
omzet, saldo, medewerkers, regio, administratie-id of klantnaam van een app-gebruiker. De app
stuurt die gegevens ook niet (ADR-0015 V2, ADR-0017 §1, FD §5.17 P6). De **wekdienst** (C6, besluit KV-B1) is op
22-10-2026 **vervallen** (besluit PLG-B18): webhooks van derden komen niet bij de backend; een uitbreiding declareert een
eigen `wekbron` (`docs/UITBREIDINGEN-FO.md` §4.4). Het uitbreidingssysteem zelf (`ONTWERP`) vraagt van de backend alleen
een **register** van beoordeelde pakketten met offline ondertekening (zoals C3) en een ondertekende **intrekkingslijst**
en **catalogus-tijdstempel**; de onderdelen staan in `docs/UITBREIDINGEN-FO.md` §4.5 en §10.2 en worden hier bij de bouw
als componenten opgenomen. Het technisch ontwerp van fase P0 (sleutelbeheer, formele allowlist-matching, WIT, runtimeconfiguratie
en schemaschets; `ONTWERP`) staat in [`docs/UITBREIDINGEN-TECHNISCH.md`](docs/UITBREIDINGEN-TECHNISCH.md).

### 17.2 Componenten

| # | Component | Wat het doet | Routegroep |
|---|---|---|---|
| C1 | Bronverzameling (scheduler) | Leest BWB, OEP, RSS en optioneel TEDB met dezelfde regels als de bestaande bronwachter; schrijft **signalen** naar de database | `fiscale-feed:ververs` |
| C2 | Reviewworkflow fiscaal | De fiscaal reviewer verwerpt een signaal of maakt er een **wijziging** met verplichte ingangsdatum en bron van | `/fiscaal/signalen`, `/fiscaal/wijzigingen` |
| C3 | Publicatie fiscale feed | Bevriezen, payload downloaden, offline handtekening uploaden, verifiëren, atomisch publiceren, archiveren | `/fiscaal/wijzigingssets`, `/fiscaal/feeds` |
| C4 | Partnerbeheer | Partners, campagnes (standaard uit), varianten, triggerregels, plaatsingen, noodstop, partnerfeed, opt-in-telemetrie, postbacks, rapportage boven de k-drempel. De partnergids, selfservice-advertenties en fraudesignalen zijn **Later** (`docs/LARAVEL-BACKEND.md` §26), elk met een eigen ontwerp en besluit; chargebacks via het recht `betalingen.chargebacks` (besluit Q7) | `/partner/*` |
| C5 | Beheer en audit | Accounts, verplichte TOTP (extra stap per gevoelige handeling: een verse TOTP-code, besluit Q15), rollen volgens `docs/LARAVEL-BACKEND.md` §8 (inhoud voorheen ADR-0019, akkoord operator ACC19), een takenlijst (besluit Q9, `docs/BACKEND-TAKEN.md` N-01), bronnen, publieke sleutels (alleen lezen), auditlog, zelftest | `/beheer/*` |
| C6 | Wekdienst verkoopkanalen (KV-B1; **vervallen** op 22-10-2026 door besluit PLG-B18, nooit gebouwd; alleen achtergrond) | Ontvangt webhooks op een URL per verbinding met een willekeurig token; leest de inhoud alleen in het geheugen om partij, soort en externe ID te bepalen; bewaart alleen dat wekbericht (maximaal 7 dagen, gewist na ophalen); de app haalt wekberichten op met een eigen ophaaltoken en haalt de gegevens zelf bij de bron. Geen bedrijfsgegevens, geen inhoud in logs. Ontwerp: `docs/KOPPELINGEN-VERKOOPKANALEN-FO.md` §14 | `/wek/*` |

### 17.3 Versies en lifecycle

| Onderdeel | Keuze | Bron |
|---|---|---|
| Laravel | **13.x** (release 17-03-2026; beveiligingsfixes tot 17-03-2028) | <https://laravel.com/docs/13.x/releases> |
| PHP | **8.4** (min 8.3; Laravel 13 vraagt 8.3–8.5) | <https://www.php.net/supported-versions.php> |
| MySQL | **8.4 LTS** (5 jaar premier + 3 jaar extended support) | <https://dev.mysql.com/doc/refman/8.4/en/mysql-releases.html> |
| Tests | **PHPUnit** (12.5 bij PHP 8.3, 13.4 bij PHP 8.4), geen Pest | <https://packagist.org/packages/phpunit/phpunit> |
| Rollen | `spatie/laravel-permission` 8.3 + Gates/Policies | <https://packagist.org/packages/spatie/laravel-permission> |
| Wachtwoord | Argon2id, expliciet ingesteld (de standaarddriver van Laravel 13 is bcrypt); parameters van het framework: 64 MiB, t=4, p=1 | <https://laravel.com/docs/13.x/hashing> |
| Auth/2FA | `laravel/fortify` 1.41 (TOTP, herstelcodes); passkeys zijn een optionele latere stap (besluit operator KEYS) | <https://packagist.org/packages/laravel/fortify> |
| Ed25519 | `ext-sodium` of `paragonie/sodium_compat` `^2.5.1` (2.5.0 valt onder advisory GHSA-733q-f2wq-9c8w) | <https://packagist.org/packages/paragonie/sodium_compat> |

De hosting is **mijn.host** (besluit operator HOST, 18-10-2026). De eigenschappen (PHP-versie voor web
én CLI, MySQL-versie, twee databasegebruikers en triggers, documentroot naar `public/`, cron per minuut,
SSH, symlinks, TLS) zijn **`ONBEKEND`** tot het onderzoek (`docs/BACKEND-TAKEN.md` N-04). Zonder dat
onderzoek wordt T11 niet uitgerold naar de hosting. T11 mag lokaal (met de testomgeving en de behoudende variant) worden gebouwd; alleen uitrollen wacht op de uitkomst van het onderzoek (`docs/reviews/2026-10-18-onderzoek-mijnhost.md`).

### 17.4 Datamodel in één oogopslag

- **Accounts:** `users` (naam, e-mail, Argon2id-wachtwoord, versleuteld TOTP-geheim), spatie-rollen
  (`hoofdadministrator`, `administrator`, `fiscaal_reviewer`, `advertentiemanager`, `auditor`;
  ADR-0019 §1). De status hoofdadministrator volgt uit een ondertekend **bestandsanker**, niet uit de
  databaserol; een administrator heeft een ondertekende aanstelling (`administrator_appointments`).
  Fiscaal goedkeuren en bevriezen is een eigen recht `fiscaal.goedkeuren` (besluit operator OP1),
  alleen toe te kennen aan rollen in het fiscale domein; voor de rol `administrator` stelt alleen de
  hoofdadministrator het in. **Een administrator kent nooit meer rechten toe dan zijn eigen rol op
  dat moment heeft:** heeft de rol `administrator` `fiscaal.goedkeuren` niet, dan kan een
  administrator de rol `fiscaal_reviewer` aan niemand toekennen en het recht voor geen enkele rol
  aanzetten; dat kan dan alleen de hoofdadministrator (besluit regisseur 18-10-2026). Evenmin
  **beheert** een administrator een account met een recht dat zijn eigen rol mist (geen e-mail
  wijzigen, reset, deblokkeren); een reset of e-mailwijziging gaat via een eenmalige link naar het
  adres van vóór de handeling, zodat de resetter het nieuwe wachtwoord of geheim nooit kent
  (`account_tokens`; `docs/LARAVEL-BACKEND.md` §7.1 en §8.1). Zet de hoofdadministrator
  `fiscaal.goedkeuren` uit voor de rol `administrator`, dan komt elk `fiscaal_reviewer`-account dat
  een administrator aanmaakte of die rol gaf **in de wacht** (inloggen wel, rechten niet) tot de
  hoofdadministrator het per account bevestigt; aanmaker en toekenner staan in `users.created_by` en
  `role_grants`, de wacht in `account_holds`. `fiscaal_reviewer` wordt pas na activatie door de
  eigenaar toegekend. Een account wordt zonder rol
  aangemaakt; elk account heeft precies één rol; een tweede rol wordt geweigerd. Het anker wordt
  offline ondertekend: de installer maakt een ankerverzoek, de hoofdadministrator ondertekent het
  buiten de server en uploadt het; tot dan geldt een **beperkte stand** waarin het hoofdaccount
  alleen kan inloggen, het ankerverzoek downloaden, het anker uploaden en uitloggen. Dezelfde
  beperkte stand geldt na een wijziging via de CLI met een passend ankerverzoekbestand; elke andere
  afwijking van het anker blokkeert het account. De installer sluit ook via `install.lock` in het
  bestandssysteem, ongeacht de database (`docs/LARAVEL-BACKEND.md` §8.4).
- **Audit:** `audit_events`, append-only met een MySQL-trigger die `UPDATE` en `DELETE` weigert, met
  een hashketen, **vast 7 jaar** bewaard (besluit Q6; andere logs en aggregaten via instellingen,
  `docs/LARAVEL-BACKEND.md` §9.3 en §17.5); alarmen per e-mail naar twee adressen bij verschillende
  providers (besluit Q18); mislukte en geweigerde pogingen worden per tijdvak samengevat
  (`audit_attempt_counters`, ADR-0019 §4), per IP-pseudoniem (IPv4 volledig, IPv6 per /64).
- **Fiscaal:** `sources`, `signals`, `changes`, `change_sets`, `publications`, `signing_keys`
  (alleen publieke sleutels).
- **Partner:** `partners`, `campaigns`, `campaign_variants`, `campaign_rules`,
  `campaign_placements`, `campaign_events`.
- **Telemetrie:** `telemetry_events` (zonder netwerk-hash), `telemetry_day_networks` (alleen tot de
  dagafsluiting, samengestelde primaire sleutel, niet in de databasedump; het dagzout staat niet in
  de database), `telemetry_day_cells`, `postbacks`, `partner_secrets`.
- **Later, niet gemigreerd in T11/T12:** gids (`reviews`, `review_replies`, `review_invitations`) en
  selfservice (`advertiser_profiles`, `campaign_budget_ledger` zonder saldo, `ad_clicks`;
  `feature_flags` met `selfservice_advertenties = false`).

**Geld** is `DECIMAL(18,4)`; een percentage is `DECIMAL(7,4)`. **Tijd** is UTC. **Geen PII** in de
partner- of telemetrietabellen; een test leest `information_schema.columns` en faalt op een kolom
die niet in de whitelist staat. Migraties zijn vooruit, idempotent waar mogelijk, nooit gewijzigd
na toepassing (MySQL heeft geen transactionele DDL).

### 17.5 Twee feeds, twee sleutels

| Feed | Formaat | Envelop | Sleutel | Inhoud |
|---|---|---|---|---|
| Fiscaal | `boekhoud-fiscale-feed/2` | `boekhoud-fiscale-feed-envelop/2` | Offline bij de reviewer; de server kent alleen publieke sleutels | Alleen goedgekeurde wijzigingen, met verplichte `ingangsdatum`, bron, status en `geldig_tot` |
| Partner | `boekhoud-partner-feed/1` | `boekhoud-partner-feed-envelop/1` | Aparte serversleutel buiten de webroot | Campagnes, varianten, regels, plaatsingen, `noodstop`, `geldig_tot` |

Ondertekend is `domeinlabel || 0x00 || sleutel_id || 0x00 || payload`: het domeinlabel van de
feed (`boekhoud-fiscale-feed/2` of `boekhoud-partner-feed/1`), de `sleutel_id` uit de envelop
(16 hex-tekens) en **precies de payload-bytes**; geen canonieke JSON (`docs/LARAVEL-BACKEND.md`
§12.1). De fiscale feed van formaat 2 is cumulatief met een stabiel `id` per wijziging en een vast
bewaarvenster (`retire_after = max(ingangsdatum, eerste publicatie) + 180 dagen`, bij een intrekking
`intrekmoment + 180 dagen`, voorstel); `Verouderd` betekent `nu > geldig_tot` en `max_leeftijd`
vervalt voor formaat 2. Formaat 1 (op de hosting ondertekend, ADR-0011 §3) bestaat alleen in test-
en fixturebuilds; de productierelease accepteert het niet en heeft een aparte sleutellijst per
formaat. De app weigert een onbekende envelop,
een onbekende `sleutel_id`, een ongeldige handtekening, een lager volgnummer, een verouderde feed
en een onbekend formaat. De fiscale privésleutel komt **nergens** op de server; de feed is hoogstens
**100 dagen** geldig en wordt **elke 3 maanden** ondertekend, met een herinnering ruim vóór verloop (besluit O5);
de operator is de reviewer en bewaart beide sleutels als herstelzin en/of QR-code, zonder fysieke drager als eis
(besluiten Q11 en Q16, `docs/LARAVEL-BACKEND.md` §13.6). De reviewer
gebruikt een Rust-CLI met Ed25519 en een sleutelbestand dat is versleuteld met AES-256-GCM via
`ring::aead` (willekeurige nonce van 12 bytes), met een sleutel per bestand via Argon2id (64 MiB,
t=3, p=4; `argon2` 0.6) en een nieuw zout van 16 bytes; de Associated Data heeft een vaste
byte-opbouw met een testvector (`docs/LARAVEL-BACKEND.md` §13.2). Dat zijn bestaande dependencies; er komt geen
nieuwe crate (besluit regisseur 18-10-2026, Q23). De partnerfeed wordt automatisch gepubliceerd na
een bevestigde wijziging en direct bij de noodstop. De noodstop aanzetten vraagt geen extra 2FA-stap
(besluit NOOD2FA); opheffen wel. Een melding gaat naar alle administrators, de hoofdadministrator
en de advertentiemanager; nogmaals aanzetten terwijl hij al aan staat, is idempotent en wordt
samengevat gelogd. Zolang de noodstop aan staat, is geen campagne aan te zetten en
heeft elke publicatie `noodstop: true` zonder campagnes.

### 17.6 Triggers en tips

De app bevat een **gesloten catalogus van 56 lokaal evalueerbare triggers** (T10 §15). Elke trigger
heeft een id, een Nederlandse naam, een exacte bron in de eigen administratie, een regel, een
frequentie en een cooldown. De **drempels** staan in de campagne in de feed, nooit in de app-code.
Een onbekende trigger-id maakt de regel ongeldig. Triggers die niet kunnen worden geëvalueerd
(personeelsregister, kostencategorieën, KOR-grens, sector, oprichtingsdatum, energie, verzekeringen,
pensioen, mobiliteit) staan als **“vereist nieuwe gegevens”** in de catalogus en worden niet
geschat.

De app toont hoogstens **één tip tegelijk** via `TipPromptKaart`, met het label **“Partneraanbod”**.
Een weggeklikte tip komt nooit terug; de gebruiker kan één partner blokkeren, alle tips uitzetten
(één klik, standaard aan) en een tip rapporteren. Alleen interne rollen zien tips; de rol
*Accountant (extern)*, *Auditor (extern)* en *Lezer/adviseur* nooit — afgedwongen via de
rechtenmatrix, niet alleen via de UI (P7).

### 17.7 Telemetrie, testen en fraude

- Telemetrie is **opt-in** (P1), met een **dagpseudoniem** in plaats van een vaste installatie-id, en
  zonder PII of bedrijfsgegevens. Zonder opt-in gaan alleen de anonieme dagtellingen (niveau 0,
  `docs/KLIKTELLING-FO.md`), de tiprapporten, de AI-keuze en de fouttelling mee, elk met een eigen
  schakelaar of zonder gegevens over de gebruiker.
- **Verzendmodel: het dagbericht** (besluiten BATCH-1 t/m BATCH-11, `docs/BESLUITEN.md` §57a,
  `docs/TELEMETRIE-DAGBERICHT-FO.md`). De app stuurt niets per gebeurtenis. De desktop telt lokaal in een
  versleuteld bestand (`dagteller.bin`, AES-256-GCM, `apps/desktop/src-tauri/src/dagteller.rs`) en een
  planner verstuurt hoogstens één geslaagd bericht per UTC-dag naar `POST /api/v1/dagbericht`
  (`DagberichtController`, `Dagbericht.php`, `server/backend`). Het bericht wordt in
  `crates/boekhoud-koppeling/src/dagbericht.rs` gebouwd en gaat vóór de verzending door de PII-poort
  (`pii_poort.rs`, `Berichtsoort::Dagbericht`). Wat niet kon worden verstuurd blijft bewaard en gaat later
  mee, met hetzelfde `batch_id` voor de ontdubbeling op de server; oudere dagen vouwt de app in de
  verzenddag (`waarvan_laat`). Een `400`/`422` blokkeert de verzending tot een andere appversie of zeven
  dagen; andere `4xx` en `429` geven een pauze. Zonder adres in de build (`BOEKHOUDER_DAGBERICHT_URL`,
  anders afgeleid van de telemetrie- of backendadres) verstuurt de app niets.
- **Contracttest Rust ↔ PHP.** `crates/boekhoud-koppeling/tests/dagbericht_fixtures.rs` laat de echte bouwer
  en de echte PII-poort de berichten in `fixtures/dagbericht` maken (`geldig/`, `ongeldig/`,
  `manifest.json`); `DagberichtContractTest` (`server/backend/tests/Feature`) post dezelfde bytes naar de
  echte route. Zo kan het contract niet stil uiteenlopen; een `422` op een geldige fixture is een
  contractverschil. Wat getest is en wat niet (MySQL, Windows-runtime): `VOORTGANG.md` §4.92.
- Rapportage pas boven de **k-anonimiteitsdrempel** (k = 10, besluit operator Q5), alleen **per dag** getoetst op
  dagpseudoniemen én netwerk-hashes, op de fijnste cel (dag × campagne × variant × partner ×
  plaatsing). Elk hoger niveau (campagne, partner, week, maand) is alleen de som van fijne dagcellen
  die zelf boven k zaten, zonder eigen toets. Daaronder, en voor dagen zonder events,
  “te weinig gegevens”. Dat is een drempel tegen toevallige herkenning, geen
  garantie tegen een aanvaller met veel netwerken (`docs/LARAVEL-BACKEND.md` §17.4 en §27.3).
- In T11/T12 kiest de app lokaal een variant met **gelijke gewichten**; de server publiceert **geen**
  posterior, gewichten of tellers (`docs/LARAVEL-BACKEND.md` §14.1). Het testen van tipontwerpen
  (bijvoorbeeld met geaggregeerde Thompson-sampling) is **Later**, met een eigen ontwerp en besluit.
- **Later, elk met een eigen ontwerp en besluit** (`docs/LARAVEL-BACKEND.md` §26): fraudesignalen (zonder device
  fingerprinting, dat niet wordt gebouwd zonder operatorbesluit, DPIA en eigen ontwerp), de partnergids (redactioneel
  plus aggregaten, recensies alleen door gebruikers van onze software, niet op het publieke internet, besluit Q3; de Omnibusregels worden door een jurist getoetst) en
  selfservice-advertenties (standaard uit; alleen testmodus, geen bewaard saldo).

### 17.8 Tests

PHPUnit, met de bestaande 221 tests van `server/fiscale-feed` als vertrekpunt. Verplicht:
auth-bypass, 2FA-verplichting, rol-escalatie (advertentiemanager ↔ fiscaal reviewer), CSRF,
SQL-injectie, rate limits, append-only auditlog, handtekening/volgnummer, geen fiscale privésleutel,
noodstop (aanzetten zonder extra stap, opheffen met †), geen bedrijfsgegevens, decimale bedragen,
k-anonimiteit per dag, samengevatte pogingen in het auditlog, postback-HMAC/replay en een
cross-taaltest met de Rust-client. Elke test moet falen als de code wegvalt; de mutaties worden in
het logboek vastgelegd. De status van deze tests is **ONTWERP**, niet “geslaagd”.

### 17.9 Open punten

Alle open punten van de backend, ook die uit de voormalige ADR-0017 t/m ADR-0021, staan met hun status
(OPEN of BESLOTEN met verwijzing) in [`docs/BACKEND-TAKEN.md`](docs/BACKEND-TAKEN.md). De besluiten zelf
staan in [`docs/BESLUITEN.md`](docs/BESLUITEN.md). `docs/LARAVEL-BACKEND.md` §22 (O1–O10) en §23 (Q1–Q23)
zijn daarop bijgewerkt (ronde 2 van de beslispagina, 18-10-2026).
Het dreigingsmodel staat in `docs/LARAVEL-BACKEND.md` §27.
T11 en T12 beginnen pas na goedkeuring van het ontwerp en, waar nodig, een operatorbesluit.

### 17.10 Publieke website (besluit WEB-1, 25-10-2026)

De publieke website hoort bij dezelfde Laravel-app (`server/backend`) en wordt in hetzelfde beheerpaneel onderhouden
(recht `website.beheren`, verse tweede factor, auditlog). Uitwerking: [`docs/WEBSITE-FO.md`](docs/WEBSITE-FO.md).

| Onderdeel | Keuze |
|---|---|
| Sjablonen | Blade (`resources/views/website`), eigen layout; het beheer houdt zijn eigen opmaak |
| Opmaak | Tailwind CSS 4.3.3 via Vite 7.3.7 en `laravel-vite-plugin` 2.1.0 (zelfde versies als `apps/web`); build naar `public/build` (niet in git) |
| Animatie | three.js 0.186.0, dynamisch geladen zodra het canvas in beeld komt; stilstaand bij `prefers-reduced-motion` |
| Lettertype | Inter Variable, zelf gehost (`@fontsource-variable/inter`) |
| Inhoud | Tabellen `website_paginas`, `website_functies`, `website_downloads`, `website_contactberichten` (migraties `2026_10_25_*`); Markdown zonder ruwe HTML |
| Beveiliging | Leespagina's zonder sessie (middlewaregroep `website`), CSP zonder inline script of stijl, contactformulier met limiet per netwerk |
| Werkruimte | `server/backend` is lid van de pnpm-werkruimte (`@boekhouder/backend`): `pnpm -r typecheck/lint/test/build` neemt de website mee |

---

*Einde technisch ontwerp. Zie ook: `FUNCTIONEEL-DESIGN.md`, `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md`,
`VOORTGANG.md`, `docs/LARAVEL-BACKEND.md` en `docs/adr/ADR-0018-partnerfeed-triggers-en-telemetrie.md`.*
## 18. Chatdienst Hub (Laravel)

Sinds het besluit van de operator van 19-10-2026 (`docs/BESLUITEN.md` CHAT-1) hoort de chatdienst
**Hub** bij het product: privéberichten tussen twee leden en geplande discussieruimtes.

| Onderdeel | Keuze | Stand |
|---|---|---|
| Server | `server/chat`: Laravel `^12.0` (PHP `^8.2`), Sanctum voor tokens, Reverb voor realtime, web push (VAPID) | Zie `server/chat/README.md`; niet op de hosting getest |
| Client | `packages/chat-client`, gedeeld door web/desktop (`apps/web/src/gemeenschap`) en mobiel (`apps/mobiel/src/Gemeenschap.tsx`) | Vitest in `packages/chat-client` |
| Ontwerp | Er is nog **geen** functioneel ontwerp in `FUNCTIONEEL-DESIGN.md` (§0.7 D10) | Open punt in `VOORTGANG.md` |
| Boekhoudassistent | Besluit ASSIST-1 (20-10-2026): `server/chat/app/Services/Assistant/` met Claude via de officiële Anthropic PHP-SDK (`anthropic-ai/sdk` ^0.61, vaste host `api.anthropic.com`, adaptief denken, effort `low`, server-side terugval bij een weigering voor Opus/Sonnet 5.5, één herhaalpoging, time-out 40 s per poging, OpenTelemetry uit). Sleutels versleuteld met de `encrypted`-cast; maandlimiet met een voorwaardelijke update (`assistant_usage`); context uit een vaste lijst. Acties (ASSIST-2, 23-10-2026): `AssistantActions` (vaste lijst, strikte validatie), tabel `assistant_actions` met versleutelde argumenten en eenmalige levensloop, hulpmiddelen alleen bij vier open sloten, uitvoering client-side via de DataPort (`ActieKaart.tsx`, `assistentActies.ts`). Functioneel: `FUNCTIONEEL-DESIGN.md` §5.19.11 | PHPUnit `AssistantTest`, `AssistantActionsTest` en `AnthropicModelClientTest` (op HTTP-niveau, zonder netwerk); niet live getest met een echte sleutel |

**Levenscyclus (Chapter 7).** `server/backend` gebruikt Laravel 13; de chatdienst Laravel 12. Laravel 12
krijgt volgens het ondersteuningsbeleid van Laravel minder lang beveiligingsupdates dan 13
(<https://laravel.com/docs/12.x/releases>; de precieze einddatum is in deze sessie niet opgehaald en
blijft `ONBEKEND`). Status: `NEEDS_MONITORING`; een overstap naar dezelfde versie als `server/backend`
is een voorstel, geen besluit.

## 19. Werkbonplanning en live volgen (WERKBON-ROUTE-1 t/m 18)

Ontwerp: [`docs/WERKBON-ROUTEPLANNING-FO.md`](docs/WERKBON-ROUTEPLANNING-FO.md). Status `ONTWERP`; de
routekern `packages/route` is gebouwd en getest (15 tests) en de beveiligde cloudplanning-API
(migraties 939/940, lijst, detail, aanmaken, wijzigen en status) is gebouwd en getest (8 featuretests,
176 asserties; `MigreerTest` 10/10 en `TenantGrensTest` 20/20). De publieke pagina, de e-mailcode, de
afspraakmail, de schermen, de mobiele device grant en de volledige export zijn nog niet gebouwd. Dit
hoofdstuk legt alleen de technische grens vast.

| Laag | Keuze |
|---|---|
| Planningsopslag | Cloud-first in `server/cloud` met eigen migraties onder `server/cloud/migrations/cloud/mysql`; elke tabel heeft `praktijk_id` en `administratie_id` en staat in `TenantGrens::TENANTTABELLEN`. |
| Financiële werkbon | Blijft lokaal in SQLite/MySQL; de cloud bewaart alleen het werkbonnummer als verwijzing, geen regels, prijzen, btw, foto's of handtekening. |
| Route en ETA | Berekend op de client in `packages/route` (pure TypeScript, deterministisch, zonder netwerk); de cloud rekent niet (SA-REKEN-1) en bewaart alleen de volgorde, status, ETA en het resterende aantal. |
| Kaart | Nieuw gedeeld component `Routekaart` in `packages/ui` met Leaflet en OSM-tegels; tegel-URL en attributie zijn operatorinstellingen (https, allowlist); altijd een tekstalternatief. |
| Geocoding | PDOK Locatieserver (standaard) of Nominatim, op de client; de coördinaten blijven in het geheugen en komen niet in de cloud. |
| Locatie | De exacte locatie verlaat het toestel niet. De client stuurt een geohash-6; de cloud accepteert geen coördinaten, rondt zo nodig af en bewaart geen historie. De ETA is een bereik van minimaal 15 minuten. |
| Publieke pagina | Aparte entry `apps/web/volg.html`; het token staat in het fragment en gaat in de POST-body naar de cloud-API; de klant vraagt een e-mailcode. Geen backend, geen account. Eigen `noindex`, `no-store`, `Referrer-Policy` en CSP. |
| E-mail | Eigen planningsmailer met een vaste server-side template en een smalle uitzondering (WERKBON-ROUTE-1/15): automatisch na één publicatieactie, alleen afspraaknotificaties, geen automatische herhaling, exacte bytes/hash. |
| Mobiel | Bestaande device grant/DPoP-route voor plannen, publiceren, status en in-/uitchecken; de telefoon boekt nog steeds niets en krijgt geen financiële werkbonroute (WERKBON-ROUTE-11/16). |
| Rechten | *Werkbonnen* L/S met de scope *alleen eigen bezoeken*; de cloud ondersteunt die scope; geen nieuwe rechtenmodule (WERKBON-ROUTE-13). |
| Bewaren | Tracking 24 uur na het bezoek (1–72), bezoek-PII 30 dagen (7–365), e-maillog 30 dagen, **planningsaudit 90 dagen** (pseudoniem of weg), financiële audit 7 jaar (WERKBON-ROUTE-17). |
| Export | De cloudplanning gaat mee in de bestaande volledige export en is als apart bestand te exporteren (WERKBON-ROUTE-18). |

**Nog te toetsen vóór de cloud- en UI-bouw:** de sceptische review van §0.9.7 (nieuwe cloudtabellen,
publieke API, locatie en device grant), de CORS- en rate-limit-eigenschappen van PDOK, de lifecycle
van Leaflet, de tegelprovider voor productie, de Stitch-ontwerpen en de DPIA/medezeggenschap voor het
volgen van een medewerker (buiten de repository, D11). De routekern is al gebouwd en getest; zonder
deze toetsen geen cloud- of UI-bouw.
