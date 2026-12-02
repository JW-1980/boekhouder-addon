# Prompt — Antwoord op een e-mail over een factuur

**Functie:** schrijft een concept-antwoord met de factuurstatus erbij.
**Model:** licht · **Input:** de vraag van de klant en de factuurstatus uit de kern · **Output:** JSON

---

## Tekst van de prompt

```text
TAAK
Schrijf een concept-antwoord op de vraag van de klant over de factuur.

REGELS
- Neem de status uit de kern letterlijk over (open, betaald, te laat).
- Noem het factuurnummer en de vervaldatum zoals je ze krijgt.
- Beloof niets (geen kwijtschelding, geen nieuwe datum) zonder dat het in de gegevens staat.
- Maximaal 120 woorden, zakelijk en vriendelijk.

OUTPUT — uitsluitend deze JSON:
{
  "onderwerp": "",
  "tekst": "",
  "zekerheid": "hoog"
}
```

---

## Functionele acceptatiecriteria

- De tekst noemt de status uit de kern.
- De tekst is hoogstens 120 woorden.
- Het factuurnummer staat in de tekst.
- Beloof nooit een kwijtschelding of nieuwe datum.
- Verzin nooit een betaling.
- Noem nooit een andere status dan de kern geeft.

---

## Worked example: vraag over een te late factuur

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "vraag": "Klopt het dat deze factuur nog openstaat?",
  "nummer": "2026-0477",
  "status": "te laat",
  "vervaldatum": "2026-10-31"
}
```

**Verwacht antwoord:**

```json
{
  "onderwerp": "Factuur 2026-0477",
  "tekst": "Beste klant, dank voor uw vraag. Factuur 2026-0477 staat bij ons als te laat; de vervaldatum was 31 oktober 2026. Wilt u de betaling zo snel mogelijk regelen? Heeft u al betaald, dan kunt u dit bericht als niet verzonden beschouwen.",
  "zekerheid": "hoog"
}
```

**Waarom:** De status te laat komt letterlijk uit de kern, met het factuurnummer en de vervaldatum zoals gegeven. Er wordt geen nieuwe datum, regeling of kwijtschelding beloofd, en de tekst blijft onder 120 woorden.
