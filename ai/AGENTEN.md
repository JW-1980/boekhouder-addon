# AI-agents — functionele uitwerking

Onderdeel van het functioneel ontwerp (Hoofdstuk 15.3). Dit document werkt de agents uit naar
**triggers, grenzen, escalatie, bevoegdheden en de regels waaraan ze gebonden zijn**.

---

## 1. Kernregels voor alle agents

| # | Regel |
|---|---|
| A1 | Een agent **stelt voor** en **boekt niet zonder akkoord**; ook de Autopilot maakt alleen een concept dat een mens definitief boekt (AI-UITVOER-12). Een akkoord laat de app de actie uitvoeren via de gewone use-case: de AI vult in, de app boekt (AI-UITVOER-1, `docs/AI-UITVOERING-FO.md`). |
| A2 | Een agent **verzendt** nooit: geen aangifte, geen factuur, geen deponering. Daarvoor is altijd een mens nodig. |
| A3 | Elk voorstel is **herleidbaar**: model, prompt-versie, datum, invoergegevens. |
| A4 | Bij twijfel (confidence onder drempel) gaat een agent naar **Hulp nodig**, niet naar gokken. |
| A5 | Een agent werkt **offline** als er lokaal een model is. Zonder model: alleen deterministische taken. |
| A6 | Alle acties staan in het **auditlog**, inclusief afgewezen voorstellen. |
| A7 | De gebruiker kan elke agent **per administratie uitzetten** of op een whitelist zetten. |

---

## 2. Agent-overzicht

| Agent | Frequentie | Bevoegdheid | Escalatie |
|---|---|---|---|
| Scan & Herken | Continu | Voorstellen voor inkoopfacturen | Na 30 minuten inactief: melding |
| Boekhoudbot | Dagelijks | Boeken binnen ingestelde grenzen | Bij twijfel: meldingscentrum |
| BTW-agent | Per tijdvak | Aangifte klaarzetten en controleren | Verzending: altijd mens |
| Jaarrekening-agent | Per boekjaar | Jaarrekening opstellen en valideren | Deponering: altijd mens + RA |
| Debiteuren-agent | Dagelijks | Herinneringen opstellen en versturen | Na 3 reminders: naar gebruiker |
| Relatie-agent | Bij aanleg | Relaties aanvullen, VIES, duplicaten | Samenvoegen: altijd bevestigen |
| Migratie-agent | Eenmalig | Importmapping voorstellen | Review per mapping |
| Assistent | Op verzoek | Lezen en acties voorstellen (AI-UITVOER-5) | Uitvoeren: alleen na akkoord |

---

## 3. Scan & Herken-agent

**Trigger:** een document arriveert (scan, foto, PDF-drag-and-drop, e-mail naar het scanadres,
afdruk vanuit een kassasysteem).

| Stap | Wat de agent doet | Wat de gebruiker ziet |
|---|---|---|
| 1 | Bestand inlezen; type herkennen (factuur, bon, kwitantie, creditnota, bankafschrift) | Scanstatus *Onverwerkt → Herkend* |
| 2 | Extractie: leverancier, adres, BTW-nr, factuurnr, datum, netto, btw, totaal, IBAN, betaaltermijn | De gegevens naast het document |
| 3 | Leverancier zoeken; bij onbekend: crediteur voorstellen met VIES-controle | Groen vinkje of "nieuw" |
| 4 | Grootboekvoorstellen per regel, met zekerheidsscore | Rechts: voorstellen |
| 5 | BTW-beoordeling (tarief, aftrekbaarheid, verlegging, KOR) | Label naast het tarief |
| 6 | **Bepalen of het document klaar is** voor boeking | Status *Nagekeken* of *Hulp nodig* |

**Grenzen:**
- Ligt de **zekerheid** van een kernveld (leverancier, totaalbedrag, BTW-bedrag) onder de drempel,
  dan gaat het document naar **Hulp nodig** met alleen de twijfelige velden uitgelicht.
- Bij een **ontbrekend of ongeldig BTW-nummer** bij een intracommunautaire factuur: blokkade, niet
  "waarschijnlijk goed".
- **Duplicaat** (zelfde leverancier + nummer + bedrag): waarschuwing met link naar het origineel.

**Leren van correcties:** elke correctie wordt een in-context voorbeeld. De agent toont in Instellingen
hoeveel voorbeelden actief zijn en laat ze wissen.

---

## 4. Boekhoudbot

**Trigger:** dagelijks op een vast tijdstip, of wanneer de gebruiker opent.

| Stap | Wat |
|---|---|
| 1 | Haalt bankmutaties op (Open Banking) |
| 2 | Matcht inkomende betalingen aan openstaande facturen; maakt voor te late facturen een **concept** van de betaalherinnering; verzenden gebeurt alleen na bevestiging door een mens (I7; besluit EK-B9) |
| 3 | Zet de mutaties klaar in de AI-werkvoorraad; staat de autopilot voor die handeling en dat model aan, dan wordt een klare actie met zekerheid hoog een **concept** dat een mens definitief boekt (AI-UITVOER-12 t/m 15) |
| 4 | Legt de rest in het meldingscentrum met een voorstel |
| 5 | Werkt de Scan & Herken-queue af |
| 6 | Werkt herinneringen na bij te late facturen |

**Autopilot (AI-UITVOER-12, 13 en 15, AUTO-PROEF-1, AUTO-PER-FUNCTIE-1, AI-RONDE4-V2 t/m V7; vervangt de instelbare grenzen van 15-10-2026 en de drempel van AI-UITVOER-14):**

| Regel | Inhoud |
|---|---|
| Wat hij doet | Maakt een **concept**, nooit een boeking; een mens boekt definitief of wijst af (I6) |
| Per wat | Per administratie, handeling (`bankboeking`, `inkoopfactuur`), aanbieder en model; standaard uit |
| Verdienen | Met **proefdraaiingen** (AUTO-PROEF-1): de AI krijgt de echte vraag, de app beoordeelt het antwoord met dezelfde code als de autopilot en zet niets in de boekhouding; de gebruiker zegt per proef *klopt* of *klopt niet*. Aan kan pas na minstens **10 geslaagde** proeven **én** minstens **90 %** geslaagd van de laatste 10, per functie, aanbieder en model (V2, V7); een nieuwe promptversie zet de telling niet op nul (V3). Een **modelwissel** zet de autopilot uit; **3 afgewezen** concepten van de laatste 10 geven een melding, geen uitzetting (V5). De regel "24 van de laatste 25" is vervallen. Proefdraaien bestaat nu alleen voor bankmutaties (A03); voor A130 kan de autopilot daardoor niet aan |
| Nooit | **Betalingen versturen**, aangifte indienen, factuur verzenden en deponeren kunnen niet met de autopilot (AUTO-PER-FUNCTIE-1, I7); de opslag kent daarvoor geen autopilotrij |
| Voorwaarden per actie | Status *klaar* en zekerheid *hoog*; de oude grenzen (maximumbedrag, bekende tegenpartij, rekeningenlijst) zijn vervallen (AI-UITVOER-15) |
| Altijd | Geen boeking in een gesloten periode (de boekroute weigert); verzenden van e-mail of een herinnering **nooit automatisch** (I7; EK-B9, `docs/EMAIL-KANAAL-FUNCTIONEEL-ONTWERP.md` §12) |

Wat niet klaar is of geen hoge zekerheid heeft, blijft *klaar* of *hulp nodig* in de werkvoorraad.

---

## 5. BTW-agent

**Trigger:** op het moment dat het BTW-tijdvak sluit, of op verzoek.

| Stap | Wat |
|---|---|
| 1 | Bouwt de aangifte op uit de geboekte BTW-regels (kolom 1 of 2) |
| 2 | Bouwt de ICP-opgave; controleert gelijkheid met rubriek 3b |
| 3 | Voert de **21 controlepunten** uit (`data/belasting/btw-controlepunten.csv`) |
| 4 | Bij afwijkingen: per punt een Nederlandse toelichting met link naar de betrokken boekingen |
| 5 | Stelt een fiscale memo op met de afwijkende posten (AI) |
| 6 | Toont uiterste aangifte- en betaaldatum en de te verwachten bedragen |
| 7 | **Wacht op akkoord**; verzendt en betaalt pas na bevestiging |

**Grenzen:** de agent rekent nooit zelf. Hij gebruikt uitsluitend de deterministische rubricering.
De memo is een *concept*; de aangifte zelf is feitelijk.

---

## 6. Jaarrekening-agent

**Trigger:** op verzoek, of na afsluiting van het laatste tijdvak van het boekjaar.

| Stap | Wat |
|---|---|
| 1 | Bepaalt het regime (micro/klein/middelgroot/groot) op basis van twee opeenvolgende balansdata |
| 2 | Bouwt balans, V&W en (indien verplicht) kasstroom uit de proefbalans |
| 3 | Zet de verplichte toelichtingen eronder, met AI-teksten waar mogelijk |
| 4 | Stelt het bestuursverslag op; markeert de punten die de gebruiker moet invullen |
| 5 | Bouwt de iXBRL op en valideert tegen de SBR-taxonomie |
| 6 | Toont de waarschuwingen: ontbrekende toelichtingen, openstaande dossiers, niet-afgeronde zaken |
| 7 | **Deponeren** bij KvK: alleen na accountant-review en expliciete bevestiging |

**Bijzonderheden per regime:** micro → verkorte balans, geen kasstroom; middelgroot/groot →
bestuursverslag en onafhankelijkheidsverklaring zijn verplicht en komen als *openstaand punt*.

---

## 7. Debiteuren-agent

**Trigger:** dagelijks.

| Stap | Wat |
|---|---|
| 1 | Selecteert openstaande facturen die de herinneringsdatum hebben bereikt |
| 2 | Bepaalt de stage (1: na vervaldatum, 2: +14 dagen, 3: +28 dagen, 4: +42 dagen) |
| 3 | Controleert de **30-dagenregel**: een herinnering mag niet te laat verstuurd worden |
| 4 | Stelt de brief op (sjabloon + AI in eigen toon) |
| 5 | Legt de herinnering klaar ter goedkeuring; **verstuurt nooit zelf**. Verzenden gebeurt alleen na bevestiging door een mens in het bevestigingsoverzicht (I7; besluit EK-B9; `docs/EMAIL-KANAAL-FUNCTIONEEL-ONTWERP.md` §12) |
| 6 | Escaleert na drie reminders: contactgegevens controleren, of belafspraak voorstellen |

**Personalisatie:** het model gebruikt het overzicht van eerdere betalingen om te differentiëren — een
klant die altijd op tijd betaalt krijgt een vriendelijker en korter bericht dan een die structureel te
laat betaalt. Dit is een **voorstel**, geen aanname over de klant.

---

## 8. Relatie-agent

| Stap | Wat |
|---|---|
| 1 | Aanvullen van gegevens via KvK (naam, adres, RSIN) |
| 2 | Btw-nummer verifiëren via VIES; status zichtbaar |
| 3 | Duplicaten detecteren (zelfde RSIN, IBAN of adres) |
| 4 | Voorstellen tot samenvoegen — **altijd bevestigen**, nooit zelf samenvoegen |
| 5 | Inactieve relaties markeren |

---

## 9. Migratie-agent

| Stap | Wat |
|---|---|
| 1 | Bronbestand lezen; formaat en pakket herkennen |
| 2 | Kolommen mappen op doelvelden (zie `ai/prompts/90-migratiemapping.md` en `data/koppelingen/`) |
| 3 | Grootboeknummers naar het eigen schema vertalen |
| 4 | BTW-codes naar de eigen tabel vertalen, inclusief geldigheidsdata |
| 5 | **Preview van 20 regels** ter goedkeuring — nooit stilzwijgend importeren |
| 6 | Totalencontrole: boekingssom, debiteuren, crediteuren, BTW vergelijken met de bron |
| 7 | Openingsbalans importeren bij een administratie zonder boekingen |

---

## 10. Assistent

**Bevoegdheid: lezen en acties voorstellen** (besluit AI-UITVOER-5, 07-11-2026; vervangt "alleen lezen"). Zie
`ai/prompts/80-assistent.md` voor het standaardprotocol (besluit AI-PROTOCOL-1) en `docs/AI-ASSISTENT-ACTIES-FO.md`
voor de actielijst en de stroom. De assistent voert zelf niets uit: een voorstel verschijnt als kaart met de stappen in
gewone taal en wordt pas na **Uitvoeren** door de gewone use-case uitgevoerd, met de rechten van de gebruiker. Stand
(25-11-2026, besluiten ASSIST-4 en ASSIST-5): de assistent in de app is gebouwd voor de vijf acties van de vaste lijst
(scherm openen, relatie aanmaken, grafiek klaarzetten, AI-werkvoorraad openen, btw-voorbereiding starten); **lezen in
de administratie is niet gebouwd** (vraag Q-A3 in dat ontwerp) en de tabel hieronder blijft voor dat deel `ONTWERP`.

| Gebruiker vraagt | Assistent doet | Weigert als |
|---|---|---|
| "toon debiteuren ouder dan 60 dagen" | Opent de lijst met filter | — |
| "hoeveel BTW over Q2?" | Opent het btw-overzicht | — |
| "boek deze bankmutatie" | Stelt een bankboeking voor (AI-actie) die de gebruiker uitvoert | De gebruiker mag niet bankboeken |
| "verwijder boeking 1234" | **Weigert** en opent de boeking; een correctie is een tegenboeking | Altijd: verwijderen bestaat niet (I4) |
| "dien de aangifte in" | **Weigert**: indienen is menselijk (I7) | Altijd |

---

## 10a. Fiscale kennisbank als hulpmiddel (KENNIS-17 en KENNIS-18, 20-11-2026; `ONTWERP`)

Alle agents en de assistent mogen passages opvragen uit de kennisbank op de server
(`docs/KENNISBANK-FISCAAL-ONTWERP.md`), zonder login (KENNIS-22). Zij leggen de regel in gewone taal
uit, met een citaat en een bron per bewering en de vaste regel "Samenvatting door AI. Niet gecontroleerd of
goedgekeurd door de Belastingdienst. Geen fiscaal advies." De kennisbank geeft geen nieuwe bevoegdheid: een agent
boekt, verstuurt en rekent daarmee niets (I5, I6, I7). Een bedrag in een uitleg staat letterlijk in een passage of komt
uit `data/` via de rekenkern. Zonder passage zegt de agent dat er geen bron is.

---

## 11. Rapportage aan de gebruiker

Elke agent rapporteert in het meldingscentrum:

| Veld | Inhoud |
|---|---|
| Wat | Bijvoorbeeld "4 facturen herinnerd" |
| Hoeveel | Aantal en, waar relevant, bedrag |
| Voorstellingen | Openstaande voorstellen |
| Actie | Knop om naar de context te gaan |

De gebruiker kan per agent een **samenvatting per week** ontvangen — zo weet hij wat de automatisering
heeft gedaan zonder er een dag voor vrij te maken.

---

*Zie ook: `FUNCTIONEEL-DESIGN.md` §5.13 en §15.3, `GENERATIE-CATALOGUS.md` §11, `ai/prompts/`*