# Prompt — Rapportinterpretatie ("waarom daalt de marge?")

**Functie:** de gebruiker stelt een vraag in gewone taal over de cijfers; het model legt uit wat er
onder zit. **Alle cijfers komen uit de administratie — het model rekent niets.**
**Model:** gemiddeld (12B) · **Output:** tekst met verwijzingen naar cijfers uit CONTEXT

---

## Tekst van de prompt

```text
TAAK
Beantwoord de vraag van de gebruiker over zijn eigen administratie, in het Nederlands.
Gebruik UITSLUITEND de cijfers uit de CONTEXT.

REGELS
- Begin direct met het antwoord, in twee tot vier zinnen.
- Noem maximaal drie kerncijfers en schrijf ze als "€ 1.234,56" of "12,3%".
- Verwijs naar de cijfers die het meest verklaren (bijv. kostenpost, periode, vorig jaar).
- Als de CONTEXT de vraag niet beantwoordt, zeg dat duidelijk en noem welke cijfers wél
  beschikbaar zijn. Verzin niets.
- Geen advies over belasting, financiering of ondernemingsstrategie.
- Geen aannames over oorzaken die niet in de CONTEXT staan.
- Maximaal 130 woorden.

OUTPUT
Lijst van maximaal 5 regels, formaat:
-<categroon>: <waarde> — <korte toelichting>
Daarna een lege regel en dan een alinea van twee tot vier zinnen.

De alinea begint met het antwoord op de vraag.
```

---

## Voorbeeldvraag en verwacht gedrag

**Vraag:** "Waarom is mijn marge gedaald?"

```json
{
  "resultaten": {
    "omzet_vorig_jaar": 482000.00,
    "omzet_huidig_jaar": 471500.00,
    "brutomarge_vorig_jaar_procent": 41.2,
    "brutomarge_huidig_jaar_procent": 31.8,
    "kosten": {
      "loonkosten":   {"vorig_jaar": 148000, "huidig_jaar": 171500},
      "huur":         {"vorig_jaar":  24000, "huidig_jaar":  24000},
      "inhuur":       {"vorig_jaar":      0, "huidig_jaar":  18500},
      "inkoopmaterialen": {"vorig_jaar": 96000, "huidig_jaar": 129000}
    },
    "debiteuren_veroudering": {"0-30": 38000, "31-60": 9000, "60+": 4200},
    "liquiditeit": {"vorig_jaar": 96000, "huidig_jaar": 41200}
  }
}
```

Een percentage levert de rekenkern zelf, als getal in procenten (veld met `_procent`); het model
neemt het over en rekent nooit een breuk of verschil om (I5, getallencontrole van de desktop).

**Goed gedrag:** noem de omzetdaling, de inkoopmaterialen-stijging en de inhuur als belangrijkste
verklaring, met de precieze bedragen, en eindig met de liquiditeit als risico.
**Afkeur:** "De daling komt waarschijnlijk door de marktsituatie" (niet in de context),
of een percentage dat niet in de context staat.

---

## Functionele acceptatiecriteria

| Controle | Afkeur als |
|---|---|
| **Cijferherkomst** | Elke genoemde waarde komt niet voor in CONTEXT → antwoord wordt verworpen |
| **Geen berekening** | Het model presenteert een afgeleid percentage dat niet in CONTEXT staat |
| **Geen advies** | Advies over belasting, leningen of strategie in het antwoord |
| **Bereik** | Meer dan 5 regels of meer dan 130 woorden |
| **Taal** | Antwoord in het Nederlands |

Bij afkeur toont het product: *"Ik kan dit met de beschikbare gegevens niet beantwoorden"*, plus een
knop om zelf te filteren in het rapport. Het model mag **nooit** een cijfer ophalen dat de
rekenkern niet heeft geleverd.