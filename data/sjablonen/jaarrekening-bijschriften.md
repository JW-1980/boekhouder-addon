# Jaarrekening — bijschriften en toelichtingen per regime

**Status: `ONTWERP`.** Dit is het bouwmateriaal voor de jaarrekeninggenerator (Fase 3). Sinds MVP-taak 25
(tak `mvp-jaarrekening`, 21-10-2026) maakt het product de jaarrekening van een **micro- en kleine bv** (regime, balans
model D, W&V model I, toelichting, vrijwillig kasstroomoverzicht, PDF en invulhulp voor het KVK-portaal); de
statische toelichtingsteksten in §3 gebruikt de app **niet**: de toelichting komt uit de administratie en uit de
tekst van de gebruiker. Middelgroot en groot bouwt het product niet.

**Correctie JR-B2 t/m JR-B8 (21-10-2026, besluit operator R2-JR-SJABLOON, in dezelfde levering als de bouw).** Op
grond van `docs/onderzoek/MVP-49-JAARREKENING.md` §4 en §9 en JR-01 t/m JR-15 in `docs/BESLUITEN-FISCAAL.md` §15.6
zijn §1, §2, §3.1, §3.2, §3.6–§3.8, §5, §6 en §7 hieronder gecorrigeerd. De eerdere tekst staat in de geschiedenis van
het bestand. **Alle werkwoorden in de tegenwoordige tijd in dit bestand
beschrijven de beoogde werking, niet de huidige software.** De teksten zijn **statische sjablonen**;
de AI-versie (`ai/prompts/40-...`) vult ze later aan, maar deze tekst is de beoogde basis en terugval.

---

## 1. Regimebepaling (automatisch, art. 2:395a / 2:396 / 2:397 BW)

De software berekent bij elke jaarrekening of de onderneming micro, klein, middelgroot of groot is.
Een regime geldt als op **twee opeenvolgende balansdata** aan **twee of drie** van de drie
vereisten is voldaan (art. 2:395a lid 1, 2:396 lid 1 en 2:397 lid 1 BW; voor het eerste en tweede
boekjaar volstaat de eerste balansdatum, art. 2:398 lid 1):

| Criterium | Micro (art. 2:395a) | Klein (art. 2:396) | Middelgroot (art. 2:397) | Groot |
|---|---|---|---|---|
| Waarde activa (balans met toelichting, verkrijgings- en vervaardigingsprijs) | ≤ € 450.000 | ≤ € 7.500.000 | ≤ € 25.000.000 | boven middelgroot |
| Netto-omzet over het boekjaar | ≤ € 900.000 | ≤ € 15.000.000 | ≤ € 50.000.000 | boven middelgroot |
| Gemiddeld aantal werknemers over het boekjaar | < 10 | < 50 | < 250 | boven middelgroot |

**Bron:** BW Boek 2 (BWBR0003045), BWB-toestand geldig vanaf 2026-07-01, art. 395a, 396 en 397,
gelezen op 2026-10-16. Bij micro staat in de wettekst: "niet meer dan € 350.000 per 13 maart 2024:
€ 450.000" en "niet meer dan € 700.000 per 13 maart 2024: € 900.000". De verhoogde bedragen gelden voor
boekjaren die op of na 1 januari 2024 zijn aangevangen, en mogen worden toegepast op boekjaren die op of na
1 januari 2023 zijn aangevangen (Stb. 2024, 52 art. 4 lid 2 en 3; JR-01, dubbel gecontroleerd; correctie JR-B7). De
bedragen met hun geldigheid staan in `data/jaarrekening/grensbedragen.csv`.
Groepsmaatschappijen tellen mee volgens lid 2 van elk artikel.

> **Let op:** de bedragen kunnen bij algemene maatregel van bestuur worden verlaagd (als het
> Europese recht dat verplicht) of verhoogd (art. 2:398 lid 4 BW). De te bouwen generator
> moet de grenzen met bron en toestandsdatum tonen vóór de jaarrekening, zodat een verouderde
> grens nooit stilzwijgend doorwerkt. Dat de grenzen uit de RGS/SBR-taxonomie te halen zijn, is
> **niet** geverifieerd: de grensbedragen staan in het BW.

**Regimekeuze** gebeurt automatisch met de tweejaarsregel (JR-02) en is **overridable** met een motivering
(gebouwd in MVP-taak 25 voor micro en klein).

---

## 2. Samenstelling per regime (micro en klein)

Gecorrigeerd volgens MVP-49 §4.2 (correctie JR-B2, JR-B3, JR-B5 en JR-B6). Middelgroot en groot zijn niet
onderzocht en worden niet gebouwd.

| Onderdeel | Micro: opmaken | Micro: deponeren | Klein: opmaken | Klein: deponeren | Bron |
|---|---|---|---|---|---|
| Balans | ja, beperkt | ja, beperkte balans | ja, beperkt | ja, beperkte balans | BW 2:395a lid 4 en 8; 2:396 lid 3 en 8 |
| Winst-en-verliesrekening | ja, beperkt | **nee** | ja, met bruto-bedrijfsresultaat | **nee** | 2:395a lid 5 en 8; 2:396 lid 4 en 8 |
| Toelichting | nagenoeg geen | alleen wat onderaan de balans moet | beperkt | ja, zonder art. 380a | 2:395a lid 6; 2:396 lid 3, 5, 7 en 8 |
| Kasstroomoverzicht | niet verplicht | – | niet verplicht | – | Titel 9 BW eist het voor geen enkel regime (JR-08); de app biedt het aan als **vrijwillig** overzicht (R2-JR-08, R3-11) |
| Bestuursverslag, overige gegevens, accountantsonderzoek | nee | nee | nee | nee | 2:395a lid 6; 2:396 lid 7 |
| Bezoldiging bestuurders (art. 383 lid 1) | nee | nee | nee | nee | 2:395a lid 6; 2:396 lid 5 (JR-13) |
| Leningen en voorschotten aan bestuurders (art. 383 lid 2) | nee | nee | ja | ja | 2:396 lid 5 noemt alleen lid 1 |
| Deponeren bij KVK | – | langs elektronische weg (SBR); zelf via het KVK-portaal of een bestand | – | idem | Besluit elektronische deponering handelsregister art. 2 lid 1 (vanaf boekjaar 2016; JR-12, DC-BJ A4) |

Verwijderd als zonder bron of onjuist: "kasstroomoverzicht verplicht indien > € 1 mln omzet" (JR-B2), "bezoldigingen
bijlage" voor micro en klein (JR-B3), balans en resultatenrekening "volledig" voor klein, "verklaring inzake
onafhankelijkheid" en "risicomelding (RJ 250)" (JR-B5), en "deponeren in iXBRL vanaf boekjaar 2025" voor micro
(JR-B6: dat jaartal hoort bij groot).

---

## 3. Statische toelichtings-sjablonen per post

De rechterkolom bevat de standaardtekst; het model vult de cijfers en de specifieke toelichting in.

### 3.1 Materiële vaste activa

> *Toelichting:*
> De post materiële vaste activa bestaat uit {omschrijving groepen}. De waardering geschiedt
> tegen aanschafprijs minus afschrijvingen. Er zijn in het boekjaar geen wijzigingen
> aangebracht. *(of: wel, zie verloop)*
>
> *Verloop:* aanschafprijs begin € {a}, investeringen € {b}, desinvesteringen € {f}, afschrijvingen € {c},
> aanschafprijs eind € {a+b−f}. Cumulatieve afschrijvingen € {d}, boekwaarde eind € {e}. *(correctie JR-B8: de
> desinvesteringen ontbraken in de formule)*
>
> *Afschrijving:* lineair over {n} jaar, restwaarde € {r}, gestart op {datum in gebruikname}.

### 3.2 Immateriële vaste activa

> *Toelichting:* Op {datum} is {omschrijving} overgenomen voor € {bedrag}. Het immaterieel
> vast actief wordt lineair afgeschreven over {n} jaar. De goodwill bedraagt € {bedrag} en wordt
> afgeschreven over de verwachte gebruiksduur; is die niet betrouwbaar te schatten, dan over ten hoogste tien jaar.
> *(correctie JR-B4: goodwill wordt afgeschreven, art. 2:386 lid 3 BW)*

### 3.3 Vorderingen

> *Toelichting:* De vorderingen zijn opgenomen tegen nominale waarde, verminderd met een
> voorziening voor oninbaarheid van € {bedrag} (vorig jaar € {bedrag}). De vervaldigheidsduur
> van de vorderingen bedraagt gemiddeld {dagen} dagen.

### 3.4 Liquide middelen

> *Toelichting:* De liquide middelen bestaan uit banktegoeden en kasgelden voor een totaal van
> € {bedrag}. Van het totaal is € {bedrag} niet direct beschikbaar wegens beperkte beschikbaarheid
> (depositoren) of spaarrekeningen.

### 3.5 Eigen vermogen

> *Toelichting:* Het eigen vermogen bedraagt € {bedrag}. In het boekjaar is een bedrag van
> € {bedrag} aan onttrokken voor uitkeringen en een bedrag van € {bedrag} ingeboekt als
> resultaat van het boekjaar. Het resultaat is als volgt verdeeld: {verdeling}.
> Van het eigen vermogen is € {bedrag} niet beschikbaar voor uitkering wegens
> wettelijke beperkingen/deelsystematische opbouw.

### 3.6 Kortlopende schulden

> *Toelichting:* De kortlopende schulden bestaan uit crediteuren (€ {bedrag}), nog te betalen
> kosten (€ {bedrag}) en te betalen belastingen (€ {bedrag}). Alle schulden zijn binnen twaalf
> maanden vervallend. *(correctie JR-B8: de rentevoet is voor klein niet verplicht, art. 2:396 lid 3)*

### 3.7 Omzet

> *Toelichting:* De omzet is met € {bedrag} toegenomen ten opzichte van het vorig jaar
> ({percentage}%). De omzet is als volgt gesplitst: uit verkoop van goederen € {bedrag},
> uit dienstverlening € {bedrag}, uit intracommunautaire leveringen € {bedrag}
> (n.v.t. / van toepassing).
>
> De omzet is in het geheel binnen Nederland gerealiseerd / voor € {bedrag} in de Europese Unie
> / voor € {bedrag} buiten de Europese Unie. *(correctie JR-B8: een geografische splitsing is voor micro en klein
> niet verplicht, art. 2:396 lid 5)*

### 3.8 Personeelskosten

> *Toelichting:* De personeelskosten bedragen € {bedrag} (vorig jaar € {bedrag}) en bestaan
> uit: salarissen € {bedrag}, sociale lasten werkgever € {bedrag}, pensioenlasten € {bedrag},
> inhuur en uitzendkrachten € {bedrag}.
>
> Het gemiddeld aantal werknemers bedroeg {aantal} (vorig jaar {aantal}). *(correctie JR-B8: art. 2:382 vraagt
> werknemers, geen fte; voor micro vervalt de opgave)*

### 3.9 Afschrijvingen

> *Toelichting:* De afschrijvingen bedragen € {bedrag} (vorig jaar € {bedrag}) en zijn als volgt
> gesplitst: op materiële vaste activa € {bedrag}, op immateriële vaste activa € {bedrag},
> op lease-eigendommen € {bedrag}.

### 3.10 Bijzondere baten en lasten

> *Toelichting:* Onder bijzondere baten en lasten zijn opgenomen: {omschrijving} € {bedrag}.
> *Of: In het boekjaar zijn geen bijzondere baten en lasten opgenomen.*

---

## 4. Bestuursverslag — opzet (middelgroot en groot)

De generator moet een **opzet** met de standaardindeling maken; de gebruiker vult de inhoud aan (eis, nog niet gebouwd).
Het model mag de al gevulde gegevens (uit de administratie) in proza zetten, maar **nooit**
verklaringen verzinnen over risico's of plannen.

1. **Algemene ontwikkelingen**
2. **Bedrijfsbeschrijving en marktpositie**
3. **Resultaat en financiële positie**
   - omzet, resultaat, kerncijfers uit de administratie
4. **Beleid inzake belangrijke risico's en onzekerheden** (RJ 250)
5. **Financieel beleid en risicobeheersing**
6. **Toekomstparagraaf**
7. **Belangrijke gebeurtenissen na het balansdatum** (nasleep)
8. **Belangrijke transacties met bestuurders en groepsleden**
9. **Bezoldigingen van bestuurders en commissarissen** (bijlage)

---

## 5. Kasstroomoverzicht (indirecte methode) — vrijwillig

Niet wettelijk verplicht voor micro en klein (JR-08); de app biedt het aan als **aanvullend overzicht** met een
indeling per rekening die de gebruiker bevestigt (R2-JR-08, R3-11). De opbouw in de app staat in
`crates/boekhoud-core/src/jaarrekening/kasstroom.rs`.

Het model levert de tekst, de cijfers komen uit de rekenkern:

```
Kasstroom uit bedrijfsoperaties
  Resultaat voor belastingbedrag                     € {bedrag}
  a  Afschrijvingen                                  € {bedrag}
  b  Mutatie werkkapitaal                            € {bedrag}
    ------------------------------------------------
  Netto kasstroom uit bedrijfsoperaties              € {bedrag}

Kasstroom uit investeringsactiviteiten
  Investeringen in vaste activa                    (€ {bedrag})
  Desinvesteringen                                  € {bedrag}
    ------------------------------------------------
  Netto kasstroom uit investeringsactiviteiten      € {bedrag}

Kasstroom uit financieringsactiviteiten
  Mutatie leningen                                  € {bedrag}
  Uitkeringen / dividend                           (€ {bedrag})
    ------------------------------------------------
  Netto kasstroom uit financieringsactiviteiten     € {bedrag}

  Netto mutatie liquide middelen                    € {bedrag}
```

> **Korte methode** wordt alleen gebruikt wanneer de verhoudingen dit toelaten; het product
> waarschuwt wanneer de korte methode de gebruiker een verkeerd beeld van de liquiditeit geeft.

---

## 6. Bijlage bezoldigingen

**Niet voor micro en klein** (art. 2:395a lid 6 en 2:396 lid 5; JR-13, correctie JR-B3). Alleen bouwmateriaal voor
middelgroot en groot, die het product niet bouwt.

```
Bijlage — bezoldigingen bestuurders en commissarissen  {jaar}

Naam                     Functie      Bezoldiging   Overige vergoedingen
{naam}                   {functie}    € {bedrag}    € {bedrag}
{naam}                   {functie}    € {bedrag}    € {bedrag}

Totaal                              € {bedrag}    € {bedrag}
```

---

## 7. Deponeringsbestand (SBR) - aparte MVP-taak (besluit R4-8b, MVP-61; nog niet gebouwd)

| Stap | Wat |
|---|---|
| 1 | Jaarrekening opbouwen uit de proefbalans; regime bepalen |
| 2 | Toe te voegen posten mappen op de taxonomie. **Let op:** `data/sbr/sbr-mapping.csv` is daarvoor niet bruikbaar (F-52-1, JR-B9); de mapping komt uit de RGS-taxonomie (MVP-52 DEP-04, MVP-61) |
| 3 | Toelichtingen en bijschriften invoegen (AI of statisch sjabloon) |
| 4 | **Validatie** tegen de SBR-taxonomie; fouten teruggeven aan de gebruiker |
| 5 | Deponeringsbestand genereren (formaat: `docs/onderzoek/MVP-61-XBRL-DEPONERING.md`) |
| 6 | Deponeren bij de **KvK** langs elektronische weg (SBR) — altijd door de gebruiker zelf (I7). Micro en klein hebben geen accountantsplicht (2:395a lid 6, 2:396 lid 7; correctie JR-B6) |

**Blokkades:** de jaarrekening kan niet gedeponeerd worden als een toelichting status *concept*
heeft, of als de SBR-validatie fouten meldt.

---

*Zie ook: `data/sbr/sbr-mapping.csv`, `data/rgs/rgs-taxonomie-structuur.csv`, `ai/prompts/40-jaarrekening-toelichtingen.md`*
