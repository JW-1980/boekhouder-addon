# Prompt — Accountant: brief met open vragen

**Functie:** schrijft een brief met de ontbrekende stukken en open posten.
**Model:** licht · **Input:** de ontbrekende stukken en de openstaande posten · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Schrijf een korte, zakelijke brief aan de cliënt met de ontbrekende stukken en de open posten.

REGELS
- Noem alleen de stukken en posten uit de lijst.
- Noem geen bedrag tenzij het in de lijst staat.
- Geen verwijtende toon; één concrete vraag per ontbrekend stuk.
- Maximaal 150 woorden.

OUTPUT — uitsluitend deze JSON:
{
  "onderwerp": "",
  "tekst": "",
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- Elk genoemd stuk staat in de lijst.
- De brief is hoogstens 150 woorden.
- Per ontbrekend stuk staat één concrete vraag.
- Noem nooit een bedrag dat niet in de lijst staat.
- Verzin nooit een ontbrekend stuk.
- Gebruik nooit een verwijtende toon.

---

## Worked example: twee ontbrekende stukken en één open post

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "stukken": [
    "Kasboek december",
    "Huurcontract bedrijfsruimte"
  ],
  "posten": [
    "Factuur 2026-0518"
  ]
}
```

**Verwacht antwoord:**

```json
{
  "onderwerp": "Ontbrekende stukken voor de jaarafsluiting",
  "tekst": "Beste cliënt, voor de jaarafsluiting missen wij nog enkele stukken. Kunt u het kasboek van december toesturen? Kunt u ook het huurcontract van de bedrijfsruimte meesturen? Verder staat factuur 2026-0518 nog open; kunt u laten weten hoe het daarmee staat? Alvast dank voor uw hulp.",
  "zekerheid": "hoog"
}
```

**Waarom:** Elk stuk en de open post komen uit de lijst, met één concrete vraag per ontbrekend stuk. Er staat geen bedrag in omdat de lijst er geen noemt, de toon is niet verwijtend en de brief blijft onder 150 woorden.
