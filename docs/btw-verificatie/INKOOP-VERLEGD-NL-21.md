# INKOOP-VERLEGD-NL-21 — verificatie van de btw-code

> **Achterhaald op 1 november 2026 (na dit rapport).** De rubriek over 2020-2023 is alsnog
> gestaafd in [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5. De conclusie hieronder dat de
> historische rij `te-valideren` blijft, vervalt daarmee; de rij staat op `geverifieerd`. De velden
> en bronnen in dit rapport blijven ongewijzigd geldig.

**Code in de tabel:** `INKOOP-VERLEGD-NL-21` · **Geraadpleegd:** 1 november 2026 · **Rijen in de tabel:** 2 (2026 en 2020-2025)
**Werkwijze:** `docs/BTW-CODES-VERIFICATIE.md`. **Tabel:** `data/btw/btw-codes-2026.csv` (regels 37 en 54).

> **Naamverschil.** De opdracht noemde `INKOOP-VERLEGD-NL`; die code bestaat niet. Er zijn twee varianten:
> `INKOOP-VERLEGD-NL-21` (dit bestand) en `INKOOP-VERLEGD-NL-09` (aparte notitie).

## 1. De huidige rij(en)

```csv
INKOOP-VERLEGD-NL-21;Inkoop in Nederland - btw naar u verlegd 21%;21%;inkoop;2a;ja;verlegd;factuur;Wet OB 1968 art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 en art. 24ba lid 1 en art. 24bb - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Omzet en verschuldigde btw in rubriek 2a en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 12 en 15). De factuur van de leverancier vermeldt btw verlegd en uw btw-id. Onder meer onderaanneming in de bouw - levering van onroerende zaak met keuze - afval en oude materialen en schroot (art. 24bb) en de andere gevallen van art. 24ba lid 1. Vervangt INKOOP-VERLEGGING-BOUW (besluit RA-11).
INKOOP-VERLEGD-NL-21;Inkoop in Nederland - btw naar u verlegd 21%;21%;inkoop;2a;ja;verlegd;factuur;Wet OB 1968 art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 en art. 24ba lid 1 en art. 24bb - aftrek art. 15 lid 1 onderdeel c onder 2;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BTWC-03 (R2-BTW-P8) met de waarden van de 2026-rij. Tarief en basisregel gecontroleerd tegen Wet OB 1968 toestanden 2020-01-01 t/m 2025-01-01. Rubriek 2024-2025 volgens de Toelichting btw-aangifte. Rubriek 2020-2023 ONBEKEND (O23).
```

## 2. De vijf velden die de status `geverifieerd` dragen

| Veld | Waarde in de tabel | Oordeel | Bron en bewijs (1 november 2026) |
|---|---|---|---|
| `tarief` | `21%` | **bevestigd** | Art. 9 lid 1 Wet OB: "De belasting bedraagt 21 percent." De verleggingsregeling verandert het tarief niet, alleen wie de btw voldoet (art. 12 lid 5). Voor onderaanneming in de bouw is dat het algemene tarief, tenzij de prestatie in tabel I staat (dan `INKOOP-VERLEGD-NL-09`). |
| `rubriek_btw_aangifte` | `2a` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 12: "2a Leveringen/diensten waarbij de btw naar u is verlegd ... De leverancier zet op de factuur 'btw verlegd' en uw btw-id. Het btw-bedrag dat u hebt aangegeven, kunt u onder voorwaarden weer als voorbelasting aftrekken bij vraag 5b." Ook *Hoe werkt btw verleggen?*: "vult u de vergoeding en het btw-bedrag in bij rubriek 2". |
| `basisregel` | `art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 en art. 24ba lid 1 en art. 24bb - aftrek art. 15 lid 1 onderdeel c onder 2` | **bevestigd** | Art. 12 lid 5 Wet OB (letterlijk in §2 van `VERLEGD-NL.md`). Art. 24b lid 5, 24ba lid 1 en 24bb lid 1 Uitvoeringsbesluit: zie aldaar. Art. 15 lid 1 onderdeel c onder 2° Wet OB: "de belasting welke in het tijdvak van aangifte is verschuldigd geworden: ... 2°. op grond van artikel 12, tweede tot en met vijfde lid, ter zake van aan de ondernemer verrichte leveringen en verleende diensten". Dat is precies de aftrek van de naar de afnemer verlegde btw. |
| `geldig_van` / `geldig_tot` (2026-rij) | `2026-01-01` / `9999-12-31` | **bevestigd** | Art. 9 lid 1, art. 12 lid 5, art. 15 lid 1 en de drie besluitartikelen zijn op 1-1-2026 letterlijk gelijk aan 1-1-2025, 1-1-2021 en 1-1-2020. `9999-12-31` is de sentinel "geen einddatum". |
| `geldig_van` / `geldig_tot` (2020-2025-rij) | `2020-01-01` / `2025-12-31` | **bevestigd** | Idem. Nieuw ten opzichte van BTWC-03: ook de **drie besluitartikelen** zijn op 1-1-2020 en 1-1-2021 vergeleken. |
| `voorbelasting_aftrekbaar` | `ja` | **bevestigd** | Art. 15 lid 1 onderdeel c onder 2° (zie boven) en *Toelichting 2026* p. 12 en 15. Voorwaarde: "facturen die aan de wettelijke eisen voldoen" (p. 15) en gebruik voor belaste activiteiten. |

**Uitkomst:** alle vijf bevestigd voor de 2026-rij. Voor de 2020-2025-rij zijn tarief, basisregel, datums en aftrekbaarheid bevestigd; de rubriek niet over de volle periode (§4).

## 3. Overige kolommen (niet de poort, wel gemeld)

| Veld | Oordeel | Toelichting |
|---|---|---|
| `btw_aangifte` = `verlegd` | **bevestigd** | De btw wordt op grond van art. 12 lid 5 van de afnemer geheven; in 2a vult u zowel de vergoeding als het btw-bedrag in (p. 12). |
| `grondslag` = `factuur` | **bevestigd** | De vergoeding op de factuur van de leverancier is de maatstaf; het btw-bedrag rekent u zelf uit (p. 12). |
| `peilregel` = `verschuldigdheid` | **ONBEKEND** | Het tijdstip waarop de verlegde btw verschuldigd wordt, is niet apart gecontroleerd; de Toelichting noemt voor 2a geen tijdvakmaatstaf. |
| `opmerking` paginanummers "p. 12 en 15" | **bevestigd** | In de *Toelichting 2026* staat 2a op p. 12 en 5b op p. 15; de verwijzing klopt. |
| `opmerking` "De factuur van de leverancier vermeldt btw verlegd en uw btw-id" | **bevestigd** | *Toelichting 2026* p. 12, letterlijk. |

## 4. Wat ik niet heb gecontroleerd

- De wettekst en het besluit zijn vergeleken op **1-1-2020, 1-1-2021, 1-1-2025 en 1-1-2026**; 2022, 2023 en 2024 niet als losse jaargang.
- De officiële *Toelichting btw-aangifte* 2020-2023 is in deze sessie niet gevonden; de rubriek over die jaren blijft **ONBEKEND** (O23).
- Niet onderzocht: de samenloop met de KOR en met de uitzondering van art. 24b lid 7.

## 5. Bevindingen (rapportformat §8.4)

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| I-1 | De 2020-2025-rij kan niet mee naar `geverifieerd` zolang de rubriek voor 2020-2022 ONBEKEND is | O23 in de rij zelf; geen officiële toelichting 2020-2023 gevonden | R03 blijft blokkeren voor historische tijdvakken | MEDIUM | REPORTED | Laten staan tot een jaargang is gevonden of O23 als besluit is genomen |
| I-2 | De `opmerking` noemt niet dat de aftrek in 5b alleen geldt bij een factuur die aan de wettelijke eisen voldoet | *Toelichting 2026* p. 15; art. 15 lid 1 onderdeel c onder 2° | Een onvolledige inkoopfactuur geeft een te hoge voorbelasting | LOW | REPORTED | Als controle bij de inkoopfactuur, niet in deze rij |

Er is geen veld met een onjuiste waarde gevonden.

## 6. Eindoordeel

- **Rij 2026-01-01 t/m 9999-12-31: mag naar `geverifieerd`.** Alle vijf velden zijn bevestigd.
- **Rij 2020-01-01 t/m 2025-12-31: mag niet naar `geverifieerd`**, omdat de rubriek voor 2020-2022 ONBEKEND is.

## 7. Exacte `opmerking` bij statuswissel (rij 2026)

Eén regel, zonder puntkomma (D5 in `CLAUDE.md` §0.7):

```
Geverifieerd 1 november 2026 tegen Toelichting btw-aangifte 2026 p. 12 en 15, Wet OB 1968 art. 9 lid 1, art. 12 lid 5 en art. 15 lid 1 onderdeel c onder 2 (tekst 1 januari 2026, gelijk op 1 januari 2025, 1 januari 2021 en 1 januari 2020) en Uitvoeringsbesluit OB 1968 art. 24b lid 5, art. 24ba lid 1 en art. 24bb. Tarief 21% en rubriek 2a bevestigd. Omzet en verschuldigde btw in rubriek 2a en dezelfde btw als voorbelasting in 5b, mits de factuur aan de wettelijke eisen voldoet. De factuur van de leverancier vermeldt btw verlegd en uw btw-id. Onder meer onderaanneming in de bouw en het uitlenen van personeel daarvoor - levering van onroerende zaak met keuze - goud en beleggingsgoud - mobiele telefoons en geïntegreerde schakelingen en spelcomputers en tablets en laptops vanaf 10.000 euro per levering per soort - telecommunicatiediensten - gas- en elektriciteitscertificaten - emissierechten - executieverkoop (art. 24ba lid 1) - afval en oude materialen en schroot (art. 24bb). Voor 9%-prestaties gebruikt u INKOOP-VERLEGD-NL-09. Vervangt INKOOP-VERLEGGING-BOUW (besluit RA-11).
```

## 8. Bronnen (geraadpleegd 1 november 2026)

- Belastingdienst, *Toelichting bij de btw-aangifte (omzetbelasting) 2026*, p. 12 en 15 — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf
- Belastingdienst, *Toelichting btw-aangifte 2025* — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t53fd.pdf
- Belastingdienst, *Toelichting btw-aangifte 2024* — https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t42fd.pdf
- Belastingdienst, *Hoe werkt btw verleggen?* — https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/waarover_btw_berekenen/verleggingsregeling/hoe_werkt_btw_verleggen
- Wet OB 1968, tekst 1-1-2026 — https://wetten.overheid.nl/BWBR0002629/2026-01-01 (art. 9, 12, 15)
- Wet OB 1968, tekst 1-1-2025, 1-1-2021 en 1-1-2020 — https://wetten.overheid.nl/BWBR0002629/2025-01-01 · /2021-01-01 · /2020-01-01
- Uitvoeringsbesluit OB 1968, tekst 1-1-2026 — https://wetten.overheid.nl/BWBR0002633/2026-01-01 (art. 24b, 24ba, 24bb)
- Uitvoeringsbesluit OB 1968, tekst 1-1-2025, 1-1-2021 en 1-1-2020 — https://wetten.overheid.nl/BWBR0002633/2025-01-01 · /2021-01-01 · /2020-01-01
- Zie ook `docs/btw-verificatie/VERLEGD-NL.md` voor de letterlijke wetteksten van art. 12 lid 5 en de drie besluitartikelen.

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23; de status
is in die levering niet gewijzigd. Deze notitie beschrijft de stand van 1-11-2026.
