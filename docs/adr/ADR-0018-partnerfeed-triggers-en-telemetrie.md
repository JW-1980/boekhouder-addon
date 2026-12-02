# ADR-0018 — Partnerfeed, lokale triggers, telemetrie en de partnergids

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Voorgesteld (de operator beslist; nog niet geaccepteerd)
**Datum:** 18-10-2026
**Betrokken:** operator (besluit), bouwagent (uitwerking), fiscaal reviewer (inhoud),
advertentiemanager (campagnes)
**Voorwaarde:** dit ADR bouwt op [`ADR-0017`](ADR-0017-laravel-backend.md) (geaccepteerd
18-10-2026) en volgt [`ADR-0019`](ADR-0019-hoofdadministrator-en-rollen-backend.md) (*Voorgesteld*)
voor de rollen. Het wijzigt `CLAUDE.md` niet. Waar dit ADR een keuze voorstelt die de operator nog
moet bevestigen, staat dat erbij; er wordt niets als besloten gepresenteerd.

**Achterhaalt (na acceptatie):**
- **ADR-0017 §1**, de zin over telemetrie-events. Daar staat als laatste veld "een willekeurige
  installatie-id". Dit ADR vervangt dat veld door een **`event_id`** per event en een
  **`dagpseudoniem`** (§3), en voegt een **`click_id`** toe, alleen bij een klik en alleen met
  opt-in. Er komt verder geen veld bij. Tot de acceptatie geldt ADR-0017 §1 onverkort; ADR-0017
  zelf wordt niet gewijzigd (`CLAUDE.md` §0.7 D4).

**Vult aan:** ADR-0011 §2 en ADR-0017 §2.2 met formaat 2 van de fiscale feed (§1).

## Context

ADR-0017 legt de centrale backend in Laravel vast en noemt de partnerfeed, de triggers, de
telemetrie en de privaatheidsgrenzen, maar laat de uitwerking aan T10. `FUNCTIONEEL-DESIGN.md`
§5.17 legt de operatorbesluiten P1–P9 vast. T10 heeft de uitwerking gedaan in
[`docs/LARAVEL-BACKEND.md`](../LARAVEL-BACKEND.md). Daaruit komen zes ontwerpkeuzes die een eigen
ADR verdienen, omdat ze een publiek contract (het feedformaat), een privacybesluit of een
verdienmodel raken:

1. De partnerfeed is een **ondertekend statisch bestand**, net als de fiscale feed, met een
   **aparte sleutel** en een **eigen envelop**.
2. De app beoordeelt **lokaal** welke tip past; de server kent alleen de regels, niet de uitkomst.
   Daarvoor is een **gesloten triggercatalogus** nodig.
3. Telemetrie is **opt-in**, met per event een `event_id` en een **dagpseudoniem** in plaats van
   een vaste installatie-id, en zonder PII of bedrijfsgegevens; rapportage pas boven een
   **k-anonimiteitsdrempel**.
4. Het testen van tipontwerpen (bijvoorbeeld met geaggregeerde Thompson-sampling) is **later
   werk met een eigen ADR**; tot dan kiest de app een variant met gelijke gewichten.
5. Fraudebescherming is **privacyconform**; device fingerprinting wordt **niet** gebouwd zonder
   een nieuw besluit en een DPIA.
6. De **partnergids** heeft geen gebruikersaccounts; recensies zijn een apart, later besluit.

Het eerdere **spanningsveld** tussen de opdracht (“geen rol heeft rechten in zowel het fiscale als
het partnerdeel”) en de noodstop van de beheerder in ADR-0017 §4 is beantwoord door de operator
(besluit OP0, 18-10-2026) en uitgewerkt in ADR-0019 §1; zie §8.

## Besluit (voorstel)

### 1. Twee ondertekende feeds, twee sleutels, twee enveloppen

- De **fiscale feed** blijft de enige bron van fiscale wijzigingen. **Formaat 2**
  (`boekhoud-fiscale-feed/2`, uitgewerkt in `docs/LARAVEL-BACKEND.md` §11–§12), samengevat:
  - **cumulatief**, niet delta: elke publicatie bevat alle gepubliceerde wijzigingen en intrekkingen
    waarvan het bewaarvenster nog niet is verstreken, elk met een **stabiel `id`**; of een wijziging
    fiscaal nog geldt, bepaalt niet of zij in de feed staat. Een intrekking is een regel met hetzelfde
    `id` en `status: ingetrokken`, een vervanging gebruikt `vervangt`;
  - **bewaarvenster** met een vaste `retire_after = max(ingangsdatum, eerste publicatie) + 180 dagen`
    (**voorstel**), zodat ook een wijziging met een ingangsdatum ver in het verleden (besluit
    operator BV60) in de feed komt; bij een intrekking `retire_after = intrekmoment + 180 dagen`. Het
    schuift niet mee met latere publicaties;
  - een verplichte `ingangsdatum` en bron per wijziging; de payload bevat alleen goedgekeurde
    wijzigingen, geen ruwe signalen;
  - **`geldig_tot`** wordt bij het bevriezen gekozen en staat alleen in de payload; de
    ondertekenaar heeft geen eigen `geldig_tot`. De app noemt een feed `Verouderd` als
    `nu > geldig_tot`; de oude drempel `max_leeftijd` vervalt voor formaat 2, en
    `geldig_tot − aangemaakt_op` is begrensd door de maximale geldigheid (O5);
  - **getekende bytes:** `Ed25519(domeinlabel || 0x00 || sleutel_id || 0x00 || payload)`, met een eigen
    domeinlabel per feed. Zo valt ook de `sleutel_id` onder de handtekening en kan een payload van
    de ene feed niet in de envelop van de andere worden aangeboden;
  - **formaat 1 alleen in test- en fixturebuilds.** Formaat 1 wordt op de hosting ondertekend
    (ADR-0011 §3); de productierelease accepteert het niet en bevat geen sleutel voor formaat 1. De
    client heeft een aparte sleutellijst per formaat (`docs/LARAVEL-BACKEND.md` §12.4).
- De **partnerfeed** (`boekhoud-partner-feed/1`) is een apart, ondertekend statisch bestand met
  een **eigen envelopnaam** (`boekhoud-partner-feed-envelop/1`), een **eigen sleutel** en een
  **eigen sleutel-id**. De app accepteert een sleutel van de ene feed nooit voor de andere.
- De app haalt beide op bij het opstarten en daarna eens per 24 uur (P9). Zij controleert de
  handtekening, het volgnummer (geen terugrol) en `geldig_tot`. Een ongeldige of
  onbekende feed wordt geweigerd; de laatst geldige inhoud blijft zichtbaar.
- De partnerfeed bevat **geen** bedrijfsgegevens en is voor iedereen identiek. De app genereert
  zelf een willekeurige `click_id`; de feed bevat geen installatie-id.

**Waarom:** hetzelfde beproefde patroon als de fiscale feed (ADR-0011 §2/§4), maar met een lagere
impact en een aparte sleutel (ADR-0017 §3). Een statisch bestand blijft bereikbaar als Laravel in
onderhoud staat en vraagt geen API per gebruiker.

### 2. Een gesloten triggercatalogus, lokaal geëvalueerd

- De app bevat een **vaste catalogus** van triggers (T10 §15; 56 stuks). Elke trigger heeft een
  id, een Nederlandse naam, een exacte bron in de eigen administratie, een regel, een
  evaluatiefrequentie en een cooldown.
- De **drempels** (`min`, `max`) staan in de campagne in de feed, **niet** in de app-code. Een
  trigger levert een waarde en een eenheid; de campagne bepaalt de grens.
- Een **onbekende trigger-id** in de feed maakt de regel ongeldig; de campagne wordt niet getoond.
  De app valt nooit terug op “waar” of op een standaardwaarde.
- Triggers die de app niet kan evalueren (personeelsregister, kostencategorieën, KOR-grens,
  sector, oprichtingsdatum, energie, verzekeringen, pensioen, mobiliteit) staan als **“vereist
  nieuwe gegevens”** in de catalogus. Zij worden niet geschat en niet stilletjes uit een
  tekstveld afgeleid.
- De evaluatie gebruikt alleen lokale gegevens: grootboeksaldo, banksaldo uit geïmporteerde
  afschriften, omzet, kosten, facturen, offertes, activa, btw-vlaggen, medewerkersaantal en regio.
  **De waarde verlaat het apparaat niet** (P6); er is geen PSD2-koppeling. Dat is niet hetzelfde als
  “een vertoning verraadt niets”: een tip die alleen verschijnt als een regel waar is, verraadt dat
  die regel waar is. Daarom heeft elke trigger in een campagne een **minimumbandbreedte**, getoetst
  over alle groepen samen (`all`, `any` en `none` als één effectieve band, zodat een smalle band
  niet met `all` + `none` is te maken), en mogen hoogstens drie campagnes (voorstel) dezelfde
  trigger gebruiken (`docs/LARAVEL-BACKEND.md` §15.1, R4).

**Waarom:** dit is de enige manier om gerichte tips te geven zonder de local-first belofte te
breken. De catalogus maakt de regels testbaar en voorkomt dat een campagne-ontwerper een regel
verzint die de app niet kan onderbouwen.

### 3. Telemetrie: opt-in, minimaal, gepseudonimiseerd

- Telemetrie is **opt-in** (P1), niet vooraf aangevinkt; “Nee, liever niet” is even makkelijk als
  “Ja, help mee”; altijd intrekbaar. Zonder opt-in doet de app **geen enkel** verzoek aan het
  telemetrie-endpoint.
- De app stuurt uitsluitend: een **`event_id`** (128-bit, per event), een **`dagpseudoniem`**
  (HMAC van een lokaal geheim met de UTC-datum, dus niet over dagen te koppelen), campagne-id,
  variant-id, partner-id, plaatsing, soort event en tijdstip. Geen vaste installatie-id, geen
  feedvolgnummer, app-versie of platform, en geen omzet, saldo, medewerkers, regio, naam, e-mail of
  administratie-id. Een klik draagt daarnaast een willekeurige `click_id`, **alleen met opt-in**.
- De server bewaart **geen ruw IP-adres** en geen user-agent. Voor rate limiting gebruikt hij een
  **pseudoniem** (HMAC met een dagelijks roterend geheim) dat na 24 uur verdwijnt; dat is
  pseudonimisering, geen anonimisering. Het pseudoniem neemt een IPv4-adres volledig en van een
  IPv6-adres alleen het /64-net, net als de netwerk-hash hieronder en het IP-pseudoniem van het
  auditlog (`docs/LARAVEL-BACKEND.md` §9.1).
- **Telemetrie is niet geauthenticeerd** en kan worden vergiftigd of opgeblazen met valse
  pseudoniemen (Sybil). De k-drempel wordt daarom **alleen per dag** getoetst, op twee dingen:
  verschillende dagpseudoniemen én verschillende netwerk-hashes (met een dagzout) in die dagcel. De
  netwerk-hash wordt **niet per event** bewaard en verdwijnt met het dagzout. Over een week of maand
  wordt k nooit getoetst, want het dagpseudoniem wisselt dagelijks en één installatie zou dan tot
  dertig keer meetellen. Langere rapporten worden alleen opgebouwd uit **dagcellen die zelf boven k
  zaten**; ruwe events worden nooit over dagen opgeteld. Hetzelfde geldt voor elk ander hoger
  niveau (campagne, variant, partner, plaatsing): dat is **alleen de som van open fijne dagcellen**
  (dag × campagne × variant × partner × plaatsing), zonder eigen k-toets; een dichte cel draagt
  nergens aan bij. De partnerfeed bevat geen tellers.
- **Dag en dagzout.** De dag van een event is de UTC-datum van zijn `tijdstip`; de netwerk-hash
  gebruikt het dagzout van die dag, en een event voor een al afgesloten dag wordt geweigerd. Het
  dagzout staat **niet in de database** maar in een bestand buiten de webroot dat van elke back-up is
  uitgesloten; de netwerk-hashes van open dagen gaan niet mee in de databasedump
  (`docs/LARAVEL-BACKEND.md` §17.4 en §21.2). Een back-up bewaart ze dus niet langer dan de termijn
  hieronder.
- **Wat dit niet afdekt:** een volhardende aanvaller met veel netwerken (botnet, VPN-uitgangen, een
  groot IPv6-blok) kan per dag dagcellen openen en de cijfers vergiftigen, of door aftrekken van
  eigen events iets leren over een cel met één echte installatie. k is een drempel tegen
  toevallige herkenning, geen garantie tegen een actieve aanvaller (`docs/LARAVEL-BACKEND.md`
  §17.1, §17.4 en §27.3; R14).
- Rapportage pas boven de **k-anonimiteitsdrempel**; onder de drempel toont het paneel “te weinig
  gegevens”, geen aantal of percentage. Voorstel: **k = 20**; de operator beslist (Q5).
- Bewaartermijnen zijn een voorstel (O7): ruwe telemetrie 90 dagen, aggregaten 24 maanden,
  postbacks 24 maanden, auditlog publicaties 7 jaar, inloggen 12 maanden, IP-hash 24 uur,
  netwerk-hashes per dagcel en het dagzout tot de dagafsluiting (uiterlijk 48 uur na het einde van
  de dag) en nooit in een back-up. Niets wordt automatisch verwijderd tot de operator O7 heeft
  beslist; voor de netwerk-hashes en het dagzout is het verwijderen bij de dagafsluiting juist de
  voorwaarde om ze te mogen bewaren.

**Waarom:** P1 staat opt-in en dataminimalisatie toe, maar geen profilering. Een vast
installatie-id is niet nodig om te ontdubbelen (`event_id`) of te tellen (`dagpseudoniem`), en het
maakt een vertoning juist herleidbaar tot één bedrijf.

### 4. Tipontwerp testen: later, met een eigen ADR

- In T12 kiest de app een variant met **gelijke gewichten**. Er is **geen** bandit en de server
  publiceert **geen** posteriorparameters, sampling-gewichten of tellingen in de partnerfeed (R5).
- Varianten verschillen in tekst, grootte, positie, coupon en kleuren. De primaire maat blijft
  **conversie per unieke klik** (postback), met klikratio als tweede maat en wegklik-/
  rapportagegraad als bewaakmaat.
- Een later multivariaat ontwerp (T10 §26.1) krijgt een **eigen ADR**; daarin staan de stopregel,
  het maximum aantal varianten en de rapportage met credibiliteitsintervallen. De opt-in-steekproef
  is **richtinggevend**, niet representatief.
- Geen per-gebruikerprofiel, geen gepersonaliseerde prijs, geen targeting op individu.

**Waarom:** dit is statistisch verantwoord, werkt met de kleine aantallen van een local-first
product en blijft binnen P1/P4. Een klassieke A/B-test met vaste toewijzing zou een
installatie-id aan een variant koppelen; dat is precies de profilering die we niet willen.

### 5. Fraudebescherming zonder fingerprinting

- Server-side signalen: klikratio per campagne/uur, tijd tussen vertoning en klik, regelmaat van
  klikken, dubbele `click_id`/nonce, postback zonder klik, conversie vóór klik, herhaalde
  conversie-id, onmogelijke waarde, gehashte netwerkherhaling, bot- en prefetchdetectie.
- **Geen device fingerprinting** (canvas, WebGL, fonts, scherm, tijdzone, audio, TLS-vingerafdruk).
  Dat is persoonsgegevens onder de AVG, kan onder art. 11.7a Telecommunicatiewet en art. 5 lid 3
  ePrivacyrichtlijn 2002/58/EG vallen (**TE VALIDEREN**) en conflicteert met P1. Het is alleen denkbaar na een uitdrukkelijk operatorbesluit, een DPIA, een nieuwe ADR en een
  juridische toets. Tot dan bevat de code geen fingerprint-API.
- Ongeldige klikken worden vastgelegd met een reden, maar **niet gefactureerd**; de bezoeker wordt
  altijd doorgestuurd. Een geschil gaat naar een mens.
- Grenzen worden eerlijk benoemd: fout-positieven en fout-negatieven blijven bestaan; de
  effectiviteit wordt gemeten en gerapporteerd.

**Waarom:** het referentieproject (Nutricompare) laat zien dat dit kan zonder fingerprinting. De
maatregelen zijn proportioneel voor de schade (een onterechte klik) en raken geen boekhoudgegevens.

### 6. Partnergids zonder gebruikersaccounts

- De app heeft **geen account bij de backend** (ADR-0015 V2). Daarom is de gids bij livegang
  **redactioneel**: profielen, een rating op basis van objectieve aggregaten (boven de k-drempel)
  en eventueel partnerreacties. **Geen open gebruikersrecensies.**
- Een tweede vorm — een **eenmalige uitnodigingstoken** per klant, door de partner uitgegeven, met
  een gehashte token en zonder klantgegevens — is een **voorstel** voor later, na de juridische
  toets. Open recensies met e-mailverificatie vallen af zolang er geen accountmodel en
  moderatieteam is.
- Moderatie: vooraf, binnen twee werkdagen (voorstel), met duidelijke regels; negatieve recensies
  worden niet verwijderd omdat ze negatief zijn; onrechtmatige inhoud alleen met reden en
  auditregel; de partner krijgt één recht op weerwoord.
- Bescherming tegen nep-recensies: eenmalig token, geen beloning, deduplicatie, rate limits,
  handmatige review, transparantie over de herkomst. Geen device fingerprinting.
- De EU-Omnibusregels (Richtlijn (EU) 2019/2161, vastgesteld 27-11-2019, toepasselijk sinds
  28-05-2022; art. 7 lid 6 en bijlage I punten 23b/23c bij Richtlijn 2005/29/EG) vragen onder meer
  dat je zegt of en hoe je recensies controleert en dat je geen nep-recensies plaatst. Dat
  **negatieve recensies niet worden verwijderd omdat ze negatief zijn** is daarnaast
  **productbeleid** van dit product, geen letterlijk geciteerde wettelijke eis. De exacte
  Nederlandse implementatie is **TE VALIDEREN** door een jurist.
- De gids verschijnt in de app als read-only, ondertekende feed (`boekhoud-partnergids/1`) en op
  het web als publieke pagina. De app stuurt geen gegevens.

**Waarom:** dit is de enige vorm die zonder accounts, zonder PII en zonder grote moderatielast
juridisch houdbaar is. De keuze tussen A (redactioneel), B (uitnodiging) en C (open) is aan de
operator (Q3).

### 7. Selfservice-advertenties staan standaard uit

- Featureflag `selfservice_advertenties` staat **false**. Alle selfservice-routes geven 404, er is
  geen registratie, geen betaling en geen klikredirect. Aanzetten is een operatorbesluit met verse
  bevestiging en auditregel.
- Als het aan staat: adverteerders zijn `users` met de rol `adverteerder` en **verplichte TOTP**
  (besluit: 2FA voor elk account). Goedkeuring door de advertentiemanager.
- **Geen bewaard saldo** (besluit operator 18-10-2026): de adverteerder betaalt per campagne
  vooraf het totaalbudget via de betaalprovider; ongebruikt budget gaat via een terugbetaling van
  de provider terug. Het budget volgt uit een append-only grootboek (`DECIMAL(18,4)`), met
  dag- en totaalbudget en een prijs per klik;
  kosten zijn `min(prijs, dagbudget over, totaalbudget over)` in één transactie met
  rijvergrendeling; nooit een negatief budget.
- Klikken lopen via een ondertekende redirect (`/c/{token}`) omdat de klik het factuurmoment is.
  Ongeldige klikken worden niet gefactureerd.
- Elke creatie wordt door ons beoordeeld vóór publicatie; verboden claims en niet-https-links
  worden geweigerd; het label is altijd “Advertentie” of “Partneraanbod”.
- **Betaalproviders (besluit operator 18-10-2026):** Mollie en Stripe, plus de providers uit
  `docs/reviews/2026-10-18-betaalproviders.md`, elk via de officiële SDK en met **bring your own
  key**: de eigenaar voert de sleutels in het beheerpaneel in, versleuteld met `APP_KEY`; er staan
  geen sleutels in de code. Alleen de gehoste betaalpagina; wij slaan geen kaartgegevens op.
  **Alleen testmodus** tot de operator de livemodus goedkeurt en de facturatie met btw is gebouwd
  (T15, fiscaal onderzoek).

**Waarom:** dit is de commerciële optie, maar de juridische, fiscale en fraudeaspecten zijn nog
niet beslist. De code mag klaarstaan, de functie niet aan.

### 8. Noodstop en scheiding van domeinen (ADR-0019)

- De noodstop **aanzetten** mag door de `hoofdadministrator`, een `administrator` en de
  `advertentiemanager`, **zonder extra 2FA-stap** (besluit operator NOOD2FA, 18-10-2026), wel met
  `bevestigd: true`, een auditregel en een melding aan alle administrators, de hoofdadministrator en
  de advertentiemanager. Nogmaals aanzetten terwijl de noodstop al aan staat, is idempotent: geen
  nieuwe feed, geen nieuwe melding, en de herhaling wordt samengevat in plaats van per stuk gelogd
  (ook niet in de gereserveerde ruimte van een vol log; `docs/LARAVEL-BACKEND.md` §14.3). **Opheffen** (herstart)
  mag alleen door de `hoofdadministrator` of een `administrator`, met een eigen extra 2FA-stap (†)
  en `bevestigd: true`; de advertentiemanager kan een noodstop dus niet terugdraaien (R1). De
  campagnes keren na het opheffen terug in hun oude stand en gaan niet vanzelf aan (besluit OP5).
  **Q22 is beantwoord:** ADR-0019 §1 (rij "Noodstop aanzetten", nu zonder †) en §3 zijn hierop
  bijgewerkt. Het aanzetten publiceert direct een nieuwe partnerfeed met `noodstop: true` en geen
  campagnes. **Noodstop gaat voor alles** (ADR-0019 §1): zolang de noodstop aan staat, is geen
  campagne aan te zetten (403 met auditregel, ook voor de hoofdadministrator) en heeft elke
  publicatie, ook de automatische verversing en handmatig opnieuw publiceren, `noodstop: true` en
  geen actieve campagnes. De app bewaart de vlag apart, zodat een offline app de noodstop blijft
  respecteren.
- **Domeinscheiding:** de `fiscaal_reviewer`, de `advertentiemanager` en de `auditor` hebben geen
  rechten in elkaars domein. De `hoofdadministrator` en de `administrator` hebben rechten in beide
  domeinen (ADR-0019 §1, besluit operator 18-10-2026). Q2 is daarmee **beantwoord**. De vorm van de
  extra 2FA-stap is open punt 2 van ADR-0019 en wordt hier niet ingevuld.

### 9. Geen fiscale privésleutel op de server

- De fiscaal reviewer ondertekent offline met een **Rust-CLI** (Ed25519). Het sleutelbestand wordt
  versleuteld met **AES-256-GCM via `ring::aead`** (een bestaande dependency), met een willekeurige
  nonce van 12 bytes en een sleutel die per bestand met Argon2id (`argon2` 0.6, ook al aanwezig) uit
  de wachtwoordzin en een nieuw zout van 16 bytes wordt afgeleid. Er komt geen nieuwe crate (besluit
  regisseur 18-10-2026, Q23; `docs/LARAVEL-BACKEND.md` §13.2). De Associated Data heeft een vaste
  byte-opbouw (label, versiebyte, `sleutel_id`, zout, nonce, KDF-parameters en publieke sleutel, elk
  met een vaste of meegegeven lengte), met een testvector (§13.2). De server kent alleen publieke
  sleutels en verifieert de upload.
- De server publiceert niets zonder een geldige handtekening over de bevroren bytes en een
  oplopend volgnummer. De app controleert daarna opnieuw.
- Formaat 2 voegt `geldig_tot` toe; de reviewer ondertekent ook zonder wijzigingen op tijd, anders
  melden de apps een verouderde feed.

**Waarom:** dit is de kern van ADR-0017 §2 en de reden dat een overgenomen hosting geen fiscale
feed kan vervalsen. Het ADR herhaalt het hier omdat het formaat en de tool een publiek contract
raken.

## Gevolgen

**Positief**

- Eén patroon voor beide feeds: ondertekend, statisch, cachebaar, offline leesbaar.
- De app kan tips geven zonder één bedrijfsgegeven te versturen.
- De triggercatalogus is testbaar en uitlegbaar; een campagne kan geen regel verzinnen die de app
  niet kan onderbouwen.
- Telemetrie is gepseudonimiseerd en heeft een eerlijk beschreven k-drempel per dag.
- De fiscale sleutel blijft offline; de server kan geen fiscale wijziging vervalsen.
- De gids en selfservice kunnen later worden aangezet zonder de kern te herbouwen.

**Negatief**

- Twee feeds, twee sleutels en twee keer een publicatie- en archiveringsproces.
- De reviewer moet periodiek ondertekenen, ook zonder wijzigingen.
- De app moet een vaste triggercatalogus onderhouden; een nieuwe trigger vraagt een app-release.
- Opt-in-telemetrie geeft een vertekende steekproef; een latere bandit is richtinggevend, geen bewijs.
- k per dag houdt toevallige herkenning tegen, maar geen aanvaller met veel netwerken.
- Zonder accounts blijft de gids beperkt tot redactionele inhoud; echte recensies vragen een nieuw
  besluit.
- Selfservice blijft voorlopig uit; de commerciële optie levert pas later omzet.

## Alternatieven

| Alternatief | Waarom niet (voorlopig) |
|---|---|
| **Eén feed voor fiscaal en partners** | De impact verschilt (fiscaal is bindend, een tip niet), de sleutels moeten gescheiden zijn en de app moet een fiscale sleutel nooit voor een tip accepteren. |
| **Een API in plaats van een statische feed** | De app moet offline werken, de server mag geen bedrijfsgegevens zien en een statisch bestand is eenvoudiger te cachen en te controleren. |
| **De server beoordeelt de campagne** | Dan gaan omzet, saldo, medewerkers of regio naar de server; dat is in strijd met ADR-0015 V2 en P6. |
| **Telemetrie opt-out** | De operator heeft op 17-10-2026 uitdrukkelijk voor opt-in gekozen (P1). |
| **Per-gebruiker A/B met vaste toewijzing** | Dat is profilering en vraagt een koppeling die we niet willen. |
| **Device fingerprinting** | Persoonsgegevens, AVG/Telecommunicatiewet, DPIA; in strijd met P1. Alleen na een nieuw besluit. |
| **Open recensies met e-mail** | PII, nepaccounts, moderatielast; geen accountmodel. |
| **Selfservice met achteraf factureren** | Kredietrisico en fraude; per campagne vooraf betalen (zonder bewaard saldo) is eenvoudiger en veiliger. |
| **Een eigen betaalprovider** | PCI-compliance en fraude; gebruik een bestaande provider (Q7). |

## Open punten

Deze punten zijn **niet** beantwoord. Elk punt blokkeert de taak die ervan afhangt.

| # | Vraag | Nodig voor |
|---|---|---|
| Q1 | Wie is de fiscaal reviewer en wie houdt de reservesleutel? (O3/O8) | T11 |
| Q2 | **Beantwoord (18-10-2026, ADR-0019 §1).** De domeinscheiding blijft voor de fiscaal reviewer, de advertentiemanager en de auditor; de hoofdadministrator en de administrator hebben rechten in beide domeinen. | — |
| Q3 | Partnergids: optie A (redactioneel + aggregaten), B (uitnodigingstoken) of C (open met e-mail)? | T14 |
| Q4 | Wie modereert, binnen welke termijn en met welke regels? | T14 |
| Q5 | k-anonimiteitsdrempel: 20, 50 of anders? | T12/T14 |
| Q6 | Bewaartermijnen (O7) | T11/T12/T14 |
| Q7 | **Beantwoord (18-10-2026).** Mollie en Stripe plus de providers uit `docs/reviews/2026-10-18-betaalproviders.md`; bring your own key, alleen testmodus. Wie chargebacks afhandelt, blijft een open punt voor de operator. | T15 |
| Q8 | **Beantwoord (18-10-2026).** Een adverteerder krijgt alleen op uitnodiging een account (geen open registratie), met verplichte TOTP en zonder enig recht in het fiscale deel. | T15 |
| Q9 | Juridische toets: P1/P4/P5/P6, reviewauthenticiteit (Omnibus), financiële promotie (Wft/AFM) | T12–T15 |
| Q10 | Maximale feedgeldigheid en ondertekeningsritme (O5) | T11 |
| Q11 | Sleutelrotatie: wie, wanneer, welke app-update? (O3) | T11 |
| Q12 | Selfservice-prijsmodel en minimumbudget | T15 |
| Q13 | Partnerovereenkomsten en merknamen (V4) | T12–T15 |
| Q14 | DPIA als device fingerprinting ooit wordt overwogen | T15 |
| Q15–Q21 | Open punten van ADR-0019 (2FA-stap, ankersleutel, logkopie, alarmkanaal, databasegebruikers, opvolging, opslaggrenzen); zie `docs/LARAVEL-BACKEND.md` §23 | T11 |
| Q22 | **Beantwoord (18-10-2026).** ADR-0019 §1 en §3 zijn bijgewerkt op de noodstop: aanzetten zonder extra 2FA-stap (besluit NOOD2FA), opheffen met †. | — |
| Q23 | **Beantwoord (besluit regisseur 18-10-2026): hergebruik bestaande dependency `ring`, geen nieuwe crate.** AES-256-GCM via `ring::aead`, nonce van 12 bytes, sleutel per bestand via Argon2id met een nieuw zout van 16 bytes; `chacha20poly1305` wordt niet toegevoegd. | — |

## Gerelateerd

ADR-0010 · ADR-0011 · ADR-0014 · ADR-0015 · ADR-0017 ·
[`docs/LARAVEL-BACKEND.md`](../LARAVEL-BACKEND.md) ·
[`FUNCTIONEEL-DESIGN.md`](../../FUNCTIONEEL-DESIGN.md) §5.17 ·
[`docs/WERKVOORRAAD.md`](../WERKVOORRAAD.md) T10–T15 ·
[`crates/boekhoud-bronwacht/src/feed.rs`](../../crates/boekhoud-bronwacht/src/feed.rs) ·
[`crates/boekhoud-core/src/wijziging.rs`](../../crates/boekhoud-core/src/wijziging.rs) ·
[`packages/contracts/src/campaigns.ts`](../../packages/contracts/src/campaigns.ts) ·
[`docs/RECHTEN-MATRIX.md`](../RECHTEN-MATRIX.md)
