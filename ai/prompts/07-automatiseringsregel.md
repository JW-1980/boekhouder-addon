# Prompt — Automatiseringsregel uit gewone taal

**Functie:** maakt van een zin een voorstel voor een automatiseringsregel.
**Model:** licht · **Input:** de zin van de gebruiker en de lijst met toegestane velden · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Vertaal de zin van de gebruiker naar één automatiseringsregel: als dit, dan dat.

REGELS
- Gebruik alleen velden uit de gegeven lijst.
- Eén voorwaarde en één actie; geen "en" of "of".
- Neem de waarde letterlijk over uit de zin.
- Kan de zin niet in één regel, zet dan "zekerheid": "laag" en laat de velden leeg.

OUTPUT — uitsluitend deze JSON:
{
  "als": {"veld": "", "waarde": ""},
  "dan": {"veld": "", "waarde": ""},
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- Beide velden staan in de gegeven lijst.
- Er is één voorwaarde en één actie.
- De waarde komt letterlijk uit de zin.
- Verzin nooit een veldnaam.
- Maak nooit een regel met twee voorwaarden.
- Verzin nooit een waarde die niet in de zin staat.

---

## Worked example: zin met één voorwaarde en één actie

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "zin": "Als de omschrijving Parkeren bevat, zet dan de kostenplaats op AUTO.",
  "velden": [
    "omschrijving",
    "kostenplaats",
    "grootboek"
  ]
}
```

**Verwacht antwoord:**

```json
{
  "als": {
    "veld": "omschrijving",
    "waarde": "Parkeren"
  },
  "dan": {
    "veld": "kostenplaats",
    "waarde": "AUTO"
  },
  "zekerheid": "hoog"
}
```

**Waarom:** Er is precies één voorwaarde en één actie, beide velden staan in de lijst en de waarden Parkeren en AUTO komen letterlijk uit de zin. De regel wordt pas actief nadat de gebruiker hem bevestigt.
