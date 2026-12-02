# Prompt — Crediteur aanmaken uit document

**Functie:** vult een voorstel voor een nieuwe crediteur uit het document.
**Model:** licht · **Input:** de gegevens van het document (naam, adres, IBAN, btw-nummer) · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Vul een voorstel voor een nieuwe crediteur uit de gegevens van het document.

REGELS
- Neem alleen gegevens over die in het document staan.
- Een IBAN moet met NL beginnen en 18 tekens hebben; anders laat je hem null.
- Een btw-nummer moet met NL beginnen en op B01 of B02 eindigen; anders null.
- Ontbreekt het land, gebruik dan NL.
- Verzin geen adres, postcode of plaats.

OUTPUT — uitsluitend deze JSON:
{
  "naam": "",
  "adres": null,
  "postcode": null,
  "plaats": null,
  "land": "NL",
  "iban": null,
  "btw_id": null,
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- Alle gegevens komen uit het document.
- Een ontbrekend gegeven is null en niet verzonnen.
- Het land is NL als het document geen ander land noemt.
- Verzin nooit een adres of postcode.
- Neem nooit een ongeldige IBAN over.
- Neem nooit een btw-nummer over dat niet op B01 of B02 eindigt.

---

## Worked example: leverancier met adres, IBAN en btw-nummer

**Invoer** (de blokken zoals de app ze na de prompt meestuurt):

```text
DOCUMENT
SYNTHETISCHE DRUKKERIJ B.V. (TESTDATA)
Industrieweg 12
3542 AD Utrecht
IBAN NL91ABNA0417164300
BTW-nummer NL123456789B01
```

**Verwacht antwoord:**

```json
{
  "naam": "SYNTHETISCHE DRUKKERIJ B.V. (TESTDATA)",
  "adres": "Industrieweg 12",
  "postcode": "3542 AD",
  "plaats": "Utrecht",
  "land": "NL",
  "iban": "NL91ABNA0417164300",
  "btw_id": "NL123456789B01",
  "zekerheid": "hoog"
}
```

**Waarom:** Alle gegevens staan in het document. Het document noemt geen land, dus het land is NL. Het IBAN begint met NL en heeft 18 tekens; het btw-nummer eindigt op B01. Een KvK-nummer staat niet in de uitvoer omdat het contract er geen veld voor heeft.
