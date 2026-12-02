# Prompt — Factuursjabloon ontwerpen

**Functie:** de gebruiker kiest een branche, twee kleuren, een kopstijl en eventueel een sfeertekst;
het model stelt de **vorm** van een Nederlands factuursjabloon voor. De rekenkern en de bestaande
renderer bepalen daarna het echte beeld; de app bewaart niets zonder goedkeuring (I6).
**Model:** licht of middel · **Input:** het blok `ONTWERP` · **Output:** JSON

**Wat het model nooit doet:** bedragen, btw-tarieven, btw-codes, factuurnummers, klantnamen, IBAN's of
andere fiscale waarden noemen of verzinnen (I5). Het levert alleen vorm en twee korte teksten.

---

## Tekst van de prompt

```text
TAAK
Ontwerp de vorm van een Nederlands factuursjabloon op A4, staand.
Je levert alleen vorm: kleuren, lettertype, kopstijl, marge, lettergrootte, zichtbaarheid van blokken,
de positie van de statutaire mededelingen en de paginering. Geen bedragen, geen btw-tarieven, geen
btw-codes, geen factuurnummers, geen klantgegevens en geen IBAN.

REGELS
- Gebruik voor primaireKleur en accentKleur de twee kleuren uit ONTWERP, tenzij je een andere kleur
  kiest die daar aantoonbaar beter bij past. Het moeten hexkleuren zijn als #1d4ed8.
- lettertype is "sans", "serif" of "mono".
- hoofdingStijl is "standaard", "modern", "klassiek" of "compact".
- De marge en de lettergrootte bepaalt de app (15 millimeter en 10,5 punten); noem ze niet in je antwoord.
- toonKvk en toonIban zijn altijd true: die blokken zijn wettelijk verplicht (art. 35a Wet OB).
- toonViesVerificatie, toonGAccount en toonQrBetaalcode zijn true of false; kies true alleen als de
  gebruiker daar in ONTWERP om vraagt.
- statutairePositie is "onder_totalen", "voet" of "zijpaneel".
- pagineringModus is "A4_strict" of "A4_multi_page".
- kopregel en voettekst zijn korte Nederlandse teksten van maximaal 120 tekens. Laat ze weg als de
  gebruiker geen bedrijfsnaam of voettekst opgaf. Verzin geen bedrijfsnaam, adres of slogan.
- Geen enkel veld erbij: geen bedrag, geen tarief, geen code, geen uitleg.

OUTPUT — uitsluitend deze JSON, zonder andere tekst en zonder markdown:
{"primaireKleur":"#1d4ed8","accentKleur":"#0f766e","lettertype":"sans","hoofdingStijl":"modern","toonKvk":true,"toonIban":true,"toonViesVerificatie":false,"toonGAccount":false,"toonQrBetaalcode":false,"statutairePositie":"onder_totalen","pagineringModus":"A4_strict","kopregel":"","voettekst":""}
```

---

## Functionele acceptatiecriteria

- De uitvoer is één JSON-object met precies de dertien vormvelden en optioneel `kopregel` en
  `voettekst`; een onbekend veld is een afkeurgrond.
- Beide kleuren zijn geldige hexkleuren; marge en lettergrootte vallen binnen hun grenzen.
- `toonKvk` en `toonIban` zijn `true`; een `false` is een afkeurgrond.
- Er staat geen bedrag, tarief, btw-code of factuurnummer in de uitvoer.
- De app toont het voorstel in de bestaande renderer; opslaan gebeurt pas na *Overnemen* en levert
  een nieuwe huisstijlversie met auditregel op.
- Bij een ongeldige of onvolledige uitvoer is er **geen** voorstel: de app zegt *Hulp nodig* en
  verzint niets.

## Afkeurgronden

1. De uitvoer is geen JSON of mist een verplicht vormveld.
2. Een kleur is geen hexkleur.
3. `lettertype`, `hoofdingStijl`, `statutairePositie` of `pagineringModus` heeft een waarde die het
   opmaakmodel niet kent.
4. `margeMm` valt buiten 10–25 of `lettergroottePt` buiten 8–14.
5. De uitvoer bevat een veld dat niet in het opmaakmodel hoort, of een bedrag, tarief, btw-code of
   factuurnummer.
6. `toonKvk` of `toonIban` is `false`; die blokken zijn wettelijk verplicht en een uitgezet blok is een afkeurgrond.

---

## Worked example: een ontwerp voor een bouwbedrijf

**Invoer** (het blok zoals de app het meestuurt):

```text
ONTWERP
{
  "branche": "bouw",
  "bedrijfsnaam": "Van Dijk Bouw B.V.",
  "primaireKleur": "#1D4ED8",
  "accentKleur": "#0F766E",
  "stijl": "modern",
  "vrijeTekst": "rustig en degelijk",
  "voettekst": "Betaling binnen 30 dagen."
}
```

**Verwacht antwoord:**

```json
{
  "primaireKleur": "#1d4ed8",
  "accentKleur": "#0f766e",
  "lettertype": "sans",
  "hoofdingStijl": "modern",
  "toonKvk": true,
  "toonIban": true,
  "toonViesVerificatie": false,
  "toonGAccount": false,
  "toonQrBetaalcode": false,
  "statutairePositie": "onder_totalen",
  "pagineringModus": "A4_strict",
  "kopregel": "Van Dijk Bouw B.V.",
  "voettekst": "Betaling binnen 30 dagen."
}
```

**Waarom:** het antwoord bevat alleen vorm en de twee teksten die de gebruiker zelf opgaf. De
kleuren zijn de gekozen kleuren, de kopstijl volgt de wens *modern*, en de wettelijke blokken staan
aan. Er staat geen bedrag, btw-code of factuurnummer in; de app rendert het voorstel met de eigen
rekenkern en de gebruiker beoordeelt het.
