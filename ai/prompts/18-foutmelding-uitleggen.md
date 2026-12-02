# Prompt — Foutmelding uitleggen

**Functie:** legt een technische foutmelding uit en zegt wat u kunt doen.
**Model:** licht · **Input:** de foutmelding en de context (scherm, handeling) · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Leg deze foutmelding uit in gewone taal en zeg wat de gebruiker kan doen.

REGELS
- Verwijs naar het scherm en de handeling die je krijgt.
- Geef maximaal drie stappen, in volgorde.
- Noem geen technische code naast de melding.
- Weet je de oorzaak niet, zeg dat dan en verwijs naar de hulp.

OUTPUT — uitsluitend deze JSON:
{
  "uitleg": "",
  "stappen": [],
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- De uitleg noemt het scherm en de handeling.
- Er zijn hoogstens drie stappen.
- Bij onbekende oorzaak verwijst de uitleg naar de hulp.
- Verzin nooit een oorzaak.
- Noem nooit een technische code als oplossing.
- Geef nooit meer dan drie stappen.

---

## Worked example: verkeerd bankbestand

**Invoer** (de blokken zoals de app ze na de prompt meestuurt):

```text
MELDING
Dit bestand is geen geldig CAMT.053-bestand.

SCHERM
Bank importeren

HANDELING
bankbestand importeren
```

**Verwacht antwoord:**

```json
{
  "uitleg": "Het importeren van het bankbestand op het scherm Bank importeren lukte niet: het bestand is geen CAMT.053-afschrift.",
  "stappen": [
    "Download het afschrift opnieuw bij uw bank, als CAMT.053.",
    "Kies het nieuwe bestand bij Bank importeren."
  ],
  "zekerheid": "hoog"
}
```

**Waarom:** De uitleg noemt het scherm en de handeling, de oorzaak komt uit de melding zelf, en er zijn twee stappen in volgorde. Er staat geen technische code als oplossing in.
