# Verificatie van de btw-code `VRIJ-SPORT`

**Wat dit bestand is.** Het verslag van een broncontrole op één code uit
`data/btw/btw-codes-2026.csv`, volgens de werkwijze in `docs/BTW-CODES-VERIFICATIE.md`.
Geschreven op **1 november 2026**; op **23 november 2026** is de code afgerond.

**Eindoordeel:** **mag naar `geverifieerd`.** De vijf verplichte velden zijn bevestigd en de
`opmerking` is op 23-11-2026 vervangen door de volledige reikwijdte.

---

## 1. De rij

```csv
VRIJ-SPORT;Sportorganisaties;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 11 lid 1 onderdeel e jo. lid 2, 3 en 4;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;Geverifieerd 23-11-2026 tegen Wet OB 1968 art. 11 lid 1 onderdeel e en lid 2, 3 en 4 (toestand 2026-01-01) en Belastingdienst.nl Vrijstelling voor sportorganisaties en sportclubs. Vrijgesteld zijn diensten die nauw samenhangen met de beoefening van sport of lichamelijke opvoeding door instellingen aan personen die aan sport doen, waaronder sportlessen en trainingen geven, het geven van gelegenheid tot sporten en het ter beschikking stellen van een sportaccommodatie, ook aan niet-leden, mits de instelling geen winst beoogt (lid 3 en 4). Onder winst vallen ook exploitatieoverschotten, tenzij die worden aangewend voor de instandhouding of verbetering van de diensten. Niet vrijgesteld zijn nauw samenhangende prestaties die niet onontbeerlijk zijn of in hoofdzaak extra opbrengsten opleveren in rechtstreekse mededinging met commerciële ondernemingen (lid 2). Altijd uitgezonderd zijn het verlenen van toegang tot wedstrijden, demonstraties en dergelijke (onderdeel e onder 1) en lig- en bergplaatsen voor vaartuigen die niet geschikt zijn voor sportbeoefening (onderdeel e onder 2). Beoogt de instelling wel winst, dan vervalt de vrijstelling voor de diensten die op onderdeel e steunen. Voor gelegenheid tot sportbeoefening en toegang tot wedstrijden die onder LAAG-SPORT-09 vallen geldt dat verlaagde tarief. Losse sportlessen, instructies of begeleiding zonder terbeschikkingstelling van een sportaccommodatie zijn 21% (HOOG-21). Niet in de btw-aangifte. Besluit RA-14. Zie docs/btw-verificatie/VRIJ-SPORT.md.
```

---

## 2. Bronnen

| ID | Bron | Wat is gelezen |
|---|---|---|
| W-OB-26 | Wet OB 1968, toestand **2026-01-01**: art. 11 lid 1 onderdeel e (met 1° en 2°), lid 2, lid 3 en lid 4 | [wetten.overheid.nl/BWBR0002629/2026-01-01](https://wetten.overheid.nl/BWBR0002629/2026-01-01) |
| W-OB-20/25 | Idem, toestanden 2020-01-01 en 2025-01-01 | idem |
| BD-SPORT | Belastingdienst, *Vrijstelling voor sportorganisaties en sportclubs* | [belastingdienst.nl …/vrijstellingen/sportorganisaties/vrijstelling_voor_sportorganisaties_en_sportclubs](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/sportorganisaties/vrijstelling_voor_sportorganisaties_en_sportclubs) |
| BD-SPORT-9 | Belastingdienst, *Btw-tarief gelegenheid geven om te sporten* | [belastingdienst.nl …/diensten_9_btw/…/gelegenheid_geven_om_te_sporten](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/diensten_9_btw/sportbeoefening_waaronder_zwembaden_en_sauna/gelegenheid_geven_om_te_sporten/gelegenheid_geven_om_te_sporten) |
| BD-VRIJ-ALG | Belastingdienst, *Wat moet u doen als u vrijgestelde goederen of diensten levert?* | [belastingdienst.nl …/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/wat_moet_u_doen_als_u_vrijgestelde_goederen_of_diensten_levert) |

---

## 3. Per veld

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **bevestigd** | W-OB-26 art. 11 lid 1 onderdeel e. BD-SPORT: *"Diensten van sportorganisaties en sportclubs zijn vaak vrijgesteld van btw."* |
| rubriek_btw_aangifte | `-` | **bevestigd** | BD-VRIJ-ALG: *"Over vrijgestelde omzet hoeft u geen btw-aangifte te doen."* |
| voorbelasting_aftrekbaar | nee | **bevestigd** | BD-VRIJ-ALG: *"U mag de btw die u hiervoor hebt betaald over kosten en inkoop niet aftrekken in uw btw-aangifte."* Bij gemengde omzet geldt een pro-rata-aftrek. |
| basisregel | art. 11 lid 1 onderdeel e jo. lid 2, 3 en 4 | **bevestigd** | Zie §4. Lid 2 sluit niet-onontbeerlijke of concurrentieverstorende nauw samenhangende prestaties uit; lid 3 bevat de winstvoorwaarde; lid 4 vult die voor sport in. |
| geldig_van | 2026-01-01 | **bevestigd** | Nieuwe rij in de codetabel 2026. Onderdeel e en de leden 2, 3 en 4 zijn in de toestanden 2020-01-01, 2025-01-01 en 2026-01-01 woordelijk gelijk. |
| geldig_tot | 9999-12-31 | **bevestigd als sentinel** | Geen wettelijke einddatum; 9999 is de sentinel van de tabel. |
| `btw_aangifte` / `grondslag` / `peilregel` | `n.v.t.` / `factuur` / `verschuldigdheid` | **bevestigd** | Een vrijgestelde prestatie heeft geen btw-bedrag en geen aangifterubriek; de factuur is de vergoeding en het gewone tijdvak geldt. |
| categorie | `verkoop` | **bevestigd** | De code dekt de eigen dienst van de sportorganisatie. |

---

## 4. De basisregel, letterlijk

> **Onderdeel e:** *"diensten die nauw samenhangen met de beoefening van sport of met lichamelijke opvoeding
> en die door instellingen worden verricht voor personen die aan sport of lichamelijke opvoeding doen, met
> uitzondering van: 1° het verlenen van toegang tot wedstrijden, demonstraties en dergelijke; 2° het ter
> beschikking stellen van lig- en bergplaatsen voor vaartuigen die op grond van objectieve kenmerken niet
> geschikt zijn voor sportbeoefening;"*

> **Lid 2:** *"De nauw samenhangende leveringen en diensten, bedoeld in het eerste lid, aanhef en
> onderdelen c, e, o en t, zijn van de vrijstelling uitgesloten wanneer zij: a. niet onontbeerlijk zijn
> voor het verrichten van de vrijgestelde handelingen; of b. in hoofdzaak ertoe strekken aan de instelling
> extra opbrengsten te verschaffen door de uitvoering van handelingen welke worden verricht in
> rechtstreekse mededinging met aan de heffing van belasting onderworpen handelingen van commerciële
> ondernemingen."*

> **Lid 3:** *"De vrijstellingen, bedoeld in het eerste lid, aanhef en onderdelen c, e en t, zijn slechts
> van toepassing, indien de ondernemer geen winst beoogt. Onder het beogen van winst wordt mede verstaan
> het behalen van exploitatieoverschotten, tenzij deze worden aangewend voor de instandhouding of
> verbetering van de diensten die worden verricht."*

> **Lid 4:** *"Voor toepassing van het eerste lid, onderdeel e, is geen sprake van een instelling die winst
> beoogt, indien: a. de instelling direct of indirect bijdragen ontvangt die geen vergoeding vormen of een
> vergoeding vormen hoger dan de normale waarde voor een prestatie en de instelling zonder die bijdragen
> geen overschot zou behalen; of b. aan de instelling direct of indirect een sportaccommodatie of een
> gedeelte daarvan ter beschikking wordt gesteld door een publiekrechtelijk lichaam dat ter zake van die
> terbeschikkingstelling niet ten minste de aan die accommodatie of het gedeelte daarvan toerekenbare
> integrale kosten aan zijn afnemer in rekening brengt."*

BD-SPORT vult dit in: *"Vrijgestelde diensten zijn diensten van instellingen aan personen die aan actieve
sportbeoefening doen. … Bijvoorbeeld sportlessen of trainingen geven en het geven van gelegenheid tot
sporten."* En: *"Ook zijn sportdiensten aan niet-leden en het ter beschikking stellen van een
sportaccommodatie vrijgesteld."*

---

## 5. Reikwijdte en afbakening

- **Wel vrijgesteld:** diensten die nauw samenhangen met sport, waaronder sportlessen en trainingen, het
  geven van gelegenheid tot sporten en het ter beschikking stellen van een sportaccommodatie, ook aan
  niet-leden, mits de instelling geen winst beoogt en de prestaties niet onder lid 2 vallen.
- **Niet vrijgesteld:** toegang tot wedstrijden, demonstraties en dergelijke (onderdeel e onder 1) en
  lig- en bergplaatsen voor vaartuigen die niet geschikt zijn voor sportbeoefening (onderdeel e onder 2).
- **Winst:** beoogt de instelling winst, dan vervalt de vrijstelling voor de diensten die op onderdeel e
  steunen. Onder winst vallen ook exploitatieoverschotten, tenzij die worden aangewend voor de
  instandhouding of verbetering van de diensten.
- **LAAG-SPORT-09:** die code dekt alleen de posten 3 en 14f. Voor gelegenheid tot sportbeoefening en
  toegang tot wedstrijden die daaronder vallen is 9% beschikbaar; de code is op 22-11-2026 geverifieerd.
  **Losse sportlessen, instructies of begeleiding zonder terbeschikkingstelling van een sportaccommodatie
  zijn 21% (`HOOG-21`).**
- **Geen btw-aangifte:** de vrijgestelde omzet gaat niet naar rubriek 1 tot en met 4.

---

## 6. Eindoordeel

| Vraag | Antwoord |
|---|---|
| Tarief bevestigd? | ja |
| Rubriek bevestigd? | ja |
| Basisregel bevestigd? | ja |
| Geldigheidsdatums bevestigd? | ja |
| Aftrekbaarheid bevestigd? | ja |
| **Mag naar `geverifieerd`?** | **ja** — S-1 en S-2 zijn op 23-11-2026 hersteld. |

---

## 7. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status |
|---|---|---|---|---|---|
| S-1 | De oude `opmerking` beperkte de code tot "gelegenheid geven tot sportbeoefening". | W-OB art. 11 lid 1 e; BD-SPORT | Sportlessen en verhuur van een sportaccommodatie zouden ten onrechte belast worden. Opgelost met de nieuwe opmerking. | HIGH | **RESOLVED** |
| S-2 | De oude `opmerking` voegde winstbeogende sport en toegang tot wedstrijden samen in één verwijzing naar `LAAG-SPORT-09`. | W-OB art. 11 lid 1 e onder 1; lid 3 | De twee gronden zijn nu gescheiden; `LAAG-SPORT-09` is geverifieerd. | MEDIUM | **RESOLVED** |
| S-5 | De verwijzing naar `LAAG-SPORT-09` was te breed: losse sportlessen zonder sportaccommodatie zijn 21%. | BD-SPORT-9; `LAAG-SPORT-09` post 3 en 14f | De opmerking noemt nu de grens en verwijst voor losse lessen naar `HOOG-21`. | HIGH | **RESOLVED** |
| S-6 | De winstzin was te absoluut en miste de uitzondering voor een herinvesteerd exploitatieoverschot. | W-OB art. 11 lid 3 | De uitzondering staat nu in de opmerking en in §5. | HIGH | **RESOLVED** |
| S-3 | De code heeft geen 2020-2025-rij. | CSV; `geldig_van` 2026-01-01 | Een sportprestatie uit 2020-2025 kan niet met deze code worden geboekt; dat blijft een historisch gat. | MEDIUM | **REPORTED** |
| S-4 | `geldig_tot = 9999-12-31` is een sentinel, geen wettelijke einddatum. | Geen bron noemt een einddatum | Een toekomstige wijziging hoort een nieuwe rij te worden. | INFORMATIONAL | **REPORTED** |
