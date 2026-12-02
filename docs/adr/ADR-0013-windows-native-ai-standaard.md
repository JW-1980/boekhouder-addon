# ADR-0013 — Windows-native AI als standaard; Gemma alleen als terugval

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd — **achterhaalt** ADR-0009 §2 (Gemma 4 als standaardmodel) en ADR-0012 §3
(Ollama + Gemma als referentieroute). ADR-0012 §1 (runtimedetectie), §2 (Windows-OCR als eerste stap)
en §4 blijven gelden.
**Datum:** 16-10-2026
**Betrokken:** operator, kernteam

## Context

De operator besluit (16-10-2026): **"In plaats van standaard Gemma te gebruiken, gebruik de
Windows Native AI Stack."**

De feiten uit `docs/WINDOWS-AI-EVALUATIE.md` (bron per feit daar) die dit besluit begrenzen:

| Onderdeel van de Windows-stack | Wat het kan | Waar het werkt |
|---|---|---|
| `Windows.Media.Ocr` | Tekst lezen van bonnen en facturen, zonder download | Windows 10 en 11, met taal `nl-NL` — **gebouwd** (`crates/boekhoud-ocr`) |
| Phi Silica / Aion (Windows AI APIs) | Taalmodel op het apparaat | Alleen Windows 11 op Copilot+ pc's (NPU); vraagt een Limited Access Feature-token en package identity; Nederlands niet gedocumenteerd; Phi Silica wordt in 2027 vervangen door Aion |
| Foundry Local (Microsoft) | Lokale open modellen via een SDK, NPU/GPU/CPU | Windows 11 (Windows 10 **ONBEKEND**); **downloadt wel** een model; preview |
| Windows ML | ONNX-runtime | Vraagt zelf een model en een eigen LLM-lus |

## Besluit

1. **De standaard is de Windows-native stack**, in deze volgorde, op basis van runtimedetectie
   (ADR-0012 §1):
   1. **Lezen van documenten:** altijd `Windows.Media.Ocr` (gebouwd), met de harde regel uit
      ADR-0012 §2.
   2. **Taalmodel op het apparaat:** de Windows AI APIs (Phi Silica, later Aion) **als** de pc dat
      ondersteunt en de toegang (LAF-token, package identity) geregeld is.
   3. **Anders:** Foundry Local als Microsoft-runtime, met een model naar keuze — dit is een
      **download**, met dezelfde uitleg en voortgangsbalk als in ADR-0009 §5.
2. **Gemma via Ollama is alleen nog een terugval**, bijvoorbeeld op Windows 10 als Foundry Local daar
   niet werkt, of op verzoek van de gebruiker. Het is niet meer de voorgeselecteerde keuze.
3. **Cloudproviders** (ADR-0009 §3) en **geen AI** blijven keuzes; alles werkt zonder AI.
4. Het keuzescherm *AI instellen* toont alleen wat op deze pc werkt en zegt eerlijk wanneer een
   Windows-taalmodel niet beschikbaar is en wat dat betekent.

## Gevolgen

**Positief**
- Geen modeldownload nodig voor het lezen van bonnen; op Copilot+ pc's ook niet voor het taalmodel.
- Aansluiting op het platform van de doelgroep (Windows).

**Negatief / beperkingen (eerlijk vermeld)**
- Op de meeste huidige zakelijke laptops (Windows 10, Windows 11 zonder NPU) is **geen ingebouwd
  Windows-taalmodel** beschikbaar; daar betekent "Windows-native" voor het taalmodel: Foundry Local
  (download) of terugval.
- Phi Silica/Aion vraagt toegang bij Microsoft (LAF-token) en package identity; voor een
  Tauri-app (geen MSIX) is dat **ONBEKEND** en moet het worden uitgezocht.
- Nederlandstalige kwaliteit van Phi Silica/Aion en de Foundry-modellen is **ONBEKEND** en moet
  worden gemeten vóór het als standaard aan gebruikers wordt aangeboden.
- Foundry Local is preview; de REST-laag kan wijzigen.

## Wat er gebouwd moet worden

| # | Taak |
|---|---|
| W1 | Runtimedetectie in de app: OCR-talen, Copilot+/NPU, beschikbaarheid Windows AI APIs, Foundry Local, Ollama |
| W2 | Prototype Phi Silica/Aion vanuit Rust/Tauri (`windows`-crate, package identity via sparse package?) — haalbaarheid en LAF-procedure |
| W3 | Foundry Local-adapter via de SDK (prototypes P1–P7 uit `docs/WINDOWS-AI-EVALUATIE.md`) |
| W4 | Keuzescherm *AI instellen* aanpassen: Windows-native voorgeselecteerd waar beschikbaar; Gemma als terugval |
| W5 | Meting Nederlandstalige kwaliteit per route op dezelfde evalsets (`ai/evals/`) |

## Gerelateerd

ADR-0008 · ADR-0009 · ADR-0012 · `docs/WINDOWS-AI-EVALUATIE.md` · `crates/boekhoud-ocr` · `crates/boekhoud-ai`
