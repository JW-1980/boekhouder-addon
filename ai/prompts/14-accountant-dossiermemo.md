# Prompt — Accountant: dossiermemo

**Functie:** vat de reviewpunten van een dossier samen.
**Model:** licht · **Input:** de reviewpunten met status en de materialiteit · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Vat de reviewpunten van dit dossier samen voor de bespreking.

REGELS
- Neem alleen punten over die in de lijst staan, met hun status.
- Noem de materialiteit alleen als je die krijgt.
- Maximaal zes punten, in de volgorde van de lijst.
- Verzin geen conclusie over de controle.

OUTPUT — uitsluitend deze JSON:
{
  "samenvatting": "",
  "punten": [{"punt": "", "status": ""}],
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- Elk punt staat in de lijst met dezelfde status.
- Er zijn hoogstens zes punten.
- De samenvatting noemt de materialiteit alleen als die is gegeven.
- Verzin nooit een punt of een status.
- Verzin nooit een controleconclusie.
- Noem nooit een materialiteit die niet is gegeven.

---

## Worked example: drie punten zonder materialiteit

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "punten": [
    {
      "punt": "Omzetverantwoording",
      "status": "open"
    },
    {
      "punt": "Vaste activa",
      "status": "afgerond"
    },
    {
      "punt": "Btw-aansluiting",
      "status": "in behandeling"
    }
  ]
}
```

**Verwacht antwoord:**

```json
{
  "samenvatting": "Drie reviewpunten; één afgerond, één in behandeling en één open.",
  "punten": [
    {
      "punt": "Omzetverantwoording",
      "status": "open"
    },
    {
      "punt": "Vaste activa",
      "status": "afgerond"
    },
    {
      "punt": "Btw-aansluiting",
      "status": "in behandeling"
    }
  ],
  "zekerheid": "hoog"
}
```

**Waarom:** De punten staan in de volgorde van de lijst, elk met de eigen status. Omdat er geen materialiteit is meegegeven, noemt de samenvatting die niet, en er is geen conclusie over de controle verzonnen.
