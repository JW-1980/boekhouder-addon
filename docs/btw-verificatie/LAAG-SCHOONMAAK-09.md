# Verificatie van de btw-code `LAAG-SCHOONMAAK-09`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`. Het is
geschreven op **1 november 2026**; op **23 november 2026** is de historische rij afgerond en zijn
status en opmerking bijgewerkt.

**Werkwijze.** Dezelfde als bij `HOOG-21` (zie `docs/btw-verificatie/HOOG-21.md` §2). De vijf velden
die de status bepalen zijn **tarief**, **rubriek**, **basisregel**, **geldigheidsdatums** en
**aftrekbaarheid**. `naam`, `btw_aangifte`, `grondslag`, `peilregel` en `opmerking` zijn mee
gecontroleerd.

---

## 1. De rijen zoals ze nu in de tabel staan

`LAAG-SCHOONMAAK-09` heeft twee rijen in `data/btw/btw-codes-2026.csv`.

```csv
LAAG-SCHOONMAAK-09;Schoonmaakwerkzaamheden binnen woningen - verlaagd tarief;9%;verkoop;1b;nee;betaald;factuur;Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 20;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Schoonmaakwerkzaamheden binnen woningen (tabel I onderdeel b post 20). Geen leeftijdseis voor de woning, anders dan bij post 8 en 19 van LAAG-BOUW-09. Buiten de post vallen schoonmaak aan de buitenkant zoals gevelreiniging en glazenwassen, en de specifieke diensten die niet tot het normale werk van een schoonmaker horen, zoals schoorsteenvegen, CV-reiniging, parket in de was zetten, hogedrukreiniging, brand- en roetreiniging, schoonmaak bij zware vervuiling, waterschade en ontruiming. Geverifieerd 1-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a en tabel I onderdeel b post 20 in de toestand 1-1-2026, het Besluit toelichting tabel I 2026 paragraaf 5 bij post b 20, en de Toelichting btw-aangifte 2026 p. 11 (rubriek 1b). Besluit RA-13 en R2-BTW-P5. Zie docs/btw-verificatie/LAAG-SCHOONMAAK-09.md voor de bron per veld.
LAAG-SCHOONMAAK-09;Schoonmaakwerkzaamheden binnen woningen - verlaagd tarief;9%;verkoop;1b;nee;betaald;factuur;Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 20;2020-01-01;2025-12-31;verschuldigdheid;geverifieerd;Geverifieerd 23-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a en tabel I onderdeel b post 20 in de toestanden 2020-01-01 tot en met 2026-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Schoonmaakwerkzaamheden binnen woningen, rubriek 1b. Geen leeftijdseis voor de woning. Buiten de post vallen schoonmaak aan de buitenkant en specifieke diensten die niet tot het normale werk van een schoonmaker horen. De btw-aangifte over 2020-2023 kan alleen na een uitdrukkelijke bevestiging van de gebruiker (besluit BTW-HIST-1). Zie docs/btw-verificatie/LAAG-SCHOONMAAK-09.md.
```

### Rij A — geldig 2026-01-01 t/m 9999-12-31

| Kolom | Waarde |
|---|---|
| code | `LAAG-SCHOONMAAK-09` |
| naam | Schoonmaakwerkzaamheden binnen woningen - verlaagd tarief |
| tarief | 9% |
| categorie | verkoop |
| rubriek_btw_aangifte | 1b |
| voorbelasting_aftrekbaar | nee |
| btw_aangifte | betaald |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 20 |
| geldig_van | 2026-01-01 |
| geldig_tot | 9999-12-31 |
| peilregel | verschuldigdheid |
| status | geverifieerd |
| opmerking | Schoonmaakwerkzaamheden binnen woningen (tabel I onderdeel b post 20). Geen leeftijdseis voor de woning, anders dan bij post 8 en 19 van LAAG-BOUW-09. Buiten de post vallen schoonmaak aan de buitenkant zoals gevelreiniging en glazenwassen, en de specifieke diensten die niet tot het normale werk van een schoonmaker horen, zoals schoorsteenvegen, CV-reiniging, parket in de was zetten, hogedrukreiniging, brand- en roetreiniging, schoonmaak bij zware vervuiling, waterschade en ontruiming. Geverifieerd 1-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a en tabel I onderdeel b post 20 in de toestand 1-1-2026, het Besluit toelichting tabel I 2026 paragraaf 5 bij post b 20, en de Toelichting btw-aangifte 2026 p. 11 (rubriek 1b). Besluit RA-13 en R2-BTW-P5. Zie docs/btw-verificatie/LAAG-SCHOONMAAK-09.md voor de bron per veld. |

### Rij B — geldig 2020-01-01 t/m 2025-12-31

Alle kolommen zijn gelijk aan rij A, behalve:

| Kolom | Waarde |
|---|---|
| geldig_van | 2020-01-01 |
| geldig_tot | 2025-12-31 |
| status | geverifieerd |
| opmerking | Geverifieerd 23-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a en tabel I onderdeel b post 20 in de toestanden 2020-01-01 tot en met 2026-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Schoonmaakwerkzaamheden binnen woningen, rubriek 1b. Geen leeftijdseis voor de woning. Buiten de post vallen schoonmaak aan de buitenkant en specifieke diensten die niet tot het normale werk van een schoonmaker horen. De btw-aangifte over 2020-2023 kan alleen na een uitdrukkelijke bevestiging van de gebruiker (besluit BTW-HIST-1). Zie docs/btw-verificatie/LAAG-SCHOONMAAK-09.md. |

---

## 2. Uitkomst per veld

Geraadpleegd op **1 november 2026** en opnieuw op **23 november 2026**. De bronnen staan met hun
volledige URL in §5.

### Rij A (2026-01-01 t/m 9999-12-31)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Wet OB 1968 art. 9 lid 2 onderdeel a, toestand 1-1-2026: "9 percent voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel I". Post b 20 staat in tabel I. Ook: *Btw-tarief werkzaamheden aan woningen*: "Ook het schoonmaken in woningen valt onder het 9%-tarief." |
| rubriek_btw_aangifte | `1b` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 11 ("1a en 1b Leveringen/diensten belast met hoog of laag tarief"); Stichting en Vereniging Loket (21-9-2026): 1b is "laag tarief" tegen 9%. De rubriekentabel 2026 kent 1b met status `geverifieerd`. |
| basisregel | `Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 20` | **bevestigd** | Post b 20 luidt letterlijk: "het verrichten van schoonmaakwerkzaamheden binnen woningen". De verwijzing klopt tot op het postnummer. |
| geldig_van | `2026-01-01` | **bevestigd** | Post b 20 bestaat op 1-1-2026 en is op die datum niet gewijzigd. De datum is de jaargrens van de dataset en sluit aan op `geldig_tot` 2025-12-31 van rij B. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 1-11-2026 is er geen einddatum van post b 20 bekend. Dit is **geen** bevestiging dat 9% tot 9999 geldt: een wijziging van tabel I hoort een nieuwe rij te worden (I3, D6). Zie bevinding S-3. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd** | Art. 2 Wet OB 1968: alleen de belasting ter zake van prestaties **aan** de ondernemer is aftrekbaar. `btw_aangifte = betaald` hoort bij rubriek 1. |
| btw_aangifte | `betaald` | **bevestigd** | *Toelichting btw-aangifte 2026* p. 11: bij 1b vult u in de kolom "Btw" het btw-bedrag over de eigen omzet in. |
| grondslag | `factuur` | **bevestigd** | Art. 8 lid 1 Wet OB 1968: "De belasting wordt berekend over de vergoeding." |
| categorie | `verkoop` | **bevestigd** | De code dekt de btw over de eigen schoonmaakdienst, niet de inkoopkant. |
| peilregel | `verschuldigdheid` | **bevestigd** | Binnen 2026 valt geen tariefwijziging. `verschuldigdheid` is de normale regel. |
| naam | `Schoonmaakwerkzaamheden binnen woningen - verlaagd tarief` | **bevestigd** | Dekt post b 20 woordelijk ("schoonmaakwerkzaamheden binnen woningen"). |
| opmerking | `Alleen schoonmaak binnen woningen. Geen leeftijdseis voor de woning (anders dan post 8 en 19 bij LAAG-BOUW-09). Besluit RA-13 en R2-BTW-P5.` | **bevestigd, maar onvolledig** | Beide beweringen kloppen: post b 20 kent geen ouderdomseis, en *Btw-tarief werkzaamheden aan woningen* zegt uitdrukkelijk "Hierbij hoeft de woning niet ouder dan 2 jaar te zijn." Wat ontbreekt, zijn de uitsluitingen: schoonmaak aan de **buitenkant** (gevelreiniging, glazenwassen) en **specifieke** schoonmaakdiensten binnen woningen (schoorsteenvegen, CV-reiniging, parket in de was zetten, hogedrukreiniging van portieken, brand- en roetreiniging, zware vervuiling, waterschade, ontruiming) vallen **buiten** de post (Besluit toelichting tabel I 2026, paragraaf 5 bij post b 20, onderdeel 2). Zie bevinding S-1. |

### Rij B (2020-01-01 t/m 2025-12-31)

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `9%` | **bevestigd** | Art. 9 lid 2 onderdeel a in de toestand 1-1-2020 en in de toestand 1-1-2025: telkens "9 percent [...] genoemd in de bij deze wet behorende tabel I". |
| basisregel | `Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 20` | **bevestigd** | Post b 20 heeft in de toestand 1-1-2020 en in de toestand 1-1-2025 dezelfde tekst: "het verrichten van schoonmaakwerkzaamheden binnen woningen". |
| geldig_van | `2020-01-01` | **bevestigd** | De toestand 1-1-2020 geeft 9% en bevat post b 20; de rij begint op een moment waarop de waarde klopt. |
| geldig_tot | `2025-12-31` | **bevestigd** | De toestand 1-1-2025 (geldend t/m 31-12-2025) geeft nog 9%; de rij sluit aan op rij A zonder gat en zonder overlap. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd** | Als rij A (art. 2 Wet OB 1968). |
| btw_aangifte | `betaald` | **bevestigd** | Als rij A. |
| grondslag | `factuur` | **bevestigd** | Als rij A (art. 8 lid 1). |
| categorie | `verkoop` | **bevestigd** | Als rij A. |
| peilregel | `verschuldigdheid` | **bevestigd** | Binnen 2020-2025 valt geen tariefwijziging. |
| naam | `Schoonmaakwerkzaamheden binnen woningen - verlaagd tarief` | **bevestigd** | Als rij A. |
| **rubriek_btw_aangifte** | `1b` | **bevestigd voor 2020-2025** | 2024: *Toelichting btw-aangifte 2024* p. 9; 2025: *Toelichting btw-aangifte 2025* p. 10. Voor 2020-2023 is de rubriek via het Web Archive gestaafd in `docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md` tot en met `RUBRIEKEN-2023.md`; `CONCLUSIE.md` §1 en §3 noemen 1a/1b in alle vier jaren gelijk. |
| opmerking | zie rij B hierboven | **bevestigd** | De nieuwe opmerking noemt de bronnen per jaar en de bevestigingsvoorwaarde voor 2020-2023. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **A — 2026-01-01 t/m 9999-12-31** | **mag naar `geverifieerd`.** Tarief, rubriek, basisregel, geldigheidsdatums en aftrekbaarheid zijn alle vijf bevestigd. De `opmerking` noemt de uitsluitingen (bevinding S-1). |
| **B — 2020-01-01 t/m 2025-12-31** | **mag naar `geverifieerd`.** Tarief, basisregel, rubriek, geldigheidsdatums en aftrekbaarheid zijn voor 2020-2025 bevestigd. |

**Voor de code als geheel:** beide rijen staan op `geverifieerd`. R03 valt voor deze code weg; R04
staat dat niet in de weg, omdat rubriek 1b voor 2020-2026 `geverifieerd` is.

---

## 4. De regel die in `opmerking` moet komen

**Rij A (2026-01-01 t/m 9999-12-31), bij de statuswissel naar `geverifieerd`:**

```
Schoonmaakwerkzaamheden binnen woningen (tabel I onderdeel b post 20). Geen leeftijdseis voor de woning, anders dan bij post 8 en 19 van LAAG-BOUW-09. Buiten de post vallen schoonmaak aan de buitenkant zoals gevelreiniging en glazenwassen, en de specifieke diensten die niet tot het normale werk van een schoonmaker horen, zoals schoorsteenvegen, CV-reiniging, parket in de was zetten, hogedrukreiniging, brand- en roetreiniging, schoonmaak bij zware vervuiling, waterschade en ontruiming. Geverifieerd 1-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a en tabel I onderdeel b post 20 in de toestand 1-1-2026, het Besluit toelichting tabel I 2026 paragraaf 5 bij post b 20, en de Toelichting btw-aangifte 2026 p. 11 (rubriek 1b). Besluit RA-13 en R2-BTW-P5.
```

**Rij B (2020-01-01 t/m 2025-12-31), bij de statuswissel naar `geverifieerd`:**

```
Geverifieerd 23-11-2026 tegen Wet OB 1968 art. 9 lid 2 onderdeel a en tabel I onderdeel b post 20 in de toestanden 2020-01-01 tot en met 2026-01-01, de rubriekentabel 2020-2025 en de Toelichting btw-aangifte van die jaren. Schoonmaakwerkzaamheden binnen woningen, rubriek 1b. Geen leeftijdseis voor de woning. Buiten de post vallen schoonmaak aan de buitenkant en specifieke diensten die niet tot het normale werk van een schoonmaker horen. De btw-aangifte over 2020-2023 kan alleen na een uitdrukkelijke bevestiging van de gebruiker (besluit BTW-HIST-1). Zie docs/btw-verificatie/LAAG-SCHOONMAAK-09.md.
```

Beide regels bevatten **geen puntkomma** (`CLAUDE.md` §0.7 D5); zie `HOOG-21.md` bevinding H-4.

---

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Tabel I onderdeel b post 20: "het verrichten van schoonmaakwerkzaamheden binnen woningen"; art. 9 lid 2 onderdeel a; art. 8 lid 1; art. 2. | 1-11-2026 |
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) | Post b 20 met dezelfde tekst. | 1-11-2026 |
| [Wet OB 1968, toestand 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Idem, geldend t/m 31-12-2025. | 1-11-2026 |
| [Tabel I, toestand 1-1-2021](https://wetten.overheid.nl/jci1.3:c:BWBR0002629&bijlage=I&z=2021-01-01&g=2021-01-01) | Post b 20 gevonden; dezelfde controle voor 2022-2024 staat in `2020-2025/WET-TARIEVEN.md` §2-§3. | 23-11-2026 |
| `docs/btw-verificatie/2020-2025/WET-TARIEVEN.md` | Onderdeel b, waaronder post 20, is in de hele periode 2020-2025 ongewijzigd (r. 78-85). | 23-11-2026 |
| `docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md` tot en met `RUBRIEKEN-2023.md` en `CONCLUSIE.md` §1 en §3 | 1a/1b zijn in 2020-2023 gelijk; 1b is bevestigd. | 23-11-2026 |
| [Besluit omzetbelasting toelichting tabel I, geldend 1-1-2026](https://wetten.overheid.nl/BWBR0052086/2026-01-01/0) | Paragraaf 5 bij post b 20, onderdeel 2: "Schoonmaakwerk in de woning valt onder het verlaagde btw-tarief. Schoonmaakwerkzaamheden aan de buitenkant van woningen, zoals gevelreiniging en glazenwassen, alsmede specifieke schoonmaakdiensten binnen woningen, zoals schoorsteenvegen en CV-reiniging en andere niet tot de normale werkzaamheden van een schoonmaker behorende diensten vallen buiten de reikwijdte van de post." | 1-11-2026 |
| [Btw-tarief werkzaamheden aan woningen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/diensten_9_btw/werkzaamheden_aan_woningen) | "Ook het schoonmaken in woningen valt onder het 9%-tarief. Hierbij hoeft de woning niet ouder dan 2 jaar te zijn." | 1-11-2026 |
| [Toelichting btw-aangifte 2026 (pdf)](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 11: "1a en 1b Leveringen/diensten belast met hoog of laag tarief." | 1-11-2026 |
| [Toelichting btw-aangifte 2025 (pdf)](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t53fd.pdf) | P. 10: dezelfde tekst. | 1-11-2026 |
| [Toelichting btw-aangifte 2024 (pdf)](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t42fd.pdf) | P. 9: dezelfde tekst. | 1-11-2026 |
| [Invullen rubrieken (Stichting en Vereniging Loket, 21-9-2026)](https://stichtingenvereniging.belastingdienst.nl/aangifte/aangifte-omzetbelasting/invullen-rubrieken/) | "1b Leveringen/diensten belast met laag tarief [...] tegen het 9%-tarief (laag tarief)". | 1-11-2026 |
| [Brochurepagina Toelichting bij de btw-aangifte](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/themaoverstijgend/brochures_en_publicaties/toelichting_bij_de_digitale_aangifte_omzetbelasting) | Alleen 2024, 2025 en 2026 beschikbaar op 1-11-2026. | 1-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| S-1 | De `opmerking` noemt de uitsluitingen van post b 20 niet: schoonmaak aan de buitenkant en specifieke diensten zoals schoorsteenvegen en CV-reiniging. | `data/btw/btw-codes-2026.csv` regel 48 tegenover Besluit toelichting tabel I 2026, paragraaf 5 bij post b 20, onderdeel 2. | Schoorsteenvegen en CV-reiniging worden ten onrechte als 9% geboekt. Dat is te weinig btw, met naheffingsrisico. | MEDIUM | REPORTED | De `opmerking` vervangen door de regel in §4, die de uitsluitingen noemt. |
| S-2 | De rubriek over 2020-2023 was op 1-11-2026 niet bij de Belastingdienst te downloaden. | De brochurepagina bood alleen 2024-2026 aan. | Opgelost met het Web Archive: `2020-2025/RUBRIEKEN-2020.md` tot en met `RUBRIEKEN-2023.md` en `CONCLUSIE.md` §2 bevestigen 1b in alle vier jaren. | MEDIUM | **RESOLVED** | Rij B op `geverifieerd` gezet op 23-11-2026. |
| S-3 | `geldig_tot = 9999-12-31` is een sentinel. | Geen bron noemt een einddatum. Zie `HOOG-21.md` bevinding H-3 over de aanhangige wetsvoorstellen op tabel I. | De sentinel is geen toekomstgarantie. | INFORMATIONAL | REPORTED | Geen actie: een wijziging hoort een nieuwe rij te worden (I3, D6). |

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23.

**Afronding 23-11-2026.** Dezelfde bronnen zijn opnieuw gelezen; de historische rij staat nu op
`geverifieerd`. De bronopmerking noemt de toestanden 2020-2026, de rubriekentabel 2020-2025 en de
bevestigingsvoorwaarde voor de aangifte over 2020-2023.
