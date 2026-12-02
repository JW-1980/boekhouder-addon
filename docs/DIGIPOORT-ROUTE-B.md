# Digipoort route B — wat er nodig is en waarom de app nog niet verzendt

**Status: GEBLOKKEERD, niet gebouwd.** Route B is in de wizard zichtbaar maar uitgeschakeld. De app
verstuurt niets en toont nooit een ontvangstbewijs dat zij niet heeft. Dit is geen ontbrekende knop
maar een externe afhankelijkheid: zonder certificaat, aansluiting en machtiging is een echte
verzending niet mogelijk, en een nagebootste verzending is verboden (G6/G7, I7).

## 1. Wat de wet en de kanaalleverancier eisen

| Eis | Bewijs | Status |
|---|---|---|
| Een **PKIoverheid services servercertificaat** is nodig voor SBR | [Belastingdienst — aansluiten op SBR](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/intermediairs/aangifte_doen/standard_business_reporting/aansluiten_op_sbr_wat_moet_u_doen/aansluiten_op_sbr_wat_moet_u_doen) | `GEVERIFIEERD` |
| De oude **Digipoort-WUS**-omgeving stopt voor de Belastingdienst op **1-12-2026**; daarna alleen de nieuwe Digipoort | [Logius — Digipoort](https://www.logius.nl/onze-dienstverlening/gegevensuitwisseling/digipoort) | `GEVERIFIEERD` |
| **G1/G3**-certificaten vervallen uiterlijk **12-11-2028**; overstappen op **G4** is nodig | [Logius — PKIoverheid](https://www.logius.nl/onze-dienstverlening/toegang/pkioverheid) | `GEVERIFIEERD` |
| Een **machtiging per klant** en een aansluiting/contract bij de kanaalleverancier | Nog niet in een officiële bron met de exacte vorm vastgesteld | `ONBEKEND` |
| Het bericht moet het juiste **SBR/XBRL**-formaat en de juiste taxonomie hebben | Nederlandse Taxonomie is nog niet geraadpleegd | `ONBEKEND` |

De operator heeft in `docs/BESLUITEN.md` **D-IB-1** vastgelegd dat de app in release 1.0 **niet zelf
indient**. Route B is daarom ook een productbesluit, niet alleen een technische vraag. Een nieuwe
implementatie vereist een nieuw besluit dat D-IB-1 vervangt of aanvult.

## 2. Wat de app al doet

- Route A (zelf indienen) en route C (intermediair) werken: downloadbaar invulblad, kopieerbare
  samenvatting, menselijke bevestiging en een onveranderlijke momentopname.
- Route B staat zichtbaar uitgeschakeld met de reden: geen certificaat, machtiging en goedgekeurde
  Digipoort-koppeling.
- Er is **geen** netwerkclient, **geen** nep-endpoint en **geen** succesmelding zonder bewijs.
- De IB-aangifte en het btw-ontwerp wijzen beide op dezelfde toekomstige transportlaag; die laag is
  nog niet gebouwd.

## 3. Wat de operator moet aanleveren voordat code zin heeft

1. Een **besluit** in `docs/BESLUITEN.md` dat route B voor deze release mogelijk maakt, met de
   verantwoordelijkheid voor de machtiging en de bewaring van het ontvangstbewijs.
2. Een **PKIoverheid G4 services servercertificaat** met de private sleutel in de Windows-
   certificaatopslag (niet in de repository, niet in een `.env`-bestand).
3. Het **OIN** van de werkomgeving en de **aansluiting** bij de nieuwe Digipoort (test- en
   productieomgeving).
4. De **machtiging per klant** en de manier waarop de app die vastlegt en intrekt.
5. De **officiële endpoint-specificatie** en de **SBR-taxonomie** voor de IB-aangifte (2026), inclusief
   het verplichte berichtformaat en de foutcodes.
6. Een **testcertificaat en testmachtiging** om de koppeling end-to-end te bewijzen zonder een echte
   aangifte te doen.

## 4. Ontwerp van de transportlaag (pas bouwen na punt 3)

- Een aparte laag, gedeeld met de btw-aangifte, met een `Verzender`-contract: bericht, idempotentie-
  sleutel, tijdstip en ontvangstbewijs.
- Certificaatselectie uit de Windows-store op thumbprint; de private sleutel verlaat de store nooit.
- Onbekende of verlopen certificaten, een ontbrekende machtiging en een ongeldige taxonomie zijn
  **blokkades** vóór verzending.
- Maximaal drie pogingen met backoff; alleen een ontvangstbewijs van Digipoort maakt de status
  "verzonden". Een time-out is "niet verzonden" en wordt als bewijs bewaard.
- Geen bedrijfsgegevens in logs; het auditlog bewaart de handeling, het kanaal en het ontvangstbewijs,
  niet de inhoud van de aangifte.
- De knop blijft menselijke bevestiging vereisen (I7); de app verstuurt nooit automatisch.

## 5. Conclusie

Route B is **niet in code op te lossen** zonder de zes punten uit §3. De bestaande blokkade is de
juiste toestand: de app vertelt wat ontbreekt en doet geen alsof. Zodra het besluit, het G4-certificaat,
het OIN, de machtiging en de specificatie er zijn, kan de transportlaag worden gebouwd en met een
testmachtiging worden bewezen.
