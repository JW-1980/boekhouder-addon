# Verificatie van `INKOOP-GEMOED`

**Wat dit bestand is.** Het verslag van de broncontrole op de code `INKOOP-GEMOED` uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **26 november 2026**; bijgewerkt op **27 november 2026** na het operatorbesluit.

**Eindoordeel:** **mag naar `geverifieerd`.** De handmatige split is fiscaal verdedigbaar: het
aftrekbare deel gaat met `INKOOP-21` of `INKOOP-09`, het niet-aftrekbare deel gaat met deze code als
brutobedrag naar kosten. Op 27-11-2026 is in `docs/BESLUITEN-FISCAAL.md` (RA-12 en BTWC-05)
vastgelegd dat dit de definitieve route is, dat de verplichte omschrijving de onderbouwing draagt en
dat het werkelijke gebruik in het laatste tijdvak wordt herrekend. De afzonderlijke rekenhulp onder
**Inkoop → Gemengde kosten** neemt de berekening over; de app boekt bewust niet automatisch.

---

## 1. De rij

```csv
INKOOP-GEMOED;Gemengde kosten - niet-aftrekbaar deel;vrijgesteld;inkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 15 lid 1 en lid 6 jo. Uitvoeringsbeschikking OB 1968 art. 11-13a;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 27-11-2026 tegen Wet OB 1968 art. 15 lid 1 en lid 6 en Uitvoeringsbeschikking OB 1968 art. 11-13a (toestand 2026-01-01). Deze code is voor het niet-aftrekbare deel van gemengde kosten. Het operatorbesluit van 27-11-2026 (docs/BESLUITEN-FISCAAL.md RA-12 en BTWC-05) legt de splitsing op regelniveau vast. Splits de factuur: het aftrekbare deel boekt u met INKOOP-21 of INKOOP-09, het niet-aftrekbare deel met deze code als brutobedrag. De rekenhulp onder Inkoop - Gemengde kosten berekent de pro-rata. De app boekt niet automatisch. Onderbouw de splitsing in de omschrijving, bewaar de berekening en herreken in het laatste tijdvak van het boekjaar (art. 12 lid 3 Uitvoeringsbeschikking OB 1968). Vrijgesteld is hier de appmarkering voor geen btw-berekening, niet een juridische vrijstelling van de inkoop. De btw gaat niet naar rubriek 5b. Zie docs/btw-verificatie/INKOOP-GEMOED.md.
```

---

## 2. Uitkomst per veld

| Veld | Uitkomst | Bewijs |
|---|---|---|
| tarief `vrijgesteld` | **bevestigd als appmarkering** | De code is voor het niet-aftrekbare deel. De app berekent daar geen btw over; de gebruiker vult het brutobedrag in. Dezelfde conventie is bij `INKOOP-PARTICULIER` en `INKOOP-KOR` geverifieerd. |
| categorie `inkoop` | **bevestigd** | De code staat aan de inkoopkant. |
| rubriek `-` | **bevestigd** | Niet-aftrekbare btw gaat niet naar 5b; de inkoopwaarde komt niet in de aangifte. |
| voorbelasting `nee` | **bevestigd voor deze deelpost** | Voor het niet-aftrekbare deel is er geen aftrek. Het aftrekbare deel hoort onder een aparte regel met `INKOOP-21` of `INKOOP-09`. |
| `btw_aangifte` `n.v.t.` | **bevestigd** | Geen btw-bedrag en geen aangifterubriek. |
| grondslag `factuur` | **bevestigd** | Het brutobedrag op de factuur is de kostenpost. |
| basisregel | **bevestigd** | Art. 15 lid 1 (gebruik voor belaste handelingen) en lid 6 (nadere regels bij gemengd gebruik) en Uitvoeringsbeschikking OB 1968 art. 11-13a. |
| geldig_van / geldig_tot | **bevestigd** | 2026-01-01 tot 9999-12-31; 9999 is de sentinel van de tabel. |
| peilregel `verschuldigdheid` | **niet onderzocht; als classificatie aangenomen** | Het verschuldigdheidsmoment is een algemene regel en valt buiten deze controle. |

---

## 3. Wat de app doet en wat niet

**Wel gebouwd:** `INKOOP-GEMOED` staat in de inkooplijst en is toegevoegd aan de groep
niet-aftrekbare codes. De webclient vraagt daardoor om **Bedrag inclusief btw** en toont bij deze
code een aparte uitleg dat alleen het niet-aftrekbare deel hier hoort. De kern boekt het bedrag als
kosten en zet niets in 5b.

**Ook gebouwd:** een afzonderlijke rekenhulp onder **Inkoop → Gemengde kosten**. Die berekent met
V(a), V(b) of een werkelijk gebruik het aftrekbare deel, het niet-aftrekbare deel en een
boekingsvoorstel. De gebruiker neemt dat voorstel over in de inkoopfactuur:

1. het aftrekbare deel met `INKOOP-21` of `INKOOP-09`;
2. het niet-aftrekbare deel met `INKOOP-GEMOED`, als brutobedrag.

De app boekt niet automatisch: dat is een bewuste grens, omdat de onderbouwing en het werkelijke
gebruik door de gebruiker moeten worden vastgelegd. De verplichte omschrijving van de regel, de
bewaarde berekening en de herrekening in het laatste tijdvak zijn samen de controle. De module
`pro_rata` bevat de rekenkern en is met tests afgedekt; de web-rekenhulp gebruikt dezelfde formule
en rondt op hele centen af.

---

## 4. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Art. 15 lid 1: aftrek voor zover gebruikt voor belaste handelingen. Lid 6: nadere regels bij ministeriële regeling voor gemengd gebruik. | 26-11-2026 |
| [Uitvoeringsbeschikking OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002634/2026-01-01/0/Tekst) | Art. 11-13a: pro-rata en herziening bij gemengd gebruik. | 26-11-2026 |
| `docs/onderzoek/MVP-55-PRO-RATA.md` | De rekenkern en de grenzen van de pro-rata. | 26-11-2026 |
| `docs/btw-verificatie/INKOOP-PARTICULIER.md` | De conventie `vrijgesteld` als appmarkering voor geen btw-berekening. | 26-11-2026 |

---

## 5. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| G1-1 | De code werd als volledig niet-aftrekbaar behandeld; een automatische pro-rata bestaat niet. | `crates/boekhoud-core/src/pro_rata.rs`; `crates/boekhoud-core/src/inkoop.rs`; `apps/web/src/paginas/GemengdeKostenPagina.tsx` | De gebruiker splitst de factuur; de rekenhulp berekent het voorstel en de opmerking verwijst ernaar. | MEDIUM | **RESOLVED** |
| G1-2 | De oude opmerking noemde alleen "auto 2.3." en "pro rata via administratie". | oude CSV-regel | Verwarrend; vervangen door de handmatige splitsingsroute. | LOW | **RESOLVED** |
| G1-3 | Geen historische 2020-2025-rij. | CSV; `geldig_van` 2026-01-01 | Een gemengde kostenpost uit 2020-2025 kan niet met deze code worden geboekt. | MEDIUM | **REPORTED** |
| G1-4 | `geldig_tot = 9999-12-31` is een sentinel. | geen wettelijke einddatum | Een toekomstige wijziging hoort een nieuwe rij te worden. | INFORMATIONAL | **REPORTED** |
| G1-5 | RA-12 vraagt `21%` en `gedeeltelijk`; BTWC-05 was nog niet besloten. | `docs/BESLUITEN-FISCAAL.md` RA-12 en BTWC-05 | Op 27-11-2026 is de splitsing op regelniveau als definitieve route vastgelegd; een `gedeeltelijk`-contract is niet nodig. | HIGH | **RESOLVED** |
| G1-6 | De automatische pro-rata heeft geen aanroeper. | `pro_rata.rs`; `apps/web/src/paginas/gemengdeKosten.ts` | De rekenhulp neemt de berekening over; de boeking blijft bewust een handmatige, onderbouwde stap. | MEDIUM | **RESOLVED** |
