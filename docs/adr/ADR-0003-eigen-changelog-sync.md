# ADR-0003 — Eigen changelog-sync in plaats van een sync-engine van een derde

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 15-10-2026
**Betrokken:** kernteam

## Context

Het product is local-first: de gebruiker boekt offline op zijn eigen apparaat, en de cloud is een
optie. Meerdere apparaten kunnen aan dezelfde administratie werken, net als een accountant die op
verschillende momenten toegang krijgt.

Dat levert een specifieke eis op die generieke sync-engines meestal niet hebben:

> **Geboekingen zijn immuabel zodra een periode is afgesloten.** Correcties lopen via
> wijzigingsboekingen, nooit via overschrijven.

Een generieke sync-engine optimaliseert vaak voor convergentie: twee apparaten passen hun gegevens
zo aan dat ze hetzelfde worden. In een boekhouding is "hetzelfde" niet het juiste doel — de juiste
doel is **beide wijzigingen zichtbaar houden** en de gebruiker laten kiezen.

Daarnaast speelt de databasekeuze mee: MySQL in plaats van Postgres.

## Besluit

We implementeren **een eigen changelog-sync**:

```
Lokaal (SQLite)  ──1. haal wijzigingen op sinds cursor──▶  MySQL  ──▶  andere apparaten
       ▲                                                        │
       └──────────── 2. schrijf wijzigingen terug ◀──────────────┘
```

| Element | Uitwerking |
|---|---|
| **Changelog** | Append-only tabel `entity_changes(sequence, administratie_id, entity_type, entity_id, operation, payload, version, device_id, created_at)` |
| **Ophalen** | De client vraagt op `sequence > laatste_cursor`; antwoord is een pagina, daarna volgende pagina |
| **Schrijven terug** | Elke entiteit draagt `version` + `updated_by_device`; de server wijst een nieuwe `sequence` toe |
| **Conflictbeleid** | **Last-write-wins per entiteit**, maar altijd met (a) waarschuwing in de UI en (b) bewaarde conflictversie die de gebruiker kan herstellen |
| **Verwijderingen** | Als **tombstone**, nooit harde delete; tombstone worden gesynchroniseerd |
| **Perioden** | Bij een afgesloten periode weigert de server writes; correcties komen binnen als wijzigingsboeking |
| **Toegangscontrole** | De client vraagt uitsluitend op binnen de administraties waarvoor hij geautoriseerd is; de sync-route is beveiligd per praktijk |
| **Betrouwbaarheid** | Schrijfacties zijn idempotent via `device_id + entity_id + version`; een herhaalde upload verandert niets |

### Waarom geen CRDT of operationele transformatie

CRDT's en OT zijn ontworpen voor *concurrent text editing*. Ons conflictmodel is anders: een
boekhoudkundige administratie heeft **één schrijver per moment**, en conflicten zijn zeldzaam en
kunnen door een mens worden beslist. Een CRDT zou hier complexiteit toevoegen zonder de
belangrijkste eigenschap te verbeteren.

### Hoe we dit testen

Property-based tests op het invariant: **na synchronisatie hebben twee apparaten dezelfde gegevens
of een zichtbaar conflict** — nooit stillzwijgend verschil. Plus scenariotests: offline queue,
onderbroken verbinding, twee apparaten tegelijk, tombstone, gesloten periode.

## Gevolgen

**Positief**
- Geen bèta-afhankelijkheid (PowerSync heeft MySQL alleen in bèta).
- Geen leveranciersrisico op een kerncomponent.
- Volledige controle over het conflictbeleid, afgestemd op immutabele boekingen.
- Het protocol is klein en dus te begrijpen en te debuggen.
- Werkt even goed met SQLite → MySQL als met een ander backend.

**Negatief**
- We schrijven en onderhouden zelf een stuk infrastructuur dat een ander had kunnen leveren.
- Schemawijzigingen vragen extra aandacht: de changelog moet Payload-wijzigingen overleven.
- Grote administraties (honderdduizenden boekingen) vragen paginering, delta-compressie en
  oplopende indexen — allemaal werk dat PowerSync gebouwd heeft.
- We moeten zelf toezien op beveiliging van de sync-route.

## Alternatieven

| Alternatief | Waarom verworpen |
|---|---|
| **PowerSync** | Beste dekking, maar MySQL-steun is in 2026 nog **bèta**. Een kernfunctie op bèta-afhankelijkheid is niet verdedigbaar. Blijft als vergelijkingspunt en eventueel als aanvulling. |
| **ElectricSQL** | **Postgres-only**, dus niet bruikbaar. Bovendien: Electric is in augustus 2026 overgedragen aan Databricks en Electric Cloud wordt opgeheff — een leveranciersrisico op een kerncomponent. |
| **LiveStore** | Interessant CRDT-gericht, maar minder productiegerijpt voor onze schaal en eisen. |
| **Replicache** | Backend-agnostisch, maar het syncpad loopt volledig via onze eigen API; dat zou in feite ons eigen protocol zijn met meer afhankelijkheden. |
| **Volledig CRDT** | Lost een probleem op dat we niet hebben; zie hierboven. |
| **Server als enige waarheid** | Breekt offline werken. |

## Gerelateerd

`TECHNIEK-ONTWERP.md` §4 · `ADR-0002` (database) · `ADR-0006` (multi-tenancy)