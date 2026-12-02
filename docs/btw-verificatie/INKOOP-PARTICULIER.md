# Verificatie van de btw-code `INKOOP-PARTICULIER`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **21 november 2026**. De rij is in deze ronde gecorrigeerd en op `geverifieerd` gezet.

**Werkwijze.** Voor de rij zijn tarief, rubriek, basisregel, geldigheidsdatums en aftrekbaarheid
tegen de bron gelegd. Art. 15 lid 1 en lid 5 Wet OB 1968 en art. 1 Besluit uitsluiting aftrek
omzetbelasting 1968 zijn in de toestand 2026-01-01 nageslagen. De UI is aangepast zodat het
bedrag bij deze code als **inclusief btw** wordt gevraagd; daarvoor is een Stitch-ontwerp
gebruikt (zie §5).

---

## 1. De rij

```csv
INKOOP-PARTICULIER;Inkoop - btw niet aftrekbaar (privégebruik of uitgesloten kosten);vrijgesteld;inkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 15 lid 1 jo. Besluit uitsluiting aftrek omzetbelasting 1968 art. 1 en Wet OB 1968 art. 15 lid 5;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 21-11-2026 tegen Wet OB 1968 art. 15 lid 1 en lid 5 en Besluit uitsluiting aftrek omzetbelasting 1968 art. 1, en de Belastingdienst-pagina over niet-aftrekbare btw. De code is voor een inkoop met btw die niet aftrekbaar is, bijvoorbeeld privéaanschaf of horeca. Vul het bedrag inclusief btw in, de btw gaat niet naar rubriek 5b. Zie docs/btw-verificatie/INKOOP-PARTICULIER.md.
```

### Rij — 2026-01-01 t/m 9999-12-31

| Kolom | Waarde |
|---|---|
| code | `INKOOP-PARTICULIER` |
| naam | Inkoop - btw niet aftrekbaar (privégebruik of uitgesloten kosten) |
| tarief | vrijgesteld (appmarkering: geen btw-berekening) |
| categorie | inkoop |
| rubriek_btw_aangifte | - |
| voorbelasting_aftrekbaar | nee |
| btw_aangifte | n.v.t. |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 15 lid 1 jo. Besluit uitsluiting aftrek omzetbelasting 1968 art. 1 en Wet OB 1968 art. 15 lid 5 |
| geldig_van | 2026-01-01 |
| geldig_tot | 9999-12-31 |
| peilregel | verschuldigdheid |

---

## 2. Uitkomst per veld

Geraadpleegd op **21 november 2026**.

| Veld | In de tabel | Uitkomst | Bewijs |
|---|---|---|---|
| tarief | `vrijgesteld` | **bevestigd als appmarkering** | De app gebruikt `vrijgesteld` hier als “geen btw-berekening”, niet als juridische vrijstelling. De inkoop kan 21% of 9% btw bevatten; die btw is niet aftrekbaar. De UI vraagt daarom om het bedrag **inclusief btw**. |
| rubriek_btw_aangifte | `-` | **bevestigd** | De btw gaat niet naar 5b en er is geen verschuldigde btw; de inkoop hoort niet in een aangifterubriek. |
| basisregel | `art. 15 lid 1 jo. BUA art. 1 en art. 15 lid 5` | **bevestigd** | Art. 15 lid 1 koppelt de aftrek aan belaste handelingen; BUA art. 1 sluit privégebruik, personeelsvoorzieningen en relatiegeschenken uit; art. 15 lid 5 sluit horeca-eten en -drinken uit. |
| geldig_van | `2026-01-01` | **bevestigd** | De code is in 2026 ingevoerd; er is geen historische rij. |
| geldig_tot | `9999-12-31` | **bevestigd als sentinel** | Op 21-11-2026 is geen einddatum bekend. |
| voorbelasting_aftrekbaar | `nee` | **bevestigd** | De btw op de inkoop is niet aftrekbaar; de app zet haar niet in 5b. |
| btw_aangifte | `n.v.t.` | **bevestigd** | Geen btw-berekening en geen aangifterubriek. |
| grondslag | `factuur` | **bevestigd** | De factuurwaarde is het brutobedrag; dat is de kostenpost. |
| categorie | `inkoop` | **bevestigd** | De code staat aan de inkoopkant. |
| peilregel | `verschuldigdheid` | **bevestigd als classificatie** | Er is geen btw verschuldigd; de boekdatum volgt het document. |
| naam | `Inkoop - btw niet aftrekbaar (privégebruik of uitgesloten kosten)` | **bevestigd** | De naam volgt RA-12 en dekt de voorbeelden. |
| opmerking | zie rij | **bevestigd** | De verwijzing naar privé/horeca, het brutobedrag en het niet gebruiken van 5b is juist. De oude encodingfout en de onjuiste voorbeeldterm “personenvervoer” zijn verwijderd. |

---

## 3. Eindoordeel

| Rij | Eindoordeel |
|---|---|
| **2026** | **mag naar `geverifieerd`.** De vijf velden zijn bevestigd; de UI vraagt nu om het brutobedrag. |

**Voor de code als geheel:** de rij mag naar `geverifieerd`.

---

## 4. UI-wijziging

De bestaande invoer vroeg “Bedrag excl. btw”, terwijl bij deze code het bedrag inclusief btw moet
worden ingevuld. De webclient toont bij `INKOOP-PARTICULIER` nu:
- het label **Bedrag inclusief btw**;
- de vaste uitleg **De btw op deze inkoop is niet aftrekbaar. Vul het bedrag inclusief btw in; de app boekt het hele bedrag als kosten en zet niets in rubriek 5b.**;
- de samenvatting **Bedrag € 109,00, btw niet aftrekbaar: € 0,00**.

De keuzelijst toont voor deze code **btw niet aftrekbaar** in plaats van **geen btw**.

---

## 5. Ontwerp en bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 15 lid 1 (aftrek voor belaste handelingen) en art. 15 lid 5 (geen aftrek voor horeca-eten en -drinken). | 21-11-2026 |
| [Besluit uitsluiting aftrek omzetbelasting 1968, art. 1](https://wetten.overheid.nl/BWBR0002636/2026-01-01/0/Tekst) | Sluit aftrek uit voor privégebruik, personeelsvoorzieningen, relatiegeschenken en andere uitgesloten kosten. | 21-11-2026 |
| [Belastingdienst, welke btw mag u niet aftrekken](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aftrekken/welke_btw_is_aftrekbaar/welke_btw_mag_u_niet_aftrekken) | Privé, horeca, vrijgestelde prestaties en relatiegeschenken zijn niet aftrekbaar. | 21-11-2026 |
| Stitch-ontwerp | Project `17787483463936435990`, scherm `51949b51543a46cc8cdf4866b900e282`; prompt `design/prompts/inkoop-16-niet-aftrekbaar-licht.txt`; verdict ACCEPTED WITH NOTES in `design/REVIEW.md`; afbeelding `design/stitch/inkoop-16/niet-aftrekbaar-licht.png`. | 21-11-2026 |

---

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| P1-1 | Het oude label vroeg “Bedrag excl. btw” en de code stond als “geen btw” in de keuzelijst. | `apps/web/src/paginas/InkoopPagina.tsx`, `apps/web/src/i18n/nl-inkoop.ts` | De gebruiker vulde het verkeerde bedrag in of koos een aftrekbare code. | MEDIUM | **RESOLVED** |
| P1-2 | De oude naam, de encodingfout en het voorbeeld “personenvervoer” waren onjuist/te breed. | `data/btw/btw-codes-2026.csv` | Verkeerde verwachting bij de gebruiker. | LOW | **RESOLVED** |
| P1-3 | `tarief` gebruikt `vrijgesteld` als appmarkering voor “geen btw-berekening”, niet als juridische vrijstelling. | rij 2026 | De UI en het rapport maken dat nu expliciet; een apart tariefveld is niet nodig. | INFORMATIONAL | **REPORTED** |
