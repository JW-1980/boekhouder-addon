# ADR-0004 — Tauri 2 als Windows-shell, niet Electron

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 15-10-2026
**Betrokken:** kernteam

## Context

Het product moet als **native standalone-applicatie voor Windows 10+** draaien, naast de webclient.
De eisen:

- Volledig offline boekhouden;
- Apparaatintegratie: scanners (WIA/TWAIN), kassasystemen, printers, credential store;
- Sneltoetsen, contextmenu's, systeemintegratie zonder dat het een webpagina blijft;
- Distributie zonder adminrechten, met automatische updates;
- Geen concessies aan de functionele pariteit: beide clients hebben dezelfde schermen.

## Besluit

**Tauri 2** als desktop-shell, met de Rust-backend (`boekhoud-core` uit ADR-0001) als backendproces.

| Aspect | Uitwerking |
|---|---|
| Renderer | De systeem-WebView (Edge WebView2 op Windows), dezelfde UI-build als de webclient |
| Backend | De Rust-kern draait in het Tauri-proces — **geen** extra tussenlaag |
| Distributie | **MSI/MSIX per gebruiker** (geen admin vereist) plus een portable variant |
| Updates | Ondertekende update-manifesten, gefaseerde uitrol (5% → 25% → 100%) met terugrol |
| Ondertekening | Authenticode met EV-certificaat |
| Doel | Windows 10 build 1809+ en Windows 11, x64 **en** ARM64; optioneel een x86-compatibility build |

Voor Windows-APIs waarvoor Rust geen volwassen binding heeft, komt er een **dunne .NET 8-brug**
(`desktop-bridge`): scanner-bridge (WIA/TWAIN), kassa-COM, printbrug en Windows Credential
Manager. In die brug komt **geen** boekhoudlogica.

## Gevolgen

**Positief**
- Installer is ordegrootte kleiner dan bij Electron, en gebruikt veel minder geheugen in idle.
- De Rust-kern is de backend — geen tweede implementatie, geen IPC-laag die gegevens herformatteert.
- De UI-build is **dezelfde** als voor de webclient, dus functionele pariteit is geen apart werk.
- WebView2 staat al op vrijwel elke Windows 10/11-machine; geen extra runtime-download.
- Minder aanvalsoppervlak: geen gebundelde Chromium-release die bijgewerkt moet worden.
- Rust-backend betekent echte systeemintegratie via plugins.

**Negatief**
- De systeem-WebView verschilt per Windows-versie; we moeten een minimale versie afdwingen en
  waar nodig een eigen WebView meeleveren.
- Sommige native integraties (kassa-COM) blijven afhankelijk van de .NET-brug.
- Tauri 2 is jonger dan Electron; het ecosysteem is kleiner, wel volwassen genoeg.
- Een developer die van Electron komt, moet Tauri leren.

## Alternatieven

| Alternatief | Waarom verworpen |
|---|---|
| **Electron** | Veel grotere installer en veel meer geheugenverbruik. De Rust-kern is toch al de kern, dus Electron zou de kern in een Node-proces draaien in plaats van als native backend. Consistent Chromium is een voordeel, maar weegt niet op tegen installatiegrootte en resourcegebruik voor een kantoor-pc die de hele dag draait. |
| **.NET MAUI / Avalonia** | Sterk in native UI, maar dan hebben we twee UI-codebases (een web- en een native) en dus twee implementaties van schermen en toegankelijkheid. Dat is precies wat we niet willen. |
| **Wails** | Rust + WebView, maar minder volwassen ecosysteem en minder plugin-ondersteuning. |
| **Flutter Desktop** | Goede rendering, maar een heel ander UI-paradigm; de gedeelde componentbibliotheek met de webclient valt weg. |
| **Alleen web (PWA)** | Kan geen scanners, kassasystemen of printers aan; bovendien geen "standalone native app" zoals gevraagd. |

## Gerelateerd

`TECHNIEK-ONTWERP.md` §2.4, §2.5 · `ADR-0001` (kern) · `ADR-0005` (webclient)