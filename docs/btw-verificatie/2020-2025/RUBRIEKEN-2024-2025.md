# Btw-aangifte 2024 en 2025 — rubriekindeling

**Status:** `GEVERIFIEERD` voor alle 26 rijen van 2024 en 2025; 5a met de officiële suppletie-toelichting
(`RUBRIEK-5A-2020-2025.md`). **Doel:** de 26 rubriekrijen van 2024 en 2025 in
`data/belasting/btw-aangifte-rubrieken.csv` een eigen, natrekbare bron geven. De eerdere conclusie
(`CONCLUSIE.md`) gaat over 2020-2023 en zegt zelf dat 2024 en 2025 daar niet opnieuw zijn gelezen.

## Bronnen

| Jaar | Document | URL | Omvang | SHA-256 |
|---|---|---|---|---|
| 2024 | *Toelichting bij de btw-aangifte 2024* | `https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t42fd.pdf` | 51 pagina's | `3a6af2f7017dde878758250d7c7608c60a7e4c6a0121297326e2205cf634f5f3` |
| 2025 | *Toelichting bij de btw-aangifte 2025* | `https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t53fd.pdf` | 41 pagina's | `083bb5d8b2ba09e7231145f3006df99509b4b91b1d8537e5070ad8ba2f164486` |

Beide PDF's zijn op 7-11-2026 gedownload en met `pypdf` uitgelezen. De bestandsnaam van 2024 wijkt af
van de reeks (`toelichting_bij_dig_aangifte_omzetbelasting_…t42fd.pdf` in plaats van
`toelichting_bij_btw_aangifte_…t42fd.pdf`); de brochurepagina van de Belastingdienst linkt naar deze
naam.

## Rubrieken

| Rubriek | Kop 2024 | Kop 2025 |
|---|---|---|
| 1a en 1b | "1a en 1b Leveringen/diensten belast met hoog of laag tarief" | idem |
| 1c | "1c Leveringen/diensten belast met overige tarieven, behalve 0%" | idem |
| 1d | "1d Privégebruik" | idem |
| 1e | "1e Leveringen/diensten belast met 0% of niet bij u belast" (in de tekst ook "0%, of niet bij u belast") | idem |
| 2a | "2a Leveringen/diensten waarbij de **heffing van omzetbelasting** naar u is verlegd" | "2a Leveringen/diensten waarbij de **btw** naar u is verlegd" (sectiekop: "heffing van btw") |
| 3a | "3a Leveringen naar landen buiten de EU (uitvoer)" | idem |
| 3b | "3b Leveringen naar of diensten in landen binnen de EU" | idem |
| 3c | "3c Installatie/afstandsverkopen binnen de EU" | idem |
| 4a | "4a Leveringen/diensten uit landen buiten de EU" | idem |
| 4b | "4b Leveringen/diensten uit landen binnen de EU" | idem |
| 5a | Niet apart toegelicht; de somrij van rubrieken 1 t/m 4, berekend door het aangifteprogramma | idem |
| 5b | "5b Voorbelasting" | idem |

**1a en 1b.** De Toelichting behandelt 1a en 1b onder één kop. De CSV splitst ze in twee rijen
("hoog tarief" en "laag tarief"), net als de 2026-rijen; dat is een normalisatie voor de berekening,
geen afwijkende rubriek.

**5a.** De Toelichting licht van rubriek 5 alleen 5b afzonderlijk toe; 5a en het saldo worden door het
aangifteprogramma berekend. De CSV noemt 5a daarom "Verschuldigde btw (rubrieken 1 t/m 4)". **De regelnaam is
op 7-11-2026 alsnog letterlijk gevonden** in de officiële *Toelichting bij de Suppletie btw* (januari 2025,
p. 3): `5a Verschuldigde btw (rubrieken 1 t/m 4)`; die toelichting zegt dat het formulier dezelfde
rubrieknamen als de btw-aangifte gebruikt. Zie `RUBRIEK-5A-2020-2025.md`. Daarom staat 5a van 2024 en 2025
op `geverifieerd`; R04 blokkeert daar niet meer op. R03 kan nog blokkeren als een gebruikt btw-code
`te-valideren` is.

## Gevolg voor de data

De 26 rijen van 2024 en 2025 verwijzen in de kolom `bron` naar dit document. De 2a-rij van 2024
draagt de letterlijke kop van 2024 ("heffing van omzetbelasting"); die van 2025 en 2026 dragen de
kortere kop ("btw"). De overige namen zijn gelijk aan 2026. **Na deze correctie:** alle 26 rijen zijn
`geverifieerd`; 5a met de officiële suppletie-toelichting (`RUBRIEK-5A-2020-2025.md`).
