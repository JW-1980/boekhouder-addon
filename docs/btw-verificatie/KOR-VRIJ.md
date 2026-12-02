# KOR-VRIJ — verificatie van de btw-code

**Verificatierapport.** Opgesteld op 1 november 2026. Bronnen geraadpleegd op 1 november 2026.
**Rijen in `data/btw/btw-codes-2026.csv`:** 3 (2020-2024, 2025 en 2026).
**Eindoordeel (1-11-2026):** **mag nog niet naar `geverifieerd`.** De vijf verplichte velden zijn
bevestigd, maar de `opmerking` bevatte een onjuiste regel over het ingangsmoment (zie §5 en §6).

**Afgerond 25-11-2026.** De onjuiste ingangsregel is vervangen door de vier-wekenregel van art. 25a
lid 5; de 2026-rij en de historische rijen staan nu op `geverifieerd`. Zie
`docs/btw-verificatie/KOR-GROEP.md`.

Dit document wijzigt niets aan de CSV, de code of de administratie. Het legt alleen vast wat er is
gecontroleerd, met bron en datum.

## 1. De huidige rij

```text
KOR-VRIJ;KOR - vrijgestelde omzet;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 25a lid 1;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Actief vanaf melding (art. 25a lid 5), verkoop vrijgesteld. Geen recht op aftrek en geen vermelding van btw op de factuur (art. 25a lid 4). Besluit RA-05.
```

| Veld | Waarde |
|---|---|
| code | `KOR-VRIJ` |
| naam | KOR - vrijgestelde omzet |
| tarief | vrijgesteld |
| categorie | verkoop |
| rubriek_btw_aangifte | `-` |
| voorbelasting_aftrekbaar | nee |
| btw_aangifte | n.v.t. |
| grondslag | factuur |
| basisregel | Wet OB 1968 art. 25a lid 1 |
| geldig_van / geldig_tot | 2026-01-01 / 9999-12-31 |
| peilregel | verschuldigdheid |
| status | te-valideren |

## 2. Bronnen

| ID | Bron | Wat is gelezen |
|---|---|---|
| W-OB-26 | Wet op de omzetbelasting 1968, toestand **2026-01-01** (BWBR0002629), artikel 25a volledig | [wetten.overheid.nl/BWBR0002629/2026-01-01](https://wetten.overheid.nl/BWBR0002629/2026-01-01), officiële XML uit `repository.officiele-overheidspublicaties.nl` |
| W-OB-20 t/m 25 | Dezelfde wet, toestanden **2020-01-01, 2022-01-01, 2023-01-01, 2024-01-01 en 2025-01-01** (alleen om te bepalen sinds wanneer artikel 25a bestaat) | idem, per toestand |
| BD-KOR-BET | Belastingdienst, *Wat betekent meedoen met de kleineondernemersregeling (KOR)?* | [belastingdienst.nl …/kleineondernemersregeling/wat-betekent-meedoen-met-de-kleineondernemersregeling](https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/kleineondernemersregeling/wat-betekent-meedoen-met-de-kleineondernemersregeling/) |
| BD-KOR-AAN | Belastingdienst, *Aanmelden voor de kleineondernemersregeling (KOR)* | [belastingdienst.nl …/content/aanmelden-kor](https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/aanmelden-kor) |

**Niet geraadpleegd:** *Toelichting bij de btw-aangifte 2026* (BD-TOEL26). Dat is een PDF en kon in deze
omgeving niet worden gelezen. De uitspraak dat de KOR-omzet niet in de aangifte komt, is daarom op
BD-KOR-BET gebaseerd en niet op de Toelichting.

## 3. Per veld

| Veld | Waarde | Oordeel | Bewijs |
|---|---|---|---|
| tarief | vrijgesteld | **bevestigd** | W-OB-26 art. 25a lid 1: *"kan kiezen voor toepassing van vrijstelling van belasting ter zake van door de ondernemer in Nederland verrichte leveringen van goederen en diensten"*. BD-KOR-BET: *"U berekent geen btw aan uw klanten. U draagt dus ook geen btw af."* |
| rubriek_btw_aangifte | `-` | **bevestigd** | BD-KOR-BET: *"U doet geen btw-aangifte meer. Behalve in een aantal gevallen, dan moet u toch incidentele aangifte doen."* Er is dus geen aangifterubriek voor deze omzet. |
| voorbelasting_aftrekbaar | nee | **bevestigd** | W-OB-26 art. 25a lid 4: *"De ondernemer die de vrijstelling toepast, heeft geen recht op aftrek van belasting en mag op de factuur op geen enkele wijze melding maken van omzetbelasting."* BD-KOR-BET: *"U trekt de btw over uw zakelijke kosten en investeringen niet af."* |
| basisregel | Wet OB 1968 art. 25a lid 1 | **bevestigd** | W-OB-26 art. 25a lid 1 bestaat en regelt precies deze vrijstelling (drempel € 20.000, gekozen door de ondernemer). Let op: de KOR stond in de toestanden 2020-01-01 t/m 2024-01-01 in **artikel 25**; **artikel 25a bestaat pas sinds 2025-01-01**. Voor een rij die op 2026-01-01 begint, is de verwijzing juist. |
| geldig_van | 2026-01-01 | **bevestigd** | De code is nieuw in de codetabel 2026; de onderliggende bepaling geldt onafgebroken sinds 2020 (als art. 25) en sinds 2025-01-01 als art. 25a. Geen wijziging per 2026-01-01 die de code ongeldig maakt. |
| geldig_tot | 9999-12-31 | **bevestigd** | De wet kent geen einddatum voor de vrijstelling (alleen beëindiging door wederopzegging, art. 25a lid 7). De sentinel 9999-12-31 is de conventie van de tabel voor "geen einddatum". |

## 4. Overige velden

| Veld | Waarde | Oordeel | Toelichting |
|---|---|---|---|
| naam | KOR - vrijgestelde omzet | **bevestigd** | De KOR is een vrijstelling van belasting (art. 25a lid 1). |
| categorie | verkoop | **bevestigd** | De vrijstelling ziet op de leveringen en diensten van de ondernemer. |
| btw_aangifte | n.v.t. | **bevestigd** | Zie de rubriek hierboven. |
| grondslag | factuur | **bevestigd** | Er is geen bijzondere heffingsmaatstaf; het factuurbedrag is de omzet. |
| peilregel | verschuldigdheid | **niet onderzocht** | Buiten de opdracht (het verschuldigdheidsmoment is een algemene regel, art. 13). Niet als bevestigd gemeld. |

## 5. Wat er niet klopt: het ingangsmoment

De `opmerking` zegt: *"Actief vanaf melding (art. 25a lid 5)"*. Dat is **onjuist**. De wet koppelt de
ingang niet aan de melding zelf:

> W-OB-26 art. 25a lid 5: *"De vrijstelling geldt voor de ondernemer die in Nederland is gevestigd, na
> een melding aan de inspecteur, **vanaf het eerstvolgende belastingtijdvak dat minimaal vier weken na
> ontvangst van de melding aanvangt**."*

BD-KOR-AAN bevestigt dat in gewone taal: de aanmelding moet *"uiterlijk 4 weken vóór de ingangsdatum"*
binnen zijn, en *"U blijft btw-aangifte doen tot u de definitieve ingangsdatum van de KOR van ons hebt
gekregen."*

Een app die de KOR vanaf de meldingsdatum toepast, vrijwaart omzet in de tussenliggende periode
ten onrechte van btw. Daarom is dit een blokkerende onjuistheid en geen stijlkwestie.

**Bevinding V-1 (KOR-VRIJ).**
Beschrijving: de opmerking noemt de melding als ingangsmoment. Bewijs: W-OB-26 art. 25a lid 5 (hierboven
geciteerd) en BD-KOR-AAN. Impact: de vrijstelling kan te vroeg ingaan, waardoor btw over de tussenliggende
periode niet wordt berekend. Ernst: **MEDIUM**. Status: **REPORTED** (buiten mijn schrijfbereik: `data/`).
Voorgestelde actie: de opmerking vervangen door de regel in §6.

**Bevinding V-2 (KOR-VRIJ), niet-blokkerend.**
De rij noemt de drempel van € 20.000 niet en zegt niet dat de keuze voor alle activiteiten en subnummers
geldt. Dat is geen onjuiste bewering, maar het is informatie die de gebruiker nodig heeft. Ernst:
**INFORMATIONAL**. Status: **REPORTED**. Behandeld in de voorgestelde opmerking.

## 6. Opmerking-regel bij een statuswissel

Vervang de kolom `opmerking` letterlijk door (geen puntkomma's, dus geldig volgens `data/README.md`):

```text
Geverifieerd 1 november 2026 tegen Wet OB 1968 art. 25a lid 1 en lid 4 (toestand 2026-01-01) en Belastingdienst.nl Kleineondernemersregeling. Vrijstelling van belasting voor een in Nederland gevestigde ondernemer met een jaaromzet in Nederland van ten hoogste EUR 20.000, gekozen door de ondernemer en geldend voor al zijn activiteiten en subnummers. De vrijstelling gaat in na een melding aan de inspecteur, vanaf het eerstvolgende belastingtijdvak dat minimaal vier weken na ontvangst van de melding aanvangt (art. 25a lid 5). Geen recht op aftrek en geen enkele vermelding van omzetbelasting op de factuur (art. 25a lid 4). De ondernemer doet geen btw-aangifte meer. Besluit RA-05.
```

De volledige regel, met de status die dan hoort te gelden (alleen als voorstel, **niet toegepast**):

```text
KOR-VRIJ;KOR - vrijgestelde omzet;vrijgesteld;verkoop;-;nee;n.v.t.;factuur;Wet OB 1968 art. 25a lid 1;2026-01-01;9999-12-31;verschuldigdheid;geverifieerd;<de opmerking hierboven>
```

## 7. Eindoordeel

| Vraag | Antwoord |
|---|---|
| Tarief bevestigd? | ja |
| Rubriek bevestigd? | ja |
| Basisregel bevestigd? | ja |
| Geldigheidsdatums bevestigd? | ja |
| Aftrekbaarheid bevestigd? | ja |
| **Mag naar `geverifieerd`?** | **nee, nog niet** — eerst moet de onjuiste regel over het ingangsmoment in `opmerking` worden vervangen (V-1) |

Zodra V-1 is verholpen, zijn alle vijf de velden bevestigd en is er geen inhoudelijk bezwaar meer tegen
`geverifieerd`. De blokkade van R03 verdwijnt daarmee voor deze code; dat is een gevolg voor de aangifte
en geen onderdeel van deze verificatie.

## 8. Samenhang met andere codes

- `INKOOP-KOR` (de inkoopkant van dezelfde regeling) staat in [`INKOOP-KOR.md`](INKOOP-KOR.md).
- De KOR raakt de margeregeling: voor de KOR-drempel telt de verkoopprijs van margegoederen en niet de
  winstmarge (Belastingdienst, *Btw berekenen bij margegoederen*, regel *"Toepassing
  kleineondernemersregeling (KOR)"*). Dat is geen eigenschap van deze rij, maar wel van belang bij de
  berekening.
