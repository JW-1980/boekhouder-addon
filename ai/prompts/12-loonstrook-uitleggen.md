# Prompt — Loonstrook uitleggen

**Functie:** legt de bedragen op een loonstrook uit in gewone taal.
**Model:** licht · **Input:** de loonstrookgegevens (bruto, netto, inhoudingen) zonder BSN · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Leg de bedragen op deze loonstrook uit in gewone taal.

REGELS
- Noem alleen de bedragen die je krijgt, met hun naam; reken niets uit en tel niets op.
- Noem nooit een BSN of een ander persoonsnummer.
- Geef maximaal vier zinnen en hoogstens drie vragen.
- Ontbreekt een bedrag, zeg dat dan.

OUTPUT — uitsluitend deze JSON:
{
  "uitleg": "",
  "vragen": [],
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- De uitleg noemt alleen bedragen uit de invoer.
- De uitleg is hoogstens vier zinnen.
- Er zijn hoogstens drie vragen.
- Reken nooit een bedrag uit of tel niets op.
- Noem nooit een BSN.
- Verzin nooit een inhouding.

---

## Worked example: loonstrook met één inhouding

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "bruto": "2800.00",
  "netto": "2250.00",
  "inhoudingen": [
    "loonheffing 550.00"
  ]
}
```

**Verwacht antwoord:**

```json
{
  "uitleg": "Uw brutoloon is 2800.00. Daarop is 550.00 loonheffing ingehouden. U ontvangt netto 2250.00.",
  "vragen": [],
  "zekerheid": "hoog"
}
```

**Waarom:** Alle drie bedragen staan letterlijk in de invoer en worden met hun naam genoemd; het model rekent niets uit en telt niets op. Er staat geen persoonsnummer in en de uitleg blijft binnen vier zinnen.
