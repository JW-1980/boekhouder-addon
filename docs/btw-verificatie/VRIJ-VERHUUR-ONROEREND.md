# VRIJ-VERHUUR-ONROEREND — verificatie van de btw-code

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
VRIJ-VERHUUR-ONROEREND;Verhuur van onroerende zaak - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel b;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Vrijgesteld en niet in de btw-aangifte. De uitzonderingen in onderdeel b onder 1 tot en met 5 zijn belast tegen het tarief van de prestatie (onder meer werktuigen en machines, kort verblijf in hotel- pension- kamp- en vakantiebedrijf, parkeerruimte, lig- en bergplaatsen voor vaartuigen, safeloketten en verhuur met keuze van verhuurder en huurder). Een woning kan niet belast worden verhuurd (onderdeel b onder 5). Verhuur met keuze is niet verlegd. Besluit RA-07.
```

```text
VRIJ-VERHUUR-ONROEREND;Verhuur van onroerende zaak - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel b;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BTWC-03 (R2-BTW-P8) met de waarden van de 2026-rij. Tarief en basisregel gecontroleerd tegen Wet OB 1968 toestanden 2020-01-01 t/m 2025-01-01. Rubriek 2024-2025 volgens de Toelichting btw-aangifte. Rubriek 2020-2023 ONBEKEND (O23).
```

## 2. Bronnen

| ID | Bron | Wat is gelezen |
|---|---|---|
| W-OB-26 | Wet OB 1968, toestand **2026-01-01**: art. 11 lid 1 onderdeel b (1° tot en met 5° en de slotzin) | [wetten.overheid.nl/BWBR0002629/2026-01-01](https://wetten.overheid.nl/BWBR0002629/2026-01-01) |
| W-OB-20/25 | Idem, toestanden 2020-01-01 en 2025-01-01 | idem |
| W-UBOB-26 | Uitvoeringsbesluit omzetbelasting 1968, toestand **2026-01-01**, artikel 24ba lid 1 (om te bepalen of verhuur onder de verlegging valt) | [wetten.overheid.nl/BWBR0002633/2026-01-01](https://wetten.overheid.nl/BWBR0002633/2026-01-01) |
| BD-VRIJ-ALG | Belastingdienst, *Wat moet u doen als u vrijgestelde goederen of diensten levert?* | [belastingdienst.nl …/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert) |

## 3. Per veld — rij 2026-01-01

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **bevestigd** | W-OB-26 art. 11 lid 1, aanhef en onderdeel b. |
| rubriek_btw_aangifte | `-` | **bevestigd** | BD-VRIJ-ALG: *"Over vrijgestelde omzet hoeft u geen btw-aangifte te doen."* |
| voorbelasting_aftrekbaar | nee | **bevestigd** | BD-VRIJ-ALG: *"U mag de btw die u hiervoor hebt betaald over kosten en inkoop niet aftrekken in uw btw-aangifte."* (Herziening bij een eerder geclaimde aftrek is een aparte regeling.) |
| basisregel | Wet OB 1968 art. 11 lid 1 onderdeel b | **bevestigd** | Zie §4. |
| geldig_van | 2026-01-01 | **bevestigd** | Nieuwe rij in de codetabel 2026 (besluit RA-07). Onderdeel b is in de toestanden 2020-01-01, 2025-01-01 en 2026-01-01 gelijk, op één interne verwijzing na (zie §5). |
| geldig_tot | 9999-12-31 | **bevestigd** | Geen wettelijke einddatum; sentinel van de tabel. |

## 4. De basisregel en de opmerking, letterlijk getoetst

> **Onderdeel b:** *"de verhuur (de verpachting daaronder begrepen) van onroerende zaken, met uitzondering
> van: 1°. de verhuur van blijvend geïnstalleerde werktuigen en machines; 2°. de verhuur binnen het kader
> van het hotel-, pension-, kamp- en vakantiebestedingsbedrijf aan personen, die daar slechts voor een korte
> periode verblijf houden; 3°. de verhuur van parkeerruimte voor voertuigen en de verhuur van lig- en
> bergplaatsen voor vaartuigen; 4°. de verhuur van safeloketten; 5°. de verhuur van onroerende zaken,
> andere dan gebouwen en gedeelten daarvan welke als woning worden gebruikt, door een verhuurder, die niet
> de vrijstelling, bedoeld in artikel 25a, eerste lid, toepast, aan personen die de onroerende zaak gebruiken
> voor doeleinden waarvoor een volledig of nagenoeg volledig recht op aftrek van de belasting op de voet van
> artikel 15 bestaat mits de verhuurder en de huurder blijkens de schriftelijke huurovereenkomst daarvoor
> hebben gekozen …"*
>
> *"onder verhuur van onroerende zaken wordt mede verstaan iedere andere vorm waarin onroerende zaken voor
> gebruik, anders dan als levering, ter beschikking worden gesteld;"*

| Bewering in de opmerking | Oordeel |
|---|---|
| "De uitzonderingen in onderdeel b onder 1 tot en met 5 zijn belast tegen het tarief van de prestatie" | **bevestigd** — het zijn uitsluitingen van de vrijstelling, dus het gewone regime geldt. Elk van de vijf genoemde gevallen staat letterlijk in de wet. |
| "Een woning kan niet belast worden verhuurd (onderdeel b onder 5)" | **bevestigd** — onderdeel b onder 5° ziet alleen op *"onroerende zaken, andere dan gebouwen en gedeelten daarvan welke als woning worden gebruikt"*. |
| "Verhuur met keuze is niet verlegd" | **bevestigd** — art. 24ba lid 1 onderdeel a van het Uitvoeringsbesluit wijst alleen het geval aan waarin een onroerende zaak *"wordt geleverd"* met toepassing van art. 11 lid 1 onderdeel a, 2°. Verhuur is geen levering en staat niet in de opsomming. |

## 5. Per veld — rij 2020-01-01 t/m 2025-12-31

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **bevestigd** | Onderdeel b is in de toestanden 2020-01-01 en 2025-01-01 gelijk aan 2026-01-01. |
| rubriek_btw_aangifte | `-` | **ONBEKEND** | De rij zegt zelf ONBEKEND voor 2020-2023 (O23); voor 2024-2025 beroept zij zich op de Toelichting, die ik niet kon lezen. |
| voorbelasting_aftrekbaar | nee | **bevestigd** | BD-VRIJ-ALG. |
| basisregel | Wet OB 1968 art. 11 lid 1 onderdeel b | **bevestigd** | Zie hieronder; de tekst is gelijk, alleen de interne verwijzing naar de KOR verschoof. |
| geldig_van / geldig_tot | 2020-01-01 / 2025-12-31 | **bevestigd** | Sluit aan op de 2026-rij zonder gat of overlap. |

**Eén detail dat ik heb nagegaan.** In de toestand **2020-01-01** verwijst onderdeel b onder 5° naar
*"artikel 25, eerste lid"*; in 2025-01-01 en 2026-01-01 naar *"artikel 25a, eerste lid"*. Dat is dezelfde
bepaling: de KOR is per 2025-01-01 van artikel 25 naar artikel 25a verplaatst (zie
[`INKOOP-KOR.md`](INKOOP-KOR.md)). De inhoud van de uitzondering is niet veranderd, dus de basisregel van
deze rij blijft voor het hele tijdvak juist.

## 6. Bevinding

**H-1 — de rubriek van 2020-2023 blijft ONBEKEND en die van 2024-2025 is niet zelf gecontroleerd.**
Zelfde grond en ernst als O-1 bij [`VRIJ-ONDERWIJS`](VRIJ-ONDERWIJS.md). De bewering in de rij dat tarief
en basisregel tegen de toestanden 2020-01-01 tot en met 2025-01-01 zijn gecontroleerd, **bevestig ik**,
met de kanttekening uit §5. Ernst: **MEDIUM**. Status: **REPORTED**.

## 7. Opmerking-regel bij een statuswissel

Voor de **2026-rij**:

```text
Geverifieerd 1 november 2026 tegen Wet OB 1968 art. 11 lid 1 onderdeel b (toestand 2026-01-01), Uitvoeringsbesluit OB 1968 art. 24ba lid 1 en Belastingdienst.nl. De verhuur en verpachting van onroerende zaken is vrijgesteld. Niet vrijgesteld en dus belast tegen het tarief van de prestatie zijn de verhuur van blijvend geïnstalleerde werktuigen en machines, de verhuur voor kort verblijf in het hotel-, pension-, kamp- en vakantiebestedingsbedrijf, de verhuur van parkeerruimte voor voertuigen en van lig- en bergplaatsen voor vaartuigen, de verhuur van safeloketten en de verhuur met keuze aan een huurder met volledig of nagenoeg volledig recht op aftrek. Een woning kan niet belast worden verhuurd. Verhuur met keuze is niet verlegd, want art. 24ba lid 1 onderdeel a ziet alleen op leveringen. Niet in de btw-aangifte. Besluit RA-07.
```

De volledige regel, alleen als voorstel en **niet toegepast**:

```text
VRIJ-VERHUUR-ONROEREND;Verhuur van onroerende zaak - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel b;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;<de opmerking hierboven>
```

## 8. Eindoordeel

| Rij | Tarief | Rubriek | Basisregel | Datums | Aftrek | Mag naar `geverifieerd`? |
|---|---|---|---|---|---|---|
| 2026-01-01 | bevestigd | bevestigd | bevestigd | bevestigd | bevestigd | **ja** |
| 2020-01-01 t/m 2025-12-31 | bevestigd | **ONBEKEND** | bevestigd | bevestigd | bevestigd | **nee** (H-1) |

**Code als geheel:** nog niet. De 2026-rij kan apart op `geverifieerd`.

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23; de status
is in die levering niet gewijzigd. Deze notitie beschrijft de stand van 1-11-2026.
