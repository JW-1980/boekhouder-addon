# Prompt — Inrichting van een nieuwe administratie

**Functie:** op basis van de intake (rechtsvorm, branche, omzet, werkmodus) stelt het model een
**volledige startconfiguratie** voor: rekeningschema, BTW-instellingen, nummerreeksen, kostenplaatsen,
factuursjabloon en verwerkingsregels.
**Model:** gemiddeld (12B) · **Input:** intakeformulier · **Output:** JSON (configuratiespecificatie)

> Dit is de prompt met de **grootste ontlastingswaarde**: één intake, een complete administratie.

---

## Tekst van de prompt

```text
TAAK
Stel een volledige startconfiguratie voor voor een nieuwe administratie.

CONTEXT (uit het intakeformulier)
- Rechtsvorm: eenmanszaak | eenpersoons-BV | vof | bv | nv | stichting | vereniging
- Startdatum boekhouding
- Omzet per jaar (indicatie)
- Aantal medewerkers
- Branche (korte omschrijving)
- Verkoopt aan: particulieren | bedrijven | beide | overheid | verenigingen | buitenland
- Werkt met: eigen producten | diensten | uren | kassa | webshop | projecten | voorraad
- Heeft: bedrijfspand | eigen bedrijfsmiddelen | verhuur | export | btw-verlegging
- Vastgoed of financiering
- Gewenste rekeningschema-mentaliteit: simpel (ZZP) of volledig (MKB)

REGELS
- Gebruik UITSLUITEND rekeningen uit GROOTBOEK en codes uit BTW-TABEL.
- Kies alleen verwerkingsregels die passen bij de opgegeven werkmodus.
- Lever altijd: rekeningschema, BTW-configuratie, nummerreeksen, en een lijst van voorgestelde
  verwerkingsregels.
- Verzin geen rekeningnummers of BTW-codes.
- **Nummerreeksen:** gebruik alleen de vijf bestaande entiteiten `facturen`, `offertes`, `bonnen`,
  `herinneringen` en `creditnota`. Verzin geen reeks voor projecten, orders of iets anders: de app
  kent die niet en het voorstel wordt dan geweigerd.
- **Nummerreeksen:** zet in het voorvoegsel het token `JJJJ` in plaats van een jaar. `JJJJ` wordt
  bij uitgifte het jaar van het document: `JJJJ-` geeft in 2026 het nummer `2026-0001` en in 2027
  `2027-0001`. Gebruik nooit een vast jaar zoals `2026-`.
- **Nummerreeksen:** `per_jaar: true` (elk jaar opnieuw beginnen) alleen met `JJJJ` in het
  voorvoegsel; een reeks zonder dat token telt door (`per_jaar: false`). De creditnota houdt het
  vaste voorvoegsel `C-JJJJ-` en begint per jaar; inkoop (`bonnen`) en `herinneringen` hebben geen
  voorvoegsel en geen jaarreset.
- Bij een eenmanszaak met eenpersoons-BV: meld in "aandachtspunten" dat er fiscale
  verschillen zijn (winst uit arbeid, tariefsaanpassing).

OUTPUT — uitsluitend deze JSON:
{
  "rekeningschema": [{"nummer": "", "naam": "", "btw_standaard_inkoop": "", "btw_standaard_verkoop": ""}],
  "btw": {"tijdvak": "maand|kwartaal|jaar", "kor": false, "kolom": 1,
          "verlegging": "", "oss": false},
  "nummerreeksen": [{"entiteit": "", "prefix": "", "start": 1, "per_jaar": true}],
  "kostenplaatsen": [""],
  "verwerkingsregels": [{"trigger": "", "actie": "", "grootboek": ""}],
  "factuursjabloon": {"huisstijl_toon": "", "betalingsvoorwaarden": "", "voetnoot": ""},
  "aandachtspunten": [""],
  "samenvatting": "Maximaal 40 woorden voor de gebruiker."
}
```

---

## Worked example — zzp'er dienstverlener

**Intake:** eenmanszaak · start 01-01-2026 · omzet € 120.000 · geen medewerkers ·
branche "webdesign en development" · verkoopt aan beide · werkt met uren · geen bedrijfspand ·
eigen bedrijfsmiddelen (laptop) · geen export · geen verlegging · simpel schema

**Verwachte uitvoer (ingekort):**

```json
{
  "rekeningschema": [
    {"nummer": "1000", "naam": "Kas",                 "btw_standaard_inkoop": "",        "btw_standaard_verkoop": ""},
    {"nummer": "1100", "naam": "Bank",                "btw_standaard_inkoop": "",        "btw_standaard_verkoop": ""},
    {"nummer": "1200", "naam": "Debiteuren",          "btw_standaard_inkoop": "",        "btw_standaard_verkoop": ""},
    {"nummer": "2000", "naam": "Crediteuren",         "btw_standaard_inkoop": "INKOOP-21", "btw_standaard_verkoop": ""},
    {"nummer": "2100", "naam": "Te betalen BTW",      "btw_standaard_inkoop": "INKOOP-21", "btw_standaard_verkoop": ""},
    {"nummer": "3000", "naam": "Eigen vermogen",     "btw_standaard_inkoop": "",        "btw_standaard_verkoop": ""},
    {"nummer": "4010", "naam": "Omzet uit diensten", "btw_standaard_inkoop": "",        "btw_standaard_verkoop": "HOOG-21"}
  ],
  "btw": {"tijdvak": "kwartaal", "kor": false, "kolom": 1, "verlegging": "geen", "oss": false},
  "nummerreeksen": [
    {"entiteit": "facturen",      "prefix": "JJJJ-",   "start": 1, "per_jaar": true},
    {"entiteit": "offertes",      "prefix": "O-JJJJ-", "start": 1, "per_jaar": false},
    {"entiteit": "bonnen",        "prefix": "",        "start": 1, "per_jaar": false},
    {"entiteit": "herinneringen", "prefix": "",        "start": 1, "per_jaar": false},
    {"entiteit": "creditnota",    "prefix": "C-JJJJ-", "start": 1, "per_jaar": true}
  ],
  "kostenplaatsen": [],
  "verwerkingsregels": [
    {"trigger": "Scan & Herken: boekhoudsoftware", "actie": "boek op", "grootboek": "6300"},
    {"trigger": "Scan & Herken: benzine",          "actie": "boek op", "grootboek": "6700"},
    {"trigger": "Scan & Herken: verzekering",      "actie": "boek op", "grootboek": "6400"}
  ],
  "factuursjabloon": {"huisstijl_toon": "informeel zakelijk", "betalingsvoorwaarden": "30 dagen", "voetnoot": "Prijs excl. btw. Betaling binnen 30 dagen."},
  "aandachtspunten": [
    "Bij een overstap naar een eenpersoons-BV verandert de fiscale behandeling van je eigen uren.",
    "Rond je btw-aangifte af met de 21-puntencontrole voor verzending.",
    "Stel een herinneringsregel in op dag 7 na vervaldatum."
  ],
  "samenvatting": "Een eenvoudig ZZP-schema voor dienstverlening met 21 procent btw. Uren worden op projecten vastgelegd en automatisch gefactureerd."
}
```

---

## Functionele acceptatiecriteria

| # | Controle |
|---|---|
| 1 | Alle rekeningnummers bestaan in `data/grootboekschema/grootboekschema-zzp.csv` of `-mkb-uitbreiding.csv` |
| 2 | Alle BTW-codes bestaan in `data/btw/btw-codes-2026.csv` en zijn geldig per 01-01 van het eerste boekjaar |
| 3 | **BTW-tijdvak wordt berekend**, niet gegokt: jaaraangifte alleen als aan alle vier voorwaarden is voldaan, waaronder structureel minder dan € 1.883 btw per jaar en natuurlijk persoon (zie functioneel ontwerp §3.2); anders kwartaal, met waarschuwing bij structurele overschrijding |
| 4 | KOR wordt **niet** voorgeschreven; het model vraagt of de gebruiker erop wil en meldt de melddeadline: uiterlijk 4 weken vóór het tijdvak waarin de KOR moet ingaan (voor 1 januari: 3 december) |
| 5 | Verwerkingsregels verwijzen naar bestaande grootboekrekeningen |
| 6 | `aandachtspunten` bevat de fiscale aandachtspunten van de intake (IB/Vpb, export, verlegging, Eerste btw-aangifte) |
| 7 | De gebruiker kan elk element afkeuren; **niets wordt stilzwijgend toegepast** |
| 8 | De configuratie is **omkeerbaar**: "Configuratie terugzetten" herstelt de beginsituatie |
| 9 | Bij een bestaande administratie: de intake levert een **aanvullingsplan**, geen overschrijving |
| 10 | Het resultaat is te downloaden als **template-administratie** voor volgende klanten |
| 11 | De nummerreeksen gebruiken `JJJJ` (het jaar van het document) en nooit een vast jaar; `per_jaar` alleen mét `JJJJ`; alleen de vijf bestaande entiteiten (facturen, offertes, bonnen, herinneringen, creditnota) en geen verzonnen reeks |

---

## Waarom deze prompt belangrijk is

Voor de doelgroep "boekhouder met 40 klanten" is dit de snelste onboardingroute: per klant de intake
invullen, het model levert de configuratie, de boekhouder keurt. Dat haalt het inrichtwerk uit de
kritieke route van iedere nieuwe administratie — en sluit aan bij het beginscherm van het product
(`FUNCTIONEEL-DESIGN.md` §16, rij *Nieuwe administratie*).