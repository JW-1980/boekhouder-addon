# AI-evaluatiesets (`ai/evals/`)

Deze map bevat de evaluatiesets voor alle prompts in `ai/prompts/` (150 door `node ai/evals/valideer.mjs` gecontroleerde prompts, samen 1441 cases; geteld op 27-11-2026) (conform `CLAUDE.md` §0.6 I5/I6, §0.7 D7, §6.1 en `ADR-0008`). De 25 sets `31-…` t/m `55-…` horen bij de AI-functies A31-A55 voor de accountant en externe boekhouder (`docs/PRAKTIJK-WERK-FO.md` §7); `57-factuursjabloon-ontwerpen.jsonl` hoort bij A57 (`docs/AI-SJABLOONONTWERP.md` §14.5) en `62-toelichting-balanspost.jsonl` bij A62 (`docs/AI-FUNCTIES-50-VOORSTEL.md` §6). De sets `113-…` t/m `119-…` horen bij A113–A119 op de schermen van de ondernemer (batch 2 van `docs/AI-UITVOERING-FO.md` §8, gegenereerd door `tools/ai/genereer-ondernemer-ai.mjs`); de lezers op het scherm worden in `apps/web/src/paginas/aiUitvoerBatch2.test.tsx` tegen deze sets getoetst. `30-betaalherinnering-incasso.jsonl` is op 07-11-2026 herschreven voor de persoonlijke alinea van A06 (herstel F87) en `60-bankmutatie-classificatie.jsonl` heeft een afkeurgeval voor een gesplitst antwoord (bevinding 3) en een voor een opdracht in de omschrijving die het model uitvoert (review L1, prompt-injectie). De evalsets zijn voor de promptlaag het equivalent van unittests: elke wijziging aan een prompt of een outputcontract hoort hiertegen te worden gevalideerd.

Alle invoergegevens in deze map zijn **100% synthetisch** (`"synthetisch": true`), Nederlandstalig en bevatten **geen echte persoons- of bedrijfsgegevens**.

**IBAN-afspraak (synthetisch maar rekenkundig geldig).** Elke IBAN in de evals is synthetisch met
de niet-bestaande bankcode `TEST`, maar de **controlegetallen zijn volgens de echte mod-97-formule
berekend** (`NL12TEST0000111122` en dergelijke valideren dus werkelijk). Zo kan de validatielaag de
echte mod-97-controle toepassen zonder dat er een reëel bankrekeningnummer in de testdata zit.
IBAN's die bewust óngeldig zijn (om een afkeurgrond te testen) staan uitsluitend in reject-cases en
moeten dan expliciet gemarkeerd zijn in `foutieve_iban_bewust` van die case (zie §2). `valideer.mjs`
controleert dit en faalt op elke niet-gemarkeerde, ongeldige IBAN.

---

## 1. Overzicht van de eval-bestanden

Elk promptbestand in `ai/prompts/<naam>.md` heeft een gelijknamig JSON-Lines-bestand `ai/evals/<naam>.jsonl`:

| Eval-bestand | Bijbehorende prompt | Uitvoercontract | Aantal cases |
|---|---|---|---|
| `00-systeemprompt-basis.jsonl` | `ai/prompts/00-systeemprompt-basis.md` | Gedeelde systeemregels (tekst/JSON) | 10 |
| `10-grootboekselectie-inkoop.jsonl` | `ai/prompts/10-grootboekselectie-inkoop.md` | Strikte JSON | 9 |
| `20-factuurregel-omschrijvingen.jsonl` | `ai/prompts/20-factuurregel-omschrijvingen.md` | Strikte JSON | 8 |
| `30-betaalherinnering-incasso.jsonl` | `ai/prompts/30-betaalherinnering-incasso.md` | Platte tekst (`Onderwerp:` + brief) | 10 |
| `40-jaarrekening-toelichtingen.jsonl` | `ai/prompts/40-jaarrekening-toelichtingen.md` | Markdown-fragment per post | 9 |
| `50-rapportinterpretatie.jsonl` | `ai/prompts/50-rapportinterpretatie.md` | Gestructureerde tekst (max. 5 lijstregels + alinea) | 8 |
| `60-bankmutatie-classificatie.jsonl` | `ai/prompts/60-bankmutatie-classificatie.md` | Strikte JSON | 10 |
| `70-btw-tariefbepaling.jsonl` | `ai/prompts/70-btw-tariefbepaling.md` | Strikte JSON | 10 |
| `80-assistent.jsonl` | `ai/prompts/80-assistent.md` | Strikte JSON (alleen-lezen query) | 47 |
| `90-migratiemapping.jsonl` | `ai/prompts/90-migratiemapping.md` | Strikte JSON (drie taken: rekeningen, btw, kolommen) | 37 |
| `95-inrichting-nieuwe-administratie.jsonl` | `ai/prompts/95-inrichting-nieuwe-administratie.md` | Strikte JSON | 10 |
| `85-boekhoudassistent.jsonl` | `ai/prompts/85-boekhoudassistent.md` | Tekstcontract (zie het promptbestand, "Uitvoer") | 9 |

Daarnaast bestaan er 19 eval-bestanden voor de prompts `01` t/m `09`, `10-leveranciersprofiel` en `11` t/m `19`
(elk 8 cases: 3 `normal`, 2 `edge`, 3 `reject`; geen worked example). Het uitvoercontract van elk staat in het
bijbehorende promptbestand; het is hier niet herhaald.

Per prompt bevat de set minimaal 8 cases, verdeeld over:
- `worked_example`: het uitgewerkte voorbeeld uit het promptbestand — **alleen** voor prompts die
  zelf een worked example-sectie bevatten (kop met "voorbeeld" of "worked example": 50, 60, 70, 80,
  85, 90 en 95). Voor prompts zonder zo'n sectie (alle andere) bestaat het type niet; die
  voorbeeldgevallen zijn dan `normal`. `valideer.mjs` dwingt dit in twee richtingen af;
- `normal`: reguliere praktijkgevallen;
- `edge`: randgevallen (onzekerheid `laag` → *Hulp nodig*, ontbrekende gegevens, prompt-injectie tussen `<document>...</document>`);
- `reject`: minimaal 3 negatieve testcases die op basis van de afkeurgronden uit de prompt **moeten** worden verworpen (met verplichte `kandidaat_model_uitvoer` in `input`, waarmee de deterministische validator direct op afkeur kan worden getest).

Gebruik: draai `node ai/evals/valideer.mjs` vanuit de root van de repository (vanuit `ai/` zoekt het script de promptmap niet). Naast de eval-bestanden bevat deze map **`afkeurgronden.json`**: de machine-leesbare lijst met
alle afkeurgronden en acceptatiecriteria per prompt, elk met een **stabiele sleutel** (`<prompt>-AG<n>`,
genummerd naar volgorde van voorkomen) en een `soort`:
- `afkeur` — de grond beslist over verwerping en moet door **ten minste één reject-case** gedekt zijn;
- `criterium` — de grond beschrijft verplicht gedrag van een correcte uitvoer en moet door
  **ten minste één accept-case** (status `accept`) gedekt zijn.

De geëxtraheerde entries (`"bron": "geëxtraheerd uit de prompt"`) zijn automatisch afgeleid van de
sectie "## Functionele acceptatiecriteria" (resp. "WAT JE NOOIT DOET" bij prompt 00) met de
extractor-logica in `valideer.mjs`. Entries met `"bron": "handmatig: …"` zijn regels uit de
prompttekst waarop bestaande cases betrekking hebben maar die niet in die sectie staan. Wijzigt een
criterium in een prompt, dan moet `afkeurgronden.json` én de dekkende cases mee worden bijgewerkt;
`valideer.mjs` vergelijkt de geëxtraheerde gronden één-op-één met het bestand en faalt anders.

---

## 2. Formaat van een eval-case (`.jsonl`)

Elke regel in een `.jsonl`-bestand is één zelfstandig JSON-object met de volgende verplichte velden:

| Veld | Type | Betekenis |
|---|---|---|
| `id` | `string` | Unieke identifier over de volledige eval-suite (bijv. `"70-btw-tariefbepaling-01"`). |
| `type` | `"worked_example" \| "normal" \| "edge" \| "reject"` | Categorie van de testcase; `worked_example` mag alleen bij prompts met een worked example-sectie. |
| `synthetisch` | `boolean` | Altijd `true`: markeert dat alle gegevens fictief zijn. |
| `omschrijving` | `string` | Nederlandstalige toelichting op wat de case test. |
| `input` | `object` | De contextvariabelen die de prompt verwacht (`CONTEXT`, `ADMINISTRATIE`, `TEGENPARTIJ`, `GROOTBOEK`, `BTW_TABEL`, `DOCUMENT`, `BOEKINGEN`, enz.). Bij `reject`-cases bevat `input` **verplicht** `kandidaat_model_uitvoer`: een foutieve modeluitvoer die de validator moet afkeuren (nooit op topniveau van de case). |
| `expected` | `object` | Verwacht resultaat met `status` (`"accept"` of `"reject"`), `taal` (`"nl"`) en `asserties` (niet-lege lijst van controleerbare eisen). Bij een accept-case is minstens één van `verwachte_json`, `verwachte_deel_json`, `exact_of_bevat` of `voorbeeld_uitvoer` verplicht: de runner kan dan daadwerkelijk vergelijken in plaats van alleen te lezen. |
| `afkeurgrond_sleutel` | `string` of `string[]` | Verwijzing(en) naar de stabiele sleutel(s) in `afkeurgronden.json` voor de gronden en criteria die deze case aantoont. Nieuwe bron van waarheid voor de dekkingscontrole; het oude vrije-tekstveld (`afkeurgrond_getest`) is vervangen vanwege onbetrouwbare substring-matching. |

Optionele velden:

| Veld | Type | Betekenis |
|---|---|---|
| `verwachte_afhandeling` | `string` | Alleen bij reject-cases: hoe de software de afkeur moet afhandelen (bijv. terugval op het statische sjabloon). Wordt door de validator niet afgedwongen maar is deel van het contract met de runner. |
| `foutieve_iban_bewust` | `string[]` | Lijst van IBAN's in deze case die bewust óngeldig zijn (alleen zinvol in reject-cases die een ongeldig IBAN testen). De validator eist dat zo'n IBAN inderdaad de mod-97-controle faalt; niet-gemarkeerde ongeldige IBAN's laten de validatie falen. |
| `bron` | `object` | Herkomst van een bedrag of waarde die (nog) niet geverifieerd is: `bestand`, `fragment`, `status` (bijv. `TE VALIDEREN`) en optioneel `toelichting`. Zie case `30-betaalherinnering-incasso-04` voor het voorbeeld. |

---

## 3. Hoe een runner een case moet scoren

Een model-in-the-loop runner (het beoogde `pnpm ai:eval`, zie `ADR-0008` §"Uitvoervalidatie — de harde grens") beoordeelt elke case in vier fasen:

1. **Opbouw van de prompt en modelaanroep (of gebruik van `kandidaat_model_uitvoer` bij `reject`-unitchecks)**
   - Combineer `00-systeemprompt-basis.md` met de specifieke prompt uit `ai/prompts/<naam>.md`.
   - Plaats broninhoud uit `DOCUMENT` altijd tussen `<document>` en `</document>` met de injectie-instructie erboven (`ADR-0008`).
2. **Stap 1 — Formaat- en JSON-schemavalidatie**
   - Voor JSON-prompts (`10`, `20`, `60`, `70`, `80`, `90`, `95`): controleer dat de ruwe uitvoer zonder markdown-schil (` ```json `) met `JSON.parse` parseert en exact de sleutels en typen van het outputcontract in de prompt heeft.
   - Voor tekst-/markdown-prompts (`30`, `40`, `50`): controleer de verplichte structuur (zoals `Onderwerp:` op regel 1 bij `30`, `### <postnaam>` + vetgedrukte bedragen bij `40`, en `-<categorie>: <waarde> — <toelichting>` + alinea bij `50`).
   - `ai/evals/draai.mjs --vorm` voert de JSON-vormcontrole uit op het contract dat letterlijk in de prompttekst staat (sleutels en typen; een extra veld is een waarschuwing). De tekstcontracten, de lengte- en stijlregels en de referentiecontroles van stap 2 zijn nog niet geautomatiseerd.
3. **Stap 2 — Deterministische regel- en invariantcontroles (uit `expected.asserties` en de rekenkern)**
   - **Invariant I5 (geen bedragen verzinnen of berekenen):** elk bedrag of percentage in de uitvoer moet exact (of binnen de gespecificeerde tolerantie van `€ 0,01`) in de `input`-context voorkomen. Bij `20-factuurregel-omschrijvingen` en `80-assistent` mag géén bedrag of tarief in de tekst voorkomen — bedragnotatie en eurotekens zijn verboden; **hoeveelheden met een eenheid zijn in `20` uitdrukkelijk toegestaan** ("12 uur", "25 kg"), conform de verhelderde regel in de prompt.
   - **Referentiële integriteit:** elke gekozen `grootboek`-rekening moet bestaan in `input.GROOTBOEK` (en `data/grootboekschema/`), elke `btw_code` in `input.BTW_TABEL` (`data/btw/btw-codes-2026.csv`) met geldige datum, en elk `verzoek.naam` (bij `80`) of `doel_veld`/`transformatie` (bij `90`) in de toegestane whitelist.
   - **Som- en aantallencontrole:** bij `10` en `60` moet de som van de regelbedragen exact gelijk zijn aan het netto/mutatiebedrag; bij `20` moet het aantal uitvoerregels en elke `index` exact overeenkomen met de invoer.
   - **Taal- en lengtegrenzen:** controleer woordgrenzen (≤ 8 woorden bij `20`, ≤ 180/250 woorden bij `30`, 60–180 woorden bij `40`, ≤ 130 woorden en ≤ 5 regels bij `50`, ≤ 12 woorden voor `reden` bij `60`, ≤ 40 woorden voor `fiscale_memo`/`samenvatting` bij `70`/`95`), datumnotatie (`dd-mm-jjjj`), bedragnotatie (`€ 1.234,56`), afwezigheid van emoji's en verboden Engelse termen.
4. **Stap 3 — Eindscore per case**
   - Bij een case met `expected.status === "accept"` slaagt de case alleen als **zowel** de schemavalidatie als **alle** regelcontroles en `verwachte_json`/`verwachte_deel_json`-vergelijkingen slagen.
   - Bij een case met `expected.status === "reject"` slaagt de validator-test alleen als de uitvoervalidatie de foutieve uitvoer **daadwerkelijk afkeurt** en de terugvalroute activeert (herpoging of terugval op statisch sjabloon / *Hulp nodig*).

---

## 4. Machine-controleerbare afkeurgronden vs. menselijke beoordeling

Niet elke afkeurgrond uit `ai/prompts/*.md` kan volledig door een deterministische parser worden beslist. Het onderscheid is als volgt:

| Categorie | Afkeurgronden (voorbeelden) | Hoe te controleren |
|---|---|---|
| **Volledig machine-controleerbaar (deterministisch)** | Parsebaar JSON en schema-naleving; aantal regels en indexgelijkheid (`20`); som van boekingsregels == mutatie-/factuurbedrag (`10`, `60`); bestaan van grootboekrekening in `GROOTBOEK` en BTW-code in `BTW-TABEL` incl. geldigheidsdatum (`10`, `60`, `70`, `90`, `95`); aanwezigheid geldig EU-BTW-nummer bij `0% ICP` (`70`); regex op bedragen (`€` + cijfers) in factuuromschrijvingen (`20`) of assistent-samenvatting (`80`); alle bedragen in uitvoer aanwezig in `CONTEXT` met tolerantie `€ 0,01` (`30`, `40`, `50`); aanwezigheid van verplichte velden (factuurnummer, bedrag, IBAN in `30`); 30-dagenregel op verzenddatum (`30`); verboden trefwoorden zoals `"in gebreke"` of `"wanprest"` in stage 1/2 en `"incassokosten"` in stage 1–3 (`30`); woord- en regeltellingen (`20`, `30`, `40`, `50`, `60`, `70`, `90`, `95`); whitelist van queries (`80`) en transformaties/doelvelden zonder duplicaten (`90`); berekening van BTW-tijdvak op de 4 wettelijke voorwaarden (`95`); mod-97-controle van IBAN's in de cases zelf (`valideer.mjs`). | Automatisch in de uitvoervalidatielaag (en voor de statische datasetstructuur in `ai/evals/valideer.mjs`). |
| **Deels machine-controleerbaar + menselijke/RA-beoordeling vereist** | Of een omschrijving "zakelijk, vriendelijk of zonder medelijden/schuldoordeel" is geformuleerd (`20`, `30`); of een jaarrekening-toelichting inhoudelijk en vaktechnisch alle relevante risico's en grondslagen voor het regime dekt (`40` — fiscale en vaktechnische beoordeling op gedocumenteerd onderzoek (`docs/BESLUITEN-FISCAAL.md`) vóór SBR/KvK-deponering, conform `CLAUDE.md` §6.1; er is geen registeraccountant in het proces); of er subtiel fiscaal/juridisch of strategisch advies in vrije tekst is geslopen dat niet door een trefwoordenlijst wordt geraakt (`00`, `50`); of de gekozen `grondslag` en `fiscale_memo` bij een grijs grensgeval fiscaal sluitend zijn (`70`); of de gebruiker de preview van 20 migratieregels (`90`) of de voorgestelde administratie-inrichting (`95`) inhoudelijk goedkeurt. | Menselijke goedkeuring in de UI (*Hulp nodig* / conceptstatus) en voor fiscale einduitkomsten de beoordeling op onderzoek (`CLAUDE.md` §6.1). |

---

## 5. Wat dit script (`valideer.mjs`) controleert en wat (nog) niet is gedekt

### Gedekt door `node ai/evals/valideer.mjs` (offline, zonder netwerk en zonder model)
- Elke prompt in `ai/prompts/*.md` heeft een bijbehorend eval-bestand in `ai/evals/*.jsonl` (of `.json`).
- Elke rolprompt in `ai/prompts/rollen/*.md` heeft een eval-bestand in `ai/evals/rollen/<naam>.jsonl`. In `afkeurgronden.json` en in de case-ID's heet zo'n prompt `rol-<naam>` (bijvoorbeeld `rol-10-boekhouder`), zodat hij niet botst met een prompt met hetzelfde nummer in `ai/prompts/`. De gronden komen uit de sectie "## Afkeurgronden" van de rolprompt en hebben allemaal soort `afkeur`.
- Elke regel in elk `.jsonl`-bestand is geldig JSON en bevat alle verplichte velden (`id`, `type`, `synthetisch`, `omschrijving`, `input`, `expected`, `afkeurgrond_sleutel`).
- Alle `id`-waarden zijn uniek over de volledige suite.
- Elke prompt heeft ten minste 8 cases, waaronder minimaal 1 `normal`, minimaal 1 `edge` en minimaal 3 `reject`-cases; `worked_example`-cases bestaan alléén (maar dan verplicht) bij prompts die zelf een worked example-sectie hebben.
- Alle gegevens zijn gemarkeerd als synthetisch (`"synthetisch": true`) en Nederlandstalig (`expected.taal === "nl"`).
- **Dekking van afkeurgronden via sleutels:** elke sleutel in `afkeurgronden.json` wordt door ten minste één case met de juiste status geraakt (afkeur → reject-case, criterium → accept-case). Alle rakende cases worden per sleutel geregistreerd; niet-gedekte sleutels laten het script falen met een niet-nul exitcode. Er is géén substring- of omgekeerde-substring-matching meer: het oude `afkeurgrond_getest`-veld bevatte de grondbeginsel-tekst zelf en werd met precies diezelfde tekst vergeleken, zodat de controle altijd slaagde en inhoudelijke herformuleringen ongemerkt doorgingen.
- **Afstemming met de prompts:** de automatisch geëxtraheerde gronden in `afkeurgronden.json` moeten één-op-één overeenkomen met de sectie "## Functionele acceptatiecriteria" (resp. "WAT JE NOOIT DOET") van de prompt; verzoeken ook handmatige entries mogen niet botsen met geëxtraheerde gronden. Zo vangt het script promptwijzigingen waarbij de evalset achterblijft.
- **Structuur van verdicts:** reject-cases verplichten `input.kandidaat_model_uitvoer` (nooit op topniveau); accept-cases verplichten minstens één verwachte-uitvoerveld (`verwachte_json`, `verwachte_deel_json`, `exact_of_bevat`, `voorbeeld_uitvoer`); `expected.asserties` is niet-leeg.
- **IBAN's:** elke IBAN-achtige waarde in de cases passeert de mod-97-controle, behalve exemplaren die expliciet in `foutieve_iban_bewust` zijn gemarkeerd — en zo'n gemarkeerde IBAN moet inderdaad falen.

### Zelftest (`node ai/evals/valideer.mjs --zelftest`)
Het script past vijf mutaties in het geheugen toe op een geclonde kopie van de data en vereist dat
elke mutatie de validatie laat falen (bewijs dat de poort kan afkeuren en dus niet tautologisch is):
1. `expected.asserties` leeg gemaakt bij de eerste case;
2. `afkeurgrond_sleutel` verwijderd uit de eerste case;
3. `kandidaat_model_uitvoer` verwijderd uit de eerste reject-case;
4. alle verwachte uitvoervelden verwijderd uit de eerste accept-case;
5. de evalset van de eerste rolprompt verwijderd (een ontbrekende rol-evalset moet de validatie laten falen).

`pnpm ai:evals` draait de validatie en de zelftest na elkaar; dezelfde stap staat in de job `web` van `.github/workflows/ci.yml`.

De zelftest draait de baseline eerst volledig; die moet rustig zijn voordat er gemuteerd wordt.

### Wat (nog) NIET is gedekt (`ONTWERP` / nog te bouwen)
- **`pnpm ai:eval` (sinds 09-11-2026, `ai/evals/draai.mjs`):** de model-in-the-loop runner voor stap 1 en 2 van §3. Hij bouwt per accept-case de prompt (00 + de eigen prompt, invoer tussen `<document>`-tags, zonder `kandidaat_model_uitvoer`), roept een OpenAI-compatibel eindpunt aan (`--url`/`AI_EVAL_URL`, standaard Ollama op `localhost:11434/v1`; `--model`/`AI_EVAL_MODEL`; een sleutel alleen via `AI_EVAL_KEY`) met temperatuur 0, en toetst `verwachte_json`, `verwachte_deel_json` en `exact_of_bevat`. Reject-cases tellen als **niet uitgevoerd**: hun afkeuring is de uitvoervalidatie in Rust (`boekhoud-ai`), die hier niet draait. Accept-cases met alleen `voorbeeld_uitvoer` tellen als **niet beoordeeld**. Een bedrag dat niet in de invoer staat, is een waarschuwing (I5-verdacht), geen fout, omdat prompts 10 en 60 bedragen sommeren. Exitcode 0 geslaagd, 1 mislukt, 2 niet uitgevoerd (geen model, geen bruikbaar antwoord of geen beoordeelde case). `--droog` bouwt alleen de prompts. `--timeout <seconden>` is één totale deadline per modelaanroep (standaard 120). `--limit <n>` geldt per evalbestand; de accept-cases daarboven worden als **overgeslagen** geteld. Het uitvoerbudget komt standaard uit `ai/taakbudget.json` (besluit AI-BUDGET-1), per functiecode uit `ai/functies.json`; `--max-tokens <n>` overschrijft dat budget en `--geen-budget` zet het uit. Een antwoord dat leeg is omdat het model alleen een denkspoor stuurde, telt als **niet uitgevoerd** met het aantal denktokens en de herstelactie (meer `--max-tokens` of denken uitschakelen); dat is geen "mislukt". Hetzelfde geldt voor een antwoord dat de provider als afgebroken meldt (`finish_reason: length`). Tests: `node --test ai/evals/draai.test.mjs` (nepmodel over HTTP). **`--reject` (24-11-2026, offline):** toetst zonder model alleen de JSON-vorm van `input.kandidaat_model_uitvoer` in reject-cases tegen het contract uit de prompt. Een vormfout heet **vormfout**; een vormgeldige kandidaat heet **vormgeldig** (inhoud niet beoordeeld); een prompt zonder JSON-contract heet **geen contract**; nooit "geslaagd". Op de huidige set: 22 vormfout, 193 vormgeldig en 338 zonder contract; de 30 rolrejects onder `ai/evals/rollen/` worden niet gelezen. Inhoud, I5 en promptinjectie hebben per prompt een eigen validator (de 41 TS-lezers en de Rust-controles); die draait deze modus niet, dus dit is **geen** volledige reject-validator. **`--vorm` (23-11-2026):** toetst alleen het uitvoercontract: het JSON-object dat de prompt onder `OUTPUT` noemt, wordt uit de prompttekst gelezen en vergeleken op sleutels en typen. Een ontbrekend veld of een verkeerd type is een fout; een extra veld een waarschuwing; een stringplaatshouder die `of null` noemt (zoals `controlepunt` bij prompt 70) is nullable; JSON tussen tekst of in een markdown-schil wordt gelezen zoals `json_uit_tekst` dat in de app doet, met een waarschuwing. De inhoud wordt dan **niet** beoordeeld (`verwachte_json`, I5 en de invarianten blijven in de Rust-validator), dus `--vorm` zegt of de software de uitvoer kan uitvoeren, niet of zij fiscaal juist is. **Nog niet gedaan:** een run tegen een echt model in de repository vastleggen; de stijl-, lengte- en referentiecontroles per prompt van §3 stap 2 en de koppeling met de Rust-validator.
- **Geen gekoppelde Rust-rekenkern tijdens eval-validatie:** de runtime-koppeling waarbij `boekhoud-core` en `boekhoud-ai` de modeluitvoer live valideren en bij afkeur één herpoging doen en daarna terugvallen op het statische sjabloon (`ADR-0008`), moet nog in een model-in-the-loop runner worden ondergebracht.
- **Beoordeling op onderzoek:** een groen eval-script vervangt nooit de beoordeling van fiscale uitkomsten op gedocumenteerd onderzoek (`CLAUDE.md` §6.1). Zo'n uitkomst heet "beoordeeld op onderzoek", nooit "goedgekeurd door een RA".