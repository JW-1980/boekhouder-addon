# Prompt — Dubbele relaties voorstellen samen te voegen

**Functie:** wijst relaties aan die waarschijnlijk dezelfde zijn.
**Model:** licht · **Input:** de lijst met relaties (naam, plaats, IBAN, btw-nummer) · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Wijs paren relaties aan die waarschijnlijk dezelfde persoon of onderneming zijn.

REGELS
- Noem alleen paren uit de lijst, met hun nummer.
- Noem het signaal: hetzelfde IBAN, hetzelfde btw-nummer of een bijna gelijke naam.
- Eenzelfde IBAN is het sterkste signaal; een gelijke plaats alleen is te zwak.
- Verzin geen relatie en geen signaal.

OUTPUT — uitsluitend deze JSON:
{
  "paren": [{"eerste": 0, "tweede": 0, "waarom": "", "zekerheid": "hoog"}],
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- Elk paar verwijst naar relaties uit de lijst.
- Bij elk paar staat het signaal.
- Een gelijke plaats alleen is geen paar.
- Verzin nooit een relatie of een nummer.
- Verzin nooit een IBAN of btw-nummer.
- Noem nooit een paar op alleen een gelijke plaats.

---

## Worked example: zelfde IBAN, bijna dezelfde naam

**Invoer** (de blokken zoals de app ze na de prompt meestuurt):

```text
RELATIES
[
  {
    "nummer": 0,
    "naam": "Jansen Installatietechniek B.V. (TESTDATA)",
    "plaats": "Utrecht",
    "iban": "NL91ABNA0417164300",
    "btw": "NL123456789B01"
  },
  {
    "nummer": 1,
    "naam": "Jansen Installatietechniek (TESTDATA)",
    "plaats": "Utrecht",
    "iban": "NL91ABNA0417164300",
    "btw": null
  },
  {
    "nummer": 2,
    "naam": "Bakkerij De Korenaar (TESTDATA)",
    "plaats": "Utrecht",
    "iban": null,
    "btw": null
  }
]
```

**Verwacht antwoord:**

```json
{
  "paren": [
    {
      "eerste": 0,
      "tweede": 1,
      "waarom": "zelfde IBAN en bijna gelijke naam",
      "zekerheid": "hoog"
    }
  ],
  "zekerheid": "hoog"
}
```

**Waarom:** Relatie 0 en 1 hebben hetzelfde IBAN, het sterkste signaal, en bijna dezelfde naam. Relatie 2 staat ook in Utrecht, maar een gelijke plaats alleen is te zwak voor een paar. Samenvoegen doet de app nooit zelf.
