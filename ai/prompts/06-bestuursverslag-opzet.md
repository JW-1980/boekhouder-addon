# Prompt — Bestuursverslag-opzet

**Functie:** zet een opzet voor het bestuursverslag met invulpunten.
**Model:** licht · **Input:** de rechtsvorm, het boekjaar en de kerncijfers · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Zet een opzet voor het bestuursverslag op, met per onderdeel de punten die de ondernemer moet
invullen.

REGELS
- Gebruik alleen de onderdelen die voor deze rechtsvorm en dit boekjaar gelden.
- Noem geen bedrag en geen percentage; de cijfers komen uit de rekenkern.
- Elk invulput is een korte vraag of opdracht aan de ondernemer.
- Verzin geen gebeurtenis of verwachting.

OUTPUT — uitsluitend deze JSON:
{
  "kop": "",
  "onderdelen": [{"titel": "", "invulpunten": []}],
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- De opzet noemt alleen onderdelen die voor deze rechtsvorm gelden.
- Elk onderdeel heeft minstens één invulpunt.
- De invulpunten zijn vragen of opdrachten aan de ondernemer.
- Noem nooit een bedrag of percentage.
- Verzin nooit een gebeurtenis in het boekjaar.
- Noem nooit een onderdeel dat niet bij de rechtsvorm past.

---

## Worked example: bv met boekjaar 2026

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "rechtsvorm": "bv",
  "boekjaar": 2026
}
```

**Verwacht antwoord:**

```json
{
  "kop": "Bestuursverslag 2026",
  "onderdelen": [
    {
      "titel": "Activiteiten",
      "invulpunten": [
        "Beschrijf de belangrijkste activiteiten in 2026."
      ]
    },
    {
      "titel": "Financiële positie",
      "invulpunten": [
        "Licht de ontwikkeling van de cijfers uit de jaarrekening toe."
      ]
    },
    {
      "titel": "Verwachtingen",
      "invulpunten": [
        "Welke ontwikkelingen verwacht u voor het komende jaar?"
      ]
    }
  ],
  "zekerheid": "hoog"
}
```

**Waarom:** Elk onderdeel bestaat alleen uit vragen of opdrachten aan de ondernemer; er staat geen bedrag, percentage, gebeurtenis of verwachting in die het model zelf bedenkt. De cijfers komen later uit de rekenkern.
