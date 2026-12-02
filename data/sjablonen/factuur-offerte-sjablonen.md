# Factuur- en offerte-sjablonen

Onderdeel van de gegenereerde seed-data (`data/`). Het product bouwt hiermee de PDF- en
UBL-uitvoer op. Elk sjabloon bevat de **verplichte NL-factuurvelden** (art. 35a Wet OB);
het product blokkeert verzending wanneer er een ontbreekt.

---

## 1. Verplichte factuurvelden — checklist

| # | Veld | Bron | Verplicht altijd? |
|---|---|---|---|
| 1 | Naam en adres van de verkoper | Administratie | Ja |
| 2 | Naam en adres van de klant | Relatie | Ja |
| 3 | BTW-identificatienummer van de verkoper | Administratie | Ja |
| 4 | BTW-identificatienummer van de klant | Relatie | Ja, bij B2B met btw-plichtige afnemer |
| 5 | Datum van uitgifte van de factuur | Factuurdatum | Ja |
| 6 | Factuurnummer | Nummerreeks | Ja, oplopend en uniek |
| 7 | Datum van levering / prestatieverlening | Per regel of factuur | Ja |
| 8 | Omschrijving van de prestatie | Regels | Ja |
| 9 | Hoeveelheid en eenheid | Regels | Ja |
| 10 | Eenheidsprijs | Regels | Ja |
| 11 | Nettoprijs per regel | Berekend | Ja |
| 12 | BTW-bedrag en tarief per regel of subtotaal | Berekend | Ja |
| 13 | Totaalbedrag in euro | Berekend | Ja |
| 14 | Bankrekening (IBAN) en BIC | Administratie | Ja |
| 15 | KvK-nummer en btw-identificatienummer (RSIN is nog geen veld in het product, zie `docs/NALEVINGSAUDIT-2026-10-19.md` E-06) | Administratie | Aanbevolen |
| 16 | Vermelding van betaalafspraken/kortingen | Factuur | Indien van toepassing |

> **Bij intracommunautaire leveringen** vervalt het BTW-bedrag en vervalt de BTW-identificatie van
> de klant als verplicht veld — maar het BTW-nummer van de klant blijft wél verplicht en moet VIES-gevalideerd zijn.

---

## 2. Sjabloon: standaardfactuur

**Kop**
```
{bbedrijfsnaam}
{adres}
KvK {kvknummer} · RSIN {rsin} · BTW {btwnummer}
```

**Factuurgegevens**

| | |
|---|---|
| Factuurnummer | `{factuurnummer}` |
| Factuurdatum | `{factuurdatum}` |
| Vervaldatum | `{vervaldatum}` ({betaaltermijn} dagen) |
| Betaalreferentie | `{referentie}` |

**Aan**
```
{klantnaam}
{klantadres}
BTW-nummer: {klantbtwnummer}   ← alleen bij B2B
```

**Regeltabel**

| Omschrijving | Aantal | Eenheid | Prijs p.e. | Bedrag |
|---|---|---|---|---|
| {omschrijving 1} | {aantal} | {eenheid} | {euro} | {bedrag} |
| {omschrijving 2} | … | … | … | … |

**Subtotaal**

| | Bedrag |
|---|---|
| Subtotaal | € {netto} |
| Btw 21% over € {basis_hoog} | € {btw_hoog} |
| Btw 9% over € {basis_laag} | € {btw_laag} |
| **Totaal te voldoen** | **€ {totaal}** |

**Voet**
```
Betaling binnen {betaaltermijn} dagen op IBAN {iban} t.n.m. {bedrijfsnaam},
onder vermelding van factuurnummer {factuurnummer}.

Bij te late betaling worden incassokosten in rekening gebracht conform artikel 6:96 lid 2 onder c en lid 4 BW.
```

**Bij intracommunautaire levering** wordt het subtotaalblok vervangen door:
```
Levering intracommunautair — btw verlegd naar de afnemer.
Totaal exclusief btw: € {netto}
```

---

## 3. Sjabloon: offerte

```
Offerte {offertenummer}                          Datum: {offertedatum}

Aan {klantnaam}
    {klantadres}

Geachte heer/mevrouw {contactpersoon},

Naar aanleiding van ons gesprek bieden wij u het volgende aan:

  {omschrijving werkzaamheden}
  {eventueel: randvoorwaarden, planning, exclusions}

  Prijs: € {bedrag} {excl./incl. btw}
  Planning: {startdatum} tot {einddatum}
  Geldig tot: {geldigheidsdatum}

Bij opdracht ontvangt u een definitief facturatieadres; wijzigingen worden vooraf afgesproken.

Met vriendelijke groet,
{naam}
{bedrijfsnaam}
```

---

## 4. Betaalverzoek op de factuur

| Variant | Wanneer |
|---|---|
| **QR-betaalverzoek** | Standaard bij termijnen van 14 dagen of langer; voldoet aan de Nederlandse standaard voor het betalen van facturen |
| **iDEAL-betaallink** | Bij consumenten; via de betaalprovider |
| **SEPA-incassomachtiging** | Bij vaste klanten met incassomachtiging; eerste incasso met omschrijving |
| **Betaalverzoek bij openstaand** | Bij te late factuur: herinnering met QR-code naar het juiste bedrag |

---

## 5. Creditnota

Verplicht om de **oorspronkelijke factuur te refereren**:

```
Creditnota {creditnotanummer}                Datum: {datum}
Referentie factuur: {originele_factuurnummer} van {originele_factuurdatum}

Reden van creditering: {reden}

    Subtotaal             € {netto}
    Btw 21%               € {btw}
    Totaal te crediteren  € {totaal}

Dit bedrag wordt gecrediteerd op uw rekening.
```

**Regels:** de oorspronkelijke factuur blijft ongewijzigd in de administratie (boekhoudkundig correct);
alleen een creditnota-boeking wordt toegevoegd.

---

## 6. UBL-uitvoer (Peppol BIS 3.0 / EN 16931)

Het product vertaalt het bovenstaande naar UBL 2.1. Kernpunten van de generator:

| NL-concept | UBL-veld |
|---|---|
| Factuurnummer | `Invoice/ID` |
| Factuurdatum | `Invoice/IssueDate` |
| Vervaldatum | `Invoice/DuePaymentDate` |
| Verkoper | `AccountingSupplierParty` |
| Klant | `AccountingCustomerParty` |
| Klant-BTW-nummer | `AccountingCustomerParty/Party/PartyTaxScheme/CompanyID` |
| Regels | `InvoiceLine` |
| BTW-totaal | `TaxTotal` met `TaxCategory/ID` = S, Z, E, K, G |
| Nettototaal | `LegalMonetaryTotal/TaxExclusiveAmount` |
| Betaalvoorwaarden | `PaymentTerms` |
| IBAN | `PaymentMeans/PayeeFinancialAccount/ID` |

**Voorwaarde in het product:** het UBL-bestand wordt vóór verzending gevalideerd tegen het
Peppol-profiel. Mislukt de validatie, dan wordt alleen de PDF verstuurd en krijgt de gebruiker een
waarschuwing.

---

## 7. Sjabloon: kassabon

```
{bedrijfsnaam}                    Bon {bonnummer}      {datum} {tijd}
------------------------------------------------
{artikel} {aantal} x {prijs}            {bedrag}
------------------------------------------------
Subtotaal                     € {netto}
Btw 9%                        € {btw_hoog}
Totaal                        € {totaal}

Betalingsmiddel: {betaalmiddel}
Bedankt voor uw verzoek!

Bewaar deze bon als uw aankoopbewijs. Voor administratieplichtige ondernemingen geldt een fiscale bewaarplicht van 7 jaar (art. 52 AWR).
```

---

## 8. Opmaakconventies NL

| Aspect | Afspraak |
|---|---|
| Bedragen | `€ 1.234,56` — spatie als duizendtalscheiding (een punt mag ook), komma als decimaalteeken |
| Getallen op facturen | Bedragen met twee decimalen; aantallen met maximaal drie |
| Negatief | Minteken vóór het bedrag, niet tussen haakjes |
| BTW | Tarief expliciet vermeld: `btw 21% over € 1.000,00` |
| Paginering | `Pagina 1 van 2` |
| Lettertype | Ingebouwd pdf-lettertype, geen systeemlettertypen (geeft identieke weergave) |
| Metagegevens | In PDF-eigenschappen: titel, auteur, bedrijfsnaam |

Bron voor de bedragnotatie: Taaladvies.net (Instituut voor de Nederlandse Taal), *Komma of punt in
geldbedragen*, https://taaladvies.net/komma-of-punt-in-geldbedragen/, geraadpleegd 20-10-2026: punten en
spaties zijn beide toegestaan; dit bestand gebruikt in de voorbeelden de punt.

---

*Zie ook: `data/sjablonen/betalingsvoorwaarden-en-reminders.md`, `ai/prompts/20-factuurregel-omschrijvingen.md`*