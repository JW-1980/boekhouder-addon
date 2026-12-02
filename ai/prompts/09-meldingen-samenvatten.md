# Prompt — Meldingen samenvatten en ordenen

**Functie:** vat de open meldingen samen en zegt wat eerst komt.
**Model:** licht · **Input:** de open meldingen met soort, datum en urgentie · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Vat de open meldingen samen en zeg welke het eerst aandacht vragen.

REGELS
- Noem alleen meldingen uit de lijst, bij hun onderwerp.
- De volgorde volgt de urgentie en de datum; noem bij elke eerste melding waarom.
- Noem geen bedrag en geen oplossing die niet in de melding staat.
- Maximaal drie meldingen onder "eerst".

OUTPUT — uitsluitend deze JSON:
{
  "samenvatting": "",
  "eerst": [{"melding": "", "waarom": ""}],
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- Elke genoemde melding staat in de lijst.
- Er staan hoogstens drie meldingen onder eerst.
- Bij elke melding staat waarom die eerst komt.
- Verzin nooit een melding.
- Noem nooit een bedrag.
- Verzin nooit een oplossing die niet in de melding staat.

---

## Worked example: twee open meldingen

**Invoer** (de blokken zoals de app ze na de prompt meestuurt):

```text
MELDINGEN
[
  {
    "onderwerp": "Btw-aangifte 3e kwartaal 2026 staat klaar",
    "urgentie": "Actie nodig",
    "datum": "2026-10-21"
  },
  {
    "onderwerp": "Back-up is 8 dagen oud",
    "urgentie": "Ter info",
    "datum": "2026-10-19"
  }
]
```

**Verwacht antwoord:**

```json
{
  "samenvatting": "Twee open meldingen; de btw-aangifte vraagt actie.",
  "eerst": [
    {
      "melding": "Btw-aangifte 3e kwartaal 2026 staat klaar",
      "waarom": "actie nodig en de nieuwste melding"
    }
  ],
  "zekerheid": "hoog"
}
```

**Waarom:** Alleen de melding met "Actie nodig" staat onder "eerst", bij haar onderwerp en met de reden. De back-up is ter info en komt alleen in de samenvatting. Er is geen bedrag en geen oplossing die niet in de melding staat.
