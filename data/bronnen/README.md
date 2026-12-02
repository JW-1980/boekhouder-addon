# `data/bronnen/` — bronnenregister (gegenereerd)

Status: `GESCHREVEN`. Niets in deze map wordt met de hand bewerkt: beide bestanden komen uit
`node tools/bronnen/genereer-register.mjs` (ontwerp: [`docs/BRONNENFORUM-FO.md`](../../docs/BRONNENFORUM-FO.md) §1a en §8a.1).
`node tools/bronnen/genereer-register.mjs --controleer` stopt met exitcode 1 als de vastgelegde bestanden afwijken van een verse generatie.
Tests: `node --test "tools/bronnen/*.test.mjs"`.

## Bestanden

| Bestand | Kolommen |
|---|---|
| `bronnenregister.csv` | `sleutel;titel;uitgever;soort;jaar;geldig_vanaf;geldig_tot;url;aanhaling;geraadpleegd_op;status;zekerheid;vervangen_door;herkomst` |
| `bron-gebruik.csv` | `bron_sleutel;doel_soort;doel_sleutel` |

Beide bestanden volgen D5: `;`, UTF-8 met BOM, LF, elke rij evenveel kolommen als de kop, geen `;`, aanhalingsteken of regeleinde in een veld.
De generator vervangt die tekens in overgenomen tekst (`;` wordt `,`, `"` wordt `'`, regeleinden worden een spatie).

## Waar de rijen vandaan komen

| Bron | Rij in het register |
|---|---|
| Elk `data/**/*.csv` met een kolom `bron`, `bronnen` of `bron_url` (kolommen als `bron_pakket` of `bron_symbool` zijn geen bron) | Één bron per **blad of tabel**: rijen met dezelfde brontekst (na het weghalen van `cel B5`-verwijzingen en `regel 0300 (tekstregel 1514)`-nummers), dezelfde status, zekerheid en url vormen samen één bron. Zo geeft `loon/loonheffing-parameters.csv` een bron per blad en niet per cel. Velden als `jaar`, `geldig_vanaf` en `aanhaling` worden alleen overgenomen als alle rijen van dat blad dezelfde waarde hebben, anders blijven ze leeg. `herkomst` noemt het aantal rijen |
| `docs/BESLUITEN-FISCAAL.md` §3 (tabellen ID, Bron, URL) | Eén bron per ID, bijvoorbeeld `W-OB`, soort `wet` onder 3.1, uitgever `Belastingdienst` onder 3.2 |
| `docs/BESLUITEN-FISCAAL.md`, koppen als `### RA-01 — titel` | Soort `besluit-fiscaal`; de bronnen uit de regel `**Bronnen:**` van dat besluit staan in `bron-gebruik.csv` (`doel_soort` = `besluit`) |
| `docs/KENNISBANK-BRONNEN.md` §3 (tabellen met kolom *Status*, en de tabel met Burgerlijk Wetboek) | Eén bron per rij; status uit de kolom *Status* |

## Sleutelschema

`sleutel` is uniek, bestaat alleen uit `[a-z0-9-]`, heeft hoogstens 120 tekens en verandert niet bij een andere rijvolgorde.

- **CSV-bron (blad of tabel):** `<pad zonder data/ en .csv>-<genormaliseerde brontekst>`. Het pad, met `/` als `-`, geeft bijvoorbeeld `belasting-btw-parameters`.
  De sleutel hangt dus niet af van de rijen, de status of de zekerheid: een cel erbij, een gecorrigeerde waarde of een nieuwe status laat hem gelijk.
  Alleen als twee bronnen in één bestand dezelfde sleutel zouden krijgen (zelfde brontekst met een andere status, zekerheid of url), volgt de botsingsregel hieronder.
- **`BESLUITEN-FISCAAL.md`:** `besluiten-fiscaal-<id>`, bijvoorbeeld `besluiten-fiscaal-w-ob` of `besluiten-fiscaal-ra-01`.
- **`KENNISBANK-BRONNEN.md`:** `kennisbank-bronnen-<naam van de bron>`.
- **Te lang:** boven 120 tekens wordt de sleutel afgekapt en eindigt hij op `-` plus acht tekens van de SHA-1 van de volledige tekst.
- **Botsing:** hebben twee rijen dezelfde sleutel, dan krijgen beide `-` plus zes tekens van de SHA-1 van de volledige rij; zijn de rijen volledig identiek, dan volgt een teller in volgorde van voorkomen.
  Een nieuwe bron met dezelfde brontekst als een bestaande in hetzelfde bestand kan dus de sleutel van die bestaande bron laten veranderen. De generator meldt dat niet apart.

Een wijziging van een bron is een nieuwe rij waarin `vervangen_door` op de oude rij naar de nieuwe wijst (I3, D6). De generator weigert een `vervangen_door` naar een onbekende sleutel en een cyclus (ook naar zichzelf).
Op dit moment staat `vervangen_door` overal leeg: geen bronbestand legt zo'n verband vast.

## Wat wordt overgenomen

Alleen waarden die letterlijk in de bron staan. Wat ontbreekt, blijft leeg (`status` `onbekend`, `zekerheid` `ONBEKEND`).

| Kolom | Uit |
|---|---|
| `titel` | De tekst van de kolom `bron` (of `bron_url`); bij de documenten de naam of kop |
| `url` | De kolom `bron_url`, anders de eerste `http(s)`-url in de brontekst; bij meerdere urls alleen de eerste (de volledige tekst staat in `titel`) |
| `jaar` | De kolom `jaar` of `aangiftejaar`, alleen als zij vier cijfers is |
| `geldig_vanaf`, `geldig_tot` | `geldig_van`, `geldig_vanaf`, `geldig_vanaf_boekjaar_begin` en `datum_ingang`; `geldig_tot`, `geldig_tot_boekjaar_begin` en `datum_einde`. Letterlijk, dus ook `9999-12-31` |
| `aanhaling` | De kolom `citaat` |
| `geraadpleegd_op` | De kolom `gecontroleerd_op` |
| `status` | Besluit operator 29-11-2026: deze statussen blijven `onbekend`, ook `bron-gecontroleerd`. `geverifieerd` en `te-valideren` (ook `TE VALIDEREN`) blijven staan. Elke andere waarde, ook `bron-gecontroleerd`, `beta`, `aangekondigd` en `vervangen`, en een ontbrekende kolom wordt `onbekend`: er wordt niets opgewaardeerd |
| `zekerheid` | De kolom `zekerheid` als zij `HOOG`, `MIDDEL`, `LAAG` of `ONBEKEND` is, anders `ONBEKEND`. Bij een besluit uit `BESLUITEN-FISCAAL.md` de enige waarde in de regel `**Zekerheid:**`; staan er meer waarden in, dan wordt het `ONBEKEND` (er wordt er niet één gekozen) |
| `soort` | Vaste toewijzing, zie *Toewijzing van `soort`* hieronder |
| `uitgever` | Alleen onder de kop *Belastingdienst* in `BESLUITEN-FISCAAL.md`; verder leeg |
| `herkomst` | Bestand en kolom, of bestand en regel |

Bronnen van het type `status` `onbekend` zijn niet slecht: zij zijn alleen niet als geverifieerd of te valideren gemarkeerd.

## `bron-gebruik.csv`

Per bron één rij `dataregel` met als `doel_sleutel` het bestand (pad zonder `data/` en `.csv`, bijvoorbeeld `loon-premies`), en daarnaast waar het model van §8a.1 een specifiekere `doel_soort` heeft:

| Bron | `doel_soort` | `doel_sleutel` |
|---|---|---|
| `belasting/btw-aangifte-rubrieken.csv`, `belasting/vpb-aangifte-rubrieken.csv` | `rubriek` | aangiftejaar en rubriek |
| `belasting/eu-btw-tarieven.csv` | `tarief` | land, tariefsoort, regio en `geldig_van` |
| `loon/controles.csv` | `controlepunt` | code |
| Regel `**Bronnen:**` van een besluit in `BESLUITEN-FISCAAL.md` | `besluit` | sleutel van de besluitrij in het register |

`dataregel` is een uitbreiding van de waardenlijst van §8a.1 (opdracht van de regisseur, 29-11-2026) voor een gewone dataregel (parameter, premie, grensbedrag). De waarde `scherm` wordt door de afdwingingscontrole van §1a gevuld, niet door deze generator.

## Toewijzing van `soort`

| Waar | `soort` |
|---|---|
| `data/sbr/` | `taxonomie` |
| `data/jaarrekening/` | `wet` |
| `data/loon/`, `data/belasting/` en `data/historie-2020-2025/` | `wet` als de brontekst letterlijk een wetsaanduiding noemt (`Wet`, `Wetboek`, `Besluit`, `Uitvoeringsbesluit`, `BW`, `Stb.`, `BWBR…`, `art.`, `artikel`) en geen toelichting; `toelichting` als zij letterlijk `Toelichting`, `Handboek`, `Rekenvoorschriften`, `Cijferbijlage`, `Gegevensspecificaties`, `Nieuwsbrief`, `Bijlage` of `Tarieven, bedragen en percentages` noemt en geen wetsaanduiding; bij beide of geen van beide leeg |
| Alle andere mappen in `data/` (`koppelingen`, `migratie`, `onboarding`) | leeg: niet in de toewijzing |
| `BESLUITEN-FISCAAL.md`, koppen `### RA-01 — …` | `besluit-fiscaal` |
| `BESLUITEN-FISCAAL.md` §3.1 *Wet- en regelgeving* | `wet`; de overige bronnen van §3 leeg |
| `KENNISBANK-BRONNEN.md` | `wet` voor de Burgerlijk Wetboek-tabel; verder leeg, omdat de tabellen geen soortkolom hebben |

## Statussen die niet worden opgewaardeerd

Stand 29-11-2026, geteld in de gegevensrijen vóór het samenvoegen per blad. Deze waarden komen in een kolom `status` voor en worden `onbekend`:

| Waarde in de bron | Rijen |
|---|---|
| `bron-gecontroleerd` | 760 |
| `beta` | 127 |
| `ONBEKEND` (letterlijk onbekend in de bron) | 75 |
| `aangekondigd` | 2 |
| `vervangen` | 2 |

Besluit operator 29-11-2026: deze statussen blijven `onbekend`, ook `bron-gecontroleerd`. `geverifieerd` en `te-valideren` (ook `TE VALIDEREN`) blijven staan. De generator drukt deze telling bij elke run af.
