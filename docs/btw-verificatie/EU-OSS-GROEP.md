# Verificatie van `EU-INSTALL` en `EU-AFSTAND-ZONDER-OSS`

**Wat dit bestand is.** Het verslag van een broncontrole op de twee 3c-codes uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **25 november 2026**. Beide 2026-rijen gaan naar `geverifieerd`.

**Werkwijze.** Voor beide rijen zijn tarief, rubriek, basisregel, geldigheidsdatums,
aftrekbaarheid en grondslag tegen de bron gelegd. De Wet OB 1968 is in de toestand 2026-01-01
gelezen; de Toelichting btw-aangifte 2026 is op p. 14 gelezen. De rechtsgrond uit
`docs/BESLUITEN-FISCAAL.md` §33 (FISC-OPEN-4) is opnieuw tegen de wettekst gelegd.

---

## 1. De rijen

```csv
EU-INSTALL;Installatie of montage van goederen in een ander EU-land;0%;verkoop;3c;nee;n.v.t.;factuur;Wet OB 1968 art. 5 lid 1 onderdeel b jo. art. 3 lid 1 onderdeel f en art. 5 lid 1 onderdeel a (uitzondering voor art. 3 lid 1 onderdeel f);2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 25-11-2026 tegen Wet OB 1968 art. 3 lid 1 onderdeel f en art. 5 lid 1 onderdelen a en b in de toestand 1-1-2026, de Toelichting btw-aangifte 2026 p. 14 en de BTW-richtlijn art. 36. Installatie of montage van goederen in een ander EU-land is een levering als bedoeld in art. 3 lid 1 onderdeel f. De hoofdregel van art. 5 lid 1 onderdeel a geldt daarvoor niet. Art. 5 lid 1 onderdeel b wijst de plaats aan waar het goed zich op het tijdstip van de levering bevindt, dus het land van installatie of montage. Deze code geldt alleen als de goederen het onderwerp zijn van een overeenkomst tot het aanbrengen aan een ander goed. Een zuivere installatie- of montagedienst zonder goederenovergang valt onder de dienstenregels en hoort niet in 3c. De omzet staat in rubriek 3c zonder Nederlandse btw. Niet op de opgaaf ICP en niet in 3b. In het andere EU-land moet mogelijk btw worden afgedragen of geldt verlegging. Zie docs/btw-verificatie/EU-OSS-GROEP.md.
EU-AFSTAND-ZONDER-OSS;Afstandsverkoop van goederen naar een ander EU-land zonder eenloketsysteem;0%;verkoop;3c;nee;n.v.t.;factuur;Wet OB 1968 art. 5a lid 1 onderdeel a jo. art. 2a lid 1 onderdeel w en art. 6k lid 1 onderdeel c (drempel 10.000 euro);2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 25-11-2026 tegen Wet OB 1968 art. 5a lid 1 onderdeel a, art. 2a lid 1 onderdeel w en art. 6k lid 1 onderdeel c in de toestand 1-1-2026, de Toelichting btw-aangifte 2026 p. 14 en de BTW-richtlijn art. 33 onderdeel a. Intracommunautaire afstandsverkoop is de levering waarbij de leverancier de goederen vanuit Nederland naar een andere lidstaat verzendt of vervoert. De afnemer is een particulier, een ondernemer die alleen vrijgestelde goederen en diensten levert of een rechtspersoon die geen ondernemer is. De plaats van levering is het land van aankomst. De drempel is 10.000 euro in het lopende en het voorafgaande kalenderjaar. Niet van toepassing op nieuwe vervoermiddelen en op goederen die na montage of installatie worden geleverd (art. 2a lid 1 onderdeel w onder 2). Ook niet op gebruikte goederen, kunstvoorwerpen, voorwerpen voor verzamelingen en antiquiteiten die onder de bijzondere regelingen vallen (art. 5a lid 2). De omzet staat in rubriek 3c zonder Nederlandse btw. In het land van aankomst is btw verschuldigd. Mogelijk moet u zich daar registreren. Niet bij OSS en niet onder de drempel. Dan geldt Nederlandse btw met HOOG-21 of LAAG-09. Niet op de opgaaf ICP en niet in 3b. Art. 6k heeft een aangekondigde wijziging per 1-1-2027. Voor 2027 moet de nieuwe wettekst opnieuw worden gelezen. Zie docs/btw-verificatie/EU-OSS-GROEP.md.
```

---

## 2. `EU-INSTALL`

### 2.1 Uitkomst per veld

| Veld | Uitkomst | Bewijs |
|---|---|---|
| tarief | **0% in de Nederlandse aangifte** | De installatie of montage is een levering als bedoeld in art. 3 lid 1 onderdeel f. De heffing vindt plaats in het land van installatie; in Nederland wordt alleen de omzet in 3c gemeld. |
| rubriek 3c | **bevestigd** | Toelichting btw-aangifte 2026 p. 14: 3c voor het monteren of installeren van goederen in een ander EU-land. |
| categorie `verkoop` | **bevestigd** | De code dekt de eigen levering met installatie. |
| voorbelasting `nee` | **bevestigd als verkoopcode** | De kolom staat op `nee` zoals bij alle verkoopcodes; dit is geen uitspraak over de aftrek van voorbelasting op kosten. De 3c-omzet zelf is niet met Nederlandse btw belast. |
| `btw_aangifte` `n.v.t.` | **bevestigd** | Er is geen Nederlandse btw-bedrag en geen rubriek 1 tot en met 5. |
| grondslag `factuur` | **bevestigd** | De vergoeding voor de installatie is de grondslag. |
| basisregel | **bevestigd, met reikwijdte** | Art. 3 lid 1 onderdeel f; art. 5 lid 1 onderdeel a is uitgesloten voor die levering; art. 5 lid 1 onderdeel b wijst de plaats aan waar het goed zich bij de levering bevindt. De code geldt alleen voor goederen die aan een ander goed worden aangebracht; een zuivere installatiedienst valt onder de dienstenregels. |
| geldig_van / geldig_tot | **bevestigd als sentinel** | 2026-01-01 tot 9999-12-31; 9999 is de sentinel van de tabel, geen wettelijke einddatum. |
| peilregel `verschuldigdheid` | **bevestigd als classificatie** | De levering volgt het gewone tijdvak; de heffing zelf is in het andere EU-land. |

### 2.2 Waarom de plaats van installatie uit de wet volgt

Art. 3 lid 1 onderdeel f merkt de rechtsovergang van goederen die het onderwerp zijn van een
overeenkomst tot het aanbrengen aan een ander goed aan als **levering**. Art. 5 lid 1 onderdeel a
wijst voor een verzonden of vervoerd goed de plaats van vertrek aan, maar zegt uitdrukkelijk
“anders dan in de zin van artikel 3, eerste lid, onderdeel f”. Voor de installatie geldt daarom
art. 5 lid 1 onderdeel b: de plaats waar het goed zich op het tijdstip van de levering bevindt.
Bij installatie of montage in een ander EU-land is dat het land van installatie. Dat is de
rechtstreekse toepassing van onderdeel b. De code is alleen bedoeld voor goederen die het
onderwerp zijn van een overeenkomst tot het aanbrengen aan een ander goed. Een zuivere
installatie- of montagedienst zonder goederenovergang valt onder de dienstenregels; die hoort
niet in 3c.

---

## 3. `EU-AFSTAND-ZONDER-OSS`

### 3.1 Uitkomst per veld

| Veld | Uitkomst | Bewijs |
|---|---|---|
| tarief | **0% in de Nederlandse aangifte** | De levering wordt op grond van art. 5a lid 1 onderdeel a geacht in het land van aankomst te zijn verricht. Nederland meldt alleen de omzet in 3c. |
| rubriek 3c | **bevestigd** | Toelichting btw-aangifte 2026 p. 14: 3c voor afstandsverkopen zonder eenloketsysteem, mits de klant een particulier is, een ondernemer die alleen vrijgestelde prestaties levert of een rechtspersoon die geen ondernemer is, de leverancier het vervoer verzorgt en de drempel is overschreden. |
| categorie `verkoop` | **bevestigd** | De code dekt de eigen afstandsverkoop. |
| voorbelasting `nee` | **bevestigd als verkoopcode** | De kolom staat op `nee` zoals bij alle verkoopcodes; dit is geen uitspraak over de aftrek van voorbelasting op kosten. De 3c-omzet zelf is niet met Nederlandse btw belast. |
| `btw_aangifte` `n.v.t.` | **bevestigd** | Geen Nederlandse btw-bedrag; 3c is een informatieve rubriek. |
| grondslag `factuur` | **bevestigd** | De vergoeding op de factuur is de grondslag. |
| basisregel | **bevestigd** | Art. 5a lid 1 onderdeel a, art. 2a lid 1 onderdeel w (inclusief onderdeel 1° en 2°) en art. 6k lid 1 onderdeel c. |
| geldig_van / geldig_tot | **bevestigd als sentinel** | 2026-01-01 tot 9999-12-31; 9999 is de sentinel van de tabel, geen wettelijke einddatum. |
| peilregel `verschuldigdheid` | **bevestigd als classificatie** | De levering volgt het gewone tijdvak; de heffing is in het land van aankomst. |

### 3.2 De drempel en de uitzonderingen

Art. 6k lid 1 onderdeel c noemt een drempel van **€ 10 000** voor het lopende en het voorafgaande
kalenderjaar. De drempel ziet op goederen en TBE-diensten samen; art. 6k lid 1 onderdeel a eist
bovendien vestiging in één lidstaat. Zodra de drempel in een jaar wordt overschreden, geldt
art. 5a lid 1 onderdeel a vanaf dat moment (art. 6k lid 2). Onder de drempel blijft de Nederlandse
btw van toepassing; gebruik dan `HOOG-21` of `LAAG-09`.

Art. 2a lid 1 onderdeel w onder 2° sluit **nieuwe vervoermiddelen** en goederen die **na montage of
installatie** worden geleverd uit. Een nieuwe auto of boot aan een particulier in een andere lidstaat
is dus geen intracommunautaire afstandsverkoop; die hoort in 3b en op de opgaaf ICP.

Art. 5a lid 2 sluit daarnaast de bijzondere regelingen voor gebruikte goederen, kunstvoorwerpen,
voorwerpen voor verzamelingen en antiquiteiten uit. Deze code is daar niet voor bedoeld; daarvoor
geldt de margeregeling of een aparte beoordeling.

### 3.3 2027

Art. 6k heeft een aangekondigde wijziging per 1-1-2027. De 2026-rij is voor 2026 bevestigd; voor
2027 moet de nieuwe wettekst opnieuw worden gelezen. De sentinel `9999-12-31` is geen claim dat de
regel in 2027 ongewijzigd geldt.

---

## 4. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **`EU-INSTALL`** | **mag naar `geverifieerd`.** De plaats van installatie volgt uit art. 3 lid 1 f en art. 5 lid 1 b; 3c is bevestigd. |
| **`EU-AFSTAND-ZONDER-OSS`** | **mag naar `geverifieerd`.** Art. 5a lid 1 a, art. 2a lid 1 w, art. 6k lid 1 c en de 3c-rubriek zijn bevestigd. |

**Voor de groep als geheel:** beide 2026-rijen mogen naar `geverifieerd`.

---

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 3 lid 1 f (installatie als levering), art. 5 lid 1 a en b (plaats van levering), art. 2a lid 1 w (definitie afstandsverkoop), art. 5a lid 1 a en lid 2 (plaats en uitzondering), art. 6k lid 1 c en lid 2 (drempel en moment). | 25-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 14: 3c voor installatie/montage in een ander EU-land en voor afstandsverkopen zonder OSS. | 25-11-2026 |
| `docs/BESLUITEN-FISCAAL.md` §33, FISC-OPEN-4 | Het eerdere 3c-besluit en de citaten uit de Toelichting. | 25-11-2026 |
| `docs/OSS-KASSTELSEL-ICP-FO.md` §1.3 | De koppeling van 3c aan deze twee codes. | 25-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| E1-1 | Beide codes hebben geen 2020-2025-rij. | CSV; `geldig_van` 2026-01-01 | Een 3c-prestatie uit 2020-2025 kan niet met deze code worden geboekt; dat blijft een historisch gat. | MEDIUM | **REPORTED** |
| E1-2 | `EU-AFSTAND-ZONDER-OSS` heeft een aangekondigde wetswijziging per 2027. | Wet OB art. 6k, toekomstige wijziging | De 2026-rij is bevestigd, maar voor 2027 is een nieuwe controle nodig. | MEDIUM | **REPORTED** |
| E1-3 | De richtlijnartikelen 33 en 36 zijn niet als zelfstandige bron gebruikt. | rij-basisregel; onderzoek | De Nederlandse wettekst en de Toelichting zijn leidend voor de rubricering; de richtlijn is context, geen apart gelezen bron. | INFORMATIONAL | **REPORTED** |
| E1-4 | `geldig_tot = 9999-12-31` is een sentinel. | geen wettelijke einddatum | Een toekomstige wijziging hoort een nieuwe rij te worden. | INFORMATIONAL | **REPORTED** |
