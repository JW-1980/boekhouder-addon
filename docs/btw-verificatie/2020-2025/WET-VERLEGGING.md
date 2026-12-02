# WET-VERLEGGING — de verleggingsregeling op 1 januari 2020 tot en met 2025

**Doel.** Vastleggen wat de wet op 1 januari van elk jaar 2020-2025 zei over de gevallen waarin de
btw naar de afnemer wordt verlegd, in het bijzonder de artikelen 24b en 24ba van het Uitvoeringsbesluit
omzetbelasting 1968, en of de 2020-2025-rijen in `data/btw/btw-codes-2026.csv` daarmee kloppen.

**Methode.** Geconsolideerde wetteksten van `wetten.overheid.nl`, per toestandsdatum, ingelezen op
1 november 2026. Elk artikel is tussen de toestanden vergeleken met een SHA-256 over de volledig
uitgelezen artikeltekst; alleen waar de hash verschilt, is de tekst naast elkaar gelegd. Het
Staatsblad is niet apart geraadpleegd; de inwerkingtredingsdatum volgt uit de versiegrens van de
bron.

**Bronnen.**

- Wet op de omzetbelasting 1968 (BWBR0002629) — de delegatiebepaling: artikel 12, vijfde lid.
- Uitvoeringsbesluit omzetbelasting 1968 (BWBR0002633) — de gevallen: artikelen 24b, 24ba en 24bb.

| Toestand-URL | Geldend volgens de bron | Gebruikt voor |
|---|---|---|
| `https://wetten.overheid.nl/BWBR0002633/2018-01-01` | 01-01-2018 t/m 31-12-2018 | achtergrond |
| `https://wetten.overheid.nl/BWBR0002633/2019-01-01` | 01-01-2019 t/m 31-12-2019 | achtergrond |
| `https://wetten.overheid.nl/BWBR0002633/2020-01-01` | 01-01-2020 t/m 31-12-2020 | 1-1-2020 |
| `https://wetten.overheid.nl/BWBR0002633/2021-01-01` | 01-01-2021 t/m 30-06-2021 | 1-1-2021 |
| `https://wetten.overheid.nl/BWBR0002633/2021-07-01` | 01-07-2021 t/m 31-12-2021 | tussentijdse controle 2021 |
| `https://wetten.overheid.nl/BWBR0002633/2022-01-01` | 01-01-2022 t/m 31-03-2022 | 1-1-2022 |
| `https://wetten.overheid.nl/BWBR0002633/2022-04-01` | 01-04-2022 t/m 31-07-2022 | tussentijdse controle 2022 |
| `https://wetten.overheid.nl/BWBR0002633/2022-08-01` | 01-08-2022 t/m 31-12-2022 | tussentijdse controle 2022 |
| `https://wetten.overheid.nl/BWBR0002633/2023-01-01` | 01-01-2023 t/m 31-12-2024 | 1-1-2023 **en** 1-1-2024 |
| `https://wetten.overheid.nl/BWBR0002633/2025-01-01` | 01-01-2025 t/m 31-12-2025 | 1-1-2025 |

In de tabellen hieronder staat `…` voor `https://wetten.overheid.nl`.

## 1. De grondslag in de wet

Artikel 12, vijfde lid, van de Wet OB 1968 luidt in alle toestanden 2020-2025 (de tekst van artikel 12
is in die periode niet gewijzigd):

> **5** In bij algemene maatregel van bestuur aan te wijzen gevallen wordt onder bij of krachtens deze
> maatregel te stellen regelen de belasting, ten einde voor de inning daarvan meer waarborgen te
> scheppen, geheven van degene aan wie de levering wordt verricht of de dienst wordt verleend.

De gevallen staan dus niet in de wet maar in het Uitvoeringsbesluit. Dat is de reden dat een
basisregel die alleen naar artikel 12, vijfde lid, verwijst onvolledig is.

## 2. Artikel 24b — onderaanneming (en ter beschikking gestelde werknemers)

De tekst is in **alle** onderzochte toestanden identiek, van 2018-01-01 tot en met 2025-01-01. Kern:

> **1** Dit artikel verstaat onder: a. werknemer, dienstbetrekking en inhoudingsplichtige […];
> b. aannemer: degene, die zich jegens een ander, de opdrachtgever, verbindt om buiten
> dienstbetrekking tegen een te betalen prijs een werk van stoffelijke aard uit te voeren dat
> betrekking heeft op onroerende zaken of schepen als bedoeld in Bijlage I, deel II, hoofdstuk 89
> […] (PbEG 1987, L 256); c. onderaannemer: degene, die zich jegens een aannemer verbindt om buiten
> dienstbetrekking tegen een te betalen prijs het in onderdeel b bedoelde werk geheel of
> gedeeltelijk uit te voeren.
> **5** Als gevallen als zijn bedoeld in artikel 12, vijfde lid, van de wet worden aangewezen de
> gevallen waarin: a. een onderaannemer een in het eerste lid, onderdeel b, bedoeld werk geheel of
> gedeeltelijk uitvoert; b. een werknemer met instandhouding van de dienstbetrekking tot zijn
> inhoudingsplichtige ter beschikking is gesteld van een derde om werkzaam te zijn bij de uitvoering
> van een in het eerste lid, onderdeel b, bedoeld werk.
> **6** Indien het vijfde lid van toepassing is, dient op de uit te reiken factuur te worden vermeld:
> btw verlegd.
> **7** De voorgaande leden zijn niet van toepassing: 1°. indien een werk dat betrekking heeft op
> onroerende zaken of schepen […] geheel of grotendeels wordt verricht op de plaats, waar de
> onderneming van de onderaannemer is gevestigd, of 2°. indien de uitvoering van een werk waartoe een
> onderaannemer zich jegens de aannemer heeft verbonden ondergeschikt is aan een tussen hen gesloten
> overeenkomst van koop en verkoop van een bestaande zaak.
> **8** Bij ministeriële regeling kunnen nadere regels worden gegeven inzake de toepassing van dit
> artikel.

Er is in 2020-2025 **geen** wijziging in de gevallen (lid 5), de factuurvermelding (lid 6) of de
uitzonderingen (lid 7).

## 3. Artikel 24ba — de overige gevallen, met de drempel van € 10.000

De tekst is gelijk in de toestanden 2020-01-01 tot en met 2025-01-01. Lid 1 wijst als gevallen aan:

| Onderdeel | Geval | Drempel |
|---|---|---|
| a | levering van een onroerende zaak of een recht waaraan deze is onderworpen met toepassing van artikel 11, eerste lid, onderdeel a, 2° (de keuze voor een belaste levering) | geen |
| b | levering van **goud** of een halffabrikaat met een zuiverheid van ten minste **325/1000** aan een ondernemer | geen bedrag; wel de zuiverheidsdrempel |
| c | levering van beleggingsgoud met toepassing van het keuzerecht van artikel 28l | geen |
| d | levering van een in zekerheid gegeven roerende of onroerende zaak (of recht) aan een ondernemer tot executie van die zekerheid | geen |
| e | levering van een onroerende zaak (of recht) aan een ondernemer op grond van een executoriale titel door de executieschuldenaar | geen |
| f | overdracht aan een ondernemer van broeikasgasemissierechten als bedoeld in artikel 3 van Richtlijn 2003/87/EG, alsmede andere eenheden | geen |
| g | levering van een van de volgende goederensoorten aan een ondernemer **voor een totaalbedrag van € 10.000 of meer per levering per soort goed, de omzetbelasting niet daaronder begrepen**: 1°. mobiele telefoons; 2°. geïntegreerde schakelingen (microprocessoren en centrale verwerkingseenheden, vóór inbouw); 3°. spelcomputers; 4°. tablet pc's; 5°. laptops | **€ 10.000 per levering per soort goed, exclusief btw** |
| h | een telecommunicatiedienst als bedoeld in artikel 2a, eerste lid, onderdeel r, voor zover de dienst in Nederland plaatsvindt tussen ondernemers die deze diensten verrichten | geen |
| i | levering van **gas- en elektriciteitscertificaten** aan een ondernemer | geen |

Lid 2 verklaart artikel 24b, zesde en achtste lid, van overeenkomstige toepassing: dus ook hier de
factuurvermelding "btw verlegd" en de mogelijkheid van nadere regels bij ministeriële regeling.

**Wat in 2020 veranderde.** In de toestanden 2018-01-01 en 2019-01-01 ontbrak onderdeel i; de
leveringen van gas- en elektriciteitscertificaten zijn dus per 1 januari 2020 toegevoegd. Alle andere
onderdelen — inclusief de lijst van onderdeel g met tablet pc's en laptops en de drempel van
€ 10.000 per levering per soort goed — stonden al in de toestand 2018-01-01 en zijn in 2020-2025
gelijk gebleven.

## 4. Artikel 24bb — afval en oude materialen

De tekst is in alle onderzochte toestanden identiek (2018-01-01 tot en met 2025-01-01): levering aan
een ondernemer van oude materialen, industrieel en niet-industrieel afval, afval voor hergebruik,
gedeeltelijk verwerkt afval, schroot en de in de onderdelen a tot en met f genoemde resten en
materialen. Lid 2 verklaart artikel 24b, zesde en achtste lid, van overeenkomstige toepassing; lid 3
sluit de toepassing uit bij levering door een wederverkoper met toepassing van artikel 28b.

## 5. Per jaar

| Peildatum | Artikel | Tekst in het kort | Bron (toestandsdatum, geldend t/m) | Klopt de CSV-regel? |
|---|---|---|---|---|
| 1-1-2020 | UB art. 24b lid 5-8; art. 24ba lid 1 a-i en lid 2; art. 24bb; Wet OB art. 12 lid 5 | onderaanneming; onroerende zaak met keuze; goud ≥ 325/1000; executie; emissierechten; telefoons/chips/consoles/tablets/laptops ≥ € 10.000 per levering per soort; telecommunicatie; **gas- en elektriciteitscertificaten**; afval; factuur "btw verlegd" | `…/BWBR0002633/2020-01-01` (t/m 31-12-2020) | **ja** — de rij `VERLEGD-NL` (2020-2025) noemt precies deze gevallen en de drempel van € 10.000 per levering per soort |
| 1-1-2021 | idem | ongewijzigd | `…/BWBR0002633/2021-01-01` (t/m 30-06-2021) en `…/BWBR0002633/2021-07-01` | **ja** |
| 1-1-2022 | idem | ongewijzigd | `…/BWBR0002633/2022-01-01`, `…/2022-04-01` en `…/2022-08-01` | **ja** |
| 1-1-2023 | idem | ongewijzigd | `…/BWBR0002633/2023-01-01` (t/m 31-12-2024) | **ja** |
| 1-1-2024 | idem | ongewijzigd; de versie van 01-01-2023 loopt door tot en met 31-12-2024 | `…/BWBR0002633/2023-01-01` | **ja** |
| 1-1-2025 | idem | ongewijzigd | `…/BWBR0002633/2025-01-01` (t/m 31-12-2025) | **ja** |

## 6. Beoordeling van de bestaande rijen

| Rij (met `geldig_van`) | Basisregel in de CSV | Beoordeling |
|---|---|---|
| `VERLEGD-NL` 2020-01-01 (verkoop, rubriek 1e) | "Wet OB 1968 art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 en art. 24ba lid 1 en art. 24bb — factuur art. 35a lid 1 onderdeel d en m" | **juist.** Alle drie de artikelen bestaan in de hele periode en de opsomming in de notitie (onderaanneming, onroerende zaak met keuze, goud, telefoons enz. vanaf € 10.000 per levering per soort, telecommunicatie, gas- en elektriciteitscertificaten, emissierechten, executieverkoop, afval en schroot) komt overeen met art. 24b lid 5, art. 24ba lid 1 en art. 24bb. Ook de factuurvermelding "btw verlegd" en het btw-id van de afnemer kloppen (art. 24b lid 6, art. 35a lid 1 onderdeel d en m). |
| `INKOOP-VERLEGD-NL-21` 2020-01-01 | zelfde artikelen, met aftrek art. 15 lid 1 onderdeel c onder 2° | **juist.** Art. 15 lid 1 onderdeel c onder 2° is in de hele periode de aftrektitel voor btw die op grond van art. 12, tweede tot en met vijfde lid, verschuldigd is geworden. |
| `INKOOP-VERLEGD-NL-09` 2020-01-01 | art. 24b lid 5 (zonder 24ba en 24bb), tarief art. 9 lid 2 onderdeel a jo. tabel I | **toereikend, niet volledig.** Voor een verlegde prestatie tegen 9% is in de praktijk de onderaanneming van art. 24b lid 5 de grondslag (bijvoorbeeld het schilderen of stukadoren van een woning ouder dan twee jaar, tabel I onderdeel b post 8). De andere gevallen van art. 24ba en 24bb leiden tot het algemene tarief. Er is dus geen onjuistheid geconstateerd, maar de rij noemt de overige verleggingsgevallen niet. |

## 7. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| V1 | De gevallen en drempels van art. 24b en 24ba zijn in 2020-2025 gelijk. De enige wijziging in de buurt is de toevoeging van gas- en elektriciteitscertificaten (art. 24ba lid 1 onderdeel i) per 1 januari 2020; die staat in de toestand 2020-01-01 en ontbreekt in 2018-01-01 en 2019-01-01. | `…/BWBR0002633/2018-01-01` en `…/2019-01-01` (zonder onderdeel i) tegenover `…/2020-01-01` (met onderdeel i); hashes van art. 24b, 24ba en 24bb zijn daarna tot en met 2025-01-01 gelijk | Geen; de 2020-2025-rijen `VERLEGD-NL`, `INKOOP-VERLEGD-NL-21` en `INKOOP-VERLEGD-NL-09` dekken de periode met één basisregel terecht af. | INFORMATIONAL | REPORTED | Geen actie nodig; de notitie bij `VERLEGD-NL` kan desgewenst "gas- en elektriciteitscertificaten vanaf 1-1-2020" vermelden. |
| V2 | De drempel van € 10.000 geldt "per levering per soort goed, de omzetbelasting niet daaronder begrepen" en de lijst omvat ook tablet pc's en laptops. Dat is in de hele periode 2020-2025 zo, en ook al in 2018. | art. 24ba lid 1 onderdeel g in `…/BWBR0002633/2020-01-01` en `…/2025-01-01` (identiek) | Geen; de notitie bij `VERLEGD-NL` geeft dit correct weer. | INFORMATIONAL | REPORTED | Geen actie nodig. |
| V3 | `INKOOP-VERLEGD-NL-09` noemt alleen art. 24b lid 5 als verleggingsgeval. | basisregel van die rij; art. 24ba lid 1 en art. 24bb in `…/BWBR0002633/2020-01-01` | Een verlegde 9%-inkoop die niet uit onderaanneming voortkomt, heeft in de rij geen dekking. In de onderzochte wetteksten is zo'n geval niet gevonden, dus de kans op een fout is klein. | LOW | REPORTED | Bij het onderhoud van de tabel overwegen art. 24ba lid 1 en art. 24bb ook bij de 9%-variant te noemen. |

## 8. Wat hier niet is getoetst

- De ministeriële regeling op grond van art. 24b lid 8 (nadere regels onderaanneming): niet
  opgezocht.
- De verleggingsregeling bij invoer (art. 23 Wet OB en de Uitvoeringsbeschikking): buiten deze
  opdracht.
- De btw-eenheid en art. 24c (fiscaal vertegenwoordiger): buiten deze opdracht.
