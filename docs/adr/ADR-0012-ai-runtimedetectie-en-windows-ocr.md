# ADR-0012 — AI: runtimedetectie, Windows-OCR als eerste stap, Foundry Local voorwaardelijk

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd — **achterhaalt ADR-0009 gedeeltelijk** (§1 lokale runtime, §5 keuzescherm);
de overige delen van ADR-0009 blijven gelden.
**Datum:** 16-10-2026
**Betrokken:** kernteam, operator

## Context

De operator vroeg (16-10-2026) of op Windows het downloaden van Gemma overbodig is, gezien de
AI-mogelijkheden die Windows zelf biedt (Windows AI APIs met Phi Silica, OCR, Foundry Local,
Windows ML). Onderzoek met bron per feit: `docs/WINDOWS-AI-EVALUATIE.md` (16-10-2026).

| Onderdeel | Bevinding (samengevat; bronnen in het rapport) |
|---|---|
| Phi Silica (Windows AI APIs) | Alleen Windows 11 op Copilot+ PC's (NPU) of bepaalde GPU's in het Insider-kanaal; Limited Access Feature-token en package identity vereist; ±3,5K tokens context; Nederlands niet in de officiële taallijst; wordt vanaf januari 2027 vervangen door Aion |
| Nieuwe Text Recognition API | Alleen Copilot+ (NPU); Nederlands niet gedocumenteerd |
| Klassieke `Windows.Media.Ocr` | Windows 10 en 11, geen modeldownload, geen package identity; Nederlands beschikbaar als de taalcomponent `nl-NL` is geïnstalleerd (op de ontwikkelmachine aanwezig); levert alleen tekst; kwaliteit op Nederlandse bonnen **ONBEKEND** |
| Foundry Local | Rust-SDK (MIT), JSON-schema-uitvoer, downloadvoortgang en annuleren, ARM64; downloadt **wel** modellen; Gemma niet aantoonbaar in de catalogus; CLI/REST preview; Windows 10 **ONBEKEND**; CLI mag niet worden meegeleverd |
| Windows ML | Runtime zonder model; zelf model en LLM-lus bouwen; niet direct inzetten |
| Semantic Kernel | .NET/Python/Java; niet relevant voor de Rust-stack |

Conclusie: voor de meeste gebruikers (Windows 10 en gewone Windows 11-pc's) blijft een
modeldownload nodig voor een taalmodel. Wél kan het **lezen van bonnen** op elke Windows-pc
beginnen zonder download.

## Besluit

### 1. Runtimedetectie

De app stelt bij het opstarten vast wat de pc kan (OCR-talen, Ollama aanwezig, Foundry Local
beschikbaar, geheugen, NPU/GPU) en het keuzescherm *AI instellen* toont **alleen opties die op deze
pc werken**, met de reden als iets niet kan.

### 2. Windows-OCR als eerste stap voor bonnen

Op Windows wordt `Windows.Media.Ocr` met `nl-NL` de eerste stap bij het lezen van bonnen en
facturen, ook **zonder** taalmodel. Ontbreekt de taalcomponent, dan legt de app uit hoe die via
Windows-instellingen wordt toegevoegd. Harde regel (invariant I5): elk bedrag dat een model uit de
tekst haalt, moet **letterlijk** in de OCR-tekst voorkomen, en het totaal moet door de rekenkern
kloppen; anders gaat de bon naar *Hulp nodig*.

### 3. Lokaal taalmodel

Ollama met Gemma 4 blijft de **referentieroute** (ADR-0009 §2): het is de enige geverifieerde route
met Windows 10-ondersteuning en beeldinvoer. Foundry Local wordt een **tweede runtime**, uitsluitend
via de SDK en met telemetrie uit, **pas nadat** de prototypes P1–P7 uit
`docs/WINDOWS-AI-EVALUATIE.md` zijn geslaagd. Tot die tijd is Foundry Local **niet** beschikbaar
in het product.

### 4. Niet

Geen afhankelijkheid van Phi Silica of Aion; herbeoordelen na de uitrol van Aion (januari 2027).
Geen directe inzet van Windows ML of Semantic Kernel.

## Gevolgen

**Positief**
- Bonnen lezen werkt op elke Windows-pc zonder download (onder voorbehoud van de kwaliteit, P-test).
- Het keuzescherm belooft niets wat de pc niet kan.

**Negatief**
- Een extra OCR-pad naast het beeldmodel; twee wegen om te testen.
- Foundry Local blijft voorlopig buiten het product.

## Open punten

| # | Punt |
|---|---|
| 1 | Prototype OCR op echte Nederlandse bonnen: herkenningskwaliteit en veldextractie |
| 2 | Prototypes P1–P7 voor Foundry Local (Windows 10, catalogus, `response_format`, hervatten) |
| 3 | Windows 10 is sinds 14-10-2025 buiten ondersteuning bij Microsoft, terwijl het product Windows 10 1809+ belooft — besluit operator |

## Gerelateerd

ADR-0009 · ADR-0008 · `docs/WINDOWS-AI-EVALUATIE.md` · `ai/modellen.md`
