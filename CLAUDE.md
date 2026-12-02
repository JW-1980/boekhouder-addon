# Boekhouder v3 — Engineering Standard (`CLAUDE.md`)

Deze standaard is **uitsluitend geldig voor deze repository**: Nederlandse boekhoudsoftware, met documentatie,
seed-data en de implementatie (Rust, TypeScript, Tauri, PHP-servers). Zij bevat **alle** regels, verboden,
workflows, beslisregels, classificaties en completion-criteria van dit project.

**Geldigheidsgrens.** Deze standaard geldt voor alle bestanden in deze repository en voor alle
werkzaamheden eraan. Zij bevat **geen** verwijzingen naar andere projecten, repositories of
externe beleidsdocumenten.

**Precedence principle:** elk hoofdstuk is gelijktijdig bindend. Waar twee regels overlappen,
**geldt de strakkere regel**; juistheid en gedragsequivalentie gaan vóór beknoptheid.

**Waar de waarheid ligt** (bij twijfel raadplegen in deze volgorde):

| Vraag | Bron |
|---|---|
| Wat *doet* het product, en waarom? | [`FUNCTIONEEL-DESIGN.md`](FUNCTIONEEL-DESIGN.md) |
| Wat is *besloten* en waarom? | [`docs/BESLUITEN.md`](docs/BESLUITEN.md) (besluiten van de operator) en §0.4; open punten van de backend in [`docs/BACKEND-TAKEN.md`](docs/BACKEND-TAKEN.md). [`docs/adr/`](docs/adr/README.md) is alleen achtergrond (F169) |
| Hoe is het *gebouwd*? | [`TECHNIEK-ONTWERP.md`](TECHNIEK-ONTWERP.md) |
| Waar staat de voortgang en de stand per onderdeel? | [`VOORTGANG.md`](VOORTGANG.md) (kop *Stand per onderdeel*) |
| Wat mag de AI wel en niet? | [`ai/AGENTEN.md`](ai/AGENTEN.md), [`ai/modellen.md`](ai/modellen.md), §0.4 (rij *Promptlaag*) |
| Wat genereert het product? | [`GENERATIE-CATALOGUS.md`](GENERATIE-CATALOGUS.md) |
| Hoe ziet de interface eruit? | [`ui-ux/UI-UX-ONTWERPSPECIFICATIE.md`](ui-ux/UI-UX-ONTWERPSPECIFICATIE.md) |
| Hoe ziet een component eruit, welke toestanden en props heeft hij? | [`docs/COMPONENTEN.md`](docs/COMPONENTEN.md) en de visuele catalogus [`docs/componenten.html`](docs/componenten.html) |
| Welk ontwerpsysteem (kleuren, typografie, tokens)? | [`design/DESIGN.md`](design/DESIGN.md) |
| Regels voor de code? | [`docs/ONTWIKKELING.md`](docs/ONTWIKKELING.md) |
| Hoe gebruik, beheer of ontwikkel ik het, per onderdeel? | [`docs/handleiding/README.md`](docs/handleiding/README.md) (uit de code geschreven; bij verschil wint de code) |

**Dit bestand is de enige policy-bron in deze repository.** Sinds 17-10-2026 (besluit operator)
heet het `CLAUDE.md`. `AGENTS.md` is een korte verwijzing naar dit bestand (besluit operator 09-11-2026 POL-3,
vervangt POL-1); wie `AGENTS.md` leest, leest daarna dit bestand volledig.
Er is geen `docs/policies/`-map; een policy-voorstel gaat volgens Chapter 11 in een PR tegen dit bestand.

---

# CHAPTER 0 — DEZE REPOSITORY

## 0.1 Wat dit project is

Nederlandse boekhoudsoftware met feature parity tegenover negen marktleiders (e-Boekhouden.nl,
SnelStart, Exact Online, Twinfield, Jorrt, Rompslomp, MoneyMonk, Moneybird, AFAS SB+).

Drie onderscheidende eigenschappen die het ontwerp bepalen:

1. **Nederlandstalig en NL-conform.** De gebruikersinterface is 100% Nederlands. De fiscale logica
   volgt de Nederlandse wetgeving (BW Boek 2 Titel 9, BTW, KOR, ICP, OSS, SBR/XBRL, bewaarplicht).
2. **Local-first, twee clients.** Zelfde programma in de browser én als native Windows-app
   (Windows 10+), met lokale opslag en optionele cloudsync.
3. **AI die onlast, niet die boekt.** Lokaal model (Gemma), OCR/visie en Open Banking leveren het
   werk aan; de rekenkern beslist en een mens keurt.

## 0.2 Onderdelen

`origin` is `github.com/JW-1980/boekhouderv3`; elke sprint wordt via een pull request in `main` gemerged. Deze tabel
zegt alleen *wat* een onderdeel is. De stand (wat gebouwd is, wat niet, testuitkomsten met datum en omgeving) staat in
`VOORTGANG.md` onder de kop *Stand per onderdeel (verplaatst uit CLAUDE.md §0.2, 09-11-2026)* en in de latere
leveringen daar. **Een test-, build- of runtimestatus wordt alleen gemeld na uitvoering in de huidige sessie (§6.2)**;
wat nog niet bestaat heeft de status `ONTWERP` en wordt niet als bestaand gerapporteerd.

| Onderdeel | Pad | Wat het is | Stand |
|---|---|---|---|
| Rekenkern | `crates/boekhoud-core` | Geld, btw-codes en -tarieven met geldigheidsdatum, grootboek, perioden, verkoop, inkoop, activa, btw-aangifte, balans, W&V en jaarafsluiting | zie `VOORTGANG.md` |
| WebAssembly-brug | `crates/boekhoud-wasm` | Dunne WebAssembly-laag rond de rekenkern voor berekeningen in de browser (WASM-1) | zie `VOORTGANG.md` |
| Applicatielaag | `crates/boekhoud-app` | Use-cases van de app op de rekenkern en de opslag, met rechten en audit | zie `VOORTGANG.md` |
| Opslag | `crates/boekhoud-infra` | SQLite/SQLCipher en MySQL, migraties, tenantlaag, relay- en syncopslag | zie `VOORTGANG.md` |
| Desktop en web | `apps/desktop`, `apps/web`, `packages/*` | Tauri-desktop en React-webclient met gedeelde componenten, contracten, vergrendelen en weergave | zie `VOORTGANG.md` |
| Mobiele metgezel | `apps/mobiel`, `crates/boekhoud-koppeling` | Android-app voor scannen, koppelen, TOTP en chat; boekt niets | zie `VOORTGANG.md` |
| AI | `crates/boekhoud-ai` | AI-adapters, lokale AI via een gevonden Ollama (na keuze) of anders de eigen llama.cpp-crate (in-process), en bijwerken van modellen; alleen voorstellen | zie `VOORTGANG.md` |
| OCR | `crates/boekhoud-ocr` | Windows-OCR met regelgebaseerde extractie en de letterlijkheidsregel | zie `VOORTGANG.md` |
| PDF-brug | `crates/boekhoud-pdfbrug` | De geïsoleerde WebView2 `PrintToPdf`-aanroep (SB-38/PDF-BRUG-1); naast `boekhoud-cng` de enige crate met een controleerbare unsafe-uitzondering | zie `VOORTGANG.md` |
| Bank | `crates/boekhoud-bank`, `crates/boekhoud-bankmap`, `crates/boekhoud-openbanking` | Afschriftimport (CAMT, MT940/942, CSV), bewaking van de downloadmap en open banking met de eigen API-sleutel | zie `VOORTGANG.md` |
| Uitwisseling | `crates/boekhoud-uitwisseling` | Overstap en export: XAF 4.0 lezen en exporteren, XAF 3.2 in de wizard, XLSX-export, spreadsheet en document met kolomkoppeling en AI | zie `VOORTGANG.md` |
| E-factuur | `crates/boekhoud-efactuur` | UBL 2.1 / Peppol BIS 3.0 maken als download en ontvangen UBL-inkoopfacturen inlezen als concept; geen Peppol-verzending | zie `VOORTGANG.md` |
| Peppol | `crates/boekhoud-peppol` | Verbinding met het Peppol-toegangspunt van de gebruiker (Storecove of e-invoice.be) met de eigen API-sleutel (P-02): factuur laten bezorgen, bezorgbewijs, inkomende facturen en ontvanger opzoeken; de app is zelf geen toegangspunt en verzenden blijft menselijk (I7) | zie `VOORTGANG.md` |
| VIES | `crates/boekhoud-vies` | Controle van een btw-id bij de EU-dienst, alleen op verzoek | zie `VOORTGANG.md` |
| Indiening | `crates/boekhoud-indiening` | Transportlaag voor indienen bij de Belastingdienst, de KvK of een derde partij; verzenden blijft menselijk (I7) | zie `VOORTGANG.md` |
| Salaris | `crates/boekhoud-loon`, `data/loon/` | Loonheffingsrekenkern met officiële tabellen en de salarisadministratie in de app (verloning, loonstroken, loonaangifte, ook de DGA) | zie `VOORTGANG.md` |
| Bedrijfsvoering | `crates/boekhoud-bedrijfsvoering` | CRM, abonnementen, inkooporders met drie-wegcontrole, voorraad met FIFO en gemiddelde kostprijs en verdere modules | zie `VOORTGANG.md` |
| Koersen | `crates/boekhoud-koersen` | Koersbronnen voor beleggingen; haalt alleen koersen op | zie `VOORTGANG.md` |
| Digitaal dossier | `server/cloud`, `apps/web` | Documenten veilig delen tussen professional en klant (DOSSIER-1 t/m DOSSIER-20) | zie `VOORTGANG.md` |
| Cloudbinding | `apps/web`, `crates/boekhoud-app` | Scherm *Instellingen → Cloudbinding*: een lokale werkomgeving aan een cloudwerkomgeving koppelen; sync staat uit | zie `VOORTGANG.md` |
| Sync | `crates/boekhoud-sync` | Protocolkern van de end-to-end-versleutelde sync (CS-1/CS-3) | zie `VOORTGANG.md` |
| Cloud-API | `server/cloud`, `server/shared`, `crates/boekhoud-cloud-api` | Cloud-API voor de boekhouding met een account (PHP); de Rust-crate is referentie- en testimplementatie | zie `VOORTGANG.md` |
| Relay | — | **Verwijderd** (RELAY-REMOVED-1, 28-11-2026): de relayserver, de relaycrate, de relaymigraties en de relayclient zijn weg. Sync is niet beschikbaar; de lokale boekhouding en de directe cloud-API (account, herstel, reset) blijven. | verwijderd |
| Koppeldienst | `server/koppel` | Plain-PHP-dienst die koppelcodes en versleutelde pakketten bemiddelt | zie `VOORTGANG.md` |
| Centrale backend | `server/backend` | Laravel: fiscale feed, partnerbeheer, telemetrie, dagberichten en de publieke website; auth hub voor aanmelden met Firebase en passkeys (FIREBASE-2, standaard uit) | zie `VOORTGANG.md` |
| Hub | `server/chat`, `packages/chat-client` | Chat, boekhoudassistent, organisaties en Experthulp | zie `VOORTGANG.md` |
| TURN | `server/turn` | Inrichtingsvoorbeeld en uitrolkit voor een eigen TURN-server (coturn) voor Experthulp; op deze machine geen draaiende dienst | zie `VOORTGANG.md` |
| Fiscale feed | `server/fiscale-feed`, `crates/boekhoud-bronwacht` | Bronwachter voor fiscale wijzigingen en de ondertekende fiscale feed | zie `VOORTGANG.md` |
| Updates | `crates/boekhoud-update`, `crates/boekhoud-updateserver` | Updatebeslissing en update-server voor de Tauri-updater | zie `VOORTGANG.md` |
| Uitbreidingen en MCP | `crates/boekhoud-plugin`, `crates/boekhoud-plugin-host`, `crates/boekhoud-mcp`, `crates/boekhoud-mcp-client`, `crates/boekhoud-recensiebewijs` (eigen workspace), `sdk/bh-plugin`, `docs/ontwikkelaars/` | Pluginbestuur (manifest, rechten), de host (verificatieketting, wasmtime-uitvoering, opslag; slice), de lokale MCP-server, de MCP-client voor connectoren uit de gids (prototype zonder aanroeper), het recensiebewijs (RFC 9474), de CLI `bh-plugin` en de ontwikkelaarsdocumentatie; register, uitgeversportaal en beoordelingspaneel staan in `server/backend` (functievlag `uitgeversportaal`, sinds besluit BESL-PLT-7 standaard aan via migratie `2026_11_23_100000_zet_uitgeversportaal_aan`) | zie `VOORTGANG.md` |
| Verkoopkanalen | `crates/boekhoud-verkoopkanaal` | Koppelingskader en connectors voor webshops en betaaldiensten | zie `VOORTGANG.md` |
| Overige crates | `crates/boekhoud-fouten`, `boekhoud-btw-contract`, `boekhoud-hardwaretest`, `boekhoud-spraak`, `boekhoud-ccv` | Foutcatalogus en fouttelemetrie, JSON-contract van btw-aangifte en ICP, hardwaretest voor lokale modellen, lokale spraakherkenning voor Experthulp, CCV-terminalclient zonder opslag (POS-CCV-1/2) | zie `VOORTGANG.md` |
| Gereedschap | `tools/` | Controles, generatoren en sondes (onder meer `tools/stitch`, `tools/controleer-administratie.mjs`) | zie `VOORTGANG.md` |
| Windows-brug | `apps/desktop-bridge` | **Niet gebouwd** | geen map |

## 0.3 Repository-structuur

```
boekhouderv3/
├── CLAUDE.md                  ← deze standaard (enige policy-bron)
├── AGENTS.md                  ← korte verwijzing naar CLAUDE.md (POL-3)
├── FUNCTIONEEL-DESIGN.md      ← functioneel ontwerp
├── TECHNIEK-ONTWERP.md        ← talen, architectuur, tests, tools
├── GENERATIE-CATALOGUS.md     ← generatiefuncties met verantwoordelijke
├── USER-STORIES.md            ← stories, epics, acceptatiecriteria
├── VOORTGANG.md               ← voortgangsadministratie en stand per onderdeel
├── ai/                        ← modelkeuze, AI-agents, onboarding, prompts en evalsets
├── apps/                      ← desktop (Tauri), web (React), mobiel (Android-metgezel)
├── crates/                    ← Rust-workspace (rekenkern, app, opslag en overige crates)
├── data/                      ← seed-data (CSV) met README en onderhoudsregels
├── design/                    ← ontwerpsysteem, ontwerpregister (REVIEW.md), ontwerpen en Stitch-historie
├── docs/                      ← besluiten, ontwerpen, handleiding, ontwikkeling; adr/ is achtergrond
├── fixtures/                  ← testbestanden voor migratie, import en pariteit
├── migrations/                ← sqlite, mysql, relay-register (accountregister van de Rust-referentiecloud-API)
├── packages/                  ← gedeelde TypeScript-pakketten
├── server/                    ← backend, chat, cloud, fiscale-feed, koppel, shared, turn (coturn/uitrolkit, geen PHP)
├── tools/                     ← controles, generatoren en sondes
└── ui-ux/                     ← UI/UX-ontwerpspecificatie
```

Nog niet aanwezig: `apps/desktop-bridge`. De mobiele app heeft geen boekhoudkern; haar schrijfacties lopen via ondertekende routes naar de bestaande use-cases op de computer, met rechtencontrole en audit (MOB-50-8).

## 0.4 Vastgelegde technische keuzes

**Termen in het product (besluit operator 09-11-2026, NAAM-1 t/m NAAM-4 in `docs/BESLUITEN.md` §110a).** In alle zichtbare tekst heet de tenant (klantgrens met administraties, leden, rollen en cloudkoppeling) **Werkomgeving** (in de code: `praktijk`/tenant; identifiers als `praktijk_id`, `Praktijk`, `TenantContext`, tabel `praktijk` en migratie 180 blijven) en de chatdienst **Hub** (in de code: `chat`, voorheen Gemeenschap; `server/chat`, `apps/web/src/gemeenschap` en `PRIVACY-GEMEENSCHAP.md` behouden hun naam). De accountantsmodus heet **werkomgevingsmodus**. Besluit-ID's, bestandsnamen en verwijzingen naar `docs/BESLUITEN.md` blijven ongewijzigd.

Deze keuzes gelden en zijn **geen openstaande vragen**. Een wijziging volgt §0.7 D4. Per rij staat alleen de geldende
keuze; de volledige tekst en de herkomst staan in de genoemde besluiten in `docs/BESLUITEN.md`, en de volledige tekst
van deze tabel vóór 09-11-2026 staat bij besluit POL-HERZ-1 (§116 daar). Waar een rij hier zwijgt, blijft die
eerdere tekst bindend. `docs/adr/` bevat de vervallen ADR's en is alleen achtergrond (F169).

| Onderwerp | Keuze | Besluiten |
|---|---|---|
| Boekhoudkern | Rust, gedeeld via WebAssembly | F169 (achtergrond) |
| Clouddatabase | MySQL 8.4 of MariaDB 11.8 (InnoDB, `DECIMAL`); MariaDB 11.8 (`11.8.9-MariaDB-cll-lve`) is de productiedatabase op de hosting. De migratiebestanden blijven MySQL 8-SQL en worden nooit gewijzigd; de migratierunner vertaalt ze op MariaDB (`dialect.rs`, `Dialect.php`), bevroren in `dialect_vertaling.sha256`; een bevroren regel verandert alleen met een besluit van de operator (MARIADB-8); de poorten van §6.3 draaien op MySQL 8.4 en MariaDB 11.8. MariaDB 10.11 is hooguit een extra testdoel | MARIADB-1 t/m MARIADB-9 (MARIADB-9 vervangt de productieversie 10.11 van MARIADB-1; MARIADB-8 wijzigt MARIADB-6), SEC-CLOUD-9 (trekt DB-MARIADB-1 t/m DB-MARIADB-3 in); voorheen alleen MySQL 8.4 (F169, achtergrond) |
| Sync | Met een account synchroniseert de desktop met de cloud-API (PHP/Laravel op de webhosting); ook die route wordt end-to-end versleuteld (CS-1, CS-3; OPSLAG-B6), de server rekent niet; de exacte vergelijkingen van SA-24/SA-24-GRENS en SA-55 doet zij alleen voor de schrijfroutes in de browser voor een administratie zonder sync (SC-9); voor gesynchroniseerde gegevens doet de schrijvende client ze en rekent elke client na (SYNC-CIPHER-1, SA-NATREK-1); desktop en browser werken volgens dezelfde besluiten, rechten en rekenregels. Zonder account alleen lokaal en geen sync; **vóór productie staan de syncpoort en de cloudsync standaard aan** (SYNC-AAN-1, 02-12-2026, vervangt het "standaard uit" van dit besluit en de dichte poort van SYNC-CIPHER-2/-3: `Syncpoort` laat alleen de "staat uit"-weigering vallen, `CLOUD_SYNC_AAN`, standaard aan, kan haar dichtzetten, en met `CLOUD_PRODUCTIE` blijft zij dicht), terwijl de eis dat elke payload ciphertext is (SYNC-CIPHER-1, OPSLAG-B6; de server weigert elke andere versie dan de versleutelde mutatie) en de DPoP-, grant- en tenantcontroles blijven gelden; productie (echte klantgegevens) vraagt nog steeds DPIA, verwerkersovereenkomsten, hosting en een bewezen herstel- en verwijderingstest. De relay `server/relay` (CLOUD-2) is op 28-11-2026 **verwijderd** (RELAY-REMOVED-1); er komt geen eigen relay en de oude relaysyncpaden bestaan niet meer. Wel komt er een **eigen server**: de gebruiker kan de cloud-API met de webclient gratis op zijn eigen hosting zetten, met een account bij die server zelf en met E2E als harde voorwaarde; een dienst van ons volgt later en alleen als versleuteld synchronisatiepunt (ES-B1 t/m ES-B9; status `ONTWERP`, `docs/EIGEN-SERVER-FO.md`) | CS-BESLUIT, CLOUD-1, CLOUD-2, MT-1, INT-M1, INT-M8, SYNC-ACCOUNT-1/2/3, OPSLAG-B6, SA-1-A, SA-24, SA-24-GRENS, SA-55, SA-NATREK-1, SC-4, SC-9, SYNC-CIPHER-1, POL-SC9, GELIJK-1 t/m GELIJK-4, RELAY-UIT-1, EIGEN-RELAY-1/2, ES-B1 t/m ES-B9, SYNC-AAN-1 |
| Desktop-shell | Tauri 2 (niet Electron) | F169 (achtergrond) |
| Mobiele metgezel | Tauri 2 (Android) + Kotlin-brug + ML Kit; geen boekhoudkern op de telefoon; koppeling met QR en eenmalig token, ECDSA P-256 in de Keystore, vastgezet TLS en ondertekende verzoeken; OCR met ML Kit Document Scanner + Text Recognition v2 op het toestel. AI op de telefoon is besloten en nog `ONTWERP`; engine, modellen en functies zijn niet besloten (AI-MOBIEL-1) | F169 (achtergrond), AI-MOBIEL-1 |
| Webclient | React 19 + Vite 7 + TypeScript | F169 (achtergrond) |
| Multi-tenancy | Gedeeld schema met verplichte tenantsleutel (de werkomgeving); hoogstens vier productiedatabases (boekhouding, relay, backend, chat); verdediging in lagen volgens MT-4. Een query zonder tenantvoorwaarde is een defect | MT-1 t/m MT-9, MT-21 |
| PDF | Chromium-print, één opmaakbron; uitzondering: advertentiefacturen van `server/backend` met dompdf | ADV-PDF |
| Promptlaag | Bibliotheek als code + JSON-schema-uitvoer | F169 (achtergrond) |
| Windows-brug | .NET 8, alleen scanners/kassa/printers/credentials | F169 (achtergrond) |
| Centrale backend | Laravel met PHPUnit, rollen via `spatie/laravel-permission` + Gates/Policies, verplichte TOTP **voor beheerders** (guard `web`); fiscale feed offline ondertekend (Ed25519, sleutel niet op de server); rollen volgens `docs/LARAVEL-BACKEND.md` §8–§9; ook de publieke website. De accounts en klassieke aanmeldmethoden staan bij **Firebase Authentication** (FIREBASE-1, vervangt de OIDC-federatie met Passport van ACCOUNT-7); de backend wordt de **auth hub** van het onderdeel `jw-1980/passkey`: passkeys voor Firebase-gebruikers, Firebase custom tokens en de desktopoverdracht, achter `FIREBASE_INLOG` en de functievlag `firebase_inlog` (FIREBASE-2), voor Hub, samenwerkingsportaal en daarna de cloud; elke dienst wisselt het Firebase ID-token in voor een eigen sessie. De tweede factor is optioneel zonder cloudlidmaatschap en verplicht met een cloudlidmaatschap en voor elke cloudsessie; een passkey met gebruikersverificatie telt als tweede factor; wachtwoorden worden gecontroleerd via de Pwned Passwords-range-API (vijf tekens van de SHA-1; onder Firebase nog niet afdwingbaar op de server, open vraag V4 van FIREBASE-1). De sleutel van het Firebase-service account staat alleen op de server, buiten de webroot. De cloud stapt pas over na een tweede slot op elk cloudverzoek. Status `ONTWERP` met een eerste bouwstap (`docs/FIREBASE-INLOG-FO.md`, `docs/CENTRALE-INLOG-ONTWERP.md`) | ACC19, WEB-1, ACCOUNT-2 t/m ACCOUNT-23, FIREBASE-1 t/m FIREBASE-4 |
| AI-runtime | Windows-native AI eerst (Windows-OCR `nl-NL`), Gemma via een **Ollama die al op de computer draait** (na een expliciete keuze, als eerste kandidaat, alleen-lezen en nooit geïnstalleerd, bijgewerkt of beheerd) of anders de **eigen llama.cpp-engine (in-process crate `boekhoud-llama`)**; daarnaast vrije keuze uit internet-AI (Europees, Eigen sleutel, Gratis, DeepSeek via de proxy) met meerdere aanbieders en een keuze per functie, voor elke functie en elke gegevensklasse: geen functie is beperkt tot lokale, Europese of eigen-sleutelmodellen (alleen AI). De app toont waar de dienst draait (land of regio en aanbieder, of "Locatie onbekend") en de gebruiker beslist, met toestemming per functie, vastlegging van elke prompt (AI-ZICHT-1) en pseudonimisering via internet; alles werkt zonder AI. **De webclient heeft geen lokale engine: geen GGUF, Ollama of modeldownload; daar gaat AI uitsluitend naar een aanbieder via een API (WEB-AI-1).** Een AI-taak wordt begrensd door een tokenbudget per functie, binnen het contextvenster van het model (AI-BUDGET-1), niet door een tekentelling. De proxy in `server/chat` alleen voor toegestane taken, voor K2, K3 en K4, met pseudonimisering vóór verzending bij K3 en hoger, een vaste lijst van toegestane variabelen per taak op de server en zonder opslag van inhoud; K4 volgt O-12 (AI-PROXY-VRIJ-1, vervangt de technische uitzondering "alleen K2" van AI-VRIJ-1) | AI-B1, AI-B10, AI-VERDELING-1, AI-SJABLOON-1, AI-VRIJ-1, AI-LLAMA-1, AI-LLAMA-2, AI-LLAMA-3, AI-BUDGET-1, AI-SPIEGEL-1, AI-SPIEGEL-2, AI-PROXY-VRIJ-1, SEC-AUDIT-12-3 |
| Spraakherkenning (desktop) | sherpa-onnx als **shared bibliotheek**. De DLL's worden **niet** met de app meegeleverd: het motorarchief en het Parakeet-model worden samen gedownload wanneer de transcriptie van Experthulp voor het eerst nodig is, met één voortgang, annuleren en hervatten (SPRAAK-3). Het archief komt van `cdn.apparat.nl` met de officiële GitHub-release als terugval; grootte en SHA-256 staan in de app gecompileerd, het wordt in de app uitgepakt en elke DLL wordt gecontroleerd (SPRAAK-2). De herkenner draait in een eigen kindproces naast de DLL's; er is geen `unsafe`, `PATH` of werkmap nodig. `vendor/sherpa-onnx/` is alleen bouwinvoer. De browser gebruikt `onnxruntime-web` en `parakeet.js` uit de vastgezette npm-workspace, met dezelfde model-hashes | SPRAAK-1 (motorclausule vervangen door SPRAAK-3), SPRAAK-2, SPRAAK-3, EXP-3 |
| OCR-regel desktop | Elk bedrag dat een model uit de tekst haalt, staat **letterlijk** in de OCR-tekst en het totaal klopt in de rekenkern; anders *Hulp nodig* | F169 (achtergrond) |
| Updates | Geen stille automatische installatie; **de app en de lokale modellen** bijwerken vanuit de GUI na een klik, hoogstens één stille controle per dag; de AI-engine (llama.cpp) gaat mee met de app en wordt niet apart gedownload; Tauri-updater met minisign, privésleutel offline bij de operator | UPD-1, UPD-2, AI-LLAMA-1, AI-SPIEGEL-1 |
| Gegevens naar de backend | De app beoordeelt campagnes lokaal; de backend krijgt **geen** bedrijfsgegevens. Webhooks van derden komen niet bij onze backend (een uitbreiding declareert een eigen `wekbron`). Uitzonderingen alleen zoals besloten: ASSIST-1, AI-B1, MC-B3, STITCH-BYOK-1, EXP-3, de versleutelde postbus van het pluginplatform (PLT-B3), DOSSIER-1, de kennisvragen aan de fiscale kennisbank op de server, zonder opslag van de vraagtekst (KENNIS-5), en de identiteitsgegevens van de centrale inlog (gebruikersnaam, naam, factoren en de keyed blinde e-mailindex) met het signaal *cloudrechten* van de cloud aan de identiteitsdienst, zonder boekhoudinhoud (ACCOUNT-2 t/m ACCOUNT-20); het **aangiftebericht** (btw-aangifte, opgaaf ICP) dat de gebruiker na bevestiging (I7) via de dienst van de operator `server/intermediair` bij Digipoort laat aanleveren, zonder dat die dienst het rekent, wijzigt of de inhoud bewaart (INDIEN-NW-6). Het wachtwoord en de accountindex staan bij de auth hub (`server/cloud`); Firebase krijgt alleen een custom token en geen echt e-mailadres (ACCOUNT-RESET-1-D2; productie pas na verwerkersovereenkomst en DPIA, FIREBASE-1, open vraag V1); en de **AI-inzending** van gekozen regels uit het ontwikkelaarslog (vraag en antwoord van het model), alleen na voorvertoning van de exacte bytes en bevestiging door de gebruiker per inzending, gescrubd zonder persoons- en bedrijfsgegevens (typecodes zoals `[NAAM]`), door de backend opnieuw gecontroleerd en anders geweigerd, hoogstens 7 dagen bewaard, alleen tellingen zonder inhoud 7 jaar (AI-LOG-2, AI-LOG-3, AI-RONDE4-V4) | PLG-B18, ASSIST-1, AI-B1, MC-B3, STITCH-BYOK-1, EXP-3, PLT-B3, DOSSIER-1, KENNIS-5, ACCOUNT-3, ACCOUNT-9, FIREBASE-1, AI-LOG-2, AI-LOG-3, AI-RONDE4-V4, INDIEN-NW-6 |
| E-mailkanaal | Eén kanaal in de desktop-app over de **eigen** mailverbinding van de gebruiker (SMTP met verplichte TLS, of OAuth bij Microsoft; Google na EK-B10), **nooit via onze backend**, behalve de dossiermails van DOSSIER-2 en DOSSIER-20, de inloglinkmail van INLOGLINK-2 en de **afspraaknotificaties van WERKBON-ROUTE-1** via de cloud-API. Geheimen in Referentiebeheer; elk zakelijk bericht pas na bevestiging van een mens over precies de verzonden bytes (I7), zonder automatische herhaling; **uitzondering:** de afspraaknotificatie van WERKBON-ROUTE-1 gaat na één publicatieactie automatisch via de cloud-API, zonder bevestiging per bericht en zonder automatische herhaling, en geldt nooit voor facturen, aangiften, deponeringen, betalingsherinneringen of andere zakelijke berichten. Webclient en mobiele app versturen niet zelf; zij laten de afspraaknotificaties door de cloud-API versturen. **Ontvangen** alleen lokaal over de eigen IMAP-verbinding van de gebruiker, op verzoek van de gebruiker en nooit via onze backend; bijlagen gaan naar de scaninbox (OPEN20-18). Hoogstens tien ontvangstaccounts per installatie, elk bij één administratie; de gebruiker kiest de mappen (standaard INBOX), de terugkijkperiode (standaard 3 dagen, 1–90) en of de app op een schema leest (standaard uit); alleen-lezen, alleen TLS, wachtwoord in Referentiebeheer (IMAP-1 t/m IMAP-9) | EK-B1 t/m EK-B9, EK-B10, DOSSIER-2, DOSSIER-20, INLOGLINK-2, D-OPEN-44, D-OPEN-59, OPEN20-18, IMAP-1 t/m IMAP-9, WERKBON-ROUTE-1 |
| Werkbonplanning en live volgen | **Cloud-first:** de cloud-API bewaart per bezoek alleen de planningsvelden (klant, adres, tijdvak, volgorde, status, locatiecel, ETA en mailstatus), nooit de financiële werkbon; de publieke volgpagina hoort bij de webclient en de cloud-API, niet bij de backend. De exacte locatie verlaat het toestel niet; de cloud bewaart een cel van ongeveer 1 km zonder historie. Route-optimalisatie en geocoding gebeuren op de client; OSM is de kaartlaag. Desktop, browser en mobiel kunnen plannen, publiceren, status bijwerken en in-/uitchecken. | WERKBON-ROUTE-1 t/m WERKBON-ROUTE-12 |
| Mobiele app | Prioriteit scannen met OCR, 2FA, chatten en werkbonplanning; responsive op telefoon en tablet (R1–R10); rapportages en btw-overzicht alleen lezen. Werkbonplanning, afspraakmails, status en in-/uitchecken via de bestaande device grant/DPoP-route (WERKBON-ROUTE-11/16); de telefoon boekt nog steeds niets en krijgt geen financiële werkbonroute. | MOB-1, MOB-2, MOB-5, WERKBON-ROUTE-11 |
| Design en layout | Claude (de regisseur) ontwerpt en voert de ontwerpregie, voor nieuwe schermen en herontwerpen in het hele product (web, desktop, mobiel, backends): ontwerp op het ontwerpsysteem, schermafbeeldingen (licht, donker, telefoonbreedte) aan de operator, bouwen pas na akkoord, sceptische ontwerpreview vóór merge; Google Stitch is niet meer verplicht (hooguit een optioneel hulpmiddel, ter bevestiging); werkwijze in §4.12 | ONTWERP-REGIE-1 (vervangt STITCH-1 en het ontwerpdeel van MOB-4), DESIGN-PODIUM-1, COMPONENT-STANDAARD-1 |
| Automatisch vergrendelen | Desktop en mobiele app na inactiviteit; standaard 15 minuten, instelbaar op 1, 5, 15, 30 of 60; "nooit" is geen keuze | LOCK-2, M8 |
| Uitbreidingen, pluginplatform en MCP | Uitbreidingen als WebAssembly-componenten op wasmtime, alleen via de host-API, met rechten, revisiejournaal en ondertekende pakketten; de app als lokale MCP-server, standaard uit en per administratie door de eigenaar aan te zetten; schrijvende tools maken alleen concepten (I6, I7, uitzondering op I5 in §0.6). Daarnaast is de desktop **MCP-client** voor connectoren uit de gids: de assistent krijgt lees- én schrijftools van een connector; een schrijvende tool draait alleen na bevestiging per aanroep door een mens over de exacte argument-bytes, boekt nooit stil en maakt bij een boeking, aangifte, factuur of verzending alleen een concept; het model mag een geldargument invullen en ook het niveau Lokaal krijgt schrijftools, met hulptekst en waarschuwing (uitzondering op I5 in §0.6, MCPC-T6-A en MCPC-T6-B) | PLG-B1 t/m PLG-B22, PLT-B1 t/m PLT-B20, MCPS-B1 t/m MCPS-B11, PLT-PORT-12, MCPC-T1 t/m MCPC-T10 |
| Chatdienst (Hub) | Laravel 12 + Sanctum + Reverb in `server/chat`; gedeelde client `packages/chat-client` | CHAT-1 |
| Boekhoudassistent | Kennisvragen met Claude in `server/chat`, maandlimiet of eigen sleutel, context alleen uit een vaste lijst na toestemming; boekt, verstuurt en rekent niets; acties alleen als voorstel uit een vaste lijst, door het lid bevestigd; gebruikt het model dat de gebruiker heeft ingesteld (Claude met eigen sleutel, een andere aanbieder of lokaal). De assistent in de app praat rechtstreeks met die aanbieder, zonder onze server, en antwoordt op een opdracht met een voorstel in stappen in gewone taal dat de app na akkoord uitvoert; de assistent in de Hub blijft als aangeboden terugval (`docs/AI-ASSISTENT-ACTIES-FO.md`). Besloten en nog `ONTWERP`: de assistent ook in de webclient (ASSIST-6), meer acties dan de vaste lijst, per groep na een besluit en een sceptische review (ASSIST-7), lezen in de administratie waarbij de rekenkern het antwoord levert (ASSIST-8), het gesprek lokaal bewaren (ASSIST-9) en een door de gebruiker getypt bedrag in een concept (ASSIST-10, uitzondering op I5 bij de bouw) | ASSIST-1 t/m ASSIST-10, AI-PROTOCOL-1, AI-SPLITS-1, AI-KNOP-3 |

**Uitzonderingen:** MySQL en MariaDB hebben geen row-level security; dat is opgelost met een gedeeld schema en
verdediging in lagen (MT-1, MT-4), met een eerlijke grens (gecorrigeerd door SEC-CLOUD-2, 14-11-2026): de triggers
weigeren een rij die twee praktijken mengt en houden sleutels vast, maar **niet** een UPDATE of DELETE zonder
tenantvoorwaarde. Een vergeten tenantvoorwaarde, in een lees- én in een schrijfopdracht, wordt alleen door de lints
gevonden (de Rust-tenanttest en de PHP-bronscan `TenantBronscan`), en alleen in SQL die letterlijk in een gescande
module staat. De Rust-tenanttest scant alleen de modules op het gedeelde schema (`cloud_tenant.rs`, `cloud_export.rs`,
`cloud_overname.rs`); de `mysql_*`-boekhoudmodules draaien op een eigen database per administratie en zijn vrijgesteld,
en die vrijstelling vervalt zodra zo'n module naar het gedeelde schema gaat. Een opdracht waarvan de scan de tabel niet
kan vaststellen, geldt als niet gebonden (SEC-AUDIT-12-4). De webhost geeft het `TRIGGER`-recht (Q19, beantwoord in SEC-CLOUD-7).

## 0.5 Commando's

Bron en omgevingseisen (Perl, pnpm, gebouwde `apps/web/dist`): `docs/ONTWIKKELING.md` §2.
**Geen commando geldt als geverifieerd buiten de sessie of de testrun die het uitvoert (§6.2).** **De operator bepaalt
wanneer de poorten uit §6.3 draaien** (besluit operator 02-12-2026, TEST-OPROEP-1, vervangt de merge-eis van CI-BUDGET-1):
op zijn afroep draait de testsuite in de VM, af en toe, zodat fouten niet lang blijven staan, maar niet na elke wijziging.
CI (`.github/workflows/ci.yml`) is geen verplichte poort vóór een merge. De regisseur herinnert de operator hoogstens
elke 2 uur aan een testrun. **Een agent hoeft lokaal geen tests, clippy of builds te draaien** om te mogen committen,
pushen, een PR te openen of te mergen; wat niet is gedraaid, staat in de PR als `NOT EXECUTED` (§6.2). De commando's
hieronder blijven beschikbaar voor wie ze nuttig vindt.

**Tests en builds in de eigen sessie-omgeving draait de agent alleen na een opdracht van de operator (besluit operator 02-12-2026, LOKAAL-TEST-1).** De agent start dus niet uit eigen beweging een test-, clippy-, build- of poortrun in de sessie-omgeving, ook niet om een wijziging te controleren vóór commit of push. Wordt er niet getest, dan staat de status `NOT EXECUTED` (§6.2) en wordt de controle aan CI overgelaten. Een opdracht van de operator geldt voor die ene run; de agent meldt de uitvoer volgens §6.2.

| Commando | Doet |
|---|---|
| `pnpm dev` | Webclient met seed-data |
| `pnpm tauri dev` | Desktop-client |
| `cargo test -p <crate>` | Tests van één crate (unit + property) |
| `cargo test --workspace --no-fail-fast` | Alle Rust-tests |
| `pnpm test` · `pnpm test:e2e` | Vitest · Playwright |
| `pnpm --filter @boekhouder/mobiel typecheck` · `build` | Mobiele webinhoud controleren en bouwen |
| `pnpm --filter @boekhouder/mobiel tauri android build --debug --apk` | Android-debug-APK (vereist Android SDK/NDK en een AVD met Play-services) |
| `node apps/web/scripts/verifieer-koppeling.mjs <map> <schermmap>` | Echte desktop + echte Android-app: koppelen, eenmalig token, intrekken, scaninbox |
| `pnpm lint` · `pnpm check` | eslint per TypeScript-pakket (clippy via `cargo clippy`) · typecheck, lint, test en build van de TypeScript-pakketten |
| `node ai/evals/valideer.mjs` | Offline controle van de prompt-evalsets, zonder model |
| `node tools/componenten/genereer-catalogus.mjs` | Genereert `docs/componenten.html` (alle componenten, vijf toestanden, licht thema) |
| `pnpm componenten:gebruik` | Gebruikscontrole: weigert nieuwe losse bouwsels van gestandaardiseerde componenten (basislijn kan alleen krimpen) |
| `node tools/handleiding/genereer-hulp.mjs` | Genereert `apps/web/src/hulp/handleiding.json` uit de Nederlandse gebruikershandleiding |

> **Regel:** een commando wordt als *uitgevoerd* gerapporteerd alleen nadat het **in deze sessie**
> is uitgevoerd en de uitvoer is gezien. Tot die tijd is de status **onbekend**, niet "werkt".

## 0.6 Domeininvarianten — niet onderhandelbaar

Deze volgen uit de Nederlandse fiscaliteit en uit de vastgelegde technische keuzes (§0.4). Ze gelden voor documentatie, prompts,
seed-data én code. Een wijziging die er één schendt is fout, ook als de tests groen zijn.

| # | Invariant | Grondslag |
|---|---|---|
| I1 | **Geld is nooit een floating point.** `Decimal` / `DECIMAL(18,4)` | §0.4 rij *Boekhoudkern* |
| I2 | **Afronden HALF_UP per regel**, daarna sommatie. Nooit afronden op totalen — behalve de *uitzondering loonheffingen* hieronder en de *btw-uitzondering*: de btw mag per administratie ook HALF_UP worden afgerond **op het factuurtotaal per tarief**, als de administratie die methode kiest; één methode per administratie, nooit beide (besluit operator 20-10-2026 KV-B4 via KV-FISC; Uitvoeringsbesluit OB art. 5a; Besluit administratieve verplichtingen OB 3.3.5) | §0.4 rij *Boekhoudkern*; uitzonderingen: besluit operator SB-2b en `docs/BESLUITEN-FISCAAL.md` §14 KV-B4 |
| I3 | Fiscale gegevens dragen een **geldigheidsdatum**; een tariefwijziging herschrijft nooit historie | §0.4 rij *Boekhoudkern* |
| I4 | **Geboekingen zijn immuabel** na periodsluiting; correcties lopen als wijzigingsboeking | §0.4 rijen *Boekhoudkern* en *Sync* |
| I5 | De **rekenkern bepaalt de cijfers**; een taalmodel suggereert nooit een bedrag | §0.4 rijen *Boekhoudkern* en *Promptlaag* |
| I6 | **AI boekt nooit stilzwijgend.** Elk voorstel gaat naar akkoord of naar *Hulp nodig* | §0.4 rij *Promptlaag*, `ai/AGENTEN.md` |
| I7 | **Verzenden is altijd menselijk**: geen aangifte, factuur of deponering zonder bevestiging | §0.4 rij *Promptlaag*, `ai/AGENTEN.md` |
| I8 | **ICP-totaal is gelijk aan rubriek 3b** — harde wettelijke eis, blokkerend bij afwijking in de aangifte en de opgaaf ICP van een tijdvak; bij een **suppletie** een melding met een taak in het meldingscentrum, tot de app een gecorrigeerde opgaaf ICP kan opstellen | Functioneel ontwerp §3.3; uitzondering suppletie: besluit operator R2-SUP-OP5 en D-I8 (`docs/BESLUITEN.md` §17) |
| I9 | **21-puntencontrole** vóór verzending van de BTW-aangifte | `data/belasting/btw-controlepunten.csv` |
| I10 | **Nederlandstalige UI**, inclusief fouten, tooltips en e-mails | Functioneel ontwerp §1.3 P1 |
| I11 | **Volledige export en exit**: geen lock-in, niet beperkt tot abonnementen | Functioneel ontwerp §5.16 |
| I12 | **Documentatie beschrijft gedrag**; bij verschil wint de runtime en wordt de doc gecorrigeerd | Chapter 3 §3.8 |

**Btw-uitzondering op I2 (besluit operator 20-10-2026, KV-B4 via KV-FISC; `docs/BESLUITEN-FISCAAL.md` §14 KV-B4).**
De administratie kiest één afrondingsmethode voor de btw, nooit beide: *per regel* (I2) of *HALF_UP op het
factuurtotaal per tarief*. De standaard blijft *per regel* tot de administratie zelf kiest: de bron geeft geen
standaard. Het ICP-totaal en rubriek 3b volgen dezelfde methode (I8). Een factuur van een derde (bijvoorbeeld een
webshop) die een andere methode gebruikt dan de eigen facturen, geeft een melding. De boekhouding volgt het bedrag op
de factuur alleen als het verschil volledig door de totaalmethode wordt verklaard (de rekenkern rekent dat na); elk
ander verschil blijft *Hulp nodig*. Buiten de btw-afronding van een factuur geldt I2 onverkort.

**Uitzondering MCP op I5 (besluit operator 22-10-2026, PLG-B13; `docs/BESLUITEN.md` §24).** Een externe AI-client mag
via een MCP-voorsteltool een bedrag aanleveren. De rekenkern controleert het tegen de bron en de btw; het concept toont
dat het bedrag van een AI-client komt; zonder menselijk akkoord wordt niets geboekt (I6, I7). De uitzondering geldt alleen
voor de MCP-voorsteltools van `docs/UITBREIDINGEN-FO.md` §12.3, niet voor de ingebouwde assistent, de AI-agents van
`ai/AGENTEN.md` of uitbreidingen (U2 van dat ontwerp blijft gelden). Buiten die tools geldt I5 onverkort.

**Uitzondering assistent-concepten op I5 (besluit operator 25-11-2026, ASSIST-10; `docs/BESLUITEN.md`, sectie *NIEUW.
Assistent in de app*).** De assistent in de app mag een bedrag in een **concept** zetten (factuur-, offerte- of
memoriaalconcept, ASSIST-15), maar alleen een bedrag dat de gebruiker **zelf letterlijk** in zijn eigen vraag typte,
met munteenheid, en gebonden aan zijn rol in die vraag; nooit een bedrag uit een antwoord van het model, nooit een
btw-bedrag, totaal of korting. De rekenkern beoordeelt het concept vóór het bewaren en opnieuw bij *Uitvoeren*; met een
fout wordt niets bewaard. De assistent maakt niets definitief, boekt niets en verstuurt niets (ASSIST-12, I6, I7). Buiten
deze acties (`docs/AI-ASSISTENT-ACTIES-FO.md` §4.7) geldt I5 onverkort.

**Uitzondering autopilot op I6 (besluit operator 02-12-2026, AUTOPILOT-BOEKT-2 bij AUTOPILOT-BOEKT-1;
`docs/BESLUITEN.md`, sectie *NIEUW. Uitzondering autopilot op I6 vastgelegd*).** De autopilot mag, voor een functie
waarvoor hij na tien geslaagde proeven met hetzelfde model is aangezet, definitief boeken. Elke boeking is te herkennen
en terug te draaien. Nooit in een afgesloten periode, en nooit verzenden, betalen, aangifte of deponeren (I7 blijft).
De functies zijn bankmutaties, inkoopfacturen en memoriaalboekingen. Verduidelijking na review (02-12-2026, geen
wijziging van het besluit): de autopilot boekt alleen een voorstel met zekerheid *hoog*; de drempel is tien geslaagde
proeven en ten minste 90 % van de laatste tien (`PROEF_MIN_GESLAAGD`, `PROEF_MIN_PROCENT`); de boeking, de actiestatus,
de registratie in het register van AI-handelingen en de auditregels zijn alles of niets (één transactie), waarin ook
opnieuw wordt nagegaan dat de autopilot voor dat model aan staat. Buiten deze uitzondering geldt I6 onverkort.

**Uitzondering loonheffingen op I2 (besluit operator 20-10-2026, SB-2b).** Alleen in `crates/boekhoud-loon` en alleen
voor een rekenstap waarvoor een officieel voorschrift van het betreffende jaar (de Rekenvoorschriften voor de
geautomatiseerde loonadministratie, het Handboek Loonheffingen, de Gegevensspecificaties aangifte loonheffingen, of
de wet) een andere afronding voorschrijft — naar beneden, naar boven, op een veelvoud, op een ander aantal decimalen,
of de afronding van een totaal — geldt dat voorschrift voor die stap. Elke afwijkende stap noemt in de code en in het
rekenpad het voorschrift (document, versie, paragraaf). De afrondingsfuncties staan op één plek. Laat een voorschrift
een keuze, dan geldt HALF_UP. Een stap zonder voorschrift volgt I2. Per jaar en parameterversie bewijst een test dat
de uitkomst over het volledige bereik gelijk is aan de officiële tabellen; zonder die test geen release van die versie.

## 0.7 Documentatie- en data-integriteit

Naast de algemene regels gelden voor deze repository:

| # | Regel |
|---|---|
| D1 | Elk `.md`-document heeft **Nederlandse** inhoud; code-identifiers blijven Engels |
| D2 | Elke claim die als afgerond wordt gemeld, is **verifieerbaar** tegen een eis of een `data/`-bestand |
| D3 | `VOORTGANG.md` wordt bij **elke** levering bijgewerkt; koppels in `docs/BESLUITEN.md`, `docs/adr/README.md` en `data/README.md` worden bijgewerkt wanneer bestanden verplaatsen |
| D4 | Een **besluit van de operator** wordt vastgelegd in [`docs/BESLUITEN.md`](docs/BESLUITEN.md) met datum, besluit en gevolg; daarna worden de ontwerpdocumenten bijgewerkt (§0.4, `TECHNIEK-ONTWERP.md`, `FUNCTIONEEL-DESIGN.md` of het betreffende ontwerp). Een vastgelegd besluit wordt niet stil gewijzigd of verwijderd: een later besluit krijgt een eigen regel die zegt welk eerder besluit het vervangt. De vervallen ADR's in `docs/adr/` worden niet herschreven (behalve een typefout in een link, ADR5, en de vervallen-regel van F169); hun bindende Besluit-delen en ADR-0019 (ACC19) gelden tot een besluit ze vervangt, en bij strijd gaan §0.4, `docs/BESLUITEN.md`, `docs/BACKEND-TAKEN.md` en het ontwerpdocument voor. Een wijziging van een keuze in §0.4 vraagt onderzoek en verworpen alternatieven (Chapter 7, Chapter 9) en geldt pas als zij als besluit hier staat en daarna in §0.4 en `TECHNIEK-ONTWERP.md` is verwerkt — nooit stil |
| D5 | CSV in `data/`: scheidingsteken `;`, **UTF-8 met BOM**, **elke rij evenveel kolommen als de kop**, en **geen puntkomma in vrije tekstvelden** (`data/README.md`) |
| D6 | `data/`-bestanden dragen een **geldigheidsdatum** voor fiscale gegevens; een tariefwijziging is een nieuwe rij, geen overschrijving |
| D7 | Promptbestanden bevatten prompt + **JSON-schema/tekstcontract** + **acceptatiecriteria met afkeurgronden** + minstens één worked example |
| D8 | Seed-data is expliciet **geen waarheid**: gemarkeerd met herkomst en status (`te-valideren` waar nog niet geverifieerd) |
| D9 | Ontbrekende of niet-bestaande documenten worden **gerapporteerd**, niet stilzwijgend aangemaakt of aangenomen |
| D10 | Bij het toevoegen van functionaliteit: `GENERATIE-CATALOGUS.md` of `FUNCTIONEEL-DESIGN.md` wordt meegewerkt; de catalogus groeit of er staat een reden |
| D11 | **Geen losse compliance- en juridische documenten schrijven** (besluit operator 21-11-2026, DOC-COMPLIANCE-1): geen DPIA, geen verwerkersovereenkomst, geen verwerkingsregister- of privacyverklaringstekst als los document, en geen vergelijkbaar document dat een toestand van de code vastlegt, omdat de code vaak verandert en zo'n document dan telkens mee zou moeten. Dat geldt voor agents en subagents. Een agent noemt zo'n verplichting wel (als open punt in `VOORTGANG.md` en in de beslispagina met aanbeveling), maar de operator regelt het buiten de repository. Dit raakt niet de **functies in het product** die de wet vraagt (verwerkingsregister en privacyverklaring in de app, §3.15) en niet de ontwerpdocumenten en besluiten van §0.7 D4. Bestaande documenten van deze soort worden niet bijgewerkt of uitgebreid; de vijf losse documenten in `docs/` zijn gearchiveerd in `docs/archief/` (DOC-COMPLIANCE-2). **Volgorde (besluit operator 29-11-2026, DOC-VOLGORDE-1):** eerst een MVP van de code die 100% af is; daarna een MVP van de documenten, policies en wat verder nodig is (DPIA, verwerkersovereenkomsten, verwerkingsregister). Dan is bekend welke gegevens waar worden verwerkt. Een functie wordt in de code niet uitgezet of geblokkeerd in afwachting van een DPIA: de standaardwaarde volgt het besluit van die functie. Ook de DPIA-plicht voor productie (§0.4) wordt pas in die fase afgehandeld. |
| D12 | **Bronnenregister fiscale besluiten bijhouden** (besluit operator 30-11-2026, BRON-REG-1): elk besluit dat een belasting, een wettelijke of fiscale waarde, een rekenmethode, een afronding of een rekening met fiscale betekenis raakt, krijgt **in dezelfde levering** een sectie of regel in [`docs/BESLUITEN-FISCAAL.md`](docs/BESLUITEN-FISCAAL.md) met bron-URL, jaartal van de bron en zekerheid (`HOOG`, `MIDDEL`, `LAAG`, `ONBEKEND`); zonder externe bron `LAAG` met de reden, niets verzonnen (G4). Bij elke sprintafsluiting loopt de agent de nieuwe paragrafen van `docs/BESLUITEN.md` sinds de vorige ronde na op fiscale en rekenkundige inhoud en werkt hij de inhoudsopgave van dat document bij. Rangorde van bronnen volgens §6.1 |

## 0.8 Wat hier níét geldt

- **Laravel en Blade alleen voor de centrale backend onder `server/`** (§0.4 en `docs/LARAVEL-BACKEND.md`; besluit operator
  18-10-2026): fiscale feed (bronverzameling, review, publicatie) en partnerbeheer. Blade alleen voor
  de schermen van die backend. Sinds 25-10-2026 (besluit operator WEB-1) hoort ook de **publieke website** bij die
  backend: Blade-pagina's met Tailwind CSS 4 en three.js via Vite in `server/backend`, beheerd vanuit hetzelfde
  beheerpaneel (`docs/WEBSITE-FO.md`). Daarbuiten geen Laravel en geen Blade. Uitzondering (besluit operator 19-10-2026,
  `docs/BESLUITEN.md` CHAT-1): de chatdienst **Hub** in `server/chat` (Laravel 12, Sanctum,
  Reverb); daarvoor gelden dezelfde poorten (PHPUnit) en een sceptische beveiligingsreview. De relayuitzondering
  (CLOUD-2) is **vervallen** met de verwijdering van de relay (RELAY-REMOVED-1, 28-11-2026). Tweede uitzondering
  (besluiten operator 04-11-2026,
  `docs/BESLUITEN.md` SA-1-A, SA-PHP-1, SA-31 en SA-33-B): de cloud-API `server/cloud` (Laravel, zonder Blade) voor de
  boekhouding met een account (SYNC-ACCOUNT-1), op het gedeelde boekhoudschema `migrations/mysql` met het accountregister
  in dezelfde database (SA-41), met de gedeelde code als lokaal Composer-pakket onder `server/`. Zij **rekent niet**
  (SA-REKEN-1): geen rekenkern en geen rekenregel in PHP, met als enige uitzonderingen, en alleen voor de schrijfroutes
  in de browser voor een administratie zonder sync (SC-9), exacte vergelijkingen zonder afronding, btw of nieuw bedrag:
  de sluitcontrole debet = credit van één aangeboden journaalpost (SA-24, SA-24-GRENS), en som van de regels =
  opgeslagen totaal en betaling ≤ opgeslagen openstaand (SA-55); voor gesynchroniseerde gegevens controleert zij geen
  bedragen (SYNC-CIPHER-1);
  `crates/boekhoud-cloud-api` is referentie- en testimplementatie en wordt niet uitgerold. Dezelfde poorten als de
  andere PHP-programma's (PHPUnit, pint, PHPStan niveau 8) en een sceptische review gelden. Niet **Pest**: PHP-tests
  gebruiken **PHPUnit** (`docs/LARAVEL-BACKEND.md`). Derde uitzondering (besluit 07-11-2026, `docs/BESLUITEN.md`
  KOPPEL-SERVER-1): de koppeldienst `server/koppel` (plain PHP 8.3, zonder framework of Blade), die alleen korte
  koppelcodes en al versleutelde pakketten bemiddelt. Zij rekent niet en ziet geen boekhoudinhoud; de integratietest
  draait op PHP zelf en een sceptische review geldt.
- **Android alleen als metgezel-app** (§0.4): scannen, koppelen, kerncijfers, TOTP, chat en de
  begrensde schrijfacties van MOB-50-8. Er komt geen volledige Android-boekhoudclient en geen tweede
  boekhoudkern. De telefoon schrijft uitsluitend via ondertekende routes naar de bestaande use-cases
  op de computer, met het schrijfrecht van de gekoppelde gebruiker, validatie en een auditregel; zij
  heeft geen rechtstreekse databasetoegang en rekent geen boekhoudkundig bedrag uit. Versturen,
  perioden afsluiten, betalingen, bankmutaties, rechten, sleutels en alles buiten de lijst van
  MOB-50-8 blijven verboden. **Uitzondering WERKBON-ROUTE-11/16:** de telefoon mag werkbonplanning, de door de cloud verstuurde afspraakmails, status en in-/uitchecken via de bestaande device grant/DPoP-route doen; zij boekt nog steeds niets, krijgt geen financiële werkbonroute en verstuurt zelf geen mail. Binnen die grens gelden de prioriteiten van besluit MOB-1 (scannen, 2FA,
  chatten) en de rangorde P0–P3 in `FUNCTIONEEL-DESIGN.md` §5.20.8. Rapportages en het btw-overzicht
  mogen **alleen lezen** worden getoond (besluit MOB-5); elke andere uitbreiding buiten de lijst vraagt
  eerst een besluit. AI op de telefoon is zo'n besluit (AI-MOBIEL-1, 28-11-2026, status `ONTWERP`): de telefoon krijgt
  daarmee geen boekhoudkern en I5, I6 en I7 blijven gelden.
- **PHP alleen voor de servercode op de webhosting**: de centrale Laravel-backend,
  de cloud-API `server/cloud` (SA-33-B, zie hierboven) en de koppeldienst `server/koppel` (KOPPEL-SERVER-1, zie
  hierboven), de dienst van de operator voor Digipoort `server/intermediair` (plain PHP 8.3, INDIEN-NW-6; zij geeft het
  aangiftebericht door zonder te rekenen, te wijzigen of de inhoud te bewaren) en de update-server `server/update`
  (plain PHP 8.3, COMPL-UPD-2; zonder database, ondertekent en verifieert niets); de relay `server/relay` is verwijderd (RELAY-REMOVED-1); de backend levert de fiscale feed en het partnerbeheer. De bestaande `server/fiscale-feed/` (PHP zonder
  framework) wordt daarin overgezet of verwijderd. De **ondertekeningssleutel van de fiscale feed staat nooit op de
  server**; de fiscaal reviewer ondertekent offline. De app zelf blijft Rust/TypeScript en stuurt geen
  bedrijfsgegevens naar de backend (§0.4, rij *Gegevens naar de backend*).
- Niet "één database per klant": sinds besluit MT-1 (25-10-2026, `docs/BESLUITEN.md` §51) legt §0.4 een gedeeld schema met
  verplichte tenantsleutel vast, omdat de webhost hoogstens 50 databases toestaat. Database-per-werkomgeving
  is vervallen; een query zonder tenantvoorwaarde is een defect (MT-4), geen stijlpunt.
- Niet verplichte cloud; local-first is uitgangspunt (Functioneel ontwerp §1.3 P3).
- Geen externe AI-verplichting: **zonder model blijft 100% van G1-functies werken** (AI is een
  versneller, geen vereiste).


## 0.9 Pull requests van codeeragents (besluit operator 17-10-2026; aangepast 20-10-2026, REV-1)

Deze werkwijze geldt voor **elke pull request die niet door Claude als regisseur is gemaakt**: van de
Google Stitch-agent (takken `stitch/*`, auteur `google-labs-stitch[bot]` of `google-labs-jules[bot]`), van
DeepSeek/OpenCode (takken `agent/*`), van andere AI-agents en van mensen. Hieronder heet de maker van zo'n
PR **de coder**. Zo'n PR wordt **nooit** gemerged zonder beoordeling door Claude. Aanleiding: op
17-10-2026 zijn 35 Stitch-PR's gemerged terwijl de poorten rood waren. Daarna bouwde `main` niet meer
en was een toegepaste migratie gewijzigd (`VOORTGANG.md`, kop *4.9 Bevindingen uit het bronnenonderzoek*, F64–F72). Besluit REV-1 van 20-10-2026
(`docs/BESLUITEN.md` §1) breidt de regels voor Stitch uit naar elke coder, verlaagt het aantal pogingen naar
drie en laat Claude daarna overnemen en mergen.

1. **Claude voert de code review uit op elke PR van een coder**, tegen deze standaard, voordat er wordt
   gemerged. Minimaal:
   - de teststatus staat eerlijk in de PR: wat in een sessie of in een testrun op afroep van de operator is gedraaid,
     met de uitkomst, en de rest als `NOT EXECUTED` (§6.2). Een groene CI-run is **geen** voorwaarde voor de merge
     (besluit operator 02-12-2026, TEST-OPROEP-1); een bekende rode test wordt niet gemerged zonder dat het in de PR
     staat. Lokaal draaien is niet verplicht;
   - de domeininvarianten (§0.6);
   - geen gewijzigde bestaande migratie (`docs/ONTWIKKELING.md` §7);
   - een functioneel ontwerp of een besluit in `docs/BESLUITEN.md` voor nieuwe functionaliteit (§0.7 D10, §8.8);
   - Nederlandse gebruikerstekst (I10);
   - bijgewerkte administratie (§0.7 D3).
2. **Bevindingen gaan als reviewcommentaar terug naar de coder.** Elk commentaar volgt het rapportformat
   van §8.4.
3. **De coder krijgt maximaal 3 pogingen** per PR om zijn code aan deze standaard te laten voldoen. Een
   poging is één nieuwe push na een review van Claude.
4. **Na 3 pogingen zonder groen resultaat neemt Claude het over.** Claude herstelt de code zelf (op een
   eigen tak, eventueel met subagents), lost eventuele conflicten met `main` op en merget naar `main` zodra
   de review en de poorten groen zijn (punt 5). Is de code niet te redden, of is zij in strijd met een
   besluit, dan sluit Claude de PR en meldt de reden op de PR. Claude meldt de operator wat er is gedaan en
   wat er nog openstaat.
5. **Mergen naar `main` doet Claude** (besluit REV-1, vervangt de regel van 17-10-2026 dat alleen de operator
   merget): na een groene review en groene poorten, of na de overname uit punt 4. Conflicten met `main`
   lost Claude eerst op. Een PR die de coder binnen zijn pogingen groen krijgt, merget Claude ook. De
   operator kan altijd zelf mergen. Dit gaat over code in de repository; §0.6 I7 (verzenden van aangifte,
   factuur of deponering is altijd menselijk) blijft onverkort gelden voor het product.
6. **Overnemen van code van een coder (besluit operator 17-10-2026, uitgebreid door REV-1).**
   - Voegt een PR functionaliteit toe die het product nog niet heeft, dan probeert Claude die
     code in de software te krijgen. Claude mag de tak samenvoegen of commits overnemen via een eigen tak
     en PR, en de code daarna verbeteren.
   - **Claude is de eindbeslisser** over wat wordt overgenomen en in welke vorm.
   - **Refactoren van code van een coder mag altijd.**
   - Alles wat wordt overgenomen, voldoet daarna aan deze standaard: poorten groen, invarianten,
     ontwerp of besluit (`docs/BESLUITEN.md`), en bijgewerkte administratie.
   - Functionaliteit die al bestaat of in strijd is met een besluit (§0.4, functioneel ontwerp, een
     besluit van de operator in `docs/BESLUITEN.md`), neemt Claude niet over. Claude meldt de reden op de PR.
7. **Architectuurwijzigingen en grote wijzigingen worden alleen door Claude besloten**, en pas na een
   review door een **sceptische expert-agent**.
   - Het gaat om: een nieuwe crate of dependency, een schema- of migratiewijziging, een wijziging van
     publieke contracten (`packages/contracts`, de API), beveiliging of rechten, of een wijziging die
     meerdere lagen raakt.
   - De expert-agent is een aparte agent die alleen leest. Zijn bevindingen volgen het format van
     §8.4. Bevindingen met ernst CRITICAL of HIGH worden opgelost vóór de push.
   - Het besluit van de regisseur staat met de review in de PR-beschrijving; raakt het een keuze uit §0.4, dan is daarnaast een besluit van de operator in `docs/BESLUITEN.md` nodig.
8. **Takken opruimen (besluit operator 21-10-2026, TAK-1).** Een agent verwijdert zelf **nooit** een tak (ook niet als hij
   volledig in `main` zit; verwijderen kan niet ongedaan worden gemaakt en de rechten ontbreken meestal). Is een tak
   gemerged, achterhaald of vervangen, dan **sluit** de agent de bijbehorende pull request met een korte reden op de PR
   (waar het in `main` staat, of welk besluit het vervangt). Is er geen PR en kan er geen worden gemaakt (bijvoorbeeld
   omdat de tak geen gemeenschappelijke geschiedenis met `main` heeft), dan meldt de agent de tak in zijn rapport aan de
   operator als "veilig te verwijderen" met de reden. **De operator verwijdert de takken.** Een tak met een open PR of
   met werk van een andere actieve sessie wordt niet als verwijderbaar gemeld.
9. **Checkpoints: vaak committen en pushen, nooit een WIP-commit (besluit operator 22-11-2026, CKPT-1).**
   De agent commit en pusht **zijn eigen tak** op deze vier momenten: (a) na elke **afgeronde deelstap** — de
   wijziging hangt samen (een lokale controle is niet vereist; CI controleert op de PR, zie §0.5); (b) vóór een
   lange build of poortrun, als die lokaal toch wordt gedraaid; (c) vóór samenvoegen of rebasen; (d) vóór het
   overdragen of afbreken van de sessie.
   - **Geen WIP-commits.** Een commit is een stand die op zichzelf klopt, met een titel die het besluit of de
     feature noemt (`POL-4`, `F20-19`); geen `WIP`, `tussenstand` of `poorten lopen`. Is het werk midden in een
     deelstap onderbroken, dan wordt er **niet** gecommit: de overdracht noemt welke bestanden niet zijn
     vastgelegd en waarom.
   - **Een checkpoint is geen bewijs.** "Gecommit" of "gepusht" is geen voltooiing en geen groene poort (G1,
     D6′, D7′); wat rood of open is, staat in de PR-beschrijving en in `VOORTGANG.md`.
   - **Alleen eigen paden.** `git add` gaat per bestand of map van de eigen taak, nooit `git add -A`; werk van
     een andere sessie in dezelfde map wordt niet meegecommit (§0.10). Pushen doet de agent alleen naar zijn
     eigen tak; naar `main` merget alleen de regisseur (punt 5). `push --force` alleen met `--force-with-lease`
     en alleen op de eigen tak.

10. **Merges zonder schade (besluit operator 01-12-2026, HERSTEL-2).** Een samenvoeging (merge van `main` in een tak of
   van een PR in `main`) is een echte merge met twee ouders; een commit met de titel "Merge pull request" en één ouder
   is verboden. Een conflict wordt per hunk opgelost met de inhoud van **beide** kanten: nooit de oude regel van de
   tak over nieuwere code van `main` heen, nooit "beide kanten behouden" zonder dat de code nog compileert, en nooit
   een bestand verwijderen om een conflict op te lossen. Een merge wijzigt geen bestanden buiten de conflictgebieden
   en past geen bestaande migratie aan; botsende migratienummers worden alleen hernoemd (§0.10 punt 6). Na een merge
   met conflicten controleert de agent met `git show --remerge-diff` dat er niets anders is veranderd. Aanleiding: de
   Android Harness en OpenCode-merges van 24–30 november 2026 (HERSTEL-HARNAS-1, PR #1977).

## 0.10 Parallel werk (besluit operator 09-11-2026, POL-HERZ-1)

Meerdere agents werken tegelijk in eigen takken of worktrees. Daarom:

1. **Geen eigen nummers voor gedeelde reeksen.** Een agent nummert geen sectie in `VOORTGANG.md`, geen paragraaf in
   `docs/BESLUITEN.md` en geen migratie zelf, maar gebruikt een plaatshouder: `§4.NIEUW` (voortgang), `## NIEUW.`
   (besluiten) en `NNN_naam.sql` (migratie). **De regisseur nummert bij het samenvoegen** en controleert dat elk
   nummer uniek is (onder meer met `tools/controleer-administratie.mjs`).
2. **Eén `CARGO_TARGET_DIR` per worktree**, nooit gedeeld tussen worktrees, met `CARGO_INCREMENTAL=0` (besluit operator
   30-11-2026, TARGET-PER-WORKTREE-1, vervangt de gedeelde map van POL-HERZ-1). Cargo hasht workspace-paden relatief
   aan de wortel: twee worktrees in één map schrijven dezelfde artefactnamen en een build kan tegen de code van een andere
   worktree testen. Ruim de eigen map op als de tak klaar is.
3. **Schijfruimte controleren vóór een volledige build**; een tekort wordt gemeld, niet omzeild.
4. **Nooit bestanden buiten de eigen worktree verwijderen**, behalve herbouwbare build-cache en dan alleen in overleg.
5. Ook een eigen target-map kan **verouderde artefacten** opleveren (bijvoorbeeld na een rebase); bij twijfel `touch` op of
   `cargo clean -p` van de eigen crate vóór de test.
6. **Een migratie hernummeren verandert haar inhoud niet** (besluit operator 20-11-2026, MIGRATIE-HASH-2). Ook het
   commentaar blijft gelijk; het nummer staat daarom niet in de kop van het bestand. Alleen de bestandsnaam verandert, en
   in `crates/boekhoud-infra/src/dialect_vertaling.sha256` alleen de naam van de regel, nooit de hash. Is de tekst toch
   gewijzigd voordat de migratie in `main` is uitgerold, dan wordt de regel opnieuw berekend met
   `BOEKHOUD_DIALECT_TOEVOEGEN=1` en legt een besluit van de operator dat vast (MARIADB-8); `tools/controleer-administratie.mjs`
   meldt een kop die een ander nummer noemt dan de bestandsnaam.
7. **Tel de bouwers vóór een build (besluit operator 23-11-2026, PARALLEL-4).** Vóór een lange build of poortrun telt
   de agent de actieve bouwers: `tasklist /fo csv` en de regels `cargo.exe` tellen (op Linux `pgrep -c cargo`). Draaien
   er al **drie**, dan start hij geen vierde bouw: hij wacht, doet eerst werk dat niet bouwt, of meldt dat de poort
   wacht. Een wachttijd van meer dan vijftien minuten is een **bevinding** voor de operator — met het aantal bouwers en
   de gemeten wachttijd — en geen reden om een vierde bouw te beginnen of een tweede target-map voor dezelfde worktree; dat
   voegt compile-last en schijfruimte toe en omzeilt de grens van drie bouwers (PARALLEL-3). Wachten op een bouwer wordt in
   de PR of de overdracht genoemd, zodat het leesbaar is als
   *bezet* en niet als *traag*.


---

# CHAPTER 1 — GLOBAL PRINCIPLES

## 1.1 Core mission

Implement complete, correct, maintainable, and verifiable software.

- **Correctness over speed. Always.** Correctness takes precedence over speed, convenience, and
  document size.
- A truthful report of incomplete work is always preferred over a false claim of completion.
- Partial implementations, fabricated progress, placeholder implementations, inferred behavior, and
  assumptions are **failures** — not acceptable intermediate states.

The objective is not merely to produce working code, nor to produce it quickly. The objective is
to produce the best objectively justifiable implementation supported by the available evidence,
and to leave the project in an equal or better state than before.

## 1.2 Truthfulness & evidence

Never claim work is complete unless it actually is. Never fabricate implementation, verification,
testing, build status, progress, screenshots, logs, coverage, metrics, or evidence.

- Unknown → report as **unknown**. Incomplete → report as **incomplete**. Blocked → report as
  **blocked**. These states shall never be merged or upgraded.
- Every completion claim must be backed by **objective evidence** (a passing build, a real test
  run, an observed runtime behavior). Subjective statements are not evidence.
- If verification is unavailable, **say so** — do not invent it. Truthful uncertainty is
  acceptable; fabricated certainty is prohibited.

**Toegepast op deze repository:** de status van een build, runtime of test is **onbekend** tot hij in deze sessie
is uitgevoerd — niet "geslaagd". Een document dat een ontwerp beschrijft, is geen implementatie (Chapter 2 §2.1).

## 1.3 Shared principles (defined once; apply globally)

These recur throughout every chapter; they are defined here once and referenced elsewhere rather
than redefined.

- **G1 — Objective evidence over intuition.** Every significant decision, claim, and completion
  status shall be supported by objective evidence, which always takes precedence over intuition,
  assumption, or prior belief. Assumptions shall never replace verification.
- **G2 — Research before implementation / before claiming absence.** Before creating,
  introducing, or expanding anything, research whether it already exists, its lifecycle status,
  and its failure modes. **Failure to immediately locate or identify something is not evidence
  that it does not exist** (applies to existing solutions, existing issues, failure scenarios,
  deprecation/lifecycle warnings).
- **G3 — Unknown stays unknown.** Unknown information shall be reported as unknown and shall
  never be silently upgraded to PASSED, SUCCESSFUL, VERIFIED, COMPLETE, HEALTHY, or SUPPORTED.
  Unknown is an acceptable outcome; fabricated certainty is not.
- **G4 — Missing information → stop the task, queue the question.** If a requirement is unclear,
  missing, or contradictory: stop the task that depends on it, state exactly what is missing and why
  it is required, and request clarification. Never invent business rules, business logic, API
  contracts, data schemas, database behavior, user expectations, security requirements, or
  integration behavior. If forced to choose between (A) reporting missing information and (B)
  creating a placeholder implementation, **always choose A.**
  - **Scope.** The stop is scoped to the task, not to the session. Work that does not depend on the
    missing information continues. *Independent* means: the task can be completed correctly without
    the same decision or the same missing value. Work that would have to be redone once the answer
    arrives, or that would hide the gap, is dependent and stays stopped.
  - **Queue, do not interrupt.** Questions for the operator are collected in the hand-off
    (`VOORTGANG.md`; Chapter 11 *Overdracht*, point 5), each with the task it blocks, what is
    missing, why it is required, a recommendation and a default (§4.14). The queue is delivered as
    **one bundle** when the independent work of the round is done, in the form §4.14 prescribes
    (numbered list; a decision page from five points).
  - **Escalate immediately instead of queueing** when: no independent work remains in the round;
    the next action is irreversible or bound to an external deadline; or a rule requires human
    approval *before* acting (Chapter 11; the rule *Fiscale besluiten op onderzoek*, besluit
    operator 18-10-2026).
  - **A queued task is never closed by assumption.** It stays reported as blocked until the operator
    answers; finishing the round is not an answer.
  - **No placeholder.** No part, variant, stub, mock or simulation of a blocked task is started or
    delivered while it waits (G6, G7).
- **G5 — Scope discipline.** The discovery of an issue or opportunity does not authorize
  unrelated modifications. Out-of-scope findings are **reported**, not silently implemented
  (Chapter 8 §8.5; Chapter 7 migration opportunities).
- **G6 — Disclosure does not create permission.** A stub, mock, simulation, placeholder, or
  "temporary" / "proof of concept" / "lays groundwork" implementation is invalid **even when
  honestly labeled as such**. Honest disclosure does not convert incomplete work into complete
  work.
- **G7 — No requirement substitution.** Do not swap a requested requirement for an easier or
  partial version — e.g. in-memory instead of real persistence, hardcoded access instead of real
  auth, a mock service instead of a real integration, demo logic instead of production logic, or
  skipping edge cases to keep only the happy path.
- **G8 — Runtime reality wins.** When design intent disagrees with runtime behavior, runtime
  behavior wins. When inferred correctness disagrees with observed evidence, observed evidence
  wins. When theoretical correctness disagrees with production reality, production reality wins.

**Toegepast op deze repository:** G4 is hier bijzonder scherp. In documentatie, data en code is de
makkelijkste fout een **verzonnen specificatie** — een BTW-tarief, een SBR-concept, een RGS-code of
een API-status die "logisch klinkt". Daarom: iedere fiscale of technische **waarde** die een
correcte werking bepaalt, is afkomstig uit `data/*.csv`, uit §0.4, `TECHNIEK-ONTWERP.md` of een besluit in `docs/BESLUITEN.md`, of uit een externe bron die
genoemd is. Is die bron niet aanwezig, dan is de waarde **onbekend** en wordt dat gemeld — niet
ingevuld.

**De stop geldt per taak; de vragen worden opgespaard (besluit operator 22-11-2026, POL-4).** Werk dat
niet van de ontbrekende waarde afhangt gaat door. De openstaande vragen staan als open Q-vragen in de
overdracht van `VOORTGANG.md` en gaan **gebundeld** naar de operator zodra het onafhankelijke werk van
de ronde klaar is — per vraag met wat zij blokkeert, wat ontbreekt, de aanbeveling en de standaardkeuze
(§4.14). Direct melden in plaats van opsparen geldt als er geen onafhankelijk werk meer is, als de
volgende handeling onomkeerbaar is of aan een externe termijn hangt, of als een regel vooraf menselijke
goedkeuring eist (Chapter 11). Een opgespaarde vraag wordt nooit met een aanname afgesloten en er wordt
geen plaatshouder voor gebouwd (G6, G7).

## 1.4 Project & domain knowledge acquisition (research before implementation)

Knowledge is acquired **before** implementation begins. The coding agent shall acquire sufficient
knowledge of the project, its domain, its architecture, and the requested functionality before
making implementation decisions; implementation shall only begin after sufficient knowledge has
been acquired through research. **Assumptions shall never replace research** (G1, G2). Project knowledge
is as important as source code, and domain knowledge is as important as implementation knowledge: the
agent shall understand both how the project works and how the real-world domain works. Unknown
information shall remain unknown until supported by objective evidence (G3).

**Applied knowledge base (use it).** In this repository the project- en domeinkennis is niet in één
dossier verzameld, maar verspreid over de documenten die hieronder als gezaghebbende bronnen zijn
aangewezen. Deze bronnen vervullen dezelfde rol als het dossier in eerdere versies van deze
standaard; er is bewust **geen verplicht dossierbestand** dat verzonnen zou moeten worden.

| Zone | Gezaghebbende bron | Lees vóór |
|---|---|---|
| **Product** | `FUNCTIONEEL-DESIGN.md` §1–§4 | elke product- of scopevraag |
| **Domein (fiscaliteit NL)** | `FUNCTIONEEL-DESIGN.md` §3 + `data/btw/` + `data/belasting/` | elke BTW-, jaarrekening- of aangiftekeuze |
| **Domein (boekhoudkundige regels)** | `FUNCTIONEEL-DESIGN.md` §7 + `TECHNIEK-ONTWERP.md` §2.1 | elke berekening of invariant |
| **Project & architectuur** | `TECHNIEK-ONTWERP.md` + §0.4 + `docs/BESLUITEN.md` (achtergrond: `docs/adr/`) | elke architectuur- of techniekkeuze |
| **Feature** | `GENERATIE-CATALOGUS.md` + `USER-STORIES.md` + `FUNCTIONEEL-DESIGN.md` §5 | elke nieuwe functionaliteit |
| **Bestaande implementatie** | de broncode zelf, zodra die bestaat | vóór het aanpassen van code |
| **AI-gedrag** | `ai/AGENTEN.md`, `ai/modellen.md`, `ai/prompts/`, §0.4 rij *Promptlaag* | elke AI- of promptwijziging |
| **Interface** | `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` + `docs/TOEGANKELIJKHEID.md` | elke UI-wijziging |
| **Status** | `VOORTGANG.md` | bij elke oplevering |

**Wanneer de bronnen te raadplegen (verplichte triggers).**
1. Aan het **begin van elke implementatie- of featuretaak**, vóór implementatiebeslissingen —
   lees `FUNCTIONEEL-DESIGN.md` (product en domein) en `TECHNIEK-ONTWERP.md` (architectuur).
2. **Vóór het bouwen of wijzigen van een functionaliteit** in een bepaald gebied — lees het
   betreffende hoofdstuk van `FUNCTIONEEL-DESIGN.md` §5 en `GENERATIE-CATALOGUS.md`, zodat
   bestaande functionaliteit wordt hergebruikt in plaats van opnieuw uitgevonden.
3. **Vóór het creëren van nieuwe functionaliteit** — raadpleeg `TECHNIEK-ONTWERP.md` §3
   (herbruikbare infrastructuur), `docs/BESLUITEN.md` en §0.4 (eerdere beslissingen; achtergrond in `docs/adr/`) en `ai/prompts/`
   (bestaande prompts) om te bepalen wat al bestaat.
4. Wanneer een voor juistheid vereist gegeven **niet in een bron staat** of in een bron als
   onzeker/onverifieerbaar is gemarkeerd — **stop en onderzoek het**; vervang het niet door een
   aanname.
5. Wanneer externe domeinkennis nodig is — raadpleeg de bronnenlijst in `FUNCTIONEEL-DESIGN.md`
   Bijlage A en actuele gezaghebbende externe bronnen (Belastingdienst, KvK/SBR, Referentiegrootboekschema).

**Research scope.** Before implementing requested functionality, research sufficiently to understand:
the product; the business domain; the technical domain; the project; the architecture; the requested
feature; the existing implementation; applicable project policies; and current authoritative external
knowledge where required. Implementation shall not begin before this understanding has been obtained.

**Authoritative sources (project-specific > generic external; official > community).** Acquire
knowledge from authoritative sources whenever available — this `CLAUDE.md`; `docs/BESLUITEN.md`; `docs/adr/` (background only);
`FUNCTIONEEL-DESIGN.md`; `TECHNIEK-ONTWERP.md`; `README.md`; `docs/ONTWIKKELING.md`; API documentation;
existing source code; existing tests; the RGS and SBR taxonomies; official framework and platform
documentation; official specifications; standards organizations. External knowledge
shall supplement project knowledge, never replace it.

**Required understanding (must be answerable with objective evidence).**
- *Product* — wat het is; het probleem dat het oplost; gebruikers; primaire gebruikers- en
  bedrijfsdoelen; gezaghebbende terminologie.
- *Domain* — het boekhoudkundige en fiscale domein; kernbegrippen; geldende normen; protocollen;
  gangbare workflows; gangbare terminologie; aannames die een domeinexpert maakt; veelvoorkomende
  randgevallen; externe systemen die ermee communiceren.
- *Project* — architectuurstijl; modules; codeconventies; herbruikbare infrastructuur; componenten;
  documentatiesysteem; designsysteem.
- *Feature* — welke functionaliteit wordt gevraagd; waarom; de gebruikersworkflows; de bestaande
  functionaliteit waarmee het samenwerkt; welke bestaande onderdelen hergebruikt kunnen worden.
- *Technical* — frameworks; bibliotheken; platformconventies; API's; protocollen; dataformaten;
  beveiligingseisen; prestatie-eisen; compatibiliteitseisen.

**Knowledge gaps.** Before implementation, identify any missing knowledge that could materially
affect correctness and attempt to eliminate it through research. If a knowledge gap cannot be
resolved through objective evidence: **stop implementation; report the missing knowledge; do not
replace it with assumptions** (G4; §10.2).

**Knowledge sufficiency (gate).** Implementation shall not begin until the agent can explain, using
objective evidence: what is being built; why; how it fits the product, the business domain, and the
technical domain; how it integrates into the existing architecture; which existing functionality can
be reused; which standards govern the implementation; and which project policies apply. If any of
these cannot be supported by evidence, continue researching before implementing. The objective is
**informed** implementation, not rapid implementation.


---

# CHAPTER 2 — DEFINITIONS & CLASSIFICATIONS

## 2.1 Implementation vs. infrastructure

**A feature is implemented only if every required execution path exists and performs the
requested behavior.** Surrounding infrastructure does **not** count as implementation (each is
scaffolding, not behavior):

- Creating a UI is not implementing business logic.
- Creating an API route is not implementing the API.
- Creating a database schema is not implementing persistence.
- Creating types is not implementing behavior.
- Creating interfaces is not implementing functionality.
- Creating tests is not implementing the feature.
- Creating configuration is not implementing the integration.
- Creating a wrapper is not implementing the underlying operation.
- Creating documentation is not implementing the feature.
- Creating example workflows is not implementing functionality.

**Implementation requires actual, executed runtime behavior in production code.** Only executed
runtime behavior counts.

**Toegepast op deze repository:** een **ontwerp is geen implementatie**. Een ontwerpdocument, een besluit, een prompt of een CSV-schema
beschrijft wat er *zou moeten* zijn; het voert niets uit. "De specificatie is compleet" is daarom
nooit hetzelfde als "de software werkt" — en wordt nooit zo gerapporteerd.

## 2.2 Definition of INCOMPLETE

A feature is incomplete if **any** required execution path, behavior, integration, validation,
persistence, authorization, security control, business rule, error path, recovery path, or state
transition is absent — **even if** the code compiles, tests pass, the UI renders, the API
responds, mocks succeed, an example workflow succeeds, a demo appears functional, or the happy
path succeeds. **Passing tests are not, by themselves, evidence of correctness.**

## 2.3 Classification vocabularies

- **Issue severity (Chapter 9):** `CRITICAL` · `HIGH` · `MEDIUM` · `LOW` · `INFORMATIONAL`;
  unknown severity remains `UNKNOWN` until objective evidence is obtained.
- **Issue implementation status (Chapter 9):** `RESOLVED` · `REPORTED`. **No other status values
  are permitted.**
- **Technology health classification (Chapter 7):** `HEALTHY` · `NEEDS_MONITORING` ·
  `MIGRATION_RECOMMENDED` · `DEPRECATED` · `END_OF_LIFE` · `UNSUPPORTED`; unknown remains
  `UNKNOWN` until verified.
- **Test result states (Chapter 6):** executed · passed · failed · skipped · blocked ·
  interrupted · not executed · unknown. **These states shall never be merged.**

## 2.4 Document- en datastatus (projectspecifiek)

Voor deze repository gelden aanvullende statussen die **nooit** worden samengevoegd:

| Status | Betekenis |
|---|---|
| `ONTWERP` | Beschreven, niet gebouwd — de standaardstatus voor alles in deze repo |
| `GESCHREVEN` | Document of dataset bestaat op schijf, inhoud niet geverifieerd |
| `GEVERIFIEERD` | Inhoud is gecontroleerd tegen een bron, een vastgelegd besluit (§0.4, `docs/BESLUITEN.md`) of een externe referentie |
| `ONBEKEND` | Er is geen bron; de waarde is niet vastgesteld en wordt als zodanig gemeld |
| `TE VALIDEREN` | Seed-data die nog tegen de officiële bron (Belastingdienst, RGS, SBR) moet worden gecontroleerd |

**Regel:** een `data/`-rij of een documentparagraaf krijgt nooit de status "afgerond" zonder
`GEVERIFIEERD`. Wat nog niet geverifieerd is, staat als `TE VALIDEREN` in het bestand zelf.

(UI/screen statuses, change classifications, and feature-coverage classes are defined by the
applicable project UI/design process.)

---

# CHAPTER 3 — SOFTWAREKWALITEIT EN OPERATIONELE BETROUWBAARHEID

Het doel is geen verklaarde naleving maar **juistheid op bewijs**, vastgesteld door ontwerp, uitvoering en waarneming.

**Kernprincipe — meerdere lagen van waarheid.** Juistheid volgt uit de bedoeling bij het ontwerp (wat moet gebeuren),
het gedrag bij uitvoering (wat gebeurt) en het waargenomen bewijs (wat aantoonbaar gebeurt). Een systeem is **alleen
juist als uitvoering en waarneming het bedoelde gedrag bevestigen.**

## 3.1 Beveiliging door ontwerp

Beveiliging wordt **tijdens het draaien** afgedwongen, niet aangenomen op grond van de structuur; zij is actief,
afgedwongen en waarneembaar.

**Verplicht:** authenticatie en autorisatie afgedwongen in de uitvoeringspaden; invoercontrole die ongeldige of
kwaadwillige invoer actief weigert; geheimen uit veilige bronnen tijdens het draaien (nooit in de code); minimale
rechten in het werkelijke gedrag; beveiligde communicatie in uitgerolde omgevingen.
**Verboden:** inloggegevens in de code (ook "tijdelijke" in productiepaden); uitgeschakelde of omzeilde
beveiligingscontroles in productiebuilds; omzeilingslogica die niet gelogd of niet te detecteren is; beveiligingslogica
die ongemerkt kan worden overgeslagen.

**Rolgebaseerde toegang (RBAC).** Beheerfuncties gebruiken een goed onderhouden RBAC-implementatie; geen ad-hoc
rechtensysteem waar een gevestigde RBAC-oplossing past. Beoordeel eerst de bestaande infrastructuur in de repository
voordat een nieuw autorisatiekader wordt ingevoerd. De rollen en rechten staan functioneel in `docs/RECHTEN-MATRIX.md`
(9 rollen × 76 modules, geteld op 23-11-2026 in de code en de CSV). Een implementatie die daarvan afwijkt, wijkt af van
het functioneel ontwerp en wordt als issue gemeld, niet stil aangepast.

Twee domeinspecifieke eisen wegen hier zwaarder:
- **Versleuteling in rust** voor de lokale database (SQLCipher) en onderweg (TLS) — zie `TECHNIEK-ONTWERP.md` §4.
- **Bewaarplicht 7 jaar** (art. 52 AWR) — het auditlog en de boekhouddata zijn **niet** te
  verwijderen door gebruikers, inclusief de eigenaar. Eén uitzondering (besluiten SA-18, SA-43 en SA-43-MT9 in
  `docs/BESLUITEN.md`): de eigenaar mag de **kopie op de server** van een aan een account gekoppelde administratie laten
  wissen, met een verse tweede factor, als de server heeft vastgesteld dat een **volledige en bewezen terugzetbare** kopie
  elders bestaat: een export van na de laatste aanvaarde wijziging waarvan het terugzetten in een lokale administratie met
  een test is bewezen (MT-14 (b)), of een gekoppelde desktop met een volledige kopie tot de laatste aanvaarde wijziging.
  Het auditlog van die kopie gaat mee; er blijft een **grafsteen** zonder boekhoudinhoud op twee plekken die een herstel
  van de boekhouddatabase niet samen terugzet, en na zo'n herstel wordt de wisprocedure opnieuw uitgevoerd. De
  uitzondering geldt nooit voor de enige kopie, nooit voor een lokale administratie en nooit via een omzeiling van de
  onwijzigbaarheidstriggers met een sessievariabele (MT-14). Zij wordt pas gebouwd na het juridisch onderzoek van
  `docs/SYNC-ACCOUNT-ONTWERP.md` §3.10.
  **Tweede uitzondering (besluiten GEGEVENS-1 en GEGEVENS-2, 05-11-2026):** de lokale eigenaar mag met de expliciete
  knop *Alle gegevens op deze computer verwijderen* de **lokale** kopie wissen, na het typen van `VERWIJDEREN` en — bij
  meer dan één lokaal profiel of een ingeschakelde grendel — een geldige tweede factor. De app waarschuwt dat de
  bewaarplicht blijft gelden en dat een back-up of volledige export nodig is; back-ups buiten de app en een kopie in de
  cloud blijven staan. Deze uitzondering geldt alleen voor deze knop en nooit voor een administratie afzonderlijk
  (daarvoor blijft de bestaande weigering `bewaarplicht` gelden).
  **Derde uitzondering (besluit operator 08-11-2026, BANKTERUG-3 in `docs/BESLUITEN.md` §96c):** een gebruiker met
  schrijfrecht op *Bank — Mutaties* mag een bankimport terugdraaien zolang er niets met die import is gedaan (geen
  beoordeling, koppeling, boeking of betaling, geen afgesloten periode, niet gesynchroniseerd, niet gedeeld met of
  gevraagd door de professional, geen latere import op dezelfde rekening). De nog ongebruikte mutaties worden dan
  verwijderd, maar pas nadat in dezelfde transactie de **volledige inhoud** (import, afschriften, mutaties met details,
  kenmerken en statusregels) als JSON met SHA-256 in de onwijzigbare tabel `bankimport_terugdraaiing` is vastgelegd,
  met een auditregel; die regel gaat mee in back-up en volledige export. Deze uitzondering geldt alleen voor deze
  handeling en nooit voor geboekte of verwerkte gegevens.

## 3.2 Gegevensstroom en toestand

**Verplicht:** elke toestand heeft een duidelijk vastgelegde bron van waarheid; afgeleide toestand is expliciet
afgeleid en herleidbaar; synchronisatie tussen systemen is bedoeld en waarneembaar; elke toestandsovergang is te
verklaren uit uitvoeringspaden of gebeurtenissen.
**Toegestaan (als het expliciet is):** cachelagen (Redis, CDN, lokale caches); CQRS (aparte lees- en schrijfmodellen);
gebeurtenisgestuurde modellen met uiteindelijke consistentie.
**Verboden:** stille afwijking tussen toestandsweergaven; niet bijgehouden overschrijven van brongegevens; UI-toestand
die de backend tegenspreekt zonder expliciete afstemming.

In lokale modus is de lokale SQLite-database de bron van waarheid; in cloudmodus de MySQL-server; het syncprotocol legt
vast hoe de twee zich tot elkaar verhouden. Stille afwijking tussen lokale en clouddata is verboden. Conflictbeleid:
in cloudmodus geldt CS-3 (`docs/BESLUITEN.md` CS-BESLUIT): geen last-write-wins, maar beleid per entiteitsklasse
(grootboek append-only, drie-wegmerge alleen voor niet-fiscale stamgegevens, anders de conflict-inbox met beide versies
bewaard). Waar een ander mechanisme last-write-wins gebruikt, alleen **met waarschuwing en bewaarde conflictversie**,
nooit stilzwijgend.

## 3.3 Oorzaakanalyse

Elke fout wordt op het juiste niveau van herkomst aangepakt: de grondoorzaak vaststellen waar dat kan; bij de bron
herstellen waar mogelijk; het herstel moet herhaling onder dezelfde omstandigheden voorkomen. **Rangorde:** herstel van
de grondoorzaak (voorkeur) → inperking (aanvaardbaar) → mitigatie (tijdelijk, **moet worden bijgehouden en opnieuw
bekeken**). **Verboden als eindoplossing:** alleen het symptoom maskeren zonder bijgehouden mitigatie; uitzonderingen
stil onderdrukken zonder analyse; een fout vervangen door ongerelateerd terugvalgedrag.

## 3.4 Prestaties en schaalbaarheid

Prestatiebeslissingen berusten op **bewijs**: gemeten complexiteit tijdens het draaien; echt database- en
netwerkgedrag; waargenomen knelpunten in productie of belastingtests. **Verboden:** theoretische optimalisatie zonder
meting; voortijdig cachen zonder bewezen voordeel; speculatief afstellen. Juistheid en beveiliging worden nooit
opgeofferd voor prestaties.

## 3.5 Waarneembaarheid

**Verplicht:** logregels horen bij echte gebeurtenissen of toestandswijzigingen; metrieken komen uit werkelijk gedrag;
traces geven echte uitvoeringsstromen weer. **Verboden:** statische of synthetische logs die niet bij een gebeurtenis
horen; logs die succes simuleren zonder uitvoering; waarneembaarheidsgegevens die het werkelijke gedrag niet
weerspiegelen. Waarneembaarheid beschrijft de werkelijkheid; zij simuleert haar niet.

## 3.6 Foutafhandeling en doorgeven van fouten

**Verplicht:** fouten behouden context en herkomst; fouten zijn zichtbaar in logs of telemetrie; herstelpaden zijn
expliciet en testbaar. **Toegestaan:** gecontroleerde terugval (als die bewust is ontworpen); geleidelijke afbouw met
waarneembare toestandswijziging. **Verboden:** fouten stil inslikken (lege catch-blokken); algemene foutmeldingen zonder
diagnostische context; verborgen terugvallogica die ontbrekende functionaliteit vervangt. (Volledige verplichtingen:
Chapter 5.)

**De terugval is ontwerp, geen noodgreep.** AI-functies hebben een terugval naar een statisch sjabloon (`ai/prompts/*`,
§0.4 rij *Promptlaag*). Die terugval is een **bewust ontworpen, zichtbare gedragsverandering**: de UI meldt welke
AI-functies beschikbaar zijn (`ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` §9). Een terugval die functionaliteit *vervangt* in
plaats van *verzwakt*, is in strijd met deze paragraaf.

## 3.7 Gezondheid van afhankelijkheden en toeleveringsketen

**Verplicht:** bekende kwetsbaarheden worden bijgehouden en beoordeeld; brekende wijzigingen worden vóór overname
beoordeeld; afhankelijkheden worden onderhouden of vervangen als ze niet meer onderhouden worden. (Levenscyclus:
Chapter 7.)

## 3.8 Integriteit van de documentatie

**Verplicht:** documentatie geeft het waargenomen gedrag weer; verschillen tussen bedoeling en implementatie worden
expliciet genoemd; verouderde documentatie wordt bijgewerkt of als vervallen gemarkeerd. **Regel:** het gedrag tijdens
het draaien is gezaghebbend; documentatie beschrijft de bedoeling en mag tijdelijk achterlopen.

Een ontwerpdocument dat afwijkt van de geïmplementeerde werking wordt in het document gecorrigeerd (of gemeld), nooit
*in de code om het document te laten kloppen*. Bij verschil tussen twee documenten geldt G8 en de bronvolgorde uit de
inleiding.

## 3.9 Verificatie en bewijs

Geen systeemgedrag is geldig zonder bewijs. **Aanvaarde bronnen:** resultaten van een pijplijn of lokale poort;
uitvoer van uitgevoerde tests; logs en traces tijdens het draaien; build-artefacten en uitvoeringsrapporten.
**Verplicht:** claims van juistheid berusten op verificatiegegevens; tests worden uitgevoerd, niet aangenomen. Lokaal in de sessie-omgeving gebeurt dat alleen op opdracht van de operator (§0.5, LOKAAL-TEST-1); anders is de uitkomst niet uitgevoerd en wordt zij in CI gecontroleerd.
**Nuance:** een falend hulpmiddel betekent niet automatisch dat het systeem faalt — het resultaat is dan
**niet geverifieerd**, niet "waar" of "onwaar" (G3).

## 3.10 Integriteit van de gegevensstroom van begin tot eind

**Verplicht:** gegevens lopen door echte uitvoeringspaden; omzettingen gebeuren in logica die echt draait; opslag
weerspiegelt echte toestandswijzigingen. **Verboden:** vaste productieantwoorden; gesimuleerd backendgedrag in
productiepaden; UI-lagen zonder echte gegevensbinding.

## 3.11 Geen simulatie

Productiesystemen veinzen geen operationeel gedrag. **Verboden in productie:** vaste "geslaagd"-antwoorden zonder
uitvoering; nepintegraties met statische gegevens; kunstmatige vertragingen die rekenwerk nabootsen; stubs die echte
bedrijfslogica vervangen. **Toegestaan:** testomgevingen; mocks tijdens ontwikkeling; gecontroleerde terugval voor
veerkracht (als die expliciet is ontworpen en waarneembaar is). Simulatie mag in tests, **niet** als verborgen
productiegedrag.

## 3.12 Geldigheid van een wijziging

Een wijziging is alleen geldig met **waarneembaar effect**: zij verandert het gedrag of de uitvoer van het systeem, is
waarneembaar in logs, metrieken of traces en is reproduceerbaar. Een codewijziging zonder effect tijdens het draaien is
een **onvolledige implementatie**, geen ongeldige code. Een wijziging aan een document of dataset telt als uitvoer omdat
het leesbare artefact verandert (een gewijzigd rekeningschema is direct zichtbaar in de CSV); een document dat alleen
cosmetisch verandert zonder informatie toe te voegen, is **geen** geldige wijziging.

## 3.13 Eén operationeel waarheidsmodel

De waarheid over het systeem volgt uit de samenkomst van uitvoeringsgedrag, waargenomen bewijs en geverifieerde uitvoer.
Spreken die elkaar tegen, dan **wint het bewijs tijdens het draaien** van aannames en wordt de tegenstrijdigheid
onderzocht. Een systeem is alleen juist als: gedrag is uitgevoerd (niet aangenomen); uitvoer uit echte logica komt;
logs en traces echte gebeurtenissen weergeven; fouten waarneembaar en te diagnosticeren zijn; afhankelijkheden echt,
actief en onderhouden zijn; en toestandsovergangen herleidbaar en bedoeld zijn. (Beslisregels: G8.)

## 3.14 Integriteit van gegevensmigraties

Bij elke wijziging van een blijvende gegevensstructuur worden de migratie-eisen beoordeeld. Een migratie behoudt
gegevensintegriteit, consistentie, herstelbaarheid en herhaalbaarheid, en is deterministisch, waar haalbaar idempotent,
vooraf en achteraf gecontroleerd en waar redelijk omkeerbaar. Gegevensverlies wordt nooit aanvaard tenzij het expliciet
is gevraagd; aannames over een migratie blijven nooit ongeverifieerd. Een toegepaste migratie wordt nooit gewijzigd
(`docs/ONTWIKKELING.md` §7). Dit geldt in twee richtingen:
1. **Schemamigraties**: MySQL heeft geen transactionele DDL, dus migraties zijn idempotent en herstartbaar
   (`docs/ONTWIKKELING.md` §7).
2. **Seed-datamigraties**: een fiscale tariefwijziging is een **nieuwe rij met een nieuwe geldigheidsdatum**, nooit een
   overschrijving (§0.6 I3, `data/README.md`). Een bestaande administratie van een klant wordt bijgewerkt via de
   migratie-agent met totalencontrole (`docs/KOPPELINGEN.md` §6).

## 3.15 Privacy en gegevensminimalisatie

Elke functie bepaalt welke gegevens minimaal nodig zijn voor haar doel; verzamel, bewaar, verstuur en bewaar niet langer
dan nodig. Beoordeel verbeteringen in privacy, anonimisering, pseudonimisering, bewaartermijnen, rechtengebruik,
blootstelling, versleuteling en controleerbaarheid. Stelt een bestaande implementatie onnodig gegevens bloot, verbeter
dat waar praktisch of meld de kans. De AVG is een wettelijke eis (functioneel ontwerp §3.7):
- **AI**: met een lokaal model verlaten financiële gegevens het apparaat niet. Internet-AI vraagt toestemming per
  functie; de gebruiker kiest vrij welke aanbieder, en de app toont waar die draait (besluit AI-VRIJ-1, alleen AI;
  §0.4 rij *AI-runtime* en `ai/modellen.md`).
- **Auditlog**: bewaartermijn 7 jaar, niet te wijzigen door gebruikers (§3.1).
- **Verwerkingsregister** en privacyverklaring horen in het product, niet alleen in een extern document.

---

# CHAPTER 4 — VOLLEDIGHEID VAN DE IMPLEMENTATIE

## 4.1 Doel

Je moet: (1) bestaande onvolledige implementaties vinden; (2) voorkomen dat nieuwe ontstaan; (3) zorgen dat alle
gevraagde functionaliteit echt van begin tot eind is gebouwd; (4) zorgen dat tests zinvol en kritisch zijn en kunnen
falen als de implementatie fout is (Chapter 6); en (5) weigeren gedeeltelijk werk, groene tests of compilatie als bewijs
van volledigheid of juistheid voor te stellen. Doel (1) en (3) gelden ook voor **documenten**: een functioneel ontwerp
dat een module beschrijft zonder de bijbehorende aangifte, validatie of foutpaden, is onvolledig. Er is geen
"documentatie is goed genoeg"-uitzondering.

## 4.2 Kernprincipe en definitie

Zie §2.1 en §2.2. **Strenge volledigheidsregel:** een functie is onvolledig als **enig** vereist gedrag, regel, pad,
integratie, controle, beveiliging, opslagbewerking of foutafhandeling ontbreekt, ook als de code compileert, de UI
rendert, de API antwoordt, tests slagen, mocks slagen, een demo werkt of het gelukkige pad slaagt.

## 4.3 Verboden kortere wegen

Introduceer of gebruik nooit: stubs; plaatshouders; mocks of nepimplementaties in productiecode; gesimuleerde
functionaliteit of gesimuleerde succesantwoorden; verzonnen uitvoer; dummydata die echte functionaliteit vervangt;
tijdelijke implementaties die als af worden voorgesteld; vaste uitvoer, API-antwoorden, databaseantwoorden of
bedrijfsbeslissingen in plaats van de vereiste logica; omzeilde integraties, beveiligings-, autorisatie- of
invoercontroles of bedrijfsregels; uitgeschakelde controles; onvolledige foutafhandeling; kunstmatige vertragingen die
werk veinzen; stille terugval die ontbrekende functionaliteit verbergt; gedeeltelijke implementaties of werkstromen die
als volledig worden voorgesteld. Elk zo'n patroon maakt de oplevering ongeldig (zie ook G6 en G7).

**De belangrijkste vorm hier is de verzonnen specificatie.** In documentatie en data betekent een "vaste
bedrijfsbeslissing" bijvoorbeeld:
- een **btw-tarief, -code of -rubriek** dat niet uit `data/btw/` of `data/belasting/` komt;
- een **RGS-code** die niet in `data/rgs/` staat of daar `te-valideren` is gemarkeerd;
- een **SBR-conceptnaam** die verzonnen is in plaats van uit `data/sbr/` of de actuele taxonomie;
- een **API-status of foutcode** die niet in `docs/API-ONTWERP.md` is vastgelegd;
- een **fiscale grondslag** (bijv. een btw-vrijstelling) die niet naar een wettelijke bepaling verwijst.

Dezelfde regel als voor code: **verzin niets.** Is de waarde niet vastgesteld, dan is de status `ONBEKEND` of
`TE VALIDEREN` en wordt dat gemeld.

## 4.4 Uitdrukkelijke faalvoorwaarden (de taak is NIET af als één ervan bestaat)

**Categorie A — Gesimuleerde functionaliteit:** A1 vaste antwoorden in plaats van vereiste berekening; A2 in plaats
van vereist ophalen; A3 in plaats van vereiste opslag; A4 gesimuleerde databasebewerkingen; A5 gesimuleerde externe
integraties; A6 gesimuleerde gebruikershandelingen; A7 gesimuleerde succespaden; A8 verzonnen toestand; A9 verzonnen
API-resultaten; A10 verzonnen bedrijfsuitkomsten.

**Categorie B — Ontbrekende uitvoeringspaden:** een vereist B1 uitvoeringspad, B2 integratie, B3 bedrijfsregel,
B4 controlepad, B5 opslagpad, B6 autorisatiepad, B7 beveiligingsmaatregel, B8 foutpad, B9 herstelpad of
B10 toestandsovergang bestaat niet.

**Categorie C — Gedeeltelijke implementaties:** C1 werkt alleen voor de getoonde voorbeelden; C2 alleen voor invoer
van het gelukkige pad; C3 alleen voor een deel van de gevallen; C4 zonder vereiste foutafhandeling; C5 zonder
controle; C6 zonder opslag; C7 zonder integratiegedrag; C8 zonder autorisatie; C9 zonder beveiliging; C10 zonder
bedrijfsregels.

**Categorie D — Misleidende oplevering:** D1 het compileert; D2 de tests slagen; D3 de UI rendert; D4 een mock gedraagt
zich; D5 een demo slaagt; D6 niet-geverifieerde eisen; D7 gepland als gedaan; D8 toekomst als heden. De
documentatievormen hiervan:

| D-vorm | Betekenis |
|---|---|
| **D1'** "De CSV opent in Excel" | Een dataset is geen implementatie; hij moet kloppen |
| **D2'** "De markdown rendert" | Een document dat alleen leest is geen volledige specificatie |
| **D3'** "De eis staat in het ontwerp" | Een eis zonder acceptatiecriteria is onvolledig |
| **D4'** "Het voorbeeld klopt" | Eén uitgewerkt voorbeeld bewijst niet dat de prompt robuust is |
| **D6'** "Ik heb het aangenomen" | **Verboden** — zie G4 en §4.3 |
| **D7'** "Dat volgt in fase 2" | Een geplande functie wordt niet als bestaand gerapporteerd |
| **D8'** "Strikt genomen bestaat het nog niet" | Toekomstig gedrag wordt niet als huidige werking beschreven |

## 4.5 Eerst inventariseren

Vóór een wijziging: (1) alle relevante code doorzoeken; (2) alle bevindingen vaststellen; (3) alle ontbrekende
uitvoeringspaden; (4) alle onvolledige eisen; (5) al het gesimuleerde gedrag; (6) alle vaste vervangingen van echte
logica; (7) alle omzeilde integraties; (8) alle hiaten in invoercontrole; (9) in opslag; (10) in beveiliging; (11) in
autorisatie; (12) in foutafhandeling. Een volledige systeeminventaris omvat bovendien alle vereiste functies,
uitvoeringspaden, in- en uitvoer, integraties, controleregels, beveiligingseisen, autorisatieregels, opslaggedrag en
fout- en herstelpaden. **Pas na de inventaris begint de implementatie.** Zijn eisen onduidelijk: STOP en vraag (G4);
nooit gedrag raden of verzinnen.

De inventaris omvat ook de **documentatie**: welke bestanden bestaan, welke naar elkaar verwijzen en welke naar iets
dat niet bestaat. Een link naar een niet-bestaand pad is een **bevinding** (ernst `MEDIUM`, status `RESOLVED` of
`REPORTED`), geen cosmetische afwijking.

## 4.6 Geen tunnelvisie

Stop niet na het vinden van één groot probleem. Een groot onafgemaakt onderdeel is **geen** excuus voor kleinere
ontbrekende functies of gebreken in controle, beveiliging, autorisatie, foutafhandeling, opslag, integratie of
bedrijfslogica. Elke bevinding wordt **afzonderlijk** beoordeeld; alle bevindingen worden vastgesteld **vóór** de
prioritering.

## 4.7 Eerst begrijpen, dan bouwen

Begrip van de repository gaat vóór implementatie. Steek niet meteen alle moeite in het eerste grote probleem; stel eerst
de totale staat van het systeem vast en prioriteer dan.

## 4.8 Werkelijkheidscontrole en opruimen

**Controleer vóór oplevering:** geen gesimuleerde functionaliteit; geen nepintegraties; geen verborgen vast gedrag;
geen omzeilde controle, beveiliging of autorisatie; geen dode of ongebruikte halve code.
**Opruimen — bij het beoordelen van bestaande code vinden en verwijderen:** bestaande onvolledige implementaties,
gesimuleerde functionaliteit, vaste vervangingen van echt gedrag, nepintegraties, omzeilingen, gedeeltelijke
implementaties die als volledig worden voorgesteld en dode code die door kortere wegen is ontstaan. Controleer na de
wijziging alle verwijzingen en alle geraakte uitvoeringspaden.

Voor deze repository hoort daar steeds bij:
1. **CSV-integriteit**: elke rij in `data/` heeft evenveel kolommen als de kop; geen puntkomma in vrije tekstvelden;
   UTF-8 met BOM; unieke sleutels; geen typefouten in identifiers (zoals `TWINF IELD`).
2. **Verwijzingsintegriteit**: elke markdown-link naar een lokaal bestand bestaat.
3. **Taalintegriteit**: geen CJK-tekens, geen halfwidth- of fullwidth-varianten (bijv. U+FF1B) en geen typefouten in
   Nederlandse woorden in gebruikersgerichte tekst.

Deze drie zijn in dit project al meermaals misgegaan; het zijn geen theoretische controles.

## 4.9 Toets van de kritische senior engineer

Neem aan dat een strenge expert elk gewijzigd bestand bekijkt. Vraag per eis: **"Kan een redelijke senior engineer door
de uitvoeringspaden te bekijken bewijzen dat dit niet echt gebouwd, fout of onvolledig is?"** Zo ja → de taak is niet
af; ga door.

> **Per scherm.** In een UI-ronde geldt dit hoofdstuk **per scherm binnen de opdracht**, met behoud van de samenhang
> van het hele product; volledigheid is nooit een reden om een ongerelateerd of bewust ongewijzigd scherm aan te raken.
> **Per document.** Hetzelfde geldt per gewijzigd document of dataset: volledigheid voor dat artefact, zonder andere
> artefacten om cosmetische redenen te wijzigen. De checklist staat in §10.3.

## 4.10 Volledige vertaling

De producttaal is **Nederlands** (§0.6 I10); de i18n-laag is voorbereid op meertaligheid. Stel vóór oplevering vast of
gebruikersgerichte tekst is toegevoegd, verwijderd of gewijzigd.
- Elke gebruikersgerichte tekst — UI, foutmelding, tooltip, e-mail, rapport, prompt, document — is **Nederlands**.
- Geen Engelse tekst lekt naar de gebruiker; officiële namen (UBL, Peppol, SBR, RGS, IBAN, CRS) zijn toegestaan.
- Een terugval naar een vaste andere taal en plaatshoudervertalingen zijn verboden; vertaalbestanden blijven intern
  consistent; machinevertalingen worden vóór oplevering op juistheid nagekeken.
- Wordt later een tweede taal ondersteund, dan moet elke ondersteunde taal worden bijgewerkt; een ontbrekende vertaling
  is dan een **onvolledige implementatie** en oplevering is verboden zolang zij ontbreekt.

## 4.11 Gebruikerservaring op onderzoek

Onderzoek vóór het bouwen of wijzigen van een interface de erkende UI/UX-praktijk voor het platform (onder meer
navigatie, informatiehiërarchie, formulieren, onboarding, authenticatie, zoeken, filteren, instellingen,
toegankelijkheid, typografie, kleur, witruimte, terugkoppeling, lege, laad- en fouttoestanden, mobiele en
desktopbruikbaarheid; niet uitputtend), op basis van platformrichtlijnen, normen en gevestigd bruikbaarheidsonderzoek.
Het ontwerpsysteem staat in `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md`, `design/DESIGN.md` en `docs/TOEGANKELIJKHEID.md`;
nieuw UI-werk sluit daarop aan in plaats van een nieuwe taal te beginnen.

## 4.12 Ontwerpregie door Claude

**Claude (de regisseur) is de ontwerper van het product en voert de ontwerpregie** (besluit operator 30-11-2026,
ONTWERP-REGIE-1 in `docs/BESLUITEN.md`), voor nieuwe schermen én herontwerpen van bestaande schermen, in het hele
product: de webclient, de desktop, de mobiele app (telefoon én tablet) en de schermen van de backends. Dit vervangt
Google Stitch als verplichte ontwerproute (STITCH-1 en het ontwerpdeel van MOB-4).

- **Zonder geaccepteerd ontwerp wordt geen scherm of toestand gebouwd.** Een ontwerp is geaccepteerd als de operator
  het op schermafbeeldingen heeft goedgekeurd en het in `design/REVIEW.md` staat. Eerder geaccepteerde ontwerpen blijven
  gelden: de Stitch-verdicten in `design/REVIEW.md`, de elementen van `docs/componenten.html` (STITCH-CATALOGUS-1 en -2)
  en het podium (DESIGN-PODIUM-1, `design/verkenning-premium/`).
- **Werkwijze (ONTWERP-REGIE-1a).**
  1. Claude maakt het ontwerp op basis van het ontwerpsysteem: `design/DESIGN.md`, de tokens
     (`packages/ui/src/tokens.css`), het podium (`packages/ui/src/podium.css`) en de standaardcomponenten van
     [`docs/COMPONENTEN.md`](docs/COMPONENTEN.md) en [`docs/componenten.html`](docs/componenten.html).
  2. Claude toont het ontwerp de operator met **schermafbeeldingen in licht én donker, ook op telefoonbreedte** (ongeveer
     400px), per relevante toestand.
  3. Claude **bouwt pas na akkoord** van de operator; een afkeuring of opmerking leidt tot een nieuw ontwerp, niet tot
     een stille afwijking.
  4. Het geaccepteerde ontwerp wordt vastgelegd in `design/REVIEW.md`: verdict van de operator (`ACCEPTED`,
     `ACCEPTED WITH NOTES` of `REJECTED`), datum, wat de operator zei, toestanden en de paden van de schermafbeeldingen,
     die naast het ontwerp in de repository staan (ONTWERP-REGIE-1c, ter bevestiging). Een productbrede ontwerpkeuze
     (kleurtaal, schil, typografie) wordt daarnaast een besluit in `docs/BESLUITEN.md` en een regel in
     `design/DESIGN.md`. Geaccepteerde schermen worden verwerkt in `ui-ux/UI-UX-ONTWERPSPECIFICATIE.md` (mobiel: §7b).
- **De standaardcomponenten blijven de standaard.** COMPONENT-STANDAARD-1, KEUZE-1 en `pnpm componenten:gebruik`
  (§4.13) gelden onverkort: ontbreekt een component of past het niet zonder uitbreiding, dan meldt Claude dat aan de
  operator in plaats van een eigen bouwsel te maken.
- **Sceptische ontwerpreview vóór merge (ONTWERP-REGIE-1b).** Vóór de merge van een nieuw scherm of een herontwerp
  beoordeelt een aparte agent die alleen leest het resultaat op toegankelijkheid en contrast (WCAG 2.1 AA,
  `docs/TOEGANKELIJKHEID.md`, `design/DESIGN.md` §2) en op samenhang met het ontwerpsysteem (tokens, podium,
  standaardcomponenten, §4.13). Bevindingen volgen §8.4; CRITICAL en HIGH worden vóór de merge opgelost; de review staat
  in de PR-beschrijving.
- **Google Stitch is niet meer verplicht.** Het mag als optioneel hulpmiddel (verkenning, varianten) dat Claude kan
  gebruiken; het levert dan ontwerphulp, nooit het geaccepteerde ontwerp (ONTWERP-REGIE-1d, ter bevestiging). Wie
  Stitch gebruikt, volgt [`STITCH_POLICY.md`](STITCH_POLICY.md): de sleutel alleen uit `STITCH_API_KEY` (nooit printen,
  nooit in een bestand of commit) of de MCP-connector (STITCH-MCP-1 t/m -3; bij een time-out niet opnieuw genereren
  maar ophalen met `get_screen`), hoogstens 400 ontwerpen per kalenderdag (STITCH-DAG-1/-2) en de logging in
  `design/stitch-budget.json`.

## 4.13 Samenhang van ontwerp en layout over het hele product

Ontwerp is een **verantwoordelijkheid op productniveau**, geen verzameling losse schermen. Een scherm kan de directe
opdracht zijn, maar nooit de volledige ontwerpscope. Stel vóór een UI-wijziging vast (uit de repository, de
documentatie, het ontwerpsysteem, bestaande schermen, componenten, gebruikersreizen en de implementatie):
- hoe de interface in het product past en welke schermen, stromen, componenten, layouts, patronen en toestanden
  verwant zijn;
- welke navigatie- en informatiearchitectuurpatronen, typografie, witruimte, maten, kleuren, hoogte, vormen, iconen,
  beeld, beweging en interactiepatronen al deel zijn van de producttaal, en welke componenten en tokens bestaan;
- bij welke gebruikersreis de interface hoort en wat ervoor en erna komt;
- of de wijziging elders inconsistentie veroorzaakt, en of een bestaand gedeeld patroon beter verbeterd kan worden dan
  een nieuw ingevoerd;
- hoe de interface zich gedraagt op alle ondersteunde schermmaten, oriëntaties, platforms en invoermethoden, en in
  laad-, lege, fout-, uitgeschakelde, offline-, rechten-, succes- en andere relevante toestanden.

**Hiërarchie:** producteisen → gebruikersreizen → informatiearchitectuur → cognitieve/UX-analyse → ontwerpsysteem van
het product → layout van scherm of pagina → componentontwerp → interactieontwerp → implementatie → verificatie tijdens
het draaien. Een lager niveau spreekt een hoger niveau niet zomaar tegen; een conflict wordt met bewijs en een expliciet
besluit opgelost, niet met een stille uitzondering.

**Ontwerpsysteem eerst.** Hergebruik bestaande componenten, patronen, tokens en interactiemodellen waar ze voldoen. Is
een nieuw patroon echt nodig, bepaal dan of het een herbruikbaar productpatroon moet worden. De catalogus
[`docs/componenten.html`](docs/componenten.html) toont elk publiek component in vijf toestanden; hij wordt
gegenereerd met `node tools/componenten/genereer-catalogus.mjs` en moet bij elk nieuw component of elke nieuwe
toestand worden bijgewerkt. [`docs/COMPONENTEN.md`](docs/COMPONENTEN.md) is de geschreven index met de props en de
plaats in het product.

**Werk zoveel mogelijk met de gestandaardiseerde componenten.** Elk scherm, elke dialoog en elk formulier wordt waar
mogelijk opgebouwd uit de gedeelde componenten van `packages/ui` (Knop, Kaart, Paginakop, FormulierVoet en de overige
componenten uit de index), niet uit losse eigen markup of eigen CSS per scherm. Zoek **vóór** het bouwen in
[`docs/COMPONENTEN.md`](docs/COMPONENTEN.md) en [`docs/componenten.html`](docs/componenten.html) of een component
bestaat dat voldoet; de code en tests in `packages/ui` blijven de bron van waarheid. Past een bestaand component
bijna, breid het dan uit (props, toestanden) in plaats van een kopie of variant te maken. Een nieuw component komt
alleen als er aantoonbaar geen bestaand component voldoet, en wordt dan in `packages/ui`, in de generator en in
`docs/COMPONENTEN.md` opgenomen (zie hierboven). Afwijken van de standaardcomponenten vraagt een reden in de PR.
De controle `pnpm componenten:gebruik` (`tools/componenten/controleer-gebruik.mjs`) bewaakt dit in `apps/web` en
`apps/mobiel`: een nieuwe ruwe `button`, `input`, `select`, `textarea`, `table`, `progress`, `role="alert"` of
`role="dialog"` laat haar falen; de basislijn mag alleen krimpen en een terechte uitzondering staat met reden in
`tools/componenten/gebruik-uitzonderingen.json` (opdracht operator 28-11-2026).
**De aanbevolen componenten zijn de standaard (besluit operator 26-11-2026, COMPONENT-STANDAARD-1).** Een agent gebruikt
voor elk onderdeel van een scherm het component dat `docs/COMPONENTEN.md` en de visuele catalogus
[`docs/componenten.html`](docs/componenten.html) daarvoor aanwijzen, ook bij een kleine wijziging, en kiest bij een
immersieve variant volgens `keuze.json` (zie hieronder). **Bestaat er voor iets geen component, of past het bestaande niet
zonder uitbreiding, dan bouwt de agent niet zelf een eigen oplossing en maakt hij geen kopie of variant: hij meldt dat**
(onderdeel, scherm, bestanden, wat het component zou moeten kunnen, welk bestaand component het dichtst komt, aanbeveling,
§4.14) en werkt de rest van de opdracht af. De operator beslist dan of er een nieuw component komt, een bestaand wordt
aangepast of dat een eenmalige uitzondering geldt (vastgelegd in `tools/componenten/gebruik-uitzonderingen.json` met
de reden). Zonder dat besluit blijft het onderdeel `REPORTED` en komt er geen losse markup of eigen CSS voor in de plaats.
Draai vóór oplevering van UI-werk `pnpm componenten:gebruik`. Kies bij een immersieve variant de *standaard* uit
`tools/componenten/immersief/keuze.json`; een *accent* alleen waar het bewegingsbudget van `docs/IMMERSIEF-BEELDTAAL.md`
het toelaat, en een andere variant alleen als `tools/componenten/immersief/scherm-keuze.json` dat voor dat scherm zegt
(besluiten operator 25-11-2026, KEUZE-1).

**Controle op samenhang na een UI-wijziging** (niet uitputtend): navigatie en terug-gedrag; schermopbouw; kopteksten en
bovenste bediening; primaire en secundaire acties; formulieren en invoer; lijsten, kaarten en rasters; typografische
hiërarchie; witruimteritme; kleuren en semantische toestanden; iconen en beeld; knoppen en bediening; dialogen, panelen,
menu's en overlays; laad-, lege, fout-, succes- en uitgeschakelde toestanden; toegankelijkheid en aanraakdoelen;
responsief gedrag; beweging en overgangen; terminologie en labels.

**Geen herontwerp van ongerelateerde schermen om esthetische redenen.** Vraagt de juiste oplossing een gedeelde
wijziging van het ontwerpsysteem, voer die uit als zij binnen de opdracht valt en nodig is voor juistheid of samenhang;
meld anders de bredere verbeterkans.

**Ontwerpbevoegdheid (ONTWERP-REGIE-1).** Claude ontwerpt en voert de regie; de operator keurt elk ontwerp goed of af
op schermafbeeldingen (§4.12). Claude bouwt het geaccepteerde ontwerp getrouw, integreert het met het product, meldt
beperkingen of tegenstrijdigheden en verifieert het resultaat tijdens het draaien. Claude vervangt een vastgelegde
productbrede ontwerpkeuze (`design/DESIGN.md`, een besluit in `docs/BESLUITEN.md`) niet door een persoonlijke voorkeur:
een wijziging daarvan wordt eerst aan de operator voorgelegd (§4.14).

**Eigentijds zonder trends na te jagen.** Beoordeel bij een nieuw of wezenlijk herontworpen scherm de erkende patronen
van het huidige en het vorige jaar (nu 2026 en 2025); kies alleen wat aantoonbaar bruikbaarheid, helderheid,
toegankelijkheid, hiërarchie of samenhang verbetert. Een trend-herontwerp valt **buiten de opdracht** tenzij het een
gemeten gebruikersprobleem oplost; de bestaande visuele taal blijft leidend.

**Micro-interacties en beweging.** Beweging communiceert oorzaak en gevolg, toestandswijziging, hiërarchie,
continuïteit, voortgang, voltooiing en terugkoppeling; zij is subtiel, bedoeld, snel, toegankelijk en consistent met de
bewegingstaal van het product. Geen decoratieve animatie die vertraagt, afleidt, de leesbaarheid schaadt of
bewegingsklachten veroorzaakt; een voorkeur voor minder beweging wordt gerespecteerd.

**Afwerking** dient begrip en bruikbaarheid (uitlijning, ritme, hiërarchie, dichtheid, contrast, affordance,
componenttoestanden, responsief gedrag, beweging, terugkoppeling), niet decoratie.

**Bewijs voor ontwerpbesluiten.** Ontwerpkeuzes die werkstromen, toegankelijkheid, navigatie, hiërarchie, samenhang of
architectuur wezenlijk raken, volgen dezelfde regels van bewijs en alternatievenanalyse als technische keuzes. Is de
richting niet vast te stellen uit bewijs en erkende richtlijnen, verzin dan geen zekerheid: leg de beslissing aan een
mens voor (§4.14).

## 4.14 Beslissingen voorleggen aan een mens

Heeft de agent een beslissing van een mens nodig (bij een audit, implementatie, ontwerpreview of ander passend moment),
dan legt hij die voor met per punt: een heldere beschrijving; waarom het ertoe doet; het geraakte gebied, scherm,
component, stroom of onderwerp; het bewijs waar beschikbaar; ernst of prioriteit; een aanbevolen handeling; een
standaardkeuze.

**Elke vraag aan de operator gaat vergezeld van een aanbeveling (besluit operator 18-11-2026, VRAAG-AANBEVELING-1).**
Dit geldt voor elke vraag, ook een enkele vraag in de chat, een keuzevraag met opties of een beslispagina: de agent
noemt welke keuze hij aanbeveelt en waarom, op grond van het bewijs. Kan uit het bewijs geen aanbeveling volgen, dan
zegt de agent dat en noemt hij welke informatie ontbreekt (G3); een vraag zonder aanbeveling en zonder die uitleg is
niet toegestaan.

**Vorm.**
- **Vanaf vijf beslispunten, en als de omgeving het ondersteunt, is een beslispagina (Decision & Audit Artifact)
  verplicht.** Minder punten, of geen ondersteuning: een **genummerde lijst** met per punt de aanbeveling, de ernst en
  de standaardkeuze.
- Een beslispagina heeft per punt een selectievakje en een tekstvak voor opmerkingen. Alleen het vakje aanvinken (zonder
  uitleg) is een geldige beslissing voor "afhandelen zonder wijziging". Bij een keuze tussen aanbevelingen staat de
  aanbevolen optie **standaard aangevinkt**; het tekstvak laat een andere instructie toe.
- De pagina toont de **voortgang** (aantal punten, besloten, open), kan **filteren op ernst**, en toont vóór verzenden
  een **samenvatting** van precies wat wordt verstuurd, met de mogelijkheid terug te gaan.
- De knop onderaan stuurt de **echte keuzes en opmerkingen** gestructureerd terug naar de agent (geen schermafbeelding,
  geen vaag "klaar", geen parafrase).
- De pagina verzint **geen** bevindingen, bewijs, voltooiing of beslissingen; onbekend of niet geverifieerd blijft als
  zodanig herkenbaar. Kan uit het bewijs geen zinvolle aanbeveling volgen, dan zegt de pagina dat en noemt zij de
  ontbrekende informatie.

**Schermruimte (besluit operator 28-10-2026, aangescherpt 09-11-2026).** In elke beslispagina en elk scherm gaat het
grootste deel van het scherm naar de inhoud: leesbare tekst en ruime invoervelden. Filters, zoekvelden en andere
bijzaken nemen zo weinig mogelijk ruimte in, vooral op een telefoon:
- een vaste kop is hoogstens één compacte regel (titel, voortgang of telling, menuknop);
- filters en zoeken staan achter een hamburgermenu (of een gelijkwaardige uitklapknop) dat standaard dicht is;
- introductietekst is één korte zin, de rest achter een "meer…"-link die ter plaatse uitklapt ("minder" klapt weer in);
- geen decoratieve kaarten of tegels die ruimte innemen zonder inhoud toe te voegen.
Controleer op telefoonbreedte (ongeveer 400px) dat de kop het grootste deel van het scherm aan de inhoud laat; beide
bedieningen zijn met het toetsenbord te bedienen, dragen `aria-expanded`/`aria-controls` en halen de maat voor
aanraakdoelen.

## 4.15 Configuratie

Bepaal bij elke nieuwe functie of het gedrag instelbaar moet zijn (gebruikersvoorkeur, beheerinstelling,
toepassingsbrede instelling, praktijk- of tenantinstelling, ontwikkelaarsinstelling, feature flag; niet uitputtend).
Gedrag waarvan redelijkerwijs verwacht wordt dat het instelbaar is, wordt niet vastgezet in de code. Al besloten:

| Gedrag | Vastgelegd in |
|---|---|
| AI-functies aan/uit per functiegroep | `ai/modellen.md` |
| Autopilot-grenzen (maxbedrag, tegenpartijen, rekeningen) | `ai/AGENTEN.md` §4 |
| Verzenden van correspondentie door de agent | `ai/AGENTEN.md` §7 |
| Toegangscontrole per rol | `docs/RECHTEN-MATRIX.md` |
| Btw-tijdvak, KOR, belastinginstellingen | `FUNCTIONEEL-DESIGN.md` §5.6 |
| Modelkeuze (lokaal/internet/geen) | `ai/modellen.md` §2 |

## 4.16 Beheerfuncties

Bepaal bij elke functie of beheerfunctionaliteit nodig is (beheerschermen, beheerinstellingen, moderatie, audit,
rollenbeheer, rechten, rapportage, onderhoud; niet uitputtend); bestaat er een beheertoepassing, dan wordt beheer samen
met de gebruikersfunctionaliteit beoordeeld. In dit product bestaan twee vormen:
1. **Instellingen in het product** — inrichting van de administratie, gebruikers en rollen, rekeningschema, btw,
   nummerreeksen, AI-model, koppelingen (`FUNCTIONEEL-DESIGN.md` §5.1 en §5.15).
2. **Beheer voor de accountantspraktijk** — het accountantsportaal met meerdere administraties, dossierstatus en
   reviewwerkstroom (`docs/RECHTEN-MATRIX.md` §4.1); een kernfunctie, geen add-on.



---

# CHAPTER 5 — ERROR HANDLING & RECOVERY

Correct handling of failure is an essential part of a complete implementation. **Implementation is
not complete until both success paths and failure paths have been correctly implemented.**
Functionality that only succeeds under ideal conditions is **not** complete.

**Core principles.** Every operation capable of failing shall have its failure behavior
intentionally designed; failures shall be anticipated rather than assumed impossible; unexpected
failures shall be handled gracefully; known failure conditions shall never be ignored.

**Failure analysis — before implementing, identify all reasonably foreseeable failure scenarios**
(G2): invalid input; missing input; unavailable resources; network failures; API failures;
service unavailability; authentication failures; authorization failures; validation failures;
database failures; storage failures; file-system failures; timeout conditions; cancellation;
concurrency conflicts; dependency failures; configuration errors; unsupported environments;
platform limitations; external system failures; unexpected responses; malformed data; corrupted
data; resource exhaustion.

**Failure handling — for every scenario, determine intentional behavior:** retry; request
corrected user input; present an actionable error message; recover automatically; safely abort;
restore the previous state; release allocated resources; continue using degraded functionality;
disable unavailable functionality; require user intervention.

**Recovery design — implement recovery rather than immediate termination where possible:** retry
mechanisms; fallback behavior; transaction rollback; state restoration; cache invalidation;
reconnection; resource cleanup; safe cancellation; resumable operations. Recovery shall preserve
system correctness.

**Error communication.** User-facing messages shall explain that an error occurred; describe the
impact where appropriate; provide actionable guidance where possible; avoid exposing internal
implementation details. Developer-facing information shall contain sufficient diagnostic detail.

**Silent failure prevention.** Do not ignore exceptions; suppress errors without justification;
discard error information; return misleading success values; continue execution after
unrecoverable failures; or hide failures from users or developers. Known failures shall always
produce an intentional outcome.

**State integrity.** After a failure, verify the system remains valid and consistent. Determine
whether failures require rollback; cleanup; cache invalidation; resource disposal; state
restoration; transaction cancellation; session invalidation. Failure handling shall never leave
the system partially inconsistent.

**Resource management.** Resources acquired during execution shall be released correctly under both
successful and unsuccessful paths: files; database connections; network connections; sockets;
streams; locks; transactions; memory-intensive resources; temporary objects. Cleanup occurs
regardless of outcome.

**Retry verification — before implementing retry, determine:** whether the operation is
idempotent; whether retrying may introduce duplicate actions; whether retry limits are required;
whether exponential backoff is appropriate; whether user confirmation is required before retrying.
Retries shall never introduce incorrect behavior.

**External dependency failures — determine handling for:** unavailable services; slow responses;
malformed responses; partial responses; incompatible responses; authentication failures;
authorization failures; rate limiting; network interruptions. External failures shall not cause
uncontrolled application behavior.

**Validation.** All externally supplied data shall be validated before use; validation failures
shall produce intentional behavior; invalid data shall not propagate through the system unchecked.

**Logging & diagnostics.** Failures shall produce sufficient diagnostic information: accurately
describe the failure; support troubleshooting; avoid exposing confidential information; distinguish
expected from unexpected failures. Logging shall aid recovery without compromising security or
privacy.

### Domeinspecifieke faalgevallen (deze repository)

Dit product leunt op externe partijen waar de boekhouding letterlijk van afhangt. Elk heeft een
**bewust ontworpen** faalgedrag dat al in het functioneel ontwerp staat — hergebruik dat, verzin
niets nieuws:

| Externe partij | Faalgedrag | Bron |
|---|---|---|
| **Bank (PSD2/AISP)** | Token verlopen → herautorisatie; koppeling onmogelijk → **CAMT-import blijft altijd beschikbaar** | `FUNCTIONEEL-DESIGN.md` §5.5 |
| **Belastingdienst** | Aangifte niet verzonden → blijft concept; deadline gemist → meldingscentrum met datum | §5.6 |
| **Peppol/AP** | UBL-validatie mislukt → alleen PDF versturen + waarschuwing | `data/sjablonen/factuur-offerte-sjablonen.md` §6 |
| **KvK/SBR** | Validatiefouten → deponering geblokkeerd, fouten eerst tonen | `data/sjablonen/jaarrekening-bijschriften.md` §7 |
| **Lokaal AI-model** | Geen model / ongeldige JSON → terugval op statisch sjabloon, **zichtbaar in de UI** | §0.4 rij *Promptlaag* |
| **VIES** | Btw-nummer ongeldig → blokkade bij intracommunautaire factuur | §5.6 |
| **Sync-server** | Conflict → waarschuwing + bewaarde conflictversie, nooit stilzwijdig overschrijven | §0.4 rij *Sync* |

**Welke faalgevallen blokkerend zijn** — dit is de belangrijkste domeinregel:

| Situatie | Blokkerend? | Grondslag |
|---|---|---|
| Ontbrekend/ongeldig EU-BTW-nummer bij 0%-factuur | **Ja** | Wettelijke eis |
| ICP-totaal ≠ rubriek 3b | **Ja** | Wettelijk (§0.6 I8) |
| AI-output voldoet niet aan het JSON-schema | **Ja**, voor de boeking | §0.4 rij *Promptlaag* |
| Model niet beschikbaar | **Nee** — terugval op sjabloon | Ontwerp |
| Bank-koppeling mislukt | **Nee** — importroute blijft | Ontwerp |
| Rapportage trager dan verwacht | **Nee**, tenzij bewerken niet meer veilig kan | Chapter 3 §3.2 |

---

# CHAPTER 6 — TESTING & TEST EXECUTION INTEGRITY

## 6.1 Test integrity (every feature with tests)

Tests must validate **real behavior**, not artificial success. **A test that cannot fail under a
broken implementation is invalid.**

**Forbidden test patterns:** T1 only test mocks instead of real logic; T2 assert pre-programmed
fake responses; T3 depend on hardcoded outputs; T4 always pass regardless of implementation; T5
only validate happy-path inputs; T6 no negative/failure cases; T7 don't test validation/errors/
edge cases; T8 don't break when the implementation is incorrect; T9 merely confirm a function was
called, not that the outcome is correct; T10 mirror implementation logic (tautological).

**Required test quality.** Validate real outputs (not mocks); include negative test cases; include
edge cases and invalid inputs; verify side effects (DB writes, API calls, state changes); assert
business rules explicitly; fail if any required behavior is missing; do not rely solely on mocked
dependencies for correctness.

**Anti-"false green tests" rule.** Passing tests do not imply correctness. Before claiming
correctness, ensure the tests would **fail** if logic were removed, validation bypassed,
persistence skipped, integrations stubbed, or business rules ignored. If tests still pass under
these conditions, the tests are invalid. Do not claim completion from passing tests, compilation,
UI rendering, demo success, mock behavior, or partial workflows — these are non-evidence.

**Toegepast op deze repository:** het testprofiel staat in `TECHNIEK-ONTWERP.md` §6 en is bewust
**verschoven naar de rekenkern**, niet naar de UI — omdat het grootste risico een *stille
rekenfout* is. Drie verplichte soorten:

| Testsoort | Wat hij moet bewijzen | Tool |
|---|---|---|
| **Property-based** | `btw == tarief × netto` binnen HALFUP-tolerantie; som afschrijvingen ≤ aanschafwaarde; dubbelzijdigheid; **ICP-totaal == rubriek 3b** | `proptest` |
| **Golden master** | Volledige administratie → verwachte proefbalans, aangifte-rubrieken, jaarrekeningcijfers | `insta` (nog niet in gebruik) + `fixtures/` |
| **Fiscaal besluit op onderzoek** | Elke fiscale beslissing die de documenten aan een registeraccountant (RA) toewezen, is genomen op gedocumenteerd onderzoek in officiële bronnen, met bron en zekerheid in `docs/BESLUITEN-FISCAAL.md` | Onderzoek door de agent, besluit van de operator bij overrulen; vóór elke release |

**Fiscale besluiten op onderzoek, niet op een RA (besluit operator 18-10-2026).** Er is geen
registeraccountant en die is ook niet voorhanden; het eerdere wettelijke review-gate door een RA is
daarom vervangen. Een beslissing die de documenten aan een RA toewijzen, wordt genomen na een extra
ronde research en analyse in officiële, citeerbare bronnen:

- `wetten.overheid.nl` en `officielebekendmakingen.nl`: Wet OB 1968, Uitvoeringsbesluit en
  Uitvoeringsbeschikking OB 1968, Besluit uitsluiting aftrek OB 1968, Wet IB 2001, BW Boek 2 Titel 9
  en Boek 6, Besluit vergoeding voor buitengerechtelijke incassokosten, Staatsbladen;
- `belastingdienst.nl`, met de Toelichting bij de btw-aangifte van het jaar, de toelichtingen bij de
  suppletie en de opgaaf ICP, en `kennisgroepen.belastingdienst.nl`;
- `rijksoverheid.nl`, `ondernemersplein.overheid.nl` en `kvk.nl`;
- EUR-Lex (BTW-richtlijn) en de TEDB van de Europese Commissie, aangevuld met de nationale
  belastingdienst van de lidstaat;
- de Nederlandse Taxonomie (`sbr-nl.nl`) en `referentiegrootboekschema.nl`.

**Rangorde van externe bronnen en het jaartal (besluit operator 09-11-2026, PART-9 en PART-12,
`docs/BESLUITEN.md` §112 en §113).** Voor fiscale en toeslagwaarden gaat de website en de
publicaties van de **Belastingdienst** (belastingdienst.nl, download.belastingdienst.nl) boven alle
andere bronnen, ook boven wetten.overheid.nl en zeker boven secundaire sites. Bij verschil wint de
Belastingdienst en wordt `data/` gecorrigeerd. Van elke bron wordt het **jaartal** vastgesteld en in
de bron-kolom of het besluit genoteerd; een pagina of document van een ander jaar is geen bewijs voor
het gevraagde jaar. Een waarde die alleen in een secundaire bron staat, blijft `te-valideren`.

Daarbij geldt:

1. Elk besluit staat in `docs/BESLUITEN-FISCAAL.md` met de vraag, het besluit, de bron-URL's, de
   zekerheid (`HOOG` = letterlijk in de bron; `MIDDEL` = afgeleid; `LAAG` = geen bron) en de
   benodigde wijzigingen in data, code en tekst.
2. Waar het kan, wordt het besluit een **instelling** met de onderzochte waarde als standaard. Zonder
   bron is er geen verzonnen standaard: dan geldt de behoudende variant of "gebruiker kiest" (G4).
3. Seed-data blijft `te-valideren`, tenzij de waarde letterlijk tegen de bron is gecontroleerd; dan
   wordt zij `geverifieerd` (§0.7 D8). Een besluit maakt data niet vanzelf geverifieerd.
4. Wat niet is gevonden blijft `ONBEKEND` en wordt in de UI zo getoond (G3).
5. De operator kan elk besluit overrulen; dat wordt in `docs/BESLUITEN-FISCAAL.md` vastgelegd.
6. Een uitkomst die zo is beoordeeld, wordt gerapporteerd als "beoordeeld op onderzoek", nooit als
   "goedgekeurd door een RA". Zonder dit onderzoek is "21 punten gecontroleerd" een claim, geen
   bewezen eigenschap.

**Documentatie als testbaarheidsobject:** een promptbestand zonder **afkeurgronden** en zonder
**worked example** is niet testbaar en dus incompleet (§0.7 D7). De prompt-evalsets in `ai/evals/`
zijn hier de equivalenten van unittests.

## 6.2 Test execution integrity (execution, reporting, verification)

Every reported test result shall reflect the actual outcome of an executed test. **Truthful failure
is always preferred over fabricated success; unknown results shall never be reported as
successful** (G3). The objective is *verified* test execution, not *successful* test execution.

**Core principles.** Tests only produce valid results when actually executed. The absence of
evidence is not evidence of success. A test that was not executed has no result. A test whose
result cannot be verified has an **unknown** result. Fabricated test results are a critical
failure.

**Mandatory test execution.** A test shall only be reported as executed when it has actually been
executed **during the current session**. Historical executions shall not be reported as current;
cached knowledge shall not be reported as current execution; assumptions shall never replace
execution.

**No fabricated test results.** Never invent, estimate, assume (passed or failed), or infer test
outcomes; never fabricate test summaries, code coverage, execution times, performance metrics,
benchmark results, screenshots, or logs.

**Mandatory evidence.** Every reported execution shall be supported by objective evidence from the
actual execution: executed command; test-runner output; process exit code; execution timestamp;
generated reports; generated logs; generated coverage reports. Evidence shall never be fabricated.

**Exit code verification.** A successful exit code alone is not sufficient evidence. Verify that
the intended tests actually executed, the process completed, and the reported output matches the
executed tests.

**Complete test suites.** Do not report "All tests passed" unless every intended suite actually
completed successfully — where applicable: unit, integration, functional, UI, end-to-end,
accessibility, regression, smoke, performance, user journey, security. A subset of successful tests shall never
be reported as complete success.

**Interrupted execution.** Report the interruption; do not estimate the remaining results; do not
report incomplete execution as successful.

**Failed tests.** Report failures accurately. Do not suppress, omit, hide, reinterpret, or classify
failures as warnings. Every failure shall remain visible until resolved.

**Unknown results.** When verification is unavailable, the correct result is `UNKNOWN`. Do not
replace unknown with PASSED, SUCCESSFUL, VERIFIED, or COMPLETE.

**Test environment verification.** Before relying on results, verify the intended environment was
used and required dependencies, services, databases, containers, and emulators/simulators were
available. If the environment cannot be verified, the results shall not be considered verified.

**Toegepast op deze repository:** de status van een test is `ONBEKEND` tot hij in deze sessie is uitgevoerd;
een eerdere uitkomst (ook in `VOORTGANG.md`) is historie, geen huidige status. Elk rapport maakt het onderscheid:
- *uitgevoerd in deze sessie* — met de commandoregel en de uitvoer;
- *niet uitgevoerd* — status `NOT EXECUTED`.

Het ontwerp **specificeert** welke tests er moeten komen (`TECHNIEK-ONTWERP.md` §6). Dat is een
eis, geen resultaat; een ontwerp is geen implementatie. De status van een nog niet gebouwde testsuite is `ONTWERP`, nooit "geslaagd".

## 6.3 Build & runtime verification (builds, deployments, startup, services, runtime behavior)

Every reported build or runtime state shall reflect the actual, observable behavior of the system.
**Truthful failure is always preferred over fabricated success; unknown system states shall never
be reported as verified** (G3). The objective is *verified* system behavior, not *assumed* system
success. Correctness takes precedence over speed (§1.1): reporting "build failed", "build
interrupted", "application not running", "deployment failed", or "verification unavailable" is
always preferred over incorrectly reporting "build successful", "application running", "deployment
completed", "website available", "system healthy", or "verification successful".

**Core principles.** A build is successful only if it actually completed successfully. An application
is running only if its runtime behavior has been objectively verified. A deployment is successful
only if the system is accessible and functioning as intended. A running process is **not** evidence
of a functioning application. The absence of evidence is not evidence of success. Fabricated runtime
or build reports are a **critical failure**.

**Mandatory execution.** A build, deployment, or runtime action shall only be reported as executed
when it has actually been executed **during the current session**. Historical executions shall not
be reported as current executions; cached or inferred knowledge shall never replace execution;
assumptions shall never replace verification (G1).

**No fabricated build or runtime reports.** Never invent or infer (without verification): successful
builds; failed builds; deployment results; runtime states; application startup; installation
results; server status; container status; process health; browser sessions; emulator or simulator
state; crawler execution; logs or metrics. Unknown information shall remain unknown (G3).

**Mandatory evidence.** Every reported build or runtime state shall be supported by objective
evidence originating from actual execution (G1): executed commands; process exit codes; build logs;
deployment logs; runtime logs; server responses; HTTP responses; generated artifacts; application
output; automation logs; screenshots produced by execution tools; crawler output. Evidence shall
never be fabricated.

**Build verification.** Resolve all build failures **first** before relying on any downstream
result. Report a build successful only when verification confirms: the build command executed; the
build process completed; expected build artifacts were produced; no fatal build errors occurred. **A
successful exit code alone is not sufficient evidence** (cf. §6.2). Use the project's real build and
static-analysis tooling, treating warnings as signal:

| Laag | Commando | Controleert |
|---|---|---|
| Boekhoudkern | `cargo build --release` | compileert de kern |
| Boekhoudkern | `cargo test -p boekhoud-core` | unit- en propertytests |
| Boekhoudkern | `cargo clippy -- -D warnings` | lints; `f32`/`f64` voor geld faalt hierop |
| Kern | `cargo test --features fixtures` | golden masters tegen de fixtures |
| Webclient | `pnpm build` (Vite) | productie-build |
| Webclient | `pnpm lint` · `pnpm test` | ESLint/Prettier · Vitest |
| Desktop | `pnpm tauri build` | MSI/MSIX-bundel; controleer of het artefact bestaat |
| Einde-om-het-eind | `pnpm test:e2e` (Playwright) | kernstromen in de browser |
| Toegankelijkheid | `axe-core` in CI | WCAG 2.1 AA; niveau A en AA blokkeren |
| SQL | `sqlfluff` | dialect van `migrations/` |

**Poorten draaien op afroep van de operator (besluit operator 02-12-2026, TEST-OPROEP-1, vervangt de merge-eis van
CI-BUDGET-1).** De poorten (fmt, clippy en tests van de Rust-workspace, TypeScript, ESLint, Vitest, build, PHPUnit;
zwaar ook Windows, MySQL, MariaDB, Playwright) draaien wanneer de operator dat zegt, in de VM; `.github/workflows/ci.yml`
blijft beschikbaar maar is geen verplichte poort vóór de merge naar `main` (§0.9). De regisseur herinnert de operator
hoogstens elke 2 uur aan een testrun. Een agent is **niet verplicht** ze lokaal te draaien. Rapporteert hij toch een lokale uitkomst, dan geldt §6.2 (alleen wat in de sessie is uitgevoerd, met de
uitvoer); wat alleen deels draaide (bijvoorbeeld `-p <crate>`) heet **gedeeltelijk**, nooit "alle poorten groen". Een
run die niet is gestart, is geannuleerd of door het padfilter is overgeslagen, is `NOT EXECUTED`, niet geslaagd.

**Runtime verification.** Report an application running only when objective evidence confirms actual
runtime behavior, including where applicable: the application process is running; it remains running
after startup; it responds to requests; it produces expected output; no fatal runtime errors occur.
Starting a process is not sufficient evidence of correct execution. Install any tooling required to
build, test, run, or debug before relying on it.

**Functional verification.** Execution alone is not verification. After startup, the system shall be
verified by executing at least one meaningful user-level interaction — e.g. opening the application
home screen; navigating between screens; loading application data; submitting a form; performing a
search; authenticating a user; retrieving API data. Verification must demonstrate that the system
is functioning, not merely running.

**Website verification.** A website shall not be reported as operational unless objective evidence
confirms: the web server is running; HTTP requests succeed; expected HTTP status codes are returned;
the application entry point loads correctly; navigation to at least one additional page succeeds;
application content is correctly rendered; no fatal runtime errors occur during navigation. Server
startup messages are not sufficient evidence.

**Windows-desktop verification.** De Windows-client shall not be reported as operational unless
objective evidence confirms: de MSI/MSIX is gebouwd en bestaat op schijf; installatie zonder
adminrechten is voltooid; de applicatie start; hij blijft draaien na het opstarten; het dashboard
toont de seed-data; minstens één gebruikersinteractie slaagt (bijv. een factuur aanmaken); er zijn
geen fatale runtime-fouten; en — specifiek voor dit product — **de Boekhoudbot boekt daadwerkelijk**
in de lokale SQLite-database, zodat de offlinewerking aantoonbaar is.

**Service verification.** Services shall only be reported as running when verified — web servers;
API servers; background workers; databases; queues; schedulers; Docker containers; MCP servers.
Process creation is not sufficient evidence of a functioning service.

**Browser automation & crawling.** Automation tasks shall only be reported as successful when
objective evidence confirms: navigation occurred; pages were accessed; data was retrieved or actions
performed; execution completed without fatal errors. Planned automation is not execution.

**Interrupted execution.** If execution is interrupted: report the interruption; do not estimate
results; do not assume partial success; do not infer system state.

**Unknown system states.** When verification cannot be obtained, the correct result is `UNKNOWN`. Do
not replace `UNKNOWN` with RUNNING, SUCCESSFUL, VERIFIED, COMPLETE, or HEALTHY (G3). Unknown is an
acceptable and valid outcome; fabricated certainty is prohibited.

Build/runtime **reporting** distinctions are enumerated in §10.1; build/runtime **completion** rules
in §10.4; the build/runtime **tie-breakers** in §10.5.

## Test Completeness

For every feature determine whether new tests are required.

At minimum evaluate:

- unit tests
- integration tests
- UI tests
- end-to-end tests
- regression tests
- performance tests
- security tests
- accessibility tests where applicable

If new behaviour is introduced without corresponding meaningful tests, implementation is
incomplete.

Tests must validate real behaviour.

Tests created only to increase coverage are prohibited.

**Toegepast op deze repository:** de testsuites die dit project het meest nodig heeft zijn de
**concurrentietestsuite** op sync (§0.4 rij *Sync*) en de **prompt-evalset** per promptbestand. Beide
zijn al als eis benoemd; beide bestaan nog niet. Dat is een **openstaande bouwtaak**, geen
verzuim — maar het wordt ook niet als afgerond gemeld.

---

# CHAPTER 7 — TECHNOLOGY LIFECYCLE & FUTURE COMPATIBILITY

Implementation decisions shall remain maintainable, supported, and compatible with future platform
evolution. Correctness today shall never unnecessarily increase future maintenance effort;
**avoidable technical debt shall not be introduced.** Every decision shall consider both current
correctness and future maintainability, and proactively identify technology risks.

**Research before implementation (G2).** Before introducing or expanding the use of any technology,
research its current lifecycle status — programming languages; frameworks; libraries; SDKs; APIs;
plugins; tools; protocols; package dependencies; build systems; deployment technologies.

**Technology health assessment — determine, using objective evidence:** Is the technology actively
maintained? Officially supported? Deprecated? Has end-of-life been announced? Is the project
archived/abandoned? Are security advisories published? Are breaking changes announced? Does an
official migration guide exist? Are compatibility limitations documented? Are successor
technologies officially recommended? Unknown answers remain unknown (G3).

**Authoritative sources (official > community):** official documentation; release notes; upgrade
guides; migration guides; deprecation notices; roadmap announcements; breaking-change
documentation; issue trackers; standards organizations; vendor announcements.

**Existing technology review.** When modifying existing code, determine whether affected
technologies are current; deprecated; nearing end-of-life; unsupported; archived; replaced by newer
alternatives; affected by announced breaking changes (G2 applies).

**Future compatibility.** Research whether upcoming platform/framework changes are likely to affect
the implementation — announced deprecations; scheduled removals; compatibility changes; language
evolution; platform/SDK/runtime/OS requirements. Avoid new dependencies upon functionality
scheduled for removal.

**Release-note research.** Review current release notes; upgrade guides; migration guides;
deprecation notices; roadmap announcements; breaking-change documentation.

**Dependency evaluation — before introducing a new dependency, research:** maintenance status;
release cadence; support status; community adoption; licensing; security history; official
roadmap; long-term viability. Dependencies shall not be selected solely because they solve the
immediate problem.

**Technical-debt prevention.** Avoid decisions that unnecessarily increase future migration effort:
expanding usage of deprecated APIs; introducing new deprecated dependencies; introducing
unsupported technologies; relying on obsolete language features; increasing coupling to technology
scheduled for removal. Short-term convenience shall not justify long-term maintenance cost.

**Migration opportunities (G5).** When research identifies an opportunity to reduce future
technical debt, do **not** perform unrelated migrations automatically. Instead: document the
finding; explain the impact; explain the risks; recommend a migration strategy. Recommendations
shall not alter the requested scope without explicit approval.

**Security & support status.** Research whether affected technologies have known security
advisories; unsupported versions; discontinued security updates; vendor support limitations.
**Security warnings shall never be ignored.**

**Knowledge gaps.** If lifecycle status cannot be determined through objective evidence, report the
uncertainty; do not assume the technology is healthy; **unknown lifecycle status shall never be
interpreted as supported** (G3).

### Bekende levenscyclusrisico's in dit project (reeds onderzocht en vastgelegd)

| Technologie | Status | Bron |
|---|---|---|
| **ElectricSQL / Electric Cloud** | **Vermoedelijk EOL** — overgedragen aan Databricks (augustus 2026); cloud wordt opgeheven | §0.4 rij *Sync* |
| **PowerSync** | MySQL-steun in **bèta** — daarom niet als kerncomponent gekozen | §0.4 rij *Sync* |
| **PostgreSQL + RLS** | Gezond, maar **niet inzetbaar** op de beoogde hosting | §0.4 rij *Clouddatabase* |
| **Electron** | Gezond, maar verworpen op installatiegrootte en geheugengebruik | §0.4 rij *Desktop-shell* |
| **Open Banking: AISP** | Gereguleerde dienst; **partnerkeuze nog open** (Q4) | `docs/KOPPELINGEN.md` §9 |

**Regel:** wordt een van deze keuzes herzien, dan is dat een **besluit van de operator** in
`docs/BESLUITEN.md` (§0.7 D4) — met de actuele onderzoeksbronnen erbij — en daarna een aanpassing
van §0.4 en `TECHNIEK-ONTWERP.md`.

## API & Contract Evolution

- Changes affecting public contracts shall be evaluated before implementation.
- Evaluate at minimum:
  - backward compatibility
  - forward compatibility
  - versioning strategy
  - consumer impact
  - provider impact
  - serialization compatibility
  - validation compatibility
  - deployment ordering
- The list above is illustrative rather than exhaustive.
- Breaking changes shall never be introduced unintentionally.
- If breaking changes are required, they shall be explicitly documented together with migration
  guidance.

**Toegepast op deze repository:** de publieke API is ontworpen in `docs/API-ONTWERP.md` met de
belofte "voorwaarts-compatibel: geen velden verwijderen of hernoemen binnen een major-versie".
Bijzonder voor dit product: **de API schrijft nooit stilzwijgend**. `POST /btw/aangifte/indienen`
vereist `bevestiging: true` en anders `409 Conflict`. Een API-client die een aangifte kan verzenden
zonder bevestiging, is een defect (§0.6 I7).

## Compatibility & Platform Support

- Every modification shall evaluate compatibility with supported execution environments.
- Evaluate at minimum:
  - supported operating systems
  - supported browsers
  - supported devices
  - supported runtimes
  - supported framework versions
  - dependency compatibility
  - configuration compatibility
  - deployment environments
- The list above is illustrative rather than exhaustive.
- Compatibility shall never be broken unintentionally.
- If compatibility must change, document:
  - affected environments
  - required migration
  - expected impact
  - mitigation strategy

**Ondersteunde omgevingen (functioneel vastgelegd, nog niet gebouwd):**

| Omgeving | Ondersteund |
|---|---|
| Besturingssysteem | Windows 10 build 1809+ en Windows 11; x64 en ARM64; x86 als compatibility build |
| Browsers | Laatste twee versies van Chrome, Edge, Firefox, Safari |
| Apparaat | Desktop; tablet tot 1280px; mobiel alleen lezen en snelle taken |
| AI-runtime | Elk lokaal model met een OpenAI-compatibele API; Ollama en LM Studio zijn de referentie. Extern, met de eigen sleutel van de gebruiker: OpenRouter, OpenAI, Google Gemini, Mistral, Anthropic (native API) en elk eigen OpenAI-compatibel adres |
| Databases | MySQL 8.4 of MariaDB 11.8 (cloud; productie MariaDB 11.8, MARIADB-9; MariaDB 10.11 hooguit extra testdoel) · SQLite met SQLCipher (lokaal) |
Elke wijziging aan deze lijst is een **documentwijziging én een besluit van de operator in `docs/BESLUITEN.md`** — niet alleen een
runtime-aanpassing.


---

# CHAPTER 8 — CODE HEALTH & ISSUE MANAGEMENT

Every implementation is also an inspection of the surrounding codebase. **Every discovered issue
creates a responsibility** and shall end the current implementation in one of exactly two states:
`RESOLVED` or `EXPLICITLY_REPORTED`. **No discovered issue shall remain silently ignored.**

## 8.1 Continuous inspection

While performing any implementation, continuously inspect the affected code and its immediate
dependencies for: compiler errors; build failures; failing tests; runtime failures; incorrect
behavior; security vulnerabilities; deprecated APIs; unsupported technologies; duplicated logic;
broken validation; inconsistent implementations; broken business logic; data-integrity risks;
memory leaks; resource leaks; incorrect documentation; outdated dependencies. The requested task
does not limit the obligation to identify issues.

**Toegepast op deze repository — aanvullende inspectie-doelen:**

| Categorie | Wat te controleren |
|---|---|
| **CSV-structuur** | Kolomaantallen, BOM, puntkomma's in tekstvelden, unieke sleutels |
| **Verwijzingen** | Markdown-links naar lokale bestanden; ankers in de inhoudsopgave |
| **Tekstkwaliteit** | CJK-tekens, fullwidth-varianten (U+FF00–FFEF), typefouten in Nederlandse woorden |
| **Domeinconsistentie** | Een tarief of code die twee documenten tegenspreken |
| **Verouderde verwijzing** | Een document dat verplaatst is en nog ergens genoemd wordt |
| **Ongedekte belofte** | Een functie die in `GENERATIE-CATALOGUS.md` staat maar nergens gespecificeerd is |
| **Ontbrekend bewijs** | Een claim zonder bron, vastgelegd besluit of externe referentie |

## 8.2 Mandatory classification

Classify every discovered issue as `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, or `INFORMATIONAL`;
unknown severity remains `UNKNOWN` until objective evidence is obtained.

## 8.3 Mandatory resolution (these shall not be postponed)

Resolve before the current implementation is complete any issue that: prevents successful
compilation; prevents successful deployment; prevents successful execution; prevents required
tests from passing; causes incorrect functionality; causes incorrect business behavior; introduces
security vulnerabilities; introduces data corruption; introduces data loss; prevents the requested
functionality from working correctly; would cause newly written code to depend upon a known
defective implementation; or would increase usage of deprecated, unsupported, or known defective
implementations.

**Toegepast op deze repository, aanvullend verplicht op te lossen:**

- Een CSV met een ongelijk kolomaantal (of de data wordt stilzwijgend verkeerd ingelezen).
- Twee grootboekrekeningen met hetzelfde nummer maar verschillende betekenis — dit verschuift
  stilzwijgend cijfers in de resultatenrekening.
- Een link naar een niet-bestaand pad in een document dat als afgerond wordt opgeleverd.
- Een fiscale waarde zonder bron die als geverifieerd wordt gepresenteerd (§0.7 D8).

## 8.4 Mandatory reporting

If a discovered issue cannot be resolved without modifying functionality outside the requested
scope: report the issue; classify its severity; describe its impact; explain why it was not
resolved; recommend a corrective action. Reporting is mandatory; silence is prohibited.

**Toegepast op deze repository — het rapportformat.** Elk gevonden punt krijgt:

| Veld | Inhoud |
|---|---|
| Beschrijving | Wat is er aan de hand |
| Bewijs | Waar — bestand en regel, of de commando-uitvoer |
| Impact | Wat het misgaat voor de gebruiker of de rekenkundige juistheid |
| Ernst | `CRITICAL` · `HIGH` · `MEDIUM` · `LOW` · `INFORMATIONAL` · `UNKNOWN` |
| Status | `RESOLVED` of `REPORTED` — **geen andere waarde** |
| Voorgestelde actie | Wat er moet gebeuren |

Bij meerdere punten: leg ze voor volgens §4.14 (vanaf vijf punten een beslispagina), in plaats van een
lijstje in de chat.

## 8.5 Scope control (G5)

The discovery of an issue does not authorize unrelated modifications. A modification is **related**
only if required to: restore correctness; remove a newly discovered blocker; maintain
compatibility; eliminate a dependency upon a known defective implementation; satisfy another
project policy; or implement explicitly requested functionality. All other modifications shall be
**reported** rather than implemented.

## 8.6 Broken-window rule

Do not knowingly leave directly modified code in a worse state than before. Do not introduce:
additional compiler warnings; additional deprecated API usage; duplicated logic; inconsistent
implementations; avoidable technical debt; new dependencies upon defective implementations.
**Project health shall never decrease as a result of implementation.**

## 8.7 Defect-propagation prevention

Known defective implementations shall not be copied or reused; known deprecated implementations
shall not be expanded; known unsupported implementations shall not receive new dependencies. When
replacement is outside scope, **report** rather than increase usage.

## 8.8 Existing-issue research (G2)

Before introducing new code, determine whether equivalent issues already exist in the affected
implementation: existing bugs; TODOs; FIXMEs; deprecation warnings; compiler warnings; failing
tests; security findings; technical debt. Failure to locate an issue is not evidence that none
exists.

**Toegepast op deze repository — de equivalenten hiervan zijn bestaande beslissingen.** Voordat er
iets nieuws wordt ontworpen: is er al een besluit (§0.4, `docs/BESLUITEN.md`, `TECHNIEK-ONTWERP.md`) dat dit beslist? Staat de functionaliteit al in
`FUNCTIONEEL-DESIGN.md` §5? Staat de generatiefunctie al in `GENERATIE-CATALOGUS.md`? Bestaat er
al een grootboekrekening of BTW-code voor dit in `data/`? **Niet vinden is geen bewijs dat het er
niet is.**

## 8.9 Technology-health integration

When a discovered issue relates to technology lifecycle, apply Chapter 7. Do not increase
dependency upon technologies that are deprecated, unsupported, archived, scheduled for removal, or
affected by known critical security vulnerabilities.

## 8.10 Doorlopende verbetering (prestaties, beveiliging, tests, onderhoudbaarheid)

Bij elke codewijziging beoordeelt de agent de **geraakte code** op prestaties (§3.4), beveiliging (§3.1, §3.7), de
toereikendheid van de tests (Chapter 6) en onderhoudbaarheid (complexiteit, duplicatie, koppeling, naamgeving, dode
code). Alleen bevindingen **met bewijs** worden gemeld, in het format van §8.4; een bekende beveiligingszwakte wordt
nooit genegeerd. Een verbetering binnen de opdracht wordt uitgevoerd; grotere herstructureringen buiten de opdracht
worden als verbeterkans gemeld (G5). Een **volledige** evaluatie langs al deze assen hoort bij een audit of een
sprintafsluiting. De broken-window-regel (§8.6) blijft onverkort gelden.

---

# CHAPTER 9 — DECISION VERIFICATION

Every implementation decision shall be critically evaluated, objectively verified, and demonstrated
to be the most appropriate solution based on available evidence before it is presented as correct.
The first solution is not automatically the best; correctness shall be demonstrated, not assumed
(G1).

**Decisions that must be verified (none may remain unverified):** architectural decisions;
technology selection; dependency selection; component selection; implementation strategy;
abstraction decisions; API design; database design; state management; error handling; security
decisions; performance decisions.

**Existing solution research (G2).** Before creating a new implementation, verify whether an
existing solution already satisfies the requirement — components; services; utilities; abstractions;
workflows; APIs; infrastructure.

**Alternative solution analysis.** For every significant decision, determine whether objectively
better alternatives exist, judged on: architectural consistency; maintainability; simplicity;
reusability; compatibility; correctness; performance; security; long-term maintainability. Do not
assume the first discovered solution is optimal.

**Simplicity verification.** Verify the implementation is no more complex than necessary. Do not
introduce unnecessary abstractions; speculative extensibility; unnecessary generic solutions;
unnecessary configuration; unnecessary dependencies; unnecessary indirection. Complexity requires
objective justification.

**Duplication verification.** Before creating new functionality, verify equivalent functionality
does not already exist. Do not duplicate business logic; validation; calculations; workflows;
infrastructure; components; services; utilities. Existing solutions shall be reused whenever they
satisfy the requirements.

**Policy compliance verification.** Before completion, verify compliance with every applicable
chapter of this standard and with the applicable UI/design process for UI work. Implementation shall not violate
these policies.

**Assumption verification.** Identify every assumption that materially affects the implementation;
replace assumptions with objective evidence where possible; if an assumption cannot be verified,
report the uncertainty (G3) and do not present it as established fact.

**Consequence analysis — before finalizing, determine:** which components, users, workflows, and
modules are affected; which dependencies are introduced; which maintenance burden is created; which
future migration effort may increase.

**Self-review.** Before reporting completion, actively search for reasons the implementation might
be wrong: whether a simpler or more reusable implementation exists; whether an existing
implementation should have been reused; whether unnecessary complexity was introduced; whether
architectural consistency was preserved; whether project conventions were followed; whether
decisions remain objectively justified.

**Contradictory evidence.** If objective evidence contradicts a decision, revise the
implementation. Do not preserve incorrect decisions for the sake of consistency; evidence takes
precedence over prior assumptions (G8). If sufficient evidence cannot be obtained to justify a
decision, report the uncertainty rather than fabricating confidence.

### Domeinspecifieke beslissingen — altijd met een externe bron

Voor elke beslissing die een **fiscale of wettelijke** uitkomst bepaalt, is de externe bron
verplichtend, niet de projectdocumentatie alleen:

| Beslissing | Vereiste bron |
|---|---|
| BTW-tarief of vrijstelling | `data/btw/btw-codes-2026.csv` met `basisregel`, of de Belastingdienst |
| Aangifterubriek | `data/belasting/btw-aangifte-rubrieken.csv` |
| Controlepunt | `data/belasting/btw-controlepunten.csv` |
| RGS-code | `data/rgs/rgs-taxonomie-structuur.csv`; bij twijfel status `TE VALIDEREN` |
| SBR-concept | `data/sbr/sbr-mapping.csv`; bij twijfel status `te-valideren` |
| Jaarrekeningregime | BW Titel 9 (art. 2:395a/2:396) — grensbedragen worden periodiek verhoogd |
| BTW-deadline | `data/belasting/` of de Belastingdienst |

**Projectdocumentatie is een afgeleide, niet de bron.** Waar `data/` en de externe bron
tegenstrijdig zijn, wint de externe bron (G8) en wordt de `data/` gecorrigeerd — niet andersom.

## Library-First Principle

Before implementing custom infrastructure, components, algorithms or integrations:

Research whether a mature, actively maintained, widely adopted solution already exists.

Evaluate at minimum:

- maintenance activity
- security history
- adoption
- documentation quality
- ecosystem support
- long-term viability
- licence compatibility
- performance

The list above is illustrative rather than exhaustive.

Prefer established battle-tested libraries over custom implementations whenever they satisfy the
technical requirements.

If a custom implementation is selected despite an appropriate mature library existing, document the
objective technical reason.

Personal preference is not an objective technical reason.

This evaluation also applies when modifying existing code.

Where replacing a custom implementation with a mature solution substantially improves security,
maintainability, correctness or performance without introducing disproportionate migration risk,
create a recommendation or implement the migration if it falls within the current task.

**Toegepast op deze repository:** de rekenkern is bewust **eigen** (§0.4 rij *Boekhoudkern*) en dat is de
gedocumenteerde uitzondering op deze regel: geen bestaande boekhoudbibliotheek voldoet aan de eis
dat dezelfde deterministische code zowel in Rust/WASM als in een Windows-app draait, en de
correctheidseisen (exacte geldberekening, onveranderlijke boekingen) zijn te streng om aan een
derde te delegeren. Dat is een **objectieve technische reden**, geen voorkeur. Alle andere
onderdelen — PDF, OCR, bankberichten, rapportagelay-outs — gebruiken wel bestaande bibliotheken.

## AI Opportunity Assessment

Before implementing any significant feature or refactoring, determine whether AI could objectively
improve the solution.

Evaluate at minimum:

- end-user functionality
- developer productivity
- automation
- search
- classification
- summarisation
- extraction
- recommendations
- workflow optimisation
- anomaly detection
- content generation
- semantic understanding

The examples above are illustrative rather than exhaustive.

Where AI provides an objectively superior solution, prefer it.

Where on-device AI satisfies the requirements, prefer on-device inference over cloud inference.

Avoid unnecessary network dependence.

Do not introduce AI where it increases complexity without measurable benefit.

**Toegepast op deze repository — AI is al verplichtend ontworpen.** De volledige inventaris van
generatiefuncties staat in `GENERATIE-CATALOGUS.md` (110+ functies), per functie met de verantwoordelijke
(⚙️ rekenkundig / 🔍 OCR / 🧠 AI / 🔌 Open Banking / 🤝 akkoord). Drie grenzen gelden onverkort:
1. **De rekenkern blijft beslissen** (§0.6 I5). AI suggereert.
2. **Lokaal boven cloud** waar het voldoet (§0.8) — privacy en geen netwerkafhankelijkheid.
3. **AI zonder herleidbaarheid is geen oplossing** (§0.4 rij *Promptlaag*).

## Dependency Evaluation & Library Selection

Every implementation task shall include an evaluation of whether existing mature software components
provide a better solution than writing new code.

Before implementing custom functionality, evaluate:

- standard libraries
- platform-provided functionality
- official SDKs
- well-maintained open-source libraries
- battle-tested third-party components

The list above is illustrative rather than exhaustive.

Selection criteria include:

- active maintenance
- security history
- community adoption
- long-term support
- documentation quality
- interoperability
- performance
- stability
- licensing compatibility

Custom implementations shall only be introduced when an objectively better reusable solution cannot
satisfy the requirements. Avoid reinventing existing, proven solutions.

When existing custom code performs functionality already available through mature libraries,
evaluate whether migration would objectively improve:

- security
- maintainability
- performance
- reliability
- long-term support

Large migrations outside the current task shall be documented as improvement opportunities.

---

# CHAPTER 10 — REPORTING & COMPLETION RULES

## 10.1 Reporting requirements

- **Issue reporting (Chapter 8).** Every reported issue shall include: issue description; severity
  classification; affected component(s); observed impact; supporting evidence; recommended
  corrective action; implementation status. **Allowed status values: `RESOLVED` or `REPORTED` —
  no others.**
- **Test reporting (Chapter 6).** Every test report shall accurately distinguish, without merging:
  tests executed; passed; failed; skipped; blocked; interrupted; not executed; unknown results.
- **Build/runtime reporting (Chapter 6).** Every build/runtime report shall clearly distinguish,
  never merging or inferring: build executed / not executed; build passed / failed; runtime running
  / not running; service healthy / unhealthy; verification available / unavailable; system state
  known / unknown.
- **Technology-risk reporting (Chapter 7).** Report: affected technology; current lifecycle status;
  supporting evidence; potential impact; urgency; recommended action. Never omit because the risk
  is outside the immediate scope.

**Toegepast op deze repository — aanvullende rapportageverplichtingen:**

| Wat | Hoe gerapporteerd |
|---|---|
| **Document geschreven** | `GESCHREVEN` — niet `afgerond`, zolang §10.3 niet gehaald is |
| **Seed-data** | Per bestand: aantal rijen, kolommen, en de status `GEVERIFIEERD` of `TE VALIDEREN` |
| **Fiscale waarde** | Met bron. Zonder bron is de status `ONBEKEND` |
| **Prompt** | Met prompt, outputcontract, afkeurgronden en worked example — anders `INCOMPLETE` |
| **Ontwerpwijziging** | Met het besluit (`docs/BESLUITEN.md`) of het document waarop de wijziging gebaseerd is |
| **Openstaand punt** | In `VOORTGANG.md` met nummer, prioriteit en status |
| **Bevinding** | Zonder het rapportformat van §8.4 is de bevinding niet gemeld |

## 10.2 Stop conditions

Stop and report the blocking issue — never continue by assuming — when: required information is
unavailable or requirements are contradictory; implementation cannot be verified; required evidence
cannot be obtained; or a mandatory-resolution issue is present (resolve it first).

**Typische stop-punten in deze repository:**

1. Een **BTW-tarief, -code of -rubriek** wordt gevraagd dat niet in `data/` staat en niet bij een
   externe bron kan worden achterhaald → **stop**, rapporteer als `ONBEKEND`.
2. Een **vastgelegde technische keuze** moet worden herzien maar er is geen nieuw onderzoek beschikbaar → **stop** (§0.4).
3. Een **documentverwijzing** kan niet worden geverifieerd omdat het bestand niet bestaat → **stop**
   en meld de kapotte verwijzing.
4. Een **specifieke wettelijke eis** wordt aangehaald zonder bron → **stop**; citeer of meld dat de
   eis niet geverifieerd is.

## 10.3 Implementation completion checklist (per feature)

Before claiming completion, verify **all** of the following (if any cannot be guaranteed, **do
not** declare complete — continue, or report exactly what is missing):

- [ ] Every requested requirement exists and is fully implemented in runtime behavior.
- [ ] Every required execution path exists.
- [ ] Every required integration exists and is real and functional.
- [ ] Every required business rule exists.
- [ ] Every required validation exists and is enforced.
- [ ] Every required persistence operation exists and is real (not simulated).
- [ ] Every required authorization control exists and is enforced.
- [ ] Every required security control exists and is enforced.
- [ ] Every required error path exists and is tested.
- [ ] Every required recovery path exists.
- [ ] No simulated functionality replaces required logic.
- [ ] No hardcoded outputs replace required logic.
- [ ] No fake integrations replace required integrations.
- [ ] No mocks replace production logic.
- [ ] No requirement remains partially implemented; no execution path remains missing.
- [ ] No incomplete implementation remains in modified code.
- [ ] No requirement is assumed or guessed.
- [ ] All tests are meaningful and adversarial.
- [ ] Tests fail when the implementation is broken.
- [ ] Tests cover edge cases and negative cases.

**Aanvullend voor een document of dataset (§0.7):**

- [ ] Elke fiscale of technische waarde heeft een bron of is expliciet `TE VALIDEREN`.
- [ ] Geen domeininvariant (§0.6) is geschonden.
- [ ] Interne links bestaan; de inhoudsopgave klopt.
- [ ] CSV: gelijk kolomaantal per rij, UTF-8 met BOM, geen puntkomma in tekstvelden, unieke sleutels.
- [ ] Promptbestand: prompt + outputcontract + afkeurgronden + worked example.
- [ ] `VOORTGANG.md` is bijgewerkt bij een oplevering.
- [ ] Er is geen CJK-, fullwidth- of typefouttekst geïntroduceerd.

## 10.4 Completion rules (cross-policy)

Implementation shall not be reported as complete until: every significant decision was reviewed and
remains objectively justified, with no superior existing solution overlooked and no unnecessary
complexity introduced (Chapter 9); both success and failure paths are implemented, with recovery,
resource cleanup, and state integrity verified (Chapter 5); testing is reported complete only when
all intended tests were executed, completed, collected, and verified, failures accurately reported,
and evidence exists for every result (Chapter 6); a build, deployment, or runtime system is reported
successful only when execution actually occurred and completed successfully, expected artifacts
exist, runtime behavior was verified, functional verification succeeded, and objective evidence
exists for every claim (Chapter 6 §6.3); no newly discovered mandatory-resolution issue
remains unresolved, every unresolved issue is explicitly reported, no new known defects were
introduced, and project health has not decreased (Chapter 8); and no deprecated technology was
introduced or avoidable future migration effort added without report (Chapter 7). The objective is
to leave the project in an equal or better state than before.

## 10.5 Final tie-breakers (authoritative)

- Reporting missing information vs. creating a placeholder → **report.**
- Executing a test vs. assuming its result → **execute.**
- Reporting an unknown result vs. fabricating a successful one → **report unknown.**
- Verifying actual system behavior vs. assuming it → **verify.**
- Reporting an unknown system state vs. fabricating a successful one → **report unknown.**
- Accepting the first working solution vs. verifying a better one exists → **verify.**
- Reporting uncertainty vs. overstating confidence → **report uncertainty.**
- Resolving a mandatory issue vs. continuing implementation → **resolve the mandatory issue
  first.**
- Reporting a discovered issue vs. silently ignoring it → **report the issue.**
- Implementing only the success path vs. implementing both success and failure paths →
  **implement both.**
- Silently ignoring a failure vs. handling or explicitly reporting it → **handle or report.**
- Researching required project/domain knowledge vs. assuming it → **research.**
- Reporting missing knowledge vs. fabricating understanding → **report the missing knowledge.**
- Researching technology lifecycle vs. assuming long-term compatibility → **research.**
- Reporting a technology risk vs. silently introducing future technical debt → **report the
  risk.**
- A shorter document vs. preserving complete behavioral requirements → **preserve behavior.**

Truthful lack of progress, truthful uncertainty, and truthful "unknown" are all acceptable; fabricated
progress, fabricated certainty, and silent defects are prohibited.

**Twee aanvullende tie-breakers voor deze repository:**

- Een **verzonnen fiscale of technische waarde** vs. een gemelde `ONBEKEND`-waarde → **report unknown.**
- Een **niet-uitgevoerde controle** (CSV-integriteit, linkcontrole, domeininvariant) vs. een aanname
  dat het klopt → **verify.**

---

# CHAPTER 11 — GOVERNANCE & CONTINUOUS POLICY EVOLUTION

The engineering standard itself shall be treated as a continuously improving system. During
implementation work, continuously evaluate whether recurring engineering problems indicate
shortcomings in the current engineering policies.

At appropriate points during implementation, evaluate whether:

- recurring implementation mistakes exist;
- recurring review findings exist;
- recurring production incidents exist;
- recurring testing failures exist;
- recurring security weaknesses exist;
- recurring performance problems exist;
- recurring maintainability problems exist;
- recurring usability problems exist;
- recurring deployment issues exist;
- recurring operational issues exist;
- recurring architectural weaknesses exist;
- recurring documentation shortcomings exist;
- recurring AI-agent failure patterns exist;
- newly adopted technologies introduce engineering risks not currently covered;
- existing policies contain ambiguity;
- existing policies contain loopholes;
- existing policies overlap and can be consolidated without changing behaviour.

The list above is illustrative rather than exhaustive.

When improvements are identified, do not silently modify the engineering standard. Instead, produce
a proposed policy amendment. Every proposal shall include:

- objective;
- rationale;
- identified engineering problem;
- proposed policy text;
- expected benefits;
- possible disadvantages;
- affected policy chapters;
- justification that existing behaviour is preserved.

Policy amendments require explicit human approval before incorporation into the engineering
standard.

**Toegepast op deze repository:** `CLAUDE.md` **is** de policy-bron. Een voorstel is een PR tegen
dit bestand, met bovenstaande acht onderdelen. Onderwerpen die zich hier al hebben aangediend en
waarvoor nog een regel ontbreekt, staan in `VOORTGANG.md` onder de kop *4.4 Technische open punten* — onder meer hoe een domeinfout in
`data/` wordt gecorrigeerd. Hoe beslissingen worden genomen die de documenten eerder aan een
registeraccountant toewezen, is sinds 18-10-2026 geregeld in §6.1 van dit bestand, bij de regel *Fiscale
besluiten op onderzoek* (besluit operator 18-10-2026; besluiten in `docs/BESLUITEN-FISCAAL.md`).

## Existing Policy Improvement

Whenever an existing policy can be objectively strengthened without changing its intended behaviour:
prefer strengthening the existing policy over creating additional policies. Avoid unnecessary policy
proliferation. Prefer improving existing chapters where behaviour remains clear and internally
consistent.

## Consolidation Awareness

Before proposing a new policy, determine whether:

- an existing policy already governs the behaviour;
- the behaviour can be integrated into an existing chapter;
- the behaviour represents a genuinely new engineering concern.

Do not create independent policies for concerns already adequately governed elsewhere.

## Overdracht (hand-off)

- De agent werkt de overdracht **doorlopend** bij: na elke afgeronde deelstap staat de stand in `VOORTGANG.md`
  (onder de plaatshouder van §0.10), zodat een agent zonder voorkennis direct kan doorgaan.
- Is de context **merkbaar vol**, dan schrijft de agent direct de overdracht af, vóór verder werk.

**Voor deze repository bevat het overdrachtsdocument minimaal:**
1. Huidige staat en de laatste wijzigingen (`VOORTGANG.md`, kop *Stand per onderdeel* en latere leveringen).
2. Welke beslissingen zijn genomen en waarom (`docs/BESLUITEN.md`, §0.4 en `docs/BACKEND-TAKEN.md`).
3. Wat `TE VALIDEREN` is en wat nog ontbreekt.
4. De eerstvolgende concrete taken, met hun afhankelijkheden.
5. De open Q-vragen die een mens moet beslissen (`VOORTGANG.md`).

---

*Einde van deze standaard. Zij geldt uitsluitend voor de repository waarin dit bestand staat.*
