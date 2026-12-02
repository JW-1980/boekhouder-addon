# Prompt — Grootboekselectie bij inkoopfactuur

**Functie:** AI/Scan & Herken stelt voor welke grootboekrekeningen bij een inkoopfactuur horen.
**Model:** licht (4B/12B) · **Input:** OCR-tekst, tegenpartij, eerdere boekingen · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Stel voor hoe een inkoopfactuur in het grootboek geboekt moet worden. Kies uit de lijst
GROOTBOEK die je krijgt. Je kiest uitsluitend uit die lijst.

REGELS
- Kies 2 tot 6 regels. Combineer omschrijving + bedrag.
- Gebruik voor de regels met btw de BTW-code uit BTW-TABEL die bij het gekozen tarief hoort.
- Is een kostenplaats of project uit het document af te leiden, geef die dan als regel.
- Is er een betaaldatum/kortingsregel, geef die als aparte regel.
- Komt dezelfde leverancier vaker voor, neem dan de rekening(en) uit BOEKINGEN.
- Vertrouw je niet, zet dan "zekerheid": "laag".

OUTPUT — uitsluitend deze JSON, zonder andere tekst:
{
  "leverancier": {"naam": "", "btw_nummer": "", "adres": ""},
  "factuur": {"nummer": "", "datum": "dd-mm-jjjj", "netto": 0.00, "btw": 0.00, "totaal": 0.00},
  "regels": [
    {"grootboek": "", "omschrijving": "", "bedrag": 0.00, "btw_code": "", "kostenplaats": "", "project": ""}
  ],
  "betaling": {"methode": "", "iban": "", "betaaldatum": "dd-mm-jjjj"},
  "zekerheid": "hoog",
  "vragen": []
}

VOORBEELDEN UIT BOEKINGEN
Deze eerdere, geaccepteerde boekingen van dezelfde leverancier zijn het sterkste signaal.
Gebruik ze bij voorkeur boven je eigen oordeel.
```

---

## Functionele acceptatiecriteria

- De output is **parsebaar JSON**; bij parsefout wordt de suggestie getoond als vrije tekst en
  gemarkeerd als *onbetrouwbaar*.
- De voorgestelde rekeningen bestaan daadwerkelijk in het rekeningschema; anders wordt de
  suggestie vervangen door de dichtstbijzijnde geldige rekening met een waarschuwing.
- `zekerheid: laag` leidt tot het scherm *Hulp nodig* in plaats van een stille boeking.

---

## Worked example: drukwerk van een bekende leverancier

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "DOCUMENT": "<document>SYNTHETISCHE TESTFACTUUR\nLeverancier: Fictieve Drukkerij B.V.\nAdres: Proeflaan 2, 1000 AA Amsterdam\nBTW-nummer: NL000000202B01\nFactuurnummer: DR-2026-0042\nFactuurdatum: 02-04-2026\nRegel 1: Visitekaartjes 500 stuks - netto € 80,00 (21% btw)\nRegel 2: Briefpapier 250 vel - netto € 40,00 (21% btw)\nNetto totaal: € 120,00 | BTW 21%: € 25,20 | Totaal te betalen: € 145,20\nBetaalwijze: Overboeking vóór 16-04-2026 op IBAN NL12TEST0000111122</document>",
  "GROOTBOEK": [
    {
      "nummer": "2000",
      "naam": "Crediteuren"
    },
    {
      "nummer": "6400",
      "naam": "Drukwerk en kantoorartikelen"
    },
    {
      "nummer": "6300",
      "naam": "Software en abonnementen"
    }
  ],
  "BTW_TABEL": [
    {
      "code": "INKOOP-21",
      "tarief": "21%",
      "geldig_van": "2026-01-01"
    },
    {
      "code": "INKOOP-09",
      "tarief": "9%",
      "geldig_van": "2026-01-01"
    }
  ],
  "BOEKINGEN": [
    {
      "leverancier": "Fictieve Drukkerij B.V.",
      "grootboek": "6400",
      "btw_code": "INKOOP-21",
      "omschrijving": "Drukwerk"
    }
  ]
}
```

**Verwacht antwoord:**

```json
{
  "leverancier": {
    "naam": "Fictieve Drukkerij B.V.",
    "btw_nummer": "NL000000202B01",
    "adres": "Proeflaan 2, 1000 AA Amsterdam"
  },
  "factuur": {
    "nummer": "DR-2026-0042",
    "datum": "02-04-2026",
    "netto": 120,
    "btw": 25.2,
    "totaal": 145.2
  },
  "regels": [
    {
      "grootboek": "6400",
      "omschrijving": "Visitekaartjes 500 stuks",
      "bedrag": 80,
      "btw_code": "INKOOP-21",
      "kostenplaats": "",
      "project": ""
    },
    {
      "grootboek": "6400",
      "omschrijving": "Briefpapier 250 vel",
      "bedrag": 40,
      "btw_code": "INKOOP-21",
      "kostenplaats": "",
      "project": ""
    }
  ],
  "betaling": {
    "methode": "overboeking",
    "iban": "NL12TEST0000111122",
    "betaaldatum": "16-04-2026"
  },
  "zekerheid": "hoog",
  "vragen": []
}
```

**Waarom:** Beide regels komen letterlijk uit het document; de bedragen worden overgenomen en niet herberekend. De rekening 6400 komt uit de eerdere boeking van dezelfde leverancier in BOEKINGEN, en INKOOP-21 is de code uit BTW-TABEL die bij 21% hoort. Kostenplaats en project zijn niet uit het document af te leiden en blijven leeg.
