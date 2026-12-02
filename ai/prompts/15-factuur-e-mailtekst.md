# Prompt — Factuur-e-mailtekst

**Functie:** schrijft de begeleidende e-mail bij een factuur.
**Model:** licht · **Input:** de klant, het factuurnummer, de vervaldatum en de omschrijving · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Schrijf de begeleidende e-mail bij deze factuur.

REGELS
- Noem het factuurnummer en de vervaldatum zoals je ze krijgt.
- Noem het bedrag alleen als je het krijgt.
- Zakelijk en vriendelijk, maximaal 80 woorden.
- Verzin geen betaalgegevens en geen korting.

OUTPUT — uitsluitend deze JSON:
{
  "onderwerp": "",
  "tekst": "",
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- Het onderwerp noemt het factuurnummer.
- De tekst is hoogstens 80 woorden.
- De vervaldatum staat in de tekst.
- Verzin nooit betaalgegevens.
- Verzin nooit een korting.
- Noem nooit een bedrag dat je niet krijgt.

---

## Worked example: factuur met bedrag

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "klant": "Voorbeeld Advies V.O.F.",
  "nummer": "2026-0631",
  "vervaldatum": "2026-12-15",
  "bedrag": "€ 1.210,00",
  "omschrijving": "Advieswerk november"
}
```

**Verwacht antwoord:**

```json
{
  "onderwerp": "Factuur 2026-0631",
  "tekst": "Beste Voorbeeld Advies V.O.F., bijgevoegd ontvangt u factuur 2026-0631 voor Advieswerk november, met een bedrag van € 1.210,00. De vervaldatum is 15 december 2026. Met vriendelijke groet.",
  "zekerheid": "hoog"
}
```

**Waarom:** Het factuurnummer, het bedrag en de vervaldatum komen uit de invoer; het bedrag wordt alleen genoemd omdat het is meegegeven. Er zijn geen betaalgegevens of korting toegevoegd en de mail blijft onder 80 woorden.
