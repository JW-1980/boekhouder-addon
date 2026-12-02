# CONCLUSIE-WET — de 2020-2025-rijen van de btw-codetabel tegen de wet

**Vraag.** Welke codes uit de rijen met `geldig_van` 2020-01-01 in `data/btw/btw-codes-2026.csv`
kloppen wettelijk, welke niet, en wat ontbreekt?

**Peildata.** 1 januari 2020, 2021, 2022, 2023, 2024 en 2025.

**Methode.** Alleen geconsolideerde wetteksten van `wetten.overheid.nl`, opgevraagd per
toestandsdatum (URL-vorm `https://wetten.overheid.nl/<BWBR>/<datum>`), ingelezen op 1 november 2026.
Voor elke peildatum is de versie genomen die op die dag gold (de bron vermeldt zelf "Geldend van …
t/m …"). Artikelteksten zijn tussen de toestanden vergeleken met een SHA-256 over de volledig
uitgelezen artikeltekst; waar de hash verschilt, is de tekst naast elkaar gelegd. Het Staatsblad is
niet apart geraadpleegd; een inwerkingtredingsdatum volgt uit de versiegrens van de bron.

**Beperking vooraf.** Deze conclusie dekt de vijf onderwerpen van de opdracht: tarieven, KOR,
margeregeling, verleggingsregeling en ICP/0%. Rijen die daar buiten vallen zijn als "niet getoetst"
gemarkeerd. Er is niets in `data/`, in code of in `VOORTGANG.md` gewijzigd; alle bevindingen staan op
`REPORTED`.

De vijf deelonderzoeken staan in:

- [`WET-TARIEVEN.md`](WET-TARIEVEN.md)
- [`WET-KOR.md`](WET-KOR.md)
- [`WET-MARGEREGELING.md`](WET-MARGEREGELING.md)
- [`WET-VERLEGGING.md`](WET-VERLEGGING.md)
- [`WET-ICP.md`](WET-ICP.md)

## 1. De vijf uitkomsten in één alinea per onderwerp

1. **Tarieven.** Het algemene tarief is 21% (art. 9 lid 1) en het verlaagde tarief 9% (art. 9 lid 2
   onderdeel a jo. tabel I) op alle zes peildata. De tekst van artikel 9 is in alle onderzochte
   versies identiek. De verhoging van 6% naar 9% dateert van **1 januari 2019** (de toestand
   2018-01-01 zegt 6%, de toestand 2019-01-01 zegt 9%) en valt dus vóór deze periode. Tabel I is in
   2020-2025 op één punt inhoudelijk gewijzigd: de agrarische posten **2, 3, 4 en 40 tot en met 47
   zijn per 1 januari 2025 vervallen** (in de toestand 2025-01-01 staat "[Red: vervallen;]"); post 29,
   post 30 en heel onderdeel b (waaronder post 8, 11, 14, 19 en 20) zijn ongewijzigd. Logies
   (onderdeel b, post 11) bleef in die jaren onder het verlaagde tarief vallen.
2. **KOR.** Tot en met 31 december 2024 staat de regeling in **artikel 25**; vanaf 1 januari 2025 in
   **artikel 25a**, met artikel 25 alleen nog als definities en artikel 25b voor de meldingvrije
   variant. Let op: artikel 25 is per 1 januari 2020 zélf al veranderd — van een *vermindering* van de
   verschuldigde belasting (waarbij voorbelasting wél werd afgetrokken) naar een *vrijstelling* op
   keuze bij een omzet van ten hoogste € 20.000. In de hele periode 2020-2025 geldt daarom: **geen
   recht op aftrek van voorbelasting** (art. 25 lid 4 respectievelijk art. 25a lid 4); de btw op
   inkopen is kostprijs. Nieuw in 2025 is dat de ontheffing van administratieve verplichtingen niet
   meer bij de vrijstelling van art. 25a hoort, maar alleen bij de meldingvrije variant van art. 25b
   lid 2.
3. **Margeregeling.** Art. 28b tot en met 28i zijn **niet** in alle jaren ongewijzigd: art. 28d tot en
   met 28i zijn gelijk, maar art. 28b lid 2 onderdeel c verwijst vanaf 2025 naar artikel 25a in plaats
   van artikel 25, en **art. 28c lid 1 is per 1 januari 2025 herschreven** (niet langer "post 29,
   onderdeel b", maar "indien post 29 niet van toepassing is", met een ruimere kring van leveranciers).
   De verwijzing naar tabel I, onderdeel a, post 29 staat in art. 28c; post 29 en post 30 zelf zijn in
   2020-2025 ongewijzigd. Art. 28f lid 1 bevat de keuze per levering, art. 28h lid 2 het verbod om de
   btw afzonderlijk op de factuur te vermelden, en art. 35a lid 1 onderdeel p de verplichte vermelding
   van de bijzondere regeling — alle drie in de hele periode gelijk.
4. **Verleggingsregeling.** Art. 24b van het Uitvoeringsbesluit is van 2018 tot en met 2025 volledig
   gelijk. Art. 24ba lid 1 is vanaf 1 januari 2020 gelijk aan de jaren daarna; de enige wijziging per
   1 januari 2020 is de toevoeging van **onderdeel i (gas- en elektriciteitscertificaten)**. De lijst
   van onderdeel g (mobiele telefoons, geïntegreerde schakelingen, spelcomputers, tablet pc's en
   laptops) en de drempel **€ 10.000 per levering per soort goed, exclusief btw** staan al in de
   toestand 2018-01-01 en zijn in 2020-2025 niet gewijzigd. Voor goud geldt geen bedrag maar een
   zuiverheid van ten minste 325/1000. Art. 24bb (afval en schroot) is in de hele periode gelijk.
5. **ICP en 0%.** Art. 9 lid 2 onderdeel b en tabel II, onderdeel a, post 6 zijn in alle zes jaren
   gelijk; de tekst van post 6 is in alle zeven onderzochte versies identiek. De voorwaarden staan in
   het Uitvoeringsbesluit: art. 12 lid 1 (blijken uit boeken en bescheiden) en art. 12 lid 2 onderdeel
   a onder 2°, dat **drie cumulatieve voorwaarden** kent — (1) het btw-identificatienummer van de
   afnemer, toegekend door een andere lidstaat dan die van vertrek, (2) voldoen aan de ICP-opgaafplicht
   van art. 37a, en (3) op die opgaaf de gegevens van art. 37a lid 2 vermelden. Voorwaarden (2) en (3)
   zijn per **1 januari 2020** toegevoegd; daarna is art. 12 niet meer gewijzigd.

## 2. Oordeel per 2020-2025-rij

| Code (`geldig_van` 2020-01-01) | Onderwerp | Oordeel | Toelichting |
|---|---|---|---|
| `HOOG-21` | tarieven | **klopt** | 21% = art. 9 lid 1, ongewijzigd in alle zes jaren |
| `LAAG-09` | tarieven | **klopt** | 9% = art. 9 lid 2 onderdeel a jo. tabel I, ongewijzigd |
| `LAAG-SPORT-09` | tarieven | **klopt** | tabel I onderdeel b post 3 en post 14 onderdeel f bestaan ongewijzigd in 2020-2025 |
| `LAAG-SCHOONMAAK-09` | tarieven | **klopt** | tabel I onderdeel b post 20 bestaat ongewijzigd in 2020-2025 |
| `VRIJ-ONDERWIJS` | buiten de vijf onderwerpen | **klopt (indicatief)** | art. 11 lid 1 onderdeel o bestaat; art. 11 is in 2020-2024 identiek en wijzigde in 2025 alleen in lid 1 onderdeel b onder 5° (verwijzing naar art. 25a) |
| `VRIJ-FIN` | buiten de vijf onderwerpen | **klopt (indicatief)** | art. 11 lid 1 onderdelen i, j en k zijn de financiële vrijstellingen; zelfde beperking als hierboven |
| `VRIJ-LEVERING-ONROEREND` | buiten de vijf onderwerpen | **klopt (indicatief)** | art. 11 lid 1 onderdeel a; zelfde beperking |
| `VRIJ-VERHUUR-ONROEREND` | buiten de vijf onderwerpen | **klopt (indicatief)** | art. 11 lid 1 onderdeel b; zelfde beperking |
| `INKOOP-21` | buiten de vijf onderwerpen | **klopt** | art. 15 lid 1 onderdeel a is in 2020-2025 ongewijzigd; de wijzigingen in art. 15 zitten in lid 2 en in een nieuw lid 5 (beperking aftrek horeca) |
| `INKOOP-09` | buiten de vijf onderwerpen | **klopt** | idem |
| `NUL-ICP-GOED` | ICP en 0% | **tarief en basisregel kloppen; voorwaarden onvolledig** | art. 9 lid 2 b en tabel II a post 6 juist, maar het Uitvoeringsbesluit art. 12 lid 2 wordt niet genoemd en de notitie noemt alleen het nummer van de afnemer (bevinding I1 en I2) |
| `NUL-EXPORT` | buiten de vijf onderwerpen | **niet getoetst** | tabel II onderdeel a post 2 is niet onderzocht |
| `VERLEGD-NL` | verleggingsregeling | **klopt** | art. 12 lid 5 jo. art. 24b lid 5, 24ba lid 1 en 24bb; de opsomming in de notitie dekt de wettelijke gevallen en de drempel van € 10.000 is juist weergegeven |
| `INKOOP-VERLEGD-NL-21` | verleggingsregeling | **klopt** | idem, met de juiste aftrektitel (art. 15 lid 1 onderdeel c onder 2°) |
| `INKOOP-VERLEGD-NL-09` | verleggingsregeling | **toereikend, niet volledig** | noemt alleen art. 24b lid 5; voor 9% is dat in de praktijk de enige grondslag, maar art. 24ba lid 1 en art. 24bb ontbreken (bevinding V3) |
| `INKOOP-KOR` | KOR | **klopt niet voor 2020-2024; klopt voor 2025** | basisregel "art. 25a lid 4" bestaat pas vanaf 1-1-2025; voor 2020-2024 is art. 25 lid 4 de grondslag (bevinding K1) |
| `INKOOP-EU-GOED-21` | buiten de vijf onderwerpen | **niet getoetst** | art. 1 onderdeel b en 17b-17d zijn niet onderzocht |
| `INKOOP-EU-GOED-09` | buiten de vijf onderwerpen | **niet getoetst** | idem |
| `INKOOP-EU-DIENST-21` | buiten de vijf onderwerpen | **niet getoetst** | art. 6 lid 1 en art. 12 lid 2/3 zijn niet volledig getoetst; art. 12 is in 2020-2025 wel ongewijzigd |
| `INKOOP-EU-DIENST-09` | buiten de vijf onderwerpen | **niet getoetst** | idem |
| `INKOOP-NIETEU-DIENST-21` | buiten de vijf onderwerpen | **niet getoetst** | idem |
| `INKOOP-NIETEU-DIENST-09` | buiten de vijf onderwerpen | **niet getoetst** | idem |
| `INKOOP-EU-ONROEREND-21` | buiten de vijf onderwerpen | **niet getoetst** | art. 6b en art. 13 lid 1 onderdeel a zijn niet onderzocht |
| `INKOOP-VRIJGESTELD` | buiten de vijf onderwerpen | **niet getoetst** | art. 11 lid 1 is ongewijzigd, maar de rij noemt geen specifiek onderdeel |

## 3. Codes die wettelijk niet kloppen

| Code | Wat er niet klopt | Grondslag |
|---|---|---|
| `INKOOP-KOR` (2020-2025) | basisregel verwijst voor vijf van de zes jaren naar een artikel dat nog niet bestond: art. 25a lid 4 in plaats van art. 25 lid 4 | `…/BWBR0002629/2024-01-01` (geen art. 25a) tegenover `…/BWBR0002629/2025-01-01` (art. 25a) |

## 4. Codes die onvolledig zijn (wel juist, niet volledig)

| Code | Wat ontbreekt |
|---|---|
| `NUL-ICP-GOED` (2020-2025) | de voorwaarden van het Uitvoeringsbesluit art. 12 lid 1 en lid 2 onderdeel a onder 2°: btw-identificatienummer uit een andere lidstaat, ICP-opgaaf en de gegevens van art. 37a lid 2. Ook de term "btw-nummer" is niet de wettelijke term. |
| `INKOOP-VERLEGD-NL-09` (2020-2025) | art. 24ba lid 1 en art. 24bb als verleggingsgevallen (voor 9% in de praktijk niet nodig). |

## 5. Wat ontbreekt: geen 2020-2025-rij

Deze codes bestaan wel, maar alleen vanaf 2026-01-01, terwijl de wettelijke grondslag in 2020-2025
bestond:

| Code | Wettelijke grondslag 2020-2024 | Wettelijke grondslag 2025 | Ernst |
|---|---|---|---|
| `KOR-VRIJ` | art. 25 lid 1 (vrijstelling op keuze) | art. 25a lid 1 | HIGH |
| `MARGE-21` | art. 28b lid 1 en lid 2 jo. art. 9 lid 1 | idem | HIGH |
| `MARGE-09` | art. 28b lid 1 en lid 2 jo. art. 9 lid 2 onderdeel a jo. tabel I | idem | HIGH |
| `NUL-ICP-DIENST` | art. 6 lid 1 | idem | MEDIUM |
| `LAAG-BOUW-09` | art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 8 en 19 | idem | MEDIUM |

## 6. Wat de rijen zelf al goed doen

- Alle 2020-2025-rijen dragen de status `te-valideren` en de meeste notities zeggen expliciet dat de
  rubriek over 2020-2023 ONBEKEND is (O23). Dat is een juiste en eerlijke weergave: de wettekst is
  geen aangifteformat, en de rubriekvraag is met deze verificatie niet opgelost.
- De notitie bij `HOOG-21` ("OA-04: tarief en wettekst 2020-2025 ongewijzigd") is met de bronnen
  bevestigd: artikel 9 is in alle zeven onderzochte versies identiek.
- De notitie bij `MARGE-09` over post 29 onderdeel b en post 30 is juridisch juist, ook na de
  herschrijving van art. 28c per 2025.
- De notitie bij `VERLEGD-NL` geeft de gevallen en de drempel van art. 24ba correct weer.

## 7. Bronnen (alles `wetten.overheid.nl`, ingelezen 1 november 2026)

Wet op de omzetbelasting 1968 (BWBR0002629): toestanden 2018-01-01, 2019-01-01, 2020-01-01,
2021-07-01, 2022-01-01, 2022-07-01, 2023-01-01, 2024-01-01 en 2025-01-01.

Uitvoeringsbesluit omzetbelasting 1968 (BWBR0002633): toestanden 2018-01-01, 2019-01-01, 2020-01-01,
2021-01-01, 2021-07-01, 2022-01-01, 2022-04-01, 2022-08-01, 2023-01-01 en 2025-01-01.

Uitvoeringsbeschikking omzetbelasting 1968 (BWBR0002634): toestand 2021-01-01, alleen gebruikt om
vast te stellen dat daarin geen tijdelijke voorziening voor mondkapjes staat.

## 8. Wat deze verificatie niet vaststelt

- De rubriekindeling van de btw-aangifte per jaar (O23) — geen wettekst.
- Welke wetten de wijzigingen precies hebben aangebracht (Staatsbladnummers): niet opgezocht; de
  inwerkingtredingsdatum volgt uit de versiegrens van de geconsolideerde tekst.
- Het overgangsrecht (onder meer bij de KOR per 2020 en per 2025) en de ministeriële regelingen op
  grond van art. 25b lid 1, art. 28d, art. 28i, art. 24b lid 8 en art. 37a lid 3.
- Rijen en onderwerpen buiten de vijf onderwerpen van de opdracht, zoals de intracommunautaire
  verwerving (4b), invoer, herziening en de vrijstellingsrijen voor zorg en sport.
