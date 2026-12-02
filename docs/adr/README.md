# Architecture Decision Records (vervallen, achtergrond)

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Het ADR-systeem bestaat niet meer. Er komen
geen nieuwe ADR's, en de bestanden in deze map zijn geen bron van besluiten meer. Ze blijven staan als
achtergrond (context, overwegingen en verworpen alternatieven), zodat links blijven werken.

| Wat | Waar het nu staat |
|---|---|
| Geldende technische keuzes | [`CLAUDE.md`](../../CLAUDE.md) §0.4 en [`TECHNIEK-ONTWERP.md`](../../TECHNIEK-ONTWERP.md) |
| Besluiten van de operator (met datum, besluit en gevolg) | [`docs/BESLUITEN.md`](../BESLUITEN.md); fiscale besluiten in [`docs/BESLUITEN-FISCAAL.md`](../BESLUITEN-FISCAAL.md) |
| Open punten uit ADR-0017 t/m ADR-0021 | [`docs/BACKEND-TAKEN.md`](../BACKEND-TAKEN.md) |

De status in de index hieronder is de **laatste status als ADR** vóór 18-10-2026. Hij zegt niet meer of
iets geldt; dat staat in de bronnen hierboven. Een ADR-bestand wordt niet herschreven; alleen een
typefout in een link mag worden hersteld (besluit ADR5).

## Index

| ADR | Besluit | Status |
|---|---|---|
| [0001](ADR-0001-boekhoudkern-in-rust.md) | Boekhoudkern in Rust, gedeeld via WebAssembly | Geaccepteerd |
| [0002](ADR-0002-mysql-als-clouddatabase.md) | MySQL 8.4 als clouddatabase | Geaccepteerd |
| [0003](ADR-0003-eigen-changelog-sync.md) | Eigen changelog-sync in plaats van een sync-engine van een derde | Geaccepteerd |
| [0004](ADR-0004-tauri-als-desktop-shell.md) | Tauri 2 als Windows-shell, niet Electron | Geaccepteerd |
| [0005](ADR-0005-react-vite-webclient.md) | React 19 + Vite 7 als webclient | Geaccepteerd |
| [0006](ADR-0006-database-per-praktijk.md) | Multi-tenancy via database-per-praktijk | Geaccepteerd (vervangen door MT-1, 25-10-2026, `docs/BESLUITEN.md` §51) |
| [0007](ADR-0007-pdf-generatie.md) | PDF-generatie via Chromium-print | Geaccepteerd |
| [0008](ADR-0008-promptbibliotheek-met-json-schema.md) | Promptbibliotheek als code met JSON-schema-uitvoer | Geaccepteerd |
| [0009](ADR-0009-ai-runtime-en-providers.md) | AI-runtime en providers: lokaal Gemma via Ollama, cloud via OpenAI-compatibel en Anthropic | Geaccepteerd; §1 en §5 deels achterhaald door ADR-0012 |
| [0010](ADR-0010-automatische-updates.md) | Automatische updates: Tauri-updater met een eigen update-server | Geaccepteerd; §1 en §2 niet van kracht in release 0.1 (zie ADR-0014) |
| [0011](ADR-0011-centrale-fiscale-feed.md) | Centrale fiscale feed: PHP-script op de webhosting, ondertekend bestand | Geaccepteerd; deels achterhaald door ADR-0017 (§1 en §3) |
| [0012](ADR-0012-ai-runtimedetectie-en-windows-ocr.md) | AI: runtimedetectie, Windows-OCR als eerste stap, Foundry Local voorwaardelijk (achterhaalt ADR-0009 deels) | Geaccepteerd; §3 achterhaald door ADR-0013 |
| [0013](ADR-0013-windows-native-ai-standaard.md) | Windows-native AI als standaard; Gemma alleen als terugval | Geaccepteerd |
| [0014](ADR-0014-automatische-updates-uit-in-mvp.md) | Geen automatische updates in release 0.1; handmatig bijwerken (achterhaalt ADR-0010 §1 en §2 voor deze release) | Geaccepteerd |
| [0015](ADR-0015-een-php-beheerpaneel.md) | Eén PHP-beheerpaneel voor alle servercode (fiscale feed, aanbevelingen, partnerbeheer); wijzigt `CLAUDE.md` §0.8 | Geaccepteerd (17-10-2026); V4 wacht op een ontwerphoofdstuk; deels achterhaald door ADR-0017 (PHP zonder framework en de uitvoering van V1; V2–V5 blijven) |
| [0016](ADR-0016-android-metgezel-app.md) | Android-metgezel-app met Tauri 2, ML Kit en een apparaatkoppeling met eenmalig token en ECDSA-sleutel; past `CLAUDE.md` §0.8 aan | Geaccepteerd (18-10-2026) |
| [0017](ADR-0017-laravel-backend.md) | Eén centrale backend in Laravel: fiscale feed met offline ondertekening (sleutel niet op de server), partnerbeheer, rollen met verplichte 2FA; achterhaalt ADR-0011 §1 en §3 en ADR-0015 deels; past `CLAUDE.md` §0.4 en §0.8 aan | Geaccepteerd (besluit operator 18-10-2026); §4 wordt achterhaald door ADR-0019 en, voor 2FA, door ADR-0020, elk zodra dat geaccepteerd is |
| [0018](ADR-0018-partnerfeed-triggers-en-telemetrie.md) | Partnerfeed, lokale triggers en opt-in-telemetrie: twee ondertekende feeds met eigen sleutels, 56 lokaal evalueerbare triggers, dagpseudoniem in plaats van een installatie-id, k-anonimiteit, geen device fingerprinting; gids en selfservice zijn naar later | Voorgesteld (18-10-2026; herzien in het T10-herstel; §8 en Q2 volgen ADR-0019) |
| [0019](ADR-0019-hoofdadministrator-en-rollen-backend.md) | Hoofdadministrator met ondertekend bestandsanker en bootstrap via de CLI, administrators met rechten in beide domeinen, extra 2FA-stap per gevoelige handeling, auditlog onuitwisbaar voor iedereen; achterhaalt ADR-0017 §4 | Voorgesteld (besluit operator 18-10-2026, uitwerking wacht op bevestiging; open punten 0-9) |
| [0020](ADR-0020-tweede-factor-methoden.md) | Tweede factor: meerdere methoden per account of installatie; desktop met Windows Hello of een FIDO2-sleutel via `webauthn.h`, nummer-matching via de telefoon over het LAN en TOTP als terugval; backend met WebAuthn (`laravel/passkeys`) verplicht, apparaatgebonden voor de hoge rollen, en een WebAuthn-bevestiging per gevoelige handeling; herstelcodes minstens 64 bits en na gebruik vervangen; geen e-mail, SMS of SSO als factor; vult ADR-0016 aan, beantwoordt ADR-0019 open punt 2 (voorstel), achterhaalt ADR-0017 §4 (2FA) en in ADR-0019 "verplichte TOTP voor elk account" na acceptatie | Voorgesteld (18-10-2026; open punten 1-11; sceptische review verwerkt, zie `docs/reviews/2026-10-18-ADR-0020.md`) |
| [0021](ADR-0021-backupbestemmingen.md) | Back-ups naar meerdere bestemmingen tegelijk (map, externe schijf, netwerkpad, sync-map in fase 1), één keer maken en per bestemming kopiëren, eerlijke voortgang per bestemming | Voorgesteld (18-10-2026; fase 0–1 besluit regisseur, fase 2–3 open punten) |

**Statuswaarden (historisch):** *Voorgesteld* · *Geaccepteerd* · *Achterhaald door ADR-XXXX* · *Vervangen*

## Cloudsync-voorstellen (geen ADR)

De cloudsync-voorstellen CS-1 en CS-3 zijn **geen ADR's** en krijgen geen nummer. Zij staan als
ontwerpvoorstel naast het functioneel ontwerp:

| Voorstel | Onderwerp |
|---|---|
| [CS-1](../CLOUD-SYNC-VOORSTEL-CS-1.md) | End-to-end encryptie met account-rootkey en domeinsleutels |
| [CS-3](../CLOUD-SYNC-VOORSTEL-CS-3.md) | Syncprotocol v2: snapshot, entiteitsklassen, conflict-inbox en close-barrière |

## Een nieuwe keuze vastleggen

Niet meer met een ADR. Een keuze van taal, framework, database, protocol of externe afhankelijkheid
legt de operator vast als besluit in [`docs/BESLUITEN.md`](../BESLUITEN.md) (`CLAUDE.md` §0.7 D4);
daarna worden `CLAUDE.md` §0.4 en `TECHNIEK-ONTWERP.md` bijgewerkt. Het voorstel bevat de context, de
keuze, de gevolgen en de verworpen alternatieven, met bronnen (`CLAUDE.md` Chapter 7 en 9).
