# Fiscale eenheid en DGA — functioneel ontwerp

**Status:** gedeeltelijk gebouwd (16-11-2026), zie §11; de rest is `ONTWERP`. Grondslag: `docs/BESLUITEN-FISCAAL.md` §26 (FE-1 t/m FE-3,
DGA-L1 t/m DGA-L3, VPB-1 t/m VPB-3). Parameters: `data/belasting/winst-parameters.csv`.

## 1. Doel en grenzen

De app ondersteunt een groep administraties (fiscale eenheid btw of Vpb) en de bv met een DGA. Zij **rekent** met de
rekenkern (I5), maakt alleen **concepten** (I6) en **verzendt niets** (I7). Box 2-belasting van de DGA, voeging en
ontvoeging, innovatiebox, pensioenberekening en latente belastingen worden niet berekend; de app meldt dan dat advies
nodig is.

## 2. Groep van administraties

- Nieuwe entiteit **groep** binnen één praktijk (tenantsleutel, MT-1) met soort `fe_btw`, `fe_vpb` of beide, beschikkingsdatum,
  omzetbelastingnummer (btw) en per lid de administratie en de rol (moeder, dochter, onderdeel). Ingangsdatum en einddatum
  per lid; historie wordt nooit overschreven (I3).
- Voorwaarden (FE-1, FE-3) als informatieve controlelijst; de app oordeelt niet. Bij een belang onder 95% (Vpb) een
  waarschuwing.
- Rechten: alleen wie op **alle** leden het recht btw-aangifte of jaarafsluiting heeft, ziet de groepsoverzichten.
- Informatie over hoofdelijke aansprakelijkheid bij inrichten en beëindigen (FE-2.5).
- Vpb-eenheid (art. 15 Wet Vpb): ten minste 95% van aandelen, statutaire stemrechten, winst en vermogen; samenvallende
  boekjaren; ingangsdatum hoogstens drie maanden vóór het verzoek (lid 9); beëindiging op verzoek zonder terugwerkende
  kracht (lid 10 h). Voeging en ontvoeging (art. 15ai) worden niet berekend: "advies nodig".

## 3. Geaggregeerde btw-aangifte (FE-2)

- Per tijdvak telt de rekenkern de rubrieken van alle leden op; onderlinge prestaties (relatie gemarkeerd als lid van de
  groep) tellen niet mee. Factuur met btw aan een lid → melding.
- Instelling "aangifte per onderdeel" (op verzoek bij de Belastingdienst).
- 21-puntencontrole (I9) op het geaggregeerde concept; de aangifte zelf blijft door een mens vastgelegd.
- Opgaaf ICP **per lid** met het eigen btw-id in rubriek 1 van de opgaaf, ingediend onder het btw-id van de eenheid (of, bij
  aangifte per onderdeel, onder het subnummer B02, B03 met het eigen btw-id; `BESLUITEN-FISCAAL.md` §27 FE-5).
  I8 bij een eenheid: de som van de opgaven tegen rubriek 3b van de eenheid; een verschil geeft een **melding met een taak in
  het meldingscentrum, niet blokkerend** (besluit FE-ICP-1, `BESLUITEN.md` §114a; uitzondering op I8 alleen voor een
  fiscale eenheid; voor één administratie blijft I8 blokkerend). Of de Belastingdienst deze toets zelf zo stelt, is in een
  bron niet gevonden (`ONBEKEND`).
- OSS: het **onderdeel** registreert zich met zijn **eigen btw-id**, niet de eenheid (BD-OSS, HOOG); de app vraagt per lid
  of het OSS gebruikt.
- Hoofdelijke aansprakelijkheid (art. 43 IW): duurt voort tot de inspecteur schriftelijk is geïnformeerd over het einde van
  de eenheid; een teruggaaf kan bevrijdend aan één onderdeel worden voldaan. Bij beëindigen vraagt de app de datum van de
  schriftelijke kennisgeving en toont beide waarschuwingen.

## 4. Geconsolideerde Vpb-indicatie (FE-3, VPB-1 t/m VPB-3)

- Som van de fiscale winsten van de leden; eliminatie van boekingen op intercompanyrekeningen die de gebruiker markeert;
  verliesverrekening op het niveau van de eenheid.
- Uitkomst heet overal "indicatie".

## 5. Vpb-invulhulp per bv (VPB-3)

Commerciële winst → fiscale correcties (gemengde kosten, Vpb zelf, deelnemingsresultaat) → fiscale winst →
verliesverrekening → belastbaar bedrag → tarief → indicatie, met de fiscale balans en de R/C DGA. Geen
formulierrubrieken (`ONBEKEND`).

### Verliesverrekening (VPB-1)

- Verliezenregister per bv: jaar, bedrag, verrekend per jaar, restant.
- Achterwaarts één jaar; voorwaarts onbeperkt voor verliezen uit boekjaren vanaf 2013 die worden verrekend met winsten van
  boekjaren vanaf 2022 (overgangsrecht art. 20); per jaar `min(winst, 1.000.000 + 50% × (winst − 1.000.000))` met de
  parameters uit de CSV voor het jaar. Volgorde: **oudste verlies eerst** (art. 20 lid 4, HOOG).
- Per verlies de invoer "vastgesteld bij beschikking (ja/nee, datum)": alleen een vastgesteld verlies is verrekenbaar
  (art. 20 lid 2); een niet vastgesteld verlies is voorlopig.
- Signaal "advies nodig" bij een belangenwijziging van 30% of meer, bij een verlies van vóór 2013, bij verrekening met een
  winst van vóór 2022 en bij beleggingsinstellingen (art. 20 lid 3).

## 6. Rekening-courant DGA (DGA-L2)

- Rentepercentage per R/C-rekening, **zonder standaard**, met ingangsdatum.
- Rente over het dagsaldo door de rekenkern, HALF_UP per regel (I2), als concept-memoriaal.
- Signaal bij een saldo boven € 17.500 (parameter `geverifieerd`, zekerheid MIDDEL: beleid) zonder percentage; getoetst op het
  **maximum van het dagsaldo over het jaar** ("het hele jaar nooit meer dan € 17.500", BD-RC).

## 7. Toets excessief lenen (DGA-L1)

- Op 31 december: saldo van alle schulden van de DGA aan de bv (R/C en leningen) plus door de gebruiker opgegeven schulden
  van partner, verbonden personen en bij andere eigen bv's, min eigenwoningschulden die aan de voorwaarde voldoen.
- Drempel uit de CSV voor het jaar (2023 € 700.000; 2024, 2025 en 2026 € 500.000, art. 4.14a lid 2 Wet IB 2001) plus eerder
  belaste fictief reguliere voordelen (invoer). De schulden van de DGA en zijn partner tellen samen mee en het maximum geldt
  gezamenlijk (lid 3). Zonder drempelrij voor het jaar (2027: `ONBEKEND`, alleen een niet-aangenomen voorstel): geen toets,
  melding "drempel onbekend".
- Uitkomst: signaal met het bedrag boven de drempel; geen box 2-berekening.

## 8. Overige posten

- Deelnemingsrekening met markering deelnemingsvrijstelling (VPB-2).
- Balanspost pensioen of ODV in eigen beheer met waarde van de gebruiker (DGA-L3).
- Latente belastingen alleen als invoer (`ONBEKEND`, RJ 272).

## 9. Tests (bij de bouw)

- Property: aggregaat btw = som van de leden min onderlinge prestaties; verliesverrekening nooit boven de winst.
- Voorbeeld van de Belastingdienst: winst € 9.000.000, verlies € 7.000.000 → verrekening € 5.000.000, restant € 2.000.000.
- Excessief lenen: drempel 2026 € 600.000 (500.000 + 100.000), schuld € 650.000 → € 50.000 (voorbeeld BD-FISIN26-AB).
- Negatief: geen percentage → geen rente; jaar zonder drempelrij → geen toets.
- Verliesverrekening: twee verliezen (2022 en 2024) en één winst → het verlies van 2022 wordt eerst verrekend (art. 20 lid 4);
  een niet bij beschikking vastgesteld verlies wordt niet als definitief verrekend.
- I8: één administratie met ICP ≠ 3b blokkeert; een fiscale eenheid met som(ICP) ≠ 3b meldt en maakt een taak.

## 10. Besluiten van de operator (09-11-2026) en wat open blijft

Besloten (`docs/BESLUITEN.md` §114):

1. **Bouwvolgorde (FE-BOUW-1):** alles bouwen; eerst de DGA- en Vpb-functies, daarna de groep van administraties, na een
   review door een sceptische agent (schema- en rechtenwijziging, §0.9 punt 7).
2. **I8 bij een fiscale eenheid (FE-ICP-1):** melding met taak in het meldingscentrum, niet blokkerend; I8 blijft blokkerend
   voor één administratie.
3. **RA-43 (DGA-RA43-1):** WVB-02 wordt gevolgd; een DGA die arbeid verricht telt als werknemer voor art. 8 lid 5 Wet Vpb.
4. **Extra onderzoeksronde (FE-ONDERZOEK-1):** uitgevoerd, `docs/BESLUITEN-FISCAAL.md` §27.

Nog open:

5. RA-44: aanvullend onderzoek naar overgangsrecht vóór het eerste jaar met een tariefwijziging.
6. `ONBEKEND` na §27: de drempel excessief lenen 2027 (alleen een niet-aangenomen voorstel), de rubrieken van de Vpb-aangifte
   2026, de toets ICP = 3b in een bron van de Belastingdienst, RJ 272, de latere leden van art. 13 Wet Vpb (beleggingsdeelneming)
   en de oude verliesregels vóór 2022.
7. D10: `GENERATIE-CATALOGUS.md` en `FUNCTIONEEL-DESIGN.md` worden bijgewerkt bij de bouw van de eerste functie.

## 11. Stand van de bouw (16-11-2026)

Gebouwd (migratie 402, `crates/boekhoud-infra/src/fiscale_eenheid.rs`, `crates/boekhoud-core/src/btw_eenheid.rs`,
`crates/boekhoud-app/src/fiscale_eenheid.rs`, zes Tauri-commando's, webscherm *Fiscale eenheden* en de wizard):

- **§2 Groep:** eenheid met soort `btw` of `vpb` (een eenheid per soort; voor beide soorten twee eenheden), omzetbelastingnummer,
  beschikkingsdatum, verzoekdatum (Vpb), ingangs- en einddatum, datum van de schriftelijke kennisgeving bij beëindigen
  (art. 43 IW), aangifte per onderdeel; leden met rol, btw-id, subnummer, OSS (btw) of belang (Vpb, minimum uit de CSV).
  Historie wordt niet overschreven: een lid krijgt een einddatum, niets wordt verwijderd; overlap van lidmaatschappen van
  dezelfde administratie per soort wordt geweigerd (app en triggers). Rechten zoals in §2, met de leesrechten per lid;
  lidgegevens worden verborgen zonder recht op dat lid.
- **§3 Btw:** geaggregeerd concept per tijdvak: exacte bedragen van de leden opgeteld, **onderlinge prestaties
  geëlimineerd** (verkoop via btw-id of KvK van de afnemer, inkoop via btw-id van de leverancier, per paar onderdelen
  gekoppeld) en daarna één keer afgerond; wat niet exact te herleiden is, een prestatie met btw waarvan maar één kant is
  gevonden, of een btw-id/KvK die bij twee onderdelen hoort, maakt het totaal onbekend. Opgaaf ICP per onderdeel met het eigen btw-id;
  ICP-som ≠ 3b is een melding met taak (`belasting.eenheid_icp_3b_wijkt_af`, FE-ICP-1). OSS per onderdeel als kenmerk.
  Factuur met btw aan een lid geeft een melding. Er wordt niets ingediend (I7).
- **§4 Vpb:** indicatie als som van de grondslagen van de winstberekening per bv.

Niet gebouwd of afwijkend (open):

1. **21-puntencontrole (I9):** alleen P11 en P20 werken uitsluitend op rubriekbedragen en worden op het totaal uitgevoerd;
   de andere punten worden per onderdeel uitgevoerd. Dat wijkt af van "op het geaggregeerde concept" in §3 en vraagt een
   besluit van de operator of verdere bouw.
2. Vpb: geen verliesverrekening op eenheidsniveau, geen eliminatie van onderlinge transacties, boekjaar = kalenderjaar,
   stemrechten, winst- en vermogensrecht niet als opgeslagen voorwaarden (alleen in de wizard), voeging en ontvoeging
   "advies nodig".
3. Onderlinge prestaties uit externe verkoopkanalen worden niet herkend; inkoop alleen via btw-id; een geëlimineerde
   ICP-levering aan een lid blijft in de opgaaf ICP van het lid staan.
4. MySQL-migratie 402 is niet tegen een draaiende MySQL uitgevoerd; geen cloudroute (`NIET_IN_CLOUD`), dus ook geen
   locking in de MySQL-triggers nodig zolang er geen cloudschrijfroute is.
5. Invariant I8 in `CLAUDE.md` §0.6 noemt de uitzondering van FE-ICP-1 nog niet; voorstel aan de operator.
