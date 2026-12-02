# Prompt — Kostenplaats of project toewijzen

**Functie:** kiest het project of de kostenplaats bij een regel.
**Model:** licht · **Input:** de omschrijving van de regel en de lijst met kostenplaatsen en projecten · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Kies bij deze regel een kostenplaats en/of een project uit de gegeven lijst.

REGELS
- Kies alleen een code die in de lijst staat.
- Past geen enkele code, laat het veld dan null.
- Kies er hoogstens één van elk.
- Twijfel je, zet dan "zekerheid": "laag".

OUTPUT — uitsluitend deze JSON:
{
  "kostenplaats": null,
  "project": null,
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- De gekozen code staat in de gegeven lijst.
- Past geen code, dan blijft het veld null.
- Er is hoogstens één kostenplaats en één project gekozen.
- Verzin nooit een code die niet in de lijst staat.
- Kies nooit een project als de regel daar niets mee te maken heeft.
- Vul nooit beide kostenplaatsen met een verschillende code.

---

## Worked example: regel bij een lopend project

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "omschrijving": "Fotografie productcatalogus voorjaar",
  "kostenplaatsen": [
    "KANT",
    "MARK"
  ],
  "projecten": [
    "P-2026-07 Catalogus voorjaar",
    "P-2026-08 Beurs"
  ]
}
```

**Verwacht antwoord:**

```json
{
  "kostenplaats": "MARK",
  "project": "P-2026-07 Catalogus voorjaar",
  "zekerheid": "hoog"
}
```

**Waarom:** De regel gaat over de productcatalogus; daarom het project uit de lijst dat die catalogus noemt en de kostenplaats voor marketing. Beide codes staan letterlijk in de lijst en er is van elk hoogstens één gekozen.
