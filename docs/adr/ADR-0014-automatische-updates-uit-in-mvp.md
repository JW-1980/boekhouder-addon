# ADR-0014 — Automatische updates uitgeschakeld in de MVP (release 0.1); handmatig bijwerken

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 17-10-2026
**Betrokken:** operator, kernteam

## Context

Het besluit van de operator (16-10-2026, vastgelegd in `docs/RELEASE-MVP.md` R1–R9) is: release 0.1
is een **MVP en alleen een standalone Windows-app**, **zonder codeondertekening** en **zonder
automatische updater**. De app toont versie, bouwdatum en een downloadlink; de gebruiker werkt
handmatig bij.

ADR-0010 §1 besluit daarentegen "Windows-app: officiële Tauri-updater-plugin" en §2 een eigen
dynamische update-server waar die client tegen praat. In de gebouwde app is die plugin bewust
**niet** aanwezig. `AGENTS.md` D4 verbiedt een stille wijziging van een ADR: een afwijking is een
**nieuw ADR** dat het oude achterhaalt. Dit ADR doet dat en laat ADR-0010 voor het overige intact.

Gecontroleerd op 17-10-2026, in deze repository:

| Feit | Bewijs |
|---|---|
| De app bevat geen updater | `apps/desktop/src-tauri/src/over.rs` ("geen automatische updater"); `tests_over.rs` controleert dat er geen updater-plugin, geen `createUpdaterArtifacts` en geen updater-capability in de build zitten (test slaagt) |
| De beslisregels en de server bestaan en zijn getest | `crates/boekhoud-update`, `crates/boekhoud-updateserver`: **80 tests geslaagd**, clippy `-D warnings` en fmt schoon (zelf uitgevoerd, 17-10-2026) |
| Er is nog geen ondertekeningssleutel en geen publicatiekanaal | D1/D2 uitgesteld (`docs/RELEASE-MVP.md` §2b) |
| De server verifieert de handtekening van het manifest niet, maar geeft die ongewijzigd door | test `handtekening_gaat_onveranderd_door_de_server_heen` |
| Er is geen onderdeel dat `X-Installatie-Id` stuurt of `X-Update-Verplicht` leest | er is geen client; zie §5 van dit besluit |

## Besluit

1. **Release 0.1 heeft geen automatische updates.** Bijwerken is handmatig: de gebruiker downloadt
   de nieuwe installer en installeert die. De app vermeldt versie, bouwdatum en waar te downloaden.
2. **ADR-0010 §1 en §2 zijn voor release 0.1 niet van kracht** (de Tauri-updater-plugin in de app en
   de client die de dynamische server gebruikt). Zij blijven het **beoogde** mechanisme voor een
   latere release, maar worden pas weer van kracht met een **nieuw ADR** dat dit ADR achterhaalt,
   inclusief de dan gemaakte keuzes voor de ondertekeningssleutel en het publicatiekanaal.
3. **De updatecrates blijven in de workspace en blijven getest** (`crates/boekhoud-update`,
   `crates/boekhoud-updateserver`). Zij worden niet vanuit de app aangeroepen.
4. **Geen ondertekeningssleutel vóór distributie.** Zolang er geen updater is, bestaat er geen
   privésleutel. Wie de updater later aanzet, maakt de sleutel **vóór** de eerste distributie aan en
   bewaart die: verlies van de privésleutel betekent dat bestaande installaties geen updates meer
   kunnen ontvangen (ADR-0010, geverifieerd).
5. **Eerlijkheid in de documentatie.** `docs/UPDATES.md` beschrijft de werkelijke toestand: server
   en beslisregels gebouwd en getest, client bewust afwezig. Er wordt niets gesimuleerd — er is geen
   component die een update ophaalt, een handtekening controleert of een installatie start.

## Gevolgen

**Positief.** Geen onondertekende updates, geen sleutelbeheer en geen extra aanvalsvlak via een
updater in de MVP; de code en de installer blijven kleiner; het besluit is herleidbaar in plaats van
een stille afwijking van ADR-0010.

**Negatief.** Gebruikers moeten zelf bijwerken; gefaseerde uitrol gebeurt in de praktijk niet; de
updatecrates zijn "gebouwd maar ongebruikt", wat onderhoud vraagt om te voorkomen dat ze ongemerkt
verouderen (zie §6 van `docs/UPDATES.md`). Bij handmatig bijwerken hangt de veiligheid aan TLS op de
downloadlocatie en aan een gepubliceerde SHA-256; dat is zwakker dan een ondertekende update en is
een bewust geaccepteerde beperking van release 0.1.

## Alternatieven

- **De updater nu aanzetten met een zelfondertekende of tijdelijke sleutel.** Verworpen: zonder
  codeondertekening en zonder distributiekanaal lost dat niets op, en het introduceert sleutelbeheer
  en een tweede vertrouwenspad.
- **ADR-0010 stilzwijgend laten staan.** Verworpen: in strijd met `AGENTS.md` D4 en het maakt de
  status van de code onduidelijk (gebouwd, maar niet gebruikt).
- **De updatecrates verwijderen.** Verworpen: de beslisregels en de server zijn getest werk en het
  beoogde mechanisme voor een volgende release.
