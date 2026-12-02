# Conclusie — rubriekindeling btw-aangifte 2020-2023

**Geraadpleegd:** 1 november 2026. **Gewijzigd:** niets buiten deze map. Geen regel in `data/`, geen code, geen
`VOORTGANG.md`. **Bijgewerkt 5-11-2026:** het volledige SHA-256 van de 2026-ijkpunt-PDF toegevoegd (§2), omdat
die waarde hier alleen afgekort stond. **Bijgewerkt 7-11-2026 (JAAR-1):** de aangifte 2020-2023 is met
BTW-HIST-1 opengesteld (na bevestiging); 5a van 2020-2025 is met de officiële suppletie-toelichting geverifieerd
(`RUBRIEK-5A-2020-2025.md`), en 2024-2025 zijn toegevoegd met een eigen notitie (`RUBRIEKEN-2024-2025.md`, met
SHA-256 van beide PDF's).

## 1. De vraag en het antwoord in één alinea

De rubrieken **1a, 1b, 1e, 2a, 3a, 3b, 4a, 4b en 5b** van de btw-aangifte zijn in **2020, 2021, 2022 en 2023**
hetzelfde genummerd en betekenen hetzelfde als in 2026. De officiële *Toelichting bij de aangifte omzetbelasting*
is voor die vier jaren niet meer op de server van de Belastingdienst te vinden, maar wel bewaard in het Web
Archive; alle vier zijn gelezen en de rubriekkoppen en -teksten zijn hieronder per jaar vastgelegd. Daarmee vervalt
de grond voor `ONBEKEND (O23)`: de rubriek is voor 2020-2023 nu gestaafd. Voor de meeste van de elf gevraagde codes
is de rij 2020-2025 daarmee technisch vrijgegeven; twee codes blijven geblokkeerd op een andere bron dan de
rubriek (zie §5).

**Twee blokkades die niets met de rubriek te maken hebben, staan vooraan in §6:** de btw-codetabel laadt op deze
tak niet meer (viervoudige BOM), en de productbeslissing om een aangifte over 2020-2023 te weigeren moet apart
worden herzien.

## 2. De bronnen

| Jaar | Document | Vindplaats | Opname | SHA-256 (gelezen PDF) |
|---|---|---|---|---|
| 2020 | Toelichting bij de aangifte omzetbelasting 2020 | `web.archive.org/web/20210401135314id_/https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t01fd.pdf` | 1-4-2021 | `4c2b6670…3fc6c9` |
| 2021 | Toelichting bij de aangifte omzetbelasting 2021 | `…/20210919200139id_/…ob0731t11fd.pdf` | 19-9-2021 | `fe1484c6…83df73` |
| 2022 | Toelichting bij de aangifte omzetbelasting 2022 | `…/20230629084000id_/…ob0731t21fd.pdf` | 29-6-2023 | `ff4a9e33…b38cc5` |
| 2023 | Toelichting bij de aangifte omzetbelasting 2023 | `…/20230629084100id_/…ob0731t31fd.pdf` | 29-6-2023 | `fd1f2029…427a2f` |
| 2026 (ijkpunt) | Toelichting bij de btw-aangifte 2026 | `https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf` (nog online) | — | `c50ca3dfec4c0fdc0e268bf40b01a57bd616962fa61ca8f48f6779727b8f7562` (op 5-11-2026 opnieuw opgehaald: 399.431 bytes) |

De vier originele adressen (`…ob0731t01fd.pdf`, `…t11fd.pdf`, `…t21fd.pdf`, `…t31fd.pdf`) geven op 1 november 2026
**HTTP 404**. De brochurepagina van de Belastingdienst
(`.../brochures_en_publicaties/toelichting_bij_de_digitale_aangifte_omzetbelasting`) biedt alleen 2024, 2025 en
2026 aan. De bestandsnaam volgt de vaste reeks `ob0731t<jaartal><revisie>fd.pdf`; via de Web Archive-index op
`download.belastingdienst.nl/belastingdienst/docs/*ob0731*` zijn de vier edities terug te vinden. Het zijn de
originele PDF's van de Belastingdienst (titelblad met het jaartal, Nederlands/Engels/Duits, dezelfde opbouw als
2026), geen samenvattingen van derden.

**2024 en 2025** zijn in deze sessie niet opnieuw gelezen. Die zijn al bevestigd in OA-02 en BTWC-03 (BD-TOEL24 en
BD-TOEL25) en blijven zoals ze zijn.

## 3. Wat per jaar is vastgesteld

| Rubriek (letterlijke kop in 2020-2023; alleen 2a wijkt in 2026 tekstueel af, zie het slot van deze paragraaf) | 2020 | 2021 | 2022 | 2023 |
|---|---|---|---|---|
| 1a en 1b "Leveringen/diensten belast met hoog of laag tarief" | p. 9 | p. 9 | p. 9 | p. 9 |
| 1e "Leveringen/diensten belast met 0% of niet bij u belast" | p. 10 | p. 10 | p. 10 | p. 10 |
| 2a "Leveringen/diensten waarbij de heffing van omzetbelasting naar u is verlegd" | p. 10 | p. 10 | p. 11 | p. 11 |
| 3a "Leveringen naar landen buiten de EU (uitvoer)" | p. 11 | p. 11 | p. 11 | p. 11 |
| 3b "Leveringen naar of diensten in landen binnen de EU" | p. 11 | p. 11 | p. 11 | p. 11 |
| 4a "Leveringen/diensten uit landen buiten de EU" | p. 12 | p. 13 | p. 13 | p. 13 |
| 4b "Leveringen/diensten uit landen binnen de EU" | p. 13 | p. 13 | p. 13 | p. 13 |
| 5b "Voorbelasting" | p. 13 | p. 13 | p. 14 | p. 14 |

In 2026 staan dezelfde rubrieken op p. 11-15 van de *Toelichting bij de btw-aangifte 2026*. De volledige
onderbouwing per jaar, met de letterlijke citaten, staat in [`RUBRIEKEN-2020.md`](RUBRIEKEN-2020.md),
[`RUBRIEKEN-2021.md`](RUBRIEKEN-2021.md), [`RUBRIEKEN-2022.md`](RUBRIEKEN-2022.md) en
[`RUBRIEKEN-2023.md`](RUBRIEKEN-2023.md).

**Eindoordeel per jaar: alle vier `stabiel`.**

| Jaar | Eindoordeel | Bijzonderheid |
|---|---|---|
| 2020 | **stabiel** | 3b spreekt van "geleverd binnen de EU"; vanaf 2022 "naar en in andere landen binnen de EU". Zelfde rubriek. |
| 2021 | **stabiel** | Enige structurele wijziging in de periode: 3c wordt gesplitst rond 1 juli 2021 (éénloketsysteem). 3c wordt door geen van de elf codes gebruikt. Nieuw: OSS-omzet niet in 1a/1b, en voorbelasting rond OSS wél in 5b. |
| 2022 | **stabiel** | Voor 3b, 4b en 5b is de tekst vanaf 2022 woordelijk die van 2026. |
| 2023 | **stabiel** | Voor 3b, 4a, 4b en 5b woordelijk gelijk aan 2026. |

Wat binnen 2020-2023 niet verandert: de **koppen** van 1a/1b, 1e, 2a, 3a, 3b, 4a, 4b en 5b; de **koppeling** van 3b
aan de opgaaf ICP; de **koppeling** van 2a aan 5b (verlegde btw eerst aangeven, daarna als voorbelasting aftrekken);
en de regel dat een **vrijgestelde prestatie niet in de aangifte** wordt opgenomen ("Leveringen van goederen en
diensten die onder een vrijstelling vallen, hoeft u niet aan te geven", letterlijk in 2020, 2021, 2022, 2023 en
2026).

Het enige tekstuele verschil in de koppen: **2a** heet in 2026 "waarbij de **btw** naar u is verlegd" en in
2020-2023 "waarbij de **heffing van omzetbelasting** naar u is verlegd". Zelfde rubriek, kortere bewoording.

## 4. Wat deze bron niet zegt

- De toelichting noemt bij **1a/1b** geen percentage. Dat "hoog" in deze jaren 21% en "laag" 9% was, volgt uit de
  Wet OB 1968 en is voor 2020-2025 al gecontroleerd in OA-04 en BTWC-03; die controle is hier niet herhaald en
  niet betwist.
- De toelichting licht van rubriek 5 alleen **5b** toe. 5a en het saldo worden door het aangifteprogramma berekend
  en zijn hier niet aan de orde.
- Het aangifteformulier zelf (Mijn Belastingdienst Zakelijk) is niet gezien; de toelichting is de officiële uitleg
  bij precies dat formulier.

## 5. De elf codes: kan de rij 2020-2025 nu naar `geverifieerd`?

Deze tabel gaat over de rij met `geldig_van` 2020-01-01 en `geldig_tot` 2025-12-31. "Rubriek" is wat deze opdracht
heeft opgelost; de kolom "overig" verwijst naar wat het eerdere onderzoek al had gedaan.

| Code | Rubriek | Rubriek 2020-2023 nu gestaafd? | Overig al gedekt? | Rij 2020-2025 naar `geverifieerd`? (stand 1-11-2026; zie de bijwerking onder de tabel) |
|---|---|---|---|---|
| `HOOG-21` | 1a | **ja** (p. 9 in alle vier) | tarief 21% en art. 9 lid 1, toestanden 2020-2025 (OA-04, MVP-48 §2.3) | **ja** |
| `LAAG-09` | 1b | **ja** | tarief 9% en art. 9 lid 2 a (OA-04); tabel I is generiek, zie §7 | **ja** |
| `NUL-ICP-GOED` | 3b | **ja** | 0%, tabel II a post 6 (MVP-48 §2.4) | **ja** |
| `NUL-EXPORT` | 3a | **ja** | 0%, tabel II a post 2 (MVP-48 §2.4) | **ja** |
| `VERLEGD-NL` | 1e | **ja** | wetsbasis per jaar (BTWC-03, hash per artikel) | **ja** |
| `INKOOP-VERLEGD-NL-21` | 2a | **ja** | wetsbasis per jaar (BTWC-03) | **ja** |
| `INKOOP-VERLEGD-NL-09` | 2a | **ja** | **nee** — tabel I onderdeel b post 8 is niet in de toestanden 2020-01-01 en 2025-01-01 nageslagen | **nee** |
| `VRIJ-ONDERWIJS` | `-` | **ja** (`-` is gestaafd: vrijgesteld komt niet in de aangifte) | art. 11 lid 1 onderdeel o, 2020 en 2025 gelijk (MVP-48 §2.3) | **ja** |
| `VRIJ-FIN` | `-` | **ja** | **nee** — art. 11 lid 1 onderdeel j is voor 2020-2025 niet vergeleken (MVP-48 §2.3 en §2.4) | **nee** |
| `VRIJ-LEVERING-ONROEREND` | `-` | **ja** | wetsbasis per jaar (BTWC-03, art. 11 lid 1 onderdeel a) | **ja** |
| `VRIJ-VERHUUR-ONROEREND` | `-` | **ja** | wetsbasis per jaar (BTWC-03, art. 11 lid 1 onderdeel b) | **ja** |

**Negen van de elf rijen** hebben nu alles wat de werkwijze van `docs/BTW-CODES-VERIFICATIE.md` eist. **Twee niet**,
en bij die twee ontbreekt niet de rubriek maar een andere bron:

| Code | Wat ontbreekt | Welke bron ontbreekt |
|---|---|---|
| `INKOOP-VERLEGD-NL-09` | `tarief` (9%) en de geldigheidsdatums van de historische rij | Wet OB 1968, **tabel I onderdeel b post 8**, teksttoestand **2020-01-01** en **2025-01-01** — `https://wetten.overheid.nl/BWBR0002629/2020-01-01` en `/2025-01-01`. Alleen de tekst van 2026-01-01 is gelezen. |
| `VRIJ-FIN` | `basisregel` (art. 11 lid 1 onderdeel j) | Wet OB 1968, **art. 11 lid 1 onderdeel j**, teksttoestand **2020-01-01** en **2025-01-01**. In MVP-48 §2.3 staat letterlijk dat onderdeel j niet is vergeleken; de hashvergelijking van BTWC-03 gaat over de 19 codes van BTWC-02 en niet over deze rij. |

Beide zijn kleine, afgebakende controles in dezelfde bron die voor de andere codes al is gebruikt. Wie ze doet, kan
ook die twee rijen sluiten.

**Bijgewerkt 5-11-2026 (sluiten van O23).** Die twee controles zijn gedaan: tabel I onderdeel b post 8 en art. 11 lid 1
onderdeel j zijn in de toestand 2020-01-01 en 2025-01-01 nageslagen en gelijk bevonden, met het SHA-256 van elk gelezen
bestand ([`WET-TABEL-I-B8-EN-ART11-J.md`](WET-TABEL-I-B8-EN-ART11-J.md)). **Daarna zijn beide rijen op `geverifieerd`
gezet:** `INKOOP-VERLEGD-NL-09` had geen bron meer open, en bij `VRIJ-FIN` raakt de enige overgebleven nuance (de
aftrekuitzondering voor afnemers buiten de EU, F-1) de pro-rata-berekening en niet de velden van de rij. De `opmerking`
van beide rijen noemt de nageslagen bron. De stand van de tabel is daarmee 25 `geverifieerd` en 46 `te-valideren`.

## 6. Twee blokkades die vóór elke statuswissel moeten worden opgelost

### 6.1 De btw-codetabel laadt op deze tak niet (CRITICAL, `REPORTED`)

`data/btw/btw-codes-2026.csv` begint op deze tak met **vier** UTF-8-BOM's in plaats van één. `main` en
`origin/main` hebben er precies één (`ef bb bf 63 6f 64 65`); de extra drie zijn binnen gekomen met commit
`bfabedfc4` ("data(btw): veertien 2026-rijen geverifieerd na brononderzoek (F2521)"). De commit daarvoor
(`db4980ff3`) begint nog met precies één BOM — het is dus echt een regressie in die ene commit, en het patroon van
opnieuw wegschrijven met `utf-8-sig` op een bestand dat de BOM al had.

Gevolg: `BtwCodeTabel::uit_csv` (`crates/boekhoud-core/src/btw.rs:614`) haalt met `strip_prefix` één BOM weg,
waarna het eerste kolomhoofd `"\u{feff}\u{feff}\u{feff}code"` is en de verplichte kolom `code` niet wordt gevonden.

Uitgevoerd in deze sessie (niet eerder gerapporteerd, dus hier met bewijs):

```
cargo test -p boekhoud-core --test seed_data
→ test result: FAILED. 15 passed; 20 failed
→ panicked: de codetabel laadt niet: [KolomOntbreekt("code")]
```

| Veld | Inhoud |
|---|---|
| Beschrijving | Viervoudige BOM in `data/btw/btw-codes-2026.csv`; de codetabel laadt niet meer |
| Bewijs | eerste bytes `ef bb bf ef bb bf ef bb bf ef bb bf 63 6f 64 65` (hex) tegen `ef bb bf 63 6f 64 65` op `main`; testrun hierboven |
| Impact | Geen enkele btw-code is in de kern leesbaar; R03 en de hele btw-aangifte liggen stil, en 20 tests in `boekhoud-core` falen |
| Ernst | **CRITICAL** |
| Status | `REPORTED` (deze opdracht mag `data/` niet wijzigen) |
| Voorgestelde actie | Drie BOM's verwijderen zodat er één overblijft; daarna `cargo test -p boekhoud-core --test seed_data` en de seed-tests van `boekhoud-infra` |

Zolang dit open staat, kan **geen enkele** rij naar `geverifieerd`, ook de negen hierboven niet.

**Bijgewerkt in de PR van 2 november 2026:** de BOM is hersteld (precies één), de codetabel laadt
weer en `cargo test -p boekhoud-core --test seed_data` is groen. Deze bevinding is daarmee
**RESOLVED**; de alinea hierboven beschrijft de stand op het moment van dit onderzoek. De negen
historische rijen zijn op `geverifieerd` gezet en de rapporten per code verwijzen met een naschrift
naar deze conclusie.

### 6.2 De weigering van 2020-2023 is ook een productbeslissing (MEDIUM, `REPORTED`)

De opmerkingen in de CSV en `docs/BEKENDE-BEPERKINGEN.md` zeggen dat een aangifte over 2020-2023 wordt geweigerd.
Die weigering rustte op de rubriek die `ONBEKEND` was; met dit onderzoek vervalt die grond. Of de app 2020-2023 nu
wél gaat ondersteunen, is een **eigen beslissing** (OA-03, OA-07: "2020-2023 eerlijk als niet beschikbaar tonen") en
geen automatisch gevolg van een statuswissel. Wie de status omzet, moet daarom in dezelfde beweging:

1. de zin "Rubriek 2020-2023 ONBEKEND (O23) - de btw-aangifte over 2020-2023 wordt geweigerd" uit de `opmerking`
   halen en vervangen door de rubriekbron per jaar;
2. beslissen of de weigering in de kern en in `docs/BEKENDE-BEPERKINGEN.md` blijft staan, en zo ja op welke grond
   (dan is het een productkeuze, niet langer een ontbrekende bron);
3. `O23` in `docs/BESLUITEN-FISCAAL.md` §15.11 sluiten met een verwijzing naar deze map;
4. de btw-scenariotests draaien en R03 voor deze codes zien verdwijnen.

**Stand 2 november 2026:** stap 1 is uitgevoerd (de `opmerking` noemt de ontbrekende rubriekentabel
van 2020-2023 als grond voor de weigering, niet langer een onbekende rubriek); stap 4 is gedraaid.
Stap 3 staat nog open als **REPORTED** (F-4 in de review van deze PR); dat is een besluitregister,
geen datafout.

**Afgesloten op 5 november 2026 (besluit BTW-HIST-1); op 7-11-2026 aangevuld met 2024-2025 (JAAR-1).**
De operator heeft de btw-aangifte over 2020-2023 na bevestiging opengesteld. Stap 2 en 3 zijn uitgevoerd:
de rubriekentabel heeft 13 rijen per jaar voor 2020-2023, alle `geverifieerd` (5a sinds 7-11-2026 met de
officiële suppletie-toelichting, zie `RUBRIEK-5A-2020-2025.md`), en O23 is in
`docs/BESLUITEN-FISCAAL.md` op `RESOLVED` gezet. Op 7-11-2026 zijn 2024-2025 toegevoegd (13 rijen per jaar,
tegen de officiële PDF's, zie `RUBRIEKEN-2024-2025.md`). De suppletieroute volgt sinds
7-11-2026 (JAAR-2) de wettelijke vijfjaarstermijn; de vaste grens van 2024 is vervallen. Het vastleggen
van een eerdere aangifte is een historische registratie en blijft mogelijk.

## 7. Aandachtspunten bij het gebruik (geen fout in een rij)

1. **Eénloketsysteem vanaf 1 juli 2021.** De rubriek 1a/1b is niet veranderd, maar de *invulling* wel: omzet die
   onder OSS valt, hoort vanaf 1 juli 2021 niet meer in de Nederlandse 1a/1b ("Omzet éénloketsysteem niet invullen",
   *Toelichting 2021* p. 9). Een rij die 1a/1b over 2020-2025 als één blok geldig verklaart, is daarom juist, maar de
   gebruiker moet die omzet zelf buiten de aangifte houden. De voorbelasting die met die prestaties samenhangt, hoort
   vanaf 1 juli 2021 wél in 5b ("de btw die u hebt betaald voor prestaties die te maken hebben met de regeling
   'éénloketsysteem' (vanaf 1 juli 2021)", *Toelichting 2021* p. 13).
2. **`LAAG-09` is generiek.** Tabel I is per 2023-01-01, 2024-01-01, 2025-01-01 en 2026-01-01 gewijzigd
   (MVP-48 §2.3, OA-06). De code verwijst naar "tabel I" als geheel en is dus per jaar geldig, maar welke goederen
   eronder vallen verschilt. Dat staat in `docs/BEKENDE-BEPERKINGEN.md`, niet in de rij.
3. **Materialen naast een 9%-dienst.** Bij verlegde 9%-diensten (tabel I onderdeel b post 8, schilderen en
   stukadoren van een woning) vallen materialen die geen deel van de dienst zijn onder 21%. Dat is een
   boekingskwestie, geen rubriekkwestie.

## 8. Herhaalbaarheid

De vier PDF's zijn met `pypdf` naar tekst uitgepakt en per pagina gemarkeerd, zodat elke paginanummer in deze map
naar dezelfde tekst verwijst. Wie het opnieuw wil doen:

1. `http://web.archive.org/cdx/search/cdx?url=download.belastingdienst.nl/belastingdienst/docs/*&filter=original:.*ob0731.*&output=text`
   geeft de bestandsnamen per jaar (`t01` = 2020, `t11` = 2021, `t21` = 2022, `t31` = 2023, `t41` = 2024,
   `t53`/`t63` = 2025/2026);
2. het bijbehorende tijdstip uit dezelfde index, en dan `https://web.archive.org/web/<tijdstip>id_/<originele url>`
   voor de ongewijzigde PDF;
3. `pypdf.PdfReader(...).pages[i].extract_text()` voor de tekst.

Het Web Archive geeft bij snel achter elkaar opvragen `429 Too Many Requests`; met tussenpozen van enkele tientallen
seconden lukt het wel. Dat is de reden dat de vier bestanden in deze sessie in twee rondes zijn opgehaald.

## 9. Wat deze conclusie niet doet

- Zij wijzigt geen enkele rij in `data/btw/btw-codes-2026.csv` en geen enkele status. De statuswissel is één
  schrijver, zoals `docs/BTW-CODES-VERIFICATIE.md` voorschrijft.
- Zij herhaalt de tarief- en wetscontrole van OA-04 en BTWC-03 niet en trekt die ook niet in twijfel.
- Zij doet geen uitspraak over 2024 en 2025 anders dan: die waren al bevestigd en zijn hier niet opnieuw gelezen.
- Zij doet geen uitspraak over de codes die niet in de opdracht stonden.

## 10. Bevindingen (rapportformat `CLAUDE.md` §8.4)

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| R-1 | Viervoudige BOM in `data/btw/btw-codes-2026.csv`; de codetabel laadt niet | §6.1: hex en `cargo test -p boekhoud-core --test seed_data` (20 failed) | Btw-aangifte en R03 liggen stil | CRITICAL | REPORTED | Drie BOM's verwijderen, daarna de seed-tests draaien |
| R-2 | De weigering van 2020-2023 rust op de rubriek die nu gestaafd is, maar is ook een productbeslissing (OA-07) | §6.2 | Zonder beslissing blijft 2020-2023 onterecht geweigerd of wordt het zonder bron toegestaan | MEDIUM | REPORTED | Bij de statuswissel OA-03/OA-07 en `BEKENDE-BEPERKINGEN.md` herzien |
| R-3 | `INKOOP-VERLEGD-NL-09`: tarief en geldigheidsdatums van de historische rij blijven `ONBEKEND` | §5 | Die ene rij kan niet naar `geverifieerd` | MEDIUM | REPORTED | Tabel I onderdeel b post 8 naslaan in de toestand 2020-01-01 en 2025-01-01 |
| R-4 | `VRIJ-FIN`: art. 11 lid 1 onderdeel j is voor 2020-2025 niet vergeleken | §5, MVP-48 §2.4 | Die ene rij kan niet naar `geverifieerd` | MEDIUM | REPORTED | Art. 11 lid 1 onderdeel j naslaan in de toestand 2020-01-01 en 2025-01-01 |
| R-5 | `docs/onderzoek/MVP-57-NUL-ZONNEPANELEN.md` concludeert dat de Toelichting 2023 niet bestaat | dat document, r. 33 en r. 111 | Een `ONBEKEND` die niet hoefde te bestaan; `NUL-ZONNEPANELEN` wacht erop | LOW | REPORTED | Bij het sluiten van O23 verwijzen naar `RUBRIEKEN-2023.md`; de rubriek van die code is met dezelfde bron te bepalen |
