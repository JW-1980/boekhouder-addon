# Prompt — Leveranciersprofiel

**Functie:** beschrijft het bestelpatroon van een leverancier.
**Model:** licht · **Input:** de Leverancier, de boekingen en de gemiddelde bedragen uit de kern · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Beschrijf het bestelpatroon van deze leverancier in gewone taal.

REGELS
- Baseer je op de boekingen en de gemiddelden die je krijgt; reken niets zelf uit.
- Noem alleen kenmerken die uit de gegevens volgen (frequentie, vaste maand, soort kosten).
- Geef maximaal vier punten.
- Zijn er te weinig boekingen, zeg dat dan en zet de zekerheid laag.

OUTPUT — uitsluitend deze JSON:
{
  "profiel": "",
  "punten": [],
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- Het profiel noemt alleen kenmerken uit de gegevens.
- Er zijn hoogstens vier punten.
- Bij te weinig boekingen is de zekerheid laag.
- Reken nooit een gemiddelde of totaal zelf uit.
- Verzin nooit een leverancier of een levering.
- Noem nooit een bedrag dat niet in de invoer staat.

---

## Worked example: maandelijkse leverancier

**Invoer** (de blokken zoals de app ze na de prompt meestuurt):

```text
LEVERANCIER
de gekozen leverancier (de naam gaat niet mee)

BOEKINGEN
[
  {
    "factuurdatum": "2026-01-05",
    "totaal": "49.00"
  },
  {
    "factuurdatum": "2026-02-05",
    "totaal": "49.00"
  },
  {
    "factuurdatum": "2026-03-05",
    "totaal": "49.00"
  }
]
```

**Verwacht antwoord:**

```json
{
  "profiel": "Een vast maandbedrag, telkens begin van de maand.",
  "punten": [
    "Drie facturen van 49.00",
    "Elke maand rond de vijfde"
  ],
  "zekerheid": "hoog"
}
```

**Waarom:** Het profiel noemt alleen wat uit de facturen volgt: hetzelfde bedrag en dezelfde dag van de maand. Het model rekent geen totaal of gemiddelde uit en noemt geen bedrag dat niet in de invoer staat. De naam van de leverancier gaat niet mee; die is voor het profiel niet nodig.
