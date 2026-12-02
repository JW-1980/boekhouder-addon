# Verificatie van de vier `VRIJ-*`-codes

**Wat dit bestand is.** Het verslag van een broncontrole op vier vrijstellingscodes uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **23 november 2026**. Alle vier de 2026-rijen gaan naar `geverifieerd`.

**Werkwijze.** Voor elke rij zijn tarief, rubriek, basisregel, geldigheidsdatums,
aftrekbaarheid en grondslag tegen de bron gelegd. De wet is in de toestand 2026-01-01 gelezen;
het Uitvoeringsbesluit OB 1968 in de toestand 2026-01-01, inclusief artikel 7 en bijlage B.

---

## 1. De rijen

```csv
VRIJ-FONDSWERVING-LEVERING;Fondswerving - levering van goederen - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel v;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Leveringen van bijkomstige aard uit activiteiten ter verkrijging van financiële steun door een organisatie waarvan de prestaties overigens op grond van onderdeel c d e f o onder 1 of t zijn vrijgesteld. Vrijgesteld tot 68.067 euro per jaar (wettekst 2026). Daarboven is het hele bedrag belast, behoudens bijzondere eenmalige omstandigheden of een overschrijding die redelijkerwijs niet was te verwachten. De app bewaakt de grens als signaal (besluit FISC-SV8). Giften en contributies zonder tegenprestatie horen hier niet (buiten de btw). Bron C2 en C3 van docs/onderzoek/STICHTING-VERENIGING-2026-11-20.md. Geverifieerd 23-11-2026 tegen Wet OB 1968 art. 11 lid 1 onderdeel v in de toestand 1-1-2026. De goederengrens van 68.067 euro, de bijkomstige aard, de financiële-steunvoorwaarde en de opsomming van de onderliggende vrijstellingen zijn bevestigd. Zie docs/btw-verificatie/VRIJ-GROEP.md.
VRIJ-FONDSWERVING-DIENST;Fondswerving - dienst - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel v;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Diensten van bijkomstige aard uit activiteiten ter verkrijging van financiële steun door een organisatie waarvan de prestaties overigens op grond van onderdeel c d e f o onder 1 of t zijn vrijgesteld. Vrijgesteld tot 22.689 euro per jaar en tot 50.000 euro voor een organisatie als bedoeld in onderdeel e (sport) (wettekst 2026). De app bewaakt de grens als signaal (besluit FISC-SV8). Bron C2 en C3 van docs/onderzoek/STICHTING-VERENIGING-2026-11-20.md. Geverifieerd 23-11-2026 tegen Wet OB 1968 art. 11 lid 1 onderdeel v in de toestand 1-1-2026. De dienstengrens van 22.689 euro en de verhoogde grens van 50.000 euro voor sport zijn bevestigd. Zie docs/btw-verificatie/VRIJ-GROEP.md.
VRIJ-LEDEN;Ledenorganisatie - diensten aan leden tegen statutaire contributie - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel t jo. lid 3;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Alleen voor werkgevers- en werknemersorganisaties en organisaties van politieke godsdienstige vaderlandslievende levensbeschouwelijke of liefdadige aard voor diensten aan hun leden tegen een statutair vastgestelde contributie en alleen zonder winstoogmerk (lid 3). Een willekeurige vereniging valt er niet vanzelf onder. Onder het beogen van winst vallen ook exploitatieoverschotten, tenzij die worden aangewend voor de instandhouding of verbetering van de diensten. De wet noemt ook daarmee nauw samenhangende leveringen, maar deze code dekt alleen de diensten aan leden. Contributie zonder specifieke tegenprestatie is buiten de btw en krijgt geen btw-code. Bron C2 van docs/onderzoek/STICHTING-VERENIGING-2026-11-20.md. Geverifieerd 23-11-2026 tegen Wet OB 1968 art. 11 lid 1 onderdeel t en lid 3 in de toestand 1-1-2026. De kring van organisaties, de statutaire contributie en de winsttoets zijn bevestigd. Zie docs/btw-verificatie/VRIJ-GROEP.md.
VRIJ-SOCIAAL-CULTUREEL;Sociaal-cultureel werk (bijlage B Uitvoeringsbesluit OB) - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel f jo. Uitvoeringsbesluit OB 1968 art. 7 lid 1 en bijlage B;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Alleen leveringen en diensten die in bijlage B van het Uitvoeringsbesluit zijn aangewezen mits de ondernemer geen winst beoogt en geen verstoring van concurrentieverhoudingen optreedt. De gebruiker beoordeelt of de prestatie in bijlage B staat. Bron C2 en C6 van docs/onderzoek/STICHTING-VERENIGING-2026-11-20.md. Geverifieerd 23-11-2026 tegen Wet OB 1968 art. 11 lid 1 onderdeel f, Uitvoeringsbesluit OB 1968 art. 7 lid 1 en bijlage B in de toestand 1-1-2026. De verwijzing naar bijlage B en de winst- en concurrentievoorwaarden zijn bevestigd. Zie docs/btw-verificatie/VRIJ-GROEP.md.
```

---

## 2. Uitkomst per veld

### 2.1 `VRIJ-FONDSWERVING-LEVERING` en `VRIJ-FONDSWERVING-DIENST`

| Veld | Uitkomst | Bewijs |
|---|---|---|
| tarief `vrijgesteld` | **bevestigd** | Art. 11 lid 1 onderdeel v. |
| categorie `verkoop` | **bevestigd** | De code dekt de eigen levering of dienst. |
| rubriek `-` | **bevestigd** | Belastingdienst, *Wat moet u doen als u vrijgestelde goederen of diensten levert?*: "Over vrijgestelde omzet hoeft u geen btw-aangifte te doen." |
| voorbelasting `nee` | **bevestigd voor de verkoopkant** | De ondernemer die de vrijgestelde prestatie verricht, mag de btw over kosten en inkoop niet aftrekken; bij gemengde omzet geldt een pro-rata-aftrek. |
| `btw_aangifte` `n.v.t.` | **bevestigd** | Geen btw-bedrag en geen aangifterubriek. |
| grondslag `factuur` | **bevestigd** | De ontvangsten uit de fondswerving zijn de maatstaf voor de grens. |
| basisregel | **bevestigd** | Art. 11 lid 1 onderdeel v. |
| geldig_van / geldig_tot | **bevestigd** | 2026-01-01 tot 9999-12-31; 9999 is de sentinel van de tabel, geen wettelijke einddatum. |
| peilregel `verschuldigdheid` | **bevestigd als classificatie** | De vrijstelling is van toepassing op het tijdstip van de prestatie. |

**Bedragen.** De wet noemt voor 2026:
- goederen: **€ 68 067 per jaar**;
- diensten: **€ 22 689 per jaar**;
- diensten door een organisatie als bedoeld in onderdeel e (sport): **€ 50 000 per jaar**.

De bedragen staan vast in de wettekst van 2026; de code geldt voor 2026. De grens is een
voorwaarde: bij overschrijding is de vrijstelling niet van toepassing, behoudens de uitzondering
voor bijzondere eenmalige omstandigheden.

### 2.2 `VRIJ-LEDEN`

| Veld | Uitkomst | Bewijs |
|---|---|---|
| tarief `vrijgesteld` | **bevestigd** | Art. 11 lid 1 onderdeel t. |
| categorie `verkoop` | **bevestigd** | De code dekt diensten aan leden. |
| rubriek `-` | **bevestigd** | Belastingdienst, *Wat moet u doen als u vrijgestelde goederen of diensten levert?*: over vrijgestelde omzet hoeft u geen btw-aangifte te doen. |
| voorbelasting `nee` | **bevestigd voor de verkoopkant** | De ondernemer die de vrijgestelde prestatie verricht, heeft geen aftrek over kosten en inkoop; bij gemengde omzet geldt pro rata. |
| `btw_aangifte` `n.v.t.` | **bevestigd** | Geen btw-bedrag. |
| grondslag `factuur` | **bevestigd** | De statutaire contributie is de vergoeding. |
| basisregel | **bevestigd** | Art. 11 lid 1 onderdeel t jo. lid 3. |
| geldig_van / geldig_tot | **bevestigd** | 2026-01-01 tot 9999-12-31; 9999 is de sentinel van de tabel, geen wettelijke einddatum. |
| peilregel `verschuldigdheid` | **bevestigd als classificatie** | De dienst volgt het gewone tijdvak. |

**Voorwaarden.** De vrijstelling geldt alleen voor werkgevers- en werknemersorganisaties en
organisaties van politieke, godsdienstige, vaderlandslievende, levensbeschouwelijke of liefdadige
aard. De contributie moet statutair zijn vastgesteld en de organisatie mag geen winst beogen
(art. 11 lid 3). Onder het beogen van winst vallen ook exploitatieoverschotten, tenzij die worden
aangewend voor de instandhouding of verbetering van de diensten. De wet noemt ook daarmee nauw
samenhangende leveringen; deze code dekt alleen de diensten aan leden. Een gewone vereniging valt
niet zonder meer onder de post.

### 2.3 `VRIJ-SOCIAAL-CULTUREEL`

| Veld | Uitkomst | Bewijs |
|---|---|---|
| tarief `vrijgesteld` | **bevestigd** | Art. 11 lid 1 onderdeel f. |
| categorie `verkoop` | **bevestigd** | De code dekt de eigen prestatie. |
| rubriek `-` | **bevestigd** | Belastingdienst, *Wat moet u doen als u vrijgestelde goederen of diensten levert?*: over vrijgestelde omzet hoeft u geen btw-aangifte te doen. |
| voorbelasting `nee` | **bevestigd voor de verkoopkant** | De ondernemer die de vrijgestelde prestatie verricht, heeft geen aftrek over kosten en inkoop; bij gemengde omzet geldt pro rata. |
| `btw_aangifte` `n.v.t.` | **bevestigd** | Geen btw-bedrag. |
| grondslag `factuur` | **bevestigd** | De vergoeding op de factuur is de grondslag. |
| basisregel | **bevestigd** | Art. 11 lid 1 onderdeel f jo. Uitvoeringsbesluit art. 7 lid 1 en bijlage B. Art. 7 lid 2 valt buiten deze code. |
| geldig_van / geldig_tot | **bevestigd** | 2026-01-01 tot 9999-12-31; 9999 is de sentinel van de tabel, geen wettelijke einddatum. |
| peilregel `verschuldigdheid` | **bevestigd als classificatie** | De dienst of levering volgt het gewone tijdvak. |

**Reikwijdte.** De code is de route voor de in **bijlage B** aangewezen leveringen en diensten. De
winst- en concurrentievoorwaarden staan in art. 11 lid 1 onderdeel f en in art. 7 lid 1 van het
Uitvoeringsbesluit. Art. 7 lid 2 (de afzonderlijke sociale en culturele categorieën met
inspecteurserkenning) valt buiten deze code. De gebruiker moet per prestatie beoordelen of zij in
bijlage B staat.

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **`VRIJ-FONDSWERVING-LEVERING`** | **mag naar `geverifieerd`.** De goederengrens en de voorwaarden zijn bevestigd. |
| **`VRIJ-FONDSWERVING-DIENST`** | **mag naar `geverifieerd`.** De dienstengrens en de sportuitzondering zijn bevestigd. |
| **`VRIJ-LEDEN`** | **mag naar `geverifieerd`.** De kring van organisaties en de winsttoets zijn bevestigd. |
| **`VRIJ-SOCIAAL-CULTUREEL`** | **mag naar `geverifieerd`.** Bijlage B en de voorwaarden zijn bevestigd. |

**Voor de groep als geheel:** alle vier de 2026-rijen mogen naar `geverifieerd`.

---

## 4. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 11 lid 1 onderdelen f, t en v, lid 3 en de bedragen 68.067, 22.689 en 50.000. | 23-11-2026 |
| [Uitvoeringsbesluit OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002633/2026-01-01/0/Tekst) | Art. 7 lid 1 en bijlage B: de aanwijzing van sociale en culturele leveringen en diensten. | 23-11-2026 |
| [Belastingdienst, Wat moet u doen als u vrijgestelde goederen of diensten levert?](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert) | "Over vrijgestelde omzet hoeft u geen btw-aangifte te doen"; geen aftrek van btw over kosten en inkoop. | 23-11-2026 |
| [Belastingdienst, Maximum omzet fondsenwervende activiteiten](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/fondsenwervende_activiteiten/maximum_omzet_fondsenwervende_activiteiten) | De drie maximumbedragen, de werking bij overschrijding en de uitzondering voor bijzondere eenmalige omstandigheden. | 23-11-2026 |
| `docs/onderzoek/STICHTING-VERENIGING-2026-11-20.md` | C2, C3 en C6: de eerdere analyse van de vrijstellingen. | 23-11-2026 |

---

## 5. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| V1-1 | De vier codes hebben alleen een 2026-rij. | CSV; `geldig_van` 2026-01-01 | Een prestatie uit 2020-2025 kan niet met deze code worden geboekt; dat blijft een historisch gat. | MEDIUM | **REPORTED** |
| V1-2 | De bedragen staan vast in de wettekst van 2026; de code noemt alleen 2026. | Wet OB art. 11 lid 1 v, wettekst 2026 | Voor 2027 moet de nieuwe wettekst opnieuw worden gelezen; een automatische jaarlijkse indexering is niet vastgesteld. | LOW | **REPORTED** |
| V1-3 | `VRIJ-SOCIAAL-CULTUREEL` dekt alleen bijlage B, niet de afzonderlijke categorieën van art. 7 lid 2 Uitvoeringsbesluit. | Uitvoeringsbesluit art. 7 lid 2 | De code is bewust beperkt tot bijlage B en art. 7 lid 1; andere sociale of culturele prestaties vragen een eigen beoordeling. | LOW | **REPORTED** |
