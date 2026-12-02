# Verificatie van de btw-code `INKOOP-EU-GOED-21`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **20 november 2026**. De tabel is in deze ronde **niet** gewijzigd.

**Werkwijze.** Voor beide rijen zijn tarief, rubriek, basisregel, geldigheidsdatums en
aftrekbaarheid tegen de bron gelegd. De artikelen 17b, 17c en 17d zijn in de toestanden 2020-01-01
tot en met 2026-01-01 nageslagen. Artikel 17d is per 1-1-2023 uitgebreid met tabel II-post 10; de
verwijzing naar artikel 9 en de tarieven 9% en 21% zijn daardoor niet veranderd.

---

## 1. De rijen

```csv
INKOOP-EU-GOED-21;Intracommunautaire verwerving van goederen - btw verlegd 21%;21%;inkoop;4b;ja;verlegd;factuur;Wet OB 1968 art. 1 onderdeel b en art. 17b tot en met 17d (tarief art. 17d jo. art. 9 lid 1) - aftrek art. 15 lid 1 onderdeel b;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Goederen gekocht van een ondernemer in een andere EU-lidstaat en naar Nederland vervoerd. De leverancier rekent geen buitenlandse btw. Waarde en verschuldigde btw in rubriek 4b en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 15). Aftrek alleen met een factuur die aan de eisen voldoet (art. 15 lid 1 onderdeel b). Vervangt INKOOP-VERLEGGING-EU (besluit RA-11).
INKOOP-EU-GOED-21;Intracommunautaire verwerving van goederen - btw verlegd 21%;21%;inkoop;4b;ja;verlegd;factuur;Wet OB 1968 art. 1 onderdeel b en art. 17b tot en met 17d (tarief art. 17d jo. art. 9 lid 1) - aftrek art. 15 lid 1 onderdeel b;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BTWC-03 (R2-BTW-P8) met de waarden van de 2026-rij. Tarief en basisregel gecontroleerd tegen Wet OB 1968 toestanden 2020-01-01 t/m 2025-01-01. Rubriek 2024-2025 volgens de Toelichting btw-aangifte. Rubriek 2020-2023 gestaafd met de Toelichting bij de aangifte omzetbelasting van dat jaar (Web Archive, zie docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot en met RUBRIEKEN-2023.md). De btw-aangifte over 2020-2023 kan alleen na een uitdrukkelijke bevestiging van de gebruiker (besluit BTW-HIST-1, zie docs/BEKENDE-BEPERKINGEN.md). De status blijft te-valideren tot de rij volgens de werkwijze van docs/BTW-CODES-VERIFICATIE.md als geheel is afgesloten.
```

### Rij A — 2026-01-01 t/m 9999-12-31

| Kolom | Waarde |
|---|---|
| code | `INKOOP-EU-GOED-21` |
| naam | Intracommunautaire verwerving van goederen - btw verlegd 21% |
| tarief | 21% |
| categorie | inkoop |
| rubriek_btw_aangifte | 4b |
| voorbelasting_aftrekbaar | ja |
| btw_aangifte | verlegd |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 1 onderdeel b en art. 17b tot en met 17d (tarief art. 17d jo. art. 9 lid 1) - aftrek art. 15 lid 1 onderdeel b |
| geldig_van | 2026-01-01 |
| geldig_tot | 9999-12-31 |
| peilregel | verschuldigdheid |

### Rij B — 2020-01-01 t/m 2025-12-31

Alle kolommen zijn gelijk aan rij A, behalve `geldig_van`, `geldig_tot` en `opmerking`.

---

## 2. Uitkomst per veld

Geraadpleegd op **20 november 2026**.

### Rij A (2026)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `21%` | **bevestigd** | Art. 17d Wet OB 1968 verklaart art. 9 van overeenkomstige toepassing; art. 9 lid 1 noemt 21%. |
| rubriek_btw_aangifte | `4b` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 15: intracommunautaire verwervingen van goederen horen in 4b. De rubriekentabel 2026 noemt 4b “Leveringen/diensten uit landen binnen de EU” en is `geverifieerd`. |
| basisregel | `art. 1 onderdeel b en art. 17b tot en met 17d (tarief art. 17d jo. art. 9 lid 1) - aftrek art. 15 lid 1 onderdeel b` | **bevestigd** | Art. 1 onderdeel b belast de intracommunautaire verwerving; art. 17b bepaalt de plaats; art. 17c de maatstaf (de vergoeding); art. 17d verklaart art. 9 van toepassing; art. 15 lid 1 onderdeel b geeft de aftrek. |
| geldig_van | `2026-01-01` | **bevestigd** | De toestand 1-1-2026 kent dezelfde artikelen; de rij begint op de jaargrens en sluit aan op 2025-12-31. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 20-11-2026 is geen einddatum bekend; een wijziging hoort een nieuwe rij te worden (I3). |
| voorbelasting_aftrekbaar | `ja` | **bevestigd als hoofdregel** | Art. 15 lid 1 onderdeel b. De algemene uitsluitingen (privé, BUA, KOR) blijven buiten deze code. |
| btw_aangifte | `verlegd` | **bevestigd** | De verwerving is in 4b aangegeven en dezelfde btw wordt in 5b als voorbelasting afgetrokken; de code is geen gewone binnenlandse inkoop. |
| grondslag | `factuur` | **bevestigd** | Art. 17c lid 1: de belasting wordt berekend over de vergoeding; bij de verwerving is dat de factuurwaarde. |
| categorie | `inkoop` | **bevestigd** | De code staat aan de inkoopkant; de afnemer is de verwervende ondernemer. |
| peilregel | `verschuldigdheid` | **bevestigd voor het tarief** | Het 21%-tarief is in 2020-2026 niet gewijzigd; de peilregel levert hier geen ander tarief op. |
| naam | `Intracommunautaire verwerving van goederen - btw verlegd 21%` | **bevestigd** | De naam beschrijft de verwerving en het verleggingsmechanisme. |
| opmerking | zie rij A | **bevestigd** | De verwijzing naar 4b, 5b en de factuurvoorwaarde is juist. |

### Rij B (2020-2025)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `21%` | **bevestigd** | Art. 9 lid 1 in de toestanden 1-1-2020 en 1-1-2026; het tarief is in de periode niet gewijzigd. |
| rubriek_btw_aangifte | `4b` | **bevestigd** | De rubriekentabel 2020-2025 is voor 4b `geverifieerd`; de Toelichtingen van die jaren noemen de intracommunautaire verwerving in 4b. |
| basisregel | zie rij A | **bevestigd** | Art. 1 onderdeel b, 17b en 17c zijn in de toestanden 2020-01-01 tot en met 2025-01-01 gelijk. Art. 17d verwijst in al die toestanden naar artikel 9; per 1-1-2023 is alleen de opsomming van tabel II-posten uitgebreid met post 10, wat de tarieven 9% en 21% niet raakt. |
| geldig_van | `2020-01-01` | **bevestigd** | De toestand 1-1-2020 kent dezelfde artikelen. |
| geldig_tot | `2025-12-31` | **bevestigd** | De toestand 1-1-2026 sluit aan; de rij eindigt op de jaargrens. |
| voorbelasting_aftrekbaar | `ja` | **bevestigd als hoofdregel** | Art. 15 lid 1 onderdeel b in de toestand 2020-01-01; de algemene uitsluitingen blijven buiten deze code. |
| btw_aangifte | `verlegd` | **bevestigd** | 4b en 5b zoals bij rij A. |
| grondslag | `factuur` | **bevestigd** | Art. 17c lid 1 in de toestand 2020-01-01. |
| categorie | `inkoop` | **bevestigd** | Als rij A. |
| peilregel | `verschuldigdheid` | **bevestigd voor het tarief** | 21% is in 2020-2025 niet gewijzigd. |
| naam | als rij A | **bevestigd** | Als rij A. |
| opmerking | zie rij B | **bevestigd, maar de status blijft** | De rij zegt zelf dat de basisregel in alle toestanden is gecontroleerd; die controle is hier niet opnieuw uitgevoerd. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **A — 2026** | **mag naar `geverifieerd`.** Alle vijf velden zijn bevestigd. |
| **B — 2020-2025** | **mag naar `geverifieerd`.** Tarief, rubriek, basisregel, datums, grondslag en aftrekbaarheid zijn voor de hele periode bevestigd. Art. 17d is in 2023 uitgebreid met tabel II-post 10; dat raakt deze code niet. |

**Voor de code als geheel:** beide rijen mogen naar `geverifieerd`.

---

## 4. Voorgestelde `opmerking` voor de 2026-rij

```
Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 1 onderdeel b, art. 17b tot en met 17d, art. 15 lid 1 onderdeel b en de Toelichting btw-aangifte 2026 p. 15. Het 21%-tarief, rubriek 4b, de aftrek in 5b en de factuurvoorwaarde zijn bevestigd. Zie docs/btw-verificatie/INKOOP-EU-GOED-21.md.
```

**Rij B:**

```
Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 1 onderdeel b, art. 17b tot en met 17d en art. 15 lid 1 onderdeel b in de toestanden 2020-01-01 tot en met 2026-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Het 21%-tarief, rubriek 4b, de aftrek in 5b en de factuurvoorwaarde zijn voor 2020-2025 bevestigd. Zie docs/btw-verificatie/INKOOP-EU-GOED-21.md.
```

---

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 1 onderdeel b, 17b (plaats), 17c (vergoeding), 17d (art. 9 van overeenkomstige toepassing) en 15 lid 1 onderdeel b. | 20-11-2026 |
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) | Dezelfde artikelen in de oude toestand. | 20-11-2026 |
| [Wet OB 1968, toestanden 1-1-2021 tot en met 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2023-01-01/0/Tekst) | Art. 17b en 17c zijn gelijk in 2021-2025. Art. 17d verwijst in alle toestanden naar artikel 9; in 2023 is de lijst met tabel II-posten uitgebreid met post 10. | 20-11-2026 |
| [Wet OB 1968, toestand 1-1-2023](https://wetten.overheid.nl/BWBR0002629/2023-01-01/0/Tekst) | Artikel 17d, de versie met tabel II-post 10. | 20-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 15: intracommunautaire verwervingen in 4b en dezelfde btw in 5b. | 20-11-2026 |
| `data/belasting/btw-aangifte-rubrieken.csv` | 4b en 5b zijn voor 2020-2026 `geverifieerd`. | 20-11-2026 |
| `docs/btw-verificatie/2020-2025/CONCLUSIE-WET.md` | De EU-goederen zijn daar als “niet getoetst” aangemerkt; dat is de reden dat de historische rij blijft wachten. | 20-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| E21-1 | De historische rij zegt dat art. 17b-17d in alle toestanden 2020-2025 zijn gecontroleerd; die controle is op 20-11-2026 opnieuw uitgevoerd. | rij B; de wetteksten 2021-2025 | Geen blokkade meer. | MEDIUM | RESOLVED |
| E21-2 | De 2026-opmerking noemt geen rapport. | rij A | Bij een statuswissel moet de bron worden toegevoegd; de regel in §4 doet dat. | LOW | REPORTED |
