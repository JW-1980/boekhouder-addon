# ADR-0002 — MySQL 8.4 als clouddatabase

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 15-10-2026
**Betrokken:** kernteam, operations

## Context

De clouddatabase draagt het accountantportaal en de synchronisatie. De eisen:

- **Beschikbaar op hosting die we daadwerkelijk kunnen inzetten**, inclusief goedkope en gedeelde
  omgevingen. Dit was de doorslaggevende reden om deze beslissing te herzien: PostgreSQL is op
  een aanzienlijk deel van de beschikbare (en betaalbare) omgevingen niet leverbaar.
- **Exacte geldberekening** — `DECIMAL` met identieke semantiek aan Postgres `NUMERIC`.
- **ACID-transacties** met row-level locking voor concurrerende boekingen.
- **Multi-tenant** voor het accountantportaal: één praktijk ziet honderden administraties, en mag
  nooit administraties van een andere praktijk zien.
- **Goedkopere online migraties** dan een handmatig onderhoudsvenster.
- Rust-ondersteuning zonder een tweede datalaag.

## Besluit

**MySQL 8.4 LTS** met InnoDB, `utf8mb4_0900_ai_ci`, `sql_mode` met
`STRICT_TRANS_TABLES,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO`.

| Instelling | Keuze | Reden |
|---|---|---|
| Opslagengine | InnoDB | ACID, MVCC, crash-safe, online DDL |
| Geld | `DECIMAL(18,4)` | Identieke semantiek aan `NUMERIC`; 4 decimalen voor tarieven en kwantiteiten |
| Isolatie | `READ COMMITTED` | Minder lockescalatie bij rapportagetransacties dan de standaard `REPEATABLE READ` |
| Naamgeving | `lower_case_table_names=1`, uitsluitend kleine snake_case | Anders breekt het tussen Linux- en Windows-omgevingen |
| Multi-tenancy | **Database-per-praktijk** (zie ADR-0006) | MySQL heeft geen RLS |
| Schema | Logisch schema gedeeld, **dialect-specifieke migratiebestanden** | SQLite en MySQL delen geen DDL |
| Migraties | Genummerd, idempotent, herbreefbaar, met checksum | MySQL heeft geen transactionele DDL |
| Online migraties | `gh-ost` / `pt-online-schema-change` waar `INPLACE`/`INSTANT` niet volstaan | Eigen ecosysteem, volwassen |

De repositorylaag is de enige plek die SQL schrijft, en abstraheert de dialectverschillen
(`insert_and_get()`, upsert, ID-strategie). Elke tabelrij draagt een administratie-/tenant-sleutel
met verplichte filter, afgedwongen door een CI-lint.

## Gevolgen

**Positief**
- Hosting is geen blokkade meer: praktisch elke beheerde omgeving voldoet.
- `DECIMAL` geeft exact dezelfde geld-semantiek; het belangrijkste risico van deze keuze is weg.
- InnoDB-transacties zijn ruim voldoende voor boekhoudmutaties.
- `gh-ost` maakt schema-migraties mogelijk zonder onderhoudsvenster.
- `sqlx` ondersteunt MySQL als eerste klas, dus de Rust-kern blijft zoals ontworpen.
- Volwassen online-DDL-ecosysteem (`INPLACE`, `INSTANT`, `gh-ost`).

**Negatief — de echte concessie**
- **Geen native Row-Level Security.** Postgres heeft RLS in core; MySQL niet. Mitigatie:
  database-per-praktijk plus verplichte tenant-filter plus CI-lint. Dat is feitelijk *sterker*
  dan RLS, omdat een ontbrekende `WHERE` bij RLS nog data van een andere klant kan raken.
- **Geen transactionele DDL** — een mislukte migratie kan half toepassen. Mitigatie: idempotente,
  herbreefbare migraties en een automatische snapshot vóór elke migratie.
- **Geen `RETURNING`** bij INSERT/UPDATE/DELETE. Mitigatie: `insert_and_get()` in de repositorylaag.
- **Geen identity-columns**, wel `AUTO_INCREMENT`. Mitigatie: één ID-strategie in de laag erboven.
- Stille truncatie is een klassieke MySQL-valkuil. Mitigatie: `STRICT_TRANS_TABLES` op elke
  omgeving, met een integratietest die dit afdwingt.
- Geen `pgvector`. Onze zoekbehoefte is full-text, geen semantische zoekindex; MySQL `FULLTEXT`
  met de ngram-parser dekt dat.

## Alternatieven

| Alternatief | Waarom verworpen |
|---|---|
| **PostgreSQL** | Beste keuze op papier, maar niet overal inzetbaar op de hosting die we kunnen nemen. Bovendien is het relevante alternatief voor sync-engine Electric in augustus 2026 aan Databricks overgedragen en wordt Electric Cloud opgeheven — een leveranciersrisico. |
| **MariaDB** | Heeft `RETURNING` en transactionele-DDL-gedrag dat gunstiger is, maar het ecosysteem voor beheerde hosting en tooling is kleiner; afwijkingen van MySQL in tooling zouden lastiger te verklaren zijn. |
| **SQL Server** | Sterk, maar Windows-gebonden in mentaliteit en tooling; geen voordeel voor onze doelgroep. |
| **SQLite op de server** | Niet geschikt voor meerdere gelijktijdige schrijvers op schaal. |
| **NoSQL** | Boekhoud is sterk relationeel (perioden, regels, afsluitingen). |
| **Managed cloud-native** | We houden een gewone MySQL zodat migratie tussen hosters mogelijk blijft. |

## Gerelateerd

`TECHNIEK-ONTWERP.md` §2b · `ADR-0003` (sync) · `ADR-0006` (multi-tenancy)