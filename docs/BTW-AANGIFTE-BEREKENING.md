# Btw-aangifte: rubriekberekening en de 21-puntencontrole

**Status:** `GESCHREVEN` (2026-10-16). De berekening is gebouwd in `crates/boekhoud-core/src/btw_aangifte.rs` en getest
(zie §7). De fiscale keuzes zijn **niet** op onderzoek beoordeeld; de open vragen staan in §8. Dit document
beschrijft wat de code doet; bij verschil wint de code en wordt dit document gecorrigeerd (CLAUDE.md §0.6 I12).

**Wat het is.** Een functie in de kern die uit het grootboek, de btw-codetabel en een aangiftetijdvak een
`Aangifteconcept` maakt: de rubrieken 1a–5b (exact in centen en op hele euro's), de indeling van elke journaalregel, de
bevindingen en `gereed_voor_verzending`. **Verzenden doet de kern nooit** (I7); er is geen verzendfunctie.

## 1. Bronnen

| Afkorting | Bron | Gebruikt voor |
|---|---|---|
| **Toelichting 2026** | Belastingdienst, *Toelichting bij de btw-aangifte (omzetbelasting) 2026* (OB 073-1T63FD, oktober 2026), `https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf` — **gelezen op 2026-10-16** (p. 10–16) | kolommen per rubriek, afronding, periodisering 3b, voorbelasting |
| **BD-invullen** | Belastingdienst, *Ik moet btw-aangifte doen – hoe vul ik die in?* (`…/btw/content/ik-moet-btw-aangifte-doen-hoe-vul-ik-die-in`), gelezen 2026-10-16 | 5a = totaal verschuldigde btw uit de vorige rubrieken; voorbeeld totaal |
| `data/belasting/btw-aangifte-rubrieken.csv` | 13 rubrieken 1a–5b per jaar, 2020-2026: alle 91 `geverifieerd` (5a van 2020-2025 met de suppletie-toelichting) | lijst en namen van de rubrieken |
| `data/belasting/btw-controlepunten.csv` | 21 controlepunten met afkeurgrond en ernst | welke controles, met welke ernst |
| `data/btw/btw-codes-2026.csv` | rubriek, tarief, categorie, aftrekbaarheid, status per code | indeling per journaalregel |

## 2. Rubrieken en formules

De kern leest de rubriekentabel en weigert een tabel waarin een rubriek ontbreekt of een onbekende rubriek staat. Welke
kolommen een rubriek heeft, staat in de code (`Rubriek::omzetkolom`, `Rubriek::btwkolom`) met de zin uit de
Toelichting 2026 als grond.

| Rubriek | Omzetkolom | Btw-kolom | Grond (Toelichting 2026) | Berekend uit |
|---|---|---|---|---|
| 1a | ja | ja | "Vul in de kolom 'Omzet' het bedrag waarover btw wordt berekend in. Vul in de kolom 'Btw' het btw-bedrag in." | verkoopcode met rubriek `1a` en tarief > 0 |
| 1b | ja | ja | idem | verkoopcode met rubriek `1b` en tarief > 0 |
| 1c | ja (ontvangsten incl. btw) | ja (13% van de ontvangsten incl. btw) | "alleen voor een sportkantine die kiest voor het forfaitaire tarief van 13% over de totale kantineontvangsten inclusief btw" | **berekend uit de invoer** (OPEN-17): de gebruiker vult in de desktop-app per tijdvak de kantineontvangsten inclusief btw in en verklaart de drie voorwaarden; de kern rekent 13% HALF_UP op centen (`btw_kantine`). Zonder invoer blijft 1c leeg met een reden; het grensbedrag is ONBEKEND en wordt niet gecontroleerd |
| 1d | ja (0) | ja | "Vermeld de btw die u moet betalen over het privégebruik" | **berekend** uit de per auto vastgelegde privégebruikgegevens (SF-5); alleen in de laatste aangifte van het kalenderjaar |
| 1e | ja | nee | "Vul hier de omzet in van goederen en diensten die u in Nederland levert tegen het 0%-tarief of die niet bij u belast zijn" | verkoopcode met rubriek `1e` en tarief 0% |
| 2a | ja (BTWC-02; zekerheid MIDDEL, zie A5) | ja | "moet u als afnemer de verlegde btw zelf uitrekenen en aangeven als verschuldigde btw"; BTWC-02: "Omzet en verschuldigde btw in rubriek 2a" | inkoopcode met `btw_aangifte` = `verlegd` en rubriek `2a`: grondslag links, verschuldigde btw rechts (sinds MVP-5, 20-10-2026) |
| 3a | ja | nee | "Vul hier de omzet in van goederen die u hebt uitgevoerd" | verkoopcode met rubriek `3a` en tarief 0% |
| 3b | ja | nee | "Vul hier het bedrag in van de goederen en diensten die u hebt geleverd naar en in andere landen binnen de EU" | verkoopcode met rubriek `3b` en tarief 0% |
| 3c | ja | nee | "Vul hier de omzet in van …" (btw betaald in het andere EU-land) | verkoopcode met rubriek `3c` en tarief 0%; sinds OPEN-4 de codes `EU-INSTALL` en `EU-AFSTAND-ZONDER-OSS` (beide op 25-11-2026 `geverifieerd`) |
| 4a | ja | ja | "Vul in de linkerkolom de waarde in … In de rechterkolom vult u de btw in" | inkoopcode met `btw_aangifte` = `verlegd` en rubriek `4a` (sinds MVP-5) |
| 4b | ja | ja | idem | inkoopcode met `btw_aangifte` = `verlegd` en rubriek `4b` (sinds MVP-5) |
| 5a | — | ja | rubriekentabel: "Totaal van de verschuldigde btw uit de rubrieken 1 tot en met 4"; BD-invullen: "het totaal aan verschuldigde btw uit de vorige rubrieken" | som van de btw-kolommen 1a–4b |
| 5b | — | ja | "btw die andere ondernemers aan u in rekening hebben gebracht" en (p. 15) "btw die u moet aangeven, omdat de btw naar u is verlegd [...] vraag 2a, 4a of 4b" | btw-regels van een inkoopcode met `voorbelasting_aftrekbaar = ja` en tarief > 0; bij een verlegde code de btw-regel aan dezelfde kant als de grondslag |
| Totaal | - | - | "Het aangifteprogramma berekent automatisch het bedrag dat u moet betalen of terugvraagt." | **5a min 5b** op de afgeronde rubriekbedragen; positief is betalen, negatief is terugvragen (RA-22) |

**Formules (exact, in centen).**

- Omzetkolom van rubriek *r* = Σ over de grondslagregels die in *r* zijn ingedeeld van (credit − debet).
- Btw-kolom van rubriek *r* (1a–4b) = Σ over de btw-regels in *r* van (credit − debet).
- 5b = Σ over de btw-regels in 5b van (debet − credit).
- Verlegde inkoop (2a, 4a, 4b): omzetkolom = Σ grondslagregels van (debet − credit); btw-kolom = Σ verschuldigde btw-regels
  van (credit − debet); dezelfde btw (de regel aan de kant van de grondslag) telt in 5b. De opslag kent één rol `btw`; de
  kern leidt per post en codeversie af welke btw-regel verschuldigd is (andere kant dan de grondslag) en welke de aftrek
  (zelfde kant). Staan de grondslagen van een verlegde code in één post aan beide kanten, of ontbreekt de grondslag, dan
  wordt de btw-regel geblokkeerd (R02). Een tegenboeking draait alle kanten om en houdt dus dezelfde rollen.
- 5a = Σ btw-kolommen 1a–4b.

Het totaal te betalen of terug te vragen is **5a min 5b** op de afgeronde rubriekbedragen (besluit RA-22 in
`docs/BESLUITEN-FISCAAL.md`; bron: Toelichting btw-aangifte 2026 en het voorbeeld van BD-invullen: 5a € 1.050,
5b € 210, "In dit voorbeeld moet u € 840 betalen"). Een positief bedrag is te betalen; een negatief bedrag is terug te
vragen en houdt het minteken. In 2026 staan er geen rubrieken na 5b in de rubriekentabel. Staat er een boeking in het
tijdvak die niet in een rubriek is ingedeeld (bijvoorbeeld een code voor 1c of 1d, of een invoercode), dan blijft het totaal
`Totaal::Onbekend` met die reden: een half berekend totaal is erger dan geen totaal.

**Indelingsregels per journaalregel.** Alleen regels met btw-rol `grondslag` of `btw` (migratie 003) doen mee. Per regel
zoekt de kern de exacte codeversie (code + `geldig_van`) op. Elke tegenstrijdigheid wordt **geblokkeerd**, nooit hersteld:

| Situatie | Indeling |
|---|---|
| Rol `onbekend` (geboekt vóór migratie 003) | geblokkeerd — bevinding **R01** met de posten |
| Codeversie niet in de tabel | geblokkeerd — **R02** |
| Rubriek `ONBEKEND` of een tekst die geen rubriek 2026 is | geblokkeerd — **R02** (bijvoorbeeld `NUL-GERECHT`) |
| Verkoop, rubriek `-`, vrijgesteld | niet in de aangifte (Toelichting 2026, 1e: "Leveringen van goederen en diensten die onder een vrijstelling vallen, hoeft u niet aan te geven.") |
| Verkoop met `btw_aangifte = marge` (`MARGE-21`, `MARGE-09`) | ingedeeld zoals de boeking van *Inkoop → Margegoederen* haar aanlevert: de winstmarge exclusief btw in de linkerkolom, de btw over de marge in de rechterkolom van 1a/1b (K2-MARGE-2; de formule staat in K2-MARGE-1 en `docs/btw-verificatie/MARGE-21.md`) |
| Verkoop, rubriek `-`, tarief in procenten | geblokkeerd |
| Verkoop in een rubriek met btw-kolom (1a/1b) en tarief 0% of vrijgesteld | geblokkeerd |
| Verkoop in een rubriek zonder btw-kolom (1e/3a/3b/3c) en tarief > 0% of vrijgesteld | geblokkeerd (bijvoorbeeld `HOOG-VERLEGGING-21`, RA-10) |
| Verkoop of inkoop in 1c, 1d | geblokkeerd als gewone grootboekrubriek; 1c en 1d komen uit de kantine-invoer respectievelijk de privégebruikrecords van een auto |
| Verkoop in 2a, 4a of 4b | geblokkeerd (die rubrieken zijn voor btw die naar u is verlegd) |
| Verkoop met tarief `verlegd` (`VERLEGD-NL`) in 1e | omzet in 1e, geen btw (de afnemer geeft de btw aan in 2a) |
| Inkoop met `btw_aangifte` = `verlegd` (2a, 4a, 4b) | grondslag in de linkerkolom, verschuldigde btw in de rechterkolom, dezelfde btw in 5b als aftrekbaar (anders niet in de aangifte) |
| Code met `btw_aangifte` = `import` (btw betaald aan de Douane) | geblokkeerd met "Hulp nodig": die invoer is niet gebouwd; met een vergunning artikel 23 boekt u via *Inkoop → Invoer met vergunning artikel 23*. Nooit 21% of 9% over het hele bedrag (MVP-44 F-C) |
| Inkoop, aftrekbaar, tarief > 0% | btw naar 5b; grondslag niet in de aangifte |
| Inkoop, aftrekbaar, tarief 0% of vrijgesteld | geblokkeerd — tegenstrijdig (RA-11: `INKOOP-VERLEGGING-EU`, `-BOUW`, `-RIJKS`, `INKOOP-BUITEN-EU`) |
| Inkoop, niet aftrekbaar | niet in de aangifte |
| Codeversie met status ≠ `geverifieerd` | ingedeeld én blokkerende bevinding **R03** (RA-15) |
| Regel zonder btw-code op een opbrengstrekening | niet in de aangifte; waarschuwing **R05** |

Elke geblokkeerde regel telt in geen enkele rubriek en staat met zijn post in een bevinding; `gereed_voor_verzending` is
dan onwaar.

**Margeregeling (margecodes).** De codes `MARGE-21` (rubriek 1a) en `MARGE-09` (1b) dragen in de codetabel
`btw_aangifte = marge` op grond van art. 28b–28h Wet OB 1968 (besluit RA-08 in `docs/BESLUITEN-FISCAAL.md`). De btw
wordt over de **winstmarge** berekend en niet over de factuurwaarde. Die berekening bestaat sinds K2-MARGE-2: het scherm
*Inkoop → Margegoederen* boekt de winstmarge exclusief btw als grondslag en de btw over de marge als btw, zodat de
aangifte haar zonder uitzondering in 1a/1b indeelt (`indeling_van` blokkeert een margecode niet meer). Op de **gewone**
paden — memoriaal, kas, bankboeking (via `stel_bankboeking_samen`), offerte, verkoopfactuur en inkoopdocument — blijft de
code geweigerd door `BtwCode::reden_niet_boekbaar`, met de reden *"… Boek deze verkoop met Inkoop → Margegoederen; in een
gewone boeking of factuur is de code niet te kiezen: Hulp nodig"*; de factuur weigert via `reden_niet_nieuw_te_boeken`
eerst en toetst daarna `indeling_voor_factuur`. De vervallen code `VRIJ-TWEEDEHANDS` wordt in al die paden geblokkeerd met
een verwijzing naar `MARGE-21`/`MARGE-09`. Er is dus geen stille nul: de omzet komt niet als 21% (of 9%) over het volle
factuurbedrag in 1a/1b en verdwijnt ook niet als vrijgestelde omzet buiten de aangifte. Op een gewone factuur staat voor
deze codes geen *"Vrijgesteld van btw"*; de vermelding *"Bijzondere regeling - gebruikte goederen"* (art. 35a lid 1
onderdeel p) hoort bij de margeboeking en wordt door het scherm getoond.

## 3. Afronden

**Intern** wordt niet afgerond: elke regel is bij het boeken al HALF_UP op centen afgerond (I2), een rubriek is de som van
haar regels.

**Op aangifteniveau** (Toelichting 2026, p. 10, "Bedragen afronden"): *"Rond alle bedragen af op hele euro's. Dit mag u
in uw voordeel doen. Zet bij negatieve bedragen een minteken (-) voor het bedrag."* (`GEVERIFIEERD` tegen de PDF.)

De Toelichting staat afronden in uw voordeel **toe** ("mag"); zij zegt niet welke methode anders geldt. De kern laat de
keuze aan de aanroeper (`Afrondingswijze`):

| Kolom | `Rekenkundig` | `InUwVoordeel` |
|---|---|---|
| Omzet (alle rubrieken) | HALF_UP | HALF_UP — welke richting voor omzet "in uw voordeel" is, zegt de Toelichting niet (open vraag) |
| Verschuldigde btw (1a–4b) | HALF_UP | naar beneden (richting −∞): minder te betalen, ook bij een negatief bedrag |
| Voorbelasting (5b) | HALF_UP | naar boven (richting +∞): meer aftrek |
| 5a | som van de afgeronde btw-kolommen 1a–4b | idem |

5a op aangifteniveau is de som van de **afgeronde** rubrieken, omdat het aangifteprogramma rekent met wat is ingevuld
("Het aangifteprogramma berekent automatisch …"). Dat is een afleiding, geen letterlijke tekst (open vraag).

## 4. Welk tijdvak?

Een regel telt mee in het tijdvak waarin de **boekdatum** van haar post valt (maand, kwartaal of jaar). Beperkingen:

- Een memoriaalpost heeft geen aparte verschuldigdheidsdatum. Volgens art. 13 Wet OB is de btw meestal verschuldigd bij
  (uiterlijke) factuuruitreiking of ontvangst (`docs/BRONNEN-FISCALE-WIJZIGINGEN.md` §B). `peilmoment.rs` kan die datum per
  deelbedrag berekenen, maar het grootboek bewaart de gegevens daarvoor (prestatie-, factuur-, ontvangstdatum) niet. Wie
  een post op een andere datum boekt dan de verschuldigdheidsdatum, krijgt hem in een ander tijdvak.
- Het tarief is wél eenduidig: de regel bewaart de gebruikte codeversie (migratie 003), en het memoriaal weigert codes met
  meer dan één tariefversie (VOORTGANG F23). De aangifte rekent met de bewaarde versie, nooit met de datum van vandaag.
- Rubriek 3b: goederen naar **factuurdatum**, diensten naar het **tijdvak van verrichting** (Toelichting 2026, 3b). Het
  grootboek bevat alleen de boekdatum; bij een factuur is die `min(factuurdatum, uiterste factuurdatum van art. 34g)`
  (goederen) of de leverdatum (diensten). P09/P10 controleren dat in de samengestelde berekening voor facturen; een
  memoriaalpost in 3b heeft helemaal geen factuur en blijft buiten die controle.
- Een tegenboeking telt in het tijdvak van haar eigen boekdatum. Corrigeert zij een post uit een eerder tijdvak, dan meldt
  P17 dat.
- Het concept kan ook over een open periode worden opgesteld; dat geeft waarschuwing **R06**.
- **Inkoopfacturen en bonnen (migratie 007, sprint 17).** De berekening van de aangifte is hiervoor niet gewijzigd: een
  geboekte inkoopfactuur is een journaalpost met per regel een grondslagregel (kostenrekening, rol `grondslag`) en een
  btw-regel met de inkoopcode. Is de code aftrekbaar (`voorbelasting_aftrekbaar = ja`), dan staat de btw op de
  voorbelastingrekening met rol `btw` en telt zij in **5b**; is zij niet aftrekbaar, dan gaat de btw naar de
  kostenrekening en niet naar 5b. De boekdatum is de **factuurdatum** (art. 15 lid 1 onderdeel a Wet OB: de btw "die in
  rekening is gebracht"; open vraag A14). Een creditnota is de tegenboeking van de hele post op haar eigen datum en
  verlaagt 5b in dát tijdvak. Inkoopcodes die de aangifte niet kan indelen (verlegging, invoer buiten de EU, RA-11)
  weigert de kern bij het boeken. Bewezen door `boekhoud-core/tests/inkoop.rs` (5b via `concept`) en
  `boekhoud-app/src/tests_inkoop.rs` (5b op de echte pagina-gegevens, ook −105,00 na de creditnota in het volgende
  kwartaal), en in de gebouwde app door `apps/web/scripts/verifieer-inkoop.mjs`.

## 5. De 21 controlepunten

De ernst komt uit `btw-controlepunten.csv`. Een punt met ernst *blokkade* blokkeert als het niet *geslaagd* of *niet van
toepassing* is — **ook als het niet uitvoerbaar is**. Een punt in de CSV dat de kern niet kent, wordt "niet uitvoerbaar".

| Punt | Ernst | Status | Wat de kern doet |
|---|---|---|---|
| P01 | blokkade | **gebouwd** | Per post en codeversie: Σ btw-regels = Σ HALF_UP(tarief × grondslag) per grondslagregel; afkeur bij afwijking > € 0,01. Bij de methode **per factuurtotaal per tarief** (besluit KV-B4) rekent de kern per post de verwachte btw als HALF_UP(tarief × Σ grondslag) per codeversie; de methode komt per post uit `afronding_per_post` en is dezelfde die de factuur vastlegde (I3) |
| P02 | blokkade | **gebouwd** (sprint 15, met facturen) | per regel van elke (credit)factuur waarvan de post in het tijdvak valt: netto = HALF_UP(aantal × prijs), tolerantie € 0,01. Een post met een verkoopcode zonder factuur in deze administratie (bijv. memoriaal): niet uitvoerbaar → blokkeert; geen facturen en geen verkoopomzet: niet van toepassing |
| P03 | blokkade | **gebouwd** (sprint 15, met facturen) | Σ regels = nettototaal van de factuur (tolerantie € 0,01); verder als P02 |
| P04 | blokkade | **gebouwd** (sprint 15, met facturen) | de journaalpost van de factuur boekt debiteuren = totaal, omzet = netto en btw = btw-totaal (creditfactuur met omgekeerd teken); verder als P02 |
| P05 | blokkade | **gebouwd** (sprint 15, met facturen; methode sinds WP-KV-B1, 21-10-2026) | Σ btw per regel = btw-totaal van de factuur, exact; verder als P02. Bij de methode **per factuurtotaal per tarief** (besluit KV-B4) groepeert P05 de nettobedragen van de factuur per btw-codeversie en vergelijkt zij Σ HALF_UP(tarief × Σ netto) met het btw-totaal: de btw per regel is dan alleen informatief. Zonder die navolging zou een eigen factuur met de totaalmethode de aangifte onterecht blokkeren. Kent P05 een codeversie niet, dan geldt de strenge vergelijking per regel |
| P06 | blokkade | **gebouwd** (sprint 15, met opgaaf) | 3b exact = Σ opgaaf ICP. Sinds sprint 15 stelt de kern de opgaaf uit de facturen op (`factuur::icp_opgaaf`) en geeft de app haar altijd mee; een factuur met een ICP-regel zonder btw-id van de afnemer maakt de opgaaf onvolledig → afgekeurd met de factuurnummers |
| P07 | waarschuwing | **gebouwd** (sprint 15, met opgaaf) | elke post met een grondslagregel in 3b hoort bij een factuur in de opgaaf ICP en omgekeerd (een memoriaalpost in 3b wordt gemeld); geen van beide: niet van toepassing |
| P08 | blokkade | **gebouwd** (sprint 15, met opgaaf) | elke ICP-regel heeft een btw-id met VIES-uitkomst "geldig"; zonder VIES-koppeling is die uitkomst altijd `niet_gecontroleerd`, dus blokkeert P08 bij elke intracommunautaire prestatie. Geen 3b en lege opgaaf: niet van toepassing |
| P09 | waarschuwing | uitvoerbaar in de app (K2-PERIODE-1) voor **facturen**: getoetst aan de factuurdatum en de uiterste dag van art. 13 lid 3 Wet OB; een memoriaalpost zonder factuur blijft buiten de controle | de kern deelt in op boekdatum en kent geen factuurdatum; de app controleert dit punt bij het samenstellen van de aangifte uit de definitieve facturen |
| P10 | waarschuwing | uitvoerbaar in de app (K2-PERIODE-1) voor **facturen**: getoetst aan de leverdatum; een memoriaalpost zonder factuur blijft buiten de controle | de kern deelt in op boekdatum en kent geen leverdatum; de app controleert dit punt bij het samenstellen van de aangifte uit de definitieve facturen |
| P11 | waarschuwing | **gebouwd** | 5b > 5a geeft een signaal |
| P12 | waarschuwing | **deels**: alleen auto's | 1d en P12 worden gevuld uit de privégebruikrecords van een **auto** (SF-5); ander geboekt privégebruik zonder autoregel wordt niet gezien |
| P13 | informatief | **deels**: 2026 en desktopbronnen | de grens komt uit `btw-parameters.csv` (één rij vanaf 2026-01-01) en het werknemersaantal uit de verloning of invoer; zonder die bronnen blijft P13 *Onbekend*. De controle is een gemiddelde-signaal, geen toets per begunstigde |
| P14 | blokkade | **gebouwd** (uitzondering RA-31 sinds 20-10-2026) | alle rubrieken nul terwijl er omzet op een opbrengstrekening staat die niet als vrijgesteld is bevestigd → afgekeurd. Alleen omzet met een **verkoopcode** met tarief `vrijgesteld`, rubriek `-` en een grondslag die niet `TE VALIDEREN` is, is geen grond voor afkeuring; omzet zonder code, met een inkoopcode of met een code die zelf geen vrijstelling bevestigt (tarief `vrijgesteld` en een grondslag die nog `TE VALIDEREN` is) blijft dat wel (RA-31, `docs/BESLUITEN-FISCAAL.md`) |
| P15 | waarschuwing | **gebouwd in de applicatielaag** (V090); de kern heeft de gegevens niet en meldt het punt als *niet uitvoerbaar* (`crates/boekhoud-core/src/btw_aangifte.rs`, `Context::controleer`) | vergelijkt de vastgelegde aangifte van het **vorige tijdvak** met een verse berekening van dat tijdvak; zonder vastgelegde aangifte meldt P15 eerlijk dat de aansluiting niet kan worden gecontroleerd. Een verschil blokkeert niet, maar maakt een latere boeking in een ingediend tijdvak zichtbaar (N8). Een rubriek die de kern niet berekent, wordt niet vergeleken; de melding noemt die rubriek apart |
| P16 | waarschuwing | **niet van toepassing** (met reden) | de kern rondt de rubriekbedragen zelf op hele euro's af; een tweede decimaal kan niet ontstaan. De controle op het totaal staat in P20 (D-F2456) |
| P17 | waarschuwing (SUP-OP2: blijft waarschuwing) | **gebouwd** (taak 27, 21-10-2026) | elke correctiepost op een eerder tijdvak (toegewezen door de gebruiker, of de tegenboeking van een post uit een eerder tijdvak) wordt gemeten volgens de meetmethode S11 (standaard *alle correcties bij elkaar, zonder salderen*: de som van de absolute btw-effecten). De grens komt uit `data/belasting/btw-parameters.csv` (vanaf 2025 "ten hoogste € 1.000", 24-01-2019 t/m 2024 "minder dan € 1.000"; de strengste rij op het begin van het oudste en het einde van het gecorrigeerde tijdvak). Boven de grens, bij een onbekende grens of bij de oude KOR: signaal met de overtredingstekst (SUP-12). Geen correcties: niet van toepassing. Er wordt **niet** gesaldeerd (F900) |
| P18 | blokkade | **gebouwd** | vrijgestelde verkoopcode met een rubriek ≠ `-` → afgekeurd |
| P19 | blokkade | **gebouwd** | 0%-code buiten 1e/3a/3b of vrijgestelde code in 1e/3a/3b → afgekeurd |
| P20 | blokkade | **gebouwd** | 5a is de som van de afgeronde rubrieken en het totaal is 5a min 5b (RA-16); een afwijking blokkeert (D-F2456). Een onberekend totaal geeft *niet uitvoerbaar* |
| P21 | waarschuwing (blokkade zodra het ICP-deel afkeurt) | deels gebouwd | het **ICP-deel** is gebouwd (WP-KV-ICP, besluit KV-E3; `docs/FO-ICP-VERVOERSBEWIJS.md`): per intracommunautaire goederenlevering beoordeelt de kern het vervoersbewijs — *ontbreekt* of *beoordeeld onvoldoende* keurt P21 af en blokkeert, *te beoordelen* geeft een signaal, anders blijft het overige dossierdeel *niet uitvoerbaar* omdat de kern daar geen dossier van beheert. De ernst in `btw-controlepunten.csv` is `waarschuwing`; alleen bij een afgekeurd ICP-deel verhoogt de kern haar naar blokkade (ICP-VB-3 in `docs/NACHT-BESLUITEN-2026-10-18.md`) |

Aanvullende indelingsbevindingen (geen controlepunt uit de CSV): **R01** onbekende btw-status (blokkade), **R02** regel niet
in te delen (blokkade), **R03** codeversie niet geverifieerd (blokkade), **R04** rubriek niet geverifieerd (blokkade),
**R05** omzet zonder btw-code (waarschuwing), **R06** periode nog open (waarschuwing).

**Gevolg:** met de huidige data is `gereed_voor_verzending` altijd onwaar: elke code in `btw-codes-2026.csv` heeft status
`te-valideren` (R03). Daarnaast zijn P02–P05 niet uitvoerbaar zodra er omzet met een verkoopcode zonder factuur is geboekt
(memoriaal of bank), en blokkeert P08 bij elke intracommunautaire prestatie omdat er geen VIES-controle is (status
`niet_gecontroleerd`). Een tijdvak zonder posten heeft sinds sprint 15 geen blokkerende bevinding meer (P02–P07 niet van
toepassing of geslaagd); indienen blijft dan in de app uitgeschakeld omdat er niets te verantwoorden is.

## 6. Beperkingen

- Verlegging naar de ondernemer (2a, 4a, 4b) wordt sinds MVP-5 (20-10-2026, BTWC-02) berekend uit inkoopfacturen met een
  verlegde code. Niet gebouwd: btw bij invoer (de grondslag is de douanewaarde, art. 19; `INKOOP-INVOER-*` worden
  geweigerd, ook met verlegging), de verkoopfactuur met `VERLEGD-NL` (btw-id afnemer en vermelding "btw verlegd"; boeken
  kan via het memoriaal) en het tijdvak van een EU-dienst (art. 13 lid 1 a: het tijdvak van verrichting; de kern boekt op
  de factuurdatum en waarschuwt). Of invoer over de douanewaarde gaat, staat sinds de expertreview in de kolom `grondslag`
  van de codetabel, niet meer in de tekst van de basisregel (F745).
- De rubriek 2020–2023 is **vastgesteld**: O23 is op 5-11-2026 gesloten, omdat de *Toelichting bij de aangifte
  omzetbelasting* van 2020, 2021, 2022 en 2023 in het Web Archive is gelezen en de rubrieken in die jaren gelijk zijn aan
  2026 (`docs/btw-verificatie/2020-2025/`). De rubriekentabel bestaat sinds 05-11-2026 voor **2020–2023** en 2026
  (besluit BTW-HIST-1, `docs/BESLUITEN.md` §88). Een aangifte over 2020–2023 kan alleen na een uitdrukkelijke
  bevestiging van de twee risico's van die jaren (OSS vanaf 1 juli 2021 en de wijzigingen van tabel I per 2023, 2024 en
  2025); zonder die bevestiging blokkeert bevinding **R08** en blijft het concept staan. De bevestiging gaat mee in het
  resultaat en in de vastgelegde momentopname. **Sinds 7-11-2026 (JAAR-1)** zijn ook **2024 en 2025** toegevoegd (13
  rijen per jaar, tegen de officiële PDF's; `docs/btw-verificatie/2020-2025/RUBRIEKEN-2024-2025.md`); die twee jaren
  hebben dezelfde 5a-blokkade als 2020-2023 (de Toelichting licht 5a niet apart toe). Voor **2027** is de officiële lijst nog niet gepubliceerd; de app meldt dat en laat boeken,
  rapportages en de volledige export werken. Boeken en export over 2020–2023 kunnen altijd (F742).
- KOR en naar u verlegde btw: hoe de verlegde btw onder de KOR (art. 25/25a) wordt aangegeven en of zij aftrekbaar is, is
  niet onderzocht (ONBEKEND, F744). Staat de KOR aan en staat er btw van een verlegde code in 2a, 4a, 4b of 5b, dan
  **blokkeert** bevinding **K01** het gereedmelden (behoudende variant, CLAUDE.md §6.1; Hulp nodig). Concept en export
  blijven beschikbaar; er wordt niets afgetrokken of weggelaten (F743).
- 1c en 1d zijn gebouwd (1c met een onbekende grens, 1d alleen voor auto's); OSS (RA-01), btw bij invoer die aan de
  Douane is betaald (`INKOOP-INVOER-21/09`; met een vergunning artikel 23 is die invoer er wel, K2-INVOER-2),
  KOR-verwerking en pro-rata-aftrek (na taak 55) zijn dat niet. De margeregeling is gebouwd (K2-MARGE-2,
  *Inkoop → Margegoederen*). Suppletie en oninbare vorderingen zijn sinds taak 27 gebouwd (§11).
- De opgaaf ICP maakt de kern sinds sprint 15 uit de definitieve (credit)facturen van het tijdvak (per land en btw-id:
  leveringen en diensten, creditfacturen negatief). Omzet in 3b die met een memoriaalpost is geboekt, staat er niet in
  (P07 meldt die). De VIES-uitkomst komt uit de vastgelegde controles van het **huidige** btw-id (hoogste volgnummer,
  M-3); zonder btw-id of zonder controle van dat nummer is zij `niet_gecontroleerd`. Controles van een eerder btw-id
  blijven bewaard en tellen niet mee.
- P09 en P10 (periodisering ICP) worden in de samengestelde berekening voor **facturen** gecontroleerd. Een 3b-post die
  met een memoriaal is geboekt heeft geen factuur en blijft buiten die controle; P07 meldt haar wel als niet in de
  opgaaf ICP.
- De btw/ICP-XBRL bestaat in `crates/boekhoud-core/src/btw_xbrl.rs`, maar gebruikt NT20 (BD-release 20251210.b); de
  NT21-mapping uit besluit AANGIFTE-8 is nog niet door de externe SBR-specialist geleverd en gevalideerd.

## 7. Tests

`cargo test -p boekhoud-core`: `tests/btw_aangifte.rs` (handberekende voorbeelden per rubriek, de controlepunten, de echte
data uit `data/`, golden master `tests/btw_aangifte_golden.txt` over een fictieve testadministratie met `T-`-codes),
`tests/btw_aangifte_eigenschappen.rs` (proptest: elke grondslag in precies één rubriek, btw-kolommen = som van de
btw-regels, tegenboekingen heffen elkaar op, maanden = kwartaal = jaar), `tests/inkoop.rs` (verlegde inkoop: 2a, 4a, 4b
en 5b, creditnota, proptest dat 2a/4a/4b = tarief × grondslag HALF_UP per regel en 5b gelijk bij aftrek, totaal 5a − 5b)
en unittests in de module. De golden master bevat sinds MVP-5 een verlegde inkoop (post 11). De golden master
wordt alleen herschreven met `BTW_GOLDEN_SCHRIJF=1`; elke wijziging moet daarna worden nagekeken. `insta` (1.49.0 op
crates.io, 2026-10-16) is bewust niet toegevoegd: dat had `Cargo.lock` gewijzigd terwijl een ander werk daaraan liep.
P02–P08 met echte facturen staan in `tests/factuur.rs` (factuur → journaalpost → rubriek 1a en P02–P05 geslaagd;
creditfactuur brengt alles op nul; opgaaf ICP per afnemer met P06/P07/P08; proptest: ICP-totaal = rubriek 3b).
De app-laag dekt de opgaaf ICP met unittests in `crates/boekhoud-app/src/btw.rs` (mapping naar het contract en de
CSV met BOM, decimale komma en Nederlandse kop) en met een test die de **echte**
`data/belasting/btw-controlepunten.csv` leest en eist dat P06 en P08 ernst `blokkade` hebben; de pagina zelf is in
Vitest gedekt (tabel, lege toestand, blokkade en export).

## 8. Open vragen voor fiscaal onderzoek

Voorstel om op te nemen in `docs/RA-REVIEWLIJST.md` (nummering vrij te kiezen):

| # | Vraag | Waarom | Huidig gedrag |
|---|---|---|---|
| A1 | Welke afrondingswijze gebruikt het product standaard: in uw voordeel of rekenkundig? | De Toelichting staat beide toe ("mag") | de aanroeper kiest |
| A2 | Mag of moet de omzetkolom ook "in uw voordeel" worden afgerond, en in welke richting? | De Toelichting zegt het niet; omzet bepaalt de btw niet direct, maar 3b moet aansluiten op de opgaaf ICP | HALF_UP |
| A3 | Is 5a de som van de afgeronde rubrieken 1a–4b (zoals het aangifteprogramma rekent)? | Afgeleid, niet letterlijk | ja |
| A4 | Wat is de formule voor het totaal te betalen of terug te vragen, en heeft het digitale formulier na 5b nog rubrieken? | **Beantwoord (RA-22):** 5a min 5b op de afgeronde rubriekbedragen; in 2026 geen rubrieken na 5b. Bron: Toelichting 2026 en BD-invullen (voorbeeld 1.050 - 210 = 840) | berekend (5a - 5b) |
| A5 | Hebben 1c, 1d en 2a een omzetkolom? | Niet in de Toelichting; de NT21-btw-mapping is nog niet door de SBR-specialist geleverd. Voor 2a besloten in BTWC-02 ("Omzet en verschuldigde btw in rubriek 2a"); de letterlijke zin uit de Toelichting is niet geciteerd (MIDDEL, F701) | 2a: ja (MVP-5); 1c: omzet en btw (OPEN-17); 1d: alleen btw |
| A6 | Moet een code met status `te-valideren` het gereedmelden blokkeren? | Volgt uit RA-15 en G3, maar blokkeert nu elke aangifte | blokkeert |
| A7 | Is de boekdatum aanvaardbaar als tijdvakcriterium tot het grootboek prestatie-, factuur- en ontvangstdatum bewaart? | Art. 13 Wet OB; 3b goederen naar factuurdatum, diensten naar verrichting | boekdatum |
| A8 | Moet de kolom `rubriek_btw_aangifte` voor aftrekbare inkoopcodes `5b` zijn in plaats van `-`? | `-` betekent nu zowel "niet aangeven" (vrijgestelde verkoop) als "naar 5b" (inkoop); de kern leidt 5b af uit categorie en aftrekbaarheid | afgeleid |
| A9 | Geldt de tolerantie van € 0,01 in P01 per regel, per factuur of per post? | De afkeurgrond noemt alleen "Afwijking groter dan 0,01" | per post en codeversie |
| A10 | Geldt de grens van € 1.000 voor zelf corrigeren per fout of per tijdvak, en is het btw-effect van een tegenboeking de juiste maat? | Toelichting 2026 "Fout in uw btw-aangifte" | signaal boven € 1.000 netto btw-effect |
| A11 | Moet omzet zonder btw-code op een opbrengstrekening blokkeren? | Kan omzet buiten de btw zijn, of een vergeten code | waarschuwing (R05) |
| A12 | Mag een aangifte over een open periode gereed worden gemeld? | Er kunnen nog boekingen bijkomen | waarschuwing (R06) |
| A13 | P14 (nihil met omzet): uitzondering voor uitsluitend vrijgestelde omzet (zie RA-16)? | Nu blokkeert P14 dan onterecht | blokkeert, behalve bij uitsluitend vrijgestelde omzet (gebouwd 20-10-2026, RA-31) |
| A14 | Is de factuurdatum van een inkoopfactuur het juiste moment waarop de btw "in rekening is gebracht" (art. 15 lid 1 onderdeel a Wet OB), dus het tijdvak voor 5b? Of telt de ontvangst van de factuur, of (bij een bon) de betaaldatum? | Het grootboek kent één boekdatum; de ontvangstdatum wordt niet vastgelegd | boekdatum = factuurdatum |

## 9. Bevindingen over de data (status `REPORTED`, niets gewijzigd)

Geen nieuwe bewezen fout gevonden tegen de Toelichting 2026: de rubriekentabel (13 rubrieken, namen en omschrijvingen) en
de periodiseringstekst van 3b komen overeen met de PDF. De tegenstrijdigheden die de kern blokkeert, zijn al gemeld:
`NUL-GERECHT` (RA-09), `HOOG-VERLEGGING-21` (RA-10), de inkoopcodes voor verlegging en invoer (RA-11).
`KOR-LAAG` is op 20-10-2026 verwijderd (RA-05, F395). Sinds MVP-taak 3 (20-10-2026, BTWC-01) staan `VRIJ-NOTARIS`,
`VRIJ-WONING`, `NUL-GERECHT`, `HOOG-VERLEGGING-21`, `INKOOP-VERLEGGING-EU`/`-BOUW`/`-RIJKS` en `INKOOP-BUITEN-EU` niet
meer in de meegeleverde tabel. In een bestaande administratie blijven hun versies staan: een aangifte over een tijdvak
met zo'n code rekent en blokkeert zoals hierboven, maar de code is niet meer te kiezen (melding met besluit en
vervanger).
Nieuw, `INFORMATIONAL`: de dubbele betekenis van `-` in `rubriek_btw_aangifte` (vraag A8).

## 10. De pagina Btw-aangifte in de app

**Status:** `GESCHREVEN` en in de Windows-app gebouwd (`crates/boekhoud-app/src/btw.rs`, `apps/desktop/src-tauri/src/btw.rs`, `apps/web/src/paginas/BtwAangiftePagina.tsx`). Wat de pagina doet, voor zover het afwijkt van of aanvult op de kern:

- **Berekening op aanvraag.** Het concept wordt bij elke aanvraag opnieuw uit het grootboek berekend; er is geen opslag van een concept en geen migratie. Rubriekentabel, controlepunten en codestatussen komen uit de meegeleverde seed (`data/belasting/`, `data/btw/`); de rubriekentabel wordt per aangiftejaar gelezen. Een jaar zonder rijen in `btw-aangifte-rubrieken.csv` geeft een Nederlandse melding ("Voor 2027 is de rubriekenlijst … nog niet vastgesteld of ingelezen; boeken, rapportages en de volledige export kunnen wel"), geen concept; een jaar vóór 2020 krijgt een eigen melding dat het niet wordt ondersteund. De opgaaf ICP wordt bij elke aanvraag uit de **definitieve (credit)facturen** van het tijdvak opgesteld (`factuur::icp_opgaaf`, per land en btw-id) en met het concept aan de pagina meegegeven; P06, P07 en P08 gebruiken die opgaaf. P06 is dus niet "altijd niet uitvoerbaar": hij blokkeert alleen als de opgaaf onvolledig is (een ICP-factuur zonder btw-id van de afnemer) of als haar totaal niet gelijk is aan rubriek 3b. P08 blokkeert zolang VIES niet aan de app is gekoppeld: de VIES-uitkomst van elk btw-id is dan `niet_gecontroleerd` (§6).
- **Tijdvak.** Het aangiftetijdvak ligt per administratie vast (Instellingen → Administratie) met ingangsdatum en auditregel; de pagina stelt het vastgelegde tijdvak voor. De gebruiker kiest daarnaast het concrete tijdvak (maand, kwartaal of jaar) in de keuzelijsten. Het tijdvak wordt nooit uit de omzet of de rechtsvorm afgeleid (F70).
- **Afronding.** Een zichtbare keuze (rekenkundig of in uw voordeel), standaard **rekenkundig** omdat afronden in eigen voordeel een fiscaal voordeel is dat nog niet op onderzoek is bevestigd (RA-19; `docs/BESLUITEN-FISCAAL.md`). De afronding is een instelling per administratie (S09) en wordt per concept bewaard.
- **Rubrieken die de kern niet berekent** (nu nog het dossierdeel van P21 en de OSS-aangifte; 1c, 1d en 3c zijn gebouwd, sinds MVP-5 ook 2a, 4a en 4b) hebben in de weergave **geen bedragen**, ook geen nul: de pagina toont "nog niet ondersteund" met de reden uit de kern. Onderaan de tabel staat de **totaalregel 5a min 5b** (RA-22), met een positief bedrag als te betalen en een negatief bedrag als terug te vragen; kan de kern het totaal niet berekenen, dan staat er "Niet berekend" met de reden en geen bedrag.
- **Opgaaf ICP.** Onder de rubrieken staat de opgaaf ICP: per afnemer het land, het btw-id, de leveringen, de diensten, het totaal (exact in centen, nooit in de client herberekend) en de VIES-uitkomst, met per regel de **facturen** (factuurnummer en boekdatum, als link naar het journaal) waaruit de kern haar heeft opgesteld. Het totaal staat in een aparte voetregel. Zonder intracommunautaire prestaties toont de kaart de lege toestand "Geen intracommunautaire leveringen in dit tijdvak", met de uitleg dat de opgaaf leeg is en dat rubriek 3b zonder intracommunautaire omzet ook nul hoort te zijn — geen nulrij die een berekening suggereert. Blokkades van P06 (rubriek 3b ≠ ICP-totaal, of een factuur zonder btw-id) en P08 (btw-id niet door VIES bevestigd) staan in dezelfde kaart met **dezelfde weergave als het paneel Controles** (statuspil, pictogram, melding en postlinks); een ontbrekend btw-id wordt bovendien apart bij de factuur genoemd. Zijn er wel ICP-facturen maar mist elke factuur het btw-id, dan staat er "Geen complete ICP-regels in dit tijdvak" met de onvolledige facturen en P06 eronder. Is de opgaaf leeg terwijl P06 of P08 blokkeert, dan zegt de kaart dat de aangifte niet in orde is.
- **Rechten** (`docs/RECHTEN-MATRIX.md`): het concept bekijken en exporteren vraagt leesrecht op *BTW — Aangifte opstellen*; elke aanvraag, toegestaan of geweigerd, staat in het auditlog (entiteit `module`). Het menu-item *Btw-aangifte* (groep *Belasting*) bestaat alleen met dat recht. De indienstap bestaat alleen met het recht *BTW — Aangifte indienen* (Aanmelden). *BTW — Overzicht* is een apart, alleen-lezen scherm (zie §10.1); Lezer en Auditor hebben daarom geen toegang tot deze pagina.
- **Indienen.** Het WUS/verzoek en de drie kanalen zijn gebouwd, maar een echte Digipoort-aansluiting (endpoints, PKIoverheid-testcertificaat en OSWO-relatienummer) ontbreekt; zonder kanaal wordt er niets verzonden. De knop is uitgeschakeld zolang de kern een blokkerende bevinding heeft (met de reden in de pagina). Is het concept gereed, dan volgt een bevestiging (vakje, dan knop) en meldt de laatste actie dat er **niets is ingediend**; er is geen succesmelding zonder echte ontvangstbevestiging.
- **Export.** *Concept exporteren (CSV)* opent het systeemvenster "Opslaan als" en schrijft een CSV (UTF-8 met BOM, `;`, CRLF) met kolommen `onderdeel;code;omschrijving;omzet_exact;omzet_aangifte;btw_exact;btw_aangifte;status;toelichting;posten`: een kop met de conceptstatus en afronding, "gereed voor verzending", 13 rubrieken (niet berekende met lege bedragen en de reden), de regel *totaal* met het bedrag van 5a min 5b (of "niet berekend" met de reden), een regel *taxonomie* die de versie en de status van de btw-mapping noemt, en alle bevindingen met hun posten. Bedragen in Nederlandse notatie zonder duizendtalscheiding; tekstcellen die met `=`, `+`, `-` of `@` beginnen krijgen een apostrof ervoor. De webinhoud ziet de naam, de grootte en het volledige pad van het geschreven bestand en toont tijdens het schrijven een voortgangsbalk met de werkelijk geschreven bytes.
- **Export van de opgaaf ICP.** *Opgaaf ICP exporteren (CSV)* gebruikt dezelfde weg en dezelfde opmaak (UTF-8 met BOM, `;`, CRLF, decimale komma, formulebeveiliging) en schrijft `onderdeel;land;btw-id afnemer;leveringen;diensten;totaal;vies-status;facturen;toelichting`: een regel `opgaaf` met het tijdvak en de status (volledig, onvolledig of blokkerend), één regel per afnemer, een regel `onvolledig` per factuur zonder btw-id (met de reden in de toelichting) en een regel `totaal`. `volledig` betekent: geen factuur zonder btw-id en geen blokkende P06 of P08; een niet-blokkerende waarschuwing zoals P07 blijft in het paneel Controles. Dezelfde rechten en hetzelfde auditlog als het concept; de webinhoud ziet ook hier de naam, de grootte en het volledige pad van het geschreven bestand.
- **Journaal.** Rubrieken en bevindingen linken naar de betrokken posten (`#/boekhouding/journaal/JJJJ-MM/post/<id>`, de maand van de boekdatum); het journaal markeert die post met een label en een rand.
### 10.1 Het btw-overzicht per tarief en de afstemming (V096)

**Status:** `GESCHREVEN` en gebouwd (`crates/boekhoud-core/src/btw_overzicht.rs`, `crates/boekhoud-app/src/btw.rs`, `apps/web/src/paginas/BtwOverzichtPagina.tsx`). Dit overzicht is **alleen-lezen** en vraagt het recht *BTW — Overzicht*; de lezer en de auditor hebben dat recht, terwijl zij de aangiftepagina niet zien.

- **Per tarief.** Per btw-code die in het tijdvak in een btw-regel voorkomt: het tarief, de grondslag (de omzet- of kostenkolom), het btw-bedrag en de rubriek. Een regel die niet in een rubriek indeelt (vrijgesteld, 0%, een inkoopregel waarvan alleen de btw in 5b telt) telt wel als grondslag maar heeft geen rubriek; een geblokkeerde code wordt als zodanig gemarkeerd. Een herzieningscode heeft geen grondslag.
- **Afstemming.** Per grootboekrekening waarop in het tijdvak een btw-regel staat: het saldo volgens het journaal in de richting van de groep (passief bij 5a: credit positief; actief bij 5b: debet positief), het bedrag dat het concept aan die rekening toerekent en het verschil. De totalen 5a en 5b komen uit het concept; het saldo is de som van de bijbehorende rekeningen. Een handmatige boeking zonder btw-code op een btw-rekening verschijnt daardoor als verschil. Een rekening waarop in het tijdvak geen btw-regel staat, komt niet in de lijst; de kern verzint geen rekeningen.

## 11. Suppletie (taak 27, MVP-7; 21-10-2026)

**Status:** `GESCHREVEN` en gebouwd op tak `mvp-suppletie` (`crates/boekhoud-core/src/btw_suppletie.rs`,
`crates/boekhoud-app/src/btw_suppletie.rs`, migratie 037, `apps/web/src/paginas/BtwSuppletiePagina.tsx` en
`BtwCorrectiesKaart.tsx`). Grondslag: MVP-7, SUP-01 t/m SUP-14 (`BESLUITEN-FISCAAL.md` §15), afwijkingen van de operator
R2-SUP-OP2 (P17 blijft waarschuwing), OP3 (handmatige invoer van eerder ingediende bedragen), OP7 (afrekening boeken) en
OP8 (oninbare vorderingen; pro rata na taak 55). Bronnen: `docs/onderzoek/MVP-46-SUPPLETIE.md`,
`docs/onderzoek/DUBBELCHECK-BTW-SUPPLETIE.md`.

- **Parameters.** `data/belasting/btw-parameters.csv` (UTF-8 met BOM, `;`) met `geldig_van`, `geldig_tot`, `bron` en
  `status`: correctiegrens, suppletietermijn, aantal kalenderjaren en de grens personeelsvoorzieningen (niet gebruikt door de
  kern). De kern leest geen fiscale waarde uit de code. Een ongeldige rij (onbekende parameter of regel, overlap) wordt
  geweigerd.
- **Correcties toewijzen.** Een post na het einde van het gecorrigeerde tijdvak kan de gebruiker toewijzen aan dat tijdvak,
  met verwerking *eerstvolgende aangifte*, *suppletie* of *brief* en markering *geen*, *ICV dubbel* of *oude KOR*. ICV
  dubbel gaat per brief, oude KOR altijd via een suppletie; een suppletie kan alleen binnen het lopende jaar plus vijf
  kalenderjaren. Elke toewijzing is een nieuwe rij (append-only, `btw_correctie`); de laatste rij per post geldt. Een post
  die in een ingediende suppletie staat, kan niet meer worden toegewezen (trigger én applicatielaag).
- **Geen dubbeltelling.** Een post met verwerking *suppletie* of *brief* telt **niet** in de rubrieken van de lopende
  aangifte en ook niet in de opgaaf ICP van de lopende aangifte; alleen in de suppletie (F901, F915). De correctie van
  3b hoort bij het gecorrigeerde tijdvak, met een brief aan het Central Liaison Office om de opgaaf ICP van dat tijdvak
  te corrigeren (Toelichting bij de Suppletie btw 2025 p. 3–4; SUP-07). P02–P05 kijken alleen naar de facturen van
  posten die in de aangifte tellen. Een post met *eerstvolgende aangifte* telt in de lopende aangifte.
- **Niets verdwijnt stil (F913).** Toewijzen aan een *suppletie* kan alleen als er een rubriekenlijst voor het jaar is;
  *suppletie* en *brief* alleen als van het tijdvak een ingediende aangifte is vastgelegd (momentopname of handmatig).
  Anders weigert de app met uitleg. P17 toont elke toegewezen post; staat hij nog niet in een ingediende suppletie, dan
  met "wacht op suppletie".
- **Berekening.** Basis is de bewaarde momentopname van de ingediende aangifte (migratie 028) of de handmatig ingevoerde
  bedragen (OP3). Per rubriek: juist = exacte basis + correctie, afgerond op hele euro's met **dezelfde afronding** als de
  oorspronkelijke aangifte. 5a = som van de juiste btw-bedragen 1a–4b; eindtotaal = 5a − 5b; verschil = eindtotaal −
  totaal eerdere aangifte. Op het formulier staan de juiste bedragen, niet de verschillen; de correctie staat als
  toelichting ernaast. Een jaarsuppletie telt de onderliggende tijdvakken op en blokkeert als er een ontbreekt; de basis
  is dan de som van de **per tijdvak afgeronde** bedragen (zoals ingediend), en de correctie komt er exact bij en wordt
  één keer afgerond (F914).
- **Verplichting en termijn.** Verplicht als de meting boven de grens komt, de grens onbekend is of de markering oude KOR
  is; anders toegestaan. Termijn vanaf 01-01-2025: 56 dagen na de door de gebruiker **bevestigde** ontdekkingsdatum (het
  voorstel is de vroegste vastlegdatum van de toewijzingen, R2-SUP-OP6); 2020–2024: "zo spoedig mogelijk"; daarvoor
  `ONBEKEND`.
- **Soorten.** Suppletie, gegevens voor een bezwaarschrift (er is al een suppletie ingediend, SUP-09) en een overzicht voor de brief over 3b (I8:
  alleen melden, R2-SUP-OP5).
- **Controles.** SC1–SC10 en C01–C03; hard bij vastleggen: SC1, SC2, SC3, SC4, SC7, SC9 en C01. C03 (codes nog
  `te-valideren`) blokkeert de totalen niet, maar wordt getoond.
- **Export en vastleggen.** CSV zoals de aangifte (`btw-suppletie-concept-JJJJ-kNN.csv`, met BOM). *Zelf ingediend
  vastleggen* bewaart een momentopname in `btw_suppletie_momentopname` (append-only); de app verzendt niets (I7).
- **Afrekening (OP7, SUP-13).** Na de naheffingsaanslag of teruggaafbeschikking stelt de app een memoriaalboeking voor
  (btw-rekening tegen de rekening met de Belastingdienst) met een waarschuwing als bedrag of richting afwijkt; de
  gebruiker boekt haar zelf (I6). Rente en boete berekent de app niet (SUP-11).
- **Oninbare vorderingen (OP8, SUP-14).** Eén route, bij **Debiteuren** (WP4b van de nalevingsaudit; bij de merge van
  21-10-2026 vervangt zij het memoriaalvoorstel op de suppletiepagina, dat geen registratie had en dus twee keer kon
  worden geboekt). Per open, vervallen verkoopfactuur de uiterste dag (vervaldatum + 1 jaar, art. 29 lid 2 Wet OB) of
  de dag waarop vaststond dat niet wordt betaald; de kern stelt de correctie per codeversie van de factuur voor
  (de oorspronkelijke versie, I3; evenredig met het openstaande deel, HALF_UP per regel), de gebruiker bevestigt de
  btw en boekt (I6). De afboeking wordt vastgelegd (`factuur_oninbaar`, migratie 087), telt in P02–P05 als correctie
  en niet als omzet zonder factuur, en valt buiten de opgaaf als de post als correctie op een eerder tijdvak is
  toegewezen. Een latere ontvangst maakt de btw weer verschuldigd in het tijdvak van ontvangst (art. 29 lid 5,
  `factuur_oninbaar_herleving`). Bij het kasstelsel geen teruggaaf. De suppletiepagina verwijst naar Debiteuren.
  Pro rata is niet gebouwd (taak 55).
- **Rechten.** Lezen en concept: *BTW — Aangifte opstellen* (lezen); toewijzen: idem (schrijven); vastleggen en
  handmatige invoer: *BTW — Aangifte indienen*; meetmethode: *Instellingen — BTW*; afrekening boeken: *Boekhouding —
  Boeken*. Elke aanvraag staat in het auditlog.
- **Beperkingen.** Alleen jaren met een rubriekentabel (nu 2020-2026; 2027 wacht op de officiële lijst). Een suppletie of een
  toewijzing aan een suppletie of brief over een tijdvak **buiten de wettelijke vijfjaarstermijn** (het lopende jaar en de
  vijf kalenderjaren ervoor; in 2026 vóór 2021) wordt geweigerd met de verwijzing naar Mijn Belastingdienst Zakelijk
  (Uitvoeringsbesluit OB 1968 art. 15 lid 1; besluit JAAR-2, 07-11-2026; besluit BTW-HIST-1, 05-11-2026, opent de
  gewone aangifte 2020-2023; besluit JAAR-1, 07-11-2026, voegt 2024-2025 toe). Het vastleggen van een **eerder
  ingediende aangifte** is een historische registratie en blijft mogelijk. Het meldingscentrum bestaat
  niet; de taak "suppletie indienen" staat in het suppletieoverzicht (F905). De afstemming in het btw-overzicht toont een
  aan een suppletie toegewezen post als verschil (F906).

Tests: `crates/boekhoud-core/tests/btw_suppletie.rs` (22, waaronder het voorbeeld uit de Toelichting Suppletie
omzetbelasting met 1a 15.000/3.150, 1d 675, 5a 3.825, eindtotaal 3.325, eerder 2.275 en verschil 1.050; de grens op
precies € 1.000,00 en € 1.000,01; geen saldering; geen dubbeltelling; een proptest), `crates/boekhoud-infra/src/tests_suppletie.rs`
(7, triggers en migratie), `crates/boekhoud-app/src/tests_suppletie.rs` (6) en `apps/web/src/paginas/suppletie.test.tsx` (13).
