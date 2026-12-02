# WET-KOR — de kleineondernemersregeling op 1 januari 2020 tot en met 2025

**Doel.** Vastleggen welk artikel op 1 januari van elk jaar 2020-2025 de kleineondernemersregeling
(KOR) bevatte, wat die regeling zei, wat zij betekende voor de aftrek van voorbelasting, en of de
2020-2025-rijen in `data/btw/btw-codes-2026.csv` daarmee kloppen.

**Methode.** Geconsolideerde wetteksten van `wetten.overheid.nl`, per toestandsdatum, ingelezen op
1 november 2026. Artikelteksten zijn tussen de toestanden vergeleken (gelijke SHA-256 over de
uitgelezen artikeltekst waar de tekst identiek is). Het Staatsblad is niet apart geraadpleegd; de
inwerkingtredingsdatum volgt uit de versiegrens die de bron zelf aangeeft.

In de tabellen hieronder staat `…` voor `https://wetten.overheid.nl`.

**Bron: Wet op de omzetbelasting 1968 (BWBR0002629).**

| Toestand-URL | Geldend volgens de bron | Gebruikt voor |
|---|---|---|
| `https://wetten.overheid.nl/BWBR0002629/2019-01-01` | 01-01-2019 t/m 31-12-2019 | achtergrond: de regeling vóór 2020 |
| `https://wetten.overheid.nl/BWBR0002629/2020-01-01` | 01-01-2020 t/m 30-06-2021 | 1-1-2020 **en** 1-1-2021 |
| `https://wetten.overheid.nl/BWBR0002629/2021-07-01` | 01-07-2021 t/m 31-12-2021 | tussentijdse controle 2021 |
| `https://wetten.overheid.nl/BWBR0002629/2022-01-01` | 01-01-2022 t/m 30-06-2022 | 1-1-2022 |
| `https://wetten.overheid.nl/BWBR0002629/2022-07-01` | 01-07-2022 t/m 07-07-2022 | tussentijdse controle 2022 |
| `https://wetten.overheid.nl/BWBR0002629/2023-01-01` | 01-01-2023 t/m 31-12-2023 | 1-1-2023 |
| `https://wetten.overheid.nl/BWBR0002629/2024-01-01` | 01-01-2024 t/m 31-12-2024 | 1-1-2024 |
| `https://wetten.overheid.nl/BWBR0002629/2025-01-01` | 01-01-2025 t/m 31-12-2025 | 1-1-2025 |

## 1. Welk artikel geldt wanneer

| Periode | Artikel | Karakter van de regeling |
|---|---|---|
| t/m 31-12-2019 | **art. 25** (oude vorm) | *vermindering* van de verschuldigde belasting; voorbelasting wordt eerst afgetrokken |
| 1-1-2020 t/m 31-12-2024 | **art. 25** (nieuwe vorm) | *vrijstelling* op keuze bij een omzet van ten hoogste € 20.000; geen aftrek |
| vanaf 1-1-2025 | **art. 25** (definities) + **art. 25a** (vrijstelling) + **art. 25b** (vrijstelling zonder melding) | *vrijstelling*; geen aftrek |

Het is dus **niet** zo dat art. 25 in 2020-2024 de "oude" regeling van vóór 2020 was: art. 25 is per
1 januari 2020 zelf al ingrijpend gewijzigd (van vermindering naar vrijstelling). De nummering
verspringt pas per 1 januari 2025 naar art. 25a. Voor 2020-2024 moet daarom **art. 25** worden
geciteerd en voor 2025 **art. 25a** (met art. 25 alleen voor de definities en art. 25b voor de
vrijstelling zonder melding).

## 2. Wat de regeling zei — de tekst

### 2.1 Per 1 januari 2020 tot en met 31 december 2024: artikel 25

De tekst is in de toestanden 2020-01-01, 2021-07-01, 2022-01-01, 2022-07-01, 2023-01-01 en
2024-01-01 identiek. Kern:

> **1** Een ondernemer die in Nederland is gevestigd of aldaar een vaste inrichting heeft en van wie
> de omzet in een kalenderjaar in Nederland niet meer bedraagt dan € 20.000 kan kiezen voor
> toepassing van vrijstelling van belasting ter zake van door hem in dat en volgende kalenderjaren
> verrichte leveringen van goederen en diensten. […]
> **4** De ondernemer die de vrijstelling, bedoeld in het eerste lid, toepast, heeft geen recht op
> aftrek van belasting als bedoeld in artikel 2 en mag op de factuur op geen enkele wijze melding
> maken van omzetbelasting.
> **5** De ondernemer die de vrijstelling, bedoeld in het eerste lid, toepast, is ontheven van
> verplichtingen, opgelegd bij of krachtens de artikelen 34, 34c tot en met 35b en 37a. […]
> **6** Indien de ondernemer kiest voor de toepassing van de vrijstelling […] dient deze ondernemer
> hiervan melding te doen uiterlijk vier weken voorafgaand aan het belastingtijdvak waarin de
> vrijstelling toepassing vindt […]
> **7** De toepassing van de vrijstelling […] geldt tot wederopzegging door de ondernemer doch ten
> minste voor drie jaren na aanvang van de toepassing van de vrijstelling. […]
> **8** Bij overschrijding van de omzetdrempel, genoemd in het eerste lid, gedurende een kalenderjaar
> is de vrijstelling niet van toepassing op de levering van het goed of de dienst waardoor die
> overschrijding tot stand komt en op alle daaropvolgende leveringen van goederen en diensten. […]

Letterlijk citaat van lid 4: de wet verwijst daar naar **artikel 2** (niet naar artikel 15). De
strekking is ondubbelzinnig: geen aftrek. De keuze wordt gemaakt door een melding bij de inspecteur
(lid 6); de inspecteur kan bij voor bezwaar vatbare beschikking beslissen dat de ondernemer niet in
aanmerking komt voor de vrijstelling (laatste zin van lid 6).

### 2.2 Per 1 januari 2025: artikel 25 (definities), 25a (vrijstelling), 25b (meldingvrij)

**Artikel 25** bevat vanaf 2025 alleen nog definities:

> **1** In deze afdeling wordt verstaan onder:
> **a.** jaaromzet in Nederland: het totaal van de vergoedingen ter zake van de volgende leveringen
> van goederen en diensten verricht door een ondernemer binnen Nederland gedurende een kalenderjaar […]
> **b.** jaaromzet in de Unie: de jaaromzet in Nederland en het totaal van de vergoedingen ter zake
> van leveringen van goederen en diensten, bedoeld in artikel 288 van de BTW-richtlijn 2006 […]
> **2** In afwijking van het eerste lid, onderdeel a, wordt bij de vaststelling van de jaaromzet in
> Nederland niet in aanmerking genomen de vergoeding voor de levering van door de ondernemer in zijn
> bedrijf gebruikte onroerende zaken […] en roerende zaken waarop de ondernemer afschrijft […]

**Artikel 25a** bevat de vrijstelling:

> **1** Een ondernemer die in Nederland is gevestigd en van wie de jaaromzet in Nederland niet meer
> bedraagt dan € 20.000 kan kiezen voor toepassing van vrijstelling van belasting ter zake van door
> de ondernemer in Nederland verrichte leveringen van goederen en diensten.
> **2** Een ondernemer die in de Unie maar niet in Nederland is gevestigd kan kiezen voor toepassing
> van de vrijstelling mits tevens aan de voorwaarde is voldaan dat de jaaromzet in de Unie niet meer
> bedraagt dan € 100.000.
> **3** De vrijstelling is niet van toepassing op de levering van: a. nieuwe vervoermiddelen […];
> en b. onroerende zaken en rechten waaraan deze zijn onderworpen die de ondernemer in zijn bedrijf
> heeft gebruikt.
> **4** De ondernemer die de vrijstelling toepast, heeft geen recht op aftrek van belasting en mag op
> de factuur op geen enkele wijze melding maken van omzetbelasting.
> **5** De vrijstelling geldt voor de ondernemer die in Nederland is gevestigd, na een melding aan de
> inspecteur, vanaf het eerstvolgende belastingtijdvak dat minimaal vier weken na ontvangst van de
> melding aanvangt. […]
> **9** Een ondernemer komt niet in aanmerking voor de vrijstelling of mag deze niet langer toepassen
> indien de jaaromzet in Nederland het bedrag, genoemd in het eerste lid, overschrijdt. […]

**Artikel 25b** regelt de vrijstelling zonder melding voor de kleinste ondernemers:

> **1** Een ondernemer die in Nederland is gevestigd kan de vrijstelling toepassen zonder de melding
> te doen, bedoeld in artikel 25a, vijfde lid, indien aan de volgende voorwaarden is voldaan:
> a. de jaaromzet in Nederland bedraagt niet meer dan het bij ministeriële regeling vastgestelde
> bedrag; b. de ondernemer heeft zich voor de omzetbelasting niet gemeld bij de inspecteur of de
> Kamer van Koophandel en is daartoe ook niet verplicht; en c. de ondernemer past de vrijstelling,
> bedoeld in artikel 284, eerste lid, van de BTW-richtlijn 2006, niet toe in andere lidstaten.
> **2** De ondernemer die de vrijstelling toepast, is ontheven van de verplichtingen, bedoeld in de
> artikelen 34, 34c tot en met 35b en 37a.

Het "bij ministeriële regeling vastgestelde bedrag" van artikel 25b lid 1 onderdeel a is in deze
verificatie **niet** vastgesteld (ONBEKEND); het is voor de 2020-2025-rijen niet nodig.

## 3. Per jaar

| Peildatum | Artikel | Tekst in het kort | Bron (toestandsdatum, geldend t/m) | Klopt de CSV-regel? |
|---|---|---|---|---|
| 1-1-2020 | art. 25 lid 1, 4, 5, 6, 7, 8 | vrijstelling op keuze bij omzet ≤ € 20.000; **geen aftrek**; ontheffing van administratieve verplichtingen; melding vier weken vooraf; minstens drie jaar | `…/BWBR0002629/2020-01-01` (t/m 30-06-2021) | **nee** — de rij `INKOOP-KOR` met `geldig_van` 2020-01-01 citeert art. 25a lid 4, dat in 2020 niet bestaat; er is geen rij voor de vrijgestelde **omzet** in 2020-2025 (`KOR-VRIJ` bestaat alleen vanaf 2026) |
| 1-1-2021 | art. 25 (zelfde tekst) | ongewijzigd | `…/BWBR0002629/2020-01-01` (t/m 30-06-2021) en `…/BWBR0002629/2021-07-01` | **nee** — zelfde twee punten |
| 1-1-2022 | art. 25 (zelfde tekst) | ongewijzigd | `…/BWBR0002629/2022-01-01` (t/m 30-06-2022) | **nee** — zelfde twee punten |
| 1-1-2023 | art. 25 (zelfde tekst) | ongewijzigd | `…/BWBR0002629/2023-01-01` | **nee** — zelfde twee punten |
| 1-1-2024 | art. 25 (zelfde tekst) | ongewijzigd; dit is de laatste toestand met de vrijstelling in art. 25 | `…/BWBR0002629/2024-01-01` (t/m 31-12-2024) | **nee** — zelfde twee punten |
| 1-1-2025 | art. 25 (definities), art. 25a lid 1-9, art. 25b lid 1-2 | vrijstelling € 20.000 nationaal / € 100.000 Unie; **geen aftrek** (lid 4); melding; ontheffing van verplichtingen alleen bij de meldingvrije variant van art. 25b | `…/BWBR0002629/2025-01-01` (t/m 31-12-2025) | **ja voor `INKOOP-KOR`**: art. 25a lid 4 klopt in 2025. **Nee voor de vrijgestelde omzet**: `KOR-VRIJ` (art. 25a lid 1) heeft geen 2020-2025-rij |

## 4. Wat dit betekende voor de aftrek van voorbelasting

| Periode | Aftrek van voorbelasting | Grondslag |
|---|---|---|
| t/m 31-12-2019 (achtergrond) | **ja**, eerst aftrek; daarna werd de overblijvende verschuldigde belasting verminderd (vermindering van ten hoogste € 1.883, met 2,5 × het verschil tussen € 1.883 en de belasting) | art. 25 lid 1 zoals geldend in de toestand 2019-01-01 |
| 1-1-2020 t/m 31-12-2024 | **nee**, geen recht op aftrek | art. 25 lid 4 |
| 1-1-2025 t/m 31-12-2025 | **nee**, geen recht op aftrek | art. 25a lid 4 |

Praktisch gevolg voor de boekhouding in de hele periode 2020-2025: de btw op inkopen van een
KOR-ondernemer is **kostprijs** en gaat niet naar rubriek 5b van de btw-aangifte. Dat is in alle zes
jaren gelijk; alleen het artikelnummer verandert per 1 januari 2025.

Twee inhoudelijke verschillen tussen art. 25 (2020-2024) en art. 25a (2025) die voor de
gegevensverwerking kunnen uitmaken:

1. **Ontheffing van administratieve verplichtingen.** Onder art. 25 lid 5 was de ondernemer die de
   vrijstelling toepaste ontheven van de verplichtingen van de artikelen 34, 34c tot en met 35b en
   37a. Onder art. 25a bestaat die ontheffing niet meer; zij staat vanaf 2025 in art. 25b lid 2 en
   geldt alleen voor de ondernemer die de vrijstelling **zonder melding** toepast.
2. **Duur en beëindiging.** Onder art. 25 lid 7 gold de vrijstelling ten minste drie jaar en kon de
   ondernemer pas drie jaar na wederopzegging opnieuw kiezen. Onder art. 25a lid 7 eindigt de
   vrijstelling door wederopzegging met ingang van het eerstvolgende kalenderkwartaal dat minimaal
   vier weken later aanvangt, en is opnieuw toepassen pas mogelijk na het kalenderjaar van
   beëindiging en het jaar daarna.

## 5. Bevindingen

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| K1 | De rij `INKOOP-KOR` met `geldig_van` 2020-01-01 en `geldig_tot` 2025-12-31 citeert als basisregel "Wet OB 1968 art. 25a lid 4". Artikel 25a bestaat pas vanaf 1 januari 2025; in 2020-2024 is de juiste grondslag **art. 25 lid 4**. | rij `INKOOP-KOR` in `data/btw/btw-codes-2026.csv`; `…/BWBR0002629/2024-01-01` bevat geen art. 25a, `…/BWBR0002629/2025-01-01` wel | Dezelfde regel verwijst voor vijf van de zes jaren naar een artikel dat niet bestaat. Een gebruiker of accountant die de basisregel controleert, kan de regel niet verantwoorden. Materieel is de uitkomst (geen aftrek) wel juist. | MEDIUM | REPORTED | De rij splitsen: 2020-01-01 t/m 2024-12-31 met art. 25 lid 4, en 2025-01-01 t/m 2025-12-31 met art. 25a lid 4 (buiten deze opdracht: geen `data/`-wijzigingen toegestaan). |
| K2 | Er is **geen** rij voor de vrijgestelde omzet onder de KOR in 2020-2025: `KOR-VRIJ` (art. 25a lid 1) heeft alleen `geldig_van` 2026-01-01. | rij `KOR-VRIJ` in `data/btw/btw-codes-2026.csv`; art. 25 lid 1 in de toestanden 2020-01-01 t/m 2024-01-01 en art. 25a lid 1 in 2025-01-01 | Omzet van een KOR-ondernemer uit 2020-2025 kan niet met de juiste code worden geboekt; de gebruiker moet een vrijgestelde code kiezen die niet de KOR noemt. | HIGH | REPORTED | Een 2020-2025-rij voor `KOR-VRIJ` toevoegen (2020-2024: art. 25 lid 1; 2025: art. 25a lid 1). |
| K3 | De notitie bij `KOR-VRIJ` (2026-rij) beschrijft de melding als "art. 25a lid 5"; dat klopt voor 2025 en 2026, maar niet voor 2020-2024 (daar: art. 25 lid 6, met een andere ingangsregel). | rij `KOR-VRIJ`; art. 25 lid 6 in `…/BWBR0002629/2020-01-01` tegenover art. 25a lid 5 in `…/BWBR0002629/2025-01-01` | Zolang K2 open is, kan een 2020-2025-rij deze notitie niet overnemen zonder fout. | LOW | REPORTED | Bij het toevoegen van de 2020-2025-rijen de juiste leden per periode vermelden. |

## 6. Wat hier niet is getoetst

- Het bedrag van de meldingvrije variant van art. 25b lid 1 onderdeel a (ministeriële regeling):
  ONBEKEND, niet opgezocht.
- De overgangsregeling voor ondernemers die in 2019 onder de verminderingsregeling vielen en in 2020
  automatisch geacht werden te hebben gekozen (overgangsrecht in de invoeringswet): niet onderzocht.
- De btw-aangifte-rubrieken en de CO₂-heffing/overige aangifteformatten.
