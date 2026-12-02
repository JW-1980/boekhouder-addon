# Verificatie van de btw-herzieningscodes

**Wat dit bestand is.** Het verslag van een broncontrole op de drie herzieningscodes uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **21 november 2026**.

**Werkwijze.** Voor de drie rijen zijn tarief, rubriek, basisregel, geldigheidsdatums en
aftrekbaarheid tegen de bron gelegd. Art. 15 lid 4 Wet OB 1968, Uitvoeringsbeschikking OB 1968
art. 13 en 13a en de Belastingdienst-pagina *Herziening btw-aftrek bij investeringsgoederen* zijn
nagelezen. De pagina noemt voor een te lage aftrek uitdrukkelijk **rubriek 5b**. Voor een te hoge
aftrek noemt de pagina rubriek 1; de splitsing naar 1a/1b is een afleiding uit het tarief van de
oorspronkelijke aftrek en houdt zekerheid MIDDEL.

---

## 1. De rijen

```csv
HERZIENING-VOORBELASTING;Btw-herziening - extra voorbelasting;n.v.t.;herziening;5b;ja;aftrek;factuur;Uitvoeringsbeschikking OB 1968 art. 13a (en art. 13) - Wet OB 1968 art. 15 lid 4 - Belastingdienst Herziening btw-aftrek bij investeringsgoederen;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 21-11-2026 tegen Wet OB 1968 art. 15 lid 4, Uitvoeringsbeschikking OB 1968 art. 13 en 13a en de Belastingdienst-pagina Herziening btw-aftrek bij investeringsgoederen. Te weinig afgetrokken btw gaat als extra voorbelasting naar rubriek 5b in de laatste aangifte van het boekjaar. Zie docs/btw-verificatie/HERZIENING-GROEP.md.
HERZIENING-AFDRACHT-21;Btw-herziening - extra af te dragen btw (oorspronkelijke aftrek 21%);n.v.t.;herziening;1a;nee;betaald;factuur;Uitvoeringsbeschikking OB 1968 art. 13 en 13a - Wet OB 1968 art. 15 lid 4 en lid 6 - Belastingdienst Herziening btw-aftrek bij investeringsgoederen;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 27-11-2026 op grond van het operatorbesluit van 27-11-2026 (docs/BESLUITEN-FISCAAL.md RA-37) tegen Wet OB 1968 art. 15 lid 4 en lid 6, Uitvoeringsbeschikking OB 1968 art. 13 en 13a en de Belastingdienst-pagina Herziening btw-aftrek bij investeringsgoederen. De Belastingdienst noemt rubriek 1 en gebruikt in het voorbeeld 1a. De subrubriek 1a volgt het tarief van de oorspronkelijke 21%-aftrek. Dat is een presentatiebeslissing. De bron noemt geen letterlijke subrubriekregel. Alleen het btw-bedrag zonder grondslag. Het bedrag telt in de btw-kolom van 1a en in 5a. Zie docs/btw-verificatie/HERZIENING-GROEP.md.
HERZIENING-AFDRACHT-09;Btw-herziening - extra af te dragen btw (oorspronkelijke aftrek 9%);n.v.t.;herziening;1b;nee;betaald;factuur;Uitvoeringsbeschikking OB 1968 art. 13 en 13a - Wet OB 1968 art. 15 lid 4 en lid 6 - Belastingdienst Herziening btw-aftrek bij investeringsgoederen;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 27-11-2026 op grond van het operatorbesluit van 27-11-2026 (docs/BESLUITEN-FISCAAL.md RA-37) tegen Wet OB 1968 art. 15 lid 4 en lid 6, Uitvoeringsbeschikking OB 1968 art. 13 en 13a en de Belastingdienst-pagina Herziening btw-aftrek bij investeringsgoederen. De Belastingdienst noemt rubriek 1. De subrubriek 1b volgt het tarief van de oorspronkelijke 9%-aftrek. Dat is een presentatiebeslissing. De bron noemt geen letterlijke subrubriekregel. Alleen het btw-bedrag zonder grondslag. Het bedrag telt in de btw-kolom van 1b en in 5a. Zie docs/btw-verificatie/HERZIENING-GROEP.md.
```

---

## 2. Uitkomst per code

### `HERZIENING-VOORBELASTING` — 5b

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `n.v.t.` | **bevestigd** | De herziening is een btw-bedrag, geen prestatie met een eigen tarief. |
| rubriek_btw_aangifte | `5b` | **bevestigd** | Belastingdienst-pagina *Herziening btw-aftrek bij investeringsgoederen*: “Hebt u te weinig btw afgetrokken? Dan geeft u dit extra bedrag aan als voorbelasting, in rubriek 5b.” |
| basisregel | `art. 13a (en art. 13) - art. 15 lid 4 - BD-pagina` | **bevestigd** | Uitvoeringsbeschikking OB 1968 art. 13 lid 2 en 3: negen jaar voor onroerende zaken, vier jaar voor roerende zaken en investeringsdiensten. Art. 15 lid 4 Wet OB 1968 is de herzieningsgrondslag. Art. 13a regelt de herziening bij levering binnen de termijn. |
| geldig_van / geldig_tot | `2026-01-01` / `9999-12-31` | **bevestigd** | De code is in 2026 ingevoerd; geen historische rij. |
| voorbelasting_aftrekbaar | `ja` | **bevestigd** | Het extra bedrag is voorbelasting in 5b. |
| btw_aangifte | `aftrek` | **bevestigd** | De code is een aftrekpost, geen verschuldigde btw. |
| grondslag | `factuur` | **bevestigd als documentverwijzing** | De code bevat alleen het btw-bedrag; de onderliggende factuur of het investeringsgoed is de bron. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | De herziening hoort in de laatste aangifte van het boekjaar (art. 13 lid 2 en 3). De code drukt dat tijdvak niet in een apart veld uit. |
| naam | `Btw-herziening - extra voorbelasting` | **bevestigd** | De naam beschrijft de richting. |
| opmerking | zie rij | **bevestigd** | De opmerking noemt 5b en de herziening. |

**Eindoordeel:** de rij mag naar `geverifieerd`.

### `HERZIENING-AFDRACHT-21` en `-09` — 1a/1b

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `n.v.t.` | **bevestigd** | Als bij 5b. |
| rubriek_btw_aangifte | `1a` / `1b` | **bevestigd op grond van het operatorbesluit van 27-11-2026** | De Belastingdienst noemt “rubriek 1” en gebruikt in het voorbeeld 1a. De subrubriek volgt het tarief van de oorspronkelijke aftrek; 1a is de terugval bij onbekend of gemengd tarief. Dit is een presentatiebeslissing, geen letterlijke bronregel. |
| basisregel | zie rij | **bevestigd** | Dezelfde herzieningsartikelen. |
| geldig_van / geldig_tot | 2026 / 9999 | **bevestigd** | Als bij 5b. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd** | Het is een afdracht, geen aftrek. |
| btw_aangifte | `betaald` | **bevestigd** | De code is een verschuldigd bedrag. |
| grondslag | `factuur` | **bevestigd als documentverwijzing** | Als bij 5b. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | Als bij 5b. |
| naam | zie rij | **bevestigd** | De naam noemt het oorspronkelijke tarief. |
| opmerking | zie rij | **bevestigd, maar de subrubriek blijft MIDDEL** | De opmerking zegt zelf dat de subrubriek een afleiding is. |

**Eindoordeel:** beide rijen **mogen naar `geverifieerd`**. De hoofdvraag (herziening in rubriek 1)
is met een officiële bron bevestigd. De subrubriek 1a/1b is geen letterlijke bronregel, maar is op
27-11-2026 als presentatiebeslissing vastgelegd in `docs/BESLUITEN-FISCAAL.md` RA-37. 1a is de
terugval bij onbekend of gemengd tarief; 1b geldt bij een aangetoonde oorspronkelijke 9%-aftrek.

---

## 3. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 15 lid 4 (herziening van de aftrek). | 21-11-2026 |
| [Uitvoeringsbeschikking OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002634/2026-01-01/0/Tekst) | Art. 13 lid 1 tot en met 4 (negen jaar onroerend, vier jaar roerend/investeringsdiensten; laatste aangifte van het boekjaar) en art. 13a (levering binnen de termijn). | 21-11-2026 |
| [Belastingdienst, Herziening btw-aftrek bij investeringsgoederen](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aftrekken/belaste_en_vrijgestelde_omzet/inschatting_van_het_gebruik2/herziening_aftrek_bij_investeringsgoederen2/herziening_aftrek_bij_investeringsgoederen) | Te weinig afgetrokken: extra voorbelasting in rubriek 5b. Te veel afgetrokken: rubriek 1; voorbeeld 1a. | 21-11-2026 |
| `docs/BESLUITEN-FISCAAL.md` C11 en RA-37 | 5b bij extra aftrek; 1a/1b bij afdracht; 1b is een afleiding en zekerheid MIDDEL. | 21-11-2026 |

---

## 4. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| H1-1 | De 5b-rij heeft een letterlijke bron en is niet meer open. | BD-pagina; art. 13 | Opgelost. | HIGH | **RESOLVED** |
| H1-2 | De subrubriek 1a/1b bij afdracht is een afleiding; de pagina noemt alleen rubriek 1 en gebruikt 1a als voorbeeld. | BD-pagina; C11; operatorbesluit 27-11-2026 | Opgelost als presentatiebeslissing: 1a/1b naar het tarief van de oorspronkelijke aftrek, 1a als terugval. | MEDIUM | **RESOLVED** |
| H1-3 | De code drukt “laatste aangifte van het boekjaar” niet in een apart veld uit. | art. 13 lid 2 en 3; `peilregel` | De gebruiker moet het tijdvak zelf kiezen; de code is een handmatige herzieningspost. | LOW | **REPORTED** |
