# ADR-0015 — Eén PHP-beheerpaneel voor alle servercode

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd (17-10-2026; antwoorden V1–V5 hieronder). Deelbesluit V4 vraagt nog een functioneel-ontwerphoofdstuk vóór er gebouwd wordt
**Datum:** 17-10-2026
**Betrokken:** operator (besluit in hoofdlijn, besluitenbord 17-10-2026), bouw (uitwerking)

## Context

Sinds 17-10-2026 staan er twee PHP-onderdelen in de repository:

| Onderdeel | Herkomst | Basis |
|---|---|---|
| `server/fiscale-feed/` | ADR-0011 | ondertekende fiscale feed en een zelftestpagina op de webhosting |
| `server/recommendations/` | PR #58 (Stitch, 17-10-2026) | REST-dienst voor partneraanbiedingen: campagnes, triggerregels, telemetrie. **Geen** ontwerp of ADR (`VOORTGANG.md` §4.9 F60) |

Daarnaast zit er een beheerpagina voor partnercampagnes, met noodstop en omzetrapportage, in de
**desktop-app** (`crates/boekhoud-app/src/partner.rs`, `PartnerbeheerPagina.tsx`; PR #60, F61). Die
staat alleen in het geheugen en is na een herstart weg.

`CLAUDE.md` §0.8 laat PHP **alleen** toe voor de centrale fiscale feed (ADR-0011). De
aanbevelingsdienst is daarmee in strijd.

De operator besliste op het besluitenbord van 17-10-2026:

- F60 (aanbevelingsdienst): "laten staan, markeren als 'niet in productie' en een ADR plus
  authenticatie als bouwtaak vastleggen". Opmerking: *"We have to combine all PHP backend code to a
  single admin panel."*
- F61 (partnerportaal): "anders" — dezelfde opmerking.
- F62 (rechtenmatrix *partnerbeheer*): meenemen in het besluit over het partnerportaal.

## Voorgesteld besluit

1. **Eén beheerpaneel.** Alle servercode in PHP komt onder één beheerpaneel op de webhosting uit
   ADR-0011:
   - het beheer en de zelftest van de fiscale feed;
   - het campagne- en triggerbeheer uit `server/recommendations`;
   - het partnerbeheer (campagnes, noodstop, rapportage), dat daarmee **uit de desktop-app** gaat.
2. **De boekhoudkern blijft lokaal.** Het paneel beheert alleen campagnes en publieke
   configuratie. Het is geen boekhouding en het slaat geen administratiegegevens van gebruikers op.
3. **Authenticatie is verplicht** op elk beheer-endpoint en elke beheerpagina, vóór het paneel op
   een hosting komt. Tot die tijd heeft `server/recommendations` de status **niet in productie**.
4. **Geen financiële gegevens van het apparaat zonder besluit.** Het `evaluate`-endpoint ontvangt
   in de huidige vorm omzet, banksaldo, aantal medewerkers en regio per bedrijf. Gegevens die het
   apparaat verlaten, vragen een apart privacybesluit (AVG, `FUNCTIONEEL-DESIGN.md` §3.7). Dat
   besluit staat bij de open vragen. Het eerlijke alternatief is dat de app de campagnes ophaalt en
   **lokaal** beoordeelt.
5. **Wijziging van `CLAUDE.md` §0.8** (beleidsvoorstel volgens Chapter 11, vraagt expliciete
   goedkeuring):
   - *Doel:* het besluit van de operator in de beleidsbron vastleggen.
   - *Aanleiding:* §0.8 staat PHP alleen toe voor de fiscale feed.
   - *Probleem:* er is nu tweede PHP-code zonder beleidsgrond.
   - *Voorgestelde tekst:* "PHP alleen voor de servercode op de webhosting: de centrale fiscale feed
     (ADR-0011) en het beheerpaneel (ADR-0015), PHP 8.1+ zonder framework, met PHPUnit. De app zelf
     blijft Rust/TypeScript."
   - *Voordeel:* één plek, één authenticatie en één hostingvorm.
   - *Nadeel:* er komt meer PHP om te onderhouden.
   - *Geraakt:* §0.2 en §0.8.
   - *Gedrag dat blijft:* de app zelf bevat geen PHP en de feed blijft ondertekend.

## Antwoorden van de operator (17-10-2026, besluitenbord)

| # | Besluit |
|---|---|
| V1 | Gebruikersnaam en wachtwoord met tweestapsverificatie (TOTP) in het paneel zelf |
| V2 | De app beoordeelt campagnes **lokaal**; de server krijgt **geen** bedrijfsgegevens. Het `evaluate`-endpoint van `server/recommendations` vervalt in deze vorm |
| V3 | Partnerbeheer gaat naar het paneel; de pagina, de desktopcommando's en de rol *partnerbeheer* verdwijnen uit de app |
| V4 | Ja, maar eerst een ontwerphoofdstuk (de operator levert de beschrijving). Tot er overeenkomsten zijn: uitgeschakeld en zonder echte merknamen |
| V5 | Zelfde hosting als de fiscale feed, met een eigen MySQL-database en een eigen subdomein |

De beleidswijziging van §5 is daarmee goedgekeurd en verwerkt in `CLAUDE.md` §0.8.

## Open vragen voor de operator (oorspronkelijk)

Deze vragen moeten beantwoord zijn voordat het ADR op *Geaccepteerd* gaat. Zonder antwoord wordt
er niets van gebouwd (G4).

| # | Vraag | Waarom het ertoe doet |
|---|---|---|
| V1 | Welke authenticatie gebruikt het paneel: wachtwoord met 2FA, HTTP-basic achter `.htaccess`, of iets anders? | §3.1: er mag geen beheer zonder authenticatie zijn |
| V2 | Mag de app financiële kenmerken (omzetklasse, regio, medewerkers) naar de server sturen, of beoordeelt de app de campagnes lokaal? | AVG en de local-first belofte (§0.1, §0.8) |
| V3 | Verdwijnt het partnerbeheer echt uit de desktop-app, en daarmee de rol *partnerbeheer* uit de rechtenmatrix? | F61/F62; de rol bestaat nu alleen voor die pagina |
| V4 | Zijn partneraanbiedingen in een boekhoudpakket een productkeuze? Er staan echte merknamen (Rabobank, Interpolis) als voorbeelddata in de code | Onafhankelijkheid en vertrouwen; een functioneel-ontwerphoofdstuk ontbreekt |
| V5 | Draait het paneel op dezelfde hosting als de feed (mijn.host, ADR-0011), met een eigen MySQL-database? | Kosten en de hostingvorm |

## Gevolgen

- **Positief:** één beheeromgeving en één authenticatie. De noodstop en de campagnes blijven
  bewaard, in plaats van in het geheugen van één desktop-installatie te staan.
- **Negatief:** meer PHP. De partnerpagina in de desktop-app en de bijbehorende commando's moeten
  verhuizen of verdwijnen. `server/recommendations` moet worden omgebouwd: authenticatie, geld als
  `DECIMAL`/string in plaats van `float`, en een eerlijke README.

## Alternatieven

| Alternatief | Waarom niet (voorlopig) |
|---|---|
| Twee losse PHP-diensten laten bestaan | De operator koos voor één paneel |
| Partnerbeheer in de desktop-app houden | Beheer van campagnes hoort niet bij de boekhouding van één gebruiker, en de huidige vorm bewaart niets |
| Alles verwijderen | Niet gekozen door de operator (F60: laten staan) |

## Gerelateerd

ADR-0011 (fiscale feed, hosting), ADR-0006 (database-per-praktijk), `VOORTGANG.md` §4.9 F60–F63,
`CLAUDE.md` §0.8 en §3.1.
