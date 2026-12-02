# Verificatie van de btw-codes `INKOOP-INVOER-*`

**Wat dit bestand is.** Het verslag van een broncontrole op de vier invoercodes uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **22 november 2026**. Alle vier de 2026-rijen gaan naar `geverifieerd`.

**Werkwijze.** Voor elke rij zijn tarief, rubriek, basisregel, geldigheidsdatums,
aftrekbaarheid en grondslag tegen de bron gelegd. De wet is in de toestand 2026-01-01 gelezen;
de Uitvoeringsbeschikking OB 1968 in de toestand 2026-01-01, inclusief artikel 10, de artikelen
17, 17a en 18 en bijlage A. De Toelichting btw-aangifte 2026 is op p. 14 en 15 gelezen. O8 is
voor deze codes gesloten: de aftrekvoorwaarde staat in art. 10 Uitvoeringsbeschikking OB 1968 en
de lijst van bijlage A is gelezen.

---

## 1. De rijen

```csv
INKOOP-INVOER-21;Invoer van goederen - btw betaald aan de Douane 21%;21%;inkoop;-;ja;import;douanewaarde;Wet OB 1968 art. 1 onderdeel d en art. 20 lid 1 - grondslag art. 19 - heffing art. 22 - aftrek art. 15 lid 1 onderdeel c onder 1 - Uitvoeringsbeschikking OB 1968 art. 10;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 22-11-2026 tegen Wet OB 1968 art. 1 onderdeel d, art. 19, art. 20 lid 1, art. 22 en art. 15 lid 1 onderdeel c onder 1, Uitvoeringsbeschikking OB 1968 art. 10, de Toelichting btw-aangifte 2026 p. 14 en 15 en het invoerdocument. Btw bij invoer betaald aan de Douane. Niet in rubriek 1 tot en met 4. Aftrek als voorbelasting in 5b. Het btw-bedrag komt van het invoerdocument (grondslag douanewaarde - art. 19) en niet uit tarief maal factuurbedrag. Voor de aftrek geldt art. 10 Uitvoeringsbeschikking OB 1968: het bedrag moet blijkens boeken en bescheiden in het tijdvak op de voet van art. 22 verschuldigd zijn geworden ter zake van de invoer van voor de ondernemer bestemde goederen. Zie docs/btw-verificatie/INKOOP-INVOER-GROEP.md.
INKOOP-INVOER-09;Invoer van goederen - btw betaald aan de Douane 9%;9%;inkoop;-;ja;import;douanewaarde;Wet OB 1968 art. 1 onderdeel d en art. 20 lid 2 onderdeel a jo. tabel I onderdeel a - grondslag art. 19 - heffing art. 22 - aftrek art. 15 lid 1 onderdeel c onder 1 - Uitvoeringsbeschikking OB 1968 art. 10;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 22-11-2026 tegen Wet OB 1968 art. 1 onderdeel d, art. 19, art. 20 lid 2 onderdeel a jo. tabel I onderdeel a, art. 22 en art. 15 lid 1 onderdeel c onder 1, Uitvoeringsbeschikking OB 1968 art. 10, de Toelichting btw-aangifte 2026 p. 14 en 15 en het invoerdocument. Voor goederen uit tabel I onderdeel a. Btw bij invoer betaald aan de Douane. Niet in rubriek 1 tot en met 4. Aftrek als voorbelasting in 5b. Het btw-bedrag komt van het invoerdocument (grondslag douanewaarde - art. 19) en niet uit tarief maal factuurbedrag. Voor de aftrek geldt art. 10 Uitvoeringsbeschikking OB 1968: het bedrag moet blijkens boeken en bescheiden in het tijdvak op de voet van art. 22 verschuldigd zijn geworden ter zake van de invoer van voor de ondernemer bestemde goederen. Zie docs/btw-verificatie/INKOOP-INVOER-GROEP.md.
INKOOP-INVOER-VERLEGD-21;Invoer van goederen - btw verlegd bij invoer 21%;21%;inkoop;4a;ja;verlegd;douanewaarde;Wet OB 1968 art. 23 lid 1 en art. 20 lid 1 - Uitvoeringsbeschikking OB 1968 art. 17, 17a en 18 - grondslag art. 19 - aftrek art. 15 lid 1 onderdeel c onder 1;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 22-11-2026 tegen Wet OB 1968 art. 23 lid 1 en lid 5, art. 20 lid 1, art. 19 en art. 15 lid 1 onderdeel c onder 1, Uitvoeringsbeschikking OB 1968 art. 17, 17a en 18 en de Toelichting btw-aangifte 2026 p. 14. Invoer van buiten de EU zonder btw bij de Douane door een vergunning artikel 23 (instelling S06 - Uitvoeringsbeschikking art. 18) of door verplichte verlegging voor goederen uit bijlage A (Uitvoeringsbeschikking art. 17 - geen vergunning nodig - de lijst met ruwe grondstoffen is gelezen) of voor de bevoorrading van een vervoermiddel (art. 17a). Waarde en verschuldigde btw in rubriek 4a en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 14). Grondslag is de douanewaarde (art. 19) en niet het factuurbedrag. Niet bij toepassing van de KOR (art. 23 lid 5). Zie docs/btw-verificatie/INKOOP-INVOER-GROEP.md.
INKOOP-INVOER-VERLEGD-09;Invoer van goederen - btw verlegd bij invoer 9%;9%;inkoop;4a;ja;verlegd;douanewaarde;Wet OB 1968 art. 23 lid 1 en art. 20 lid 2 onderdeel a jo. tabel I onderdeel a - Uitvoeringsbeschikking OB 1968 art. 17, 17a en 18 - grondslag art. 19 - aftrek art. 15 lid 1 onderdeel c onder 1;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 22-11-2026 tegen Wet OB 1968 art. 23 lid 1 en lid 5, art. 20 lid 2 onderdeel a jo. tabel I onderdeel a, art. 19 en art. 15 lid 1 onderdeel c onder 1, Uitvoeringsbeschikking OB 1968 art. 17, 17a en 18 en de Toelichting btw-aangifte 2026 p. 14. Voor goederen uit tabel I onderdeel a. Invoer van buiten de EU zonder btw bij de Douane door een vergunning artikel 23 (instelling S06 - Uitvoeringsbeschikking art. 18) of door verplichte verlegging voor goederen uit bijlage A (Uitvoeringsbeschikking art. 17 - de lijst met ruwe grondstoffen is gelezen) of voor de bevoorrading van een vervoermiddel (art. 17a). Waarde en verschuldigde btw in rubriek 4a en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 14). Grondslag is de douanewaarde (art. 19) en niet het factuurbedrag. Niet bij toepassing van de KOR (art. 23 lid 5). Zie docs/btw-verificatie/INKOOP-INVOER-GROEP.md.
```

---

## 2. Uitkomst per veld

### 2.1 `INKOOP-INVOER-21` en `INKOOP-INVOER-09`

| Veld | Uitkomst | Bewijs |
|---|---|---|
| tarief 21% / 9% | **bevestigd** | Art. 20 lid 1 (21%) en art. 20 lid 2 onderdeel a (9% voor tabel I onderdeel a). |
| categorie `inkoop` | **bevestigd** | Het gaat om invoer van voor de ondernemer bestemde goederen. |
| rubriek `-` | **bevestigd** | Invoer met btw aan de Douane staat niet in rubriek 1 tot en met 4; 4a is voor verlegging bij invoer. |
| voorbelasting `ja` | **bevestigd** | Art. 15 lid 1 onderdeel c onder 1; de btw is als voorbelasting aftrekbaar. |
| `btw_aangifte` `import` | **bevestigd als classificatie** | De btw is bij invoer aan de Douane betaald; de code is geen 4a-verlegging. |
| grondslag `douanewaarde` | **bevestigd** | Art. 19 lid 1: de belasting wordt berekend over de douanewaarde. Niet het factuurbedrag. |
| basisregel | **bevestigd en aangevuld** | De wet ARTIKELEN 1d, 19, 20, 22 en 15 lid 1 c 1°; de aftrekvoorwaarde is art. 10 Uitvoeringsbeschikking OB 1968. |
| geldig_van / geldig_tot | **bevestigd** | 2026-01-01 tot 9999-12-31; de code is voor 2026 geldig. |
| peilregel `verschuldigdheid` | **bevestigd als classificatie** | De btw wordt bij invoer verschuldigd. |

### 2.2 `INKOOP-INVOER-VERLEGD-21` en `INKOOP-INVOER-VERLEGD-09`

| Veld | Uitkomst | Bewijs |
|---|---|---|
| tarief 21% / 9% | **bevestigd** | Art. 20 lid 1 en art. 20 lid 2 onderdeel a jo. tabel I onderdeel a. |
| categorie `inkoop` | **bevestigd** | De ondernemer is de aangever; de btw wordt van hem geheven. |
| rubriek `4a` | **bevestigd** | Toelichting btw-aangifte 2026 p. 14: 4a bij invoer met een vergunning artikel 23; de bedragen hoeven niet naar tarief te worden gesplitst. |
| voorbelasting `ja` | **bevestigd** | Art. 15 lid 1 onderdeel c onder 1; dezelfde btw als in 4a is in 5b aftrekbaar. |
| `btw_aangifte` `verlegd` | **bevestigd** | Art. 23 lid 1; de btw wordt van de aangewezen ondernemer geheven. |
| grondslag `douanewaarde` | **bevestigd** | Art. 19 lid 1; niet het factuurbedrag. |
| basisregel | **bevestigd en aangevuld** | Art. 23 lid 1 en art. 20, grondslag art. 19, aftrek art. 15 lid 1 c 1°; aanwijzing in Uitvoeringsbeschikking art. 17, 17a en 18. |
| geldig_van / geldig_tot | **bevestigd** | 2026-01-01 tot 9999-12-31. |
| peilregel `verschuldigdheid` | **bevestigd als classificatie** | Art. 23 lid 2: verschuldigd op het tijdstip van invoer. |
| KOR-uitsluiting | **bevestigd** | Art. 23 lid 5: niet van toepassing voor ondernemers die de KOR toepassen. |

---

## 3. O8: aftrekvoorwaarden en bijlage A

**Aftrekvoorwaarden.** Art. 15 lid 1 onderdeel c onder 1° Wet OB 1968 zegt dat de btw bij invoer
aftrekbaar is “mits is voldaan aan bij ministeriële regeling te stellen voorwaarden”. Die
voorwaarde staat in **art. 10 Uitvoeringsbeschikking OB 1968**:

> “Door de ondernemer kan in aftrek worden gebracht de belasting die blijkens zijn boeken en
> bescheiden in het tijdvak van aangifte op de voet van artikel 22 van de wet verschuldigd is
> geworden ter zake van de invoer van voor hem bestemde goederen.”

Daarmee is de aftrekvoorwaarde voor `INKOOP-INVOER-21/09` gevonden. De code vermeldt nu art. 10 in
de basisregel.

**Bijlage A.** Art. 17 lid 1 Uitvoeringsbeschikking OB 1968 wijst alle ondernemers aan voor
goederen in bijlage A; art. 18 regelt de vergunning voor de overige goederen. De lijst in bijlage A
is in de toestand 2026-01-01 gelezen: zij bevat de aangewezen ruwe grondstoffen met de
posten/onderverdelingen van de gecombineerde nomenclatuur. De code noemt nu dat de lijst is
gelezen in plaats van `ONBEKEND`.

**Art. 17a.** De Uitvoeringsbeschikking kent daarnaast een verplichte aanwijzing voor de
bevoorrading van een vervoermiddel met niet in het vrije verkeer zijnde goederen (art. 17a). Die
route is in de basisregel en de opmerking opgenomen.

---

## 4. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **`INKOOP-INVOER-21`** | **mag naar `geverifieerd`.** Tarief, geen rubriek 1-4, 5b, douanewaarde en art. 10 zijn bevestigd. |
| **`INKOOP-INVOER-09`** | **mag naar `geverifieerd`.** Als 21%, met art. 20 lid 2 a en tabel I onderdeel a. |
| **`INKOOP-INVOER-VERLEGD-21`** | **mag naar `geverifieerd`.** 4a/5b, art. 23, douanewaarde, KOR-uitsluiting en de aanwijzingsroutes zijn bevestigd. |
| **`INKOOP-INVOER-VERLEGD-09`** | **mag naar `geverifieerd`.** Als 21%, met art. 20 lid 2 a en tabel I onderdeel a. |

**Voor de groep als geheel:** alle vier de 2026-rijen mogen naar `geverifieerd`.

---

## 5. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 1d (invoer belast), 19 (douanewaarde), 20 (21%/9%), 22 (heffing), 23 (verlegging bij invoer en KOR-uitsluiting) en 15 lid 1 c 1° (aftrek). | 22-11-2026 |
| [Uitvoeringsbeschikking OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002634/2026-01-01/0/Tekst) | Art. 10 (aftrekvoorwaarde), art. 17 (bijlage A), art. 17a (bevoorrading vervoermiddel), art. 18 (vergunning) en bijlage A (goederenlijst). | 22-11-2026 |
| [Toelichting btw-aangifte 2026](https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf) | P. 14: 4a bij verlegging bij invoer; p. 15: 5b als voorbelastingrubriek. | 22-11-2026 |
| `docs/onderzoek/DUBBELCHECK-BTW-SUPPLETIE.md` | Eerdere double-check van de invoercodes; O8 en bijlage A stonden daar nog open. | 22-11-2026 |
| `docs/onderzoek/MVP-44-BTW-RIJTEKSTEN.md` | Oorspronkelijke rijteksten en de open punten P4 en O8. | 22-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| I1-1 | De aftrekvoorwaarde bij invoer stond als `ONBEKEND (O8)` in de opmerking. | Wet OB art. 15 lid 1 c 1°; Uitvoeringsbeschikking art. 10 | Opgelost; art. 10 staat nu in de basisregel en de opmerking. | MEDIUM | **RESOLVED** |
| I1-2 | De lijst van bijlage A stond als niet onderzocht in de opmerking. | Uitvoeringsbeschikking bijlage A, toestand 1-1-2026 | Opgelost; de lijst is gelezen en de opmerking noemt dat. | MEDIUM | **RESOLVED** |
| I1-3 | De basisregel noemde alleen art. 17 en 18, terwijl art. 17a ook een verplichte aanwijzing kent. | Uitvoeringsbeschikking art. 17a | Aangevuld; de code dekt nu ook de bevoorrading van een vervoermiddel. | LOW | **RESOLVED** |
| I1-4 | Er is geen 2020-2025-rij voor de invoercodes. | CSV; `geldig_van` 2026-01-01 | Een invoer uit 2020-2025 kan niet met deze code worden geboekt; dat blijft een bekend historisch gat. | MEDIUM | **REPORTED** |
| I1-5 | De Toelichting 2026 noemt de btw bij invoer niet letterlijk in 5b. | Toelichting p. 15; BD-INVOER | 5b is de enige voorbelastingrubriek; de rubricering is afgeleid, niet letterlijk genoemd. | LOW | **REPORTED** |
