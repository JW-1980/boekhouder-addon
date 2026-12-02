# Functioneel ontwerp — rechtsvorm wijzigen (opvolgende administratie met overgangsbalans)

| Veld | Waarde |
|---|---|
| Status | `DEELS GEBOUWD` (30-11-2026, pakket P8, besluit AUD-P8-2): kern (`boekhoud_core::rechtsvorm_overgang`), opslag (migratie 707, alleen SQLite), app (`rechtsvorm_wijzigen_voorstel`, `wijzig_rechtsvorm`, `opvolgingen`), Tauri-commando's en contract. De wizard van §9 is gebouwd op 30-11-2026 (RW, AUD-ONTWERP-1 en -3; `docs/naleving-2026-10-20/hertriage/notities/RW.md`). Niet gebouwd: de overdrachtsboeking en aansluiting (§8.1 stap 4–5), openstaande posten, activa en vennoten (§7), V5 en V8, en de cloudroute. Eerder: `ONTWERP` (21-10-2026); de open vragen van §14 zijn besloten in D-OV59 |
| Taak | 59 uit [`MVP-TAKENLIJST.md`](MVP-TAKENLIJST.md): rechtsvorm wijzigen (vof naar bv en terug; ook eenmanszaak naar vof of bv) |
| Grondslag | Besluit operator **R2-VOF-OP8** ([`BESLUITEN.md`](BESLUITEN.md) §14): "Wel ondersteunen"; **VOF-05** in [`BESLUITEN-FISCAAL.md`](BESLUITEN-FISCAAL.md) §15.9: productkeuze, niet fiscaal onderzocht, ontwerp nodig vóór de bouw |
| Raakvlak | [`VOF-FUNCTIONEEL-ONTWERP.md`](VOF-FUNCTIONEEL-ONTWERP.md) (vennoten, migratie 036); REK-01 t/m REK-05 (rekeningen per rechtsvorm, migratie 034); BJ-01 t/m BJ-08 (boekjaar; tak `mvp-boekjaar`, migratie 053, nog niet in `main`); `FUNCTIONEEL-DESIGN.md` §5.1 |
| Uitgangspunt | De app **adviseert niet fiscaal en rekent geen fiscale uitkomst** (MVP-1, §0.6 I5). Zij legt vast wat de gebruiker (met notaris en adviseur) heeft geregeld en zorgt dat de boekhouding daarna klopt, controleerbaar is en niets van de historie herschrijft (I3, I4) |
| Bevindingen | F2580–F2594 in §15 (rapportformat `CLAUDE.md` §8.4) |

---

## Inhoud

1. [Samenvatting en kernkeuze](#1-samenvatting-en-kernkeuze)
2. [Omvang](#2-omvang)
3. [Uitgangssituatie in de code](#3-uitgangssituatie-in-de-code)
4. [Juridisch en fiscaal kader (onderzoek)](#4-juridisch-en-fiscaal-kader-onderzoek)
5. [Kernkeuze: een opvolgende administratie](#5-kernkeuze-een-opvolgende-administratie)
6. [De datums van een overgang](#6-de-datums-van-een-overgang)
7. [Wat er per onderdeel gebeurt](#7-wat-er-per-onderdeel-gebeurt)
8. [Boekingen in voorganger en opvolger, met voorbeeld](#8-boekingen-in-voorganger-en-opvolger-met-voorbeeld)
9. [Schermflow](#9-schermflow)
10. [Validaties, blokkades en foutpaden](#10-validaties-blokkades-en-foutpaden)
11. [Wat de gebruiker zelf regelt (I7)](#11-wat-de-gebruiker-zelf-regelt-i7)
12. [Gegevensmodel, rechten, audit, export en sync](#12-gegevensmodel-rechten-audit-export-en-sync)
13. [Acceptatiecriteria en tests](#13-acceptatiecriteria-en-tests)
14. [Open vragen voor de operator](#14-open-vragen-voor-de-operator)
15. [Bevindingen F2580–F2594](#15-bevindingen-f2580f2594)

---

## 1. Samenvatting en kernkeuze

**Een rechtsvormwijziging maakt in de app een nieuwe administratie: de opvolger.** De oude administratie (de
voorganger) blijft ongewijzigd bestaan, sluit haar laatste boekjaar af en boekt haar balans over aan de opvolger. De
opvolger begint met een **overgangsbalans** die de gebruiker vaststelt (boekwaarden of andere waarden: dat bepalen de
akte en de adviseur, niet de app). Beide administraties zijn aan elkaar gekoppeld; de app toont een aansluiting
voorganger–opvolger per rekening.

Waarom geen wijziging van de rechtsvorm in de bestaande administratie (§5):

- een rechtsvormwijziging geeft volgens de overheid een **nieuw KVK-nummer en een nieuw btw-identificatienummer**, en
  voor de btw is er een **nieuwe onderneming** (§4, K1–K3, HOOG);
- een bv is een **nieuwe rechtspersoon** met een eigen administratieplicht (art. 2:10 BW); een vof kan zich niet
  "omzetten" in een bv: de onderneming wordt **ingebracht** (art. 3.65 Wet IB 2001, art. 2:204a BW; §4, K4–K6);
- historie mag niet worden herschreven (I3, I4): btw-aangiften, facturen en jaarafsluitingen van de voorganger horen bij
  de oude rechtsvorm, het oude btw-id en de oude rekeningen. In één doorlopende administratie zouden rechtsvorm,
  bedrijfsgegevens, rekeningschema en boekjaarregels een geldigheidsdatum moeten krijgen; dat is een veel grotere
  ingreep in het hele model.

De enige uitzondering is een wijziging **binnen dezelfde rechtspersoon** (eenpersoons-bv ↔ bv): die verandert alleen
een kenmerk in de app en kan in de administratie zelf (open vraag OV-7).

## 2. Omvang

### 2.1 Overgangen binnen de omvang

| # | Van → naar | Wat er juridisch gebeurt (§4) | In de app |
|---|---|---|---|
| R1 | Eenmanszaak → vof | Samenwerkingsovereenkomst; nieuw KVK-nummer en btw-id; de ondernemer brengt zijn onderneming in de vof in | Opvolger vof met vennoten; overgangsbalans |
| R2 | Eenmanszaak → bv | Inbreng in een (nieuw opgerichte) bv bij notariële akte; geruisloos of ruisend | Opvolger bv; overgangsbalans |
| R3 | Vof → bv | Inbreng van de vof-onderneming in een bv bij notariële akte | Opvolger bv; vennoten van de voorganger krijgen een einddatum |
| R4 | Bv → eenmanszaak | Overdracht van de onderneming aan de eenmanszaak; de bv wordt ontbonden óf blijft bestaan (KVK formulier 17a of 14) en inschrijving van de eenmanszaak (formulier 1) | Opvolger eenmanszaak; de voorganger blijft eventueel actief (holding) |
| R5 | Bv → vof | Overdracht van de onderneming aan een vof (geen eigen KVK-pagina gevonden; afgeleid van R4) | Opvolger vof met vennoten |
| R6 | Vof → eenmanszaak | Ontbinding van de vof (formulier 17; formulier 17A is voor een rechtspersoon) en inschrijving van de eenmanszaak (formulier 1) | Opvolger eenmanszaak |
| R7 | Eenpersoons-bv ↔ bv | Geen rechtsvormwijziging: dezelfde rechtspersoon | Kenmerk in de bestaande administratie (OV-7) |

### 2.2 Buiten de omvang

| # | Niet in deze taak | Reden |
|---|---|---|
| N1 | Een fiscale beoordeling: geruisloos of ruisend, stakingswinst, doorschuiving, terugwerkende kracht, aanmerkelijk belang | MVP-1: geen fiscale berekening; §4 laat zien dat dit adviseurswerk is |
| N2 | Nv, stichting, vereniging, cv, maatschap als bron of doel | Nv/stichting/vereniging: omzetting van een rechtspersoon (art. 2:18 BW) is een ander traject; cv en maatschap bestaan niet in de app (VOF-FO N6) |
| N3 | Een vof die blijft bestaan met bv's als vennoten (iedere vennoot brengt zijn aandeel in een eigen bv) | Geen rechtsvormwijziging van de vof: dat is uittreden en toetreden van vennoten (VOF-FO §6.2). Helptekst verwijst ernaar (OV-8) |
| N4 | Fusie, splitsing, verkoop aan een derde, overdracht van aandelen | Belastingdienst: bij overdracht van aandelen "wijzigen de rechtspersoon en de onderneming niet" (§4, K3) |
| N5 | Het berekenen van waarden voor de overgangsbalans (marktwaarde, goodwill) | De gebruiker voert waarden in uit de inbrengbeschrijving van de notaris (art. 2:204a BW) |
| N6 | Loonadministratie overzetten | De loonadministratie bestaat nog niet in de app; nieuw loonheffingennummer (§4, K2) |
| N7 | Een overgangsdatum midden in een maand | Periodemodel in hele kalendermaanden (OV-2) |

## 3. Uitgangssituatie in de code

Vastgesteld door lezen op 21-10-2026 (`origin/main` `8423141e`; tak `mvp-boekjaar` `e57baefb` voor het boekjaar). Geen
tests uitgevoerd voor dit ontwerp.

| Onderdeel | Stand | Bron |
|---|---|---|
| Rechtsvorm | Kolom `administratie.rechtsvorm` met CHECK op zeven waarden; **geen** code die haar wijzigt; alleen na archiveren is elke wijziging van de administratie geblokkeerd. Er is **geen** trigger die een wijziging van de rechtsvorm in een actieve administratie tegenhoudt (F2582) | `migrations/sqlite/001_basis.sql`, `008_archief.sql`; `crates/boekhoud-app/src/praktijk.rs` `maak_administratie` |
| Administratie verwijderen | Kan nooit (bewaarplicht) | trigger `administratie_niet_verwijderen` (001) |
| Bedrijfsgegevens | Eén rij per administratie met naam, adres, btw-id, KVK, IBAN, e-mail; zonder geldigheidsdatum | `migrations/sqlite/005_relaties_facturen.sql` `bedrijfsgegevens` |
| Rekeningen per rechtsvorm | Meegeleverd per rechtsvorm bij het inrichten (zzp, vof, MKB met bv-rijen); RGS-correcties in migratie 034 | `data/grootboekschema/*.csv`; `migrations/sqlite/034_rgs_rekeningen_rechtsvorm.sql`; REK-01 |
| Vennoten | Alleen in een administratie met rechtsvorm `vof` (trigger); nooit verwijderen; einddatum mogelijk; verdeling per kalenderjaar | `migrations/sqlite/036_vof_vennoten.sql`; `crates/boekhoud-core/src/vof.rs` |
| Boekjaar | Hele kalendermaanden, 1–24 maanden, sleutel = einddatum; grondslag `statuten` alleen rechtspersoon, `aard_onderneming` alleen eenmanszaak/vof; **een vof heeft voorlopig alleen kalenderjaren** (F2013) | tak `mvp-boekjaar`: `migrations/sqlite/053_boekjaar.sql` |
| Jaarafsluiting | Eén afsluitboeking per boekjaar, op de eerste dag van de eerste open maand na het boekjaar, toegerekend aan het afgesloten jaar | `crates/boekhoud-core/src/jaarafsluiting.rs`; FD §5.7.1 |
| Openingsbalans | Alleen als **eerste** boeking, alleen balansrekeningen, zonder btw; een saldo op debiteuren/crediteuren is **geen openstaande post** (waarschuwing V208) | `crates/boekhoud-app/src/openingsbalans.rs` |
| Vaste activa | Per activum aanschafdatum, aanschafprijs, btw bij aanschaf, herzieningssoort, `kia_uitgesloten`; geen begrip "overgenomen activum" of "inbrengwaarde" | `migrations/sqlite/017_vaste_activa.sql`; `crates/boekhoud-core/src/{vaste_activa,kia}.rs` |
| Factuurnummers | Eén aaneengesloten reeks per administratie | `migrations/sqlite/005_relaties_facturen.sql` (r. 189) |
| Archiveren | Onomkeerbaar; daarna alleen lezen en exporteren | `migrations/sqlite/008_archief.sql`; `crates/boekhoud-app/src/exit.rs` |
| Rechten | *Instellingen — Bedrijf*: eigenaar en boekhouder L,S; *Export & Exit*: eigenaar, boekhouder en accountant L,A | `data/rechten/rechtenmatrix.csv` |

## 4. Juridisch en fiscaal kader (onderzoek)

Gelezen op 21-10-2026 en dubbel gecontroleerd door een tweede agent op 21-10-2026 (bronnen opnieuw opgehaald; zie F2594). Wetteksten als XML uit de officiële BWB-repository (toestand in het pad); webpagina's van de
overheid opgehaald en geciteerd. Zekerheid volgens §15 van `BESLUITEN-FISCAAL.md`: `HOOG` = letterlijk in de bron,
`MIDDEL` = afgeleid, `LAAG` = geen bron (productkeuze), `ONBEKEND` = niet gevonden.

### 4.1 Bronnen

| ID | Bron | URL |
|---|---|---|
| W-IB26 | Wet IB 2001, toestand 2026-01-01 (art. 3.45, 3.46, 3.47, 3.63, 3.65) | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0011353/2026-01-01_1/xml/BWBR0011353_2026-01-01_1.xml |
| W-VPB26 | Wet Vpb 1969, toestand 2026-01-01 (art. 14) | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002672/2026-01-01_0/xml/BWBR0002672_2026-01-01_0.xml |
| W-OB-2026 | Wet OB 1968, toestand 2026-01-01 (art. 35a, 37d) | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002629/2026-01-01_0/xml/BWBR0002629_2026-01-01_0.xml |
| W-BW2 | BW Boek 2, toestand 2026-07-01 (art. 2:10, 2:18, 2:204, 2:204a) | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0003045/2026-07-01_0/xml/BWBR0003045_2026-07-01_0.xml |
| BD-RV | Belastingdienst, *Uw onderneming wijzigt van rechtsvorm* | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/ondernemen/onderneming_wijzigen_of_beeindigen/uw_onderneming_wijzigt_van_rechtsvorm/uw_onderneming_wijzigt_van_rechtsvorm |
| BD-BTW | Belastingdienst, *Gevolgen voor de btw* (onderneming wijzigen of beëindigen) | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/ondernemen/onderneming_wijzigen_of_beeindigen/gevolgen_voor_de_btw |
| OP-RV | Ondernemersplein (KVK), *Stappenplan rechtsvorm wijzigen* | https://ondernemersplein.overheid.nl/rechtsvorm-wijzigen/ |
| OP-EZBV | Ondernemersplein (KVK), *Uw eenmanszaak omzetten naar een bv* | https://ondernemersplein.overheid.nl/bedrijfsvoering/rechtsvormen-en-organisatie/uw-eenmanszaak-omzetten-naar-een-bv/ |
| KVK-VB | KVK, *Van vof naar bv of nv* | https://www.kvk.nl/afspraak-maken/van-vof-naar-bv-of-nv/ |
| KVK-BE | KVK, *Van bv naar eenmanszaak* | https://www.kvk.nl/afspraak-maken/van-bv-naar-eenmanszaak/ |
| KVK-EV | KVK, *Van eenmanszaak naar vof* | https://www.kvk.nl/afspraak-maken/van-eenmanszaak-naar-vof/ |
| KVK-VE | KVK, *Van vof naar eenmanszaak* | https://www.kvk.nl/afspraak-maken/van-vof-naar-eenmanszaak/ |
| BB-2025 | Beleidsbesluit 24 oktober 2025, nr. 2025-21695, Stcrt. 2025, 37092 (onderdelen 6.2 en 13) | https://zoek.officielebekendmakingen.nl/stcrt-2025-37092.pdf |
| BD-BTW-OND | Belastingdienst, *Btw bij onderneming wijzigen of beëindigen* | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-onderneming-wijzigen-of-beeindigen |
| KVK-PV | KVK, *Personenvennootschap in nieuwe jas* (bijgewerkt 26-05-2026) | https://www.kvk.nl/wetten-en-regels/personenvennoot-schap-in-nieuwe-jas/ |
| KG-2024-1 | Kennisgroep, *KG:212:2024:1 Overdracht firma-aandeel tijdens voorperiode geruisloze inbreng bv* | https://kennisgroepen.belastingdienst.nl/publicaties/kg21220241-overdracht-firma-aandeel-tijdens-voorperiode-geruisloze-inbreng-bv/ |

### 4.2 Bevindingen uit de bronnen

| # | Wat | Bron (citaat of artikel) | Zekerheid | Gevolg voor de boekhouding |
|---|---|---|---|---|
| K1 | Nieuw KVK-nummer bij elke rechtsvormwijziging | OP-RV: "Als u van rechtsvorm wijzigt, krijgt u een nieuw KVK-nummer."; KVK-VB en KVK-BE idem | HOOG | Nieuwe bedrijfsgegevens; historie houdt het oude nummer |
| K2 | Nieuw omzetbelastingnummer en btw-id; nieuw loonheffingennummer bij personeel | OP-RV: "U krijgt een nieuw omzetbelastingnummer en btw-identificatienummer."; BD-RV: "Uw bedrijf krijgt dan **in sommige gevallen** een nieuw btw-identificatienummer." | HOOG (OP-RV); de bronnen verschillen in stelligheid → app vraagt het nieuwe btw-id en waarschuwt als het gelijk is aan het oude, blokkeert niet (F2585) | Facturen van de opvolger met het nieuwe btw-id (art. 35a lid 1 c Wet OB); eigen btw-aangiften |
| K3 | Voor de btw is er een nieuwe onderneming | BD-RV: "Bij een verandering van rechtsvorm of samenwerkingsverband is er voor de btw sprake van een nieuwe onderneming." Overdracht van aandelen: "wijzigen de rechtspersoon en de onderneming niet" | HOOG | Eigen btw-tijdvakken en aangiften per administratie; de laatste aangifte van de voorganger is die over het tijdvak met de einddatum (afgeleid: MIDDEL) |
| K4 | Een rechtspersoon kan zich omzetten in een andere rechtsvorm; een vof en een eenmanszaak zijn geen rechtspersoon | W-BW2 art. 2:18 lid 1: "Een rechtspersoon kan zich … omzetten in een andere rechtsvorm" | HOOG (tekst); MIDDEL (dat vof en eenmanszaak daarom niet via 2:18 gaan) | Vof → bv en eenmanszaak → bv zijn een **inbreng** in een nieuwe rechtspersoon, geen voortzetting van dezelfde partij |
| K5 | Bij oprichting met inbreng anders dan in geld maken de oprichters een **beschrijving** met de toegekende waarde en de waarderingsmethoden, op een dag niet eerder dan zes maanden vóór de oprichting | W-BW2 art. 2:204a lid 1; art. 2:204 lid 1 c (opnemen in of hechten aan de akte) | HOOG | De overgangsbalans van een bv volgt de inbrengbeschrijving; de app vraagt de gebruiker de waarden daaruit, berekent ze niet. Art. 2:204a lid 2: bij een aanzienlijke waardedaling na de beschrijving komt er een nieuwe beschrijving; helptekst in stap 6 |
| K6 | Geruisloze omzetting in een bv: op verzoek wordt de onderneming geacht niet te zijn gestaakt, mits de oprichters "geheel of nagenoeg geheel in dezelfde verhouding gerechtigd zijn als in het vermogen van de omgezette onderneming"; de inspecteur beslist bij beschikking met voorwaarden. Tweede volzin van lid 1: niet voor art. 3.3 lid 1 b; bij lid 1 a moet de medegerechtigdheid de rechtstreekse voortzetting zijn van de onderneming | W-IB26 art. 3.65 lid 1, 3 en 4 | HOOG | Helptekst met de tweede volzin in stap 3. De app weet niet of het geruisloos of ruisend is; zij legt de keuze vast als gegeven (zonder gevolg in berekeningen) en biedt beide waarderingen aan (K7) |
| K7 | Geruisloos: "De bv gaat verder met dezelfde boekwaarden als die van uw eenmanszaak." Ruisend: "Uw bezittingen komen dus voor de marktwaarde van dat moment op de balans van de bv." Bij beide vormen: "Bij beide vormen start de bv met een nieuwe administratie of balans" | OP-EZBV | HOOG (informatiepagina, geen wet) | Overgangsbalans: standaard de boekwaarde uit de slotbalans; per post kan de gebruiker een andere waarde invoeren met bevestiging |
| K8 | Terugwerkende kracht: geruisloos per 1 januari met intentieverklaring vóór 1 oktober en oprichting tot 1 april van het volgende jaar; ruisend "met terugwerkende kracht tot 3 maanden geleden". Over de eerste maanden "geen aparte administratie bij te houden" (ruisende variant). Geleideformulier voorovereenkomst of intentieverklaring. **Beleid:** terugwerking alleen naar "de eerste dag van het op het laatste volledige boekjaar volgende boekjaar", voorovereenkomst binnen negen maanden, "Terugwerkende kracht naar een andere datum wordt niet toegestaan", niet bij een incidentele bate van € 100.000 of meer; onderdeel 13: vennootschap binnen vijftien maanden | OP-EZBV; BD-RV; BB-2025 onderdeel 13.1.2 en 13 | HOOG (informatietekst en beleid, geruisloos); `ONBEKEND` voor ruisend buiten de informatietekst | De fiscale ingangsdatum kan **vóór** de akte liggen; de app moet daarmee om kunnen gaan zonder historie te herschrijven (§6, OV-3). Is de fiscale ingangsdatum bij geruisloos geen boekjaarbegin, dan meldt stap 3 dit (melding, geen blokkade) |
| K9 | "De nieuwe bv of nv is pas juridisch ondernemer als de notariële akte is ondertekend." | BD-RV | HOOG | Tot de akte factureert de voorganger (met het oude btw-id); de opvolger boekt vanaf de akte (§6) |
| K10 | Overgang van een algemeenheid van goederen: "wordt geacht dat geen leveringen of diensten plaatsvinden en treedt … degene op wie de goederen overgaan in de plaats van de overdrager"; art. 37d bevat een ministeriële uitzondering, noemt "inbreng in een vennootschap" uitdrukkelijk en stelt als voorwaarde dat de overnemer de onderneming voortzet (tekst in stap 7); BD-BTW noemt "de omzetting van een eenmanszaak in een bv" als voorbeeld en: "Dan hoeft u niet te herzien." | W-OB-2026 art. 37d; BD-BTW | HOOG (tekst); MIDDEL (of een concrete overgang een algemeenheid is: oordeel van de adviseur) | Overgangsbalans **zonder btw** (zoals de openingsbalans). Overgenomen investeringsgoederen houden hun herzieningsgegevens (oorspronkelijke aanschafdatum en btw); de herzieningstermijn loopt door bij de opvolger (§7, F2588) |
| K11 | Doorschuiving naar een medeondernemer (eenmanszaak → vof): alleen na 36 maanden samenwerkingsverband of dienstbetrekking | W-IB26 art. 3.63 lid 1, 4, 5; lid 6 (bij ministeriële regeling kan de termijn van 36 maanden worden verkort) | HOOG (tekst); stakingswinst bij eenmanszaak → vof: BD-RV "kan tot stakingswinst leiden" | Geen gevolg voor de boekingen in de app; melding dat de fiscale afrekening buiten de app valt |
| K12 | Bedrijfsfusie tussen lichamen tegen uitreiking van aandelen: winst bij de overdracht hoeft niet in aanmerking te worden genomen; overnemer treedt in de plaats; lid 4: de winst wordt wel in aanmerking genomen als de bedrijfsfusie in overwegende mate is gericht op het ontgaan of uitstellen van belastingheffing (misbruik) | W-VPB26 art. 14 lid 1 en 4 | HOOG | Niet van toepassing op R1–R6 met een natuurlijk persoon als voorganger; bij bv → bv buiten de omvang (N4) |
| K13 | Investeringsaftrek: geen aftrek voor verplichtingen tussen "degene die voor ten minste een derde gedeelte belang heeft in een lichaam en dat lichaam" (art. 3.46 lid 1 d). Bij geruisloze omzetting: "Doordat de vennootschap in de plaats treedt van de belastingplichtige heeft de vennootschap in verband met de omzetting geen recht op investeringsaftrek voor de bedrijfsmiddelen die de vennootschap heeft verworven met de inbreng van de onderneming." | W-IB26 art. 3.46 lid 1 d; BB-2025 onderdeel 6.2 | HOOG (geruisloos, beleid); MIDDEL (toepassing van art. 3.46 lid 1 d op een ruisende inbreng in de eigen bv) | Geen KIA-indicatie voor overgenomen activa in de opvolger; melding "KIA bij een overgang: niet berekend" (F2587) |
| K14 | Desinvesteringsbijtelling bij vervreemding binnen vijf jaar na het begin van het kalenderjaar van de investering, met een drempel van € 2.900 per kalenderjaar (art. 3.47 lid 1); volgens lid 3 onderdeel a wordt onttrekken gelijkgesteld met vervreemden. Bij geruisloze omzetting naar een bv (art. 3.65): "Omdat de onderneming wordt geacht niet te zijn gestaakt, vindt geen desinvesteringsbijtelling plaats in verband met de geruisloze omzetting." en "Een verplichting tot desinvesteringsbijtelling gaat over op de vennootschap evenals het recht op de bij de inbrenger nog niet in aanmerking genomen investeringsaftrek." | W-IB26 art. 3.47 lid 1–3; BB-2025 onderdeel 6.2 | HOOG (tekst en beleid, geruisloos); `ONBEKEND` voor ruisende inbreng en voor R1, R4, R5 en R6 | Geruisloos naar een bv: de voorganger berekent geen bijtelling bij de omzetting; de verplichting gaat over op de bv, dus de opvolger neemt de oorspronkelijke investeringsgegevens en de KIA-grondslag over (§12). Ruisend en R1, R4–R6: `ONBEKEND`, melding *Hulp nodig* met bron (F2590) |
| K15 | Factuurnummer: "een opeenvolgend nummer, met één of meer reeksen" en het btw-id waaronder de ondernemer presteerde | W-OB-2026 art. 35a lid 1 b en c | HOOG | Opvolger krijgt een eigen reeks; de voorganger factureert niet meer na de einddatum |
| K16 | Administratie- en bewaarplicht van het bestuur van een rechtspersoon, zeven jaar | W-BW2 art. 2:10 lid 1 en 3; art. 52 AWR (al in `CLAUDE.md` §3.1) | HOOG | Beide administraties blijven bestaan en leesbaar; de voorganger wordt pas na afwikkeling gearchiveerd, nooit verwijderd |
| K17 | Bv → eenmanszaak: bv ontbinden (formulier 17a) **of** laten bestaan (formulier 14); de formulieren melden "de overdracht van de onderneming aan de eenmanszaak"; de eenmanszaak schrijft zich in met formulier 1 | KVK-BE | HOOG | De voorganger hoeft niet te stoppen: optie "voorganger blijft actief" (bijvoorbeeld als holding) |
| K18 | Eenmanszaak → vof: "Schrijf je eenmanszaak niet apart uit" (bestaande contracten kunnen dan worden stopgezet) | KVK-EV | HOOG | Helptekst in stap 1; geen gevolg voor de boekingen |
| K19 | Wet modernisering personenvennootschappen: status "nog in voorbereiding, niet in werking" (bijgewerkt 26-05-2026); Wetgevingskalender WGK007901. De vof wordt in het voorstel een "openbare vennootschap (ov)" | KVK-PV | HOOG (status op de bronpagina); peildatum 21-10-2026 | Nu geen gevolg voor dit ontwerp. Treedt de wet in werking en krijgt de ov rechtspersoonlijkheid, dan verandert het kader van R1, R3, R5 en R6; peildatum vóór de bouw opnieuw controleren (F2586) |
| K20 | KOR en kasstelsel bij een overname: tegenstrijdige teksten. Belastingdienst btw: "Neemt u een onderneming over? Dan neemt u ook de fiscale rechten en plichten over." en de overnemer is gebonden aan afspraken "Bijvoorbeeld over het toepassen van kasstelsel of factuurstelsel". Tegenover de pagina over rechtsvorm: "voor de btw sprake van een nieuwe onderneming" (K3) | BD-BTW-OND; BD-RV | HOOG (beide teksten letterlijk); de spanning ertussen is niet opgelost: `ONBEKEND` welke geldt per geval | Standaard: de gebruiker stelt KOR, kasstelsel en btw-vlaggen opnieuw in; de melding citeert beide teksten. Openstaande posten bij kasstelsel blijven `ONBEKEND` (F2592) |

**Niet gevonden of niet gelezen (`ONBEKEND`):** de btw-gevolgen van het kasstelsel voor openstaande posten bij een
overgang (F2592); welke van de twee teksten in K20 geldt voor KOR en kasstelsel; de desinvesteringsbijtelling bij ruisende inbreng en bij R1, R4–R6 (K14); de voorwaarden van de
standaardbeschikking bij art. 3.65 (ministeriële regeling); de inhoud van KG:212:2024:1.

## 5. Kernkeuze: een opvolgende administratie

| Variant | Beschrijving | Oordeel |
|---|---|---|
| **A (gekozen)** Opvolger | Nieuwe administratie met de nieuwe rechtsvorm, eigen bedrijfsgegevens, eigen rekeningschema, boekjaren, btw-tijdvakken en nummerreeksen; gekoppeld aan de voorganger; overgangsbalans als eerste boeking | Sluit aan op de bronnen (K1–K5, K9, K16; ook de bronnen noemen bij beide vormen een nieuwe administratie of balans, K7) en op het bestaande model: één rechtsvorm, één btw-id en één rekeningschema per administratie. Niets in de historie verandert (I3, I4). Bestaande functies blijven bruikbaar: openingsbalans, inrichten per rechtsvorm, jaarafsluiting, archiveren, export |
| B Doorlopen | De rechtsvorm in de bestaande administratie wijzigen, met een geldigheidsdatum | Verworpen. Vraagt een geldigheidsdatum op rechtsvorm, bedrijfsgegevens (btw-id op facturen, ICP-opgaaf), boekjaargrondslag (053 koppelt `statuten`/`aard_onderneming` aan de rechtsvorm), vennoten (036 eist rechtsvorm `vof`) en rekeningschema. Btw-aangiften en jaarafsluitingen van twee ondernemers in één administratie. Grote kans op stille fouten; strijdig met "voor de btw een nieuwe onderneming" (K3) |
| C Kopie | De hele administratie kopiëren en daarin de rechtsvorm wijzigen | Verworpen. Dubbele historie in twee administraties; dubbele aangiften mogelijk |

Gevolg: de rechtsvorm van een bestaande administratie verandert nooit (behalve R7). Dat hoort de database af te dwingen
(OV-12, F2582).

## 6. De datums van een overgang

| Datum | Betekenis | Regel |
|---|---|---|
| **Overgangsdatum** | Eerste dag waarop de opvolger boekt (facturen, bank, inkoop). Dag na de einddatum van de voorganger | Verplicht. In de eerste versie altijd de **eerste dag van een maand** (OV-2): perioden en boekjaren zijn hele kalendermaanden (BJ-02, 053) |
| **Einddatum voorganger** | Laatste dag waarop de voorganger als ondernemer boekt | = overgangsdatum − 1 dag |
| **Datum akte / inschrijving** | Datum van de notariële akte (bv) of van de overeenkomst en KVK-inschrijving (vof, eenmanszaak) | Vastgelegd als gegeven; waarschuwing als de overgangsdatum ervóór ligt zonder fiscale terugwerkende kracht (K9) |
| **Fiscale ingangsdatum** (optioneel) | Datum waarop de overgang met terugwerkende kracht fiscaal ingaat (K8) | Alleen een gegeven; de app rekent er niet mee. Bij geruisloos is terugwerking alleen mogelijk naar de eerste dag van het boekjaar volgend op het laatste volledige boekjaar (BB-2025 13.1.2, K8); ligt de datum elders, dan geeft stap 3 een melding (geen blokkade). Ligt zij vóór de overgangsdatum, dan meldt de app dat de resultaten tussen die datum en de overgangsdatum in de voorganger staan en dat de verwerking ervan (bijvoorbeeld via een rekening-courant) door de gebruiker en de adviseur wordt geboekt (OV-3). De app toont als hulpmiddel het resultaat van de voorganger over die maanden uit de proefbalans (rekenkern, geen fiscale berekening) |

Waarom de voorperiode in de voorganger blijft (OV-3, aanbevolen): in de voorperiode bestaat de opvolger juridisch nog
niet als ondernemer (K9); facturen zijn uitgereikt met het oude btw-id en de btw-aangiften zijn onder het oude nummer
gedaan. Die boekingen horen dus bij de voorganger. Een opvolger die met terugwerkende kracht begint, zou ze moeten
kopiëren of verplaatsen: verplaatsen kan niet (I4), kopiëren geeft dubbele boekingen en dubbele btw.

## 7. Wat er per onderdeel gebeurt

| Onderdeel | Voorganger | Opvolger | Grondslag |
|---|---|---|---|
| **Rechtsvorm** | Ongewijzigd | De nieuwe rechtsvorm bij het aanmaken | §5 |
| **Bedrijfsgegevens** | Ongewijzigd (historie, oude facturen) | Nieuw: naam, adres, KVK, btw-id, IBAN, e-mail. Voorgevuld uit de voorganger, behalve KVK en btw-id (leeg, K1–K2) | K1, K2, K15 |
| **Vennoten** (voorganger vof) | Elke vennoot zonder einddatum krijgt einddatum = einddatum voorganger (bevestiging); niets wordt verwijderd (036) | Bij een vof als opvolger (R1, R5): vennoten worden ingevoerd; bij R1 is de eenmanszaakhouder voorgevuld als vennoot 1 (naam uit de bedrijfsgegevens, wijzigbaar). Geen automatische overname van vennoten van vof naar vof | VOF-FO §6.1–§6.2 |
| **Verdeelsleutel** | De sleutel van het laatste (afgekorte) boekjaar wordt gebruikt voor de laatste verdeling; geen nieuwe | Een vof-opvolger legt een eigen sleutel per boekjaar vast; niets wordt overgenomen (de afspraak is een nieuwe overeenkomst) | VOF-01, VOF-FO §6.4 |
| **Kapitaal- en privérekeningen** | Laatste verdeling en privé-overboeking (VOF-FO §6.5–§6.6), daarna de overdrachtsboeking (§8) die elke kapitaalrekening op nul zet tegen "Inbreng in opvolger" per vennoot | Vof: kapitaalrekening per vennoot gecrediteerd met diens inbreng volgens de overeenkomst (invoer, niet berekend). Bv: aandelenkapitaal en agio volgens de akte (invoer). Eenmanszaak: kapitaal `3000` | REK-01, REK-02; K5 |
| **Eigen vermogen** | Na de overdrachtsboeking nul (behalve als de voorganger blijft bestaan, K17) | Volgt uit de overgangsbalans: som activa − som schulden = ingebracht vermogen; de app controleert dat de overgangsbalans sluit, het verschil moet op een vermogensrekening staan die de gebruiker kiest | I5 |
| **Rekeningschema** | Ongewijzigd; rekeningen die na de overgang niet meer gebruikt worden, blijven staan (historie) | Ingericht met de meegeleverde rekeningen van de **nieuwe** rechtsvorm (REK-01: zzp, vof, MKB met bv-rijen). Eigen rekeningen van de voorganger kunnen worden meegenomen (keuze per rekening, zelfde nummer en RGS-code); rekeningen die volgens REK-01 bij de oude rechtsvorm horen (privé `3010`/`3020`, vennootrekeningen, rekening-courant DGA `1240`/`2300`) worden **niet** voorgesteld als zij niet bij de nieuwe passen. RGS-codes worden nooit verzonnen; tussenrekeningen (§8) zonder vastgestelde code laten de gebruiker de code kiezen (OV-13) | REK-01; G4 |
| **Boekjaar** | Laatste boekjaar eindigt op de einddatum (afgekort boekjaar, OV-4); jaarafsluiting zoals altijd (RA-32) | Eerste boekjaar begint op de overgangsdatum; lengte 1–24 maanden (BJ-03); bv: grondslag statuten (BJ-01); vof: kalenderjaar (053), dus een eerste boekjaar van de overgangsdatum t/m 31 december | BJ-01, BJ-03, BJ-06 |
| **Btw-tijdvakken en -aangiften** | Laatste aangifte over het tijdvak met de einddatum; de app markeert dat tijdvak als "laatste aangifte voorganger" (met de herzienings- en 1d-markering van BJ-05/BJ-08 als het boekjaar daar eindigt). Suppleties over eerdere tijdvakken blijven in de voorganger mogelijk | Eigen tijdvak: verplicht gekozen door de gebruiker (F70: nooit afgeleid); eerste tijdvak = het tijdvak met de overgangsdatum | K3; BJ-04 |
| **KOR, kasstelsel, btw-vlaggen** | Ongewijzigd | **Niet** overgenomen: de gebruiker stelt ze opnieuw in. De melding citeert beide teksten (K20): Belastingdienst btw "Neemt u een onderneming over? Dan neemt u ook de fiscale rechten en plichten over." (gebonden aan afspraken "Bijvoorbeeld over het toepassen van kasstelsel of factuurstelsel") tegenover "voor de btw sprake van een nieuwe onderneming" (K3). Welke geldt, is `ONBEKEND`; de adviseur beslist | K3, K20; G4 |
| **Openstaande posten** | Op de einddatum worden openstaande debiteuren- en crediteurenposten die overgaan, afgeboekt naar "Overgedragen aan opvolger" (nieuwe aflettersoort *overgedragen*, geen betaling) | Elke overgedragen post wordt een **overgenomen post** (bedrag incl. btw, oorspronkelijk factuurnummer en -datum, btw-id van de voorganger, vervaldatum) zonder btw-regel; betalingen worden er in de opvolger op afgeletterd. Bij kasstelsel in de voorganger: melding *Hulp nodig*, btw-gevolg `ONBEKEND` (OV-9) | K10; V208; OV-5 |
| **Vaste activa** | Elk overgaand activum krijgt *afgestoten op* = einddatum met afstootsoort **overgang** (geen verkoopboeking, geen boekresultaat, geen herzieningsvoorstel; bij geruisloze omzetting naar een bv geen desinvesteringsbijtelling, K14; bij ruisende inbreng en R1, R4–R6 `ONBEKEND` met *Hulp nodig*) | Elk activum wordt overgenomen met de **oorspronkelijke** aanschafdatum, aanschafprijs en btw bij aanschaf (voor de herziening, K10) en een aparte **inbrengwaarde** en inbrengdatum (grondslag van de afschrijving in de opvolger). Bij geruisloos naar een bv gaat een verplichting tot desinvesteringsbijtelling over op de bv (K14): de opvolger neemt de oorspronkelijke investeringsgegevens en de KIA-grondslag over, ook het recht op de nog niet in aanmerking genomen investeringsaftrek (drempel € 2.900 per kalenderjaar, art. 3.47 lid 1 en lid 3 a: onttrekken is vervreemden). KIA: geen eigen indicatie voor de bv zelf voor overgenomen activa (K13). Restlooptijd: voorgesteld = oorspronkelijke looptijd − verstreken maanden; wijzigbaar | K10, K13, K14; F2587, F2588 |
| **Nummerreeksen** | Na de einddatum geen nieuwe facturen, offertes of creditnota's | Eigen reeksen vanaf het begin; het formaat (voorvoegsel) mag worden overgenomen; de app waarschuwt als het eerste nummer van de opvolger gelijk is aan een nummer van de voorganger met hetzelfde voorvoegsel | K15 |
| **Relaties, artikelen, sjablonen, huisstijl** | Ongewijzigd | Kopie op verzoek (stamgegevens, geen fiscale historie); VIES-controles worden niet gekopieerd (die horen bij de controle-datum en de relatie in de voorganger) | — |
| **Bank** | Afschriften na de einddatum worden geweigerd met de melding "Deze mutaties horen bij de opvolger". Dezelfde IBAN mag in beide administraties staan (de bank wijzigt soms alleen de naam, OP-RV) | Bankrekening vastgelegd; dubbelinvoerregel per administratie; bij gelijke IBAN eerst mutaties vanaf de overgangsdatum | OP-RV |
| **Concepten en scaninbox** | Moeten vóór het afsluiten leeg zijn of bewust worden weggegooid | — | I6 |
| **Gebruikers en rollen** | Ongewijzigd | Toewijzingen worden voorgesteld als kopie; de eigenaar bevestigt per gebruiker | RECHTEN-MATRIX |
| **Audit en bewaarplicht** | Auditregels blijven; de voorganger wordt pas gearchiveerd als de gebruiker dat kiest (na de laatste aangifte en de jaarafsluiting); nooit verwijderd | Eigen auditlog; de koppeling met de voorganger is een onveranderlijk gegeven | K16; §3.1 |
| **Export en exit** | Volledige export blijft; bevat de koppeling naar de opvolger | Idem, met de koppeling naar de voorganger | I11 |

## 8. Boekingen in voorganger en opvolger, met voorbeeld

### 8.1 Volgorde

1. **Voorganger, tot de einddatum:** de gebruiker boekt alles af wat nog bij de voorganger hoort (laatste facturen,
   inkoop, bank, afschrijvingen t/m de einddatum).
2. **Opvolger aanmaken** (wizard §9) met een **voorlopige overgangsbalans** uit de proefbalans van de voorganger per de
   einddatum. De overgangsbalans is de eerste boeking van de opvolger (zoals de openingsbalans, V203). Vanaf dat moment
   kan de opvolger boeken.
3. **Voorganger afronden:** laatste btw-aangifte vastleggen (de gebruiker dient zelf in, I7), maanden t/m de einddatum
   afsluiten, jaarafsluiting van het (afgekorte) laatste boekjaar, bij een vof de verdeling en eventueel de
   privé-overboeking (VOF-FO §6.5–§6.6).
4. **Overdrachtsboeking in de voorganger**, gedateerd op de overgangsdatum (na het boekjaar, zoals de afsluitboeking):
   elke overgaande balanspost naar nul tegen *Inbreng in opvolger* (vof: per vennoot op zijn kapitaalrekening; eenmanszaak:
   kapitaal; bv als voorganger: een vordering of verrekening op de opvolger, invoer door de gebruiker). Posten die
   achterblijven (bijvoorbeeld de btw-schuld van de laatste aangifte), blijven staan.
5. **Aansluiting:** per rekening vergelijkt de app de overdrachtsboeking van de voorganger met de overgangsbalans plus
   eventuele *correcties overgangsbalans* in de opvolger. Een verschil is zichtbaar en houdt de status van de overgang op
   *Niet aangesloten*; een correctie is een gewone memoriaalboeking in een open periode van de opvolger (I4), nooit een
   wijziging van de overgangsbalans (OV-6).
6. **Waardering anders dan de boekwaarde** (ruisende inbreng, K7): de gebruiker voert per post de waarde uit de
   inbrengbeschrijving in; het verschil met de boekwaarde komt in de opvolger op een vermogensrekening (bijvoorbeeld agio)
   die de gebruiker kiest. In de voorganger verandert niets (de overdracht gaat tegen boekwaarde; de herwaardering bestaat
   alleen in de opvolger). De app noemt geen stakingswinst en berekent er niets voor (N1).

### 8.2 Voorbeeld vof → bv (bedragen fictief, alleen ter illustratie)

Vof met vennoten A en B, winstsleutel 60/40, overgangsdatum 1-4-2027, inbreng tegen boekwaarde, alle posten gaan over.

Proefbalans voorganger per 31-3-2027 vóór de jaarafsluiting:

| Rekening | Debet | Credit |
|---|---:|---:|
| Inventaris (boekwaarde) | 10.000,00 | |
| Debiteuren (twee openstaande posten) | 5.000,00 | |
| Bank | 8.000,00 | |
| Crediteuren | | 3.000,00 |
| Af te dragen btw (aangifte 1e kwartaal) | | 1.200,00 |
| Kapitaal A | | 9.000,00 |
| Kapitaal B | | 6.000,00 |
| Resultaat 1-1 t/m 31-3 | | 3.800,00 |
| **Totaal** | **23.000,00** | **23.000,00** |

Jaarafsluiting van het afgekorte boekjaar en verdeling (60/40, HALF_UP per regel, I2): A 2.280,00, B 1.520,00. Kapitaal A
11.280,00, B 7.520,00; samen 18.800,00 = 23.000,00 − 4.200,00.

Overdrachtsboeking voorganger op 1-4-2027: credit inventaris 10.000,00, debiteuren 5.000,00 (twee posten *overgedragen*),
bank 8.000,00; debet crediteuren 3.000,00, af te dragen btw 1.200,00; debet kapitaal A 11.280,00 en kapitaal B 7.520,00.
Daarna is elke rekening nul.

Overgangsbalans opvolger (bv) per 1-4-2027, zonder btw: debet inventaris 10.000,00 (activum overgenomen met de oorspronkelijke
aanschafgegevens), debiteuren 5.000,00 als twee overgenomen posten, bank 8.000,00; credit crediteuren 3.000,00,
*af te dragen btw voorganger* 1.200,00 (een eigen rekening, niet de btw-rekening van de bv: dit bedrag hoort in de
aangifte van de voorganger), aandelenkapitaal en agio samen 18.800,00 in de verhouding uit de akte (invoer). In balans:
23.000,00 = 23.000,00.

### 8.3 Controles van de rekenkern

- Overgangsbalans: debet = credit; alleen balansrekeningen; geen btw-regel; elke overgenomen post en elk activum telt
  precies op tot het saldo van zijn rekening.
- Overdrachtsboeking: na boeken is elke overgaande rekening nul; vof: per vennoot debet = saldo kapitaalrekening na de
  laatste verdeling.
- Aansluiting: per rekening |voorganger-overdracht| = overgangsbalans + correcties, behalve rekeningen waarvoor de
  gebruiker een andere waarde vastlegde (verschil verklaard door die invoer).

## 9. Schermflow

Plaats: *Instellingen → Bedrijf → Rechtsvorm wijzigen* in de voorganger. Ontwerp in Google Stitch vóór de bouw
(STITCH-1); er is nog geen ontwerp en geen prompt (F2591), dus hieronder alleen de stappen, geen layout.

| Stap | Inhoud | Weigeren of waarschuwen |
|---|---|---|
| 1 Uitleg | Wat de app doet (nieuwe administratie, overgangsbalans) en niet doet (geen fiscaal advies). Checklist "Dit regelt u zelf" (§11) met links naar KVK en Belastingdienst | — |
| 2 Nieuwe rechtsvorm | Keuze uit de overgangen R1–R6 die passen bij de huidige rechtsvorm; R7 apart (OV-7) | Niet-ondersteunde overgang: knop uit met reden |
| 3 Datums | Overgangsdatum (eerste van een maand), datum akte of inschrijving, optioneel fiscale ingangsdatum, keuze "geruisloos / ruisend / onbekend" (alleen vastgelegd) | Overgangsdatum in een afgesloten maand van de voorganger: geweigerd (I4). Voorganger heeft boekingen na de einddatum: geweigerd met lijst. Fiscale ingangsdatum vóór de overgangsdatum: melding §6. Geruisloos en fiscale ingangsdatum geen boekjaarbegin: melding (geen blokkade) met de tekst van K8 (BB-2025 13.1.2). Helptekst: tweede volzin art. 3.65 lid 1 (K6) |
| 4 Gegevens opvolger | Naam, adres, KVK, btw-id, IBAN, btw-tijdvak (verplicht), boekjaar (BJ-01), rekeningschema (meegeleverd + keuze eigen rekeningen) | Btw-id gelijk aan dat van de voorganger: waarschuwing (K2, F2585). KVK gelijk: waarschuwing |
| 5 Vennoten | Vof-voorganger: einddatum voor elke vennoot (bevestigen). Vof-opvolger: vennoten invoeren (R1: voorgevuld) | Meer dan vijf: VOF-04 |
| 6 Overgangsbalans | Per balansrekening het saldo per de einddatum, keuze *gaat over / blijft achter*, waarde (standaard boekwaarde; andere waarde met bevestiging en reden "volgens inbrengbeschrijving"); per openstaande post en per activum dezelfde keuze; tegenrekeningen eigen vermogen opvolger. Helptekst: bij een aanzienlijke waardedaling na de inbrengbeschrijving is een nieuwe beschrijving nodig (art. 2:204a lid 2 BW) | Niet in balans: opslaan als concept kan, aanmaken niet. Kasstelsel met overgaande posten: *Hulp nodig* (OV-9) |
| 7 Overzicht en bevestigen | Samenvatting van wat er wordt aangemaakt en wat er in de voorganger nog moet gebeuren (§8.1 stap 3–4); bevestiging met de tekst "Ik heb de overgang juridisch geregeld of ga dat doen; de app adviseert niet over de fiscale gevolgen." Helptekst: art. 37d Wet OB (geen levering bij overgang van een algemeenheid, ministeriële uitzondering, "inbreng in een vennootschap" uitdrukkelijk genoemd) vraagt dat de overnemer de onderneming voortzet | Tweede factor als die aan staat |
| Na afloop | De opvolger opent; in de voorganger een taak in het meldingscentrum: "Rond de voorganger af: laatste aangifte, afsluiten, overdrachtsboeking". Kaart *Overgang* in beide administraties met de status *Opvolger aangemaakt → Voorganger afgesloten → Aangesloten* | — |

Uitvoering van stap 7 in **één transactie** per database: opvolger aanmaken, inrichten, overgangsbalans boeken, koppeling
en auditregels. Mislukt iets, dan wordt niets aangemaakt (Chapter 5).

## 10. Validaties, blokkades en foutpaden

| # | Situatie | Gedrag |
|---|---|---|
| V1 | Overgangsdatum in of vóór een afgesloten maand van de voorganger | Geweigerd: "De maand … is afgesloten. Kies een overgangsdatum na de laatste afgesloten maand." (I4) |
| V2 | Voorganger heeft boekingen, facturen of bankmutaties na de einddatum | Geweigerd met een lijst; geen verplaatsing (I4). De gebruiker corrigeert met een tegenboeking in de voorganger en boekt opnieuw in de opvolger |
| V3 | Voorganger is gearchiveerd | Geweigerd: archiveren is onomkeerbaar (008) |
| V4 | Voorganger heeft al een opvolger | Geweigerd, tenzij die koppeling is ingetrokken (OV-11) |
| V5 | Concepten, scaninbox of onverwerkte bankregels in de voorganger | Waarschuwing met lijst; aanmaken mag, afsluiten van de voorganger pas als ze leeg zijn |
| V6 | Overgangsbalans niet in balans of met resultaatrekeningen | Aanmaken geweigerd; opslaan als concept mag |
| V7 | Andere waarde dan boekwaarde zonder bevestiging | Geweigerd |
| V8 | Boeken in de voorganger na de einddatum (factuur, inkoop, bank, kas) | Geweigerd met "Deze administratie is opgevolgd per …; boek dit in …". Toegestaan: memoriaal in een open periode na de einddatum als correctie (met waarschuwing "verreken met de opvolger"), de afsluitboeking, de vof-verdeling en de overdrachtsboeking, suppleties |
| V9 | Overdrachtsboeking vóór de jaarafsluiting van het laatste boekjaar (vof) | Geweigerd: eerst verdelen (VOF-FO §6.5) |
| V10 | Opvolger boekt vóór de overgangsdatum | Geweigerd: de overgangsbalans is de eerste boeking (V203) |
| V11 | Opslagfout tijdens stap 7 | Alles teruggedraaid; melding met wat er niet is aangemaakt; voorganger ongewijzigd |
| V12 | Gebruiker zonder recht | Geweigerd en vastgelegd in de audit (zoals elke toegangsweigering) |

## 11. Wat de gebruiker zelf regelt (I7)

De app verstuurt niets en meldt niets aan derden. De checklist in stap 1 (afvinken is niet verplicht en heeft geen
gevolg in de boekhouding):

- notariële akte van oprichting en inbreng met inbrengbeschrijving (bv; art. 2:204a BW) of een vof-overeenkomst;
- inschrijving bij de KVK (bij een bv doet de notaris dat meestal; bij eenmanszaak en vof de ondernemer zelf; OP-RV);
- bij de Belastingdienst: verzoek geruisloze omzetting of intentieverklaring met terugwerkende kracht (BD-RV, OP-EZBV);
  btw-id en tijdvak ontvangen; laatste aangifte van de voorganger;
- het nieuwe btw-id doorgeven aan zakenpartners en EU-leveranciers (BD-RV, OP-RV);
- bank (naam van de rekening), contracten, verzekeringen, vergunningen op de nieuwe naam (OP-RV);
- bij een overname van de onderneming door een eenmanszaak (R4): bezoekadres en minimaal één bedrijfsactiviteit moeten gelijk blijven (KVK-BE); de eenmanszaak schrijft zich in met formulier 1;
- bij R6: de vof ontbinden met formulier 17 (formulier 17A is voor een rechtspersoon);
- loonheffingen bij personeel (nieuw loonheffingennummer, OP-RV; geen loonadministratie in de app).

## 12. Gegevensmodel, rechten, audit, export en sync

**Schemawijziging** (expert-review `CLAUDE.md` §0.9.7 vóór de bouw; migratienummer het eerstvolgende vrije bij de bouw):

| Tabel of kolom | Inhoud |
|---|---|
| `administratie_opvolging` | Voorganger, opvolger, overgang (R1–R6), overgangsdatum, datum akte, fiscale ingangsdatum, keuze geruisloos/ruisend/onbekend, status, gebruiker, tijdstip. Append-only; intrekken alleen als nieuwe regel (OV-11). Hooguit één geldende opvolging per voorganger |
| Trigger op `administratie.rechtsvorm` | Weigert elke wijziging, behalve eenpersoons-bv ↔ bv als OV-7 = ja (F2582) |
| Boeken na de einddatum | Triggers of app-controles volgens V8 |
| Overgenomen post | Openstaande post met herkomst (voorganger, factuurnummer, datum, btw-id) zonder btw-regel; aflettersoort *overgedragen* in de voorganger |
| `activum` | Afstootsoort *overgang*; in de opvolger herkomst, inbrengwaarde en inbrengdatum naast de oorspronkelijke aanschafgegevens, de oorspronkelijke investeringsgegevens (kalenderjaar en bedrag van de investering) en de KIA-grondslag, zodat een verplichting tot desinvesteringsbijtelling bij geruisloze omzetting kan overgaan (K14) |
| Boekjaar | Afgekort laatste boekjaar, ook voor een vof (OV-4; raakt 053 en de verdeling per kalenderjaar in 036, F2584) |

**Rechten:** module *Instellingen — Bedrijf*, schrijfrecht (eigenaar en boekhouder), plus tweede factor als die aan staat
(OV-10). De opvolger krijgt de eigenaar als eigenaar.

**Audit:** regels voor aanmaken opvolging, overgangsbalans, andere waarde dan boekwaarde (met reden), einddatum vennoten,
overdrachtsboeking, intrekken, geweigerde pogingen.

**Export:** de volledige export van beide administraties bevat de opvolgingsregel; de XAF-export blijft per
administratie (de overgangsbalans is de beginbalans van de opvolger).

**Sync (CS-3):** `administratie_opvolging` is fiscaal (conflict-inbox, nooit samenvoegen); overgenomen posten en activa
volgen de klasse van hun tabel.

## 13. Acceptatiecriteria en tests

| # | Criterium | Test |
|---|---|---|
| A1 | Vof → bv volgens het voorbeeld van §8.2 geeft precies de genoemde boekingen en een aansluiting zonder verschil | App-integratietest; mutatie: verdeling overslaan → overdrachtsboeking geweigerd |
| A2 | De rechtsvorm van een bestaande administratie is niet te wijzigen (behalve R7) | Databasetest op de trigger, SQLite en MySQL |
| A3 | Geen boeking van de voorganger verandert; de proefbalans per de einddatum is voor en na de overgang gelijk | Eigenschapstest over willekeurige administraties |
| A4 | Overgangsbalans: alleen balansrekeningen, geen btw, in balans; anders geweigerd | Kerntests met negatieve gevallen |
| A5 | Overgenomen activum houdt aanschafdatum en btw bij aanschaf; herzieningstermijn in de opvolger gelijk aan die in de voorganger; geen KIA-indicatie; geen desinvesteringsbijtelling bij de overgang (geruisloos naar bv); oorspronkelijke investeringsgegevens en KIA-grondslag overgenomen | Kerntests; mutatie: aanschafdatum = inbrengdatum → test faalt |
| A6 | Een betaling op een overgenomen post wordt in de opvolger afgeletterd; de post in de voorganger staat op *overgedragen* | App-test |
| A7 | Boeken in de voorganger na de einddatum volgt V8 | App-tests per boekroute |
| A8 | Stap 7 is atomair | Test met een gesimuleerde opslagfout (alleen in test) |
| A9 | Alle teksten Nederlands (I10); geen fiscale uitkomst in de UI | Vitest en Playwright (na het Stitch-ontwerp) |
| A10 | Export bevat de opvolging | Exporttest |

## 14. Open vragen voor de operator

| # | Vraag | Aanbevolen keuze | Waarom |
|---|---|---|---|
| OV-1 | Nieuwe administratie (opvolger) of de bestaande laten doorlopen? | **Opvolger** (variant A, §5) | Bronnen K1–K5, K9; geen herschreven historie; hergebruik van bestaande functies |
| OV-2 | Overgangsdatum alleen op de eerste van een maand? | **Ja, in de eerste versie**; een datum midden in een maand later, na een besluit over boekjaren die niet op een maandeinde eindigen | Perioden en boekjaren zijn hele maanden (BJ-02, 053); een akte midden in een maand vraagt een schemawijziging |
| OV-3 | Bij terugwerkende kracht: voorperiode in de voorganger laten (A) of de opvolger op de fiscale ingangsdatum laten beginnen (B)? | **A**, fiscale ingangsdatum alleen als gegeven, met melding en het resultaat over de voorperiode als hulpmiddel | De opvolger is pas ondernemer na de akte (K9); facturen en aangiften in de voorperiode horen bij het oude btw-id; B geeft dubbele boekingen |
| OV-4 | Mag het laatste boekjaar van de voorganger eindigen op de einddatum, ook bij een vof (nu alleen kalenderjaren, 053)? | **Ja** | Zonder afgekort boekjaar kan een vof pas na 31 december verdelen en overdragen; de inbreng gaat per vennoot over het kapitaal na verdeling. Vraagt een wijziging van 053 en van de vof-verdeling per kalenderjaar (F2584) |
| OV-5 | Openstaande posten per post overnemen (nieuwe functie) of alleen als saldo (zoals de openingsbalans, V208)? | **Per post** | Zonder posten kan een betaling na de overgang niet worden afgeletterd; de klant betaalt de oude factuur |
| OV-6 | Voorlopige overgangsbalans direct boeken en latere verschillen als correctiememoriaal met aansluiting, of wachten tot de voorganger is afgesloten? | **Voorlopig boeken + correctie + aansluiting** | De opvolger moet vanaf de eerste dag kunnen factureren; I4 en V203 blijven gelden |
| OV-7 | Eenpersoons-bv ↔ bv als wijziging in de bestaande administratie? | **Ja**, met auditregel | Zelfde rechtspersoon; alleen een kenmerk in de app (`winstberekening.rs` behandelt beide als bv) |
| OV-8 | Vof waarvan de vennoten hun aandeel in een eigen bv inbrengen: ook via deze wizard? | **Nee**: uittreden en toetreden in de vof (VOF-FO §6.2), met een helptekst; de grens van vijf firmanten (VOF-04) blijft | De vof blijft bestaan; geen rechtsvormwijziging (N3) |
| OV-9 | Voorganger met kasstelsel en openstaande posten met btw | **Overnemen toegestaan met *Hulp nodig*-melding**; btw-gevolg `ONBEKEND`, gebruiker beslist met adviseur | Geen bron gevonden (F2592); blokkeren zou de overgang onmogelijk maken |
| OV-10 | Wie mag een overgang starten? | **Eigenaar en boekhouder** (*Instellingen — Bedrijf*, schrijven), met tweede factor als die aan staat | Gelijk aan archiveren (F51) en aan het inrichten van de administratie |
| OV-11 | Opvolger per vergissing aangemaakt | **Intrekken zolang de opvolger alleen de overgangsbalans heeft**: koppeling krijgt een intrekregel, de opvolger wordt gearchiveerd met reden; daarna kan een nieuwe opvolging | Een administratie wordt nooit verwijderd (001); archiveren is onomkeerbaar |
| OV-12 | Wijziging van `administratie.rechtsvorm` in de database blokkeren? | **Ja** (trigger) | Nu niet afgedwongen (F2582); voorkomt dat een latere code de historie stil herschrijft |
| OV-13 | RGS-code van de tussenrekeningen *Inbreng in opvolger*, *Overgedragen aan opvolger* en *Af te dragen btw voorganger* | **Gebruiker kiest**; geen seedrij tot een onderzoek in RGS 3.7 | Geen code gezocht of gevonden; niet verzinnen (G4) |
| OV-14 | Bv → eenmanszaak of vof waarbij de bv blijft bestaan (holding, K17) | **Optie "voorganger blijft actief"**: geen boekblokkade na de einddatum, alleen de overgedragen posten en activa zijn uitgeboekt | KVK-BE: formulier 14 als de bv blijft bestaan |

## 15. Bevindingen F2580–F2594

| # | Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|---|
| F2580 | Het vof-ontwerp zegt dat een administratie met vennoten een rechtsvormwijziging blokkeert; R2-VOF-OP8 besloot "wel ondersteunen" | `docs/VOF-FUNCTIONEEL-ONTWERP.md` §9 (r. 529) en §16 OP-8 | Tegenstrijdige ontwerpen | LOW | REPORTED | Bij de bouw van taak 59 de regel in VOF-FO §9 vervangen door een verwijzing naar dit ontwerp |
| F2581 | `FUNCTIONEEL-DESIGN.md` §5.1 noemt rechtsvorm wijzigen niet | FD §5.1 rij *Rechtsvorm & fiscaliteit* | Onvolledig functioneel ontwerp (D10) | LOW | REPORTED | Bij de bouw een regel in §5.1 met verwijzing naar dit document |
| F2582 | Geen databaseregel tegen het wijzigen van `administratie.rechtsvorm` in een actieve administratie | `migrations/sqlite/001_basis.sql`; alleen `008_archief.sql` blokkeert na archiveren | Een toekomstige code kan de historie stil een andere rechtsvorm geven (vennoten, boekjaargrondslag) | MEDIUM | REPORTED | Trigger volgens OV-12 |
| F2583 | De openingsbalans kan geen openstaande posten overnemen | `crates/boekhoud-app/src/openingsbalans.rs` (waarschuwing V208) | Na een overgang kunnen betalingen niet worden afgeletterd | MEDIUM | REPORTED | Overgenomen posten volgens OV-5 (samen met IMPORT-EXPORT-MIGRATIE-FO §10.3) |
| F2584 | Een vof heeft alleen kalenderboekjaren en de verdeling rekent per kalenderjaar | tak `mvp-boekjaar` `migrations/sqlite/053_boekjaar.sql` (kop punt 3); `036_vof_vennoten.sql` | Een vof kan niet midden in het jaar verdelen en overdragen | MEDIUM | REPORTED | OV-4; afhankelijkheid van taak 28 (boekjaar) en taak 6 (vof) |
| F2585 | Bronnen verschillen over het btw-id: "U krijgt een nieuw" (Ondernemersplein) tegenover "in sommige gevallen" (Belastingdienst) | OP-RV; BD-RV | Een harde blokkade op een gelijk btw-id kan onterecht zijn | INFORMATIONAL | REPORTED | Waarschuwen, niet blokkeren (stap 4) |
| F2586 | Status van de Wet modernisering personenvennootschappen: "nog in voorbereiding, niet in werking" (KVK, bijgewerkt 26-05-2026; WGK007901); de vof wordt een "openbare vennootschap (ov)" | K19 | Als de ov rechtspersoon wordt, verandert het kader van R1, R3, R5, R6 | MEDIUM | REPORTED | Peildatum vóór de bouw opnieuw controleren op officielebekendmakingen.nl en de Wetgevingskalender |
| F2587 | De KIA-indicatie kent geen overgenomen activa | `crates/boekhoud-core/src/kia.rs`; `017_vaste_activa.sql` (`kia_uitgesloten`) | Een onterechte KIA-indicatie in de opvolger (art. 3.46 lid 1 d) | MEDIUM | REPORTED | Geen indicatie voor overgenomen activa; melding |
| F2588 | `activum` kent geen inbrengwaarde naast de aanschafgegevens | `017_vaste_activa.sql` | Herzieningstermijn of afschrijvingsgrondslag zou verkeerd starten | MEDIUM | REPORTED | Schemawijziging §12 |
| F2589 | Niet nagegaan of de jaarafsluiting werkt als de eerste open maand na het boekjaar in de toekomst ligt | `crates/boekhoud-core/src/jaarafsluiting.rs` (niet getest in deze sessie) | Mogelijk moet de voorganger wachten met afsluiten | LOW | REPORTED | Bij de bouw testen |
| F2590 | Desinvesteringsbijtelling bij een overgang: geruisloos naar een bv geen bijtelling bij de omzetting en de verplichting gaat over op de bv (BB-2025 6.2); ruisend en R1, R4–R6 `ONBEKEND` | `crates/boekhoud-core/src/kia.rs`; W-IB26 art. 3.47, 3.65; BB-2025 onderdeel 6.2 | Een onterechte bijtelling in de voorganger of een verloren verplichting in de opvolger | MEDIUM | RESOLVED | Ontwerp volgt de bron (K14, §7, §12); bouw: afstootsoort *overgang* zonder bijtelling, overname van investeringsgegevens en KIA-grondslag; ruisend en R1, R4–R6 *Hulp nodig* |
| F2591 | Er is geen Stitch-ontwerp of prompt voor de wizard | `design/prompts/` bevat geen rechtsvorm-prompt | Geen layout zonder ontwerp (STITCH-1, G4) | LOW | REPORTED | Prompt schrijven en genereren vóór de bouw |
| F2592 | Btw-gevolg van het kasstelsel voor overgaande openstaande posten niet gevonden | §4.2 (geen bron) | Mogelijke dubbele of ontbrekende btw | MEDIUM | REPORTED | OV-9; onderzoek in kennisgroepen.belastingdienst.nl |
| F2593 | Twee KVK-pagina's (eenmanszaak → vof, vof → eenmanszaak) en KG:212:2024:1 alleen via zoekresultaat gezien | §4.1 | K18 was MIDDEL | LOW | RESOLVED | Bij de dubbele controle van 21-10-2026 opnieuw opgehaald; K18 is HOOG ("Schrijf je eenmanszaak niet apart uit") |
| F2594 | Dit ontwerp is dubbel gecontroleerd door een tweede agent op 21-10-2026 (bronnen opnieuw opgehaald); beoordeeld op onderzoek, niet goedgekeurd door een RA | — | Beperking: webpagina's via samenvattingen; wetteksten in de BWB-toestand van het document | INFORMATIONAL | RESOLVED | Vóór de bouw nog: Stitch-ontwerp en expert-review van het schemavoorstel (§0.9.7) |
