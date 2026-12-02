# WET-MARGEREGELING — de margeregeling op 1 januari 2020 tot en met 2025

**Doel.** Vastleggen wat de wet op 1 januari van elk jaar 2020-2025 zei over de margeregeling
(artikelen 28b tot en met 28i van de Wet OB 1968), inclusief de verwijzing naar tabel I, onderdeel a,
post 29 en post 30, en of de 2020-2025-rijen in `data/btw/btw-codes-2026.csv` daarmee kloppen.

**Methode.** Geconsolideerde wetteksten van `wetten.overheid.nl`, per toestandsdatum, ingelezen op
1 november 2026. Elk artikel is tussen de toestanden vergeleken met een SHA-256 over de volledig
uitgelezen artikeltekst; alleen waar de hash verschilt, is de tekst naast elkaar gelegd. Het
Staatsblad is niet apart geraadpleegd; de inwerkingtredingsdatum volgt uit de versiegrens van de
bron.

In de tabellen hieronder staat `…` voor `https://wetten.overheid.nl`.

**Bron: Wet op de omzetbelasting 1968 (BWBR0002629).**

| Toestand-URL | Geldend volgens de bron | Gebruikt voor |
|---|---|---|
| `https://wetten.overheid.nl/BWBR0002629/2020-01-01` | 01-01-2020 t/m 30-06-2021 | 1-1-2020 **en** 1-1-2021 |
| `https://wetten.overheid.nl/BWBR0002629/2021-07-01` | 01-07-2021 t/m 31-12-2021 | tussentijdse controle 2021 |
| `https://wetten.overheid.nl/BWBR0002629/2022-01-01` | 01-01-2022 t/m 30-06-2022 | 1-1-2022 |
| `https://wetten.overheid.nl/BWBR0002629/2022-07-01` | 01-07-2022 t/m 07-07-2022 | tussentijdse controle 2022 |
| `https://wetten.overheid.nl/BWBR0002629/2023-01-01` | 01-01-2023 t/m 31-12-2023 | 1-1-2023 |
| `https://wetten.overheid.nl/BWBR0002629/2024-01-01` | 01-01-2024 t/m 31-12-2024 | 1-1-2024 |
| `https://wetten.overheid.nl/BWBR0002629/2025-01-01` | 01-01-2025 t/m 31-12-2025 | 1-1-2025 |

## 1. Uitkomst per artikel

| Artikel | 2020-2024 | 2025 | Verschil |
|---|---|---|---|
| **28b** (winstmarge; voorwaarden) | identiek in alle toestanden | gewijzigd | alleen in lid 2, onderdeel c: de verwijzing "artikel 25, eerste lid" is "artikel 25a, eerste lid" geworden |
| **28c** (keuzeregeling voor kunstvoorwerpen, verzamelingen, antiquiteiten) | identiek in alle toestanden | **herschreven** | lid 1 is opnieuw geredigeerd (zie §3) |
| **28d** (globalisering per aangiftetijdvak) | identiek | identiek | geen |
| **28e** (geen aftrek) | identiek | identiek | geen |
| **28f** (keuze per levering) | identiek | identiek | geen |
| **28g** (art. 12 lid 3 niet van toepassing) | identiek | identiek | geen |
| **28h** (factuur; btw begrepen in de vergoeding) | identiek | identiek | geen |
| **28i** (ministeriële regeling) | identiek | identiek | geen |
| **tabel I, onderdeel a, post 29 en post 30** | identiek | identiek | geen |

De margeartikelen zijn dus **niet in alle jaren ongewijzigd**: 28b wijzigt op één verwijzing en 28c
is per 1 januari 2025 herschreven. 28d tot en met 28i en de tabel I-posten 29 en 30 zijn in de hele
periode gelijk.

## 2. De kerntekst (art. 28b)

> **1** Ingeval een wederverkoper gebruikte goederen, kunstvoorwerpen, voorwerpen voor verzamelingen
> of antiquiteiten levert, wordt, in afwijking van artikel 8, eerste lid, de belasting berekend over
> de winstmarge. De winstmarge is het verschil tussen de vergoeding en hetgeen ter zake van de
> levering van een dergelijk goed aan de wederverkoper door hem is of moet worden voldaan.
> **2** Het eerste lid is slechts van toepassing indien het goed aan de wederverkoper is geleverd
> door: a. een ander dan een ondernemer; b. een ondernemer, met toepassing van artikel 11, eerste
> lid, onderdeel r; c. een ondernemer die de vrijstelling, bedoeld in **artikel 25, eerste lid**
> [vanaf 2025: **artikel 25a, eerste lid**], toepast, mits het een in zijn bedrijf gebruikte roerende
> zaak betreft waarop de ondernemer voor de inkomstenbelasting of de vennootschapsbelasting
> afschrijft of waarop hij zou kunnen afschrijven […]; d. een andere wederverkoper, met toepassing
> van het eerste lid; of e. een ondernemer of een wederverkoper uit een andere lidstaat, mits het een
> levering is als bedoeld in artikel 314, onder b, c of d, van de BTW-richtlijn 2006.

Het tarief volgt uit artikel 9 (zie `WET-TARIEVEN.md`): 21% of 9%, al naar gelang het goed onder
tabel I valt. De wet zelf noemt in art. 28b geen tarief.

## 3. De verwijzing naar tabel I, post 29 en post 30

**Post 29** (tabel I, onderdeel a) luidt in alle toestanden 2020-2025:

> 29. a. kunstvoorwerpen, voorwerpen voor verzamelingen en antiquiteiten, voor zover deze worden
> ingevoerd; b. kunstvoorwerpen voor zover deze worden geleverd door: 1°. de maker of diens
> rechtverkrijgende onder algemene titel; of 2°. een ondernemer, andere dan een wederverkoper, die
> ingevolge artikel 15, eerste lid, de belasting ter zake van zijn verkrijging volledig in aftrek
> brengt;

**Post 30** (tabel I, onderdeel a) luidt in alle toestanden 2020-2025:

> 30. boeken, met inbegrip van alle andere dan papieren fysieke dragers waarop de inhoud van een
> boek is aangebracht; digitale educatieve informatie die is aangebracht op fysieke dragers […];
> dagbladen, weekbladen, tijdschriften en andere tenminste driemaal per jaar periodiek verschijnende
> uitgaven;

De verwijzing naar post 29 staat in **artikel 28c**:

| Periode | Tekst van art. 28c lid 1, aanhef | Gevolg |
|---|---|---|
| 2020-2024 | "Op verzoek van de wederverkoper is artikel 28b, eerste lid, van overeenkomstige toepassing op de leveringen van: a. kunstvoorwerpen die hem zijn geleverd met toepassing van de bij deze wet behorende tabel I, onderdeel a, **post 29, onderdeel b**; b. kunstvoorwerpen, voorwerpen voor verzamelingen en antiquiteiten die hij zelf heeft ingevoerd […]" | de keuzeregeling geldt voor kunst die de wederverkoper verkreeg onder post 29, onderdeel b |
| 2025 | "Indien de bij deze wet behorende tabel I, onderdeel a, **post 29**, niet van toepassing is op de levering aan de wederverkoper, de invoer door de wederverkoper of de door de wederverkoper verrichte intracommunautaire verwerving van kunstvoorwerpen, voorwerpen voor verzamelingen en antiquiteiten, is op verzoek van de wederverkoper artikel 28b, eerste lid, van overeenkomstige toepassing op de leveringen van: a. kunstvoorwerpen die hem zijn geleverd door: 1°. de maker of diens rechtverkrijgende onder algemene titel; of 2°. een ondernemer, andere dan een wederverkoper; b. […] die hij zelf heeft ingevoerd […]" | de keuzeregeling is verbreed: niet langer uitsluitend de verwerving onder post 29, onderdeel b, maar elk geval waarin post 29 niet van toepassing is; de voorwaarde "volledige aftrek" van post 29 onderdeel b, onder 2°, wordt in de nieuwe redactie niet herhaald |

Lid 2 van art. 28c (beschikking inspecteur, ten minste twee kalenderjaren, hernieuwd verzoek na twee
jaar) is in de hele periode gelijk.

## 4. De overige artikelen, in het kort

- **28d** — in bij ministeriële regeling aan te wijzen gevallen wordt, in afwijking van 28b en 28c,
  de belasting over de winstmarge **per tijdvak van aangifte** berekend (globalisering), en wel "ter
  zake van leveringen van goederen **waarop een zelfde tarief wordt toegepast**". Dit is de
  grondslag voor het per tarief gescheiden berekenen van de marge.
- **28e** — in afwijking van artikel 15 vindt geen aftrek plaats van de belasting die begrepen is in
  het door de wederverkoper in rekening gebrachte bedrag (onder a), en van de belasting die aan de
  wederverkoper is gefactureerd of door hem bij invoer verschuldigd is geworden in de situatie van
  art. 28c (onder b).
- **28f lid 1** — de wederverkoper is ter zake van **elk van zijn leveringen** gerechtigd de belasting
  overeenkomstig artikel 8, eerste lid (het gewone regime) te berekenen: de keuze is dus per
  levering. **Lid 2** — bij die keuze wordt de ingevolge 28e, onderdeel b, niet-afgetrokken belasting
  alsnog afgetrokken; het recht op aftrek ontstaat op het tijdstip waarop de belasting ter zake van
  de levering door de wederverkoper verschuldigd wordt.
- **28g** — artikel 12, derde lid, is niet van toepassing op een wederverkoper die niet in Nederland
  woont of is gevestigd en hier geen vaste inrichting heeft.
- **28h lid 1** — voor de toepassing van artikel 35a, eerste lid, onderdeel h, is de omzetbelasting
  begrepen onder de vergoeding. **Lid 2** — het is de wederverkoper **niet toegestaan de belasting
  afzonderlijk te vermelden** op de factuur. **Lid 3** — artikel 35a, eerste lid, onderdeel j, is niet
  van toepassing.
- **art. 35a lid 1 onderdeel p** (in de hele periode gelijk) — verplichte vermelding "bijzondere
  regeling - gebruikte goederen", "bijzondere regeling - kunstvoorwerpen" of "bijzondere regeling -
  voorwerpen voor verzamelingen of antiquiteiten".

## 5. Per jaar

| Peildatum | Artikel | Tekst in het kort | Bron (toestandsdatum, geldend t/m) | Klopt de CSV-regel? |
|---|---|---|---|---|
| 1-1-2020 | 28b, 28c, 28d-28i, 35a lid 1 p; tabel I a 29 en a 30 | winstmarge; keuze per levering; geen btw afzonderlijk op de factuur; bijzondere vermelding; 9% alleen voor goederen die ook bij een wederverkoper onder tabel I vallen | `…/BWBR0002629/2020-01-01` (t/m 30-06-2021) | **geen 2020-2025-rij aanwezig** — `MARGE-21` en `MARGE-09` hebben alleen `geldig_van` 2026-01-01 (zie M1 hieronder) |
| 1-1-2021 | idem | ongewijzigd | `…/BWBR0002629/2020-01-01` en `…/BWBR0002629/2021-07-01` | geen rij aanwezig |
| 1-1-2022 | idem | ongewijzigd | `…/BWBR0002629/2022-01-01` | geen rij aanwezig |
| 1-1-2023 | idem | ongewijzigd | `…/BWBR0002629/2023-01-01` | geen rij aanwezig |
| 1-1-2024 | idem | ongewijzigd | `…/BWBR0002629/2024-01-01` | geen rij aanwezig |
| 1-1-2025 | 28b lid 2 c → art. 25a; 28c herschreven; 28d-28i en 35a lid 1 p ongewijzigd | als voren, met de ruimere keuzeregeling van 28c | `…/BWBR0002629/2025-01-01` | geen rij aanwezig |

## 6. Beoordeling van de bestaande marge-rijen (2026)

De twee marge-rijen die er zijn (`MARGE-21` en `MARGE-09`, beide `geldig_van` 2026-01-01) zijn tegen
de toestand 2025-01-01 en 2026-01-01 te controleren op hun basisregel:

| Onderdeel van de basisregel | Aanwezig in de wet? | Opmerking |
|---|---|---|
| "art. 28b lid 1 en lid 2 jo. art. 9 lid 1" (MARGE-21) | **ja** | art. 28b lid 1 verwijst zelf naar de winstmarge; het tarief komt uit art. 9 lid 1 |
| "art. 28b lid 1 en lid 2 jo. art. 9 lid 2 onderdeel a jo. tabel I onderdeel a" (MARGE-09) | **ja** | de verwijzing naar tabel I onderdeel a is juist; de juiste posten zijn 29 (kunst) en 30 (boeken) |
| "keuze art. 28f lid 1" | **ja** | de keuze per levering staat in art. 28f lid 1 |
| "factuur art. 28h lid 2 en art. 35a lid 1 onderdeel p" | **ja** | 28h lid 2 verbiedt de afzonderlijke vermelding; 35a lid 1 onderdeel p verplicht de vermelding van de bijzondere regeling |
| Geen verwijzing naar **art. 28e** (geen aftrek) en **art. 28d** (globalisering per tijdvak, alleen bij gelijk tarief) | **nee** | de rijen noemen deze twee artikelen niet, terwijl 28e de aftrek uitsluit en 28d de berekening per tijdvak en per tarief bepaalt |

De notitie bij `MARGE-09` — "Niet voor kunstvoorwerpen (post 29 onderdeel b geldt alleen voor de
maker of een ondernemer die geen wederverkoper is - dan MARGE-21)" — is juist voor de toestand
2020-2024 (post 29, onderdeel b) en sluit ook aan op de herschreven art. 28c van 2025. De notitie bij
`MARGE-21` — "Ook voor kunstvoorwerpen die een wederverkoper levert" — verwijst naar de keuzeregeling
van art. 28c; die bestaat in alle jaren, maar is per 1 januari 2025 verruimd.

## 7. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| M1 | Er zijn **geen** marge-rijen voor 2020-2025: `MARGE-21` en `MARGE-09` hebben allebei `geldig_van` 2026-01-01. | `data/btw/btw-codes-2026.csv`, rijen `MARGE-21` en `MARGE-09`; de margeregeling bestaat in de toestanden 2020-01-01 t/m 2025-01-01 | Verkoop van gebruikte goederen (en kunst) uit 2020-2025 kan niet met de margecode worden geboekt; de gebruiker moet een niet-passende code kiezen en de marge handmatig berekenen. | HIGH | REPORTED | **Niet uitgevoerd, en bewust:** besluit BTWC-03 voorwaarde 3 (`docs/BESLUITEN-FISCAAL.md`) verbiedt een rij 2020-2025 voor de margecodes tot de margeberekening is gebouwd (P12). De wens blijft staan; de rij komt pas na die kernwijziging, met de gesplitste basisregel uit M2. |
| M2 | "Ongewijzigd in die jaren" is voor de margeartikelen **niet** juist: art. 28b lid 2 onderdeel c verwijst vanaf 2025 naar art. 25a en art. 28c lid 1 is per 1 januari 2025 herschreven (post 29 als aangrijpingspunt in plaats van post 29, onderdeel b). | `…/BWBR0002629/2024-01-01` tegenover `…/BWBR0002629/2025-01-01`, art. 28b en 28c | Een 2020-2025-rij die één basisregel voor de hele periode krijgt, verwoordt voor 2025 een andere wettelijke grondslag dan voor 2020-2024. | MEDIUM | REPORTED | De periode splitsen op 1 januari 2025, of de basisregel formuleren als "art. 28b (2020-2024) respectievelijk art. 28b en 28c (2025)". |
| M3 | De marge-rijen noemen art. 28e (geen aftrek van de aan de wederverkoper gefactureerde btw) en art. 28d (marge per aangiftetijdvak, alleen bij een gelijk tarief) niet. | `…/BWBR0002629/2020-01-01` en `…/BWBR0002629/2025-01-01`, art. 28d en 28e; basisregel in `data/btw/btw-codes-2026.csv` | De rekenregel "geen aftrek" en de eis "per tarief gescheiden" missen een wettelijke bron in de rij; dat is precies waar de margeberekening (O7) op steunt. | MEDIUM | REPORTED | Art. 28d en 28e aan de basisregel toevoegen wanneer de margeberekening wordt gebouwd (O7). |

## 8. Wat hier niet is getoetst

- De ministeriële regeling op grond van art. 28d en 28i (de concrete globaliseringsgevallen): niet
  opgezocht.
- De rekenregel voor de winstmarge zelf en de negatieve marge: dat is O7 en geen wetstoets.
- Rijen voor beleggingsgoud (art. 28j tot en met 28p): buiten deze opdracht.
