# ADR-0021 — Back-ups naar meerdere bestemmingen tegelijk, met zichtbare voortgang per bestemming

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Voorgesteld. Fase 0 en fase 1 zijn besluit van de regisseur, op basis van een operatorwens van
18-10-2026. Fase 2 en fase 3 wachten op de open punten. Dit concept is beoordeeld door een sceptische expert-agent
(review ADR-0021, 18-10-2026, `docs/reviews/2026-10-18-ADR-0021.md`); de bevindingen zijn verwerkt (zie
"Sceptische review" onderaan).
**Datum:** 18-10-2026
**Betrokken:** operator (wens), Claude (uitwerking en besluit fase 0–1). Het onderzoek met bronnen staat in
`docs/reviews/2026-10-18-onderzoek-backuplocaties.md`.
**Nummering:** ADR-0020 is gereserveerd.

**Vult aan:** de bestaande back-up en het herstel in `crates/boekhoud-infra/src/backup.rs` en
`apps/desktop/src-tauri/src/backup.rs`. Het back-upformaat (één SQLCipher-bestand met een eigen sleutel uit het
back-upwachtwoord) verandert niet.

**Labels.** Een getal met "voorstel, niet gemeten" is een ontwerpkeuze zonder meting of bron. Het komt in de code als
benoemde constante met datzelfde label in het commentaar (zoals nu `SCHIJFRUIMTE_MARGE_BYTES` in
`crates/boekhoud-infra/src/fs.rs`), met een test die de waarde noemt. Een bouwagent verzint geen andere waarde.

## Context

De operator wil dat één back-up tegelijk naar meerdere soorten bestemmingen kan gaan, zoals een externe schijf, een
NAS en cloudopslag. De voortgang moet duidelijk zichtbaar zijn, zodat niemand denkt dat de back-up is vastgelopen.

De huidige app kent één doelmap. Die wordt alleen bij het instellen gecontroleerd, en dan alleen op `is_dir()`
(`stel_backupmap_in`). Er is geen status per bestemming, geen annuleren en geen time-out. De automatische back-up toont
geen voortgang (F74). `FUNCTIONEEL-DESIGN.md` belooft "lokaal + cloud" zonder uitwerking.

Wat de bestaande code doet en waar dit besluit op bouwt (gelezen op 18-10-2026):

- `maak_backup_met_voortgang` (infra) controleert `doel.exists()`, wist een bestaand `.deel`, schrijft met
  `sqlcipher_export` binnen `BEGIN IMMEDIATE`, controleert, en zet het bestand met `fs::rename` op zijn plaats na een
  tweede `exists()`-controle. Daarna rekent hij de hash uit (`bestandshash`).
- `vrije_naam` (desktop) kiest de naam met `exists()` en een tijdstempel op de seconde.
- `roteer` (desktop) verwijdert de oudste bestanden met de naam `boekhouder-auto-*.bhbackup`, op bestandsnaam. Standaard
  blijven er 7 staan, maximaal 90 (`MAX_BEWAAR_AANTAL`). Mislukt het opruimen, dan geeft de run een fout ("De automatische
  back-up is gemaakt, maar ...").
- `schrijf_atomair` (desktop) schrijft via een vaste tijdelijke naam `<bestand>.nieuw`.
- Alle bestandsbewerkingen zijn synchrone `std::fs`-aanroepen binnen een `async fn`.
- `VoortgangGebeurtenis` (`crates/boekhoud-infra/src/voortgang.rs`) heeft vaste fasen (`stappen` = 4 bij de back-up) en
  geen run- of bestemmingsveld. Hij wordt ook voor de export gebruikt.
- `Sleutelkluis` (`apps/desktop/src-tauri/src/sleutel.rs`) bewaart precies één sleutel van 32 bytes.

Een back-up is al versleuteld voordat hij de computer verlaat. Elke bestemming ziet dus alleen versleutelde gegevens.

## Besluit

### 1. Eén keer maken, daarna per bestemming kopiëren

**Eén run tegelijk.**
- Er loopt hoogstens één back-uprun tegelijk per administratie en per computer. Dat wordt bewaakt met een mutex in het
  proces plus een lockbestand in de staging-map, met pid en starttijd. Een lock van een proces dat niet meer bestaat,
  wordt herkend en genegeerd.
- Een tweede start, handmatig of automatisch, krijgt de melding "Er loopt al een back-up" en start niet.
- Instellingen, bestandsregister en runhistorie worden onder dezelfde lock geschreven, met een unieke tijdelijke naam
  per schrijfactie (niet de vaste `.nieuw`-naam).

**Staging.**
- De back-up wordt **één keer** gemaakt en gecontroleerd in een eigen staging-submap per run:
  `<gegevensmap>/backup-uitgaand/<run_id>/`. Daar geldt hetzelfde patroon als nu: eerst een `.deel`-bestand, dan
  controleren, dan hernoemen. Een run wist nooit het `.deel` van een andere run.
- De staging-map erft de rechten van de gegevensmap (alleen de huidige gebruiker). Hij ligt nooit in een gedeelde of
  gesynchroniseerde map.
- Vóór het maken wordt de vrije ruimte op het stagingstation gecontroleerd: databasegrootte plus de bestaande marge. Is de
  vrije ruimte onbekend, dan volgt een waarschuwing, zoals nu (F80).
- Een stagingkopie wordt verwijderd zodra alle bestemmingen een eindstatus hebben en minstens één `Geslaagd` of
  `GeslaagdMetBeperking` is.
- Is geen enkele bestemming geslaagd, dan blijft **alleen de nieuwste** stagingkopie staan. Een nieuwe run verwijdert
  oudere stagingkopieën.
- Bij het starten van de app worden stagingmappen zonder lopende run getoond als "onderbroken". Ze worden verwijderd na
  een nieuwe geslaagde run of na 7 dagen (voorstel, niet gemeten).
- Een stagingkopie wordt nooit verwijderd zolang een kopieertaak er nog uit leest.
- Tijdens het maken houdt de back-up een schrijfvergrendeling op de database (`BEGIN IMMEDIATE` rond
  `sqlcipher_export`). Boekingen wachten zolang, of krijgen een duidelijke Nederlandse melding. De UI zegt dit bij de fase
  "Maken". De automatische back-up start niet terwijl de gebruiker een boeking bewaart. Hoe lang het maken duurt, is niet
  gemeten (open punt 7).

**Kopie per bestemming.**
- Daarna krijgt **elke bestemming een eigen kopieertaak** met een eigen status: `Wachtend`, `Bezig`, `Geslaagd`,
  `GeslaagdMetBeperking`, `Mislukt`, `Overgeslagen`, `Onderbroken` of `Geannuleerd`.
- Vóór het kopiëren schrijft de app in het bestandsregister (§3) de beoogde bestandsnaam, met status `Bezig`. Bij het
  starten van de app wordt elke run die nog `Bezig` is `Onderbroken`. De restbestanden van die run (herkend via het
  register) worden opgeruimd.
- Een `.deel`-bestand telt nooit als back-up.
- Valt één bestemming uit, dan gaan de andere gewoon door.

**Nooit overschrijven, door constructie.**
- Overschrijven is uitgesloten door de manier van schrijven, niet door een controle vooraf. Een `exists()`-controle is
  geen garantie: tussen controle en hernoemen kan een ander proces het bestand plaatsen. Volgens de documentatie van de
  Rust-standaardbibliotheek vervangt `fs::rename` bovendien een bestaand doelbestand (op Windows bij de bouw met een test
  te verifiëren).
- De app genereert de bestandsnaam zelf, nooit uit gebruikersinvoer. De naam bevat het `run_id`, niet alleen een tijdstip
  op de seconde.
- Werkwijze zonder nieuwe dependency:
  1. de definitieve naam wordt eerst **gereserveerd** met `OpenOptions::create_new` (een leeg bestand). Bestaat de naam
     al, dan mislukt dat, en volgt een nieuwe naam met een willekeurig achtervoegsel van 6 hex-tekens (voorstel, niet
     gemeten);
  2. de kopie gaat naar een eigen `.deel`-bestand, ook aangemaakt met `create_new`;
  3. na `sync_all` vervangt het hernoemen alleen de eigen, lege reservering.
- Het register kent de reservering. Een lege reservering van een onderbroken run wordt bij het starten opgeruimd en telt
  nooit als back-up.
- Een hernoeming die op Windows een bestaand doel weigert (`MoveFileExW` zonder `MOVEFILE_REPLACE_EXISTING`), maakt de
  reservering overbodig. Die vraagt de `windows`-crate als directe dependency, en dat is open punt 9.
- Een test bewijst dat een vooraf geplaatst doelbestand met dezelfde naam ongewijzigd blijft.

**Eindstatus per soort bestemming.**
- **Geslaagd** kan alleen bij soort map, externe schijf en netwerkpad. Daarvoor moeten `sync_all` en het hernoemen gelukt
  zijn, en moeten hash en grootte van het bestand **onder de definitieve naam** gelijk zijn aan de stagingkopie.
- Bij soort **Syncmap** is de eindstatus altijd **GeslaagdMetBeperking**, ook als de hash gelijk is. `Geslaagd` is voor
  die soort onmogelijk.
- De hash bewijst het bestand zoals deze computer het ziet. Hij bewijst niet de kopie op de schijf achter een netwerkclient,
  en ook niet de kopie in de cloud. Dat staat bij de status.
- Een bestand dat als alleen online is gemarkeerd (bijv. OneDrive "bestanden op aanvraag" of Google Drive in streammodus),
  wordt niet teruggelezen. Het wordt als "niet te controleren" gemeld, en is dus niet `Geslaagd`.

**Uitkomst van de hele run.**
- **Geslaagd:** alle ingeschakelde bestemmingen zijn `Geslaagd` of `GeslaagdMetBeperking`.
- **Gedeeltelijk:** minstens één bestemming is geslaagd en minstens één is `Mislukt`, `Overgeslagen`, `Onderbroken` of
  `Geannuleerd`. Dat staat in de status en in het meldingscentrum, nooit als "Voltooid".
- **Mislukt:** geen enkele bestemming is geslaagd, ook als alles `Overgeslagen` is. De lokale stagingkopie wordt dan
  expliciet genoemd: "Er is wel een lokale back-up in ...".
- **Geannuleerd:** de gebruiker heeft geannuleerd voordat een bestemming slaagde.
- De melding "back-up ouder dan N dagen" (`docs/MELDINGSCENTRUM.md` §3.4) telt alleen `Geslaagd` en
  `GeslaagdMetBeperking`.

**Foutgedrag.** Het foutgedrag per situatie staat in de tabel in §4.6 van het onderzoek. Die tabel geldt als onderdeel van
dit besluit, met deze voorrang:
- waar de tabel en dit ADR verschillen, geldt dit ADR. Dat gaat om het opruimen van staging, het bestandsregister,
  `Onderbroken` en de eindstatus van een sync-map;
- het aantal pogingen en de wachttijd ertussen zijn ontwerpkeuzes (voorstel, niet gemeten), als benoemde constanten.

### 2. Bestemmingen per fase

| Fase | Bestemmingen | Nieuwe dependency | Status |
|---|---|---|---|
| 0 | Voorbereiding: F74 en V008, één run tegelijk, staging per run, het bestemmingenmodel, het bestandsregister, de bestaande map omzetten naar bestemming "standaard", FD en catalogus bijwerken (D10) | geen | besloten |
| 1 | Lokale map, externe schijf, netwerkshare of NAS via een UNC-pad, sync-map van OneDrive, Dropbox, Google Drive of iCloud; meerdere tegelijk | Geen nodig. Schijfidentiteit via de Windows-API vraagt wel een directe dependency op de crate `windows` (open punt 9). Zonder die dependency geldt de terugval hieronder. | besloten |
| 2 | S3-compatibele opslag (met controle op Object Lock), daarna WebDAV (bijvoorbeeld Nextcloud), eventueel SFTP | ja (expert-review en besluit per crate) | open punt 1 en 2 |
| 3 | Cloud via OAuth (OneDrive, Google Drive of Dropbox via hun API) | ja | open punt 3; alleen als de sync-map aantoonbaar tekortschiet |

**Dependency voor de schijfidentiteit (stand 18-10-2026).**
- Er is geen stabiele functie in de Rust-standaardbibliotheek die het volumeserienummer geeft.
- De crate `windows` 0.62.2 (de officiële crate van Microsoft) staat al in `Cargo.lock`. Hij is een directe dependency
  van `crates/boekhoud-ocr`, alleen onder `cfg(windows)`, en komt via `boekhoud-app` in de desktop. `windows-sys` staat
  er alleen indirect in, in meerdere versies.
- `crates/boekhoud-infra` en `apps/desktop/src-tauri` hebben geen van beide als directe dependency.
- `GetVolumeInformationW`, `GetDriveTypeW` en `MoveFileExW` vragen in `windows` een extra feature
  (`Win32_Storage_FileSystem`; de precieze set bepaalt het voorstel).
- Dat is geen nieuwe crate in `Cargo.lock`, maar wel een nieuwe directe dependency met nieuwe features. Volgens
  `docs/ROUTE-1.0.md` §5.0 geldt dat als nieuwe dependency, ook als de crate al indirect in `Cargo.lock` staat. Dus:
  voorstel, expert-review (`CLAUDE.md` §0.9 punt 7) en een notitie in de PR. Het voorstel kiest `windows` 0.62.2, dezelfde
  versie als `boekhoud-ocr`, en geen `windows-sys`: dan komt er geen tweede Windows-binding bij.
- PowerShell aanroepen valt af om dezelfde reden als bij de schijfruimte (`crates/boekhoud-infra/src/fs.rs`: geen extern
  proces).
- Terugval zolang open punt 9 niet is besloten:
  - een externe schijf wordt behandeld als map zonder identiteitscontrole, en dat staat in de UI;
  - of de gebruiker geeft uitdrukkelijk toestemming voor een markeringsbestand (zie hieronder).

**Eisen in fase 1:**
- **Externe schijf.**
  - Bij het instellen wordt de identiteit van de schijf vastgelegd: volumelabel en serienummer, of een markeringsbestand.
    Bij elke run wordt die identiteit vergeleken voordat er iets wordt geschreven.
  - Ontbreekt de schijf, of zit er een andere schijf op dezelfde stationsletter, dan staat de bestemming op
    `Overgeslagen`, met de tekst "Dit is een andere schijf dan bij het instellen" of "Schijf niet aangesloten". Dat is geen
    fout van de hele back-up.
  - De app maakt de bestemmingsmap **nooit** aan. Hij schrijft alleen in een bestaande map, zodat er nooit stil in een lege
    map op `C:` wordt geschreven.
  - Een vervangende schijf instellen is een bewuste handeling van de gebruiker; er is geen automatische herkoppeling.
  - Een volumeserienummer verandert bij formatteren, en een gekloonde schijf of een gekopieerd markeringsbestand geeft
    dezelfde identiteit. Dat is een bekende beperking.
  - Een markeringsbestand mag alleen met uitdrukkelijke toestemming van de gebruiker, en bevat geen persoonsgegevens.
- **Netwerkpad.** Voor een netwerkpad geldt geen identiteitscontrole; dat staat in de UI.
- **Sync-map.**
  - De eindstatus is `GeslaagdMetBeperking`, met de tekst "Geschreven naar de map; of de cloudsynchronisatie is gelukt,
    kan Boekhouder niet zien".
  - Bij Google Drive in streammodus en bij OneDrive met "bestanden op aanvraag" waarschuwt de app dat het bestand
    mogelijk alleen online staat.
  - De schrijfproef van `controleer_doelmap` (`.schrijfproef-*.tmp`) wordt bij een sync-map overgeslagen. Het eigen
    `.deel`-bestand is de proef.
  - Naam, grootte en tijdstip van de bestanden zijn zichtbaar voor de aanbieder. Dat is een bekend gevolg.
  - Opruimen in een sync-map verwijdert ook de kopie in de cloud, want de sync-client neemt verwijderingen over. De UI zegt
    dat bij het bewaarbeleid.
- **Padregels.**
  - Een bestemmingspad is een absoluut pad naar een lokaal station of naar `\\server\share\...`.
  - Geweigerd worden:
    - de prefixen `\\?\` en `\\.\`;
    - apparaatnamen (`CON`, `NUL` enzovoort);
    - `:` buiten de stationsletter (alternate data streams);
    - een afsluitende punt of spatie;
    - relatieve paden;
    - paden met ingebedde inloggegevens;
    - paden langer dan de gedocumenteerde grens van Windows. Die grens wordt bij de bouw met bron vastgelegd; tot dan
      `ONBEKEND`.
  - Een UNC-host wordt getoond en vraagt eenmalige bevestiging: "Windows kan uw aanmeldgegevens naar deze computer
    sturen."
  - Het opgeslagen pad wordt bij elke run opnieuw gecontroleerd, ook als `instellingen.json` buiten de app is gewijzigd.
  - Is de bestemmingsmap, een bovenliggende map of de stagingmap een reparse point (symlink of junction), dan waarschuwt de
    app. Hij gaat alleen door na een expliciete keuze van de gebruiker. Verwijderen volgt nooit een reparse point.
  - Twee bestemmingen mogen niet naar dezelfde map of naar een geneste map wijzen.
  - Geen bestemming mag de gegevensmap of de stagingmap zijn, of daarin liggen. Dit alles wordt gecontroleerd op het
    gecanoniseerde pad.
- **Toegangsfouten**, bijvoorbeeld door Defender Controlled Folder Access, komen als duidelijke Nederlandse melding
  terug, met wat de gebruiker kan doen.
- **Geen geheimen in fase 1.** Fase 1 bewaart geen inloggegevens voor bestemmingen.

**Eisen in fase 2 (alvast vastgelegd):**
- De bestaande `Sleutelkluis` bewaart precies 32 bytes en is niet geschikt voor tekstgeheimen. Fase 2 vraagt daarom een
  eigen type voor tekstgeheimen in Windows Referentiebeheer, onder `backupbestemming:<id>`, nooit in `instellingen.json`.
- Daarvoor is eerst onderzoek nodig naar de grootte die een vermelding mag hebben (nu `ONBEKEND`, onderzoek §5.6).
- Wordt de bestemming verwijderd, dan wordt ook de vermelding verwijderd.
- Geheimen komen nooit in het register, de runhistorie, logs of foutmeldingen.

### 3. Datamodel (geen databasemigratie)

- `instellingen.json` krijgt een lijst `bestemmingen`. Per bestemming staan er: id, naam, soort, pad, ingeschakeld,
  identiteit, bewaarbeleid en time-outs.
- Er zijn twee aparte bestanden in de gegevensmap (apparaatstaat; ze gaan niet mee terug bij het terugzetten van een
  back-up):
  1. een **bestandsregister per bestemming**. Daarin staan alle bestanden die de app daar heeft gemaakt: naam, grootte,
     sha256, `run_id`, tijdstip, handmatig of automatisch, en status. Het register wordt nooit afgekapt; een vermelding
     verdwijnt alleen als de app het bestand zelf verwijdert. Rotatie leest alleen dit register;
  2. een **runhistorie** met de laatste 30 runs (voorstel, niet gemeten), alleen voor de weergave.
- Er is één omzetting die de bestaande `map` overzet naar de bestemming "standaard". Die omzetting is idempotent en
  getest.
- Bij die omzetting worden de bestaande bestanden met de naam `boekhouder-auto-*.bhbackup` éénmalig in het register van
  "standaard" opgenomen. Dat zijn precies de bestanden die de bestaande `roteer()` ook zou verwijderen, en geen andere.
  Handmatige back-ups (`boekhouder-*.bhbackup` zonder `auto`) worden niet opgenomen voor rotatie.

### 4. Voortgang: echte signalen, nooit een verzonnen percentage

- **Per fase en per bestemming** toont de app de naam van de fase, de verstreken tijd en het tijdstip van de laatste
  activiteit.
- **Bytes of een percentage** alleen waar die echt bekend zijn: bij het kopiëren naar de bestemming, bij het teruglezen
  voor de hash en bij uploads in delen. Voor "Maken" en "Versleutelen" geen percentage: de kern meldt die niet stap voor
  stap. Die fase blijft onbepaald, met "Bezig sinds 0:42".
- **Contract.**
  - De bestaande gebeurtenis `backup-voortgang` en het type `VoortgangGebeurtenis` blijven ongewijzigd, voor de export en
    voor het maken van de stagingkopie.
  - De voortgang per bestemming komt in een **nieuwe** gebeurtenis `backup-run-voortgang`, met `runId`,
    `contractversie` en `bestemmingen[]`. Per bestemming: id, status, `bytesKlaar?`, `bytesTotaal?` en
    `laatsteActiviteitUtc`.
  - Beide gebeurtenissen worden samen getest. De oude verdwijnt alleen met een eigen besluit.
  - Dit is een wijziging van een publiek contract (`packages/contracts`), dus expert-review (`CLAUDE.md` §0.9 punt 7 en
    Chapter 7 "API & Contract Evolution").
- **Geen blokkerende aanroepen op de async-runtime.**
  - Alle bestandsbewerkingen op een bestemming lopen in `spawn_blocking` of in een eigen thread per bestemming.
  - Annuleren en "Reageert niet" laten de **wachtende taak** los, niet de blokkerende aanroep. Een aanroep op een
    weggevallen share kan niet worden afgebroken. De bestemming staat dan op "Reageert niet (aanroep hangt nog)".
  - Een nieuwe poging op dezelfde bestemming start pas als die aanroep is teruggekeerd. De UI zegt dat eerlijk.
  - Dit wordt op Windows bewezen met een test op een afgesloten share of een uitgeworpen schijf, voordat fase 1 als
    `GEVERIFIEERD` geldt.
- **Traag of vastgelopen.**
  - Elke bestemming heeft drie klokken: verbinding, geen voortgang en totaal.
  - Eerst komt een toestand **"Traag"**, pas daarna **"Reageert niet"**.
  - De standaardwaarden zijn ontwerpkeuzes (voorstel, niet gemeten) en zijn instelbaar (open punt 7).
  - Hetzelfde geldt voor de throttle van gebeurtenissen en de buffergrootte bij het kopiëren: benoemde constanten met het
    label "voorstel, niet gemeten".
- **Annuleren** kan altijd voor de kopieertaken. Tijdens het maken van de stagingkopie kan de kern niet worden
  onderbroken. Annuleren gaat dan pas in na die stap, en de UI zegt dat eerlijk.
- **Eindstatus.** Er komt een resultaatscherm met een regel per bestemming. De automatische back-up toont dezelfde
  voortgang in de statusbalk en het meldingscentrum (F74, V008).
- **Toegankelijkheid.**
  - Er is één onzichtbare, gezamenlijke `role="status"`-regio. Die krijgt alleen een korte zin bij een overgang van fase,
    bestemming of status, bij "Traag" en bij de eindstatus. `role="alert"` alleen bij fouten.
  - Tijdtellers en "laatste activiteit" staan buiten die regio (`aria-live="off"`). Ze worden nooit per seconde
    aangekondigd.
  - Elke bestemming heeft een `<progress>`: bepaald met `value` en `max` als de bytes bekend zijn, onbepaald zonder
    `value`. Elke `<progress>` heeft een `aria-valuetext` in het Nederlands.
  - De status staat er altijd met icoon **en** tekst, nooit alleen met kleur.
  - De annuleerknop is met het toetsenbord bereikbaar en de focus blijft staan na een statuswijziging.
  - Bij `prefers-reduced-motion` toont de app statische tekst in plaats van animatie (WCAG 4.1.3 en 2.2.2; bronnen in het
    onderzoek, §6.7).

### 5. Bewaarbeleid

- De back-up is niet de wettelijke bewaarkopie; dat is de administratie zelf. Het bewaarbeleid per bestemming is dus een
  gebruikersinstelling.
- **Fase 1 behoudt de bestaande regel**: bewaar de nieuwste N automatische back-ups (standaard 7, maximaal 90, zoals nu in
  de code), nu per bestemming. GFS (dagelijks, wekelijks, maandelijks, jaarlijks) volgt pas na open punt 4.
- Rotatie werkt **alleen** op het bestandsregister (§3), nooit op bestandsnaam. Zo verdwijnt nooit een bestand van de
  gebruiker zelf.
- Rotatie loopt per bestemming. Hij start pas na een run waarin die bestemming `Geslaagd` of `GeslaagdMetBeperking` is. Hij
  telt alleen gecontroleerde bestanden en verwijdert nooit handmatige back-ups.
- Is het register onleesbaar of ontbreekt het, dan wordt er **niet** geroteerd, en meldt de app dat. Het register wordt
  niet automatisch uit de map herbouwd (open punt 10).
- Een mislukte rotatie maakt de run niet `Mislukt`. De uitkomst blijft `Geslaagd`, met de waarschuwing "oude back-ups
  konden niet worden opgeruimd". Dit verandert het bestaande gedrag, waarin de run dan een fout geeft.
- Kan een bestand niet worden opgeruimd door Object Lock (fase 2), dan is dat bedoeld gedrag. De app legt dat uit, zonder
  waarschuwing.

## Gevolgen

**Positief.**
- Fase 1 dekt externe schijf, NAS en cloud via de sync-map, zonder netwerkcode en zonder OAuth-registratie door ons.
  Alleen de schijfidentiteit via de Windows-API vraagt een directe dependency (open punt 9).
- Een uitgevallen bestemming maakt de andere niet waardeloos.
- De voortgang is eerlijk.

**Negatief.**
- Bij een sync-map kan de app niet bewijzen dat de cloudkopie er is.
- Fase 1 beschermt niet tegen ransomware die de aangesloten bestemming mee versleutelt of wist, ook niet via een sync-map
  (die neemt dat over). Een onveranderlijke kopie (Object Lock) komt pas in fase 2.
- "Geslaagd" betekent "bij het schrijven gecontroleerd op <tijdstip>", niet "nu nog intact". De UI toont dat tijdstip en
  gebruikt nooit het woord "veilig".
- Het beste advies in fase 1 is een externe schijf die na de back-up wordt losgekoppeld; de app geeft dat advies. Een
  periodieke proefherstelcontrole volgt in een latere fase.
- Tijdens het maken kan de boekhouding niet schrijven (schrijfvergrendeling). De duur is niet gemeten.
- Er komt een tweede voortgangsgebeurtenis naast de bestaande, tot een eigen besluit de oude laat vervallen.

## Alternatieven

- **Eén bibliotheek voor alle backends** (`opendal`). Verworpen voor fase 1: niet nodig, nog vóór versie 1.0, zwaar, en de
  SFTP-dienst werkt niet op Windows.
- **Elke bestemming de back-up apart laten maken.** Verworpen: dat geeft meerdere verschillende back-ups, kost meer tijd en
  geeft een hogere kans op fouten.
- **Direct OAuth-clouds bouwen.** Uitgesteld: dat vraagt app-registratie en verificatie bij Google en Microsoft, en
  onderhoud door ons. De sync-map dekt de behoefte waarschijnlijk.
- **`VoortgangGebeurtenis` uitbreiden in plaats van een nieuwe gebeurtenis.** Verworpen: `stap`/`stappen` passen niet
  bij parallelle bestemmingen, en de export gebruikt hetzelfde type.
- **Rotatie op bestandsnaam houden.** Verworpen: een bestand met een herkenbare naam is nog geen bewijs dat de app het heeft
  gemaakt en gecontroleerd.
- **`windows-sys` voor de Windows-API.** Niet gekozen: `windows` 0.62.2 staat al als directe dependency in de workspace.

## Open punten (besluit operator)

1. Welke S3-aanbieders worden ondersteund en getest? (De voorkeursbibliotheek is `object_store`; dat wordt eerst met een
   prototype bevestigd.)
2. Komt er SFTP?
3. Zijn OAuth-clouds nodig, of volstaat de sync-map?
4. Wordt het GFS-bewaarbeleid de standaard, met welke aantallen, en mag het per bestemming verschillen?
5. Wordt een onveranderlijke kopie (Object Lock) aanbevolen of verplicht?
6. Is annuleren "na het maken" acceptabel, of moet de kern onderbreekbaar worden, inclusief de schrijfvergrendeling?
7. De standaardwaarden van de time-outs, het aantal pogingen, de throttle en de duur van het maken (niet gemeten).
8. De tegenstrijdigheid met V015 (oude afleiding van het back-upwachtwoord, bevinding B6 in het onderzoek). Dit blokkeert
   de herstel-UX, niet fase 1.
9. Directe dependency op `windows` 0.62.2 (feature `Win32_Storage_FileSystem`) in `boekhoud-infra` of de desktop, voor
   schijfidentiteit en een hernoeming die niet overschrijft. Besluit door Claude na expert-review (`CLAUDE.md` §0.9
   punt 7).
10. Mag de gebruiker een verloren register bewust laten herbouwen uit de bestanden in een bestemming, en onder welke
    voorwaarden?

## Gerelateerd

- `docs/reviews/2026-10-18-onderzoek-backuplocaties.md`: onderzoek, bronnen en foutgedrag
- `docs/reviews/2026-10-18-ADR-0021.md`: sceptische review van dit ADR
- `docs/ROUTE-1.0.md` §5.6: bouwtaken V230 en verder
- F74, F80, V008, V015 (`VOORTGANG.md`, `docs/ROUTE-1.0.md`)

## Sceptische review

Een sceptische expert-agent heeft het concept op 18-10-2026 beoordeeld (alleen gelezen, niets uitgevoerd):
**0 CRITICAL, 7 HIGH, 9 MEDIUM, 4 LOW**. Het rapport staat in `docs/reviews/2026-10-18-ADR-0021.md`.

Alle bevindingen zijn in deze tekst verwerkt:
- H1 → nooit overschrijven door constructie (§1);
- H2 → één run tegelijk (§1);
- H3 → bestandsregister en rotatie (§3 en §5);
- H4 → staging (§1);
- H5 → eindstatus per soort bestemming (§1);
- H6 → `spawn_blocking` en eerlijk annuleren (§4);
- H7 → padregels (§2);
- M1 → `Onderbroken` en het register vóór het kopiëren;
- M2 → uitkomst van de hele run;
- M3 → dependency voor de schijfidentiteit en open punt 9;
- M4 → schijfidentiteit;
- M5 → nieuwe gebeurtenis `backup-run-voortgang`;
- M6 → toegankelijkheid;
- M7 → schrijfvergrendeling;
- M8 → geheimen naar fase 2;
- M9 → ransomware en "veilig";
- L1 → nummering;
- L2 → FD en catalogus in fase 0;
- L3 → het label "voorstel, niet gemeten";
- L4 → schrijfproef en metadata bij een sync-map.

De Windows-specifieke beweringen zijn in de review en in dit ADR beredeneerd, niet uitgevoerd. Het gaat om het gedrag van
`rename`, hangende SMB-aanroepen en bestanden die alleen online staan. Ze worden bij de bouw met een test op Windows
bewezen.
