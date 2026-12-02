# VRIJ-ONDERWIJS — verificatie van de btw-code

> **Achterhaald op 1 november 2026 (na dit rapport).** De rubriek over 2020-2023 is alsnog
> gestaafd in [`2020-2025/CONCLUSIE.md`](2020-2025/CONCLUSIE.md) §5. De conclusie hieronder dat de
> historische rij `te-valideren` blijft, vervalt daarmee; de rij staat op `geverifieerd`. De velden
> en bronnen in dit rapport blijven ongewijzigd geldig.

**Verificatierapport.** Opgesteld op 1 november 2026. Bronnen geraadpleegd op 1 november 2026.
**Rijen in `data/btw/btw-codes-2026.csv`:** 2 (2026-01-01 en 2020-01-01 t/m 2025-12-31).
**Eindoordeel:** **deels.** De **2026-rij mag naar `geverifieerd`**; de **2020-2025-rij niet**, omdat de
rubriek voor 2020-2023 in de rij zelf als ONBEKEND staat en ik de Toelichtingen van 2024 en 2025 niet heb
kunnen lezen. Omdat de code twee rijen heeft en één daarvan niet verifieerbaar is, gaat **de code als
geheel** nog niet naar `geverifieerd`.

## 1. De huidige rijen

```text
VRIJ-ONDERWIJS;Erkend onderwijs;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel o;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Vrijgesteld.
```

```text
VRIJ-ONDERWIJS;Erkend onderwijs;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel o;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BV60 met de waarden van de 2026-rij. OA-04: tarief en wettekst 2020-2025 ongewijzigd. Rubriek 2024-2025 bevestigd (BD-TOEL24 en BD-TOEL25). Rubriek 2020-2023 ONBEKEND (O23) - de btw-aangifte over 2020-2023 wordt geweigerd en boeken en export kunnen.
```

## 2. Bronnen

| ID | Bron | Wat is gelezen |
|---|---|---|
| W-OB-26 | Wet OB 1968, toestand **2026-01-01**: art. 11 lid 1 onderdeel o (1° en 2°) en lid 2 | [wetten.overheid.nl/BWBR0002629/2026-01-01](https://wetten.overheid.nl/BWBR0002629/2026-01-01) |
| W-OB-20/25 | Idem, toestanden 2020-01-01 en 2025-01-01 | idem |
| BD-ONDERWIJS | Belastingdienst, *Vrijstelling in het onderwijs* | [belastingdienst.nl …/vrijstellingen/onderwijs/vrijstelling_in_het_onderwijs](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/onderwijs/vrijstelling_in_het_onderwijs) |
| BD-VRIJ-ALG | Belastingdienst, *Wat moet u doen als u vrijgestelde goederen of diensten levert?* | [belastingdienst.nl …/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert) |

**Niet geraadpleegd:** BD-TOEL24 en BD-TOEL25 (de *Toelichting bij de btw-aangifte* van 2024 en 2025) en
BD-TOEL26. Het zijn PDF's en die konden in deze omgeving niet worden gelezen. De bewering in de
historische rij dat de rubriek voor 2024-2025 daarmee is bevestigd, heb ik dus **niet** kunnen
reproduceren.

## 3. Per veld — rij 2026-01-01

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **bevestigd** | W-OB-26 art. 11 lid 1 onderdeel o. BD-ONDERWIJS: *"Onderwijs is vrijgesteld van btw. Dat geldt voor basisonderwijs tot en met hoger onderwijs, ook als een zelfstandig ondernemer dat uitvoert."* en *"Over de vergoeding brengt u geen btw in rekening."* |
| rubriek_btw_aangifte | `-` | **bevestigd** | BD-ONDERWIJS, letterlijk: *"U doet over deze omzet geen btw-aangifte."* |
| voorbelasting_aftrekbaar | nee | **bevestigd** | BD-ONDERWIJS, letterlijk: *"De btw over inkopen en kosten kunt u niet aftrekken."* |
| basisregel | Wet OB 1968 art. 11 lid 1 onderdeel o | **bevestigd** | Zie §4 voor de letterlijke tekst. |
| geldig_van | 2026-01-01 | **bevestigd** | Nieuwe rij in de codetabel 2026. Onderdeel o is in de toestanden 2020-01-01, 2025-01-01 en 2026-01-01 woordelijk gelijk. |
| geldig_tot | 9999-12-31 | **bevestigd** | Geen wettelijke einddatum; sentinel van de tabel. |

## 4. De basisregel, letterlijk

> **Onderdeel o:** *"het verzorgen van: 1°. onderwijs, met inbegrip van de diensten en leveringen die
> daarmee nauw samenhangen, door daartoe bestemde scholen en instellingen, als is omschreven bij of
> krachtens de wetten tot regeling van het onderwijs dat krachtens wettelijk voorschrift is onderworpen aan
> het toezicht door de Inspectie van het onderwijs of aan een ander toezicht door de minister die met de
> zorg voor het desbetreffende onderwijs is belast; 2°. bij algemene maatregel van bestuur aan te wijzen
> onderwijs, met inbegrip van de diensten en leveringen die daarmee nauw samenhangen, waarbij kan worden
> bepaald, dat de vrijstelling slechts toepassing vindt ten aanzien van ondernemers die met dat onderwijs
> geen winst beogen;"*

> **Lid 2:** de nauw samenhangende diensten en leveringen van o zijn uitgesloten als zij niet onontbeerlijk
> zijn of in hoofdzaak extra opbrengsten in concurrentie met commerciële ondernemers opleveren.

## 5. Per veld — rij 2020-01-01 t/m 2025-12-31

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **bevestigd** | Onderdeel o is in de toestanden 2020-01-01 en 2025-01-01 gelijk aan 2026-01-01. |
| rubriek_btw_aangifte | `-` | **ONBEKEND** | De rij zegt zelf dat de rubriek voor 2020-2023 ONBEKEND is (O23). Voor 2024-2025 beroept de rij zich op BD-TOEL24 en BD-TOEL25; die heb ik niet kunnen lezen. Ik heb dus **geen** eigen bevestiging voor enig jaar in deze rij. |
| voorbelasting_aftrekbaar | nee | **bevestigd** | BD-VRIJ-ALG (algemene regel voor vrijgestelde prestaties, gelijk in alle jaren). |
| basisregel | Wet OB 1968 art. 11 lid 1 onderdeel o | **bevestigd** | Woordelijk gelijk in de toestanden 2020-01-01, 2025-01-01 en 2026-01-01. |
| geldig_van / geldig_tot | 2020-01-01 / 2025-12-31 | **bevestigd** | Sluit aan op de 2026-rij zonder gat of overlap. |

## 6. Bevindingen

**O-1 — de rubriek van 2020-2023 blijft ONBEKEND; die van 2024-2025 is niet zelf gecontroleerd.**
Beschrijving: de rij bevat voor de rubriek een expliciete ONBEKEND-status en een beroep op twee
documenten die in deze omgeving niet leesbaar zijn. Bewijs: de rij zelf (O23) en het ontbreken van een
leesbare BD-TOEL24/25. Impact: R03 blijft voor tijdvakken in 2020-2025 blokkeren, ook al is de uitkomst
"niet in de aangifte" inhoudelijk zeer waarschijnlijk. Ernst: **MEDIUM** (het blokkeert de aangifte over
vijf jaar). Status: **REPORTED**. Voorgestelde actie: de Toelichtingen van 2020 tot en met 2025 alsnog
lezen, of het besluit O23 handhaven en de blokkade accepteren.

**O-2 — de naam "Erkend onderwijs" is geen wettelijke term.**
Art. 11 lid 1 onderdeel o spreekt van *"daartoe bestemde scholen en instellingen"* die onder toezicht van
de Inspectie van het onderwijs staan, plus bij AMvB aangewezen onderwijs. BD-ONDERWIJS voegt toe dat ook
een zelfstandig ondernemer onder de vrijstelling kan vallen, en dat niet-vakinhoudelijke huiswerk- en
studiebegeleiding en remedial teaching door zelfstandigen **belast** zijn (met een keuzerecht voor
remedial teaching). "Erkend" wekt de indruk dat een erkenning nodig is. Impact: classificatierisico.
Ernst: **LOW**. Status: **REPORTED**. Voorgestelde actie: de naam verduidelijken en de uitsluitingen in de
`opmerking` benoemen (zie §7).

**O-3 — de opmerking van de 2026-rij ("Vrijgesteld.") is te mager voor een statuswissel.**
De werkwijze (`docs/BTW-CODES-VERIFICATIE.md` stap 6) eist bron, datum en wat er is bevestigd. Geen
inhoudelijke fout, wel een formaliteit. Ernst: **INFORMATIONAL**. Status: **REPORTED**. Opgelost door §7.

## 7. Opmerking-regel bij een statuswissel

Voor de **2026-rij**:

```text
Geverifieerd 1 november 2026 tegen Wet OB 1968 art. 11 lid 1 onderdeel o en lid 2 (toestand 2026-01-01) en Belastingdienst.nl Vrijstelling in het onderwijs. Vrijgesteld is het verzorgen van onderwijs door daartoe bestemde scholen en instellingen onder toezicht van de Inspectie van het onderwijs, met inbegrip van de onmisbare diensten en leveringen, en het bij algemene maatregel van bestuur aangewezen onderwijs. Ook een zelfstandig ondernemer kan onder de vrijstelling vallen. Niet-vakinhoudelijke huiswerk- en studiebegeleiding en remedial teaching door zelfstandigen zijn belast, met een keuzerecht voor remedial teaching. Niet in de btw-aangifte en geen aftrek van de btw over inkopen en kosten.
```

Voor de **2020-2025-rij** geldt: die mag pas na O-1. Het voorstel, **niet toegepast**:

```text
Geverifieerd 1 november 2026 tegen Wet OB 1968 art. 11 lid 1 onderdeel o in de toestanden 2020-01-01 en 2025-01-01, ongewijzigd ten opzichte van 2026-01-01. Tarief en basisregel zijn voor het hele tijdvak bevestigd. De rubriek blijft voor 2020-2023 ONBEKEND (O23) en is voor 2024-2025 niet opnieuw gecontroleerd, omdat de Toelichtingen van die jaren hier niet leesbaar waren.
```

## 8. Eindoordeel

| Rij | Tarief | Rubriek | Basisregel | Datums | Aftrek | Mag naar `geverifieerd`? |
|---|---|---|---|---|---|---|
| 2026-01-01 | bevestigd | bevestigd | bevestigd | bevestigd | bevestigd | **ja** |
| 2020-01-01 t/m 2025-12-31 | bevestigd | **ONBEKEND** | bevestigd | bevestigd | bevestigd | **nee** (O-1) |

**Code als geheel:** nog niet, zolang één rij niet verifieerbaar is. De 2026-rij kan wel apart op
`geverifieerd` — dat is een keuze voor de regisseur, niet iets wat ik in `data/` doorvoer.

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23; de status
is in die levering niet gewijzigd. Deze notitie beschrijft de stand van 1-11-2026.
