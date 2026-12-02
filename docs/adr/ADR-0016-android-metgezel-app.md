# ADR-0016 — Android-metgezel-app met native OCR en apparaatkoppeling

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 18-10-2026
**Betrokken:** operator, kernteam

## Context

De operator vroeg op 17-10-2026 om een **Android-metgezel-app** die bonnen, facturen, afschriften
en bonnetjes kan scannen, de resultaten naar de juiste administratie stuurt en daarnaast als
TOTP-authenticator werkt. De app moet in dezelfde visuele taal als de desktop- en webclient staan
en waar mogelijk met Google Stitch zijn ontworpen.

Tot deze datum gold in `CLAUDE.md` §0.8: *"Niet Android"*. Die regel kwam uit de oorspronkelijke
scope (Windows + web) en uit de wens om geen derde volledige client te onderhouden. De operator
heeft de scope uitgebreid. Zonder een nieuw besluit zou de app in strijd zijn met de standaard.

De technische uitgangspunten staan vast:

- De boekhoudkern is Rust (ADR-0001); de desktop is Tauri 2 (ADR-0004); de UI is React (ADR-0005).
- De administratie is database-per-praktijk (ADR-0006); de app mag nooit zelf boekhouden.
- De lokale database is versleuteld (SQLCipher) en de app boekt nooit stilzwijgend (I5, I6).
- Een scan is een document, geen boeking. De gebruiker keurt op de computer goed.
- De app moet ook zonder cloud werken: de computer is de eerste en enige bestemming.

## Besluit

### 1. Een metgezel, geen derde volledige client

De Android-app is een **metgezel** van de desktop- en webclient. Zij heeft vier taken:

1. **Koppelen** aan een administratie op een computer (of later een cloudinstantie).
2. **Scannen** met de camera en tekst herkennen.
3. **Kerncijfers** van de gekozen administratie tonen.
4. **TOTP-codes** genereren als authenticator.

Zij heeft **geen** boekhoudkern, geen grootboek, geen database met boekingen en geen
schrijfrecht op boekingen. De app kan niets boeken, niets wijzigen en geen documenten van de
computer lezen. De volledige boekhouding blijft in de desktop- of cloudclient.

### 2. Techniek: Tauri 2 met een dunne Kotlin-brug en ML Kit

| Laag | Keuze | Waarom |
|---|---|---|
| Shell | **Tauri 2** (Android) | Dezelfde Rust-kern, dezelfde webtechnologie en hetzelfde ontwerpsysteem als de desktop; geen tweede UI-stack |
| UI | **React 19 + Vite 7 + TypeScript**, mobiele tokens uit `design/DESIGN.md` | Hergebruik van de ontwerptaal en de Nederlandse teksten; geen Stitch-HTML in productie |
| Native brug | **Kotlin-plugin** in `apps/mobiel/src-tauri/gen/android` | Alleen voor camera, ML Kit en Keystore; bevat geen boekhoudlogica |
| Documenten | **ML Kit Document Scanner** | Native scan-UI met bijsnijden, belichting en één pagina per document; geen eigen camera-app |
| Tekst | **ML Kit Text Recognition v2 (Latin)** | Levert Nederlandse tekst op het toestel; geen cloud-OCR |
| QR | **Google Code Scanner** | QR lezen zonder eigen camerapremissie of camera-UI |
| Sleutels | **Android Keystore**, ECDSA P-256, StrongBox als beschikbaar | De privésleutel verlaat het toestel nooit |
| Geheimen | **AES-256-GCM** met een Keystore-sleutel | TOTP-sleutels staan versleuteld op schijf |
| Ontgrendelen | **BiometricPrompt** (optioneel) | Extra grendel op het codesscherm; geen vervanging van de apparaatsleutel |

De documentenscanner en tekstherkenning draaien via Google Play-services. De app verstuurt de
afbeelding niet naar Google; de enige netwerkbestemming is de gekoppelde computer. Op toestellen
zonder Play-services meldt de app dat de scanner niet beschikbaar is; er is geen stille terugval
naar een andere (minder betrouwbare) OCR.

### 3. Koppelen: QR-code, eenmalig token en een apparaatsleutel

De koppeling is bewust **geen wachtwoord** en **geen langlevend toegangstoken**:

1. De computer opent een koppelvenster en toont een QR-code met:
   - het LAN-adres en de vaste poort (47821),
   - een **eenmalig token** (256 bits, 2 minuten geldig),
   - de **SHA-256 van het TLS-certificaat**,
   - de naam van de praktijk en de computer.
2. De telefoon maakt een **ECDSA P-256-sleutelpaar** in de Android Keystore en stuurt het token,
   de publieke sleutel en een handtekening waaruit blijkt dat zij de privésleutel bezit.
3. De computer verbruikt het token, slaat de publieke sleutel op en geeft toegang tot de
   administraties van die praktijk. Het token kan maar één keer worden gebruikt.
4. Elk volgend verzoek is ondertekend over methode, pad, apparaat-id, tijdstip, nonce en
   SHA-256 van de body. De computer weigert een verzoek buiten ±90 seconden, met een hergebruikte
   nonce, met een onbekend of ingetrokken apparaat, of boven 120 verzoeken per minuut.
5. Het TLS-certificaat is **zelfondertekend en vastgezet** op de vingerafdruk uit de QR-code. Zo
   is er geen publieke CA nodig op een thuisnetwerk en kan een aanvaller het verkeer niet omleiden
   zonder de vingerafdruk te kennen. Het certificaat en de sleutel worden één keer gemaakt en
   daarna hergebruikt, zodat een bestaande koppeling een herstart van de computer overleeft.

De computer kan een telefoon **intrekken**. Daarna weigert elk verzoek van dat apparaat. De
intrekking is zichtbaar in de lijst en laat het auditspoor intact.

### 4. De juiste administratie: expliciete bestemming, nooit gokken

De telefoon krijgt een lijst met de administraties waarvoor de koppeling is toegestaan. De
gebruiker kiest een **actieve administratie**. Bij elke scan toont de app de bestemming voluit en
vraagt zij om een expliciete bevestiging voordat de scan wordt verstuurd. De computer controleert
de administratie opnieuw tegen de opgeslagen toegang; een verzoek voor een andere administratie
wordt geweigerd, ook als de handtekening klopt.

Een scan komt in de **inbox** van die administratie, niet in het grootboek. De computer leest de
bon met zijn eigen OCR, de boekhoudkern controleert de bedragen en de gebruiker boekt. Dezelfde
bytes worden niet twee keer bewaard: de computer herkent een eerdere scan aan de SHA-256.

### 5. Twee-factorauthenticatie

De app is **één van de 2FA-methoden**, naast een TOTP-app van een derde en (later) push. Zij
implementeert RFC 6238 (SHA-1/SHA-256/SHA-512, 6–8 cijfers, 30 seconden) en leest
`otpauth://`-adressen. De sleutels staan versleuteld op de telefoon en worden nooit verstuurd of
met de computer gesynchroniseerd. De app kan ook codes van andere diensten beheren.

De desktopclient heeft nog **geen aanmeldscherm met 2FA** (VOORTGANG F74). Zolang dat ontbreekt,
kan de app wel als authenticator voor andere diensten werken, maar is er nog geen
Boekhouder-aanmelding waarop zij als tweede factor kan worden ingezet. Dat is een open punt, geen
verborgen werking.

### 6. Wat niet is gebouwd

- **Geen iOS**; alleen Android (API 26+).
- **Geen meerpagina-documenten als één document**: de scanner staat één pagina per scan toe. Elke
  pagina komt apart in de inbox. PDF-bornen en meerbladige afschriften zijn een open punt.
- **Geen cloud-koppeling**: de eerste versie koppelt aan een computer op hetzelfde netwerk. Het
  protocol ondersteunt een cloudadres en gewone CA-validatie (`tlsSha256` leeg), maar er is nog
  geen cloud-API om aan te koppelen.
- **Geen push-goedkeuring** en geen cryptografische binding van de TOTP-sleutel aan biometrie.
  De biometrie is een schermgrendel; de sleutel blijft in de Keystore.
- **Geen boekhoudkundige functies** op de telefoon.

### 7. Gevolgen voor de standaard

- `CLAUDE.md` §0.8 komt te vervallen voor zover zij Android uitsluit. De nieuwe regel luidt: *geen
  volledige Android-boekhoudclient; wel de metgezel-app uit dit ADR*.
- `crates/boekhoud-koppeling` is een nieuwe crate; `apps/mobiel` is een nieuwe app.
- De desktop start de koppelserver automatisch en gebruikt vaste poort 47821. Windows Firewall
  moet inkomend verkeer op particuliere netwerken toestaan.
- De mobiele app heeft een eigen releasecyclus en eigen tests; de desktop- en webpoorten blijven
  ongewijzigd.

### 8. Aanvulling na de onafhankelijke reviews (18-10-2026)

De eerste implementatie is door dertien specialisten en hun sceptische tegenlezers beoordeeld.
De volgende punten zijn vóór de push hersteld en zijn nu onderdeel van het besluit:

- Het eenmalige token wordt **atomair vóór** de handtekeningcontrole verbruikt; gelijktijdige
  verzoeken kunnen niet beide koppelen.
- De publieke sleutel is **uniek**. Opnieuw koppelen hergebruikt hetzelfde apparaat-id; intrekken
  raakt alle rijen met die sleutel. Zo ontstaat geen tweede actieve rij.
- Na het terugzetten van een back-up worden **alle apparaten ingetrokken**; de gebruiker moet
  opnieuw koppelen. Een oude back-up maakt een gestolen telefoon niet stilzwijgend actief.
- De biometrische grendel en `FLAG_SECURE` lopen via **gewone Rust-commando's**, niet via een
  plugin-ACL die de webinhoud niet heeft. De grendel staat in Rust en `codes` weigert zonder
  geslaagde bevestiging; uitzetten vraagt dezelfde bevestiging.
- De app accepteert alleen **JPEG en PNG**, controleert de magische bytes op de computer, gebruikt
  het echte MIME-type en houdt 10 MB aan, gelijk aan het inkooporigineel.
- De koppelroute heeft een aparte **16 KiB-bodylimiet** en een snelheidslimiet; de globale en
  per-apparaatlimieten staan vóór de dure controles.
- De app toont **eerst** praktijk, computer, adres en certificaatvingerafdruk en koppelt pas na
  bevestiging. Een QR zonder vingerafdruk wordt in deze versie geweigerd.
- De Rust-bibliotheek is met NDK 28 en expliciete linkerflags **16 KB-aligned** voor arm64-v8a en
  x86_64 (gecontroleerd met `llvm-readelf`).
- Koppelen, intrekken, ontvangen, openen en verwijderen schrijven een **auditregel** per
  administratie, met apparaat en client in de herkomst.
- De inbox heeft een **noodrem** van 500 scans en 1 GB per administratie.
- De inbox laat per scan **Bon of Factuur** kiezen; de telefoon heeft geen route meer om andermans
  scans op geopend/verwijderd te zetten.

**Nog open na de reviews:** een geboekt-status met link naar de inkoopfactuur, de praktijknaam in
de QR, de opslag van de TLS-sleutel, de vluchtige nonce-cache, een release-APK met R8-regels,
instrumentatietests, 2FA bij de Boekhouder-aanmelding, meerpagina/PDF en de cloudkoppeling. Deze
staan als F88-F95 in `VOORTGANG.md` §4.9.

## Beveiligingsanalyse

| Dreiging | Maatregel | Restrisico |
|---|---|---|
| Afluisteren op het netwerk | TLS met vastgezet certificaat; geen wachtwoorden of langlevende tokens | Een aanvaller die de QR-code fotografeert vóór gebruik kan binnen 2 minuten een eigen telefoon koppelen |
| Gestolen telefoon | Apparaatsleutel in Keystore; optionele biometrische grendel; `FLAG_SECURE` op het codesscherm; apparaat intrekbaar | Een ontgrendelde telefoon met de app open kan scans versturen tot de computer het apparaat intrekt |
| Kwaadaardige QR-code | Alleen codes met het prefix en een geldige structuur; het token moet door de computer zijn uitgegeven; het certificaat wordt vastgezet | De gebruiker kan een QR van een andere computer scannen; de app toont de praktijknaam en het adres |
| Herhaling van een verzoek | Nonce-cache, tijdvenster van ±90 s, eenmalig koppeltoken | Een nonce blijft max. 180 s in het geheugen |
| Verkeerde administratie | Expliciete bestemming per scan; server controleert de opgeslagen toegang | Een gebruiker die de verkeerde bestemming bevestigt, kan een bon in de verkeerde inbox zetten; de computer laat hem nog steeds zien |
| Diefstal van TOTP-sleutels | AES-256-GCM met Keystore-sleutel; geen backup (`allowBackup=false`) | De app-grendel is niet cryptografisch aan biometrie gebonden (open punt) |
| Kwaadaardige desktop | De telefoon accepteert alleen het certificaat met de vingerafdruk uit de QR-code | Na het koppelen is de computer vertrouwd; intrekken kan alleen op de computer |
| Ongewenste toegang vanaf het netwerk | Alleen ondertekende verzoeken op de beschermde routes; snelheidslimiet; geen CORS; geen niet-ondertekende gegevensroute | De koppelroute zelf is onbeveiligd maar vereist een geldig eenmalig token |

## Alternatieven

| Alternatief | Waarom verworpen |
|---|---|
| **Volledig native Kotlin/Compose** | Meer native, maar een tweede UI-stack en een tweede ontwerpsysteem; de operator vroeg Tauri en het bestaande ontwerp |
| **Flutter** | Zelfde bezwaar, plus een nieuwe UI-taal naast React |
| **PWA in de browser** | Geen betrouwbare native documentenscanner, geen Keystore en geen betrouwbare achtergrondkoppeling |
| **Cloud-OCR** | Financiële documenten naar een derde sturen is in strijd met local-first en AVG-dataminimalisatie |
| **Wachtwoord + langlevend token** | Minder veilig en meer werk voor de gebruiker; een apparaatsleutel is eenvoudiger én sterker |
| **Koppelen via een handmatige code** | De QR bevat het adres, het token én de certificaatvingerafdruk; een 8-tekenscode zou die drie dingen moeten overdragen en is foutgevoelig |

## Open punten

| # | Punt | Gevolg |
|---|---|---|
| 1 | Meerpagina-documenten en PDF | Statements en meerbladige facturen vragen een documentmodel met pagina's; nu één pagina per scan |
| 2 | Cloud-koppeling | Het protocol is voorbereid, maar er is nog geen cloud-API en geen certificaatbeheer |
| 3 | 2FA bij de Boekhouder-aanmelding | De desktop heeft nog geen aanmeldscherm; de authenticator werkt wel voor andere diensten |
| 4 | Biometrische binding van de TOTP-sleutel | Nu schermgrendel; een crypto-object met `setUserAuthenticationRequired` is een volgende stap |
| 5 | 16 KB-pagina's | Met NDK 28 is de Rust-bibliotheek 16 KB-aligned; de ML Kit-bibliotheek van Google wordt door Play-services bijgewerkt |
| 6 | Meerdere gebruikers per praktijk | De koppeling geeft toegang tot alle administraties van de lokale praktijk; fijnmaziger keuze bij het koppelen is een open punt |

## Gerelateerd

`ADR-0001` · `ADR-0004` · `ADR-0005` · `ADR-0006` · `ADR-0012` · `CLAUDE.md` §0.4, §0.8 ·
`FUNCTIONEEL-DESIGN.md` §5.18 · `TECHNIEK-ONTWERP.md` §2.6 · `docs/ONTWIKKELING.md` §3
