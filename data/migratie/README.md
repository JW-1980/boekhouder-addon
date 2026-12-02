# `data/migratie/` — profielen en uitleg voor de migratiewizard

Deze map hoort bij [`docs/IMPORT-EXPORT-MIGRATIE-FO.md`](../../docs/IMPORT-EXPORT-MIGRATIE-FO.md) §7.3 en §8.2.

| Bestand | Status | Wat het is |
|---|---|---|
| `bronprofielen.csv` | `GESCHREVEN` — **geen geverifieerd profiel** | De kolomindeling van een CSV- of XLSX-export per pakket en entiteit. Alleen de kop staat er: er is nog geen corpus van twee echte bestanden per bron (§5), dus elk profiel zou verzonnen zijn (G4, F1300) |
| `bron-instructies.csv` | `TE VALIDEREN` | Het menupad en de uitleg per pakket voor stap 2 van de wizard, met de bron-URL uit §21 |

## Opmaak (D5)

- UTF-8 **met BOM**, scheidingsteken `;`, regeleinde CRLF in de werkmap (git slaat `data/**` als LF op).
- Elke rij heeft evenveel kolommen als de kop; een veld bevat **geen** `;`.
- Lijsten binnen een veld gebruiken `|`; een kolomkoppeling schrijft `bronkolom=doelveld`.
- Het scheidingsteken van een profiel staat als **naam** (`puntkomma`, `komma`, `tab`, `pipe`), omdat een
  puntkomma in een met puntkomma gescheiden bestand geen veldwaarde kan zijn (DS-import-export-3).
- `status` is `te-valideren` of `geverifieerd`. `geverifieerd` pas als twee onafhankelijke bestanden
  aansluiten op de eigen rapporten van het pakket (§5, §0.7 D8).
- `duizendtalteken` is leeg (`geen`), `punt`, `komma`, `spatie` of `apostrof`. Zonder duizendtalteken
  weigert de lezer een bedrag met een groepsscheidingsteken (`1.234` bij een decimale komma) in plaats
  van het te raden (bevinding B3/H4).

## Een profiel toevoegen

1. Verzamel twee echte exportbestanden uit **verschillende** administraties, met toestemming, en de
   rapporten van dat pakket over dezelfde periode (proefbalans, openstaande posten, btw).
2. Anonimiseer met `tools/migratie/anonimiseer.mjs` (volgt; §5 stap 2) en leg herkomst en toestemming vast.
3. Vul een rij met `status` = `te-valideren` en de bron-URL of het bestand in `herkomst`.
4. Sluit de som per rekening aan op de proefbalans van het pakket; pas daarna wordt de status
   `geverifieerd`.

## Corpus van bronbestanden

De bestanden zelf staan niet in `data/`, maar in [`fixtures/migratie/`](../../fixtures/migratie/README.md),
met een manifest (`corpus.json`) en een controle: `node tools/migratie/corpus.mjs`. Elk bestand
heeft een herkomst (`officieel`, `synthetisch`, `klant`) en een SHA-256. **Er zijn nog geen echte
klantexports**: een profiel wordt daarom niet op een echt bestand gebaseerd en blijft
`te-valideren` tot zo'n bestand er is en de sommen aansluiten. Een bestand zonder manifestregel
wordt geweigerd; er wordt niets verzonnen om de lezer "getest" te laten lijken.
