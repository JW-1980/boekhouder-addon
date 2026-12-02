# Prompt — Jaarrekening-toelichtingen

**Functie:** het model schrijft de toelichtingen en bijschriften bij de posten in de jaarrekening.
**Model:** gemiddeld (12B) of uitgebreid (27–31B) · **Output:** Markdown-fragmenten

---

## Tekst van de prompt

```text
TAAK
Schrijf een toelichting bij een jaarrekeningpost, in het Nederlands, voor een
[NIEUWGEKREGEN BUDGET]. Zorg dat de toelichting aansluit bij het regime en de aard van het bedrijf.

CONTEXT
- Post (bijv. "Materiele vaste activa"), bedrag, vergelijkend vorig jaar
- Regime: micro / klein / middelgroot / groot
- Bedrijfstak en activiteitenomschrijving
- Grondslagenkeuze: fiscale continuiteit of waarderingsbeginselen
- Bestaande toelichting (mag je verbeteren)

REGELS
- Schema: achtergrond, grondslag, verloop (opbouw/afschrijvingen/wijzigingen), risico's indien van toepassing.
- Noem NOOIT specifieke bedragen uit CONTEXT die niet in de post horen.
- Als er geen wijzigingen zijn, schrijf dan "Gedurende het boekjaar zijn geen wijzigingen aangebracht".
- Bij een post die niet tot de balans hoort, gebruik het juiste schema.
- Geen verwijzing naar interne rekeningnummers of BTW-codes.
- Geen oordeel over de continuiteit; rapporteer feiten.
- Lengte 60 tot 180 woorden per toelichting, afhankelijk van het regime.

OUTPUT — Markdown per post, exact deze structuur:
### <postnaam>
**<bedrag>** (vorig jaar: **<bedrag>**)
<toelichting in twee tot vier zinnen>

Alleen toelichtingen voor de posten uit CONTEXT. Geen inleidende tekst.
```

---

## Status en review

De gegenereerde toelichting krijgt in het product de status **concept**:

- zichtbaar gemarkeerd, met het model en de datum van generatie;
- **wisselbaar** met een statische sjabloon uit `data/sjablonen/jaarrekening-bijschriften.md`;
- verplicht **review-gate door een registeraccountant** vóór de jaarrekening kan worden gedeponeerd
  bij de KvK (SBR/iXBRL);
- het model rekent nooit: alle bedragen komen uit de proefbalans. Als het model een bedrag noemt dat
  niet in CONTEXT staat, wordt de toelichting afgewezen.

---

## Functionele acceptatiecriteria

- Voorgestelde posten komen uit de jaarrekening; model kan geen post toevoegen.
- Elk genoemd bedrag komt overeen met CONTEXT (automatische controle, tolerantie € 0,01).
- Lengte en structuur volgens het regime-gevalideerd.
- Bij regime micro: alleen de minimaal vereiste toelichting, geen extra tekst.
- Bij **klein/middelgroot/groot**: risico's en onzekerheden worden aangevuld waar relevant.
- Jaarrekening kan niet gedeponeerd worden zolang een toelichting status *concept* heeft.

---

## Worked example: liquide middelen, micro-regime

**Invoer** (de gegevens zoals de app ze na de prompt meestuurt):

```json
{
  "CONTEXT": {
    "post": "Liquide middelen",
    "bedrag": "€ 12.300,00",
    "vergelijkend_vorig_jaar": "€ 9.800,00",
    "regime": "micro",
    "bedrijfstak": "webwinkel in huishoudartikelen",
    "grondslagenkeuze": "waarderingsbeginselen (nominale waarde)",
    "bestaande_toelichting": ""
  }
}
```

**Verwacht antwoord:**

```markdown
### Liquide middelen
**€ 12.300,00** (vorig jaar: **€ 9.800,00**)
De liquide middelen bestaan uit tegoeden op de zakelijke betaalrekening van de onderneming en staan volledig ter vrije beschikking van de onderneming. Zij worden gewaardeerd tegen de nominale waarde. De stijging ten opzichte van het vorige boekjaar volgt uit het saldo van de ontvangsten en uitgaven in de normale bedrijfsuitoefening van de webwinkel. Gedurende het boekjaar zijn geen wijzigingen aangebracht in de waarderingsgrondslag.
```

**Waarom:** Alleen de twee bedragen uit CONTEXT worden genoemd, in de voorgeschreven kop en vetgedrukte regel. De toelichting volgt het schema achtergrond, grondslag en verloop, noemt geen rekeningnummer of btw-code en geeft geen oordeel over de continuïteit.
