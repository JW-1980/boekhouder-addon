# WET-ICP — intracommunautaire leveringen en het nultarief, 1 januari 2020 tot en met 2025

**Doel.** Vastleggen wat de wet op 1 januari van elk jaar 2020-2025 voorschreef voor een
intracommunautaire levering tegen 0% (artikel 9, tweede lid, onderdeel b, en tabel II, onderdeel a,
post 6) en welke voorwaarden daaraan door het Uitvoeringsbesluit worden gesteld, in het bijzonder de
voorwaarde van het btw-identificatienummer van de afnemer (artikel 12, tweede lid, onderdeel a,
onder 2°). Daarna: of de 2020-2025-rijen in `data/btw/btw-codes-2026.csv` daarmee kloppen.

**Methode.** Geconsolideerde wetteksten van `wetten.overheid.nl`, per toestandsdatum, ingelezen op
1 november 2026. Teksten zijn tussen de toestanden vergeleken met een SHA-256 over de volledig
uitgelezen artikeltekst; alleen waar de hash verschilt, is de tekst naast elkaar gelegd. Het
Staatsblad is niet apart geraadpleegd; de inwerkingtredingsdatum volgt uit de versiegrens van de
bron.

**Bronnen.**

| Toestand-URL | Geldend volgens de bron | Gebruikt voor |
|---|---|---|
| `https://wetten.overheid.nl/BWBR0002629/2020-01-01` | 01-01-2020 t/m 30-06-2021 | Wet OB, 1-1-2020 **en** 1-1-2021 |
| `https://wetten.overheid.nl/BWBR0002629/2021-07-01` | 01-07-2021 t/m 31-12-2021 | Wet OB, tussentijdse controle 2021 |
| `https://wetten.overheid.nl/BWBR0002629/2022-01-01` | 01-01-2022 t/m 30-06-2022 | Wet OB, 1-1-2022 |
| `https://wetten.overheid.nl/BWBR0002629/2022-07-01` | 01-07-2022 t/m 07-07-2022 | Wet OB, tussentijdse controle 2022 |
| `https://wetten.overheid.nl/BWBR0002629/2023-01-01` | 01-01-2023 t/m 31-12-2023 | Wet OB, 1-1-2023 |
| `https://wetten.overheid.nl/BWBR0002629/2024-01-01` | 01-01-2024 t/m 31-12-2024 | Wet OB, 1-1-2024 |
| `https://wetten.overheid.nl/BWBR0002629/2025-01-01` | 01-01-2025 t/m 31-12-2025 | Wet OB, 1-1-2025 |
| `https://wetten.overheid.nl/BWBR0002633/2019-01-01` | 01-01-2019 t/m 31-12-2019 | Uitvoeringsbesluit, achtergrond (voor 2020) |
| `https://wetten.overheid.nl/BWBR0002633/2020-01-01` | 01-01-2020 t/m 31-12-2020 | Uitvoeringsbesluit, 1-1-2020 |
| `https://wetten.overheid.nl/BWBR0002633/2021-01-01` | 01-01-2021 t/m 30-06-2021 | Uitvoeringsbesluit, 1-1-2021 |
| `https://wetten.overheid.nl/BWBR0002633/2022-01-01` | 01-01-2022 t/m 31-03-2022 | Uitvoeringsbesluit, 1-1-2022 |
| `https://wetten.overheid.nl/BWBR0002633/2023-01-01` | 01-01-2023 t/m 31-12-2024 | Uitvoeringsbesluit, 1-1-2023 **en** 1-1-2024 |
| `https://wetten.overheid.nl/BWBR0002633/2025-01-01` | 01-01-2025 t/m 31-12-2025 | Uitvoeringsbesluit, 1-1-2025 |

In de tabellen hieronder staat `…` voor `https://wetten.overheid.nl`.

## 1. Het nultarief en de tabelpost

Artikel 9, tweede lid, onderdeel b, luidt in alle toestanden 2020-2025 (artikel 9 is in die periode
niet gewijzigd; zie `WET-TARIEVEN.md`):

> **b.** nihil voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende
> tabel II, mits is voldaan aan bij algemene maatregel van bestuur vast te stellen voorwaarden.

Tabel II, onderdeel a, post 6 luidt in **alle zeven** onderzochte versies (2020-01-01, 2021-07-01,
2022-01-01, 2022-07-01, 2023-01-01, 2024-01-01, 2025-01-01) letterlijk en identiek:

> 6. goederen die worden vervoerd naar een andere lidstaat, wanneer deze goederen aldaar zijn
> onderworpen aan heffing van belasting ter zake van intracommunautaire verwerving van die goederen;

De wettekst van de post zelf noemt dus **geen** btw-nummer en **geen** ICP-opgaaf; die eisen staan in
het Uitvoeringsbesluit, waarnaar artikel 9, tweede lid, onderdeel b, uitdrukkelijk verwijst ("mits is
voldaan aan bij algemene maatregel van bestuur vast te stellen voorwaarden").

## 2. De voorwaarden in het Uitvoeringsbesluit (artikel 12)

Artikel 12, tweede lid, onderdeel a, onder 2°, luidt in alle toestanden 2020-01-01 tot en met
2025-01-01 identiek:

> **2** Onverminderd het bepaalde in het eerste lid, is het tarief van nihil slechts van toepassing:
> **a. 2°.** voor wat betreft de leveringen van goederen als bedoeld in de bij de wet behorende
> tabel II, onderdeel a, post 6, indien de ondernemer:
> – beschikt over het btw-identificatienummer van degene die de goederen afneemt en dit
> btw-identificatienummer is toegekend door een andere lidstaat dan die waar de verzending of het
> vervoer van de goederen aanvangt;
> – voldoet aan de verplichting om een lijst in te dienen, bedoeld in artikel 37a van de wet; en
> – op die lijst opgave doet van de gegevens, bedoeld in artikel 37a, tweede lid, van de wet;

Daarnaast geldt artikel 12, eerste lid: de aanspraak op het nultarief geldt slechts "indien de
toepasselijkheid van dat tarief uit boeken en bescheiden blijkt".

**Er zijn dus drie cumulatieve voorwaarden**: (1) het btw-identificatienummer van de afnemer, door
een **andere** lidstaat toegekend dan die van vertrek; (2) voldoen aan de opgaafplicht van artikel 37a
(de ICP-opgaaf); en (3) op die opgaaf de gegevens van artikel 37a, tweede lid, vermelden (de gegevens
van de artikelen 264 en 265 van de BTW-richtlijn 2006).

**Wat in 2020 veranderde.** In de toestand 2019-01-01 luidde onderdeel 2° nog:

> 2°. voor wat betreft de leveringen van goederen als bedoeld in de bij de wet behorende tabel II,
> onderdeel a, post 6, indien de ondernemer beschikt over het btw-identificatienummer van degene die de
> goederen afneemt;

Per 1 januari 2020 zijn de tweede en de derde voorwaarde toegevoegd (de btw-identificatienummers en
de ICP-opgaaf als materiële voorwaarden). Die drie voorwaarden gelden onveranderd van 2020 tot en met
2025.

## 3. De ICP-opgaaf zelf (artikel 37a)

Artikel 37a, eerste lid, eerste zin, luidt in de toestanden 2020-01-01 tot en met 2024-01-01:

> **1** De ondernemer, uitgezonderd die bedoeld in artikel 7, zesde lid, of artikel 25, is verplicht
> uiterlijk de laatste dag van de maand volgend op een kalendermaand bij de inspecteur op de daartoe
> opengestelde wijze een formulier langs elektronische weg in te dienen met een lijst voor dat
> tijdvak waarop zijn vermeld de afnemers: a. aan wie goederen zijn geleverd met toepassing van de bij
> deze wet behorende Tabel II, onderdeel a, post 6; […]

In de toestand 2025-01-01 is deze bepaling op één punt gewijzigd: de uitzondering "artikel 25" is
"artikel 25a, eerste lid" geworden (de ondernemer die de vrijstelling van de KOR toepast). Dat raakt
de opgaafplicht van een ondernemer die een intracommunautaire levering doet niet.

Lid 3 staat een kalenderkwartaal toe in plaats van een kalendermaand, zolang het totaalbedrag van de
leveringen van onderdeel a en b in dat kwartaal en de vier voorafgaande kwartalen onder een bij
ministeriële regeling vastgesteld bedrag blijft.

## 4. Per jaar

| Peildatum | Artikel | Tekst in het kort | Bron (toestandsdatum, geldend t/m) | Klopt de CSV-regel? |
|---|---|---|---|---|
| 1-1-2020 | Wet OB art. 9 lid 2 b; tabel II a post 6; UB art. 12 lid 1 en lid 2 a 2°; Wet OB art. 37a lid 1 | 0% voor goederen die naar een andere lidstaat worden vervoerd en daar aan btw ter zake van intracommunautaire verwerving zijn onderworpen; voorwaarden: btw-id van de afnemer uit een andere lidstaat, ICP-opgaaf, opgaaf van de gegevens van art. 37a lid 2 | `…/BWBR0002629/2020-01-01` (t/m 30-06-2021) en `…/BWBR0002633/2020-01-01` (t/m 31-12-2020) | **tarief en basisregel ja; voorwaarden onvolledig** — de rij `NUL-ICP-GOED` (2020-2025) noemt alleen "art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 6" en in de notitie "Klant-btw-nummer verplicht" (zie I1 en I2) |
| 1-1-2021 | idem | ongewijzigd | `…/BWBR0002629/2020-01-01` en `…/BWBR0002633/2021-01-01` (t/m 30-06-2021) | zelfde uitkomst |
| 1-1-2022 | idem | ongewijzigd | `…/BWBR0002629/2022-01-01` en `…/BWBR0002633/2022-01-01` | zelfde uitkomst |
| 1-1-2023 | idem | ongewijzigd | `…/BWBR0002629/2023-01-01` en `…/BWBR0002633/2023-01-01` (t/m 31-12-2024) | zelfde uitkomst |
| 1-1-2024 | idem | ongewijzigd | `…/BWBR0002629/2024-01-01` en `…/BWBR0002633/2023-01-01` | zelfde uitkomst |
| 1-1-2025 | idem, met in art. 37a lid 1 de uitzondering "artikel 25a, eerste lid" in plaats van "artikel 25" | ongewijzigd voor de intracommunautaire levering | `…/BWBR0002629/2025-01-01` en `…/BWBR0002633/2025-01-01` | zelfde uitkomst |

## 5. Beoordeling van de bestaande rijen

| Rij (met `geldig_van`) | Wat de rij zegt | Beoordeling |
|---|---|---|
| `NUL-ICP-GOED` 2020-01-01 (0%, rubriek 3b, `btw_aangifte` = n.v.t.) | basisregel "Wet OB 1968 art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 6 - BTW-Richtlijn art. 138"; notitie "Klant-btw-nummer verplicht. Op ICP melden. Opgaaf in tijdvak factuurdatum." | **tarief 0% en de twee wetsartikelen kloppen in alle zes jaren.** De **voorwaarden** zijn onvolledig: de rij noemt het Uitvoeringsbesluit niet en de notitie noemt alleen het nummer van de afnemer, niet de ICP-opgaafplicht en niet de opgaaf van de gegevens van art. 37a lid 2. Ook is "btw-nummer" niet de wettelijke term: sinds 2020 spreekt de wet van **btw-identificatienummer**. |
| `NUL-ICP-DIENST` (0%) | alleen `geldig_van` 2026-01-01; basisregel "art. 6 lid 1 - BTW-richtlijn art. 44 en 196" | **geen 2020-2025-rij.** Dat is een gat: intracommunautaire diensten aan ondernemers kwamen ook in 2020-2025 tegen 0% in de aangifte (rubriek 3b). De grondslag in de bestaande rij (art. 6 lid 1: de plaats van dienst ligt niet in Nederland) is juist en is iets anders dan art. 9 lid 2 onderdeel b; dat onderscheid is in de rij correct aangebracht. **Bijgewerkt 21-11-2026:** de 2020-2025-rij is toegevoegd en de tijdvakregel is met de Toelichtingen 2020-2026 bevestigd; zie `docs/btw-verificatie/NUL-ICP-DIENST.md`. |
| `NUL-EXPORT` 2020-01-01 | basisregel "art. 9 lid 2 onderdeel b jo. tabel II onderdeel a post 2" | **niet getoetst** in deze opdracht (post 2 valt buiten het onderwerp ICP); de post bestond in de hele periode. |

## 6. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| I1 | De rij `NUL-ICP-GOED` (2020-2025) noemt de voorwaarden van het nultarief niet: het Uitvoeringsbesluit OB 1968 art. 12 lid 1 en lid 2 onderdeel a onder 2° ontbreken in de basisregel, en de notitie noemt alleen het nummer van de afnemer. De wet kent drie cumulatieve voorwaarden, waarvan twee (de ICP-opgaaf en de opgaaf van de gegevens van art. 37a lid 2) pas per 1-1-2020 gelden. | rij `NUL-ICP-GOED` in `data/btw/btw-codes-2026.csv`; `…/BWBR0002633/2020-01-01` art. 12 lid 2 a 2° (identiek in alle toestanden tot en met 2025-01-01); `…/BWBR0002633/2019-01-01` voor de situatie vóór 2020 | Zonder ICP-opgaaf vervalt het nultarief; de rij wekt de indruk dat het btw-nummer alleen voldoende is. Een gebruiker die de opgaaf vergeet, boekt 0% waar 21% verschuldigd is. | MEDIUM | REPORTED | De basisregel aanvullen met "Uitvoeringsbesluit OB 1968 art. 12 lid 2 onderdeel a onder 2°" en de notitie uitbreiden met de ICP-opgaafplicht (buiten deze opdracht: geen `data/`-wijzigingen toegestaan). |
| I2 | De notitie zegt "Klant-btw-nummer verplicht", terwijl de wet sinds 1-1-2020 spreekt van het **btw-identificatienummer** van de afnemer, toegekend door een andere lidstaat dan die van vertrek. | `…/BWBR0002633/2020-01-01` art. 12 lid 2 a 2°, eerste gedachtestreepje; rij `NUL-ICP-GOED` | Terminologisch onjuist en juridisch zwakker: het btw-identificatienummer is een ander nummer dan het omzetbelastingnummer, en de eis "toegekend door een andere lidstaat" ontbreekt. | LOW | REPORTED | De notitie herformuleren in de wettelijke termen. |
| I3 | Er is geen 2020-2025-rij voor `NUL-ICP-DIENST`. | rij `NUL-ICP-DIENST` heeft alleen `geldig_van` 2026-01-01 | Diensten aan ondernemers in een andere lidstaat uit 2020-2025 kunnen niet met de juiste code worden geboekt. | MEDIUM | **RESOLVED** | 2020-2025-rij toegevoegd op 21-11-2026 met dezelfde grondslag (art. 6 lid 1). |
| I4 | De notitie "Opgaaf in tijdvak factuurdatum" is niet in de wettekst terug te vinden. Artikel 37a lid 1 spreekt van een lijst "voor dat tijdvak" (de kalendermaand), zonder de factuurdatum te noemen. | `…/BWBR0002629/2020-01-01` en `…/2025-01-01`, art. 37a lid 1 | Als het tijdvak van de opgaaf in een geval niet samenvalt met de factuurdatum, is de notitie misleidend. Of dat kan, is hier niet vastgesteld. | INFORMATIONAL | REPORTED | De notitie baseren op de wettekst ("het tijdvak waarin de levering is verricht") of de herkomst van "factuurdatum" vermelden. |

## 7. Wat hier niet is getoetst

- Artikel 37a, tweede lid, verwijst naar de artikelen 264 en 265 van de BTW-richtlijn 2006; de inhoud
  van die gegevens is niet uitgewerkt.
- Het bedrag van de kwartaalregeling van artikel 37a, derde lid (ministeriële regeling): ONBEKEND, niet
  opgezocht.
- De intracommunautaire verwerving (rubriek 4b) en de bijbehorende rijen `INKOOP-EU-GOED-*`: buiten
  deze opdracht.
- De 0%-post voor uitvoer (tabel II, onderdeel a, post 2) en de visserijposten: buiten deze opdracht.
