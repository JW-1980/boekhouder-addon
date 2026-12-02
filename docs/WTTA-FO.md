# Functioneel ontwerp — Wet toelating terbeschikkingstelling van arbeidskrachten (Wtta)

**Status:** F1, F2, F3, F4, F6 en F7 zijn **in de code gebouwd** (F1/F2/F3/F6 op 28-10-2026,
besluit WTTA-1, [`docs/BESLUITEN.md`](BESLUITEN.md) §60; F4/F7 daarna in de K5-5/F7-laag; zie §10).
F5 is als **voorstel** gebouwd; de betaalrunkoppeling ontbreekt.

**Aanleiding.** Mail van de accountant van de operator (28-10-2026): met ingang van 1 januari 2027 treedt de Wtta in
werking; wie uitzendkrachten inleent of uitleent, of eigen personeel (af en toe) bij klanten of collega-bedrijven
inzet, moet daar iets mee. Het product moet dat voor 2027 ondersteunen.

**Grens.** Het product is boekhoudsoftware, geen juridisch adviseur. Het product beslist niet of een relatie juridisch
"terbeschikkingstelling" is (tegenover aanneming van werk of een opdracht): **de gebruiker kiest**, het product legt
vast, rekent en waarschuwt (G4).

---

## 1. Wat de wet regelt (onderzoek 28-10-2026)

Zekerheid zoals in `docs/BESLUITEN-FISCAAL.md`: `HOOG` = letterlijk op een officiële overheidspagina gelezen;
`MIDDEL` = alleen in secundaire bronnen (advieskantoren, vakpers) die elkaar niet tegenspreken; `ONBEKEND` = geen bron
gevonden. De wetstekst zelf (Staatsblad 2026, 159, en de geconsolideerde Waadi op wetten.overheid.nl) is in deze
sessie **niet** gelezen: officielebekendmakingen.nl gaf 403 en wetten.overheid.nl had de toestand per 1-1-2027 niet.
Alles hieronder blijft daarom tegen de wetstekst te controleren voordat er iets op wordt gebouwd.

### 1.1 Tijdlijn

| Datum | Wat | Bron | Zekerheid |
|---|---|---|---|
| 1-11-2026 t/m 31-12-2026 | Bestaande uitleners melden zich aan voor de overgangsregeling | [W-OP] | `HOOG` |
| 1-1-2027 | De Wtta treedt in werking ("gaat in op 1 januari 2027") | [W-OP], [W-NAU-OVER] | `HOOG` |
| 1-5-2027 t/m 30-6-2027 | Uitleners vragen bij de NAU toelating of ontheffing aan | [W-OP] (niet letterlijk overgenomen) | `MIDDEL` |
| 1-7-2027 | Inleners kunnen in het openbare register controleren of een uitlener is toegelaten | [W-NAU-OVER] | `HOOG` |
| 1-1-2028 | De Nederlandse Arbeidsinspectie handhaaft; de Waadi-check bij KVK vervalt | [W-OP], [W-NAU-OVER] | `HOOG` |

Een pagina van dezelfde toezichthouder ([W-NAU-HOME]) noemt 1-1-2028 als de datum vanaf wanneer uitleners alleen met
toelating actief mogen zijn; dat is verenigbaar met de handhavingsdatum en de overgangsregeling, maar de juridische
werking van de overgangsregeling (wie mag tussen 1-1-2027 en de beslissing doorgaan) staat alleen in [W-LL] (`MIDDEL`).

### 1.2 Verplichtingen van de uitlener

| Verplichting | Bron | Zekerheid |
|---|---|---|
| Alleen uitlenen met toelating (vergunning) van de NAU of een ontheffing | [W-OP], [W-NAU-OVER] | `HOOG` |
| Waarborgsom € 100.000, tenzij vrijstelling | [W-OP], [W-NAU-OVER] | `HOOG` |
| VOG; voldoen aan het normenkader (juist loon, juiste aangiften, gekeurde huisvesting); periodieke inspectie | [W-OP], [W-NAU-OVER] | `HOOG` |
| Ook wie *incidenteel* personeel uitleent valt eronder | [W-NAU-OVER] | `HOOG` |
| Toelating vier jaar geldig, niet overdraagbaar; ontheffing alleen als uitlenen een zeer beperkt deel van de activiteiten is; een uitzendonderneming (art. 7:690 BW) krijgt geen ontheffing; voorlopige toelating met € 50.000 | [W-LL] | `MIDDEL` |
| Voorbereiding: eHerkenning niveau 3 en een Berichtenbox voor bedrijven | [W-OP] | `HOOG` |
| Ontheffing alleen als: over minstens 12 maanden loon is betaald, de vergoedingen voor ter beschikking gestelde arbeidskrachten minder dan 10 % van de omzet zijn en niet meer dan € 5 miljoen per jaar; met een verklaring van een accountant, jaarlijks vóór 1 november opnieuw onderbouwen. Een ontheffing geldt alleen voor de toelatingsplicht, niet voor de andere Wtta-plichten | [W-KST9] (10 %, € 5 miljoen), [W-NB] (alle punten), [W-BLG] (vóór 1 november) | `MIDDEL` |
| Volledig buiten de toelatingsplicht: uitlenen binnen een concern, collegiaal uitlenen zonder winstoogmerk (alleen de loonkosten), sociale werkbedrijven en enkele andere | [W-NB] | `MIDDEL` |
| Vrijstelling van de waarborgsom: op 31-12-2026 minstens vier jaar onafgebroken met uitlenen als activiteit in het Handelsregister, die vier jaar aantoonbaar uitgeleend, en een verklaring betalingsgedrag van ten hoogste drie maanden oud | [W-NB]; [W-OP] noemt "minstens 4 jaar" | `MIDDEL` |

### 1.3 Verplichtingen van de inlener

| Verplichting | Bron | Zekerheid |
|---|---|---|
| Geen zaken doen met een niet-toegelaten uitlener (inleenverbod); alleen toegelaten of ontheven uitleners. **Let op:** art. 12d lid 1 is per 1-1-2027 nog niet in werking; volgens Stb. 2026, 159 geldt het inleenverbod per **1-1-2028**. Alleen de administratieplicht in lid 2-4 geldt vanaf 1-1-2027. | [W-OP], [W-NAU-OVER], Waadi art. 12d lid 1 (toekomstige tekst), Stb. 2026, 159 | `HOOG` voor de wettekst; `HOOG` voor 1-1-2028 |
| Administratieplicht: vastleggen welke arbeidskrachten via welke uitlener zijn ingeleend | Waadi art. 12d lid 2 | `HOOG` |
| Die vastlegging uiterlijk op de dag waarop de terbeschikkingstelling aanvangt, ook bij doorlenen; arbeidsvoorwaarden tijdig aan de uitlener doorgeven | Waadi art. 12d lid 2; [W-RS] | `HOOG` voor de dag; `MIDDEL` voor de rest |
| Meewerkplicht bij inspecties | [W-LL] | `MIDDEL` |
| Een intrekking of schorsing van de toelating werkt binnen vier weken na bekendmaking (zichtbaar in het register); vanaf de bekendmaking geen nieuwe krachten meer inlenen | [W-NB] | `MIDDEL` |
| De hele keten moet voldoen: elke uitlener en elke doorlener moet zijn toegelaten | [W-NB], [W-MOORE] | `MIDDEL` |
| Boete en last onder dwangsom bij inlenen van een niet-toegelaten uitlener | [W-OP] (boete), [W-LL] (dwangsom) | `HOOG` / `MIDDEL` |
| **Hoogte van de boete** | — | `ONBEKEND` |
| De precieze gegevens van de administratieplicht (velden, bewaartermijn) | Waadi art. 12d lid 2-4 (toekomstige tekst 1-1-2027) | `HOOG` voor de minimale velden; de wet noemt alleen "welke arbeidskracht door welke rechtspersoon of onderneming" en zeven jaar na het einde van het kalenderjaar |

### 1.4 Openbaar register

Er komt een openbaar register van toegelaten uitleners en aangewezen inspectie-instellingen ([W-NAU-OVER], `HOOG`).
**Onbekend** (`ONBEKEND`): welke velden het bevat, waarop je zoekt (KvK-nummer, naam, toelatingsnummer), en of er een
API of bulkbestand komt. De Waadi-check bij KVK vervalt op 1-1-2028 ([W-OP]).

### 1.5 Inlenersaansprakelijkheid (art. 34 Invorderingswet 1990) en de G-rekening

- **Nu** (zonder Wtta): de inlener kan aansprakelijk worden gesteld voor loonheffingen en btw die de uitlener niet
  betaalt; het risico wordt beperkt met een verklaring betalingsgedrag, het voldoen aan de administratieve
  verplichtingen en het storten van "het deel van het factuurbedrag dat is bestemd voor de loonheffingen en
  omzetbelasting" op de G-rekening van de uitlener ([W-BD-INL], `HOOG`). De pagina noemt geen percentage.
- **Vanaf belastingtijdvakken 2027:** een wettelijk vermoeden dat de **hoogte** van de bestaande
  inlenersaansprakelijkheid (art. 34 IW 1990) per tijdvak **35% van het bedrag van de factuur** is,
  weerlegbaar met tegenbewijs. Het is geen zelfstandige aansprakelijkheid van 35%. Dit staat sinds
  **Stb. 2025, 431** (Fiscale verzamelwet 2026, artikel XI, onderdeel D) in **artikel 34a van de
  Invorderingswet 1990**; de toekomstige tekst per 1-1-2027 is gelezen op
  `https://wetten.overheid.nl/BWBR0004770/2027-01-01/0`. Zekerheid `HOOG` voor het percentage en de
  vermindering met wat op de betreffende factuur naar de G-rekening is betaald. De wettelijke
  evenredige vermindering als de som van alle inleners de openstaande aanslag overstijgt, en de
  uitzonderingen van art. 34 lid 4/5 (kennis/verwijtbaarheid), zijn nog niet in de app gebouwd.
  Volgens de secundaire bronnen geeft het SNA-keurmerk onder de Wtta geen juridische vrijwaring meer
  en vervalt het depotstelsel; dat deel is `MIDDEL`.
- Of de 35% over de factuursom **inclusief of exclusief btw** gaat: `ONBEKEND`. De wet zegt "het bedrag van de
  factuur" en maakt dat niet expliciet; de app laat de gebruiker de grondslag daarom zelf kiezen.

### 1.6 Btw

Bij het uitlenen van personeel kan de btw-verleggingsregeling gelden; dat is al onderzocht ([`BD-VERLEG-OA`](BESLUITEN-FISCAAL.md)).
Er is **geen bron gevonden** dat de Wtta de btw wijzigt. De Wtta raakt de boekhouding dus via relaties, inkoop,
betalingen (G-rekening) en signalering, niet via de btw-aangifte.

---

## 2. Wat het product nu heeft (inventaris, 28-10-2026, uit de code en de data gelezen)

| Onderdeel | Stand | Bewijs |
|---|---|---|
| Relatiekaart met KvK-nummer en IBAN | Gebouwd | `FUNCTIONEEL-DESIGN.md` §5.2 (migratie 007) |
| Kostenrekeningen voor ingeleend personeel | Bestaan in de seed: `5990` *Tijdelijk personeel - uitzendkrachten* (MKB-uitbreiding) en `5003` *Lonen - interim-/uitzendkrachten* (zzp), beide RGS `WBedOvpUik`, voorstelcode `INKOOP-21` | `data/grootboekschema/grootboekschema-mkb-uitbreiding.csv`, `data/grootboekschema/grootboekschema-zzp.csv` |
| Verlegging bij uitlenen | Onderzocht (bron `BD-VERLEG-OA`) | `docs/BESLUITEN-FISCAAL.md` |
| G-rekening | Alleen een factuursjabloon voor de bouw (`nl-bouw-g-rekening-geavanceerd-101`) met een IBAN-veld en een percentage; **geen** G-rekeningveld op de relatie, **geen** gesplitste betaling, **geen** boeking van een storting | `data/sjablonen/catalogus.json` |
| Waadi-check of Wtta-registercontrole | **Niet aanwezig** | zoekopdracht `wtta`, `waadi`, `uitlener` in code en ontwerp: geen treffers buiten de loonaangifte |
| Salaris: aard arbeidsverhouding *uitzendkracht* | Codelijst loonaangifte (code 11) | `docs/BESLUITEN-FISCAAL.md`, `data/loon/codes-aard-arbeidsverhouding.csv` |

---

## 3. Voor wie

| Doelgroep | Wat de Wtta voor hen betekent | Gevolg voor het product |
|---|---|---|
| **A. Inlener** (huurt uitzendkrachten, gedetacheerden, payrollers in) | Uitlener controleren, vastleggen, aansprakelijkheid beperken | F2–F5 |
| **B. Uitlener**, ook incidenteel (zet eigen personeel bij een klant of collega-bedrijf in) | Toelating of ontheffing nodig, deadlines | F6 |
| **C. Geen van beide** | Niets | Eén vraag, daarna geen meldingen (F1) |

---

## 4. Functies (voorstel)

F1, F2, F3, F4, F6 en F7 zijn gebouwd (§10; F4 als indicatie); F5 is als voorstel gebouwd met een open betaalrunkoppeling. De volgorde is de bouwvolgorde (besluit W-B1).

### F1 — Wtta-profiel van de administratie

Bij *Instellingen → Administratie* één vraag met drie aankruisvakjes: *Wij lenen arbeidskrachten in*, *Wij lenen
arbeidskrachten uit (ook af en toe)*, *Geen van beide*. Standaard **niet beantwoord**; zolang dat zo is staat er één
taak in het meldingscentrum ("Leent u personeel in of uit? Vanaf 2027 geldt de Wtta"), die verdwijnt na een antwoord.
Wijzigen geeft een auditregel. De antwoorden zetten F2–F6 aan of uit; zonder antwoord geen signalen (geen ruis).

### F2 — Uitlener op de relatiekaart

Bij een relatie die leverancier is (alleen als F1 *inlenen* aan staat):

| Veld | Waarden | Opmerking |
|---|---|---|
| Uitlener van arbeidskrachten | ja / nee | Keuze van de gebruiker (§ Grens) |
| Wtta-status | *toegelaten*, *ontheffing*, *overgangsregeling*, *niet toegelaten*, *onbekend* | Standaard *onbekend* |
| Gecontroleerd op | datum | Verplicht bij elke status behalve *onbekend* |
| Gecontroleerd door, bron | gebruiker; vrije tekst (bijv. "register NAU") | |
| G-rekening (IBAN) | IBAN | Gevalideerd zoals het gewone IBAN-veld |

Vastleggen gaat zoals de VIES-vastlegging (§5.2): elke wijziging van de status geeft een onveranderlijke regel met
datum en gebruiker. Een automatische registercontrole zoals *Controleren bij VIES* komt er pas als de NAU een
publieke koppeling biedt (W-B3); tot dan legt de gebruiker het resultaat van de handmatige controle vast.

### F3 — Signaal bij een inkoopfactuur

Bij het opslaan of boeken van een inkoopfactuur van een relatie met *Uitlener van arbeidskrachten = ja*, of met een
regel op een rekening met RGS `WBedOvpUik`, toont de rekenkern een signaal als de Wtta-status niet *toegelaten*,
*ontheffing* of *overgangsregeling* is, of als de laatste controle ouder is dan de instelbare termijn (voorstel 12
maanden, W-B2):

- vóór 1-7-2027: "Controleer vanaf 1 juli 2027 in het register van de NAU of deze uitlener is toegelaten";
- vanaf 1-7-2027: "Deze uitlener is niet als toegelaten vastgelegd. Controleer het register van de NAU";
- vanaf 1-1-2028: dezelfde tekst met "Inlenen bij een niet-toegelaten uitlener kan een boete opleveren".

Het signaal **blokkeert het boeken niet**: de factuur bestaat en moet in de administratie (de overtreding is het
inlenen, niet het boeken). De datums komen als data met bron uit een CSV in `data/belasting/` (I3), niet uit de code.

### F4 — Inlenersaansprakelijkheid: indicatie per uitlener

**Gebouwd** in `crates/boekhoud-core/src/wtta_inlener.rs` (`inlener_indicatie`),
`crates/boekhoud-app/src/wtta_inlener.rs`, Tauri `salaris_k5.rs` en de webkaart
`SalarisK5Paginas.tsx` (`UitlenerPagina`), met tests in `tests_wtta.rs`. Per uitlener en per jaar:
gefactureerd bedrag, gestort op de G-rekening, en het **vermoedelijke risico** volgens het
35%-vermoeden min de stortingen. De rekenkern rekent (I5), HALF_UP per regel (I2). Het wettelijke
percentage is 35%, maar de app vult het niet automatisch in: de gebruiker kiest het percentage en de
**grondslag** (inclusief of exclusief btw), omdat de wet de grondslag niet expliciet vastlegt. Zonder
percentage of grondslag toont het scherm alleen het gefactureerde en gestorte bedrag. Het product
noemt het een *indicatie*, nooit "u bent gevrijwaard".

### F5 — Betaling naar de G-rekening

**Gebouwd als voorstel, niet als betaalopdracht.** `wtta_betaalvoorstel` splitst een inkoopfactuur
van een uitlener met een G-rekening in twee delen (G-rekening en gewone rekening) met het percentage
dat de gebruiker zelf invoert; het G-deel is HALF_UP op centen en de som blijft exact gelijk. De
functie boekt en betaalt niets (I6, I7). De koppeling met de bestaande betaalrun (`betaalrun.rs`,
pain.001) en het boeken van een bankmutatie naar een G-rekening zijn **nog niet** gebouwd; dat is de
resterende F5-stap. De app heeft daarvoor twee betaalregels met dezelfde factuurreferentie nodig en
een bevestiging van de gebruiker vóór er iets wordt geboekt.

### F6 — Uitlener: taken en signalen

Alleen als F1 *uitlenen* aan staat: taken in het meldingscentrum met de datums uit §1.1 (aanmelden voor de
overgangsregeling **uiterlijk 31-12-2026**; toelating of ontheffing aanvragen 1-5 t/m 30-6-2027; handhaving vanaf
1-1-2028), elk met de bron en een link naar de NAU. Het product vraagt zelf niets aan en verstuurt niets (I7). De
toelatingsstatus van de eigen onderneming wordt op dezelfde manier vastgelegd als bij F2.

### F7 — Administratieplicht inlener

**Gebouwd (18-11-2026, migratie 400).** De minimale registratie uit Waadi art. 12d lid 2-4: per
arbeidskracht de uitlener (met een bewaarde momentopname van naam en KvK), de begindatum en eventueel
de einddatum en doorlening. De wet noemt geen
BSN; de app vraagt een naam of een eigen identificatie, heeft geen BSN-veld en blokkeert een ingevuld
BSN niet. De bewaartermijn is **ten minste** zeven jaar na het einde van het kalenderjaar van beëindiging; er is geen automatische
verwijdering. De lijst staat op *Instellingen → Wtta* en vraagt lees- of schrijfrecht op *Wtta —
toelating vastleggen*; de pagina zelf vereist daarnaast *Instellingen — Bedrijf* lezen. Zonder de privacyafweging (doelbinding, gegevensminimalisatie, bewaartermijn,
geen BSN-veld) wordt de lijst niet gebruikt.

**Privacyafweging (18-11-2026).** Doel: kunnen aantonen welke arbeidskracht via welke uitlener ter
beschikking is gesteld (Waadi art. 12d). Grondslag: wettelijke verplichting. Gegevens: naam of eigen
identificatie, uitlener (naam en KvK als momentopname), begin/eind en doorlening; geen BSN-veld,
geboortedatum, adres of loon. Toegang:
alleen gebruikers met *Wtta — toelating vastleggen*; elke wijziging staat in het auditlog. Bewaren:
ten minste zeven jaar na het kalenderjaar van beëindiging, zonder automatische verwijdering; het
programma heeft geen verwijderknop en verwijdert ook na zeven jaar niets automatisch. Een
verwijderverzoek wordt buiten het programma om naast de wettelijke bewaarplicht gelegd en pas daarna
beoordeeld. Verwerking
door de leverancier valt onder de bestaande verwerkersafspraak; er is geen nieuwe subverwerker.

---

## 5. Wat het product níét doet

- Het product beslist niet of iets terbeschikkingstelling is; geen juridisch advies.
- Geen automatische vraag aan een register zolang er geen gedocumenteerde publieke koppeling is.
- Geen standaardberekening van het 35%-vermoeden zonder de keuze van de **grondslag** (inclusief of
  exclusief btw); het percentage zelf is wettelijk 35%.
- Geen aanvraag, melding of verzending naar de NAU, KVK of de Belastingdienst (I7).
- Geen blokkade van boekingen op grond van de Wtta-status.

## 6. Invarianten en eisen

- **I3:** de Wtta-datums en het percentage staan als data met `geldig_van` en bron; het percentage
  heeft een eigen tabel/parser nodig (de bestaande parser kent alleen datums).
- **I5, I2:** elk bedrag in F4 en F5 komt uit de rekenkern, HALF_UP per regel.
- **I6, I7:** de app stelt voor en waarschuwt; de gebruiker legt vast, betaalt en vraagt aan.
- **I10:** alle teksten Nederlands; de teksten van F3 en F6 gaan langs de bestaande i18n.
- **Ontwerp:** F4 heeft het ontwerp `wtta-inlener` gekregen en de webkaart volgt dat. Voor F7 is op 19-11-2026
  een eigen Stitch-scherm gemaakt (`design/prompts/wtta-03-f7-inleningen.txt`, project
  `926663120515203171`, scherm `d8533d4274f54487bfbb126557974c58`); het verdict staat in
  `design/REVIEW.md`, sectie *Wtta F7*.
- **Rechten:** het profiel en de inleningsregistratie vallen onder *Wtta — toelating vastleggen*;
  de uitlener en G-rekening onder het schrijfrecht op relaties (`docs/RECHTEN-MATRIX.md`).

## 7. Besluiten voor de operator

| # | Vraag | Voorstel |
|---|---|---|
| W-B1 | Wat zit in de eerste levering? | F1, F2, F3 en F6; F4 als indicatie (zonder automatische grondslag); F5 als voorstel, betaalrunkoppeling open; F7 als minimale lijst |
| W-B2 | Blokkeert het signaal van F3, en na hoeveel maanden is een controle verouderd? | Niet blokkerend; 12 maanden, instelbaar per administratie |
| W-B3 | Automatische registercontrole? | Nee; handmatig vastleggen tot de NAU een publieke koppeling publiceert, dan een nieuw onderzoek |
| W-B4 | 35 %-vermoeden berekenen? | Het percentage staat sinds Stb. 2025, 431 in art. 34a IW 1990 (`HOOG`); de **grondslag** (inclusief of exclusief btw) is niet wettelijk vastgelegd. De app rekent daarom alleen met een door de gebruiker gekozen grondslag en toont anders een indicatie zonder risicobedrag. |
| W-B5 | Administratieplicht (F7) in het product? | Ja, als minimale lijst met arbeidskracht, uitlener, begin/eind en doorlening; geen BSN, geen automatische verwijdering, ten minste zeven jaar bewaren. Migratie 400 |
| W-B6 | Uitlenertaken (F6) met voorrang, gezien de deadline van 31-12-2026? | Ja, als eerste bouwstap na F1 |

## 8. Bronnen (geraadpleegd 28-10-2026 en 18-11-2026)

| Code | Bron |
|---|---|
| W-OP | Ondernemersplein, *Nieuwe regels voor bedrijven die personeel in- of uitlenen (Wtta)*: https://ondernemersplein.overheid.nl/wetswijzigingen/uitzendbureaus-moeten-gecertificeerd-zijn/ |
| W-NAU-OVER | Nederlandse Autoriteit Uitleenmarkt, *Over de Wtta*: https://www.toelatinguitleenmarkt.nl/over-de-wtta |
| W-NAU-HOME | Nederlandse Autoriteit Uitleenmarkt, startpagina: https://www.toelatinguitleenmarkt.nl/ (alleen als zoekresultaat gezien) |
| W-BD-INL | Belastingdienst, *Inlenersaansprakelijkheid*: https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/aangifte_betalen_en_toezicht/aansprakelijkheid/inlenersaansprakelijkheid/ |
| W-STB | Staatsblad 2026, 159 (inwerkingtreding; art. 12d lid 1 per 1-1-2028): https://zoek.officielebekendmakingen.nl/stb-2026-159.html |
| W-IW34A | Invorderingswet 1990, art. 34a (toekomstige tekst 1-1-2027): https://wetten.overheid.nl/BWBR0004770/2027-01-01/0 — 35%-vermoeden |
| W-WAADI12D | Waadi, art. 12d lid 2-4 (toekomstige tekst 1-1-2027): https://wetten.overheid.nl/BWBR0009616/2027-01-01/0 — administratieplicht en bewaartermijn |
| W-STB431 | Staatsblad 2025, 431 (Fiscale verzamelwet 2026, art. XI D): https://zoek.officielebekendmakingen.nl/stb-2025-431.pdf |
| W-LL | Loyens & Loeff, *De Waadi verandert: wat betekent de Wtta voor uitleners en inleners*: https://www.loyensloeff.com/nl/insights/news--events/news/de-waadi-verandert-wat-betekent-de-wtta-voor-uitleners-en-inleners/ |
| W-RS | Randstad, *Wtta en Waadi*: https://www.randstad.nl/werkgevers/hr-wet-en-regelgeving/aannemen-en-contracten/personeel-aannemen/wtta-waadi (alleen als zoekresultaat gezien) |
| W-MOORE | Moore DRV, *Wat de Wtta vanaf 2027 betekent voor uw inlenersaansprakelijkheid*: https://www.moore-drv.nl/wtta-inlenersaansprakelijkheid/ |
| W-TAXNAV | Taxnavigator, redactiebericht 21-05-2026, kenmerk 2026.60636: https://www.taxnavigator.nl/belastingnieuws/2026/lb-btw-inlenersaansprakelijkheid-wet-toelating-terbeschikkingstelling-van-arbeidskrachten-wtta |
| W-NB | Nieuwsbrief loonadministratie "Belangrijk nieuws m.b.t. WTTA" van het accountantskantoor van de operator (Aabee, oktober 2026), met de checklist *Dienstverlening of terbeschikkingstelling?*; door de operator aangeleverd op 28-10-2026, niet openbaar |
| W-KST9 | Kamerstukken 36446 nr. 9 (nota van wijziging): https://zoek.officielebekendmakingen.nl/kst-36446-9.html (alleen als zoekresultaat gezien) |
| W-BLG | Ontwerpbesluit blg-1167278: https://zoek.officielebekendmakingen.nl/blg-1167278.pdf (alleen als zoekresultaat gezien) |
| W-JONG | Jonglaan, *Inlenersaansprakelijkheid & Wtta*: https://www.jonglaan.nl/nieuws/vanaf-2027-wijzigt-de-inlenersaansprakelijkheid (alleen als zoekresultaat gezien) |

## 9. Bevindingen bij dit onderzoek (format §8.4)

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| WTTA-1 | Het product heeft geen enkele ondersteuning voor de Wtta, terwijl de wet op 1-1-2027 ingaat en uitleners zich al vóór 31-12-2026 moeten aanmelden | §2 | Gebruikers die inlenen of uitlenen krijgen geen hulp of signaal | MEDIUM | REPORTED | Besluiten W-B1 t/m W-B6, daarna bouwen |
| WTTA-2 | Het factuursjabloon `nl-bouw-g-rekening-geavanceerd-101` heeft als standaard voor het G-rekeningpercentage `35` zonder bron | `data/sjablonen/catalogus.json` | Een percentage zonder bron kan als advies worden gelezen (G4) | LOW | **RESOLVED (18-11-2026)** | Het percentage is met art. 34a IW 1990 onderbouwd; de grondslag blijft een keuze |
| WTTA-3 | De wetstekst zelf (Waadi en Invorderingswet 1990 na de Wtta) is niet gelezen | §1, W-STB | Details (administratieplicht, 35 %, overgangsregeling) stonden op `MIDDEL` of `ONBEKEND` | MEDIUM | **RESOLVED (18-11-2026)** | Art. 34a IW 1990 en Waadi art. 12d lid 2-4 zijn per 1-1-2027 gelezen; Stb. 2026, 159 bevestigt de inwerkingtreding en zet art. 12d lid 1 op 1-1-2028 |

## 10. Wat is gebouwd (28-10-2026, besluit WTTA-1)

| Laag | Wat | Waar |
|---|---|---|
| Data | De datums van de wet en het aansprakelijkheidspercentage met bron, citaat en zekerheid (6 `geverifieerd`, 3 `te-valideren`) | `data/belasting/wtta-parameters.csv` |
| Rekenkern | Profiel, status, controle (invoercontrole, laatste beslist), verouderd na de termijn, signaal bij inkoop met tekst per fase, taken voor uitleners; RGS `WBedOvpUik` telt als inleenrekening | `crates/boekhoud-core/src/wtta.rs` |
| Opslag | Migratie 183 (SQLite en MySQL): `wtta_profiel`, `wtta_uitlener` (verdwijnt met de relatie), `wtta_controle` (append-only, aaneengesloten nummers, houdt de relatie vast; `relatie_id` leeg = eigen onderneming); archieftriggers; auditregels met de gewijzigde velden | `migrations/*/183_wtta.sql`, `crates/boekhoud-infra/src/wtta.rs` |
| Opslag F7 | Migratie 400 (SQLite en MySQL): `wtta_inlening` met arbeidskracht, uitlener, begin/eind, doorlening, gebruiker en tijdstip; volgnummer, datumvolgorde, archivering, verbod op verwijderen en relatierem; auditregels | `migrations/*/400_wtta_inlening.sql`, `crates/boekhoud-infra/src/wtta.rs` |
| App | Lezen en schrijven met rechten (*Instellingen — Bedrijf* voor profiel en eigen toelating, *Wtta — toelating vastleggen* voor de relatie, sinds ROL-1d; eerst *Relatiebeheer*); G-rekening als IBAN met controlecijfers; de waarschuwing bij het beoordelen en boeken van een inkoopfactuur (nooit een blokkade); meldingssoort `boekhouding.wtta_taak` in de planner; F4-indicatie en F5-voorstel (`crates/boekhoud-app/src/wtta_inlener.rs`) | `crates/boekhoud-app/src/wtta.rs`, `inkoop.rs`, `meldingen/`, `wtta_inlener.rs` |
| Desktop | Acht Tauri-commando's voor F1-F3/F6 en F7 en de K5-commando's `wtta_betaalvoorstel` en `wtta_inlener_indicatie`; de knop *Register openen* (`ExternePagina::Nau`) | `apps/desktop/src-tauri/src/wtta.rs`, `salaris_k5.rs`, `over.rs` |
| Web | *Instellingen → Wtta* (vraag, taken, tijdlijn, eigen toelating, F7-lijst), de kaart *Wtta: uitlener van arbeidskrachten* op de relatiekaart van een leverancier en de kaart *Uitlener* met F4/F5 (alleen desktop; niet in cloudmodus) | `apps/web/src/paginas/WttaPagina.tsx`, `WttaRelatieKaart.tsx`, `WttaControle.tsx`, `SalarisK5Paginas.tsx` |

**Niet gebouwd:** een toets "dienstverlening of terbeschikkingstelling" per opdracht (de checklist
van [W-NB]); een indicatie of de eigen onderneming in aanmerking komt voor een ontheffing (10 %, € 5 miljoen): daarvoor
moet de gebruiker per verkoop aangeven welke omzet vergoeding voor terbeschikkingstelling is, en de criteria staan op
`MIDDEL`. Stitch-ontwerp: na een time-out in een bestaand project zijn beide schermen in een nieuw project gegenereerd en met
opmerkingen geaccepteerd (`design/REVIEW.md` §WTTA-1 vervolg, `design/stitch/wtta-0*.png`); de implementatie volgt ze, zonder
de inhoud die Stitch verzon.

**Aanvulling 18-11-2026.** F4 en F5 zijn inmiddels **in de code gebouwd**: de rekenkern
(`crates/boekhoud-core/src/wtta_inlener.rs`), de use-case (`crates/boekhoud-app/src/wtta_inlener.rs`), de
Tauri-commando's (`apps/desktop/src-tauri/src/salaris_k5.rs`), de webkaart
(`apps/web/src/paginas/SalarisK5Paginas.tsx`, `UitlenerPagina`) en de tests (`tests_wtta.rs`). F5 is een
**voorstel** in twee delen en maakt geen betaalbestand en boekt geen betaling; de koppeling met
`betaalrun.rs` (pain.001) en een G-rekening-bankmutatie is nog niet gebouwd. F7 is als minimale
lijst gebouwd (migratie 400); de
registratiegegevens, het dagtijdstip en de bewaartermijn van **ten minste** zeven jaar staan in Waadi
art. 12d lid 2-4, zonder automatische verwijdering. Het 35%-percentage staat in
art. 34a IW 1990; de grondslag (inclusief of exclusief btw) blijft `ONBEKEND` en is een keuze van de
gebruiker. De 35%-data en de gebruikers teksten zijn op 18-11-2026 bijgewerkt. Zie
[`docs/onderzoek/OPEN-PUNTEN-2026-11-18.md`](onderzoek/OPEN-PUNTEN-2026-11-18.md) §5.

**Sceptische review (28-10-2026, aparte agent, alleen lezen).** Twaalf bevindingen, geen CRITICAL of HIGH. Opgelost vóór
de push: een rekening op RGS-niveau 5 (`WBedOvpUikUik`) telt nu ook als inleenrekening; de taak "ontheffing opnieuw
onderbouwen" verschijnt pas vanaf de aanvraagperiode (wanneer de eerste onderbouwing na een verleende ontheffing valt, is
`ONBEKEND`); de jaartallen in titels en schermteksten komen uit de data; de instellingenpagina en het meldingscentrum
gebruiken dezelfde taken (geen taken voor een particulier); de aanvraagperiode staat op `MIDDEL`; de oude waarden voor de
auditregel van het profiel worden in de schrijftransactie gelezen; geen `DELETE`-recht op `wtta_uitlener` in MySQL; de
foutmeldingen van de keuzes zijn met `aria-describedby` aan de velden gekoppeld. Open (INFORMATIONAL): de opslaglaag gebruikt
`relatie_id IS ?` (SQLite; bij de overstap naar MySQL `<=>`), en het boeken ondanks een Wtta-waarschuwing komt niet apart in
het auditlog (het ontwerp vraagt dat niet).

**Drie gespecialiseerde reviews (28-10-2026, aparte agents, alleen lezen; `VOORTGANG.md` §4.101).**
- *Beveiliging:* de sleutels van `wtta_profiel` en `wtta_uitlener` zijn nu met triggers vastgezet (`*_sleutel_vast`, beide
  dialecten), zodat een `UPDATE` een rij niet naar een andere administratie of relatie kan verplaatsen; de rechten worden
  vóór de invoercontrole gecontroleerd, zodat een gebruiker zonder recht geen informatie uit de foutmelding haalt. De
  `href` naar het register blijft een vaste waarde uit de rekenkern, net als bij VIES. **Productvraag (beantwoord, 29-10-2026):** de rol *Verkoop* kon met *Relatiebeheer* een status "toegelaten" vastleggen die de waarschuwing bij inkoop stil maakt. De operator vroeg om eigen rollen (ROL-1); sindsdien vraagt elke Wtta-wijziging op een relatie het nieuwe recht *Wtta — toelating vastleggen* (Verkoop: alleen lezen), en kan de eigenaar het met een eigen rol geven (`docs/EIGEN-ROLLEN-FO.md` §6).
- *Prestaties:* de waarschuwing bij een inkoopfactuur stopt meteen als de administratie niet inleent, als de factuur vóór
  de inwerkingtreding ligt, of als de leverancier geen uitlener is en geen regel op een inleenrekening staat; geen extra
  query in die gevallen.
- *Codekwaliteit:* de aanmeldtaak verdwijnt ook bij een vastgelegde toelating of ontheffing (niet alleen bij de
  overgangsregeling); de jaarlijkse onderbouwing krijgt per jaar een eigen oorzaak in het meldingscentrum; een fout bij het
  bepalen van de waarschuwing wordt gelogd en blokkeert nooit; een nieuwe uitlener heet in het auditlog `aangemaakt`; de
  taakcode is een serde-enum (`WttaTaakCodeWeergave`) met een letterlijke unie in TypeScript, door de contracttest
  bewaakt; twee opslagfuncties die alleen tests gebruikten, zijn verwijderd. *Niet overgenomen, met reden:* een eigen
  foutcode voor onleesbare Wtta-data (vraagt een wijziging van de foutcatalogus; nu `ongeldige_invoer`); de kaart op de
  relatiekaart en het menu-item staan er ook als de administratie niet inleent (de kaart zegt dat dan), omdat de gebruiker
  de relatie al kan vastleggen voordat het profiel is ingevuld.
