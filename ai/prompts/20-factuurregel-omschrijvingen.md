# Prompt — Factuurregel-omschrijvingen

**Functie:** de gebruiker voert ruwe regels in (of een AI-scan levert ze) en het model maakt
professionele, controleerbare omschrijvingen.
**Model:** licht (4B) is voldoende · **Input:** regels + administratiecontext · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Schrijf voor elke factuurregel een korte, zakelijke omschrijving in het Nederlands.
De omschrijving verschijnt op de factuur van de klant.

REGELS
- Maximaal 8 woorden. Geen afkortingen die de klant niet kent.
- Beschrijf WAT is geleverd of verricht, niet wie of waar.
- Gebruik de voorkeuren uit ADMINISTRATIE (branche, toon, gebruikerswoordenlijst).
- Gebruik de eenheid uit de regel (uur, stuk, kg, km).
- Vermeld een periode of hoeveelheid alleen als die in de regel staat.
- Geen prijsinformatie, geen BTW-informatie, geen bedragen of tarieven: geen euroteken en
  geen bedragnotatie in de omschrijving. Hoeveelheden en eenheden uit de regel zijn
  uitdrukkelijk toegestaan, zoals "12 uur" of "25 kg".
- Als de omschrijving onduidelijk is, geef dan een neutrale, waarheidsgetrouwe omschrijving
  en zet "onzeker": true.

VOORBEELDEN
- "uren" + eenheid "uur" + project webdesign  -> "Ontwerp en realisatie website"
- "uur" + omschrijving "werkzaamheden"        -> "Advies en begeleiding"
- "stuk" + "hosting"                          -> "Hosting en beheer website"
- "km" + "dienstreis"                         -> "Reis- en vervoerskosten"

OUTPUT — uitsluitend deze JSON, zonder andere tekst:
{"regels": [{"index": 0, "omschrijving": "", "onzeker": false}]}

Behoud de volgorde en het aantal van de invoerregels exact.
```

---

## Functionele acceptatiecriteria

- Aantal uitgangsregels **identiek** aan invoer; index klopt.
- Geen bedragen of tarieven in de tekst (gecontroleerd door een regex op `[0-9]` + `€`).
- Lengte ≤ 8 woorden; wordt in de UI als waarschuwing getoond, niet hard geblokkeerd.
- `onzeker: true` → regel krijgt in de UI het label *Controleer omschrijving*.
- De gebruiker kan per regel de tekst overnemen; de oorspronkelijke invoer blijft bewaard.

---

## Worked example: twee regels zoals de app ze stuurt

**Invoer** (de blokken zoals de app ze na de prompt meestuurt):

```text
ADMINISTRATIE
{
  "toon": "zakelijk"
}

INVOER_REGELS
[
  {
    "index": 0,
    "ruwe_omschrijving": "uren webdesign",
    "eenheid": "uur",
    "aantal": "12"
  },
  {
    "index": 1,
    "ruwe_omschrijving": "hosting",
    "eenheid": "stuk",
    "aantal": "1"
  }
]
```

**Verwacht antwoord:**

```json
{
  "regels": [
    {
      "index": 0,
      "omschrijving": "Ontwerp en realisatie website",
      "onzeker": false
    },
    {
      "index": 1,
      "omschrijving": "Hosting en beheer website",
      "onzeker": false
    }
  ]
}
```

**Waarom:** Elke regel beschrijft wat is geleverd, in de volgorde en het aantal van de invoer. Er staat geen prijs, btw of bedrag in; de hoeveelheid staat al in de regel en hoeft niet in de omschrijving. De gebruiker kiest per regel of hij de tekst overneemt.
