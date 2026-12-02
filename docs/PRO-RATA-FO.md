# Pro-rata-aftrek van voorbelasting — functioneel ontwerp

**Status:** `GEBOUWD` 28-11-2026 (rekenkern uitgebreid, migratie `pro_rata` voor SQLite en MySQL, opslag, use-cases,
Tauri-commando's, contract en scherm). Tests: zie `VOORTGANG.md` (§4.NIEUW *Pro-rata-aftrek*); alleen wat daar als
uitgevoerd staat, is uitgevoerd (CLAUDE.md §6.2). De MySQL-migratie is **niet** op een MySQL- of MariaDB-server gedraaid.
**Besluiten:** PRORATA-1 t/m PRORATA-12 in `docs/BESLUITEN.md` (kop *NIEUW. Pro-rata-aftrek*); fiscaal R4-9, R4-12,
RA-12, RA-37 en PRO-08 t/m PRO-10 in `docs/BESLUITEN-FISCAAL.md`. **Onderzoek:** `docs/onderzoek/MVP-55-PRO-RATA.md`
(20-10-2026) met het naschrift van 28-11-2026. **Ontwerp:** Google Stitch, zie `design/REVIEW.md` (kop *Pro-rata-aftrek,
28-11-2026*). De beoordeling is "beoordeeld op onderzoek", niet goedgekeurd door een registeraccountant (CLAUDE.md §6.1).

## 1. Doel en grens

Een ondernemer met belaste én vrijgestelde omzet mag de btw op kosten die hij voor beide gebruikt maar voor een deel
aftrekken (art. 15 lid 1 en 6 Wet OB 1968; art. 11 t/m 13a Uitvoeringsbeschikking OB 1968). De app ondersteunt dat in
drie delen:

1. **Boeken** van de gemengde factuur, gesplitst op regelniveau: het aftrekbare deel met `INKOOP-21` of `INKOOP-09`, het
   niet-aftrekbare deel bruto met `INKOOP-GEMOED` (RA-12, operatorbesluit 27-11-2026). De rekenhulp staat onder
   *Inkoop → Gemengde kosten* (bestond al).
2. **Register** (nieuw): per gemengde factuur de in rekening gebrachte btw en wat daarvan in het tijdvak is afgetrokken.
3. **Jaarherziening** (nieuw): na het boekjaar de aftrek opnieuw berekend met de verdeelsleutel van het hele boekjaar
   (art. 12 lid 3), per tarief, door een mens bevestigd en onwijzigbaar bewaard.

**De app boekt niets en dient niets in** (I5, I6, I7). De uitkomst zegt welk bedrag met welke herzieningscode in welke
rubriek van de aangifte over het laatste tijdvak hoort; de gebruiker boekt dat zelf.

**Buiten deze levering:** investeringsgoederen en -diensten (art. 13 en 13a; `vaste_activa.rs` kent alleen de herziening
bij levering), de herziening bij latere ingebruikname (art. 12 lid 2), het afleiden van V(a) en V(b) uit de boekhouding
(de indeling van de btw-codes is niet door de operator vastgesteld, O-PRO-3) en een automatische boeking of rubriekvulling.

## 2. Waarom een register

De gesplitste inkoopregels bewaren de btw van het niet-aftrekbare deel niet apart: de regel met `INKOOP-GEMOED` is een
brutobedrag. De oorspronkelijke btw van een gemengde factuur is daaruit niet betrouwbaar terug te rekenen (een factuur kan
ook volledig aftrekbare regels hebben, en terugrekenen uit bruto geeft afrondingsverschillen). Zonder register zou de app
de jaarherziening moeten **schatten**; dat doet zij niet (G4). De gebruiker legt daarom per gemengde factuur twee
bedragen vast, die de rekenhulp al toont (PRORATA-2).

## 3. Rekenregels (bron tussen haakjes)

| Regel | Inhoud | Bron en zekerheid |
|---|---|---|
| Verdeelsleutel | Aftrekbaar = btw × V(a) / (V(a) + V(b)), met V(a) de vergoedingen (exclusief btw) met en V(b) zonder recht op aftrek | Art. 11 lid 1 c UBSOB, letterlijk; HOOG (PRO-01) |
| Exact | De breuk wordt exact toegepast; alleen het bedrag wordt HALF_UP op centen afgerond, per post (I2). Het percentage is alleen weergave | R4-9; de UBSOB kent geen afrondingsregel (HOOG, negatief bewijs); art. 175 lid 1 BTW-richtlijn kent wel een afronding naar boven, die de app **niet** toepast: PRO-08 |
| Werkelijk gebruik | Als het werkelijke gebruik, als geheel genomen, niet overeenkomt met de omzetverhouding: een percentage met verplichte motivering, voor alle gemengde posten samen | Art. 11 lid 2 UBSOB; HOOG. De toepassing is een feitelijke beoordeling van de gebruiker; geen standaardwaarde (PRO-02, PRO-09) |
| Jaarherziening | In het laatste tijdvak van het boekjaar de aftrek van alle gemengde posten opnieuw met de gegevens van het hele boekjaar; verschil per tarief | Art. 12 lid 3 UBSOB; HOOG. Geen drempel (MIDDEL, afgeleid; PRO-03) |
| Rubriek | Extra aftrek → rubriek 5b (`HERZIENING-VOORBELASTING`); te veel afgetrokken → rubriek 1a bij 21% (`HERZIENING-AFDRACHT-21`) of 1b bij 9% (`HERZIENING-AFDRACHT-09`); een ander tarief → 1a als terugval, met een waarschuwing | Toelichting bij de btw-aangifte 2026; R4-12, RA-37; MIDDEL voor de splitsing per tarief |
| Omzet | De gebruiker voert V(a) en V(b) in; de opbrengst van verkochte bedrijfsmiddelen blijft buiten beschouwing (hulptekst) | Belastingdienst, *Bepalen van btw-aftrek bij belaste en vrijgestelde omzet*; MIDDEL. "Gebruiker kiest" (PRO-10) |
| Geen omzet of negatief | Geen berekening; de kern weigert met uitleg | `boekhoud_core::pro_rata::ProRataFout` |

De rekenregels staan in `boekhoud_core::pro_rata` (bestond; uitgebreid met `Verhouding::werkelijk_gebruik`). De
voorbeelden van de Belastingdienst zijn tests: € 2.100 × 2/3 = € 1.400, en de jaarherziening 450.000/600.000 → € 1.575,
dus € 175 extra in 5b.

## 4. Register

Een **gemengde post** heeft: factuurdatum (bepaalt het boekjaar volgens de boekjaarindeling), omschrijving, optioneel
documentnummer, btw-tarief in procenten, de btw op de factuur en het in het tijdvak afgetrokken bedrag. Het afgetrokken
bedrag ligt tussen nul en de btw (bij een creditnota zijn beide negatief). De inhoud van een post verandert niet;
herstellen is **intrekken met een reden** en opnieuw vastleggen. Niets wordt verwijderd (bewaarplicht, art. 52 AWR). Een
ingetrokken post blijft zichtbaar en telt niet mee (PRORATA-4).

## 5. Jaarherziening

1. **Verdeelsleutel**: de omzetverhouding van het boekjaar (V(a) en V(b)) of het werkelijke gebruik (percentage en
   motivering). Er is geen voorinvulling en geen standaard.
2. **Uitkomst**: per tarief de btw op de facturen, de definitieve aftrek, wat al is afgetrokken, het verschil, de rubriek
   en de code, en in gewone taal wat de gebruiker in de aangifte opneemt. Tijdens het boekjaar kan de uitkomst al worden
   bekeken; de app meldt dat het boekjaar nog loopt.
3. **Bevestigen**: alleen na het einde van het boekjaar, alleen met het vinkje *Ik heb de verdeelsleutel en de uitkomst
   gecontroleerd* en schrijfrecht. De backend rekent opnieuw (wat de client stuurde telt niet) en weigert zonder
   `bevestiging: true` (PRORATA-7).

Na het bevestigen **ligt het register van dat boekjaar vast** (geen post erbij, geen intrekking) en is de herziening
onwijzigbaar. Een fout herstelt de gebruiker door de herziening **in te trekken met een reden**; zij blijft bewaard en
het register komt weer vrij. Wat de gebruiker op grond van de herziening al heeft geboekt of aangegeven, verandert
daardoor niet; dat zegt het venster (PRORATA-8). Per boekjaar geldt hoogstens één herziening.

Is de aangifte over het laatste tijdvak al ingediend zonder de herziening, dan is dat een fout in die aangifte en geldt de
suppletieroute (SUP-01/SUP-03; onderzoek MVP-55 §2.6, MIDDEL). De app zegt dat in de handleidingstekst van het scherm
niet apart; zie §9.

## 6. Opslag

Migratie `pro_rata` (SQLite en MySQL, nummer 690 uit het blok van Track C2; de regisseur nummert bij het samenvoegen):

- `pro_rata_post` (`administratie_id`, `post_id`, boekjaar, datum, omschrijving, document, `tarief_e2`,
  `voorbelasting_e4`, `afgetrokken_e4`, wie en wanneer, intrekking).
- `pro_rata_herziening` (`administratie_id`, `herziening_id`, boekjaar, methode, `met_aftrek_e4`, `zonder_aftrek_e4`,
  motivering, `uitkomst_json` als momentopname van het bevestigde voorstel, wie en wanneer, intrekking).
- Dertien triggers per dialect: inhoud onwijzigbaar, intrekken eenmalig, niet verwijderen, één geldende herziening per
  boekjaar, register vast zolang een herziening geldt, en de archieftriggers (invoegen en wijzigen; verwijderen is altijd
  verboden).

Elke query heeft `administratie_id` als voorwaarde. Beide tabellen staan op de gesloten exportlijst van de cloudexport en
hebben in MySQL alleen `SELECT, INSERT, UPDATE`. Elke schrijfactie is één transactie met een auditregel (entiteiten
`pro_rata_post` en `pro_rata_herziening`).

## 7. Rechten

Lezen (overzicht en voorstel) vraagt *BTW — Aangifte opstellen* L; vastleggen, intrekken en bevestigen vragen
*BTW — Aangifte opstellen* S (PRORATA-9). Er komt geen nieuwe module in de rechtenmatrix. Het scherm toont zonder
schrijfrecht *Alleen lezen*; een gearchiveerde administratie is alleen lezen.

## 8. Foutpaden

| Situatie | Gedrag |
|---|---|
| Geen recht | Geweigerd (`geen_toegang`), met auditregel |
| Ongeldige datum, factuurdatum in de toekomst, lege omschrijving, tarief ≤ 0 of > 100, btw nul, afgetrokken buiten nul…btw, meer dan twee decimalen | `ongeldige_invoer` met uitleg; er wordt niets vastgelegd |
| Post of intrekking terwijl de herziening van het boekjaar geldt | `ongeldige_invoer` ("al bevestigd"); de triggers weigeren het ook |
| Geen posten | Geen voorstel: "er valt niets te herzien" |
| V(a) + V(b) = 0, een negatieve vergoeding, werkelijk gebruik buiten 0–100 of zonder motivering, beide sleutels tegelijk | `ongeldige_invoer` met uitleg |
| Bevestigen zonder `bevestiging: true` | Geweigerd; niets vastgelegd |
| Bevestigen terwijl het boekjaar loopt | Geweigerd met verwijzing naar art. 12 lid 3 |
| Intrekken zonder reden, of van een onbekende of al ingetrokken post of herziening | `ongeldige_invoer` |
| Gearchiveerde administratie | Alleen lezen (triggers en applicatielaag) |
| Tarief niet 21 of 9 bij te veel afgetrokken | Rubriek 1a als terugval, met een waarschuwing |

## 9. Scherm

Route `#/belasting/pro-rata`, menu *Belasting → Pro-rata-aftrek* (met *BTW — Aangifte opstellen* L; in de eenvoudige
weergave onder *Meer — voor gevorderden*). Kop van één regel met het boekjaar als chip, het veld *Boekjaar van datum* en
*Post toevoegen*; op een telefoon achter de menuknop *Boekjaar en acties*. Daaronder het register en de jaarherziening in
drie stappen. Op een telefoon zijn de tabellen lijsten van kaartjes.

## 10. Open punten en bevindingen (`REPORTED`)

Zie de bevindingen in `VOORTGANG.md` (§4.NIEUW *Pro-rata-aftrek*). Kort: (1) de afronding van art. 175 lid 1
BTW-richtlijn wordt niet toegepast (PRO-08, keuze van de operator mogelijk); (2) V(a) en V(b) worden niet afgeleid
(O-PRO-3); (3) investeringsgoederen ontbreken (PRO-04, F-55-1); (4) de app koppelt een post niet aan de inkoopfactuur en
controleert niet of het afgetrokken bedrag overeenkomt met de boeking; (5) geen melding in het meldingscentrum bij het
laatste tijdvak; (6) niet in de cloudpoort; (7) de MySQL-migratie is niet op een server gedraaid.
