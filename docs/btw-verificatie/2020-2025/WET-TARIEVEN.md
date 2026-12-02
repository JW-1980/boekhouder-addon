# WET-TARIEVEN — de btw-tarieven op 1 januari 2020 tot en met 2025

**Doel.** Vastleggen wat de wet op 1 januari van elk jaar 2020, 2021, 2022, 2023, 2024 en 2025
voorschreef over het algemene en het verlaagde btw-tarief, met bron, en of de rijen met
`geldig_van` 2020-01-01 in `data/btw/btw-codes-2026.csv` daarmee kloppen.

**Methode.** Alleen geconsolideerde wetteksten van `wetten.overheid.nl`, opgevraagd per
toestandsdatum (URL-vorm `https://wetten.overheid.nl/<BWBR>/<datum>`), ingelezen op 1 november 2026.
Van elk genoemd artikel is de tekst tussen de toestanden vergeleken; waar teksten identiek zijn, is
dat vastgesteld met een gelijke SHA-256 over de volledig uitgelezen artikeltekst. Het Staatsblad is
niet apart geraadpleegd: de inwerkingtredingsdatum volgt uit de versiegrens die
`wetten.overheid.nl` zelf bij de toestand vermeldt ("Geldend van ... t/m ...").

In de tabellen hieronder staat `…` voor `https://wetten.overheid.nl`.

**Bron: Wet op de omzetbelasting 1968 (BWBR0002629).**

| Toestand-URL | Geldend volgens de bron | Gebruikt voor |
|---|---|---|
| `https://wetten.overheid.nl/BWBR0002629/2018-01-01` | 01-01-2018 t/m 31-12-2018 | achtergrond: 6%-tarief |
| `https://wetten.overheid.nl/BWBR0002629/2019-01-01` | 01-01-2019 t/m 31-12-2019 | achtergrond: ingang 9%-tarief |
| `https://wetten.overheid.nl/BWBR0002629/2020-01-01` | 01-01-2020 t/m 30-06-2021 | 1-1-2020 **en** 1-1-2021 |
| `https://wetten.overheid.nl/BWBR0002629/2021-07-01` | 01-07-2021 t/m 31-12-2021 | tussentijdse controle 2021 |
| `https://wetten.overheid.nl/BWBR0002629/2022-01-01` | 01-01-2022 t/m 30-06-2022 | 1-1-2022 |
| `https://wetten.overheid.nl/BWBR0002629/2022-07-01` | 01-07-2022 t/m 07-07-2022 | tussentijdse controle 2022 |
| `https://wetten.overheid.nl/BWBR0002629/2023-01-01` | 01-01-2023 t/m 31-12-2023 | 1-1-2023 |
| `https://wetten.overheid.nl/BWBR0002629/2024-01-01` | 01-01-2024 t/m 31-12-2024 | 1-1-2024 |
| `https://wetten.overheid.nl/BWBR0002629/2025-01-01` | 01-01-2025 t/m 31-12-2025 | 1-1-2025 |

Let op: er bestaat geen versie die op 1 januari 2021 begint. De toestand op die dag is daarom de
versie van 01-01-2020, die tot en met 30 juni 2021 loopt; de eerstvolgende versie (01-07-2021) heeft
voor artikel 9 dezelfde tekst.

## 1. Artikel 9 — het tarief

De tekst van artikel 9 is in **alle** onderzochte toestanden identiek (2019-01-01 tot en met
2025-01-01, inclusief de tussenliggende versies van 2021-07-01 en 2022-07-01):

> **1** De belasting bedraagt 21 percent.
> **2** In afwijking van het eerste lid bedraagt de belasting:
> **a.** 9 percent voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende
> tabel I;
> **b.** nihil voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende
> tabel II, mits is voldaan aan bij algemene maatregel van bestuur vast te stellen voorwaarden.

Er is dus in 2020-2025 **geen** wettelijke wijziging van het algemene tarief (21%) of van het
verlaagde tarief (9%), en geen tussentijdse wijziging binnen een van die jaren.

## 2. Per jaar

| Peildatum | Artikel | Tekst in het kort | Bron (toestandsdatum, geldend t/m) | Klopt de CSV-regel? |
|---|---|---|---|---|
| 1-1-2020 | art. 9 lid 1; lid 2 onderdeel a | 21% algemeen; 9% voor tabel I | `…/BWBR0002629/2020-01-01` (t/m 30-06-2021) | **ja** — `HOOG-21` (21%, art. 9 lid 1) en `LAAG-09` (9%, art. 9 lid 2 onderdeel a jo. tabel I) |
| 1-1-2021 | art. 9 lid 1; lid 2 onderdeel a | ongewijzigd; de versie van 01-01-2020 loopt door tot 30-06-2021, de versie van 01-07-2021 heeft dezelfde artikeltekst | `…/BWBR0002629/2020-01-01` en `…/BWBR0002629/2021-07-01` | **ja** — zelfde twee rijen |
| 1-1-2022 | art. 9 lid 1; lid 2 onderdeel a | ongewijzigd | `…/BWBR0002629/2022-01-01` (t/m 30-06-2022) | **ja** |
| 1-1-2023 | art. 9 lid 1; lid 2 onderdeel a | ongewijzigd | `…/BWBR0002629/2023-01-01` (t/m 31-12-2023) | **ja** |
| 1-1-2024 | art. 9 lid 1; lid 2 onderdeel a | ongewijzigd | `…/BWBR0002629/2024-01-01` (t/m 31-12-2024) | **ja** |
| 1-1-2025 | art. 9 lid 1; lid 2 onderdeel a | ongewijzigd | `…/BWBR0002629/2025-01-01` (t/m 31-12-2025) | **ja** |

## 3. Tabel I — welke posten onder het verlaagde tarief vallen

Voor de tariefrijen is niet alleen artikel 9 van belang, maar ook de inhoud van tabel I. Verschil
tussen de toestand 2020-01-01 en 2025-01-01 (regelvergelijking van de volledige tabel):

- **onderdeel a, post 6** (geneesmiddelen): de verwijzing "artikel 1, onderdeel lll" is "artikel 1,
  eerste lid, onderdeel III" geworden (nummering en verwijzing verduidelijkt);
- **onderdeel a, post 2, 3 en 4** (granen en peulvruchten, pootgoed, vee): **vervallen per
  1 januari 2025** — in de toestand 2025-01-01 staat bij deze posten "[Red: vervallen;]";
- **onderdeel a, post 40 tot en met 47** (beetwortelen, land- en tuinbouwzaden, rondhout, stro en
  veevoeders, vlas, wol): **vervallen per 1 januari 2025**; **post 48** (sierteeltprodukten) blijft;
- **algemene aantekening**: een zin over distikstofmonoxide toegevoegd.

De posten 2, 3, 4 en 40 tot en met 47 zijn dus per 1 januari 2025 uit de verlaagde sfeer verdwenen;
in de toestanden 2020-01-01 tot en met 2024-01-01 staan zij er nog. Dat is de enige inhoudelijke
wijziging in tabel I binnen de periode die goederen raakt; zij raakt **geen** van de 2020-2025-rijen,
omdat geen rij naar deze posten verwijst.

**Ongewijzigd** in de hele periode 2020-2025:

- **onderdeel a, post 29** (kunstvoorwerpen, voorwerpen voor verzamelingen en antiquiteiten) en
  **post 30** (boeken, dagbladen, weekbladen, tijdschriften) — van belang voor de margeregeling
  (zie `WET-MARGEREGELING.md`);
- **heel onderdeel b** (de posten 1 tot en met 21, waaronder post 3 sportbeoefening, post 8
  schilderen en stukadoren, post 11 logies, post 14 onderdeel f sportwedstrijden, post 19 isolatie
  en post 20 schoonmaak binnen woningen).

Daarmee kloppen ook de 2020-2025-rijen `LAAG-SPORT-09` (post 3 en post 14 onderdeel f),
`LAAG-SCHOONMAAK-09` (post 20) en `LAAG-BOUW-09` voor zover die posten worden geciteerd; let op dat
`LAAG-BOUW-09` **geen** 2020-2025-rij heeft (zie de bevinding hieronder).

## 4. De verhoging van 6% naar 9%

De verhoging is met de bronnen te dateren op **1 januari 2019**, dus vóór de periode 2020-2025:

| Toestand | Tekst van art. 9 lid 2 onderdeel a | Bron |
|---|---|---|
| 1-1-2018 | "**6** percent voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel I" | `…/BWBR0002629/2018-01-01` (geldend 01-01-2018 t/m 31-12-2018) |
| 1-1-2019 | "**9** percent voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel I" | `…/BWBR0002629/2019-01-01` (geldend 01-01-2019 t/m 31-12-2019) |

Gevolg voor de 2020-2025-rijen: 9% is in die jaren juist; een rij met 6% zou onjuist zijn. De
verhoging werkt door in tabel I als geheel, dus ook in post 11 (logies).

## 5. Logies

Tabel I, onderdeel b, post 11 luidt in alle toestanden 2020-01-01 tot en met 2025-01-01 letterlijk:

> 11. het verstrekken van logies binnen het kader van het hotel-, pension- en
> vakantiebestedingsbedrijf aan personen die daar slechts voor een korte periode verblijf houden;

De post is in die periode niet gewijzigd en valt onder het verlaagde tarief van artikel 9 lid 2
onderdeel a, dat in die periode 9% is. **Buiten deze opdracht:** of logies na 2025 wijzigt, is niet
onderzocht (ONBEKEND); de toestand 2025-01-01 is de laatste die hier is vastgelegd.

## 6. De landbouwposten 2, 3, 4 en 40 tot en met 47 vervallen per 1 januari 2025

Dit is de enige inhoudelijke wijziging in tabel I binnen de periode die goederen raakt:

| Toestand | Posten 2, 3 en 4 | Posten 40 tot en met 47 |
|---|---|---|
| 2020-01-01 t/m 2024-01-01 | granen en peulvruchten; pootgoed; vee (rundvee, schapen, geiten, varkens en andere landbouwdieren) staan in de tabel | beetwortelen, land- en tuinbouwzaden, rondhout, stro en veevoeders, vlas, wol staan in de tabel |
| 2025-01-01 | "[Red: vervallen;]" | "[Red: vervallen;]" (post 48, sierteeltprodukten, blijft) |

Gevolg voor de tabel: de generieke code `LAAG-09` verwijst naar tabel I als geheel en blijft daarom
per jaar juist, maar vanaf 1 januari 2025 valt een levering van deze agrarische producten niet meer
onder het verlaagde tarief. De codetabel heeft geen aparte code voor deze posten, dus een boeking
daarvan in 2025 tegen 9% wordt door de tabel niet tegengehouden (zie bevinding T4).

## 7. Overige wijzigingen in de tariefsfeer (0%) — ter controle, geen invloed op 21%/9%

Tabel II is in de periode wel gewijzigd; geen van die wijzigingen raakt het algemene of verlaagde
tarief:

| Toestand | Wijziging in tabel II |
|---|---|
| 1-1-2022 | nieuwe **post 9** in onderdeel a: goederen die de ondernemer op grond van artikel 3c, tweede lid, geacht wordt te hebben ontvangen en geleverd |
| 1-1-2023 | nieuwe **post 10** in onderdeel a (levering van zonnepanelen bij woningen) en nieuwe **post 7** in onderdeel b (installatie daarvan) |
| 1-1-2025 | post 7 en de bijzondere bepaling bij post 6: accijnsvervoer naar de e-AD/e-VAD van Richtlijn 2020/262 (verving Richtlijn 2008/118/EG) |

De tekst van **tabel II, onderdeel a, post 6** zelf (intracommunautaire levering) is in alle zeven
onderzochte versies identiek; zie `WET-ICP.md`.

**Niet vastgesteld (ONBEKEND).** Een tijdelijk nultarief voor mondkapjes in 2020 is in deze
verificatie niet aangetroffen in artikel 9 of in tabel II van de toestand 2020-01-01 (die geldt tot
30-06-2021) en evenmin in de Uitvoeringsbeschikking omzetbelasting 1968 op 1-1-2021. Hoe een
dergelijke tijdelijke maatregel juridisch was vormgegeven, is hier niet onderzocht. Zij raakt de
21%- en 9%-regels niet.

## 8. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| T1 | De 2020-2025-rijen `HOOG-21` en `LAAG-09` kloppen met de wet: 21% (art. 9 lid 1) en 9% (art. 9 lid 2 onderdeel a jo. tabel I) zijn in alle zes jaren ongewijzigd. De notitie bij `HOOG-21` ("OA-04: tarief en wettekst 2020-2025 ongewijzigd") is met de bronnen bevestigd. | rij `HOOG-21` en rij `LAAG-09`, beide met `geldig_van` 2020-01-01, in `data/btw/btw-codes-2026.csv`; `…/BWBR0002629/2020-01-01` t/m `…/2025-01-01`, art. 9 | Geen; de rijen kunnen van `te-valideren` naar `geverifieerd` voor het onderdeel tarief en basisregel (de rubriek 2020-2023 staat in de rij zelf al als ONBEKEND, O23). | INFORMATIONAL | REPORTED | Status van het onderdeel tarief/basisregel in de rij bijwerken naar geverifieerd; de rubriekvraag O23 apart houden. |
| T2 | `LAAG-BOUW-09` (tabel I onderdeel b post 8 en 19) heeft geen rij voor 2020-2025, terwijl die posten in die jaren ongewijzigd bestonden. | rij `LAAG-BOUW-09` in `data/btw/btw-codes-2026.csv` heeft alleen `geldig_van` 2026-01-01; tabel I onderdeel b in `…/BWBR0002629/2020-01-01` en `…/2025-01-01` | Boeken van schilder-, stukadoors- en isolatiewerk uit 2020-2025 kan niet met deze code; de gebruiker moet terugvallen op `LAAG-09`. | MEDIUM | REPORTED | Een 2020-2025-rij voor `LAAG-BOUW-09` toevoegen (buiten deze opdracht: geen `data/`-wijzigingen toegestaan). |
| T3 | De tariefrijen dekken alleen het tarief; de **rubriek** in de btw-aangifte over 2020-2023 is in de rijen zelf als ONBEKEND gemarkeerd (O23). Dat is geen wetgevraag en is hier niet opgelost. | de notitie "Rubriek 2020-2023 ONBEKEND (O23)" staat in vrijwel alle 2020-2025-rijen, onder meer `HOOG-21`, `LAAG-09`, `NUL-ICP-GOED`, `NUL-EXPORT`, `VRIJ-ONDERWIJS`, `VRIJ-FIN`, `INKOOP-21`, `INKOOP-09`, de rijen van besluit BTWC-03 en `INKOOP-KOR` | De aangifte over 2020-2023 wordt geweigerd zolang O23 open is. | MEDIUM | REPORTED | O23 sluiten tegen de Toelichting btw-aangifte van die jaren (buiten deze opdracht). |

| T4 | De agrarische posten 2, 3, 4 en 40 tot en met 47 van tabel I onderdeel a zijn per 1 januari 2025 vervallen, terwijl `LAAG-09` een generieke verwijzing naar tabel I heeft. | tabel I in `…/BWBR0002629/2024-01-01` (posten staan er) tegenover `…/BWBR0002629/2025-01-01` ("[Red: vervallen;]" bij post 2, 3, 4 en 40 tot en met 47) | Een boeking van graan, pootgoed, vee of een van de andere vervallen posten in 2025 tegen 9% wordt door de codetabel niet tegengehouden; de code is niet onjuist, maar dekt de uitgesloten goederen niet af. | LOW | REPORTED | Bij het onderhoud van de tabel overwegen of een uitsluiting of waarschuwing bij `LAAG-09` nodig is voor de vervallen posten (buiten deze opdracht). |

## 9. Wat hier niet is getoetst

- De rubriekindeling van de btw-aangifte (1a, 1b, 3a, 3b, 4a, 4b, 5b): dat is geen wettekst maar
  een aangifteformat; zie O23 en `docs/btw-verificatie` van de 2026-ronde.

**Aanvulling 5-11-2026 (sluiten van O23).** T1 en T3 beschrijven de stand van 1-11-2026 en zijn op hun
rubriekpunt achterhaald. O23 is op 5-11-2026 gesloten: de *Toelichting bij de aangifte omzetbelasting* van
2020, 2021, 2022 en 2023 is in het Web Archive gelezen en de rubriekindeling is in die jaren gelijk aan
2026 (`docs/btw-verificatie/2020-2025/`, besluit in `docs/BESLUITEN-FISCAAL.md` §15.11). De notitie
"Rubriek 2020-2023 ONBEKEND (O23)" staat daardoor niet meer in de rijen: de veertien betrokken rijen noemen
sinds die datum de rubriekbron per jaar. De weigering van een aangifte over 2020-2023 blijft, maar is vanaf
nu een productkeuze (de rubriekentabel van die jaren ontbreekt nog in
`data/belasting/btw-aangifte-rubrieken.csv`). T3 is daarmee **RESOLVED**; T1 blijft staan voor zover het de
status van het onderdeel tarief en basisregel betreft, en de opmerking daarbij over O23 is vervallen.
- Rijen buiten de tariefsfeer (`VRIJ-*`, `INKOOP-*`, en de `NUL-*`-rijen anders dan in `WET-ICP.md`).
- De toestand na 31 december 2025.
