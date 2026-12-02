# VRIJ-LEVERING-ONROEREND — verificatie van de btw-code

> **Achterhaald op 1 november 2026 (na dit rapport).** De rubriek over 2020-2023 is alsnog
> gestaafd in [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5. De conclusie hieronder dat de
> historische rij `te-valideren` blijft, vervalt daarmee; de rij staat op `geverifieerd`. De velden
> en bronnen in dit rapport blijven ongewijzigd geldig.

**Verificatierapport.** Opgesteld op 1 november 2026. Bronnen geraadpleegd op 1 november 2026.
**Rijen in `data/btw/btw-codes-2026.csv`:** 2 (2026-01-01 en 2020-01-01 t/m 2025-12-31).
**Eindoordeel:** **deels.** De **2026-rij mag naar `geverifieerd`**; de **2020-2025-rij niet**, omdat de
rubriek daar voor 2020-2023 ONBEKEND is en ik de Toelichtingen van 2024-2025 niet heb kunnen lezen. De
code als geheel gaat daarom nog niet naar `geverifieerd`.

## 1. De huidige rijen

```text
VRIJ-LEVERING-ONROEREND;Levering van onroerende zaak - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel a;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Vrijgesteld en niet in de btw-aangifte. Niet voor een gebouw tot en met 2 jaar na eerste ingebruikneming of een bouwterrein (onderdeel a onder 1 - dan HOOG-21). Bij een keuze voor belaste levering (onderdeel a onder 2) is de btw verlegd (Uitvoeringsbesluit OB 1968 art. 24ba lid 1 onderdeel a - dan VERLEGD-NL). Vervangt VRIJ-WONING (besluit RA-07 en BTWC-04).
```

```text
VRIJ-LEVERING-ONROEREND;Levering van onroerende zaak - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel a;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BTWC-03 (R2-BTW-P8) met de waarden van de 2026-rij. Tarief en basisregel gecontroleerd tegen Wet OB 1968 toestanden 2020-01-01 t/m 2025-01-01. Rubriek 2024-2025 volgens de Toelichting btw-aangifte. Rubriek 2020-2023 ONBEKEND (O23).
```

## 2. Bronnen

| ID | Bron | Wat is gelezen |
|---|---|---|
| W-OB-26 | Wet OB 1968, toestand **2026-01-01**: art. 11 lid 1 onderdeel a (1° en 2°), lid 5 en lid 6 | [wetten.overheid.nl/BWBR0002629/2026-01-01](https://wetten.overheid.nl/BWBR0002629/2026-01-01) |
| W-OB-20/25 | Idem, toestanden 2020-01-01 en 2025-01-01 | idem |
| W-UBOB-26 | Uitvoeringsbesluit omzetbelasting 1968, toestand **2026-01-01**, artikel 24ba lid 1 | [wetten.overheid.nl/BWBR0002633/2026-01-01](https://wetten.overheid.nl/BWBR0002633/2026-01-01) |
| BD-VRIJ-ALG | Belastingdienst, *Wat moet u doen als u vrijgestelde goederen of diensten levert?* | [belastingdienst.nl …/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert) |
| BD-ONROEREND | Belastingdienst, *Vrijstelling onroerende zaken* (alleen als ingang gebruikt; de inhoud is niet in deze verificatie verwerkt) | [belastingdienst.nl …/vrijstellingen/vrijstelling_onroerende_zaken](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/vrijstelling_onroerende_zaken) |

## 3. Per veld — rij 2026-01-01

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **bevestigd** | W-OB-26 art. 11 lid 1, aanhef en onderdeel a. |
| rubriek_btw_aangifte | `-` | **bevestigd** | BD-VRIJ-ALG: *"Over vrijgestelde omzet hoeft u geen btw-aangifte te doen."* |
| voorbelasting_aftrekbaar | nee | **bevestigd** | BD-VRIJ-ALG: *"U mag de btw die u hiervoor hebt betaald over kosten en inkoop niet aftrekken in uw btw-aangifte."* (Herziening bij een eerder geclaimde aftrek is een aparte regeling en raakt dit veld niet.) |
| basisregel | Wet OB 1968 art. 11 lid 1 onderdeel a | **bevestigd** | Zie §4. |
| geldig_van | 2026-01-01 | **bevestigd** | Nieuwe rij in de codetabel 2026 (vervangt `VRIJ-WONING`, besluit RA-07). Onderdeel a is in de toestanden 2020-01-01, 2025-01-01 en 2026-01-01 woordelijk gelijk. |
| geldig_tot | 9999-12-31 | **bevestigd** | Geen wettelijke einddatum; sentinel van de tabel. |

## 4. De basisregel en de opmerking, letterlijk getoetst

> **Onderdeel a:** *"de levering van onroerende zaken en van rechten waaraan deze zijn onderworpen, met
> uitzondering van: 1°. de levering van een gebouw of een gedeelte van een gebouw en het erbij behorend
> terrein vóór, op of uiterlijk twee jaren na het tijdstip van eerste ingebruikneming, alsmede de levering
> van een bouwterrein; 2°. leveringen, andere dan die bedoeld onder 1°, aan personen die de onroerende zaak
> gebruiken voor doeleinden waarvoor een volledig of nagenoeg volledig recht op aftrek van belasting op de
> voet van artikel 15 bestaat, mits de ondernemer die de levering verricht en degene aan wie wordt geleverd,
> blijkens de notariële akte van levering daarvoor hebben gekozen …"*

> **Uitvoeringsbesluit OB 1968 art. 24ba lid 1:** *"Als gevallen als bedoeld in artikel 12, vijfde lid, van
> de wet, worden mede aangewezen de gevallen waarin: a. een onroerende zaak of een recht waaraan deze is
> onderworpen, wordt geleverd met toepassing van artikel 11, eerste lid, onderdeel a, 2°, van de wet;"*

Daarmee zijn de drie beweringen in de opmerking bevestigd:

| Bewering in de opmerking | Oordeel |
|---|---|
| "Niet voor een gebouw tot en met 2 jaar na eerste ingebruikneming of een bouwterrein (onderdeel a onder 1 - dan HOOG-21)" | **bevestigd** — letterlijk in onderdeel a onder 1°. Dat het dan `HOOG-21` is, is een projectbesluit en geen deel van deze verificatie. |
| "Bij een keuze voor belaste levering (onderdeel a onder 2) is de btw verlegd (art. 24ba lid 1 onderdeel a - dan VERLEGD-NL)" | **bevestigd** — art. 24ba lid 1 onderdeel a wijst precies dat geval aan als verleggingsgeval. |
| "Vrijgesteld en niet in de btw-aangifte" | **bevestigd** — BD-VRIJ-ALG. |

Aanvulling die de rij niet noemt (geen fout, wel relevant): lid 5 bepaalt wat een "gebouw" en "erbij
behorend terrein" is en wanneer een verbouwing opnieuw als eerste ingebruikneming telt; lid 6 definieert
"bouwterrein". Ernst: **INFORMATIONAL**. Status: **REPORTED**.

## 5. Per veld — rij 2020-01-01 t/m 2025-12-31

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **bevestigd** | Onderdeel a is in de toestanden 2020-01-01 en 2025-01-01 gelijk aan 2026-01-01. |
| rubriek_btw_aangifte | `-` | **ONBEKEND** | De rij zegt zelf ONBEKEND voor 2020-2023 (O23); voor 2024-2025 beroept zij zich op de Toelichting, die ik niet kon lezen. Geen eigen bevestiging voor enig jaar van deze rij. |
| voorbelasting_aftrekbaar | nee | **bevestigd** | BD-VRIJ-ALG. |
| basisregel | Wet OB 1968 art. 11 lid 1 onderdeel a | **bevestigd** | Woordelijk gelijk in 2020-01-01, 2025-01-01 en 2026-01-01. |
| geldig_van / geldig_tot | 2020-01-01 / 2025-12-31 | **bevestigd** | Sluit aan op de 2026-rij zonder gat of overlap. |

## 6. Bevinding

**L-1 — de rubriek van 2020-2023 blijft ONBEKEND en die van 2024-2025 is niet zelf gecontroleerd.**
Zelfde grond en ernst als O-1 bij [`VRIJ-ONDERWIJS`](VRIJ-ONDERWIJS.md). De bewering in de rij dat tarief
en basisregel tegen de toestanden 2020-01-01 tot en met 2025-01-01 zijn gecontroleerd, **bevestig ik**:
onderdeel a is in al die toestanden gelijk. Ernst: **MEDIUM**. Status: **REPORTED**.

## 7. Opmerking-regel bij een statuswissel

Voor de **2026-rij**:

```text
Geverifieerd 1 november 2026 tegen Wet OB 1968 art. 11 lid 1 onderdeel a en lid 5 en 6 (toestand 2026-01-01), Uitvoeringsbesluit OB 1968 art. 24ba lid 1 onderdeel a en Belastingdienst.nl. De levering van een onroerende zaak en van rechten waaraan deze is onderworpen is vrijgesteld, behalve de levering van een gebouw of een gedeelte daarvan met het erbij behorende terrein vóór, op of uiterlijk twee jaar na de eerste ingebruikneming en de levering van een bouwterrein (onderdeel a onder 1 - dan HOOG-21), en behalve de levering met keuze aan een afnemer met volledig of nagenoeg volledig recht op aftrek (onderdeel a onder 2 - dan is de btw verlegd op grond van art. 24ba lid 1 onderdeel a en geldt VERLEGD-NL). Na een verbouwing die een vervaardigd goed oplevert, telt de ingebruikneming opnieuw als eerste ingebruikneming (lid 5). Niet in de btw-aangifte. Vervangt VRIJ-WONING (besluit RA-07 en BTWC-04).
```

De volledige regel, alleen als voorstel en **niet toegepast**:

```text
VRIJ-LEVERING-ONROEREND;Levering van onroerende zaak - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel a;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;<de opmerking hierboven>
```

## 8. Eindoordeel

| Rij | Tarief | Rubriek | Basisregel | Datums | Aftrek | Mag naar `geverifieerd`? |
|---|---|---|---|---|---|---|
| 2026-01-01 | bevestigd | bevestigd | bevestigd | bevestigd | bevestigd | **ja** |
| 2020-01-01 t/m 2025-12-31 | bevestigd | **ONBEKEND** | bevestigd | bevestigd | bevestigd | **nee** (L-1) |

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23; de status
is in die levering niet gewijzigd. Deze notitie beschrijft de stand van 1-11-2026.
