# ADR-0001 — Boekhoudkern in Rust, gedeeld via WebAssembly

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 15-10-2026
**Betrokken:** kernteam

## Context

Het product draait in twee clients (web en native Windows) die **exact dezelfde** boekhoudregels
moeten toepassen. Dat is niet een wens maar een eis: als de webclient de BTW anders berekent dan
de desktop-app, is één van beide fout, en de gebruiker weet niet welke.

De kern moet:
- **exact** rekenen (geld, tarieven, afschrijvingen, BTW-aangifte);
- **deterministisch** zijn — dezelfde invoer geeft altijd dezelfde uitkomst;
- **volledig offline** draaien, zonder netwerk;
- snel genoeg zijn om rapporten te tonen over miljoenen boekingen;
- in twee runtimes bruikbaar zijn (browser en desktop).

Daarnaast is de AI-aanpak een kernonderdeel: het model *voorstelt*, maar **de rekenkern beslist**.
Dat betekent dat de kern een harde, onveranderlijke grens moet vormen tussen wat een taalmodel mag
doen en wat rekenkundig vastligt.

## Besluit

De volledige boekhoud- en fiscale kern wordt geschreven in **Rust**, als één crate
(`boekhoud-core`), met daarin:

- `ledger` — boekingen, regels, dubbelzijdigheid, perioden, locken
- `vat` — tarieven, BTW-codes, aangifte-rubrieken, ICP, OSS, KOR, verrekening
- `accounts` — rekeningsschema en RGS-brugstaat
- `assets`, `stock`, `reports`, `yearend`, `rules`, `fiscal`, `ai`

De crate wordt:
- **native** gecompileerd voor de desktop-client (Tauri gebruikt de Rust-backend direct);
- naar **WebAssembly** gecompileerd voor de webclient.

Daarmee is er **één** implementatie van de boekhoudregels, niet twee. De testset dekt beide.

**Regels die in deze crate gelden:**
1. Geen `f32`/`f64` voor geld — overal `rust_decimal` (`Decimal`).
2. Afronden HALF_UP **per regel**, daarna sommatie. Nooit afronden op totalen.
3. Geen netwerk-I/O, geen database, geen bestanden. De kern is pure en offline uitvoerbaar.
4. De kern importeert niets uit de infrastructuurlaag.
5. Fiscale gegevens dragen een geldigheidsdatum; een tariefwijziging herschrijft nooit historie.
6. Elke functie die een getal teruggeeft heeft een unittest met een gouden verwachtingswaarde.
7. AI-uitkomsten komen binnen via een aparte module en worden vóór gebruik gevalideerd.

## Gevolgen

**Positief**
- Web en desktop kunnen niet uit elkaar lopen — dat is een blijvende garantie, geen discipline.
- De correctheid van de boekhouding is compile-time en test-time af te dwingen, niet door review.
- Determinisme maakt de 21-puntencontrole, de BTW-aangifte en de jaarrekening reproduceerbaar.
- Geen garbage collector: de kern blijft voorspelbaar onder langdurige rapportagelast.
- Rust is goed in het verwerken van grote datasets (proefbalans over miljoenen regels).

**Negatief**
- De kern is niet herbruikbaar in een Node.js-omgeving; JS-consumenten gaan via WASM.
- Het Rust-ecosysteem is kleiner dan dat van TypeScript: meer zelf te schrijven.
- Een ontwikkelaar die alleen TypeScript kent, kan niet aan de kern werken zonder Rust te leren.
- WASM heeft een opstartkosten die we in de webclient moeten afvangen.

**Kosten die we accepteren:** de investering in Rust-kennis en een wat langere opstarttijd voor
een nieuwe codebase.

## Alternatieven

| Alternatief | Waarom verworpen |
|---|---|
| **Alles in TypeScript** | Zelfde code voor beide clients, maar de rekenkern krijgt dan geen compile-time garantie op exacte berekening. Voor een boekhoudkundige kern is dat een te grote afweging. |
| **Kern in .NET/C#** | Uitstekend voor de Windows-brug, maar de webclient zou dan JS-naar-WASM-compilatie nodig hebben via een extra laag. |
| **Kern in C#/.NET WASM** | Bruikbaar, maar brengt een grote runtime mee naar de browser. |
| **Kern in Rust + tweede implementatie in TypeScript voor de web** | Twee implementaties van de fiscaliteit; het risico op afwijking is per definitie aanwezig. |
| **Rekenwerk volledig naar de server** | Breekt het local-first-uitgangspunt: offline boekhouden zou onmogelijk worden. |
| **Python-kern** | Ongeschikt voor een binary die in een browser moet draaien. |

## Gerelateerd

`TECHNIEK-ONTWERP.md` §2.1, §3 · `docs/adr/ADR-0004` (desktop-shell) · `ADR-0008` (promptlaag)