# ADR-0019 — Hoofdadministrator, administrators en een onuitwisbaar auditlog in de centrale backend

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Voorgesteld. Geaccepteerd zodra de operator open punt 0 en de uitwerking (zie "Betrokken")
heeft bevestigd.
**Datum:** 18-10-2026
**Betrokken:** operator (besluit, 18-10-2026), Claude (uitwerking), sceptische review (zie onderaan).
Uitwerking door Claude, **niet letterlijk door de operator besloten**: de bootstrap (§2; sinds besluit
UITW via een webinstaller met eenmalig token), de keuze welke handelingen gevoelig zijn (†, §1), de vorm en inhoud van het anker (§2) en de eisen
aan het auditlog in §4. De operator bevestigt die uitwerking samen met open punt 0.
**Bijgewerkt (18-10-2026, regisseur; het ADR is nog *Voorgesteld*):** §1 en §3 volgen besluit
operator **NOOD2FA** (de noodstop aanzetten zonder extra 2FA-stap, opheffen met †); §1 volgt besluit
operator **OP1** (fiscaal goedkeuren als eigen recht `fiscaal.goedkeuren` per rol), met de regel dat
alleen de hoofdadministrator dat recht voor de rol `administrator` instelt; §4 is gelijkgetrokken
met `docs/LARAVEL-BACKEND.md` §9.2 (samenvatten per IP-pseudoniem en actie, gereserveerde ruimte
voor de noodstop). Bron: `docs/reviews/2026-10-18-besluiten-operator.md` en
`docs/reviews/2026-10-18-T10-herstel.md` (herreview, N1, N7, N8, Q22).
**Bijgewerkt na de derde review (18-10-2026, regisseur; B1–B7 en B10 in
`docs/reviews/2026-10-18-T10-herstel.md`):** §1 kent de regel "geen toekenning boven de eigen rol"
(besluit regisseur) en één rol per account; §2 beschrijft wanneer de installatie open is (geen
`install.done`, geen anker, geen hoofdadministrator) en het offline ondertekenen van het anker; §3 en
§4 volgen de meldkring en de idempotente noodstop; §4 definieert het IP-pseudoniem (IPv4 volledig,
IPv6 per /64); Gerelateerd is bijgewerkt (B6).
**Bijgewerkt na de vierde review (18-10-2026, regisseur; N1–N5 in
`docs/reviews/2026-10-18-T10-herstel.md`, sectie "Vierde review"):** §1 breidt de regel uit tot "geen
beheer boven de eigen rol" en legt vast dat een reset of e-mailwijziging de resetter geen geheim
geeft (eenmalige link naar het adres van vóór de handeling); een account wordt zonder rol
aangemaakt; §2 sluit de installer ook via `install.lock` in het bestandssysteem, onderscheidt
beperkte stand en blokkade bij een afwijking van het anker, en kent een CLI-pad bij verlies vóór de
eerste upload.
**Bijgewerkt na de vijfde review (18-10-2026, regisseur; R1–R5 in
`docs/reviews/2026-10-18-T10-herstel.md`, sectie "Vijfde controle"):** §1 zet na het intrekken van
`fiscaal.goedkeuren` bij de rol `administrator` de `fiscaal_reviewer`-accounts die een administrator
aanmaakte of die rol gaf in de wacht tot de hoofdadministrator ze per account bevestigt, en kent
`fiscaal_reviewer` pas toe na activatie door de eigenaar; §2 zet rehash bij inloggen uit voor het
hoofdaccount.

**Achterhaalt (na acceptatie):**
- **ADR-0017 §4:** de rollentabel (alle rijen; de vervanging staat in §1), de uitgangspunten "Scheiding
  fiscaal ↔ advertenties is hard" en "De beheerder kan geen fiscale feed maken die de apps accepteren"
  (vervangen door §1), de melding bij een rolwijziging (nu aan de administrators, de hoofdadministrator
  **en** de fiscaal reviewers) en de bullet "Verse bevestiging … De noodstop aanzetten vraagt geen extra
  stap" (vervangen door §3).
- **ADR-0017, Beveiliging:** de rij "Wachtwoord van een beheerder gestolen" (vervangen door §2 en §5 van dit
  ADR).
- **ADR-0017 O1** is hiermee beantwoord voor de hoofdadministrator en de administrator. **O8** valt samen
  met open punt 1.

**Blijft van kracht uit ADR-0017 §4:** `spatie/laravel-permission` met Gates en Policies, verplichte TOTP
voor elk account, rate limiting, sessies, CSRF, Nederlandse tekst, en "elke weigering een auditregel en een
test per route".

**Vult aan:** ADR-0017 §5 (auditlog) met §4 van dit besluit.

**Niet geraakt:** ADR-0017 §2. De fiscale feed wordt offline ondertekend en de privésleutel staat nooit op
de server. Dat geldt onverkort, **ook voor de hoofdadministrator**.

## Context

ADR-0017 §4 kende één rol *Beheerder* zonder rechten in het fiscale deel of het partnerdeel, en eiste dat
geen enkele rol rechten in beide domeinen heeft. Bij de review van het technisch ontwerp (T10,
`docs/LARAVEL-BACKEND.md`) besliste de operator op 18-10-2026:

1. Er is één **hoofdadministrator**: het eerste account, dat de installatie voltooit. Naast zijn rol in de
   database krijgt alleen dit account een **bestand op het bestandssysteem** dat wordt gecontroleerd bij
   elke poging om zijn rechten te wijzigen of het account te verwijderen. Wie het account wil ontmachtigen,
   heeft dan zowel databasetoegang als bestandssysteemtoegang nodig.
2. Alleen de hoofdadministrator kan **administrators aanstellen**.
3. Een **administrator** mag in principe alles, behalve audittrails en logs bewerken, verwijderen of op een
   andere manier kwaadaardige acties verhullen. Ook de acties van een aanvaller moeten gelogd worden en
   blijven.
4. De **noodstop en de herstart** van de partnerfeed kunnen door administrators worden gedaan. De
   **advertentiemanager** kan alleen de noodstop aanzetten, niet weer opheffen.
5. Elke gevoelige handeling vraagt een **extra 2FA-stap**; de vorm wordt nog bepaald.

Eerder op dezelfde dag stond het besluit als "alleen de hoofdadministrator heeft toegang tot alles", en de
review van T10 (`docs/reviews/2026-10-18-T10-architectuur.md` §A) werkte dat uit als "administrators zonder
domeinrechten". Dit ADR volgt punt 3, het latere antwoord van de operator. Of dat juist is, is **open punt
0**. Tot de bevestiging is §A.1 van die review op dit punt niet leidend en blijft dit ADR *Voorgesteld*.

ADR's zijn onwijzigbaar (`CLAUDE.md` §0.7 D4), dus dit besluit staat in een nieuw ADR.

## Besluit

### 1. Rollen

✓ = toegestaan, — = geweigerd (HTTP 403 met auditregel `geweigerd`), † = extra 2FA-stap (§3).

| Recht | Hoofdadministrator | Administrator | Fiscaal reviewer | Advertentiemanager | Auditor |
|---|---|---|---|---|---|
| Administrators aanstellen, ontslaan of hun rol wijzigen | ✓ † | — | — | — | — |
| Een administrator blokkeren, zijn 2FA, wachtwoord of e-mail resetten | ✓ † | — | — | — | — |
| Het hoofdaccount wijzigen, blokkeren of resetten | alleen via de CLI (§2) | — | — | — | — |
| Overige accounts (reviewer, advertentiemanager, auditor) aanmaken (zonder rol), blokkeren, deblokkeren, 2FA of wachtwoord resetten, rollen toewijzen (één rol per account; een administrator alleen binnen de rechten van zijn eigen rol en niet bij een account boven zijn eigen rol, zie onder) | ✓ † | ✓ † | — | — | — |
| Een account in de wacht bevestigen (wacht opheffen, per account; zie onder) | ✓ † | — | — | — | — |
| Eigen wachtwoord, e-mail of tweede factor wijzigen | alleen via de CLI (§2) | ✓ † | ✓ † | ✓ † | ✓ † |
| E-mailadres of meldinstellingen van een ander account wijzigen (actief na bevestiging via het oude adres; een administrator niet bij een account boven zijn eigen rol) | ✓ † (het hoofdaccount alleen via de CLI, §2) | ✓ † | — | — | — |
| Bronnen en instellingen van de fiscale verzameling beheren | ✓ † | ✓ † | — | — | — |
| Zelftest bekijken | ✓ | ✓ | ✓ | — | ✓ |
| Fiscaal deel: signalen bekijken, wijzigingen opstellen en bewerken | ✓ | ✓ | ✓ | — | lezen |
| Fiscaal deel: wijziging goedkeuren en set bevriezen (recht `fiscaal.goedkeuren`, standaard aan; besluit OP1) | ✓ † | ✓ † | ✓ † | — | — |
| Recht `fiscaal.goedkeuren` per rol aan- of uitzetten | ✓ † voor `hoofdadministrator`, `administrator` en `fiscaal_reviewer` | ✓ † **alleen voor `fiscaal_reviewer`**, en aanzetten alleen zolang de rol `administrator` het recht zelf heeft; niet voor de eigen rol `administrator` of voor `hoofdadministrator` | — | — | — |
| Fiscaal deel: payload downloaden, handtekening uploaden | ✓ † | ✓ † | ✓ † | — | — |
| Gepubliceerde fiscale feeds en hun historie bekijken | ✓ | ✓ | ✓ | — | ✓ |
| Publieke sleutels van de fiscale feed **bekijken** (wijzigen alleen via een release) | ✓ | ✓ | ✓ | — | ✓ |
| Partnerdeel: partners, campagnes, varianten, regels beheren | ✓ | ✓ | — | ✓ | lezen |
| Campagne aanzetten (niet tijdens een noodstop) | ✓ † | ✓ † | — | ✓ † | — |
| Noodstop aanzetten (zonder extra 2FA-stap, wel `bevestigd: true`, auditregel en melding; besluit NOOD2FA) | ✓ | ✓ | — | ✓ | — |
| Noodstop opheffen (herstart) | ✓ † | ✓ † | — | — | — |
| Partnerrapportage (boven de k-drempel) en meldingen van gebruikers bekijken | ✓ | ✓ | — | ✓ | ✓ |
| Auditlog lezen | ✓ | ✓ | eigen fiscale acties | eigen partneracties | ✓ |
| Auditlog of logs bewerken, verwijderen, uitzetten of de logconfiguratie wijzigen | — | — | — | — | — |

Accounts worden nooit verwijderd, alleen geblokkeerd (§4).

Het recht `fiscaal.goedkeuren` kan alleen worden gegeven aan rollen in het fiscale domein
(`hoofdadministrator`, `administrator`, `fiscaal_reviewer`).

**Geen toekenning boven de eigen rol** (besluit regisseur 18-10-2026, na de derde review, B1). Een
administrator kan nooit meer rechten toekennen dan zijn eigen rol op dat moment heeft. Dat wordt bij
elke toekenning getoetst tegen de actuele rechten van de rol `administrator`. Heeft die rol het recht
`fiscaal.goedkeuren` niet, dan mag een administrator de rol `fiscaal_reviewer` aan niemand toekennen
en `fiscaal.goedkeuren` voor geen enkele rol aanzetten; alleen de hoofdadministrator kan dat dan. Een
poging geeft 403 met een auditregel `geweigerd`. Zo kan een administrator een recht dat de
hoofdadministrator bij zijn rol heeft weggenomen, niet aan zichzelf teruggeven, ook niet via een
tweede account met de rol `fiscaal_reviewer`. Een recht of rol **wegnemen** valt niet onder deze regel.
De belofte is daarmee: wat de hoofdadministrator de rol `administrator` niet geeft, kan geen
administrator via de applicatie aan een account geven. Wat een administrator buiten de applicatie
doet (bijvoorbeeld met databasetoegang), valt onder §2 en §4.

**Geen beheer boven de eigen rol** (besluit regisseur 18-10-2026, na de vierde review, N1; uitbreiding
van de vorige regel). Zonder deze uitbreiding kon een administrator een bestaand account met de rol
`fiscaal_reviewer` overnemen (e-mail wijzigen, wachtwoord en tweede factor resetten, de nieuwe factor
zelf inrichten) en zo de vorige regel omzeilen. Heeft een account een recht dat de rol
`administrator` **op dat moment** mist, dan mag een administrator bij dat account geen e-mailadres of
meldinstellingen wijzigen, geen wachtwoord of tweede factor resetten, het niet deblokkeren en geen
activatielink sturen. Alleen de hoofdadministrator mag dat dan. Een poging geeft 403 met een
auditregel `geweigerd` en een melding aan de hoofdadministrator. Blokkeren mag wel, want dat geeft
niemand meer rechten. Sessies van een ander overnemen ("inloggen als") kan niemand; daarvoor bestaat
geen route.

**Een account wordt zonder rol aangemaakt** (N3). Een rol gaat alleen via de rolroute en de toets van
de vorige twee alinea's.

**In de wacht na intrekken** (besluit regisseur 18-10-2026, na de vijfde review, R1, optie a). De vorige
regels werken alleen vooruit: een account dat een administrator aanmaakte of de rol `fiscaal_reviewer`
gaf toen zijn rol het recht nog had, bleef na het intrekken in zijn handen. Zet de hoofdadministrator
`fiscaal.goedkeuren` uit voor de rol `administrator`, dan komt daarom elk account met de rol
`fiscaal_reviewer` dat door een administrator is aangemaakt, of waaraan een administrator die rol heeft
toegekend, automatisch **in de wacht**: het kan inloggen, maar heeft geen rechten tot de
hoofdadministrator het per account bevestigt (†, met een auditregel). Het paneel toont bij het
uitzetten de lijst van die accounts. Het recht weer aanzetten heft geen wacht op, en een eerder
opgeheven wacht telt bij een volgend intrekken niet mee. Wie aanmaakte en wie toekende, wordt
vastgelegd in eigen kolommen en een eigen tabel (`users.created_by`, `users.created_by_role`,
`role_grants`), niet afgeleid uit het auditlog; het auditlog blijft het bewijs en de zelftest vergelijkt
beide. Uitwerking: `docs/LARAVEL-BACKEND.md` §6.2 en §8.1–§8.3.

**`fiscaal_reviewer` pas na activatie** (R5). De rol `fiscaal_reviewer` wordt alleen toegekend aan een
account waarvan de eigenaar de activatielink heeft gebruikt en de tweede factor heeft bevestigd; anders
422 met een auditregel `geweigerd`. Bij een toekenning door de hoofdadministrator toont het paneel wie
het account aanmaakte en of het is geactiveerd.

Uitgangspunten:

- **Domeinscheiding** uit ADR-0017 blijft gelden voor de fiscaal reviewer, de advertentiemanager en de
  auditor. De hoofdadministrator en de administrator zijn de enige rollen met rechten in beide domeinen.
  "Rechten in een domein" betekent: schrijven, goedkeuren, publiceren of aanzetten. Lezen telt niet mee.
- **Niemand kan een fiscale feed maken die de apps accepteren zonder de offline privésleutel.** De apps
  vertrouwen alleen publieke sleutels die **bij het bouwen in de app zijn opgenomen**: een constante in de
  broncode, niet uit instellingen, database, bestand of omgevingsvariabele, met een `https`-adres. Dat is
  **nog niet gebouwd**: `FeedConfig::nieuw` in `crates/boekhoud-bronwacht/src/feed.rs` krijgt de sleutel nu
  van de aanroeper en accepteert ook `http://`. Het wordt een eis voor T9 en T11, met een test die faalt als
  de sleutel ergens anders vandaan komt.
- **De lijst waarmee de server een upload vooraf controleert, staat in de release (code), niet in de
  database.** Het paneel toont die lijst alleen. Wijzigen gaat via een nieuwe release en de
  rotatieprocedure (ADR-0017 O3). De server weigert een publicatie waarvan de sleutel niet in die lijst
  staat. Zo kan een administrator de geldige feed niet vervangen door een die alle apps weigeren.
- **Noodstop gaat voor alles.** Zolang de noodstop aan staat, publiceert de server een partnerfeed met de
  noodstop en zonder actieve campagnes. Campagnes, varianten en regels mogen worden bewerkt, maar niet
  aangezet; een poging geeft 403 met een auditregel. Alleen de herstart door een (hoofd)administrator (†)
  heft dit op.
- **Een rol wijzigt nooit door het account zelf**, ook niet via een recht van de eigen rol: een
  administrator stelt `fiscaal.goedkeuren` niet in voor de rol `administrator`. Elke rolwijziging en
  elke wijziging van `fiscaal.goedkeuren` wordt gemeld aan de administrators, de hoofdadministrator en
  de fiscaal reviewers, via het alarmkanaal (§4).
- **Eén rol per account** (afgedwongen). Een tweede rol toekennen aan een account dat al een rol heeft,
  geeft 422 met een auditregel `geweigerd`, ook als de hoofdadministrator het probeert. Zo kan geen
  account rollen uit beide domeinen combineren (bijvoorbeeld `fiscaal_reviewer` en
  `advertentiemanager`). Wie twee rollen nodig heeft, gebruikt twee accounts.
- **Na een reset door een ander richt de eigenaar zelf de nieuwe factor of het nieuwe wachtwoord in, en
  kent de resetter geen van beide** (N1). Een wachtwoord- of 2FA-reset maakt een eenmalige,
  kortlevende resetlink (24 uur, voorstel; alleen als hash bewaard) die naar het e-mailadres gaat dat
  **vóór** de handeling actief was. De resetter ziet de link, het wachtwoord en het geheim niet. Een
  nieuwe factor is alleen via die link in te richten, niet na alleen een aanmelding met wachtwoord. Een
  e-mailwijziging door een beheerder wordt pas actief na bevestiging via een eenmalige link naar het
  **oude** adres; tot dan gaan resetlinks naar het oude adres. Is het oude adres onbereikbaar, dan
  wijzigt alleen de hoofdadministrator het via de CLI. Een nieuw account krijgt op dezelfde manier een
  activatielink. De eigenaar en de hoofdadministrator krijgen een melding via het alarmkanaal.
  Uitwerking: `docs/LARAVEL-BACKEND.md` §7.1 (Herstel) en §8.2.

### 2. De hoofdadministrator, het bestandsanker en de aanstelling van administrators

- **Bootstrap via een webinstaller met een eenmalig installatietoken** (besluit operator **UITW**,
  18-10-2026). Bij de uitrol wordt op de server een installatietoken aangemaakt in een bestand buiten de
  webroot. De route `/installatie` werkt alleen met dat token, en alleen zolang er **geen auditregel
  `install.done`, geen anker en geen hoofdadministrator** bestaat. Er wordt niet getoetst op "geen
  auditregel": een weigering op `/installatie` of een andere regel vóór de installatie sluit de installatie
  niet af. Daarnaast is de installatie dicht zodra er in het bestandssysteem een `install.lock`, een
  ankerverzoekbestand of een anker bestaat, **ongeacht de database** (N2); de installer maakt
  `install.lock` buiten de webroot aan vóór het eerste account, en zonder `install.lock` ontstaat er
  geen account. Een verkeerd token telt in de samengevatte pogingenteller (§4) en is geen blokkade. De
  opstartregel met de hash van de logconfiguratie (§4) wordt pas na `install.done` geschreven. Na gebruik is
  het token verbruikt en geeft de route 404. Hetzelfde kan via een Artisan-commando (SSH), met dezelfde
  weigerregels. Uitwerking: `docs/LARAVEL-BACKEND.md` §8.4.
- **Het anker** is een bestand buiten de webroot en buiten `storage/` dat het hoofdaccount en zijn
  inloggegevens vastlegt: account-id, e-mail, aanmaakmoment, een hash van de wachtwoord-hash en een hash van
  elke tweede factor (het TOTP-geheim of de publieke sleutel van een WebAuthn-sleutel). Het is
  **ondertekend** met een sleutel waarvan de privésleutel nooit op de server staat (open punt 3). Een
  aanvaller met alleen databasetoegang kan het daardoor niet namaken. Een aanvaller die ook de code of de
  verificatiesleutel op de server kan vervangen, kan dat wel.
- **Het anker wordt offline ondertekend.** De installer (web of CLI) maakt een **ankerverzoek** met
  account-id, e-mail, aanmaakmoment, de hash van de wachtwoord-hash en de hash van de tweede factor, zonder
  geheim. De hoofdadministrator ondertekent het buiten de server met de ankersleutel en uploadt het
  ondertekende anker via de CLI of via een beheerroute met †. De server controleert de handtekening met de
  publieke ankersleutel uit de release en vergelijkt elk veld met het account zoals het dan is; wijkt iets
  af, dan weigert hij het anker, met een auditregel en een alarm. **Tot het anker is geüpload heeft het
  hoofdaccount alleen het recht om in te loggen, het ankerverzoek te downloaden, het anker te uploaden en
  uit te loggen**, en geen andere rechten; het is dan geen hoofdadministrator. Hetzelfde geldt bij
  **opnieuw ondertekenen** na een wijziging via de CLI. Welke sleutel en welk hulpmiddel is open punt 3.
- **Controle bij elke aanmelding en elke autorisatie** van het hoofdaccount: de huidige wachtwoord-hash,
  tweede factor en e-mail moeten overeenkomen met het anker (vóór de eerste upload: met het
  ankerverzoekbestand). Bij een afwijking (N4) geldt de **beperkte stand** van het vorige punt alleen als
  er een openstaand ankerverzoek is dat de CLI als bestand buiten de webroot heeft geschreven en dat
  precies overeenkomt met het account zoals het nu is. **Elke andere afwijking** (geen verzoekbestand,
  een verzoek dat niet past, een wijziging alleen in de database) **blokkeert** het account tot herstel
  via de CLI, met een auditregel en een alarm. Geen webroute schrijft een ankerverzoekbestand.
- **Verlies vóór de eerste upload** (N5). Verliest het hoofdaccount zijn wachtwoord of tweede factor
  terwijl er wel een `install.done` maar nog nooit een geüpload anker is, dan maakt een CLI-commando (SSH)
  een nieuw ankerverzoek met een nieuw wachtwoord en een nieuwe tweede factor, verwijdert de sessies,
  schrijft een auditregel en stuurt een alarm. Daarna geldt weer de beperkte stand tot het nieuwe anker
  is geüpload. Is er al eens een anker geüpload, dan weigert dit commando en geldt de noodprocedure
  (punt "Verlies").
- **Voor het hoofdaccount:** geen "onthoud mij", geen 2FA-instelpagina na het inloggen (een ontbrekende
  tweede factor blokkeert), en een sessie die is gebonden aan een waarde uit het anker, zodat een ingevoegde
  sessierij niet werkt. Wachtwoord, e-mail en tweede factor van het hoofdaccount wijzigen alleen via de CLI,
  die het anker opnieuw ondertekent. Inloggen herberekent de wachtwoord-hash nooit (rehash bij inloggen
  staat uit); een wijziging van de hashparameters gaat via de CLI, met een nieuw ankerverzoek (R4).
- **De status hoofdadministrator volgt uit het anker, niet uit de databaserol.** Een rol
  `hoofdadministrator` in de database zonder geldig anker geeft geen extra rechten en levert een alarm op.
  Is er een `install.done` maar nog geen geüpload anker, dan geldt de beperkte stand van het vorige punt.
  Ontbreekt een anker dat al eerder was geüpload, dan blijft de hoofdadministrator uit tot de noodprocedure,
  met een alarm.
- **Elke ontmachtigende of overnemende handeling op het hoofdaccount** loopt alleen via de CLI en controleert
  het anker: rol wijzigen, blokkeren, 2FA resetten, wachtwoord resetten en e-mail wijzigen. Er is geen
  herstel per e-mail voor dit account.
- **Aanstelling van een administrator.** Een aanstelling is pas geldig met een bevestiging die niet uit de
  database te maken is: een handtekening van de hoofdadministrator over (account-id, rol, tijdstip), gezet
  met zijn tweede factor (bijvoorbeeld een WebAuthn-assertie) of met de ankersleutel (open punt 3). De
  applicatie controleert die handtekening bij elke autorisatie. Een auditregel alleen is geen bewijs, want de
  webapp kan zelf auditregels invoegen. Ook administratoraccounts binden hun wachtwoord-hash en tweede factor
  aan die ondertekende aanstelling. Wijkt dat af, dan krijgt het account geen administratorrechten en volgt
  een alarm.
- **Wat het anker niet beschermt.** Draait PHP op de hosting onder dezelfde gebruiker als de bestanden, dan
  geeft een overname van de webapp ook schrijfrecht op het anker en op de code. Het anker beschermt dan
  alleen tegen een aanvaller die alleen databasetoegang heeft (SQL-injectie, een gelekt databasewachtwoord).
  Of de hosting dat scheidt, is `ONBEKEND` (ADR-0017 O4) en wordt in de zelftest getoond.
- **Verlies.** Het anker valt buiten de release en overleeft een uitrol. Er is een gedocumenteerde
  noodprocedure om het hoofdaccount te herstellen: alleen met SSH, het anker en offline herstelcodes (hoe die
  worden gemaakt en bewaard: open punt 3), met een auditregel en een melding.

### 3. Extra 2FA-stap per gevoelige handeling

Elke handeling met † in de tabel vraagt een **eigen** bevestiging met een tweede factor, per handeling.
Een bevestiging geldt niet voor een volgende handeling. De vorm (TOTP opnieuw, WebAuthn of een
hardwaresleutel) is open punt 2. Een mislukte stap levert een auditregel op.

**De noodstop aanzetten vraagt geen extra stap** (besluit operator NOOD2FA, 18-10-2026): de noodstop
maakt de toestand veiliger en mag niet wachten op een tweede factor. Wel vraagt het aanzetten
`bevestigd: true`, schrijft het een auditregel en gaat er een melding naar alle administrators, de
hoofdadministrator en de advertentiemanager. Nogmaals aanzetten terwijl de noodstop al aan staat, is
idempotent: er verandert niets en de herhaling wordt samengevat gelogd (§4). **Opheffen (herstart)
vraagt wel †.** Daarmee is de vraag of de noodstop door de extra stap vertraagd mag worden, beantwoord.

### 4. Auditlog: ook de acties van een aanvaller blijven bewaard

Aanvulling op ADR-0017 §5:

- **Append-only voor iedereen**, ook voor de hoofdadministrator. Er is geen route en geen commando in de
  webapp om regels te bewerken, te verwijderen of de logging uit te zetten. Een MySQL-trigger weigert
  `UPDATE` en `DELETE`.
- **Twee databasegebruikers.** Een migratiegebruiker (DDL, alleen gebruikt bij de uitrol via SSH; het
  wachtwoord staat niet in de `.env` van de webapp) en de webapp-gebruiker, met op de audittabel alleen
  `INSERT` en `SELECT` en zonder de rechten `TRIGGER`, `DROP`, `ALTER` en `DELETE`. Of de hosting dat
  toestaat, is `ONBEKEND` (open punt 7). Kan het niet, dan toont de zelftest `NIET BESCHERMD` en is de kopie
  buiten de hosting de enige bescherming.
- **Geen cascade.** De audittabel heeft geen foreign key met `CASCADE` of `SET NULL`. Elke regel bewaart een
  kopie van account-id, e-mail en rol op dat moment. Accounts worden nooit verwijderd, alleen geblokkeerd.
- **Geen handeling zonder auditregel.** De auditregel en de handeling staan in dezelfde databasetransactie.
  Lukt de auditregel niet, dan gaat de handeling niet door en krijgt de gebruiker een Nederlandse
  foutmelding. Uitzondering: de noodstop **aanzetten** wordt ook bij een vol log uitgevoerd, want die maakt
  de toestand veiliger. "Vol" is de opslaggrens van open punt 9; boven die grens ligt een gereserveerde
  ruimte die alleen voor de auditregel van de noodstop en het bijbehorende alarm mag worden gebruikt. De
  auditregel komt in die reserve, in dezelfde transactie, en de noodstop wordt daarnaast via het alarmkanaal
  gemeld (uitwerking: `docs/LARAVEL-BACKEND.md` §9.2). Nogmaals aanzetten terwijl de noodstop al aan staat,
  schrijft niets in die reserve.
- **Het log is niet van buitenaf te vullen.** Geweigerde en niet-ingelogde pogingen worden per IP-pseudoniem,
  actie en tijdvak samengevat (een teller per tijdvak), **ongeacht de ingevoerde gebruikersnaam**, in plaats
  van per poging opgeslagen. Een naam zonder account telt als "onbekend" en wordt niet bewaard; zo levert één
  IP-adres per tijdvak een begrensd aantal regels op, ook met duizenden verschillende namen. Het
  **IP-pseudoniem** neemt een IPv4-adres volledig en van een IPv6-adres alleen het /64-net, net als de
  netwerk-hash van de telemetrie; wisselen binnen één /64-net levert dus geen nieuwe tellers op. Hetzelfde
  pseudoniem geldt voor de rate limits per IP. De zelftest bewaakt de
  vrije ruimte en geeft vóór de grens een alarm. De grenswaarden zijn open punt 9.
- **Hashketen.** Elke regel heeft een eigen volgnummer in de keten (niet het `AUTO_INCREMENT`-id) en de hash
  van de vorige regel. Toevoegen gebeurt onder een lock, zodat de keten niet splitst. De keten bewijst pas
  iets als de **laatste hash buiten de hosting** staat: die gaat mee bij elke kopie en bij elke melding van
  een gevoelige handeling (†). De controle draait ook buiten de hosting, tegen de kopie. Een zelftest op de
  server alleen is geen bewijs.
- **Kopie buiten de hosting.** De server **duwt** de regels naar een bestemming waar de inloggegevens van de
  server alleen toevoegen toestaan, niet overschrijven of verwijderen. Bestemming, frequentie en
  bewaartermijn zijn open punt 4. Zolang de kopie niet is ingericht, is de bescherming tegen een aanvaller
  met volledige toegang `ONBEKEND`.
- **Grens.** Wat een aanvaller rechtstreeks in de database of op het bestandssysteem doet, ziet de applicatie
  niet en kan zij niet loggen. Het auditlog legt alleen handelingen via de applicatie vast. Of de hosting
  databaselogs levert, is `ONBEKEND` (ADR-0017 O4).
- **Ook pogingen worden gelogd**: een geweigerde handeling, een mislukte ankercontrole, een administrator
  zonder geldige aanstelling, een mislukte extra 2FA-stap, en bij het opstarten een hash van de
  logconfiguratie (zodat een gewijzigde configuratie opvalt). Die opstartregel wordt pas geschreven na de
  auditregel `install.done` (§2).
- **Andere logs.** Elke beveiligingsrelevante gebeurtenis gaat naar de audittabel, niet alleen naar een
  logbestand. De applicatielogs gaan mee in de kopie buiten de hosting. Hun bewaartermijn wordt vastgelegd in
  open punt 4, niet overgelaten aan de standaard van het framework. De logconfiguratie staat alleen in
  bestanden, niet in het paneel; een wijziging is een wijziging van de release.
- **Herstel en bewaartermijn.** Een back-up terugzetten kan alleen via de CLI (SSH), niet via het paneel.
  Het herstel schrijft een auditregel met de laatste hash vóór en na het herstel; ontbrekende regels worden
  teruggehaald uit de kopie buiten de hosting. Er is geen import van auditregels. Opschonen na de
  bewaartermijn gebeurt alleen buiten de webapp, met een gedocumenteerd CLI-commando onder de
  migratiegebruiker, en het eindpunt van de keten wordt daarbij vastgelegd. De termijn, en of IP-adressen na
  een kortere termijn worden gepseudonimiseerd (AVG), is open punt 4.
- **Alarmkanaal.** Alarmen en meldingen gaan in elk geval naar de hoofdadministrator, via een kanaal dat in
  het anker of in de CLI-configuratie staat en niet in het paneel te wijzigen is. Een wijziging van het
  e-mailadres of de meldinstellingen van een account is een gevoelige handeling (†) en gaat als melding naar
  het oude én het nieuwe adres; door een beheerder is zij pas actief na bevestiging via het oude adres
  (§1). De vorm van het kanaal is open punt 6.

## Gevolgen

**Positief.**
- Eén persoon kan de backend beheren zonder voor elk domein een apart account.
- Het hoofdaccount is niet over te nemen met alleen databasetoegang, **op voorwaarde dat** de controles van §2
  bij elke aanmelding en autorisatie draaien.
- Regels die al buiten de hosting staan, kan een aanvaller niet wissen. Wat alleen lokaal staat, kan een
  aanvaller met volledige toegang wissen; dat valt op doordat de laatste hash niet meer klopt met de kopie.

**Negatief, bewust geaccepteerd.**
- De harde domeinscheiding uit ADR-0017 vervalt voor de twee administratorrollen. Een overgenomen
  administratoraccount raakt beide domeinen. Een fiscale feed die de apps accepteren kan het niet maken.
- Wie schrijftoegang heeft tot de database én het bestandssysteem, kan elk account overnemen, ook het
  hoofdaccount.
- Herstel van het hoofdaccount en een back-up terugzetten vragen SSH-toegang.
- Het ontwerp is zwaarder dan ADR-0017: anker, ondertekende aanstelling, twee databasegebruikers en een kopie
  buiten de hosting. Zonder die onderdelen klopt de belofte van besluit 1 en 3 niet.

## Alternatieven

- **Harde domeinscheiding houden (ADR-0017).** Verworpen door de operator: te omslachtig voor één persoon.
- **Alleen een databaserol voor de hoofdadministrator.** Verworpen: één `INSERT` geeft dan volledige macht.
- **Een anker dat alleen de account-id vastlegt.** Verworpen: met databasetoegang zijn wachtwoord en tweede
  factor te vervangen, en dan is het account toch over te nemen.
- **Een webinstaller zonder token voor het eerste account.** Verworpen: de eerste bezoeker van een vers
  uitgerolde site zou hoofdadministrator worden. Daarom werkt de webinstaller alleen met het eenmalige
  installatietoken (§2, besluit UITW).

## Open punten (besluit operator nodig; nodig voor T10/T11)

0. **Verschil tussen hoofdadministrator en administrator.** Klopt het dat een administrator rechten in beide
   domeinen heeft, en dat het verschil met de hoofdadministrator alleen het aanstellen en beheren van
   administrators en de bescherming van het hoofdaccount is? En bevestigt de operator de uitwerking onder
   "Betrokken"?
1. **Fiscaal goedkeuren door een administrator of de hoofdadministrator.** Mag een van hen een fiscale
   wijziging zelf goedkeuren en de set bevriezen, of blijft er altijd een tweede persoon nodig (vier ogen)?
   **Advies:** goedkeuren alleen door een andere persoon: een fiscaal reviewer die door de hoofdadministrator
   is aangesteld, niet het account dat de wijziging opstelde en niet het account dat dat reviewer-account
   aanmaakte. **Beantwoord door de operator (besluit OP1, 18-10-2026):** een (hoofd)administrator mag zelf
   goedkeuren; fiscaal goedkeuren is een eigen recht `fiscaal.goedkeuren` dat per rol aan of uit staat,
   standaard aan bij hoofdadministrator, administrator en fiscaal reviewer, met een verplichte auditregel
   (§1). Vier ogen is geen voorwaarde.
2. **Vorm van de extra 2FA-stap.** Of die de noodstop mag vertragen, is beantwoord: aanzetten heeft geen
   extra stap (besluit operator NOOD2FA, 18-10-2026; §3).
3. **Sleutel van het anker en de aanstellingen**: welke offline sleutel, hoe die wordt bewaard, en hoe de
   offline herstelcodes worden gemaakt en bewaard. De stroom (ankerverzoek, offline ondertekenen, uploaden,
   tot dan alleen het uploadrecht) staat in §2; open is alleen de sleutel, het hulpmiddel en de bewaring
   (`docs/LARAVEL-BACKEND.md` §23 Q16).
4. **Kopie van het auditlog en de applicatielogs buiten de hosting**: bestemming (alleen toevoegen),
   frequentie, bewaartermijn en pseudonimisering van IP-adressen (hangt samen met ADR-0017 O7).
5. **Herstart.** In dit ADR betekent herstart *de noodstop opheffen*. De campagnes keren terug in de stand van
   vóór de noodstop en worden niet vanzelf aangezet. Bevestiging gevraagd, en of de herstart een tweede
   persoon vraagt.
6. **Alarmkanaal**: e-mail, een tweede kanaal buiten de hosting, en wat er gebeurt als verzenden mislukt.
7. **Databasegebruikers op de hosting**: staat de hosting twee gebruikers met rechten per tabel en
   `CREATE TRIGGER` toe?
8. **Opvolging**: wat er gebeurt als de persoon van de hoofdadministrator wegvalt of verandert.
9. **Grenzen van de opslag** van het auditlog en het tijdvak voor het samenvatten van pogingen.

## Sceptische review

Volgens `CLAUDE.md` §0.9 punt 7 is dit besluit (beveiliging en rechten) vóór de push beoordeeld door een
aparte agent die alleen leest. De eerste versie had 1 CRITICAL, 9 HIGH, 7 MEDIUM, 1 LOW en 1 INFORMATIONAL
bevinding. Ze zijn in deze tekst verwerkt. Het rapport staat in
`docs/reviews/2026-10-18-ADR-0019.md`.

## Gerelateerd

- [ADR-0017](ADR-0017-laravel-backend.md): centrale backend (§4 achterhaald na acceptatie, §5 aangevuld)
- [ADR-0011](ADR-0011-centrale-fiscale-feed.md): fiscale feed (§2 en §4 blijven)
- [ADR-0018](ADR-0018-partnerfeed-triggers-en-telemetrie.md) (*Voorgesteld*): §8 en Q2 volgen dit ADR
- [`docs/LARAVEL-BACKEND.md`](../LARAVEL-BACKEND.md): technisch ontwerp; volgt dit ADR (§7–§9, §14.3, §21.5),
  bijgewerkt in drie herstelrondes (`docs/reviews/2026-10-18-T10-herstel.md`)
- `docs/reviews/2026-10-18-T10-architectuur.md`: review die de risico's van het hoofdaccount beschrijft
