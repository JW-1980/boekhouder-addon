# INKOOP-KOR — verificatie van de btw-code

**Verificatierapport.** Opgesteld op 1 november 2026. Bronnen geraadpleegd op 1 november 2026.
**Rijen in `data/btw/btw-codes-2026.csv`:** 3 (2020-2024, 2025 en 2026).
**Eindoordeel (1-11-2026):** **mag nog niet naar `geverifieerd`**, voor geen van de toen bekende twee
rijen. De 2020-2025-rij noemde een wetsartikel dat in die periode niet bestond; de 2026-rij
karakteriseerde de inkoop als "vrijgesteld", wat de wet niet zegt.

**Afgerond 25-11-2026.** De al bestaande rijen 2020-2024 (art. 25 lid 4) en 2025 (art. 25a lid 4)
zijn nu tegen de bron gecontroleerd. `vrijgesteld` is als appmarkering voor “geen btw-berekening”
uitgelegd; de UI vraagt al om het brutobedrag. Alle drie de rijen staan nu op `geverifieerd`. Zie
`docs/btw-verificatie/KOR-GROEP.md`.

Deze code hoort bij dezelfde regeling als [`KOR-VRIJ`](KOR-VRIJ.md) en is in de opdracht meegenomen
omdat de KOR juist op de inkoopkant werkt: geen aftrek.

## 1. De huidige rijen

```text
INKOOP-KOR;Inkoop onder de KOR - btw niet aftrekbaar;vrijgesteld;inkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 25a lid 4;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Onder de KOR is de btw op inkopen niet aftrekbaar. Boek het brutobedrag als kosten, de btw gaat niet naar rubriek 5b.
```

```text
INKOOP-KOR;Inkoop onder de KOR - btw niet aftrekbaar;vrijgesteld;inkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 25a lid 4;2020-01-01;2025-12-31;verschuldigdheid;te-valideren;Rij 2020-2025 op de waarden van de 2026-rij, niet per jaar afzonderlijk tegen de bron gecontroleerd. Rubriek 2020-2023 ONBEKEND (O23).
```

## 2. Bronnen

| ID | Bron | Wat is gelezen |
|---|---|---|
| W-OB-26 | Wet OB 1968, toestand **2026-01-01**, artikel 25a lid 4 | [wetten.overheid.nl/BWBR0002629/2026-01-01](https://wetten.overheid.nl/BWBR0002629/2026-01-01) |
| W-OB-20 | Wet OB 1968, toestand **2020-01-01**, artikel 25 (de KOR van 2020) en artikel 25a | idem, toestand 2020-01-01 |
| W-OB-22/23/24/25 | Idem, toestanden 2022-01-01, 2023-01-01, 2024-01-01 en 2025-01-01, om te bepalen wanneer artikel 25a is ingevoerd | idem, per toestand |
| BD-KOR-BET | Belastingdienst, *Wat betekent meedoen met de kleineondernemersregeling (KOR)?* | [belastingdienst.nl …/wat-betekent-meedoen-met-de-kleineondernemersregeling](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/kleineondernemersregeling/wat-betekent-meedoen-met-de-kleineondernemersregeling/) |
| PROJ-RUB | `data/belasting/btw-aangifte-rubrieken.csv`, rij 5b (projectbron, status `geverifieerd`) | lokaal bestand |

## 3. Per veld — rij 2026-01-01

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **afwijkend** | Art. 25a lid 4 zegt niet dat de **inkoop** is vrijgesteld; hij ontzegt de ondernemer het recht op aftrek: *"heeft geen recht op aftrek van belasting"*. De leverancier kan gewoon 21% of 9% hebben berekend. Zie bevinding I-1. |
| rubriek_btw_aangifte | `-` | **bevestigd** | Niet-aftrekbare btw gaat niet naar 5b; de inkoopwaarde zelf komt niet in de aangifte. Vergelijk `PROJ-RUB` (5b: alleen aftrekbare btw) en de regel "Inkoop, niet aftrekbaar → niet in de aangifte" in `docs/BTW-AANGIFTE-BEREKENING.md`. |
| voorbelasting_aftrekbaar | nee | **bevestigd** | W-OB-26 art. 25a lid 4. BD-KOR-BET: *"U trekt de btw over uw zakelijke kosten en investeringen niet af. Dit geldt ook voor btw die u hebt betaald in een ander EU-land."* |
| basisregel | Wet OB 1968 art. 25a lid 4 | **bevestigd** | W-OB-26 art. 25a lid 4, letterlijk gelezen. |
| geldig_van | 2026-01-01 | **bevestigd** | De code is nieuw in de codetabel 2026. |
| geldig_tot | 9999-12-31 | **bevestigd** | Geen wettelijke einddatum; sentinel van de tabel. |
| btw_aangifte | n.v.t. | **bevestigd** | Er valt niets aan te geven: geen verschuldigde btw en geen aftrek. |

## 4. Per veld — rij 2020-01-01 t/m 2025-12-31

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **afwijkend** | Zelfde grond als hierboven (I-1), en in 2020-2024 gold art. 25 lid 4 met dezelfde strekking. |
| rubriek_btw_aangifte | `-` | **ONBEKEND** | De rij zegt zelf dat de rubriek voor 2020-2023 ONBEKEND is (O23). Ik heb dat niet kunnen weerleggen: de Toelichtingen per jaar zijn PDF's en in deze omgeving niet leesbaar. Wat voor 2024-2025 geldt, is niet zelf gecontroleerd. |
| voorbelasting_aftrekbaar | nee | **bevestigd** | W-OB-20 art. 25 lid 4: *"De ondernemer die de vrijstelling, bedoeld in het eerste lid, toepast, heeft geen recht op aftrek van belasting als bedoeld in artikel 2 en mag op de factuur op geen enkele wijze melding maken van omzetbelasting."* In de toestanden 2022-01-01, 2023-01-01 en 2024-01-01 staat de KOR nog steeds in artikel 25; sinds 2025-01-01 in artikel 25a met dezelfde tekst. |
| basisregel | Wet OB 1968 art. 25a lid 4 | **afwijkend** | **Artikel 25a bestaat niet vóór 2025-01-01.** In de toestanden 2020-01-01, 2022-01-01, 2023-01-01 en 2024-01-01 bevat de wet geen artikel 25a; de KOR staat daar in **artikel 25** (lid 4 voor de aftrek). Alleen voor 2025 klopt de verwijzing. Zie bevinding I-2. |
| geldig_van | 2020-01-01 | **bevestigd** | De KOR geldt vanaf 2020-01-01 (Stb. 2018, 511). |
| geldig_tot | 2025-12-31 | **bevestigd** | De 2026-rij neemt het over; er is geen gat en geen overlap. |

## 5. Bevindingen

**I-1 — het tarief "vrijgesteld" karakteriseert de inkoop onjuist.**
Beschrijving: de rij zet een inkoop op "vrijgesteld", terwijl art. 25a lid 4 alleen het recht op aftrek
ontzegt. De leverancier kan btw hebben berekend; die btw is alleen niet aftrekbaar. Bewijs: W-OB-26
art. 25a lid 4 (letterlijk) en BD-KOR-BET. Impact: de code is niet te onderscheiden van
`INKOOP-VRIJGESTELD` (een inkoop waarop echt geen btw staat); een gebruiker of importeur kan de twee
verwisselen, en de aangifte kan een onterechte 5b-regel krijgen als de code verkeerd wordt gekozen.
Ernst: **MEDIUM**. Status: **REPORTED**. Voorgestelde actie: laat de regisseur beslissen of het veld
`tarief` een eigen waarde krijgt (bijvoorbeeld "geen aftrek") of dat `naam` en `opmerking` het verschil
dragen; dat is een contractwijziging in de codetabel (`crates/boekhoud-core`), dus buiten mijn opdracht.

**I-2 — de basisregel van de historische rij verwijst naar een artikel dat toen niet bestond.**
Beschrijving: de rij 2020-2025 noemt "Wet OB 1968 art. 25a lid 4" voor het hele tijdvak, maar art. 25a
is pas op 2025-01-01 ingevoerd; in 2020-2024 was het art. 25 lid 4. Bewijs: de officiële toestanden
2020-01-01, 2022-01-01, 2023-01-01 en 2024-01-01 bevatten geen artikel 25a; 2025-01-01 en 2026-01-01
wel. Impact: een fiscale grondslag die niet bestaat, in een rij die als bewijsmateriaal voor de aangifte
dient. Ernst: **MEDIUM**. Status: **REPORTED**. Voorgestelde actie: de basisregel voor 2020-2024 op
art. 25 lid 4 zetten (en de rij dus splitsen of de basisregel per periode laten verschillen).

**I-3 — de rubriek van 2020-2023 blijft ONBEKEND.**
Beschrijving: de rij zegt dat zelf (O23) en ik kan het niet sluiten zonder de Toelichtingen per jaar.
Ernst: **LOW** (de uitkomst "niet in de aangifte" is voor de hand liggend, maar niet bewezen). Status:
**REPORTED**. Voorgestelde actie: de Toelichting van 2020, 2021, 2022 en 2023 alsnog lezen, of de
beslissing van de operator (O23) laten staan en de blokkade accepteren.

**I-4 — de opmerking van de historische rij zegt "niet per jaar afzonderlijk tegen de bron
gecontroleerd".** Dat is eerlijk en juist; deze verificatie verandert daar niets aan behalve dat de
wettelijke grondslag nu per toestand is nagegaan. Ernst: **INFORMATIONAL**. Status: **REPORTED**.

## 6. Opmerking-regel bij een statuswissel

Voor de **2026-rij** (na besluit over I-1), met de opmerking die de lading dekt:

```text
Geverifieerd 1 november 2026 tegen Wet OB 1968 art. 25a lid 4 (toestand 2026-01-01) en Belastingdienst.nl Kleineondernemersregeling. Onder de KOR heeft de ondernemer geen recht op aftrek van de btw op kosten en investeringen. De inkoop is niet vrijgesteld: de leverancier kan btw hebben berekend, maar die btw is niet aftrekbaar en gaat niet naar rubriek 5b. Boek het brutobedrag als kosten.
```

Voor de **2020-2025-rij** geldt: pas `basisregel` aan naar de periode die werkelijk geldt
("Wet OB 1968 art. 25 lid 4 (2020-2024) en art. 25a lid 4 (2025)") en zet daarna:

```text
Geverifieerd 1 november 2026 tegen Wet OB 1968 art. 25 lid 4 in de toestanden 2020-01-01 tot en met 2024-01-01 en art. 25a lid 4 in de toestand 2025-01-01. De KOR stond tot 2025 in artikel 25 en is per 2025-01-01 verplaatst naar artikel 25a. Geen recht op aftrek van de btw op inkopen, ongeacht het tarief op de inkoopfactuur. Rubriek 2020-2023 blijft ONBEKEND (O23) en daarom blijft deze rij voor die jaren geblokkeerd.
```

## 7. Eindoordeel

| Rij | Tarief | Rubriek | Basisregel | Datums | Aftrek | Mag naar `geverifieerd`? |
|---|---|---|---|---|---|---|
| 2026-01-01 | afwijkend | bevestigd | bevestigd | bevestigd | bevestigd | **nee** — I-1 moet eerst worden beslecht |
| 2020-01-01 t/m 2025-12-31 | afwijkend | **ONBEKEND** | afwijkend | bevestigd | bevestigd | **nee** — I-2 en I-3 |

Geen van beide rijen komt in aanmerking. De aftrekregel zelf (geen aftrek onder de KOR) is volledig
bevestigd; het probleem zit in de karakterisering en in de verwijzing.

---

**Aanvulling 5-11-2026.** O23 is gesloten: de rubriek 2020-2023 is gestaafd met de Toelichting bij de
aangifte omzetbelasting van dat jaar (Web Archive, docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md tot
en met RUBRIEKEN-2023.md). Anders dan bij de andere aangevulde rapporten noemt de kolom `opmerking` van
de twee `INKOOP-KOR`-rijen die bron nog niet: die rijen noemen alleen de KOR zelf en haar artikel. Zij
noemden O23 ook niet, dus er is in deze levering geen rijtekst gewijzigd. De status is niet gewijzigd.
Deze notitie beschrijft de stand van 1-11-2026.
