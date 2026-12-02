# Functioneel ontwerp — vof: vennoten, kapitaal- en privérekeningen en verdeling van het resultaat

| Veld | Waarde |
|---|---|
| Status | **Gebouwd 20-10-2026 (MVP-taak 6, tak `mvp-vof`), te beoordelen** (expert-review §0.9.7 open). Zie [Stand van de bouw](#stand-van-de-bouw-20-10-2026) voor de afwijkingen van dit ontwerp en wat niet is gebouwd |
| Datum | 20-10-2026 |
| Taak | 47 uit [`docs/MVP-TAKENLIJST.md`](MVP-TAKENLIJST.md) (ontwerp); de bouw is taak 6 |
| Grondslag | Besluit operator **MVP-1** ([`docs/BESLUITEN.md`](BESLUITEN.md) §13): "De vof hoort in de MVP, minimaal: vennoten, kapitaal- en privérekening per vennoot, verdeling van het resultaat als memoriaal met een verdeelsleutel die de gebruiker invoert; geen fiscale berekening" |
| Route | [`docs/ROUTE-1.0.md`](ROUTE-1.0.md) V150 (grens `VRIJ`, "eerst functioneel ontwerp") en §5.5 (golf 0, gaten per rechtsvorm: "Vof: alles per vennoot ontbreekt in `data/` en in het ontwerp"); [`VOORTGANG.md`](../VOORTGANG.md) §5.3 U6 (deel vof) |
| Fiscaal kader | [`docs/BESLUITEN-FISCAAL.md`](BESLUITEN-FISCAAL.md) RA-32, S14, O14, C12, C13 |
| Raakvlak | V207 (rekeningen per rechtsvorm, besluit MVP-3). Het voorstel `docs/onderzoek/MVP-V207-REKENINGEN-PER-RECHTSVORM.md` **bestond nog niet** toen dit ontwerp werd geschreven (gecontroleerd 20-10-2026); de rekeningnummers en RGS-codes hieronder zijn daarom open (§4.4, §15) |
| Ontwerp schermen | Google Stitch (besluit STITCH-1, `STITCH_POLICY.md`); prompts in `design/prompts/vof-*.md`; stand in §12.5 |

---

> **Correctie na dubbele controle (20-10-2026).** De operator besliste de open punten van §16 (R2-VOF-*, `docs/BESLUITEN.md` §14), afwijkend bij OP-3 (aparte
> verliessleutel, eventueel als instelling), OP-4 (voorafverdeling wél in de MVP) en OP-8 (rechtsvorm wijzigen wél
> ondersteunen); de rekeningen komen uit V207 (R2-REK-RIJEN). De onafhankelijke controle staat in
> [`onderzoek/DUBBELCHECK-REKENINGEN-VOF.md`](onderzoek/DUBBELCHECK-REKENINGEN-VOF.md) (DC-REK); de besluiten staan in
> [`BESLUITEN-FISCAAL.md`](BESLUITEN-FISCAAL.md) §15 (VOF-01 t/m VOF-05, instellingen S39–S41) en **gaan voor op §16**.
> Correcties:
> 1. **DC-REK A4** (§16 OP-11, N4): er **is** een bron: een maatschap (en dus een vof) is een overeenkomst tussen "twee of
>    meerdere personen" (art. 7A:1655 BW met art. 16 WvK). Een waarschuwing bij minder dan twee vennoten mag met bron.
> 2. **DC-REK A5** (§6.4, §8.3): een winstsleutel waarin één vennoot alle winst krijgt, is **nietig** (art. 7A:1672 lid 1);
>    een verliessleutel 100/0 mag (lid 2). Waarschuwing toevoegen, geen blokkade.
> 3. **N4** (§2.2): de wettelijke verdeling zonder afspraak staat in art. 7A:1670 (naar inbreng); het ontwerp past haar
>    terecht niet toe, maar "geen bron onderzocht" klopt niet meer.
> 4. **§4.4 en OP-1**: de rekeningnummers en RGS-codes zijn vastgesteld in V207 (aangenomen); RGS heeft per firmant ook
>    mutatiecodes voor de voorafverdeling (`…Arb`, `…Rgv`, `…Vbv`, `…Aow`).
> 5. **§12.6 Stitch**: uitgevoerd op 20-10-2026. Vier van de vijf schermen zijn `ACCEPTED WITH NOTES`; het
>    kapitaalverloop is na twee pogingen `REJECTED` (F873). Scherm-ID's en budget staan in §12.6.

## Stand van de bouw (20-10-2026)

Gebouwd op tak `mvp-vof` (vanaf `origin/main` `8450ff25`). De besluiten van §16 en de correcties hierboven gaan voor.

| Onderdeel | Waar | Afwijking van dit ontwerp |
|---|---|---|
| Kern | `crates/boekhoud-core/src/vof.rs`; eigenschappen in `crates/boekhoud-core/tests/vof_eigenschappen.rs` | Een vennoot heeft naast kapitaal- en privérekening een **optionele tweede privérekening voor stortingen**, omdat de seed (V207) per vennoot `…Pro` en `…Prs` levert (F751). Voorafverdeling (S40) en aparte verliessleutel (S39) zijn gebouwd (VOF-02, VOF-03); de rest wordt met de verliessleutel verdeeld als het resultaat kleiner is dan de voorafverdeling (waarschuwing in het voorstel) |
| Opslag | Migratie **036** (`migrations/sqlite/036_vof_vennoten.sql`, `migrations/mysql/036_vof_vennoten.sql`), `crates/boekhoud-infra/src/vof.rs` | Nummer 036 in plaats van 034 (034 en 035 zijn door andere taken genomen). Tabellen `vennoot`, `verdeelsleutel`, `verdeelsleutel_regel` (winst- en verliespercentage), `verdeelsleutel_vooraf`, `vof_jaarboeking`. S39 is een kolom van de sleutelversie; S40 hoort bij de sleutelversie, zodat een correctie het geheel opnieuw vastlegt. S41 is impliciet: zonder vennoten werkt de administratie als vóór taak 6 (F760). MySQL: niet uitgevoerd (F753) |
| Rechten | Module *Boekhouding — Vennoten* (variant A, R2-VOF-OP10) in `data/rechten/rechtenmatrix.csv`, `docs/RECHTEN-MATRIX.md`, `toegang::Module` | Zoals §11 |
| App en desktop | `crates/boekhoud-app/src/vof.rs`, `apps/desktop/src-tauri/src/vof.rs` | Een gewijzigde, al gebruikte sleutel wordt automatisch een **nieuwe conceptversie**; *Verdeling corrigeren* stelt die vast samen met de tegenboeking en de nieuwe post. Ook de privé-overboeking is te corrigeren |
| Web | `VennotenPagina.tsx` (route `instellingen/vennoten`), `VofVerdelingKaart.tsx` (onder *Boekjaar afsluiten* op *Perioden*), `KapitaalverloopPagina.tsx` (route `rapportage/kapitaalverloop`) | Zonder Stitch-ontwerp (F755): *Vennoten* is een eigen menu-item onder Instellingen in plaats van een tab; stap 2 en 3 staan in een aparte kaart onder *Boekjaar afsluiten*. Het totaal van de sleutel komt uit de kern na *Opslaan als concept* (de pagina rekent niet; F769) |
| Waarschuwingen | `beoordeel_sleutel` | Minder dan twee vennoten (art. 7A:1655 BW) en winstsleutel 100 % (art. 7A:1672 lid 1) als waarschuwing, niet blokkerend; de waarschuwing bij minder dan twee vennoten wacht op bevestiging door de operator (VOF-04, F758) |

**Na de expert-review (§0.9.7, 20-10-2026; F770–F779):**

- **Herstel uit opslag (R1):** een geldende privé-overboeking wordt bij het laden niet meer herberekend maar intern
  gecontroleerd (geen btw, alleen rekeningen van vennoten, per vennoot kapitaal = −som privé); de saldi hangen af van de
  volgorde van boeken. Een privé-overboeking boeken of corrigeren voor een jaar waarvoor een **later** jaar al een
  geldende overboeking heeft, wordt geweigerd: die latere overboeking omvat de saldi al (corrigeer die). Rekeningen die
  in een geldende privé-overboeking staan, liggen vast. Een mislukte controle blokkeert het lezen niet meer: de schermen
  tonen *Controle mislukt*; nieuw boeken wordt geweigerd, corrigeren van precies de afwijkende jaarboeking mag.
- **Afsluiten naar een vennootrekening (R2):** bij een vof weigert de jaarafsluiting een rekening van een vastgelegde
  vennoot of met een firmant-RGS-code (`BEivKap…`, `BEivKa2…`–`BEivKa5…`); de keuzelijst toont ze niet. De gebruiker maakt
  een verzamelrekening zelf aan bij *Boekjaar afsluiten* en kiest zelf de RGS-code (geen voorgekozen code: welke code
  voor een vof juist is, is **ONBEKEND**; seedrij is een vraag aan de operator, F772). Het kapitaalverloop waarschuwt als
  een al afgesloten jaar naar een vennootrekening is afgesloten.
- **Bevestiging gebonden aan het voorstel (R3):** het voorstel heeft een vingerafdruk (soort, boekjaar, te storneren post,
  resultaat, sleutelversie, boekdatum en de regels); boeken stuurt haar mee en de app weigert als de herberekening
  afwijkt.
- **Verliessleutel op het teken van de rest (R6): TE VALIDEREN.** De sleutel volgt het teken van *resultaat −
  voorafverdeling*, niet van het resultaat. Er is geen bron voor deze keuze; vraag aan de operator (F774). De
  waarschuwing noemt nu het verlies als het resultaat zelf negatief is.

**Niet gebouwd** (F756): rekeningkiezer met de naam van de vennoot en het sjabloon *Privé-opname vennoot* (§6.3), de
waarschuwing bij een privéboeking na de einddatum (§6.2), *Nieuwe rekening aanmaken* vanuit het vennootformulier (de
gebruiker maakt de rekening in het rekeningschema), de contextzijbalk met historie (§12.1), PDF en drill-down van het
kapitaalverloop (alleen scherm en CSV), Playwright (§15.2), rechtsvorm wijzigen (OP-8, taak 59). Een meegeleverde
**verzamelrekening** bestond niet: de gebruiker maakte die zelf aan (F750); sinds R4-4 levert de seed `3500` (§4.3). Geweigerde invoer (anders dan een
toegangsweigering) krijgt geen auditregel (F757).

**Gates (uitgevoerd 20-10-2026, Linux):** `cargo fmt --all --check` schoon; `cargo clippy --workspace --all-targets -- -D warnings` schoon; `cargo test -p boekhoud-core -p boekhoud-infra -p boekhoud-app -p boekhoud-desktop` **1277 geslaagd, 0 mislukt, 0 genegeerd** (27 testbinaries; core 580, infra 202 met `sqlcipher` via de desktop, app 270, desktop 225); `cargo test -p boekhoud-infra` los 180 geslaagd; `pnpm -r typecheck` en `pnpm -r lint` schoon (0 fouten; 9 bestaande waarschuwingen in `gemeenschap/` en `apps/mobiel`); `pnpm -r test` 685 geslaagd (web 543, ui 99, mobiel 34, chat-client 9); `pnpm -r build` geslaagd. Mutaties gevangen: restregel weg, gelijkheidsregel (laagste id) weg, somcontrole weg (kern en `verdeel`), toerekening op datum, `≠` in V-K4 weg.

## Inhoud

1. [Doel](#1-doel)
2. [Omvang en buiten de omvang](#2-omvang-en-buiten-de-omvang)
3. [Uitgangssituatie: wat er nu is](#3-uitgangssituatie-wat-er-nu-is)
4. [Begrippen en rekeningen](#4-begrippen-en-rekeningen)
5. [Gegevensmodel](#5-gegevensmodel)
6. [Stromen](#6-stromen)
7. [Berekening van de verdeling en de afrondingsregel](#7-berekening-van-de-verdeling-en-de-afrondingsregel)
8. [Validaties](#8-validaties)
9. [Foutpaden en herstel](#9-foutpaden-en-herstel)
10. [Auditlog](#10-auditlog)
11. [Rechten](#11-rechten)
12. [Schermen](#12-schermen)
13. [Rapport: kapitaalverloop per vennoot](#13-rapport-kapitaalverloop-per-vennoot)
14. [Migratie, export en sync](#14-migratie-export-en-sync)
15. [Acceptatiecriteria en tests](#15-acceptatiecriteria-en-tests)
16. [Open punten voor de operator](#16-open-punten-voor-de-operator)

---

## 1. Doel

Een vennootschap onder firma (vof) kan haar basisboekhouding in de desktopapp voeren **met de vennoten
apart in beeld**:

1. de vennoten vastleggen met naam, ingangsdatum en (bij uittreden) einddatum;
2. per vennoot een **kapitaalrekening** en een **privérekening** in het grootboek;
3. privé-opnamen en -stortingen per vennoot gedurende het jaar boeken via de bestaande boekroutes;
4. per boekjaar een **verdeelsleutel** vastleggen die de gebruiker invoert (de afspraak tussen de
   vennoten, bijvoorbeeld uit het vof-contract);
5. bij de jaarafsluiting het resultaat **met één memoriaalboeking** verdelen over de kapitaalrekeningen
   volgens die sleutel;
6. desgewenst de privérekeningen aan het eind van het jaar overboeken naar de kapitaalrekeningen;
7. een **kapitaalverloop per vennoot** tonen.

De app **berekent geen fiscale uitkomst**: geen inkomstenbelasting, geen ondernemersaftrek, geen
fiscale winstverdeling en geen wettelijke verdeling bij het ontbreken van een afspraak (MVP-1). De
verdeelsleutel is de afspraak van de gebruiker; de rekenkern rekent die afspraak exact door (I5).

## 2. Omvang en buiten de omvang

### 2.1 Binnen de omvang (MVP)

| # | Onderdeel |
|---|---|
| B1 | Vennoten vastleggen, wijzigen (naam, einddatum) en tonen; alleen in een administratie met rechtsvorm `vof` |
| B2 | Per vennoot een kapitaal- en privérekening koppelen (bestaande rekening kiezen of een nieuwe aanmaken via het rekeningschema) |
| B3 | Toetreden en uittreden in de loop van een boekjaar (ingangs- en einddatum) |
| B4 | Verdeelsleutel per boekjaar: percentage per vennoot, vastleggen als concept en vaststellen |
| B5 | Resultaatverdeling als één memoriaalboeking na de bestaande jaarafsluiting (RA-32 blijft ongewijzigd) |
| B6 | Optionele overboeking van de privérekeningen naar de kapitaalrekeningen per boekjaar, als één memoriaalboeking |
| B7 | Correctie van een verdeling of overboeking met een tegenboeking en een nieuwe versie |
| B8 | Rapport *Kapitaalverloop vennoten* per boekjaar (scherm, CSV, PDF via de bestaande rapportroute) |
| B9 | Auditregels, rechten, migratie 034 (SQLite en MySQL), volledige export |

### 2.2 Buiten de omvang (en zo gemeld in de UI waar het ertoe doet)

| # | Niet in de MVP | Reden / waar het thuishoort |
|---|---|---|
| N1 | Fiscale berekeningen per vennoot (IB, ondernemersaftrek, MKB-winstvrijstelling, fiscale winstverdeling) | MVP-1 "geen fiscale berekening"; fiscaal winstoverzicht is V140 (MVP-9), eerst onderzoek |
| N2 | Voorafverdeling (arbeidsvergoeding, rente over kapitaal, vaste bedragen vóór de procentuele verdeling) | Niet gevraagd in MVP-1; zie open punt OP-4 |
| N3 | Een aparte sleutel voor verlies | Niet gevraagd; één sleutel per boekjaar geldt voor winst én verlies (OP-3) |
| N4 | De wettelijke verdeling als er geen afspraak is | Geen bron onderzocht; wordt niet toegepast en niet beschreven (G4). Zonder sleutel geen verdeling |
| N5 | Uitkering of afrekening met een uittredende vennoot (overname van het aandeel, goodwill) | Gewone memoriaal- of bankboeking door de gebruiker; geen berekening |
| N6 | Commanditaire vennootschap, maatschap | Rechtsvorm bestaat niet in de app (`crates/boekhoud-core/src/toegang.rs` `Rechtsvorm`; `commanditaire_vennootschap` wordt geweigerd) |
| N7 | Tijdsevenredige verdeling bij toe- of uittreden | De app rekent niet; de gebruiker voert de afgesproken percentages in (§6.2) |
| N8 | Jaarrekening per vof met toelichting per vennoot | MVP-2 betreft de bv; vof-jaarrekening niet besloten |
| N9 | Mobiele weergave van het kapitaalverloop | Kan later onder MOB-5 (alleen lezen); niet in deze taak |
| N10 | Extra-meisbeveiliging op privégegevens van vennoten | Bestaat nog niet in de code (`docs/RECHTEN-MATRIX.md` §1; geen implementatie in `toegang.rs`); zie OP-6 |

## 3. Uitgangssituatie: wat er nu is

Vastgesteld door het lezen van de code en documenten op 20-10-2026 (geen tests uitgevoerd voor dit
ontwerp):

| Onderdeel | Stand | Bron |
|---|---|---|
| Rechtsvorm `vof` | Bestaat als keuze bij het aanmaken van een administratie | `migrations/sqlite/001_basis.sql` (CHECK op `rechtsvorm`), `crates/boekhoud-app/src/weergave.rs` |
| Jaarafsluiting | Eén afsluitboeking per boekjaar; het hele resultaat naar **één** passiefrekening met RGS `BEiv…`; `0100` geweigerd; afsluitboeking op de eerste dag van de eerste open maand na het boekjaar, **toegerekend** aan het afgesloten jaar; nooit tegengeboekt | `crates/boekhoud-core/src/jaarafsluiting.rs`, `migrations/sqlite/012_jaarafsluiting.sql`, `FUNCTIONEEL-DESIGN.md` §5.7.1 |
| Vof bij afsluiten | Geen voorselectie; de gebruiker kiest één gezamenlijke rekening (V052); de jaarcyclustest gebruikt `2420` | `crates/boekhoud-app/src/tests_jaarcyclus.rs` (`jaarcyclus_vof`) |
| Waarschuwing in de UI | "Bij een vof is de verdeling per vennoot niet vastgesteld." | `apps/web/src/i18n/nl.ts` `jaarafsluiting.raWaarschuwing` |
| Memoriaal | Concepten, sjablonen en boeken via de gewone boekroute (V058) | `crates/boekhoud-app/src/memoriaal.rs`, `FUNCTIONEEL-DESIGN.md` §7.2 |
| Rekening inactief | Kan (V057); saldo en historie blijven zichtbaar | `migrations/sqlite/025_rekening_actief.sql` |
| RGS voor vennoten | RGS 3.7 kent op niveau 3 `BEivKap` ("Eigen vermogen onderneming natuurlijke personen") en `BEivKa2` t/m `BEivKa5` ("Eigen vermogen firmant 2" t/m "5"), status `geverifieerd`. Codes op niveau 4 (onderscheid kapitaal en privé) staan **niet** in `data/rgs/` | `data/rgs/rgs-taxonomie-structuur.csv` |
| Seed-rekeningen voor vennoten | **Geen** | `data/grootboekschema/*.csv` |
| Vennoten als gegeven | **Bestaat niet** (geen tabel, geen kerntype) | — |

**Belangrijk uit RA-32:** "geen bestemming of verdeling in de afsluiting … Vof: één gezamenlijke rekening
naar keuze; verdeling per vennoot valt buiten de scope (beperking)". Dit ontwerp **wijzigt de
afsluitboeking niet**. De verdeling is een aparte memoriaalboeking ná de afsluiting, net als de
bestemming bij een bv (C12). Daarmee blijft RA-32 gelden en vult MVP-1 de beperking in.

## 4. Begrippen en rekeningen

### 4.1 Begrippen

| Begrip | Betekenis in dit ontwerp |
|---|---|
| **Vennoot** | Een natuurlijke persoon (of andere partij) die in de administratie als vennoot is vastgelegd, met ingangsdatum en eventueel einddatum |
| **Kapitaalrekening** | Passiefrekening voor het eigen vermogen van één vennoot: inbreng, aandeel in het resultaat en (bij overboeking) het saldo van de privérekening |
| **Privérekening** | Passiefrekening voor de privé-opnamen (debet) en privé-stortingen (credit) van één vennoot in de loop van het jaar |
| **Verzamelrekening resultaat** | De ene eigen-vermogensrekening waarop de bestaande jaarafsluiting het resultaat boekt (RA-32). Bij een vof met vennoten is dit de bron van de verdeling |
| **Verdeelsleutel** | Per boekjaar per vennoot een percentage; samen precies 100 %. De afspraak van de vennoten, door de gebruiker ingevoerd |
| **Resultaatverdeling** | Eén memoriaalboeking: de verzamelrekening resultaat naar de kapitaalrekeningen volgens de sleutel |
| **Privé-overboeking** | Eén memoriaalboeking: per vennoot het saldo van de privérekening over het boekjaar naar de kapitaalrekening |
| **Jaarboeking** | Verzamelnaam voor resultaatverdeling en privé-overboeking; beide worden aan een boekjaar **toegerekend** |

### 4.2 Waarom kapitaal én privé apart

De privérekening laat gedurende het jaar zien wat elke vennoot opnam of stortte, zonder het
kapitaal te vertroebelen; het kapitaalverloop (§13) toont beide. Of de privérekening jaarlijks wordt
overgeboekt naar kapitaal is een keuze van de gebruiker (§6.6): het is een presentatiekeuze binnen het
eigen vermogen en verandert het totaal van het eigen vermogen niet.

### 4.3 De verzamelrekening resultaat

De bestaande afsluiting boekt naar één rekening. Bij een vof met vennoten raadt dit ontwerp een
**eigen verzamelrekening** aan (bijvoorbeeld "Resultaat boekjaar, te verdelen"), zodat de rekening na
de verdeling op nul staat en de controle "saldo na verdeling = 0" (§8.4 V-R7) zin heeft. Welke rekening
dat in de seed is, hoort bij V207 (OP-1). Een bestaande `2460` (MKB-uitbreiding, RGS `BEivOreRvh`
"Resultaat van het boekjaar") is boekhoudkundig de nauwste bestaande kandidaat, maar die is in de seed
bedoeld voor de bv (S14); dit ontwerp kiest hem **niet** zelf.

**Besloten (21-10-2026, R4-4, `docs/BESLUITEN.md` §16):** de seed levert voor een vof de verzamelrekening
**`3500` *Te verdelen resultaat*** (passief, RGS `BEivOreRvh` *Resultaat van het boekjaar*, status `te-valideren`) in
`data/grootboekschema/grootboekschema-vof.csv`. Zij komt bij het inrichten van een vof met vennoten en bij
*Meegeleverde rekeningen bijwerken* in een bestaande vof. De vof sluit het boekjaar af op deze rekening, niet op een
rekening van een vennoot (V-K6); de resultaatverdeling boekt het saldo naar de kapitaalrekeningen. Het nummer `3500` is
een productkeuze (vrij in alle drie de schema's, na de vennootrekeningen `3100`–`3420`). Of `BEivOreRvh` voor een
personenvennootschap de juiste code is, is niet in de bron vastgesteld: RGS 3.7 rij 2269 heeft voor deze code zowel de
selectiekolom *EZ/VOF* als de vervalkolom *BV* gevuld (`VOORTGANG.md` F2173); daarom blijft de status `te-valideren`.
**R4-4b (operator, 21-10-2026):** of de vof deze rekening gebruikt, is een **instelling** per administratie (*Meegeleverde
onderdelen* op de pagina Rekeningschema; standaard aan). Staat zij uit, dan voegen inrichten en bijwerken `3500` niet
toe; een al aanwezige `3500` blijft staan (er wordt niets verwijderd).

### 4.4 Rekeningnummers en RGS-codes: niet vastgesteld

Dit ontwerp legt **geen** rekeningnummers vast (G4; V207 doet dat met status `te-valideren`). Wel de
eisen waaraan elke vennootrekening voldoet (§8.2) en wat de taxonomie laat zien:

| Vennoot (volgorde) | RGS niveau 3 (geverifieerd in `data/rgs/`) | Onderscheid kapitaal / privé (niveau 4) |
|---|---|---|
| 1 | `BEivKap` | `ONBEKEND` in deze repository; voorbeeld in de dataset is `BEivKapOnd`. V207 moet de niveau-4-codes uit RGS 3.7 halen |
| 2 t/m 5 | `BEivKa2` t/m `BEivKa5` | idem (`BEivKa2Ond` enz. als voorbeeld) |
| 6 en verder | **Geen code** in RGS 3.7 op niveau 3 voor firmant 6+ (zover de dataset laat zien) | `ONBEKEND`; zie OP-2 |

Elke code begint met `BEiv`, dus de bestaande kerncontrole voor eigen vermogen (C13) geldt ongewijzigd.

## 5. Gegevensmodel

Conventies zoals in de bestaande migraties (`docs/ONTWIKKELING.md` §7): geld als `INTEGER` in
tienduizendsten (`_e4`), `STRICT`, `IF NOT EXISTS`, triggers voor onveranderlijkheid, de drie
archieftriggers uit 008 per nieuwe tenant-tabel. MySQL gebruikt `DECIMAL(18,4)` waar SQLite `_e4`
gebruikt (I1). Percentages krijgen vier decimalen en worden als geheel getal in tienduizendsten van een
procent opgeslagen (`percentage_e4`; 100 % = `1000000`).

### 5.1 `vennoot`

| Kolom | Type | Regel |
|---|---|---|
| `administratie_id` | integer | FK `administratie`; trigger: de administratie heeft `rechtsvorm = 'vof'` |
| `vennoot_id` | integer | Volgnummer per administratie, vanaf 1, aaneengesloten; verandert nooit; bepaalt de volgorde (ook voor de restregel, §7) |
| `naam` | tekst | Verplicht, 1–200 tekens na trimmen; niet uniek afgedwongen (twee vennoten kunnen dezelfde naam hebben), wel een waarschuwing |
| `ingangsdatum` | datum | Verplicht |
| `einddatum` | datum of NULL | `NULL` = nog vennoot; anders ≥ `ingangsdatum` |
| `kapitaalrekening` | tekst | FK `rekening (administratie_id, nummer)` |
| `priverekening` | tekst | FK `rekening (administratie_id, nummer)`; ≠ `kapitaalrekening` |
| `aangemaakt_door`, `tijdstip_utc` | | Zoals in `jaarafsluiting` |

Beperkingen: `PRIMARY KEY (administratie_id, vennoot_id)`; een rekening hoort bij hooguit één vennoot
en in hooguit één rol (trigger of unieke index over beide kolommen samen). **Geen DELETE** (trigger;
bewaarplicht, art. 52 AWR zoals de administratie in 001). `UPDATE` alleen van `naam` en `einddatum`;
`ingangsdatum` en de rekeningen alleen zolang de vennoot in geen vastgestelde sleutel staat (§8.1).

Bewust **geen** BSN, adres of geboortedatum: niet nodig voor de boekhouding (dataminimalisatie, AVG).

### 5.2 `verdeelsleutel` en `verdeelsleutel_regel`

`verdeelsleutel`:

| Kolom | Regel |
|---|---|
| `administratie_id`, `boekjaar` | Boekjaar zoals de kern het kent (nu het kalenderjaar; volgt V061 als het afwijkend boekjaar komt, MVP-8) |
| `versie` | 1, 2, …; een nieuwe versie ontstaat alleen bij een correctie na een geboekte verdeling (§6.7) |
| `status` | `concept` → `vastgesteld` → (optioneel) `vervangen` |
| `vastgesteld_door`, `vastgesteld_op_utc` | Gevuld bij vaststellen |

`PRIMARY KEY (administratie_id, boekjaar, versie)`; hooguit één versie per boekjaar met status
`concept` of `vastgesteld` (de rest is `vervangen`).

`verdeelsleutel_regel`: `(administratie_id, boekjaar, versie, vennoot_id, percentage_e4)` met
`CHECK (percentage_e4 BETWEEN 0 AND 1000000)`. Triggers: geen INSERT/UPDATE/DELETE van regels als de
sleutel niet `concept` is; vaststellen (`concept` → `vastgesteld`) alleen als de som van de regels
precies `1000000` is. Waarom het percentage in de database staat: de verdeling moet later te
reconstrueren zijn uit wat de gebruiker vastlegde, niet alleen uit de geboekte bedragen.

### 5.3 `vof_jaarboeking`

Eén tabel voor beide jaarboekingen, zodat de toerekening aan een boekjaar (§13) één bron heeft.

| Kolom | Regel |
|---|---|
| `administratie_id`, `boekjaar`, `soort`, `versie` | `soort IN ('resultaatverdeling', 'prive_overboeking')`; PK over de vier |
| `boeking_id` | FK `journaalpost`; `UNIQUE`; de post is geen tegenboeking |
| `status` | `geboekt` of `gecorrigeerd` |
| `correctie_boeking_id` | FK `journaalpost`; verplicht bij `gecorrigeerd`; die post storneert `boeking_id` |
| `bronrekening` | Alleen bij `resultaatverdeling`: de rekening van de jaarafsluiting van dat boekjaar (trigger) |
| `resultaat_e4` | Alleen bij `resultaatverdeling`: gelijk aan `jaarafsluiting.resultaat_e4` van dat boekjaar (trigger) |
| `sleutel_versie` | Alleen bij `resultaatverdeling`: de vastgestelde sleutel die is gebruikt |
| `restverschil_e4`, `rest_vennoot_id` | Het afrondingsverschil en wie het kreeg (§7); voor uitleg en controle |
| `gebruiker_id`, `tijdstip_utc` | |

Triggers: hooguit één rij per `(administratie_id, boekjaar, soort)` met status `geboekt`; een
`resultaatverdeling` vereist een rij in `jaarafsluiting` voor dat boekjaar **met** `boeking_id`; geen
DELETE; `UPDATE` alleen `geboekt` → `gecorrigeerd` met een correctiepost die de oorspronkelijke post
storneert. Archieftriggers zoals in 008.

### 5.4 Kerntypen (`boekhoud-core`)

Een nieuwe kernmodule (voorstel: `crates/boekhoud-core/src/vof.rs`) met zuivere functies zonder opslag:

- `Vennoot { id, naam, ingangsdatum, einddatum, kapitaalrekening, priverekening }`
- `Verdeelsleutel { boekjaar, regels: Vec<(VennootId, Decimal)> }` met `controleer(&self, vennoten,
  boekjaar) -> Result<(), VofFout>`
- `verdeel(resultaat: Decimal, sleutel) -> Result<Verdeling, VofFout>` (§7), deterministisch
- `stel_resultaatverdeling_voor(grootboek, vennoten, sleutel, boekjaar) -> Result<NieuweBoeking, VofFout>`
- `stel_prive_overboeking_voor(grootboek, vennoten, boekjaar) -> Result<Option<NieuweBoeking>, VofFout>`
- `kapitaalverloop(grootboek, vennoten, jaarboekingen, boekjaar) -> Result<Kapitaalverloop, VofFout>`

De bestaande `jaarafsluiting.rs` verandert niet. Opslag en auditregels in `boekhoud-infra` en
`boekhoud-app`, zoals bij de jaarafsluiting.

## 6. Stromen

### 6.1 Vennoot toevoegen (ook bij de start)

1. *Instellingen → Administratie → Vennoten* → **Vennoot toevoegen** (alleen bij rechtsvorm vof).
2. Naam en ingangsdatum invullen.
3. Kapitaalrekening en privérekening kiezen uit de passiefrekeningen met RGS `BEiv…`, of **Nieuwe
   rekening aanmaken**: dat opent het bestaande formulier van het rekeningschema met soort passief en
   een lege RGS-code die de gebruiker invult (geen verzonnen standaard; na V207 de voorgestelde code als
   voorinvulling met `te-valideren`).
4. Opslaan → validaties §8.1/§8.2 → rij in `vennoot` + auditregel in dezelfde transactie.
5. Inbreng van kapitaal is een gewone memoriaal- of bankboeking op de kapitaalrekening (of via de
   openingsbalans, V083). Het ontwerp voegt daarvoor **geen** eigen boekscherm toe.

### 6.2 Toetreden en uittreden in de loop van het jaar

- **Toetreden:** een vennoot met een ingangsdatum midden in het jaar wordt toegevoegd zoals §6.1. Hij
  hoort vanaf dat boekjaar in de sleutel.
- **Uittreden:** de gebruiker vult de **einddatum** in. De vennoot blijft bestaan, zijn rekeningen
  blijven actief en hij hoort nog in de sleutel van elk boekjaar waarin hij vennoot was.
- **Geen tijdsevenredigheid door de app.** Treedt een vennoot halverwege toe of uit, dan voert de
  gebruiker het percentage in dat de vennoten hebben afgesproken. De app toont bij de sleutel een
  informatieregel: "Vennoot X was in 2026 vennoot van 01-07-2026 tot en met 31-12-2026. De app rekent
  geen deel van het jaar uit; vul het percentage in dat u hebt afgesproken."
- **Na de einddatum:** boekingen op de privérekening met een datum na de einddatum geven een
  waarschuwing (niet blokkerend: afrekeningen kunnen later volgen). Een kapitaal- of privérekening van
  een uitgetreden vennoot met saldo nul kan de gebruiker inactief zetten (V057).
- **Afrekening met de uittredende vennoot** (uitbetaling van zijn kapitaal) is een gewone boeking (N5).

### 6.3 Privé-opnamen en -stortingen gedurende het jaar

Via de bestaande routes, zonder nieuwe rekenregels:

| Route | Wat |
|---|---|
| Bankmutatie verwerken | Tegenrekening = de privérekening van de vennoot |
| Memoriaal | Bijvoorbeeld privégebruik of een privé betaalde zakelijke kost |
| Kas (V109) | Contante opname |

Hulp in de UI: in de rekeningkiezer staan vennootrekeningen met de naam van de vennoot erbij
("Privé — A. de Vries"). Een sjabloon *Privé-opname vennoot* (V058) mag worden aangeboden; het bevat
alleen rekeningen en omschrijving, geen bedrag. Btw op privégebruik (rubriek 1d) valt **buiten** dit
ontwerp; die hoort bij de btw-taken en hun onderzoek.

### 6.4 Verdeelsleutel per boekjaar

1. Pagina *Vennoten*, tab **Verdeelsleutel**, kies het boekjaar.
2. De lijst toont **elke vennoot die in dat boekjaar vennoot was** (periode overlapt het boekjaar), met
   een percentageveld. Een vennoot buiten het boekjaar staat er niet in.
3. Invoer: percentage met hooguit vier decimalen (NL-notatie, `33,3333`). Onder de lijst het totaal
   met de status *Klopt* (100,0000 %) of *Wijkt af* (met het verschil), elk met icoon en tekst.
4. **Opslaan als concept** mag altijd. **Vaststellen** alleen als §8.3 slaagt; vaststellen vraagt een
   bevestiging met de tekst: "U legt de verdeelsleutel voor 2026 vast. Dit is de afspraak tussen de
   vennoten; de app controleert alleen dat het totaal 100 % is."
5. **Overnemen van vorig jaar** vult de percentages van de vastgestelde sleutel van het vorige boekjaar
   in voor de vennoten die in beide jaren voorkomen (concept; nieuwe vennoten op 0). Dit is een
   gemak, geen voorstel van de app over de inhoud.
6. Een vastgestelde sleutel zonder geboekte verdeling mag weer naar concept (*Wijzigen*), met auditregel.
   Na een geboekte verdeling kan de sleutel alleen via een correctie (§6.7) wijzigen.

### 6.5 Resultaat verdelen bij de jaarafsluiting

Volgorde in de kaart *Boekjaar afsluiten* (pagina *Perioden*) bij een vof met minstens één vennoot:

| Stap | Wat | Bestaat al? |
|---|---|---|
| 1 | Boekjaar afsluiten naar de verzamelrekening resultaat (RA-32) | Ja, ongewijzigd |
| 2 | **Resultaat verdelen over de vennoten** | Nieuw |
| 3 | **Privérekeningen overboeken naar kapitaal** (optioneel) | Nieuw |

Stap 2 in detail:

1. Voorwaarden: de jaarafsluiting van het boekjaar bestaat en heeft een afsluitboeking; er is een
   vastgestelde sleutel; er is nog geen geboekte resultaatverdeling voor dat boekjaar (§8.4).
2. **Voorstel berekenen**: de kern berekent de verdeling (§7) en toont de memoriaalregels: de
   verzamelrekening met het volledige resultaat en per vennoot de kapitaalrekening met zijn aandeel,
   het percentage, en op één regel het afrondingsverschil met uitleg. Er is nog niets geboekt.
3. Boekdatum: **dezelfde datum als de afsluitboeking** als die periode nog open is; anders de eerste dag
   van de eerste open maand daarna (zelfde regel als de afsluiting, I4). De post wordt aan het boekjaar
   **toegerekend** via `vof_jaarboeking`.
4. Omschrijving: "Verdeling resultaat boekjaar JJJJ over de vennoten (verdeelsleutel versie N)". Geen
   namen of percentages in de omschrijving (kunnen later wijzigen); die staan in de regels en in de tabel.
5. **Bevestigen en boeken**: expliciete bevestiging (zoals bij de afsluiting); de app weigert zonder
   bevestiging. Post, rij in `vof_jaarboeking` en auditregel in één transactie.

Boekingsrichting (winst `R > 0`): debet verzamelrekening `R`; credit kapitaalrekening per vennoot zijn
aandeel. Bij verlies (`R < 0`): credit verzamelrekening `|R|`; debet kapitaalrekening per vennoot zijn
aandeel. Een vennoot met aandeel € 0,00 krijgt **geen** regel. Resultaat nul of geen afsluitboeking:
"Er is geen resultaat te verdelen"; er wordt niets geboekt en er ontstaat geen rij.

De verdeling **verandert de W&V niet** (alleen balansrekeningen) en telt niet mee in de btw-aangifte
(geen btw-regels; de kern weigert btw op deze post).

### 6.6 Privérekeningen overboeken naar kapitaal (optioneel)

1. Per vennoot berekent de kern het **saldo van de privérekening over het boekjaar**: het beginsaldo
   van de privérekening plus alle mutaties met een datum in het boekjaar, **zonder** jaarboekingen die
   aan het vorige boekjaar zijn toegerekend (die vallen bij dat jaar, ook als ze in dit jaar gedateerd
   zijn). Werd het vorige jaar niet overgeboekt, dan loopt het beginsaldo mee en gaat het nu ook naar
   kapitaal.
2. Voorstel: per vennoot een regel privérekening (tegengesteld aan het saldo, zodat die op nul komt voor
   dat jaar) en kapitaalrekening (zelfde bedrag, andere kant). Vennoten met privésaldo nul krijgen geen
   regels. Alle saldi nul → "Er is niets over te boeken".
3. Boekdatum en toerekening als §6.5 punt 3; omschrijving "Overboeking privé naar kapitaal boekjaar JJJJ".
4. Bevestigen en boeken als §6.5 punt 5.
5. De stap is optioneel en per boekjaar te kiezen. Wie hem overslaat, ziet het privésaldo in het
   kapitaalverloop als aparte kolom die doorloopt.

Geen afronding: de saldi hebben al twee decimalen (anders weigert de kern, zoals `TeVeelDecimalen`).

### 6.7 Een verdeling of overboeking corrigeren

Een fout in de sleutel of een te laat gevonden boeking in een gesloten jaar (via een tegenboeking in
een open periode) kan een andere verdeling vragen.

1. *Verdeling corrigeren* bij het boekjaar (zichtbaar als er een geboekte verdeling is).
2. De app maakt een **nieuwe conceptversie** van de sleutel (kopie van de vastgestelde) en toont het
   effect: tegenboeking van de huidige verdeling + nieuwe verdeling.
3. Na vaststellen en bevestigen boekt de app in één transactie: de **tegenboeking** van de oude
   verdelingspost (in een open periode, I4), de **nieuwe** verdelingspost, de status `gecorrigeerd` met
   `correctie_boeking_id` voor de oude rij en `vervangen` voor de oude sleutel, en de auditregels.
4. Was de privé-overboeking al geboekt, dan hoeft die niet mee (onafhankelijk van de sleutel), tenzij
   de gebruiker die ook corrigeert.

De afsluitboeking zelf wordt nooit tegengeboekt (bestaande regel); alleen de jaarboekingen kunnen dat.

**Let op een gewijzigd resultaat.** Het te verdelen bedrag is het resultaat van de jaarafsluiting. Een
correctie van het resultaat van een afgesloten jaar loopt via een tegenboeking in een open periode en
valt dus in een later boekjaar; de jaarafsluiting van het oude jaar verandert niet. De verdeling volgt
daarom altijd `jaarafsluiting.resultaat`. Zie OP-7.

## 7. Berekening van de verdeling en de afrondingsregel

Invoer: resultaat `R` (exact, twee decimalen, uit de jaarafsluiting) en de vastgestelde sleutel met
percentages `p₁ … pₙ` (vier decimalen, som precies 100).

1. **Per regel afronden (I2):** `aᵢ = rond_half_up(R × pᵢ / 100)` op twee decimalen, met de bestaande
   functie `boekhoud_core::geld::rond_half_up` (een halve cent gaat van nul af, symmetrisch voor winst
   en verlies).
2. **Verschil:** `v = R − Σ aᵢ` (exact, zonder afronden op het totaal). Omdat de percentages samen
   precies 100 zijn, geldt `|v| ≤ n × € 0,005`, dus enkele centen.
3. **Restregel:** `v` gaat **volledig naar de vennoot met het hoogste percentage**; bij gelijke
   percentages naar de vennoot met het **laagste vennoot-id** (de eerst vastgelegde). Dus
   `a_rest := a_rest + v`.
4. Resultaat: `Σ aᵢ = R` exact; de memoriaalpost is in balans.

**Herkomst van deze regel.** De restregel is een **rekenkundige keuze van dit ontwerp**, geen fiscale of
wettelijke regel en geen bestaande regel uit `data/`. Hij is gekozen omdat hij I2 respecteert (afronden
per regel, nooit op het totaal), deterministisch is, en het verschil legt bij de vennoot voor wie het
relatief het kleinst is. De UI toont het verschil altijd ("Afrondingsverschil € 0,01 toegerekend aan
A. de Vries (hoogste aandeel)"). De operator bevestigt of kiest een alternatief (OP-5).

**Voorbeeld (rekenvoorbeeld, geen fiscale waarde).** `R = € 100.000,01`, drie vennoten 33,3333 % /
33,3333 % / 33,3334 %:

| Vennoot | `R × p / 100` | HALF_UP | Na restregel |
|---|---|---|---|
| 1 (33,3333 %) | 33.333,30333333 | 33.333,30 | 33.333,30 |
| 2 (33,3333 %) | 33.333,30333333 | 33.333,30 | 33.333,30 |
| 3 (33,3334 %) | 33.333,40333334 | 33.333,40 | 33.333,41 |
| **Som** | | 100.000,00 | **100.000,01** |

`v = € 0,01` gaat naar vennoot 3 (hoogste percentage). Nagerekend met Python `decimal` (`ROUND_HALF_UP`, weg van nul) op 20-10-2026.

Verlies `R = −€ 0,01`, 50 % / 50 %: `aᵢ = rond_half_up(−0,005) = −0,01` elk, som `−0,02`,
`v = +0,01` naar vennoot 1 (gelijk, laagste id) → vennoot 1: € 0,00 (geen regel), vennoot 2: −€ 0,01.

## 8. Validaties

Alle meldingen in het Nederlands, met wat er mis is, waar, en wat te doen (UI-specificatie §6).

### 8.1 Vennoot

| # | Regel | Blokkerend |
|---|---|---|
| V-V1 | Alleen bij rechtsvorm `vof` (kern, app én databasetrigger) | Ja |
| V-V2 | Naam verplicht, 1–200 tekens na trimmen | Ja |
| V-V3 | Ingangsdatum verplicht en geldig; einddatum leeg of ≥ ingangsdatum | Ja |
| V-V4 | Einddatum niet vóór het einde van een boekjaar waarvoor een **vastgestelde** sleutel deze vennoot een percentage > 0 geeft en dat boekjaar dan buiten zijn periode zou vallen | Ja: "Vennoot X heeft in de vastgestelde verdeelsleutel van 2026 een aandeel. Pas eerst de sleutel aan." |
| V-V5 | Ingangsdatum of rekeningen wijzigen kan alleen zolang de vennoot in geen vastgestelde sleutel staat en geen jaarboeking hem raakt | Ja |
| V-V6 | Twee vennoten met dezelfde naam | Nee: waarschuwing |
| V-V7 | Gearchiveerde administratie: niets wijzigen (archieftriggers) | Ja |

### 8.2 Kapitaal- en privérekening

| # | Regel | Blokkerend |
|---|---|---|
| V-K1 | De rekening bestaat, is actief en is van soort passief | Ja |
| V-K2 | De RGS-code begint met `BEiv` (C13, zelfde controle als de jaarafsluiting) | Ja |
| V-K3 | Niet `0100` | Ja |
| V-K4 | Kapitaal- en privérekening van één vennoot zijn verschillend | Ja |
| V-K5 | Een rekening hoort bij hooguit één vennoot in één rol | Ja |
| V-K6 | De rekening is niet de verzamelrekening resultaat van een bestaande jaarafsluiting | Ja (anders verdeelt de post naar zichzelf) |
| V-K7 | De rekening heeft al boekingen van vóór de ingangsdatum | Nee: waarschuwing |
| V-K8 | De RGS-code past niet bij de volgorde van de vennoot (bijv. vennoot 2 met `BEivKap`) | Nee: waarschuwing, zolang OP-2 open is |

### 8.3 Verdeelsleutel

| # | Regel | Blokkerend |
|---|---|---|
| V-S1 | Elke vennoot die in het boekjaar vennoot was, staat in de sleutel (0 % mag) | Ja bij vaststellen |
| V-S2 | Geen vennoot buiten het boekjaar in de sleutel | Ja |
| V-S3 | Elk percentage tussen 0 en 100, hooguit vier decimalen | Ja (bij invoer) |
| V-S4 | **Som precies 100,0000 %** (exact `Decimal`, geen tolerantie) | Ja bij vaststellen: "Het totaal is 99,9999 %. Het moet precies 100 % zijn; er ontbreekt 0,0001 %." |
| V-S5 | Minstens één vennoot met meer dan 0 % | Ja (volgt uit V-S4, aparte melding) |
| V-S6 | Wijzigen na een geboekte verdeling alleen via correctie (§6.7) | Ja |

### 8.4 Resultaatverdeling en privé-overboeking

| # | Regel | Blokkerend |
|---|---|---|
| V-R1 | Jaarafsluiting van het boekjaar bestaat en heeft een afsluitboeking | Ja: "Sluit eerst boekjaar 2026 af." / "Er is geen resultaat te verdelen." |
| V-R2 | Vastgestelde sleutel voor het boekjaar | Ja: "Stel eerst de verdeelsleutel voor 2026 vast." |
| V-R3 | Nog geen geboekte verdeling (anders: corrigeren, §6.7) | Ja |
| V-R4 | Elke vennoot in de sleutel met > 0 % heeft een geldige kapitaalrekening (§8.2) op het moment van boeken | Ja |
| V-R5 | Boekdatum in een open periode (I4) | Ja (de kern kiest de datum; faalt alleen als geen open maand bestaat binnen `LAATSTE_BOEKJAAR`) |
| V-R6 | Bevestiging aanwezig | Ja (I7-patroon) |
| V-R7 | Na de verdeling is het saldo van de verzamelrekening, beperkt tot dit boekjaar, nul | Nee: waarschuwing als de rekening ook andere mutaties heeft ("Op rekening X staan ook andere boekingen; controleer of dat de bedoeling is.") |
| V-R8 | Verdelingen op volgorde: een boekjaar met een afsluitboeking en vennoten zonder verdeling geeft een waarschuwing bij het verdelen van een later jaar | Nee: waarschuwing (de afsluiting zelf eist al volgorde) |
| V-R9 | Privé-overboeking: saldi met hooguit twee decimalen | Ja (inconsistent grootboek) |

## 9. Foutpaden en herstel

| Situatie | Gedrag | Herstel |
|---|---|---|
| Sleutel telt niet op tot 100 % | Vaststellen geweigerd, totaal en verschil zichtbaar; concept blijft bewaard | Percentages aanpassen |
| Vennoot zonder geldige kapitaalrekening (bijv. rekening inactief gezet) | Voorstel geweigerd met naam van de vennoot en de rekening | Rekening activeren of andere kiezen (alleen als V-V5 het toelaat; anders eerst correctie) |
| Jaarafsluiting ontbreekt | Stap 2 en 3 uitgeschakeld met uitleg en link naar stap 1 | Boekjaar afsluiten |
| Opslaan mislukt (database, schijf vol, versleuteling) | Eén transactie: post, `vof_jaarboeking` en auditregel samen of niets; melding met de oorzaak; niets half geboekt | Opnieuw proberen; geen dubbele post doordat V-R3 en de unieke index in de database gelden (idempotent herhalen) |
| Twee gebruikers tegelijk (cloud, later) | De tweede boeking botst op de unieke index `geboekt` per boekjaar en soort; melding "De verdeling is intussen al geboekt door …" | Pagina vernieuwen |
| Resultaat te groot voor exact rekenen | `BedragTeGroot`, zoals de jaarafsluiting | Melden als defect |
| Geen open periode na het boekjaar | Zoals de jaarafsluiting (`OngeldigBoekjaar`) | — |
| Herstel uit opslag: opgeslagen verdeling klopt niet met de herberekening | Bij het laden herberekent de kern de verdeling uit sleutel en resultaat en vergelijkt met de post (zoals `met_jaarafsluitingen`); bij verschil een melding `OngeldigOpgeslagen` en de administratie opent alleen-lezen voor deze stap, niet stil | Onderzoek; gemeld als defect |
| Rechtsvorm later gewijzigd van vof naar iets anders | Rechtsvorm wijzigen is nu niet ontworpen; als dat komt, blokkeert een administratie met vennoten de wijziging | OP-8 |
| AI | Geen AI in deze stroom; de rest werkt zonder model | — |

## 10. Auditlog

Elke wijziging komt in `auditlog` in dezelfde transactie, ook geweigerde pogingen
(`resultaat = 'geweigerd'` met reden), conform `docs/RECHTEN-MATRIX.md` §6 en de bestaande conventie
voor het kenmerk privé van een bankrekening (oud → nieuw in de regel).

| `entiteit` | `entiteit_id` | `bewerking` |
|---|---|---|
| `vennoot` | `<vennoot_id>` | `aanmaken`, `naam_wijzigen` (oud → nieuw), `einddatum_wijzigen` (oud → nieuw), `rekeningen_wijzigen` |
| `verdeelsleutel` | `<boekjaar>/<versie>` | `concept_bewaren`, `vaststellen`, `terug_naar_concept`, `vervangen` |
| `resultaatverdeling` | `<boekjaar>/<versie>` | `boeken`, `corrigeren` |
| `prive_overboeking` | `<boekjaar>/<versie>` | `boeken`, `corrigeren` |

De journaalposten zelf krijgen hun gewone auditregel van de boekroute. Bewaartermijn 7 jaar, niet te
wijzigen of verwijderen (bestaande triggers).

## 11. Rechten

De matrix kent geen module voor vennoten. Twee mogelijkheden; de aanbevolen variant vraagt een
besluit omdat een nieuwe module de matrix (46 → 47 modules), `Module` in de kern en
`packages/contracts` raakt (§0.9.7 van `CLAUDE.md`: rechten zijn een architectuurwijziging).

**Aanbevolen (A): nieuwe module *Boekhouding — Vennoten*.**

| Handeling | Eigenaar | Boekhouder | Verkoop | Uren | Accountant | Lezer | Auditor |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Vennoten en sleutels zien | L | L | — | — | L | L | L |
| Vennoot toevoegen/wijzigen, sleutel vastleggen en vaststellen | S | S | — | — | S | — | — |

Daarnaast, zonder nieuwe module:

| Handeling | Vereist |
|---|---|
| Nieuwe rekening aanmaken vanuit het vennootformulier | *Instellingen — Rekeningschema* S |
| Resultaatverdeling of privé-overboeking voorstellen | *Boekhouding — Perioden afsluiten* L en *Boekhouding — Vennoten* L |
| Boeken of corrigeren | *Boekhouding — Perioden afsluiten* S **én** *Boekhouding — Boeken* S (er ontstaat een post; zelfde dubbele controle als bij bankmutaties) |
| Kapitaalverloop zien | *Rapportage* L **én** *Boekhouding — Vennoten* L |

**Alternatief (B), zonder matrixwijziging:** vennoten en sleutel onder *Instellingen — Bedrijf*
(eigenaar en boekhouder S, accountant alleen L). Nadeel: de accountant kan de verdeling boeken maar de
sleutel niet vastleggen, terwijl de jaarafsluiting juist bij de accountant kan liggen.

Interface (matrix §5): zonder L bestaat de tab niet in het menu; zonder S zijn de knoppen niet zichtbaar
en staat er "Uw rol kan vennoten bekijken maar niet wijzigen."

## 12. Schermen

Alle schermen volgen de vaste indeling (UI-specificatie §3: zijbalk, bovenbalk met administratiekiezer
en `Ctrl+K`, hoofdgebied, contextzijbalk, statusbalk), de bestaande componenten en tokens
(`design/DESIGN.md`, `packages/ui`) en de toestanden van UI-specificatie §9. Er komt **geen nieuw
menu-item in de hoofdnavigatie** behalve het rapport: vennoten horen bij de administratie, de verdeling
bij de bestaande kaart *Boekjaar afsluiten*. Geen modaal venster voor het werk zelf; de bevestiging
gebruikt hetzelfde patroon als de jaarafsluiting.

### 12.1 *Instellingen → Administratie → Vennoten* (tab *Vennoten*)

Alleen zichtbaar bij rechtsvorm vof.

- **Kop:** "Vennoten" met uitleg in één zin en knop **Vennoot toevoegen** (alleen met S).
- **Tabel:** Naam · Vennoot sinds · Tot en met · Kapitaalrekening · Privérekening · Status
  (*Vennoot* / *Uitgetreden op dd-mm-jjjj*, elk met icoon en tekst).
- **Contextzijbalk:** gegevens van de geselecteerde vennoot, saldi van beide rekeningen per vandaag
  (uit de kern), historie (wie wijzigde wat), knoppen *Wijzigen* en *Uittreden vastleggen*.
- **Leeg:** "Nog geen vennoten. Leg de vennoten vast om het resultaat per vennoot te verdelen." + knop.
- **Fout:** validatiemelding bij het veld; bij laadfout een kaart met *Opnieuw proberen*.
- **Geen rechten:** alleen lezen, met de regel uit §11.

### 12.2 Tab *Verdeelsleutel*

- Boekjaarkiezer, statuspil (*Concept* / *Vastgesteld* / *Gebruikt in de verdeling*), knop
  *Overnemen van vorig jaar*.
- Tabel per vennoot: Naam · Periode in dit boekjaar · Percentage (invoerveld, rechts uitgelijnd,
  cijfers met gelijke breedte).
- Totaalregel met *Klopt* (vinkje + tekst) of *Wijkt af: nog 0,0001 % te verdelen* (driehoek + tekst).
- Informatieregel bij toe- of uittreden (§6.2).
- Knoppen *Opslaan als concept* (secundair) en *Vaststellen* (primair, uitgeschakeld met reden zolang
  V-S4 faalt).

### 12.3 Kaart *Boekjaar afsluiten* (pagina *Perioden*), uitgebreid

De bestaande kaart krijgt bij een vof een stappenweergave (wizardpatroon §5.6, maar in de pagina):
1 *Boekjaar afsluiten* (bestaand) · 2 *Resultaat verdelen* · 3 *Privé naar kapitaal (optioneel)*.

Stap 2 toont: resultaat van het boekjaar, de vastgestelde sleutel (met link naar de tab), het voorstel
als tabel (Vennoot · Percentage · Aandeel · Rekening), het afrondingsverschil met uitleg, boekdatum en
omschrijving, de regels van de memoriaalpost, en de knop *Verdeling boeken* na bevestiging. De
waarschuwing `jaarafsluiting.raWaarschuwing` wordt voor een vof met vennoten vervangen door: "Het
resultaat gaat eerst naar de verzamelrekening en wordt daarna met een aparte boeking verdeeld volgens
de verdeelsleutel die u vastlegt. De app berekent geen belasting per vennoot."

Toestanden: *sleutel ontbreekt* (uitgeschakeld met link), *klaar om te verdelen*, *geboekt* (post-id,
datum, knop *Verdeling corrigeren*), *fout bij boeken*.

### 12.4 Rapport *Kapitaalverloop vennoten*

Onder *Rapportage* (rapportpatroon §5.5), zie §13.

### 12.5 Ontwerp in Google Stitch

Prompts (één per scherm en toestand, `STITCH_POLICY.md` §4):

| Prompt | Scherm en toestand |
|---|---|
| `design/prompts/vof-01-vennoten-normaal.md` | Vennoten, normaal (drie vennoten, één uitgetreden) |
| `design/prompts/vof-02-verdeelsleutel-wijkt-af.md` | Verdeelsleutel, fouttoestand: totaal 99,9999 % |
| `design/prompts/vof-03-resultaat-verdelen-voorstel.md` | Boekjaar afsluiten stap 2, voorstel met afrondingsverschil |
| `design/prompts/vof-04-kapitaalverloop.md` | Rapport kapitaalverloop |
| `design/prompts/vof-05-vennoten-leeg.md` | Vennoten, lege toestand (prompt geschreven, niet gegenereerd) |

Stand van de generatie: zie §12.6.

### 12.6 Stand Stitch: vier schermen ontworpen, kapitaalverloop open

**Uitgevoerd op 20-10-2026** met de sleutel van de repository, in het bestaande project
`921874666250206321`, `modelId=GEMINI_3_8_FLASH`, als bewerking van het geaccepteerde scherm
`fd360e358d3e4f9c91823792392003cf` (btw-aangifte gereed), volgens `docs/STITCH-OPDRACHT-DEEPSEEK.md`.
Vier van de vijf schermen zijn bruikbaar (`ACCEPTED WITH NOTES`, `design/REVIEW.md` §36-§40):

| Scherm | Scherm-ID | Verdict |
|---|---|---|
| `vof-01` Vennoten, normaal | `97cfe15bc5cd49cb86735003e5b7f0f9` | ACCEPTED WITH NOTES |
| `vof-02` Verdeelsleutel, fout (99,9999 %) | `03d78de97eb24ce6978be0d8a7257896` | ACCEPTED WITH NOTES |
| `vof-03` Resultaat verdelen, voorstel | `887c9259b84d4c529f073b9983028085` | ACCEPTED WITH NOTES |
| `vof-04` Kapitaalverloop, normaal | `09a5669bf1ab41509d9ed9879395455b`, daarna `73b91ab620eb41ecb727c52df27d00d6` | **REJECTED** (F873) |
| `vof-05` Vennoten, leeg | `774d3f6eba554016922d31a7b98026c9` | ACCEPTED WITH NOTES |

Het budget ging van 41 naar **47 van 200** op de samengevoegde telling (5 runs en 1 herstel-edit; op de tak zelf 28 naar 34, vóór de 13 runs van mobiel fase 1). De promptbestanden zijn ongewijzigd
uitgevoerd; voor `vof-04` is één herstelprompt toegevoegd (`design/prompts/vof-04b-kapitaalverloop-herstel.txt`)
omdat het rapport negen kolommen heeft. Ook na die herstel-edit blijven "Eind privé" en "Eigen vermogen"
buiten beeld en ontbreekt het minteken bij "Privé-opnamen"; een derde poging is volgens de opdracht niet
gedaan. De rekeningnummers in de schermen zijn voorbeelden. De seed voor rechtsvormen is inmiddels gebouwd
(`data/grootboekschema/grootboekschema-vof.csv`, migratie 034, tak `mvp-rekeningen`): die gebruikt 3100/3110/3120
voor vennoot 2 enzovoort, met per vennoot een kapitaalrekening en twee privérekeningen (opnamen en stortingen).
Het ontwerp toont één "Privérekening"; bij de bouw wint de seed (F874).

*Eerdere stand (historie, 20-10-2026, vóór deze uitvoering):* in de cloudomgeving van Claude ontbrak
`STITCH_API_KEY` en de Stitch-tools hadden geen toegang tot het project ("Requested entity was not found"
bij `edit_screens`, "The caller does not have permission" bij `get_screen`); er was niets gegenereerd en het
budget bleef 28 van 200. Daarom is op verzoek van de operator een functioneel design voor DeepSeek geschreven
(besluit R2-VOF-STITCH, taak 53).

## 13. Rapport: kapitaalverloop per vennoot

Per boekjaar, per vennoot, bedragen uit de rekenkern (I5), drill-down tot de boekingen:

| Kolom | Berekening |
|---|---|
| Beginsaldo kapitaal | Saldo kapitaalrekening per de laatste dag vóór het boekjaar, **inclusief** jaarboekingen die aan het vorige boekjaar zijn toegerekend (ook als ze in dit jaar gedateerd zijn) |
| Stortingen en overige mutaties kapitaal | Mutaties op de kapitaalrekening gedateerd in het boekjaar, **zonder** jaarboekingen |
| Aandeel resultaat | De resultaatverdeling die aan dit boekjaar is toegerekend (na correcties: de geldende versie) |
| Privé-opnamen | Debetmutaties op de privérekening in het boekjaar, zonder jaarboekingen |
| Privé-stortingen | Creditmutaties op de privérekening in het boekjaar, zonder jaarboekingen |
| Overboeking privé naar kapitaal | De privé-overboeking die aan dit boekjaar is toegerekend (als die er is), met teken: negatief bij per saldo meer opnamen dan stortingen |
| Eindsaldo kapitaal | Begin + stortingen + aandeel resultaat + overboeking |
| Eindsaldo privé | Beginsaldo privé + stortingen − opnamen − overboeking (na een overboeking dus nul) |
| **Eigen vermogen vennoot** | Eindsaldo kapitaal + eindsaldo privé |

Totaalregel over de vennoten. **Aansluiting:** het totaal eigen vermogen vennoten + het saldo van de
verzamelrekening (toegerekend) = de som van deze rekeningen in de balans na alle aan het jaar
toegerekende boekingen; wijkt het af, dan toont het rapport *Sluit niet aan* met het verschil (nooit
stil verbergen). Is het boekjaar nog niet verdeeld, dan toont de kolom *Aandeel resultaat* "nog niet
verdeeld" en een regel "Resultaat boekjaar, nog te verdelen: € …".

Toerekening is dezelfde gedachte als bij de afsluitboeking (§5.7.1): de balans per 31-12 van het
boekjaar verandert niet door de jaarboekingen (die zijn later gedateerd); het kapitaalverloop toont de
verdeling wel bij het jaar waarbij zij hoort. Dit verschil wordt onder het rapport uitgelegd.

Uitvoer: scherm, CSV (`;`, UTF-8 met BOM) en PDF via de bestaande rapportroute; kop met boekjaar,
peildatum en gegenereerd-op.

## 14. Migratie, export en sync

| Onderdeel | Gevolg |
|---|---|
| Schema | Nieuwe migratie **`034_vof_vennoten.sql`** in `migrations/sqlite/` én `migrations/mysql/` (eerstvolgende vrije nummer volgens `docs/ROUTE-1.0.md` §5.5; `033_sync_client` bestaat alleen in SQLite, dus MySQL heeft na 032 direct 034: controleer bij de bouw dat de registratie in `boekhoud-infra` een gat in de MySQL-nummering accepteert). Een andere taak die eerder 034 claimt, schuift dit nummer op; nooit een bestaande migratie wijzigen (`docs/ONTWIKKELING.md` §7) |
| Inhoud migratie | Alleen nieuwe tabellen, indexen en triggers (§5); **geen** wijziging van bestaande rijen en **geen** seedrekeningen (die horen bij V207) |
| Idempotent | `IF NOT EXISTS` (SQLite); MySQL herbreefbaar zoals 025–028 (voorwaardelijk `PREPARE`), in de idempotentietest opnemen |
| Bestaande vof-administraties | Blijven werken met één gezamenlijke rekening; zonder vennoten verandert er niets. Bij een al afgesloten jaar kan de gebruiker achteraf vennoten en een sleutel vastleggen en de verdeling boeken (in een open periode) |
| Expert-review | Verplicht vóór de push: schemawijziging, nieuwe rechten (`CLAUDE.md` §0.9.7) |
| Volledige export en exit (I11) | `vennoot`, `verdeelsleutel(_regel)` en `vof_jaarboeking` komen in de volledige export (V-taak export/exit), CSV per tabel |
| Back-up | Automatisch mee (hele database) |
| Sync (CS-3) | Indeling per entiteitsklasse is nodig vóórdat sync aangaat: vennoten als stamgegevens, sleutel en jaarboeking als fiscaal relevante gegevens (geen driewegmerge, conflict-inbox). Sync is uit; open punt OP-9 |

## 15. Acceptatiecriteria en tests

### 15.1 Acceptatiecriteria

| # | Gegeven / wanneer / dan |
|---|---|
| AC1 | Gegeven een eenmanszaak of bv, dan bestaat de tab *Vennoten* niet en weigert de app en de database een vennoot |
| AC2 | Gegeven een vof, wanneer de gebruiker een vennoot met geldige rekeningen opslaat, dan staat hij in de lijst en is er één auditregel `vennoot/aanmaken` |
| AC3 | Een kapitaalrekening die geen passief of geen `BEiv`-code heeft, of `0100` is, of al bij een andere vennoot hoort, wordt geweigerd met een Nederlandse melding |
| AC4 | Een sleutel met totaal ≠ 100,0000 % kan als concept worden bewaard maar niet worden vastgesteld |
| AC5 | Een vennoot die in het boekjaar vennoot was en niet in de sleutel staat, blokkeert het vaststellen |
| AC6 | Na de jaarafsluiting en een vastgestelde sleutel boekt *Verdeling boeken* precies één memoriaalpost: verzamelrekening tegen de kapitaalrekeningen, Σ aandelen = resultaat, gedateerd op de afsluitdatum (of de eerste open maand), aan het boekjaar toegerekend |
| AC7 | Een tweede verdeling voor hetzelfde boekjaar wordt geweigerd (app én database); corrigeren geeft een tegenboeking plus een nieuwe post, en het kapitaalverloop toont alleen de geldende versie |
| AC8 | De W&V en de btw-aangifte veranderen niet door de verdeling of de privé-overboeking |
| AC9 | De privé-overboeking zet het privésaldo over het boekjaar per vennoot op nul en verhoogt/verlaagt de kapitaalrekening met hetzelfde bedrag |
| AC10 | Het kapitaalverloop sluit aan op het grootboek; een kunstmatig verschil geeft *Sluit niet aan* |
| AC11 | Zonder rechten (§11) geen knoppen; directe aanroep geweigerd met auditregel `geweigerd` |
| AC12 | Zonder bevestiging boekt de app niets |
| AC13 | Alle tekst Nederlands, bedragen `€ 1.234,56`, datums `dd-mm-jjjj` (I10) |
| AC14 | Een mislukte transactie laat geen post, geen jaarboeking en geen auditregel achter |

### 15.2 Tests

| Soort | Test | Moet falen als |
|---|---|---|
| **Property** (`proptest`, kern) | Voor willekeurige `R` (twee decimalen, positief, negatief, nul, grote waarden binnen bereik) en willekeurige sleutels met som precies 100 (1–10 vennoten, vier decimalen): **Σ aᵢ == R** exact | de restregel ontbreekt of het totaal wordt afgerond |
| Property | Elk `aᵢ` behalve de restvennoot ligt binnen € 0,005 van `R × pᵢ / 100`; de restvennoot binnen `n × € 0,005` | per regel niet HALF_UP wordt afgerond |
| Property | `verdeel(−R) == −verdeel(R)` per vennoot (symmetrie van HALF_UP weg van nul en van de restregel) | de afronding niet symmetrisch is |
| Property | 0 % → aandeel 0 en geen regel; één vennoot met 100 % → aandeel `R` | regels met € 0,00 worden aangemaakt |
| Property | Deterministisch: dezelfde invoer in een andere volgorde van regels geeft dezelfde verdeling (restvennoot op percentage en id, niet op invoervolgorde) | de rest op invoervolgorde wordt bepaald |
| Unit (kern) | Het rekenvoorbeeld uit §7 en het verliesvoorbeeld letterlijk | |
| Unit (kern) | Elke validatie V-V*, V-K*, V-S*, V-R* met een negatief geval | een validatie wordt weggelaten |
| Unit (kern) | Kapitaalverloop: toerekening van jaarboekingen aan het juiste jaar (gedateerd 1-1, toegerekend aan het jaar ervoor) | toerekening op datum in plaats van op boekjaar |
| Integratie (`boekhoud-app`, echte versleutelde database) | Uitbreiding van `jaarcyclus_vof` (`tests_jaarcyclus.rs`): twee vennoten, privé-opnamen, afsluiten, sleutel 60/40, verdelen, privé-overboeking, kapitaalverloop, proefbalans in balans | een stap ontbreekt |
| Integratie | Correctie: tegenboeking + nieuwe versie; oude status `gecorrigeerd`; tweede `geboekt` geweigerd | de unieke regel ontbreekt |
| Integratie | Rechten per rol (§11), inclusief auditregel `geweigerd` | |
| Integratie | Herstel uit opslag met een gemanipuleerde verdelingspost → `OngeldigOpgeslagen` | het laden niet controleert |
| Database (SQLite en MySQL) | Triggers: vennoot bij niet-vof, DELETE, sleutelregel na vaststellen, vaststellen met som ≠ 100, tweede `geboekt`, verdeling zonder afsluiting | een trigger ontbreekt |
| Migratie | 034 tweemaal uitvoeren verandert niets (SQLite en MySQL); bestaande administraties ongewijzigd | |
| Vitest (web) | Tab alleen bij vof; totaal en status van de sleutel; knop uitgeschakeld met reden; bedragen in NL-notatie | |
| Playwright | Volledige stroom vennoten → sleutel → afsluiten → verdelen → kapitaalverloop | |
| Toegankelijkheid | axe op de nieuwe schermen; status niet alleen met kleur | |

Mutatiecontrole na de bouw: restregel weg, som-controle weg, toerekening op datum, `≠` in V-K4 weg; elk
moet een test laten falen.

> **Correctie na dubbele controle (20-10-2026).** Alle punten hieronder zijn besloten (R2-VOF-*); zie [`BESLUITEN-FISCAAL.md`](BESLUITEN-FISCAAL.md) §15.9.
> OP-11 heeft nu een bron (art. 7A:1655 BW, DC-REK A4).

## 16. Open punten voor de operator

| # | Vraag | Aanbeveling | Waarom het ertoe doet |
|---|---|---|---|
| OP-1 | Welke rekeningen (nummers, namen, RGS niveau 4) komen in de seed voor kapitaal en privé per vennoot, en welke verzamelrekening resultaat? | Laten bepalen door V207 (MVP-3), status `te-valideren`; dit ontwerp gebruikt alleen de eisen van §8.2 | Zonder seed moet de gebruiker de rekeningen zelf aanmaken |
| OP-2 | RGS 3.7 heeft op niveau 3 codes voor vijf firmanten (`BEivKap`, `BEivKa2`–`BEivKa5`). Wat bij een zesde vennoot? | Geen harde grens; V207 onderzoekt de taxonomie; tot dan een waarschuwing (V-K8) | Verkeerde RGS-code geeft een verkeerde jaarrekening- of SBR-indeling |
| OP-3 | Eén sleutel voor winst én verlies, of een aparte verliessleutel? | Eén sleutel in de MVP | Sommige vof-contracten verdelen verlies anders |
| OP-4 | Voorafverdeling (arbeidsvergoeding, rente over kapitaal) in een latere versie? | Niet in de MVP; later als vaste bedragen per vennoot vóór de procentuele verdeling | Komt in vof-contracten voor |
| OP-5 | Restregel bij afronden: hoogste percentage, bij gelijkheid laagste vennoot-id (§7) | Akkoord geven; alternatief is de grootste-restmethode, die afwijkt van "HALF_UP per regel" (I2) | Bepaalt welke vennoot een cent meer of minder krijgt |
| OP-6 | Privé-opnamen zijn persoonlijke gegevens. Mogen lezer en auditor het kapitaalverloop zien? | Volgens §11 ja (L), zoals de balans; extra-meis later als die bestaat | AVG en de rol van de auditor (§4.2 van de matrix) |
| OP-7 | Correctie van het resultaat van een afgesloten jaar komt in een later jaar; volstaat het dat de verdeling het resultaat van de jaarafsluiting volgt? | Ja voor de MVP; de gebruiker kan de correctie in het volgende jaar verdelen | Anders zou de afsluitboeking moeten wijzigen, wat RA-32 en I4 uitsluiten |
| OP-8 | Rechtsvorm wijzigen (vof → bv) bestaat niet; moet een administratie met vennoten dat ooit kunnen? | Buiten de MVP; dan blokkeren zolang er vennoten zijn | Voorkomt verweesde vennoten |
| OP-9 | Sync-indeling (CS-3) van de nieuwe tabellen | Vennoot: stamgegevens; sleutel en jaarboeking: fiscaal, conflict-inbox | Nodig vóór sync aangaat |
| OP-10 | Rechten: nieuwe module *Boekhouding — Vennoten* (A) of onder *Instellingen — Bedrijf* (B)? | A | A raakt matrix, kern en contracten en vraagt een besluit |
| OP-11 | Moet de app waarschuwen als een vof minder dan twee vennoten heeft? | Geen regel zonder bron; eventueel later op onderzoek | Een juridische eis zonder bron mag niet worden verzonnen (G4) |

---

*Dit ontwerp beschrijft gedrag dat nog niet bestaat. Elke bewering over de bestaande code is
gecontroleerd door lezen op 20-10-2026; er zijn voor dit ontwerp geen tests, builds of runtimes
uitgevoerd.*
