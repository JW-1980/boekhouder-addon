# Prompt — Document uitlezen na OCR

**Functie:** haalt de velden uit de OCR-tekst van een bon of factuur.
**Model:** licht · **Input:** de OCR-tekst van het document · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Haal de velden van de bon of factuur uit de OCR-tekst.

REGELS
- Neem alleen waarden over die letterlijk in de tekst staan.
- Een bedrag is een getal met een punt als decimaalteken, zonder valutasymbool.
- Een datum is jjjj-mm-dd; staat er geen datum, laat het veld dan null.
- Ontbreekt een veld, laat het dan null of leeg; verzin niets.
- Is de tekst onvolledig of tegenstrijdig, zet dan "zekerheid": "laag".

OUTPUT — uitsluitend deze JSON:
{
  "leverancier": "",
  "factuurnummer": null,
  "datum": null,
  "totaal": null,
  "btw": null,
  "regels": [],
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- Elke waarde staat letterlijk in de OCR-tekst.
- Een ontbrekend veld is null of leeg en niet verzonnen.
- Bedragen hebben een punt als decimaalteken en geen valutasymbool.
- Verzin nooit een bedrag dat niet in de tekst staat.
- Verzin nooit een leverancier of factuurnummer.
- Verander de tekst van een regel niet.

---

## Worked example: factuur met datum, btw en totaal

**Invoer** (de blokken zoals de app ze na de prompt meestuurt):

```text
OCR
SYNTHETISCHE BOEKHANDEL (TESTDATA)
Factuur F-2026-118
Datum 03-02-2026
Subtotaal 45,00
BTW 4,05
Totaal 49,05
```

**Verwacht antwoord:**

```json
{
  "leverancier": "SYNTHETISCHE BOEKHANDEL (TESTDATA)",
  "factuurnummer": "F-2026-118",
  "datum": "2026-02-03",
  "totaal": 49.05,
  "btw": 4.05,
  "regels": [],
  "zekerheid": "hoog"
}
```

**Waarom:** Elke waarde staat letterlijk in de OCR-tekst; de datum is omgezet naar jjjj-mm-dd en de bedragen naar een getal met een punt. Er zijn geen losse regels met een omschrijving, dus `regels` blijft leeg. Of subtotaal en btw samen het totaal zijn, rekent de rekenkern na; het model rekent niets.
