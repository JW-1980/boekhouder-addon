# SBI 2025 en de koppeling aan brancheprofielen

- `sbi2025.csv`: de Standaard Bedrijfsindeling 2025, versie 2026, niveau 3 t/m 5, uit het officiële CBS-bestand
  [sbi2025-structuur-versie-2026](https://www.cbs.nl/-/media/cbs/onze-diensten/methoden/classificaties/documents/2025/sbi2025-structuur-versie-2026-code-zonder-puntjes-nl-en-en.xlsx)
  (opgehaald 25-11-2026; zie ook de [KvK-lijst](https://www.kvk.nl/over-het-handelsregister/5-dingen-die-je-moet-weten-over-de-nieuwe-sbi-codes/)).
  Een niveau 4 of 5 dat dezelfde titel heeft als zijn bovenliggende code is weggelaten; een puntkomma in een titel is een komma geworden.
  Status: `GEVERIFIEERD` als kopie van de bron; de eventuele wijzigingen van CBS volgen een nieuwe versie van het bestand.
- `sbi-naar-branche.csv`: welke brancheprofiel (`BrancheKeuze` in `apps/web/src/app/brancheprofiel.ts`, ook de branche van de
  app-gebruiksstatistiek, STAT-9) bij een SBI-code hoort. De langste passende prefix wint; een code zonder regel valt terug op
  `algemeen`. **Status `te-valideren`**: de koppeling is een keuze van de ontwikkelaar, geen bron. `e_commerce` is niet via SBI te
  bereiken (SBI 2025 kent geen webwinkelcode); die kiest de gebruiker in het profiel.
- Genereren: `node tools/sbi/genereer.mjs` (en `--controleer`).
