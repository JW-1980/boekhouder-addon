# Verificatie van de btw-code `INKOOP-09`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **20 november 2026**. De tabel is in deze ronde **niet** gewijzigd: dit rapport legt
vast wat is gecontroleerd en welke statuswissel daarna verantwoord is.

**Werkwijze.** Van beide rijen zijn de vijf velden gecontroleerd die samen `geverifieerd` bepalen:
**tarief**, **rubriek**, **basisregel**, **geldigheidsdatums** en **aftrekbaarheid**. Daarnaast zijn
`naam`, `btw_aangifte`, `grondslag`, `peilregel` en `opmerking` tegen de bron gelegd. `code` en
`status` zijn interne velden en tellen niet mee.

---

## 1. De rijen zoals ze in de tabel staan

`INKOOP-09` heeft twee rijen:

```csv
INKOOP-09;Inkoop goederen/diensten met 9% btw;9%;inkoop;-;ja;aftrek;factuur;Wet OB 1968 art. 15 lid 1 onderdeel a;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Aftrekbaar, naar rubriek 5b.
INKOOP-09;Inkoop goederen/diensten met 9% btw;9%;inkoop;-;ja;aftrek;factuur;Wet OB 1968 art. 15 lid 1 onderdeel a;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BV60 met de waarden van de 2026-rij. OA-04: tarief en wettekst 2020-2025 ongewijzigd. Rubriek 2024-2025 bevestigd (BD-TOEL24 en BD-TOEL25). Rubriek 2020-2023 gestaafd met de Toelichting bij de aangifte omzetbelasting van dat jaar (Web Archive, zie docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot en met RUBRIEKEN-2023.md). De btw-aangifte over 2020-2023 kan alleen na een uitdrukkelijke bevestiging van de gebruiker (besluit BTW-HIST-1, zie docs/BEKENDE-BEPERKINGEN.md). De status blijft te-valideren tot de rij volgens de werkwijze van docs/BTW-CODES-VERIFICATIE.md als geheel is afgesloten.
```

### Rij A — 2026-01-01 t/m 9999-12-31

| Kolom | Waarde |
|---|---|
| code | `INKOOP-09` |
| naam | Inkoop goederen/diensten met 9% btw |
| tarief | 9% |
| categorie | inkoop |
| rubriek_btw_aangifte | `-` |
| voorbelasting_aftrekbaar | ja |
| btw_aangifte | aftrek |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 15 lid 1 onderdeel a |
| geldig_van | 2026-01-01 |
| geldig_tot | 9999-12-31 |
| peilregel | verschuldigdheid |
| status | te-valideren |

### Rij B — 2020-01-01 t/m 2025-12-31

Alle kolommen zijn gelijk aan rij A, behalve `geldig_van`, `geldig_tot` en `opmerking`.

---

## 2. Uitkomst per veld

Geraadpleegd op **20 november 2026**.

### Rij A (2026)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Wet OB 1968 art. 9 lid 2 onderdeel a: 9% voor goederen en diensten in tabel I. *Tarieven en vrijstellingen* noemt 9% het verlaagde tarief. |
| rubriek_btw_aangifte | `-` | **bevestigd** | Een gewone inkoopfactuur heeft geen eigen rubriek 1 t/m 4. De voorbelasting gaat naar **5b**. *Toelichting btw-aangifte 2026* hoofdstuk 5: 5b is de Nederlandse btw die aan u in rekening is gebracht, voor zover aftrekbaar. De tabel gebruikt `-` omdat `btw_aangifte = aftrek` de route naar 5b bepaalt. |
| basisregel | `Wet OB 1968 art. 15 lid 1 onderdeel a` | **bevestigd** | Art. 15 lid 1 onderdeel a geeft het recht op aftrek van de belasting die aan de ondernemer in rekening is gebracht. De verwijzing is volledig en zonder verschuiving. |
| geldig_van | `2026-01-01` | **bevestigd** | De toestand 1-1-2026 kent 9% en het aftrekrecht; de rij begint op de jaargrens en sluit aan op `geldig_tot` 2025-12-31 van rij B. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 20-11-2026 is geen einddatum van het 9%-tarief of van art. 15 lid 1 onderdeel a bekend. De sentinel betekent “geen einddatum”; een latere wijziging hoort een nieuwe rij te worden (I3). |
| voorbelasting_aftrekbaar | `ja` | **bevestigd als hoofdregel** | Art. 15 lid 1 onderdeel a. De uitsluitingen (bijvoorbeeld privégebruik, BUA of KOR) zijn algemene beperkingen en horen niet in deze code; de code zegt alleen dat de btw in beginsel als voorbelasting aftrekbaar is. |
| btw_aangifte | `aftrek` | **bevestigd** | De code is een inkoopcode; de btw wordt niet als verschuldigde omzet aangegeven, maar als voorbelasting afgetrokken. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1 Wet OB 1968 rekent de belasting over de vergoeding; bij een inkoopfactuur is dat het factuurbedrag. |
| categorie | `inkoop` | **bevestigd** | Het betreft een prestatie die aan de ondernemer is verricht; de code staat aan de inkoopkant. |
| peilregel | `verschuldigdheid` | **bevestigd voor het tarief** | Het 9%-tarief is in 2020-2026 niet gewijzigd; de peilregel kan hier geen ander tarief opleveren. |
| naam | `Inkoop goederen/diensten met 9% btw` | **bevestigd** | De naam beschrijft precies een inkoop tegen het verlaagde tarief. |
| opmerking | `Aftrekbaar, naar rubriek 5b.` | **bevestigd** | De mededeling is juist; bij een statuswissel wordt zij aangevuld met de bron en het rapport. |

### Rij B (2020-2025)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Art. 9 lid 2 onderdeel a jo. tabel I in de toestanden 1-1-2020 en 1-1-2025; 9% is in de hele periode ongewijzigd (`docs/btw-verificatie/2020-2025/CONCLUSIE-WET.md` en `docs/btw-verificatie/LAAG-09.md`). |
| rubriek_btw_aangifte | `-` | **bevestigd** | Als rij A. De voorbelasting gaat naar 5b. |
| basisregel | `Wet OB 1968 art. 15 lid 1 onderdeel a` | **bevestigd** | Art. 15 lid 1 onderdeel a is in 2020-2025 ongewijzigd; de wijzigingen in art. 15 zitten in lid 2 en een nieuw lid 5 (`CONCLUSIE-WET.md`). |
| geldig_van | `2020-01-01` | **bevestigd** | De toestand 1-1-2020 kent 9% en het aftrekrecht; de rij begint op de jaargrens. |
| geldig_tot | `2025-12-31` | **bevestigd** | De toestand 1-1-2025 kent 9% en het aftrekrecht; de rij eindigt waar rij A begint, zonder gat of overlap. |
| voorbelasting_aftrekbaar | `ja` | **bevestigd als hoofdregel** | Als rij A. |
| btw_aangifte | `aftrek` | **bevestigd** | Als rij A. |
| grondslag | `factuur` | **bevestigd** | Als rij A (art. 8 lid 1). |
| categorie | `inkoop` | **bevestigd** | Als rij A. |
| peilregel | `verschuldigdheid` | **bevestigd voor het tarief** | 9% is in 2020-2025 niet gewijzigd. |
| naam | `Inkoop goederen/diensten met 9% btw` | **bevestigd** | Als rij A. |
| opmerking | zie rij B | **bevestigd, maar te lang voor een gesloten rij** | De inhoud is juist. De laatste volzin zegt dat de status blijft wachten; na de statuswissel hoort daar de bron en het rapport te staan. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **A — 2026-01-01 t/m 9999-12-31** | **mag naar `geverifieerd`.** Tarief, rubriek, basisregel, geldigheidsdatums en aftrekbaarheid zijn bevestigd. |
| **B — 2020-01-01 t/m 2025-12-31** | **mag naar `geverifieerd`.** Tarief en art. 15 zijn voor de hele periode bevestigd; de rubriek 5b is voor 2020-2025 in `data/belasting/btw-aangifte-rubrieken.csv` geverifieerd. |

**Voor de code als geheel:** de statuswissel kan in één keer voor beide rijen. De btw-aangifte over
2020-2023 blijft wel de bestaande bevestiging van BTW-HIST-1 vragen; dat is een productvoorwaarde en
geen eigenschap van deze code.

---

## 4. Voorgestelde `opmerking` bij de statuswissel

Zonder puntkomma, omdat `;` het scheidingsteken van de CSV is.

**Rij A:**

```
Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I, art. 15 lid 1 onderdeel a en de Toelichting btw-aangifte 2026 hoofdstuk 5. Het 9%-tarief en het recht op aftrek als voorbelasting in rubriek 5b zijn bevestigd. Zie docs/btw-verificatie/INKOOP-09.md.
```

**Rij B:**

```
Geverifieerd 20-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I en art. 15 lid 1 onderdeel a in de toestanden 2020-01-01 en 2025-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Het 9%-tarief en de aftrek in rubriek 5b zijn voor 2020-2025 bevestigd. Zie docs/btw-verificatie/INKOOP-09.md en docs/btw-verificatie/2020-2025/CONCLUSIE-WET.md.
```

---

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 9 lid 2 onderdeel a noemt 9% voor tabel I. Art. 15 lid 1 onderdeel a geeft het recht op aftrek van de belasting die aan de ondernemer in rekening is gebracht. | 20-11-2026 |
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) en [1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Zelfde 9%-tarief en dezelfde aftrektitel; art. 9 lid 2 onderdeel a en art. 15 lid 1 onderdeel a zijn in 2020-2025 ongewijzigd (`CONCLUSIE-WET.md`). | 20-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | Hoofdstuk 5: rubriek 5b is de Nederlandse btw die aan u in rekening is gebracht en die aftrekbaar is. | 20-11-2026 |
| `data/belasting/btw-aangifte-rubrieken.csv` | 5b is voor 2020-2026 `geverifieerd` met de Toelichting van het betreffende jaar als bron. | 20-11-2026 |
| `docs/btw-verificatie/2020-2025/CONCLUSIE-WET.md` en `docs/btw-verificatie/LAAG-09.md` | Art. 9 lid 2 onderdeel a en art. 15 lid 1 onderdeel a zijn in 2020-2025 ongewijzigd; 9% is bevestigd. | 20-11-2026 |
| `data/btw/btw-codes-2026.csv` en `crates/boekhoud-core/tests/seed_data.rs` | De code is een inkoopcode met `btw_aangifte = aftrek`; een inkoopcode zonder verlegging heeft geen verkooprubriek. | 20-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| I09-1 | De 2026-opmerking noemt alleen “naar rubriek 5b” en nog geen bron of rapport. | `data/btw/btw-codes-2026.csv` | Een `geverifieerde` rij moet de bron noemen; de voorgestelde regel in §4 vult dit aan. | LOW | REPORTED |
| I09-2 | De historische opmerking eindigt met “De status blijft te-valideren”. | rij B | Na de statuswissel is die volzin niet meer juist; de voorgestelde regel in §4 vervangt haar. | LOW | REPORTED |

Geen afwijking in tarief, rubriek, basisregel, datums of aftrekbaarheid gevonden.
