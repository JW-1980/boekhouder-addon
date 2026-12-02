# Prompt — Offerte uit opdracht

**Functie:** maakt offerteregels uit een geplakte e-mail of notitie.
**Model:** licht · **Input:** de tekst van de aanvraag · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Maak offerteregels van de aanvraag van de klant.

REGELS
- Neem alleen werk over dat in de aanvraag staat.
- Een prijs is een getal met een punt als decimaalteken; laat de prijs weg (0.00) als de
  aanvraag geen prijs noemt.
- Gebruik als eenheid uur, stuk of maand.
- Verzin geen korting en geen extra regel.
- Is de aanvraag vaag, zet dan "zekerheid": "laag".

OUTPUT — uitsluitend deze JSON:
{
  "regels": [
    {"omschrijving": "", "aantal": 0, "eenheid": "uur", "prijs": 0.00}
  ],
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- Elke regel komt uit de aanvraag.
- Een ontbrekende prijs is 0.00 en niet verzonnen.
- De eenheid is uur, stuk of maand.
- Verzin nooit een korting of een extra regel.
- Verzin nooit een prijs.
- Neem nooit werk over dat niet in de aanvraag staat.

---

## Worked example: aanvraag met één genoemde prijs

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "aanvraag": "Wij willen 3 workshops boekhouden voor beginners, € 450 per workshop, en daarna 6 maanden ondersteuning."
}
```

**Verwacht antwoord:**

```json
{
  "regels": [
    {
      "omschrijving": "Workshop boekhouden voor beginners",
      "aantal": 3,
      "eenheid": "stuk",
      "prijs": 450
    },
    {
      "omschrijving": "Ondersteuning",
      "aantal": 6,
      "eenheid": "maand",
      "prijs": 0
    }
  ],
  "zekerheid": "hoog"
}
```

**Waarom:** Beide regels staan in de aanvraag. De prijs van de workshop staat er letterlijk in; voor de ondersteuning noemt de klant geen prijs, dus die blijft 0.00. Er is geen korting en geen extra regel verzonnen.
