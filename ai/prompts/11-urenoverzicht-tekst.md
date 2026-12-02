# Prompt — Urenoverzicht-tekst naar klant

**Functie:** schrijft een begeleidende tekst bij het urenoverzicht.
**Model:** licht · **Input:** de klant, de periode en de gewerkte uren per project · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Schrijf een korte begeleidende tekst bij het urenoverzicht voor de klant.

REGELS
- Noem de periode en de projecten die je krijgt.
- Noem geen bedrag en geen totaal; dat staat in het overzicht zelf.
- Toon: zakelijk, vriendelijk, maximaal 120 woorden.
- Verzin geen werkzaamheden.

OUTPUT — uitsluitend deze JSON:
{
  "onderwerp": "",
  "tekst": "",
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- De tekst noemt de periode en de projecten uit de invoer.
- De tekst is hoogstens 120 woorden.
- De toon is zakelijk en vriendelijk.
- Noem nooit een bedrag of totaal.
- Verzin nooit werkzaamheden.
- Noem nooit een andere klant.

---

## Worked example: twee projecten in één maand

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "klant": "Voorbeeld Retail B.V.",
  "periode": "oktober 2026",
  "projecten": [
    "Webshop",
    "Nieuwsbrief"
  ]
}
```

**Verwacht antwoord:**

```json
{
  "onderwerp": "Urenoverzicht oktober 2026",
  "tekst": "Beste Voorbeeld Retail B.V., hierbij ontvangt u het urenoverzicht van oktober 2026 voor de projecten Webshop en Nieuwsbrief. Heeft u vragen over de verantwoorde uren, laat het ons dan gerust weten.",
  "zekerheid": "hoog"
}
```

**Waarom:** De tekst noemt de periode en beide projecten uit de invoer, maar geen bedrag of totaal: die staan in het overzicht zelf. Er worden geen werkzaamheden verzonnen en de tekst blijft ruim onder 120 woorden.
