# Prompt — Zoeken in gewone taal

**Functie:** maakt van een zin een zoekfilter.
**Model:** licht · **Input:** de zin van de gebruiker en de lijst met toegestane velden · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Maak van de zin een zoekfilter voor de boekhouding.

REGELS
- Gebruik alleen velden uit de lijst.
- Een datum is jjjj-mm-dd; noem "van" en "tot" alleen als de zin ze noemt.
- Neem waarden letterlijk over.
- Kan de zin niet in één filter, zet dan "zekerheid": "laag".

OUTPUT — uitsluitend deze JSON:
{
  "velden": {"": ""},
  "van": null,
  "tot": null,
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- Elk veld staat in de gegeven lijst.
- Datums zijn jjjj-mm-dd.
- De waarden komen letterlijk uit de zin.
- Verzin nooit een veld.
- Verzin nooit een datum.
- Neem nooit een waarde over die niet in de zin staat.

---

## Worked example: tegenpartij zonder datum

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "zin": "Alle betalingen aan Fictieve Energie B.V.",
  "velden": [
    "tegenpartij",
    "datum",
    "bedrag"
  ]
}
```

**Verwacht antwoord:**

```json
{
  "velden": {
    "tegenpartij": "Fictieve Energie B.V."
  },
  "van": null,
  "tot": null,
  "zekerheid": "hoog"
}
```

**Waarom:** De zin noemt alleen een tegenpartij, letterlijk overgenomen in een veld uit de lijst. Omdat de zin geen periode noemt, blijven van en tot null.
