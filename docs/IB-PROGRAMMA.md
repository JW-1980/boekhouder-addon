# IB-programma - van rekenkern naar aangifte

**Status:** deels gebouwd - **Datum:** 22-10-2026 - **Eigenaar:** regisseur

Dit document is de uitvoeringskaart voor het IB-ontwerp (`docs/IB-AANGIFTE-FUNCTIONEEL-ONTWERP.md`).
Het is **geen** claim dat de aangifte klaar is. Per mijlpaal staat wat bestaat, wat niet bestaat en
wanneer hij klaar is.

---

## 1. Uitgangspunt

De vier gevraagde onderdelen zijn geen losse fixes maar een keten:

```text
ontwerpen (13 stappen)
   -> persistente aangifte (opslag, rechten, audit)
        -> rekenkern (box 1, box 2, box 3, eigen woning, kortingen, aftrek)
             -> wizard + controle + tegenbewijs
                  -> VIA + indienroutes + bewijs
```

Een stap slaat geen stap over: de wizard heeft een ontwerp en opslag nodig; de berekening heeft
geverifieerde parameters nodig; indienen heeft een ontvangstbewijs en menselijke bevestiging nodig (I7).

## 2. Mijlpalen

### M1 - Dertien wizardontwerpen (Stitch)

**Klaar wanneer:** alle stappen 0 t/m 12 een prompt, een scherm, een verdict en een registratie in
`design/REVIEW.md` hebben; totaal <= 160 van 200 generaties/edits.

**Stand:** **13 van 13 klaar** (`ib-wizard-0-start` t/m `ib-wizard-12-dien-in`, REVIEW §91-§103).
Vijf schermen zijn na review met een edit gecorrigeerd (rechtsvorm, peildatum, methode, tarieven, knop).
Budget **126 van 200**; M1 is afgerond.

### M2 - Persistente IB-aangifte

**Klaar wanneer:** migratie, opslag, app-laag, Tauri-commando en contracten bestaan; een concept per
(administratie, jaar) kan worden opgeslagen, herladen en hervat; elke schrijfactie heeft een recht en
een auditregel; een ingediende versie is onveranderlijk met een momentopname.

**Stand:** **klaar op unit- en integratieniveau.** Rechten (`IB - Aangifte opstellen`/`indienen`),
migratie 056, opslag, optimistische controle, momentopname, app-laag, Tauri-commando's en contracten
bestaan. Het wizardscherm laadt en bewaart de aangifte. Runtime in de desktop is niet opnieuw
geverifieerd.

### M3 - Rekenkern

| Deel | Stand |
|---|---|
| Box 3 (forfaitair, partner, vier voorbeelden) | **bestaat** (`ib_box3.rs`) + scherm/commando |
| Box 1 niet-AOW (schijven, AHK, arbeidskorting, IACK) | **bestaat** (`ib_box1.rs`) |
| Box 1 AOW (schijf, AHK 1.556/3,195%, ouderenkorting) | **bestaat** (`ib_box1.rs`) |
| Box 2 (24,5%/31%, EUR 68.843) | **bestaat** (`ib_box2.rs`) |
| Eigen woning (forfait 0,35%, rente, Hillen) | **bestaat** (`ib_eigen_woning.rs`) |
| 30-jaarstermijn, bijleenregeling en verlies | **bestaat** als toets in `ib_eigen_woning.rs` |
| Persoonsgebonden aftrek (giften, zorg, lijfrente, studie, alimentatie) | **bestaat** (`ib_aftrek.rs`) |
| Tegenbewijsregeling werkelijk rendement | **bestaat** in `ib_box3.rs` |

**Klaar wanneer:** elk deel een officiele bron, een test tegen een voorbeeld of wettelijke tabel en een
uitkomst met herkomst per veld heeft; geen bedrag zonder bron (G4).

**Stand:** de bovenstaande posten hebben een bron en tests. De waarden worden bij de build uit
`data/belasting/ib-parameters-2026.csv` (67 rijen) gelezen en als `Decimal`-constanten gegenereerd; een
ontbrekende of ongeldige rij stopt de build. Een integriteitstest bewaakt BOM, kolomaantal en het
ontbreken van letterlijke escapes.

### M4 - Wizard in de app

**Klaar wanneer:** de 13 stappen bestaan, elke wijziging automatisch als klad wordt bewaard, de wizard na
een herstart hervat, "ervaren modus" dezelfde berekening toont, en de 12 controles (C01-C12) blokkades en
waarschuwingen onderscheiden.

**Stand:** **deels gebouwd.** `IbWizardPagina.tsx` heeft de dertien stappen, autosave (900 ms,
optimistische controle), een live berekening via `bereken_ib`, de twaalf controles en de indienroutes.
Vijf Vitest-tests dekken laden, bewaren, navigeren, de winstkoppeling en de PDF-import. De dertien
stappen zijn met Playwright in het testharnas gerenderd en als schermafbeelding gecontroleerd; daarbij
is de stapindicator van "Stap 0 van 12" naar "Stap 1 van 13" hersteld. Stap 5 haalt de belastbare winst
uit de fiscale winstberekening en C02 blokkeert tot die is bevestigd. De partnerverdeling wordt
automatisch per post berekend volgens art. 2.17 en in de wizard getoond; elke partner dient daarna de
eigen aangifte in.

Sinds 09-11-2026 (`VOORTGANG.md` §4.148) ook: **hulpteksten per stap** (stap 0 t/m 12, één korte zin plus
een "meer…"-uitklap met `aria-expanded`/`aria-controls` en een aanraakdoel van 44 px; inhoud volgens
belastingdienst.nl voor 2026, het enige bedrag (€ 59.357 heffingsvrij vermogen) uit
`data/belasting/ib-parameters-2026.csv`), de **ervaren modus** (schakelaar, alle dertien stappen op één
pagina met dezelfde velden, dezelfde staat en dezelfde aanroep van `bereken_ib`; voorkeur op deze
computer in `localStorage` onder `boekhouder.ib.ervaren`, met try/catch) en de **testmatrix C01-C12**
(`matrix_*` in `ib_berekeningen.rs`: per controle een geval dat afgaat en een dat niet afgaat; C04 en C07
via een directe aanroep van `controles`, omdat `bereken_ib` ze per constructie niet laat afgaan). De 12
controles staan in de app-laag, niet in een aparte kernmodule. De visuele controle is tegen het
testharnas, niet tegen de draaiende Windows-desktop.

### M5 - VIA en indienen

**Klaar wanneer:** VIA-import (PDF/tekst) met herkomst per veld werkt; route A (Mijn Belastingdienst,
kopieerbaar invulblad), route B (Digipoort, alleen met PKIoverheid G4 en machtiging) en route C
(intermediair) gescheiden zijn; indienen altijd menselijke bevestiging vraagt en een ontvangstbewijs
bewaart; zonder bewijs nooit "verzonden" wordt getoond.

**Stand:** **deels gebouwd.** Route A en C leveren een downloadbaar invulblad (tekst) en een
kopieerbare samenvatting; de gebruiker bevestigt zelf en de app bewaart datum, ontvangstnummer en een
onveranderlijke momentopname. Route B is zichtbaar maar uitgeschakeld met de reden (geen certificaat,
machtiging en goedgekeurde Digipoort-koppeling); zie [`DIGIPOORT-ROUTE-B.md`](DIGIPOORT-ROUTE-B.md)
voor de exacte blokkades en de benodigde operatorbeslissing. **VIA-tekstimport en lokale PDF-uitlezing bestaan**
(geplakte tekst, tekstbestand of PDF met paginatekst en AcroForm-velden, met bronlabel per veld en een
bevestigingsstap). Een scan zonder tekst geeft een expliciete fout en verwijst naar OCR of tekstplak.
Er is geen elektronische indiening, dus "verzonden" wordt nooit getoond zonder menselijke bevestiging
en bewijs.

## 3. Volgorde en afhankelijkheden

1. M1 (ontwerpen) - klaar.
2. M2 (opslag/rechten) - klaar op unitniveau.
3. M3 (rekenkern) - klaar op unitniveau; parameter-CSV-loader open.
4. M4 (wizard) - gebouwd: 13 stappen, hulpteksten, ervaren modus en C01-C12-matrix; visueel alleen in
   het testharnas gecontroleerd, niet op de Windows-desktop.
5. M5 (VIA/indienen) - route A/C deels; VIA klaar; route B extern geblokkeerd.

## 4. Wat deze stand niet is

- VIA-tekstimport en lokale PDF-uitlezing bestaan; elektronische indiening niet.
- Route B is niet bruikbaar zonder PKIoverheid G4, machtiging en een besluit van de operator. De app
  toont die reden en doet geen alsof er is verzonden.
- De dertien stappen zijn visueel in het Playwright-testharnas gecontroleerd, niet in de draaiende
  Windows-desktop.
- De partnerverdeling is automatisch per post; de wizard toont uw deel en het deel van de partner. Elke
  partner dient daarna de eigen aangifte in; de app berekent geen tweede volledige aanslag.
- De bestaande lokale database met een afwijkende migratie-029-hash moet via back-up/herstel of export
  worden teruggezet; een nieuwe gegevensmap start schoon.

## 5. Eerstvolgende concrete taken

1. Hulpteksten per stap, de ervaren modus en de volledige C01-C12-testmatrix afmaken; daarna de
   wizard in de draaiende Windows-desktop tegen de Stitch-ontwerpen leggen.
2. Route B pas na een operatorbesluit, een PKIoverheid G4-certificaat, een OIN en een machtiging per
   klant. Zonder die vier kan de app alleen veilig geblokkeerd blijven; een nepverzending is geen
   oplossing.
