# ADR-0017 — Eén centrale backend in Laravel: fiscale feed met offline ondertekening en partnerbeheer

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd (besluit operator 18-10-2026)
**Datum:** 18-10-2026
**Betrokken:** operator (besluit), Claude (uitwerking)

**Achterhaalt:**
- **ADR-0011 §1** (een PHP-script zonder framework) en **ADR-0011 §3** (één ondertekeningssleutel op de
  hosting). ADR-0011 §2 (ondertekenen, niet versleutelen; Ed25519; volgnummer; leeftijd) en §4 (de app
  controleert en voert niets automatisch door; de bronwachter blijft terugval) blijven van kracht, met de
  aanvulling in §2.4 van dit besluit.
- **ADR-0015** voor zover het gaat om "PHP 8.1+ zonder framework" en de uitvoering van V1. V1 wordt:
  Laravel-authenticatie met **verplichte** TOTP voor elk account. **V2–V5 blijven van kracht**: de app
  beoordeelt campagnes lokaal en stuurt geen bedrijfsgegevens (V2), partnerbeheer zit niet in de app
  (V3), partneraanbiedingen blijven uit tot er overeenkomsten zijn (V4), en het geheel draait op dezelfde
  hosting met een eigen MySQL-database en een eigen subdomein (V5).

**Niet geraakt:** ADR-0010 en ADR-0014 blijven ongewijzigd. Automatische app-updates staan in release 0.1
uit (ADR-0014).

ADR's zijn onwijzigbaar (`CLAUDE.md` §0.7 D4). De achterhaalde delen staan daarom alleen hier en in de
statuskolom van `docs/adr/README.md`. ADR-0011 en ADR-0015 zelf zijn niet aangepast.

## Context

### Wat er nu is (gecontroleerd op 18-10-2026, in deze repository)

| Onderdeel | Stand | Bewijs |
|---|---|---|
| `server/fiscale-feed/` | PHP-script zonder framework (ADR-0011). Haalt bronnen op via cron (BWB-manifest, OEP-SRU, Belastingdienst-RSS, optioneel TEDB), schrijft `toestand.json` en publiceert `feed.json` (formaat `boekhoud-fiscale-feed/1`), ondertekend met een Ed25519-sleutel **op de hosting** | `server/fiscale-feed/README.md`; PHPUnit 221 tests volgens `CLAUDE.md` §0.2 (niet opnieuw uitgevoerd in deze sessie); **niet** op de hosting getest |
| Rust-client voor de feed | `crates/boekhoud-bronwacht/src/feed.rs`: controleert de handtekening, het volgnummer (geen terugrol), de leeftijd en de klokafwijking. Uitkomsten `Nieuw`, `Ongewijzigd`, `Verouderd` | code; `examples/haal_feed.rs`; cross-taalfixture in `crates/boekhoud-bronwacht/tests/fixtures/php-feed/` |
| De app gebruikt de feed | **Nee.** De desktop roept de feed-client niet aan | er is geen aanroep buiten de crate en het voorbeeld |
| `server/recommendations/` | REST-dienst uit Stitch-PR #58, status **NIET IN PRODUCTIE**: geen ontwerp, geen authenticatie, geld als float, en een `evaluate`-endpoint dat bedrijfsgegevens opslaat (in strijd met ADR-0015 V2) | `server/recommendations/README.md`; `VOORTGANG.md` §4.9 F60 |
| Partnertips in de app | Niet gebouwd. De catalogus staat volledig uit | `FUNCTIONEEL-DESIGN.md` §5.17 |
| Goedkeuring van een tariefwijziging in de kern | `crates/boekhoud-core/src/wijziging.rs`: `TariefVoorstel` (code, nieuw tarief, ingangsdatum, peilregel, bron) → `beoordeel` → `keur_goed` met auditregel | code |

### Besluit van de operator (18-10-2026)

1. **Eén backend in Laravel.** De betaalbare hosting ondersteunt het en Laravel bevat veel wat anders zelf
   gebouwd moet worden. De backend beheert de partneraanbiedingen (`FUNCTIONEEL-DESIGN.md` §5.17) **en**
   levert de centrale fiscale feed die alle installaties ophalen. De app controleert bij het opstarten en
   dagelijks een klein bestand, in plaats van dat elke installatie zelf websites raadpleegt.
2. **Rollen en rechten met Laravel.** Een bevriende accountant kan nieuwe tarieven en wetgeving
   beoordelen **zonder** toegang tot het advertentiebeheer. Een advertentiemanager heeft **geen** toegang
   tot het fiscale wijzigingsbestand.
3. **Tweestapsverificatie is verplicht** voor elk account van het paneel, in elk geval voor iedereen met
   toegang tot het fiscale bestand.
4. **Elke fiscale wijziging heeft een ingangsdatum.** De fiscale feed kent **geen** gefaseerde uitrol:
   iedereen krijgt hetzelfde ondertekende bestand en de ingangsdatum bepaalt wanneer iets geldt.
   Gefaseerde uitrol is wél gewenst voor app-updates (bedoeling van ADR-0010). Die staan nu uit
   (ADR-0014); de backend kan dat later overnemen, maar dat valt buiten dit besluit.
5. **De ondertekeningssleutel van de fiscale feed staat niet op de server.** De fiscaal reviewer keurt
   wijzigingen goed in het paneel, ondertekent de payload offline op de eigen computer (Ed25519, sleutel
   beschermd met een wachtwoordzin of de sleutelopslag van het besturingssysteem) en uploadt de
   handtekening. De server publiceert alleen payload en handtekening. De app blijft de handtekening, het
   oplopende volgnummer en de leeftijd controleren (ADR-0011 §2 en §4) en voert nog steeds niets
   automatisch door: alles wordt een concept dat een mens goedkeurt.
6. **De partnerfeed** mag een aparte sleutel op de server gebruiken (lagere impact). Ook die feed is
   ondertekend, met een eigen sleutel en een eigen rol.
7. **De app stuurt geen bedrijfsgegevens naar de backend** (ADR-0015 V2; `FUNCTIONEEL-DESIGN.md` §5.17 P1
   en P6).

### Waarom dit een nieuw ADR vraagt

ADR-0011 verwierp Laravel als "te zwaar voor één cron-script" en koos één sleutel op de hosting.
ADR-0015 legde "PHP 8.1+ zonder framework" vast. Beide zijn nu anders besloten. De situatie is ook
veranderd: er komt een tweede onderdeel bij met gebruikers, rollen, 2FA, een database, een auditlog en
beheerschermen. Dat is precies wat een framework levert.

## Besluit

### 1. Componenten

Eén Laravel-applicatie onder `server/` (naam van de map wordt vastgelegd in het technisch ontwerp, T10).
Zij bestaat uit vijf delen.

| # | Component | Wat het doet |
|---|---|---|
| C1 | **Bronverzameling** (scheduler) | Raadpleegt de bronnen uit `docs/BRONNEN-FISCALE-WIJZIGINGEN.md` §D met **dezelfde regels als de bronwachter**: BWB-manifest-hash per toestand, nieuwe OEP-publicatie-id's, nieuwe RSS-items, optioneel TEDB, één verzoek tegelijk met een pauze, `Retry-After`/HTTP 429, time-outs, begrensde antwoorden, XML zonder entiteitsdefinities en een beschrijvende `User-Agent`. De logica wordt **overgezet** uit `server/fiscale-feed/src` (§7), niet opnieuw bedacht. Uitkomst: **signalen** in de database, met bron, vindplaats en tijdstip. Signalen gaan **niet** ongezien naar de apps |
| C2 | **Reviewworkflow fiscaal** | De fiscaal reviewer bekijkt elk signaal en (a) verwerpt het met een reden, of (b) maakt er een **wijziging** van. Elke wijziging heeft verplicht een **ingangsdatum**, een bron (omschrijving, vindplaats, geraadpleegd op), de status van de regel (*voorstel, nog geen wet* / *vastgesteld* / *in werking*), een samenvatting, en voor een tarief de gegevens die `TariefVoorstel` in `wijziging.rs` vraagt (code, nieuw tarief, peilregel/overgangsrecht). Een reviewer kan ook een wijziging opstellen zonder signaal (bijvoorbeeld uit een nieuwsbrief), met bron |
| C3 | **Publicatie fiscale feed** | Goedgekeurde wijzigingen worden samengevoegd tot een **wijzigingsset**. De server zet die om in **vaste payload-bytes** met volgnummer (vorige + 1), `aangemaakt_op` en `geldig_tot`, en bevriest ze. De reviewer ondertekent offline (§2). De server controleert de geüploade handtekening tegen de bekende publieke sleutels en publiceert payload en handtekening dan **atomisch** als statisch bestand |
| C4 | **Partnerbeheer** (`FUNCTIONEEL-DESIGN.md` §5.17) | Partners, campagnes (standaard **uit**), varianten, triggerregels met minimum en maximum, plaatsingen, de **noodstop**, meldingen van gebruikers (P8), opt-in-telemetrie (P1) en terugmeldingen van conversies (P4), met rapportage boven de k-anonimiteitsdrempel. Publiceert een **partnerfeed** (campagnes, regels, noodstop), ondertekend met de serversleutel van de partnerfeed |
| C5 | **Beheer en audit** | Accounts, rollen, verplichte 2FA, het auditlog, instellingen van de bronnen en een zelftest (zoals `zelftest.php` nu doet: PHP-versie, extensies, schrijfrechten, cron, laatste run, falende bronnen) |

**Geen boekhouding op de server.** De backend slaat geen administratiegegevens van gebruikers op en
ontvangt ze ook niet. Hij kent geen omzet, saldo, medewerkers of regio van een gebruiker. De lokale
beoordeling van campagnes gebeurt in de app (ADR-0015 V2).

**Wat de apps ophalen.** Alleen twee statische bestanden over HTTPS: de fiscale feed en de partnerfeed.
Zij worden door de webserver geleverd zonder PHP, zodat ze ook bereikbaar blijven als de Laravel-applicatie
in onderhoud staat. Een ophaalverzoek bevat geen installatie-id en geen gegevens. `ETag` en
`If-None-Match` mogen worden gebruikt (de Rust-client kent `Ongewijzigd`). Alleen als de gebruiker
opt-in heeft gegeven (P1), stuurt de app telemetrie-events naar een endpoint: campagne-id, variant-id,
partner-id, plaatsing, soort event, tijdstip en een willekeurige installatie-id. Geen PII en geen
bedrijfsgegevens.

### 2. Fiscale feed: ondertekenen buiten de server

#### 2.1 De stroom

```
bronnen ─► C1 signalen ─► C2 reviewer: verwerpen | wijziging (met ingangsdatum en bron)
                                   │
                                   ▼
                     C3 wijzigingsset bevriezen ─► payload-bytes + SHA-256 + volgnummer
                                   │  (download door de reviewer)
                                   ▼
          eigen computer reviewer: ondertekenhulpmiddel
            1. leest de payload zelf en toont de inhoud leesbaar (niet de samenvatting van de server)
            2. controleert formaat, volgnummer > laatst lokaal ondertekend, geldig_tot
            3. reviewer bevestigt; sleutel ontgrendeld met wachtwoordzin of sleutelopslag van het OS
            4. Ed25519-handtekening over precies die bytes ─► handtekeningbestand
                                   │  (upload, met verse 2FA)
                                   ▼
          C3 server: handtekening geldig voor een bekende publieke sleutel? volgnummer klopt?
                     ja ─► envelop atomisch publiceren + auditregel + melding aan alle reviewers
                     nee ─► weigeren, niets gepubliceerd, auditregel
                                   │
                                   ▼
          app: handtekening, volgnummer, leeftijd ─► wijzigingen als CONCEPT met ingangsdatum
               ─► een mens in de administratie keurt goed (wijziging.rs) of laat liggen
```

#### 2.2 Regels

- **De privésleutel van de fiscale feed komt nooit op de server**, ook niet tijdelijk, versleuteld of als
  back-up. De server kent alleen de publieke sleutels (geen geheim).
- **Wat ondertekend is, is precies de payload-bytes** (zoals in ADR-0011 §2 en de README van
  `server/fiscale-feed`). Er is dus geen canonieke JSON nodig. De server mag de bytes na het bevriezen
  niet meer veranderen. Een nieuwe versie is een nieuwe wijzigingsset met een nieuw volgnummer.
- **Het ondertekenhulpmiddel vertrouwt de server niet.** Het toont de inhoud die het zelf uit de payload
  leest. Het weigert een payload met een onbekend formaat, een volgnummer dat niet hoger is dan het
  laatst lokaal ondertekende, of een `geldig_tot` die te ver weg ligt. Zo merkt de reviewer het als een
  overgenomen server een andere payload aanbiedt dan in het paneel stond.
- **De server publiceert niets zonder geldige handtekening.** Hij controleert de handtekening vóór de
  publicatie, zodat een fout niet pas in de apps zichtbaar wordt.
- **Geen gefaseerde uitrol.** Elke installatie krijgt hetzelfde bestand. Wanneer een wijziging geldt,
  bepaalt alleen de **ingangsdatum** in de wijziging, en daarna de goedkeuring in de administratie.
- **Envelopscheiding.** De fiscale feed en de partnerfeed hebben elk een eigen envelopnaam en een eigen
  lijst publieke sleutels in de app. Een sleutel van de partnerfeed wordt nooit geaccepteerd voor de
  fiscale feed, en omgekeerd.

#### 2.3 Ondertekenhulpmiddel — opties (de keuze valt in T10)

| Optie | Beschrijving | Voor | Tegen |
|---|---|---|---|
| **A (aanbevolen)** | Een kleine CLI in deze repository, in Rust (dezelfde Ed25519-bibliotheek als de client). Sleutel versleuteld met een wachtwoordzin via een geheugenintensieve KDF, of in de sleutelopslag van het OS (Windows Credential Manager/DPAPI). Commando's: sleutel maken (toont alleen de publieke sleutel), payload tonen, ondertekenen, controleren | Los van het product, dus geen extra aanvalsoppervlak in de app van elke gebruiker. Klein en goed te testen. Dezelfde code als de verificatie in de app | Een CLI is lastiger voor een niet-technische reviewer. Een eenvoudige grafische schil kan later |
| B | Een functie in de desktop-app, alleen zichtbaar als er een reviewersleutel is ingesteld | Vertrouwde omgeving voor de reviewer | Een publicatiefunctie in de app die elke gebruiker installeert. Vermenging van rollen. Grotere review per release |
| C | Hardwaresleutel (bijv. een beveiligingssleutel met Ed25519) | Sleutel is niet te kopiëren | Ondersteuning van Ed25519 per apparaat en bibliotheek is `ONBEKEND`. Duurder. Kan later als variant van A |

Welke KDF, welk bestandsformaat voor de versleutelde sleutel en welke bibliotheek precies, wordt
vastgelegd in T10, na onderzoek volgens Chapter 7 en de Library-First-regel. Er wordt hier niets van
aangenomen.

#### 2.4 Leeftijd en geldigheid (aanvulling op ADR-0011 §2 en §4)

Met offline ondertekening kan de server niet meer elke 20 uur zelf een verse feed maken (dat was de
heartbeat in `server/fiscale-feed`). Daarom krijgt de payload een veld **`geldig_tot`**, gekozen door de
reviewer bij het ondertekenen. De app behandelt een feed na `geldig_tot` als **verouderd**: de inhoud
blijft zichtbaar, maar de app meldt dat de centrale controle niet meer actueel is. Het paneel herinnert de
reviewers ruim vóór `geldig_tot` aan een nieuwe ondertekening, ook als er niets is veranderd. De maximale
geldigheid is een open punt (O5).

Dit verandert het payloadformaat. De nieuwe versie heet `boekhoud-fiscale-feed/2` en wordt in T10
gespecificeerd. Een client weigert een onbekend formaat (ADR-0011, README feedformaat). Formaat 1 wordt
alleen nog gebruikt voor de bestaande fixture en tests, tot het is vervangen.

### 3. Partnerfeed

- Ondertekend met Ed25519 met een **aparte serversleutel**. Die staat buiten de webroot en is alleen
  leesbaar voor het publicatieproces. Hij wordt nooit getoond of gelogd.
- Publicatie automatisch na een wijziging door de advertentiemanager en bij de noodstop. De noodstop
  publiceert direct.
- De app haalt de feed op bij het opstarten en daarna eens per 24 uur (P9). Zij beoordeelt de regels
  lokaal (V2), toont hoogstens één tip tegelijk via `TipPromptKaart` met het label "Partneraanbod" (P3, P8)
  en respecteert een noodstop uit de cache (P9).
- Bedragen in campagneregels en conversies zijn **decimale tekst** in JSON en `DECIMAL(18,4)` in MySQL,
  nooit een float (I1).
- Lagere impact dan de fiscale feed: in het ergste geval verschijnt een ongewenste tip. Daarom is een
  serversleutel aanvaardbaar. Wel moet het mogelijk zijn alles met één klik uit te zetten (P2), en de
  noodstop moet werken.

### 4. Rollen, rechten en 2FA

**Bibliotheek (Library-First, Chapter 9).** Rollen en rechten worden opgeslagen met
**`spatie/laravel-permission`** (MIT-licentie, veel gebruikt; de versie en de ondersteunde
Laravel-versies zijn `TE VALIDEREN` in T10). Afgedwongen worden ze met de ingebouwde **Gates en Policies**
van Laravel (`can`-middleware, `authorize`).

Waarom beide: Gates en Policies zijn het mechanisme om te controleren, maar ze bewaren geen rollen en
toewijzingen. `spatie/laravel-permission` bewaart rollen en rechten in de database en sluit aan op de Gate
van Laravel. Dat is een volwassen RBAC-implementatie zoals `CLAUDE.md` §3.1 vraagt. Alleen Gates met
vaste rollen in de code zouden een eigen rollensysteem zijn. Policies controleren daarnaast regels die
niet in een rol passen, zoals "een gepubliceerde wijzigingsset is niet meer te bewerken".

**Rollen en rechten.** ✓ = toegestaan, — = geweigerd (HTTP 403, met auditregel `geweigerd`).

| Recht | Beheerder | Fiscaal reviewer | Advertentiemanager | Auditor (alleen lezen) |
|---|---|---|---|---|
| Accounts aanmaken, blokkeren, 2FA resetten | ✓ | — | — | — |
| Rollen toewijzen | ✓ (niet aan zichzelf, zie onder) | — | — | — |
| Bronnen en instellingen van de verzameling beheren | ✓ | — | — | — |
| Zelftest bekijken | ✓ | ✓ | — | ✓ |
| Fiscale signalen bekijken | — | ✓ | — | ✓ |
| Signaal verwerpen / wijziging opstellen of bewerken | — | ✓ | — | — |
| Wijziging goedkeuren en wijzigingsset bevriezen | — | ✓ | — | — |
| Payload downloaden en handtekening uploaden (publiceren) | — | ✓ | — | — |
| Publieke sleutels van de fiscale feed beheren | ✓ (alleen met de rotatieprocedure, O3) | — | — | — |
| Gepubliceerde fiscale feeds en hun historie bekijken | ✓ | ✓ | — | ✓ |
| Partners, campagnes, varianten en regels beheren | — | — | ✓ | — |
| Campagne aanzetten | — | — | ✓ | — |
| Noodstop aan- en uitzetten | ✓ | — | ✓ | — |
| Partnerrapportage (boven k-drempel) bekijken | — | — | ✓ | ✓ |
| Meldingen van gebruikers over tips bekijken | — | — | ✓ | ✓ |
| Auditlog bekijken | ✓ | eigen fiscale acties | eigen partneracties | ✓ |

Uitgangspunten:

- **Scheiding fiscaal ↔ advertenties is hard.** Geen enkele rol heeft rechten in beide domeinen. De
  routes van het fiscale deel en het partnerdeel staan in aparte groepen met elk hun eigen
  middleware.
- **De beheerder kan geen fiscale feed maken die de apps accepteren.** Ook als een beheerder zichzelf
  een rol zou geven, mist hij de privésleutel. Een rolwijziging kan nooit door het account zelf worden
  gedaan en wordt altijd gemeld aan alle beheerders en fiscaal reviewers. Of één persoon (de operator)
  meerdere rollen mag hebben, is een open punt (O1).
- **De auditor** leest alleen. Hij kan niets wijzigen, publiceren of aanzetten.
- Elke weigering levert een auditregel op en elke route heeft een test met een account zonder dat recht
  (zoals de regel in `docs/WERKVOORRAAD.md` §1).

**2FA.**

- **Verplicht voor elk account.** Een account zonder bevestigde TOTP komt na het inloggen alleen op de
  pagina om 2FA in te stellen. Er is geen uitzondering per rol.
- Voorgesteld: **Laravel Fortify** (eerste partij), dat TOTP met herstelcodes en wachtwoordbevestiging
  levert. Fortify verplicht 2FA niet zelf. Dat doet een eigen middleware die elke route behalve de
  instelpagina weigert zolang 2FA niet is bevestigd. De definitieve keuze en de onderliggende
  TOTP-bibliotheek worden in T10 vastgesteld (O2).
- **Verse bevestiging** (wachtwoord of TOTP, kort geldig) vóór: goedkeuren, bevriezen, handtekening
  uploaden, rol toewijzen, 2FA van een ander resetten, publieke sleutels wijzigen en de noodstop
  uitzetten. De noodstop **aanzetten** vraagt geen extra stap, zodat die snel kan.
- Inlogpogingen worden begrensd per gebruikersnaam en IP (rate limiting van Fortify/Laravel). Sessies
  hebben een korte inactiviteitstijd, cookies `Secure`, `HttpOnly` en `SameSite=Lax` of strenger. CSRF is
  aan op alle formulieren.
- Gebruikerstekst is Nederlands, ook in de foutmeldingen van Laravel (taalbestanden `nl`, I10).

### 5. Auditlog

- **Append-only.** Een eigen tabel. De applicatie heeft geen code om regels te wijzigen of te verwijderen,
  en een MySQL-trigger weigert `UPDATE` en `DELETE` (hetzelfde patroon als de onwijzigbaarheid in
  `crates/boekhoud-infra`).
- Wat er in komt: inloggen gelukt/mislukt, 2FA ingesteld/gereset, rolwijziging, elke actie op een signaal
  of wijziging, bevriezen, upload van een handtekening (geldig of geweigerd), publicatie (volgnummer,
  SHA-256 van de payload, sleutel-id), elke wijziging aan een campagne, noodstop, sleutelwijziging, en
  elke weigering door een rechtencontrole.
- Elke regel heeft: tijdstip (UTC), account, rol op dat moment, actie, object, uitkomst en IP-adres. Geen
  wachtwoorden, geen TOTP-geheimen en geen sleutelmateriaal.
- **Alle gepubliceerde envelopes worden bewaard** (buiten de webroot), zodat later te bewijzen is wat
  wanneer is gepubliceerd. De bewaartermijn is een open punt (O7).

### 6. Hosting, uitrol en back-ups

**Hosting** (ADR-0015 V5: dezelfde hosting als de feed, mijn.host, een eigen MySQL-database en een eigen
subdomein):

| Eis | Waarde | Status |
|---|---|---|
| PHP-versie | Laravel 12 vraagt PHP 8.2–8.5, Laravel 13 PHP 8.3–8.5 (bron: <https://laravel.com/docs/master/releases>, geraadpleegd 18-10-2026). Laravel 12 krijgt beveiligingsupdates tot 24-02-2027 | Welke versie de hosting biedt voor web **en** CLI: `ONBEKEND` (O4). Welke Laravel-versie: T10 |
| Extensies | Die Laravel vraagt (o.a. `pdo_mysql`, `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `json`, `bcmath`, `fileinfo`), plus `curl` en `sodium` (of `paragonie/sodium_compat` als terugval, zoals nu) | lijst vastleggen en per extensie controleren in T10 |
| Composer | Niet nodig op de hosting: `vendor/` wordt lokaal gebouwd met `composer install --no-dev` en meegeleverd | of de hosting Composer heeft: `ONBEKEND` |
| Cron | `php artisan schedule:run` elke minuut, of de afzonderlijke commando's met een vast interval als de hosting geen cron per minuut toestaat | toegestane frequentie: `ONBEKEND` |
| HTTPS | Verplicht op het subdomein, met HSTS. Certificaat via de hosting | werking op het subdomein: `ONBEKEND` |
| Webroot | Alleen `public/` van Laravel is via het web bereikbaar. `.env`, `storage/`, sleutel van de partnerfeed en archief staan erbuiten | of DirectAdmin de documentroot van een subdomein naar een eigen map laat wijzen: `ONBEKEND` (O4) |
| Database | Eigen MySQL-database en eigen databasegebruiker. Geld als `DECIMAL(18,4)`. Tijdstempels in UTC | MySQL-versie op de hosting: `ONBEKEND` |
| Wachtrij | Geen aparte worker. De `database`-driver, verwerkt vanuit de scheduler, of synchroon | keuze in T10 |

**Uitrol.**

1. Lokaal: de poorten groen (PHPUnit, statische analyse, `composer audit`), daarna
   `composer install --no-dev --optimize-autoloader`.
2. Upload via SFTP of rsync over SSH naar een nieuwe releasemap. Waar de hosting symlinks toestaat:
   omschakelen met een symlink, zodat de uitrol atomisch is.
3. `php artisan down`, `php artisan migrate --force`, `php artisan config:cache`, `php artisan up`.
   Migraties zijn vooruit, idempotent waar dat kan, en een toegepaste migratie wordt nooit gewijzigd
   (`docs/ONTWIKKELING.md` §7). MySQL heeft geen transactionele DDL (ADR-0002).
4. `APP_DEBUG=false` in productie. Geen debugbalk of Telescope in productie.
5. Na de uitrol: de zelftest, en een controle dat `.env`, `storage/` en `vendor/` via het web 403/404 geven.

**Back-ups.**

- **Database:** dagelijkse dump vanuit de scheduler, versleuteld, en een kopie die niet op dezelfde
  hosting staat. Herstel wordt minstens één keer per kwartaal geoefend. Het bewaarbeleid is open (O7).
- **Archief van gepubliceerde envelopes:** mee in de back-up.
- **Sleutel van de fiscale feed:** bij de reviewer, met een **offline** back-up (bijv. versleuteld op een
  USB-stick in een kluis). Nooit op de server of in de back-up van de server. Verlies betekent rotatie
  via een app-update (O3).
- **Sleutel van de partnerfeed:** een versleutelde back-up buiten de hosting. Verlies betekent een nieuwe
  sleutel en een app-update. Tot dan krijgen de apps geen nieuwe tips, en zonder tips blijft alles werken.

### 7. Wat er wordt overgezet en wat verdwijnt

| Bestaand | Wat er gebeurt |
|---|---|
| `server/fiscale-feed/src` (bronnen, HTTP, SRU, XML, wachter, toestand, configuratie van de bronnen) | **Overzetten** naar de Laravel-applicatie (C1). De toestand gaat van `toestand.json` naar de database. Het gedrag blijft gelijk, en dat bewijzen de tests |
| `server/fiscale-feed/tests` (PHPUnit, 221 volgens `CLAUDE.md` §0.2) | **Overzetten** waar ze over bronlogica gaan. De test die de bronnenlijst vergelijkt met de Rust-bronwachter en de cross-taalfixture blijven bestaan. De fixture gaat naar formaat 2 |
| `Ondertekenaar.php`, `Sleutelbeheer.php`, `keygen.php` (sleutel op de hosting) | **Vervallen** voor de fiscale feed. Ondertekenen gebeurt offline (§2). Eventueel hergebruiken voor de serversleutel van de partnerfeed |
| `server/fiscale-feed` als geheel | Wordt verwijderd zodra de Laravel-backend dezelfde bronlogica met groene tests heeft (T11). Tot dan blijft het staan, niet in productie |
| `server/recommendations` (NIET IN PRODUCTIE) | **Vervangen** door C4 en **verwijderd** (T12). Niet overzetten: geen ontwerp, geld als float, en een `evaluate`-endpoint dat bedrijfsgegevens opslaat (in strijd met V2) |
| `crates/boekhoud-bronwacht` (Rust) | Blijft. De feed-client wordt uitgebreid met formaat 2 en `geldig_tot`. De bronwachter blijft terugval en referentie (ADR-0011 §4) |

### 8. Taal, testen en sjablonen

- **Laravel en Blade alleen onder `server/`.** De app zelf blijft Rust/TypeScript. Blade wordt alleen
  gebruikt voor de schermen van het paneel (server-side gerenderd, geen JavaScript-build op de hosting).
- **Tests met PHPUnit, niet Pest.** De bestaande 221 tests zijn PHPUnit en worden overgezet. Eén
  testraamwerk voor alle PHP-code houdt het onderhoud klein. Laravel ondersteunt PHPUnit volledig.
- Alle gebruikerstekst van het paneel is Nederlands (I10).

## Beveiliging

Dreigingsmodel. "Gevolg voor de app" gaat uit van de maatregelen in de rechterkolom.

| Dreiging | Wat een aanvaller kan | Maatregel | Gevolg voor de app |
|---|---|---|---|
| **Hosting overgenomen** (lek in hosting, framework of pakket; gestolen SFTP-wachtwoord) | Bestanden en database lezen en wijzigen, sessies overnemen, een andere payload aanbieden om te laten ondertekenen, de partnerfeed vervalsen (die sleutel staat op de server) | De fiscale sleutel staat niet op de server, dus geen geldige fiscale feed. Het ondertekenhulpmiddel toont de inhoud zelf en controleert het volgnummer. Partnerfeed: noodstop, uitschakelen met één klik (P2), tips alleen als rustige kaart met "Partneraanbod", alleen `https`-links. Geen bedrijfsgegevens op de server, dus niets waardevols te stelen (P4) | Geen vervalste fiscale wijziging. In het ergste geval een ongewenste tip, en verouderde fiscale gegevens na `geldig_tot` (wordt gemeld) |
| **Wachtwoord van een beheerder gestolen** | Inloggen, als ook de TOTP is buitgemaakt | Verplichte TOTP, begrensde inlogpogingen, verse bevestiging voor gevoelige acties, melding aan alle beheerders en reviewers bij rolwijziging, auditlog | De beheerder kan geen geldige fiscale feed maken. Wel campagnes stilzetten (noodstop) |
| **Laptop of sleutel van de reviewer gestolen** | Met sleutel én wachtwoordzin een geldige handtekening maken. Om te publiceren is ook het paneelaccount met TOTP nodig, of een overgenomen server | Sleutel versleuteld met wachtwoordzin of in de sleutelopslag van het OS. Upload alleen met verse 2FA. Elke publicatie wordt gemeld aan alle reviewers en beheerders. De app voert niets automatisch door en toont de bron bij elke wijziging. Na diefstal: publieke sleutel van de server verwijderen en roteren via een app-update (O3) | Een vervalste wijziging wordt hooguit een **concept** dat een mens in de administratie moet goedkeuren, met vindplaats en ingangsdatum |
| **Replay of terugrol** (een oude, geldige feed opnieuw aanbieden; de feed bevriezen) | Apps laten terugvallen naar oude gegevens, of nieuwe wijzigingen tegenhouden | De app weigert een lager volgnummer, en bij een gelijk volgnummer andere inhoud (ADR-0011 §2, `feed.rs`). Na `geldig_tot` meldt de app een verouderde feed (§2.4) | Geen terugrol. Een tegengehouden feed valt op |
| **Toeleveringsketen van Composer-pakketten** | Kwaadaardige code in een pakket of een update | `composer.lock` in de repository, vaste versies, `composer audit` bij elke uitrol, zo weinig pakketten mogelijk (framework, Fortify, `spatie/laravel-permission`, eventueel `sodium_compat`), `vendor/` lokaal gebouwd en niet op de hosting bijgewerkt, review van elke wijziging in de lock. Er wordt niets geïnstalleerd vanuit de browser | Een besmet pakket kan geen fiscale feed vervalsen (sleutel offline). Wel de partnerfeed en sessies, zie de eerste rij |
| Fout of vergissing van de reviewer | Een verkeerd tarief of een verkeerde ingangsdatum publiceren | Bron verplicht. Het ondertekenhulpmiddel toont de inhoud. In de app is het altijd een concept met `beoordeel`/`keur_goed` en waarschuwingen (terugwerkende kracht, afgesloten periode). Herstel door een nieuwe wijzigingsset met een hoger volgnummer | Een mens in de administratie ziet en bevestigt het. Niets wordt herrekend in afgesloten perioden (I4) |
| Misbruik van het telemetrie- of postback-endpoint | Overvloed aan verzoeken, valse conversies | Rate limiting, validatie van elk veld, postback alleen met een geheim per partner (O6), geen gegevens terug in het antwoord | Geen. De app leest niets van deze endpoints |

## Gevolgen

**Positief**
- Eén backend, één inlog met verplichte 2FA, één auditlog en één hostingvorm.
- Een overgenomen hosting kan **geen** fiscale feed meer vervalsen. Dat is sterker dan ADR-0011 §3.
- Een bevriende accountant beoordeelt wat de apps krijgen. Er gaan geen ongeziene signalen naar de
  gebruikers.
- Rollen, sessies, CSRF, rate limiting, migraties, scheduler en taalbestanden komen uit het framework.
  Dat hoeft niet zelf gebouwd te worden.

**Negatief**
- Meer afhankelijkheden: Laravel en zijn pakketten moeten bijgehouden worden. Laravel brengt elk jaar een
  major-versie uit, met twee jaar beveiligingsupdates.
- Laravel vraagt PHP 8.2 of hoger. ADR-0011 rekende met 8.1.
- De reviewer moet regelmatig ondertekenen, ook zonder wijzigingen (`geldig_tot`). Gebeurt dat niet, dan
  melden alle apps een verouderde feed.
- Het payloadformaat verandert (formaat 2). De Rust-client, de fixture en de tests moeten mee.
- Tweede implementatie van de bronlogica blijft bestaan (PHP naast Rust), zoals bij ADR-0011.
- De bestaande code in `server/fiscale-feed` en `server/recommendations` moet worden overgezet of
  verwijderd.

## Alternatieven

| Alternatief | Waarom niet |
|---|---|
| **Gewone PHP houden** (ADR-0011/0015) | Rollen, 2FA, sessies, CSRF, migraties, beheerschermen en een auditlog moeten dan allemaal zelf gebouwd worden. Dat is meer code om veilig te houden dan het framework. De operator koos Laravel |
| **Symfony** | Even volwassen. Maar de operator koos Laravel, en Laravel heeft eerste-partijpakketten voor 2FA (Fortify) en een veelgebruikt RBAC-pakket. Er is geen objectief voordeel van Symfony dat zwaarder weegt |
| **Een VPS met de Rust-bronwachter** | Eén taal, en de bronlogica bestaat al in Rust. Maar het vraagt een VPS met eigen beheer, patches en monitoring, en dus meer kosten. Het beheerpaneel met rollen en 2FA moet er alsnog bij. Kan later opnieuw worden afgewogen met een nieuw ADR |
| **Sleutel van de fiscale feed op de server** (ADR-0011 §3) | Een overgenomen hosting kan dan vervalsen. De operator koos uitdrukkelijk voor offline ondertekening |
| **Gefaseerde uitrol van de fiscale feed** | Fiscale regels gelden voor iedereen op dezelfde datum. Gefaseerd uitrollen zou installaties tijdelijk verschillende gegevens geven |

## Open punten

Niets hiervan wordt aangenomen (G4). Elk punt wordt beantwoord vóór de taak die ervan afhangt.

| # | Vraag | Nodig voor |
|---|---|---|
| O1 | Mag één persoon (de operator) meer dan één rol hebben, bijvoorbeeld beheerder en advertentiemanager? Zo ja, welke combinaties zijn verboden (fiscaal + advertenties is in elk geval verboden)? | T10, T11, T12 |
| O2 | Welk pakket voor TOTP: Fortify, of iets anders? Welke TOTP-bibliotheek zit eronder, en wat zijn de versie en de status volgens Chapter 7? | T10 |
| O3 | Sleutelrotatie en intrekking: hoeveel publieke sleutels kent de app vanaf het begin (aanbevolen: twee, een hoofd- en een reservesleutel bij een tweede persoon, beide offline)? Wie houdt de reservesleutel? Hoe snel na diefstal komt een app-update, terwijl automatische updates uit staan (ADR-0014)? | T9, T10, T11 |
| O4 | Hosting: welke PHP-versies (web en CLI), welke MySQL-versie, kan de documentroot van een subdomein naar `public/` wijzen, mag cron elke minuut, zijn symlinks en SSH beschikbaar? | T10 |
| O5 | Maximale `geldig_tot` van een fiscale feed, en hoe vaak moet de reviewer minimaal ondertekenen? | T9, T10, T11 |
| O6 | Hoe authenticeert een partner zich bij een postback (P4): een geheim per partner met HMAC, of iets anders? Vraagt ook de juridische toets uit §5.17 | T12 |
| O7 | Bewaartermijnen: auditlog, back-ups, telemetrie, archief van gepubliceerde envelopes | T10, T12 |
| O8 | Wie is de fiscaal reviewer, en is één reviewer genoeg of is een tweede goedkeuring (vier ogen) nodig voor publicatie? De RA-review-gate uit `CLAUDE.md` §6.1 geldt voor de fiscale uitkomsten van de software. Of dezelfde persoon ook de feed beoordeelt, is een besluit van de operator | T11 |
| O9 | Keuze van het ondertekenhulpmiddel (§2.3: A, B of C) en het formaat van de versleutelde sleutel | T10 |
| O10 | Laravel 12 of 13, afhankelijk van O4 en de levenscyclus op het moment van bouwen | T10 |

## Gerelateerd

ADR-0010 · ADR-0011 · ADR-0014 · ADR-0015 · `server/fiscale-feed/README.md` ·
`server/recommendations/README.md` · `crates/boekhoud-bronwacht/src/feed.rs` ·
`crates/boekhoud-core/src/wijziging.rs` · `docs/BRONNEN-FISCALE-WIJZIGINGEN.md` §D en §J ·
`FUNCTIONEEL-DESIGN.md` §5.17 · `CLAUDE.md` §0.4, §0.8, §3.1 · `docs/WERKVOORRAAD.md` T9–T13
