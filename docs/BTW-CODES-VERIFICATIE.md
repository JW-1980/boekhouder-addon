# Verificatie van de btw-codetabel — werkwijze en stand

**Waarom dit document bestaat.** Controlepunt **R03** blokkeert elke btw-aangifte zolang een gebruikte
code in `data/btw/btw-codes-2026.csv` de status `te-valideren` heeft
(`crates/boekhoud-core/src/btw_aangifte.rs:2363-2382`). Dat is geen fout in de controle maar een
onaffe verificatie (bevinding F2521). Dit document legt vast **hoe** een rij `geverifieerd` wordt en
wat er al is gedaan, zodat niemand een status omzet zonder bron.

**Harde regel.** Een rij wordt pas `geverifieerd` als **elke** bewering in die rij letterlijk tegen een
officiële bron is gecontroleerd: tarief, geldigheidsdatums, rubriek in de aangifte, grondslag,
basisregel (wetsartikel) en de aftrekbaarheid. Wat niet is gecontroleerd, blijft `te-valideren` met in
de kolom `opmerking` wat er nog ontbreekt (`CLAUDE.md` §0.7 D8, `docs/BESLUITEN-FISCAAL.md`).

**Bronnen die hiervoor gelden** (in deze volgorde):

| Onderwerp | Bron |
|---|---|
| Tarief 21% / 9% / 0% | `belastingdienst.nl` → Zakelijk → Btw → *Tarieven en vrijstellingen*; *Btw-tarieven* |
| Welke goederen 9% | idem, *Goederen met 9% btw* (tabel I Wet OB) |
| Welke diensten 9% | idem, *Diensten met 9% btw* |
| 0% en ICP | idem, *Goederen met 0% btw*, *Diensten met 0% btw* |
| Rubriek in de aangifte | *Toelichting btw-aangifte 2026* (Belastingdienst) |
| Wetsartikel | `wetten.overheid.nl`: Wet OB 1968, Uitvoeringsbesluit/beschikking OB 1968 |

## Wat op 1 november 2026 is gecontroleerd

| Bewering | Bron | Uitkomst |
|---|---|---|
| Algemeen tarief is **21%** | *Tarieven en vrijstellingen*: "Het algemene btw-tarief is 21%" | **bevestigd** (geldt voor `HOOG-21`) |
| Verlaagd tarief is **9%** | idem: "het lage tarief van 9%" | **bevestigd** (geldt voor alle `LAAG-*`) |
| **0%** voor leveringen aan het buitenland en ICP | idem, *Goederen met 0% btw* | **bevestigd** (geldt voor `NUL-*`) |
| **Logies is vanaf 1 januari 2026 21%** (was 9%) | *Btw-tarief logies* + nieuwsbericht 30-10-2025 | **bevestigd**; de tabel heeft **geen** logiescode, dus er is geen rij die hierdoor fout is. Wel een aandachtspunt: zodra een logiescode wordt toegevoegd, moet die 21% zijn met ingang van 2026-01-01 |

**Wat dit níet is.** Bovenstaande bevestigt de tarieven als geheel, niet elke rij afzonderlijk. De
rubriek per code, de grondslag en de basisregel zijn in deze eerste ronde niet rij voor rij tegen de
Toelichting en de wetteksten gelegd. Daarom is in die ronde **geen enkele rij op `geverifieerd`
gezet**. Het onderzoek per code daarna (de rapporten onder `docs/btw-verificatie/`) heeft dat wel
gedaan; de stand staat hieronder.

## De tabel in cijfers

`data/btw/btw-codes-2026.csv` heeft **84 datarijen** en 14 kolommen:
`code;naam;tarief;categorie;rubriek_btw_aangifte;voorbelasting_aftrekbaar;btw_aangifte;grondslag;basisregel;geldig_van;geldig_tot;peilregel;status;opmerking`.

**Stand na de statuswissel van 1 november 2026:** **23 rijen zijn `geverifieerd` en 48 rijen zijn
`te-valideren`.** Geverifieerd zijn de 2026-rijen van `HOOG-21`, `LAAG-09`, `LAAG-BOUW-09`,
`LAAG-SCHOONMAAK-09`, `NUL-ICP-GOED`, `NUL-EXPORT`, `VERLEGD-NL`, `INKOOP-VERLEGD-NL-21`,
`INKOOP-VERLEGD-NL-09`, `VRIJ-ZORG`, `VRIJ-ONDERWIJS`, `VRIJ-FIN`, `VRIJ-LEVERING-ONROEREND` en
`VRIJ-VERHUUR-ONROEREND`, plus de rij 2020-2025 van negen daarvan: `HOOG-21`, `LAAG-09`,
`NUL-ICP-GOED`, `NUL-EXPORT`, `VRIJ-ONDERWIJS`, `VERLEGD-NL`, `INKOOP-VERLEGD-NL-21`,
`VRIJ-LEVERING-ONROEREND` en `VRIJ-VERHUUR-ONROEREND`.

**Stand 5 november 2026:** **25 rijen zijn `geverifieerd` en 46 rijen zijn `te-valideren`.** Daarbij
zijn de historische rijen van `VRIJ-FIN` en `INKOOP-VERLEGD-NL-09` alsnog omgezet: de twee bronnen die
in `2020-2025/CONCLUSIE.md` §5 nog ontbraken, zijn in de toestanden 2020-01-01 en 2025-01-01 nageslagen
(`2020-2025/WET-TABEL-I-B8-EN-ART11-J.md`).

**Stand 27 november 2026:** **alle 84 datarijen zijn `geverifieerd`; geen rij staat meer op
`te-valideren`.** De acht rijen van `INKOOP-21`, `INKOOP-09`, `INKOOP-EU-GOED-21` en
`INKOOP-EU-GOED-09` zijn omgezet, daarna de vier rijen van `INKOOP-EU-DIENST-21` en
`INKOOP-EU-DIENST-09`, de vier rijen van `INKOOP-NIETEU-DIENST-21` en `INKOOP-NIETEU-DIENST-09`,
de vier rijen van `INKOOP-NIETEU-ONROEREND-21` en `-09`, de vier rijen van
`INKOOP-EU-ONROEREND-21` en `-09`, de twee rijen van `INKOOP-VRIJGESTELD`, de rij van
`INKOOP-PARTICULIER`, de twee rijen van `NUL-ICP-DIENST`, de 5b-rij van
`HERZIENING-VOORBELASTING`, de twee rijen van `NUL-VISSERIJ`, de twee rijen van
`LAAG-SPORT-09`, de twee rijen van `NUL-ZONNEPANELEN`, de vier rijen van `INKOOP-INVOER-*`, de
twee rijen van `LAAG-SCHOONMAAK-09`, de vier `VRIJ-*`-vrijstellingscodes, `VRIJ-SPORT`, de twee
3c-codes `EU-INSTALL` en `EU-AFSTAND-ZONDER-OSS`, de zes KOR-rijen van `KOR-VRIJ` en `INKOOP-KOR`,
de twee margecodes, de twee `HERZIENING-AFDRACHT-*`-rijen en `INKOOP-GEMOED`; hun rapporten staan
in `docs/btw-verificatie/`.

Elke geverifieerde rij noemt in `opmerking` de
bron van die controle en verwijst naar het rapport in `docs/btw-verificatie/`.

**Geen open rij meer.** `INKOOP-GEMOED` is op 27-11-2026 afgerond met het operatorbesluit dat de
splitsing op regelniveau de definitieve route is (RA-12 en BTWC-05). De verplichte omschrijving, de
rekenhulp onder **Inkoop → Gemengde kosten** en de herrekening in het laatste tijdvak dragen de
onderbouwing. De twee `HERZIENING-AFDRACHT-*`-rijen zijn met het operatorbesluit over 1a/1b
afgerond.

Belangrijke nuances die al in de tabel staan en die bij de verificatie moeten worden gerespecteerd:

- De rijen voor **2020-2025** zijn afgeleid ("op besluit BV60/BTWC-03 met de waarden van de 2026-rij").
  Voor negen van die rijen is dat per jaar tegen de bron gecontroleerd in
  `docs/btw-verificatie/2020-2025/`; in de latere rondes zijn ook de overige historische rijen
  afgerond. De vier historische rijen van `KOR-VRIJ`, `NUL-ICP-DIENST` en de splitsing van
  `INKOOP-KOR` zijn eveneens gecontroleerd. Voor `MARGE-21` en `MARGE-09` is **geen** historische
  rij toegevoegd: besluit BTWC-03 voorwaarde 3 (`docs/BESLUITEN-FISCAAL.md`) verbiedt dat tot de
  margeberekening is gebouwd (P12).
- Voor **2020-2023** was de rubriek **ONBEKEND (O23)**. Die grond is vervallen: de *Toelichting btw-aangifte*
  van 2020, 2021, 2022 en 2023 is via het Web Archive gelezen en per jaar vastgelegd in
  `docs/btw-verificatie/2020-2025/`. **Bijgewerkt 05-11-2026 (besluit BTW-HIST-1, `docs/BESLUITEN.md` §88):**
  `data/belasting/btw-aangifte-rubrieken.csv` bevat nu ook de dertien rubrieken van 2020, 2021, 2022 en 2023,
  en een btw-aangifte over die jaren is mogelijk na een uitdrukkelijke bevestiging van de twee risico's van die
  jaren (OSS vanaf 1 juli 2021 en tabel I per jaar). Zonder bevestiging blokkeert `R08`; boeken en exporteren
  blijven altijd mogelijk. **Sinds 7-11-2026 (JAAR-1)** hebben ook 2024 en 2025 een eigen rubriekentabel (13 rijen per
  jaar, tegen de officiële PDF's); 5a van 2020-2025 is op 7-11-2026 met de officiële suppletie-toelichting geverifieerd, zodat R04 daar niet meer op blokkeert.
- Enkele codes blokkeren bewust tot een berekening bestaat (btw bij invoer die aan de Douane is betaald, O1); de
  margeregeling wordt sinds K2-MARGE-2 berekend (*Inkoop → Margegoederen*) het formule-deel van O7 is daarmee gesloten; de e-factuurcategorie voor de margeregeling blijft ONBEKEND.
- De aftrekvoorwaarden bij invoer zijn op 22-11-2026 gevonden in **art. 10 Uitvoeringsbeschikking OB 1968**; de lijst van **bijlage A** bij die beschikking is gelezen. Zie `docs/btw-verificatie/INKOOP-INVOER-GROEP.md`.

## Werkwijze per rij (in deze volgorde, één code per keer)

1. Neem de code en alle rijen met die code (2026 én historisch) bij elkaar.
2. Controleer het **tarief** tegen de tariefpagina; noteer de datum van raadplegen.
3. Controleer de **rubriek** tegen de Toelichting btw-aangifte van het betreffende jaar.
4. Controleer de **basisregel** tegen `wetten.overheid.nl` (artikel, lid, tabelonderdeel).
5. Controleer **geldig_van/geldig_tot** tegen de inwerkingtreding van die bepaling (let op
   overgangsrecht, zoals bij logies 2026).
6. Vul in `opmerking` in: `Geverifieerd <datum> tegen <bron-URL of document>. <wat precies is
   bevestigd>.` — **zonder puntkomma**, want `;` is het scheidingsteken van de CSV (`CLAUDE.md` §0.7
   D5). Een puntkomma voegt een kolom toe en verschuift `status` en `opmerking`.
7. Pas daarna `status` aan naar `geverifieerd` — en alleen als punt 2 t/m 5 alle vier gelukt zijn.
8. Draai `cargo test -p boekhoud-core btw` en de btw-scenariotests; R03 hoort voor die code te
   verdwijnen.

**20 november 2026:** de rapporten voor `INKOOP-21`, `INKOOP-09`, `INKOOP-EU-GOED-21` en
`INKOOP-EU-GOED-09` zijn toegevoegd. Alle vier de 2026-rijen en de vier historische rijen zijn op
20-11-2026 op `geverifieerd` gezet. Voor de EU-goederen zijn art. 17b-17d in de toestanden
2020-01-01 tot en met 2026-01-01 nageslagen; art. 17d is in 2023 met tabel II-post 10 uitgebreid,
zonder tariefwijziging. De rapporten voor `INKOOP-EU-DIENST-21` en `INKOOP-EU-DIENST-09` zijn
daarna toegevoegd; ook die vier rijen zijn op 20-11-2026 omgezet. De rapporten voor
`INKOOP-NIETEU-DIENST-21` en `INKOOP-NIETEU-DIENST-09` zijn daarna toegevoegd. O25 is op
20-11-2026 op 2a besloten; de vier rijen zijn omgezet met een `opmerking` die onroerende diensten
naar 2a verwijst. Daarna zijn `INKOOP-NIETEU-ONROEREND-21` en `-09` toegevoegd en geverifieerd,
zodat de 2a-route voor beide tarieven een eigen code heeft. Op 21-11-2026 is ook
`INKOOP-EU-ONROEREND-21` afgerond. Daarna is `INKOOP-EU-ONROEREND-09` toegevoegd en geverifieerd,
zodat de EU-onroerende route ook voor 9% een eigen code heeft. Op 21-11-2026 is ook
`INKOOP-VRIJGESTELD` afgerond. Daarna is `INKOOP-PARTICULIER` afgerond, inclusief het
Stitch-ontwerp en de UI-wijziging voor het brutobedrag. Daarna is `NUL-ICP-DIENST` afgerond,
inclusief de historische rij en de bevestiging van richtlijn art. 44 en 196. Daarna is
`HERZIENING-VOORBELASTING` (5b) afgerond; de 1a/1b-rijen zijn op 27-11-2026 met het
operatorbesluit over de presentatie afgerond. Daarna is `NUL-VISSERIJ` afgerond en op 22-11-2026 ook voor
2020-2025 toegevoegd. Daarna is `LAAG-SPORT-09` afgerond en zijn de twee `NUL-ZONNEPANELEN`-rijen gecontroleerd
tegen tabel II en de beleidsbesluiten van 2023 en 2024. Op 22-11-2026 zijn ook de vier
`INKOOP-INVOER-*`-rijen afgerond; daarmee zijn de aftrekvoorwaarde (art. 10
Uitvoeringsbeschikking) en de lijst van bijlage A gelezen. Op 23-11-2026 is de historische rij van
`LAAG-SCHOONMAAK-09` afgerond. Daarna zijn de vier `VRIJ-*`-vrijstellingscodes gecontroleerd
tegen art. 11 lid 1 en het Uitvoeringsbesluit. Daarna is `VRIJ-SPORT` afgerond; de opmerking noemt
nu de volledige reikwijdte en de uitzonderingen. Op 25-11-2026 zijn de twee 3c-codes
`EU-INSTALL` en `EU-AFSTAND-ZONDER-OSS` afgerond. Daarna zijn de zes KOR-rijen van `KOR-VRIJ` en
`INKOOP-KOR` afgerond; de 2026-opmerking noemt nu de vier-wekenregel en `vrijgesteld` is bij
`INKOOP-KOR` als appmarkering uitgelegd. Op 26-11-2026 zijn de twee margecodes afgerond. Op 27-11-2026 zijn het operatorbesluit over de
herzieningssubrubriek 1a/1b en het besluit over de splitsing van `INKOOP-GEMOED` vastgelegd;
daarmee zijn alle 84 rijen geverifieerd. De rekenhulp onder **Inkoop → Gemengde kosten** is een
aparte voorziening en boekt niet automatisch. Zie de rapporten onder
[`btw-verificatie/`](btw-verificatie/README.md).

## Eerstvolgende concrete stap

Begin bij de codes die in de btw-scenariotests van `data/testadministraties/` voorkomen
(`HOOG-21`, `LAAG-09`, `NUL-ICP-GOED`, `VERLEGD-NL`, `KOR`, `MARGE-*`): die zijn al met een verwachte
aangifte omkleed, dus daar levert verificatie direct bewijs op. Daarna de inkoop- en EU-codes.

## Wat de parallelle verificatie op 1 november 2026 heeft opgeleverd

Drie agents werkten elk aan een eigen groep codes en schreven alleen **nieuwe** rapporten onder
`docs/btw-verificatie/` (geen enkele agent wijzigde de CSV — het omzetten van een status blijft één
schrijver):

| Groep | Tak | Uitkomst |
|---|---|---|
| B (0%, ICP, verlegging) | `agent/btw-verificatie-b`, commit `e173a41b` | **vijf 2026-rijen mogen naar `geverifieerd`**: `NUL-ICP-GOED`, `NUL-EXPORT`, `VERLEGD-NL`, `INKOOP-VERLEGD-NL-21`, `INKOOP-VERLEGD-NL-09`. **Geen enkele historische rij**, omdat de officiële *Toelichting btw-aangifte* op dat moment alleen voor 2024–2026 vindbaar leek en 2020–2022 dus `ONBEKEND (O23)` bleef. Die conclusie is achterhaald: de Toelichtingen van 2020-2023 zijn via het Web Archive gevonden en gelezen (`docs/btw-verificatie/2020-2025/`), waarna negen historische rijen alsnog `geverifieerd` zijn |
| A (21% en 9%) | `agent/btw-verificatie-a` | nog lopend |
| C (KOR, marge, vrijstellingen) | `agent/btw-verificatie-c` | nog lopend |

**Twee correcties op deze werkwijze die uit groep B kwamen:**

1. **Geen puntkomma in `opmerking`.** Stap 6 van het template hierboven stelde een puntkomma voor;
   dat botst met `CLAUDE.md` §0.7 D5 (`;` is het scheidingsteken). Schrijf de toelichting zonder
   puntkomma.
2. **De historische rijen zijn een aparte beslissing.** De 2020-2025-rijen waren afgeleid en niet per
   jaar tegen een bron gelegd; zij konden dus niet zonder meer met de 2026-rij mee naar
   `geverifieerd`. Voor negen van die rijen is de rubriek van 2020-2023 daarna alsnog gestaafd
   (`docs/btw-verificatie/2020-2025/CONCLUSIE.md`), en op 5 november 2026 zijn de laatste twee
   (`VRIJ-FIN` en `INKOOP-VERLEGD-NL-09`) gevolgd nadat hun eigen ontbrekende bron was nageslagen.

**Wat dit betekent voor R03:** het blokkeren stopt pas als de gebruikte code in een aangifte
`geverifieerd` is. Voor de veertien codes van de 2026-rijen en de elf historische rijen hierboven is
de status omgezet; de btw-scenariotests horen daarmee R03 voor die codes te laten verdwijnen.

### Groep A (21% en 9%) — commit `53deb79a`

| Code | Eindoordeel |
|---|---|
| `HOOG-21`, `LAAG-09` | **2026-rij en rij 2020-2025 mogen**; de rubriek van 2020-2023 is later alsnog gestaafd (`2020-2025/CONCLUSIE.md`) |
| `LAAG-SCHOONMAAK-09` | **2026-rij en rij 2020-2025 mogen**; de historische rij is op 23-11-2026 afgerond |
| `LAAG-BOUW-09` | **mag**, na correctie van `opmerking`; er is geen historische rij, dus 2020-2023 speelt niet |

Groep A bevestigde tarief, basisregel, geldigheidsdatums en aftrekbaarheid voor alle vier, en voor de
2026-rijen ook rubriek 1a/1b (Toelichting btw-aangifte 2026 p. 11 plus de rubriekentabel 2026).
Twee inhoudelijke correcties: bij `LAAG-BOUW-09` vallen de **materialen** bij schilderen en stukadoren
wél onder 9% (alleen bij isoleren niet) — de oude opmerking zei het omgekeerde en liet 21% te veel
rekenen; en bij `LAAG-SCHOONMAAK-09` ontbrak dat schoorsteenvegen en cv-reiniging buiten post 20
vallen en dus 21% zijn. Beide opmerkingen zijn bij de statuswissel vervangen door de regel uit het
rapport.

### Groep C (KOR, margeregeling, vrijstellingen) — commit `c743ab3a`
| Code | Eindoordeel |
|---|---|
| `VRIJ-ZORG` | **mag** (enige code zonder voorbehoud) |
| `VRIJ-ONDERWIJS`, `VRIJ-LEVERING-ONROEREND`, `VRIJ-VERHUUR-ONROEREND` | **2026-rij en rij 2020-2025 mogen**; de rubriek van 2020-2023 is later alsnog gestaafd (`2020-2025/CONCLUSIE.md`) |
| `VRIJ-FIN` | **2026-rij mag**; de rij 2020-2025 blijft `te-valideren`, omdat art. 11 lid 1 onderdeel j voor die jaren niet is vergeleken |
| `KOR-VRIJ` | **mag**, ook voor 2020-2024 en 2025; art. 25 lid 1/4/6 en art. 25a lid 1/4/5 zijn bevestigd en de 2026-opmerking noemt de vier-wekenregel |
| `INKOOP-KOR` | **mag**, ook voor 2020-2024 en 2025; art. 25 lid 4 en art. 25a lid 4 zijn bevestigd. `vrijgesteld` is de appmarkering voor geen btw-berekening; de UI vraagt om het brutobedrag |
| `MARGE-21`, `MARGE-09` | **geverifieerd** — btw = marge inclusief btw × 21/121 respectievelijk 9/109, en de marge **exclusief** btw staat in de **linkerkolom** van rubriek 1 (K2-MARGE-2, formules in `docs/btw-verificatie/MARGE-21.md`) |
| `INKOOP-GEMOED` | **geverifieerd** — de splitsing op regelniveau is op 27-11-2026 als definitieve route vastgelegd; de rekenhulp onder **Inkoop → Gemengde kosten** berekent de pro-rata, de app boekt bewust niet automatisch |

**Twee vondsten uit groep C die los van de statuswissel tellen:** de KOR is per 2025-01-01 van art. 25
naar art. 25a verplaatst (de bestaande historische `INKOOP-KOR`-rijen zijn per periode gecontroleerd),
en de margeformule is met de Belastingdienst-bron te sluiten. Beide horen als bevinding in
`VOORTGANG.md` §4.34 te worden opgenomen.
