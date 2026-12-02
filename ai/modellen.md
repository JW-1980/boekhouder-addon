# AI-modellen — keuze, installatie en ontlasting

Onderdeel van het functioneel ontwerp (Hoofdstuk 15). Dit document beschrijft **functioneel** welk
model waarvoor wordt ingezet, hoe de gebruiker het installeert en wat de software wel en niet aan
de AI overlaat.

---

## 1. Uitgangspunt: de gebruiker hoeft niets meer te typen

De ontlasting is leidend ontwerpthema. Drie regels:

1. **OCR/visie leest alles in** — bonnen, facturen, bankafschriften, contracten, e-mails.
2. **Open Banking haalt alles op** — mutaties, saldo's, openstaande, betaalpakketten, verplichtingen.
   De gebruiker hoeft geen bankafschriften meer te downloaden of over te typen.
3. **Het taalmodel vult alles aan** — omschrijvingen, brieven, toelichtingen, rapportinterpretatie,
   inrichting, mapping.

De gebruiker levert **aanwijzingen** (een document, een mailtje, een knop) en krijgt **een
kant-en-klare administratie** terug. Wat de software doet, staat in de
[Generatiecatalogus](../GENERATIE-CATALOGUS.md).

---

## 2. Modelfamilies en -profielen

**Stitch staat niet in deze lijst (STITCH-BYOK-1, 01-11-2026).** Google Stitch is geen taalmodel en
wordt niet als model gekozen: de app gebruikt de **eigen** sleutel van de gebruiker alleen voor het
ontwerpen van een huisstijl, in de Windows-app, standaard uit en na toestemming. Er gaat geen
boekhoudinhoud mee en de app heeft geen sleutel van de dienst of tegoedenwinkel. Zie
[`docs/BESLUITEN.md`](../docs/BESLUITEN.md) §66.

### 2.1 Lokaal (standaard en aanbevolen)

| Profiel | Systeemvereisten | Aanbevolen model | Geschikt voor |
|---|---|---|---|
| **Uitgebreid** | 32 GB RAM, GPU met 16 GB+ VRAM | Gemma 4 31B of Gemma 3 27B (Q4) | Alle generatieve taken; lange documenten; jaarrekening-toelichtingen |
| **Gemiddeld** | 16 GB RAM, GPU met 8 GB VRAM | Gemma 4 12B / Gemma 3 12B (QAT) | Standaard: omschrijvingen, brieven, rapportinterpretatie |
| **Licht** | 8 GB RAM, eventueel alleen CPU | Gemma 4 E4B / Gemma 3 4B (QAT) | Classificatie, categorisatie, korte teksten |
| **Minimaal** | 4 GB RAM | Gemma 3 1B of 270M (QAT) | Alleen classificatie; of helemaal geen AI nodig |

**Wat de app in de onboarding aanbiedt (besluit LOKALE-AI-3, 30-10-2026).** De app beperkt de
keuze tot drie duidelijke maten. De schatting op schijf is inclusief de eigen llama.cpp-engine (geen
aparte runtime-download) en marge; de app controleert vóór het downloaden de werkelijke vrije ruimte.
Het geheugenadvies is indicatief (zie `PROVIDERS-REFERENTIE.md` §2.5 voor de bronnen en zekerheid).
Sinds 23-11-2026 (AI-LLAMA-3) is de catalogus een GGUF-catalogus met per bestand de exacte grootte en
SHA-256 (`packages/contracts/ai-artefacten.json`); de namen met een dubbele punt in de tabel hieronder
zijn de oude Ollama-namen en gelden alleen nog voor een Ollama die al op de computer draait.

| Maat | Model | Download | Totaal op schijf | Geheugenadvies | Voor |
|---|---|---|---|---|---|
| **Klein** (standaard) | `gemma-3-1b-it-Q4_K_M.gguf` | 806 MB | ca. 1,8 GB | vanaf 4 GB | Oudere of eenvoudige hardware; eenvoudigere antwoorden |
| **Middel** | `gemma-3-4b-it-Q4_K_M.gguf` | 2,49 GB | ca. 3,5 GB | 8–16 GB | Gewone laptop; balans tussen kwaliteit en verbruik |
| **Groot** | `gemma-4-12b-it-Q4_K_M.gguf` | 7,12 GB | ca. 8,1 GB | 16 GB of meer (VRAM of unified memory) | Krachtige hardware; hoogste kwaliteit |

De totale schijfmaat is het model plus 1 GB marge; er is geen aparte engine-download meer. De
exacte maten en hashes staan in `packages/contracts/ai-artefacten.json`. Een gevonden Ollama houdt
zijn eigen namen en maten; die staan in `PROVIDERS-REFERENTIE.md` §2.5 en gelden alleen voor die route.

De onbewaakte installatie (`--ai installeer` zonder `--model`) kiest **klein**. Naast de keuze staat
in de app een eerlijke melding: lokale modellen kunnen voor dit product voldoende zijn, maar
externe modellen zijn vaak intelligenter en hebben als nadeel dat ze geld kosten en dat gegevens
naar de AI-provider gaan. **Zolang de route *Lokaal* actief is, verstuurt de app niets naar een
externe AI-provider.** Kiest de gebruiker zelf de route *Extern* (besluit AI-EXTERN-1, 30-10-2026),
dan gaan de gegevens van die ene vraag naar de gekozen provider; zie §2.2.

**Toolaanroepen (besluit operator 25-11-2026, T9 en T10 van `docs/onderzoek/MCPC-0-TOOLAANROEPEN.md` §9).** Alleen
`gemma4` (Groot, en Gemma 4 E2B/E4B/12B waar de app die aanbiedt) krijgt toolaanroepen: Google noemt native functiecalling
voor de Gemma 4-familie (blog 2 april 2026, modelkaart 2026; zekerheid HOOG). `gemma3:1b` en `gemma3:4b` (Klein en Middel)
krijgen in de app **geen tools**: Google claimt voor Gemma 3 geen functiecalling (modelkaart 2025 zwijgt; zekerheid MIDDEL,
want Google ontkent het niet uitdrukkelijk) en de Ollama-bibliotheek toont het label `tools` alleen bij `gemma4`. De
standaardkeuze (Klein) verandert niet. De kwaliteit van toolkeuze per Gemma 4-maat is ONBEKEND tot de evalset van MCPC-6.

> Gemma is het referentiemodel omdat de Gemma-gewichten vrij beschikbaar zijn en de kleine
> varianten (QAT, 4-bit) op doorsnee kantoor-pc's draaien. **Elk lokaal model dat dezelfde
> aanroep-interface ondersteunt kan in de app worden ingesteld** — de software bindt niet aan één
> model.

### 2.1a Tokenbudget en context (AI-BUDGET-1, 23-11-2026)

De grens van een AI-taak is een **tokenbudget**, geen tekentelling. De app zet het contextvenster van
het lokale model expliciet (standaard 8192 tokens; het maximum per model wordt pas na een meting
verhoogd), trekt daar het uitvoerbudget van de functie en een veiligheidsmarge van 256 tokens vanaf,
en laat de prompt daarbinnen passen. Een functie met een groot uitvoerbudget, zoals de importmeting
met 40 rekeningen en 5.300 uitvoertokens, krijgt een eigen context (voorlopig 16.384 tokens, te
bevestigen met een meting) als het model en het werkgeheugen dat toelaten; het budgetbestand legt de som per functie vast. Grote
lijsten worden in delen verwerkt (bijvoorbeeld 25–50 regels per keer) met een zichtbare voortgang; de
app kapt nooit stil regels af. Een te grote taak geeft een
Nederlandse melding met de getallen en de herstelactie ("verwerk minder regels" of "kies een model met
een groter contextvenster"). Een ruwe providerfout over de context wordt daarnaar vertaald. De
absolute noodgrens wordt 32.000 tekens (`MAX_TAAK_TEKENS`, was 20.000) en blijft alleen als vangnet
bestaan; de tokenbudgetten zijn de normale grens.

Het budget per functie staat in `ai/taakbudget.json`; de standaard is 800 uitvoertokens en 8192
contexttokens. De proxy in `server/chat` houdt zijn eigen grenzen
(16.384 bytes en 2.000 uitvoertokens); de strengste grens wint en de app toont welke grens bindt. De
tokenizer van het geladen model is de bron voor de telling; alleen als die niet beschikbaar is,
gebruikt de app een conservatieve schatting en meldt dat.

### 2.2 Extern: de eigen sleutel van de gebruiker (optioneel, expliciet)

Sinds besluit AI-EXTERN-1 (30-10-2026) kan de gebruiker naast een lokaal model ook een **externe
provider met zijn eigen API-sleutel** gebruiken. Dat is een bewuste keuze met gevolgen, en de app
toont die gevolgen vóór de keuze. Het volledige ontwerp staat in
[`docs/AI-ARCHITECTUUR.md`](../docs/AI-ARCHITECTUUR.md) §3–§6.

| Provider | Soort | Sleutel | Bijzonderheden |
|---|---|---|---|
| OpenRouter | OpenAI-compatibel | eigen sleutel | Geeft toegang tot veel modellen van derden via één sleutel |
| OpenAI | OpenAI-compatibel | eigen sleutel | JSON-schema-modus |
| Google Gemini | OpenAI-compatibel | eigen sleutel | De modellenlijst is geen betrouwbare aanwijzing voor beschikbaarheid (PROVIDERS-REFERENTIE §2.4) |
| Mistral | OpenAI-compatibel | eigen sleutel | JSON-object-modus |
| Anthropic | native Messages API | eigen sleutel | Niet via de OpenAI-compatibele laag (niet voor productie bedoeld) |
| DeepSeek (**China**) | OpenAI-compatibel | eigen sleutel | Rechtstreeks `api.deepseek.com`; opslag in China en Chinees recht, dus een verplichte China-bevestiging, het label *Chinese aanbieder* en een vlag. Vaste modellen: `deepseek-flash` en `deepseek-v4-pro` (besluit AI-DS-1, 15-11-2026) |
| Eigen adres | OpenAI-compatibel | optioneel | Alleen https, of http naar het eigen apparaat |

**Wat de app belooft en wat niet.**

| Belofte | Route *Lokaal* | Route *Extern* |
|---|---|---|
| Er gaat niets van de computer af | Ja | **Nee.** De vraag en de gegevens die die vraag nodig heeft, gaan naar de gekozen provider |
| Werkt zonder internet | Ja | Nee |
| Kost geld | Nee | Ja, per token, betaald aan de provider met de eigen sleutel |
| Kwaliteit | Voldoende tot goed, afhankelijk van het model | Meestal duidelijk beter in taal, uitleg en herkenning |
| Sleutelopslag | Niet nodig | Windows Credential Manager; nooit in een bestand, database of log |

**Wat er per functie meegaat** staat in een kaart vóór de eerste uitvoering op een externe route
(`docs/AI-ARCHITECTUUR.md` §6.2). Nooit mee: BSN-nummers, volledige IBAN's van derden,
wachtwoorden, sleutels en de inhoud van andere administraties.

**Standaard staat lokaal aan.** Zonder lokaal model blijft de software volledig bruikbaar:
alle rekenkundige taken, sjablonen, regels, koppelingen, rapportages en BTW-aangifte werken
zonder AI. Alleen de optionele tekstfuncties vallen dan terug op sjablonen.

---

## 3. Wat de AI wél en niet doet

| Taak | Door de AI? | Door de rekenkern? | Toelichting |
|---|---|---|---|
| BTW-bedrag berekenen | ❌ | ✅ | Exacte berekening uit tarief en nettobedrag |
| BTW-aangifte-rubrieken vullen | ❌ | ✅ | Uit de geboekte BTW-regels |
| ICP-totaal controleren | ❌ | ✅ | Gelijkheid rubriek 3b ↔ ICP |
| Jaarrekening-cijfers | ❌ | ✅ | Uit de proefbalans |
| Afschrijving berekenen | ❌ | ✅ | Volgens gekozen methode |
| Leverancier uit een factuur halen | ✅ | deels | AI leest, regels bevestigen op IBAN/BTW-nr |
| Grootboekrekening voorstellen | ✅ | deels | AI voorstelt, deterministische regels scoren |
| Factuurregel-omschrijving | ✅ | ❌ | |
| Herinneringsbrief schrijven | ✅ | sjabloon | Sjabloon als basis |
| Jaarrekening-toelichting schrijven | ✅ | ❌ | Altijd als **concept** |
| Rapport interpreteren | ✅ | cijfers uit de rekenkern | AI vertelt, cijfers zijn vast |
| BTW-tarief bepalen | ✅ | regels | Bij twijfel → gebruiker |
| Aangifte verzenden | ❌ | ❌ | **Altijd mens** |

---

## 4. Ontlasting per processtap — wie doet het werk

| Processtap | Vroeger (handmatig) | Met dit product |
|---|---|---|
| Bankafschrift ophalen | Downloaden, converteren, importeren | **Open Banking** haalt mutaties op; CAMT.053/054 in |
| Mutaties herkennen | Per regel grootboek kiezen | AI voorstelt grootboek + tegenpartij op basis van eerdere boekingen; één klik akkoord |
| Betaling koppelen aan factuur | Zoeken en koppelen | **Automatische match** op bedrag + referentie |
| Bon/factuur inboeken | Typen | **OCR/vision** leest; AI kiest grootboek; goedkeuren |
| Leverancier aanmaken | Handmatig | **Automatisch** uit BTW-nummer/IBAN; VIES-controle |
| BTW-aangifte | Alles nalopen | **Rekenkern** zet klaar; **21-puntencontrole**; alleen verzenden |
| ICP | Overtypen uit facturen | **Automatisch** uit 0%-facturen; aansluitcontrole |
| Jaarrekening | Excel | **Generator** uit boekingen; AI schrijft toelichtingen; SBR-validatie |
| Brieven | Zelf schrijven | **Sjabloon + AI** in eigen toon |
| Rapport begrijpen | CijfersInterpreteren | **Assistent**: "waarom daalt de marge?" → tekst met cijfers |
| Nieuwe administratie | Alles zelf inrichten | **Generator**: schema, BTW, sjablonen, nummerreeksen, voorbeelden |
| Debiteuren opvolgen | Bellen, schrijven | **Agent** stelt herinneringen op en verstuurt volgens beleid |
| Migratie | Handmatig mappen | **Migratie-agent** stelt mapping voor |

---

## 5. Functionele eisen aan het AI-onderdeel

1. **Offline.** In lokaal profiel werken G2 en G3 zonder internetverbinding.
2. **Herleidbaar.** Elke AI-uitkomst bevat model, prompt-versie en invoer; zichtbaar in de UI.
3. **Goedkeuring.** Generatieve boekingen, aangiften en jaarrekeningen vereisen akkoord.
4. **Terugval.** Geen model beschikbaar → sjablonen en regels nemen over; de UI meldt dit.
5. **Leren van correcties.** Elke correctie wordt een in-context voorbeeld; de volgende suggestie
   verbetert. Correcties zijn per administratie én (optioneen) deelbaar via template.
6. **Zelflerend zonder cloud.** Verbeteringen blijven lokaal in de administratie.
7. **Privacy.** Lokaal = geen dataverlating. Cloud alleen na toestemming; de app toont de
   meegestuurde gegevens vóór verzending.
7a. **Vrije keuze van aanbieder (besluit AI-VRIJ-1, 14-11-2026).** De gebruiker mag elk AI-model en
   elke AI-aanbieder voor elke functie gebruiken; geen functie of gegevensklasse is beperkt tot
   lokale, Europese of eigen-sleutelmodellen. De app toont bij het kiezen van een aanbieder en naast
   de keuze per functie waar de dienst draait (land of regio en aanbieder, uit de
   aanbiederscatalogus) of "Locatie onbekend", en de gebruiker beslist. Toestemming per functie,
   het vastleggen van elke prompt (AI-ZICHT-1) en pseudonimisering via internet blijven. Dit besluit gaat
   alleen over AI.
7b. **Loongegevens (O-12 vervallen door het besluit van de operator van 25-11-2026, AI-PROXY-VRIJ-1).**
   Een functie die echt met loon rekent (K4 `loon`, zoals A23 en A242) mag naar elk niveau (Lokaal,
   Europees, Eigen sleutel, Gratis en DeepSeek via de Hub), altijd na het volledige toestemmingsscherm per
   functie; via internet worden namen, adressen, IBAN's, e-mail, telefoon, KvK-, btw- en BSN-nummers en geboortedata worden vervangen door codes (ook personeelsnummers, BIC's, kentekens en URL's; F-detectoren in
   `pseudoniem.rs`) en in het antwoord teruggezet, elke prompt wordt vastgelegd (AI-ZICHT-1) en bij
   China geldt de bevestiging. Een BSN gaat nooit naar een model. Sinds AI-PROXY-VRIJ-2 mogen ook
   gezondheidsgegevens (bijzondere persoonsgegevens, AVG art. 9) met toestemming naar elk niveau; het
   toestemmingsscherm noemt ze en dat de gebruiker verantwoordelijk is voor een grondslag. (Tot 25-11-2026 gold O-12: K4-loon alleen lokaal.) De importmapping A11 rekent niet met loon en is K3: na de schuilnamen
   (F1320) mag zij met toestemming ook naar Europees, eigen sleutel of Gratis. Sinds A11-SPLITS-1
   (30-11-2026) valt de documentimport (prompt 91, de volledige documenttekst) niet meer onder A11 maar
   onder **A242**: K4 (`loon`, `gezondheid`), op elk niveau en altijd met toestemming.
   Sinds A11-GEVOELIG-1 (30-11-2026) geldt hetzelfde slot voor de kolomkoppeling A11 van een
   gegevenstabel met loon-, BSN- of verzuimgegevens: herkend aan de kolomnaam (loon, lonen, salaris,
   brutoloon, nettoloon, bsn, sofinummer, burgerservicenummer, ziekte, verzuim; een woord dat op `loon`
   of `salaris` eindigt) of aan een BSN volgens de elfproef in de voorbeeldwaarden. Dan K4 `loon`,
   met de toestemming van A242; een model op deze computer is de eerste keus, en sinds AI-PROXY-VRIJ-2
   (25-11-2026, vervangt de lokale grens van A11-GEVOELIG-1) mag de tabel zonder lokaal model ook via
   internet, gepseudonimiseerd.
   Samenstellingen als *loonkosten* en namen van grootboekrekeningen (*Lonen en salarissen*) tellen
   niet: een rekeningschema bevat geen persoonsgegevens.
8. **Licenties.** Bij het kiezen van een model toont de app de licentievoorwaarden (Gemma heeft
   eigen voorwaarden) en bevestigt de gebruiker.
9. **Geen stilzwijgend boeken.** Uitzondering: door de gebruiker ingestelde Autopilot-regels met
   harde grenzen (maxbedrag, specifieke tegenpartij, specifieke rekening).

---

## 6. Installatie- en beheerervaring (functioneel)

| Stap | Wat de gebruiker ziet |
|---|---|
| 1 | Bij eerste gebruik: *"AI-functies verbeteren je administratie. Wil je een lokaal model installeren?"* met knop **Model zoeken** |
| 2 | Lijst met modellen, Nederlandstalig beschreven, met groottte, geheugengebruik en functies |
| 3 | Download met voortgang; daarna één klik *Installeren* |
| 4 | Bij te weinig geheugen: aanbeveling voor een kleiner model of CPU-modus |
| 5 | Instellingen → AI: model kiezen/verwijderen, per functiegroep aan/uit, prompts aanpassen, feedback bekijken |

De applicatie blijft **volledig functioneel zonder model**. AI is een versneller, geen vereiste.