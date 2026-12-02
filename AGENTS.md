# AGENTS.md

Dit bestand is alleen een verwijzing. De enige policy-bron van deze repository is [`CLAUDE.md`](CLAUDE.md)
(besluit operator 09-11-2026 POL-3, vervangt POL-1).

**Lees `CLAUDE.md` volledig voordat je iets doet.** Alle regels, verboden, werkwijzen en opleveringseisen staan daar;
bij twijfel geldt `CLAUDE.md`.

Snelle herinnering (volledige regel in `CLAUDE.md` §4.12, besluit ONTWERP-REGIE-1): **Claude ontwerpt** nieuwe
schermen en herontwerpen op het ontwerpsysteem, toont de operator schermafbeeldingen (licht, donker, telefoonbreedte)
en bouwt pas na akkoord; vóór de merge volgt een sceptische ontwerpreview. Google Stitch is niet meer verplicht; wie
het als hulpmiddel gebruikt, houdt zich aan `STITCH_POLICY.md` (onder meer 400 ontwerpen per kalenderdag).

Snelle herinnering (volledige regel in `CLAUDE.md` §4.14, besluit VRAAG-AANBEVELING-1): stel je de operator een
vraag, geef dan **altijd een aanbeveling** met de reden erbij. Is er geen aanbeveling mogelijk, zeg dan welke
informatie ontbreekt.

Snelle herinnering (volledige regel in `CLAUDE.md` §1.3, besluit POL-4): ontbreekt een eis of is zij onduidelijk of
tegenstrijdig, stop dan **die taak** — niet de hele ronde. Spaar de vraag op en lever haar gebundeld aan de operator
zodra het onafhankelijke werk klaar is, met wat zij blokkeert, wat ontbreekt en een aanbeveling. Geen aanname en geen
plaatshouder. Direct melden geldt als er geen onafhankelijk werk meer is of de volgende handeling onomkeerbaar is.

Snelle herinnering (volledige regel in `CLAUDE.md` §4.12, besluit STITCH-1): de API-sleutel van **Google Stitch** staat
in de **Windows-omgevingsvariabelen** als `STITCH_API_KEY`. Lees hem alleen uit de omgeving; print hem nooit, zet hem
nooit in een bestand of commit en geef hem aan geen andere dienst. Ontbreekt hij, stop dan het ontwerpwerk en meld dat.
