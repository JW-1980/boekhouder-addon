# Welke SBR-taxonomie de eerste btw-aangifte gebruikt, en wie de mapping levert

**Stand 07-11-2026.** Dit document hoort bij **AANGIFTE-8** in `docs/BESLUITEN.md` §98. Dat besluit
legt de **versieregel** vast: voor een tijdvak in 2026 is dat NT21 (20261209). De **entry point** en
de **mapping** zijn nog geen besluit: die zijn een aanbeveling en een voorwaarde, en de app genereert
niets tot een externe SBR-specialist ze heeft geleverd en gevalideerd. Dit document licht beide
delen toe en hoort bij de transportlaag in `docs/INDENINGSKANALEN.md`.

## 1. De vraag

De app kan de btw-aangifte berekenen en controleren, maar maakt nog geen SBR-bericht. Voor de
eerste elektronische btw-aangifte zijn twee dingen nodig:

1. de juiste **Nederlandse Taxonomie (NT)** en de juiste **entry point** voor de btw-aangifte;
2. een **mapping** van de rubrieken van de aangifte naar de elementen van die taxonomie, met de
   bijbehorende business rules.

Zonder die twee is een XBRL-bestand een gok en wordt het door de Belastingdienst geweigerd. De app
mag daarom geen taxonomieversie of elementnaam verzinnen (G4, §4.3).

## 2. De versieregel: NT21 voor een tijdvak in 2026

**Besloten (AANGIFTE-8).** De eerste elektronische btw-aangifte ondersteunt **de NT-versie van het
jaar waarin het aangiftetijdvak valt**. Voor een tijdvak in **2026** is dat **NT21** (pakket
`20261209`). Een aangifte over 2026 die in 2027 wordt gedaan, gebruikt dus **niet** de dan
nieuwste NT, maar NT21. Dat is dezelfde regel als bij de KvK: het beginjaar van de periode is
leidend, niet het jaar van indienen (besluit D-F2567, `docs/onderzoek/MVP-61-XBRL-DEPONERING.md`
§3.1).

**Waarom NT21 en niet NT20.** NT20 hoort bij 2025. De btw-aangifte over een tijdvak in 2026 hoort
bij het 2026-pakket. De bestaande, geverifieerde tabel `data/sbr/kvk-taxonomie-versies.csv` noemt
NT21 (20261209) als het pakket voor boekjaar 2026. Of de **btw-entry-point** in datzelfde pakket
staat en hoe die heet, is **niet in de repository gecontroleerd**; dat is juist het werk van de
SBR-specialist. Daarom is NT21 de versie, maar blijven de entry point en de mapping te verifiëren.

**Wat dit niet betekent.** NT21 is geen bewijs dat de btw-mapping klopt. De versie is één ding; de
entry point, de elementen, de contexten, de eenheden en de business rules zijn een tweede. Zolang
die niet zijn geverifieerd, blijft de app bij *zelf indienen en vastleggen* en maakt zij geen
XBRL-bestand.

### Waarom niet meteen de nieuwste NT

De nieuwste NT kan elementen hebben verwijderd of hernoemd. Een aangifte over 2026 moet valideren
tegen het 2026-pakket, ook als er in 2027 al een NT22 ligt. De app kiest de versie dus op basis van
het tijdvak, niet op basis van de datum van vandaag. Voor een tijdvak in 2027 geldt NT22 (of de
dan vastgestelde opvolger); die versie wordt pas toegevoegd als zij is gepubliceerd en
geverifieerd.

## 3. Wie levert en valideert de mapping

**Aanbeveling.** De mapping wordt **niet door de app of door een taalmodel** bedacht. Twee rollen:

| Rol | Verantwoordelijkheid |
|---|---|
| **Externe SBR-specialist** (of de fiscaal adviseur van de operator) | Levert de entry point, de elementnamen, de contexten, de eenheden, de verplichte velden en de business rules voor de btw-aangifte; valideert een proefinstantie met Arelle en, waar beschikbaar, met de preproductieomgeving van de Belastingdienst |
| **Operator** | Keurt de mapping goed, legt haar vast als besluit en levert het pakket met bron, versie, datum en SHA-256 aan de repository |

De app zelf doet alleen wat zij kan bewijzen: zij leest de vastgelegde mapping, controleert de
hash van het pakket en weigert te genereren als de versie of de hash niet klopt. Zij neemt geen
mapping uit een model of uit een aanname over.

**Waarom een externe specialist.** De repository heeft geen registeraccountant en geen SBR-expert
in dienst; §6.1 vervangt een RA door onderzoek in officiële bronnen. Voor een **mapping** is dat
onderzoek alleen niet genoeg: de elementnamen en business rules zijn een formele specificatie die
tegen het officiële pakket moet worden gecontroleerd. Dat is werk voor iemand die de NT en de
aangifte kent. De operator draagt de goedkeuring; de app draagt de technische controle.

## 4. Vastlegging in de repository

Voorgestelde bestanden (nog niet aangemaakt; zij komen in dezelfde PR als de generator):

| Bestand | Inhoud | Status tot verificatie |
|---|---|---|
| `data/sbr/btw-taxonomie-versies.csv` | versie, pakketdatum, entry point, geldigheidsperiode, bron-URL, SHA-256 | `te-valideren` |
| `data/sbr/btw-concepten.csv` | rubriek, elementnaam, context, eenheid, verplicht, bron | `te-valideren` |
| `docs/onderzoek/BTW-XBRL-MAPPING.md` | de mapping, de proefinstantie, de Arelle-uitkomst en de bronnen | `ONTWERP` tot de specialist en de operator tekenen |

Regels:

- CSV volgens `data/README.md`: puntkomma, UTF-8 met BOM, evenveel kolommen per rij, geen
  puntkomma in vrije tekst.
- Elke rij draagt een bron-URL en een status (`te-valideren` of `geverifieerd`).
- De app laadt alleen een versie met status `geverifieerd` en een kloppende SHA-256. Een onbekende
  versie is een **harde blokkade**, geen waarschuwing.
- De 21-puntencontrole blijft daarnaast bestaan; XBRL-validatie vervangt haar niet.

## 5. Validatie

De generator doorloopt vóór verzending:

1. **Eigen controle** in de rekenkern: de rubrieken, de totalen en de 21 punten.
2. **XBRL-validatie** tegen de NT21-pakketten (inclusief de OB-entry point) met **Arelle** of een
   gelijkwaardige validator. Arelle is een ontwikkel- en testhulpmiddel; de app hoeft hem niet mee
   te leveren, maar zonder een geslaagde validatie gaat er geen bericht uit.
3. **Preproductie** bij de Belastingdienst, als de aansluiting er is. Een geslaagde Arelle-run is
   geen bewijs dat de ontvanger het bericht aanneemt.
4. **Bewijs bewaren**: de gevalideerde instantie, de hash, de validatorversie, de uitkomst en de
   datum horen bij de aangifte.

## 6. Wat de eerste versie wel en niet ondersteunt

**Wel (voorstel):**

- de **standaard btw-aangifte** over een tijdvak in 2026, met de rubrieken die de rekenkern al
  berekent;
- de bestaande 21-puntencontrole en de bestaande bevestiging door een mens;
- de drie indieningsscenario's uit `docs/INDENINGSKANALEN.md`, als het bericht eenmaal bestaat.

**Niet (voorstel):**

- suppleties (eigen berichtsoort en eigen regels);
- de opgaaf ICP (aparte SBR-berichtsoort; I8 blijft wel gelden);
- de jaarrekening bij de KvK (B3–B11 van MVP-61);
- de inkomstenbelasting, Vpb, loon en dividend (eigen ontwerpen en eigen berichten);
- OSS en KOR als aparte aangiften (nu alleen als kenmerk in de btw-aangifte).

## 7. Open punten

| Nr | Punt | Gevolg |
|---|---|---|
| NT-01 | De OB-entry point en de elementen van NT21 zijn niet tegen het pakket gecontroleerd | Geen btw-XBRL tot een specialist dit bewijst |
| NT-02 | Er is nog geen externe SBR-specialist aangewezen | De operator moet iemand aanwijzen of de mapping zelf laten controleren |
| NT-03 | Arelle is in deze sessie niet voor de btw-mapping gebruikt; voor de KvK is Arelle 2.47.0 op 21-10-2026 wel gebruikt (zie `docs/onderzoek/MVP-61-XBRL-DEPONERING.md`) | De btw-validatiestap is nog niet bewezen |
| NT-04 | De preproductie-aansluiting bij de Belastingdienst bestaat nog niet | Een echte aanlevering is niet getest |
| NT-05 | De btw-rubrieken 1c, 1d, 3c/OSS en de controlepunten P09/P10/P12/P13/P15/P16 zijn nog niet compleet | Zelfs met een geldige mapping zou de aangifte nog onvolledig zijn; eerst de rekenkern afmaken |

## 8. Aanbeveling in één alinea

Gebruik **NT21 (20261209)** voor de eerste btw-aangifte over een tijdvak in **2026**, laat de
entry point en de mapping leveren en valideren door een **externe SBR-specialist**, laat de
**operator** de mapping en het pakket goedkeuren en de SHA-256 vastleggen, en blokkeer de generator
hard zolang de versie, de hash of de Arelle-validatie niet klopt. Bouw de btw-XBRL pas als de
rekenkern compleet is (NT-05); anders genereert de app een geldig bestand met onjuiste cijfers.
