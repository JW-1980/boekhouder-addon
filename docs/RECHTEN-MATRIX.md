# Rollen- en rechtenmatrix (F12)

Functionele uitwerking van wie wat mag zien en doen. Uitwerking van
`FUNCTIONEEL-DESIGN.md` §2.2 en §8 (beveiliging).

---

## 1. De rollen

| Rol | Korte omschrijving | Doorgaans |
|---|---|---|
| **Eigenaar / directeur** | Alles; beheert rollen, abonnementen en instellingen | De ondernemer |
| **Boekhouder** | Dagelijkse administratie: facturen, inkoop, bank, BTW | In dienst of op contract |
| **Medewerker verkoop** | CRM, offertes, orders; geen kostengegevens | Commercieel |
| **Medewerker uren** | Eigen uren, ritten en onkosten; geen financiële overzichten | Projectmedewerker |
| **Accountant (extern)** | Dossierbeheer over meerdere administraties; suggesties indienen | Werkomgeving |
| **Boekhouder (extern)** | Administratiekantoor of zzp-boekhouder; dagelijkse stromen verwerken via voorstel | Administratiekantoor |
| **Lezer / adviseur** | Alleen rapportages; geen mutaties | Adviseur, bank |
| **Auditor (extern)** | Tijdelijke, gelimiteerde read-only toegang | Controle |
| **Salarisadministratie** | Alleen de salarissen, het betaalbestand voor nettolonen en afdracht en de salariskaart op het dashboard; geen grootboek, verkoop of inkoop (besluit SB-4) | Iemand die alleen de salarissen doet |

**Extra-meisrestrictie:** naast de rol heeft een gebruiker eventueel extra-meisbeveiliging op
salaris-, privé- en dossiergegevens. Die kan een rol verder inperken, nooit uitbreiden.

---

## 2. De rechten

| Code | Betekenis |
|---|---|
| `—` | Geen toegang: het scherm bestaat niet in het menu |
| `L` | Lezen |
| `S` | Schrijven (aanmaken, wijzigen, verwijderen) |
| `A` | Aanmelden/versturen (factuur versturen, aangifte indienen) |
| `V` | Verwijderen (waar dat zinvol is) |
| `*` | Extra-meisbeveiligd, ook met `S` of `A` |

**Regels:**
- `S` impliceert `L`. `A` impliceert `S`.
- `V` staat nooit zonder `S`.
- `*` betekent: de rol kan handelen, maar alleen binnen de eigen afdeling; cross-dossier en
  private data blijven afgesloten.
- **Geen enkele rol behoudt het recht om een geboekte regel te overschrijven** na periodsluiting.

---

## 3. Matrix per rol per module

De matrix is het **maximum** per rol; de koppeling van een externe partij bepaalt de werkelijke rechten (zie §4.4).

| Module | Eigenaar | Boekhouder | Verkoop | Uren | Accountant | Lezer | Auditor | Boekhouder (extern) | Salarisadministratie |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Dashboard** | L | L | L* | L* | L | L | L | L | L* |
| **Dashboard — Online widgets** | L | L | — | — | L | — | — | L | — |
| **Verkoop — Offertes** | L,S,V | L,S,V | L,S | — | L,S,V | — | — | L,S,V | — |
| **Verkoop — Orders** | L,S,V | L,S,V | L,S | — | L,S,V | — | — | L,S,V | — |
| **Werkbonnen** | L,S | L,S | L,S | L,S* | L,S | — | — | L,S | — |
| **Verkoop — Facturen** | L,S,A,V | L,S,A,V | L | — | L,S,A,V | — | — | L,S,A,V | — |
| **Verkoop — Prijzen/korting** | L,S | L,S | L,S* | — | L | — | — | L,S,V | — |
| **Debiteurenbeheer** | L,S,A | L,S,A | L* | — | L,S,A | L | — | L,S,A,V | — |
| **Relatiebeheer** | L,S,V | L,S,V | L,S | — | L,S,V | L | — | L,S,V | — |
| **Contracten** | L,S,V | L,S,V | L,S | — | L,S,V | L | — | L,S,V | — |
| **Wtta — toelating vastleggen** | L,S | L,S | L | — | L,S | L | L | L,S | — |
| **Inkoop — Facturen** | L,S,V | L,S,V | — | — | L,S,V | — | — | L,S,V | — |
| **Inkoop — Kosten/bonnen** | L,S,V | L,S,V | L | L | L,S,V | — | — | L,S,V | — |
| **Inkoop — Declaraties goedkeuren** | S | S | — | — | S | — | — | S | — |
| **Inkoop — Betalingen** | L,S,A | L,S,A | — | — | L,S | — | — | L,S | — |
| **Crediteurenbeheer** | L,S | L,S | — | — | L,S | L | — | L,S,V | — |
| **Bank — Rekeningen** | L,S | L,S | — | — | L,S | L | L | L,S,V | — |
| **Bank — Mutaties** | L,S,V | L,S,V | — | — | L,S,V | L | L | L,S,V | — |
| **Bank — Betaalpakket** | L,S,A | L,S,A | — | — | L,S | — | — | L,S | L,S,A |
| **Boekhouding — Boeken** | L,S,V | L,S,V | — | — | L,S,V | L | L | L,S,V | — |
| **Boekhouding — Perioden afsluiten** | L,S | L,S | — | — | L,S | — | — | L,S | — |
| **Boekhouding — Rekeningschema** | L,S | L,S | — | — | L,S | L | L | L,S | — |
| **Boekhouding — Vaste activa** | L,S,V | L,S,V | — | — | L,S,V | L | L | L,S,V | — |
| **Boekhouding — Beleggingen** | L,S,V | L,S,V | — | — | L,S,V | L | L | L,S,V | — |
| **Boekhouding — Vennoten** | L,S | L,S | — | — | L,S | L | L | L,S,A | — |
| **BTW — Overzicht** | L | L | — | — | L | L | L | L | — |
| **BTW — Aangifte opstellen** | L,S,A | L,S,A | — | — | L,S,A | — | — | L,S,A | — |
| **BTW — Aangifte indienen** | **A** | **A** | - | - | **A** | - | - | **A** | - |
| **IB — Aangifte opstellen** | L,S | L,S | - | - | L,S | - | L | - | - |
| **IB — Persoonsgegevens** | L,S | L,S | - | - | L,S | - | - | - | - |
| **IB — Aangifte indienen** | **A** | **A** | - | - | **A** | - | - | - | - |
| **Projecten** | L,S,V | L,S,V | L | L,S* | L,S,V | L | L | L,S,V | — |
| **Projecten — Uren goedkeuren** | S | S | — | — | S | — | — | S | — |
| **Urenregistratie** | L,S | L,S | L | L,S | L,S | L | L | L,S,V | — |
| **Rittenregistratie** | L,S,V | L,S | L | L,S | L,S | L | L | L,S,V | — |
| **Voorraad** | L,S,V | L,S,V | L,S | — | L,S,V | L | — | L,S,V | — |
| **Vastgoed** | L,S,V | L,S,V | — | — | L,S,V | L | L | L,S,V | — |
| **Kassa** | L,S,A | L,S,A | L,S* | — | L,S | — | — | L,S,A,V | — |
| **Rapportage** | L | L | L* | L* | L | L | L | L | — |
| **Jaarrekening** | L,S | L,S | — | — | L,S,A | L | L | L,S,A | — |
| **SBR-deponering KvK** | **A** | — | — | — | **A** | — | — | **A** | — |
| **Rapportage — Annotaties** | L,S | L,S | L,S | L,S | L,S | L | — | L,S | — |
| **AI — Assistent** | L | L | L | L* | L | L | — | L | — |
| **AI — Promptaanpassing** | L,S | L,S | — | — | — | — | — | — | — |
| **AI — Modelbeheer** | L,S | L,S | — | — | — | — | — | — | — |
| **Meldingscentrum** | L,A | L,A | L | L | — | L | — | — | — |
| **Instellingen — Bedrijf** | L,S | L,S | — | — | L | — | — | L,S | — |
| **Instellingen — Gebruikers** | L,S,V | — | — | — | L | — | — | L | — |
| **Instellingen — Rekeningschema** | L,S | L,S | — | — | L,S | L | L | L,S | — |
| **Instellingen — BTW** | L,S | L,S | — | — | L,S | L | — | L,S | — |
| **Instellingen — Nummerreeksen** | L,S | L,S | — | — | L,S | — | — | L,S | — |
| **Instellingen - Gekoppelde apparaten** | L,S | L,S | - | - | L | - | - | L | — |
| **Instellingen - Meldingsbeleid** | L,S | L | - | - | L | - | - | - | - |
| **Instellingen — Inkoopgoedkeuring** | L,S | L | - | - | L | - | - | L | - |
| **Import & Migratie** | L,S,A | L,S,A | — | — | L,S | — | — | L,S | — |
| **Export & Exit** | L,A | L,A | — | — | L | — | — | L | — |
| **Auditlog** | L | L | — | — | L | L | L | L | — |
| **Integraties (API-sleutels)** | L,S,V | — | — | — | — | — | — | — | — |
| **Koppelingen** | L,S,V | L,S | L | — | L | — | L | L | — |
| **Partneraanbiedingen** | L | L | L | L | — | — | — | — | — |
| **Uitbreidingen — Gebruiken** | L,S | L,S | L | — | L | L | L | L | — |
| **Uitbreidingen — Beheren** | L,S,V | — | — | — | — | — | — | — | — |
| **Uitbreidingen — Revisies terugdraaien** | L,S | L,S | — | — | L | — | L | L | — |
| **AI — Externe AI-clients** | L,S,V | — | — | — | — | — | — | — | — |
| **Salaris — Medewerkers** | L,S,V | L,S | — | — | L,S | — | — | — | L,S |
| **Salaris — Verloning** | L,S,A | L,S,A | — | — | L,S,A | — | — | — | L,S,A |
| **Salaris — Loonaangifte** | L,S,A | L,S,A | — | — | L,S,A | — | — | — | L,S,A |
| **Salaris — Instellingen** | L,S | L | — | — | L,S | — | — | — | L |
| **Salaris — Rapporten** | L | L | — | — | L | — | — | — | L |
| **Salaris — Afdracht** | L,S,A | L,S,A | — | — | L,S,A | — | — | — | L,S,A |
| **Salaris — Onboarding** | L,S | L,S | — | — | L,S | — | — | — | L,S |
| **Salaris — Medewerkerportaal** | L,S | L,S | — | — | L,S | — | — | — | L,S |
| **Huishoudboekje** | L,S,V | L,S,V | — | — | L | L | L | L,S | — |
| **HR** | L,S,V | L,S | — | — | L,S | — | — | — | L,S,V |
| **HR — Verlof goedkeuren** | S | S | — | — | S | — | — | — | S |
| **Digitaal dossier** | L,S,V | L,S,V | — | — | L,S,V | — | L | L,S,V | — |
| **Praktijkwerkruimte** | L,S | — | — | — | L,S | — | — | — | — |

**Herstelkit (HERSTEL-2).** De rij *Export & Exit* geeft de boekhouder A, maar een herstelkit is een sleutel tot de hele administratie. Daarom geldt voor `sync_herstelkit_maken` aanvullend **alleen de eigenaar**; de commando-laag controleert dat met `is_eigenaar` en geeft anders `geen_toegang`. Een aparte matrixactie `herstelkit_maken` is nog niet toegevoegd; dat is een open punt in `VOORTGANG.md`. De kit controleren en de lokale herinnering beheren blijven binnen *Export & Exit* aanmelden.

---

## 4. Bijzondere rechten

### 4.1 Accountant

| Aspect | Regel |
|---|---|
| Reikwijdte | Alleen administraties waar hij aan is gekoppeld |
| Koppeling | Per administratie, met geldigheidsdatum |
| Tijdelijkheid | Een koppeling kan verlopen; dan verliest hij toegang automatisch |
| Eigen dossierstatus | Hij bepaalt de status; de ondernemer ziet hem |
| Review | Kan correctievoorstellen indienen; de ondernemer accepteert |
| Volledige toegang | Kan een administratie **alleen** overnemen na een verzoek en het akkoord van een actieve eigenaar met een verse tweede factor (ACC-B7; F-ACC-1). Twee auditregels: verzoek en akkoord |
| Indienen | Het product dient niets elektronisch in. *A* betekent: vastleggen dat de professional **zelf** heeft ingediend, alleen als de klant dat in de wizard aanzet en een machtiging verklaart (ACC-B5; `docs/ACCOUNTANT-BOEKHOUDER-FO.md` §14) |
| Rechten per categorie | De matrix is het maximum; de koppeling bepaalt de werkelijke rechten per categorie C1–C16 (§4.4) |
| Eigen werkruimte | De accountant opent zijn eigen praktijkwerkruimte met *Praktijkwerkruimte* (`praktijkWerkruimteLezen`/`Schrijven`, B-01). Dat recht staat los van *Instellingen — Gebruikers* van de klant: hij hoeft daar geen schrijfrecht voor te hebben. De grens blijft dat hij alleen de administraties ziet waaraan hij gekoppeld is |

### 4.2 Auditor

| Aspect | Regel |
|---|---|
| Toegang | Read-only, per dossier, met einddatum (max. 90 dagen) |
| Welke data | Boekingen, grootboek, balans, V&W, jaarrekening, documenten |
| Niet | Bankrekeningnummers van particulieren, personeelsgegevens, privérekeningen |
| Waterval | Elke toegang gelogd; de eigenaar ziet een tijdlijn |
| Verlenging | Alleen door de eigenaar, per verlenging opnieuw te motiveren |

### 4.3 AI-gebruik per rol

| Rol | Assistent | Scan & Herken | Promptaanpassing | Modelbeheer |
|---|---|---|---|---|
| Eigenaar | Ja | Ja | Ja | Ja |
| Boekhouder | Ja | Ja | Ja | Ja |
| Verkoop | Ja | Lezen | Nee | Nee |
| Uren | Alleen eigen gegevens | Nee | Nee | Nee |
| Accountant | Ja | Ja | Nee | Nee |
| Boekhouder (extern) | Ja | Ja | Nee | Nee |
| Lezer | Ja | Nee | Nee | Nee |
| Auditor | **Nee** | Nee | Nee | Nee |

> **Gebruiken is niet beheren (besluit ACC-RBAC-1, 07-11-2026).** Een accountant en een externe
> boekhouder mogen de AI **gebruiken** (`AI — Assistent`, lezen) maar beheren het model, de prompts
> en de sleutels van de klant niet (`AI — Modelbeheer` en `AI — Promptaanpassing` blijven dicht).
> Elke AI-functie vraagt daarnaast het recht op de gegevens waar zij bij hoort
> (`data/rechten/ai-functies.csv`): een factuurfunctie vraagt *Verkoop — Facturen*, een
> btw-functie *BTW — Overzicht* of *BTW — Aangifte opstellen*, en een salarisfunctie de
> salariscontrole met `salaris_bevoegd`. Zo kan de rol *Verkoop* geen loonstrook of grootboek
> laten samenvatten via de toverstaf.


> Een auditor krijgt **geen** AI-toegang: het risico op interpretatiefouten in een controle-dossier
> is te groot, en een audit moet op de bronbescheiden rusten.

> **Twee lagen voor AI (besluiten AI-RBAC-1 en AI-RBAC-2, 25-11-2026).** (1) **Rolbreed:** het recht
> `AI — Assistent` (lezen) zet AI voor een hele rol aan of uit; zonder dat recht gebruikt de rol in de
> administratie geen enkele AI-functie. Bij een eigen rol stelt de eigenaar dat recht in de rol zelf in.
> (2) **Per functie:** onder *Beheer → Rollen en rechten → AI per functie* zet de eigenaar per rol
> afzonderlijke AI-functies uit (tabel `ai_rolbeleid`, migratie 529, alleen de desktop). Het beleid kan
> alleen beperken: zonder regel staat elke functie aan zodra AI aan staat, en een rol zonder recht op
> het gegevensonderdeel van een functie krijgt haar ook niet via dit beleid. Een eigen rol volgt het
> beleid van haar basisrol *Boekhouder*. Wijzigen vraagt `Instellingen — Gebruikers` (schrijven) en
> komt in het auditlog. De desktop weigert een uitgezette functie met de code `ai_functie_uit_voor_rol`.

### 4.4 Boekhouder (extern) en de maatwerkrechten per categorie

Een externe partij krijgt nooit meer dan het plafond van §7.3 van
`docs/ACCOUNTANT-BOEKHOUDER-FO.md`. De klant verleent per **categorie C1–C16** lezen, schrijven
(*geen* / *via voorstel* / *direct*), verwijderen en indienen. De effectieve rechten zijn
`min(verleend, plafond)` en de matrix blijft de eerste poort: een recht dat de rol in de matrix niet
heeft, geeft de koppeling nooit. De vertaling van modules naar categorieën staat in
`data/rechten/categorieen-extern.csv`; de kern leest dat bestand en weigert een module zonder
categorie (fail closed).

| Regel | Gedrag |
|---|---|
| Plafond | Nooit hoger dan de matrix; de matrix is het maximum voor *Accountant (extern)* en *Boekhouder (extern)* |
| Altijd dicht | Eigenaar worden, gebruikers beheren, koppelingen van anderen, API-sleutels, partneraanbiedingen, AI-modelbeheer, meldingscentrum en de cloudinstellingen van de klant |
| Voorstel of direct | De klant kiest per categorie; standaard *via voorstel*. *Direct* zonder relay betekent: bij het inlezen van een pakket automatisch verwerken als de rekenkern en de rechten het toestaan (ACC-B2) |
| Afgesloten periode | Een voorstel of wijziging wordt een correctieboeking in een open periode, nooit een wijziging van de oude boeking (I4) |
| Rechten wijzigen | Elke wijziging is een nieuwe versie met ingangsmoment; verruimen vraagt een verse tweede factor, inperken niet |

---

## 5. Toepassing in de interface

| Situatie | Gedrag |
|---|---|
| Gebruiker opent een scherm zonder `L` | Het scherm bestaat niet in het menu; directe URL geeft "Geen toegang" |
| Knop zonder `S` | De knop is **niet** zichtbaar — niet uitgeschakeld |
| AI-knop zonder recht of zonder AI (AI-KNOP-1, AI-KNOP-4) | **Uitzondering op de vorige regel:** de AI-knop is altijd zichtbaar. Uitgeschakeld legt zijn uitleg uit wat AI daar zou doen en waarom het niet kan: zonder `AI — Assistent` *vraag de eigenaar of beheerder om het recht*, bij een functie die voor de rol uit staat *vraag haar aan te zetten bij Rollen en rechten*, zonder ingestelde AI een knop *AI instellen* (alleen met `AI — Modelbeheer` schrijven; anders *vraag de eigenaar of beheerder*) |
| Extra-meisbeveiligde data (`*`) | Vraagt om tweede bevestiging en wordt gelogd |
| Bulkactie met gemengde rechten | Alleen de toegestane rijen worden verwerkt; het resultaat meldt wat is overgeslagen |
| Recht ingetrokken tijdens een sessie | De wijziging is binnen 60 s zichtbaar; lopende bewerkingen worden niet onderbroken |
| Accountant zonder koppeling meer | Portal toont "toegang verlopen", niet een foutmelding |
| Categorie niet gedeeld | Het onderdeel bestaat niet in het menu van de professional; een directe route valt terug op het klantoverzicht met "Dit onderdeel is voor deze klant niet gedeeld." |
| Kassa (KASSA-V1, 15-11-2026) | Eigen schermrecht `kassaLezen`/`kassaSchrijven` uit de rij *Kassa*. Verkopen, retourneren en instellen vragen `kassaSchrijven`; de dag afsluiten en boeken vraagt daarnaast `boekenSchrijven`; de API-sleutel van de betaalprovider alleen de eigenaar |
| Leveringen en pakbonnen (LEVER-8, 28-11-2026) | Geen eigen module: de pagina *Leveringen*, de pakbonafdruk en het backorderoverzicht vragen *Verkoop — Orders* (L om te lezen, S om een concept te bewaren, te verzenden, af te melden en te annuleren, V om een concept te verwijderen). Verzenden of annuleren van een regel met een voorraadartikel vraagt daarnaast *Voorraad* S; *Maak conceptfactuur* vraagt *Verkoop — Facturen* S |
| Retouren en garantie (RETOUR-9, 28-11-2026) | Geen eigen module: vastleggen, beoordelen, ontvangen, afronden en intrekken, een factuurregel aan een orderregel koppelen en een artikel kiezen vragen *Verkoop — Orders* (L of S). De garantietermijn per artikel vraagt *Voorraad* (L om te zien, S om in te stellen); een voorraadontvangst bij *terug in voorraad* vraagt *Voorraad* S. Het creditvoorstel vraagt *Verkoop — Facturen* L en het koppelen van de creditnota *Verkoop — Facturen* S; de rol *verkoop* kan dus een retour afhandelen maar geen creditnota koppelen of boeken |
| Werkbonnen (FEAT20-6, 25-11-2026) | De eigen module *Werkbonnen* (`werkbonnenLezen`/`Schrijven`) vervangt het voorstel WERKBON-10 (werkbonnen onder *Verkoop — Orders*). Kolommen gelijk aan *Verkoop — Orders*, maar zonder V: een werkbon wordt nooit verwijderd (WERKBON-2). De rol *uren* krijgt `L,S*`: **alleen eigen bonnen**, dat wil zeggen bonnen waarvan `medewerker_id` de medewerker is die via `medewerker_gebruiker` (migratie 305) aan de ingelogde gebruiker is gekoppeld. Zonder koppeling ziet die rol niets en mag zij niets vastleggen; zij kan een bon niet aan een ander toewijzen en geen factuurconcept maken (dat vraagt ook *Verkoop — Facturen* schrijven). De cloud-API kent geen eigen gegevens en weigert een cel met `*` (gesloten falen). Externe categorie C1 Verkoop |
| Praktijkwerkruimte (B-01, 23-11-2026) | Het menu *Praktijk*, het controledossier en de werkvoorraad hangen aan het eigen recht *Praktijkwerkruimte* (`praktijkWerkruimteLezen`/`Schrijven`), niet aan *Instellingen — Gebruikers* van de klant. De eigenaar en de accountant hebben het; een lezer, verkoper, urenmedewerker en auditor niet. Zo opent de accountant zijn eigen dossiers zonder schrijfrecht op de klant, en blijft de grens dat klantnamen en dossiers niet voor elke rol op dezelfde installatie zichtbaar zijn |
| Beleggingen verwijderen (O-18, 23-11-2026) | Een positie verwijderen vraagt het eigen recht `beleggingenVerwijderen` (V uit de rij *Boekhouding — Beleggingen*). Een rol met L,S zonder V ziet de verwijderknop niet; de kern weigert de handeling met `Handeling::Verwijderen` |
| Salaris per module (SR-R10, 23-11-2026) | Elk salarisscherm volgt het recht van zijn eigen module: *Medewerkers*, *Verloning*, *Loonaangifte*, *Rapporten* (loonstroken en jaaropgaven), *Instellingen*, *Afdracht*, *Onboarding* en *Medewerkerportaal*. Een scherm of knop die de kern weigert, bestaat niet. Loonstroken lezen vraagt `rapportenLezen`, ook voor de verloningsoverzichten op dat scherm |

---

## 6. Auditlog

Elke toegang tot een beveiligd gegeven wordt gelogd:

| Veld | Inhoud |
|---|---|
| Wie | Gebruiker + rol op dat moment |
| Wat | Entiteit, id en bewerking |
| Wanneer | Tijdstip (UTC, met tijdzone) |
| Waarvan | IP, apparaat, client |
| Resultaat | Toegestaan of geweigerd |

**Bewaartermijn: 7 jaar** (fiscale bewaarplicht). Het auditlog is **niet** te wijzigen of te
verwijderen door gebruikers, inclusief de eigenaar.

**Systeemregels.** Een wijziging zonder handeling van een gebruiker, zoals een databasemigratie die
fiscale rijen toevoegt (migratie 031, F376), staat in het auditlog onder de **systeemgebruiker**
(`SYSTEEM_GEBRUIKER`, id 0) zonder rol. Die id krijgt nooit een koppeling met een administratie en heeft
dus geen enkel recht; de kern weigert zo'n koppeling.

**Geschiedenis per object (besluit D-AUDIT-7, 23-10-2026).** Wie een object mag lezen (L op de module van dat object),
ziet ook de geschiedenis van dat object, zonder het recht *Auditlog*. Het auditlog toont per regel niet meer dan de rol
elders mag zien. Er is geen eigen export "mijn handelingen" (D-AUDIT-13): inzage loopt via de eigenaar. Uitwerking:
`docs/AUDIT-TRAIL-FUNCTIONEEL-ONTWERP.md` §6.

---

## 7. Open punten

| # | Punt |
|---|---|
| 1 | Krijgt de rol *Lezer* toegang tot bankmutaties, of alleen tot rapportages? Nu: beide, want de meeste adviseurs willen de mutaties zien. |
| 2 | Mag een boekhouder een factuur versturen, of alleen de eigenaar? Nu: beide. Klopt dit bij de doelgroep? |
| 3 | Extra-meisverificatie bij AI-toegang voor niet-eigenaren? |
| 4 | ~~Moet een rol per administratie verschillen?~~ **Beantwoord (operator, 15-10-2026): ja.** Een gebruiker heeft per administratie een eigen rol met geldigheidsperiode; zie §8. |
| 5 | Wat gebeurt er bij ontslag: welke gegevens blijven zichtbaar, welke worden verborgen? |
| 6 | Extra-meisbeveiliging als *eigen rol* of als *vlag* op een rol? Nu als vlag. |
| 7 | Welke modules en velden vallen onder de extra-meisbeveiliging (salaris, privé, dossier)? Zolang dat niet is vastgelegd, is de vlag **niet** gebouwd. Voor salaris is dit sinds 21-10-2026 beantwoord door `salaris_bevoegd` (zie §8, "Salaris"). |
| 8 | Beperkt `salaris_bevoegd` ook de eigenaar? Nu: nee (de eigenaar kent de vlag toe). Het ontwerp (§5.2) zegt dat niet letterlijk; te bevestigen door de operator. |
| 9 | Ontwerp §5.2 beschrijft de vlag als `rechten(rol, module) ∪ (salaris_bevoegd ? rechten(accountant, salarismodule) : ∅)` (uitbreiden), §5.1 als beperking. Nu gebouwd als beperking (opdracht en SB-4); te bevestigen. |

---

## 8. Administraties en schaal (operatoreis 15-10-2026)

| Regel | Uitwerking |
|---|---|
| Aantal administraties | Niet begrensd binnen een werkomgeving, anders dan door het id-bereik (`INT UNSIGNED`, ruim 4 miljard). Sinds 25-10-2026 (MT-1/MT-5, `docs/BESLUITEN.md` §51) delen alle werkomgevingen in de gedeelde clouddatabase dat bereik: MySQL wijst `administratie_id` met AUTO_INCREMENT wereldwijd uniek toe; lokaal houdt elk bestand zijn eigen nummering. Getest met 4.096 administraties |
| Soort administratie | **Onderneming** (rechtsvorm uit `FUNCTIONEEL-DESIGN.md` §5.1) of **particulier** (natuurlijk persoon zonder onderneming) |
| Rol | Per gebruiker **per administratie**, met begin- en optionele einddatum; buiten die periode geen toegang |
| Rollen toewijzen | Alleen wie in die administratie **S** heeft op *Instellingen — Gebruikers* (volgens §3 alleen de eigenaar) |
| Minstens één eigenaar | Een administratie houdt altijd minstens één actieve eigenaar zonder einddatum; de laatste eigenaar kan niet worden ingetrokken of teruggezet. Sinds 25-10-2026 (MT-16) geldt dat voor vandaag **en elke latere dag**: twee eigenaren kunnen elkaars rol niet op dezelfde toekomstige datum beëindigen. Voorkomt een administratie die niemand meer kan beheren |
| Werkomgevingsbeheerder (MT-16) | Naast de rol per administratie heeft elke gebruiker van een werkomgeving een **werkomgevingsrol**: `beheerder` of `lid`. Alleen een actieve beheerder voegt gebruikers toe, maakt administraties aan, wijst de werkomgevingsrol toe, schort de werkomgeving op en heractiveert haar (MT-17(c)); een eigenaar van één administratie is daarvoor **geen** beheerder. De eerste gebruiker van een werkomgeving is een actieve beheerder, in de cloud aangemaakt in dezelfde transactie als de werkomgeving (MT-17(b); lokaal: de gezaaide gebruiker 1), en er blijft altijd minstens één actieve beheerder (niet terugzetten, niet blokkeren). In de cloud komt de uitvoerder uit het geauthenticeerde account, nooit uit een gebruiker-id van de client (MT-17(a)). Vastgelegd in `gebruiker.praktijkrol` (migratie 180) en `praktijk_auditlog`; de regels in `CloudOpslag` en in triggers (`docs/BESLUITEN.md` §51) |
| Auditor | Einddatum verplicht, hoogstens 90 dagen inclusief begin- en einddag (§4.2) |
| Overname door accountant | Alleen met een actieve externe koppeling **en** het akkoord van een actieve eigenaar met een verse tweede factor; levert twee auditgebeurtenissen op (verzoek en akkoord; §4.1, ACC-B7) |
| Controle | Faalt gesloten: onbekende administratie, geen koppeling, niet actief of recht ontbreekt in de matrix → geweigerd met reden |

**Machineleesbare matrix:** `data/rechten/rechtenmatrix.csv` is de tabel uit §3; een test controleert
dat beide gelijk blijven. De tabel telt **72** modules en **9** rollen (geteld op 18-11-2026 in `data/rechten/rechtenmatrix.csv` en `Module::ALLE`, na *Instellingen — Inkoopgoedkeuring* (GOEDK-1) en *Digitaal dossier* (SEC-CLOUD-3); het eerder genoemde getal 64 was al achterhaald door onder meer *Contracten*, *HR* en de rechten voor goedkeuren; op 09-11-2026 kwam *Huishoudboekje* erbij voor het huishoudboekje van een particulier, P3: categorieën, budgetten, regels, categorie van bankmutaties en spaardoelen; externe categorie C4 Bank omdat het om bankmutaties gaat; geen A-recht, want er wordt niets verzonden of geboekt), sinds de integratie `int-relay` (25-10-2026) plus *Boekhouding - Beleggingen* (besluit BELEG-1, gelijk aan *Boekhouding - Vaste activa*; `docs/BESLUITEN.md` §37) (op 22-10-2026 kwamen de vier modules van het uitbreidingssysteem erbij, besluit PLG-B7, zie "Uitbreidingen" hieronder; op 21-10-2026 kwamen de vijf *Salaris*-modules en de rol *Salarisadministratie* erbij, SAL-012, besluit SB-4; zie "Salaris" hieronder; de rol *Boekhouder (extern)* kwam met ACC-B1; eerder werd elders "40" genoemd; *Boekhouding - Vaste activa* is op 17-10-2026 toegevoegd, besluit operator VB7: gelijk aan *Boekhouding - Boeken*; *Instellingen - Gekoppelde apparaten* is op 18-10-2026 toegevoegd, zie hieronder; *Partneraanbiedingen* is op 20-10-2026 toegevoegd voor T13; *Boekhouding - Vennoten* is op 20-10-2026 toegevoegd voor MVP-taak 6, besluit operator R2-VOF-OP10, zie hieronder; *Koppelingen* is op 21-10-2026 toegevoegd voor WP-KV-B4, zie hieronder; *Instellingen - Meldingsbeleid* is op 21-10-2026 toegevoegd voor het meldingscentrum, besluit MC-B7). *Instellingen — Inkoopgoedkeuring* is op 12-11-2026 toegevoegd (besluit GOEDK-1, `docs/BESLUITEN.md`): het schrijfrecht beheert de regels en de schakelaar van de goedkeuring van inkoopfacturen en ligt standaard alleen bij de eigenaar; goedkeuren zelf blijft *Inkoop — Facturen* schrijven. De rol *beheerder* uit het besluit bestaat in de matrix niet als rol per administratie (de werkomgevingsbeheerder van MT-16 is geen rol in deze tabel); wie het recht nodig heeft, krijgt de rol eigenaar of een eigen rol. Sinds de uitwerking van GOEDK-3 (§202 GOEDK-3-UITBREIDING in `docs/BESLUITEN.md`) kan een eigen rol op de basisrol *Boekhouder* dit schrijfrecht als enige uitzondering boven de kolom *boekhouder* krijgen, en alleen een actieve eigenaar kent het toe (`eigen_rol::UITBREIDINGEN`); de matrix zelf (eigenaar L,S; boekhouder L) is niet gewijzigd en het plafond voor alle andere modules blijft de kolom *boekhouder*.

**Koppelingen (21-10-2026, WP-KV-B4, FO §5.2 punt 4; besluit KV-B3).** Nieuwe module voor het
koppelingskader en de inbox "Binnengekomen verkopen". *Eigenaar/directeur* mag instellen,
autoriseren en verwijderen (L,S,V); *boekhouder* mag ophalen, beoordelen en verwerken (L,S);
*medewerker verkoop* mag de inbox inzien zonder kostengegevens (L); *accountant* en *auditor*
mogen de inbox en het aansluitingsoverzicht inzien (L); *medewerker uren* heeft geen toegang. De
*lezer/adviseur* ziet alleen het aansluitingsoverzicht als rapport (H2) via *Rapportage* en heeft
daarom geen recht op deze module. De rol *verkoop* ziet geen kostenregels; de app filtert die uit de
inbox (zie `crates/boekhoud-app/src/verkoopkanaal.rs`). Bij de samenvoeging met de rol *Boekhouder (extern)* (22-10-2026, PR #279) kreeg die rol hier hetzelfde maximum als de *accountant* (L), en valt *Koppelingen* in categorie C1 *Verkoop en facturen* van `data/rechten/categorieen-extern.csv` (de inbox "Binnengekomen verkopen"); de koppeling van de externe partij bepaalt het werkelijke recht (§4.4). Het instellen en autoriseren van een verkoopkanaal (S, V) blijft voorbehouden aan de interne rollen. Dit is een keuze van de regisseur bij de samenvoeging, nog niet bevestigd door de operator.


**Digitaal dossier (14-11-2026, besluit operator SEC-CLOUD-3, `docs/BESLUITEN.md`).** Het digitaal dossier in de cloud
([`DIGITAAL-DOSSIER-FO.md`](DIGITAAL-DOSSIER-FO.md) §4) is een eigen module en gebruikt niet langer *Boekhouding — Boeken*
als plaatsvervanger. Lezen, schrijven en verwijderen voor eigenaar, boekhouder, accountant en boekhouder (extern); alleen
lezen voor de auditor; niets voor lezer, verkoop, uren en salarisadministratie (minimale rechten: klantdocumenten kunnen
ID-bewijzen, loonstroken en contracten bevatten). Geen *A*: het versturen naar de klant valt onder *S*. Geen
salarismodule. Sleutel `digitaal_dossier`; externe categorie C14 *Documenten en scaninbox* (`docs/ACCOUNTANT-BOEKHOUDER-FO.md`
§7.1 noemt daar "Documenten/dossier"). De cloud-API toetst de cel per handeling: lezen voor de lijst, het dossier, downloads
en de meldingsmail; schrijven voor aanmaken, wijzigen, versturen, uitnodigen, links intrekken, uploaden en als gezien
markeren; verwijderen voor een dossier, een bestand of een aanlevering.

**Projecten — Uren goedkeuren (AUDIT-ONAF-R11-B, 21-11-2026).** De cellen blijven ongewijzigd. Daarbovenop geldt de
vier-ogenregel zonder uitzondering: wie een urenregel invoerde of het laatst corrigeerde, beoordeelt haar niet (ook de
eigenaar niet); de opslag weigert dat in dezelfde transactie. R11-B punt 7 noemt "schrijfrecht op Projecten"; omdat
PROJECT-7 de rol *Uren* bewust uitsluit van goedkeuren, geldt standaard de strakkere regel (deze module). Sinds
AUDIT-ONAF-R11-C punt 4 (migratie 447) is dat een **instelling per administratie**: *Projecten — Uren goedkeuren*
(standaard) of schrijfrecht op *Projecten*; met de tweede keuze mag ook een rol met *S* of *S\** op *Projecten* (zoals
*Uren*) andermans regels beoordelen, nooit de eigen. De instelling, de urengrens en de andere instellingen van de
urenbeoordeling vragen *S* op deze module. De inkoopinstellingen van R10-C (grondslag van de drempel, selectie voor de
leveranciersscore) vragen *S* op *Instellingen — Inkoopgoedkeuring*; de leveranciersscore lezen vraagt *L* op *Inkoop —
Facturen*. De cellen blijven ongewijzigd. **Teamleider en Directie** zijn sinds AUDIT-ONAF-R10-D (21-11-2026) geen
vaste rollen maar vooraf aangemaakte **eigen rollen** (§10). De goedkeuring van inkooporders vraagt *L* op *Inkoop —
Facturen* (overzicht), *S* op *Inkoop — Facturen* (aanvragen en besluiten) en *S* op *Instellingen —
Inkoopgoedkeuring* (regels); er is geen aparte module *Inkoop — Goedkeuren*.

**Contracten en HR (09-11-2026, besluit operator HR-V2, vastgelegd door de regisseur in `docs/BESLUITEN.md`).** Twee eigen gebieden in plaats van gebruik van bestaande modules.
*Contracten* (voorheen onder *Relatiebeheer*) heeft dezelfde cellen als *Relatiebeheer* (`L,S,V` voor eigenaar, boekhouder, accountant en
boekhouder (extern); verkoop `L,S`; lezer `L`), zodat bestaande gebruikers niets kwijtraken; een indexatie die ook het abonnement bijwerkt
vraagt daarnaast *S* op *Verkoop — Facturen*. *HR* (voorheen onder *Salaris — Medewerkers*: verlof, aanvragen, ziekmelding, verzuim,
afwezigheid, regeling, uitbetaling bij uitdienst) heeft dezelfde cellen als *Salaris — Medewerkers*, met één bewuste uitbreiding:
de rol *Salarisadministratie* krijgt ook *V*, omdat zij de verzuimgegevens na de bewaartermijn moet kunnen verwijderen (AVG). Het
goedkeuren van verlof is een eigen recht, *HR — Verlof goedkeuren* (alleen *S*; patroon van *Projecten — Uren goedkeuren* en
*Inkoop — Declaraties goedkeuren*; de matrix kent geen vijfde handeling). Beide HR-modules zijn **salarismodules**
(`Module::is_salaris`): ook hier geldt `salaris_bevoegd` (verzuimgegevens zijn gegevens over gezondheid, AVG art. 9) en de stap-omhoog van
SB-5. Externe categorieën: *Contracten* C2 (zoals Relatiebeheer), *HR* en *HR — Verlof goedkeuren* C15. De vier-ogenregel blijft gelden: wie een
aanvraag invoerde beslist er niet zelf over (de eigenaar uitgezonderd), en een medewerker die aan een gebruiker is gekoppeld beslist nooit over
zijn eigen verlof.

**Betaalpakket (15-11-2026, besluit BETAAL-V3).** *Bank — Betaalpakket* is de rechtenmodule van de betaalrun, de
SEPA-incasso en de machtigingen (en later de betaallink). `L` geeft het overzicht en het voorstel, `S` de keuze van het
bestandsformaat per rekening en het vastleggen of intrekken van machtigingen, `A` het goedkeuren van een run of batch en
het laten vervallen en vrijgeven. Daarnaast blijven *Inkoop — Betalingen* (betaalrun), de debiteuren (incasso),
*Relatiebeheer* (machtigingen) en *Bank — Mutaties* nodig (strengste regel). De accountant en de externe boekhouder
(`L,S`) maken dus wel een voorstel maar keuren niet goed; de rol Salarisadministratie (`L,S,A`) komt zonder inkoop- of
debiteurenrecht niet bij betaalrun of incasso (SB-36) en houdt het betaalbestand nettolonen (SB-4). De matrix zelf is
niet gewijzigd.

**Salaris (21-10-2026, SAL-012, besluit SB-4; `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §5).** Vijf modules: *Salaris — Medewerkers*, *Verloning*, *Loonaangifte*, *Instellingen* en *Rapporten*, en de rol *Salarisadministratie* (laatste kolom van de matrix). De boekhouder krijgt standaard toegang. Buiten salaris heeft de rol *Salarisadministratie* alleen *Bank — Betaalpakket* `L,S,A` (betaalbestand nettolonen en afdracht) en *Dashboard* `L*` (alleen de salariskaart); of zij de loonjournaalpost in het grootboek mag zien, beslist de eigenaar per gebruiker (tot het fijnmazige RBAC, RBAC-1: nee). *V* bij *Medewerkers* betekent alleen: een medewerker die nooit verloond is verwijderen. Lezer en auditor zien geen persoonsgegevens van medewerkers; in de gewone rapportage zien zij wel de totalen van de loonjournaalpost.

**Huisstijl en loonstrook (21-11-2026, besluit SJ-LOON-2; `docs/BESLUITEN.md`).** De huisstijl, inclusief de indeling van de loonstrook (`loonstrook` in de layout), valt onder *Instellingen — Bedrijf*, niet onder een salarismodule. De indeling bevat geen bedragen of persoonsgegevens en de onderdelen die art. 7:626 BW vereist kunnen niet worden verborgen. Gevolg: een boekhouder zonder `salaris_bevoegd` kan de indeling wijzigen; de rol *Salarisadministratie* (geen recht op *Instellingen — Bedrijf*) kan dat niet.

*Salarisbevoegdheid (ontwerp §5.2).* Naast de rol geldt per toewijzing de vlag `salaris_bevoegd`, die **alleen de eigenaar** toekent. Hij **beperkt** en breidt nooit uit: zonder `salaris_bevoegd` heeft een gebruiker in de vijf salarismodules geen enkel recht, ook niet als de rol dat recht in de matrix heeft; met de vlag geldt precies de matrix. De **eigenaar** is uitgezonderd (hij kent de vlag toe en de lokale gebruiker van de desktop is eigenaar). In de kern: `Rechtenmatrix::salaris_rechten` en `Toegangsregister::controleer_salaris` (weigering `GeenSalarisBevoegdheid`). `Toegangsregister::controleer` en `Rechtenmatrix::rechten` kennen de vlag niet en **falen daarom gesloten** voor de vijf salarismodules: `controleer` weigert altijd (weigering `SalarisAlleenViaSalariscontrole`, ook voor de eigenaar) en `rechten` geeft geen enkel recht; alleen `controleer_salaris` en `salaris_rechten` geven toegang (review B2, 21-10-2026). De kolom op de toewijzing en de rol in de database-`CHECK` komen met migratie 053 (SAL-010/SAL-011); tot dan kan de rol niet worden opgeslagen.

*Auditregels en tweede stap (ontwerp §5.2, §10.10, §18.2, §18.4; `crates/boekhoud-core/src/salaris_toegang.rs`).* Vijftien salarishandelingen krijgen een auditregel met een vaste code (`salaris_…`); elke weigering krijgt de auditregel `geweigerd`. In een auditomschrijving staan alleen handeling, medewerker-id, veldnamen en reden; nooit een naam, BSN of waarde. Voor BSN, identiteits- en verblijfsdocument en verzuimvelden wordt bij een wijziging geen oude of nieuwe waarde bewaard, alleen "gewijzigd"; een waarde die op een BSN lijkt (negen cijfers, ook met punten, spaties of streepjes ertussen, elfproef) wordt in elk veld afgeschermd; een veld is gevoelig als een deel van de naam (tussen `_`) een gevoelige stam bevat, of het deel `id` niet als laatste deel heeft (dus `partner_bsn` en `document_id_nummer` wel, `medewerker_id` niet) en een reden met een BSN wordt geweigerd. Verse TOTP-code bij het openen van salaris (besluit SB-5): alleen als tweestapsverificatie aan staat en de instelling van de administratie aan staat (standaard aan), één keer per sessie van minder dan 15 minuten; na afloop, of bij een klok die terugloopt, opnieuw. De scherm- en opslaglaag volgen later.

**De ster geldt voor de hele cel; "alleen eigen" op *Projecten* (02-12-2026, RECHT-EIGEN-1 en RECHT-EIGEN-2 herzien).** Een `*` in een cel beperkt **elke** handeling van die cel tot eigen gegevens, ook als de ster achter één letter staat: bij `L,S*` meldt de rekenkern (`boekhoud_core::toegang`) "alleen eigen" voor lezen én schrijven. Wat dat per module betekent, bepaalt de use-case. Voor *Projecten* (rol *uren*): lezen blijft volledig (anders kan de rol geen uren vastleggen of corrigeren); schrijven is beperkt tot urenregels: een nieuwe regel, een regel die de gebruiker zelf invoerde of het laatst corrigeerde, en de correctie van een **afgekeurde** regel van een ander (AUDIT-ONAF-R11-B punt 8). Een open of goedgekeurde regel van een ander wijzigen, een regel van een ander verwijderen, en het project, de status, kosten, mijlpalen en factureren worden geweigerd met een auditregel. In de resourceplanning legt de rol alleen de capaciteit, competenties en inschattingen vast van de medewerker die via `medewerker_gebruiker` aan de gebruiker is gekoppeld en ziet zij alleen die medewerker. Uitwerking van de bouwagent; de operator kan anders beslissen (`docs/BESLUITEN.md`).

**Vpb-voorbereiding en werkkostenregeling (08-11-2026, taak VPB-WKR, besluit VPB-WKR-2).** Geen eigen module: lezen en exporteren vraagt *L* op *Rapportage*; invoer (jaar, beginverlies, voorlopige aanslag, loonsom, WKR-post) bewaren vraagt *S* op *Jaarrekening* met een auditregel; het WKR-eindheffingsconcept vraagt daarnaast *S* op *Boekhouding — Boeken*. Alleen een WKR-post kan worden verwijderd; overige invoer niet (bewaarplicht).

**Fiscale winstberekening (21-10-2026, MVP-taak 24, besluit D-F2053).** Geen eigen module: lezen en exporteren vraagt *L* op *Rapportage* (en wordt geweigerd bij "alleen eigen afdeling"); antwoorden, invoer en rekeningmarkeringen bewaren vraagt *S* op *Jaarrekening* en schrijft een auditregel; het memoriaalconcept *last Vpb* maken vraagt daarnaast *S* op *Boekhouding — Boeken*. Er is geen *V*: invoer wordt nooit verwijderd (bewaarplicht).

**ANBI en SBBI, fiscale positie en register van uitkeringen (21-11-2026, SV-6 en SV-9, besluit SV6-4).** Geen eigen module: lezen vraagt *L* op *Rapportage*; de ANBI-status vastleggen vraagt *S* op *Instellingen — Bedrijf*; een markering van de publicatielijst, een winstopgave voor het Vpb-signaal en een uitkering in het register vragen *S* op *Jaarrekening*, elk met een auditregel. Alleen een winstopgave en een markering kunnen worden verwijderd of ingetrokken; de ANBI-instelling en een uitkering in het register nooit (bewaarplicht). Het register van uitkeringen bestaat alleen voor een stichting.

**Dividendwizard bv (21-10-2026, besluit R4-7 en R4-7b).** Geen eigen module: het overzicht en het voorstel vragen *L* op *Boekhouding — Boeken*; een dividend vastleggen, een stap als memoriaalconcept zetten, een verdwenen concept opnieuw maken en een dividend intrekken vragen *S* op *Boekhouding — Boeken* (elke stap is een memoriaalconcept); de boekingsmethode (vier stappen of netto op 2310) vastleggen vraagt *S* op *Instellingen — Bedrijf*. Er is geen *V*: een dividendtraject wordt nooit verwijderd, alleen ingetrokken zolang geen stap geboekt is (bewaarplicht).

**DGA-rekening-courant en salarisrecht (21-11-2026, besluit DGA-RC-SALARIS-1; `controle_fiscaal.rs`, `dga_rekening_courant`).** Het overzicht met het verloop en de vergelijking met de drempel vraagt *L* op *Boekhouding — Boeken* én *L* op *Salaris — Verloning*; voor die salarismodule geldt daarbij de salarisbevoegdheid hierboven. Het optionele *L* op *Instellingen — Bedrijf* is geen voorwaarde: zonder dat recht wordt de schuld niet aan één aandeelhouder toegerekend. *Autobijtelling* (`auto_bijtelling_signalen`) vraagt daarnaast *L* op *Salaris — Medewerkers*. Het DGA-loon (`dga_loon_signalen`) vraagt alleen *L* op *Salaris — Verloning*, de eigen module, en krijgt daarom geen aparte regel. Alle drie zijn alleen-lezen; er is geen *S* of *V*.

**Balansdossier (20-11-2026, F20-02, besluit BALDOS-12; gebouwd 21-11-2026).** Geen eigen module: lezen vraagt *L* op
*Boekhouding — Perioden afsluiten*; regels schrijven, onderbouwen, terugnemen, akkoord geven en heropenen vragen *S*. De
vier-ogenregel is geen recht maar een regel op identiteit: wie aan de onderbouwing meewerkte, geeft geen akkoord (BALDOS-6).
Een rol die alleen de eigen afdeling ziet, krijgt het overzicht niet (zelfde uitgangspunt als de proefbalans). De telling van
9 rollen × 72 modules verandert niet.

**Boekhouding — Vennoten (20-10-2026, MVP-taak 6, besluit R2-VOF-OP10 variant A).** Vennoten, verdeelsleutel (met voorafverdeling) en kapitaalverloop van een vof (`docs/VOF-FUNCTIONEEL-ONTWERP.md` §11). *L* = vennoten, sleutels en kapitaalverloop zien; *S* = vennoot toevoegen of wijzigen en de sleutel bewaren en vaststellen. Lezer en auditor hebben *L* (besluit R2-VOF-OP6: zoals de balans). Daarnaast geldt: een verdeling of privé-overboeking voorstellen vraagt ook *L* op *Boekhouding — Perioden afsluiten*; boeken of corrigeren vraagt *S* op *Boekhouding — Perioden afsluiten* **én** *S* op *Boekhouding — Boeken*; het kapitaalverloop vraagt ook *L* op *Rapportage*. Er is geen *V*: een vennoot of sleutel wordt nooit verwijderd (bewaarplicht).

**Boekhouding - Beleggingen (24-10-2026, besluit BELEG-1).** Posities in aandelen, ETF's, obligaties, crypto en valuta, hun koersen en de koersbroninstellingen (`FUNCTIONEEL-DESIGN.md` §5.21). *L* = posities, waardering en koersbronnen zien; *S* = een positie, een handmatige koers of een koersbroninstelling bewaren en de koersen verversen (verversen schrijft een nieuwe waarneming); *V* = een positie verwijderen. Een API-sleutel bewaren of verwijderen vraagt *S*; de sleutel zelf gaat nooit naar de client. Lezer en auditor hebben *L*, zoals bij de balans. De module boekt niet en raakt `1770` of box 3 niet aan.
**Uitbreidingen (22-10-2026, besluit PLG-B7; `docs/UITBREIDINGEN-FO.md` §7.6).** Vier modules voor het
uitbreidingssysteem (ontworpen, niet gebouwd). *Uitbreidingen — Gebruiken*: panelen zien en een uitvoering handmatig
starten; het starten is daarnaast begrensd door de eigen rol van de startende gebruiker (FO §7.4), zodat een lezer of
auditor alleen leesuitvoeringen kan starten. *Uitbreidingen — Beheren*: installeren, rechten verlenen en intrekken,
verwijderen; alleen de eigenaar, omdat het verlenen van rechten aan code van derden en het openen van
netwerkbestemmingen een beveiligingsbesluit voor de hele administratie is (vergelijkbaar met *Integraties*).
*Uitbreidingen — Revisies terugdraaien*: het revisiejournaal inzien en terugdraaien (FO §8); dit omvat ook de revisies
van schrijvende aanroepen van MCP-clients, die als installaties in hetzelfde journaal staan (besluit PLG-B19, FO §12.6). Het omvat ook het **connectorlogboek** van MCP-connectoren (`docs/MCP-CONNECTOREN-FO.md` §11 en §13; MCPC-4): *L*
is het logboek inzien; elke opvraging komt in het auditlog en een externe rol ziet het alleen binnen een actieve
koppeling (C16, hoogstens *L*). Het terugdraaien van een door een mens goedgekeurde en geboekte post (`boeking-na-akkoord`) vraagt daarnaast *S* op *Boekhouding — Boeken*.
In de app (winkel, PLT-PORT-9, 16-11-2026; `crates/boekhoud-app/src/uitbreidingen/`): de winkel, de detailpagina, het
toestemmingsscherm, de lijst *Geïnstalleerd* en handmatig starten vragen *L* op *Gebruiken*; installeren, bijwerken,
uitschakelen, inschakelen en de ontwikkelaarsmodus *S* op *Beheren*; verwijderen *V* op *Beheren*. Een uitbreiding met
niveau *Gecontroleerd* installeert alleen de rol *Eigenaar/directeur*. Installeren of bijwerken met een recht van
gevarenklasse *Hoog* vraagt met de TOTP-grendel aan een verse code (handeling `uitbreiding_hoog`, besluit PLT-B9). De
afbeelding van de rechten van een uitbreiding op deze modules (PLG-B7) is nog niet besloten (`ONBEKEND`): zonder regel
wordt een recht bij het uitvoeren geweigerd. *Afwijking van het FO gemeld:* PLUGINPLATFORM-FO §7.1 noemt de winkel
zichtbaar voor "elke ingelogde gebruiker", maar de matrix geeft *Medewerker uren* en *Salarisadministratie* geen *L* op
*Gebruiken*; de app volgt de matrix (strengste regel).
*AI — Externe AI-clients*:
*L* = de MCP-toegang en de clients bekijken; *S* = de toegang aanzetten, een client koppelen, toestemmingen wijzigen en een sessie verlengen; *V* = de toegang uitzetten, een client intrekken, een sessie sluiten en de koppelingen wissen. Alleen de eigenaar heeft L,S,V. In een gearchiveerde administratie blijven *V*-handelingen mogelijk, *S*-handelingen niet. Extern: *Gebruiken* en *Revisies terugdraaien* vallen in C16 *Instellingen* met hoogstens *L*; *Beheren* en *Externe AI-clients* zijn nooit extern.

**Partneraanbiedingen (20-10-2026, T13).** Partnertips zijn geen beheer: de app toont hoogstens één tip en de beoordeling gebeurt lokaal. Alleen de vier interne rollen (*Eigenaar/directeur*, *Boekhouder*, *Medewerker verkoop*, *Medewerker uren*) hebben *L*; *Accountant (extern)*, *Lezer/adviseur* en *Auditor (extern)* hebben geen recht, ook niet via het accountantportaal (`FUNCTIONEEL-DESIGN.md` §5.17 P7). De controle loopt via de matrix, niet via de interface.

**Cloudaccount (25-11-2026, CLOUDKAART-RECHT-1).** Aanmelden en afmelden van de desktop bij de cloud (kaart *Cloudaccount* op *Instellingen → Cloudbinding* en *Instellingen → Cloudaccount*) vallen onder *Instellingen — Gebruikers* **S**, met de regel van het installatiebeheer: S in elke administratie van de gebruiker en nooit een demoprofiel. Zonder S toont de kaart de stand alleen lezen. Een annulering van een lopende aanmelding en afmelden op slot zijn alleen inperken en vragen geen recht.

**Instellingen — Gekoppelde apparaten (18-10-2026, ADR-0016).** Een gekoppelde telefoon leest de kerncijfers en zet scans in de inbox van de administraties waarvoor zij is gekoppeld. Wie koppelt, geeft dus een extern apparaat toegang; daarom is dit een eigen module. *L* = de lijst met gekoppelde telefoons zien; *S* = een koppelcode openen, een telefoon koppelen (per gekozen administratie) en een telefoon intrekken. Intrekken is een statuswijziging (de rij blijft voor het auditspoor), geen verwijdering, dus er is geen *V*. Eigenaar en boekhouder krijgen L,S (een boekhouder moet een verloren telefoon kunnen intrekken); de accountant alleen L; verkoop, uren, lezer en auditor niets. Koppelen vraagt S in **elke** gekozen administratie; intrekken vraagt S in elke administratie waartoe de telefoon toegang heeft. Een gekoppelde telefoon handelt namens de gebruiker die hem koppelde en ziet nooit meer dan die gebruiker: de kerncijfers gaan door dezelfde controle als het dashboard (zie hieronder) en een scan door *Inkoop — Kosten/bonnen* (S). De inbox op de computer lezen vraagt L op *Inkoop — Facturen* én *Inkoop — Kosten/bonnen* (de soort is nog niet gekozen); openen en verwijderen vraagt daar S. In een gearchiveerde administratie blijft intrekken mogelijk (net als het beheer van *Instellingen — Gebruikers*); koppelen niet.

**Intern gesprek over een bron (29-11-2026, BRON-GESPREK-1, `docs/BRONNENFORUM-FO.md` §8a.2).** Geen eigen module: lezen vraagt *L* en schrijven (nieuw gesprek, reageren, oplossen, heropenen, wissen) *S* op *Rapportage — Annotaties*; aan- of uitzetten per administratie vraagt *S* op *Instellingen — Bedrijf*. Een gesprek met zichtbaarheid *alleen ik* ziet en beschrijft alleen de maker; een bericht wissen (grafsteen) kan alleen de schrijver. Gevolg volgens de matrix: de auditor en de salarisadministratie zien het gesprek niet; de lezer leest alleen. Elke schrijfactie krijgt een auditregel zonder de berichttekst.

**Controle-analyses op het grootboek (21-11-2026, F20-03, besluiten CTRL-9 en CTRL-17).** Geen eigen module: lezen vraagt *L* op *Rapportage* én *L* op *Boekhouding — Boeken* en wordt geweigerd bij "alleen eigen gegevens" (de analyse gaat over de hele administratie); dat leesrecht geldt ook voor het beoordelen en het wijzigen van de drempels. Een bevinding beoordelen vraagt daarnaast *S* op *Rapportage — Annotaties* en schrijft een auditregel; de drempels wijzigen vraagt daarnaast *S* op *Instellingen — Bedrijf* en schrijft een auditregel. Er is geen *V*: een beoordeling wordt nooit gewijzigd of verwijderd (controlespoor). Gevolg volgens de matrix: eigenaar, boekhouder, accountant en externe boekhouder lezen en beoordelen (accountant en externe boekhouder binnen hun koppeling), eigenaar, boekhouder en externe boekhouder (binnen de maatwerkrechten van de koppeling) wijzigen ook de drempels; de lezer leest alleen; de auditor leest maar heeft op *Rapportage — Annotaties* geen recht en beoordeelt dus niet; verkoop en uren hebben geen leesrecht op *Boekhouding — Boeken* en zien de pagina niet. Het lezen krijgt geen auditregel per bezoek.

**Kerncijfers op het dashboard en de telefoon (25-10-2026, F3100, besluit IKWIL-1).** *Dashboard* (L) alleen is niet genoeg voor de cijfers: *resultaat deze maand* vraagt ook *Rapportage* L, *aantal boekingen* en de *proefbalanstotalen* vragen *Boekhouding — Boeken* L, en het *aantal rekeningen* vraagt *Boekhouding — Rekeningschema* L. Omdat het totalen over de hele administratie zijn, krijgt een rol met "alleen eigen gegevens" (*L\**) op *Dashboard* of op die module ze niet. Zonder recht berekent de kern het cijfer niet en stuurt hij `null`; de schermen tonen het dan niet (geen 0, geen "nog geen mutaties"). Hetzelfde geldt voor de ouderdomskaarten en de btw-stand (V097, F219).

**Meldingsbeleid en externe partijen (22-10-2026, DS-accountant-8).** In `data/rechten/categorieen-extern.csv` is
*Instellingen - Meldingsbeleid* **nooit extern**, net als *Meldingscentrum*: het beleid van de klant beheren hoort
niet bij de werkzaamheden van een externe accountant of boekhouder. De *L* van de accountant in de tabel hierboven is
het maximum; de koppeling geeft hem die niet. De meldingsdienst kiest ontvangers met de **effectieve** rechten
(matrix én maatwerk van de koppeling, F1216): een externe partij krijgt alleen meldingen over categorieën die de
klant met hem deelt.

**Implementatie:** `crates/boekhoud-core/src/toegang.rs`. Het vastleggen van auditgebeurtenissen
(tijdstip, IP, apparaat; §6) en het bewaren van koppelingen gebeurt in de opslaglaag
(`crates/boekhoud-infra`, `migrations/sqlite/001_basis.sql`): koppelingen worden bewaard en het
auditlog is in de database zelf onwijzigbaar (triggers).

### Bank: privérekeningen en het verwerken van mutaties (sprint 14, VOORTGANG F27/F28)

| Regel | Uitwerking |
|---|---|
| Privérekening | Een bankrekening draagt het kenmerk **privé**: bij het registreren en daarna te wijzigen met *Bank — Rekeningen* **S**; elke wijziging komt met oud → nieuw in het auditlog |
| Auditor en privérekeningen (§4.2) | Een auditor ziet een privérekening niet: niet in de lijst van bankrekeningen of op het dashboard, en haar mutaties en afschriften niet. Twee lagen: de opslag vraagt bij elke leesactie een expliciet leesbereik (`Bankzicht`; met `ZonderPrive` bestaat de rekening niet), en de applicatielaag weigert een directe vraag naar een privérekening met "geen toegang" en een auditregel `geweigerd` (entiteit `bankrekening`) |
| Andere rollen | Zien privérekeningen volgens §3 (*Bank — Rekeningen* / *Bank — Mutaties* **L**). Of ook een lezer of accountant privérekeningen moet missen, is niet vastgesteld (zie §7 punt 7) |
| Mutatie beoordelen | Bevestigen (ter controle → open), markeren als dubbel, opnieuw beoordelen: *Bank — Mutaties* **S**, met verplichte reden |
| Boeken, koppelen, ontkoppelen, terugdraaien | *Bank — Mutaties* **S** én *Boekhouding — Boeken* **S** (er ontstaat of verandert een verband met het grootboek); beide controles komen in het auditlog |
| Grootboekrekening van de bank instellen | *Bank — Rekeningen* **S** |
| Voorstellen | Lezen met *Bank — Mutaties* **L** en *Boekhouding — Boeken* **L**. Een voorstel (rekenregel op eerdere boekingen, geen AI) boekt nooit; alleen de knop "Boeken" doet dat (I6) |
| Interface (§5) | Knoppen zonder recht zijn niet zichtbaar; een lezer ziet de mutatie, de gekoppelde boeking en de melding dat zijn rol niet kan verwerken |

---

## 9. Samenwerkingslaag: accounts, kantoren en eigen rollen (24-10-2026)

Deze paragraaf geldt naast §1–§8 en verandert de zeven rollen van §3 **niet**. De lokale kern
blijft de matrix uit §3 gebruiken. De centrale samenwerkingslaag voegt daar een identiteits- en
verleningslaag aan toe; de volledige uitwerking staat in
[`docs/TOEGANG-EN-ROLLEN.md`](TOEGANG-EN-ROLLEN.md) (besluiten TOEGANG-1 t/m TOEGANG-5).

| Onderwerp | Regel |
|---|---|
| Account | Eén account per mens. Verplicht voor iedereen buiten de eigen organisatie: accountant, externe boekhouder, kantoorlid, auditor, adviseur en partner met toegang tot klantgegevens. Een local-only eigenaar mag accountloos blijven (ACCOUNT-1) |
| Authenticatie | Passkey eerst, wachtwoord als terugval, tweede factor (TOTP) **altijd** verplicht. Een passkeylogin gaat daarna door dezelfde TOTP-uitdaging. Gevoelige handelingen vragen een verse code (`2fa-vers`) |
| Kantoor | Een accountants-, boekhoud-, loon- of advieskantoor met leden en eigen rollen. Een lidmaatschap geeft **geen** toegang; toegang komt altijd uit een verlening per administratie |
| Plafond | De eigenaar geeft een kantoor een rol als plafond. Een lidverlening en een eigen rol blijven altijd binnen dat plafond; de effectieve acties zijn de doorsnede |
| Eigenaar | De eigenaar van de administratie blijft eigenaar. Een accountant of kantoor wordt dat nooit. De overname uit §4.1 geldt **niet** in de centrale laag; zij is als bevinding gemeld (O3 in `TOEGANG-EN-ROLLEN.md` §14) |
| Superuser | Elke administratie houdt minstens één actieve, **permanente** gebruiker met alle rechten. De systeemrol `eigenaar` heeft alle acties; een superuser mag die aan een ander geven en daarna de eigen verlening intrekken. De laatste kan niet worden ingetrokken en krijgt geen einddatum |
| Auditor | Een auditor krijgt een **einddatum van maximaal 90 dagen**, ook in de centrale laag. Zonder einddatum of boven het maximum weigert de dienst; de read-only rol blijft read-only |
| Eigen rollen | Een eigen rol hoort bij één kantoor, somt haar acties expliciet op, heeft nooit alle acties, bevat geen platformacties en is alleen bruikbaar binnen een plafond. Systeemrollen zijn onwijzigbaar |
| Standaardrol accountant-assistent | Afgeleid van de accountant, maar zonder indienen, deponeren, betalen, perioden afsluiten, instellingen, import/export, integraties, AI-beheer, IB-persoonsgegevens en partnertips. Bereidt voor; de eindverantwoordelijke accountant dient in |
| Acties | 128 acties in `data/rechten/acties.csv` (module × L/S/A/V), gegenereerd met `node tools/rechten/genereer.mjs`; de backend leest `database/data/{acties,rollen}.json` |
| Bewijs | `server/backend/tests/Feature/ToegangTest.php`, `SamenwerkingSchermenTest.php`, `PasskeyLoginResponseTest.php` en `WachtwoordHerstelTest.php`; de volledige backend-suite is op 24-10-2026 gedraaid |

---

## 10. Eigen rollen in de app (ROL-1, 29-10-2026)

Naast de vaste rollen uit §1 kan de lokale eigenaar **eigen rollen** maken in *Instellingen → Rollen en rechten*
(besluit ROL-1, `docs/BESLUITEN.md` §61; uitwerking [`EIGEN-ROLLEN-FO.md`](EIGEN-ROLLEN-FO.md)). Een eigen rol somt per
onderdeel de rechten L, S, A en V op en heeft hoogstens de rechten van de vaste rol **Boekhouder** zonder de
salarismodules; gebruikers beheren, deponeren bij de KvK, integraties, uitbreidingen beheren, externe AI-clients, het
meldingsbeleid wijzigen en koppelingen verwijderen blijven bij de eigenaar. De vaste rollen blijven onwijzigbaar.

Het onderdeel **Wtta — toelating vastleggen** (ROL-1d) is nieuw: het dekt elke Wtta-wijziging op een relatie (uitlener,
G-rekening, controle in het register). Daardoor kan de rol *Verkoop* de Wtta-waarschuwing bij een inkoopfactuur niet
meer stil maken; met een eigen rol kan de eigenaar dat recht wel geven.

**Teamleider en Directie (AUDIT-ONAF-R10-D, 21-11-2026).** De app maakt deze twee eigen rollen vooraf aan, met precies
de rechten van Boekhouder binnen het plafond (dus zonder *Instellingen — Inkoopgoedkeuring*). De eigenaar kan ze
wijzigen, toekennen en (als geen goedkeuringsregel ze noemt en niemand ze heeft) verwijderen. Een stap van een
goedkeuringsregel voor inkooporders kan naar zo'n rol verwijzen; goedkeuren vraagt daarbij altijd ook *S* op *Inkoop —
Facturen*, en de aanvrager keurt nooit zelf goed (`BEDRIJFSVOERING-FO.md` §2.4).

Deze eigen rollen staan los van de eigen rollen van een kantoor in de centrale backend (§9, `TOEGANG-EN-ROLLEN.md`).


## 11. Rechten per kanaal (RBAC-KANAAL-1, 03-11-2026) — `ONTWERP`

Besluit RBAC-KANAAL-1 (`docs/BESLUITEN.md` §73): rechten kunnen per kanaal verschillen (desktop of browser); de server
dwingt de beperking af en de desktop kan haar niet omzeilen. Het voorstel staat in
[`SYNC-ACCOUNT-ONTWERP.md`](SYNC-ACCOUNT-ONTWERP.md) §10: een **kanaalplafond** per categorie als extra doorsnede op de
matrix van §3 (het kan alleen beperken), standaardwaarden per rol, instelling door de eigenaar met een verse tweede
factor en een auditregel. De matrix van §3 krijgt geen extra kolommen. Niets hiervan is gebouwd of besloten; vandaag
geldt alleen dat de cloud-API het browserkanaal alleen-lezend houdt tot CLOUDPOORT-2 (`crates/boekhoud-cloud-api/src/kanaal.rs`).

## 12. Lidmaatschap en hersteld apparaat bij één identiteit (ACCOUNT-14, 20-11-2026) — `ONTWERP`

Besluiten ACCOUNT-17, ACCOUNT-19 en ACCOUNT-20 (`docs/BESLUITEN.md`, sectie *Eén identiteit voor Hub, cloud en kennisbank*; uitwerking in [`CENTRALE-INLOG-ONTWERP.md`](CENTRALE-INLOG-ONTWERP.md) §6.7 en §16). Niets hiervan is gebouwd; de matrix van §3 verandert niet.

| Onderwerp | Regel volgens het besluit |
|---|---|
| Lid aanvaardt | Een nieuw lid van een werkomgeving heeft pas rechten nadat het toegevoegde account het lidmaatschap heeft aanvaard (status `uitgenodigd` geeft geen rechten), met een verzoek ondertekend door een eigen apparaat (ACCOUNT-19) |
| Lid verlaat | Een lid kan de werkomgeving zelf verlaten, behalve de laatste beheerder |
| Hersteld apparaat | Een apparaat dat via een andere beheerder is hersteld (ACCOUNT-17) heeft bereik `werkomgeving` en mag geen ledenbeheer doen, niets archiveren en geen administratie wijzigen; de minimumtermijn van het lidmaatschap is 7 dagen, gerekend vanaf het aanvaarden (ACCOUNT-20) |

**S&O-administratie (WBSO, 21-11-2026, WBSO-9 en WBSO-11).** Geen eigen module. Lezen vraagt *Projecten* (L); uren, correcties,
kosten en S&O-projecten vragen *Projecten* (S); een verklaring vastleggen of laten vervallen, een maand afsluiten en de termijn
instellen vragen *Projecten — Uren goedkeuren* (S). De pagina toont namen van medewerkers, geen bsn of loon. De rol *Uren* (`S*`,
alleen eigen gegevens) schrijft, wijzigt en corrigeert alleen de S&O-uren van de medewerker die aan de ingelogde gebruiker is
gekoppeld (koppeling `medewerker_gebruiker` van *HR*, migratie 305) en ziet bij lezen alleen die uren, zonder kosten of
toegekende bedragen; zonder koppeling, voor een ander, bij overnemen en voor S&O-projecten en kosten weigert de app met uitleg en
een auditregel (WBSO-15; `boekhoud_app::wbso`, test `de_rol_uren_schrijft_en_ziet_alleen_de_uren_van_de_gekoppelde_medewerker`).
De tabel verandert niet.

**Giften en donateurs (SV-4, besluit SV-G1, 21-11-2026).** Geen eigen module; de rechten volgen *Relatiebeheer*. Lezen van giften, periodieke overeenkomsten en het jaaroverzicht vraagt *Relatiebeheer* (L). Een gift of overeenkomst vastleggen of wijzigen en een transactienummer uitgeven vraagt *Relatiebeheer* (S). Een gift of overeenkomst zonder giften verwijderen vraagt *Relatiebeheer* (V); een overeenkomst met giften is niet te verwijderen, alleen te beëindigen. Elke schrijfactie schrijft één auditregel (`gift`, `periodieke_gift`). Staat de vlag *bijzondere persoonsgegevens* van de ledenadministratie aan, dan verbergt de MCP-poort elke gever, zoals een lid (AVG art. 9). De tabel van §3 verandert niet.

**Leden en contributie (SV-3, besluit SV-28, 21-11-2026).** Geen eigen module; de rechten volgen *Relatiebeheer*. Het overzicht van leden, lidsoorten en ledenverloop vraagt *Relatiebeheer* (L). Inrichten, een lidsoort of bedrag vastleggen en een lid toevoegen of wijzigen vraagt *Relatiebeheer* (S). Een ongebruikt bedrag of een lidmaatschap zonder contributie verwijderen vraagt *Relatiebeheer* (V). De contributiestand per lid zien vraagt daarnaast *Verkoop — Facturen* (L); de machtiging per lid zien vraagt daarnaast *Bank — Betaalpakket* (L). Een contributieronde voorstellen vraagt *Verkoop — Facturen* (L) én *Relatiebeheer* (L); de ronde uitvoeren (conceptfacturen) vraagt *Verkoop — Facturen* (S) én *Relatiebeheer* (L). Elke schrijfactie schrijft één auditregel (`ledeninstelling`, `lidsoort`, `lidmaatschap`, `lidnummer`). De tabel van §3 verandert niet.

## 13. Uitbreidingen: rechtenafbeelding (BESL-RECHT-1 t/m BESL-RECHT-12, 23-11-2026)

Besloten door de operator op 23-11-2026 (`docs/BESLUITEN.md`, sectie *Rechtenafbeelding en productiedomein van
uitbreidingen*). Een recht van een uitbreiding (`docs/UITBREIDINGEN-FO.md` §6.2, §7.4) wordt alleen effectief als de rol
van de gebruiker **elk** paar (module, handeling) van zijn regel heeft; meerdere paren gelden samen (doorsnede). Een recht
zonder regel wordt altijd geweigerd (faalt gesloten). De gebundelde bron is `data/uitbreidingen/rechtenafbeelding.json`;
de test `de_rechtenafbeelding_in_de_matrix_is_gelijk_aan_het_gebundelde_bestand` in `crates/boekhoud-app/src/uitbreidingen/config.rs`
faalt zodra deze tabel en het bestand verschillen (BESL-RECHT-3). Wijzig daarom altijd beide.

- *Voorstellen* telt als S op dezelfde module als *schrijven* (BESL-RECHT-6); het verschil (concept of revisie) zit in de host.
- *Facturen* is gesplitst in `verkoopfacturen` en `inkoopfacturen` (BESL-RECHT-5); `facturen:…` bestaat niet meer.
- Gebeurtenisnamen zijn de mechanische omzetting van `docs/API-ONTWERP.md` §5 (punt en underscore worden een streepje; BESL-RECHT-10).
- Geen regels voor `scherm:<plaats>`: eerst de plaatsen met Google Stitch ontwerpen, daarna per plaats één regel
  *Uitbreidingen — Gebruiken* (L) (BESL-RECHT-11). Tot dan wordt elk schermrecht geweigerd.
- Verboden rechten (`docs/UITBREIDINGEN-FO.md` §7.5), veldrechten (`velden:…`) en netwerkrechten (`netwerk:<host>`) krijgen
  bewust geen regel.

<!-- rechtenafbeelding:begin -->
| Recht | Module | Handeling |
|---|---|---|
| `relaties:lezen` | Relatiebeheer | L |
| `relaties:voorstellen` | Relatiebeheer | S |
| `relaties:schrijven` | Relatiebeheer | S |
| `verkoopkanaal:aanleveren` | Koppelingen | S |
| `betalingen:aanleveren` | Koppelingen | S |
| `verkoopfacturen:lezen` | Verkoop — Facturen | L |
| `inkoopfacturen:lezen` | Inkoop — Facturen | L |
| `verkoopfacturen:voorstellen` | Verkoop — Facturen | S |
| `inkoopfacturen:voorstellen` | Inkoop — Facturen | S |
| `boekingen:lezen` | Boekhouding — Boeken | L |
| `boekingen:voorstellen` | Boekhouding — Boeken | S |
| `rapportage:lezen` | Rapportage | L |
| `documenten:aanleveren` | Inkoop — Kosten/bonnen | S |
| `meldingen:plaatsen` | Meldingscentrum | S |
| `gebeurtenissen:boeking-aangemaakt` | Boekhouding — Boeken | L |
| `gebeurtenissen:boeking-gewijzigd` | Boekhouding — Boeken | L |
| `gebeurtenissen:factuur-verstuurd` | Verkoop — Facturen | L |
| `gebeurtenissen:factuur-betaald` | Verkoop — Facturen | L |
| `gebeurtenissen:debiteur-te-laat` | Debiteurenbeheer | L |
| `gebeurtenissen:btw-tijdvak-gesloten` | BTW — Overzicht | L |
| `gebeurtenissen:btw-aangifte-ingediend` | BTW — Overzicht | L |
| `gebeurtenissen:jaarrekening-gereed` | Jaarrekening | L |
| `gebeurtenissen:scan-herkend` | Inkoop — Facturen | L |
| `gebeurtenissen:scan-herkend` | Inkoop — Kosten/bonnen | L |
| `gebeurtenissen:import-voltooid` | Import & Migratie | L |
<!-- rechtenafbeelding:eind -->
