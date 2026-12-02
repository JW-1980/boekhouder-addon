# ADR-0020 — Tweede factor: meerdere methoden per account, WebAuthn als sterkste methode, geen e-mail, SMS of SSO als factor

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Voorgesteld. De sceptische review (R20-01 t/m R20-19, zie onderaan) is in dit concept verwerkt. Geaccepteerd
zodra de operator de open punten heeft beantwoord. Tot dan bouwt niemand iets uit dit ADR, behalve de taak met grens
`VRIJ` in `docs/ROUTE-1.0.md` §5.7: **V260** (herstelcodes van de desktop naar 80 bits, met een nieuwe code na elk
gebruik). Voor de nacht van 18 op 19-10-2026 geldt bovendien `docs/NACHTPLAN.md` §1 prioriteit 3: alleen V260, en in de
backend alleen TOTP als verwisselbare methode (`docs/WERKVOORRAAD.md` §0 punt 5). Windows Hello, nummer-matching,
FIDO2-binding en passkeys worden niet gebouwd, ook niet als voorlopig besluit.
**Datum:** 18-10-2026
**Betrokken:** operator (wens, 18-10-2026), Claude (uitwerking), sceptische review (aparte agent, alleen lezen). Het
onderzoek met bronnen staat in `docs/reviews/2026-10-18-onderzoek-tweede-factor.md` (hierna: "het onderzoek"); de review
van de bestaande TOTP-grendel in `docs/reviews/2026-10-18-PR95-totp-grendel.md`; de review van dit ADR in
`docs/reviews/2026-10-18-ADR-0020.md`. Waar dit ADR een bewering doet over een standaard, een platform of een pakket,
komt die uit het onderzoek of uit de review (die NIST SP 800-63B-4 en de CISA-factsheet opnieuw heeft gelezen), met de
zekerheid die het daar heeft. Er is voor dit ADR verder niets nieuws opgezocht.
Uitwerking door Claude, **niet letterlijk door de operator besloten**: de verdeling over primair, alternatief, terugval
en herstel, het datamodel (§A5 en §B6), de controle van een assertie (§A1, §B3), het ontgrendeleindpunt (§A3), het
sleutelbeheer bij binding (§A2), de bevestiging per handeling (§B3), de registratie van een WebAuthn-sleutel voor het
hoofdaccount en de aanstelling (§B4) en het herstel door een ander (§B5).

**Vult aan (na acceptatie):**
- **ADR-0016** §5, §6 en §8, en open punt 4 daar: de telefoon wordt ook een ontgrendelmethode voor de desktop
  (nummer-matching over het LAN, §A3), met een aparte Keystore-sleutel die authenticatie per gebruik vraagt. Dat vraagt
  een **beperkt ontgrendeleindpunt** op de koppelserver terwijl de desktop vergrendeld is. Nu start de koppelserver dan
  helemaal niet. Intrekken en terugzetten (ADR-0016 §8) gelden ook voor de ontgrendelsleutel (§A3 punt 8). ADR-0016 zelf
  blijft onwijzigbaar; de aanvulling staat hier.
- **ADR-0019** open punt 2 (vorm van de extra 2FA-stap): beantwoord als voorstel in §B3. Open punt 3 deels: de
  aanstelling en het ontslag als WebAuthn-assertie met volgnummer (§B4), de offline ondertekening van het anker (§B4) en
  de eis aan offline herstelcodes (§B5).

**Achterhaalt (na acceptatie):**
- **ADR-0017 §4, onderdeel 2FA:** "Een account zonder bevestigde TOTP" en "verplichte TOTP" worden "een account zonder
  de verplichte tweede factoren uit §B1". De rest van §4 (rate limiting, sessies, CSRF, Nederlandse tekst) blijft.
- **ADR-0019**, "Blijft van kracht uit ADR-0017 §4": de woorden "verplichte TOTP voor elk account". Voor de
  hoofdadministrator, de administrators en de fiscaal reviewer is TOTP na acceptatie zelfs **niet** toegestaan (§B1).
  Wordt ADR-0019 later geaccepteerd dan dit ADR, dan blijft dit punt gelden.
- **De voorlopige regel in `docs/WERKVOORRAAD.md` §0 punt 5** ("de extra 2FA-stap is een verse TOTP-code per handeling")
  wordt vervangen door §B3. Die regel legt al vast dat de tweede factor een verwisselbare methode per account is, achter
  één interface, met meer dan één methode per account. Daar sluit dit ADR op aan.

**Niet geraakt:** ADR-0017 §2. De fiscale feed wordt offline ondertekend; de privésleutel staat nooit op de server. Een
tweede factor in het paneel vervangt die handtekening niet.

## Context

### De wens van de operator

Op 18-10-2026 vroeg de operator om "beveiliging het beste van het beste, afgewogen tot best effort". Hij noemde vijf
richtingen: **nummer-matching** (zoals Microsoft Authenticator), een **code per e-mail**, een **YubiKey**, **passkeys** en
**SSO via Firebase**. Het gaat om twee verschillende plekken:

- **(A) De desktop:** de lokale Windows-app (Tauri 2 met WebView2), zonder server en zonder account.
- **(B) De centrale backend:** het Laravel-paneel op gedeelde hosting (ADR-0017, ADR-0019), voor een handvol
  medewerkers en later adverteerders (`docs/WERKVOORRAAD.md` T15).

### Wat er nu is (gelezen in de repository)

| Onderwerp | Stand | Bron |
|---|---|---|
| Desktopgrendel | Optionele TOTP-grendel: RFC 6238, venster ±1, geen replay, pogingslimiet in de database (5 vrije pogingen, daarna een blokkade die verdubbelt tot hoogstens 900 s, **zonder** uitschakeling na 100 mislukkingen), acht eenmalige herstelcodes van 8 tekens (**40 bits**), alleen de SHA-256-hash opgeslagen. Op tak `ccr-da41b7de-ezxyn8` (PR #103), nog niet op `main`. | `crates/boekhoud-app/src/tweefactor.rs` (`VRIJE_POGINGEN`, `BLOKKADE_MAX_SECONDEN`, `blokkade_seconden`), `crates/boekhoud-koppeling/src/totp.rs` `nieuwe_herstelcode`, `migrations/sqlite/024_tweefactor.sql` |
| Review van die grendel | P95-01 (HIGH, telefoon kwijt) is in code opgelost: een herstelcode geldt ook voor uitzetten, nieuwe codes en een nieuwe telefoon. P95-02, P95-04 tot en met P95-08 verwerkt. P95-03 deels: de markering op installatieniveau is niet gebouwd (F178). F102 staat op `REPORTED`, want de Windows-runtime is niet geverifieerd. | `docs/reviews/2026-10-18-PR95-totp-grendel.md`; `VOORTGANG.md` F102, F174, F178 |
| Herregistratie TOTP | `tweefactor_herregistreer` zet de grendel **uit** tot de nieuwe registratie is bevestigd (`vervang_tweefactor`) | `crates/boekhoud-app/src/tweefactor.rs` |
| Databasesleutel desktop | Staat in Windows Referentiebeheer. Elke grendel is daardoor een **poort in de applogica**, geen cryptografische binding: wie in de Windows-sessie code kan uitvoeren, leest de sleutel uit (F175, onderzoek O-5). | `apps/desktop/src-tauri/Cargo.toml`; onderzoek §1 |
| Back-ups desktop | Versleuteld met een sleutel uit het back-upwachtwoord (Argon2id); de databasesleutel opent een back-up niet. Een back-up bevat het hele databasebestand, dus ook de grendel (F174). | `apps/desktop/src-tauri/src/backup.rs` (moduledoc) |
| Telefoon | ECDSA P-256 in de Keystore, `setUserAuthenticationRequired(false)`, vastgezet TLS, ondertekende verzoeken, poort 47821, `minSdk = 26`. Biometrie alleen als schermgrendel. Geen push. | [ADR-0016](ADR-0016-android-metgezel-app.md) §3, §5, §6; `apps/mobiel/src-tauri/gen/android/app/build.gradle.kts` |
| Koppelserver bij vergrendeling | Start niet zolang de desktop vergrendeld is; na ontgrendelen start de volledige koppelserver (`start_achtergrondtaken`) | review PR95, `apps/desktop/src-tauri/src/lib.rs`, `apps/desktop/src-tauri/src/tweefactor.rs` |
| `windows`-crate | Versie 0.62.2 staat al in de workspace (`crates/boekhoud-ocr/Cargo.toml`) | onderzoek §5 A1 |
| Backend | Fortify `^1.41` trekt `laravel/passkeys` al mee; Blade zonder JavaScript-build; verplichte TOTP | ADR-0017 §4 en §8; `docs/LARAVEL-BACKEND.md` (tak `agent/t10-backend-ontwerp`, niet op deze tak) |
| ADR-0019 | Het anker legt een hash van elke tweede factor vast ("TOTP-geheim of publieke sleutel van een WebAuthn-sleutel") en wordt ondertekend met een sleutel die nooit op de server staat; de aanstelling van een administrator wordt ondertekend met de tweede factor; extra 2FA per gevoelige handeling (open punt 2); offline herstelcodes (open punt 3); resetrechten per rol in §1 | [ADR-0019](ADR-0019-hoofdadministrator-en-rollen-backend.md) §1–§3 |

### Wat de standaarden zeggen (uit het onderzoek, §2, en de review)

| # | Bevinding | Bron | Zekerheid |
|---|---|---|---|
| N2 | Een dienst op AAL2 moet minstens één **phishingbestendige** methode aanbieden | NIST SP 800-63B-4 §2.2.2, <https://pages.nist.gov/800-63-4/sp800-63b.html> | HOOG |
| N3 | Een overgetypte code (OTP, out-of-band) is **niet** phishingbestendig | idem §3.2.5 | HOOG |
| N4 | **E-mail mag niet** voor out-of-band-authenticatie worden gebruikt ("SHALL NOT"); bevestigings- en herstelcodes per e-mail vallen daar niet onder | idem §3.1.3.1 | HOOG |
| N5 | SMS is een beperkte (restricted) authenticator | idem §3.1.3.3 | HOOG |
| N6 | Bij nummer-matching moet het getal worden **overgebracht**. Kiezen uit een lijst "is not sufficient", want het getal is dan te raden | idem §3.1.3 | HOOG |
| N7 | Het aantal of de snelheid van pushverzoeken moet begrensd zijn | idem §3.1.3.2 | HOOG |
| N9 | Syncbare passkeys zijn toegestaan op AAL2, niet op AAL3 (daar moet de sleutel niet-exporteerbaar zijn) | idem §2.3, §3.1.6.1 | HOOG |
| N10 | Pogingslimiet hoogstens 100 opeenvolgende mislukkingen, door die authenticator uit te schakelen ("by disabling that authenticator") | idem §3.2.2 | HOOG |
| N11 | Opgeslagen herstelcodes: **minstens 64 bits**, gehasht, eenmalig. **Na gebruik van een opgeslagen herstelcode SHALL de CSP die code ongeldig maken en een nieuwe herstelcode uitgeven.** Een code per e-mail is hoogstens 24 uur geldig. Herstel op AAL2: twee herstelcodes via verschillende routes, één herstelcode plus een enkelvoudige gebonden authenticator, of opnieuw identiteitsvaststelling (repeated identity proofing). Elk herstel geeft in alle gevallen een melding. | idem §4.2 | HOOG |
| C1 | CISA rangschikt FIDO/WebAuthn als sterkst; daarna app-OTP en push mét nummer-matching; dan push zonder; SMS als zwakst. Bij nummer-matching moet de gebruiker het getal **invoeren**. | <https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf> | HOOG |
| C2 | Nummer-matching is een tussenoplossing tegen MFA-moeheid, geen vervanging van phishingbestendige MFA | <https://www.cisa.gov/sites/default/files/publications/fact-sheet-implement-number-matching-in-mfa-applications-508c.pdf> | MIDDEL |
| M1 | Microsoft Authenticator: de gebruiker **typt** het getal van het inlogscherm in de app | <https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-number-match> | HOOG |
| W1 | WebAuthn Level 3 is een W3C-aanbeveling (25-08-2026) en bevat de PRF-extensie | <https://www.w3.org/TR/webauthn-3/> | HOOG (in de review niet opnieuw gecontroleerd) |

### Wat dat betekent voor de vijf richtingen

| Richting van de operator | Uitkomst van het onderzoek |
|---|---|
| Nummer-matching | Alleen in de vorm van Microsoft: het getal **intypen** op de telefoon (N6, M1, C1). De lijstvariant ("tik het juiste getal aan") voldoet niet (onderzoek O-2). Ook de getypte vorm is niet phishingbestendig (C1, C2). |
| Code per e-mail | Geen tweede factor (N4). Wel bruikbaar als meldkanaal en als één van twee herstelroutes, hoogstens 24 uur geldig (N11). |
| YubiKey (FIDO2) | Phishingbestendig en apparaatgebonden. Prijs volgens de Yubico-winkel €35,09 (Security Key NFC) tot €70,18 (YubiKey 5 NFC), inclusief btw (<https://www.yubico.com/nl/store/>; in de review niet opnieuw gecontroleerd). Op de desktop de enige methode die de databasesleutel cryptografisch kan binden (`hmac-secret`/PRF). |
| Passkeys | Phishingbestendig; syncbaar op AAL2 (N9). Voor de backend de primaire factor. Op de desktop via Windows Hello. |
| SSO via Firebase | Valt af. Gegevens alleen in Amerikaanse datacenters (<https://firebase.google.com/support/privacy>); MFA vraagt een upgrade naar Identity Platform en de documentatie beschrijft SMS (<https://firebase.google.com/docs/auth/web/multi-factor>); het Data Privacy Framework ligt in hoger beroep bij het HvJ EU (C-703/25 P, <https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20251201-european-court-of-justice-to-review-challenge-to-eu-us-data-privacy-framework>); het anker van ADR-0019 kan dan geen wachtwoordhash en tweede factor meer vastleggen. |

### Twee dreigingsmodellen

- **Desktop (A):** iemand aan een onbeheerde, ingelogde pc; diefstal van de laptop (gedekt door SQLCipher, en door
  BitLocker als dat aanstaat: `ONBEKEND` per gebruiker); malware in de Windows-sessie. Phishing van een lokale aanmelding
  is nauwelijks een scenario, want er is geen website om na te maken.
- **Backend (B):** phishing van beheerders met een realtime proxy, credential stuffing, overname van de hosting
  (ADR-0017), databasetoegang (ADR-0019, anker).

Daarnaast, per dreiging (review R20-16; opbouw zoals de beveiligingsanalyse van ADR-0016):

| Dreiging | Maatregel | Restrisico |
|---|---|---|
| **Replay** van een code, assertie of verzoek | TOTP-teller in de database (bestaand); challenge en nonce van 128 bits uit een CSPRNG, eenmalig verbruikt in dezelfde transactie als de handeling (§A1, §A3 punt 1, §B3) | Een nonce-cache die vluchtig is (ADR-0016 §8) geldt niet voor ontgrendelen: daar staat het verzoek in de database |
| **Downgrade** naar de zwakste methode | Per rol (B) of per installatie (A) staat vast welke methode voor welke handeling geldt; een andere wordt geweigerd (gemeenschappelijk punt 6, §B1) | Op de desktop blijven TOTP en de herstelcodes geldig naast Windows Hello; dat is bewust, want phishing speelt daar nauwelijks |
| **Herstel als achterdeur** | Op de desktop gelden herstelcodes onder binding niet voor ontgrendelen (§A2); in de backend herstel volgens de rechten van ADR-0019 §1, met wachttijd en annulering (§B5) | Het back-upwachtwoord is een tweede weg naar de gegevens (§A2 punt g, open punt 2) |
| **Social engineering bij herstel** (helpdesk, telefoon, mail) | Identiteit bevestigd via een kanaal dat in het account vastligt, niet via het kanaal van het verzoek; wachttijd met annuleerlink; eenmalige registratiecode via een tweede route (§B5) | Een aanvaller die ook het vastgelegde kanaal heeft overgenomen |
| **LAN-aanvaller op het ontgrendeleindpunt** | Alleen luisteren na een klik op de desktop, aparte router met één route, ondertekende verzoeken, limiet per IP-adres, één verzoek tegelijk (§A3 punt 1) | Elke fout in die ene handler is volledige toegang, want het proces heeft de ontsleutelde database open; daarom een eigen review (V267) |
| **Gestolen telefoon** | Ontgrendelsleutel vraagt authenticatie per gebruik, met sleutelattestatie (§A3 punt 4); getal van 3 cijfers, één poging per verzoek (§A3 punt 2); intrekken trekt beide sleutels in (§A3 punt 8) | Wie de pincode van de telefoon kent, als `AUTH_DEVICE_CREDENTIAL` blijft (open punt 4) |
| **Nagemaakt ontgrendelvenster** (een ander programma dat het vergrendelscherm nabootst; onderzoek, LAAG) | Windows Hello en FIDO2 tonen hun eigen systeemvenster; de app vraagt de herstelcode alleen in haar eigen vergrendelscherm | Malware in de Windows-sessie kan elk venster nabootsen; zonder §A2 is dat volledige toegang (F175) |

ADR's zijn onwijzigbaar (`CLAUDE.md` §0.7 D4). Dit raakt beveiliging, schema, protocol en het publieke contract, en
vraagt daarom een eigen ADR en een sceptische review (`CLAUDE.md` §0.9 punt 7).

## Besluit (voorgesteld)

### Gemeenschappelijk

1. **Meer dan één methode per account (B) of per databasebestand (A; zie F178 en V266).** Elke methode is een
   verwisselbare implementatie achter één interface (`TweedeFactor` met `verifieer`), zoals `docs/WERKVOORRAAD.md` §0
   punt 5 al voorschrijft. Een account of databasebestand kan meer methoden tegelijk hebben. De laatste methode is niet te
   verwijderen zolang de grendel (A) of de verplichting (B) geldt.
2. **Herstelcodes van minstens 64 bits**, uit een CSPRNG, alleen gehasht opgeslagen, eenmalig, en na elk gebruik
   vervangen door een nieuwe code (N11; onderzoek O-1).
3. **Elk herstel, elke registratie en elke verwijdering van een methode** levert een auditregel op. In de backend gaat
   er ook een melding uit (N11). Op de desktop toont de app bij de volgende start of ontgrendeling een melding ("Op
   <datum> is een herstelcode gebruikt" of "Op <datum> is de grendel uitgezet"), totdat de eigenaar die heeft gezien.
4. **Eerlijke taal.** Een grendel die alleen een poort in de applogica is, noemt de UI niet "versleuteld" of
   "cryptografisch beschermd" (`CLAUDE.md` §1.2). Alle gebruikerstekst is Nederlands (I10).
5. **Geen derde partij in de aanmelding.** Geen pushdienst, geen SSO-aanbieder en geen SMS-aanbieder. Sleutelmateriaal
   blijft op het apparaat of in de eigen database (`CLAUDE.md` Privacy, §0.8).
6. **De zwakste geaccepteerde methode bepaalt de sterkte.** Per rol (B) of per installatie (A) staat vast welke methoden
   voor welke handeling gelden; een methode die daar niet staat, wordt geweigerd, ook als zij geregistreerd is.

### A. Desktop

| Laag | Methode | Waarom |
|---|---|---|
| **Basis** | Windows-aanmelding, plus **automatische vergrendeling van de app na inactiviteit** (instelbaar) | Dekt het belangrijkste risico: een onbeheerde, ingelogde pc. Ontbreekt nu (review P95-10). De standaardduur is open punt 1. |
| **Primair** (aanbevolen bij "grendel aan") | **Windows Hello** als platformauthenticator via de Win32-WebAuthn-API (`webauthn.h`), aangeroepen vanuit Rust, met `userVerification=required` | Gratis, geen nieuwe crate, bekend bij de gebruiker, geen telefoon of netwerk nodig. De app controleert de handtekening zelf volgens §A1. |
| **Alternatief primair** | **Nummer-matching met de gekoppelde telefoon over het LAN** (§A3) | Voor wie de metgezel-app al gebruikt: geen tijdsdruk, authenticatie per gebruik op de telefoon (biometrie of, afhankelijk van open punt 4, de pincode van de telefoon). |
| **Sterkst (optioneel)** | **FIDO2-sleutel** (bijvoorbeeld een YubiKey) via dezelfde API; met `hmac-secret`/PRF als **cryptografische binding** van de databasesleutel (§A2) | De enige laag die ook malware in de sessie beperkt en de omwegen van P95-03 en F178 cryptografisch dichtmaakt. |
| **Terugval** | **TOTP** (bestaand) | Werkt zonder Windows Hello, zonder netwerk en zonder hardware. |
| **Herstel** | Herstelcodes van **80 bits** (§A4), na elk gebruik vervangen, meer dan één geregistreerde methode, en een herstelcode die ook uitzetten en opnieuw registreren toestaat (al gebouwd, P95-01) | Telefoon of sleutel kwijt mag geen gegevensverlies betekenen (bewaarplicht 7 jaar). |

Of Windows Hello primair wordt, of TOTP primair blijft, is open punt 1.

#### A1. Windows Hello en FIDO2 via `webauthn.h`, niet via de webview

- **API:** `WebAuthNAuthenticatorMakeCredential`, `WebAuthNAuthenticatorGetAssertion`, `WebAuthNGetApiVersionNumber` en
  `WebAuthNIsUserVerifyingPlatformAuthenticatorAvailable` (<https://learn.microsoft.com/en-us/windows/win32/api/webauthn/>).
  In de `windows`-crate 0.62.2 onder `windows::Win32::Networking::WindowsWebServices`
  (<https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Networking/WindowsWebServices/fn.WebAuthNAuthenticatorGetAssertion.html>).
  De Cargo-featurenaam is waarschijnlijk `Win32_Networking_WindowsWebServices` (MIDDEL, afgeleid van het modulepad); de
  bouwtaak stelt hem vast. Een nieuwe Cargo-feature van `windows` vraagt een besluit (`docs/ROUTE-1.0.md` §5.7).
- **Waarom niet `navigator.credentials` in de webview:** er is een open bug "WebAuthn / Passkey (Windows Hello) not working
  in WebView2 while working in Edge and Chrome" (#5663, geopend 04-08-2026, zonder reactie:
  <https://github.com/MicrosoftEdge/WebView2Feedback/issues/5663>). Of een RP-ID werkt op de oorsprong `tauri.localhost`, is
  `ONBEKEND`. Een implementatie in de webview kan dus stil falen (onderzoek O-3).
- **Waar de code komt:** de aanroep in de desktopcrate (`apps/desktop/src-tauri`), die het venster (HWND) heeft. De
  controle van de handtekening in `crates/boekhoud-app`, naast TOTP.
- **Controle (verplicht, met negatieve tests).** Een `S_OK` van de API is **geen** bewijs. De app ontgrendelt alleen als
  al deze regels kloppen:
  1. een **verse challenge** per ontgrendeling: minstens 16 bytes uit een CSPRNG, opgeslagen, eenmalig verbruikt in dezelfde
     transactie als de ontgrendeling, en kort geldig;
  2. een **vaste RP-ID-string** in de code; de app controleert dat `rpIdHash` in de `authenticatorData` gelijk is aan
     SHA-256 van die string;
  3. de **UV-vlag** (user verified) staat aan;
  4. de `credentialId` hoort bij een geregistreerde, niet-verwijderde methode van dit databasebestand;
  5. de **handtekening** klopt over `authenticatorData ‖ SHA-256(clientDataJSON)`, tegen de publieke sleutel van die
     methode;
  6. `clientDataJSON` is **precies de bytes** die de app zelf als client data aan de API meegaf (bij `webauthn.h` bouwt de
     aanroeper de client data zelf), met daarin de challenge van punt 1.
  Een assertie met UV=0, een andere RP-ID, een hergebruikte of verlopen challenge, een onbekende credential of gewijzigde
  client data wordt geweigerd en telt als mislukte poging (§A5).
- **Verificatie:** met `webauthn-rs` als de licentie dat toelaat, anders met de bestaande `p256` plus een CBOR-parser (open
  punt 5). Library-First (`CLAUDE.md` Chapter 9) geeft de voorkeur aan `webauthn-rs`.
- **Privacytoestemming:** Windows 11 24H2 vraagt de gebruiker toestemming voordat een app passkeys mag gebruiken
  (<https://learn.microsoft.com/en-us/windows/security/identity-protection/passkeys/>). De UI legt dat uit.
- **Grens, eerlijk gemeld:** zonder §A2 blijft dit een poort in de applogica. De databasesleutel staat nog steeds in
  Referentiebeheer.

#### A2. Cryptografische binding van de databasesleutel (optioneel)

- Met `hmac-secret`/PRF levert de FIDO2-sleutel een geheim dat alleen met gebruikersverificatie te krijgen is. De
  wikkelsleutel is HKDF(PRF-uitvoer). De databasesleutel staat dan alleen versleuteld (AES-256-GCM) in Referentiebeheer
  of in een bestand.
- Of **Windows Hello zelf** PRF-uitvoer levert, volgt alleen uit een secundaire bron (vanaf Windows 11 25H2,
  `WEBAUTHN_API_VERSION_8`; <https://www.corbado.com/blog/passkeys-prf-webauthn>; in de review niet opnieuw gecontroleerd).
  Dat blijft `ONBEKEND` tot een test op echte hardware. FIDO2-sleutels met `hmac-secret` zijn de zekere route (W1).
- **Verplicht bij binding:** minstens twee methoden die de sleutel kunnen uitpakken, plus een **herstelsleutel**. Wie alle
  factoren én de herstelsleutel verliest, verliest de administratie. Wie die herstelsleutel bewaart, is open punt 2.
- **Sleutelbeheer (verplicht vóór V265):**
  - (a) **Eén databasesleutel (DEK)**: willekeurig, 256 bits, **per methode apart ingepakt** (AES-256-GCM; wikkelsleutel via
    HKDF met per credential een eigen zout en `info = "boekhouder-dek-v1"`). Een methode toevoegen of verwijderen verandert
    de DEK niet.
  - (b) **Herstelcodes van §A4 gelden onder binding niet voor ontgrendelen.** Zij pakken niets uit. Uitzetten en opnieuw
    registreren met een herstelcode (P95-01) geldt onder binding dus ook niet; daarvoor is de herstelsleutel.
  - (c) **Herstelsleutel van minstens 128 bits**, één keer getoond om af te drukken, met een eigen ingepakte DEK. Een
    ingepakte DEK staat in Referentiebeheer en is offline aan te vallen; 80 bits geeft daarvoor te weinig marge.
  - (d) **Bij het aanzetten** `PRAGMA rekey` naar een nieuwe DEK, want de huidige databasesleutel stond onbeschermd in
    Referentiebeheer. De oude vermelding wordt gewist; achtergebleven databasebestanden (F178) worden opnieuw versleuteld of
    na bevestiging van de gebruiker verwijderd.
  - (e) **Back-ups:** die zijn met het back-upwachtwoord (Argon2id) te openen. Het back-upwachtwoord is dus een tweede weg
    naar de gegevens en wordt in de UI en in `docs/BEKENDE-BEPERKINGEN.md` zo genoemd, tenzij back-ups met de DEK worden
    ingepakt (open punt 2).
  - (f) **`hmac-secret`/PRF met gebruikersverificatie (UV, pincode van de sleutel) verplicht**, niet alleen aanraking.
    Anders volstaan een laptop en een achtergelaten sleutel.
  - (g) **Terugzetten op een andere pc**, waar de Windows Hello-credentials niet bestaan, vraagt de herstelsleutel of een
    FIDO2-sleutel.
- De binding verandert het sleutelbeheer van de opslaglaag en maakt de markering op installatieniveau uit F178 overbodig
  voor wie hem aanzet. Voor wie hem niet aanzet, blijft F178 open (open punt 2).

#### A3. Nummer-matching via de gekoppelde telefoon (LAN, zonder pushdienst)

De telefoon is de client en de desktop de server (ADR-0016). De telefoon haalt het verzoek dus zelf op; een pushdienst is
niet nodig.

1. **Beperkt ontgrendeleindpunt.** Het luistert alleen als er een methode `telefoon` is geregistreerd **én** de gebruiker
   op het vergrendelscherm van de desktop op "Ontgrendelen met telefoon" heeft geklikt, en hoogstens tot het verzoek
   verloopt. Het is een **aparte router met precies één route**, geen vlag in de bestaande handlers; alle andere routes
   blijven dicht tot de desktop ontgrendeld is. Eén verzoek tegelijk; een fout getal maakt het verzoek ongeldig, en er komt
   pas een nieuw verzoek na een nieuwe klik op de desktop. Elk fout getal telt mee in de ene pogingsteller (§A5).
   Verzoeken zonder geldige handtekening van een gekoppeld, niet-ingetrokken apparaat tellen niet mee voor de gebruiker
   (geen blokkade van buitenaf), maar wel voor een limiet per IP-adres (N7), en worden samengevat gelogd. De nonce is 128
   bits uit een CSPRNG en wordt in dezelfde transactie verbruikt als de ontgrendeling. Dit wijkt bewust af van het huidige
   gedrag ("start niet bij vergrendeling") en is de aanvulling op ADR-0016.
2. **Het getal.** Het desktopscherm toont een getal van **3 cijfers** uit een CSPRNG (voorstel, binnen "2-3 cijfers" uit
   het onderzoek; 1 op 1000 per verzoek), met de praktijknaam. Het getal gaat **niet** over het netwerk.
3. **Ophalen.** De gebruiker tikt in de app op "Computer ontgrendelen". De app haalt via de vastgezette TLS-verbinding met
   een gewoon ondertekend verzoek het openstaande verzoek op: nonce, praktijknaam en verlooptijd. Een verzoek is 2 minuten
   geldig (voorstel, niet gemeten; uit onderzoek §5 A3). Achtergrondpolling is niet nodig.
4. **Intypen en ondertekenen.** De gebruiker **typt** het getal (N6, M1). De app ondertekent
   `H("ontgrendel" ‖ nonce ‖ getal ‖ apparaat-id ‖ tijd)` met een **aparte** Keystore-sleutel die per gebruik authenticatie
   eist: `setUserAuthenticationParameters(0, AUTH_BIOMETRIC_STRONG | AUTH_DEVICE_CREDENTIAL)` via een
   `BiometricPrompt.CryptoObject(Signature)` (<https://developer.android.com/identity/sign-in/biometric-auth>). Die methode
   bestaat pas vanaf API 30; de app heeft `minSdk = 26` (MIDDEL:
   <https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder>). Een aparte tak voor
   API 26–29 of een minimum van API 30 voor deze functie is open punt 4.
   - `AUTH_DEVICE_CREDENTIAL` staat ook de **pincode van de telefoon** toe. Of dat mag, of alleen `AUTH_BIOMETRIC_STRONG`,
     is open punt 4. De UI zegt "biometrie of pincode van de telefoon" zolang de pincode is toegestaan.
   - Bij registratie levert de telefoon een **sleutelattestatie** (Android Key Attestation). De desktop weigert een sleutel
     zonder hardwarebinding of zonder authenticatie per gebruik. Hoe de attestatie wordt gecontroleerd (bron, rootcertificaten)
     is `ONBEKEND` en wordt in V268 vastgesteld; zonder die controle wordt de methode niet aangeboden.
5. **Controle op de desktop.** Handtekening tegen de geregistreerde publieke sleutel (`p256`, bestaat al), het getal, de nonce
   en het tijdvenster. Een onjuist getal maakt het verzoek ongeldig en telt als mislukte poging. Alles komt in het auditlog.
6. **Optioneel, sterker:** in plaats van een handtekening een ECDH-sleutelafspraak (`CryptoObject` met `KeyAgreement`), waarvan
   de uitkomst een ingepakte DEK uitpakt. Dan valt deze methode onder §A2 en gelden daar de eisen voor een tweede methode,
   een herstelsleutel en het sleutelbeheer.
7. **Grenzen:** werkt alleen op hetzelfde netwerk. Een gewijzigd LAN-adres is een bestaand vraagstuk van ADR-0016
   (`ONBEKEND` hoe dat nu gaat). Zonder netwerk valt de gebruiker terug op Windows Hello, TOTP of een herstelcode.
8. **Intrekken en terugzetten.** Intrekken van een telefoon trekt de koppelsleutel **én** de ontgrendelsleutel in, in één
   transactie, met een auditregel. Na het terugzetten van een back-up vervallen alle `telefoon`-methoden, net als de
   koppelingen (ADR-0016 §8).

Of A3 wordt gebouwd, is open punt 3.

#### A4. Herstel

- **Herstelcodes van 16 tekens** uit het bestaande alfabet van 32 tekens (5 bits per teken, dus **80 bits**), in vier groepen
  van vier (`XXXX-XXXX-XXXX-XXXX`). Het onderzoek noemt 13 tekens (65 bits) of 16 tekens (80 bits); 16 tekens geeft marge
  boven de 64 bits en blijft in groepen van vier leesbaar.
- **Nieuwe code na gebruik (N11, NIST §4.2 SHALL).** Na het ontgrendelen met een herstelcode maakt de app meteen **één nieuwe
  code** van 16 tekens, bewaart alleen de hash, in dezelfde transactie als het verbruik van de oude code, en toont de nieuwe
  code één keer. Na uitzetten (alle codes gewist), nieuwe codes maken en een nieuwe telefoon registreren (beide een volledige
  nieuwe set) is geen losse vervanging nodig: daar geeft de app al nieuwe codes uit, of zijn er geen meer.
- **Overgangspad:** bestaande codes van 8 tekens blijven geldig tot de gebruiker nieuwe codes maakt. De hash wordt op dezelfde
  manier berekend (genormaliseerde code, SHA-256), dus er is geen migratie van hashes nodig. Na het gebruik van een korte
  code adviseert de app bovendien een volledige nieuwe set te maken, omdat de overige oude codes ook kort zijn. De
  beveiligingspagina legt uit dat oudere codes korter zijn.
- **Al gebouwd (P95-01):** een herstelcode geldt ook voor uitzetten, nieuwe codes maken en een nieuwe methode registreren,
  elk eenmalig en met een auditregel.
- **Bewuste afwijking van NIST §4.2 AAL2:** op de desktop is één herstelcode genoeg voor uitzetten. Er is geen tweede route
  zonder server; de Windows-aanmelding is de andere factor. Onder binding (§A2 punt b) geldt dit niet.
- **Open (F174):** wie álle methoden én alle herstelcodes kwijt is, kan de praktijk op die computer niet meer openen. De
  oplossing vraagt een besluit van de operator en hangt samen met de herstelsleutel van §A2 (open punt 2).

#### A5. Datamodel desktop

- Een **nieuwe migratie** voegt een tabel `tweefactor_methode` toe voor de soorten `windows_hello`, `fido2` en `telefoon`:
  credential-id of apparaat-id, publieke gegevens (publieke sleutel, AAGUID waar dat er is), een label van de gebruiker,
  aangemaakt en laatst gebruikt. Alleen SQLite, net als 024: de grendel hoort bij dit databasebestand.
- **Migratie 024 blijft de enige bron voor `totp`** (één rij in `tweefactor`) en wordt **niet** gewijzigd
  (`docs/ONTWIKKELING.md` §7). Er is geen omzetting en geen dubbele bron (`CLAUDE.md` §3.2). De interface `TweedeFactor`
  leest beide tabellen.
- **Herregistreren van TOTP zet de grendel niet uit zolang er een andere methode is.** Nu zet `tweefactor_herregistreer` de
  grendel uit tot bevestiging; met meer methoden blijft de grendel aan en geldt de nieuwe TOTP pas na bevestiging.
- Herstelcodes blijven één set per databasebestand (`tweefactor_herstel`).
- **Eén pogingsteller per databasebestand voor alle methoden samen** (TOTP, herstelcode, Windows Hello, FIDO2, telefoon), in
  één `BEGIN IMMEDIATE`-transactie (zoals `Opslag::probeer_tweefactor`). Na **100 opeenvolgende mislukkingen** (N10) wordt de
  methode waarmee geraden wordt uitgeschakeld; daarna geldt alleen nog een andere methode of een herstelcode. Zijn er geen
  andere methoden en geen herstelcodes meer, dan geldt F174 (open punt 2). Replay blijft per methode. De bestaande grendel
  haalt N10 nu niet (alleen blokkades tot 900 s, zonder einde); V261 lost dat op.
- De geheimen gaan niet mee in de volledige export (`NIET_EXPORTEREN`). Het TOTP-geheim blijft alleen in de versleutelde
  database.

**Niet doen (A):**
- **Geen code per e-mail of SMS.** De desktop heeft geen server en geen account. Het zou een cloudafhankelijkheid invoeren
  (in strijd met `CLAUDE.md` §0.8) en is geen geldige factor (N4, N5).
- **Geen SSO of Firebase** voor de lokale app: in strijd met local-first, gegevens naar de VS, en geen offline werking.
- **Niet de lijstvariant van nummer-matching** (N6, onderzoek O-2): raden is dan 1 op n.
- **Geen WebAuthn in de webview** (`navigator.credentials`) als basis (bug #5663, onderzoek O-3).
- **Geen `UserConsentVerifier` als cryptografische bescherming.** Die API geeft alleen een uitkomst (`Verified` en
  dergelijke) en geen controleerbaar bewijs
  (<https://learn.microsoft.com/en-us/uwp/api/windows.security.credentials.ui.userconsentverifier>). Dit ADR gebruikt hem niet;
  `webauthn.h` levert wel een handtekening die de app zelf controleert volgens §A1. Een bouw die bij `S_OK` ontgrendelt, is
  gelijk aan deze verworpen variant.
- **Niet beweren dat een poort tegen malware beschermt** zolang de databasesleutel onversleuteld in Referentiebeheer staat.

### B. Centrale backend

#### B1. Methoden per rol

| Laag | Medewerkers (hoofdadministrator, administrator, fiscaal reviewer, advertentiemanager, auditor) | Adverteerders (T15, later) |
|---|---|---|
| **Primair** | **WebAuthn verplicht**, met **twee geregistreerde authenticators** per persoon. Hoofdadministrator, administrators en fiscaal reviewer: alleen **apparaatgebonden** sleutels (FIDO2-hardwaresleutel of Windows Hello); een syncbare passkey wordt geweigerd op de BE-vlag (backup eligible) in de authenticatordata (W1; MIDDEL voor de precieze vlagnaam). Overige rollen: syncbare passkeys toegestaan (AAL2, N9). | **Passkey** (syncbaar mag) aangeboden en aanbevolen, ook vanaf de telefoon via cross-device (<https://learn.microsoft.com/en-us/windows/security/identity-protection/passkeys/>) |
| **Terugval** | Hoofdadministrator, administrators en fiscaal reviewer: **geen TOTP**, ook niet bij het aanmelden. Zonder werkende WebAuthn-sleutel volgt herstel (§B5). Advertentiemanager en auditor: TOTP (Fortify) mag als derde methode, naast de twee WebAuthn-authenticators; de verifier biedt bij het aanmelden altijd eerst WebAuthn aan, en elke aanmelding met TOTP levert een melding op. TOTP telt niet mee voor de twee authenticators en geldt nooit voor de extra stap per gevoelige handeling (§B3). | **TOTP** toegestaan als alternatief (N2 eist alleen dat een phishingbestendige methode wordt *aangeboden*) |
| **Herstel** | §B5 | §B5 |
| **Meldingen** | E-mail bij elke registratie of verwijdering van een factor, elk herstel, elke rolwijziging en elke aanmelding met TOTP | idem |

Reden voor "geen TOTP" bij de hoge rollen: de sterkte van een account is die van de zwakste methode die de verifier
accepteert (gemeenschappelijk punt 6). Een realtime-proxy (dreigingsmodel B) toont anders gewoon het TOTP-scherm, en de
gestolen sessie van een administrator geeft toegang tot alles zonder † in ADR-0019 §1.

Of de hoge rollen twee FIDO2-hardwaresleutels krijgen of apparaatgebonden Windows Hello genoeg is, is open punt 6. Of
adverteerders een passkey verplicht krijgen, is open punt 9.

#### B2. Pakket

- **`laravel/passkeys`** (v0.2.1, 18-05-2026, MIT, eerste partij) via **Fortify** (`Features::passkeys()`; aankondiging
  <https://laravel-news.com/laravel-introduces-first-party-passkey-authentication-support>). Het zit al in de lock omdat Fortify
  het meetrekt, dus er komt geen extra pakket bij. Het is 0.x: levenscyclusstatus `NEEDS_MONITORING` (`CLAUDE.md` Chapter 7).
  De Packagist-gegevens zijn in de review niet opnieuw gecontroleerd.
- **Terugval:** `web-auth/webauthn-lib` (5.3.9, MIT), dat al onder `laravel/passkeys` zit.
- **Niet:** `laragear/webauthn`, dat als *abandoned* is gemarkeerd en naar `laravel/passkeys` verwijst
  (<https://packagist.org/packages/laragear/webauthn.json>).
- **`ONBEKEND`:** of `laravel/passkeys` werkt als **tweede factor naast een wachtwoord** en voor een **bevestiging die aan één
  handeling is gebonden**. Is dat niet zo, dan bouwen we de challenge per handeling op `web-auth/webauthn-lib`
  (`PublicKeyCredentialRequestOptions` met een eigen challenge), achter dezelfde `TweedeFactor`-interface. De eerste bouwtaak
  stelt dit vast met een test. De "confirm"-route van Fortify (*password confirmation*, een tijdsvenster per sessie) is in
  geen geval de bevestiging van §B3.
- **Zonder JavaScript-build:** de paar regels voor `navigator.credentials.create/get` staan als statisch bestand onder
  `public/`, met CSP `script-src 'self'`. Het npm-pakket `@laravel/passkeys` is niet nodig. ADR-0017 §8 blijft gelden.

#### B3. Extra stap per gevoelige handeling (beantwoordt ADR-0019 open punt 2, voorgesteld)

- Elke handeling met † in ADR-0019 §1 vraagt een eigen **WebAuthn-assertie over een openstaande handeling**.
- De server maakt een **openstaande handeling**: nonce van 128 bits uit een CSPRNG, account-id, handeling, de parameters in
  **canonieke JSON** (gesorteerde sleutels, UTF-8, zonder witruimte) en het moment van aanmaken (servertijd). **Challenge** =
  SHA-256 over de domeintekst `"boekhouder-bevestiging-v1"` en deze vijf velden, elk voorafgegaan door zijn lengte in 4 bytes
  big-endian. Een andere domeintekst (zoals `"boekhouder-aanstelling-v1"`, §B4) geeft een andere challenge, zodat een
  assertie voor het ene doel nooit voor het andere geldt.
- `allowCredentials` bevat alleen de WebAuthn-sleutels **van dat account** die voor de rol gelden (§B1); `userVerification`
  is `required` en de server controleert dat de UV-vlag 1 is, net als RP-ID, origin, challenge en handtekening.
- Na de assertie voert de server de handeling uit **met de opgeslagen parameters**, niet met die uit het
  bevestigingsverzoek, en verbruikt hij de nonce **in dezelfde databasetransactie** als de handeling en de auditregel.
- Het bevestigingsscherm toont de handeling vanuit de opgeslagen rij. De authenticator laat de inhoud van de challenge niet
  zien; de gebruiker ziet alleen wat het paneel toont (geen "what you see is what you sign"). Dat is een restrisico bij een
  overgenomen webapp.
- **Geen bevestiging als sessievlag of tijdsvenster** ("bevestigd om …, N minuten geldig"); ook niet de "confirm"-route van
  Fortify of `laravel/passkeys`. Een assertie is eenmalig, kort geldig, en geldt niet voor een volgende of een andere
  handeling.
- De geldigheidsduur van een openstaande handeling wordt een benoemde constante; dit ADR noemt geen waarde (geen bron). De
  waarde wordt bij de bouw voorgelegd.
- Een mislukte stap levert een auditregel op (ADR-0019 §3 en §4).
- **Noodstop aanzetten:** het onderzoek adviseert **geen** extra stap, omdat de noodstop de toestand veiliger maakt (zoals in
  ADR-0017). ADR-0019 §1 zet er nu wel † bij. **Tot het besluit geldt ADR-0019 §1 (met extra stap).** Dit gaat voor de
  adviesregel van `docs/NACHTPLAN.md` §2 punt 1; dat punt sluit voorlopige besluiten over de tweede factor en de rollen in
  de backend ook al uit. Open punt 8.
- Dit vervangt de voorlopige "verse TOTP-code per handeling" uit `docs/WERKVOORRAAD.md` §0 punt 5. Omdat die in één middleware
  zit, is de vervanging één plek; de binding hierboven is wel nieuw werk.

#### B4. Koppeling met het anker en de aanstelling (ADR-0019 §2)

- Het anker legt een hash vast van **elke** geregistreerde publieke sleutel van het hoofdaccount. Het hoofdaccount heeft geen
  TOTP (§B1).
- **De privésleutel van het anker komt nooit op de server** (ADR-0019 §2, `docs/WERKVOORRAAD.md` §0 punt 5: een
  CLI-hulpmiddel maakt hem offline, de server kent alleen de publieke sleutel). Waar ADR-0019 zegt dat "de CLI het anker
  opnieuw ondertekent", betekent dat hier: de CLI op de server maakt een **onondertekend voorstel**, de operator ondertekent
  het offline.
- **Registratie voor het hoofdaccount:** de tweede factor van het hoofdaccount wijzigt alleen via de CLI (ADR-0019 §2). Een
  WebAuthn-registratie vraagt echter een browser. Daarom:
  1. Het CLI-commando op de server toont een **eenmalige code van 128 bits** en een adres. Alleen een browser die die code
     invoert, mag binnen een kort venster **één** sleutel registreren voor het hoofdaccount. Een sessie van het hoofdaccount
     alleen is niet genoeg.
  2. Na de registratie toont de CLI de credential-id, de AAGUID en de SHA-256 van de publieke sleutel, en schrijft een
     **onondertekend ankervoorstel**.
  3. De operator vergelijkt die vingerafdruk met wat de browser toonde, ondertekent het voorstel **offline** met het
     hulpmiddel van ADR-0019 open punt 3, en zet de handtekening terug via de CLI.
  4. Zonder geldige handtekening geldt de sleutel niet.
- **Aanstelling van een administrator** = de bevestiging van §B3 voor de handeling `administrator_aanstellen`, met als
  parameters account-id, rol en een **volgnummer**, en de domeintekst `"boekhouder-aanstelling-v1"`. Dat is één aanraking
  van de hoofdadministrator: dezelfde assertie is de †-bevestiging en het bewijs van de aanstelling. Bewaard worden
  `authenticatorData`, `clientDataJSON`, de handtekening en de credential-id.
- **Ontslag** (en een rolwijziging) is net zo'n ondertekende handeling met een **hoger volgnummer**. Bij elke autorisatie
  geldt alleen de aanstelling of het ontslag met het hoogste volgnummer voor dat account, en dat volgnummer moet ook in het
  anker staan (bij elke aanstelling en elk ontslag offline mee ondertekend, zoals hierboven). Een lager of ontbrekend
  volgnummer geeft geen rechten en een alarm. Zo kan een aanvaller met alleen databasetoegang een eerdere, geldige
  aanstelling niet terugzetten.
- **Sleutelrotatie:** een publieke sleutel van de hoofdadministrator die uit het anker verdwijnt, blijft daar staan als
  "historisch, alleen voor bestaande aanstellingen" tot alle aanstellingen met een huidige sleutel opnieuw zijn gezet. Een
  historische sleutel kan geen nieuwe aanstelling zetten.

#### B5. Herstel

- **Hoofdadministrator:** alleen via de CLI, het anker en **offline herstelcodes van minstens 64 bits** (ADR-0019 §2; N11).
  Geen herstel per e-mail. Een nieuwe sleutel volgt de registratie van §B4.
- **Andere medewerkers:** reset volgens de rechten van ADR-0019 §1: een administrator alleen door de hoofdadministrator; de
  fiscaal reviewer, de advertentiemanager en de auditor door de hoofdadministrator of een administrator (†). Daarbij:
  1. de resetter bevestigt de identiteit **buiten het paneel**, via een kanaal dat in het account vastligt (niet het kanaal
     van het verzoek), en legt in de auditregel vast hoe;
  2. de reset gaat pas na **24 uur** in (voorstel, niet gemeten; open punt 11) en kan tot dan via het bekende adres worden
     geannuleerd;
  3. daarna registreert de eigenaar een nieuwe factor met het wachtwoord **plus** een eenmalige registratiecode die de
     resetter via een **tweede route** geeft (NIST §4.2, AAL2: twee herstelcodes via verschillende routes);
  4. het resettende account ziet geen geheim;
  5. melding aan de eigenaar (oud en nieuw adres), de hoofdadministrator en het alarmkanaal (ADR-0019 §4).
- **Adverteerders:** opgeslagen herstelcodes **plus** een herstelcode per e-mail (hoogstens 24 uur geldig) samen (N11,
  AAL2-herstel), of een reset door een administrator volgens dezelfde regels als hierboven. Of ook de advertentiemanager
  adverteerders mag resetten, is open punt 9: ADR-0019 §1 geeft de advertentiemanager geen resetrecht.
- **Herstelcodes van Fortify** zijn versleuteld opgeslagen, niet gehasht (`docs/WERKVOORRAAD.md` T10-herstel; onderzoek O-4).
  NIST N11 eist gehashte opslag. Advies: eigen gehashte opslag achter `TweedeFactor`, met een nieuwe code na elk gebruik.
  Open punt 7.

#### B6. Datamodel backend

- Een tabel met tweede factoren per account (naam bij de bouw): soort (`webauthn`, `totp`), credential-id, publieke sleutel,
  AAGUID, de vlaggen BE en BS, de tekenteller, een label, aangemaakt en laatst gebruikt. Een TOTP-geheim staat versleuteld,
  nooit in een log of in het auditlog (ADR-0017 §5). Welke soort voor welke rol en handeling geldt, staat in code (§B1), niet
  in deze tabel.
- Een tabel met openstaande bevestigingen (§B3): nonce, account-id, handeling, parameters (canonieke JSON), domeintekst,
  aangemaakt, verbruikt. Eenmalig verbruik in dezelfde transactie als de handeling.
- Aanstellingen en ontslagen (§B4): account-id, rol, volgnummer, de bewaarde assertie en de credential-id.
- Herstelcodes gehasht (zie open punt 7).
- MySQL-migraties volgen `docs/ONTWIKKELING.md` §7 (idempotent, geen gewijzigde bestaande migratie).

**Niet doen (B):**
- **Geen e-mailcode als tweede factor** (N4). Wie de mailbox overneemt, neemt dan ook het paneel over.
- **Geen SMS** (N5, C1; SIM-swap).
- **Geen TOTP voor de hoge rollen**, ook niet als terugval bij het aanmelden (§B1).
- **Geen bevestiging als sessievlag of tijdsvenster** (§B3).
- **De privésleutel van het anker niet op de server**, ook niet "om de CLI te laten ondertekenen" (§B4).
- **Geen Firebase-SSO en geen Google- of Microsoft-SSO voor medewerkers.** (a) Gegevens alleen in de VS. (b) Het Data Privacy
  Framework ligt bij het HvJ EU. (c) Firebase-MFA vraagt Identity Platform. (d) Het anker van ADR-0019 kan dan de
  wachtwoordhash en de factor niet meer vastleggen. (e) Een handvol medewerkers levert geen gemakswinst die dit
  rechtvaardigt. (f) Het aanvalsoppervlak wordt elk Google-account van een medewerker. Bevestiging: open punt 10.
- **Geen nummer-matching voor de backend.** Niet phishingbestendig (C1), het vraagt een nieuw koppelkanaal tussen telefoon en
  backend-account plus push (Google als derde) of polling, en passkeys lossen het probleem beter op. Hoogstens later als gemak
  voor adverteerders.
- **Niet de laatste methode laten verwijderen** zonder dat er een andere is geregistreerd.

## Gevolgen

**Positief.**
- De backend biedt een phishingbestendige methode aan, zoals NIST AAL2 eist (N2). Voor de hoge rollen is de sleutel
  apparaatgebonden en is er geen zwakkere methode die de verifier accepteert.
- De extra stap per handeling bindt de bevestiging aan precies die handeling met die parameters. Een gestolen sessie of een
  assertie voor een andere handeling volstaat niet.
- Een aanstelling of ontslag is niet uit de database na te maken of terug te zetten (volgnummer in het offline ondertekende
  anker).
- Op de desktop krijgt de gebruiker een methode die hij al kent (Windows Hello), zonder telefoon of netwerk, en zonder nieuwe
  crate.
- Telefoon of sleutel kwijt betekent geen gegevensverlies, zolang er een tweede methode of een herstelcode is.
- Herstelcodes voldoen aan NIST §4.2: 80 bits, gehasht, eenmalig, en na gebruik vervangen.
- Geen derde partij in de aanmelding: geen push, geen SSO, geen SMS.

**Negatief, bewust geaccepteerd.**
- Zonder de binding van §A2 blijft elke desktopgrendel een poort. Malware in de Windows-sessie omzeilt hem (F175, O-5).
- De binding van §A2 maakt verlies van alle factoren én de herstelsleutel onherstelbaar. Het back-upwachtwoord blijft een
  tweede weg naar de gegevens, tenzij open punt 2 anders beslist.
- Nummer-matching over het LAN opent een (beperkte) route op de koppelserver terwijl de desktop vergrendeld is. Dat is een
  groter aanvalsoppervlak dan nu en vraagt een eigen review (V267).
- Hardwaresleutels kosten geld: €35–70 per stuk, twee per persoon met een hoge rol (open punt 6).
- `laravel/passkeys` is 0.x. Of het een handeling-gebonden bevestiging ondersteunt, is `ONBEKEND`; mogelijk komt er eigen code
  op `web-auth/webauthn-lib`.
- Het herstel van het hoofdaccount, de registratie van zijn sleutels en elke aanstelling of elk ontslag vragen SSH-toegang en
  een offline handtekening van de operator.
- Een reset van een medewerker duurt minstens de wachttijd (open punt 11).
- Na acceptatie moet de rij "Centrale backend" in `CLAUDE.md` §0.4 ("verplichte TOTP") worden aangepast. Dat is een
  policy-wijziging via een PR van de operator (`CLAUDE.md` Chapter 11), niet iets wat dit ADR zelf doet.

## Alternatieven

- **Alleen TOTP houden, op beide plekken.** Verworpen: TOTP is niet phishingbestendig (N3), en de backend moet een
  phishingbestendige methode aanbieden (N2).
- **TOTP als terugval bij het aanmelden, ook voor de hoge rollen.** Verworpen: downgrade naar de zwakste methode (review
  R20-02).
- **Nummer-matching met een lijst om uit te kiezen** (de vorm die de operator beschreef). Verworpen: NIST noemt dat onvoldoende
  (N6).
- **Code per e-mail als tweede factor.** Verworpen: NIST verbiedt e-mail voor out-of-band-authenticatie (N4). Alleen als
  meldkanaal en als één van twee herstelroutes.
- **SMS.** Verworpen: beperkte authenticator (N5), SIM-swap (C1).
- **SSO via Firebase Auth.** Verworpen voor medewerkers (zie "Niet doen (B)") en voor de desktop (local-first). Directe OIDC
  via `laravel/socialite` hoogstens later als gemak voor adverteerders, met een eigen tweede factor erbij (open punt 9).
- **WebAuthn in de webview van de desktop.** Verworpen: bug #5663 en een onbekende RP-ID op `tauri.localhost`.
- **`UserConsentVerifier` als snelle Windows Hello-poort.** Verworpen: geen controleerbaar bewijs, en `webauthn.h` levert dat
  wel zonder nieuwe crate.
- **Bevestiging als sessievlag (Fortify *password confirmation*).** Verworpen: één aanraking zou dan voor volgende handelingen
  gelden, wat ADR-0019 §3 verbiedt.
- **`tauri-plugin-webauthn`.** Niet gekozen: een communityproject met weinig gebruik (onderzoek §8).
- **`laragear/webauthn` of `spatie/laravel-passkeys`.** Niet gekozen: het eerste is *abandoned*; het tweede is een actief
  alternatief, maar `laravel/passkeys` zit al in de lock via Fortify.
- **Nummer-matching voor de backend.** Verworpen voor nu: duurder en zwakker dan passkeys.

## Open punten (besluit operator nodig)

De tien vragen uit §7 van het onderzoek, gebundeld per onderwerp, plus één uit de review. De nummering volgt het onderzoek,
behalve dat de licentievraag (daar 6) hier 5 is en de hardwaresleutels (daar 5) hier 6, zodat de desktopvragen bij elkaar
staan.

**Desktop**
1. **Standaardmethode en basislaag.** Wordt Windows Hello de aanbevolen methode bij "grendel aan", met TOTP als alternatief?
   Of blijft TOTP primair? En wat wordt de standaardduur van de automatische vergrendeling na inactiviteit?
2. **Cryptografische binding.** Komt de optie "databasesleutel alleen te openen met een FIDO2-sleutel of de telefoon" (§A2,
   §A3 punt 6)? Wie bewaart dan de herstelsleutel? Worden back-ups dan met de DEK ingepakt, of blijft het back-upwachtwoord
   een gemelde tweede weg (§A2 punt e)? Hangt samen met F174 (alles kwijt) en F178 (markering op installatieniveau).
3. **Nummer-matching op de desktop (§A3).** Bouwen? Dat vraagt het beperkte ontgrendeleindpunt terwijl de app vergrendeld is,
   als aanvulling op ADR-0016. Voorstel: 3 cijfers.
4. **Android-minimum en pincode.** Blijft `minSdk = 26`, met een aparte codetak voor authenticatie per gebruik op API 26–29?
   Of geldt voor deze functie minimaal Android 11 (API 30)? En mag de pincode van de telefoon (`AUTH_DEVICE_CREDENTIAL`), of
   alleen sterke biometrie?
5. **Licentie.** Is MPL-2.0 (`webauthn-rs`, `webauthn-authenticator-rs`) aanvaardbaar naast een project dat `UNLICENSED` is?
   Zo nee, dan `windows` plus `p256` plus een CBOR-crate (een nieuwe dependency, ook een beslissing).

**Backend**
6. **Hardwaresleutels.** Krijgen de hoofdadministrator, de administrators en de fiscaal reviewer elk **twee**
   FIDO2-sleutels (ca. €35–70 per stuk)? Of zijn apparaatgebonden Windows Hello-passkeys genoeg?
7. **Herstelcodes van Fortify.** Versleuteld (de standaard van Fortify) accepteren als bewuste afwijking, of eigen gehashte
   opslag (NIST N11)?
8. **Noodstop.** Mag de noodstop aanzetten zonder extra stap (advies), of ook met een WebAuthn-bevestiging (ADR-0019 §1 en
   open punt 2)? Tot het besluit: met extra stap.
9. **Adverteerders.** Passkey aanbevolen en TOTP toegestaan, of passkey verplicht? Mag SSO (Google of Microsoft) later als
   gemak voor hen, mits met een eigen tweede factor? Mag de advertentiemanager adverteerders resetten (ADR-0019 §1 geeft
   die rol geen resetrecht)?
10. **Firebase en SSO definitief afwijzen voor medewerkers.** Bevestiging gevraagd; dan blijft het onder "Alternatieven".
11. **Wachttijd bij een reset door een ander (§B5).** Voorstel 24 uur (niet gemeten). Langer, korter, of per rol verschillend?

## Sceptische review

Uitgevoerd op 18-10-2026 door een aparte agent die alleen las (`CLAUDE.md` §0.9 punt 7), over het concept van dit ADR en
`docs/ROUTE-1.0.md` §5.7. Rapport: [`docs/reviews/2026-10-18-ADR-0020.md`](../reviews/2026-10-18-ADR-0020.md).

| Ernst | Aantal | Id's |
|---|---|---|
| CRITICAL | 0 | — |
| HIGH | 9 | R20-01, R20-02, R20-04, R20-06, R20-07, R20-08, R20-09, R20-10, R20-11 |
| MEDIUM | 7 | R20-03, R20-05, R20-12, R20-13, R20-14, R20-15, R20-16 |
| LOW | 2 | R20-17, R20-18 |
| INFORMATIONAL | 1 | R20-19 |

**Verwerkt** (18-10-2026), alle negentien:
- R20-01: in `docs/NACHTPLAN.md` (commit d44d0ce: vannacht alleen V260 en TOTP); de statusregel bovenaan en
  `docs/ROUTE-1.0.md` §5.7 sluiten daarop aan.
- R20-02: §B1 (geen TOTP voor de hoge rollen), gemeenschappelijk punt 6. R20-03: §A5 (één pogingsteller, 100 mislukkingen).
  R20-04: §A3 punt 1 en 2. R20-05: §A3 punt 4 en 8, open punt 4. R20-06: §A1 "Controle". R20-07: §B3. R20-08: §B4
  (onondertekend voorstel, offline handtekening). R20-09: §B4 (volgnummer, ontslag, rotatie, één aanraking). R20-10: §B5,
  open punten 9 en 11. R20-11: §A2 "Sleutelbeheer". R20-12: N2, N10, N11, §A4. R20-13: V260 in `docs/ROUTE-1.0.md` §5.7.
  R20-14: §A5, gemeenschappelijk punt 1. R20-15: §B3, open punt 8. R20-16: tabel bij de dreigingsmodellen. R20-17:
  "Achterhaalt" en de rij van ADR-0017 in `docs/adr/README.md`. R20-18: gemeenschappelijk punt 3. R20-19: bronnen gemarkeerd
  als niet opnieuw gecontroleerd; geen tekstwijziging nodig.

De verwerking zelf is niet opnieuw door een aparte agent gelezen. Dit ADR blijft *Voorgesteld* tot de operator de open
punten 1–11 heeft beantwoord. Tot dan is alleen V260 bouwbaar.

## Gerelateerd

- [ADR-0016](ADR-0016-android-metgezel-app.md): Android-metgezel-app en koppelprotocol (aangevuld door §A3)
- [ADR-0017](ADR-0017-laravel-backend.md): centrale backend (§4, onderdeel 2FA, achterhaald na acceptatie)
- [ADR-0019](ADR-0019-hoofdadministrator-en-rollen-backend.md): rollen, anker en extra 2FA-stap (open punt 2 beantwoord als
  voorstel, open punt 3 deels; "verplichte TOTP voor elk account" achterhaald na acceptatie)
- [Onderzoek tweede factor](../reviews/2026-10-18-onderzoek-tweede-factor.md): bronnen, optietabel en bevindingen O-1 t/m O-5
- [Review TOTP-grendel](../reviews/2026-10-18-PR95-totp-grendel.md): P95-01 t/m P95-10
- [Review van dit ADR](../reviews/2026-10-18-ADR-0020.md): R20-01 t/m R20-19
- [`docs/ROUTE-1.0.md`](../ROUTE-1.0.md) §5.7: bouwtaken V260 en verder
- [`docs/NACHTPLAN.md`](../NACHTPLAN.md) §1 prioriteit 3: wat vannacht mag
- [`docs/WERKVOORRAAD.md`](../WERKVOORRAAD.md) §0 punt 5: verwisselbare methode per account
- `VOORTGANG.md` F102, F174, F175, F178
