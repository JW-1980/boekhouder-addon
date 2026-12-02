# ADR-0010 — Automatische updates: Tauri-updater met een eigen update-server

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 15-10-2026
**Betrokken:** kernteam, operator

## Context

De operator vraagt (15-10-2026) om een **backend en systeem voor automatische updates** van de
software. Het product heeft twee clients (ADR-0004, ADR-0005): een Windows-app (Tauri 2) en een
webclient. Daarnaast zijn er **fiscale gegevens** (tarieven, grenzen) die op een eigen ritme
veranderen; die lopen via de goedkeuringsstap uit `crates/boekhoud-core/src/wijziging.rs` en zijn
**geen** software-update (zie §6).

Feiten over de Tauri-updater (bron: <https://v2.tauri.app/plugin/updater/>, geraadpleegd
15-10-2026):

| Feit | Stand |
|---|---|
| Ondertekening van updates is verplicht en kan niet worden uitgeschakeld; publieke sleutel in de app, privésleutel bij de bouw | geverifieerd |
| Verlies van de privésleutel = bestaande installaties kunnen geen updates meer ontvangen | geverifieerd |
| Twee servervormen: statisch JSON-bestand, of een dynamische server die `200` + manifest of `204 No Content` teruggeeft | geverifieerd |
| URL-variabelen `{{current_version}}`, `{{target}}`, `{{arch}}`; extra headers kunnen vanuit Rust worden meegestuurd | geverifieerd |
| Endpoints, publieke sleutel (sleutelrotatie) en versievergelijking zijn tijdens runtime in te stellen | geverifieerd |
| Windows: `installMode` `passive` (voortgangsvenster, standaard), `basicUi`, `quiet`; de app sluit af tijdens de installatie | geverifieerd |
| TLS is in productie verplicht | geverifieerd |
| Minimale Rust-versie van de plugin: 1.90 (ontwikkelmachine: 1.97.1) | geverifieerd |

## Besluit

### 1. Windows-app: officiële Tauri-updater-plugin

Geen eigen updatemechanisme in de app. De plugin doet download, handtekeningcontrole en installatie
(`installMode: passive`).

### 2. Een eigen, dynamische update-server

Een statisch `latest.json` (bijv. op GitHub Releases) is niet voldoende, omdat het product nodig
heeft:

| Behoefte | Waarom |
|---|---|
| **Kanalen** `stabiel` en `bèta` | Accountantspraktijken willen eerst testen |
| **Gefaseerde uitrol** in procenten | Een fout bereikt eerst een klein deel van de installaties |
| **Versie terugtrekken** | Een kapotte versie wordt niet meer aangeboden, ook niet halverwege de uitrol |
| **Minimumversie** | Een versie met een bekende rekenfout of een verlopen koppeling moet worden bijgewerkt; de app toont dat dringend, maar installeert nog steeds pas na akkoord (§4) |
| **Release-notes in het Nederlands** | Invariant I10 |

De server is **stateless**: hij leest een releasecatalogus (JSON, onder versiebeheer) en beslist
deterministisch. De installatiepakketten zelf staan op statische opslag (GitHub Releases of
objectopslag); de server geeft alleen de URL en de handtekening door.

**Gefaseerde uitrol zonder persoonsgegevens:** de app stuurt een willekeurige, lokaal gegenereerde
installatie-id mee (geen gebruikers-, administratie- of apparaatgegevens; AVG-dataminimalisatie). De
server berekent daaruit een vast emmernummer 0–99 en biedt de update aan als dat nummer onder het
uitrolpercentage ligt. Dezelfde installatie krijgt dus steeds hetzelfde antwoord.

De beslislogica (versievergelijking, kanaal, uitrol, terugtrekken, minimumversie, validatie van de
catalogus) komt in een eigen crate zonder I/O, zodat zij net als de kern uitputtend te testen is;
de HTTP-laag eromheen is dun.

### 3. Webclient

De webclient wordt bijgewerkt door een nieuwe uitrol op de server. Een geopende browser krijgt de
melding "Er is een nieuwe versie" met de knop "Nu vernieuwen"; nooit een geforceerde herlaadactie
terwijl er onopgeslagen invoer is.

### 4. Wanneer installeren

| Regel | Uitwerking |
|---|---|
| Controleren | Bij het opstarten en daarna elke 6 uur; uit te zetten door de beheerder (bijv. beheerde werkplekken) |
| Downloaden | Automatisch op de achtergrond |
| Installeren | **Pas na akkoord van de gebruiker** ("Nu bijwerken" / "Bij afsluiten"), nooit tijdens onopgeslagen werk of een lopende verzending (aangifte, deponering, betaalbestand) |
| Minimumversie niet gehaald | Dringende melding in het meldingscentrum; verzendfuncties (I7) worden geblokkeerd tot de update is geïnstalleerd, alle andere functies blijven werken |

### 5. Lokale database bij een update

Vóór de eerste start van een nieuwe versie maakt de app een **back-up** van de lokale database, en
voert dan de migraties uit (`docs/ONTWIKKELING.md` §7). Mislukt een migratie, dan wordt de back-up
teruggezet en start de app niet met een half gemigreerde database; de gebruiker krijgt een
Nederlandse foutmelding en de mogelijkheid de vorige versie opnieuw te installeren.

### 6. Fiscale gegevens zijn geen software-update

Tarief- en wetswijzigingen worden gesignaleerd (`docs/BRONNEN-FISCALE-WIJZIGINGEN.md` §D) en
**na goedkeuring van de gebruiker** doorgevoerd met de ingangsdatum, zodat oude transacties met het
oude tarief blijven rekenen (`wijziging.rs`, `tijdlijn.rs`). Een software-update mag zo'n
voorstel meeleveren, maar voert het nooit zelf door.

### 7. Sleutelbeheer

De privésleutel voor het ondertekenen staat alleen in de geheimenopslag van de bouwstraat (CI) en
in een offline back-up bij de operator. Rotatie loopt via de runtime-instelling van de publieke
sleutel: een release die met de oude sleutel is ondertekend levert de nieuwe publieke sleutel mee.

## Gevolgen

**Positief**
- Handtekeningcontrole en installatie zijn de beproefde code van Tauri.
- Kanalen, uitrol en terugtrekken zonder dat de app opnieuw hoeft te worden uitgebracht.
- Geen persoonsgegevens nodig voor de uitrol.

**Negatief**
- Een extra (kleine) dienst om te beheren en te bewaken.
- Verlies van de privésleutel is onherstelbaar voor bestaande installaties; dat vraagt
  sleuteldiscipline.

## Alternatieven

| Alternatief | Waarom verworpen |
|---|---|
| Statisch `latest.json` op GitHub Releases | Geen kanalen, geen gefaseerde uitrol, terugtrekken alleen door het bestand te vervangen |
| CrabNebula Cloud (partner van Tauri) | Afhankelijkheid van een derde voor de distributie; kan later als hosting worden heroverwogen |
| Eigen updatemechanisme in de app | Handtekeningcontrole en installatie zelf bouwen is een onnodig beveiligingsrisico |
| MSIX via de Microsoft Store | Geen controle over de uitrol; niet elke zakelijke werkplek heeft de Store |

## Open punten

| # | Punt | Vóór |
|---|---|---|
| 1 | Hosting van de update-server en de pakketten (EU) | eerste release |
| 2 | Code-signing-certificaat voor Windows (SmartScreen) — los van de Tauri-handtekening | eerste release |
| 3 | Controle-interval en uitzetknop voor beheerde werkplekken bevestigen | operator |

## Gerelateerd

ADR-0004 · ADR-0005 · `docs/ONTWIKKELING.md` §7 · `docs/BRONNEN-FISCALE-WIJZIGINGEN.md`
