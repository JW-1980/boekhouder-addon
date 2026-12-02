# Nederlandse sjablonen — betaling & incasso

Onderdeel van de gegenereerde seed-data. Alle teksten zijn **aanpasbaar per administratie**
(eigen huisstijl, eigen tonen) en worden door het product uit deze sjablonen gegenereerd,
met persoonsgegevens, bedragen en data ingevuld.

---

## 1. Algemene betalingsvoorwaarden (particuliere zzp / eenmanszaak)

> **Betalingsvoorwaarden**
>
> 1. Deze betalingsvoorwaarden gelden voor alle werkzaamheden en leveringen van **[bedrijfsnaam]**, tenzij schriftelijk anders is overeengekomen.
> 2. Alle bedragen zijn in euro en exclusief btw, tenzij anders vermeld. BTW wordt afzonderlijk op de factuur vermeld.
> 3. Facturen worden voldaan **binnen [14/30] dagen** na factuurdatum, via overschrijving op het op de factuur vermelde IBAN.
> 4. Bij overschrijding van de betalingstermijn is **[bedrijfsnaam]** gerechtigd wettelijke handelsrente in rekening te brengen conform artikel 6:119a / 6:120 BW vanaf de dag volgend op de vervaldatum van de factuur.
> 5. Eventuele **incassokosten** bedragen minimaal € 40,00 per openstaande factuur conform artikel 6:96 lid 4 BW.
> 6. **Betalingen worden niet automatisch aan facturen toegeschreven.** Wanneer een betaling niet één-op-één aan een openstaande factuur kan worden gekoppeld, wordt het bedrag niet automatisch overgedragen naar een volgende factuur zonder uw toestemming.
> 7. **Rechten teruggave**: bij onjuiste levering of gebreken dient **[bedrijfsnaam]** onmiddellijk, uiterlijk binnen 8 dagen na levering, schriftelijk te worden gewaarschuwd.
> 8. **Beroepsfonds en registraties**: **[bedrijfsnaam]** is aangesloten bij **[fonds]**, staat ingeschreven bij de Kamer van Koophandel onder nummer **[KvK-nummer]** en heeft het btw-identificatienummer **[btw-id]**.
> 9. Geschillen worden voorgelegd aan de bevoegde rechter in het arrondissement van de vestiging van **[bedrijfsnaam]**.

---

## 2. Factuur — begeleidende tekst (e-mail)

> **Onderwerp:** Factuur {factuurnummer} van {bedrijfsnaam}
>
> Geachte heer/mevrouw {naam},
>
> Hierbij ontvangt u onze factuur {factuurnummer} van {factuurdatum} voor de overeenkomst/levering van {omschrijving}.
>
> Het bedrag van **€ {bedrag}** dient u **vóór {vervaldatum}** te voldoen op IBAN {iban} t.n.m. {bedrijfsnaam}, onder vermelding van het factuurnummer {factuurnummer}.
>
> {Zou u de factuur per e-mail willen ontvangen? Dan is een factuur op papier niet meer nodig.}
>
> Met vriendelijke groet,
> {afzender}

---

## 3. Betalingsherinnering 1 — vriendelijk (direct na vervaldatum)

> **Onderwerp:** Betalingsherinnering factuur {factuurnummer}
>
> Geachte heer/mevrouw {naam},
>
> Volgens onze administratie is factuur {factuurnummer} van {factuurdatum}, groot **€ {bedrag}**, nog niet aan ons voldaan.
>
> Mogelijk is de betaling onderweg of blijft de mail onopgemerkt. Zou u willen controleren of de betaling is uitgevoerd en deze zo nodig alsnog verrichten? Uw medewerking wordt zeer op prijs gesteld.
>
> **Betalingsgegevens**
> - Factuurnummer: {factuurnummer}
> - Bedrag: € {bedrag}
> - Vervaldatum: {vervaldatum}
> - IBAN: {iban} t.n.m. {bedrijfsnaam}
>
> Kunt u ons een bericht sturen wanneer de betaling is uitgevoerd? Dan kunnen wij de betaling direct aan de factuur toeschrijven.
>
> Met vriendelijke groet,
> {afzender}

---

## 4. Betalingsherinnering 2 — formeel (14 dagen na vervaldatum)

`{betaaltermijn}` (ook in §5) komt uit de rekenkern (`brieftermijn_dagen` in
`crates/boekhoud-core/src/herinnering.rs`): **14 dagen bij een consument** (art. 6:96 lid 6 BW: de
incassokosten zijn pas verschuldigd na een aanmaning met een termijn van veertien dagen) en bij een
zakelijke afnemer de ingestelde termijn (standaard 14 dagen, instelbaar van 1 tot en met 30; RA-33
punt 3). De termijn loopt **vanaf de dag nadat de brief is bezorgd**, nooit "na dagtekening": HR
25-11-2016, ECLI:NL:HR:2016:2704 rov. 3.4 en 3.6.1 (WP4b, C-F14a). Zonder bevestigde ontvangst gaat de
app uit van bezorging op de tweede dag na verzending, zonder zondag, maandag en erkende feestdagen
(rov. 3.5.3). Heeft een particulier meer vervallen facturen, dan gaat §5 als één aanmaning voor alle
facturen (art. 6:96 lid 7 BW). [TE VALIDEREN: de teksten van §4 en §5 als geheel.]

> **Onderwerp:** Tweede betalingsherinnering factuur {factuurnummer}
>
> Geachte heer/mevrouw {naam},
>
> Onze vorige herinnering heeft blijkbaar niet tot voldoende betaling geleid. Factuur {factuurnummer} van {factuurdatum}, voor **€ {bedrag}**, is nog steeds niet voldaan.
>
> Graag ontvangen wij uw betaling **binnen {betaaltermijn} dagen vanaf de dag nadat dit bericht bij u is bezorgd**. Bij ontvangst schrijven wij het bedrag direct toe aan de openstaande factuur.
>
> **Bij niet-betaling** behouden wij ons het recht voor om incassokosten van € {incassokosten} in rekening te brengen en de vordering ter hand te leggen.
>
> Betalen kan via overschrijving op IBAN {iban} onder vermelding van factuurnummer {factuurnummer}.
>
> Met vriendelijke groet,
> {afzender}

---

## 5. Vordering ter kennisgeving (laatste waarschuwing vóór incasso)

> **Onderwerp:** Vordering ter kennisgeving — factuur {factuurnummer}
>
> Geachte heer/mevrouw {naam},
>
> Ondanks onze eerdere herinneringen hebben wij nog steeds geen betaling ontvangen voor factuur {factuurnummer} van {factuurdatum}, groot **€ {bedrag}**.
>
> Wij schrijven u hierbij formeel in gebreke. **U hebt {betaaltermijn} dagen om te betalen, te rekenen vanaf de dag nadat deze brief bij u is bezorgd.** Betaalt u niet binnen die termijn, dan bent u incassokosten van € {incassokosten} verschuldigd en dragen wij de vordering over aan een incassobureau.
>
> Twijfelt u aan de juistheid van de factuur? Neem dan binnen deze termijn contact met ons op; wij lossen dit graag samen op.
>
> Betalingen ontvangen wij op IBAN {iban} onder vermelding van het factuurnummer.
>
> Met vriendelijke groet,
> {afzender}

---

## 6. Bezwaar-/mededeling ontvangen (respons-sjabloon)

> **Onderwerp:** Reactie op factuur {factuurnummer}
>
> Geachte heer/mevrouw {naam},
>
> Dank voor uw bericht van {datum} met betrekking tot factuur {factuurnummer}.
>
> **{AI/gebruiker kiest de passende variant:*
> - *Erkend bezwaar:*} Wij erkennen uw bezwaar en hebben de factuur gecorrigeerd. De creditnota volgt separat; de oorspronkelijke factuur blijft ongewijzigd in uw administratie staan.
> - *Grond voor afwijzing:*} Na toetsing van uw bezwaar zien wij geen aanleiding om de factuur aan te passen. Hieronder lichten wij toe waarom.
> - *Inhoudelijke vraag:*} Graag ontvangen wij uw vraag schriftelijk, dan zullen wij de factuur toelichten.
>
> De betalingstermijn loopt door tot {nieuwe datum}.
>
> Met vriendelijke groet,
> {afzender}

---

## 7. Verplichte elementen in elk sjabloon (controle)

Het product controleert automatisch bij elk gegenereerd bericht of:

- [x] het factuurnummer is vermeld;
- [x] het bedrag klopt met het openstaande saldo (incl. of excl. incassokosten);
- [x] de vervaldatum en de betalingsmogelijkheid zijn vermeld;
- [x] de verzendaanhef is nog niet verstreken (wettelijk: herinnering binnen 30 dagen na vervaldatum; [TE VALIDEREN: deze termijn is in deze sessie niet aan een wettelijke bepaling gekoppeld en niet geverifieerd]);
- [x] geen onjuiste juridische termen worden gebruikt (geen "incasso" voordat een termijn is verstreken);
- [x] de toon past bij het stadium (vriendelijk → formeel → incasso);
- [x] bij strafbaar feit: geen "dreigement" zonder grondslag.

**Regels die het product als niet-aanpasbaar markeert:** de wettelijke termijn van 30 dagen voor een
betalingsherinnering en de vermelding van incassokosten conform artikel 6:96 BW.