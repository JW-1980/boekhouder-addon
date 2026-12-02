# ADR-0009 — AI-runtime en providers: lokaal Gemma via Ollama, optioneel cloud via OpenAI-compatibele en Anthropic-API

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 15-10-2026
**Betrokken:** kernteam, operator

## Context

Het product gebruikt AI om de gebruiker te ontlasten (`ai/modellen.md`, ADR-0008). De operator
vraagt (15-10-2026):

1. Een **lokaal Google Gemma-model** waar dat nut heeft.
2. De mogelijkheid om een **slimmere AI** te kiezen via **OpenRouter** en andere grote providers.
3. Het downloaden van Gemma **tijdens de installatie of bij het eerste gebruik van AI**, in beide
   gevallen met uitleg **waarom**, **welke andere opties** er zijn, en een **voortgangsbalk**.

Feiten (bron: `ai/PROVIDERS-REFERENTIE.md`, met bron-URL per feit):

| Feit | Stand |
|---|---|
| OpenRouter, OpenAI, Google Gemini, Mistral en Ollama bieden een OpenAI-compatibel `chat/completions`-endpoint | geverifieerd |
| Anthropic biedt de eigen Messages API; de OpenAI-compatibele laag is volgens Anthropic **niet** bedoeld voor productie | geverifieerd |
| Ollama: `POST /api/pull` streamt voortgang per laag (`status`, `digest`, `total`, `completed`); een afgebroken download hervat waar hij stopte | geverifieerd |
| Ollama: Windows-installer `OllamaSetup.exe`, installeert zonder adminrechten; licentie MIT | geverifieerd (adminrechten via secundaire bron) |
| Stille installatie-opties van de Ollama-installer | **ONBEKEND** officieel |
| Gemma 4: Apache 2.0. Gemma 3 en ouder: Gemma Terms of Use | geverifieerd |
| Commercieel gebruik onder de Gemma Terms of Use | **ONBEKEND** (niet expliciet geregeld) |
| Volledige Apache 2.0-tekst voor Gemma 4 gelezen | **nee** — open punt vóór release |
| Ollama is op de ontwikkelmachine niet geïnstalleerd | geverifieerd |

## Besluit

### 1. Lokale runtime: Ollama als apart proces

Het product start of gebruikt een **lokaal draaiende Ollama** (`http://localhost:11434`). Het
bundelt geen modelgewichten in de installer en compileert geen inferentie-engine in.

### 2. Standaard lokaal model: Gemma 4

| Profiel (`ai/modellen.md`) | Model | Download (bron: bereik) |
|---|---|---|
| Licht | `gemma4:e2b` | 4,6–7,5 GB |
| Gemiddeld (standaard) | `gemma4:e4b` | 6,6–9,5 GB |
| Uitgebreid | `gemma4:12b` | 7,7–8,0 GB |

Gemma 4 wordt gekozen boven Gemma 3 omdat Gemma 4 onder **Apache 2.0** valt; bij Gemma 3 is
commercieel gebruik niet expliciet geregeld. **Vóór de eerste release** moet de volledige
licentietekst worden gelezen en bevestigd (VOORTGANG, open punt). De gebruiker kan elk ander
Ollama-model kiezen.

### 3. Cloudproviders via twee adapters

| Adapter | Providers |
|---|---|
| **OpenAI-compatibel** (`/chat/completions`, Bearer-token) | OpenRouter (standaard voor "slimmere AI": één sleutel, veel modellen), OpenAI, Google Gemini, Mistral, Ollama |
| **Anthropic Messages API** (`x-api-key`, `anthropic-version`) | Anthropic |

Nieuwe OpenAI-compatibele providers zijn **configuratie** (basis-URL + model), geen code.

### 4. Sleutels

API-sleutels staan **nooit** in de database of in een configuratiebestand in platte tekst. Op
Windows in de **Windows Credential Manager** (via de desktop-bridge, ADR-0004); voor ontwikkeling
mag een omgevingsvariabele (`OPENROUTER_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`,
`MISTRAL_API_KEY`, `ANTHROPIC_API_KEY`). Sleutels worden nooit gelogd.

### 5. Wanneer en hoe Gemma wordt gedownload

Het downloaden gebeurt **nooit stilzwijgend**. Er zijn twee momenten, met hetzelfde scherm:

| Moment | Uitwerking |
|---|---|
| **Direct na installatie** (eerste start) | De onboarding toont het AI-keuzescherm. "Tijdens de installatie" wordt zo gerealiseerd: een eigen pagina in de Windows-installer (MSI/NSIS) zou de download buiten de app laten plaatsvinden, zonder hervatten en zonder de foutafhandeling van de app. |
| **Eerste keer dat AI nodig is** | Heeft de gebruiker de keuze overgeslagen, dan verschijnt hetzelfde scherm op het moment dat een AI-functie wordt gebruikt. |

Het keuzescherm toont altijd:
1. **Waarom:** wat AI hier doet (bonnen lezen, voorstellen doen) en dat alle boekhoudfuncties ook
   zonder AI werken.
2. **De opties:** (a) lokaal Gemma — privé, offline, gratis, maar een download van X GB; (b) een
   cloudprovider zoals OpenRouter — slimmer en geen download, maar gegevens gaan naar de provider
   en er zijn kosten; (c) geen AI.
3. **Wat er precies gebeurt:** welk model, hoe groot, waar het wordt opgeslagen, en dat het bij
   een onderbreking hervat.
4. **Een voortgangsbalk** met verwerkte en totale grootte, met **annuleren**. De totaalvoortgang is
   de som van `completed` gedeeld door de som van `total` over de lagen die tot dan toe zijn
   gemeld. Omdat Ollama geen vaste aggregatieregel documenteert, kan de balk bij een nieuwe laag
   even terugvallen; de UI toont daarom ook de huidige stap ("model ophalen", "controleren").

Is Ollama niet geïnstalleerd, dan legt het scherm uit dat Ollama nodig is (gratis, MIT, ±installeert
zonder adminrechten) en biedt het aan de officiële installer te downloaden en te starten. Omdat de
stille installatie-opties niet officieel bevestigd zijn, draait de installer **zichtbaar**.

### 6. Toestemming

Een cloudprovider wordt pas gebruikt na expliciete toestemming per provider; vóór het eerste
verzoek ziet de gebruiker welke gegevens worden meegestuurd (ADR-0008, `ai/modellen.md`).

## Gevolgen

**Positief**
- Gemma lokaal zonder Hugging Face-account of -token; download met hervatten en voortgang.
- Eén adapter dekt vijf providers; OpenRouter geeft met één sleutel toegang tot veel modellen.
- Model- en providerkeuze blijven gebruikersconfiguratie; het product bindt aan geen enkel model.

**Negatief**
- Ollama is een extra installatie en een extra proces.
- De downloadgrootte (4,6–9,5 GB) vraagt een duidelijke uitleg; de exacte grootte per variant is
  niet gedocumenteerd en wordt uit de eerste `total`-waarden afgeleid.
- Twee adapters (OpenAI-compatibel en Anthropic) moeten worden onderhouden.

## Alternatieven

| Alternatief | Waarom verworpen |
|---|---|
| Inferentie inbouwen (llama.cpp in de app) | Grotere en complexere build; Gemma-gewichten op Hugging Face vragen acceptatie van de voorwaarden met een account |
| LM Studio als runtime | Geen open licentie gevonden; geen gedocumenteerde download-API met voortgang in het feitenblad |
| Model meeleveren in de installer | Installer van vele GB, ook voor gebruikers die geen AI of een cloudprovider willen |
| Alleen OpenRouter | Geen offline- en privacyoptie; strijdig met local-first (ADR-0003) |
| Anthropic via de OpenAI-compatibele laag | Volgens Anthropic niet bedoeld voor productie |

## Open punten

| # | Punt | Vóór |
|---|---|---|
| 1 | Volledige Apache 2.0-tekst van Gemma 4 lezen en commercieel gebruik bevestigen | eerste release |
| 2 | Officiële stille installatie-opties van Ollama vinden of verwerpen | installerontwerp |
| 3 | Echte installer-pagina (MSI/NSIS) als extra naast de onboarding? | operator |

## Gerelateerd

`ai/modellen.md` · `ai/PROVIDERS-REFERENTIE.md` · ADR-0004 · ADR-0008 · `ai/ONBOARDING.md`
