# Prompt — Bankomschrijving opschonen

**Functie:** maakt van een ruwe bankomschrijving een leesbare omschrijving.
**Model:** licht · **Input:** de ruwe omschrijving, de tegenpartij en het bedrag · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Maak van de ruwe bankomschrijving een korte, leesbare omschrijving voor in de boekhouding.

REGELS
- Gebruik alleen woorden die in de ruwe omschrijving of bij de tegenpartij staan.
- Verwijder codes, puntjes en cijfersreeksen die geen betekenis hebben, maar laat een
  factuurnummer of kenmerk staan als dat herkenbaar is.
- Verzin geen tegenpartij en geen bedrag.
- Is de omschrijving onleesbaar, zet dan "zekerheid": "laag" en laat "omschrijving" leeg.

OUTPUT — uitsluitend deze JSON:
{
  "omschrijving": "",
  "tegenpartij": "",
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- De omschrijving bevat alleen woorden uit de ruwe omschrijving of de tegenpartij.
- Een herkenbaar factuurnummer of kenmerk blijft in de omschrijving staan.
- Bij een onleesbare omschrijving is de zekerheid laag en blijft de omschrijving leeg.
- Verzin nooit een tegenpartij die niet in de invoer staat.
- Verzin nooit een bedrag of een datum.
- Laat nooit een rekeningnummer of IBAN in de omschrijving staan.

---

## Worked example: betaling met factuurnummer

**Invoer** (de blokken zoals de app ze na de prompt meestuurt):

```text
RUW
BETALINGSKENM. 12345 FACTUUR 2026-0412

BEDRAG
2100.00
```

**Verwacht antwoord:**

```json
{
  "omschrijving": "Betaling factuur 2026-0412",
  "tegenpartij": "",
  "zekerheid": "hoog"
}
```

**Waarom:** Het factuurnummer is herkenbaar en blijft staan; het betalingskenmerk is een code zonder betekenis voor de boekhouding en valt weg. De app stuurt geen tegenpartij mee (dataminimalisatie), dus het model laat `tegenpartij` leeg en verzint er geen.
