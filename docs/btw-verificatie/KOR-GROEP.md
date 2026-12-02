# Verificatie van `KOR-VRIJ` en `INKOOP-KOR`

**Wat dit bestand is.** Het verslag van een broncontrole op de zes KOR-rijen uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **25 november 2026**. Alle zes de rijen gaan naar `geverifieerd`.

**Werkwijze.** Voor elke rij zijn tarief, rubriek, basisregel, geldigheidsdatums, aftrekbaarheid
en grondslag tegen de bron gelegd. De Wet OB 1968 is in de toestanden 2020-01-01 tot en met
2026-01-01 gelezen; `docs/btw-verificatie/2020-2025/WET-KOR.md` bevat de vergelijking per jaar.
De 2026-rij van `KOR-VRIJ` is gecorrigeerd: de vrijstelling gaat in na de melding, vanaf het
eerstvolgende tijdvak dat minimaal vier weken later begint.

---

## 1. De rijen

```csv
KOR-VRIJ;KOR - vrijgestelde omzet;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 25a lid 1;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 25-11-2026 tegen Wet OB 1968 art. 25a lid 1, 4 en 5 (toestand 2026-01-01) en Belastingdienst.nl Kleineondernemersregeling. Vrijstelling voor een in Nederland gevestigde ondernemer met een jaaromzet in Nederland van ten hoogste 20.000 euro. De vrijstelling gaat in na een melding aan de inspecteur, vanaf het eerstvolgende belastingtijdvak dat minimaal vier weken na ontvangst van de melding aanvangt. Geen recht op aftrek en geen btw op de factuur. Niet in de btw-aangifte. Besluit RA-05. Zie docs/btw-verificatie/KOR-GROEP.md.
KOR-VRIJ;KOR - vrijgestelde omzet;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 25 lid 1;2020-01-01;2024-12-31;verschuldigdheid;geverifieerd;Geverifieerd 25-11-2026 tegen Wet OB 1968 art. 25 lid 1, 4 en 6 in de toestanden 2020-01-01 tot en met 2024-01-01. In 2020-2024 gold de KOR-vrijstelling bij een omzet van ten hoogste 20.000 euro. De melding staat in art. 25 lid 6 en moet uiterlijk vier weken voorafgaand aan het tijdvak binnen zijn. Geen recht op aftrek en geen btw op de factuur. Niet in de btw-aangifte. Zie docs/btw-verificatie/KOR-GROEP.md.
KOR-VRIJ;KOR - vrijgestelde omzet;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 25a lid 1;2025-01-01;2025-12-31;verschuldigdheid;geverifieerd;Geverifieerd 25-11-2026 tegen Wet OB 1968 art. 25a lid 1, 4 en 5 in de toestand 2025-01-01. In 2025 gold de vrijstelling bij een jaaromzet in Nederland van ten hoogste 20.000 euro. De melding staat in art. 25a lid 5 en de vrijstelling gaat in met het eerstvolgende tijdvak dat minimaal vier weken na ontvangst van de melding begint. Geen recht op aftrek en geen btw op de factuur. Niet in de btw-aangifte. Zie docs/btw-verificatie/KOR-GROEP.md.
INKOOP-KOR;Inkoop onder de KOR - btw niet aftrekbaar;vrijgesteld;inkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 25a lid 4;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 25-11-2026 tegen Wet OB 1968 art. 25a lid 4 (toestand 2026-01-01) en Belastingdienst.nl Kleineondernemersregeling. De code is voor een inkoop waarop de leverancier btw kan hebben berekend, maar de KOR-ondernemer heeft geen recht op aftrek. Vrijgesteld is hier de appmarkering voor geen btw-berekening, niet een juridische vrijstelling van de inkoop. Boek het brutobedrag als kosten. De btw gaat niet naar rubriek 5b en de inkoop komt niet in de btw-aangifte. Zie docs/btw-verificatie/KOR-GROEP.md.
INKOOP-KOR;Inkoop onder de KOR - btw niet aftrekbaar;vrijgesteld;inkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 25 lid 4;2020-01-01;2024-12-31;verschuldigdheid;geverifieerd;Geverifieerd 25-11-2026 tegen Wet OB 1968 art. 25 lid 4 in de toestanden 2020-01-01 tot en met 2024-01-01. De code is voor een inkoop waarop de leverancier btw kan hebben berekend, maar de KOR-ondernemer heeft geen recht op aftrek. Vrijgesteld is hier de appmarkering voor geen btw-berekening, niet een juridische vrijstelling van de inkoop. Boek het brutobedrag als kosten. De btw gaat niet naar rubriek 5b en de inkoop komt niet in de btw-aangifte. Zie docs/btw-verificatie/KOR-GROEP.md.
INKOOP-KOR;Inkoop onder de KOR - btw niet aftrekbaar;vrijgesteld;inkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 25a lid 4;2025-01-01;2025-12-31;verschuldigdheid;geverifieerd;Geverifieerd 25-11-2026 tegen Wet OB 1968 art. 25a lid 4 in de toestand 2025-01-01. De code is voor een inkoop waarop de leverancier btw kan hebben berekend, maar de KOR-ondernemer heeft geen recht op aftrek. Vrijgesteld is hier de appmarkering voor geen btw-berekening, niet een juridische vrijstelling van de inkoop. Boek het brutobedrag als kosten. De btw gaat niet naar rubriek 5b en de inkoop komt niet in de btw-aangifte. Zie docs/btw-verificatie/KOR-GROEP.md.
```

---

## 2. KOR-VRIJ

### 2.1 Uitkomst per veld

| Veld | Uitkomst | Bewijs |
|---|---|---|
| tarief `vrijgesteld` | **bevestigd** | Art. 25 lid 1 (2020-2024) en art. 25a lid 1 (2025-2026): de ondernemer kan kiezen voor vrijstelling van belasting. |
| rubriek `-` | **bevestigd** | De KOR-omzet wordt niet in rubriek 1 tot en met 4 aangegeven; de ondernemer doet in beginsel geen btw-aangifte. |
| voorbelasting `nee` | **bevestigd** | Art. 25 lid 4 (2020-2024) en art. 25a lid 4 (2025-2026): geen recht op aftrek. |
| `btw_aangifte` `n.v.t.` | **bevestigd** | Geen btw-bedrag en geen aangifterubriek. |
| grondslag `factuur` | **bevestigd** | De factuurwaarde is de omzet. |
| basisregel | **bevestigd** | 2020-2024: art. 25 lid 1; 2025-2026: art. 25a lid 1. |
| geldig_van / geldig_tot | **bevestigd** | 2020-01-01 t/m 2024-12-31, 2025-01-01 t/m 2025-12-31 en 2026-01-01 t/m 9999-12-31; 9999 is de sentinel. |
| peilregel `verschuldigdheid` | **niet onderzocht; als classificatie aangenomen** | Het verschuldigdheidsmoment is een algemene regel (art. 13) en valt buiten deze controle. |

**Ingangsmoment.** In 2020-2024 moest de melding uiterlijk vier weken voorafgaand aan het
belastingtijdvak binnen zijn (art. 25 lid 6). Vanaf 2025 geldt de vrijstelling na ontvangst van de
melding vanaf het eerstvolgende belastingtijdvak dat minimaal vier weken later aanvangt
(art. 25a lid 5). De 2026-opmerking zegt dat nu; de oude tekst “actief vanaf melding” was onjuist.
Voor ondernemers die op 31-12-2024 al onder de KOR vielen, geldt daarnaast overgangsrecht; dat is
niet in deze algemene rij verwerkt en volgt de administratie-instelling.

**Drempel.** De KOR geldt voor een in Nederland gevestigde ondernemer bij een jaaromzet in
Nederland van ten hoogste **€ 20.000**. Vanaf 2025 kent art. 25a lid 2 daarnaast een Unieroute voor
een ondernemer die in de Unie maar niet in Nederland is gevestigd, met een jaaromzet in de Unie van
ten hoogste € 100.000. De meldingvrije variant van art. 25b is een aparte route en valt buiten deze
code. In 2020-2024 gold daarnaast de driejaarsbinding van art. 25 lid 7.

### 2.2 Eindoordeel

Alle drie de `KOR-VRIJ`-rijen mogen naar `geverifieerd`.

---

## 3. INKOOP-KOR

### 3.1 Uitkomst per veld

| Veld | Uitkomst | Bewijs |
|---|---|---|
| tarief `vrijgesteld` | **bevestigd als appmarkering** | De inkoop zelf is niet vrijgesteld; de leverancier kan 21% of 9% btw hebben berekend. `vrijgesteld` betekent in deze tabel “geen btw-berekening”. Dezelfde conventie is bij `INKOOP-PARTICULIER` geverifieerd. |
| rubriek `-` | **bevestigd** | De niet-aftrekbare btw gaat niet naar 5b; de inkoopwaarde komt niet in de aangifte. |
| voorbelasting `nee` | **bevestigd** | Art. 25 lid 4 (2020-2024) en art. 25a lid 4 (2025-2026): geen recht op aftrek. |
| `btw_aangifte` `n.v.t.` | **bevestigd** | Geen btw-bedrag en geen aangifterubriek. |
| grondslag `factuur` | **bevestigd** | Het brutobedrag op de factuur is de kostenpost. |
| basisregel | **bevestigd** | 2020-2024: art. 25 lid 4; 2025-2026: art. 25a lid 4. |
| geldig_van / geldig_tot | **bevestigd** | 2020-01-01 t/m 2024-12-31, 2025-01-01 t/m 2025-12-31 en 2026-01-01 t/m 9999-12-31; 9999 is de sentinel. |
| peilregel `verschuldigdheid` | **niet onderzocht; als classificatie aangenomen** | Het verschuldigdheidsmoment is een algemene regel (art. 13) en valt buiten deze controle. |

**Boekwijze.** Boek het brutobedrag als kosten; de btw is kostprijs en gaat niet naar rubriek 5b.
De webclient vraagt bij `INKOOP-KOR` al om het bedrag inclusief btw, dezelfde invoer als bij
`INKOOP-PARTICULIER`. Daardoor is geen nieuwe UI-staat of Stitch-ontwerp nodig.

### 3.2 Eindoordeel

Alle drie de `INKOOP-KOR`-rijen mogen naar `geverifieerd`.

---

## 4. Bronnen

| Bron | Wat er staat | Geraadpleegd |
|---|---|---|
| [Wet OB 1968, toestand 1-1-2020](https://wetten.overheid.nl/BWBR0002629/2020-01-01/0/Tekst) | Art. 25 lid 1, 4 en 6: KOR 2020-2024, drempel 20.000 euro, geen aftrek, melding vier weken vooraf. | 25-11-2026 |
| [Wet OB 1968, toestand 1-1-2025](https://wetten.overheid.nl/BWBR0002629/2025-01-01/0/Tekst) | Art. 25a lid 1, 4 en 5: KOR vanaf 2025, drempel 20.000 euro, geen aftrek, ingang na melding. | 25-11-2026 |
| [Wet OB 1968, toestand 1-1-2026](https://wetten.overheid.nl/BWBR0002629/2026-01-01/0/Tekst) | Dezelfde artikelen in de toestand 2026-01-01. | 25-11-2026 |
| `docs/btw-verificatie/2020-2025/WET-KOR.md` | Per jaar: welk artikel geldt, de drempel, de melding en de aftrek. | 25-11-2026 |
| [Belastingdienst, Kleineondernemersregeling](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/kleineondernemersregeling/wat-betekent-meedoen-met-de-kleineondernemersregeling/) | Geen btw op de factuur, geen aftrek, geen btw-aangifte. | 25-11-2026 |
| `docs/btw-verificatie/INKOOP-PARTICULIER.md` | De conventie `vrijgesteld` als appmarkering voor een inkoop zonder btw-berekening. | 25-11-2026 |

---

## 5. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| K1-1 | De 2026-opmerking van `KOR-VRIJ` zei “actief vanaf melding”. | Wet OB art. 25a lid 5 | De vrijstelling kan te vroeg ingaan. Opgelost met de vier-wekentekst. | MEDIUM | **RESOLVED** |
| K1-2 | De al bestaande historische `INKOOP-KOR`-rijen zijn in deze ronde tegen de bron gecontroleerd; de periode 2020-2024 gebruikt art. 25 lid 4 en 2025 art. 25a lid 4. | Wet OB toestanden 2020-2024 en 2025; CSV | De bestaande splitsing is bevestigd; deze PR heeft de rijen niet opnieuw gesplitst. | MEDIUM | **RESOLVED** |
| K1-3 | De al bestaande historische `KOR-VRIJ`-rijen zijn nu geverifieerd. | CSV; `2020-2025/WET-KOR.md` | De rijen 2020-2024 en 2025 bestonden al en zijn nu tegen de bron gecontroleerd. | HIGH | **RESOLVED** |
| K1-4 | `INKOOP-KOR` gebruikt `vrijgesteld` voor een niet-aftrekbare inkoop. | Wet OB art. 25a lid 4; `INKOOP-PARTICULIER` | Dit is de appmarkering voor geen btw-berekening, niet een juridische vrijstelling. De UI vraagt al om het brutobedrag. | MEDIUM | **RESOLVED** |
| K1-5 | De 2020-2023-rubriek van `INKOOP-KOR` was ooit ONBEKEND (O23). | `2020-2025/RUBRIEKEN-2020.md` tot en met `RUBRIEKEN-2023.md` | O23 is gesloten; de inkoop gaat niet naar 5b. | LOW | **RESOLVED** |
| K1-6 | `geldig_tot = 9999-12-31` is een sentinel. | Geen wettelijke einddatum | Een toekomstige wijziging hoort een nieuwe rij te worden. | INFORMATIONAL | **REPORTED** |
