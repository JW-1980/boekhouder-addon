# Wet OB 1968 — tabel I onderdeel b post 8 en art. 11 lid 1 onderdeel j (toestanden 2020-01-01 en 2025-01-01)

**Geraadpleegd:** 5 november 2026. **Doel:** de twee bronnen naslaan die in
[`CONCLUSIE.md`](CONCLUSIE.md) §5 nog ontbraken voor `INKOOP-VERLEGD-NL-09` en `VRIJ-FIN`, en de tekst vastleggen
zodat een latere statuswissel niet op een aanname rust.

**Wat dit document niet doet.** Het wijzigt **geen** rij in `data/btw/btw-codes-2026.csv` en **geen** status. De
opdracht van 5-11-2026 sloot statuswijzigingen uit; de statuswissel zelf volgt de werkwijze van
[`docs/BTW-CODES-VERIFICATIE.md`](../../BTW-CODES-VERIFICATIE.md) stap 6 en 7 en vraagt bovendien een naschrift in de twee
rapporten per code.

## 1. Bron

| | |
|---|---|
| Uitgever | Ministerie van Justitie en Veiligheid / KOOP, namens de Staat der Nederlanden |
| Document | Wet op de omzetbelasting 1968 (BWBR0002629) |
| Toestand 2020 | `https://wetten.overheid.nl/BWBR0002629/2020-01-01` — "Geldend van 01-01-2020 t/m 30-06-2021" |
| Toestand 2025 | `https://wetten.overheid.nl/BWBR0002629/2025-01-01` |
| Gelezen vorm | de officiële BWB-XML uit de repository van de officiële bekendmakingen: `https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002629/2020-01-01_0/xml/BWBR0002629_2020-01-01_0.xml` en `…/2025-01-01_0/xml/BWBR0002629_2025-01-01_0.xml` |
| Geraadpleegd | 5 november 2026, met `Invoke-WebRequest` en daarna `Get-FileHash -Algorithm SHA256` |
| SHA-256 (2020-01-01) | `adc58651b15c9ce861712b343dd0dcd456c87e3d9f3e270a0a86779d60a44d60` (977.454 bytes) |
| SHA-256 (2025-01-01) | `4f165805397f3a0cf0a6c95fc25a6a3deee199759916637078dd75a45c5f49c0` (1.230.964 bytes) |

Voor de controle van de tussenliggende toestanden (§2.5) en van art. 15 lid 2 onderdeel c (§2.4) zijn dezelfde BWB-XML-bestanden
gelezen van `https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002629/<datum>_0/xml/BWBR0002629_<datum>_0.xml`
(de uitgever is dezelfde; de leesbare vorm staat op `https://wetten.overheid.nl/BWBR0002629/<datum>`):

| Toestand | SHA-256 van het gelezen XML-bestand |
|---|---|
| 2021-07-01 | `14e98eb0f4e5e31a8885e33964a2ce2bca0ff1b0960c756c9918c27ee64cd84f` (1.137.847 bytes) |
| 2022-01-01 | `e717524aaa3b1893cb03c545514bfa55a0ce5bc39c14fc0c62ecd34bd2a0d2f9` (1.138.785 bytes) |
| 2023-01-01 | `1379b209d29c1652e5b8b284abb32dee7494bc68fe2cb7b67b3634c834d17f89` (1.142.108 bytes) |
| 2024-01-01 | `3393b0e05989f9ce03f8e94eea56c6bd2abb48bd2b7c548906aef1b53f20a1ac` (1.180.232 bytes) |
| 2026-01-01 | `5df2c7156afdfc828f078a2768d12323532c55d54afe49124e1ad4f39f4c5913` (1.244.057 bytes) |

De toestand 2021-01-01 is niet gebruikt: dat gedownloade bestand was leeg (0 bytes) en telt dus niet mee. De tekst die
van 2020-01-01 tot en met 2021-06-30 gold, is die van de toestand 2020-01-01 (zie de regel "Geldend van 01-01-2020 t/m
30-06-2021" hierboven).

De hash is van het gedownloade XML-bestand zoals het op 5-11-2026 is opgehaald; wie het bestand opnieuw ophaalt en
dezelfde hash vindt, heeft dezelfde tekst.

## 2. De citaten, letterlijk

### 2.1 Art. 9 lid 2 onderdeel a — het verlaagde tarief (beide toestanden gelijk)

> "Artikel 9 1 De belasting bedraagt 21 percent. 2 In afwijking van het eerste lid bedraagt de belasting: a. 9 percent
> voor leveringen van goederen en diensten, genoemd in de bij deze wet behorende tabel I;"

Letterlijk in de toestand 2020-01-01 en in de toestand 2025-01-01.

### 2.2 Tabel I, onderdeel b, post 8 — schilderen en stukadoren van woningen (beide toestanden gelijk)

> "8. het schilderen en stukadoren van woningen na meer dan twee jaren na het tijdstip van eerste ingebruikneming;"

Deze post staat in de tabel onder **onderdeel b** (diensten), tussen post b 7 (kappers) en post b 9 (personenvervoer).
De tekst is in de toestand 2020-01-01 en in de toestand 2025-01-01 **woordelijk gelijk**. Daarmee is de wettelijke
grondslag van `INKOOP-VERLEGD-NL-09` (9%, tabel I onderdeel b post 8) voor de twee gecontroleerde toestanden bevestigd.

### 2.3 Art. 11 lid 1 onderdeel j — financiële diensten (beide toestanden gelijk)

> "j. de volgende diensten: 1°. het verlenen van en de bemiddeling inzake krediet; 2°. de handelingen, bemiddeling
> daaronder begrepen, betreffende giro- en rekeningcourantverkeer, deposito's, betalingen, overmakingen,
> schuldvorderingen, cheques en andere handelspapieren, met uitzondering van de invordering van schuldvorderingen;
> 3°. het aangaan van en het bemiddelen bij borgtochten en andere zekerheids- en garantieverbintenissen;"

Letterlijk in de toestand 2020-01-01 en in de toestand 2025-01-01. Onderdeel i (deviezen, effecten, beheer van
beleggingsfondsen) en onderdeel k (verzekering en herverzekering) staan er onmiddellijk voor en na; de basisregel van
`VRIJ-FIN` noemt alle drie de onderdelen, en die driedeling is dus in beide toestanden gelijk.

### 2.4 Art. 15 lid 2 onderdeel c — de aftrekuitzondering voor financiële diensten (alle zeven toestanden gelijk)

> "2 De ondernemer brengt eveneens in aftrek de belasting, bedoeld in het eerste lid, voorzover de goederen en diensten
> door de ondernemer worden gebruikt voor: … c. handelingen als bedoeld in de artikelen 11, eerste lid, onderdelen i, j
> en k , mits de ontvanger buiten de Unie gevestigd is of wanneer de handelingen rechtstreeks samenhangen met goederen die
> bestemd zijn om te worden uitgevoerd uit de Unie."

Dit is het letterlijke citaat van onderdeel c, gelezen in de toestanden 2020-01-01 en 2025-01-01 en woordelijk gelijk
in 2021-07-01, 2022-01-01, 2023-01-01, 2024-01-01 en 2026-01-01. De uitzondering heeft twee delen: (1) de ontvanger is
buiten de Unie gevestigd, of (2) de handelingen hangen rechtstreeks samen met goederen die bestemd zijn om uit de Unie
te worden uitgevoerd. Alleen deel (1) was eerder in de rijtekst en het rapport genoemd; het uitvoer-deel (2) hoort er
evenzeer bij.

**Let op.** Lid 2 als geheel is niet in alle toestanden gelijk: de tekst verschilt tussen 2022-01-01 en 2023-01-01
(waarin precies, is niet uitgezocht) en tussen 2024-01-01 en 2025-01-01 (onderdeel a noemt dan "andere handelingen dan
die zijn vrijgesteld krachtens artikel 284 van de BTW-richtlijn 2006" en onderdeel b noemt "g bis"). Onderdeel c, dat voor
`VRIJ-FIN` telt, is in alle zeven toestanden woordelijk gelijk; de wijzigingen elders in het lid raken de rij niet.

### 2.5 De tussenliggende toestanden (R-5 van de review)

Voor art. 11 lid 1 onderdelen i, j en k en voor tabel I onderdeel b post 8 is de tekst uit de BWB-XML van elk van de
toestanden 2020-01-01, 2021-07-01, 2022-01-01, 2023-01-01, 2024-01-01, 2025-01-01 en 2026-01-01 uitgelezen
(artikeltekst zonder opmaak, witruimte genormaliseerd) en vergeleken: de tekst van art. 11 lid 1 onderdelen i tot en met
k is in alle zeven toestanden **identiek**, en de regel "8. het schilderen en stukadoren van woningen na meer dan twee
jaren na het tijdstip van eerste ingebruikneming;" in tabel I onderdeel b ook. De vergelijking is gedaan op de
bestanden met de SHA-256 uit §1.

## 3. Wat dit betekent voor de twee rijen

| Code | Wat met deze bron is afgedekt | Wat nog open is |
|---|---|---|
| `INKOOP-VERLEGD-NL-09` (rij 2020-01-01 t/m 2025-12-31) | Tarief 9% (art. 9 lid 2 onderdeel a) en de post zelf (tabel I onderdeel b post 8) zijn in 2020-01-01 en 2025-01-01 gelijk; de rubriek 2020-2023 is met [`RUBRIEKEN-2020.md`](RUBRIEKEN-2020.md) … [`RUBRIEKEN-2023.md`](RUBRIEKEN-2023.md) gestaafd (O23 gesloten) | Niets voor deze rij: op 5-11-2026 op `geverifieerd` gezet |
| `VRIJ-FIN` (rij 2020-01-01 t/m 2025-12-31) | De basisregel art. 11 lid 1 onderdeel j is in 2020-01-01 en 2025-01-01 gelijk; de rubriek 2020-2023 is gestaafd (O23 gesloten) | Niets voor deze rij: op 5-11-2026 op `geverifieerd` gezet. De hoofdregel `nee` (voorbelasting niet aftrekbaar) staat in de rij; de uitzondering van art. 15 lid 2 onderdeel c (ontvanger buiten de Unie of rechtstreekse samenhang met uitvoer uit de Unie, §2.4) is in 2020-2026 gelijk gebleven en hoort bij de pro-rata (F-1), niet bij de velden van deze rij |

Beide rijen staan sinds 5-11-2026 op `geverifieerd`; de grond "de bron is niet gevonden" geldt voor deze
twee punten niet meer.

## 4. Zekerheid

**HOOG** voor de vier citaten (§2.2 tot en met §2.4 en art. 9): zij zijn letterlijk in de officiële wettekst gelezen, in
twee teksttoestanden (2020-01-01 en 2025-01-01) en voor art. 11 lid 1 i-k, tabel I b post 8 en art. 15 lid 2 onderdeel c
vergeleken met vijf tussenliggende en latere toestanden (§2.5), met het SHA-256 van elk gelezen bestand. **Niet
vergeleken:** de toestand 2021-01-01 (leeg bestand) en de kalenderdagen tussen de genoemde toestanden anders dan via de
geldigheidsperiode van de toestanden zelf.

## 5. Bevindingen (rapportformat `CLAUDE.md` §8.4)

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| W-1 | De bron voor `INKOOP-VERLEGD-NL-09` (tabel I onderdeel b post 8) is in de toestanden 2020-01-01 en 2025-01-01 gevonden en gelijk | §2.2, met SHA-256 per bestand | Het open punt N-1 uit [`INKOOP-VERLEGD-NL-09.md`](../INKOOP-VERLEGD-NL-09.md) is daarmee weg | INFORMATIONAL | RESOLVED | Statuswissel uitgevoerd op 5-11-2026, met een naschrift in het rapport per code |
| W-2 | De bron voor `VRIJ-FIN` (art. 11 lid 1 onderdeel j) is in dezelfde twee toestanden gevonden en gelijk; ook de uitzondering van art. 15 lid 2 onderdeel c is letterlijk vastgelegd | §2.3, §2.4 | Het open punt over onderdeel j is weg; F-1 (aftrekuitzondering: ontvanger buiten de Unie of samenhang met uitvoer) raakt de pro-rata, niet de velden van de rij | INFORMATIONAL | RESOLVED | Statuswissel uitgevoerd op 5-11-2026, met een naschrift in het rapport per code |
