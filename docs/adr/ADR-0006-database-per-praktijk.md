# ADR-0006 — Multi-tenancy via database-per-praktijk

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 15-10-2026
**Betrokken:** kernteam, security

## Context

Het accountantportaal is de belangrijkste multi-tenant-omgeving: één boekhoudpraktijk beheert
honderden administraties van verschillende cliënten. De eisen:

- Een gebruiker van praktijk A mag **nooit** administraties van praktijk B zien of raken.
- De accountant kan door de praktijk worden toegevoegd aan één dossier, zonder de eigenaar zijn
  eigen login te geven — en toegang kan tijdelijk zijn.
- Toegang moet op elk niveau controleerbaar en logbaar zijn (AVG, audit).
- Opslag en beheer moeten betaalbaar blijven voor honderden klanten.

De gekozen database (ADR-0002) is MySQL, dat **geen native Row-Level Security** heeft zoals
PostgreSQL.

## Besluit

**Isolatie op databaseniveau: één MySQL-database per boekhoudpraktijk.**

```
MySQL-server
├── db_praktijk_0001     ← alle administraties van praktijk 1
├── db_praktijk_0002
└── db_praktijk_0003
```

Aanvullend, in elke database:

| Maatregel | Uitwerking |
|---|---|
| **Verplichte tenant-sleutel** | Elke tabelrij draagt `administratie_id`; elke query gaat via de repositorylaag |
| **CI-lint** | Een query zonder administratievoorwaarde laat de build falen |
| **Toegang per rol** | Rechten per rol per administratie, toegepast in de applicatielaag en gecontroleerd in de databaselaag |
| **Accountantkoppeling** | Een accountant krijgt een koppeling tot specifieke administraties, met geldigheidsdatum |
| **Audittrail** | Elke toegang tot een dossier wordt gelogd in de praktijk-eigen audittabel |
| **Back-up en herstel** | Per praktiek; herstel raakt uitsluitend die praktijk |
| **Verwijderen** | Praktijkverwijdering betekent databaseverwijdering — bevestiging met waarschuwing |

### Waarom dit beter is dan RLS

Bij RLS (Postgres) leeft de beveiliging in een policy, maar een bug in de applicatielaag kan
`SET row_security = off` of een vergeten policy alsnog data lekken. Bij database-per-praktijk is
dat fysiek onmogelijk: een verbinding ziet per definitie maar één praktijk.

De keuze wordt dus niet gemaakt *ondanks* het ontbreken van RLS, maar juist **omdat** het
ontbreekt.

## Gevolgen

**Positief**
- Sterkste mogelijke tenant-isolatie op databaseniveau.
- Geen afhankelijkheid van een databasefeature dat MySQL niet heeft.
- Per praktijk back-up, herstel en migratie — een klant raakt andere klanten niet.
- Praktijkdata is fysiek gescheiden, wat het AVG-gesprek en de bewaarplicht eenvoudiger maakt.
- Een praktijk kan op een eigen omgeving draaien (on-premise voor bijzondere klanten).

**Negatief**
- **Veel databases**: bij 1.000 praktijken zijn dat 1.000 schema's. MySQL kan dat dragen, maar
  het beheer (migraties over duizenden schema's) moet geautomatiseerd en gecontroleerd worden.
- Back-ups, monitoring en deployment moeten dit patroon begrijpen; een blinde "migrate all"-taak
  wordt een lange operatie.
- Cross-praktijk rapportage (benchmarking) kan niet rechtstreeks in SQL; die loopt via een
  geaggregeerde laag.
- resources aan de pool moeten per praktijk worden beheerd.

## Alternatieven

| Alternatief | Waarom verworpen |
|---|---|
| **Gedeeld schema + RLS (Postgres)** | Sterk, maar vereist Postgres en is een dunne laag boven de applicatiecode. |
| **Gedeeld schema + verplichte filters** | De klassieke zwakke plek: één ontbrekende `WHERE` lekt cross-tenant-data. Wel als noodoptie bij schaalproblemen, met een CI-lint als vangnet. |
| **Schema-per-praktijk in één database** | Iets minder beheer dan database-per-praktijk, maar bij een verbinding met databasebrede privileges kan een praktijk alsnog andere schema's bereiken. Minder sterk. |
| **Één database, administratie als kolom, encryptie per rij** | Encryptie per rij maakt rapportage en indexering onmogelijk. |

## Migratiepad als de schaal erom vraagt

Als duizenden praktijken het beheer onhoudbaar maken, is het uitwijken naar **gedeeld schema met
Postgres RLS** een gedocumenteerd pad — niet database-per-praktijk terug schroven. In dat geval
wordt ADR-0002 ook herzien. Dat is bewust een bewuste afhankelijkheid en geen toevalligheid.

## Gerelateerd

`TECHNIEK-ONTWERP.md` §4 · `ADR-0002` (database) · `ADR-0003` (sync)