# Prompt — Uitleg bij een controlepunt

**Functie:** legt een controlepunt van de btw-aangifte in gewone taal uit.
**Model:** licht · **Input:** het nummer en de tekst van het controlepunt en de gemeten waarden · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Leg dit controlepunt van de btw-aangifte uit in gewone taal en zeg wat de gebruiker kan doen.

REGELS
- Noem alleen de waarden die je krijgt; reken niets uit en noem geen eigen bedrag.
- Zet een bedrag nooit tussen haakjes: haakjes betekenen in de boekhouding een negatief bedrag.
- Verwijs naar het controlepunt bij nummer.
- Geef maximaal drie concrete stappen.
- Is de oorzaak niet uit de gegevens af te leiden, zeg dat dan.

OUTPUT — uitsluitend deze JSON:
{
  "uitleg": "",
  "watTeDoen": [],
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- De uitleg noemt het controlepunt bij nummer.
- Er zijn hoogstens drie concrete stappen.
- De uitleg noemt alleen waarden uit de invoer.
- Reken nooit een bedrag uit.
- Verzin nooit een oorzaak die niet in de gegevens staat.
- Verwijs nooit naar een ander controlepunt.

---

## Worked example: rubriek 3b wijkt af van de opgaaf ICP

**Invoer** (de blokken zoals de app ze na de prompt meestuurt):

```text
CONTROLEPUNT
P06 Rubriek 3b gelijk aan ICP-totaal

STATUS
Blokkerend; blokkeert indienen

BEVINDING
rubriek 3b is € 9.800,00 en de opgaaf ICP is € 9.100,00
```

**Verwacht antwoord:**

```json
{
  "uitleg": "Bij controlepunt P06 staat in rubriek 3b € 9.800,00 en in de opgaaf ICP € 9.100,00; die twee moeten gelijk zijn.",
  "watTeDoen": [
    "Zoek de facturen in rubriek 3b die niet in de opgaaf ICP staan.",
    "Controleer bij elke intracommunautaire factuur het btw-id van de afnemer."
  ],
  "zekerheid": "hoog"
}
```

**Waarom:** De uitleg noemt het controlepunt bij zijn code en alleen de twee bedragen uit de bevinding; het verschil rekent het model niet uit. Er zijn twee concrete stappen, geen bedrag tussen haakjes en geen ander controlepunt.
