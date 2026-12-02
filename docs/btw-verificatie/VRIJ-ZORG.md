# VRIJ-ZORG — verificatie van de btw-code

**Verificatierapport.** Opgesteld op 1 november 2026. Bronnen geraadpleegd op 1 november 2026.
**Rijen in `data/btw/btw-codes-2026.csv`:** 1 (geldig vanaf 2026-01-01).
**Eindoordeel:** **mag naar `geverifieerd`.** Alle vijf de verplichte velden zijn bevestigd. Er staat één
naamverbetering open (Z-1) die de statuswissel niet blokkeert; de `opmerking` moet volgens de werkwijze
wel worden vervangen door de regel in §6.

## 1. De huidige rij

```text
VRIJ-ZORG;Zorg - BIG/gesubsidieerd;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel c en g;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Vrijgesteld. Wordt niet in de btw-aangifte vermeld.
```

## 2. Bronnen

| ID | Bron | Wat is gelezen |
|---|---|---|
| W-OB-26 | Wet OB 1968, toestand **2026-01-01**: art. 11 lid 1 onderdeel c, onderdeel g (1° tot en met 4°) en lid 2 en lid 3 | [wetten.overheid.nl/BWBR0002629/2026-01-01](https://wetten.overheid.nl/BWBR0002629/2026-01-01) |
| W-OB-20/25 | Idem, toestanden 2020-01-01 en 2025-01-01, om te controleren of de onderdelen zijn gewijzigd | idem, per toestand |
| BD-ZORG | Belastingdienst, *Vrijstelling in de gezondheidszorg* | [belastingdienst.nl …/vrijstellingen/gezondheidszorg/vrijstelling_in_de_gezondheidszorg](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/gezondheidszorg/vrijstelling_in_de_gezondheidszorg) |
| BD-VRIJ-ALG | Belastingdienst, *Wat moet u doen als u vrijgestelde goederen of diensten levert?* | [belastingdienst.nl …/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert) |
| BD-VRIJ-LIJST | Belastingdienst, *Vrijstellingen van btw* (overzicht) | [belastingdienst.nl …/tarieven_en_vrijstellingen/vrijstellingen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen) |

## 3. Per veld

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **bevestigd** | W-OB-26 art. 11 lid 1, aanhef: *"Onder bij algemene maatregel van bestuur vast te stellen voorwaarden zijn van de belasting vrijgesteld:"*, gevolgd door de onderdelen c en g. BD-ZORG: *"Medische handelingen die gericht zijn op de persoonlijke gezondheidskundige verzorging van de mens zijn vrijgesteld van btw."* BD-VRIJ-ALG: *"Over vrijgestelde prestaties brengt u geen btw in rekening."* |
| rubriek_btw_aangifte | `-` | **bevestigd** | BD-VRIJ-ALG: *"Over vrijgestelde omzet hoeft u geen btw-aangifte te doen."* Er is dus geen rubriek. |
| voorbelasting_aftrekbaar | nee | **bevestigd** | BD-VRIJ-ALG: *"U mag de btw die u hiervoor hebt betaald over kosten en inkoop niet aftrekken in uw btw-aangifte."* Nuance: bij gemengd belaste en vrijgestelde omzet geldt een pro-rata-aftrek (`docs/BTW-AANGIFTE-BEREKENING.md`, taak 55). Dat raakt deze rij niet: de vrijgestelde prestatie zelf geeft geen aftrek. |
| basisregel | Wet OB 1968 art. 11 lid 1 onderdeel c en g | **bevestigd** | Beide onderdelen bestaan en dekken samen precies wat de code beschrijft. Zie §4 voor de letterlijke tekst. |
| geldig_van | 2026-01-01 | **bevestigd** | De code is nieuw in de codetabel 2026. De onderdelen c en g zijn in de toestanden 2020-01-01, 2025-01-01 en 2026-01-01 **woordelijk gelijk**; er is dus geen datum waarop deze code ongeldig zou zijn. |
| geldig_tot | 9999-12-31 | **bevestigd** | Geen wettelijke einddatum; sentinel van de tabel. |

## 4. De basisregel, letterlijk

> **Onderdeel c:** *"het verzorgen en het verplegen van in een inrichting opgenomen personen, alsmede de
> handelingen die daarmee nauw samenhangen, waaronder begrepen het verstrekken van spijzen en dranken,
> geneesmiddelen en verbandmiddelen aan die personen"*

> **Onderdeel g, 1°:** *"de volgende leveringen en diensten: a. de diensten op het vlak van de
> gezondheidskundige verzorging van de mens door beoefenaren van een medisch of paramedisch beroep die een
> op dit beroep gerichte opleiding hebben voltooid waarvoor regels zijn gesteld bij of krachtens de Wet op
> de beroepen in de individuele gezondheidszorg, voor zover deze diensten tot het gebied van deskundigheid
> van dit beroep behoren en onderdeel vormen van bedoelde opleiding; b. diensten die door tandtechnici als
> zodanig worden verricht; de leveringen van tandprothesen door tandartsen en tandtechnici; het vervoer
> van zieken of gewonden met ambulance-automobielen;"*
> **2° tot en met 4°:** verblijfszorg en huishoudelijke hulp onder de Wet langdurige zorg, Wmo-ondersteuning
> en dagbesteding, arbeidstraining of dagopvang.

> **Lid 3:** *"De vrijstellingen, bedoeld in het eerste lid, aanhef en onderdelen c, e en t, zijn slechts
> van toepassing, indien de ondernemer geen winst beoogt."*

> **Lid 2:** de nauw samenhangende leveringen en diensten van c zijn uitgesloten als zij niet onontbeerlijk
> zijn of in hoofdzaak extra opbrengsten in concurrentie met commerciële ondernemers opleveren.

Twee voorwaarden die de rij niet noemt maar die wel gelden: bij **c** moet de persoon in een **inrichting**
zijn opgenomen **en** mag de ondernemer geen winst beogen (lid 3); bij **g** is een BIG- of paramedische
opleiding vereist en geldt de winstvoorwaarde **niet**.

## 5. Bevinding

**Z-1 — de naam "Zorg - BIG/gesubsidieerd" bevat een criterium dat de wet niet kent.**
"Gesubsidieerd" komt in art. 11 lid 1 c en g niet voor. De wettelijke criteria zijn: opgenomen in een
inrichting (c), geen winstoogmerk (c, lid 3), een BIG- of paramedisch beroep (g 1° a) of een van de
zorgvormen van g 2° tot en met 4°. In de volledig gelezen opsomming van art. 11 lid 1 onderdelen a tot en
met w is "gesubsidieerd" nergens een voorwaarde, en voor c en g geldt ook geen bijdrage- of
subsidievoorwaarde (de bijdragen van lid 4 horen bij onderdeel e, sport).
Bewijs: W-OB-26 art. 11 lid 1 c en g, lid 3; BD-ZORG noemt dezelfde zorgvormen en geen subsidiemaatstaf,
en voegt toe dat uitzendbureaus in de zorg *"altijd 21% btw"* moeten berekenen, ook bij BIG-personeel.
Impact: een gebruiker kan menen dat een niet-gesubsidieerde praktijk niet onder de vrijstelling valt, of
omgekeerd dat een uitzendbureau met BIG-personeel er wel onder valt. Dat is een classificatierisico, maar
de naam is een samenvatting en geen voorwaarde; de fiscale uitkomst wordt door dit veld niet berekend.
Ernst: **LOW**. Status: **REPORTED**. Voorgestelde actie: de naam wijzigen in bijvoorbeeld
"Zorg - inrichting of BIG-beroep" en de voorwaarden in de `opmerking` benoemen (zie §6).

**Wat de rij verder niet noemt en wat geen fout is:** de levering van menselijke organen, bloed en
moedermelk is vrijgesteld op grond van **onderdeel s**, niet van c of g. De code dekt die levering niet
en beweert dat ook niet; wie haar wil boeken, heeft een eigen code nodig. Ernst: **INFORMATIONAL**.
Status: **REPORTED**.

## 6. Opmerking-regel bij een statuswissel

```text
Geverifieerd 1 november 2026 tegen Wet OB 1968 art. 11 lid 1 onderdeel c en g en lid 2 en 3 (toestand 2026-01-01) en Belastingdienst.nl Vrijstelling in de gezondheidszorg. Onderdeel c vrijstelt het verzorgen en verplegen van in een inrichting opgenomen personen en de daarmee nauw samenhangende handelingen, mits de ondernemer geen winst beoogt. Onderdeel g vrijstelt de gezondheidskundige verzorging door BIG- en paramedische beroepsbeoefenaren, tandtechnici, tandprothesen en ambulancevervoer, de verblijfszorg en huishoudelijke hulp onder de Wet langdurige zorg, Wmo-ondersteuning en dagbesteding, arbeidstraining of dagopvang. Niet vrijgesteld zijn nauw samenhangende prestaties die niet onontbeerlijk zijn of in hoofdzaak extra opbrengsten in concurrentie opleveren (lid 2). Uitzendbureaus die zorgpersoneel uitlenen berekenen altijd 21%. Niet in de btw-aangifte.
```

De volledige regel, alleen als voorstel en **niet toegepast** (met de voorgestelde naam uit Z-1):

```text
VRIJ-ZORG;Zorg - inrichting of BIG-beroep;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel c en g;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;<de opmerking hierboven>
```

## 7. Eindoordeel

| Vraag | Antwoord |
|---|---|
| Tarief bevestigd? | ja |
| Rubriek bevestigd? | ja |
| Basisregel bevestigd? | ja |
| Geldigheidsdatums bevestigd? | ja |
| Aftrekbaarheid bevestigd? | ja |
| **Mag naar `geverifieerd`?** | **ja** — de vijf velden zijn bevestigd; Z-1 is een naamverbetering en blokkeert niet. De `opmerking` moet bij de wissel worden vervangen (werkwijze stap 6) |
