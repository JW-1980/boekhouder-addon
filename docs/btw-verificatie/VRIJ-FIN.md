# VRIJ-FIN — verificatie van de btw-code

**Verificatierapport.** Opgesteld op 1 november 2026. Bronnen geraadpleegd op 1 november 2026.
**Rijen in `data/btw/btw-codes-2026.csv`:** 2 (2026-01-01 en 2020-01-01 t/m 2025-12-31).
**Eindoordeel:** **deels.** De **2026-rij mag naar `geverifieerd`** (met één nuance over aftrek bij
afnemers buiten de EU); de **2020-2025-rij niet**, omdat de rubriek daar voor 2020-2023 ONBEKEND is en ik
de Toelichtingen van 2024-2025 niet heb kunnen lezen. De code als geheel gaat daarom nog niet naar
`geverifieerd`.

## 1. De huidige rijen

```text
VRIJ-FIN;Financiele diensten;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel i, j en k;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Vrijgesteld o.a. kredietverlening, verzekeringen, effectenhandel.
```

```text
VRIJ-FIN;Financiele diensten;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel i, j en k;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op besluit BV60 met de waarden van de 2026-rij. OA-04: tarief en wettekst 2020-2025 ongewijzigd. Rubriek 2024-2025 bevestigd (BD-TOEL24 en BD-TOEL25). Rubriek 2020-2023 ONBEKEND (O23) - de btw-aangifte over 2020-2023 wordt geweigerd en boeken en export kunnen.
```

## 2. Bronnen

| ID | Bron | Wat is gelezen |
|---|---|---|
| W-OB-26 | Wet OB 1968, toestand **2026-01-01**: art. 11 lid 1 onderdeel i (1° tot en met 3°), j (1° tot en met 3°) en k | [wetten.overheid.nl/BWBR0002629/2026-01-01](https://wetten.overheid.nl/BWBR0002629/2026-01-01) |
| W-OB-20/25 | Idem, toestanden 2020-01-01 en 2025-01-01 | idem |
| BD-FIN | Belastingdienst, *Vrijstelling van btw voor financiële diensten en verzekeringen* | [belastingdienst.nl …/vrijstellingen/financiele_diensten_en_verzekeringen/vrijstelling_voor_financiele_diensten_en_verzekeringen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/financiele_diensten_en_verzekeringen/vrijstelling_voor_financiele_diensten_en_verzekeringen) |
| BD-VRIJ-ALG | Belastingdienst, *Wat moet u doen als u vrijgestelde goederen of diensten levert?* | [belastingdienst.nl …/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert) |

**Niet geraadpleegd:** BD-TOEL24, BD-TOEL25 en BD-TOEL26 (PDF's, in deze omgeving niet leesbaar).

## 3. Per veld — rij 2026-01-01

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **bevestigd** | W-OB-26 art. 11 lid 1 i, j en k. BD-FIN: *"Financiële diensten en verzekeringen zijn meestal vrijgesteld van btw."* |
| rubriek_btw_aangifte | `-` | **bevestigd** | BD-VRIJ-ALG: *"Over vrijgestelde omzet hoeft u geen btw-aangifte te doen."* |
| voorbelasting_aftrekbaar | nee | **bevestigd, met een gedocumenteerde uitzondering** | BD-VRIJ-ALG: *"U mag de btw die u hiervoor hebt betaald over kosten en inkoop niet aftrekken."* BD-FIN noemt de uitzondering: *"Levert u deze financiële diensten aan afnemers uit niet-EU-landen? Dan kunt u toch btw aftrekken als voorbelasting."* Zie F-1. |
| basisregel | Wet OB 1968 art. 11 lid 1 onderdeel i, j en k | **bevestigd** | Zie §4. De drie onderdelen dekken samen precies de voorbeelden in de opmerking (krediet, verzekeringen, effecten). |
| geldig_van | 2026-01-01 | **bevestigd** | Nieuwe rij in de codetabel 2026. De onderdelen i, j en k zijn in de toestanden 2020-01-01, 2025-01-01 en 2026-01-01 woordelijk gelijk. |
| geldig_tot | 9999-12-31 | **bevestigd** | Geen wettelijke einddatum; sentinel van de tabel. |

## 4. De basisregel, letterlijk

> **i.** *"de volgende leveringen en diensten: 1°. de handelingen, bemiddeling daaronder begrepen,
> betreffende deviezen, bankbiljetten en munten, welke in enig land de hoedanigheid van wettig betaalmiddel
> bezitten …; 2°. de handelingen, bemiddeling daaronder begrepen doch uitgezonderd bewaring en beheer,
> inzake effecten en andere waardepapieren met uitzondering van documenten welke goederen
> vertegenwoordigen; 3°. het beheer van door beleggingsfondsen en beleggingsmaatschappijen ter collectieve
> belegging bijeengebrachte vermogens;"*
>
> **j.** *"de volgende diensten: 1°. het verlenen van en de bemiddeling inzake krediet; 2°. de handelingen,
> bemiddeling daaronder begrepen, betreffende giro- en rekeningcourantverkeer, deposito's, betalingen,
> overmakingen, schuldvorderingen, cheques en andere handelspapieren, met uitzondering van de invordering
> van schuldvorderingen; 3°. het aangaan van en het bemiddelen bij borgtochten en andere zekerheids- en
> garantieverbintenissen;"*
>
> **k.** *"handelingen ter zake van verzekering en herverzekering met inbegrip van daarmee samenhangende
> diensten, verricht door assurantiemakelaars en verzekeringstussenpersonen;"*

BD-FIN noemt dezelfde vier terreinen: betalingsverkeer, effecten en waardepapieren, beheer van collectief
beleggingsvermogen, kredietverstrekking en -bemiddeling, verzekeringen en diensten door tussenpersonen. De
opmerking ("kredietverlening, verzekeringen, effectenhandel") is dus een correcte, zij het onvolledige,
samenvatting.

## 5. Per veld — rij 2020-01-01 t/m 2025-12-31

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **bevestigd** | Onderdelen i, j en k zijn in de toestanden 2020-01-01 en 2025-01-01 gelijk aan 2026-01-01. |
| rubriek_btw_aangifte | `-` | **ONBEKEND** | De rij zegt zelf ONBEKEND voor 2020-2023 (O23); voor 2024-2025 beroept zij zich op BD-TOEL24/25, die ik niet kon lezen. Geen eigen bevestiging voor enig jaar van deze rij. |
| voorbelasting_aftrekbaar | nee | **bevestigd, met dezelfde uitzondering als F-1** | BD-VRIJ-ALG. |
| basisregel | Wet OB 1968 art. 11 lid 1 onderdeel i, j en k | **bevestigd** | Woordelijk gelijk in 2020-01-01, 2025-01-01 en 2026-01-01. |
| geldig_van / geldig_tot | 2020-01-01 / 2025-12-31 | **bevestigd** | Sluit aan op de 2026-rij zonder gat of overlap. |

## 6. Bevindingen

**F-1 — de aftrek is niet altijd "nee".**
Beschrijving: het veld `voorbelasting_aftrekbaar` staat op `nee`, wat de hoofdregel correct weergeeft.
BD-FIN noemt echter een uitzondering: voor financiële diensten aan afnemers **buiten de EU** bestaat wel
recht op aftrek van voorbelasting. Bewijs: BD-FIN, letterlijk geciteerd in §3. Impact: als de rekenkern
`nee` als absoluut behandelt, wordt in dat geval te weinig voorbelasting afgetrokken. Dat is een
gemiste teruggaaf, geen te hoge aftrek, dus geen fiscaal risico maar wel een nadeel voor de gebruiker.
Ernst: **MEDIUM**. Status: **REPORTED**. Voorgestelde actie: de uitzondering in de `opmerking` benoemen
(zie §7) en haar in de pro-rata-berekening (taak 55) meenemen; het veld hoeft daarvoor niet te worden
gewijzigd, want het beschrijft de prestatie en niet het kostenverdeelmechanisme.

**F-2 — de rubriek van 2020-2023 blijft ONBEKEND en die van 2024-2025 is niet zelf gecontroleerd.**
Zelfde grond en ernst als O-1 bij [`VRIJ-ONDERWIJS`](VRIJ-ONDERWIJS.md). Ernst: **MEDIUM**. Status:
**REPORTED**.

**F-3 — spelfout in de naam.** "Financiele" moet "Financiële" zijn (`CLAUDE.md` §0.7 D1: Nederlandse
inhoud). Bewijs: de rij zelf, UTF-8 gecodeerd. Impact: zichtbaar in de gebruikersinterface (`I10`).
Ernst: **LOW**. Status: **REPORTED**. Voorgestelde actie: naam corrigeren bij de statuswissel (§7).

## 7. Opmerking-regel bij een statuswissel

Voor de **2026-rij**:

```text
Geverifieerd 1 november 2026 tegen Wet OB 1968 art. 11 lid 1 onderdeel i, j en k (toestand 2026-01-01) en Belastingdienst.nl Vrijstelling van btw voor financiële diensten en verzekeringen. Vrijgesteld zijn onder meer het verlenen van en bemiddelen in krediet, het betalings- en giroverkeer, handelingen inzake effecten en waardepapieren, het beheer van collectief belegd vermogen en verzekeringen en herverzekeringen met de diensten van assurantiemakelaars en verzekeringstussenpersonen. Niet in de btw-aangifte en in beginsel geen aftrek van voorbelasting, met als uitzondering financiële diensten aan afnemers buiten de EU waarvoor wel aftrek mogelijk is.
```

De volledige regel, alleen als voorstel en **niet toegepast** (met de naamcorrectie uit F-3):

```text
VRIJ-FIN;Financiële diensten;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel i, j en k;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;<de opmerking hierboven>
```

## 8. Eindoordeel

| Rij | Tarief | Rubriek | Basisregel | Datums | Aftrek | Mag naar `geverifieerd`? |
|---|---|---|---|---|---|---|
| 2026-01-01 | bevestigd | bevestigd | bevestigd | bevestigd | bevestigd (met F-1 als nuance) | **ja** |
| 2020-01-01 t/m 2025-12-31 | bevestigd | **ONBEKEND** | bevestigd | bevestigd | bevestigd | **nee** (F-2) |

**Code als geheel:** nog niet. De 2026-rij kan apart op `geverifieerd`.

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). De kolom opmerking van deze rij noemt die bron nu in plaats van O23; de status
is in die levering niet gewijzigd. Deze notitie beschrijft de stand van 1-11-2026.

**Statuswissel 5-11-2026.** De rij 2020-01-01 t/m 2025-12-31 staat sinds deze datum op `geverifieerd`.
Art. 11 lid 1 onderdeel j is in de toestanden 2020-01-01 en 2025-01-01 nageslagen en gelijk bevonden
(`2020-2025/WET-TABEL-I-B8-EN-ART11-J.md`) en de rubriek 2020-2023 is gestaafd. F-2 is daarmee
`RESOLVED`. F-1 blijft `REPORTED`: de aftrekuitzondering voor afnemers buiten de EU raakt de
pro-rata-berekening (taak 55), niet de velden van deze rij, en de `opmerking` noemt haar. F-3 (de naam
"Financiele" in plaats van "Financiële") is in deze levering niet hersteld.
