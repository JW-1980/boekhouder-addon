# Prompt — Onboardingmail aan een nieuwe klant

**Functie:** schrijft een korte welkomstmail aan een nieuwe klant.
**Model:** licht · **Input:** de naam van de klant en de naam van de eigen onderneming · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Schrijf een korte welkomstmail aan een nieuwe klant.

REGELS
- Gebruik alleen de namen die je krijgt; verzin geen contactpersoon.
- Noem geen bedrag.
- Noem geen percentage of een korting.
- Noem geen betaalgegevens.
- Noem geen datum en geen afspraak.
- Maximaal 120 woorden.

OUTPUT — uitsluitend deze JSON:
{
  "onderwerp": "",
  "tekst": "",
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- De mail noemt de naam van de klant.
- De mail is hoogstens 120 woorden.
- Noem nooit een bedrag.
- Noem nooit een percentage of een korting.
- Noem nooit betaalgegevens.
- Verzin nooit een afspraak of een datum.

---

## Worked example: welkomstmail met contactpersoon

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "klant": "Bakkerij Voorbeeld",
  "afzender": "Administratiekantoor Proef",
  "contactpersoon": "Sanne"
}
```

**Verwacht antwoord:**

```json
{
  "onderwerp": "Welkom bij Administratiekantoor Proef",
  "tekst": "Beste Bakkerij Voorbeeld, welkom als klant bij Administratiekantoor Proef. Sanne is uw vaste contactpersoon en helpt u graag met de eerste stappen. Heeft u in de tussentijd vragen, neem dan gerust contact met ons op.",
  "zekerheid": "hoog"
}
```

**Waarom:** Alleen de namen uit de invoer worden gebruikt, ook de contactpersoon. Er staat geen bedrag, percentage, korting, betaalgegeven, datum of afspraak in, en de mail blijft onder 120 woorden.
