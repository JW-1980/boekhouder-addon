# Fiscale besluiten op basis van onderzoek (RA-01 t/m RA-38, de btw-vlaggen en salaris SF-1 t/m SF-21)

**Status van dit document:** `GESCHREVEN`, peildatum 18-10-2026, aangevuld op 20-10-2026 (C13). Elk punt hieronder heeft de besluitstatus
**BESLOTEN (research 18-10-2026; C13 op 20-10-2026)**. De rapportstatus van de onderliggende bevinding (CLAUDE.md §8.4) blijft `REPORTED`
totdat de wijziging is gebouwd en geverifieerd; daarna wordt zij `RESOLVED`. De stappen van 18-10-2026 hebben **niets gebouwd** en
**geen data gewijzigd**; C13 (20-10-2026) bevat wel een codewijziging en is in `VOORTGANG.md` als RESOLVED verantwoord.

## 1. Waarom dit document bestaat

**Besluit operator (18-10-2026), letterlijk:** "We hebben geen Register Accountant nodig. Die is ook niet voorhanden.
Omdat administraties volgens de wet moeten is alles wel goed gedocumenteerd. Voor elke beslissing waarvan gedocumenteerd
in onze documenten dat deze door een RA moeten worden genomen, moet er een extra ronde research en analyse worden gedaan
en op basis daarvan een beslissing worden genomen. Indien het mogelijk is om er ook nog een setting (instelling) van te
maken, doe dan dat met als begin/standaard waarde wat je gevonden hebt in de research."

Gevolg (CLAUDE.md §6.1, aangepast op 18-10-2026):

- Het wettelijke review-gate door een registeraccountant is vervangen door **gedocumenteerd onderzoek in officiële
  bronnen** (§3). Elk besluit noemt de bron-URL en een zekerheid.
- Waar het kan is het besluit een **instelling** met de onderzochte waarde als standaard (§5). Zonder bron is er geen
  verzonnen standaard: dan geldt de behoudende variant of "gebruiker kiest" (CLAUDE.md G4).
- Seed-data blijft `te-valideren`, tenzij een waarde letterlijk tegen de bron is gecontroleerd (CLAUDE.md §0.7 D8).
- De operator kan elk besluit overrulen; dat wordt in dit document vastgelegd.

**Zekerheid.** `HOOG` = letterlijk in de bron gelezen. `MIDDEL` = afgeleid uit een bron. `LAAG` = geen bron, ontwerp- of
productkeuze. `ONBEKEND` = niet gevonden; er wordt dan niets verzonnen.

**Herkomst.** Het onderzoek is op 18-10-2026 in vijf batches gedaan (B1: RA-01 t/m RA-05; B2: RA-06 t/m RA-14; B3: RA-15
t/m RA-17 en RA-19 t/m RA-31; B4: RA-18 en RA-32 t/m RA-34; B5: RA-35 t/m RA-38), aangevuld met het onderzoek naar de
btw-vlaggen in [`BTW-REGELINGEN.md`](BTW-REGELINGEN.md) (T4). De vragen zelf staan in [`RA-REVIEWLIJST.md`](RA-REVIEWLIJST.md).
**Beperking:** in batch B5 was wetten.overheid.nl alleen via een samenvattende ophaaltool bereikbaar; de citaten van de
Uitvoeringsbeschikking OB en de Wet IB in RA-35 t/m RA-38 zijn daardoor kort en de data blijft daar `te-valideren`.

## 2. Inhoud

1. [Waarom dit document bestaat](#1-waarom-dit-document-bestaat)
2. Inhoud
3. [Bronnen](#3-bronnen)
4. [Opgeloste tegenstrijdigheden tussen de batches](#4-opgeloste-tegenstrijdigheden-tussen-de-batches)
5. [Overzicht van alle nieuwe instellingen](#5-overzicht-van-alle-nieuwe-instellingen)
6. [Besluiten per punt](#6-besluiten-per-punt)
7. [Btw-vlaggen en de overige punten uit BTW-REGELINGEN.md (T4), F5 en F6](#7-btw-vlaggen-en-de-overige-punten-uit-btw-regelingenmd-t4-f5-en-f6)
8. [Werkpakketten in volgorde van uitvoering](#8-werkpakketten-in-volgorde-van-uitvoering)
9. [Wat ONBEKEND blijft](#9-wat-onbekend-blijft)
10. [Documenten die nog naar een RA verwijzen](#10-documenten-die-nog-naar-een-ra-verwijzen)
11. [Kruiscontrole externe onderzoekers](#11-kruiscontrole-externe-onderzoekers)
12. [T15 — facturatie selfservice-advertenties](#12-t15--facturatie-selfservice-advertenties-voorstel-te-valideren)
13. [Salarisadministratie (SF-1 t/m SF-21, taak SAL-006)](#13-salarisadministratie-sf-1-tm-sf-21-taak-sal-006)
14. [Verkoopkanalen - fiscaal onderzoek KV](#14-verkoopkanalen--fiscaal-onderzoek-kv-besloten-20-10-2026)
15. [MVP-onderzoek en dubbele controle](#15-mvp-onderzoek-en-dubbele-controle-20-10-2026)
16. [Peppol-vrijstellingscode bij uitvoer](#16-peppol-vrijstellingscode-bij-uitvoer-f420-20-10-2026)
17. [Mobiel scannen: het bewaarstuk en de uitleg over het origineel](#17-mobiel-scannen-het-bewaarstuk-en-de-uitleg-over-het-origineel-p1-s1-en-p1-s7-besluit-22-10-2026)
20. [Experthulp: is live advies door een expert een elektronische dienst?](#20-experthulp-is-live-advies-door-een-expert-een-elektronische-dienst-exp-b12-besloten-25-10-2026)
24. [Correctie van KOR en kasstelsel, en het begin van de bewaartermijn per gegeven](#24-correctie-van-kor-en-kasstelsel-en-het-begin-van-de-bewaartermijn-per-gegeven-v019d-open-38-en-d-audit-21op-a11-onderzoek-05-11-2026)

Aanvulling op de lijst (secties 25 t/m 49 en de secties met de plaatshouder NIEUW; de nummers van de regisseur volgen bij het samenvoegen, §0.10). Dubbele nummers (20, 29) zijn historisch en worden bij de nummering door de regisseur rechtgezet:

- [25. Btw-aangifte over 2020–2023: bevestiging, weigering of alleen suppletie (BTW-HIST-1, onderzoek 05-11-2026)](#25-btw-aangifte-over-20202023-bevestiging-weigering-of-alleen-suppletie-btw-hist-1-onderzoek-05-11-2026)
- [29. Vpb-verliesverrekening en werkkostenregeling (VPB-WKR-1 t/m VPB-WKR-4, onderzoek 08-11-2026)](#29-vpb-verliesverrekening-en-werkkostenregeling-vpb-wkr-1-tm-vpb-wkr-4-onderzoek-08-11-2026)
- [26. Fiscale eenheid (btw en Vpb), DGA en vennootschapsbelasting (FE, DGA-L, VPB, onderzoek 09-11-2026)](#26-fiscale-eenheid-btw-en-vpb-dga-en-vennootschapsbelasting-fe-dga-l-vpb-onderzoek-09-11-2026)
- [27. Aanvullend onderzoek fiscale eenheid, DGA en Vpb (extra onderzoeksronde, 09-11-2026; vult §26 aan)](#27-aanvullend-onderzoek-fiscale-eenheid-dga-en-vpb-extra-onderzoeksronde-09-11-2026-vult-26-aan)
- [28. Cluster K2: periodisering ICP, margeregeling, btw bij invoer en EU-tarieven (onderzoek 09-11-2026)](#28-cluster-k2-periodisering-icp-margeregeling-btw-bij-invoer-en-eu-tarieven-onderzoek-09-11-2026)
- [31. Boeken in vreemde valuta (K7, 09-11-2026)](#31-boeken-in-vreemde-valuta-k7-09-11-2026)
- [29. Financiële kengetallen en kasstroomoverzicht (KENGETAL-1 t/m KENGETAL-5, onderzoek 09-11-2026)](#29-financiële-kengetallen-en-kasstroomoverzicht-kengetal-1-tm-kengetal-5-onderzoek-09-11-2026)
- [30. Cluster K2b: margeregeling en invoer met vergunning artikel 23 gebouwd (09-11-2026)](#30-cluster-k2b-margeregeling-en-invoer-met-vergunning-artikel-23-gebouwd-09-11-2026)
- [32. Kassa: de btw in de dagboeking is de som van de btw per bonregel (KASSA-2, review 09-11-2026)](#32-kassa-de-btw-in-de-dagboeking-is-de-som-van-de-btw-per-bonregel-kassa-2-review-09-11-2026)
- [33. Onderzoek OPEN-2, OPEN-3, OPEN-4 en OPEN-6 (FISC-OPEN-2 t/m FISC-OPEN-6, 12-11-2026)](#33-onderzoek-open-2-open-3-open-4-en-open-6-fisc-open-2-tm-fisc-open-6-12-11-2026)
- [34. Eén cent verschil in voorbeeld 2 van het Handboek Loonheffingen 2026 §23.3.3 (FISC-OPEN-2a, 12-11-2026)](#34-eén-cent-verschil-in-voorbeeld-2-van-het-handboek-loonheffingen-2026-2333-fisc-open-2a-12-11-2026)
- [35. Onderzoek OPEN-15: bijtelling en minimumloon, kantineforfait 1c, RGS-code 1795 (FISC-OPEN-15a t/m 15c, 13-11-2026)](#35-onderzoek-open-15-bijtelling-en-minimumloon-kantineforfait-1c-rgs-code-1795-fisc-open-15a-tm-15c-13-11-2026)
- [42. Inkoop in vreemde valuta, kasstelsel en de afronding van de afdracht loonheffingen (K7-F4, SAL-AFR-1, onderzoek 15-11-2026)](#42-inkoop-in-vreemde-valuta-kasstelsel-en-de-afronding-van-de-afdracht-loonheffingen-k7-f4-sal-afr-1-onderzoek-15-11-2026)
- [36. Btw per tijdvak in de rapportbouwer (RAP-BTW-1, 15-11-2026)](#36-btw-per-tijdvak-in-de-rapportbouwer-rap-btw-1-15-11-2026)
- [37. Kassa: eisen van de Belastingdienst aan een afrekensysteem (KASSA-FISC-1 t/m KASSA-FISC-4, 15-11-2026)](#37-kassa-eisen-van-de-belastingdienst-aan-een-afrekensysteem-kassa-fisc-1-tm-kassa-fisc-4-15-11-2026)
- [38. Beleggingen overnemen: koersleeftijd, vreemde valuta en peiljaar (BELEG-7, onderzoek 16-11-2026)](#38-beleggingen-overnemen-koersleeftijd-vreemde-valuta-en-peiljaar-beleg-7-onderzoek-16-11-2026)
- [43. Loonparameters 2027: premies werknemersverzekeringen en minimumloon (onderzoek 17-11-2026)](#43-loonparameters-2027-premies-werknemersverzekeringen-en-minimumloon-onderzoek-17-11-2026)
- [44. Crypto: box 3, onderneming en btw (CRYPTO-FISC-1 t/m CRYPTO-FISC-5, onderzoek 17-11-2026)](#44-crypto-box-3-onderneming-en-btw-crypto-fisc-1-tm-crypto-fisc-5-onderzoek-17-11-2026)
- [45. Crypto in de onderneming: waardering, jaarrekening, btw en ontvangen crypto (CRYPTO-FISC-6 t/m CRYPTO-FISC-9, onderzoek 18-11-2026)](#45-crypto-in-de-onderneming-waardering-jaarrekening-btw-en-ontvangen-crypto-crypto-fisc-6-tm-crypto-fisc-9-onderzoek-18-11-2026)
- [39. Inkoopfactuur in vreemde valuta: koers voor de voorbelasting (K7-inkoop, besloten 12-11-2026)](#39-inkoopfactuur-in-vreemde-valuta-koers-voor-de-voorbelasting-k7-inkoop-besloten-12-11-2026)
- [40. Gebroken boekjaar: open punten bij de bouw (punt 47, 12-11-2026)](#40-gebroken-boekjaar-open-punten-bij-de-bouw-punt-47-12-11-2026)
- [41. Inkoopfactuur in vreemde valuta: onderzoek naar de koers voor de voorbelasting (MERGE-1130-OP-1, onderzoek 18-11-2026, ter bevestiging door de operator)](#41-inkoopfactuur-in-vreemde-valuta-onderzoek-naar-de-koers-voor-de-voorbelasting-merge-1130-op-1-onderzoek-18-11-2026-ter-bevestiging-door-de-operator)
- [46. Fiscale waarden voor de accountantsfuncties: onderzoek (ACC-60-FISC, 20-11-2026, voorstel ter bevestiging door de operator)](#46-fiscale-waarden-voor-de-accountantsfuncties-onderzoek-acc-60-fisc-20-11-2026-voorstel-ter-bevestiging-door-de-operator)
- [47. Stichting en vereniging: wettelijke en fiscale waarden 2026 (SV-FISC, onderzoek 20-11-2026, ter bevestiging door de operator)](#47-stichting-en-vereniging-wettelijke-en-fiscale-waarden-2026-sv-fisc-onderzoek-20-11-2026-ter-bevestiging-door-de-operator)
- [48. WKR-loonsom per aangiftejaar of per verloningsjaar: onderzoek naar de grondslag van MP-F9 (MP-F9-FISC, onderzoek 20-11-2026, advies ter bevestiging door de operator)](#48-wkr-loonsom-per-aangiftejaar-of-per-verloningsjaar-onderzoek-naar-de-grondslag-van-mp-f9-mp-f9-fisc-onderzoek-20-11-2026-advies-ter-bevestiging-door-de-operator)
- [NIEUW. Btw voor stichting en vereniging: codes voor art. 11 lid 1 onderdelen f, t en v en de fondswervingsgrenzen (FISC-SV8, onderzoek 20 en 21-11-2026, ter bevestiging door de operator)](#nieuw-btw-voor-stichting-en-vereniging-codes-voor-art-11-lid-1-onderdelen-f-t-en-v-en-de-fondswervingsgrenzen-fisc-sv8-onderzoek-20-en-21-11-2026-ter-bevestiging-door-de-operator)
- [NIEUW. ANBI, standaardformulier en vrijstelling Vpb: letterlijke controle op 21-11-2026 (SV-6-9-FISC)](#nieuw-anbi-standaardformulier-en-vrijstelling-vpb-letterlijke-controle-op-21-11-2026-sv-6-9-fisc)
- [NIEUW. Fiscale oudedagsreserve (FOR-1, onderzoek 23-11-2026)](#nieuw-fiscale-oudedagsreserve-for-1-onderzoek-23-11-2026)
- [NIEUW. Lijfrente: jaarruimte blijft invoer (LIJF-1, onderzoek 24-11-2026)](#nieuw-lijfrente-jaarruimte-blijft-invoer-lijf-1-onderzoek-24-11-2026)
- [NIEUW. Productie en magazijn: rekeningen, vervaardigingsprijs en telverschillen (PROD-3, PROD-15, MAG-4; onderzoek 25-11-2026, behoudende variant, ter bevestiging door de operator)](#nieuw-productie-en-magazijn-rekeningen-vervaardigingsprijs-en-telverschillen-prod-3-prod-15-mag-4-onderzoek-25-11-2026-behoudende-variant-ter-bevestiging-door-de-operator)
- [NIEUW. OSS-boekingsstroom en kasstelsel: de vier open punten van `docs/OSS-KASSTELSEL-ICP-FO.md` §3 (OSS-B1 t/m OSS-B4, onderzoek 25-11-2026, SCOPE-OSS-1)](#nieuw-oss-boekingsstroom-en-kasstelsel-de-vier-open-punten-van-docsoss-kasstelsel-icp-fomd-3-oss-b1-tm-oss-b4-onderzoek-25-11-2026-scope-oss-1)
- [49. Rekenhulp box 3: jaarkeuze 2023-2026 en de open punten van BELEG-7 (BELEG-8, besluit operator en onderzoek 25-11-2026)](#49-rekenhulp-box-3-jaarkeuze-2023-2026-en-de-open-punten-van-beleg-7-beleg-8-besluit-operator-en-onderzoek-25-11-2026)
- [NIEUW. Bronnenregister van de besluiten van 20 t/m 25-11-2026 en de onderhoudsregel van dit document (BRON-REG-1, 25-11-2026)](#nieuw-bronnenregister-van-de-besluiten-van-20-tm-25-11-2026-en-de-onderhoudsregel-van-dit-document-bron-reg-1-25-11-2026)
- [NIEUW. Vervolgonderzoek kasstelsel, productie en magazijn: eigen onderzoek in plaats van "laat een fiscalist bevestigen" (OSS-B3-V2, PROD-3-V2, PROD-15-V2, MAG-4-V2, PROD-9-FISC; onderzoek 28-11-2026)](#nieuw-vervolgonderzoek-kasstelsel-productie-en-magazijn-eigen-onderzoek-in-plaats-van-laat-een-fiscalist-bevestigen-oss-b3-v2-prod-3-v2-prod-15-v2-mag-4-v2-prod-9-fisc-onderzoek-28-11-2026)
- [NIEUW. Pro-rata-aftrek: afronding volgens de BTW-richtlijn, werkelijk gebruik en invoer van de omzet (PRO-08 t/m PRO-10, onderzoek 28-11-2026)](#nieuw-pro-rata-aftrek-afronding-volgens-de-btw-richtlijn-werkelijk-gebruik-en-invoer-van-de-omzet-pro-08-tm-pro-10-onderzoek-28-11-2026)
- [NIEUW. Gift of sponsoring bij een bijdrage van een bedrijf (GIFT-TEGENPRESTATIE-1-FISC, onderzoek 28-11-2026)](#nieuw-gift-of-sponsoring-bij-een-bijdrage-van-een-bedrijf-gift-tegenprestatie-1-fisc-onderzoek-28-11-2026)


## 3. Bronnen

Samengevoegd uit de vijf batches en T4, ontdubbeld. "Secundair" betekent: geen officiële bron; er wordt niet op geleund.

### 3.1 Wet- en regelgeving

| ID | Bron | URL |
|---|---|---|
| W-OB | Wet op de omzetbelasting 1968 (BWBR0002629), toestand 2026-01-01 | https://wetten.overheid.nl/BWBR0002629/2026-01-01 · XML: https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002629/2026-01-01_0/xml/BWBR0002629_2026-01-01_0.xml |
| W-UBOB | Uitvoeringsbesluit omzetbelasting 1968 (BWBR0002633), toestand 2026-01-01 | https://wetten.overheid.nl/BWBR0002633 · XML: https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002633/2026-01-01_0/xml/BWBR0002633_2026-01-01_0.xml |
| W-UBESCH | Uitvoeringsbeschikking omzetbelasting 1968 (BWBR0002634), toestand 2026-04-01 | https://wetten.overheid.nl/BWBR0002634/2026-04-01 · XML: https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002634/2026-04-01_0/xml/BWBR0002634_2026-04-01_0.xml |
| W-UITSL | Besluit uitsluiting aftrek omzetbelasting 1968 (BWBR0002636) | https://wetten.overheid.nl/BWBR0002636 |
| W-STB2004 | Stb. 2004, 267 (Uitvoeringsbesluit OB 1968, art. 5a: rekenkundig afronden) | https://zoek.officielebekendmakingen.nl/stb-2004-267.pdf |
| W-IB | Wet inkomstenbelasting 2001 (BWBR0011353), toestand 2026-01-01 | https://wetten.overheid.nl/BWBR0011353/2026-01-01 · XML: https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0011353/2026-01-01_0/xml/BWBR0011353_2026-01-01_0.xml |
| W-BW2 | Burgerlijk Wetboek Boek 2 (BWBR0003045), art. 362, 373, 395a–398 | https://wetten.overheid.nl/BWBR0003045 |
| W-STB2024 | Stb. 2024, 52 (verhoging grensbedragen BW 2) | https://zoek.officielebekendmakingen.nl/stb-2024-52.pdf |
| W-STB2025 | Stb. 2025, 438 (wettelijke rente 4% per 1-1-2026) | https://zoek.officielebekendmakingen.nl/stb-2025-438.html |
| W-BW6 | Burgerlijk Wetboek Boek 6 (BWBR0005289), art. 6:82, 6:83, 6:96, 6:119, 6:119a | https://wetten.overheid.nl/BWBR0005289 |
| W-WIK | Besluit vergoeding voor buitengerechtelijke incassokosten (BWBR0031432), toestand 2024-10-01 | https://wetten.overheid.nl/BWBR0031432/2024-10-01 |
| W-RL | BTW-richtlijn 2006/112/EG, geconsolideerd 2025-01-01 (art. 40, 41, 44, 138, 196) | https://eur-lex.europa.eu/legal-content/NL/TXT/HTML/?uri=CELEX:02006L0112-20250101 |

### 3.2 Belastingdienst

| ID | Bron | URL |
|---|---|---|
| BD-TOEL26 | Toelichting bij de btw-aangifte 2026 (OB 073-1T63FD) | https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf |
| BD-SUPPL | Toelichting bij de Suppletie btw (januari 2025) | https://download.belastingdienst.nl/belastingdienst/docs/toelichting_suppletie_btw_ob1431t21pl.pdf |
| BD-ICP24 | Toelichting digitale opgaaf intracommunautaire prestaties 2024 | https://download.belastingdienst.nl/belastingdienst/docs/toelichting-digitale-opgaaf-intracomm-pres-ob1291t41fd.pdf |
| BD-AFR | Btw-bedrag afronden | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/btw-bedrag_afronden |
| BD-INVUL | Ik moet btw-aangifte doen, hoe vul ik die in | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/ik-moet-btw-aangifte-doen-hoe-vul-ik-die-in |
| BD-FACT | Factuurstelsel | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/bereken_het_bedrag/hoe_berekent_u_het_btw_bedrag/factuurstelsel |
| BD-CORR | Aangifte corrigeren | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/aangifte_corrigeren/aangifte_corrigeren |
| BD-TIJDVAK | Over welk tijdvak moet ik btw-aangifte doen | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/wijziging-aangiftetijdvak-btw |
| BD-OSS | Btw melden via het eenloketsysteem (OSS) | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-melden-eenloketsysteem |
| BD-EUPART | Btw bij goederen aan EU-particulieren | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-goederen-eu-particulieren |
| BD-AFSTAND | Afstandsverkopen zoals e-commerce binnen de EU | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/afstandsverkopen-zoals-e-commerce-en-diensten-voor-particulieren-in-andere-eu-landen/afstandsverkopen-zoals-e-commerce-binnen-de-eu/ |
| BD-UNIE | Unieregeling: btw melden en betalen (gericht op ondernemers van buiten de EU) | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/internationaal/btw_voor_buitenlandse_ondernemers/e_commerce_en_diensten/ik_lever_goederen_die_al_in_de_eu_zijn_-_de_unieregeling/unieregeling_btw_melden_en_betalen/unieregeling_btw_melden_en_betalen |
| BD-KOR | Kleineondernemersregeling | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/kleineondernemersregeling/kleineondernemersregeling |
| BD-KOR-VW | Voorwaarden KOR | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/kor-voorwaarden |
| BD-KOR-AAN | Aanmelden voor de KOR | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/aanmelden-kor |
| BD-KOR-AF | Afmelden KOR | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/afmelden-kor |
| BD-KOR-BET | Wat betekent meedoen met de KOR | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/kleineondernemersregeling/wat-betekent-meedoen-met-de-kleineondernemersregeling/ |
| BD-KOR-2020 | KOR sinds 1 januari 2020 (alleen zoekresultaat) | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/nieuwe-kleineondernemersregeling/kleineondernemersregeling |
| BD-EUKOR | KOR in de EU (EU-KOR; alleen zoekresultaat) | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/kleineondernemersregeling-in-de-europese-unie-eu-kor |
| BD-VERLEG | Hoe werkt btw verleggen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/waarover_btw_berekenen/verleggingsregeling/hoe_werkt_btw_verleggen |
| BD-VERLEG-OA | Verlegging bij onderaanneming en personeel uitlenen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/waarover_btw_berekenen/verleggingsregeling/wanneer_btw_verleggen/bij_onderaanneming_en_personeel_uitlenen/verlegging_bij_onderaanneming_en_personeel_uitlenen |
| KG-VERLEG | Kennisgroep: reikwijdte verleggingsregeling (alleen zoekresultaat) | https://kennisgroepen.belastingdienst.nl/publicaties/kg210202511-reikwijdte-verleggingsregeling/ |
| BD-EUINK | Aangifte doen van goederen en diensten uit andere EU-landen (zoekresultaat) | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_afnemen_uit_andere_eu_landen/aangifte_doen/aangifte-doen-van-goederen-en-diensten-uit-andere-eu-landen |
| BD-INVOER | Vergunning artikel 23 aanvragen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/zakendoen_buiten_de_eu/aangifte_doen_als_u_zakendoet_buiten_de_eu/aangifte_doen_als_u_goederen_importeert_uit_niet_eu_landen/vergunning_artikel_23_aanvragen |
| BD-SUBS | Subsidies, schadevergoedingen en vrijwillige bijdragen (zoekresultaat) | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/waarover_btw_berekenen/bijzondere_omzet/subsidies_schadevergoedingen_en_vrijwillige_bijdragen |
| BD-MARGE | Margeregeling, en: u levert margegoederen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/bijzondere_regelingen/margeregeling/margeregeling · https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/factuureisen/aangepaste_regels_facturen/u_levert_margegoederen |
| BD-ONROEREND | Vrijstelling onroerende zaken | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/vrijstelling_onroerende_zaken |
| BD-WONING | Btw-tarief werkzaamheden aan woningen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/diensten_9_btw/werkzaamheden_aan_woningen/werkzaamheden_aan_woningen |
| BD-SPORT | Gelegenheid geven om te sporten | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/diensten_9_btw/sportbeoefening_waaronder_zwembaden_en_sauna/gelegenheid_geven_om_te_sporten/gelegenheid_geven_om_te_sporten |
| BD-KAS | Kasstelsel | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/bereken_het_bedrag/hoe_berekent_u_het_btw_bedrag/kasstelsel/kasstelsel |
| BD-KAS-WIE | Voor wie geldt het kasstelsel | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/bereken_het_bedrag/hoe_berekent_u_het_btw_bedrag/kasstelsel/voor_wie_geldt_het_kasstelsel |
| BD-KORTING | U geeft korting voor tijdige betalingen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/factuureisen/aangepaste_regels_facturen/u_geeft_korting_voor_tijdige_betalingen |
| BD-HERZ | Herziening btw-aftrek bij investeringsgoederen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aftrekken/belaste_en_vrijgestelde_omzet/inschatting_van_het_gebruik2/herziening_aftrek_bij_investeringsgoederen2/herziening_aftrek_bij_investeringsgoederen |
| BD-HERZ-DIENST | Btw-aftrek bij investeringsdiensten | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-aftrek-investeringsdiensten |
| BD-COMPUTER | Voorbeeld: computer gedeeltelijk bedrijfsvermogen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aftrekken/privegebruik/gemengd_gebruik/investeringsgoederen/roerende_investeringsgoederen/voorbeeld_computer_gedeeltelijk_bedrijfsvermogen |
| BD-VOORW | Voorwaarden investeringsregelingen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/inkomstenbelasting/inkomstenbelasting_voor_ondernemers/investeringsaftrek_en_desinvesteringsbijtelling/voorwaarden_investeringsregelingen |
| BD-DESINV | Desinvesteringsbijtelling | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/inkomstenbelasting/inkomstenbelasting_voor_ondernemers/investeringsaftrek_en_desinvesteringsbijtelling/desinvesteringsbijtelling |
| BD-AFSCHR | Hoe berekent u het bedrag van de afschrijving | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/inkomstenbelasting/inkomstenbelasting_voor_ondernemers/afschrijving/hoe_berekent_u_het_bedrag_van_de_afschrijving |
| BD-FISIN26 | Belastingdienst, Fiscale informatie 2026: winst-en-verliesrekening en balans (20% afschrijving; bodemwaarde) | https://www.belastingdienst.nl/wps/wcm/connect/fisin/fisin2026/winst_en_verliesrekening_en_balans |
| BD-PAND | Afschrijving bedrijfspand 2026 | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/inkomstenbelasting/veranderingen-inkomstenbelasting-2026/afschrijving-bedrijfspand-2026 |

### 3.3 Overige officiële bronnen

| ID | Bron | URL |
|---|---|---|
| BD-MBIJ | M-biljet IB 2025 (afrondregel hele euro's; algemene regel van het IB-formulier 2025, het formulier 2026 is niet gelezen) | https://odb.belastingdienst.nl/wp-content/uploads/2026/01/M-biljet-2025_90-versie.pdf (via DeepSeek [S-24]; niet zelf geopend) |
| RO-RENTE | Rijksoverheid, hoogte wettelijke rente | https://www.rijksoverheid.nl/documenten/vraag-en-antwoord/schulden/hoogte-wettelijke-rente |
| OP-BETAAL | Ondernemersplein, betalingstermijn, incassokosten en wettelijke rente | https://ondernemersplein.overheid.nl/wetten-en-regels/betalingstermijn-incassokosten-en-wettelijke-rente/ |
| SBR-NT16 | Belastingdienst taxonomie definities NT16.1 (2022) | https://www.sbr-nl.nl/sites/default/files/bestanden/taxonomie/NT16_BD_20220216%20Belastingdienst%20taxonomie%20definities.pdf |
| SBR-NT18 | Reporting Rules NT18 (aangifte omzetbelasting 2024) | https://www.sbr-nl.nl/sites/default/files/bestanden/taxonomie/NT18_BD_20231213.a%20Reporting%20Rules.pdf |
| EC-TEDB | TEDB-webservice van de Europese Commissie (`retrieveVatRates`, peildatum 2026-10-18) | https://ec.europa.eu/taxation_customs/tedb/ws/VatRetrievalService.wsdl |
| EC-RATES | Europese Commissie, *VAT rules and rates — VAT rates applied in EU member countries* (24-11-2026) | https://europa.eu/youreurope/business/finance-and-tax/vat/vat-rules-rates/index_en.htm |
| NAT-EE | Estonian Tax and Customs Board (EMTA), btw-tarieven | https://www.emta.ee |
| NAT-FI | Vero (Finland), *Rates of VAT* (9-11-2026) | https://www.vero.fi/en/businesses-and-corporations/taxes-and-charges/vat/rates-of-vat/ |
| NAT-IE | Revenue (Ierland), huidige btw-tarieven | https://www.revenue.ie/en/vat/vat-rates/search-vat-rates/current-vat-rates.aspx |
| NAT-DE | UStG § 12 (Duitsland) | https://www.gesetze-im-internet.de/ustg_1980/__12.html |
| NAT-FR | economie.gouv.fr, tarifs de TVA | https://www.economie.gouv.fr/particuliers/impots-et-fiscalite/gerer-mes-autres-impots-et-taxes/tva-quels-sont-les-taux-de-votre-quotidien |

### 3.4 Secundair (niet als grondslag gebruikt)

| ID | Bron | URL |
|---|---|---|
| SEC-LT | KPMG Litouwen, nieuwsbrief (verlaagd tarief 12% vanaf 2026-01-01) | https://kpmg.com/lt/lt/izvalgos/mokesciu-ir-teises-naujienlaiskiai/2025-lapkritis-gruodis.html |
| SEC-BW216 | Publicatie EUR met citaat art. 2:216 BW | https://repub.eur.nl/pub/114159/Repub-114159.pdf |
| SEC-KG-SOFT | Kennisgroep KG:209:2023:4 (ingetrokken; software als dienst) | https://kennisgroepen.belastingdienst.nl/publicaties/kg20920234-btw-tarief-online-software-voor-dyslectici/ |

## 4. Opgeloste tegenstrijdigheden tussen de batches

| # | Tegenstrijdigheid | Besluit en reden |
|---|---|---|
| C1 | **RA-10 en RA-15: vervanger van `HOOG-VERLEGGING-21`.** B2 stelt `VERLEGD-NL` met een nieuw tarieftype `verlegd` voor; B3 stelt `NUL-VERLEGGING-BINNENLAND` met 0% voor. Beide zetten de omzet in rubriek 1e. | **`VERLEGD-NL` met tarieftype `verlegd`.** 0% is het tarief van tabel II (W-OB art. 9 lid 2 onderdeel b); verlegging is een andere grondslag (W-OB art. 12 lid 5, W-UBOB art. 24b/24ba). Een 0%-code zou verlegging en het nultarief samenvoegen, de test die nul en vrijgesteld scheidt verstoren en de e-factuurcategorie verkeerd kiezen (verlegging is niet "Z"). De factuur moet "btw verlegd" vermelden (W-UBOB art. 24b lid 6); dat volgt uit het tarieftype. |
| C2 | **RA-05 `KOR-LAAG`.** Operatorbesluit 16-10-2026: "voorlopig laten staan". De research (B1) vindt geen grondslag. | **Verwijderen.** Onder de nieuwe regel van 18-10-2026 beslist de research. W-OB art. 25a lid 1 en 4 kennen alleen een vrijstelling, geen verlaagd tarief; een "Middelingsbesluit KOR" is in geen officiële bron gevonden. **De operator kan dit besluit overrulen**; dan blijft de rij staan en blijft de kern haar weigeren. Per 20-10-2026 is de rij verwijderd (F395; operatorbevestiging BV50). |
| C3 | **RA-11 en RA-15/RA-26: hoe de voorbelastingrubriek wordt vastgelegd.** B2: `btw_aangifte = verlegd` en de kern leidt 5b af. B3: een nieuwe kolom `rubriek_voorbelasting`. | **Beide, met de expliciete kolom als bron.** `rubriek_btw_aangifte` = de verschuldigde kant (2a, 4a of 4b), `rubriek_voorbelasting` = `5b` of `-`, en `btw_aangifte = verlegd` blijft de soort. Expliciet gaat vóór afleiden (CLAUDE.md §3.2: elke toestand heeft één duidelijke bron). |
| C4 | **RA-04 en RA-10: standaardcode op `4500` en `4911` (royalty).** B1: geen standaard, kiezen bij boeken. B2: `HOOG-21`. | **Geen standaard (B1).** De juiste code hangt af van de afnemer (NL: 21%; EU-ondernemer: `NUL-ICP-DIENST`). Een verplichte keuze is de strakkere regel. |
| C5 | **RA-09, RA-03 en RA-29: een "geen btw"-code.** B2 meldt dat een code "buiten de heffing" ontbreekt; B3 kiest een markering "buiten de btw" per post. | **Markering per regel, geen nieuwe btw-code.** Een code zonder tarief en zonder rubriek past niet in de codetabel en zou stil kunnen worden gekozen. De markering vraagt een reden en komt in het auditlog (RA-29); dezelfde markering gebruiken RA-03 (klasse A), RA-09 en RA-34. |
| C6 | **RA-01 en RA-17: welk OSS-tarief de app voorstelt.** B1: alleen voor landen met status `geverifieerd`. B3: alleen het standaardtarief automatisch. | **Beide voorwaarden.** De app stelt alleen het **standaardtarief** voor van een land waarvan die rij `geverifieerd` is; voor een verlaagd tarief, of een land dat `te-valideren` is, kiest of typt de gebruiker het tarief met bevestiging. |
| C7 | **RA-04 en RA-07: `VRIJ-VERHUUR-ONROEREND`.** Beide batches stellen de code voor; B2 voegt `VRIJ-LEVERING-ONROEREND` toe. | **Beide codes met de tekst uit B2.** Geen tegenspraak, alleen samenvoegen. |
| C8 | **RA-15 en RA-05: rubriek van `KOR-LAAG`.** B3 zet de rubriek op `ONBEKEND`. | Vervalt door C2 (rij verwijderd). |
| C9 | **RA-33 en RA-34: incassokosten na een deelbetaling.** B4 kiest het openstaande restant (lager, behoudend); een secundaire bron noemt de oorspronkelijke hoofdsom. | **Restant, met melding, zekerheid LAAG.** Er is geen officiële bron; de lagere vordering is de behoudende keuze tegenover de schuldenaar. |
| C10 | **T4 (`BTW-REGELINGEN.md` §2.1) en RA-lijst F5: KOR-aanmeldtermijn.** T4 noemt de termijn van 4 weken `ONBEKEND`; F5 citeert BD-KOR-AAN. | **4 weken vóór het tijdvak, zekerheid HOOG** (BD-KOR-AAN: "uiterlijk 4 weken vóór de ingangsdatum van de KOR"; W-OB art. 25a lid 5). |
| C11 | **RA-37 en S20: rubriek voor af te dragen btw-herziening.** Het eerste besluit zette de standaard op **1d**. De kruiscontrole met het DeepSeek-onderzoek ([`onderzoek/KRUISCONTROLE-DEEPSEEK.md`](onderzoek/KRUISCONTROLE-DEEPSEEK.md) §3.1) toont dat dit geen steun heeft. | **Standaard 1a bij een oorspronkelijke aftrek tegen 21%, 1b bij 9% (tarief van de oorspronkelijke aftrek); is het tarief onbekend, dan 1a met een waarschuwing. Te weinig afgetrokken: 5b.** Bron: BD-HERZ-DIENST ("een extra bedrag aan af te dragen btw, in rubriek 1"; in het voorbeeld "u telt € 20.580 op bij rubriek 1a"), BD-HERZ ("rubriek 1" en "rubriek 5b"), BD-TOEL26 p. 6. Rubriek 1d is volgens BD-TOEL26 privégebruik en wordt voor herziening nergens genoemd. De splitsing naar 1b bij 9% is een afleiding, geen letterlijke bronregel. **Zekerheid MIDDEL.** De code biedt `volgens_tarief` (standaard), 1a en 1b aan (S20); 1c, 1d en 1e zijn bewust uitgesloten: 1d is privégebruik, en 1c en 1e noemt geen bron voor een herziening. |
| C12 | **RA-32 en S14: bestemming van het resultaat bij een bv.** Het eerste besluit boekte direct naar `2450` "onverdeeld resultaat". | **Bv en eenpersoons-bv: de afsluiting boekt eerst naar `2460` "Eigen vermogen - resultaat boekjaar"; na het besluit van de algemene vergadering volgt een aparte memoriaalboeking naar `2450` of de bestemming.** Bron: W-BW2 art. 373 lid 1 onderdeel g ("niet verdeelde winsten, met afzonderlijke vermelding van het resultaat na belastingen van het boekjaar, voor zover de bestemming daarvan niet in de balans is verwerkt"); art. 362 lid 2. Zekerheid MIDDEL. Eenmanszaak (`3000`) en vof (geen standaard) ongewijzigd. De validatie "passief + RGS-prefix `BEiv`" blijft (gecorrigeerd in C13). |
| C13 | **F320: het RGS-prefix voor eigen vermogen was onjuist.** C12, S14, RA-32 en WP9 eisten een code die begint met `BLmdEmVcEnVe`. | **`BEiv`.** De officiële RGS 3.7 kent als hoofdrubriek voor eigen vermogen `BEiv` ("Groepsvermogen - Eigen vermogen - Kapitaal", niveau 2); `BLmdEmVcEnVe` bestaat niet in de taxonomie. De inhoudelijke eis (passief én een eigen-vermogens-RGS) verandert niet; alleen het prefix wordt gecorrigeerd. Bron: Referentiegrootboekschema, *Definitief RGS 3.7* (`https://www.referentiegrootboekschema.nl/sites/default/files/kennisbank/Definitief%20RGS%203.7.xlsx`, tab `Totaal-RGS3.7-def`, 4.963 codes, geraadpleegd 20-10-2026). Zekerheid HOOG (letterlijk in de bron). **Wijzigingen:** `crates/boekhoud-core/src/jaarafsluiting.rs` (prefix), de negen eigen-vermogensrijen in `data/grootboekschema/grootboekschema-zzp.csv` en `-mkb-uitbreiding.csv`, `data/rgs/rgs-taxonomie-structuur.csv` (opnieuw opgebouwd), de datamigratie `migrations/{sqlite,mysql}/032_rgs_eigen_vermogen.sql` (bestaande administraties met de oude seedcodes), `FUNCTIONEEL-DESIGN.md` §5.7.1, `docs/BEKENDE-BEPERKINGEN.md` §5, `docs/ROUTE-1.0.md` (V052), `docs/WERKVOORRAAD.md` (V052), `apps/web/src/i18n/nl.ts`, de infra-registratie en -tests (`opslag.rs`, `mysql.rs`, `tests.rs`) en de testgegevens. De seed blijft `te-valideren`; de prefix zelf is geverifieerd. |

## 5. Overzicht van alle nieuwe instellingen

"Geldigheidsdatum" betekent: de instelling krijgt `geldig_van`/`geldig_tot` per periode, zodat een wijziging de historie
niet herschrijft (CLAUDE.md §0.6 I3). Waar "nee" staat, wordt de gebruikte waarde wel bij de boeking of het
aangifteconcept bewaard.

| # | Instelling (gebruikerstekst) | Scope | Waarden | Standaard | Geldigheidsdatum | Zekerheid standaard | RA |
|---|---|---|---|---|---|---|---|
| S01 | Eenloketsysteem (OSS) gebruiken | per administratie | aan / uit | uit; ingangsdatum door de gebruiker | ja | HOOG (regeling op aanmelding) | RA-01, T4 |
| S02 | OSS-drempel bewaken | per administratie | aan / uit | aan; grens € 10.000 per kalenderjaar als data | nee (de grens zelf: ja) | HOOG (BD-EUPART) | RA-01 |
| S03 | Standaard btw-code per rekening | per administratie, per rekening, inkoop of verkoop | code van de juiste richting, of leeg ("kiezen bij boeken") | indeling A/B/C/S uit RA-03 en RA-04 | nee (wijziging in het auditlog) | MIDDEL | RA-03, RA-04 |
| S04 | Kleineondernemersregeling (KOR) toepassen | per administratie (bestaande vlag) | aan / uit | uit; ingangsdatum door de gebruiker | ja | HOOG | RA-05, T4 |
| S05 | Margeregeling standaard toepassen (wederverkoper gebruikte goederen) | per administratie, overschrijfbaar per verkoopregel | ja / nee | nee | nee | HOOG (W-OB art. 28b lid 2, 28f lid 1) | RA-08 |
| S06 | Vergunning artikel 23 (btw bij invoer verleggen) | per administratie | ja / nee | nee | ja | HOOG (BD-INVOER) | RA-11 |
| S07 | Sportvrijstelling toepassen (de organisatie beoogt geen winst) | per administratie | ja / nee | nee | ja | HOOG (W-OB art. 11 lid 3 en 4) | RA-14 |
| S08 | Zakelijk gebruik (%) bij gemengd gebruik | per rekening of activum | 0 tot en met 100 | **geen standaard, gebruiker kiest** | ja (per boekjaar) | ONBEKEND (feitelijk gegeven) | RA-12 |
| S09 | Afronden btw-aangifte | per administratie; vastgelegd per aangifteconcept | Rekenkundig / In uw voordeel | Rekenkundig | nee | MIDDEL | RA-19 |
| S10 | Onbevestigde btw-code toestaan na eigen bevestiging | per administratie | Nee / Ja | Nee (blokkade) | nee | LAAG (productbeleid) | RA-24 |
| S11 | Meetmethode correctiegrens | per administratie | Alle correcties bij elkaar, zonder salderen / Per aangiftetijdvak van de fout / Per fout | Alle correcties bij elkaar, zonder salderen | nee (grens € 1.000 als data: ja) | LAAG (behoudend) | RA-28 |
| S12 | Omzet zonder btw-code | per administratie | Blokkeert / Waarschuwing | Blokkeert | nee | MIDDEL | RA-29 |
| S13 | Verhoogde grensbedragen toepassen op boekjaar 2023 | per administratie (alleen als de app jaarrekeningen over 2023 maakt) | ja / nee | nee | nee | HOOG (W-STB2024 art. 4 lid 3: "kan") | RA-18 |
| S14 | Rekening voor resultaatverwerking bij jaarafsluiting | per administratie | passiefrekening met eigen-vermogens-RGS (`BEiv…`; C13) | eenmanszaak `3000`; bv en eenpersoons-bv `2460` (resultaat boekjaar; na het AVA-besluit verplaatsen naar `2450`, C12); vof geen standaard | nee | MIDDEL | RA-32 |
| S15 | Standaard betaaltermijn | per administratie, apart voor consument en zakelijk | dagen | zakelijk 30; consument 14; waarschuwing boven 60 zakelijk | nee | zakelijk HOOG (W-BW6 art. 6:119a lid 2); consument LAAG | RA-33 |
| S16 | Termijn aanmaning zakelijk | per administratie | 1 tot en met 30 dagen | 14 | nee | LAAG | RA-33 |
| S17 | Vervaldatum is fatale termijn bij consumenten | per administratie | ja / nee | nee | nee | MIDDEL (W-BW6 art. 6:83 sub a) | RA-33 |
| S18 | Afboekgrens betalingsverschil | per administratie | bedrag of leeg | leeg (geen grens; bevestiging blijft verplicht) | nee | ONBEKEND (geen bron) | RA-34 |
| S19 | Rekening betalingskorting verkoop en inkoop | per administratie | resultaatrekening | verkoop: geen; inkoop: voorstel `7220` | nee | LAAG | RA-34 |
| S20 | Rubriek voor af te dragen btw bij btw-herziening | per administratie | `volgens_tarief` / 1a / 1b (1c, 1d en 1e uitgesloten, zie C11) | `volgens_tarief`: 1a bij een oorspronkelijke aftrek tegen 21%, 1b bij 9%; tarief onbekend: 1a met zichtbare waarschuwing, ook in het auditlog (C11) | nee, nog niet: de instelling heeft geen geldigheidsdatum per aangiftejaar (F144) | MIDDEL | RA-37 |
| S21 | Rekeningen voor de btw-herziening | per administratie en per activagroep | rekeningen | te vorderen btw `1302`, te betalen btw `2100`, resultaat `4902`/`8400` van de groep | nee | LAAG | RA-37 |
| S22 | Vrijgestelde verkoop met recht op aftrek (art. 15 lid 2 Wet OB) | per afstoting | ja / nee | nee | nee | HOOG basis, MIDDEL uitzondering | RA-36 |
| S23 | Standaard startconventie voor nieuwe activa | per administratie, overschrijfbaar per activum | volle maand / per dag naar rato / vanaf maand na aanschaf | volle maand | nee | LAAG tot MIDDEL | RA-38 |
| S24 | Standaard afschrijvingsmethode per groep | per activagroep | lineair / degressief / eenmalig / naar productie / niet afschrijven | lineair; grond: niet afschrijven; **geen standaard looptijd en geen standaard degressief percentage** | nee | HOOG voor grond (BD-PAND) | RA-38 |
| S25 | Herzieningssoort per groep | per activagroep (data), overschrijfbaar per activum | roerend / onroerend / geen | gebouwen en grond onroerend; machines, inventaris, vervoermiddelen, IT roerend; software geen | ja | MIDDEL (software MIDDEL tot LAAG) | RA-38 |
| S26 | Waarschuwen bij afschrijving boven 20% van de aanschafkosten per jaar | algemeen | aan / uit | aan | nee | HOOG (BD-AFSCHR) | RA-38 |
| S27 | Datum verplichting aangegaan (KIA) | per activum | datum of leeg | leeg = aanschafdatum, met aandachtspunt | nee | HOOG (W-IB art. 3.43 lid 1) | RA-35 |
| S28 | Betaald per 31 december van het investeringsjaar | per activum (alleen als nog niet in gebruik) | bedrag of leeg | leeg = 0 (behoudend) | nee | HOOG (W-IB art. 3.44 lid 1) | RA-35 |
| S29 | Uitgesloten van KIA (bestaat al) | per activum | ja / nee | nee; activagroep `grond` automatisch ja (W-IB art. 3.45 lid 1 b); helptekst noemt ook woonhuizen en personenauto's (art. 3.45 lid 1 c en d) | nee | MIDDEL | RA-35 |
| S30 | Toegepast bijtellingspercentage | per activum | percentage | berekend: KIA van het jaar / totaal investeringsbedrag van dat jaar | nee | MIDDEL tot LAAG | RA-35 |
| S31 | Kasstelsel toepassen | per administratie (bestaande vlag) | aan / uit | uit | ja | HOOG (op verzoek of verplicht per branche) | T4 |
| S32 | Verlegging-vlag (hint voor de plausibiliteitscontrole) | per administratie (bestaande vlag) | aan / uit | uit | nee (verlegging is per transactie) | HOOG (BD-VERLEG) | T4 |

## 6. Besluiten per punt

Per punt: vraag, besluit, zekerheid, bronnen, instelling, benodigde wijzigingen en status. Paden zijn relatief aan de
repository.

<a id="ra-01"></a>
### RA-01 — OSS: btw-code en rekening 4190

- **Vraag:** krijgt OSS-omzet (rekening `4190`) een btw-code, en met welk tarief?
- **Besluit:** **geen** OSS-rij in `btw-codes-2026.csv`. OSS wordt een aparte boekingsstroom: per verkoopregel land en
  tarief; grondslag op `4190`; de buitenlandse btw op een nieuwe balansrekening "Te betalen btw eenloketsysteem (OSS)"
  (nummer en RGS `TE VALIDEREN`). Deze omzet komt niet in de gewone aangifte (BD-TOEL26 1a: "Omzet eenloketsysteem niet
  invullen"). Tariefvoorstel volgens C6. Kwartaaloverzicht als export (land, tarief, grondslag, btw, in euro); **geen
  elektronisch indienen** (I7). Tot de stroom gebouwd is: `4190` zonder code en boeken op `4190` met een btw-code wordt
  geweigerd met een Nederlandse melding. Drempelbewaking: informatieve melding boven € 10.000 per kalenderjaar.
- **Zekerheid:** HOOG (drempel € 10.000, rubriek 1 onder de drempel, tarief van het land van de klant, melding per kwartaal:
  BD-EUPART, BD-OSS); MIDDEL (termijnen, BD-UNIE is voor niet-EU-ondernemers); ONBEKEND (tarieven van niet-geverifieerde
  lidstaten, ingangsdatum voor een NL-ondernemer).
- **Bronnen:** BD-EUPART, BD-OSS, BD-UNIE, BD-AFSTAND, BD-TOEL26.
- **Instelling:** S01, S02.
- **Wijzigingen:** ADR "OSS-boekingsstroom" (nieuw datamodel); `FUNCTIONEEL-DESIGN.md` §5.6 en `GENERATIE-CATALOGUS.md`;
  toelichting `4190` in de MKB-uitbreiding; tabel `oss_regel` met migratie; drempel als datarij met `geldig_van` en
  bron-URL; `BTW-REGELINGEN.md` B3/B10 bijwerken.
- **Status:** BESLOTEN (research 18-10-2026). Data `te-valideren`; drempel mag `geverifieerd` zodra hij als rij met bron-URL
  staat.

<a id="ra-02"></a>
### RA-02 — Rekening 7001 en verlegging binnen de EU

- **Vraag:** is `7001` binnenlandse inkoop (21%) of een EU-dienst met verlegging?
- **Besluit:** splitsen. `7001` = binnenlandse inkoop dienstverlening, voorstelcode `INKOOP-21`, toelichting "Binnenlandse
  leveranciers; EU-diensten op 7002". Nieuwe rekening `7002` "Inkoop - diensten uit andere EU-lidstaat (btw verlegd)",
  voorstelcode `INKOOP-EU-DIENST-21` (RA-11; rubriek 4b + 5b; diensten aan onroerende zaken naar 2a). Controle bij
  boeken: btw-nummer leverancier aanwezig, geen btw-bedrag op de factuur. Toelichting "Rubriek 8" bij `7102` wordt "4b/5b".
- **Zekerheid:** HOOG (plaats van dienst W-OB art. 6 lid 1; heffing bij afnemer art. 12 lid 2, of lid 3 als de afnemer
  geen Nederlands btw-identificatienummer heeft — correctie 20-10-2026, §14.4; rubriek 4b/5b); MIDDEL (splitsing als
  ontwerp); ONBEKEND (aanhef van art. 12 lid 3 met de voorwaarden).
- **Bronnen:** W-OB art. 6, 12, 15; BD-EUINK; BD-VERLEG; BD-TOEL26.
- **Instelling:** nee (verlegging is per transactie; de rekeningcode valt onder S03).
- **Wijzigingen:** `grootboekschema-mkb-uitbreiding.csv` (rij `7001`, nieuwe rij `7002`); rijtelling in `data/README.md` en
  de tests die het aantal bewaken.
- **Status:** BESLOTEN (research 18-10-2026). Nieuwe rij `te-valideren`.

<a id="ra-03"></a>
### RA-03 — Standaard btw-codes op kosten- en balansrekeningen

- **Vraag:** welke standaardcode (of geen) hoort bij elke rekening?
- **Feit:** de app gebruikt de kolommen `standaard_btw_*` nu **niet** (`crates/boekhoud-app/src/boeken.rs`,
  `richt_rekeningschema_in`); codes worden per boekregel gekozen.
- **Besluit:** een standaardcode is een **voorstel** dat vooraf wordt ingevuld en altijd wijzigbaar is; de code op de
  factuur wint (W-OB art. 15 lid 1 onderdeel a). Indeling van de 271 rekeningen (volledige lijst: het voorstel per rekening
  uit batch B1, over te nemen in beide schema's; incassokosten `7602` verschuiven door de kruiscontrole van klasse C naar B, zie hieronder; de aantallen per klasse worden bij uitvoering opnieuw geteld):
  - **A, geen code (151):** alle balans- en memorekeningen, lonen en premies, afschrijvingen, rente, verzekeringen
    (art. 11 lid 1 onderdeel k), bankkosten (onderdeel j), belastingen, boetes, niet-aftrekbare btw zelf.
  - **B, `INKOOP-21` als voorstel (29):** overwegend 21%-prestaties van andere ondernemers.
  - **C, leeg, kiezen verplicht (58):** tarief of aftrekbaarheid hangt van de factuur af (huur, software, reizen, energie,
    inkoop goederen, PSP, contributies).
  - **S, vaste code (2):** `7102` → `INKOOP-EU-GOED-21`, `7103` → `INKOOP-INVOER-21` (namen volgens RA-11).
  - **Incassokosten `7602` (kruiscontrole DeepSeek, AANVULLEND):** btw-belast, want W-OB art. 11 lid 1 onderdeel j onder 2°
    sluit "de invordering van schuldvorderingen" uit van de vrijstelling; voorstelcode `INKOOP-21` (klasse B). Zekerheid MIDDEL
    (wetstekst zelf gelezen; toepassing op dit kostensoort afgeleid). PSP-kosten, coworking en `6410` blijven ONBEKEND (klasse C).
  - **Structuurregel (datatest):** inkoopcode alleen op `kosten`, verkoopcode alleen op `opbrengst`, nooit beide.
  - **KOR aan (S04):** geen aftrekbare inkoopcode als voorstel.
- **Zekerheid:** HOOG voor de onderliggende regels (art. 15 lid 1 a, art. 11 lid 1 b, j, k; BD-KOR-BET "U trekt de btw over
  uw zakelijke kosten en investeringen niet af"); MIDDEL voor de indeling per rekening; LAAG voor PSP, coworking en
  `6410`.
- **Bronnen:** W-OB art. 11 (ook lid 1 j 2°), 15; BD-KOR-BET; BD-TOEL26 5b.
- **Instelling:** S03 (eenmalig overgenomen bij inrichten, daarna van de gebruiker; herinrichten overschrijft niet).
- **Wijzigingen:** beide schema-CSV's volgens het voorstel per rekening; veld of tabel `rekening_btw_standaard` met migratie
  (SQLite en MySQL; geen bestaande migratie wijzigen); `Rekeningschema::uit_csv` leest en valideert; `RekeningWijziging`;
  voorinvulling in de boekformulieren; test `rekeningschema_inrichten_zonder_btw_standaarden_en_herhaalbaar` omdraaien;
  `data/README.md`. **Schemawijziging → expert-review (CLAUDE.md §0.9 punt 7).**
- **Status:** BESLOTEN (research 18-10-2026). Alle rijen blijven `status_btw_koppeling = te-valideren`.

<a id="ra-04"></a>
### RA-04 — Opbrengstrekeningen met onlogische codes

- **Vraag:** welke verkoopcode hoort bij elke opbrengstrekening, en wat gebeurt met inkoopcodes op opbrengstrekeningen?
- **Besluit:**
  - **Behouden als voorstel:** `4000 4010 4100 4200` `HOOG-21`; `4020` `LAAG-09`; `4030` `NUL-ICP-GOED`; `4040`
    `NUL-ICP-DIENST`; `4050` `NUL-EXPORT`; `4060` `KOR-VRIJ`; `4130` `VRIJ-ZORG`; `4140` `VRIJ-ONDERWIJS`; `4150` `VRIJ-FIN`;
    `4170` volgens S07 (`VRIJ-SPORT` of `LAAG-SPORT-09`).
  - **Geen standaard, kiezen bij boeken:** `4070 4105 4160 4300 4400 4500 4600 4900 4910 4911 8994 9700` (C4).
  - **Geen code, geen prestatie (resultaat):** `4901` schadevergoeding, `4902` boekwinst vaste activa, `4903` koerswinst,
    `8200` renteopbrengst, `9600` winst verkoop deelneming.
  - Inkoopkolom op opbrengstrekeningen altijd leeg. `NUL-EXPORT` alleen op `4050`. Naam `4400` zonder "(9%)".
  - Nieuwe codes `VRIJ-VERHUUR-ONROEREND` en `VRIJ-LEVERING-ONROEREND` (RA-07, C7).
- **Zekerheid:** HOOG (uitvoer = tabel II onderdeel a post 2; verhuur vrijgesteld met keuze; krediet vrijgesteld); MIDDEL
  (subsidie, per-rekening-uitkomst); LAAG/ONBEKEND (schadevergoeding per geval, overdracht deelneming).
- **Bronnen:** W-OB art. 9, 11, tabel II; BD-SUBS; BD-TOEL26 3a.
- **Instelling:** S03 (verkoopkant).
- **Wijzigingen:** verkoopkolom in beide schema's; naam `4400`; codes volgens RA-07; test op de structuurregel.
- **Status:** BESLOTEN (research 18-10-2026). Gewijzigde rijen `te-valideren`.

<a id="ra-05"></a>
### RA-05 — KOR-LAAG

- **Vraag:** bestaat een verlaagd tarief onder de KOR?
- **Besluit:** **nee; de rij `KOR-LAAG` wordt verwijderd** (C2). `KOR-VRIJ` (W-OB art. 25a lid 1) dekt de KOR. Bij KOR aan
  (S04) biedt de app als verkoopcode alleen `KOR-VRIJ`, geen aftrekbare inkoopcode, rubriek `-`, geen btw op de factuur
  (art. 25a lid 4). **Afwijking van het operatorbesluit 16-10-2026; de operator kan overrulen.**
- **Zekerheid:** HOOG (vrijstelling, geen aftrek, geen factuurvermelding, € 20.000, oude regeling was een korting en is
  vervallen); ONBEKEND ("Middelingsbesluit KOR": niet gevonden).
- **Bronnen:** W-OB art. 25a; BD-KOR-VW; BD-KOR-BET; BD-KOR-2020; BD-TOEL26 p. 8.
- **Instelling:** S04 (bestaande vlag, krijgt geldigheidsdatum).
- **Wijzigingen:** rij verwijderen (de rij is nooit overgenomen, dus I3 geldt niet; vastleggen in `VOORTGANG.md` en
  `docs/BRONNEN-FISCALE-WIJZIGINGEN.md` §I); kerntest `bekende_dataafwijking_kor_laag_wordt_gedetecteerd_en_niet_geraden`
  omzetten naar "geen rij met een niet-numeriek tarief" (een handmatig toegevoegde rij blijft geweigerd);
  `btw_codes_geweigerd` leeg; web-fixture en test "Niet overgenomen btw-code" aanpassen; opmerking `KOR-VRIJ` aanvullen met
  lid 4.
- **Status:** BESLOTEN (research 18-10-2026). `KOR-VRIJ` stond `te-valideren` tot de opmerking was aangevuld;
  die aanvulling is op 25-11-2026 gedaan en de rij staat nu op `geverifieerd` (zie `docs/btw-verificatie/KOR-GROEP.md`).

<a id="ra-06"></a>
### RA-06 — VRIJ-NOTARIS

- **Vraag:** is er een btw-vrijstelling voor notariële diensten?
- **Besluit:** **nee; rij verwijderen.** Notariële diensten gebruiken `HOOG-21` (W-OB art. 9 lid 1). Zolang de rij bestaat
  rekent de software ten onrechte zonder btw; daarom staat dit punt in werkpakket 1.
- **Zekerheid:** HOOG (art. 11 lid 1 onderdelen a t/m w volledig gelezen; geen vrijstelling).
- **Bronnen:** W-OB art. 9, 11.
- **Instelling:** nee.
- **Wijzigingen:** CSV-rij weg; `crates/boekhoud-efactuur/src/categorie.rs` (vertaling en testlijst); `crates/boekhoud-efactuur/README.md`;
  `FUNCTIONEEL-DESIGN.md` vrijstellingenlijst (ook spelfout "notarisele"); `ai/prompts/70-btw-tariefbepaling.md` en eval 70
  opnieuw valideren; tellingen in `crates/boekhoud-core/tests/seed_data.rs`.
- **Status:** BESLOTEN (research 18-10-2026). Open (INFORMATIONAL): doorbelaste kadasterkosten en leges `ONBEKEND`.

<a id="ra-07"></a>
### RA-07 — VRIJ-WONING ("Sociale woningbouw")

- **Vraag:** welke echte vrijstellingsgrond hoort bij onroerende zaken?
- **Besluit:** `VRIJ-WONING` vervangen door `VRIJ-LEVERING-ONROEREND` (art. 11 lid 1 onderdeel a) en `VRIJ-VERHUUR-ONROEREND`
  (onderdeel b). Nieuwbouw tot 2 jaar na eerste ingebruikneming, bouwterrein en belaste keuzes: `HOOG-21`. Woningen kunnen
  niet belast worden verhuurd. Per factuurregel vraagt de UI "Eerste ingebruikneming meer dan 2 jaar geleden?" en
  "Verhuur als woning?", zonder standaard.
- **Zekerheid:** HOOG (grondslagen); MIDDEL (uitzonderingen b 1 t/m 4 niet als aparte codes).
- **Bronnen:** W-OB art. 11 lid 1 a, b, lid 5; BD-ONROEREND.
- **Instelling:** nee (vraag per regel, geen standaard).
- **Wijzigingen:** twee CSV-rijen (tekst uit batch B2), oude rij weg; `categorie.rs`; README efactuur; `FUNCTIONEEL-DESIGN.md`
  en prompt 70 ("sociale woningbouw" → "levering en verhuur van onroerende zaken").
- **Status:** BESLOTEN (research 18-10-2026). Nieuwe rijen `te-valideren`.

<a id="ra-08"></a>
### RA-08 — VRIJ-TWEEDEHANDS (margeregeling)

- **Vraag:** hoe wordt de margeregeling gemodelleerd?
- **Besluit:** `VRIJ-TWEEDEHANDS` verwijderen. Nieuwe verkoopcodes `MARGE-21` (rubriek 1a) en `MARGE-09` (1b) met
  rekenmethode `marge`: btw over de winstmarge, geen btw op de factuur (W-OB art. 28h lid 2), vermelding "bijzondere
  regeling - gebruikte goederen", negatieve marge geeft geen btw en geen aftrek. Keuze per levering (art. 28f lid 1).
  Tot de margeberekening is gebouwd, **blokkeert** de aangifte deze codes (geen stille nul).
  > **Bijgewerkt 19-11-2026 (MARGE-TEKST-1 in `docs/BESLUITEN.md`):** de margeberekening is gebouwd
  > (K2-MARGE-1, K2-MARGE-2) en de aangifte deelt `MARGE-21`/`MARGE-09` in via de margeboeking. De
  > blokkade geldt alleen nog in de gewone boekingspaden; de zin hierboven is daarmee vervallen.
- **Zekerheid:** HOOG (art. 28b, 28e, 28f, 28h; BD-TOEL26 1a/1b); MIDDEL (tarief over de marge = gewone tarief van het goed);
  ONBEKEND (formule "marge inclusief btw"; UNCL5305-categorie voor e-facturen).
- **Bronnen:** W-OB art. 28b–28h; BD-TOEL26; BD-MARGE.
- **Instelling:** S05.
- **Wijzigingen:** CSV (rij weg, twee rijen erbij; nieuwe waarde `marge` in `btw_aangifte`: contractwijziging); `categorie.rs`
  `NIET_ONDERSTEUND`; rekenkern margeberekening (werkpakket 10); `docs/BTW-AANGIFTE-BEREKENING.md`.
- **Status:** BESLOTEN (research 18-10-2026). Nieuwe rijen `te-valideren`.

<a id="ra-09"></a>
### RA-09 — NUL-GERECHT

- **Vraag:** bestaat een 0%-tarief voor gerechtelijke kosten?
- **Besluit:** **nee; rij verwijderen.** Doorbelaste proces- of incassokosten krijgen geen verzonnen code: de gebruiker
  volgt de onderliggende prestatie of markeert de regel "buiten de btw" met reden (C5).
- **Zekerheid:** HOOG (tabel II volledig gelezen, geen grondslag); LAAG voor de btw-behandeling van die vergoedingen.
- **Bronnen:** W-OB art. 9 lid 2 onderdeel b, tabel II; W-BW6 art. 6:96; W-WIK.
- **Instelling:** nee.
- **Wijzigingen:** CSV-rij weg; `categorie.rs`; README efactuur; `seed_data.rs` (uitzondering `ONBEKEND`),
  `crates/boekhoud-core/tests/btw_aangifte.rs` (R02-test met een synthetische rij), `crates/boekhoud-core/tests/vaste_activa.rs`;
  `docs/BTW-AANGIFTE-BEREKENING.md` voorbeelden.
- **Status:** BESLOTEN (research 18-10-2026).

<a id="ra-10"></a>
### RA-10 — HOOG-VERLEGGING-21 (verkoop)

- **Vraag:** hoe worden verkopen met verlegde btw gemodelleerd?
- **Besluit:** `HOOG-VERLEGGING-21` verwijderen. Binnenland: nieuwe code **`VERLEGD-NL`** met tarieftype `verlegd`, rubriek
  1e, geen btw bij de verkoper, factuur met "btw verlegd" en het btw-nummer van de afnemer (C1). EU-diensten:
  `NUL-ICP-DIENST` (3b); EU-goederen: `NUL-ICP-GOED` (3b).
- **Zekerheid:** HOOG (W-OB art. 12 lid 5; W-UBOB art. 24b lid 5 en 6, art. 24ba; BD-TOEL26 1e en 3b); MIDDEL (tarieftype als
  modelkeuze; e-factuurcategorie `AE`, EN 16931 niet gelezen).
- **Bronnen:** W-OB art. 6, 12; W-UBOB art. 24b, 24ba; W-RL art. 44, 196; BD-TOEL26; BD-VERLEG.
- **Instelling:** nee (feitelijk per transactie). Een vlag per relatie "btw verlegd voor mijn prestaties" is een latere optie.
- **Wijzigingen:** CSV (rij weg, `VERLEGD-NL` erbij); `Tarief::Verlegd` in de kern; balansrekeningen `1201 1250 1350 2150 2170`
  zonder code (RA-03); `4500`/`4911` geen standaard (C4); `docs/API-ONTWERP.md` voorbeeldregel; `vaste_activa.rs`-test;
  `docs/BTW-AANGIFTE-BEREKENING.md`; README efactuur. **Contractwijziging (tarieftype) → expert-review.**
- **Status:** BESLOTEN (research 18-10-2026). Nieuwe rij `te-valideren`.

<a id="ra-11"></a>
### RA-11 — Inkoopcodes voor verlegging en invoer

- **Vraag:** hoe worden aftrekbare inkopen met verlegde btw en invoer gemodelleerd?
- **Besluit:** inkoopcodes met verlegging krijgen het **Nederlandse tarief** (geen "vrijgesteld"), aftrekbaar `ja`,
  `btw_aangifte = verlegd`, `rubriek_btw_aangifte` = 2a, 4a of 4b en `rubriek_voorbelasting = 5b` (C3). Nieuwe codes (met
  `-09`-varianten waar tabel I geldt): `INKOOP-VERLEGD-NL-21` (2a), `INKOOP-EU-GOED-21` (4b), `INKOOP-EU-DIENST-21` (4b),
  `INKOOP-NIETEU-DIENST-21` (4a), `INKOOP-INVOER-21` (btw aan de Douane betaald; rubriek `-`, voorbelasting 5b),
  `INKOOP-INVOER-VERLEGD-21` (4a, met vergunning artikel 23). Weg: `INKOOP-VERLEGGING-EU`, `-BOUW`, `-RIJKS` (geen grondslag:
  art. 12 heeft geen lid 6 en W-UBOB noemt geen Rijk), `INKOOP-BUITEN-EU`.
- **Zekerheid:** HOOG (mechaniek en rubrieken: BD-TOEL26 2a, 4a, 4b, 5b; W-OB art. 1, 12, 15, 17a–17d, 20, 23); MIDDEL
  (9%-varianten); ONBEKEND (aftrekvoorwaarden bij invoer in de ministeriële regeling; verplichte verlegging bij invoer in
  bijlage A W-UBESCH).
- **Naschrift 22-11-2026:** de twee ONBEKEND-punten zijn voor de invoercodes gesloten. De aftrekvoorwaarde staat in
  art. 10 Uitvoeringsbeschikking OB 1968; bijlage A bij die beschikking is gelezen en art. 17a is als aanwijzingsroute
  toegevoegd. Zie `docs/btw-verificatie/INKOOP-INVOER-GROEP.md`.
- **Bronnen:** W-OB; W-UBOB art. 24b, 24ba; W-RL art. 40; BD-TOEL26; BD-INVOER; BD-VERLEG-OA.
- **Instelling:** S06.
- **Wijzigingen:** CSV-rijen (tekst uit batch B2); codetabelvalidatie accepteert `verlegd` en `marge`; aangifte rekent 2a, 4a
  en 4b (werkpakket 2); tests `crates/boekhoud-core/tests/inkoop.rs` (verwachting omdraaien) en
  `crates/boekhoud-app/src/tests_inkoop.rs`; grootboek `7102`–`7105` (`7104` "Rijksoverheidsopdrachten": geen btw-code);
  "Rubriek 8" bij `7102` corrigeren. **Contractwijziging → expert-review.**
- **Status:** BESLOTEN (research 18-10-2026). Nieuwe rijen `te-valideren`.

<a id="ra-12"></a>
### RA-12 — Basisregel per code

- **Vraag:** welk wetsartikel hoort bij elke code?
- **Besluit:** de basisregels uit de tabel van batch B2 overnemen; `TE VALIDEREN (was: ...)` verdwijnt waar de zekerheid HOOG
  is. Wijzigingen ten opzichte van nu: `NUL-ICP-DIENST` → "Wet OB 1968 art. 6 lid 1; BTW-richtlijn art. 44 en 196";
  `NUL-VISSERIJ` → tabel II onderdeel a post 3 en 4 en onderdeel b post 1; `VRIJ-ZORG` → art. 11 lid 1 c en g; `VRIJ-SPORT` →
  art. 11 lid 1 e jo. lid 3 en 4; `INKOOP-PARTICULIER` → art. 15 lid 1 jo. W-UITSL art. 1 en art. 15 lid 5, naam "Inkoop - btw
  niet aftrekbaar (privégebruik of uitgesloten kosten)"; `INKOOP-GEMOED` → art. 15 lid 1 en 6 jo. W-UBESCH art. 11–13a, tarief
  21%, aftrekbaar `gedeeltelijk` (nieuwe waarde), opmerking "auto 2.3." weg (geen bron). Vervallen codes: zie RA-05 t/m
  RA-11.
- **Zekerheid:** HOOG voor de artikelen; MIDDEL voor "privé" bij `INKOOP-PARTICULIER`.
- **Bronnen:** W-OB; W-UITSL; W-UBESCH; W-RL.
- **Instelling:** S08 (zakelijk gebruik bij gemengd gebruik, geen standaard).
- **Wijzigingen:** CSV-kolom `basisregel`; de nieuwe contractwaarde `gedeeltelijk` in
  `voorbelasting_aftrekbaar` is met het naschrift van 27-11-2026 **vervallen**. De splitsing gebeurt op
  regelniveau; de kern houdt `voorbelasting_aftrekbaar = nee` voor het niet-aftrekbare deel.
- **Status:** BESLOTEN (research 18-10-2026). De tarief-, rubriek- en basisregelcontrole is per code in
  `docs/btw-verificatie/` vastgelegd; op 27-11-2026 is de laatste rij afgerond.
- **Naschrift 23-11-2026:** de basisregel van `VRIJ-SPORT` is bij de verificatie aangevuld tot art. 11 lid 1 onderdeel e
  jo. lid 2, 3 en 4. Lid 2 sluit niet-onontbeerlijke of concurrentieverstorende prestaties uit. Zie
  `docs/btw-verificatie/VRIJ-SPORT.md`.
- **Naschrift 27-11-2026 (operatorbesluit over `INKOOP-GEMOED`):** de contractwaarde `gedeeltelijk` wordt niet
  toegevoegd. Het niet-aftrekbare deel is een **aparte inkoopregel** met `INKOOP-GEMOED` en een brutobedrag; het
  aftrekbare deel staat op een regel met `INKOOP-21` of `INKOOP-09`. Die splitsing is de definitieve route. De
  gebruiker onderbouwt haar in de verplichte omschrijving, de rekenhulp onder **Inkoop → Gemengde kosten** doet de
  berekening, en in het laatste tijdvak van het boekjaar wordt met de gegevens van het hele boekjaar herrekend:
  de omzetverhouding of, mits onderbouwd, het werkelijke gebruik (art. 12 lid 3 Uitvoeringsbeschikking OB 1968). De code blijft tarief `vrijgesteld` als appmarkering en
  `voorbelasting_aftrekbaar = nee`; dat is voor deze deelpost juist. De rij staat daarom op `geverifieerd`.
  Zie `docs/btw-verificatie/INKOOP-GEMOED.md`.

<a id="ra-13"></a>
### RA-13 — LAAG-BOUW-09

- **Vraag:** klopt de naam met "renovatie"?
- **Besluit:** code-ID houden, naam wordt "Schilderen stukadoren en isoleren van woning ouder dan 2 jaar"; opmerking: alleen
  de genoemde arbeid, isolatiemateriaal dat een deel van de waarde vormt is 21%, overige renovatie 21%. Optionele nieuwe
  code `LAAG-SCHOONMAAK-09` (tabel I onderdeel b post 20, ongeacht de leeftijd). Per regel de vraag "Woning meer dan 2 jaar
  na eerste ingebruikneming?" zonder standaard (bij nee of onbekend: `HOOG-21`).
- **Zekerheid:** HOOG (tabel I onderdeel b post 8, 19, 20; BD-WONING); LAAG-tegenspraak: BD-WONING noemt "behangen", de
  wettekst niet; niet in de naam opnemen.
- **Bronnen:** W-OB tabel I; BD-WONING.
- **Instelling:** nee.
- **Wijzigingen:** CSV naam en opmerking (geen tariefwijziging, dus geen nieuwe rij); README efactuur.
- **Status:** BESLOTEN (research 18-10-2026). `te-valideren`.

<a id="ra-14"></a>
### RA-14 — VRIJ-SPORT

- **Vraag:** hoe verhoudt `VRIJ-SPORT` zich tot het 9%-tarief voor sport?
- **Besluit:** `VRIJ-SPORT` houden (alleen zonder winstoogmerk) met aangepaste opmerking; nieuwe code `LAAG-SPORT-09`
  (tabel I onderdeel b post 3 en post 14 onder f) voor wie winst beoogt en voor toegang tot wedstrijden. De sportkantine
  (forfaitair, BD-TOEL26 1c) valt hier niet onder.
- **Zekerheid:** HOOG (W-OB art. 11 lid 1 e, lid 2, 3 en 4; tabel I; BD-SPORT).
- **Naschrift 23-11-2026:** `LAAG-SPORT-09` dekt alleen de posten 3 en 14f. Losse sportlessen, instructies of begeleiding
  zonder terbeschikkingstelling van een sportaccommodatie zijn 21% (`HOOG-21`). Zie `docs/btw-verificatie/VRIJ-SPORT.md`.
- **Bronnen:** W-OB; BD-SPORT; BD-TOEL26.
- **Instelling:** S07 (standaard nee; ja alleen met bevestiging).
- **Wijzigingen:** CSV-rijen; `categorie.rs` (`LAAG-SPORT-09` als standaardcategorie 9%); README efactuur; voorstel op `4170`
  volgt S07; `FUNCTIONEEL-DESIGN.md` §5.6.
- **Status:** BESLOTEN (research 18-10-2026). `te-valideren`.

<a id="ra-15"></a>
### RA-15 — Rubriekkoppeling per code

- **Vraag:** klopt de rubriek per code, en is `btw-aangifte-rubrieken.csv` juist?
- **Besluit:** de 13 rubrieken kloppen. **Fout in de tekst van 1e:** verlegging hoort er juist bij (BD-TOEL26 p. 12) —
  corrigeren. In `btw-codes-2026.csv` twee nieuwe kolommen: `rubriek_voorbelasting` (`5b` of `-`) en `rubriek_status`
  (`geverifieerd` voor de tegen BD-TOEL26 gecontroleerde koppelingen van `HOOG-21`, `LAAG-09`, `LAAG-BOUW-09`, `NUL-ICP-GOED`,
  `NUL-ICP-DIENST`, `NUL-EXPORT`, `NUL-VISSERIJ` en de vrijgestelde codes). `HOOG-VERLEGGING-21` volgens RA-10 (C1).
  De kern leest `rubriek_voorbelasting` in plaats van 5b af te leiden.
- **Zekerheid:** HOOG (rubrieken, 1e-correctie); MIDDEL (twee kolommen als ontwerp); ONBEKEND (elementnamen Nederlandse
  Taxonomie 2026; alleen NT16.1 en NT18 gelezen).
- **Bronnen:** BD-TOEL26; SBR-NT16; SBR-NT18.
- **Instelling:** nee.
- **Wijzigingen:** rubrieken-CSV rij 1e; codes-CSV twee kolommen (**contract → expert-review**);
  `crates/boekhoud-core/src/btw_aangifte.rs`.
- **Status:** BESLOTEN (research 18-10-2026). Rubrieken `geverifieerd`; codes `te-valideren` met `rubriek_status`
  `geverifieerd` waar genoemd. Alleen `HOOG-21` mag als hele rij `geverifieerd`.

<a id="ra-16"></a>
### RA-16 — De 21 controlepunten

- **Vraag:** zijn de 21 punten juist en volledig?
- **Besluit:** de set blijft 21 punten. Nieuwe tekst: P05 (naam "Btw-totaal gelijk aan som btw-regels"), P11 ("Teruggaaf",
  waarschuwing: 5b groter dan 5a mag, art. 17), P13 ("Personeelsvoorzieningen en voorbelasting", grens € 227 per werknemer
  per jaar, BD-TOEL26 p. 16; informatief tot inkopen te markeren zijn), P14 (uitzondering, RA-31), P15 ("Aansluiting
  ingediende aangiften", LAAG), P20 ("Totaal klopt": 5a = som afgeronde rubrieken en totaal = 5a − 5b), P21
  (administratieplicht en brondocumenten; "lege verplichte rubriek" vervalt). Afkeurgrond aangepast: P01 (RA-27) en P17
  (suppletie binnen 8 weken, BD-SUPPL). Overige ongewijzigd. P06 vergelijkt over de periode van de opgaaf ICP (BD-ICP24).
  **De set is door onderzoek beoordeeld, niet door een RA; zo wordt het gerapporteerd.**
- **Zekerheid:** HOOG (P06, P08–P10, P12, P16–P19); MIDDEL (P05, P11, P13, P20); LAAG (P15, P21).
- **Bronnen:** BD-TOEL26; BD-AFR; BD-ICP24; BD-SUPPL; W-OB art. 17; SBR-NT18.
- **Instelling:** nee.
- **Wijzigingen:** `data/belasting/btw-controlepunten.csv`; `btw_aangifte.rs` (P01, P14, P17, P20); grens € 227 in
  `data/belasting/btw-parameters.csv` met `geldig_van`; `docs/BTW-AANGIFTE-BEREKENING.md` §5.
- **Status:** BESLOTEN (research 18-10-2026). Document `GESCHREVEN`.

<a id="ra-17"></a>
### RA-17 — EU-tarieven

- **Vraag:** kloppen de tarieven van de lidstaten?
- **Besluit:** alle 27 lidstaten zijn tegen TEDB (peildatum 2026-10-18) vergeleken. Correcties: FI verlaagd 13,5% vanaf
  2026-01-01 (was 14), LT 12% vanaf 2026-01-01 (was 9), MT verlaagd 5 en 7 (18 was onjuist), AT 13% is verlaagd en 4,9%
  vanaf 2026-07-01, DK geen verlaagd tarief (0 is geen tarief), en de ontbrekende (super)verlaagde tarieven van CY, EE, EL,
  FR, IT, LU. Schema naar **lange vorm** (`land;tariefsoort;tarief;toepassing;regio;geldig_van;geldig_tot;bron;status;opmerking`,
  tariefsoorten volgens TEDB). `geldig_van` = nationale ingangsdatum waar gelezen, anders de TEDB-versiedatum. Maandelijks
  en rond 1 januari en 1 juli opnieuw TEDB bevragen via de bronwachter.
- **Zekerheid:** HOOG (FI, LT, MT, AT, DK; NL, EE, FI, IE, DE, FR ook nationaal); MIDDEL (rest, TEDB is niet bindend); LAAG
  (`geldig_van` waar alleen de TEDB-versiedatum bekend is).
- **Bronnen:** EC-TEDB; EC-RATES; NAT-EE; NAT-FI; NAT-IE; NAT-DE; NAT-FR; W-OB art. 9; SEC-LT (secundair).
- **Instelling:** nee (OSS-tarief per prestatie, C6).
- **Wijzigingen:** `data/belasting/eu-btw-tarieven.csv` (nieuw schema; **contract → expert-review**); `data/README.md`;
  `seed_data.rs`; `docs/BRONNEN-FISCALE-WIJZIGINGEN.md`. **Uitgevoerd 24-11-2026:** de lange vorm,
  de lezer `EuBtwTarieven` en de D5-test; zie de aanvulling hieronder.
- **Status:** BESLOTEN (research 18-10-2026). Hoofdtarieven NL, EE, FI, IE, DE, FR `geverifieerd`; LT en de rest
  `te-valideren` met opmerking "gelijk aan TEDB 2026-10-18".
- **Aanvulling 24-11-2026 (EC-RATES, lange vorm ingevoerd):** de 28 standaardtariefrijen (27 landen;
  Estland heeft twee historische perioden) zijn `geverifieerd`. De **27 actuele** standaardtarieven
  zijn opnieuw letterlijk gecontroleerd tegen de officiële Europese Commissie, *VAT rules and rates*
  (`https://europa.eu/youreurope/business/finance-and-tax/vat/vat-rules-rates/index_en.htm`,
  geraadpleegd 24-11-2026); de historische Estse 22 komt uit EMTA en de nationale startdatums van
  NL, FI en EE uit de nationale bron. Daarmee vervalt voor de **standaardtarieven** de eerdere
  statusregel dat LT en de rest `te-valideren` zijn; de tariefwaarden zijn gecontroleerd, de
  nationale ingangsdatum niet (behalve bij NL, FI en EE). De verlaagde, superverlaagde en
  parkeertarieven blijven `te-valideren`, behalve de nationale rijen van NL en FI: hun toepassing
  hangt van het goed of de dienst af. De tabel heeft de lange vorm uit dit besluit, `regio` is
  `nationaal` (exclusief bijzondere regio's), en wordt door
  `boekhoud_core::eu_btw::EuBtwTarieven` gelezen; alleen een `geverifieerd` standaardtarief mag
  automatisch worden voorgesteld (C6). Zie `docs/OSS-KASSTELSEL-ICP-FO.md` §1.4.

<a id="ra-18"></a>
### RA-18 — Toepassingsdatum verhoogde grensbedragen

- **Vraag:** voor welke boekjaren gelden de verhoogde grensbedragen?
- **Besluit:** verhoogde bedragen (micro € 450.000 / € 900.000; klein € 7,5 / 15 mln; middelgroot € 25 / 50 mln) voor
  boekjaren die zijn aangevangen op of na 2024-01-01; eerdere boekjaren de oude bedragen (micro 350.000/700.000, klein 6/12
  mln, middelgroot 20/40 mln); boekjaar 2023 mag naar keuze de nieuwe.
- **Zekerheid:** HOOG (W-STB2024 art. 1–4); MIDDEL (toets bij twee opeenvolgende balansdata met verschillende grenzen).
- **Bronnen:** W-STB2024; W-BW2 art. 395a–397.
- **Instelling:** S13 (alleen nodig als de app jaarrekeningen over 2023 of eerder maakt).
- **Wijzigingen:** `data/sjablonen/jaarrekening-bijschriften.md` §1 (datum en tabel oude bedragen); grenzen als data met
  `geldig_van`.
- **Status:** BESLOTEN (research 18-10-2026). Bedragen en datum `geverifieerd`; overgangsregel `te-valideren`.

<a id="ra-19"></a>
### RA-19 — Afronden in uw voordeel of rekenkundig (A1)

- **Besluit:** instelling met standaard **rekenkundig**; "in uw voordeel" is een toegestane keuze van de ondernemer die de
  software niet zelf mag maken. Bedragen op centen altijd rekenkundig (W-STB2004 art. 5a). De gebruikte keuze staat in elk
  aangifteconcept.
- **Zekerheid:** HOOG dat beide mogen ("Dit mag u in uw voordeel doen", BD-TOEL26 p. 10, BD-AFR); MIDDEL voor de standaard.
- **Bronnen:** BD-TOEL26; BD-AFR; W-STB2004; SBR-NT16.
- **Instelling:** S09.
- **Wijzigingen:** instelling opslaan (nu alleen schermkeuze); `btw_aangifte.rs`; `BtwAangiftePagina.tsx`;
  `docs/BTW-AANGIFTE-BEREKENING.md` §3.
- **Status:** BESLOTEN (research 18-10-2026). Regel `GEVERIFIEERD`.

<a id="ra-20"></a>
### RA-20 — Afrondingsrichting omzetkolom (A2)

- **Besluit:** omzet altijd HALF_UP, ook bij "in uw voordeel". 3b = som van de per afnemer HALF_UP op hele euro's afgeronde
  ICP-bedragen, zodat P06 exact sluit.
- **Zekerheid:** MIDDEL (omzet); LAAG (ICP-afronding: ONBEKEND in BD-ICP24).
- **Bronnen:** BD-TOEL26; BD-ICP24.
- **Instelling:** nee.
- **Wijzigingen:** documentatie §3; open punt ICP-afronding in `VOORTGANG.md`.
- **Status:** BESLOTEN (research 18-10-2026). `te-valideren`.

<a id="ra-21"></a>
### RA-21 — 5a als som van afgeronde rubrieken (A3)

- **Besluit:** 5a = som van de afgeronde btw-kolommen 1a, 1b, 1c, 1d, 2a, 4a en 4b.
- **Zekerheid:** MIDDEL (BD-INVUL: "het totaal aan verschuldigde btw uit de vorige rubrieken"; "afgerond" is afgeleid).
- **Bronnen:** BD-TOEL26; BD-INVUL; SBR-NT18.
- **Instelling:** nee. **Wijzigingen:** alleen documentatie §3.
- **Status:** BESLOTEN (research 18-10-2026).

<a id="ra-22"></a>
### RA-22 — Totaal te betalen of terug te vragen (A4)

- **Besluit:** totaal = 5a − 5b op de afgeronde bedragen; positief = betalen, negatief = terugvragen (met minteken). In 2026
  zijn er geen rubrieken na 5b. Het totaal komt in concept, pagina en export; het is een verplicht element van het bericht
  (`ValueAddedTaxOwedToBePaidBack`).
- **Zekerheid:** HOOG (geen rubrieken na 5b; verplicht element); MIDDEL (formule, afgeleid uit het voorbeeld € 1.050 − € 210
  = € 840 en W-OB art. 17).
- **Bronnen:** BD-TOEL26 p. 16; BD-INVUL; SBR-NT16 §509408; SBR-NT18; W-OB art. 14, 17.
- **Instelling:** nee.
- **Wijzigingen:** `btw_aangifte.rs` `Totaal::Bedrag` in plaats van `Onbekend`; `BtwRubriekenTabel.tsx`,
  `BtwAangiftePagina.tsx`; export; golden master `btw_aangifte_golden.txt`; documentatie §2 en §10 (de zin over de
  registeraccountant vervalt). **Raakt het contract in `packages/contracts` → expert-review.**
- **Status:** BESLOTEN (research 18-10-2026).

<a id="ra-23"></a>
### RA-23 — Omzetkolom bij 1c, 1d en 2a (A5)

- **Besluit:** alle drie hebben een omzet- en een btw-kolom (1d: privégebruik waarover btw wordt berekend; bij een
  btw-herziening, RA-37, is de regel een "alleen btw"-regel in 1a of 1b (C11) en blijft de omzet 0).
- **Zekerheid:** HOOG voor NT16.1 (2022); MIDDEL voor 2026.
- **Bronnen:** SBR-NT16; BD-TOEL26.
- **Instelling:** nee. **Wijzigingen:** `Rubriek::omzetkolom`; documentatie §2.
- **Status:** BESLOTEN (research 18-10-2026). `te-valideren` tot de taxonomie 2026 is gelezen.

<a id="ra-24"></a>
### RA-24 — Blokkeert een code met status te-valideren? (A6)

- **Besluit:** R03 blijft blokkeren, maar per aspect via `rubriek_status` (RA-15). Een gebruiker met het recht "BTW -
  Aangifte opstellen" kan een onbevestigde code bevestigen; dan wordt de blokkade een waarschuwing "door gebruiker
  bevestigd", per administratie en per codeversie, met naam, tijdstip en reden in het auditlog. De seed-status verandert
  niet (D8). **R03 beoordeelt alleen de codes die in het tijdvak daadwerkelijk voorkomen** (kruiscontrole DeepSeek; vastleggen in de kern als dat nog niet zo is). Indienen blijft menselijk (I7).
- **Zekerheid:** LAAG (productbeleid; geen bron).
- **Instelling:** S10.
- **Wijzigingen:** kern R03; tabel `btw_code_bevestiging` met migratie (SQLite en MySQL); bevestigdialoog; auditlog.
  **Schemawijziging → expert-review.**
- **Status:** BESLOTEN (research 18-10-2026).

<a id="ra-25"></a>
### RA-25 — Boekdatum als tijdvakcriterium (A7)

- **Besluit:** boekdatum blijft het criterium, mits die de factuurdatum is (zo gebouwd bij verkoop, inkoop en creditnota's).
  Memoriaal: de gebruiker legt de datum vast; de helptekst legt art. 13 en 15 uit. Niet gedekt en zo gemeld: te late factuur
  (15e dag), vooruitbetaling, kasstelsel (§7). **Aanvulling (kruiscontrole DeepSeek, bekend gat):** voor ICP-diensten (3b) en
  EU-diensten (4b) geldt het tijdvak waarin de dienst wordt verricht; de factuurdatum is daarbij niet van belang
  (BD-TOEL26 p. 13–14; P09 en P10 in `btw-controlepunten.csv` zeggen hetzelfde). **Correctie 20-10-2026 (review A-06):**
  voor facturen uit het product is dat al gebouwd — `factuur.rs:444-453` zet het ICP-moment (levering: min(factuurdatum,
  uiterste factuurdatum); dienst: leverdatum) en dat moment wordt de boekdatum. **Hercontrole 19-11-2026:** P09 en P10
  worden in `btw_concept` voor facturen gecontroleerd; een memoriaalpost in 3b en doorlopende diensten zijn niet gedekt.
- **Zekerheid:** HOOG (regels W-OB art. 13 lid 1–2, art. 15 lid 1 a; BD-FACT; BD-TOEL26 p. 15); MIDDEL (samenvallen boekdatum
  en factuurdatum).
- **Bronnen:** W-OB; BD-FACT; BD-TOEL26.
- **Instelling:** nee. **Wijzigingen:** documentatie §4.
- **Status:** BESLOTEN (research 18-10-2026). Regels `GEVERIFIEERD`; implementatiegat gemeld.

<a id="ra-26"></a>
### RA-26 — 5b in plaats van `-` (A8)

- **Besluit:** ja, via de kolom `rubriek_voorbelasting` (RA-15, C3).
- **Zekerheid:** HOOG (regel, BD-TOEL26 5b); MIDDEL (ontwerp).
- **Instelling:** nee. **Wijzigingen:** zie RA-15.
- **Status:** BESLOTEN (research 18-10-2026).

<a id="ra-27"></a>
### RA-27 — Tolerantie P01 (A9)

- **Besluit:** groepering per post en codeversie. Tolerantie **verkoop 0 cent** (de app rondt zelf per regel af, I2);
  **inkoop floor(n/2) cent** bij n grondslagregels (een leverancier mag op het totaal afronden, BD-AFR). De vaste € 0,01
  vervalt.
- **Zekerheid:** MIDDEL (eigen afleiding op BD-AFR en W-STB2004).
- **Instelling:** nee.
- **Wijzigingen:** `btw_aangifte.rs` P01; afkeurgrond in de CSV; tests (verkoop 1 cent verschil faalt; inkoop n = 2 met 1 cent
  slaagt).
- **Status:** BESLOTEN (research 18-10-2026).

<a id="ra-28"></a>
### RA-28 — Grens € 1.000 zelf corrigeren (A10)

- **Besluit:** grens € 1.000, inclusief (≤ € 1.000 zelf verwerken in de eerstvolgende aangifte). Meetmethode: behoudend
  alle nog niet verwerkte correcties bij elkaar, zonder salderen van te veel en te weinig. Boven de grens meldt P17 de
  suppletie met de termijn van 8 weken.
- **Zekerheid:** HOOG (bedrag, termijn: BD-TOEL26 p. 7, BD-SUPPL); LAAG (meetmethode ONBEKEND).
- **Bronnen:** BD-TOEL26; BD-SUPPL; BD-CORR.
- **Instelling:** S11.
- **Wijzigingen:** `btw_aangifte.rs` P17; nieuw `data/belasting/btw-parameters.csv` (€ 1.000 en € 227, `geldig_van`
  2026-01-01; **nieuw databestand → expert-review**).
- **Status:** BESLOTEN (research 18-10-2026). Grensbedrag `geverifieerd`; meetmethode `ONBEKEND`.

<a id="ra-29"></a>
### RA-29 — Omzet zonder btw-code (A11)

- **Besluit:** R05 **blokkeert**, tenzij de gebruiker de regel markeert als "buiten de btw" met een reden (auditlog, C5).
  Met de instelling op "Waarschuwing" staat de omissie in concept en export.
- **Zekerheid:** MIDDEL (W-OB art. 14 lid 1 letterlijk; koppeling met ongecodeerde omzet afgeleid).
- **Instelling:** S12.
- **Wijzigingen:** `btw_aangifte.rs` R05; markering per regel (veld en migratie); instelling. **Schemawijziging →
  expert-review.**
- **Status:** BESLOTEN (research 18-10-2026).
- **Stand 20-10-2026 (integratie `int-v3`):** de markering per regel met verplichte reden (alleen in het memoriaal), de
  reden in het auditlog (bewerking buiten_de_btw), de overname bij een tegenboeking en migratie 042 (SQLite en MySQL; op de
  brontak als 031) zijn gebouwd. **Afwijking (REPORTED, F994):** R05 staat voorlopig op **Waarschuwing** in plaats van de
  besloten standaard "Blokkeert". Reden: andere boekroutes (bankverwerking, kas, het afstoten van een activum, het afboeken
  van een betalingsverschil) maken ook opbrengstregels zonder btw-code en kunnen de markering nog niet zetten; een blokkade
  zou daar een aangifte tegenhouden die de gebruiker niet kan vrijgeven. De blokkade gaat aan zodra elke route de markering
  kan zetten. Instelling S12 is niet gebouwd, omdat er nog geen opslag voor administratie-instellingen bestaat (SET-14 in
  docs/AUDIT-2026-10-20.md). Dit vraagt geen nieuw besluit: het besluit blijft staan, de uitvoering is onvolledig.

<a id="ra-30"></a>
### RA-30 — Gereedmelden over een open periode (A12)

- **Besluit:** (a) tijdvak nog niet afgelopen: **blokkade** (nieuwe bevinding R07); (b) tijdvak afgelopen, periode nog open:
  waarschuwing R06 blijft, met een **bevestigingsstap en een auditregel (gebruiker, tijdstip)** (kruiscontrole DeepSeek); (c) na "ingediend" stelt de app voor de periode af te sluiten (I4), niet automatisch.
- **Zekerheid:** MIDDEL (afgeleid uit W-OB art. 14 en BD-TOEL26 p. 3).
- **Instelling:** nee. **Wijzigingen:** `btw_aangifte.rs` (R07); documentatie §4.
- **Status:** BESLOTEN (research 18-10-2026).

<a id="ra-31"></a>
### RA-31 — Uitzondering P14 bij uitsluitend vrijgestelde omzet (A13)

- **Besluit:** ja. P14 blokkeert alleen bij omzet met een code waarvan de rubriek niet `-` is, of zonder code, terwijl alle
  rubrieken nul zijn. Bij uitsluitend vrijgestelde omzet: geslaagd met de melding "Nihilaangifte: u antwoordt op 'Hebt u in
  dit tijdvak iets aan te geven?' met Nee."
- **Zekerheid:** HOOG (BD-TOEL26 p. 3 en 1e).
- **Instelling:** nee.
- **Wijzigingen:** `btw_aangifte.rs` P14; afkeurgrond CSV; tests (alleen vrijgesteld slaagt; omzet in 1a zonder btw
  blokkeert).
- **Status:** BESLOTEN (research 18-10-2026). `GEVERIFIEERD`.
- **Besluit 21-10-2026 (AUDIT2):** de strengere voorwaarde is goedgekeurd. P14 slaat alleen een verkoopcode met tarief vrijgesteld, rubriek `-` en een **bevestigde** grondslag over; een code met rubriek `-` zonder bevestigde grondslag blokkeert. Zo blijft de controle een echte controle en niet tautologisch.

<a id="ra-32"></a>
### RA-32 — Jaarafsluiting: verwerking van het resultaat

- **Besluit:** één afsluitboeking naar één eigen-vermogensrekening, geen bestemming of verdeling in de afsluiting. Bv
  en eenpersoons-bv: **eerst naar `2460` "Eigen vermogen - resultaat boekjaar"** (C12; W-BW2 art. 373 lid 1 g); verplaatsing naar
  "onverdeeld resultaat" `2450`, dividend of reservering is een latere memoriaalboeking na het besluit van de algemene
  vergadering. Eenmanszaak: `3000`. Vof: één gezamenlijke rekening naar keuze; verdeling per vennoot valt buiten de scope
  (beperking). Doelrekening: passief én RGS-code begint met `BEiv` (C13). Datering blijft (eerste dag van de eerste open
  maand, toegerekend aan het afgesloten jaar), omschrijving "Afsluitboeking boekjaar JJJJ (balans per 31-12 ongewijzigd)";
  geen periode 13. `0100` niet als doelrekening. Volgorde-eis blijft.
- **Zekerheid:** MIDDEL (bv: BW 2:373 lid 1 g en 2:362 lid 2); LAAG/ONBEKEND (datering, vof).
- **Bronnen:** W-BW2 art. 362 lid 2 en 373 lid 1 g (zelf gelezen in de kruiscontrole); SEC-BW216 (secundair).
- **Instelling:** S14.
- **Wijzigingen:** `crates/boekhoud-core/src/jaarafsluiting.rs` (validatie RGS-prefix); app: standaard uit `rechtsvorm`;
  `FUNCTIONEEL-DESIGN.md` §5.7.1 (geen RA-verwijzing meer); toelichting `0100` in `grootboekschema-zzp.csv`.
- **Status:** BESLOTEN (research 18-10-2026; RGS-prefix gecorrigeerd in C13, 20-10-2026). Data `te-valideren`.

<a id="ra-33"></a>
### RA-33 — Herinneringen aan een consument: verzuim, rente, termijnen, WIK

- **Besluit:**
  1. Consument: rente vanaf de dag na de 14-dagentermijn van de ingebrekestelling (zoals nu); vanaf de dag na de vervaldatum
     alleen als de gebruiker bevestigt dat de vervaldatum een fatale termijn is (S17).
  2. Bij een consument geldt de tweede herinnering (stadium aanmaning) als ingebrekestelling én 14-dagenbrief, mits de tekst
     de gevolgen en kosten noemt en 14 dagen geeft (W-BW6 art. 6:96 lid 6).
  3. Zakelijk: geen wettelijke aanmaning nodig (€ 40 zonder aanmaning, art. 6:96 lid 4); termijn instelbaar, standaard 14
     (de 7 dagen vervallen).
  4. Bij een consument een termijn korter dan 14 dagen **weigeren** (harde validatie; lid 5: geen afwijking ten nadele).
  5. Rentetype uit de relatiesoort (consument art. 6:119; bedrijf art. 6:119a). Rentetabel als data: niet-handel 4% vanaf
     2026-01-01; handel 10,4% vanaf 2026-07-01; handel 1-1 t/m 30-6-2026: officiële bron `ONBEKEND`; de afgeleide rij
     10,15% blijft `te-valideren` (WP4b-4).
  6. WIK-staffel (15% / 10% / 5% / 1% / 0,5%, minimaal € 40, maximaal € 6.775) komt overeen met de code; behouden. Na een
     deelbetaling: over het restant met melding (C9).
- **Zekerheid:** HOOG (staffel, 4% en 10,4%, art. 6:96 lid 4-6, 6:119a); MIDDEL (afgeleide 10,15%-rij en rentebegin
  consument); LAAG (zakelijke termijn, WIK na deelbetaling).
- **Bronnen:** W-BW6; W-WIK; RO-RENTE; OP-BETAAL; W-STB2025.
- **Bron rentetarieven:** [Stb. 2025, 438](https://zoek.officielebekendmakingen.nl/stb-2025-438.html) — "In artikel 1 van het Besluit van 15 december 2022 tot vaststelling wettelijke rente wordt «zes procent» vervangen door «vier procent»." en "Dit besluit treedt in werking met ingang van 1 januari 2026."; [Rijksoverheid](https://www.rijksoverheid.nl/documenten/vraag-en-antwoord/schulden/hoogte-wettelijke-rente) — "De wettelijke rente voor niet-handelstransacties is sinds 1 januari 2026 4%. De wettelijke rente voor handelstransacties is sinds 1 juli 2026 10,4%."
- **Instelling:** S15, S16, S17.
- **Wijzigingen:** `crates/boekhoud-core/src/herinnering.rs` (`BRIEFTERMIJN_ZAKELIJK` instelbaar, validatie consument ≥ 14);
  rentetabel-rijen met bron-URL; `data/sjablonen/betalingsvoorwaarden-en-reminders.md` §4–§5; F75 (handelsrente 10,4% vanaf
  2026-07-01); lijst `teValideren` inkorten.
- **Status:** BESLOTEN (research 18-10-2026). Staffel, niet-handel 4% en handel 10,4% `geverifieerd` (bron-URL in de rij); de afgeleide 10,15%-rij voor de halfjaren vanaf 1-7-2025 en 1-1-2026 blijft `te-valideren`; rest `te-valideren`.

<a id="ra-34"></a>
### RA-34 — Betalingsverschil afboeken

- **Besluit:** bij afboeken vraagt de app de **aard**: (a) betalingskorting op de factuur vermeld en tijdig betaald →
  afboeken zonder btw-correctie op de rekening betalingskortingen; (b) korting niet op de factuur → verwijzing naar
  creditnota of creditfactuur (btw via de bestaande creditstroom; bij inkoop voorbelasting alleen verlagen via een ontvangen
  creditfactuur); (c) overig verschil (bankkosten, afronding) → zonder btw, met de melding "geen btw-correctie; geen bron
  voor een grens". Zonder creditfactuur geen automatische correctie; de waarschuwing bij inkoop blijft. Geen wettelijke grens
  gevonden. Afboekingen van soort (a) en (c) tellen voor R05 als bewust "buiten de btw" (C5). Auditregel zonder "RA-34".
  **REPORTED (nog niet bouwen zonder besluit; kruiscontrole DeepSeek, BD-KORTING):** staat de korting op de factuur maar betaalt de
  klant te laat, dan is alsnog btw verschuldigd over de korting ("moet u alsnog btw betalen over de korting die op de factuur
  staat"). Dit geval is niet gedekt door (a) t/m (c).
- **Zekerheid:** HOOG (korting-op-factuur, BD-KORTING); MIDDEL (W-UBOB art. 3, via parafrase); LAAG/ONBEKEND (overig
  verschil, grens).
- **Bronnen:** BD-KORTING; W-UBOB art. 3.
- **Instelling:** S18, S19.
- **Wijzigingen:** `crates/boekhoud-core/src/betaling.rs` `bepaal_betaalbesluit` (verschilsoort); `FUNCTIONEEL-DESIGN.md` §5.5;
  `ai/prompts/60-bankmutatie-classificatie.md`; nieuwe verkooprekening betalingskortingen (nummer en RGS `te-valideren`).
  **Contract van het betaalbesluit → expert-review.**
- **Status:** BESLOTEN (research 18-10-2026). `te-valideren`.

<a id="ra-35"></a>
### RA-35 — KIA- en desinvesteringsindicatie

- **Besluit:**
  1. Investeringsjaar = jaar van de **datum waarop de verplichting is aangegaan** (W-IB art. 3.43 lid 1); veld per activum,
     leeg = aanschafdatum met aandachtspunt.
  2. Nog niet in gebruik: in het investeringsjaar alleen het betaalde bedrag (W-IB art. 3.44 lid 1); het restant uiterlijk in
     het jaar van ingebruikname. Bouwen.
  3. Gedeeltelijk aftrekbare btw: investeringsbedrag = afschrijfgrondslag (aftrekbare btw eruit, niet-aftrekbare erin);
     latere herziening wijzigt het niet.
  4. Bijtellingsdrempel € 2.900: alleen goederen waarvoor investeringsaftrek is toegepast (BD-DESINV).
  5. Percentage bij een vast bedrag: KIA van het jaar / totaal investeringsbedrag van dat jaar, voorgesteld en
     overschrijfbaar; bijtelling per goed ≤ investeringsbedrag en nooit hoger dan de ontvangen aftrek.
  6. Afronding: intern op centen (HALF_UP); de indicatie meldt "De aangifte vraagt hele euro's; rond af bij het invullen".
     Afronden op hele euro's **in uw voordeel is toegestaan** (BD-MBIJ: "Rond alle bedragen af op hele euro's. U mag daarbij afronden
     in uw voordeel."; algemene regel van het IB-formulier 2025, niet specifiek de KIA; zekerheid MIDDEL).
  7. Uitsluitingen: vinkje per activum blijft met helptekst; helptekst vinkje S29 noemt ook woonhuizen en personenauto's (W-IB art. 3.45 lid 1 c en d);
     samenwerkingsverbanden buiten de indicatie, melding in de UI.
     FD-tekst "IB/Vpb" wordt "IB; Vpb niet onderzocht".
  8. Noot bij punt 4: de wettekst van W-IB art. 3.47 lid 1 ("meer dan € 2.900 aan goederen wordt vervreemd") is ruimer dan de uitleg
     van BD-DESINV (alleen goederen met toegepaste investeringsaftrek, "hetzelfde percentage"). Het besluit volgt BD-DESINV.
- **Zekerheid:** HOOG (1, 2); MIDDEL tot HOOG (4); MIDDEL (3, 7); MIDDEL tot LAAG (5); MIDDEL (6, afronden in het voordeel; kruiscontrole); ONBEKEND (Vpb).
- **Bronnen:** W-IB art. 3.41–3.47; BD-VOORW; BD-DESINV; BD-AFSCHR.
- **Instelling:** S27, S28, S29, S30.
- **Wijzigingen:** `crates/boekhoud-core/src/kia.rs`; migratie met twee nullable velden op `vaste_activa` (SQLite en MySQL,
  nieuwe migratie); `data/belasting/kia-tabel.csv` bron bij `desinvestering_drempel`; `FUNCTIONEEL-DESIGN.md` §5.8.1 VB4.
  **Schemawijziging → expert-review.**
- **Status:** BESLOTEN (research 18-10-2026). `kia-tabel.csv` `te-valideren`.

<a id="ra-36"></a>
### RA-36 — Btw-herziening bij verkoop van een activum

- **Besluit per deelvraag:**
  1. Verkoop na 1 januari: het verkoopjaar telt volledig (W-UBESCH art. 13a lid 1 "tot het einde van elk van die termijnen").
  2. Verkoop in het jaar van ingebruikname: de 4 (9) volgende jaren in één keer; het jaar zelf via de eindejaarscorrectie
     (art. 12 lid 3); aandachtspunt met die tekst.
  3. Verkoop tegen 0%: 100% aftrekbaar gebruik.
  4. Vrijgestelde verkoop: 0%, tenzij S22 aan staat (art. 15 lid 2 Wet OB), dan 100%.
  5. 10%-drempel: bij levering niet toegepast (art. 13a verwijst alleen naar art. 13 lid 2 en 3); aandachtspunt als het
     verschil ≤ 10 procentpunt is.
  6. Afstoten zonder levering (sloop, weggooien, verlies): **ONBEKEND**; de app rekent en boekt niets en meldt dat.
     Bron toegevoegd door de kruiscontrole: Uitvoeringsbeschikking OB art. 14 ("Het afstoten van goederen welke de ondernemer in zijn bedrijf heeft gebruikt, wordt niet beschouwd als een handeling die voor de berekening van de aftrek bij hem in aanmerking komt"); dat de herziening daarmee vervalt is een afleiding, dus de conclusie blijft ONBEKEND, met de melding "mogelijk geen herziening; niet vastgesteld".
     Overbrengen naar privé: `Levering::Onttrekking` = belaste levering (W-OB art. 3 lid 3 onderdeel a); de btw over de
     onttrekking zelf `ONBEKEND`.
  7. Boekjaar = kalenderjaar; gebroken boekjaren niet ondersteund (documenteren).
  Het rekenvoorbeeld van de Belastingdienst (€ 151,20) blijft de test.
- **Zekerheid:** MIDDEL tot HOOG (1); MIDDEL (2, 3, 5, 7); HOOG basis en MIDDEL uitzondering (4); ONBEKEND (6).
- **Bronnen:** W-UBESCH art. 12, 13, 13a, 14; W-OB art. 3, 9, 15; BD-HERZ.
- **Instelling:** S22.
- **Wijzigingen:** `crates/boekhoud-core/src/vaste_activa.rs` (`Levering::Onttrekking`, `Levering::Vrijgesteld { met_aftrekrecht }`,
  aandachtspunten); tests (30 juni, 0%, vrijgesteld met en zonder aftrek, onttrekking, jaar van ingebruikname);
  `FUNCTIONEEL-DESIGN.md` §5.8.1 VB6; bron in `data/belasting/btw-herzieningstermijnen.csv`.
- **Status:** BESLOTEN (research 18-10-2026). `te-valideren`; deelvraag 6 `ONBEKEND`.

<a id="ra-37"></a>
### RA-37 — Btw-herziening: rubriek en boeking

- **Besluit (gewijzigd door C11):** extra aftrek → **5b**; terug te betalen → **1a** bij een oorspronkelijke aftrek tegen 21%,
  **1b** bij 9%, onbekend tarief: 1a met waarschuwing (standaard via S20; de Belastingdienst noemt "rubriek 1" met 1a in het
  voorbeeld; 1d is privégebruik, BD-TOEL26; de tabel van het tarief volgt de versie op de aanschafdatum, anders de vroegste versie; de UI toont "De Belastingdienst noemt rubriek 1; in het voorbeeld is dat 1a"). Boekdatum = leveringsdatum (W-UBESCH art. 13a lid 2), als aparte memoriaalpost naast de afboeking. De
  btw-regel draagt een **btw-code** zodat de aangifte haar vindt: nieuwe codes `HERZIENING-VOORBELASTING` (5b),
  `HERZIENING-AFDRACHT-21` (1a) en `HERZIENING-AFDRACHT-09` (1b), categorie `herziening`, tarief `n.v.t.`. Boeking: bedrag > 0 debet `1302` / credit `4902`;
  bedrag < 0 debet `8400` / credit `2100` (S21). Nodig: een **btw-regel zonder grondslag** ("alleen btw") in memoriaal en
  aangifte; de herzieningsregel telt mee in 1a, 1b en 5b.
- **Zekerheid:** HOOG (5b en "rubriek 1": BD-HERZ, BD-HERZ-DIENST; W-OB art. 15 lid 4; tijdstip art. 13a lid 2); MIDDEL (1a/1b, C11);
  LAAG (rekeningen).
- **Bronnen:** BD-HERZ; BD-HERZ-DIENST; BD-COMPUTER; W-UBESCH art. 12, 13a; W-OB art. 15.
- **Instelling:** S20, S21.
- **Wijzigingen:** twee CSV-rijen (nieuwe categorie en tarief `n.v.t.`: **contract → expert-review**); `memoriaal.rs`,
  `btw_aangifte.rs`, `vaste_activa.rs` (`Rubriek1SubrubriekOnbekend` → `Rubriek1a`/`Rubriek1b`); `crates/boekhoud-app/src/activa.rs`
  `boek_btw_herziening` (datum = afstootdatum, rekeningen uit S21); rubrieken-CSV: toelichting herziening bij 1a en 1b; `FUNCTIONEEL-DESIGN.md`
  §5.8.1 VB6; `GENERATIE-CATALOGUS.md`; tests (herziening in 5b en in 1a/1b; boeking zonder code kan niet meer).
- **Status:** BESLOTEN (research 18-10-2026), rubriek gewijzigd door C11. Codes op 27-11-2026 gecontroleerd en met
  het operatorbesluit hieronder op `geverifieerd` gezet.
- **Operatorbesluit 27-11-2026 (presentatiebeslissing):** de Belastingdienst noemt rubriek 1 en gebruikt 1a als
  voorbeeld; de subrubriek volgt het tarief van de oorspronkelijke aftrek (21% → 1a, 9% → 1b). 1a is de
  terugval bij een onbekend of gemengd tarief. De keuze verandert het bedrag en 5a niet. De codes
  `HERZIENING-AFDRACHT-21` en `-09` staan daarom op `geverifieerd`; 1b is een presentatiebeslissing en geen
  letterlijke bronregel. Zie `docs/btw-verificatie/HERZIENING-GROEP.md`.

<a id="ra-38"></a>
### RA-38 — Vaste activa: grondslag, software, grond, startconventie, degressief

- **Besluit:**
  1. Grondslag VB2 blijft (aanschaf exclusief aftrekbare btw; niet-aftrekbaar deel erin). Kortingen en subsidies verlagen de
     aanschafkosten (BD-AFSCHR): helptekst; de gebruiker voert het nettobedrag in.
  2. Software: herzieningssoort **`geen`** (geen roerende zaak, geen dienst aan een onroerende zaak); per activum
     overschrijfbaar (fysieke drager: roerend).
  3. Nieuwe activagroep **`grond`**: niet afschrijven (`Methode::Geen`), herziening onroerend, **automatisch van KIA uitgesloten**
     (W-IB art. 3.45 lid 1 onderdeel b: "gronden, met inbegrip van de ondergrond van gebouwen"; kruiscontrole). Bij `gebouwen` de helptekst
     "Splits de grond af; afschrijven mag niet onder de WOZ-waarde (bodemwaarde)". Rekeningnummers kiest de gebruiker (geen
     nummer verzonnen).
  4. Startconventies: alle drie toegestaan; de afstootregel (VB1) blijft.
  5. Degressief: eindregel blijft; nieuwe niet-blokkerende waarschuwing als de afschrijving in een jaar meer is dan 20% van
     de aanschafkosten (BD-AFSCHR).
- **Zekerheid:** HOOG (grondslag geheel/niet aftrekbaar, grond niet afschrijven, 20%); MIDDEL (gedeeltelijk aftrekbaar,
  verwerking grond, startconventie); MIDDEL tot LAAG (software); LAAG (eindregel, technisch).
- **Bronnen:** BD-AFSCHR; BD-FISIN26; BD-PAND; W-UBESCH art. 13; BD-HERZ-DIENST; SEC-KG-SOFT (alleen genoemd, niet gebruikt).
- **Bron 20% en WOZ:** [BD-FISIN26](https://www.belastingdienst.nl/wps/wcm/connect/fisin/fisin2026/winst_en_verliesrekening_en_balans) — "De jaarlijkse afschrijving op bedrijfsmiddelen is maximaal 20% van de (oorspronkelijke) aanschaf- of voortbrengingskosten. Voor goodwill, gebouwen en terreinen gelden andere regels."; "De bodemwaarde is gelijk aan 100% van de WOZ-waarde 2024 (met de peildatum van 1 januari 2023)."
- **Instelling:** S23, S24, S25, S26.
- **Wijzigingen:** `data/grootboekschema/activagroepen.csv` (`software` → `geen`, nieuwe rij `grond`); `vaste_activa.rs`
  (`Herzieningssoort::Geen`, `Methode::Geen`, 20%-waarschuwing); `activagroepen_uit_csv`; tests (grond schrijft niet af,
  software geeft geen herziening, waarschuwing bij > 20%); `FUNCTIONEEL-DESIGN.md` §5.8.1.
- **Status:** BESLOTEN (research 18-10-2026). CSV `te-valideren`; WOZ-peildatum geverifieerd (bodemwaarde: WOZ-waarde 2024, peildatum 1-1-2023; algemene WOZ 2026: peildatum 1-1-2025).

<a id="ra-48"></a>
### RA-48 — Inkoop rond een tariefwijziging: welke tariefversie (D-F984, F984)

- **Vraag:** na een tariefwijziging weigerde de inkooproute een btw-code met afwijkende tariefversies (F984, audit A-03).
  Welke versie moet een inkoopdocument gebruiken: die op de factuurdatum, of die op het verschuldigdheidsmoment van de
  leverancier?
- **Onderzoek (wetten.overheid.nl, Wet OB 1968 BWBR0002629, toestand vanaf 01-01-2026, geraadpleegd 21-10-2026):**
  - art. 13 lid 1: de belasting wordt verschuldigd *"in gevallen waarin ingevolge de artikelen 34b tot en met 35 een
    factuur moet worden uitgereikt"* bij de uitreiking van de factuur of het tijdstip waarop zij uiterlijk had moeten
    worden uitgereikt (onderdeel a; de rest van de zin is gelezen bij de bouw van `peilmoment.rs` en staat in
    `docs/BRONNEN-FISCALE-WIJZIGINGEN.md` B), *"in andere gevallen op het tijdstip waarop de levering of de dienst wordt
    verricht"* (onderdeel b); lid 2: *"wordt de belasting of het desbetreffende gedeelte daarvan uiterlijk verschuldigd
    op het tijdstip waarop de vergoeding geheel of gedeeltelijk wordt ontvangen"*;
  - art. 34g: de factuur wordt uiterlijk uitgereikt op de 15e dag van de maand na de levering of dienst (gelezen bij de
    bouw van `peilmoment.rs`, `uiterlijke_factuurdatum`; niet opnieuw letterlijk gelezen op 21-10-2026);
  - art. 15 lid 1 onderdeel a: aftrek van *"de belasting welke in het tijdvak van aangifte door andere ondernemers ter
    zake van door hen aan de ondernemer verrichte leveringen en verleende diensten in rekening is gebracht"*: de aftrek
    volgt de btw die de leverancier **in rekening bracht**;
  - art. 28: *"[Vervallen per 01-07-2013]"*; geen regel voor de tariefkeuze.
  - Het overgangsrecht per wijziging (`Peilregel`, `docs/BRONNEN-FISCALE-WIJZIGINGEN.md` B.3) kan het verrichtingsmoment
    laten winnen.
- **Afleiding:** het verschuldigdheidsmoment van de leverancier is het eerste van de factuurdatum, de uiterlijke
  factuurdatum (art. 34g) en een eerdere ontvangst (lid 2). Bij een tijdige factuur zonder vooruitbetaling is dat de
  factuurdatum. Bij een te late factuur, een vooruitbetaling of overgangsrecht kan het eerder of anders liggen; dat ziet de
  app aan een inkoopdocument niet. De aftrek volgt wat in rekening is gebracht, dus het document is leidend; de controle
  op het totaal (RA-27) laat een verschil in tarief zien.
- **Besluit (operator D-F984, `docs/BESLUITEN.md` §18):** de versie volgt standaard de **factuurdatum**; ligt er een
  wijziging rond die datum, dan een zichtbare waarschuwing; de gebruiker kan uitdrukkelijk de **datum van levering of
  dienst** kiezen. Geen stille keuze (I6); de historische versie blijft (I3); de kern rekent (I5). De boekdatum en het
  tijdvak blijven de factuurdatum (RA-25).
- **Venster van de waarschuwing:** een wijziging met een andere behandeling (`BtwCode::fiscaal_gelijk`) waarvan de
  ingangsdatum na de eerste dag van de maand vóór de factuurmaand en uiterlijk op de laatste dag van de maand na de
  factuurmaand ligt, of tussen de factuurdatum en een ingevulde leverdatum. De onderkant volgt uit art. 34g, eerste
  volzin; de bovenkant dekt een factuur vóór de levering voor een vooruitbetaling (art. 34c lid 1 onderdelen d en e en
  art. 34g, tweede volzin). Dit venster is **afgeleid**, geen wettelijke grens; een te late factuur met een levering van
  langer geleden valt erbuiten tenzij de leverdatum is ingevuld. Verandert alleen de rubriek, de aftrek, de aangiftesoort,
  de grondslag of de peilregel en blijft het tarief gelijk, dan heet de melding "gewijzigde btw-behandeling met hetzelfde
  tarief", niet "tariefwijziging".
- **Tarief volgens de regel (reviewronde 21-10-2026, F1067):** is de leverdatum ingevuld, dan berekent de kern met
  `peilmoment::tarieven` (art. 13 en de `Peilregel` van de wijziging) welk tarief geldt voor een factuurplichtige
  prestatie op de leverdatum, gefactureerd op de factuurdatum, zonder eerdere betaling, in het factuurstelsel. Dat tarief
  staat in de `Tariefkeuze` (`volgens_regel`). Geeft de keuze van de gebruiker een ander tarief, dan volgt een tweede,
  uitdrukkelijke waarschuwing ("volgens de overgangsregel geldt het tarief van <datum>: x%. U kiest y%."); de keuze blijft
  toegestaan (D-F984). Geen uitspraak (`ONBEKEND`) bij een verlegde code (eigen verschuldigdheid van de afnemer, niet
  gemodelleerd), als levering en dienst een andere uitkomst geven (peilregel "alleen diensten") of als `peilmoment`
  weigert. Een betaling vóór de factuur, een te late factuur waarvan de leverdatum ontbreekt en het kasstelsel van de
  leverancier zijn niet bekend en dus niet meegenomen; de tekst zegt dat.
- **Auditlog (F1065, besluit regisseur 21-10-2026):** geen eigen kolom en geen migratie. Bij het boeken komt een
  auditregel `inkoopfactuur`/`tariefkeuze` met de gekozen datum ("Tarief volgens …") en de getoonde
  tariefwaarschuwingen, in dezelfde transactie als de boeking; alleen als er een wijziging rond de datum lag of de
  gebruiker de leverdatum koos.
- **Uitgesteld (F1066, besluit regisseur 21-10-2026):** één tariefdatum per document. Wordt splitsing ooit gebouwd, dan via
  betalingen die als `Ontvangst` in `peilmoment` gaan (art. 13 lid 2, alleen voor het ontvangen deel), niet met een
  schakelaar per regel.
- **Zekerheid:** HOOG (tekst art. 13 lid 1–2, art. 15 lid 1 a, art. 28 vervallen); MIDDEL (factuurdatum als standaard,
  het venster); LAAG/`ONBEKEND`: het overgangsrecht van een toekomstige wijziging en de bedragen bij een gedeeltelijke
  vooruitbetaling (die worden niet gesplitst; de gebruiker kiest één datum per document).
- **Instelling:** per document ("Tarief volgens": factuurdatum of datum van levering); geen administratie-instelling.
- **Wijzigingen:** `crates/boekhoud-core/src/inkoop.rs` (`Tariefpeil`, `Tariefkeuze`, `Regeltarief`, `tariefkeuze`,
  `volgens_regel`, `afwijking_tekst`, geen weigering meer), `boekhoud-infra` (auditregel `tariefkeuze`), `boekhoud-app` (`tariefpeil`, `tariefkeuzes`), `packages/contracts`, het
  inkoopscherm, tests; `FUNCTIONEEL-DESIGN.md` §5.4.
- **Status:** BESLOTEN (operator 21-10-2026, D-F984); beoordeeld op onderzoek 21-10-2026.

## 7. Btw-vlaggen en de overige punten uit BTW-REGELINGEN.md (T4), F5 en F6

Het besluit (a) uit [`BTW-REGELINGEN.md`](BTW-REGELINGEN.md) §4 blijft: de vlaggen blijven bestaan, met een melding uit de
werkelijk gebruikte codes per tijdvak en een plausibiliteitscontrole. De zin "TE VALIDEREN door een registeraccountant"
in dat document wordt vervangen door een verwijzing naar dit hoofdstuk.

<a id="t4-kor"></a>
### T4-KOR — KOR-vlag

- **Besluit:** vlag per administratie met `geldig_van`/`geldig_tot` (I3, T4-B4), standaard uit (S04). Bij KOR aan: alleen
  `KOR-VRIJ` als verkoopcode, geen aftrek, geen btw op de factuur, in principe geen aangifte; plausibiliteitswaarschuwing bij
  geboekte btw > 0; melding bij een jaaromzet die € 20.000 nadert. Aanmelden uiterlijk 4 weken vóór het tijdvak (C10);
  afmelden minstens 4 weken vooraf; na afmelden de rest van het jaar en het jaar erna niet opnieuw. Waarschuwingstekst en
  onboardingtekst volgens `BTW-REGELINGEN.md` §4 (B5, B6); `FUNCTIONEEL-DESIGN.md` "KOR-aangifte per kwartaal" schrappen (B7).
- **Zekerheid:** HOOG (W-OB art. 25a lid 1, 4, 5, 7, 9; BD-KOR, BD-KOR-VW, BD-KOR-AAN, BD-KOR-AF, BD-KOR-BET); ONBEKEND
  (minimale deelnameduur: niet afdwingen; EU-KOR: alleen zoekresultaat, niet bouwen).
- **Uitvoering (18-10-2026):** migratie 023 (geldigheid), plausibiliteitswaarschuwing bij geboekte btw, teksten en onboardingtekst in de app; de ingangsdatum kiest de gebruiker nog niet zelf (`VOORTGANG.md` F149). `TE VALIDEREN`.
- **Status:** BESLOTEN (research 18-10-2026).

<a id="t4-oss"></a>
### T4-OSS — OSS-vlag

- **Besluit:** zie RA-01 (S01, S02). De vlag krijgt `geldig_van`/`geldig_tot`. Onder de drempel: omzet in rubriek 1; de
  OSS-melding staat los van de gewone aangifte. Niet voor margegoederen en installatieleveringen.
- **Zekerheid:** HOOG (BD-AFSTAND, BD-EUPART, BD-OSS); ONBEKEND (ingangsdatum).
- **Status:** BESLOTEN (research 18-10-2026).

<a id="t4-verlegging"></a>
### T4-VERLEGGING — verlegging-vlag

- **Besluit:** verlegging is per transactie, niet per ondernemer; de vlag is alleen een hint (S32, geen geldigheidsdatum).
  Melding als verlegde codes zijn gebruikt terwijl de vlag uit staat, en omgekeerd. Codes en rubrieken volgens RA-10 en
  RA-11 (de lijst met `INKOOP-VERLEGGING-*` in `BTW-REGELINGEN.md` §2.3 vervalt). T4-B1 is opgelost door RA-10. T4-B8: de
  bouwgrens van € 50.000 heeft geen bron en wordt uit `FUNCTIONEEL-DESIGN.md` verwijderd (de enige gevonden drempel, € 10.000
  per levering in W-UBOB art. 24ba onderdeel g, betreft mobiele telefoons, chips, spelcomputers, tablets en laptops). T4-B9:
  de grondslag is W-OB art. 12 lid 5 jo. W-UBOB art. 24b en 24ba, niet het BW.
- **Zekerheid:** HOOG (BD-VERLEG, BD-VERLEG-OA, W-OB, W-UBOB); MIDDEL (KG-VERLEG, alleen zoekresultaat, over de reikwijdte bouw).
- **Uitvoering (18-10-2026):** de melding volgt de verleggingscodes die in het tijdvak zijn gebruikt, ook met het kenmerk uit; de vlag zelf blijft een hint zonder geldigheid. Geen aparte melding in omgekeerde richting (vlag aan, geen codes).
- **Status:** BESLOTEN (research 18-10-2026).

<a id="t4-kasstelsel"></a>
### T4-KASSTELSEL — kasstelsel-vlag

- **Besluit:** vlag per administratie met `geldig_van`/`geldig_tot`, standaard uit (S31). Bij het kasstelsel is de btw
  verschuldigd bij ontvangst (BD-FACT, BD-KAS); de app berekent het tijdvak nog op factuur- of boekdatum. Zolang de
  kasberekening niet is gebouwd, **blokkeert** een nieuwe bevinding het gereedmelden van een aangifte voor een administratie
  met kasstelsel aan; het concept en de export blijven beschikbaar met die melding. Dit is strakker dan de waarschuwing uit
  T4 §4, omdat de aangifte anders aantoonbaar onjuist kan zijn (CLAUDE.md: de strakkere regel geldt).
- **Zekerheid:** HOOG (verschuldigdheid bij ontvangst; verplichte branches en de 80%/90%-regels, BD-KAS-WIE); MIDDEL (blokkade);
  ONBEKEND (omzetgrens, wetsartikel, per transactie of per ondernemer: niet onderzocht).
- **Uitvoering (18-10-2026):** bevinding V01 *Kasstelsel nog niet berekend* blokkeert het gereedmelden zolang de vlag aan staat of een kasstelselperiode het tijdvak raakt; concept en export blijven beschikbaar. `TE VALIDEREN`.
- **Status:** BESLOTEN (research 18-10-2026).

<a id="t4-b10"></a>
### T4-B10 — Toelichting rubriek 1a (OSS-omzet niet invullen)

- **Besluit:** de tekst klopt (BD-TOEL26 1a, geciteerd in RA-01). Zekerheid HOOG. **Status:** BESLOTEN (research 18-10-2026).

<a id="f5"></a>
### F5 — KOR-meldtermijn in FD, meldingscentrum en prompt 95

- **Besluit:** de tekst "deadline 31 december" wordt "aanmelding uiterlijk 4 weken vóór het belastingtijdvak waarin de KOR
  moet ingaan (bij kwartaalaangifte: uiterlijk 3 december voor 1 januari)". Zekerheid HOOG (BD-KOR-AAN; W-OB art. 25a lid 5).
  Bestanden: `FUNCTIONEEL-DESIGN.md` §3.2, `docs/MELDINGSCENTRUM.md`, `ai/prompts/95-inrichting-nieuwe-administratie.md`.
  **Status:** BESLOTEN (research 18-10-2026).

<a id="f6"></a>
### F6 — Jaaraangifte btw

- **Besluit:** alleen als aan alle vier voorwaarden is voldaan (BD-TIJDVAK; al verwerkt in `FUNCTIONEEL-DESIGN.md` §3.2).
  Zekerheid HOOG voor de voorwaarden; wettelijke grondslag `ONBEKEND`. Resterend: prompt 95 afkeurgrond 3 en FD §5
  "Aangiftegrenzen" nalopen. **Status:** BESLOTEN (research 18-10-2026).

## 8. Werkpakketten in volgorde van uitvoering

"Expert-review" = review door een sceptische expert-agent vóór de push (CLAUDE.md §0.9 punt 7): nodig bij een schema- of
migratiewijziging, een wijziging van een publiek contract (`packages/contracts`, de CSV-contracten van `data/`, de API), of een
wijziging die meerdere lagen raakt.

| # | Werkpakket | Inhoud | RA-punten | Schema- of contractwijziging → expert-review |
|---|---|---|---|---|
| WP1 | **Datacorrecties zonder contractwijziging** (eerst: voorkomt nu verkeerde uitkomsten) | rijen weg: `VRIJ-NOTARIS`, `NUL-GERECHT`, `KOR-LAAG`, `VRIJ-WONING` (+ twee onroerende-zaakcodes); `LAAG-BOUW-09` naam; `VRIJ-SPORT` opmerking + `LAAG-SPORT-09`; basisregels; rubrieken-CSV 1e; controlepunten-teksten; `7001`/`7002`; `4400`-naam; toelichting `0100`; `jaarrekening-bijschriften.md` §1; renterijen; EU-tariefcorrecties FI/LT/MT/AT/DK binnen het huidige schema; teksten F5/F6, T4-B5 t/m B9; tests en tellingen aanpassen | RA-02, 05, 06, 07, 09, 12, 13, 14, 15 (tekst), 16, 17 (waarden), 18, 32 (tekst), 33 (data), F5, F6, T4 | nee (wel tests en de e-factuurcrate) |
| WP2 | **Datacontract btw-codes en tarieven** | tarieftype `verlegd`; `btw_aangifte` `verlegd` en `marge`; categorie `herziening` met tarief `n.v.t.`; kolommen `rubriek_voorbelasting` en `rubriek_status`; nieuwe codes (`VERLEGD-NL`, inkoop verlegd/EU/invoer, `MARGE-*`, `HERZIENING-*`); `eu-btw-tarieven.csv` lange vorm; nieuw `btw-parameters.csv`. **De waarde `voorbelasting_aftrekbaar = gedeeltelijk` is op 27-11-2026 vervallen** (RA-12): de splitsing gebeurt op regelniveau. | RA-08, 10, 11, 12, 15, 17, 26, 28, 37 | **ja** |
| WP3 | **Aangifte-engine** | btw-regel zonder grondslag; rubrieken 1c, 1d, 2a, 4a, 4b berekenen (verlegd: rubriek X + 5b; herziening: 1a/1b/5b); omzetkolom 1c/1d/2a; totaal 5a − 5b in concept, pagina en export; P01-tolerantie; P14-uitzondering; P17 met meetmethode; P20; R03 per aspect met bevestiging, alleen voor codes in het tijdvak; bevestigingsstap met auditregel bij gereedmelden over een open periode (R06); R05 blokkade met markering "buiten de btw"; R07 lopend tijdvak; blokkade bij kasstelsel; margecodes blokkeren tot WP10; KOR-plausibiliteit | RA-15, 16, 19–31, 37, T4 | **ja** (`packages/contracts` voor het totaal; tabellen `btw_code_bevestiging` en markering) |
| WP4 | **Instellingen per administratie** | opslag en scherm voor S01, S02, S04–S07, S09–S12, S13, S14, S15–S19, S20, S21, S23, S31, S32; geldigheidsperiodes voor de vlaggen (`btw_vlag` + `geldig_van`/`geldig_tot`) en S01, S04, S06, S07, S20; elke wijziging in het auditlog. S42 is al gebouwd in WP-KV-B1 (migratie 055; ingangsdatum, geen `geldig_tot`). | alle met een instelling | **ja** (migratie, contract) |
| WP5 | **Rekeningschema: standaard btw-code** | S03; inlezen en valideren van de kolommen; structuurregel; voorinvulling; KOR-uitzondering; S08 zakelijk gebruik | RA-03, 04, 12 | **ja** (migratie) |
| WP6 | **Vaste activa en KIA** | herzieningsboeking met code en datum = afstootdatum; `Levering::Onttrekking` en vrijgesteld met aftrekrecht (S22); `Herzieningssoort::Geen`, `Methode::Geen`, groep `grond` (KIA-uitgesloten); 20%-waarschuwing; herzieningsregel in 1a/1b/5b (C11); KIA-velden S27, S28, S30 en de rekenregels | RA-35, 36, 37, 38 | **ja** (migratie op `vaste_activa`, activagroepen-CSV) |
| WP7 | **Herinneringen, WIK en rente** | termijnen S15–S17; harde validatie consument ≥ 14 dagen; tweede herinnering = 14-dagenbrief; rentetype uit de relatiesoort; rentetabel met `ONBEKEND` voor H1-2026; WIK na deelbetaling met melding | RA-33 | nee voor de kern; ja voor de opslag van de instellingen (via WP4) |
| WP8 | **Betalingsverschil** | verschilsoort (a/b/c); geval "korting op factuur, te late betaling" (REPORTED, alleen na besluit); verwijzing naar creditnota; rekeningen S19; grens S18; markering voor R05 | RA-34 | **ja** (contract van het betaalbesluit) |
| WP9 | **Jaarafsluiting** | validatie passief + RGS-prefix `BEiv` (C13); standaard uit de rechtsvorm (S14; bv: `2460`, C12); omschrijving afsluitboeking | RA-32 | nee (alleen validatie; instelling via WP4) |
| WP10 | **OSS-stroom en margeregeling** | ADR OSS; tabel `oss_regel` en kwartaaloverzicht (export, geen indienen); margeberekening in de kern | RA-01, 08 | **ja** (nieuw datamodel; ADR) |
| WP11 | **Documenten en prompts** | RA-verwijzingen vervangen (§10); `docs/BTW-AANGIFTE-BEREKENING.md`; `FUNCTIONEEL-DESIGN.md` §5.5, §5.6, §5.7.1, §5.8.1; `GENERATIE-CATALOGUS.md`; prompts 60, 70, 95 en eval 70; `data/README.md`; `docs/BRONNEN-FISCALE-WIJZIGINGEN.md` §I | alle | nee |

Volgorde: WP1 → WP2 → WP3 en WP4 → WP5 → WP6 → WP7 → WP8 → WP9 → WP10; WP11 loopt mee met elk pakket (CLAUDE.md §0.7 D3,
D10). Een pakket is pas af als de poorten uit CLAUDE.md §6.3 groen zijn en de data-integriteit (D5) is gecontroleerd.

## 9. Wat ONBEKEND blijft

Deze punten zijn niet gevonden of niet gelezen. De app verzint hier niets: zij toont `ONBEKEND`, kiest de behoudende
variant of laat de gebruiker kiezen.

| # | Punt | RA | Gevolg in de app |
|---|---|---|---|
| O1 | Aanhef en voorwaarden van W-OB art. 12 lid 3 | RA-02 | geen; per transactie |
| O2 | Officiële nationale bron voor LT en 20 andere lidstaten | RA-17 | `te-valideren`; geen automatisch voorstel |
| O3 | Btw-behandeling PSP-kosten, coworking, `6410` (incassokosten `7602` zijn btw-belast, voorstel `INKOOP-21`) | RA-03 | klasse C: kiezen bij boeken; `7602`: voorstel `INKOOP-21` |
| O4 | Onderdeel van art. 11 voor effecten; schadevergoeding per geval | RA-04 | geen standaardcode |
| O5 | Ingangsdatum OSS voor een NL-ondernemer | RA-01, T4 | gebruiker vult in |
| O6 | Doorbelaste notariskosten en leges; btw op proces- en incassovergoedingen | RA-06, RA-09 | markering "buiten de btw" of de code van de prestatie |
| O7 | Formule margeregeling (marge inclusief btw); e-factuurcategorie marge; EN 16931 categorie `AE` | RA-08, RA-10 | formule gebouwd (K2-MARGE-1) en margecodes ingedeeld; e-factuur "niet ondersteund" (MARGE-TEKST-1) |
| O8 | Aftrekvoorwaarden bij invoer (ministeriële regeling); verplichte verlegging bij invoer (bijlage A W-UBESCH) | RA-11 | **gesloten 22-11-2026:** art. 10 Uitvoeringsbeschikking en bijlage A zijn gelezen; zie `docs/btw-verificatie/INKOOP-INVOER-GROEP.md` |
| O9 | Elementnamen Nederlandse Taxonomie 2026 | RA-15, 22, 23 | restrisico gemeld bij export |
| O10 | Afronding ICP-bedragen per afnemer | RA-20 | HALF_UP per afnemer (ontwerpkeuze) |
| O11 | Meetmethode grens € 1.000 | RA-28 | S11, behoudende standaard |
| O12 | Handelsrente 1-1-2026 t/m 30-6-2026 | RA-33 | afgeleide 10,15%-rij `te-valideren`; officiële bron ontbreekt |
| O13 | Incassokosten na deelbetaling (WIK-hoofdsom na een deelbetaling blijft een open vraag; DeepSeek: aanmaningsdatum, geen bron); btw bij overige betalingsverschillen; afboekgrens; btw over de korting bij te late betaling (REPORTED) | RA-33, RA-34 | restant met melding; geen grens |
| O14 | Datering afsluitboeking; verdeling per vennoot (vof) | RA-32 | bestaande datering; beperking gemeld |
| O15 | Btw-herziening bij afstoten zonder levering (bron: Uitvoeringsbeschikking OB art. 14; conclusie blijft ONBEKEND); btw over een onttrekking | RA-36 | niets berekend of geboekt; melding "mogelijk geen herziening; niet vastgesteld" |
| O16 | Afronding KIA: hele euro's, in het voordeel toegestaan (BD-MBIJ, MIDDEL; afronding bij invullen); bijtelling; KIA bij de Vpb; herziening en investeringsbedrag | RA-35 | centen in de indicatie met melding; "Vpb niet onderzocht" |
| O18 | Minimale deelnameduur KOR; EU-KOR | T4 | niet afdwingen; niet bouwen |
| O19 | Kasstelsel: omzetgrens, wetsartikel, per transactie of per ondernemer | T4 | blokkade tot de kasberekening bestaat |
| O20 | "Middelingsbesluit KOR" | RA-05 | niet gevonden; rij verwijderd |
| O21 | "Behangen" in het 9%-tarief (BD-WONING) tegenover de wettekst | RA-13 | niet in de codenaam |
| O22 | Wettelijke grondslag van de voorwaarden voor de jaaraangifte | F6 | voorwaarden van BD-TIJDVAK |

O17 (WOZ-peildatum voor de bodemwaarde) is op 24-10-2026 geverifieerd; alleen de helptekst moet de datum nog noemen.

## 10. Documenten die nog naar een RA verwijzen

Buiten de bestanden van deze stap verwijzen deze plaatsen nog naar een registeraccountant. Ze worden in WP11 aangepast naar
"besluit op onderzoek, zie `docs/BESLUITEN-FISCAAL.md`". Status `REPORTED`, ernst `LOW` (tekst, geen gedrag).

| Bestand | Plaats |
|---|---|
| `FUNCTIONEEL-DESIGN.md` | §3.2 rij "BTW-aangifte per jaar" (verwijzing naar de RA-reviewlijst), §5.7.1 (resultaatverwerking "door een registeraccountant"), slot "wettelijk review-gate door een registeraccountant" |
| `TECHNIEK-ONTWERP.md` | §6: "Fiscale uitkomsten in de fixtures worden door een registeraccountant (RA) beoordeeld" |
| `docs/BTW-REGELINGEN.md` | statusregel, §3 en §4 ("TE VALIDEREN door een registeraccountant") |
| `docs/BTW-AANGIFTE-BEREKENING.md` | §8 en §10 (vragen A1–A13, "totaal wacht op bevestiging door een registeraccountant") |
| App-teksten | o.a. "Verzuim vereist ingebrekestelling of fatale termijn (RA)" (`crates/boekhoud-core/src/herinnering.rs`), de waarschuwing bij een inkoopverschil en de auditregel "zonder btw-correctie, RA-34" |

## 11. Kruiscontrole externe onderzoekers

Vier onafhankelijke onderzoeksagents zouden hetzelfde onderzoek los van dit document doen en elk hun uitkomst naar
`docs/onderzoek/RA-ONDERZOEK-<PROVIDER>.md` schrijven. Stand 18-10-2026: één onderzoeker is binnen; de overige providers waren
niet beschikbaar (limieten). Het tweede externe onderzoek (Big Pickle) is binnen maar nog niet kruisgecontroleerd.

| Onderzoeker | Bestand | Status |
|---|---|---|
| 1 (DeepSeek V4.1 Flash 1017) | [`onderzoek/RA-ONDERZOEK-DEEPSEEK.md`](onderzoek/RA-ONDERZOEK-DEEPSEEK.md) · kruiscontrole: [`onderzoek/KRUISCONTROLE-DEEPSEEK.md`](onderzoek/KRUISCONTROLE-DEEPSEEK.md) | verwerkt (C11, C12); EENS 20, AFWIJKEND 9, AANVULLEND 5, ONJUIST-EXTERN 3, ONJUIST-ONS 1 |
| 2 (Big Pickle) | [`onderzoek/RA-ONDERZOEK-BIG-PICKLE.md`](onderzoek/RA-ONDERZOEK-BIG-PICKLE.md) | binnen (overgenomen 21-10-2026, integratie Y2); drie feiten nagelopen; **kruiscontrole tegen §4 nog niet uitgevoerd** |
| 3 | `docs/onderzoek/RA-ONDERZOEK-<PROVIDER>.md` | provider niet beschikbaar (limieten) |
| 4 | `docs/onderzoek/RA-ONDERZOEK-<PROVIDER>.md` | provider niet beschikbaar (limieten) |

Verwerking van de DeepSeek-kruiscontrole: ONJUIST-ONS (RA-37) is overgenomen als C11; AFWIJKEND RA-32 als C12; de AANVULLENDE
punten en de gaten (RA-03, 24, 25, 30, 34, 35, 36, 38) zijn in de betreffende besluiten verwerkt. Niet gewijzigd omdat ons
besluit beter onderbouwd of strakker is: RA-04, 11, 16, 23, 27, 28, 29, 33, 34 (hoofdbesluit). Alle gewijzigde besluiten zijn
`te-valideren` totdat de operator ze bevestigt.

Werkwijze voor de volgende bestanden: per RA-punt de besluiten naast elkaar leggen; een afwijking wordt alleen overgenomen met een
officiële bron die hier ontbreekt of die hier verkeerd is gelezen; elke afwijking en de keuze komen in §4 als nieuwe regel C14 en
verder. Bestanden die nog niet bestaan worden niet gelinkt (CLAUDE.md §0.7 D9).

## 12. T15 — facturatie selfservice-advertenties (voorstel, `TE VALIDEREN`)

**Status:** `TE VALIDEREN`, peildatum 18-10-2026. Dit is een **voorstel** op grond van onderzoek in officiële
bronnen. De operator heeft het nog niet bevestigd; er is geen registeraccountant aan te pas gekomen. De code
in `server/backend/` gebruikt dit voorstel, maar de status blijft `TE VALIDEREN` tot de operator of een
jurist/fiscalist het bevestigt. Er is geen bestaande waarde in dit document overschreven.

### 12.1 Vraag

Welke btw en welke factuurvermeldingen gelden voor een Nederlandse leverancier die een adverteerder een
reclamedienst levert en het advertentiebudget vooraf laat betalen? Drie gevallen:

1. een Nederlandse zakelijke afnemer (en een Nederlandse particulier);
2. een zakelijke afnemer in een andere EU-lidstaat met een geldig btw-id;
3. een afnemer buiten de EU, en een EU-afnemer zonder (gecontroleerd) btw-id.

### 12.2 Bronnen

| ID | Bron | URL | Zekerheid |
|---|---|---|---|
| T15-1 | Wet op de omzetbelasting 1968 (BWBR0002629), art. 35a: verplichte vermeldingen op de factuur | https://wetten.overheid.nl/BWBR0002629/2026-01-01/0 | HOOG (wettekst) |
| T15-2 | Belastingdienst, Factuureisen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/factuureisen/factuureisen | HOOG |
| T15-3 | Belastingdienst, Facturen maken (ook bij een vooruitbetaling) | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/facturen_maken | HOOG |
| T15-4 | Wet op de omzetbelasting 1968, art. 6: plaats van een dienst | https://wetten.overheid.nl/BWBR0002629/2026-01-01/0 | HOOG (wettekst) |
| T15-5 | Belastingdienst, Btw berekenen bij diensten aan afnemers in andere EU-landen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_naar_andere_eu_landen/btw_berekenen_bij_diensten/btw_berekenen_bij_diensten_aan_afnemers_in_andere_eu_landen | HOOG (hoofdregel) |
| T15-6 | Belastingdienst, Extra factuureisen bij diensten (btw-id afnemer en "btw verlegd") | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_naar_andere_eu_landen/factureren/extra_factuureisen_bij_diensten | HOOG |
| T15-7 | Belastingdienst, Hoe werkt btw verleggen? | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/waarover_btw_berekenen/verleggingsregeling/hoe_werkt_btw_verleggen | HOOG |
| T15-8 | Belastingdienst, Btw-tarieven (21% algemeen tarief) | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/btw_berekenen/btw_tarief/btw_tarief | HOOG |
| T15-9 | Ondernemersplein, Diensten leveren binnen de EU (hoofdregel en uitzonderingen) | https://ondernemersplein.overheid.nl/internationaal-ondernemen/exporteren/diensten-leveren-binnen-de-eu | HOOG (hoofdregel) |

**Afleiding (MIDDEL).** Reclame maken is een dienst. Zij staat niet in de bijzondere regels van art. 6a–6i
Wet OB en niet in de uitzonderingen die de Belastingdienst op T15-5 en T15-9 noemt. Daarom geldt voor een
zakelijke afnemer de hoofdregel: de plaats van dienst is het land van de afnemer en de btw wordt naar hem
verlegd. Voor een particuliere afnemer geldt de hoofdregel van art. 6: de plaats van dienst is Nederland en
geldt 21%.

### 12.3 Voorstel

| Geval | Tarief | Vermelding op de factuur | Zekerheid |
|---|---|---|---|
| Nederlandse zakelijke afnemer | 21% | Het algemene btw-tarief en het btw-bedrag; geen verleggingsvermelding | HOOG (T15-8, T15-1) |
| Nederlandse particulier | 21% | Als binnenland | HOOG (T15-8) |
| Zakelijke afnemer in een andere EU-lidstaat, btw-id **in VIES gecontroleerd** | 0% (btw verlegd) | "btw verlegd", het btw-id van de afnemer, het bedrag exclusief btw, het referentietarief van 21% en het tarief dat zou gelden als niet was verlegd | MIDDEL (T15-4, T15-5, T15-6, T15-7, T15-9) |
| Zakelijke afnemer in een andere EU-lidstaat, btw-id **niet** gecontroleerd | **GEBLOKKEERD** | Geen factuur en geen betaling; eerst VIES-controle | MIDDEL; behoudende route |
| Afnemer buiten de EU | **GEBLOKKEERD** | Geen factuur en geen betaling; de fiscale route is niet met zekerheid vastgesteld | LAAG/ONBEKEND; open punt |

**Vooruitbetaling.** Uit T15-3 volgt dat ook bij een vooruitbetaling een factuur wordt uitgereikt. De code
maakt de factuur daarom direct bij de door de provider bevestigde voorafbetaling, niet pas bij de eerste klik.

**Bedrag en btw.** Het campagnebudget is het bedrag **exclusief btw**. De adverteerder betaalt het budget plus
de btw vooraf; de factuur toont netto (het budget), het tarief, de btw en het totaal. Wat niet is verbruikt,
wordt aan het einde inclusief het bijbehorende btw-deel via de provider terugbetaald. De creditfactuur keert
de netto en de btw om. Dit is een productbesluit, geen wettelijke waarde; het staat daarom als voorstel en
niet als `GEVERIFIEERD`.

### 12.4 Wat de code doet

- `App\Advertenties\BtwBerekening` kiest 21% of 0% volgens de tabel hierboven. Voor verlegging is
  `btw_id_gecontroleerd` op de adverteerder vereist. Die vlag zet een (hoofd)administrator alleen nadat hij
  het nummer handmatig in VIES heeft gecontroleerd; de software doet geen VIES-netwerkoproep.
- `App\Advertenties\FactuurService` legt naam en adres van leverancier en afnemer, beide btw-id's, het
  factuurnummer, de factuurdatum, de prestatie-/betaaldatum, de omschrijving, het bedrag exclusief btw, het
  tarief en het btw-bedrag vast (T15-1 en T15-2). Bij verlegging staan "btw verlegd" en het btw-id van de
  afnemer op de factuur (T15-6).
- Een uitgereikte factuur en een creditfactuur zijn append-only; een latere profielwijziging verandert de
  momentopname niet.
- De leveranciersgegevens komen uit `config/advertenties.php` (omgevingsvariabelen). Zijn naam, adres of
  btw-id niet ingesteld, dan weigert de dienst een factuur te maken in plaats van een onvolledige factuur uit
  te reiken.

### 12.5 Open punten (blijven `TE VALIDEREN`)

1. **VIES.** De controle is handmatig en niet in de software; een automatische VIES-controle is een eigen
   taak (geen netwerkoproep in T15).
2. **Buiten de EU.** De plaats van dienst en de btw-behandeling voor een afnemer buiten de EU zijn niet met
   zekerheid vastgesteld. Facturatie en betaling zijn daarom **GEBLOKKEERD**; een niet-NL-afnemer zonder
   gecontroleerd btw-id wordt ook geblokkeerd.
3. **Particulier of zakelijk.** De code leidt dit af uit land en btw-id; er is geen aparte verklaring van de
   afnemer. Een verkeerde opgave kan tot een verkeerd tarief leiden.
4. **Factuurverzending.** De factuur is in het dashboard zichtbaar; e-mailverzending en een PDF met dezelfde
   opmaak zijn niet gebouwd.
5. **Juridische toets (P3).** Herkenbare reclame, de kwalificatie van het vooraf betaalde budget en de
   algemene voorwaarden blijven open.

### 12.6 Open vraag F573 — handmatige correctiecredit en terugbetaling van ongebruikt budget (`OPEN`)

**Status:** `OPEN`, gesteld op 20-10-2026 (herreview U5, F573). **Besluit van de operator nodig**; er is in
deze ronde **geen** bron onderzocht en Claude beslist dit niet (§6.1 punt 2 en 4, G4). Zekerheid: `LAAG`
(geen bron).

**Vraag.** Een beheerder kan bij een campagne een handmatige creditfactuur maken (bijvoorbeeld bij een
tarieffout), naast de automatische creditfactuur bij de terugbetaling van ongebruikt budget. Hoe verhouden die
twee zich: is een handmatige correctiecredit (a) een correctie van de factuur **zonder** geldstroom, (b) een
correctie **met** terugbetaling van dat bedrag, of (c) iets anders; en hoeveel ongebruikt budget wordt daarna
nog terugbetaald en gecrediteerd?

**Huidig gedrag (behoudend, sinds F475 en F572).** Eén gezamenlijke grens: alle creditfacturen op een factuur
samen zijn nooit hoger dan het laagste van het netto factuurbedrag en het netto vooraf betaalde budget. De
terugbetaling van ongebruikt budget wordt **vóór** de provideraanroep begrensd tot de resterende ruimte. Een
handmatige credit wordt geweigerd zolang er een terugbetaling openstaat (onder de lock van de campagne).
Past de credit bij een **voltooide** terugbetaling toch niet meer (alleen met gegevens van vóór F572), dan wordt
gecrediteerd tot de ruimte, met auditregel `advertentiecreditfactuur terugbetaling begrensd` en een alarm in
het log; de campagne wordt beëindigd en blijft niet hangen.

**Opties.**

| Optie | Inhoud | Gevolg voor geld | Gevolg voor factuur en btw |
|---|---|---|---|
| 1 (huidig) | Eén gezamenlijke grens; de handmatige credit heeft geen eigen geldstroom | Na een handmatige credit krijgt de adverteerder **minder** terug dan het ongebruikte budget: het gecrediteerde bedrag is dan nergens uitbetaald | Factuur minus alle credits blijft ≥ 0; de btw volgt de credits |
| 2 | Een handmatige credit gaat altijd samen met een terugbetaling van dat bedrag via de provider; het ongebruikte budget wordt berekend als betaald − al terugbetaald − verbruikt | Geldstroom en credits lopen gelijk; vraagt een extra providerroute en eigen faalpaden | Factuur minus alle credits blijft ≥ 0 |
| 3 | De handmatige credit is een correctie zonder geldstroom; het verschil wordt een tegoed van de adverteerder dat apart wordt uitbetaald of verrekend | Vraagt een tegoedadministratie en een uitbetaalroute | Twee soorten creditfacturen met verschillende betekenis |

**Wat nodig is voor een besluit.** Een keuze van de operator, bij voorkeur na onderzoek in de bronnen van §12.2
(T15-1 tot T15-3 regelen de vermeldingen op een (credit)factuur; of zij deze samenloop regelen, is **niet**
onderzocht). Tot dat besluit blijft optie 1 staan; die verzint geen fiscale regel, maar kan de adverteerder
te weinig terugbetalen. Bevinding F573, status `REPORTED`.

## 13. Salarisadministratie (SF-1 t/m SF-21, taak SAL-006)

**Herkomst.** Het functioneel ontwerp salarisadministratie ([`SALARIS-FUNCTIONEEL-ONTWERP.md`](SALARIS-FUNCTIONEEL-ONTWERP.md)
§20.2) wees 21 fiscale vragen (SF-1 t/m SF-21) toe aan onderzoek volgens `CLAUDE.md` §6.1. Het onderzoek is op 20-10-2026
in drie batches gedaan (A: SF-1, 2, 3, 6, 11, 12, 14, 20; B: SF-4, 5, 7, 8, 9, 15, 21; C: SF-10, 13, 16, 17, 18, 19) en
daarna door de regisseur samengevoegd. Er is in deze stap **geen rekenregel gebouwd**; de wijzigingen in het ontwerp en de
data staan per punt onder **Wijzigingen**.

**Besluitstatus (20-10-2026).** SF-1 t/m SF-19 zijn **besloten op onderzoek** en door de operator zonder overrule
bevestigd (`docs/BESLUITEN.md` SB-20). **SF-20** (optie C, uitzondering op I2) en **SF-21** (laatste dag van de
verloningsperiode) zijn **besloten door de operator** (SB-2b, SB-7b). Voor de verzekeringsindicaties van een IKV met
code 62 (SF-17) vroeg de operator om ze in andere openbare bronnen uit te zoeken: zie SF-17b in §13.6.

De rapportstatus van elke bevinding blijft `REPORTED` tot de wijziging is gebouwd en geverifieerd.

**Regelnummers.** "HB26 r. 4746" verwijst naar regel 4746 in de uitvoer van `pdftotext -layout` (poppler) op het officiële
bestand met de SHA-256 uit [`tools/loon/bronnen.json`](../tools/loon/bronnen.json). Voor HB26, RV26, CB26, NB27 en GS27 is
nagegaan dat dezelfde opdracht dezelfde regels geeft. GS27 is het bestand
`Gegevensspecificatie aangifte loonheffingen 2027 v2.0 02-07-2026 zonder revisie .pdf` in ODB27.

**Beperking.** wetten.overheid.nl was voor een deel alleen via een samenvattende ophaaltool bereikbaar (WML in batch A en C,
BWBR0035998). Citaten daaruit zijn kort; waar het op de letterlijke tekst aankomt, staat de zekerheid op `MIDDEL`. RJ 271 en
RJ 315 zitten achter een inlog en zijn niet gelezen. Het ODB-document "Samenloop … coderingen" vraagt een inlog op
odb.belastingdienst.nl en is niet gelezen.

### 13.1 Bronnen

| ID | Bron | Vindplaats |
|---|---|---|
| HB26 | Handboek Loonheffingen 2026, uitgave maart 2026 | `tools/loon/bronnen.json` HB26 |
| RV26 | Rekenvoorschriften voor de geautomatiseerde loonadministratie 2026, uitgave januari 2026, versie 2 | `tools/loon/bronnen.json` RV26 |
| RV27x | `1_rekenvoorschriften LH 2027_prinsjesdagversie_15sept2026.xlsx`, tabblad "Rekenregels LH" | in ODB27, map `Rekenvoorschriften` |
| LHT27 | `lht_OSWO_prinsjesdagversie 2027.zip` (officiële tabellen als CSV) met `Leesmij 4.0.txt` | in ODB27; een deel als fixture in `crates/boekhoud-loon/tests/fixtures/` |
| GS27 | Gegevensspecificaties aangifte loonheffingen 2027 v2.0 (02-07-2026) | in ODB27, map `Bericht- en Gegevensspecificaties` |
| XSD27 | `Loonaangifte2027v2.0.xsd` | idem |
| TVC27 | `TijdvakCodesAangifteBetaalDatums 2027.xlsx` | in ODB27; verwerkt in `data/loon/tijdvakken-2027.csv` |
| NB27 | Nieuwsbrief Loonheffingen 2027, uitgave 1 (19-08-2026) | `tools/loon/bronnen.json` NB27 |
| CB26 | Tarieven, bedragen en percentages loonheffingen vanaf 1 januari 2026, uitgave 4 (25-06-2026) | `tools/loon/bronnen.json` CB26 |
| W-WFSV | Wet financiering sociale verzekeringen (BWBR0017745) | https://wetten.overheid.nl/BWBR0017745 (toestand 2026-01-01 en 2026-07-01) |
| W-WLB | Wet op de loonbelasting 1964 (BWBR0002471), toestand 2026-02-21 | https://wetten.overheid.nl/BWBR0002471 |
| W-WML | Wet minimumloon en minimumvakantiebijslag (BWBR0002638), toestand 2026-07-01 | https://wetten.overheid.nl/BWBR0002638 |
| BW2 | Burgerlijk Wetboek Boek 2, toestand 2026-07-01 | https://wetten.overheid.nl/BWBR0003045/2026-07-01 |
| BW7 | Burgerlijk Wetboek Boek 7, toestand 2026-10-08 | `tools/loon/bronnen.json` BW7 |
| SZW-FAQ | Ministerie van SZW, "Veelgestelde vragen invoering wettelijk minimumuurloon", juli 2023 | https://open.overheid.nl/documenten/63da0a56-2e15-47df-b1ac-efb0ca52694a |
| RO-WML24, RO-WML26 | Rijksoverheid, Bedragen minimumloon 2024 en 2026 | https://www.rijksoverheid.nl/onderwerpen/minimumloon/bedragen-minimumloon |
| REG26 | Regeling Minister SZW 2-12-2025 (premiepercentages 2026), Stcrt. 2025, 42324 | https://zoek.officielebekendmakingen.nl/stcrt-2025-42324.html |
| MED-JUL26 | Mededeling SZW en W&P 1-6-2026 (herziening per 1 juli 2026), Stcrt. 2026, 20221 | https://zoek.officielebekendmakingen.nl/stcrt-2026-20221.html |
| STCRT-25913 | Regeling Staatssecretaris van Financiën 10-07-2026 (wijziging URLB 2011), Stcrt. 2026, 25913 | https://zoek.officielebekendmakingen.nl/stcrt-2026-25913.pdf |
| STB-2014-538 | Besluit loonbegrip vergoeding aanzegtermijn en transitievergoeding, Stb. 2014, 538 | https://zoek.officielebekendmakingen.nl/stb-2014-538.pdf; geconsolideerd https://wetten.overheid.nl/BWBR0035998 |
| BD-PGA | Belastingdienst, "Btw en privégebruik auto van de zaak" | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aftrekken/btw_en_de_auto/privegebruik_auto_van_de_zaak/privegebruik_auto_van_de_zaak |
| HR-2017 | Collectieve uitspraak forfait privégebruik auto, Stcrt. 2017, 30976 | https://zoek.officielebekendmakingen.nl/stcrt-2017-30976.html |
| Secundair | accountant.nl (citeert RJ 315.105); AWVN "Rekenregels juli 2026" (kopie SZW) | alleen als aanwijzing, nooit als enige grondslag |

### 13.2 Besluiten per punt

<a id="sf-1"></a>
### SF-1 — Voortschrijdend cumulatief rekenen (VCR) voor premies werknemersverzekeringen en Zvw

- **Vraag:** hoe rekent de kern VCR precies: per werknemer over IKV's, tijdvakken zonder loon, indiensttreding in de
  loop van het jaar of een maand, verdeling van de aanwas over IKV's, welk maximum in het laatste tijdvak
  (12 × € 6.617,41 = € 79.408,92 tegenover jaarbedrag € 79.409), Zvw nooit negatief?
- **Feit (bron, letterlijk):**
  1. **Wet.** W-WFSV art. 17 lid 3: premies "worden per loontijdvak berekend over het verschil tussen het loon dat de
     werknemer in het kalenderjaar heeft genoten tot en met dat loontijdvak en het loon … tot en met het aan dat
     loontijdvak voorafgaande loontijdvak, met dien verstande dat van het bij eenzelfde werkgever genoten loon buiten
     aanmerking blijft het gedeelte dat meer bedraagt dan het … vastgestelde bedrag per loontijdvak, vermenigvuldigd met
     het aantal loontijdvakken van het kalenderjaar". Lid 2: herleiding naar andere loontijdvakken met art. 25 lid 1 en 4
     Wet LB. W-WLB art. 25 lid 1: "een jaar op 260 dagen, een maand op 65/3 dag, een week op 5 dagen". Lid 4: parttimer
     (doorgaans < 5 dagen per week): het uitbetalingstijdvak is het loontijdvak. W-WFSV art. 18 lid 4: jaarbedrag naar
     beneden op hele euro's en het bedrag per 1 januari geldt het hele jaar.
  2. **Drie stappen.** HB26 §6.1 r. 4722–4748: stap 3.1 cumulatief loon; 3.2 cumulatieve heffingsruimte; 3.3 "verder
     met het laagste bedrag"; 3.4 "vermindert dit bedrag met de cumulatieve grondslagaanwas waarover u bij de vorige
     loonbetaling premies … berekend hebt"; 3.5 premie over dit verschil; 3.6 afronden (SF-2).
  3. **Uitgangspunten** HB26 §6.2 r. 4751–4789: (a) nooit meer dan het maximumpremieloon; (b, c) tijdvakmaxima per
     loontijdvak cumulatief vanaf 1 januari; (d) "zonder tijdvakloon is er geen loontijdvak. Er is dan geen
     heffingsruimte" (inhaaleffect r. 4770–4772); (e) loon op het genietingsmoment; (f) een loontijdvak dat een jaar
     overstijgt telt mee in het jaar van het genietingsmoment; (g) negatief loon → negatieve aanwas en premies; (h)
     "cumulatief mag voor de Zvw de berekende grondslagaanwas per jaar nooit negatief worden"; (i) VCR "niet per
     dienstbetrekking of per inkomstenverhouding, maar over alle dienstbetrekkingen / inkomstenverhoudingen heen … en
     ook over alle loonheffingensubnummers" (uitzondering ERD met private uitvoerder, §6.7.7); (j) idem Zvw.
  4. **Alleen grondslagaanwasmethode** (HB26 r. 4794). Tijdvakmaxima "naar beneden afgerond op 2 decimalen"
     (r. 4811–4812). "Het jaarbedrag is een absoluut maximum" (r. 4820–4822). Let op 2 (r. 4830–4833): het maximum
     "wordt steeds bepaald door de loontijdvakbedragen te vermenigvuldigen met het aantal loontijdvakken, maar is nooit
     meer dan het jaarbedrag".
  5. **Tabel 11 (2026)** (HB26 r. 27020–27023; CB26 r. 546): dag € 305,41 · week € 1.527,09 · 4 weken € 6.108,38 ·
     maand € 6.617,41 · kwartaal € 19.852,25 · jaar € 79.409,00.
  6. **Zvw:** minimum cumulatieve aanwas € 0 (r. 4835–4840, 4905–4906, 4944–4952). Werkgeversheffing en inhouding:
     "2 afzonderlijke VCR berekeningen", bij overgang beginnen "met een stand van € 0", in een andere IKV (Let op 5,
     r. 5000–5014). Negatief loon uit een vorig jaar: premies, bijdrage en maximum van dit jaar (Let op 4, r. 4996–4998).
  7. **Indiensttreding.** Per 1 maart: "10 maal het maandmaximum" (r. 4824–4827). Fulltimer halverwege de maand (HB26
     §5.1.1 r. 4383–4400): "10 maal het loontijdvakbedrag van een dag (of 2 maal het loontijdvakbedrag van een week)";
     daarna maandmaximum. Parttimer: het betalingstijdvak (maand) ook in de maand van indiensttreding
     (r. 4441–4443). Maximaal 21,67 dagtijdvakken per maand (r. 4576–4579; r. 9389–9393). Wachtdagen bij ziekte
     breken het tijdvak niet (r. 4592–4595). Twee toegestane methoden bij meerdere dagtijdvakken (r. 5407–5431): per dag
     rekenen en vermenigvuldigen, of over het totaal; alleen voor premies/Zvw.
  8. **Meerdere dienstbetrekkingen** (§6.7.1 r. 5396–5405): doorlopend VCR over alle tijdvakken in het jaar. Overlappende
     tijdvakken "mogen … niet cumuleren" (§6.7.4 r. 5602–5697): alleen het nog niet meegetelde deel toevoegen.
  9. **Verdeling bij samenloop van percentages** (§6.7.2 r. 5446–5460): grondslag en aanwas over het **totale** loon SV;
     daarna "evenredig verdelen door het loon werknemersverzekeringen waarvoor de hoge respectievelijk de lage premie
     geldt te delen door het totale loon … en te vermenigvuldigen met de totale grondslagaanwas"; "rekenkundig
     afronden". Rubrieken per IKV: GS27 r. 5687–5770 ("Aanwas in het cumulatieve premieloon AWf laag … voor de
     inkomstenverhouding"); het collectieve totaal is de afgeronde som van de onafgeronde IKV-bedragen
     (GS27 r. 1982–1989).
  10. **53e week** (§6.7.3 r. 5567–5600): afzonderlijk: "voegt u voor de 53e week nog maximaal € 0,06 aan de
      cumulatieve stand … toe" (fictief jaar € 60.000, 13 × € 4.615,38 = € 59.999,94); samen met week 49–52 als
      5-weekperiode: "€ 4.615,44 (€ 60.000 – € 55.384,56)". Weekloon: € 60.000 – 52 × € 1.153,84 = € 0,32.
  11. **Anoniementarief:** geen maximumpremieloon (HB26 §7.7.2 r. 8101–8110).
- **Besluit (algoritme voor de kern, per werknemer, per jaar, per "VCR-reeks"):**
  - **VCR-reeksen** per werknemer: één voor de werknemersverzekeringen (loon SV, kolom 8), één voor Zvw-werkgevers-
    heffing en één voor Zvw-inhouding (kolom 12), elk over **alle** IKV's en subnummers van deze werkgever
    (uitgangspunt i). Fondsen AWf/Aof/Wko/Whk delen dezelfde aanwas; het percentage verschilt per fonds.
  - **Per genietingsmoment g** (verloning met betaaldatum in jaar J):
    1. `T(g)` = de loontijdvakken van jaar J waarover op `g` **tijdvakloon** wordt genoten (bijzondere beloning alleen →
       geen tijdvak, uitgangspunt d). Tijdvaksoort: maand/4 weken/week/dag/kwartaal volgens het loontijdvak (Wet LB
       art. 25); fulltimer met in- of uitdienst of onbetaald verlof in de periode: volle weken × weekmaximum + resterende
       werkdagen × dagmaximum, totaal maximaal 21,67 dagen per maand (HB26 §5.1.1, §5.1.5); parttimer: het
       uitbetalingstijdvak (Wet LB art. 25 lid 4).
    2. `cum_max(g) = min(jaarbedrag, cum_max(vorige g) + Σ tijdvakmaxima van de **nog niet** meegetelde delen van T(g))`
       (overlap telt niet dubbel, §6.7.4). Niet verzekerd op het genietingsmoment → geen tijdvak voor die reeks
       (§7.7.2 r. 8040–8046). Anoniem → geen maximum.
    3. `cum_loon(g) = cum_loon(vorige g) + Σ loon SV (resp. Zvw-loon) van alle IKV's op g` (ook bijzonder loon).
    4. `cum_grondslag(g) = min(cum_loon(g), cum_max(g))`; **voor Zvw** daarna `max(0, …)`.
    5. `aanwas(g) = cum_grondslag(g) − cum_grondslag(vorige g)` (kan negatief zijn, niet cumulatief onder 0 voor Zvw).
    6. **Verdeling over IKV's:** `aanwas_ikv = rekenkundig(aanwas × loonSV_ikv(g) / Σ loonSV(g), 2)` volgens §6.7.2, met
       het afrondingsverschil op de IKV met het grootste aandeel zodat de som exact gelijk is aan `aanwas` (productkeuze,
       zie Zekerheid). Is `Σ loonSV(g) ≤ 0` terwijl `aanwas ≠ 0`, of heeft een IKV negatief loon SV: `ONBEKEND` → blokkerende
       melding "Verdeling over dienstverbanden niet automatisch mogelijk" (behoudend, G4).
    7. Premie per fonds per IKV: `rekenkundig(aanwas_ikv × percentage, 2)` (SF-2). Samenloop AWf hoog/laag of Aof
       laag/hoog binnen één aanwas: eerst evenredig splitsen (§6.7.2), daarna per deel premie.
  - **Laatste tijdvak:** **geen** automatische ophoging naar het jaarbedrag. 12 maandtijdvakken geven
    `cum_max = 12 × € 6.617,41 = € 79.408,92`; 13 vierwekentijdvakken `€ 79.408,94`. Het jaarbedrag € 79.409 is alleen
    een plafond. Alleen een **extra** tijdvak (53e week, extra loontijdvak) kan tot het jaarbedrag aanvullen (§6.7.3).
  - **Correctie** van een eerder tijdvak (`docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §8.6 B): de hele reeks vanaf het
    gecorrigeerde genietingsmoment opnieuw doorrekenen; verschillen per tijdvak.
- **Testgevallen (letterlijk uit HB26; bedragen fictief):**
  - Vb 2 (r. 4847–4863): jaarmax € 60.000, maand € 5.000; loon 4.300 / 5.500 / 5.500 → aanwas 4.300,00 / 5.500,00 / 5.200,00.
  - Vb 3 Zvw (r. 4913–4926): 4.300 / 5.600 / 5.600 → 4.300,00 / 5.600,00 / 5.100,00.
  - Vb 4 negatief (r. 4954–4986): SV −1.700 / 5.600 / 5.600 → aanwas −1.700 / 5.600 / 5.600, premie 10%: −170,00 / 560,00 /
    560,00; Zvw aanwas 0 / 3.900 / 5.600, bijdrage 7%: 0 / 273,00 / 392,00.
  - Vb 5 (r. 5020–5040): 5.300 / 3.300 / 5.300 / 4.300 / mei alleen vakantiebijslag 3.800 → cum max 5.000 / 10.000 / 15.000 /
    20.000 / 20.000; aanwas 5.000 / 3.600 / 5.300 / 4.300 / 1.800.
  - Vb 6 en 7 (r. 5046–5077): geen tijdvakloon in het jaar → geen premies; latere tijdvakken → inhaaleffect.
  - §6.7.4 Vb 3 (r. 5629–5697): max € 4.615,38 (4 wk), week € 1.153,84, dag € 230,76 → cum max 4.615,38; +2.076,88 =
    6.692,26; +2.538,44 = 9.230,70; +2.307,68 = 11.538,38.
  - §6.7.2 AWf (r. 5471–5500): hoog 8%, laag 5%, Ltv € 5.000; A = 2.500/1.000/2.000/3.000, B = 3.500/2.500/3.000/4.000 → E =
    5.000/4.500/5.000/5.500; F = 2.083,33/1.285,71/2.000,00/2.357,14; G = 2.916,67/3.214,29/3.000,00/3.142,86;
    H = 166,67/102,86/160,00/188,57; I = 145,83/160,71/150,00/157,14. Aof (r. 5534–5565): hoog 7%, laag 5,5%, Wko 0,5%:
    H = 145,83/90,00/140,00/165,00; I = 160,42/176,79/165,00/172,86; J = 25,00/22,50/25,00/27,50.
  - §6.7.3 (r. 5580–5600): 53e week apart +0,06 (4 wk) en +0,32 (week); 5-weekperiode +4.615,44.
  - §6.7.5 Vb 2 en 3 (r. 5741–5826) en §6.7.6 Vb 2 (r. 5851–5880): overlappende maand/kwartaal, uitkomstkolommen letterlijk
    overnemen.
  - Echte 2026-waarden: 12 × 6.617,41 = 79.408,92 (geen € 0,08 extra in december); 13 × 6.108,38 = 79.408,94.
- **Zekerheid:** **HOOG** voor de stappen, de uitgangspunten, tabel 11, de overlapregel, Zvw ≥ 0, de
  indiensttredingsregels en "geen ophoging in het 12e maandtijdvak" (W-WFSV art. 17 lid 3 en HB26 r. 4830–4833 letterlijk;
  de uitkomst € 79.408,92 is rekenkunde). **MIDDEL** voor de verdeling van de aanwas over **IKV's** buiten samenloop
  (afgeleid uit §6.7.2 en GS27; een algemene IKV-verdeelregel is niet gevonden). **LAAG** voor het toewijzen van het
  afrondingsverschil en voor de blokkade bij `Σ loon ≤ 0`.
- **Bronnen:** W-WFSV art. 17, 18; W-WLB art. 25; HB26 §5.1, §6.1–6.7, §7.7.2, tabel 11; CB26 tabel 11; GS27 r. 1962–1989,
  5687–5770.
- **Instelling:** methode bij meerdere dagtijdvakken (methode 1 "per dag" of methode 2 "totaal", HB26 r. 5407–5426),
  standaard **methode 2** (minste afronding, sluit aan op I2). Geen andere instelling.
- **Wijzigingen:** `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §7.5 (formule vervangen door het algoritme hierboven: tijdvakken
  per soort, overlap, plafond, drie reeksen, IKV-verdeling; "aantal verloonde tijdvakken" is onvolledig), §6.8
  (cumulatief per reeks, niet per IKV), §20.2 SF-1 → besloten; `data/loon/premies.csv` (alle zes tijdvakmaxima en
  jaarbedrag als parameter, niet zelf afleiden); SAL-021 tests met alle bovenstaande voorbeelden.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-2"></a>
### SF-2 — Afronding van premies werknemersverzekeringen en Zvw

- **Vraag:** hoe rondt de kern de premie en de bijdrage Zvw af?
- **Feit:** HB26 §6.1 stap 3.6 (r. 4746–4748): "u moet de berekende premie of bijdrage afronden op 2 decimalen. Dit mag u
  doen in het voordeel van de belasting-, premie- of bijdrageplichtige. Een uitzondering geldt voor de verdeling bij
  samenloop van de hoge en lage premie AWf". Samenloop: "moet u de gevonden premie rekenkundig afronden" (r. 5460) en
  "Bedragen F, G, H en I worden rekenkundig afgerond op centen" (r. 5473, 5536). Werknemersgegevens in de aangifte:
  "alle bedragen … met 2 cijfers achter de komma. U mag daarbij afronden in het voordeel van u of uw werknemer"
  (§13.2.6 r. 12006–12007). "Rekenkundig" = "de 4 of lager naar beneden en de 5 of hoger naar boven" (r. 24708–24709).
- **Besluit:** premie en bijdrage per fonds per IKV = `rekenkundig(aanwas × percentage, 2)` (HALF_UP), zonder
  tussenafronding van de aanwas zelf (die is al op centen). Afronden "in het voordeel" gebruikt het product niet: de
  bron staat het toe, niet verplicht, en rekenkundig is bij samenloop verplicht; één regel voor alle gevallen is
  controleerbaar. Negatieve premies (negatieve aanwas): symmetrisch (`MidpointAwayFromZero`).
- **Zekerheid:** HOOG voor "2 decimalen" en "rekenkundig bij samenloop"; MIDDEL dat rekenkundig ook buiten samenloop
  mag (de bron noemt alleen 2 decimalen plus een toegestane gunstige richting); LAAG voor negatieve bedragen (geen bron
  gevonden voor het middelpunt bij negatieve getallen).
- **Bronnen:** HB26 r. 4746–4748, 5460, 5473, 12006–12007, 24708–24709.
- **Instelling:** geen (vaste regel; past binnen I2).
- **Wijzigingen:** `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §7.5 laatste punt (verwijzing naar dit besluit; "VOORSTEL"
  vervalt); test met de samenloopvoorbeelden van SF-1; test negatieve aanwas.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-3"></a>
### SF-3 — Afronding van de inhouding op bijzondere beloningen

- **Vraag:** hoe wordt `bijzonder loon × percentage` afgerond?
- **Feit:** HB26 §9.3.6 (r. 9901–10067) en RV26 h3 (r. 758–794) noemen **geen** afrondingsregel voor de inhouding.
  HB26: het verrekeningspercentage "mag u … optellen bij het percentage uit de kolom 'standaardtarief'. U mag de 2
  percentages ook afzonderlijk toepassen" (r. 9939–9940); voorbeeld 37,48% + 12,85% = 50,33% (r. 10054–10056). Jaarloon
  tussen twee tabelbedragen: "neemt u het lagere bedrag" (r. 10044–10047). Percentages staan in de officiële tabel op 2
  decimalen (LHT27 `wit_bb_nl_std_20270101.csv`). Algemene regel werknemersgegevens: 2 decimalen, "U mag daarbij
  afronden in het voordeel van u of uw werknemer" (HB26 r. 12006–12007).
- **Besluit:** inhouding = `rekenkundig(bijzonder loon × (standaardtarief + verrekeningspercentage), 2)`: **één**
  vermenigvuldiging met het opgetelde percentage (toegestaan, r. 9939–9940), dan HALF_UP op centen. De percentages komen
  uit de officiële tabel (geen eigen berekening, §7.6 punt 6). Een machtiging lager percentage vervangt de som.
- **Zekerheid:** HOOG voor 2 decimalen (r. 12006) en voor de keuze "optellen"; MIDDEL voor de richting rekenkundig (de
  bron laat de richting vrij binnen "in het voordeel van u of uw werknemer").
- **Bronnen:** HB26 §9.3.6, §13.2.6; RV26 h3; LHT27.
- **Instelling:** geen.
- **Wijzigingen:** `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §7.6 punt 3 ("VOORSTEL … TE VALIDEREN" vervangen door dit
  besluit); SAL-022 test met HB26-voorbeeld (jaarloon € 70.000 → tabelregel € 58.876 → 50,33%).
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-4"></a>
### SF-4 — Gemiddeld aantal werknemers (jaarrekening en grootte-indeling)

- **Vraag:** hoe wordt het gemiddeld aantal werknemers berekend voor de toelichting (BW 2:382) en de grootte-indeling
  (BW 2:395a/396/397)? Fte of personen, welke meetmomenten?
- **Feit:**
  1. BW2 art. 382, letterlijk: *"Medegedeeld wordt het gemiddelde aantal gedurende het boekjaar bij de rechtspersoon werkzame
     werknemers, ingedeeld op een wijze die is afgestemd op de inrichting van het bedrijf. De vennootschap doet daarbij opgave
     van het aantal werknemers dat buiten Nederland werkzaam is."*
  2. BW2 art. 395a lid 1 c: *"het gemiddeld aantal werknemers over het boekjaar bedraagt minder dan 10"*; art. 396 lid 1 c:
     *"... minder dan 50"*; art. 397 lid 1 c: *"... minder dan 250"*. Telkens *"op twee opeenvolgende balansdata ... twee of
     drie van de volgende vereisten"*. Lid 2: werknemers van groepsmaatschappijen die in de consolidatie zouden moeten worden
     betrokken tellen mee (niet bij toepassing van art. 408). Art. 398 lid 1: eerste en tweede boekjaar op basis van de
     balansdatum van het eerste boekjaar.
  3. Art. 396 lid 5 (klein): *"De informatie die ingevolge artikel 382 wordt vermeld, wordt beperkt tot mededeling van het
     gemiddelde aantal gedurende het boekjaar bij de rechtspersoon werkzame werknemers."* (geen indeling, geen buitenland-opgave).
  4. De wet zegt **niet** of het om fte of personen gaat en niet op welke momenten wordt gemeten → letterlijk `ONBEKEND`.
  5. Secundair (RJ315-sec) citeert RJ 315.105: *"op basis van fte's voor werknemers waarmee in de zin van het Burgerlijk
     Wetboek een arbeidsovereenkomst is aangegaan."* De RJ-tekst zelf is niet gelezen.
  6. Het bestaande sjabloon `data/sjablonen/jaarrekening-bijschriften.md` r. 119 gebruikt al fte: *"Het gemiddeld aantal
     werknemers bedroeg {aantal} fte"*.
- **Besluit:**
  1. **Eenheid: fte** (standaard), alleen dienstverbanden met een arbeidsovereenkomst (geen inhuur, geen DGA zonder
     arbeidsovereenkomst — de DGA-vraag is voor de jaarrekening `ONBEKEND`; standaard meetellen als er een IKV met
     arbeidsovereenkomst is, met toelichting). Fte = contracturen / voltijdnorm van de werkgever (instelling, standaard 40
     uur/week; voltijdnorm uit cao indien ingevuld).
  2. **Middeling: tijdsgewogen per kalenderdag** over het boekjaar (som van fte × dagen in dienst / dagen in het boekjaar).
     Dat is de meest letterlijke uitwerking van "gemiddelde ... gedurende het boekjaar"; een gemiddelde van maandeindstanden
     (VOORSTEL in FD §10.6) wordt verworpen omdat het in- en uitdiensttreding binnen een maand negeert.
  3. Het product toont **altijd beide** getallen (fte en personen) en waarschuwt als de grootteklasse (art. 395a/396/397) bij
     telling in personen anders uitvalt dan in fte: "Telt u in personen, dan valt uw onderneming in een andere grootteklasse.
     De wet zegt niet welke telling geldt; leg uw keuze vast."
  4. Werknemers buiten Nederland (art. 382 tweede zin) en de indeling naar bedrijfsinrichting (bijv. afdeling/kostenplaats)
     worden uit het register afgeleid; voor kleine rechtspersonen alleen het totaal (art. 396 lid 5).
  5. Grootte-indeling: twee opeenvolgende balansdata en groepsmaatschappijen (lid 2) doet het product **niet** automatisch
     (groepsgegevens ontbreken); het levert het getal van de eigen administratie en meldt dat.
- **Zekerheid:** `HOOG` voor de wettekst (art. 382, 395a, 396, 397, 398); `MIDDEL` voor fte (RJ 315.105 via secundaire bron;
  sluit aan op het bestaande sjabloon); `LAAG` voor de dagweging en de voltijdnorm 40 uur; `ONBEKEND` voor DGA en voor de
  letterlijke RJ-tekst.
- **Bronnen:** BW2 art. 382, 395a lid 1–2, 396 lid 1, 2, 5, 397 lid 1–2, 398 lid 1; RJ315-sec; `jaarrekening-bijschriften.md`
  r. 117–120.
- **Instelling:** S-nieuw "Telling werknemers jaarrekening" ∈ {fte (standaard), personen}; S-nieuw "Voltijdnorm uren per
  week" (standaard 40). Beide per administratie, met historie.
- **Wijzigingen:** FD §10.6 (rekenwijze vervangen); `bedrijfsgegevens.medewerkers` afleiden (FD §10.6); controlepunt P13
  (`btw_aangifte.rs:1932–1938`) gebruikt een **ander** getal (aantal werknemers per jaar voor de € 227-grens) — niet
  automatisch hetzelfde getal gebruiken zonder eigen besluit (RA-16).
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-5"></a>
### SF-5 — Btw-correctie privégebruik auto van de zaak (personeel)

- **Vraag:** is er al een besluit? Zo niet: welke regel geldt (forfait 2,7%/1,5% of werkelijk; eigen bijdrage)?
- **Feit:**
  1. `docs/BESLUITEN-FISCAAL.md` heeft **geen** besluit over privégebruik auto. Wel relevant: RA-23 (r. 568–577: 1d heeft
     een omzet- en btw-kolom, "1d: privégebruik waarover btw wordt berekend") en C11 (r. 151: "Rubriek 1d is volgens
     BD-TOEL26 privégebruik"). `docs/BTW-AANGIFTE-BEREKENING.md` r. 32 en r. 145: 1d wordt nu **niet berekend**; P12
     waarschuwt.
  2. BD-PGA, letterlijk:
     - *"U betaalt btw over het werkelijke privégebruik van de auto. Dit werkelijke privégebruik kunt u aantonen met een
       sluitende kilometeradministratie."* ... *"Voor de btw geldt woon-werkverkeer namelijk als privégebruik."*
     - *"Hebt u geen administratie waaruit het privégebruik van de auto blijkt? Dan stelt u de btw die u moet betalen voor het
       privégebruik vast op 2,7% van de catalogusprijs van de auto, inclusief btw en bpm."* (ook bij operational/financial lease)
     - Naar tijdsgelang bij aanschaf in de loop van het jaar (*"4/12 x 2,7% x € 45.000"*); bij gedeeltelijk vrijgestelde omzet
       naar evenredigheid.
     - *"vindt het privégebruik plaats later dan 4 jaar na het jaar waarin u de auto in gebruik hebt genomen? Dan neemt u 1,5%
       in plaats van 2,7%"*; ook 1,5% bij aankoop zonder btw-aftrek (marge-auto, particulier).
     - Maximum: in de 4 jaren na het jaar van aankoop niet hoger dan *"het btw-bedrag voor onderhoud en gebruik dat u in dat
       jaar hebt afgetrokken"* + *"1/5 deel van de afgetrokken btw bij aankoop"*; na 4 jaar of zonder aftrek bij aankoop alleen
       het eerste bedrag.
     - Aangifte: *"via de laatste btw-aangifte van het boekjaar. In de rechterkolom 'Omzetbelasting' van de rubriek
       privégebruik ... Hebt u geen administratie waaruit het privégebruik blijkt? In de linkerkolom ... vult u dan '0' in."*
       Bij een boekjaar langer dan een kalenderjaar: laatste aangifte van het **kalenderjaar**.
     - **Eigen bijdrage werknemer:** kostendekkend → btw over de vergoeding. Niet kostendekkend: btw over de vergoeding hoger
       dan 2,7/1,5%-bedrag → btw over de vergoeding (forfait niet toepasbaar); lager → *"de vergoeding fictief verhoogd naar een
       wel kostendekkende vergoeding"* of u kiest *"2,7 of 1,5% van de cataloguswaarde"*; *"In beide gevallen betaalt u geen btw
       over de bedragen die uw werknemer betaalt."*
     - DGA bij een bv: *"beschouwt u zichzelf als werknemer"*.
  3. HR-2017: de forfaitaire regeling is een goedkeuring (Besluit 29 juni 2011, BLKB 2011/1233M); *"als het gebruik van de
     forfaitaire regeling ertoe heeft geleid dat de ondernemer meer btw heeft betaald dan over de ... (werkelijke) uitgaven,
     de ondernemer in zoverre recht heeft op een teruggave"*.
- **Besluit:**
  1. Salaris levert per auto per kalenderjaar: kenteken, DET/ingebruikname, catalogusprijs incl. btw en bpm, periode ter
     beschikking, medewerker, eigen bijdragen (som), en "geen privégebruik"-verklaring.
  2. De btw-module berekent in de **laatste aangifte van het kalenderjaar** in rubriek **1d** (C11/RA-23) het **forfait** als
     standaard: 2,7% (1,5% vanaf het 5e kalenderjaar na het jaar van ingebruikname, of bij aankoop zonder btw-aftrek) × catalogusprijs
     × maanden ter beschikking/12 × aandeel belaste omzet; omzetkolom 0. Begrenzing tot "afgetrokken btw onderhoud/gebruik van
     het jaar + 1/5 aftrek bij aankoop" alleen als die gegevens per auto in het grootboek herleidbaar zijn; anders melding
     "maximum niet gecontroleerd" (geen verzonnen begrenzing).
  3. **Eigen bijdrage:** de keuze kostendekkend/fictief verhogen vraagt kosten die de software niet kent (bpm, mrb,
     verzekering, afschrijving per auto) → het product kiest **niet**; de gebruiker kiest per auto "forfait" (standaard) of "btw over
     de (kostendekkende) vergoeding", met de uitleg van BD-PGA. Bij "forfait" geen btw over de eigen bijdragen.
  4. **Werkelijk privégebruik** (kilometeradministratie) is een keuze per auto: dan vult de gebruiker het privé-aandeel in; het
     product rekent btw = privé-aandeel × afgetrokken btw (P1/P2; rekenwijze per kostensoort is niet onderzocht → `ONBEKEND`,
     tot dan alleen handmatige invoer van het btw-bedrag met omzetkolom).
  5. Auto met "geen privégebruik"-verklaring (loonheffing) geeft **geen** automatische nul voor de btw: woon-werkverkeer is voor
     de btw privégebruik (BD-PGA). Melding: "Voor de btw telt woon-werkverkeer als privégebruik."
- **Zekerheid:** `HOOG` voor 2,7%/1,5%, tijdsevenredigheid, maximum, rubriek privégebruik in de laatste aangifte en de
  eigen-bijdrage-regels (BD-PGA letterlijk); `MIDDEL` voor rubriek 1d (C11, RA-23); `LAAG` voor "forfait als standaard" en
  het niet automatisch kiezen bij eigen bijdrage; `ONBEKEND` voor de rekenwijze werkelijk gebruik per kostensoort en voor de
  woon-werkregeling (eigen BD-pagina, niet gelezen).
- **Bronnen:** BD-PGA; HR-2017; `docs/BESLUITEN-FISCAAL.md` C11, RA-23; `docs/BTW-AANGIFTE-BEREKENING.md` r. 32, 145.
- **Instelling:** per auto "Btw-privégebruik" ∈ {forfait (standaard), vergoeding, werkelijk}; per auto "Btw bij aanschaf
  afgetrokken" (ja/nee).
- **Wijzigingen:** FD §10.5 (verwijzing "als het besluit ontbreekt: ONBEKEND" vervangen door SF-5); btw-module 1d (raakt
  `btw_aangifte.rs`; nu niet berekend) en controlepunt P12; RA-lijst aanvullen. Btw-wijziging → expert-review.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd. **Gebouwd (1d, btw-kant):** 22-10-2026 - kern (forfait/werkelijk), migratie 087, app-use-cases en UI; het salarisdeel (auto-register per werknemer, eigen bijdrage) en de begrenzing van het maximum zijn niet gebouwd.
<a id="sf-6"></a>
### SF-6 — WML bij een leeftijdswissel binnen de periode, en de wijziging per 1 juli

- **Vraag:** welk minimumuurloon geldt als de werknemer binnen de verloningsperiode jarig wordt, of als 1 juli binnen een
  (vier)weekperiode valt?
- **Feit:** W-WML art. 7 lid 1: recht op minimumloon voor "de werknemer die de leeftijd van 21 jaar heeft bereikt";
  jeugdpercentages bij AMvB (art. 8 lid 3). W-WML art. 11 lid 1: bij vaste weekduur en vast maandloon "het minimumuurloon
  dat geldt in het betreffende tijdvak". SZW-FAQ vraag 9 (r. 293–333): "Vanaf elke verjaardag moet er met een hoger
  minimumjeugduurloon gerekend worden. Binnen een periode van berekening kunnen daardoor twee minimumjeugduurloon bedragen
  van toepassing zijn." Voorbeeld 5: geboren 23-10-2004, oktober 2024: 28 uur × € 7,674 = € 214,872 (t/m 22 oktober) +
  12 uur × € 10,232 = € 122,784 (vanaf 23 oktober) = € 337,66 (bedragen fictief). Vraag 13 (r. 462–471): bij een vast
  maandbedrag "in de maand waarin de verjaardag valt – naar rato – met twee uurlonen gerekend moet worden. Ter
  vereenvoudiging van de uitvoering is het ook mogelijk om per de 1ste van de maand waarin de verjaardag valt met het
  hogere minimumjeugduurloon te rekenen." Vraag 7 (r. 243–277): "Vanaf 1 januari en 1 juli moet het loon berekend worden
  met het dan geldende minimumuurloon … Dan zijn er twee minimumuurloon bedragen van toepassing"; voorbeeld 4: week 27
  2025, 9 uur × € 12,79 = € 115,11 + 27 uur × € 13,43 = € 362,61 = € 477,72. Bedragen 2026: 21+ € 14,71 (1-1) en € 14,99
  (1-7) (RO-WML26).
- **Besluit:**
  - **Verjaardag:** uren gewerkt vóór de verjaardag tegen het oude uurloon, vanaf de verjaardag tegen het nieuwe
    (exacte methode). Bij een vast maandloon (art. 11) mag de vereenvoudiging: het hogere uurloon voor de **hele maand**
    van de verjaardag. Het product gebruikt de vereenvoudiging als standaard (altijd ≥ de exacte methode, dus nooit
    onderbetaling) en de exacte methode als de uren per dag zijn ingevoerd en de gebruiker die kiest.
  - **4-weken- of weekperiode met 1 juli of een verjaardag erin:** met uren per dag → splitsen op datum (FAQ vraag 7/9).
    Zonder uren per dag → het **hoogste** uurloon voor de hele periode (behoudend; de FAQ-vereenvoudiging is alleen voor
    het vaste maandbedrag beschreven).
  - Bij een maandperiode valt 1 juli altijd op de eerste dag; dan geldt het nieuwe uurloon voor de hele maand.
- **Zekerheid:** HOOG voor de regel en de vereenvoudiging bij een vast maandbedrag (SZW-FAQ letterlijk, met W-WML art. 7
  en 11 als grondslag); LAAG voor "hoogste uurloon" bij een (vier)weekperiode zonder uren per dag (behoudende variant).
  Kanttekening: de SZW-FAQ is van juli 2023 en is uitleg, geen wet; geen nieuwere officiële uitleg gevonden.
- **Bronnen:** W-WML art. 7, 8, 11; SZW-FAQ vraag 7, 9, 13; RO-WML26.
- **Instelling:** per loonregeling "Minimumloon bij verjaardag in de maand": *hele maand hoger uurloon* (standaard) of
  *naar rato van de uren* (alleen kiesbaar met uren per dag).
- **Wijzigingen:** `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §7.8 (twee punten "ONBEKEND/behoudend" vervangen door dit
  besluit), §6.6a rij WML, §20.3 (punt "leeftijdswissel" vervalt); `data/loon/minimumloon.csv` met `geldig_van`;
  SAL-024 tests met FAQ-voorbeeld 4 en 5.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-7"></a>
### SF-7 — Reiskosten en thuiswerken op dezelfde dag; vaste vergoeding

- **Vraag:** samenloop reiskosten/thuiswerken; vaste plaats; vaste vergoeding (128/214-dagenregel).
- **Feit (HB26, letterlijk):**
  1. r. 19004–19010 (§22.1.12) en r. 19787–19794 (§23.1.2): *"U mag voor eenzelfde werkdag niet tegelijkertijd de vrijstelling
     voor thuiswerken en de vrijstelling voor reizen naar een vaste plaats van werkzaamheden toepassen"*; *"Als de werknemer op
     een dag deels thuiswerkt en een zakelijke reis niet zijnde woon-werkverkeer (dienstreis) maakt, mag u wel de gerichte
     vrijstelling van € 0,23 per kilometer én de gerichte vrijstelling voor thuiswerken toepassen. Er is in ieder geval sprake
     van een vaste plaats van werkzaamheden als de werknemer meer dan 40 dagen per kalenderjaar op dezelfde plek werkt."*
  2. r. 19012–19015: geen samenloop op dagen dat de werknemer een *"mobiliteitskaart, mobiliteitsapp, OV-abonnement, auto of
     fiets van de zaak of ander vervoer vanwege de werkgever"* daadwerkelijk gebruikt voor een reis naar een vaste plaats.
  3. r. 19000: thuiswerkvrijstelling 2026 *"maximaal € 2,45 per thuisgewerkte dag"*, ook bij een deel van de dag thuis.
  4. r. 19016–19025 / 19795–19804 (128-dagenregeling): bij **ten minste 128** thuiswerk- c.q. reisdagen mag een vaste vergoeding
     *"alsof de werknemer 214 dagen"* thuiswerkt c.q. die reis maakt; *"Een incidentele afwijking hiervan hoeft niet te leiden
     tot een aanpassing van de vergoeding."*
  5. r. 19027–19029: *"U moet het aantal werkdagen (214) en thuiswerk- en reisdagen (128) naar evenredigheid toepassen als uw
     werknemer 'in de regel' op minder dan 5 dagen per week thuiswerkt of reist."* Voorbeeld r. 19031–19035: 3/5 × 214 =
     129 dagen; 2/5 × 214 = 86 dagen; per maand /12.
  6. r. 19049–19056 ("in de regel"): niet meer "in de regel" bij *"meer dan 2 (aaneengesloten) maanden"* niet thuiswerken/reizen,
     per aanleiding en per kalenderjaar (aanleiding over de jaargrens = nieuwe aanleiding op 1 januari).
  7. r. 19873–19880 (herrekenen naar tijdsgelang): bij start/stop in het jaar, wijziging grondslag (bijv. afstand) of wijziging
     hoogte vergoeding.
  8. Methode 1 (r. 19714–19745): 214 werkdagen bij ≥ 36 weken (70%) op 5 dagen; ≥ 268 dagen aannemelijk → hoger aantal;
     doorbetalen max. 6 aaneengesloten weken afwezigheid, bij voorzien langdurig afwezig lopende + volgende kalendermaand.
     Nacalculatie verplicht bij enkele reisafstand > 75 km (r. 19756–19765).
  9. Methode 2 (r. 19773–19781): ≥ 128 reisdagen; bij 2/5: minstens 51 dagen (2/5 × 128) (r. 19818–19823).
  10. **Bedrag per km:** HB26 noemt € 0,23; CB26 uitgave 4 r. 63–65: *"Het bedrag van de gericht vrijgestelde vergoeding per
      kilometer hebben we gewijzigd naar € 0,25. Dit bedrag geldt met terugwerkende kracht vanaf 1 januari 2026. Dit op grond
      van het besluit van de staatssecretaris van Financiën van 17 mei 2026."* (FD r. 278 en r. 2814 hebben dit al.)
  11. HB26 §23.1.2 voorbeeld 3 en 4 (r. 19857–19872) rekenen met *"€ 2,40"* thuiswerken; §22.1.12 en CB26 tabel 13 (r. 633)
      noemen € 2,45. Interne tegenstrijdigheid in HB26 (voorbeelden met het bedrag van 2025).
- **Besluit:**
  1. **Per dag (mutatie):** een dag is óf "thuiswerkdag" óf "reisdag vaste plaats"; beide op één dag → blokkerende controle bij
     invoer. Thuiswerkdag + dienstreis-km op dezelfde dag → toegestaan. Thuiswerkvrijstelling niet op een dag met
     daadwerkelijk gebruik van OV-abonnement/mobiliteitskaart/auto of fiets van de zaak voor een reis naar een vaste plaats.
  2. **Vaste plaats:** per werknemer per kalenderjaar een lijst werkplekken; een plek wordt "vaste plaats" zodra het aantal
     werkdagen daar > 40 in het kalenderjaar (HB26 "in ieder geval"); de gebruiker kan een plek ook vooraf als vast markeren
     (want > 40 is een ondergrens van zekerheid, geen definitie).
  3. **Vaste vergoeding:** dagen = 214 × (afgesproken reis- of thuiswerkdagen per week / 5); bedrag per maand =
     dagen × (km retour × km-bedrag van het jaar) / 12 resp. dagen × thuiswerkbedrag / 12; voorwaarde ≥ 128 × (dagen/5) dagen in
     het kalenderjaar (pro rata naar tijdsgelang). Rekenen: per regel afronden zoals HB26-voorbeelden (2 decimalen); de
     dagen afronden op **hele dagen naar boven**: de voorbeelden geven 3/5 × 214 = 128,4 → 129 (r. 19033), 2/5 × 214 = 85,6 → 86
     en 1/5 × 214 = 42,8 → 43 (r. 19870); het **minimum** (128-regel) wordt in de voorbeelden juist naar beneden afgerond: 2/5 × 128 = 51,2 → 51, 3/5 × 128 = 76,8 → 76, 8/12 × 128 = 85,3 → 85 (r. 19823, 19866, 19839). Beide afrondingen zijn in het voordeel van de werknemer; de regel zelf staat er niet (afgeleid, `MIDDEL`).
  4. **Herrekenen** naar tijdsgelang bij start/stop, gewijzigde afstand, gewijzigde vergoeding; signaal "niet meer in de regel"
     na > 2 aaneengesloten maanden zonder reis/thuiswerk (per aanleiding, per kalenderjaar). Eindejaarscontrole: haalt de werknemer
     het pro-rata minimum (128-regel) niet → melding met verwijzing naar correctie of eindheffingsloon (HB26 r. 19843–19847);
     het product kiest niet.
  5. **Parameters per jaar:** km-bedrag 2026 = **€ 0,25** (CB26 uitg. 4; HB26 € 0,23 is achterhaald), thuiswerk 2026 = € 2,45;
     214, 128, 40, 268, 75 km, 2 maanden als parameters met bron.
- **Zekerheid:** `HOOG` (alle regels letterlijk HB26; km-bedrag letterlijk CB26 uitg. 4); `MIDDEL` voor de dagafronding naar
  boven (afgeleid uit voorbeelden); `LAAG` voor de handmatige markering "vaste plaats".
- **Bronnen:** HB26 r. 18997–19080, 19702–19880; CB26 r. 60–65, 630–633.
- **Instelling:** per medewerker: methode vaste vergoeding {geen, methode 1, methode 2, thuiswerk vast}; afgesproken
  reis-/thuiswerkdagen per week.
- **Wijzigingen:** FD §12.1 (regels 1–4 overnemen; "HB26 r. 19004–19015" aanvullen met r. 19016–19056 en §23.1.2); controle
  SAL-071; parameters in de jaartabel. Bevinding (LOW, REPORTED): HB26 §23.1.2 voorbeelden 3–4 gebruiken € 2,40 i.p.v. € 2,45.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-8"></a>
### SF-8 — Werknemersbijdrage pensioen als aftrekpost

- **Vraag:** voor welke heffingen is de werknemersbijdrage pensioen een aftrekpost, voor welke regelingen; mag inhouding onder
  het minimumloon?
- **Feit:**
  1. HB26 r. 8790–8791 (§9.1): grondslag LB/PH = loon − *"aftrekposten voor alle loonheffingen, zoals het werknemersdeel van een
     pensioenpremie, of de premie Private Aanvulling WW en WGA (PAWW)."*
  2. HB26 r. 11443–11452 (§11.2.6, kolom 7 "aftrekposten voor alle heffingen"): *"de pensioenpremie die u op het loon van de
     werknemer inhoudt"*, de werknemersbijdrage voor uitkeringen bij overlijden/invaliditeit door ongeval, kvr/kvb artiesten, PAWW;
     ook premie voor *"individuele vrijwillige modules"* (r. 11454–11457).
  3. Kolom 8 (SV-loon, r. 11473), kolom 12 (Zvw, r. 11490–11491) en kolom 14 (LB/PH, r. 11505–11507) zijn alle drie
     *"het totaal van kolom 3 + 4 + 5 – 7"* → aftrek voor **LB/PH, werknemersverzekeringen én Zvw**.
  4. Geen loon in de periode maar wel bijdrage: in kolom 7 boeken; *"In kolom 8, 12 en 14 komt u dan tot een negatief bedrag."*
     (r. 11460–11464).
  5. Cafetariaregeling (afzien van loon) is **geen** aftrekpost: lager loon in kolom 3 (r. 11465–11467).
  6. Vrijgestelde aanspraken (omkeerregel) omvatten *"pensioen, prepensioen en vroegpensioen (zie paragraaf 21.4)"*
     (r. 17314–17324); pensioenregeling moet voldoen aan de Wtp-voorwaarden uiterlijk 1-1-2028 (r. 17960–17966).
  7. **Nettopensioen** (boven € 137.800): *"Dit nettopensioen moet hij uit het nettoloon sparen"* (r. 18275–18279) → **geen**
     aftrekpost; werkgeversbijdragen daarin *"moet u bruteren"* (r. 18284–18286).
  8. Werknemersdeel ZW/WAZO/WW/WAO-WIA-overeenkomstige regelingen: *"komt in mindering op het loon voor alle loonheffingen
     (kolom 7 van de loonstaat)"* (r. 17532–17533; WIA-aanvulling r. 17544–17548). Bijdragen aan fondsen (§21.2.2):
     *"houdt u in op het nettoloon. Deze bijdragen zijn dus niet aftrekbaar."* (r. 17798–17799).
  9. WML art. 13 lid 1: minimumloon niet vatbaar voor inhouding (met overeenkomstige toepassing van BW 7:631/632); lid 2: *"In
     afwijking van het eerste lid is inhouding toegestaan, met overeenkomstige toepassing van artikel 631, derde lid, van Boek 7"*.
     BW7 art. 631 lid 3: leden 1 en 2 niet van toepassing op het beding om *"a. deel te nemen in een pensioenfonds als bedoeld
     in artikel 1 van de Pensioenwet"* en *"b. bij te dragen tot de premiebetaling aan een verzekeraar, een premiepensioeninstelling
     of een pensioeninstelling uit een andere lidstaat ..."*. BW7 art. 631 lid 1: volmacht geldt niet tot het WML-bedrag,
     *"met uitzondering van betalingsverplichtingen als bedoeld in artikel 13, tweede lid"* WML.
- **Besluit:**
  1. Looncomponent-vlag `aftrekpost_alle_heffingen` (kolom 7): werknemersbijdrage **pensioen** (regeling die als
     pensioenregeling kwalificeert, incl. vrijwillige modules), **PAWW**, werknemersdeel ZW/WAZO/WW/WIA-overeenkomstige
     regelingen, ongevallen overlijden/invaliditeit. Werkt door in SV-loon, Zvw-loon en LB/PH-loon.
  2. **Geen** aftrekpost: nettopensioen, bijdragen aan fondsen (§21.2.2), eigen bijdrage auto (die gaat via de bijtelling),
     cafetaria-afzien (verlaagt kolom 3).
  3. Of een regeling fiscaal als pensioenregeling kwalificeert, beslist het product niet: de gebruiker bevestigt bij inrichting
     "Deze regeling voldoet aan de fiscale regels voor pensioen (Wet LB hoofdstuk IV)" — anders geen kolom 7.
  4. Negatieve kolom 7-saldi zijn toegestaan (geen loon, wel bijdrage), met de VCR-regels van SF-15.
  5. **WML-toets:** inhouding pensioenpremie (fonds of verzekeraar/PPI) is toegestaan ook als het netto-uit te betalen bedrag onder
     het WML zakt; andere netto-inhoudingen (beslag uitgezonderd, eigen regels) wel tegen het WML toetsen.
- **Zekerheid:** `HOOG` (HB26 en WML/BW7 letterlijk); `LAAG` voor de bevestigingsvraag "kwalificeert".
- **Bronnen:** HB26 r. 8780–8850, 11443–11507, 17271–17324, 17528–17548, 17798, 18275–18286; WML art. 13; BW7 art. 631 lid 1, 3.
- **Instelling:** per pensioenregeling "fiscaal zuivere pensioenregeling" (ja/nee, verplicht in te vullen).
- **Wijzigingen:** FD §12.7 ("`TE VALIDEREN` per regeling-soort" → besluit SF-8); componentcatalogus kolom 7.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-9"></a>
### SF-9 — Maximum (premie)dagloon 2026 en 2027

- **Vraag:** maximumdagloon (Wfsv art. 17) 2026/2027 uit een officiële bron.
- **Feit:**
  1. WFSV art. 17 lid 1, letterlijk: het premieloon wordt *"tot geen hoger bedrag in aanmerking genomen dan het door Onze Minister
     ... met betrekking tot het kalenderjaar vastgestelde bedrag. Voorts bedraagt het dagloon dat aan de uitkeringen op grond van de
     werknemersverzekeringen ... ten grondslag ligt ... ten hoogste het bedrag, bedoeld in de eerste volzin, met betrekking tot een
     loontijdvak van een dag, waarbij het kalenderjaar wordt gesteld op 261 dagen."* Lid 2: herleiding naar andere loontijdvakken
     via Wet LB art. 25 lid 1 en 4, *"met uitzondering van de toepassing voor het dagloon"*.
  2. REG26 artikel III: *"Het bedrag, bedoeld in artikel 17, eerste lid, eerste zin, van de Wet financiering sociale verzekeringen,
     bedraagt voor het jaar 2026 voor een loontijdvak van een jaar € 79.409."* Toelichting: *"Voor de berekening van het
     maximumdagloon per januari wordt uitgegaan van het onafgeronde maximumpremieloon. Het maximumdagloon is dan gelijk aan
     1/261 e van 79.409,25 euro, oftewel 304,25 euro."* Ook: het maximumpremieloon wordt halfjaarlijks herzien (art. 18) maar
     *"Voor de premieheffing geldt echter het hele jaar"* het januaribedrag.
  3. MED-JUL26: *"Het maximumdagloon is het onafgeronde maximumpremieloon (jaarbedrag) per 1 januari, gedeeld door 261"*; herziening
     daglonen WW/WAO/WIA/ZW per 1 juli 2026: *"bedraagt: 1,86%"*. Het bedrag per 1 juli staat er **niet** letterlijk in.
  4. Secundair (AWVN-kopie "Rekenregels juli 2026" van SZW; Rendement): € 309,91 per 1 juli 2026. 304,25 × 1,0186 = 309,909 → € 309,91
     (afgeleid).
  5. CB26 tabel 11 (r. 542–546): maximumpremieloon per **dag € 305,41** (loontijdvak dag voor de **premie**, herleid via Wet LB art. 25,
     = 79.409 / 260), naast week € 1.527,09, 4 weken € 6.108,38, maand € 6.617,41, kwartaal € 19.852,25, jaar € 79.409. Het
     **premie-dagloon (€ 305,41)** en het **maximumdagloon voor uitkeringen (€ 304,25)** zijn verschillende grootheden.
  6. 2027: geen regeling gevonden (NB27 noemt geen maximumpremieloon). Er is een kabinetsvoornemen om het maximumdagloon te
     **verlagen** (o.a. Kamerstukken 36800-XV nr. 43–47, 56, 75, 78 (moties, 19-03-2026); kv-tk-2026Z04872) → 2027 `ONBEKEND`.
- **Besluit:**
  1. Parameter `max_premieloon_jaar` 2026 = € 79.409 (HOOG); loontijdvakbedragen uit CB26 tabel 11 (HOOG), niet zelf herleiden.
  2. Parameter `max_dagloon_uitkering` met `geldig_van`: 01-01-2026 € 304,25 (HOOG); 01-07-2026 € 309,91 (MIDDEL, afgeleid uit 1,86%
     + secundaire bron) — status `te-valideren` tot de officiële SZW-rekenregels zijn gelezen.
  3. Gebruik in het product: alleen voor de ziekte-/aanvullingsberekening en de waarschuwing "loon boven maximumdagloon" (FD §12.6);
     **niet** voor de premieberekening (daarvoor tabel 11).
  4. 2027: `ONBEKEND`; niet invullen; melding vanaf 1 november (SC-01/SC-02).
- **Zekerheid:** `HOOG` (2026 januari, jaarbedrag, tabel 11, 1/261-regel); `MIDDEL` (1 juli 2026); `ONBEKEND` (2027).
- **Bronnen:** WFSV art. 17; REG26 art. III en toelichting; MED-JUL26 onderdeel L; CB26 tabel 11; secundair AWVN
  https://www.awvn.nl/app/uploads/2026/06/Rekenregels-juli-2026.pdf.
- **Instelling:** geen (parameter).
- **Wijzigingen:** FD §20.2 SF-9 ("Secundair € 304,25" → officieel); parametertabel met twee rijen 2026; §20.3 aanvullen met
  "maximumdagloon 2027 (verlaging voorgenomen)".
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-10"></a>
### SF-10 — Welke datum geldt voor welke regel (peildata, loon-in, aangiftetijdvak)

- **Vraag:** klopt de tabel in het ontwerp §6.6a (peildatum per regel), en hoe volgt het aangiftetijdvak uit de
  betaaldatum?
- **Feit (letterlijk):**
  1. **Genietingsmoment en tabeljaar.** HB26 §9.2 (r. 8896–8911): "U houdt de loonbelasting/premie
     volksverzekeringen in op het zogenoemde genietingsmoment van het loon. … het moment waarop: • u het loon
     betaalt, verrekent of ter beschikking stelt • het loon rentedragend wordt • het loon vorderbaar en inbaar wordt
     … Voor het berekenen van de loonbelasting/premie volksverzekeringen gebruikt u de loonbelastingtabellen … die
     gelden op het moment waarop u de loonbelasting/premie volksverzekeringen inhoudt. U verwerkt het loon en de
     loonheffingen in de aangifte over het tijdvak waarin het genietingsmoment valt."
  2. **Uitzonderingen op loon-in** (HB26 §9.2.1, r. 8940–9047): fictief loon (genietingsmoment "eind van het
     kalenderjaar of het moment waarop de dienstbetrekking eindigt", r. 8948–8951); **loon dat in januari wordt
     betaald voor tijdvakken van het vorige jaar** — "dan mag u afwijken van de hoofdregel en dat loon nog in de
     laatste aangifte van het vorige jaar aangeven" als dat "in uw bedrijf gebruikelijk is" (r. 8956–8960); variabele
     kilometervergoedingen; **loon op een ongebruikelijk tijdstip** ("Dan is het genietingsmoment toch het tijdstip
     waarop hij het loon normaal gesproken zou hebben genoten", r. 8972–8974); en de **loon-oversystematiek**
     (r. 8985–9017): alleen binnen hetzelfde kalenderjaar ("‘Loon-over’ geldt dus niet over de jaargrens heen"),
     met een "bestendige gedragslijn", voor alle werknemers op dezelfde manier, en via een correctiebericht.
  3. **Aangiftetijdvak.** HB26 §13.1 (r. 11695–11699, 11724–11727): het aangiftetijdvak is "meestal een periode van
     een kalendermaand of van 4 weken"; bij 4 weken "begint het 1e aangiftetijdvak altijd op 1 januari en eindigt
     het laatste aangiftetijdvak altijd op 31 december"; "U moet per aangiftetijdvak aangifte doen voor het bedrag
     dat u in het aangiftetijdvak hebt uitbetaald als loon." En r. 11729–11731: "datum aanvang inkomstenperiode"
     mag niet buiten het aangiftetijdvak liggen; "dan moet u de 1e datum van het aangiftetijdvak invullen".
  4. **VCR-jaar.** HB26 §6.2 (r. 4751–4789): "u bouwt per kalenderjaar een VCR-reeks op"; "e loon is pas loon op
     het zogenoemde genietingsmoment"; "f als een loontijdvak een jaar overstijgt, telt dat loontijdvak ter bepaling
     van het cumulatieve maximum mee in het jaar waarin het genietingsmoment van het loon ligt"; "i u beschouwt VCR
     niet per dienstbetrekking of per inkomstenverhouding, maar over alle dienstbetrekkingen / inkomstenverhoudingen
     heen". HB26 §6.7.6 (r. 5832–5835): "U hanteert het tijdvakmaximum van het jaar waarin het genietingsmoment
     ligt." HB26 §7.7.2 (r. 8040–8046): of er een loontijdvak voor de werknemersverzekeringen is, hangt af van
     verzekerd zijn "op het genietingsmoment".
  5. **AOW-leeftijd.** HB26 §9.3.1 (r. 9125–9131) en §18.21 (r. 14903–14918): de kolom ‘AOW-leeftijd’ "geldt al
     vanaf de 1e dag van de kalendermaand waarin uw werknemer die leeftijd bereikt"; bij week- of vierwekenloon
     "als de werknemer dat loon geniet op of na de 1e dag van de maand waarin hij de AOW‑leeftijd bereikt";
     premies werknemersverzekeringen: "voor loon dat genoten wordt vanaf de 1e dag van de kalendermaand waarin hij
     de AOW‑leeftijd bereikt geen premies werknemers­verzekeringen meer". **Maar** de verzekeringsindicaties WW en
     WAO/IVA/WGA wisselen op de **dag** van het bereiken: GS27 terugkoppelcontrole 1314/1315 (r. 4851–4853 en
     4924–4926): "tot de datum waarop hij de AOW-leeftijd heeft bereikt ‘J’ … Met ingang van de datum waarop hij de
     AOW-leeftijd heeft bereikt moet de indicatie ‘N’ zijn"; HB26 §18.21 voorbeeld 1 (r. 14924–14933). ZW blijft ‘J’
     (GS27 r. 4984–4987). GS27 r. 304: "De AOW-leeftijd in 2027 is 67 jaar." GS27 r. 306–308: eenmaal bereikt blijft
     bereikt. Bijdrage Zvw bij loon uit vroegere dienstbetrekking: "vanaf de eerstvolgende kalendermaand nadat de
     werknemer … de AOW‑leeftijd heeft bereikt" (HB26 §8.2.2, r. 8525–8527); werkgeversheffing over loon uit vroegere
     dienstbetrekking "tot en met het einde van de maand waarin de werknemer de AOW‑leeftijd bereikt" (r. 8507–8508).
  6. **Jonger dan 21 (AWf laag).** HB26 §7.2 (r. 6339–6347): "werknemers die bij aanvang van het aangiftetijdvak
     jonger zijn dan 21 jaar en in dat aangiftetijdvak maximaal 48 verloonde uren (vierwekenaangifte) of 52 verloonde
     uren (maandaangifte) hebben" en Let op 3: "U toetst de urennorm per werknemer per aangiftetijdvak. … Tel dan de
     verloonde uren van de verschillende inkomstenverhoudingen in dat aangiftetijdvak bij elkaar op". GS27
     terugkoppelcontrole 2201 en toelichting (r. 5720–5728, 5779–5794): leeftijd en contractindicaties "op ‘Datum
     aanvang tijdvak’, behalve als de 1e aanlevering van de ‘Datum aanvang inkomstenperiode’ in de loop van het
     tijdvak ligt. Dan wordt gekeken naar de ‘Datum aanvang inkomstenperiode’."
  7. **Contractindicaties en AWf-premie.** HB26 §29.5 (r. 24224–24229): "Een contractindicatie kan op elke dag
     wijzigen. … Let op 5 De premiewijziging gaat pas in vanaf het eerste genietingsmoment in het eerstvolgende
     aangiftetijdvak."
  8. **WML.** WML art. 7 lid 1 (samenvatting ophaaltool): de werknemer van 21+ heeft recht op minimumloon "voor de
     arbeid door hem in dienstbetrekking verricht"; art. 14: herziening per 1 januari en per 1 juli. Een peildatum
     voor de leeftijd (minimumjeugdloon) is in de WML-tekst niet gevonden.
- **Besluit:** de tabel in §6.6a blijft in grote lijnen staan, met **vier correcties** en **twee aanvullingen**:

  | Regel | Peildatum (gecorrigeerd) | Bron | Zekerheid |
  |---|---|---|---|
  | Loonbelastingtabel en heffingskortingen | Moment van inhouden = **genietingsmoment** (betaaldatum, verrekenen, ter beschikking stellen, rentedragend, vorderbaar en inbaar) | HB26 §9.2 r. 8896–8911 | HOOG |
  | Premiepercentages en maximum premieloon (werknemersverzekeringen, Zvw) | Jaar van het genietingsmoment | HB26 §6.2 f, §6.7.6 | HOOG voor het maximum; MIDDEL voor de percentages (afgeleid van "loon is pas loon op het genietingsmoment") |
  | VCR-jaar en cumulatieven | Kalenderjaar van het genietingsmoment, **over alle IKV's van dezelfde werknemer heen** (ook subnummers) | HB26 §6.2 b, e, f, i | HOOG |
  | Aangiftetijdvak | Het tijdvak (maand of 4 weken uit `tijdvakken-<jaar>.csv`) waarin het genietingsmoment valt | HB26 §9.2, §13.1 | HOOG |
  | **Correctie 1 — jaargrens.** Loon over december dat in januari wordt betaald | Standaard: januari van het nieuwe jaar (hoofdregel). **Instelling** "Loon van december betaald in januari aangeven in de laatste aangifte van het vorige jaar" (standaard **uit**; alleen als dat in het bedrijf gebruikelijk is). Het ontwerp zegt nu zonder keuze "januari van het nieuwe jaar" | HB26 §9.2.1 r. 8956–8960 | HOOG |
  | **Aanvulling 1 — loon-oversystematiek** | Niet ondersteund in v1 (alleen loon-in). Reden: loon-over vraagt correctieberichten en een bestendige gedragslijn; HB26 staat loon-in altijd toe ("Dat mag altijd", r. 9044–9046). Product meldt het in "Hoe wij rekenen" | HB26 §9.2.1 r. 8985–9047 | HOOG (dat loon-in volstaat); LAAG (productkeuze) |
  | **Correctie 2 — AOW, tabelkolom en premies** | Tabelkolom en premievrijstelling: vanaf de **1e dag van de kalendermaand** waarin de AOW-leeftijd wordt bereikt, getoetst op het **genietingsmoment** | HB26 §9.3.1, §18.21 | HOOG |
  | **Correctie 2 — AOW, verzekeringsindicaties** | Indicatie WW en WAO/IVA/WGA = ‘N’ vanaf de **exacte datum** van het bereiken van de AOW-leeftijd (nieuwe IKV of tweede inkomstenperiode); ZW blijft ‘J’. Ontwerp §6.6a noemt alleen de maand | GS27 1314/1315, r. 4851–4915; HB26 §18.21 vb. 1 | HOOG |
  | AOW, Zvw bij loon uit **vroegere** dienstbetrekking | Werkgeversheffing t/m de maand van het bereiken; bijdrage Zvw (inhouding) vanaf de maand erna | HB26 §8.2.1 r. 8507, §8.2.2 r. 8525 | HOOG |
  | Jonger dan 21 voor AWf laag | Leeftijd **bij aanvang van het aangiftetijdvak** (of de eerste datum aanvang inkomstenperiode als de IKV in het tijdvak begint); uren over **alle IKV's** in dat aangiftetijdvak; ≤ 52 uur (maand) of ≤ 48 uur (4 weken) | HB26 §7.2 r. 6339–6347; GS27 2201 en toelichting | HOOG |
  | **Correctie 3 — contractindicaties (AWf laag/hoog)** | Niet "laatste dag van de verloningsperiode": de indicaties gelden per inkomstenperiode (dagprecies); voor de AWf-premie telt de stand **op de datum aanvang van het aangiftetijdvak**, en een wijziging werkt pas "vanaf het eerste genietingsmoment in het eerstvolgende aangiftetijdvak" | HB26 §29.5 Let op 5; GS27 2201 | HOOG |
  | Stamgegevens IKV overig (korting, codes) | P0: versie op de laatste dag van de verloningsperiode, met de bestaande waarschuwing; **behalve** contractindicaties (correctie 3) en AOW-indicaties (correctie 2) | Productkeuze §6.4 | LAAG |
  | WML (uurloon) | De gewerkte periode (arbeidsrecht: loon "voor de arbeid … verricht"); bedrag wisselt per 1 januari en 1 juli | WML art. 7 lid 1, art. 14 | MIDDEL |
  | **Correctie 4 — WML, leeftijd** | Peildatum leeftijd voor het minimumjeugdloon: `ONBEKEND` (niet in de WML-tekst gevonden). Volg SF-6 (behoudende variant) | — | ONBEKEND |
  | Boekingsdatum journaalpost | Niet in deze batch (SF-21) | — | — |

  **Aangiftetijdvak afleiden (regel voor de kern):** `aangiftetijdvak = tijdvak uit tijdvakken-<jaar(genietingsmoment)>.csv
  dat genietingsmoment bevat`, met drie uitzonderingen: (a) soort `correctie` → aangiftetijdvak van de vervangen
  verloning (loon-over binnen het jaar, HB26 §9.2.1), (b) fictief loon DGA → 31 december of de einddatum
  dienstbetrekking (SF-19), (c) instelling "december in januari" aan → laatste aangiftetijdvak van het vorige jaar.
  Bij 4-wekenverloning en maandaangifte (of omgekeerd) volgt het aangiftetijdvak uit de betaaldatum, niet uit de
  loonperiode (HB26 §13.1 voorbeeld, r. 11741–11748).
- **Zekerheid:** HOOG voor genietingsmoment, tabeljaar, aangiftetijdvak, VCR-jaar, AOW en <21; MIDDEL voor
  premiepercentages en WML-periode; LAAG voor de P0-keuze bij overige stamgegevens; ONBEKEND voor de WML-leeftijdspeildatum.
- **Bronnen:** HB26 §6.2, §6.7.6, §7.2, §7.7.2, §8.2.1–8.2.2, §9.2, §9.2.1, §9.3.1, §13.1, §18.21, §29.5; GS27 r. 300–308,
  1314/1315, 2201, 2322; WML art. 7, 14.
- **Instelling:** nieuwe instelling "Loon over december betaald in januari aangeven in december" (per administratie,
  standaard uit, wijziging alleen per 1 januari, in het auditlog). Geen instelling voor loon-over (v1).
- **Wijzigingen:** ontwerp §6.6a: rijen AOW (dag vs. maand), contractindicaties en WML-leeftijd aanpassen; rij
  "Aangiftetijdvak" uitbreiden met de uitzonderingen; §6.6 "Aangiftetijdvak": de vaste zin "bij betaling in januari
  over december is het januari van het nieuwe jaar" vervangen door "standaard; instelling volgens HB26 §9.2.1";
  §6.4 "Regel": uitzondering voor contractindicaties en AOW-indicaties; rekenkern: AOW-splitsing van de IKV of
  inkomstenperiode op de AOW-datum (GS27 r. 4868–4870). Tests: (1) betaaldatum 2 januari voor december → januari
  nieuw jaar, tabellen nieuw jaar; (2) instelling aan → december oud jaar, tabellen oud jaar; (3) AOW op 18 januari →
  tabelkolom AOW en premievrij voor al het loon genoten vanaf 1 januari, indicaties WW/WAO ‘J’ t/m 17 januari;
  (4) 20-jarige met 52 uur in maand → AWf laag, 53 uur → hoog, uren van twee IKV's opgeteld.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-11"></a>
### SF-11 — Contracturen per week omrekenen naar uren per maand voor de WML-toets

- **Vraag:** welke uren per maand gebruikt de WML-toets bij een vast maandloon zonder uureninvoer?
- **Feit:** W-WML art. 11 lid 1 (geldend sinds 1-1-2024): "Indien … sprake is van een vaste overeengekomen arbeidsduur per
  week en een vaste beloning per maand, wordt aan de werknemer ten minste het minimumuurloon dat geldt in het betreffende
  tijdvak over het gemiddeld aantal arbeidsuren van de betreffende maand, afgeleid van het totaal aantal arbeidsuren dat
  de betreffende werknemer arbeid verricht in dat kalenderjaar, betaald." Voorwaarde: vastgelegd in cao, publiekrechtelijke
  regeling of schriftelijke arbeidsovereenkomst (ook SZW-FAQ vraag 10, r. 338–345). SZW-FAQ vraag 11 (r. 349–398):
  "vast bedrag per maand = (aantal arbeidsuren in betreffende kalenderjaar / 12) * minimumuurloon"; "Let op: … een
  kalenderjaar vaak méér dan (5 x 52 =) 260 werkbare dagen. Kalenderjaren met 261 en 262 werkbare dagen komen ook voor.
  Hou rekening met het werkrooster"; opnieuw berekenen na de indexatie van 1 juli. Voorbeeld 6: 2024, 40 uur ma–vr:
  262 × 8 = 2.096 uur; (2.096 / 12) × € 12,79 = 174 2/3 × € 12,79 = € 2.233,99. Vraag 12 (r. 403–457), voorbeeld 7:
  15 uur op zo/ma/di: 52 + 53 + 53 = 158 dagen × 5 = 790 uur; (790 / 12) × € 12,79 = € 842,01 (de FAQ toont 65,84 als
  tussenwaarde; de uitkomst € 842,01 volgt alleen uit de onafgeronde 65,8333…). RO-WML24: zelfde formule (2.096 / 12 =
  174,666666667; € 13,27 → € 2.317,83) en "Tussendoor afronden bij het berekenen van het gemiddeld aantal arbeidsuren per
  maand wordt afgeraden". Zonder vaste weekduur of vast maandloon: "loon in periode Y = (aantal gewerkte uren periode Y) x
  (wettelijk minimumuurloon)" (SZW-FAQ vraag 6, r. 160–238).
- **Besluit:**
  - **Vast maandloon met vaste weekduur (art. 11):** `uren_per_maand = jaaruren / 12`, onafgerond, met
    `jaaruren = Σ over de kalenderdagen van het jaar van de roosteruren van die weekdag`. De toets per maand:
    `vast maandloon (componenten telt_mee_voor_wml) ≥ rekenkundig(uren_per_maand × wml_uurloon(maand), 2)`; vóór en na
    1 juli elk met het dan geldende uurloon. Dit vervangt `weekuren × 13/3`: die factor (52/12) onderschat in jaren met
    261 of 262 werkdagen (2024 ma–vr: 174,67 tegenover 173,33 uur) en kan onderbetaling missen.
  - **Rooster verplicht:** het dienstverband krijgt een weekrooster (uren per weekdag); standaard bij invoer van
    alleen weekuren: gelijk verdeeld over ma–vr (bij 5 dagen) — de gebruiker bevestigt. Zonder rooster: de toets rekent
    met `weekuren × 53 / 12` (bovengrens: geen weekdag komt vaker dan 53 keer per jaar voor) en geeft alleen een
    **waarschuwing** "Mogelijk onder het minimumloon; vul het werkrooster in".
  - **Ingevoerde uren** (uurloners, of geen vast maandloon): toets op werkelijke uren × uurloon per datum (SF-6),
    blokkerend.
  - **In of uit dienst in de loop van het jaar of de maand:** de wet en de FAQ geven geen regel → `ONBEKEND`; behoudend:
    toets op de roosteruren van de werkelijk in dienst doorgebrachte dagen van die maand, alleen waarschuwing.
- **Zekerheid:** HOOG voor de methode jaaruren/12 en het rooster (W-WML art. 11 en SZW-FAQ letterlijk, RO-WML24); LAAG
  voor de bovengrens ×53/12 zonder rooster en voor de regel bij in/uit dienst in de loop van het jaar.
- **Bronnen:** W-WML art. 11, 13a; SZW-FAQ vraag 6, 10–12; RO-WML24; RO-WML26.
- **Instelling:** geen voor de methode (wettelijk). Rooster is een stamgegeven van het dienstverband.
- **Wijzigingen:** `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §7.8 (pseudocode en eerste punt vervangen; "13/3" schrappen;
  §20.3 punt "Omrekening weekuren → maanduren" vervalt), §6.4 (veld weekrooster), §11.1 (wizard vraagt het rooster);
  SAL-024 tests met FAQ-voorbeeld 6 en 7 (onafgerond) en een test dat 2024 ma–vr 174 2/3 uur geeft.
  **Bevinding:** het huidige ontwerp (`weekuren × 13/3`) wijkt af van art. 11 WML (`MEDIUM`, `REPORTED`).
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-12"></a>
### SF-12 — Nabetalingen: tabel bijzondere beloningen, herberekening of tijdvaktabel

- **Vraag:** wanneer mag de tabel bijzondere beloningen, wanneer herberekening, wanneer is de tijdvaktabel verplicht, en
  wat bij een nabetaling over een vorig jaar?
- **Feit:**
  - Loon-in is de hoofdregel: nabetaling "aangeven in het tijdvak waarin uw werknemer het loon geniet" (HB26
    r. 8922–8928). Loon-over alleen voor "een eerder tijdvak in hetzelfde kalenderjaar" en bij een "bestendige
    gedragslijn"; dan correctie van de eerdere aangifte, te verzenden "tegelijk met de aangifte over het tijdvak waarin u
    de nabetaling doet" (r. 8985–9014). Betrekking op een vorig jaar: "altijd volgens de hoofdregel … (de loon-
    insystematiek). Ook als u overigens de loon-oversystematiek toepast" (r. 9022–9026). Uitzondering: loon dat in januari
    wordt betaald over tijdvakken van het vorige jaar mag in de laatste aangifte van het vorige jaar, "Als het in uw bedrijf
    gebruikelijk is" (r. 8956–8960).
  - Nabetaling van tijdvakloon (overwerk, provisie, cao-verhoging met terugwerkende kracht): "mag u de tabellen voor
    bijzondere beloningen gebruiken … Maar u mag ook de tijdvaktabellen gebruiken. In dat geval moet u de
    herberekeningsmethode gebruiken" (r. 9746–9751; ook §9.3.6 r. 9920–9927, inclusief "nabetalingen die betrekking hebben
    op tijdvakken van een vorig kalenderjaar").
  - **Verplicht tijdvaktabel:** "als de nabetaling betrekking heeft op een achteraf vastgesteld tijdvakloon … die u in
    1 keer uitbetaalt, terwijl u de werknemer … over de nabetalingsperiode niet eerder een tijdvakloon hebt betaald"
    (r. 9753–9759); dan: herleiden tot gemiddeld tijdvakloon, tabel die "op dat moment geldt", "U mag … niet de tabel voor
    bijzondere beloningen gebruiken", tabelbedrag × aantal loontijdvakken (r. 9761–9766). Voorbeeld 8 (r. 9776–9803):
    6 × € 2.500 in april 2026; loon-in: 6 × € 300,00 = € 1.800,00 in de aangifte april.
  - Herberekening (r. 9678–9696): (1) loon langste tijdvak + andere lonen in dat tijdvak; (2) tabel van dat tijdvak, geldig
    op het moment van uitbetalen, kolom 14; (3) zelfde tabel over het andere loon; (4) verschil = inhouding, idem
    arbeidskorting. Geen tabel voor het tijdvak → herleiden (r. 9542–9568; Vb 7 r. 9716–9744: € 2.800 over 2 maanden →
    2 × maandtabel(€ 1.400) − 2 × maandtabel(€ 1.000) = € 180,00 − € 102,00 = € 78,00; arbeidskorting € 230,00). Vb 6
    (r. 9698–9714): kwartaaltabel € 220,00 − € 155,00 = € 65,00; arbeidskorting € 500,00 − € 255,00 = € 245,00 (fictief).
  - VCR bij nabetaling (r. 9805–9813): "U bepaalt eerst voor welke loontijdvakken u in 2026 loon betaalt. Deze
    loontijdvakken leiden tot een toevoeging aan het cumulatief maximum … De loontijdvakken van 2025 tellen dus niet mee";
    het hele bedrag hoort bij het cumulatieve loon van de betaalmaand. Zie ook HB26 §5.1.3 r. 4514–4522.
- **Besluit:**
  - **Standaard loon-in.** Loon-over is een instelling per werkgever (alleen met bevestiging "bestendige gedragslijn",
    alleen hetzelfde jaar); nabetaling over een vorig jaar is altijd loon-in.
  - **Nabetaling van tijdvakloon over tijdvakken met eerder tijdvakloon:** standaard **tabel bijzondere beloningen**;
    keuze **herberekening** (langste tijdvak; geen tabel voor dat tijdvak → herleiden naar maand-/week-/dagtabel × n,
    met de tabel die geldt op de betaaldatum).
  - **Over tijdvakken zonder eerder tijdvakloon** (achterstallig loon, aanloop): **verplicht tijdvaktabel** × aantal
    tijdvakken; de keuze voor de bb-tabel is dan niet beschikbaar (blokkade met uitleg).
  - **VCR:** tijdvakken van het lopende jaar waarover nu voor het eerst tijdvakloon wordt betaald, worden aan het
    cumulatieve maximum toegevoegd; tijdvakken van een vorig jaar niet; het hele bedrag telt in het cumulatieve loon van de
    betaalverloning (SF-1).
  - **Januari-uitzondering** (loon over het vorige jaar in de laatste aangifte van dat jaar): P1, instelling "gebruikelijk
    in ons bedrijf", standaard uit.
- **Zekerheid:** HOOG (alle regels letterlijk in HB26). LAAG voor de standaardkeuze bb-tabel (productkeuze; beide
  toegestaan).
- **Bronnen:** HB26 §5.1.3, §9.2, §9.2.1, §9.3.5, §9.3.6.
- **Instelling:** "Nabetaling tijdvakloon": *tabel bijzondere beloningen* (standaard) of *herberekening*;
  "Systematiek": *loon-in* (standaard) of *loon-over*; "Loon januari over vorig jaar in laatste aangifte" (P1, uit).
- **Wijzigingen:** `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §8.6 A stap 2 (verplichte tijdvaktabel als aparte regel, met
  "× aantal tijdvakken"; herberekening volgens HB26 r. 9678–9696 i.p.v. "per verstreken periode"), §8.6 laatste alinea
  (bevestigd), §7.5 (VCR-toevoeging van tijdvakken), §8.7; SAL-037 tests met HB26 Vb 6, 7 en 8.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-13"></a>
### SF-13 — Beslistabel "situatie → GS-codes" voor de indienstwizard (`data/loon/situaties.csv`)

- **Vraag:** welke GS27-codes horen bij elke situatie uit de wizard (§11.1 stap 7), en waar beslist GS27 niet en moet
  de gebruiker een vraag beantwoorden?
- **Feit (letterlijk, de regels die de codes vastleggen):**
  - GS27 1606 (r. 4159): Code aard arbeidsverhouding "Verplicht wanneer Code soort inkomstenverhouding /
    inkomenscode = 11, 13, 15 of 18." 1903 (r. 4160–4161): SrtIV 13 → aard **1**. 2218 (r. 4162–4164): bij SrtIV 17,
    22, 23, 24, 31, 32, 34, 36, 37, 38, 39, 40, 42, 43, 45, 46, 50, 52, 55 t/m 61 of 63 "Code aard arbeidsverhouding
    niet aanleveren". HB26 §29.13 (r. 24964–24968): bij SrtIV 31, 53 of 62 alleen "als er een code aard
    arbeidsverhouding van toepassing is".
  - GS27 1906 (r. 4109–4111): Code invloed verzekeringsplicht alleen bij SrtIV 11 of 15 en niet bij aard 7 of 79.
    2701 (r. 4202–4205): codes A en B niet als een verzekeringsindicatie ‘J’ is. HB26 §29.4 (r. 24093–24127): A/B
    alleen bij ontbreken van gezagsverhouding; "Als de persoon oproepkracht is, moet u wel ‘D’ of ‘E’ invullen";
    "Code ‘E’ gaat hier vóór op code ‘D’"; bij aard 7 "u vult geen code in".
  - GS27 2213/2214/2215 (r. 4369–4371, 4412–4414, 4450–4452): de drie contractindicaties zijn verplicht als SrtIV
    11, 13 of 15 **en** aard 1, 11, 21, 22, 23, 24, 82 of 83. 2103 (r. 4380–4382): niet aanleveren bij aard 4, 6, 7,
    18, 79 of 81. 2221/2222/2223: niet aanleveren als SrtIV ongelijk aan 11, 13, 15, 53 en 62. 2202 (r. 4458–4464):
    contracturen 0 (en geen code A, geen einddatum) → oproepovereenkomst ‘J’.
  - GS27 1823/1824/1825 (r. 4846–4848, 4908–4910, 4976–4978): bij SrtIV 17, 22, 23, 24, 34, 36, 37, 42, 43, 45,
    50, 52 of 55 t/m 61 moeten de indicaties WAO/IVA/WGA, WW en ZW ‘N’ zijn. 1907 (r. 4854–4861): bij aard 7
    (stagiair) of AOW-leeftijd bereikt (witte tabel, geen einddatum, SrtIV ≠ 17) moeten WAO/IVA/WGA en WW ‘N’
    zijn. GS27 r. 5006: "Een stagiair in fictieve dienstbetrekking is alleen verzekerd voor de ZW."
  - GS27 Code Zvw (r. 5050–5079) en 2301 (r. 5089–5092): tabel beginnend met 0, 3 of 7 (en geen einddatum) → Zvw
    K, L, M of N. HB26 §8.2.2 (r. 8549–8553): bijdrage Zvw inhouden bij "directeuren-grootaandeelhouders die niet
    verplicht verzekerd zijn voor de werknemers­verzekeringen" en pseudowerknemers (opting-in). HB26 §8.2.1: anders
    werkgeversheffing over loon uit tegenwoordige dienstbetrekking. HB26 §18.21 r. 14914–14917: na AOW-leeftijd
    blijft de werkgeversheffing; DGA blijft bijdrage.
  - GS27 Code loonbelastingtabel (r. 4748–4797): 1e cijfer belasting/premieplicht (0 = "Tabel zonder
    herleidingsregels, werknemer zowel belasting– als premieplichtig"), 2e cijfer kleur (1 wit, 2 groen), 3e cijfer
    tijdvak (1 kwartaal, 2 maand, 3 week, 4 4-weken, 5 dag, 0 "Uitsluitend tabel voor bijzondere beloningen
    toegepast"). HB26 §29.14 Let op 1 (r. 25085–25086): "Als u gelijktijdig twee tabellen moet toepassen, dan
    gebruikt u de tabelcode van het grootste bedrag waarop u de tabel toepast."
  - GS27 2201 toelichting (r. 5779–5788): AWf laag bij J-J-N, aard 83, <21 met urennorm, of uitkering
    werknemersverzekeringen.
  - HB26 §18.10 (r. 14095–14110): stagiair met "een reële beloning … bijvoorbeeld het minimum(jeugd)loon, is hij wel
    in echte dienstbetrekking"; zonder echte dienstbetrekking maar met beloning: "fictieve dienstbetrekking … wel
    verzekerd voor de ZW. U hoeft geen premies werknemers­verzekeringen te berekenen. U moet wel loonbelasting/premie
    volksverzekeringen inhouden en werkgeversheffing Zvw betalen."
  - HB26 §29.13 code 83 (r. 25038–25052): erkend leerbedrijf, schriftelijke en ondertekende praktijkovereenkomst
    van drie partijen, opgenomen in de administratie; anders code 1; met uitzendbeding geen 83.
  - HB26 §18.1.1 (r. 13832–13858): opsomming van DGA's die niet verzekerd zijn; "In bovenstaande gevallen betaalt de
    vennootschap geen premies werknemersverzekeringen en houdt verder de bijdrage Zvw in". HB26 §5.1.7 (r. 4619–4627):
    een aanmerkelijkbelanghouder die geen DGA is in de zin van de Regeling aanwijzing DGA "is verplicht verzekerd …
    De inhoudingsplichtige moet dan ook de werkgeversheffing Zvw betalen."
  - HB26 §18.12 (r. 14250–14260): oproepkracht **met** verschijningsplicht (ook nulurencontract) heeft een
    doorlopende dienstbetrekking (één IKV, ook in maanden zonder werk); **zonder** verschijningsplicht: "voor elke
    oproep … een nieuwe inkomsten­verhouding".
  - HB26 §18.16 (r. 14520–14590): studenten- en scholierenregeling op schriftelijk verzoek; "U gebruikt de
    kwartaaltabel"; AWf laag/hoog "afhankelijk van het contract", <21 met urencriterium altijd laag.
  - Code cao (GS27 2026, r. 4299–4300): verplicht bij SrtIV 11, 13, 15 of 17; HB26 §29.17 (r. 25895–25896): "Als er
    geen collectieve regeling van toepassing is … geldt code 9999."
- **Besluit (beslistabel):** maandaangifte en maandloon aangenomen (tabelcode 3e cijfer = 2; bij 4 weken = 4).
  "Vraag" = wat de gebruiker moet beantwoorden omdat GS27 het niet beslist. Contractindicaties staan als
  onbepaald / schriftelijk / oproep.

  | # | Situatie | SrtIV | Aard | Invloed vpl | WW / ZW / WAO-WIA | Zvw | Tabel | Contract (onb/schr/opr) | AWf | Vraag aan de gebruiker | Bron |
  |---|---|---|---|---|---|---|---|---|---|---|---|
  | S1 | Gewone werknemer, schriftelijk contract onbepaalde tijd | 15 | 1 | leeg | J / J / J | K | 012 (wit, maand); 014 bij 4 weken | J / J / N | laag | Getekend of aantoonbaar aanvaard (HB26 §7.2 r. 6216–6226)? Zo niet: schriftelijk = N → hoog | GS27 r. 4050, 4134, 1606, 2213–2215; HB26 §7.2 |
  | S2 | Idem, bepaalde tijd | 15 | 1 | leeg | J / J / J | K | 012 | N / J of N / N | hoog (tenzij <21 met urennorm) | Schriftelijk ja/nee (alleen informatief, AWf blijft hoog). Fase F&Z code 6 (ketensysteem) mag, is niet verplicht (HB26 §29.25 r. 26267–26268) | idem; HB26 §7.2 r. 6290–6294 |
  | S3 | Oproepkracht / nulurencontract | 15 | 1 | **E** (met verschijningsplicht) of **D** (zonder) | J / J / J | K | 012 | J of N / J of N / **J** | hoog (tenzij <21 met urennorm) | (a) Moet de werknemer komen als hij wordt opgeroepen? → E of D; (b) zonder verschijningsplicht: nieuwe IKV per oproep (HB26 §18.12); (c) min-max of jaarurennorm? (HB26 §29.5: min-max is altijd oproep; jaarurennorm niet) | GS27 r. 4195–4196, 2202; HB26 §29.4, §29.5, §18.12 |
  | S4a | Stagiair met stagevergoeding, **geen** echte dienstbetrekking | 15 | **7** | **niet invullen** | **N / J / N** | K | 012 | **niet aanleveren** | geen premie (alleen ZW-verzekerd, geen ZW-premie: HB26 §6.4 r. 5090–5099) | Is de vergoeding een reële beloning voor de uren (bijv. minimum(jeugd)loon)? Ja → S4b. Wordt de vergoeding aan school of stagefonds betaald (HB26 r. 14110–14121)? Dan geen loonheffingen → "niet ondersteund" | GS27 1906, 1907, 2103, r. 5006; HB26 §18.10, §29.4 punt 5 |
  | S4b | Stagiair met reële beloning (echte dienstbetrekking) | 15 | 1 | leeg | J / J / J | K | 012 | per contract | volgens contract | Als S1/S2 | HB26 §18.10 r. 14097–14101 |
  | S5 | BBL-leerling | 15 | **83** (alleen als voldaan aan de voorwaarden), anders 1 | leeg | J / J / J | K | 012 | per contract (verplicht, 83 staat in 2213) | **laag** bij 83 (GS27 2201 sluit 83 uit van de hoge toets) | (a) Erkend leerbedrijf? (b) Praktijkovereenkomst door school, leerling en werkgever ondertekend en in de administratie (upload)? (c) Uitzendbeding? Ja → geen 83. Tweede (reguliere) baan bij dezelfde werkgever → aparte IKV met aard 1 (HB26 r. 25081–25083) | HB26 §7.2 r. 6297–6326, §29.13 code 83 |
  | S6 | Scholier met bijbaan | 15 | 1 | leeg (E/D als oproep) | J / J / J | K | 012; **011** (wit, kwartaal) als de studenten- en scholierenregeling wordt toegepast | per contract | laag bij J/J/N of bij <21 en ≤ 52 uur (maand) | (a) Schriftelijk verzoek studenten- en scholierenregeling met de vier gegevens (HB26 §18.16.1)? (b) Oproep? Tabel 011 is **afgeleid** (kwartaaltabel = 3e cijfer 1) | HB26 §18.16; GS27 r. 4777 |
  | S7 | DGA met aanmerkelijk belang, **niet** verzekerd | **17** | **niet aanleveren** | **niet aanleveren** | **N / N / N** (verplicht) | **M** (inhouding bijdrage) | 012 (of 010/020 voor uitsluitend bijzondere beloning; fictief loon: SF-19) | **niet aanleveren** (2221) | geen | De gebruiker kiest zelf "niet verzekerd" op grond van HB26 §18.1.1 (ontwerp §12.9: het product beslist niet); cao-code 9999 als geen cao | GS27 r. 4051, 2218, 1823–1825, 2221–2223; HB26 §8.2.2, §18.1.1 |
  | S8 | DGA / directeur, **wel** verzekerd | **13** | **1** (verplicht, 1903) | **niet aanleveren** (1906: alleen 11/15) | J / J / J | **K** | 012 | **verplicht** (2213: SrtIV 13 met aard 1) | volgens contract | Waarom verzekerd (niet in een van de gevallen van HB26 §18.1.1)? Document of UWV-beoordeling | GS27 r. 4049, 1903, 2213; HB26 §5.1.7, §18.1.1 |
  | S9 | Werknemer met AOW-leeftijd (in dienst getreden of doorwerkend) | 15 | 1 | leeg | **N / J / N** (vanaf de AOW-datum) | **K** | 012 (kolom AOW-leeftijd; de tabelcode verandert niet) | per contract (2213 geldt; geen uitzondering voor AOW gevonden) | geen premies (2322: aanwas AWf = 0) | Doorwerken na de AOW-datum: nieuwe IKV (voorkeur) of tweede inkomstenperiode (GS27 r. 4868–4870). Niet-verzekerde persoon (bijv. code A): geen nieuwe IKV (HB26 §29.23 Let op) | GS27 1314, 1315, 1907, 2322, r. 4979–4982; HB26 §18.21, §29.23 |

  **Algemeen voor S1–S9:** loonheffingskorting ‘J’ alleen met een ondertekend verzoek (HB26 §9.3.1 r. 9163–9165);
  jonggehandicaptenkorting alleen → ‘N’ (GS27 r. 4706–4708). Code cao is verplicht bij SrtIV 11, 13, 15 en 17
  (GS27 2026); geen cao → 9999. Wonen buiten Nederland → herleidingsregels (1e cijfer 3, 5, 6, 7): "Deze situatie
  ondersteunen we nog niet" in P0 (ontwerp §12.11).

  **Niet door GS27 beslist (altijd een vraag):** verzekeringsplicht DGA; reële beloning stagiair; verschijningsplicht
  oproepkracht; schriftelijk en aanvaard; BBL-voorwaarden; familie van de eigenaar of DGA zonder gezagsverhouding
  (code A/B met N/N/N, HB26 §29.4 punt 1–3, en "fictieve dienstbetrekking" voor meewerkende kinderen, HB26 §18.11 →
  **buiten P0**, eigen situatie in P1).
- **Codelijsten (worden CSV's).** Volledig overgenomen uit GS27; XSD27 bevat precies dezelfde waarden (gecontroleerd
  per simpleType).

  **T1 Code aard arbeidsverhouding (`CdAard`, N(2)) — GS27 r. 4123–4147**

  | Code | Omschrijving | GS27-regel |
  |---|---|---|
  | 1 | Arbeidsovereenkomst (exclusief BBL) | 4134 |
  | 4 | Deelvisser | 4135 |
  | 6 | Musicus / artiest | 4136 |
  | 7 | Stagiair | 4137 |
  | 11 | Uitzendkracht | 4138 |
  | 18 | Publiekrechtelijke aanstelling | 4139 |
  | 21 | WSW beschut werk | 4140 |
  | 22 | WSW detachering bij reguliere werkgever, niet zijnde een SW-bedrijf | 4141 |
  | 23 | WSW begeleid werk | 4142 |
  | 24 | Participatiewet beschut werk | 4143 |
  | 79 | Opting-inregeling | 4144 |
  | 81 | Overige fictieve dienstbetrekkingen | 4145 |
  | 82 | Payrolling | 4146 |
  | 83 | Beroepspraktijkopleiding van de beroepsbegeleidende leerweg (BBL) | 4147 |

  **T2 Code invloed verzekeringsplicht (`CdInvlVpl`, X(3), optioneel) — GS27 r. 4182–4199**

  | Code | Omschrijving | GS27-regel |
  |---|---|---|
  | A | Geen gezagsverhouding met echtgenoot of familie van de eigenaar/dga | 4193 |
  | B | Geen gezagsverhouding met vorige eigenaar | 4194 |
  | D | Oproep/invalkracht zonder verplichting om te komen | 4195 |
  | E | Oproep/invalkracht met verplichting om te komen | 4196 |

  **T3 Code verzekeringssituatie Zvw (`CdZvw`, X(1), verplicht) — GS27 r. 5050–5079**

  | Code | Omschrijving | GS27-regel |
  |---|---|---|
  | A | Niet verzekeringsplichtig omdat persoon niet verzekerd is voor Wlz. | 5061 |
  | B | Niet verzekeringsplichtig omdat persoon militair ambtenaar is in werkelijke dienst of met buitengewoon verlof | 5062 |
  | G | Niet verzekeringsplichtig omdat persoon buitenlands artiest of buitenlands beroepssporter is waarbij code loonbelastingtabel 221, 224 of 225 is toegepast. | 5064 |
  | H | Wel verzekeringsplichtig, geen tarief toegepast omdat persoon binnenlands artiest is waarbij code loonbelastingtabel 220 is toegepast | 5066 |
  | I | Niet verzekeringsplichtig omdat persoon niet verzekerd is voor de Wlz, maar wel pseudobijdrage verschuldigd omdat in het woonland recht bestaat op zorg ten laste van Nederland (artikel 69 Zvw). | 5068 |
  | K | Wel verzekeringsplichtig, normaal tarief werkgeversheffing | 5071 |
  | L | Wel verzekeringsplichtig, 0%-tarief werkgeversheffing (zeelieden) | 5072 |
  | M | Wel verzekeringsplichtig, ingehouden bijdrage | 5073 |
  | N | Wel verzekeringsplichtig, meer tarieven werkgeversheffing (K en L) | 5074 |

  **T4 Code loonbelastingtabel (`LbTab`, X(3), verplicht) — GS27 r. 4748–4797**

  Opbouw (drie cijfers):

  | Positie | Code | Omschrijving | GS27-regel |
  |---|---|---|---|
  | 1e (soort) | 0 | Tabel zonder herleidingsregels, werknemer zowel belasting– als premieplichtig | 4760 |
  | 1e | 3 | Werknemer alleen premieplichtig voor de volksverzekeringen (AOW/ANW/Wlz) | 4761 |
  | 1e | 5 | Werknemer alleen belastingplichtig | 4762 |
  | 1e | 6 | Werknemer belastingplichtig en niet premieplichtig voor de Wlz | 4763 |
  | 1e | 7 | Werknemer belastingplichtig en alleen premieplichtig voor de Wlz | 4764 |
  | 2e (kleur) | 1 | Wit | 4772 |
  | 2e | 2 | Groen | 4773 |
  | 3e (tijdvak) | 1 | Kwartaal | 4777 |
  | 3e | 2 | Maand | 4778 |
  | 3e | 3 | Week | 4779 |
  | 3e | 4 | 4-weken | 4780 |
  | 3e | 5 | Dag | 4781 |
  | 3e | 0 | Uitsluitend tabel voor bijzondere beloningen toegepast | 4782 |

  Bijzondere codes:

  | Code | Omschrijving | GS27-regel |
  |---|---|---|
  | 210 | Aannemers van werk, thuiswerkers, sekswerkers en gelijkgestelden | 4786 |
  | 220 | Binnenlandse artiesten | 4787 |
  | 221 | Buitenlandse artiesten of beroepssporters (verlaagd tarief) | 4788 |
  | 224 | Buitenlandse artiestengezelschappen en sportploegen | 4789 |
  | 225 | Buitenlandse beroepssporters met een verlaagd tarief op grond van een ministerieel besluit | 4790 |
  | 226 | Werknemer niet belastingplichtig en alleen premieplichtig voor de Wlz | 4791 |
  | 227 | Werknemer niet belastingplichtig en alleen premieplichtig voor de ANW | 4792 |
  | 228 | Werknemer niet belastingplichtig en alleen premieplichtig voor de AOW/ANW | 4793 |
  | 250 | Percentagetarief bijstand | 4794 |
  | 940 | 52%-tarief in verband met anonieme werknemers | 4795 |
  | 950 | 52%-tarief in verband met negatieve uitgaven bij afkoop van inkomensvoorzieningen | 4796 |
  | 999 | Overige gevallen waarin geen tabel is toegepast | 4797 |

  XSD27 `LbTab` somt de toegestane samengestelde waarden op: 010–015, 020–025, 310–315, 320–325, 510–515,
  520–525, 610–615, 620–625, 710–715, 720–725 en de bijzondere codes hierboven. De CSV bevat dus 60 samengestelde
  codes + 12 bijzondere (geen 016–019, geen 026–029).

  **T5 Code soort inkomstenverhouding / inkomenscode (`SrtIV`, X(2), verplicht) — GS27 r. 4038–4100**

  | Code | Omschrijving | GS27-regel |
  |---|---|---|
  | 11 | Loon of salaris ambtenaren in de zin van de Ambtenarenwet | 4048 |
  | 13 | Loon of salaris directeuren van een nv/bv, wel verzekerd voor de werknemersverzekeringen | 4049 |
  | 15 | Loon of salaris niet onder te brengen onder 11, 13 of 17 | 4050 |
  | 17 | Loon of salaris directeur-grootaandeelhouder van een nv/bv, niet verzekerd voor de werknemersverzekeringen | 4051 |
  | 18 | Wachtgeld van een overheidsinstelling | 4053 |
  | 22 | Uitkering in het kader van de Algemene Ouderdomswet (AOW) | 4054 |
  | 23 | Oorlogs- en verzetspensioenen | 4055 |
  | 24 | Uitkering in het kader van de Algemene nabestaandenwet (ANW) | 4056 |
  | 31 | Uitkering in het kader van de Ziektewet (ZW), vrijwillige verzekering Ziektewet en de Wet arbeid en zorg (WAZO) | 4057 |
  | 32 | Uitkering in het kader van de Wet op de arbeidsongeschiktheidsverzekering (WAO) en particuliere verzekering ziekte, invaliditeit en ongeval | 4059 |
  | 33 | Uitkering in het kader van de Nieuwe Werkloosheidswet (nWW) | 4061 |
  | 34 | Uitkering in het kader van de Wet inkomensvoorziening oudere en gedeeltelijk arbeidsongeschikte werkloze werknemers (IOAW) | 4062 |
  | 36 | Uitkering in het kader van de Wet arbeidsongeschiktheidsverzekering zelfstandigen (Waz) | 4064 |
  | 37 | Wet arbeidsongeschiktheidsvoorziening jonggehandicapten (Wajong) | 4065 |
  | 38 | Samenloop (gelijktijdig of volgtijdelijk) van uitkeringen van Wajong met Waz, WAO/IVA of WGA | 4066 |
  | 39 | Uitkering in het kader van de Regeling inkomensvoorziening volledig arbeidsongeschikten (IVA) | 4067 |
  | 40 | Uitkering in het kader van de Regeling werkhervatting gedeeltelijk arbeidsgeschikten (WGA) | 4069 |
  | 42 | Uitkering in het kader van bijstandsbesluit Zelfstandigen (Bbz) | 4070 |
  | 43 | Uitkering in het kader van de Participatiewet (voorheen WWB) | 4071 |
  | 45 | Uitkering in het kader van de Wet inkomensvoorziening oudere en gedeeltelijk arbeidsongeschikte gewezen zelfstandigen (IOAZ) | 4072 |
  | 46 | Uitkering uit hoofde van de Toeslagenwet | 4074 |
  | 50 | Uitkeringen in het kader van overige sociale verzekeringswetten, hieronder vallen tevens: Ongevallenwet 1921, Land- en tuinbouwongevallenwet 1922 en Zeeongevallenwet 1919 (niet 22, 24, 31 tot en met 45 of 52). | 4075 |
  | 52 | Uitkering in het kader van de Wet inkomensvoorziening oudere werklozen (IOW) | 4078 |
  | 53 | Uitkering in het kader van vervroegde uittreding | 4079 |
  | 55 | Uitkering in het kader van de Algemene Pensioenwet Politieke Ambtsdragers (APPA) | 4080 |
  | 56 | Ouderdomspensioen dat via de werkgever is opgebouwd of ouderdomspensioen opgebouwd via een verplichte beroepspensioenregeling / bedrijfstakpensioenregeling | 4081 |
  | 57 | Nabestaandenpensioen dat via de werkgever is opgebouwd of nabestaandenpensioen opgebouwd via een verplichte beroepspensioenregeling / bedrijfstakpensioenregeling | 4083 |
  | 58 | Arbeidsongeschiktheidspensioen dat via de werkgever is opgebouwd of arbeidsongeschiktheidspensioen opgebouwd via een verplichte beroepspensioenregeling / bedrijfstakpensioenregeling | 4085 |
  | 59 | Lijfrenten die zijn afgesloten in het kader van een individuele of collectieve arbeidsovereenkomst | 4088 |
  | 60 | Lijfrenten die niet zijn afgesloten in het kader van een individuele of collectieve arbeidsovereenkomst | 4090 |
  | 61 | Aanvulling van de werkgever aan een werknemer op een uitkering werknemersverzekeringen, terwijl de dienstbetrekking is beëindigd | 4096 |
  | 62 | Ontslagvergoeding / transitievergoeding | 4098 |
  | 63 | Overige, niet hiervoor aangegeven, pensioenen of samenloop van meerdere pensioenen/lijfrenten of een betaling op grond van een afspraak na einde dienstbetrekking | 4099 |

  Let op voor de CSV: de omschrijving van code 50 bevat een **dubbele punt** maar geen puntkomma; geen enkele
  omschrijving bevat een puntkomma (§0.7 D5 is dus haalbaar zonder herschrijven).

  **T6 Code reden einde arbeidsverhouding (`CdRdnEindArbov`, X(2), optioneel; verplicht bij einde IKV met SrtIV 11,
  13 of 15, GS27 2501) — GS27 r. 3307–3339, met geldigheid uit HB26 §29.28 (r. 26338–26359, 1359–1364)**

  | Code | Omschrijving | GS27-regel | Geldig van | Geldig t/m | Bron geldigheid |
  |---|---|---|---|---|---|
  | 01 | Opzegging/ontslag door de werkgever binnen de proeftijd | 3317 | `ONBEKEND` | — (geldig 2027) | GS27 |
  | 02 | (Opzegging door de werkgever met toestemming van UWV) — **vervallen** | — (niet in GS27) | `ONBEKEND` | 31-12-2021 | HB26 r. 26340 "per 2022 vervallen"; r. 26387–26390 |
  | 03 | Ontbinding door rechter op verzoek van de werkgever | 3318 | `ONBEKEND` | — | GS27 |
  | 04 | Beëindiging arbeidsverhouding met wederzijds goedvinden op initiatief van de werkgever | 3319 | `ONBEKEND` | — | GS27 |
  | 05 | Opzegging/ontslag door de werkgever vanwege langdurige arbeidsongeschiktheid | 3320 | 01-01-2022 | — | HB26 r. 26340 |
  | 06 | Opzegging/ontslag door de werkgever vanwege bedrijfseconomische redenen | 3321 | 01-01-2022 | — | HB26 r. 26340 |
  | 20 | Einde arbeidsverhouding door opzegging werknemer, door toedoen werknemer of op initiatief van de werknemer | 3322 | `ONBEKEND` | — | GS27 |
  | 21 | Opzegging/ontslag door werkgever om dringende reden (ontslag op staande voet) | 3324 | `ONBEKEND` | — | GS27 |
  | 30 | Einde van rechtswege vanwege verstrijken duur arbeidsverhouding voor bepaalde tijd | 3325 | `ONBEKEND` | — | GS27 |
  | 31 | (Einde van rechtswege, om een andere reden — intreden ontbindende voorwaarde, pensionering, overlijden, e.d.) — **vervallen** | — (niet in GS27) | `ONBEKEND` | 31-12-2025 | HB26 r. 1359–1364, 26348 |
  | 32 | Einde van rechtswege vanwege pensionering | 3326 | 01-01-2026 | — | HB26 r. 1361–1364 |
  | 33 | Einde van rechtswege vanwege overlijden | 3327 | 01-01-2026 | — | idem |
  | 34 | Einde van rechtswege, om andere reden (intreden ontbindende voorwaarde, e.d.) | 3328 | 01-01-2026 | — | idem |
  | 40 | Einde uitzendovereenkomst, inroepen uitzendbeding door inlener vanwege ziekte uitzendkracht | 3329 | `ONBEKEND` | — | GS27 |
  | 41 | Einde uitzendovereenkomst, inroepen uitzendbeding door inlener om een andere reden | 3331 | `ONBEKEND` | — | GS27 |
  | 50 | Ontslag publiekrechtelijke aanstelling vanwege onbekwaamheid of ongeschiktheid | 3332 | `ONBEKEND` (vermoedelijk 2023, niet letterlijk) | — | HB26 r. 26330–26332 noemt alleen "een aantal codes toegevoegd" vanaf 2023 |
  | 51 | Ontslag publiekrechtelijke aanstelling vanwege leeftijd/pensionering | 3333 | `ONBEKEND` (idem) | — | idem |
  | 90 | De arbeidsverhouding loopt door, maar de inkomstenverhouding is administratief beëindigd | 3334 | `ONBEKEND` | — | GS27 |
  | 91 | De arbeidsverhouding loopt door bij een nieuwe werkgever | 3336 | `ONBEKEND` | — | GS27 |
  | 92 | De arbeidsverhouding wordt zonder onderbreking opgevolgd door een nieuwe arbeidsverhouding bij dezelfde werkgever | 3337 | `ONBEKEND` (HB26 r. 26476–26479: "nodig vanaf 2025", ook al in 2023 te gebruiken) | — | HB26 §29.28 |
  | 99 | Een andere, hiervoor niet genoemde reden | 3339 | `ONBEKEND` | — | GS27 |

  Regels voor de kern: 2307 (r. 3352–3353) "ALS [Code aard arbeidsverhouding niet is aangeleverd met 18 en 83] DAN
  [mag Code reden einde arbeidsverhouding niet aangeleverd zijn met 50 en 51]", dus 50/51 alleen bij aard 18 of 83; 2024 (r. 3350–3351) niet aanleveren als SrtIV ongelijk aan 11, 13 en 15. HB26 r. 26479:
  code 92 ook "als een werknemer, aansluitend op een stage, een arbeidsovereenkomst met u aangaat". Nabetaling op
  een oude IKV: "gebruik dan de code van 2026 als die code ook gegolden zou hebben" (HB26 r. 26487–26489); dus
  geen 31 meer bij nabetalingen, wel bij een **losse correctie over 2025** (specs van 2025).
- **Zekerheid:** HOOG voor de codelijsten T1–T6 (letterlijk, XSD bevestigt); HOOG voor de regels die een code
  dwingend maken (S7 en S8 SrtIV/aard, S4a aard 7 met N/J/N, S9 indicaties); MIDDEL voor de combinaties per situatie
  (afgeleid uit meerdere controles); MIDDEL voor tabel 011 bij de studentenregeling; ONBEKEND voor de
  ingangsdatum van de meeste reden-einde-codes.
- **Bronnen:** GS27 r. 3307–3356, 4038–4237, 4352–4475, 4686–4708, 4748–4810, 4835–5000, 5050–5095, 5720–5794;
  XSD27; HB26 §5.1.7, §7.2, §8.2.1–8.2.2, §18.1.1, §18.10, §18.12, §18.16, §18.21, §29.4, §29.5, §29.13, §29.14,
  §29.17, §29.23, §29.28.
- **Instelling:** geen nieuwe; de codes zijn per IKV wijzigbaar onder **Uitgebreid** (ontwerp §11.1 stap 7) met een
  verplichte reden in het auditlog. Lokale controles met de GS27-nummers (1606, 1903, 1906, 2103, 2213–2215, 2218,
  2221–2223, 1823–1825, 1907, 2301, 2701, 1914, 2505) horen in SAL-031c.
- **Wijzigingen:** `data/loon/codes-aard-arbeidsverhouding.csv` (T1), `codes-invloed-verzekeringsplicht.csv` (T2),
  `codes-zvw.csv` (T3), `codes-loonbelastingtabel.csv` (T4, samengestelde en bijzondere codes),
  `codes-soort-inkomstenverhouding.csv` (T5), `codes-reden-einde.csv` (T6 met `geldig_van`/`geldig_tot`),
  `situaties.csv` (S1–S9, kolom `bron` en `status` = `te-valideren`); alle met `;`, UTF-8 met BOM. **Fout in het
  ontwerp §6.4:** "bijv. 010 wit/maand" is onjuist: **010** = wit, uitsluitend tabel bijzondere beloningen; wit maand
  = **012** (GS27 r. 4772–4782). Ontwerp §11.4 "correcties oude jaren: 31" is juist voor losse correcties over 2025
  en eerder (specs van dat jaar), niet voor nabetalingen in 2027.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-14"></a>
### SF-14 — Vierwekenverloning: loonperiode, aangifteperiode en de 53e week

- **Vraag:** hoe verhouden loonperiode en aangifteperiode zich, wat gebeurt met de 53e week, en welke tabel en welk
  premiemaximum gelden?
- **Feit:**
  - HB26 §13.1 (r. 11696–11699): "Bij een aangiftetijdvak van 4 weken begint het 1e aangiftetijdvak altijd op 1 januari en
    eindigt het laatste aangiftetijdvak altijd op 31 december. De 1e en 13e aangifteperiode lopen dus niet gelijk met de 1e en
    13e loonperiode." r. 11756–11765: weken volgens ISO 8601; "Er vallen 13 aangiftetijdvakken van 4 weken in een
    kalenderjaar (= 260 loontijdvakdagen en 364 kalenderdagen). Soms kent de 13e vierwekenloonperiode 5 weken, de zogenoemde
    53e week"; tijdvak 2–12 volgen ISO; "De begindatums … kunt u downloaden".
  - Aangeven per aangiftetijdvak wat in dat tijdvak is uitbetaald (r. 11727–11730); "datum aanvang inkomstenperiode" niet
    buiten het aangiftetijdvak, anders de 1e datum ervan (r. 11731–11732; voorbeeld r. 11741–11748).
  - TVC27 (2027, vierweken): 7710 01-01 t/m 31-01; 7720 01-02 t/m 28-02; 7730 01-03 t/m 28-03; 7740 29-03 t/m 25-04; …;
    7820 08-11 t/m 05-12; 7830 06-12 t/m 31-12 (uiterste aangifte- en betaaldatum per code in het bestand). Maand: 7010–7120;
    halfjaar 7310/7320; jaar 7400.
  - 53e week, loonbelasting (HB26 r. 9815–9839): weekloon → weektabel ook voor week 53; vierwekenloon → (a) week 53 apart
    met de weektabel, of (b) samen met periode 13 als 5-weekperiode: herleiden, "Bijvoorbeeld door het loon te delen door 5.
    Dan gebruikt u de weektabel en vermenigvuldigt u … met 5"; loonheffingskorting mag ook voor week 53.
  - 53e week, VCR (HB26 §6.7.3 r. 5567–5600): zie SF-1 punt 10; altijd begrensd door het jaarbedrag.
  - Een loontijdvak over de jaargrens telt mee in het jaar van het genietingsmoment (HB26 r. 4775–4776; §6.7.6
    r. 5832–5835). Tabellen voor vierweken bestaan wit en groen (HB26 r. 9354–9355; LHT27 `wit_4wk_…`, `groen_4wk_…`).
- **Besluit:**
  - **Loonperiode** k (1–13) = ISO-weken 4k−3 t/m 4k van het **ISO-jaar**; in een jaar met 53 ISO-weken is week 53 een
    aparte loonperiode "53" of hoort zij bij periode 13 (instelling). Het product leidt de periodes af uit de ISO-kalender
    en toont begin- en einddatum.
  - **Aangifteperiode** = de officiële tijdvakcode waarin de **betaaldatum** valt (`data/loon/tijdvakken-<jaar>.csv` uit
    TVC van dat jaar; nooit zelf berekend). Datum aanvang inkomstenperiode = max(begin loonperiode, begin aangifteperiode).
  - **Jaar** van tabellen, premies en VCR = jaar van de betaaldatum (loon-in). Valt de betaaldatum van periode 13 in januari,
    dan is het loon van het nieuwe jaar (behalve de P1-januari-uitzondering van SF-12).
  - **Tabel:** vierwekentabel voor periodes van 4 weken; week 53 apart → weektabel; 5-weekperiode → weektabel op loon/5,
    × 5. **VCR:** tijdvakmaximum 4 weken (€ 6.108,38 in 2026), week 53 + weekmaximum, alles begrensd door het jaarbedrag.
  - **Meer dan 13 betalingen** in één kalenderjaar (verschuiving van betaaldatums): elke betaling met tijdvakloon is een
    tijdvak; VCR blijft begrensd door het jaarbedrag; het product meldt "14e betaling in dit jaar: extra
    loonheffingskorting" (analogie HB26 r. 9768–9774; `MIDDEL`).
  - **2026 heeft 53 ISO-weken** (1 januari 2026 is een donderdag). De tijdvakcodes 2026 staan sinds 20-10-2026 in
    `data/loon/tijdvakken-2026.csv`, gegenereerd uit `TijdvakCodesAangifteBetaalDatums 2026.xlsx` in ODB26
    (`tools/loon/bronnen.json`), status `te-valideren`.
- **Zekerheid:** HOOG voor de koppeling aan de betaaldatum, 1 januari/31 december, ISO-weken, de 53e-weekregels en de
  2027-codes (TVC27). MIDDEL voor de periodenummering van de loonperiodes uit ISO-weken (afgeleid uit r. 11756–11763) en
  voor de 14e-betalingmelding. De tijdvakcodes 2026 komen uit het officiële bestand (ODB26).
- **Bronnen:** HB26 §6.2 f, §6.7.3, §6.7.6, §9.3.5, §13.1; TVC27; LHT27.
- **Instelling:** per loonregeling "53e week": *apart verlonen (weektabel)* (standaard, eenvoudigste en dichtst bij de
  HB-tekst) of *samen met periode 13 (5 weken)*. Aangiftetijdvak (maand of 4 weken) is al een werkgeverinstelling (§6.2),
  wijzigbaar per 1 januari (HB26 r. 11750–11754).
- **Wijzigingen:** `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §6.6a (rij aangiftetijdvak: bron TVC), §7.5 (53e week), §9.4/§9.2
  (datum aanvang inkomstenperiode), §15.2 (salariskalender toont loon- en aangifteperiode); `data/loon/tijdvakken-2027.csv`
  uit TVC27 (code, ingang, einde, uiterste aangifte- en betaaldatum); tests: 2027-codes, 53e week 2026 met
  13 × 6.108,38 = 79.408,94 + 0,06.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-15"></a>
### SF-15 — Bruteren (nettoloonafspraak) en negatief loon

- **Vraag:** welke regels gelden voor bruteren en voor negatief loon?
- **Feit (HB26, letterlijk):**
  1. §4.4.1 (r. 3279–3281): *"Hebt u een nettoloonafspraak met uw werknemer, dan berekent u het loon waarover u loonheffingen moet
     betalen, door het nettoloon te herleiden tot een brutoloon (bruteren)"*.
  2. §9.4 (r. 10452–10467): *"Schat het brutoloon ... Met dit brutoloon maakt u een bruto-nettoberekening. U trekt dit berekende
     nettoloon af van het werkelijke nettoloon. ... U herhaalt deze berekening net zolang tot u uiteindelijk uitkomt op het nettoloon
     dat u met uw werknemer hebt afgesproken."* Voorbeeld (r. 10469–10480): netto € 400 per week, witte weektabel, kolom 3 →
     bruto € 411,77 in 4 stappen (480,00 → 415,08 → 411,92 → 411,77; verschil −64,92, −3,16, −0,15, 0,00). Uitgangspunten
     (r. 10482–10489): zonder vergoedingen, pensioen, natura; geen verhaal Whk; werkgeversheffing Zvw.
  3. §11.2.3 (r. 11355–11358): loon in geld omvat *"bedragen die de werknemer moet betalen, maar die u voor hem betaalt ...
     loonbelasting/premie volksverzekeringen en bijdrage Zvw"*.
  4. §21.4.2 (r. 18284–18286): werkgeversbijdragen nettopensioen *"moet u bruteren"*.
  5. §4.9 (r. 3510–3520): negatief loon bij terugbetaling te veel betaald loon of vergoeding; *"Bijdragen van de werknemer aan loon in
     natura zijn geen negatief loon"*; cao-bijdragen kunnen negatief loon zijn (KG:204:2022:8, niet gelezen).
  6. §4.9.1 (r. 3523–3566): (a) gemeld en binnen redelijke termijn terugbetaald → *"de loonbetaling dan als niet gedaan"*, loonstaat
     verbeteren, aangifte corrigeren (h14); (b) terugvragen **in het jaar van betaling** → loon-over (§9.2.1) of loon-in: *"Het
     brutobedrag dat hoort bij het nettobedrag dat u terugvraagt, is negatief loon in het tijdvak van terugbetaling"*, negatieve
     bedragen voor loon en alle loonheffingen, ook als er geen of minder loon is; (c) **na afloop van het jaar** → brutobedrag is
     negatief loon in het jaar van terugbetaling, *"U corrigeert de eerdere foute betaling niet in de loonstaat"*; keuze: volledig
     verrekenen met positief loon (*"Dit mag niet leiden tot een negatief bedrag"*) of niet/deels verrekenen → *"negatieve
     jaaropgaaf. Bij de loonheffingen vult u dan niets in."*
  7. §4.9.2 (r. 3569–3578): terugbetaalde vergoeding: eerder belast → negatief loon in het jaar van terugbetaling; eerder
     eindheffingsloon → negatief eindheffingsloon (vrije ruimte stijgt); gericht vrijgesteld → geen negatief eindheffingsloon.
  8. §6.3 (r. 4944–4952): negatief loon → SV-loon en bijdrageloon Zvw kunnen negatief worden; *"voor de premies
     werknemersverzekeringen leiden tot cumulatief negatieve grondslagaanwas. U berekent dan ook negatieve premies"*; *"voor de
     bijdrage Zvw niet leiden tot negatieve grondslagaanwas. U kunt dan geen negatieve bijdrage berekenen"*. Voorbeeld 4
     (r. 4954–4980): cumulatieve grondslag Zvw minimaal € 0.
  9. §9.2.1 (r. 9016–9030): bij loon-over is negatief loon een *"negatieve nabetaling"*; heeft het betrekking op 2025 of eerder
     → altijd loon-in.
  10. §11.2.3: negatief loon in geld in kolom 3 met minteken; cafetaria-afzien is geen negatief loon (r. 11362–11363, 11386–11389).
  11. §11.2.10 (r. 11540–11560): cumulatief ingehouden LB/PH per IKV per kalenderjaar *"niet negatief mag zijn"*; per tijdvak mag
      het negatief zijn *"zolang de cumulatieve stand maar niet negatief wordt"*.
- **Besluit:**
  1. **Bruteren:** component "nettoloonafspraak" (bedrag netto per tijdvak). De rekenkern lost bruto op met de **eigen**
     bruto-netto-berekening (dezelfde code, alle componenten, pensioen, natura, Zvw-variant van het IKV) door **iteratie**
     (HB26-methode; implementatie mag bisectie gebruiken) tot netto = afgesproken netto op de cent. Omdat de tabellen/afrondingen
     sprongen kunnen hebben, kan een exacte oplossing ontbreken: dan het **kleinste bruto met netto ≥ afgesproken netto** en melding
     "Netto wijkt € x af door afronding" (`LAAG`, geen bron). Maximaal aantal iteraties met foutmelding (geen stille uitkomst).
     Betaalde LB/PH en Zvw van de werknemer zitten in het brutoloon (kolom 3). Test: HB26-voorbeeld (€ 400 → € 411,77, witte
     weektabel jan 2026, kolom 3) als golden test.
  2. Bruteren van bijzondere beloningen (netto-bonus) en van eindheffing: niet in HB26 §9.4 → `ONBEKEND` per methode (tabel
     bijzondere beloningen-percentage); tot onderzoek alleen via dezelfde iteratie over de volledige verloning (LAAG).
  3. **Negatief loon**, drie paden als keuze bij "terugvordering" (nooit stil):
     - *gemeld en snel terugbetaald* → correctie van de oorspronkelijke verloning (FD §8.6, h14);
     - *zelfde jaar* → werkgeverinstelling loon-in/loon-over (FD §6.2); bij loon-in negatieve kolom 3 in het tijdvak van
       terugbetaling, brutobedrag via bruteren van het teruggevraagde netto, negatieve loonheffingen toegestaan in het tijdvak;
     - *later jaar* → geen correctie van het oude jaar; keuze "verrekenen met positief loon (saldo ≥ 0 per tijdvak)" of "niet
       verrekenen → negatieve jaaropgaaf, niets in de loonaangifte".
  4. **VCR bij negatief loon:** SV-premies mogen negatief (cumulatief negatieve aanwas); Zvw-grondslag cumulatief **nooit < 0**
     (geen negatieve Zvw-bijdrage/werkgeversheffing); cumulatief ingehouden LB/PH per IKV per jaar **≥ 0** (verdeling aanpassen).
     Blokkerende controles bij definitief maken.
  5. Teruggevorderde vergoeding: soort volgt de oorspronkelijke vergoeding (belast → negatief loon; eindheffingsloon → negatief
     eindheffingsloon, vrije ruimte omhoog; gericht vrijgesteld → niets).
  6. Eigen bijdrage aan natura (auto, enz.) is nooit negatief loon (gaat via de bijtelling, niet onder 0 per kalenderjaar, FD §12.10).
- **Zekerheid:** `HOOG` voor de regels 3–6 en de iteratiemethode; `LAAG` voor de afrondingskeuze "kleinste bruto met netto ≥ doel"
  en de werkwijze bij netto-bonus; `ONBEKEND` voor bruteren bijzondere beloningen/eindheffing en voor KG:204:2022:8 (niet gelezen).
- **Bronnen:** HB26 r. 3279–3281, 3510–3578, 4944–4980, 9016–9030, 10448–10489, 11355–11389, 11540–11560, 18284–18286.
- **Instelling:** werkgever: loon-in/loon-over (bestaand, FD §6.2); per terugvordering de keuze uit punt 3.
- **Wijzigingen:** FD §8.6 (terugvordering als soort), §7 (bruteren en VCR-ondergrenzen), §14 (controles cumulatief ≥ 0);
  golden test HB26 §9.4.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-16"></a>
### SF-16 — Losse correctie over een vorig jaar: inhoud en termijnen

- **Vraag:** wanneer moet een correctie over een vorig jaar als losse correctie, wat zit erin, met welke specs, en
  binnen welke termijn?
- **Feit (letterlijk):**
  - GS27 §2.4.2 (r. 1121–1135): een losse correctie alleen als (1) de inhoudingsplicht is beëindigd en er geen
    uitnodiging meer openstaat, (2) incidentele aangifte artiesten- en beroepssportersregeling, (3) halfjaar- of
    jaaraangever, (4) "De inhoudingsplichtige is een reguliere inhoudingsplichtige, maar de correctie heeft
    betrekking op 2021, 2022, 2023, 2024, 2025 of 2026 (na het verstrijken van de laatste aangiftetermijn over 2026;
    vanaf 1 april 2027 is het niet meer mogelijk om een losse correctie over 2021 in te dienen)."
  - GS27 §2.4.3 (r. 1140–1162): "Voor de correcties gelden de Gegevensspecificaties, de Berichtspecificatie aangifte
    loonheffingen en het XSD-schema voor het jaar waarop de correctie betrekking heeft. Als er sprake is van
    correcties over meerdere tijdvakken in een verstreken jaar, moet de inhoudingsplichtige voor ieder jaar de
    correcties over alle tijdvakken van dat jaar bundelen in 1 los correctiebericht." "Het jaar 2021 is eind 2026
    verjaard … Technisch kan de Belastingdienst nog wel tot en met 31 maart 2027 correctieberichten over 2021
    verwerken." "Een los correctiebericht houdt in dat er geen aangifte wordt ingediend en ook hoeft de
    inhoudingsplichtige de afdracht niet zelf te berekenen. … In dit geval hoeft de inhoudingsplichtige geen saldo
    te berekenen ten opzichte van de vorige aangifte. De Belastingdienst zal dat in dit geval doen. … een
    naheffingsaanslag, vermindering of een teruggaaf".
  - HB26 §14.2.4 (r. 12785–12839): "In een losse correctie moeten in het collectieve deel altijd de collectieve
    gegevens van alle inkomsten­verhoudingen staan. Bij de werknemersgegevens hoeven alleen de gewijzigde
    inkomstenverhoudingen te staan." En: "Als u de fout of onvolledigheid zelf ontdekt, verzendt u de losse
    correctie binnen 8 weken nadat u dit hebt ontdekt. Als u van ons een correctieverzoek of een
    correctieverplichting hebt gekregen, staat hierin wanneer u uw correctie uiterlijk moet verzenden." Verder:
    doorwerking in latere aangiften door VCR ook corrigeren (r. 12828–12830).
  - HB26 §14.4 (r. 12960–12966): "dan gebruikt u daarvoor de aangifte- of administratiesoftware van het
    betreffende jaar … U moet dan ook bijvoorbeeld de tabellen, percentages en heffingskortingen van die jaren
    gebruiken."
  - HB26 §14.4.2 (r. 12989–13030): **zolang de aangiftetermijn van het laatste tijdvak van het vorige jaar nog niet
    voorbij is**, gaat een correctie over dat jaar **niet** als losse correctie maar met (een nieuwe volledige of
    aanvullende) aangifte over het **laatste tijdvak van dat jaar**, met correcties per te corrigeren tijdvak.
  - HB26 §14.5.1 (r. 13041–13066): belastingrente over een naheffing over een vorig jaar vanaf 1 januari van het
    volgende jaar; "Wij berekenen geen belastingrente als de naheffingsaanslag het gevolg is van een correctie die is
    gedaan binnen 3 maanden na het einde van het kalenderjaar"; teruggaafrente start 8 weken na ontvangst van een
    negatieve losse correctie, niet eerder dan 1 april.
  - HB26 §14.1.2 (r. 12603–12651): naheffingsaanslag of teruggaaf **in plaats van** correctieberichten alleen op
    **schriftelijk verzoek** en onder voorwaarden; "Het betreft een bedrag van ten hoogste € 15 per werknemer per
    kalenderjaar" is een **voorbeeld**, geen zelfstandige regel.
- **Besluit:**
  1. Correctie over jaar J−1, ontdekt in jaar J:
     - **vóór** de uiterste aangiftedatum van het laatste tijdvak van J−1 (december of 13e periode, uit
       `tijdvakken-<J−1>.csv`): opnieuw de **volledige aangifte over het laatste tijdvak van J−1** met
       correctieblokken per gecorrigeerd tijdvak (specs J−1). Het ontwerp §9.6 mist deze route.
     - **daarna:** **losse correctie** met GS, berichtspecificatie, XSD, tabellen, percentages en kortingen van
       J−1; **één bericht per jaar** met alle gecorrigeerde tijdvakken van dat jaar; collectief deel = nieuwe
       totalen van **alle** IKV's; werknemersdeel = alleen de gewijzigde IKV's; **geen saldo** berekenen (de
       Belastingdienst doet dat; het product toont wel een indicatief verschil, gelabeld als schatting).
  2. **Termijn:** 8 weken na ontdekking (melding in het meldingscentrum met datum). Bij een correctieverzoek of
     -verplichting: de datum uit de brief (invoerveld).
  3. **Verjaring:** in 2027 alleen 2021–2026; 2021 technisch tot en met 31-03-2027. Algemeen: jaar J−6 tot en met
     31 maart van jaar J, daarna geblokkeerd. Deze algemene regel is **afgeleid** van de 2027-tekst en de HB26-tekst
     over 2020 (r. 12968–12976): MIDDEL; de jaartallen per jaar komen uit de GS van dat jaar.
  4. **Rente:** melding "Corrigeer vóór 1 april om belastingrente te voorkomen" voor correcties over het vorige jaar.
  5. **Doorwerking VCR:** een correctie op tijdvak t herberekent alle latere tijdvakken van dat jaar en neemt die mee
     in hetzelfde losse bericht (GS27 §2.4.6; HB26 r. 12828).
  6. Naheffing/teruggaaf in plaats van correctie: geen productfunctie; het ontwerp §9.6 rij "≤ € 15" herschrijven
     als "kan alleen op schriftelijk verzoek onder voorwaarden (HB26 §14.1.2); het product corrigeert altijd via een
     bericht".
- **Zekerheid:** HOOG voor de gevallen, de specs van het jaar, de bundeling per jaar, de inhoud van het bericht, de
  8 weken, de 1-april-rente en de route via het laatste tijdvak; MIDDEL voor de algemene verjaringsregel.
- **Bronnen:** GS27 §2.4.1–2.4.6 (r. 1097–1214); HB26 §14.1.2, §14.2.4, §14.4, §14.4.2, §14.5.1. Het ontwerp noemt
  "Wet LB art. 28a": **niet geverifieerd** in deze batch; niet als grondslag opnemen tot het artikel is nagelezen.
- **Instelling:** geen.
- **Wijzigingen:** ontwerp §9.4 en §9.6: route "vorig jaar, termijn laatste tijdvak nog open" toevoegen; losse
  correctie: één bericht per jaar, geen saldo, collectief deel volledig; "Wet LB art. 28a" vervangen door HB26
  §14.2.4 tot het wetsartikel is gecontroleerd; melding 8 weken en 1 april; blokkade na verjaring; tests: twee
  correcties over 2027 in één bericht; correctie in januari 2028 gaat via de decemberaangifte 2027.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-17"></a>
### SF-17 — Transitievergoeding en aanzegvergoeding: loonbegrip, Zvw, IKV code 62

- **Vraag:** hoe wordt het bedrag bepaald (Besluit loonbegrip), en hoe worden beide vergoedingen fiscaal en in de
  aangifte behandeld?
- **Feit (letterlijk):**
  - **Besluit loonbegrip vergoeding aanzegtermijn en transitievergoeding** (Stb. 2014, 538; titel letterlijk; het
    ontwerp noemt het "Besluit loonbegrip vergoedingen"). Art. 2 lid 1 (oorspronkelijke tekst): "het bruto uurloon
    vermenigvuldigd met de overeengekomen arbeidsduur per maand, of, indien geen of een wisselende arbeidsduur is
    overeengekomen, het bruto uurloon vermenigvuldigd met het gemiddelde aantal gewerkte uren per maand: a. in de
    twaalf maanden voorafgaand aan het moment waarop de arbeidsovereenkomst eindigt; of b. … gedurende de duur van
    de arbeidsovereenkomst." Lid 2: provisie of resultaatafhankelijk loon over de 12 maanden, gedeeld door twaalf.
    Art. 3 lid 1 (transitievergoeding): vermeerderd met "a. de vakantiebijslag en de vaste eindejaarsuitkering waar
    de werknemer binnen twaalf maanden aanspraak op zou hebben bij voortzetting van de arbeidsovereenkomst, gedeeld
    door twaalf; b. de overeengekomen vaste looncomponenten verschuldigd in de twaalf maanden voorafgaand aan het
    moment waarop de arbeidsovereenkomst eindigt, gedeeld door twaalf; c. de overeengekomen variabele looncomponenten
    verschuldigd in de drie kalenderjaren voorafgaande aan het jaar waarin de arbeidsovereenkomst eindigt, gedeeld
    door zesendertig." Lid 2: naar rato bij kortere duur. Welke componenten "vast" of "variabel" zijn, staat in de
    **Regeling looncomponenten en arbeidsduur** (BWBR0035984; niet gelezen).
  - Geconsolideerde tekst BWBR0035998 (geldend vanaf 01-07-2020, samenvattende ophaaltool): nieuw art. 4: bij een
    arbeidsovereenkomst "korter … dan een maand" geldt in afwijking van art. 2 en 3 het totale bruto loon en de
    looncomponenten van art. 3 lid 1 over de duur van de overeenkomst. Art. 1 a: vergoeding op grond van art. 668
    lid 3 **of** art. 673 BW 7.
  - **Loon uit vroegere dienstbetrekking.** HB26 §4.7.1 (r. 3473–3475): "Geeft u uw werknemer bij ontslag een
    ontslagvergoeding? Dan is dit loon uit vroegere dienstbetrekking". HB26 §17.2.6 (r. 13563–13566): "Als u uw
    werknemer bij ontslag een transitie- of andere ontslagvergoeding betaalt, is dit loon uit vroegere
    dienstbetrekking. U past hierop de groene tabel voor bijzondere beloningen toe. Ook moet u de werkgeversheffing
    Zvw betalen". HB26 §9.3.1 Let op 1 (r. 9093–9097): de groene tabel kan ook gelden "als de dienstbetrekking nog
    niet is beëindigd … Bijvoorbeeld bij een ontslaguitkering of transitievergoeding die u uitbetaalt vóór het einde
    van de dienstbetrekking." HB26 §9.3.6 (r. 9911): tabel bijzondere beloningen voor "gratificaties, tantièmes,
    transitievergoedingen of andere schadeloosstellingen".
  - **Geen premies werknemersverzekeringen.** HB26 §7.7.2 (r. 8074–8081): premies over betalingen na einde alleen
    als "De nabetaling is loon uit tegenwoordige dienstbetrekking. … Het gaat hier niet om ontslagvergoedingen of
    transitievergoedingen. Die vallen onder loon uit vroegere dienstbetrekking." GS27 2338/2339 (r. 6058–6060,
    5545–5548): bij SrtIV 62 moeten de aanwas AWf uitkering en Aof uitkering € 0 zijn.
  - **Zvw.** HB26 §8.2.1 (r. 8507–8508): werkgeversheffing ook op "het loon uit vroegere dienstbetrekking dat u
    betaalt tot en met het einde van de maand waarin de werknemer de AOW‑leeftijd bereikt"; §8.2.2 (r. 8525–8527):
    daarna bijdrage Zvw (inhouding).
  - **Eigen IKV en code 62.** GS27 r. 445–457: "moet de werkgever het loon dat belast wordt volgens de groene tabel
    in een andere inkomsten­verhouding (ander NumIV) verwerken … Dit komt onder meer voor als er bij het beëindigen
    van de dienstbetrekking een ontslaguitkering (groene tabel) wordt uitbetaald. … zowel bij samenloop … als wanneer
    de ontslaguitkering in een later aangiftetijdvak wordt uitbetaald. Voor de ontslaguitkering wordt bij ‘Code soort
    inkomstenverhouding / inkomenscode’ (SrtIV) code 62 (Ontslagvergoeding / transitievergoeding) ingevuld." HB26
    §29.12 code 62 (r. 24900–24903): "Het betreft de ontslag- of transitievergoedingen betaald in verband met het
    beëindigen van de dienstbetrekking. Ook de aanzegvergoeding in verband met het niet (tijdig) aanzeggen van het
    einde van een tijdelijke arbeidsovereenkomst valt hier onder."
  - Codes in de 62-IKV: aard alleen "als er een code aard arbeidsverhouding van toepassing is" (HB26 r. 24966–24967);
    contractindicaties mogen (2221–2223 sluiten 62 niet uit) maar zijn niet verplicht (2213 geldt alleen 11, 13, 15);
    code cao mag (2220 noemt 62), is niet verplicht (2026 alleen 11, 13, 15, 17). De **verzekeringsindicaties** WW/ZW/WAO
    voor een 62-IKV staan **niet** in GS27 (1823–1825 noemen 62 niet); GS27 r. 458–462 verwijst naar het document
    "Samenloop (gelijktijdig en opvolgend) van ‘groen’ en ‘wit’ loon, splitsing van de inkomstenverhouding,
    coderingen", alleen na inloggen op odb.belastingdienst.nl: **niet gelezen**.
  - RVU en excessieve vertrekvergoeding: HB26 §4.7.1 (r. 3477–3485): pseudo-eindheffing mogelijk; vooraf een
    beschikking te vragen.
- **Besluit:**
  1. **Bedrag (civiel):** calculator volgens art. 2–4 van het besluit (geconsolideerd): basis bruto uurloon ×
     overeengekomen uren per maand (of gemiddelde gewerkte uren over 12 maanden / de duur); + 1/12 vakantiebijslag
     en vaste eindejaarsuitkering; + vaste componenten 12 mnd / 12; + variabele componenten 3 kalenderjaren / 36;
     naar rato bij kortere duur; contract < 1 maand: totaal over de duur. Welke componenten vast of variabel zijn:
     vlag per component, standaard uit de **Regeling looncomponenten en arbeidsduur** (nog te lezen → tot dan
     `TE VALIDEREN`). Uitkomst blijft `TE VALIDEREN`; recht op de vergoeding beslist de gebruiker (ontwerp §11.4).
     De **aanzegvergoeding** gebruikt alleen art. 2 (zonder de verhoging van art. 3).
  2. **Fiscaal (beide vergoedingen):** loon uit vroegere dienstbetrekking; **eigen IKV** met **SrtIV 62**, ook als
     het samen met het laatste loon of vóór het einde wordt betaald; tabelcode **020** (groen, uitsluitend bijzondere
     beloningen; afgeleid uit GS27 r. 4772–4782); **geen premies werknemersverzekeringen** (aanwas AWf/Aof/Whk 0);
     **Zvw: K** (werkgeversheffing) als betaald t/m de maand waarin de AOW-leeftijd wordt bereikt, daarna **M**
     (inhouding).
  3. Codes in de 62-IKV: aard en contractindicaties **niet** aanleveren (mag, hoeft niet; minste kans op
     terugkoppeling), cao niet aanleveren; verzekeringsindicaties: **`ONBEKEND`** — het product blokkeert het
     definitief maken van een 62-IKV tot SAL-006 het ODB-document "Samenloop … coderingen" heeft gelezen (taak voor de
     operator: inloggen op ODB). Tot dan: geen standaardwaarde. **Vervangen op 20-10-2026 door SF-17b (§13.6)** op
     verzoek van de operator: de indicaties krijgen een afgeleide standaard die de gebruiker kan overschrijven; de
     blokkade vervalt.
  4. RVU-toets en excessieve vertrekvergoeding: vraag in de uitdienstflow; bij "ja" of "weet ik niet": blokkerend
     "neem contact op met een adviseur" (P1).
- **Zekerheid:** HOOG voor loon uit vroegere dienstbetrekking, groene tabel bijzondere beloningen, werkgeversheffing
  Zvw, geen premies WV, eigen IKV en code 62 (transitievergoeding) en code 62 voor de aanzegvergoeding (HB26
  r. 24902–24903); MIDDEL voor de aanzegvergoeding als loon uit vroegere dienstbetrekking (afgeleid uit code 62;
  niet letterlijk gevonden), voor tabelcode 020 en voor de geconsolideerde art. 4; ONBEKEND voor de
  verzekeringsindicaties en voor de indeling vast/variabel (Regeling niet gelezen).
- **Bronnen:** STB-2014-538 art. 1–3, 6; BWBR0035998 (art. 4); HB26 §4.7.1, §7.7.2, §8.2.1–8.2.2, §9.3.1, §9.3.6,
  §17.2.6, §29.12, §29.13; GS27 r. 445–462, 2218, 2220–2223, 2338, 2339.
- **Instelling:** vlag per looncomponent "vaste looncomponent" / "variabele looncomponent" voor de calculator
  (standaard volgens de Regeling, `TE VALIDEREN`).
- **Wijzigingen:** ontwerp §11.4: naam van het besluit corrigeren; art. 4 (contract < 1 maand) toevoegen;
  aanzegvergoeding zonder art. 3; tabelcode 020; Zvw K/M rond AOW; verzekeringsindicaties `ONBEKEND` met blokkade;
  §20.3 aanvullen met "coderingen 62-IKV (ODB-document)" en "Regeling looncomponenten en arbeidsduur". Tests:
  transitievergoeding samen met laatste loon → twee IKV's (15 wit, 62 groen), geen premies in IKV 62,
  werkgeversheffing Zvw wel.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-18"></a>
### SF-18 — UWV-uitkeringen via de werkgever en de samenvoegbepaling 2027

- **Vraag:** welke rubrieken, welke IKV-opzet en welke rekenmethode gelden voor een Wazo- of ZW-uitkering die de
  werkgever doorbetaalt, en wat verandert per 2027?
- **Feit (letterlijk):**
  - **De wijziging zelf.** Stcrt. 2026, 25913, art. I onderdeel B: "In artikel 9.4, eerste lid, vervalt ‘uit een
    dienstbetrekking of vroegere dienstbetrekking’." Art. III lid 1: "Deze regeling treedt in werking met ingang van
    1 januari 2027." Toelichting: socialezekerheidsuitkeringen via de werkgever tellen "vanaf 1 januari 2027 niet
    meer [mee] als loon voor de arbeidskorting"; "De samenvoegbepaling regelt na de wijziging alleen nog dat de
    betreffende loonbestanddelen … bij elkaar opgeteld moeten worden". Voetnoot 4: socialezekerheidsuitkeringen die
    op grond van **art. 22a lid 3 Wet LB 1964** als loon uit tegenwoordige arbeid gelden, "vallen per definitie niet
    onder de samenvoegbepaling".
  - **Welke uitkeringen.** NB27 r. 28–39: loon uit vroegere dienstbetrekking zijn "WAO-uitkering, WAZ-uitkering,
    Wajong-uitkering, IVA- en WGA-uitkeringen (WIA-uitkeringen), Ziektewetuitkering, behalve als die voortkomt uit een
    huidig dienstverband bij u, Wamil-uitkering, BNO-uitkering, WTV-uitkering, toeslag op grond van de Toeslagenwet".
    **Wazo staat er niet in.** HB26 §9.3.2 (r. 9279–9287): witte tabel voor "WAZO-uitkeringen die de werkgever ontvangt
    via een werkgeversbetaling en aan de werknemer doorbetaalt", "een aanvulling van de werkgever op een WAZO-uitkering,
    zolang de dienstbetrekking … nog niet is beëindigd" en "ZW-uitkeringen indien de dienstbetrekking van de werknemer,
    waarin de ZW-uitkering is ontstaan, nog niet is beëindigd". (WW staat niet in de NB27-lijst; HB26 r. 9302–9307
    noemt WW wel bij samenloop met wit loon: zie ONBEKEND hieronder.)
  - **Rekenmethode vanaf 2027.** NB27 r. 138–170: "U moet nog steeds alles samentellen, maar mag daarbij geen
    arbeidskorting berekenen over het uitkeringsdeel." Stap 1: inhouding op het totaal met de **groene** tabel;
    stap 2: verrekende arbeidskorting op het loon uit tegenwoordige dienstbetrekking met de **witte** tabel; stap 3:
    stap 1 − stap 2; stap 4: "moet u die beide lonen verwerken in 2 IKV’s": IKV1 met "de code van het loon, veelal code
    15" en de rubriek ‘Verstrekte aanvulling op uitkering werknemersverzekering’; IKV2 "code 40 voor de WGA-uitkering".
    Inhouding verdelen naar keuze (bijv. evenredig), "niet zo verdelen dat dat in 1 van de 2 IKV’s en in geen enkele
    aangifte, cumulatief tot een negatief bedrag leidt"; "Het bedrag aan verrekende arbeidskorting verdeelt u niet.
    Dat bedrag vermeldt u alleen in IKV1". Geen overgangsrecht (r. 77–78). Werknemers informeren (r. 197–203).
  - **Rubrieken premies.** HB26 §7.2 (r. 6349–6367): AWf **laag** voor uitkeringen werknemersverzekeringen via
    werkgeversbetaling, **WAZO-uitkeringen** en Toeslagenwet; "Let op 4 … bent u de hoge Aof-premie verschuldigd";
    "Let op 5 … geeft u het premieloon en de AWf-premie op in de rubrieken voor AWf uitkering". HB26 §7.5 (r. 7576–7591):
    hoge Aof voor uitkeringen WAO/WIA/ZW/WW en "WAZO-uitkeringen"; "Let op 3 … in de rubrieken voor Aof uitkering".
    HB26 §9.6.2 vb. 2 (r. 10715–10733): Wazo € 2.000 in **één** IKV met het loon: aanwas AWf uitkering, Aof uitkering;
    aanvulling: AWf hoog/laag en Aof volgens werkgever. GS27 (r. 5560–5572, 6075–6083): "mag de werkgever in het jaar
    waarover deze gegevensspecificaties gaan, nog loon en uitkering opgeven in 1 inkomstenverhouding, als op het loon
    en de uitkering een loonbelastingtabel met dezelfde kleur (dus beide wit of beide groen) van toepassing is. … De
    werkgever mag ook loon en uitkering in aparte inkomstenverhoudingen opgeven, bijvoorbeeld aIs de software … is
    ingericht conform het Besluit IKV (dat nog niet is ingegaan)."
  - **SrtIV bij Wazo.** HB26 §29.12 code 31 (r. 24812–24818): code 31 voor WAZO via werkgeversbetaling "alleen als u die
    in een aparte inkomstenverhouding opgeeft. Als u de WAZO-uitkering opgeeft in dezelfde inkomstenverhouding als die
    van het reguliere loon … gebruikt u de code van het reguliere loon voor het totaal". GS27 r. 422–424: ZW-uitkering
    "tegelijk met het loon uit tegenwoordige dienstbetrekking" is **geen** reden voor een nieuwe IKV. GS27 2201: SrtIV
    31, 32, 33, 38, 39, 40, 46 → AWf laag-toets niet van toepassing.
  - **Code incidentele inkomstenvermindering.** HB26 §29.7 Let op 2 (r. 24304–24305): bij WAZO zwangerschaps- en
    bevallingsverlof mag u K en O niet gebruiken.
  - **Instantiebetaling** (HB26 §9.6.2, r. 10766–10810): geen premies werknemersverzekeringen over de uitkering (UWV
    doet dat), wel werkgeversheffing Zvw en LB/PH over het totaal; instantiebetaling en aanvulling in verschillende IKV's.
- **Besluit:**
  1. **Wazo (zwangerschaps- en bevallingsverlof) via werkgeversbetaling:** **valt niet** onder de gewijzigde
     samenvoegbepaling (niet in NB27-lijst; witte tabel volgens HB26 §9.3.2; Stcrt-voetnoot 4). Dus: **witte tabel**
     over loon + aanvulling + uitkering samen, **met** arbeidskorting; mag in **één IKV** (code van het loon, meestal
     15) of in een aparte IKV met SrtIV 31. Productkeuze: **één IKV** (eenvoudiger, geen verdeling van inhouding).
     Rubrieken: uitkeringsdeel in AWf uitkering (laag) en Aof uitkering (hoog); aanvulling in ‘Verstrekte aanvulling
     op uitkering werknemersverzekering’ en in het reguliere loon (AWf laag/hoog volgens contract).
  2. **ZW via werkgeversbetaling, ontstaan in het lopende dienstverband:** idem als Wazo (wit, één IKV, rubrieken
     uitkering), niet onder de wijziging.
  3. **WAO/WIA (IVA, WGA), Wajong, WAZ, ZW na einde dienstverband, Toeslagenwet via de werkgever, samen met loon:**
     vanaf 2027 **twee IKV's**: IKV1 loon (SrtIV 15, wit, arbeidskorting alleen hier); IKV2 uitkering (SrtIV 32, 37,
     36, 38, 39, 40, 31 of 46 naar soort; groen). Rekenmethode NB27 stap 1–3; inhouding evenredig verdelen (standaard),
     cumulatief nooit negatief per IKV. Tabelcode IKV1 wit (GS27 2505: verrekende arbeidskorting > 0 → 2e cijfer 1),
     IKV2 groen (afgeleid). Melding aan de werknemer bij de eerste verloning in 2027 (NB27 r. 197–203).
  4. **WW via de werkgever samen met loon:** `ONBEKEND` of NB27-methode geldt (WW staat niet in de NB27-lijst, wel in
     HB26 §9.3.2 bij samenloop met wit loon). Blokkeren ("neem contact op met een adviseur") tot het HB27 er is.
  5. **Instantiebetaling:** niet in P1 (blokkeren met uitleg).
  6. **P0:** alle uitkeringen via de werkgever blijven blokkerend (ontwerp §2.4).
- **Zekerheid:** HOOG voor de tekst van de wijziging, de lijst in NB27, de rekenstappen, de twee-IKV-eis bij wit + groen,
  de Wazo-witte tabel (HB26 2026) en de rubrieken AWf/Aof uitkering; MIDDEL voor "Wazo en ZW-uit-huidig-dienstverband
  vallen in 2027 buiten de wijziging" (afgeleid uit NB27-lijst + Stcrt-voetnoot 4; art. 22a lid 3 Wet LB niet
  nagelezen); MIDDEL voor de tabelcodes; ONBEKEND voor WW.
- **Bronnen:** STCRT-25913 art. I B, III, toelichting §2.2; NB27 r. 25–203; HB26 §4.4.3, §7.2, §7.5, §9.3.2–9.3.3, §9.6,
  §9.6.2, §29.7, §29.12, §29.29; GS27 r. 422–424, 433–457, 2201, 2505, 5560–5590, 6075–6090.
- **Instelling:** "Verdeling inhouding over IKV's" (standaard evenredig aan het loon; alternatief: alles in IKV2),
  met de harde regel "cumulatief niet negatief".
- **Wijzigingen:** ontwerp §12.12: de regel "Uitkering en loon in **twee IKV's** … voor alle uitkeringen" is **te
  ruim**: beperken tot de NB27-lijst; Wazo en ZW-uit-lopend-dienstverband blijven wit met arbeidskorting; WW
  `ONBEKEND`; §20.3 "Aangiftecodes voor Wazo-verlof" kan grotendeels vervallen (HB26 §29.12 code 31, §7.2, §7.5 geven
  ze), alleen de Code incidentele inkomstenvermindering bij Wazo blijft nakijken. Tests: voorbeeld NB27 (WGA € 2.000 +
  loon € 1.000) → inhouding = groen(3.000) − wit-AK(1.000) met de 2027-tabellen; Wazo € 2.000 + aanvulling € 500 in
  één IKV volgens HB26 vb. 2.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-19"></a>
### SF-19 — Fictief loon DGA: wie draagt de heffing, boeking, aangiftetijdvak, grens € 5.000

- **Vraag:** wie draagt de loonheffing over fictief loon (verhaal op de DGA of kosten van de BV, en is niet-verhalen
  extra loon), hoe wordt het geboekt, in welk aangiftetijdvak, en hoe werkt de grens van € 5.000?
- **Feit (letterlijk):**
  - HB26 §18.1 (r. 13743–13752): "Als de aanmerkelijkbelanghouder wel loon geniet, maar minder dan het gebruikelijke
    loon, moet u (de inhoudingsplichtige) het verschil als loon in uw administratie verwerken en daarover
    loonheffingen berekenen. Dat verschil is het zogenoemde fictieve loon: u betaalt het niet werkelijk uit. Het
    genietingsmoment van dit fictieve loon is het eind van het kalenderjaar of het moment waarop de dienstbetrekking
    eindigt indien dit in de loop van het kalenderjaar is. Als de aanmerkelijkbelanghouder helemaal geen loon geniet,
    behandelt u het gebruikelijke loon volledig als fictief loon."
  - HB26 §18.1 (r. 13754–13760): "Krijgt een aanmerkelijkbelanghouder geen loon voor zijn werkzaamheden en is zijn
    gebruikelijk loon niet hoger dan € 5.000? Dan hoeft u aan het eind van het jaar geen fictief loon in aanmerking te
    nemen. Betaalt u wel loon – ook al is dat lager dan € 5.000 – dan moet u hierover wel loonheffingen betalen. De grens
    van € 5.000 wordt niet per onderneming getoetst, maar geldt voor alle werkzaamheden van de
    aanmerkelijkbelanghouder."
  - HB26 §5.1.7 (r. 4606–4627): "Het fiscale genietingsmoment van het fictieve loon is 31 december. Het fictieve loon
    wordt genoten over een loontijdvak van een jaar." Niet-DGA-aanmerkelijkbelanghouder: "Zijn fictieve loon is dan
    premieplichtig loon voor de werknemers­verzekeringen. De inhoudingsplichtige moet dan ook de werkgeversheffing Zvw
    betalen. Voor de aanmerkelijkbelanghouder die niet verplicht verzekerd is voor de werknemers­verzekeringen, houdt u
    alleen de bijdrage Zvw in." HB26 r. 4366–4370: bij fictief loon in december "staat het tijdvakkarakter voorop"
    (tabel bijzondere beloningen, maar wel tijdvakloon).
  - HB26 §9.2 (r. 8908–8909): "U verwerkt het loon en de loonheffingen in de aangifte over het tijdvak waarin het
    genietingsmoment valt."
  - **Wie draagt de heffing:** voor fictief loon zelf staat het **niet** in HB26 (gezocht op "fictief loon",
    "verhalen", "verhaal"). Wel de algemene regel bij loon zonder geld: HB26 §23.3.8 (r. 20819–20834): "U mag de
    loonbelasting/premie volksverzekeringen en bijdrage Zvw, als u die inhoudt, verhalen op uw werknemer (maar niet de
    premies werknemersverzekeringen en de werkgeversheffing Zvw). … U verhaalt dit bedrag pas in een later loontijdvak.
    U geeft uw werknemer dan een lening … Het rentevoordeel over deze lening is loon … U verhaalt dit bedrag niet meer op
    uw werknemer. Het bedrag is nettoloon van uw werknemer. U moet dit voordeel omrekenen naar een brutoloon (zie
    paragraaf 9.4)." Gelijk: HB26 §17.2.1 (r. 13524–13539) bij een auto van de zaak zonder loon in geld.
- **Besluit:**
  1. **Aangiftetijdvak:** het tijdvak waarin **31 december** valt (maand december of de 13e 4-wekenperiode, die altijd op
     31 december eindigt, HB26 §13.1), of het tijdvak waarin de **einddatum dienstbetrekking** valt. Eigen verloning van
     soort `extra`, loontijdvak = jaar (ontwerp §12.9 klopt).
  2. **Heffing:** loonbelasting/premie volksverzekeringen; bij de niet-verzekerde DGA (SrtIV 17) **bijdrage Zvw
     (inhouding, code M)** en geen premies werknemersverzekeringen; bij een verzekerde aanmerkelijkbelanghouder
     (SrtIV 13) ook premies werknemersverzekeringen en werkgeversheffing Zvw (K).
  3. **Wie draagt het:** de ingehouden heffingen (LB/PH en bijdrage Zvw) zijn van de DGA; de BV **verhaalt** ze. Premies
     WV en werkgeversheffing Zvw zijn altijd werkgeverslasten en worden **niet** verhaald. Het product vraagt bij het
     maken van de fictief-loonverloning: "Verhalen op de DGA via de rekening-courant (standaard) / later verhalen /
     niet verhalen". **Niet verhalen** → het niet-verhaalde bedrag is nettoloon en moet worden **gebruteerd** (HB26
     §9.4); tot de bruteerfunctie bestaat (P1, ontwerp §12.11) blokkeert die keuze. **Later verhalen** → melding dat het
     rentevoordeel loon kan zijn (HB26 §23.3.8); geen automatische berekening in v1.
  4. **Boeking (VOORSTEL, productkeuze):** debet R/C DGA (vordering), credit 2200/2210 voor de ingehouden heffingen;
     werkgeverslasten (indien van toepassing) debet 5010/5012, credit 2200/2210. Het fictieve loon zelf wordt **niet**
     als kosten of schuld geboekt: er is geen betaling en geen loonverplichting. Zonder rekening R/C DGA blokkeert de
     functie (ontwerp §12.9). Of het fictieve loon voor de vennootschapsbelasting of de jaarrekening iets betekent:
     `ONBEKEND` (geen bron onderzocht; buiten loonheffingen).
  5. **Grens € 5.000:** geen fictief loon als (a) de DGA in het jaar **geen** loon voor zijn werkzaamheden kreeg **en**
     (b) het gebruikelijk loon over **alle** werkzaamheden niet hoger is dan € 5.000. Is er wel loon betaald (ook
     < € 5.000), dan gelden de gewone regels (en is het verschil tot het gebruikelijk loon fictief loon). Parameter met
     `geldig_van` (bedrag 2027 `ONBEKEND` tot HB27/CB27; 2026: € 5.000 HOOG). De toets "alle werkzaamheden" is een
     verklaring van de gebruiker (vinkje met datum, auditlog).
- **Zekerheid:** HOOG voor genietingsmoment, aangiftetijdvak, loontijdvak jaar, Zvw-behandeling en de grens van € 5.000
  (2026); MIDDEL voor verhaal en bruteren (algemene HB26-regel bij loon zonder geld, niet specifiek voor fictief loon
  gevonden); LAAG voor de boeking (productkeuze); ONBEKEND voor de Vpb/jaarrekening en het bedrag 2027.
- **Bronnen:** HB26 §5.1.7, §9.2, §9.2.1, §13.1, §17.2.1, §18.1, §18.1.1, §23.3.8, §8.2.2.
- **Instelling:** per administratie "Heffing over fictief loon verhalen op de DGA" (standaard: ja, via R/C DGA);
  parameter "drempel fictief loon zonder loon" per jaar.
- **Wijzigingen:** ontwerp §12.9: verhaalkeuze toevoegen (met bruteren bij niet-verhalen, P1-blokkade), werkgeverslasten
  nooit verhalen, aangiftetijdvak ook voor 4-wekenaangevers (13e periode), toelichting grens € 5.000 ("geen loon" en
  "alle werkzaamheden"); §20.3: drempel 2027 en Vpb-behandeling als `ONBEKEND`. Tests: DGA zonder loon, gebruikelijk
  loon € 4.000 → geen fictief loon; DGA met € 1.000 loon en gebruikelijk loon € 58.000 → fictief loon € 57.000 op
  31 december in de decemberaangifte, bijdrage Zvw ingehouden, boeking op R/C DGA; einddatum 30 juni → fictief loon pro
  rata (bedrag `TE VALIDEREN`: HB26 noemt geen pro-rataregel) in de aangifte over juni.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1); de operator kan overrulen. Onderdelen met zekerheid `ONBEKEND` blijven `ONBEKEND`; rapportstatus `REPORTED` tot gebouwd.
<a id="sf-20"></a>
### SF-20 — Welke afrondingen schrijven RV en HB per stap voor, en is een afwijking van I2 nodig?

- **Vraag:** voorbehoud bij SB-2: welke afronding geldt per stap, en kan de kern I2 ("HALF_UP per regel, nooit op
  totalen") volgen, bijvoorbeeld door de officiële tabellen op te zoeken in plaats van de formule te rekenen?
- **Feit — volledige lijst (letterlijk):**

  | # | Stap | Voorschrift | Bron |
  |---|---|---|---|
  | 1 | Jaarloon L ≤ Lmax | "(tvl * F) / Lv naar beneden afrondt op 0 decimalen … L naar beneden … op een veelvoud van Lv" | RV26 r. 295–298; r. 213–214 |
  | 2 | Jaarloon L > Lmax | "L rekenkundig afrondt op 5 decimalen" | RV26 r. 304–306 |
  | 3 | c (schijventarief) | "U rondt c altijd naar beneden af op hele euro's" | RV26 r. 330 |
  | 4 | AHK, OUK | "(jaarbedrag) naar boven afrondt op hele euro's" | RV26 r. 395, 451 |
  | 5 | ARK deelproducten / ARK | "rekenkundig afrondt op 5 decimalen" / "naar boven afrondt op hele euro's" | RV26 r. 516–521 |
  | 6 | X1 (L ≤ Lmax) | "X1 naar beneden afrondt op hele euro's" | RV26 r. 599 |
  | 7 | X | "naar beneden … op hele euro's als L ≤ Lmax"; "rekenkundig … 5 decimalen als L > Lmax" | RV26 r. 577–578 |
  | 8 | Systematiek 2 boven Lmax | Y en Xboven rekenkundig 5 dec.; {…} naar beneden hele euro's; [{…}/F] rekenkundig 2 dec.; [(L−Lmax)/F] rekenkundig 5 dec.; {…·bmax/100} naar beneden 2 dec. | RV26 r. 642–661 |
  | 9 | Systematiek 1 / handmatig boven tabel | "xboven naar beneden afrondt op 2 decimalen"; HB: "rondt dit naar beneden af op eurocenten" | RV26 r. 630–634; HB26 r. 9243–9244 |
  | 10 | x, ahk, ouk, aok, ark per tijdvak | "rekenkundig op 2 decimalen" | RV26 r. 249, 674–678 |
  | 11 | Tabelloon ℓ | "naar boven op 2 decimalen" | RV26 r. 679, 707–708 |
  | 12 | Tabel opzoeken | tussen 2 bedragen "neemt u het lagere bedrag" | HB26 r. 9227–9228, 10044–10046 |
  | 13 | Afwijking formule/tabel | "De tijdvaktabellen zijn leidend"; € 0,01 bij maximumtabelloon toegestaan | RV26 r. 692–716; r. 211 "de tabellen bindend" |
  | 14 | Jonggehandicaptenkorting | RV: "rekenkundig af te ronden op 2 decimalen"; HB: "U rondt de bedragen naar boven af op 2 decimalen" (strijdig) | RV26 r. 889–891, 951; HB26 r. 9216–9217; RV27x: 2027 "rekenkundig", 2022 "naar boven" |
  | 15 | Herleiding (substitutiewaarden) | jaarbedragen hele euro's in voordeel werknemer; percentages rekenkundig 3 dec.; factoren rekenkundig 5 dec. | RV26 r. 1257–1260, 1305–1359 |
  | 16 | Tijdvakmaxima premieloon | "naar beneden afgerond op 2 decimalen" | HB26 r. 4811–4812 |
  | 17 | Premies, bijdrage Zvw | 2 decimalen; mag in voordeel premieplichtige; samenloop rekenkundig | HB26 r. 4746–4748, 5460 |
  | 18 | Premies bij dagtijdvakken | methode 1 "per dag vroegtijdig … afgerond" of methode 2, beide toegestaan | HB26 r. 5412–5426 |
  | 19 | Bijzondere beloningen | geen regel; werknemersgegevens 2 dec. | HB26 r. 12006 (SF-3) |
  | 20 | Werknemersgegevens aangifte | 2 decimalen, "in het voordeel van u of uw werknemer" | HB26 r. 12006–12007 |
  | 21 | **Collectieve aangifte (totalen)** | "Het totaalbedrag rondt u af op hele euro's … mag … afronden in uw voordeel"; GS: "eerst alle onafgeronde werknemersbedragen … Vervolgens rondt u dit bedrag af", "afgerond (of afgekapt)"; marge € 1 | HB26 r. 12009–12015; GS27 r. 1884–1899, 1276–1277 |
  | 22 | Contracturen | "rekenkundig af op twee decimalen" | HB26 r. 24708–24709 |
  | 23 | AWf-herziening | uren rekenkundig; gemiddelde arbeidsomvang "naar boven op hele uren"; percentage "naar beneden" op heel procent | HB26 r. 6544, 6575, 6685, 6712 |
  | 24 | Privégebruik auto | tijdsevenredig deel "rekenkundig" | HB26 r. 1200–1202 |
  | 25 | Verdeling LB over IKV's | "We hebben bij deze verdeling rekenkundig afgerond" | NB27 r. 129–131 |
  | 26 | WML vast maandloon | "Tussendoor afronden … wordt afgeraden" | RO-WML24 |
  | 27 | Maximumpremieloon jaar | wettelijk naar beneden op hele euro's | W-WFSV art. 18 lid 4 |

- **Analyse.** Stappen 1–11, 14–16, 21, 23 en 27 wijken af van I2 (naar beneden, naar boven, veelvoud, 3 of 5 decimalen,
  of afronding van een **totaal**). De wet laat de tabellen leidend zijn (W-WLB art. 25 lid 2: "Bij het opstellen van
  deze tabellen kunnen loonklassen en afrondingen worden aangebracht"; RV26 r. 693).

  | Optie | Wat | Voordelen | Nadelen |
  |---|---|---|---|
  | A. Formule RV h2 | Kern rekent met de voorgeschreven afrondingen | Compact (alleen parameters); werkt voor alle tijdvakken, herleidingssituaties en woonlanden via substitutiewaarden; zelfde aanpak als marktpakketten (RV is daarvoor gemaakt, HB26 r. 9057–9062) | Vraagt uitzondering op I2 voor stappen 1–11; risico op afwijking van de bindende tabel |
  | B. Officiële tabellen opzoeken | csv uit LHT27 meeleveren; kern zoekt op | Geen eigen afronding in de LB-stappen 1–11; uitkomst is per definitie de bindende tabel | 569 bestanden, 87 MB (alleen NL standaard ± 2,5 MB); per jaar en versie opnieuw; bij een loon boven de tabel blijft stap 9 (naar beneden) nodig; herleiding (dag/week-combinaties, ×n) en JGK blijven eigen rekenwerk; tabellen en parameters komen pas half december definitief (zelfde risico als A) |
  | C. A + tabel als testorakel | Formule in de kern; de officiële tabellen per (jaar, versie) volledig als test | Compact én aantoonbaar gelijk aan de bindende tabel; vangt elke formule- of parameterfout | Uitzondering op I2 nodig; tabellen nodig in de testomgeving |

  **Ook met optie B blijft een afwijking van I2 nodig** voor stap 9 (boven het hoogste tabelloon), 16/27 (komen als
  parameter, geen eigen rekenwerk), 21 (collectieve totalen op hele euro's, verplicht door GS27) en 23 (AWf-herziening).
  Een afwijking is dus niet te vermijden; de vraag is alleen hoe groot.
- **Besluit (aanbeveling aan de operator):** **optie C.** De kern rekent volgens RV van het jaar met de voorgeschreven
  afrondingen; per (jaar, versie) vergelijkt een verplichte test de uitkomst over het **volledige** bereik van elke
  officiële tabel uit LHT (tijdvak × kleur × kolom, en de tabellen bijzondere beloningen voor de percentage-opzoeking).
  Afwijking 0 tot en met Lmax/F; maximaal € 0,01 erboven (RV26 r. 713–716). Een verschil blokkeert de release van die
  parameterversie. Waar een bron een keuze laat, kiest het product één vaste variant: rekenkundig (stap 17, 19, 20, 25),
  methode 2 (stap 18), RV boven HB bij strijd (stap 14: rekenkundig, want RV is het rekenvoorschrift en RV27x
  bevestigt dit voor 2027; voor 2026 geven beide hetzelfde bij jonger dan AOW, maar bij AOW+ per week verschilt het:
  € 462 / 52 = 8,8846 → rekenkundig € 8,88, naar boven € 8,89; melden als bevinding). Collectieve totalen: naar beneden
  afgekapt (toegestaan "in uw voordeel", GS27 r. 1884) of rekenkundig — **voorstel rekenkundig** binnen de marge van € 1;
  het eindbedrag moet gelijk zijn aan het betaalbedrag en aan de boeking (HB26 r. 12021–12024).
- **Voorgestelde tekst uitzondering op I2** (voor `CLAUDE.md` §0.6, via een Chapter 11-voorstel en een besluit in
  `docs/BESLUITEN.md`):

  > **I2 — uitzondering loonheffingen (besluit operator <datum>, SB-2/SF-20).** Alleen in `crates/boekhoud-loon` en
  > alleen voor een rekenstap waarvoor een officieel voorschrift van het betreffende jaar (de Rekenvoorschriften voor de
  > geautomatiseerde loonadministratie, het Handboek Loonheffingen, de Gegevensspecificaties aangifte loonheffingen, of
  > de wet) een andere afronding voorschrijft — naar beneden, naar boven, op een veelvoud, op een ander aantal decimalen,
  > of de afronding van een totaal — geldt dat voorschrift voor die stap. Elke afwijkende stap noemt in de code en in het
  > rekenpad het voorschrift (document, versie, paragraaf). De afrondingsfuncties staan op één plek. Laat een voorschrift
  > een keuze, dan geldt HALF_UP. Een stap zonder voorschrift volgt I2. Per jaar en parameterversie bewijst een test dat
  > de uitkomst over het volledige bereik gelijk is aan de officiële tabellen; zonder die test geen release van die versie.

- **Zekerheid:** HOOG voor elke regel in de tabel (letterlijk gelezen); HOOG dat een afwijking van I2 onvermijdelijk is
  (stap 21: GS27 r. 1884–1886 schrijft afronding van een som voor); LAAG voor de keuze C boven B (ontwerpafweging).
- **Bronnen:** RV26 h2, h5, h9; RV27x; HB26 §6, §9.3, §13.2.6; GS27; LHT27 + Leesmij; W-WLB art. 25 lid 2; W-WFSV art. 18 lid 4.
- **Instelling:** geen (rekenregels zijn geen gebruikerskeuze).
- **Wijzigingen:** `CLAUDE.md` §0.6 I2 (voorstel, Chapter 11, besluit operator vereist); `docs/BESLUITEN.md` (besluit
  SB-2 definitief); `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §7.2 (tabel afrondingsfuncties aanvullen met stap 3, 9, 14,
  16, 21, 23; verwijzing naar dit besluit), §7.4 punt 7 en §19.3 (orakeltest verplicht, ook tabellen bijzondere
  beloningen), §9.3 (collectieve afronding); taak "LHT-csv inlezen in de testomgeving" bij SAL-020; bevinding
  JGK-strijdigheid HB26 r. 9216–9217 vs RV26 r. 891 (`LOW`, `REPORTED`).
- **Status:** BESLOTEN door de operator op 20-10-2026: **optie C** (`docs/BESLUITEN.md` SB-2b). De uitzondering op
  `CLAUDE.md` I2 is besloten (tekst in `docs/BESLUITEN.md` §10.1) en op 20-10-2026 in `CLAUDE.md` §0.6 verwerkt (SB-2c). SAL-020 mag
  beginnen binnen `crates/boekhoud-loon`.
<a id="sf-21"></a>
### SF-21 — Boekingsdatum van de loonjournaalpost (voorbehoud SB-7)

- **Vraag:** is boeken op de laatste dag van de **verloningsperiode** juist (toerekening), ook als december-loon in januari
  wordt betaald? Of moet op de betaaldatum worden geboekt?
- **Feit:**
  1. BW2 art. 362 lid 5, letterlijk: *"De baten en lasten van het boekjaar worden in de jaarrekening opgenomen, onverschillig
     of zij tot ontvangsten of uitgaven in dat boekjaar hebben geleid."* Lid 3: de W&V geeft *"getrouw, duidelijk en
     stelselmatig de grootte van het resultaat van het boekjaar en zijn afleiding uit de posten van baten en lasten weer."*
  2. De loonkosten van december zijn een last van het boekjaar waarin de arbeid is verricht; de betaling in januari is een
     uitgave in het volgende jaar. Lid 5 verbiedt juist dat de uitgave het jaar van de last bepaalt.
  3. Fiscaal (loonheffingen) geldt iets anders: HB26 r. 8896–8910 *"U houdt de loonbelasting/premie volksverzekeringen in op
     het zogenoemde genietingsmoment"* (betalen, verrekenen, ter beschikking stellen) en *"U verwerkt het loon en de
     loonheffingen in de aangifte over het tijdvak waarin het genietingsmoment valt."* Dat bepaalt tabel, VCR-jaar en
     aangiftetijdvak (§6.6a), **niet** de toerekening in de jaarrekening.
  4. HB26 r. 8955–8960 (uitzondering): *"Als het in uw bedrijf gebruikelijk is dat u in januari loon uitbetaalt over
     loontijdvakken van het vorige jaar, dan mag u afwijken van de hoofdregel en dat loon nog in de laatste aangifte van het
     vorige jaar aangeven."* — dit raakt de afleiding van het aangiftetijdvak (SF-10), niet de boekdatum.
  5. RJ 271 (personeelsbeloningen) is achter een inlog; de tekst is **niet gelezen** → wat de RJ letterlijk zegt is `ONBEKEND`.
  6. Kern: een periode die is afgesloten wordt niet heropend (`crates/boekhoud-core/src/grootboek.rs:288–289, 505`).
- **Besluit:**
  1. **Boekingsdatum = laatste dag van de verloningsperiode** (bij 4-wekenverloning: laatste dag van de 4-wekenperiode).
     Daarmee komt de last in het boekjaar van de arbeid (BW2 art. 362 lid 5). Boeken op de betaaldatum is **verworpen**: bij
     december-loon dat in januari wordt betaald komt de last dan in het verkeerde boekjaar, in strijd met lid 5.
  2. Rekening 2202 (netto lonen te betalen), 2200 (LB/PH) en 2210 (premies/Zvw) staan per 31-12 open; dat is juist (schuld
     per balansdatum). De **aansluiting** van 2200/2210 met de loonaangifte loopt via de koppeling `verloning_boeking` en
     het **aangiftetijdvak** van de verloning (betaaldatum, of december bij de uitzondering van HB26 r. 8955), niet via de
     boekdatum.
  3. Bedragen in de journaalpost zijn die van de verloning zoals berekend (tabel en premies van het jaar van het
     genietingsmoment). Dat december-kosten met 2027-percentages zijn berekend is juist: het is de werkelijk verschuldigde last.
  4. **Bijzondere beloningen die op een eerder boekjaar slaan** (bijv. bonus over 2026, betaald in maart 2027) vallen met
     deze regel in de verloningsperiode van betaling. Toerekening aan 2026 vraagt een **reservering per 31-12** (jaarafsluiting,
     FD §10.1 "Reserveringen per 31-12 controleren"); het product meldt bij de jaarafsluiting "Zijn er beloningen over dit jaar
     die pas volgend jaar worden betaald? Boek een reservering." Geen automatische reservering (bedrag onbekend; G4).
  5. **Periode gesloten:** de bestaande ontwerpregel (FD §8.2 r. 980–982: keuze voor een boekingsdatum in de eerste open
     periode, met auditregel) blijft; het product toont daarbij "De loonkosten komen nu in <periode> in plaats van in de
     periode waarin gewerkt is" zodat de afwijking van lid 5 zichtbaar is.
- **Zekerheid:** `HOOG` voor de wettekst (BW2 art. 362 lid 3 en 5) en de fiscale peildata (HB26 h9); `MIDDEL` voor de
  toepassing op loonkosten (afgeleid; RJ 271 niet gelezen); `LAAG` voor de melding bij de jaarafsluiting.
- **Bronnen:** BW2 art. 362 lid 3, 5; HB26 r. 8896–8910, 8930–8960; RJ271 (alleen inhoudsopgave).
- **Instelling:** geen. Eén regel; een instelling "betaaldatum" zou bij jaarovergang lid 5 schenden.
- **Wijzigingen:** FD §6.6a laatste rij: "VOORSTEL SB-7" → "besluit SF-21"; FD §10.2 alinea "Toegewezen loon over het
  boekjaar heen" aanvullen met punt 4 (reservering bijzondere beloningen); SC-46 tekst uitbreiden met punt 5; aansluiting
  2200/2210 per aangiftetijdvak (SAL-040, SAL-034). Besluit van de operator nodig om het voorbehoud SB-7 op te heffen.
- **Status:** BESLOTEN door de operator op 20-10-2026 (`docs/BESLUITEN.md` SB-7b): laatste dag van de
  verloningsperiode. SAL-040 mag beginnen.
### 13.3 Bevindingen

Formaat `CLAUDE.md` §8.4. Alle bevindingen zijn `REPORTED`.

| Beschrijving | Bewijs | Impact | Ernst | Status | Voorgestelde actie |
|---|---|---|---|---|---|
| WML-toets in het ontwerp gebruikt `weekuren × 13/3`; de wet schrijft jaaruren volgens het rooster / 12 voor | `SALARIS-FUNCTIONEEL-ONTWERP.md` §7.8; W-WML art. 11 lid 1; SZW-FAQ vraag 11 | Onderbetaling in jaren met 261 of 262 werkdagen blijft onopgemerkt | MEDIUM | REPORTED | SF-11 verwerken (gedaan in het ontwerp, 20-10-2026) |
| VCR-formule in het ontwerp telt alleen "aantal verloonde tijdvakken" | ontwerp §7.5; HB26 §5.1.1, §6.7.4 | Verkeerd maximum bij in- of uitdienst halverwege de maand, overlap en 53e week | MEDIUM | REPORTED | SF-1 verwerken |
| "Code loonbelastingtabel 010 wit/maand" is fout: 010 = wit, uitsluitend tabel bijzondere beloningen; wit maand = 012 | ontwerp §6.4; GS27 r. 4772–4782 | Verkeerde tabelcode in de aangifte | MEDIUM | REPORTED | Ontwerp corrigeren (gedaan, 20-10-2026) |
| Samenvoegbepaling 2027 in het ontwerp geldt voor "alle uitkeringen"; zij geldt alleen voor de NB27-lijst | ontwerp §12.12; NB27 r. 28–39; STCRT-25913 | Wazo en ZW uit het lopende dienstverband krijgen ten onrechte geen arbeidskorting | MEDIUM | REPORTED | SF-18 verwerken |
| Correctie vorig jaar: de route "laatste tijdvak nog open" ontbreekt in het ontwerp | ontwerp §9.6; HB26 §14.4.2 | Onjuiste losse correctie in januari | MEDIUM | REPORTED | SF-16 verwerken |
| HB26 noemt € 0,23 per km; CB26 uitgave 4 zegt € 0,25 met terugwerkende kracht per 1-1-2026 | CB26 r. 63–65; HB26 r. 19009, 19719 | Verkeerde vrijstelling als HB26 de bron is | MEDIUM | REPORTED | Parameter uit CB26 (`data/loon/wkr.csv`); HB26 niet als bron voor het bedrag |
| Premie-dagbedrag (€ 305,41, CB26 tabel 11) en maximumdagloon uitkering (€ 304,25) zijn verschillende grootheden | W-WFSV art. 17 lid 1–2; REG26; CB26 r. 546 | Verwarring geeft verkeerde premies of ziekteberekening | MEDIUM | REPORTED | Twee aparte parameters (SF-9); `max_premieloon_dag` in `data/loon/premies.csv` is het premiebedrag |
| HB26 staat bij loon in januari over december ook de decemberaangifte toe | HB26 r. 8955–8960; ontwerp §6.6 | Werkgevers met die gewoonte kunnen niet volgens hun praktijk aangeven | MEDIUM | REPORTED | Instelling (SF-10, SF-12) |
| Strijdige afronding jonggehandicaptenkorting (HB "naar boven", RV "rekenkundig") | HB26 r. 9216–9217; RV26 r. 891, 951 | AOW+ weektabel 2026: € 8,88 tegenover € 8,89 | LOW | REPORTED | RV volgen (SF-20) |
| Herberekening bij nabetaling "per verstreken periode" wijkt af van de HB-methode (langste tijdvak) | ontwerp §8.6 A; HB26 r. 9678–9696 | Andere inhouding dan voorgeschreven | LOW | REPORTED | SF-12 verwerken |
| HB26 §23.1.2 rekent in voorbeelden met € 2,40 thuiswerken in plaats van € 2,45 | HB26 r. 19857, 19870; CB26 r. 633 | Golden test op deze voorbeelden zou falen | LOW | REPORTED | Tests niet op deze voorbeelden baseren |
| Ontwerp §10.6 middelt het aantal werknemers over maandeindstanden | ontwerp §10.6 | In- en uitdienst binnen een maand telt niet mee | LOW | REPORTED | SF-4 verwerken |
| SZW-FAQ voorbeeld 7 toont tussenwaarde 65,84 bij een uitkomst uit 65,8333 | SZW-FAQ r. 455–457 | Test kan per ongeluk tussendoor afronden | INFORMATIONAL | REPORTED | Test op de onafgeronde waarde |
| "Wet LB art. 28a" als grondslag voor de correctietermijn is niet nagelezen | ontwerp §9.6 | Mogelijk verkeerde wetsverwijzing in de uitleg | LOW | REPORTED | HB26 §14.2.4 noemen tot het artikel is gelezen |

### 13.4 Wat ONBEKEND blijft (salaris)

1. Peildatum van de leeftijd voor het minimumjeugdloon (SF-6, SF-10).
2. Ingangsdata van de meeste codes reden einde; alleen 05/06 (2022), 32/33/34 (2026) en de vervallen 02 en 31 zijn letterlijk
   gevonden (SF-13).
3. Verzekeringsindicaties WW/ZW/WAO in een IKV met SrtIV 62: op onderzoek afgeleid in SF-17b (§13.6; zekerheid MIDDEL,
   standaard die de gebruiker kan overschrijven, `TE VALIDEREN`). De letterlijke ODB-documenten (inlog) zijn niet gelezen.
4. Indeling vast/variabel per looncomponent volgens de Regeling looncomponenten en arbeidsduur (BWBR0035984) (SF-17).
5. WW-uitkering via de werkgever samen met loon in 2027 (SF-18).
6. Tekst van art. 22a lid 3 Wet LB 1964 (SF-18).
7. Vpb- en jaarrekeningbehandeling van fictief loon; drempel fictief loon 2027 (SF-19).
8. "Wet LB art. 28a" als grondslag voor de 8 weken (SF-16).
9. Maximumdagloon 2027 (verlaging voorgenomen) en het bedrag per 1-7-2026 uit de officiële SZW-rekenregels (SF-9).
10. Bruteren van bijzondere beloningen en eindheffing (SF-15).
11. Rekenwijze werkelijk privégebruik auto per kostensoort en de btw-woon-werkregeling (SF-5).
12. De letterlijke tekst van RJ 271 en RJ 315 (SF-4, SF-21).

### 13.5 Samenvatting

| SF | Besluit (kort) | Zekerheid | Status |
|---|---|---|---|
| SF-1 | VCR per werknemer in drie reeksen; tijdvakken per soort, overlap niet dubbel, plafond jaarbedrag, geen ophoging naar € 79.409 in december; aanwas evenredig over IKV's | HOOG (IKV-verdeling MIDDEL, rest LAAG) | BESLOTEN op onderzoek |
| SF-2 | Premie = rekenkundig(aanwas × %, 2) per fonds per IKV | HOOG/MIDDEL | BESLOTEN op onderzoek |
| SF-3 | Inhouding bb = rekenkundig(bb-loon × (standaard + verrekeningspercentage), 2) | HOOG/MIDDEL | BESLOTEN op onderzoek |
| SF-4 | Gemiddeld aantal werknemers in fte (instelling), tijdsgewogen per dag; beide getallen tonen | HOOG/MIDDEL/LAAG | BESLOTEN op onderzoek |
| SF-5 | Btw privégebruik auto: forfait 2,7% (1,5%) in 1d van de laatste aangifte, met maximum; eigen bijdrage: gebruiker kiest | HOOG/MIDDEL/LAAG | BESLOTEN op onderzoek; btw-wijziging vraagt expert-review vóór bouw |
| SF-6 | Verjaardag of 1 juli in de periode: uren splitsen; vast maandloon: hoger uurloon hele maand (standaard) | HOOG (terugval LAAG) | BESLOTEN op onderzoek |
| SF-7 | Thuiswerk en reizen vaste plaats nooit op één dag; vaste vergoeding 214 × dagen/5, voorwaarde 128 × dagen/5; km € 0,25 | HOOG | BESLOTEN op onderzoek |
| SF-8 | Werknemersbijdrage pensioen, PAWW e.d.: aftrekpost voor LB/PH, SV én Zvw; pensioeninhouding mag onder WML | HOOG | BESLOTEN op onderzoek |
| SF-9 | Max. premieloon 2026 € 79.409; maximumdagloon apart (€ 304,25; per 1-7 € 309,91 MIDDEL); 2027 ONBEKEND | HOOG/MIDDEL/ONBEKEND | BESLOTEN op onderzoek |
| SF-10 | Genietingsmoment bepaalt tabel-, premie- en VCR-jaar en aangiftetijdvak; vier correcties op ontwerp §6.6a | HOOG (deels MIDDEL/ONBEKEND) | BESLOTEN op onderzoek |
| SF-11 | Uren per maand = jaaruren volgens rooster / 12, onafgerond; 13/3 vervalt | HOOG | BESLOTEN op onderzoek |
| SF-12 | Loon-in standaard; nabetaling: bb-tabel of herberekening; zonder eerder tijdvakloon verplicht tijdvaktabel × n | HOOG | BESLOTEN op onderzoek |
| SF-13 | Beslistabel S1–S9 en codelijsten T1–T6 uit GS27; 010 → 012 | HOOG/MIDDEL | BESLOTEN op onderzoek |
| SF-14 | Aangiftetijdvak = officiële tijdvakcode van de betaaldatum; loonperiodes ISO-weken; 53e week apart (standaard) | HOOG | BESLOTEN op onderzoek |
| SF-15 | Bruteren iteratief met de eigen kern; negatief loon via drie paden; Zvw en cumulatief LB/PH ≥ 0 | HOOG/LAAG | BESLOTEN op onderzoek |
| SF-16 | Correctie vorig jaar via het laatste tijdvak zolang de termijn loopt, daarna losse correctie per jaar zonder saldo; 8 weken | HOOG/MIDDEL | BESLOTEN op onderzoek |
| SF-17 | Transitie- en aanzegvergoeding: eigen IKV SrtIV 62, groene bb-tabel, geen premies WV, Zvw K/M; indicaties ONBEKEND → blokkade | HOOG/MIDDEL/ONBEKEND | BESLOTEN op onderzoek |
| SF-18 | Samenvoegbepaling 2027 alleen voor de NB27-lijst; Wazo en ZW uit lopend dienstverband wit in één IKV | HOOG/MIDDEL | BESLOTEN op onderzoek |
| SF-19 | Fictief loon op 31-12 of einddatum; heffing verhalen op DGA (R/C) of bruteren; drempel € 5.000 alleen zonder enig loon | HOOG/MIDDEL/LAAG | BESLOTEN op onderzoek |
| SF-20 | Afwijking van I2 is onvermijdelijk; optie C (RV-formule + officiële tabellen als verplicht testorakel) | HOOG (regels), LAAG (keuze) | **BESLOTEN door de operator (SB-2b)** |
| SF-21 | Boekingsdatum = laatste dag van de verloningsperiode (BW 2:362 lid 5) | HOOG/MIDDEL | **BESLOTEN door de operator (SB-7b)** |

### 13.6 Aanvullend onderzoek 20-10-2026 (na het akkoord van de operator)

#### Lv en F per woonland en herleiding (bevinding B9 van de tweede controle)

- **Vraag:** het blad 'Symbolen en waarden' van de Prinsjesdag-werkmap 2027 heeft naast Lv (cel D3) de notitie
  "variant" en naast F1.1 (cel D4) "landenkring, derde land". Verschillen Lv of F per woonland, herleiding of kleur?
- **Feit:** D3 en D4 zijn de opschriften van twee keuzelijsten in kolom E (tabelvariant en woonland; `ctrlProp7`
  en `ctrlProp8`, gekoppeld aan 'Werkbladfuncties' C2 en C3). Geen formule verwijst ernaar; de werkmap 2026 is
  gelijk. Blad ' Rekenregels LH' B58 = 54 (Lv) en B63–B67 = 4/12/13/52/260 zijn vaste waarden zonder afhankelijkheid
  van de keuzelijsten. RV26 tabel 1a en 1b hebben één kolom. Empirisch: in alle 840 officiële tabellen (2026 en 2027,
  alle kleuren, woonlanden en herleidingen) is de stap van de jaartabellen 54,00 en geldt in elke tijdvaktabel
  rij i = ⌈54 · i / F⌉ op 2 decimalen, zonder afwijking.
- **Besluit:** Lv en F gelden voor alle woonlanden, herleidingen en kleuren; F verschilt alleen per tijdvak. De rijen
  met woonland `alle` in `data/loon/loonheffing-parameters.csv` zijn juist. Geen datawijziging.
- **Zekerheid:** HOOG (letterlijk in de werkmap en RV26; empirische toets uitgevoerd).
- **Bijvangst (INFORMATIONAL, REPORTED):** de jaartabellen lopen vijf stappen Lv voorbij Lmax (tot 133.380 in 2026 en
  139.320 in 2027); de tijdvaktabellen stoppen bij Lmax/F. Een fixture uit de jaartabel moet daar rekening mee houden.
- **Status:** BESLOTEN op onderzoek.

#### Auto van de zaak en jonggehandicaptenkorting (bevinding B8)

- **Feit:** CB26 tabel 12 en HB26 §23.3.3–23.3.4 geven de korting en cap per jaar van datum eerste toelating (2017 t/m
  2026) en per jaar van eerste tenaamstelling (vóór 2017), de 60-maandentermijn, de uitkomstpercentages voor
  elektrische auto's (tot de cap) en waterstof- en zonnecelauto's (over de hele grondslag), en de youngtimerregel
  (ouder dan 16 jaar: 35% van de waarde in het economische verkeer; overgangsrecht voor auto's die eind 2025 al 15
  jaar oud waren). RV26 tabel 13 geeft de jonggehandicaptenkorting per kwartaal, maand, vier weken, week en dag voor
  jonger dan de AOW-leeftijd; CB26 tabel 2a/2b de jaarbedragen (€ 923 en € 462).
- **Besluit:** opgenomen in `data/loon/auto-bijtelling.csv` (57 rijen) en `data/loon/loonheffing-overig.csv`, met
  letterlijk citaat. Bereiken die de bron samen noemt (2024 en 2023; 2017 t/m 2020) blijven één rij; de kern splitst
  ze. De tijdvakbedragen van de jonggehandicaptenkorting voor de AOW-leeftijd en ouder staan in geen bron letterlijk:
  de kern leidt ze af uit het jaarbedrag, rekenkundig op 2 decimalen (RV26; de strijdige HB26-regel "naar boven" wijkt
  volgens SF-20 voor RV — week: € 8,88).
- **Zekerheid:** HOOG voor de opgenomen waarden; `ONBEKEND`: bijtelling 2027 (niet in NB27 of de werkmap 2027) en
  tijdvakbedragen jonggehandicaptenkorting 2027.
- **Tweede controle (20-10-2026):** alle 66 rijen van `auto-bijtelling.csv` en `loonheffing-overig.csv` klopten
  (eigen extractie, generator niet gebruikt); de citaten van de waterstof- en zonnecelrijen zijn daarna ingekort en de
  plaats van het anoniementarief is RV26 §4.3. Gemeld (INFORMATIONAL): de korting is in procentpunten op 22% of 25%; de
  60-maandentermijn start bij een tenaamstellingsauto op de eerste tenaamstelling; de youngtimergrens van 16 jaar geldt
  voor 2026 (HB26 §23.3.20 noemt 25 jaar vanaf 2027, nog niet als parameter opgenomen).
- **Status:** BESLOTEN op onderzoek; rijen `geverifieerd`.

#### SF-17b — Verzekeringsindicaties en overige codes in de inkomstenverhouding met SrtIV 62

- **Vraag:** welke verzekeringsindicaties (ZW, WW, WAO/IVA/WGA), welke Code verzekeringssituatie Zvw, Code aard
  arbeidsverhouding, Code invloed verzekeringsplicht, contractindicaties en Code loonbelastingtabel geeft de werkgever in
  de aangifte loonheffingen 2026/2027 op voor een inkomstenverhouding met SrtIV 62 (ontslag-, transitie- of
  aanzegvergoeding)?
- **Feit (letterlijk):**
  - **Definitie van de indicaties.** GS27 r. 4831–4833 (p. 93), IndWAO: "Code die aangeeft of de natuurlijke persoon
    voor deze inkomstenverhouding voor de Wet op de arbeidsongeschiktheidsverzekering en/of de Wet werk en inkomen naar
    arbeidsvermogen is verzekerd." IndWW (r. 4894–4895) en IndZW (r. 4962–4963) staan in dezelfde bewoording. Alle drie
    zijn "Verplicht" en de "Toegestane waarden zijn 'J' of 'N'" (0220–0225). HB26 §29.23 (r. 26167–26169): "geeft u met
    een 'J' (ja) of 'N' (nee) aan of de werknemer in de inkomstenperiode is verzekerd voor de desbetreffende
    werknemersverzekering."
  - **Code 62 is bewust níét verplicht op N gezet.** De poortcontroles 1823, 1824 en 1825 (GS27 r. 4846–4848,
    4908–4910, 4976–4978; GS26 r. 5089–5091, 5151–5153, 5219–5221) luiden: "ALS [Code soort inkomstenverhouding /
    inkomenscode gelijk is aan 17, 22, 23, 24, 34, 36, 37, 42, 43, 45, 50, 52 of 55 t/m 61] DAN[moet Indicatie verzekerd
    WAO/IVA/WGA [resp. WW, ZW] met 'N' gevuld zijn]". Code **62** (en 63) staat er niet in. Bij code 61 (aanvulling na
    einde dienstbetrekking) eindigt de reeks juist. De Codetabel responsemessage 2027 (r. 188–193) en de Controlelijst-LH
    2026/2027 bevatten dezelfde reeks "55 t/m 61". In GS 2026 en GS 2027 staat dus **geen** controle die bij SrtIV 62 'J'
    of 'N' afdwingt.
  - **Loon SV.** Terugkoppelcontrole 2208 (GS27 r. 5312–5314; GS26 r. 5556–5558): "ALS Code soort inkomstenverhouding
    / inkomenscode gelijk is aan 17, 22, 23, 24, 34, 36, 37, 42 t/m 45, 50, 52, 55 t/m 63 DAN[moet LoonSV gelijk zijn aan
    '0']." Controle 2219 (r. 5315–5322) eist Loon SV ≠ 0 bij 'J' en Loon LB/PH ≠ 0, maar **alleen** voor SrtIV 11, 13,
    15, 18, 31 t/m 33, 38 t/m 40 en 46. Een 62-IKV met indicaties 'J' en Loon SV € 0 roept die controle dus niet op.
    Toelichting (r. 5328–5338): "In de situatie waarin voor de werknemer ten minste 1 verzekeringsindicatie op 'J' staat
    en er geen 'Loon SV' is, moet u € 0 invullen."
  - **Aanwas premieloon.** 2336/2340 (GS27 r. 5376–5377, 5461–5462): als SrtIV "ongelijk is aan 11, 13, 15, 18 en 53",
    dan moet de aanwas Aof laag en Aof hoog € 0 zijn. 2338/2339 (r. 6058–6060, 5547–5549): bij SrtIV "… 61 of 62" moet de
    aanwas AWf uitkering en Aof uitkering € 0 zijn.
  - **Geen loon voor de werknemersverzekeringen.** Wfsv art. 16 lid 2 onder a (geldend 01-01-2026, via ophaaltool):
    tot het loon behoort niet "hetgeen uit een vroegere dienstbetrekking als bedoeld in de Wet op de loonbelasting 1964
    wordt genoten". Uitzonderingen daarop zijn uitkeringen op grond van een werknemersverzekering, wachtgeld en de
    aanvullingen daarop. HB26 §4.1 (r. 3032–3034): "Loon uit vroegere dienstbetrekking … is loon voor de loonbelasting/
    premie volksverzekeringen en loon voor de Zvw, maar in het algemeen geen loon voor de werknemersverzekeringen". HB26
    §4.3 (r. 3245–3246): "Ontslagvergoedingen of beëindigingsvergoedingen … zijn dus loon uit vroegere dienstbetrekking."
    HB26 §11.2.7 (r. 11470–11472): in kolom 8 alleen loon als "De werknemer is verplicht verzekerd …" of "U moet nog
    premies werknemersverzekeringen betalen over nabetalingen aan een ex-werknemer."
  - **Verzekeringsindicaties in de praktijk (secundair, op gezag van Forum Salaris).** Taxence 29-10-2019: "Als
    verzekerde de werknemer de transitievergoeding vóór het einde van het dienstverband ontvangt, moet de werkgever bij
    de volgende indicaties 'ja' invullen: 'Indicatie verzekerd WAO/IVA/WGA', 'Indicatie verzekerd WW', 'Indicatie
    verzekerd ZW'. De werkgever moet deze indicaties op 'nee' zetten als de werknemer de transitievergoeding na het
    dienstverband ontvangt." Bron in dat artikel: "Forum Salaris 8 oktober 2019". Salaris Vanmorgen 22-02-2020 en
    07-09-2020 ("Bron: Forum Salaris"), 100% Werkgeverscoach 08-10-2019 en 2Xplain 15-09-2026 geven dezelfde regel,
    samen met: "code zorgverzekeringswet (zowel belasting- als premieplicht) = K", "code inkomstenverhouding/inkomenscode
    = 62", "geen code aard arbeidsverhouding", "code loonbelastingtabel = 020", "In de rubriek 'Loon SV' zet je € 0", en
    "de code zorgverzekeringswet en de code loonbelastingtabel [kunnen] anders zijn" in een internationale situatie met
    een herleidingsregel.
  - **Code invloed verzekeringsplicht.** Poortcontrole 1906 (GS27 r. 4108–4111 en 4164–4166; GS26 r. 4198–4200): "ALS
    [Code invloed verzekeringsplicht is aangeleverd] DAN[moet Code soort inkomstenverhouding / inkomenscode gelijk zijn
    aan 11 of 15]".
  - **Code aard arbeidsverhouding.** GS27 1606 (r. 4159): "Verplicht wanneer Code soort inkomstenverhouding /
    inkomenscode = 11, 13, 15 of 18." 2218 (r. 4162–4164) verbiedt aanleveren bij "17, 22, 23, 24, 31, 32, 34, 36, 37,
    38, 39, 40, 42, 43, 45, 46, 50, 52, 55 t/m 61 of 63". Code 62 staat er niet in. HB26 §29.13 (r. 24965–24966): "Is de
    code soort inkomstenverhouding / inkomenscode 31, 53 of 62? Dan vult u de code aard arbeidsverhouding alleen in als
    er een code aard arbeidsverhouding van toepassing is."
  - **Contractindicaties.** 2213 (GS27 r. 4369–4370): "Indicatie arbeidsovereenkomst voor onbepaalde tijd verplicht
    aanleveren" alleen bij SrtIV "11, 13 of 15" en aard 1, 11, 21–24, 82 of 83. 2214 en 2215 (r. 4412, 4450) gelden voor
    dezelfde SrtIV. 2221–2224 (r. 4378, 4420, 4464, 4498): niet aanleveren als SrtIV "ongelijk is aan 11, 13, 15, 53 en
    62". Bij 62 mag het dus wel, maar het hoeft niet.
  - **Code loonbelastingtabel.** GS27 r. 4757–4783: 1e cijfer 0 = "Tabel zonder herleidingsregels, werknemer zowel
    belasting– als premieplichtig"; 2e cijfer 2 = "Groen"; 3e cijfer 0 = "Uitsluitend tabel voor bijzondere beloningen
    toegepast". HB26 §17.2.6 (r. 13564–13566): "U past hierop de groene tabel voor bijzondere beloningen toe."
    Poortcontrole 1914 (r. 4807–4809): binnen één IKV moet het 2e cijfer gelijk zijn. GS27 r. 445–457: groen loon in
    "een andere inkomsten­verhouding (ander NumIV)".
  - **Code verzekeringssituatie Zvw.** GS27 r. 5059–5072: K = "Wel verzekeringsplichtig, normaal tarief
    werkgeversheffing", M = "Wel verzekeringsplichtig, ingehouden bijdrage", A = "Niet verzekeringsplichtig omdat persoon
    niet verzekerd is voor Wlz." 1814 (r. 4812–4814): bij K, L, M of N moet de tabelcode beginnen met 0, 3 of 7 (of een
    van de genoemde bijzondere codes). HB26 §8.2.1 (r. 8507–8508) en §8.2.2 (r. 8525–8527): werkgeversheffing over loon
    uit vroegere dienstbetrekking tot en met de maand waarin de AOW-leeftijd wordt bereikt, daarna inhouding (al in SF-17).
  - **Andere 62-controles.** 2024 (GS27 r. 3350–3351): Code reden einde arbeidsverhouding "niet aanleveren" als SrtIV
    ongelijk is aan 11, 13 en 15. 2207 (r. 5228–5229): Code incidentele inkomstenvermindering niet aanleveren als SrtIV
    ongelijk is aan 11, 13, 15 en 17. 1713 (r. 7087–7088): Aantal verloonde uren 0 als SrtIV ongelijk is aan 11, 13, 15,
    17, 31 of 33. 2205/2206 (r. 7151, 7181): contractloon en contracturen mogen bij 62 (verplicht alleen bij 11, 13, 15
    en 17: 1615, 1614). 2220 (r. 4305–4306): code cao mag bij 62 (verplicht alleen bij 11, 13, 15 en 17: 2026). 2209
    (r. 4017–4020): Datum aanvang inkomstenperiode binnen het aangiftetijdvak. 2210/2211 (r. 7313, 7348): sectordata
    binnen het tijdvak. 2705 (r. 4564–4570): bij SrtIV ≠ 11, 13, 15, 31 en alle indicaties ≠ 'J' de LKV-indicaties 'N' of
    niet aanleveren.
  - **Begin- en einddatum van de 62-IKV (officieel, SZW).** Kennisdocument inkomstenverhouding v2.01 vraag 4.33
    (r. 1331–1353, p. 23–24): "Betaalt een werkgever bij het einde van de arbeidsovereenkomst een transitievergoeding of
    een afkoopsom of een ontslagvergoeding, dan moet de werkgever hiervoor een nieuwe IKV gebruiken. … De begin- en de
    einddatum van de nieuwe IKV zijn beide de datum waarop de afkoopsom of transitievergoeding en ontslagvergoeding wordt
    betaald. Ook mag de begin- en einddatum van het aangiftetijdvak … worden gehanteerd. De werkgever moet de IKV van de
    arbeidsovereenkomst beëindigen met als einddatum de dag waarop deze arbeidsovereenkomst eindigt en dus niet op de
    datum van de dag waarop … zijn betaald." En: "De werkgever berekent de premie werknemersverzekeringen alleen over het
    loon uit tegenwoordige dienstbetrekking dat in 1 IKV is opgegeven."
- **Besluit:**
  1. **Verzekeringsindicaties ZW, WW en WAO/IVA/WGA in de 62-IKV volgen de verzekeringsstatus van de persoon op het
     genietingsmoment:**
     - Wordt de vergoeding betaald **vóór of op** de einddatum van de dienstbetrekking (de witte IKV loopt dan nog)? Dan
       neemt de 62-IKV per indicatie **dezelfde waarde over als de witte IKV op die datum**. Voor een gewone verzekerde
       werknemer is dat J/J/J. Na de AOW-leeftijd is dat WW N, WAO/IVA/WGA N en ZW J (HB26 §29.23). Voor een niet
       verzekerde dga of iemand met code invloed A of B is het N/N/N.
     - Wordt de vergoeding betaald **na** de einddatum van de dienstbetrekking? Dan is het **N/N/N**.
     - Loon SV is altijd **€ 0** (2208). Alle aanwassen AWf, Aof en Whk zijn **€ 0**, en er wordt geen premie
       werknemersverzekeringen berekend (Wfsv art. 16 lid 2 a; 2336, 2338, 2339, 2340).
  2. **Code verzekeringssituatie Zvw:** **K** als de vergoeding is betaald tot en met de maand waarin de AOW-leeftijd
     wordt bereikt, daarna **M**. Dit is ongewijzigd ten opzichte van SF-17. Bij een persoon die niet Wlz-verzekerd is,
     geldt **A** (of I). Dat volgt uit het waardenbereik.
  3. **Code loonbelastingtabel:** **020**. Bij een internationale herleidingssituatie blijft het 2e cijfer 2 en het 3e
     cijfer 0, en volgt het 1e cijfer de herleiding (3, 5, 6 of 7). Dan geldt GS27 r. 4757–4766.
  4. **Code aard arbeidsverhouding:** **niet aanleveren**. HB26 staat het alleen toe "als er een code … van toepassing
     is". GS heeft geen controle die het eist, en de Forum Salaris-regel zegt "geen code aard arbeidsverhouding".
  5. **Code invloed verzekeringsplicht:** **nooit aanleveren** (1906: alleen bij 11 of 15).
  6. **Contractindicaties** (onbepaalde tijd, schriftelijk, oproep, jaarurennorm), **code cao**, **contractloon** en
     **contracturen**: **niet aanleveren** (dat mag, en het is niet verplicht). Code reden einde arbeidsverhouding en Code
     incidentele inkomstenvermindering: **niet aanleveren** (2024, 2207). Aantal verloonde uren: **0** (1713).
     LKV-indicaties: **niet aanleveren**.
  7. **Datums:** de 62-IKV begint en eindigt op de betaaldatum (of op begin en einde van het aangiftetijdvak). De witte
     IKV eindigt op de werkelijke einddatum van de arbeidsovereenkomst. Bij betaling in termijnen loopt de 62-IKV van de
     eerste tot de laatste termijn (secundair: Taxence en Salaris Vanmorgen; officieel niet gevonden). **Aangevuld door
     SF-17c:** termijnen vóór en na de einddatum krijgen elk een eigen 62-IKV.
  8. De blokkade uit SF-17 besluit 3 ("geen standaardwaarde") vervalt. De standaard wordt afgeleid volgens punt 1. De
     gebruiker kan de indicaties per IKV overschrijven, met een waarschuwing.
- **Zekerheid:**
  - **HOOG** (letterlijk in de officiële bron):
    - er geldt geen controle die J of N afdwingt (1823–1825 noemen 62 niet);
    - Loon SV € 0 (2208) en aanwassen € 0 (2336, 2338, 2339, 2340);
    - geen loon voor de werknemersverzekeringen (Wfsv art. 16 lid 2 a, HB26 §4.1);
    - Code invloed verzekeringsplicht verboden (1906);
    - aard en contractindicaties niet verplicht en wel toegestaan;
    - tabelcode-opbouw groen en bijzondere beloningen;
    - Zvw K/M rond de AOW-leeftijd;
    - reden einde en incidentele inkomstenvermindering niet aanleveren; verloonde uren 0;
    - eigen IKV met datums (SZW-kennisdocument 2022).
  - **MIDDEL** (afgeleid):
    - de regel J vóór en N na het einde van het dienstverband. Die staat niet letterlijk in een officiële tekst die is
      gelezen; zij komt uit Forum Salaris (platform van de Belastingdienst en UWV), via vijf woordelijk gelijke
      navertellingen uit 2019–2026. Zij past bij de definitie "of de natuurlijke persoon … is verzekerd", bij de opzettelijke
      uitzondering van 62 in 1823–1825 en bij 2208/2219;
    - het overnemen van de waarde van de witte IKV bij AOW of bij een niet verzekerde persoon (afgeleid uit de definitie
      en uit HB26 §29.23; niet letterlijk voor 62 gevonden);
    - tabelcode 020;
    - de keuze om aard en contractindicaties niet aan te leveren.
  - **ONBEKEND:**
    - de letterlijke tekst van het ODB-document "Samenloop … coderingen" en van "Betaling na einde dienstbetrekking,
      verzekerings- en premieplicht" (niet openbaar, niet gelezen);
    - de datums van de 62-IKV bij termijnbetaling (alleen secundair).
- **Bronnen:**
  - GS27 v2.0 (02-07-2026) r. 445–462, 1823–1825, 1906, 1606, 2218, 2213–2215, 2220–2224, 1914, 1814, 2301, 2208, 2219,
    1818, 2336–2340, 2024, 2207, 1713, 2205, 2206, 2209–2211, 2705; GS26 v3.0 met dezelfde controles;
  - Codetabel responsemessage LH 2027 v2.0; Controlelijst-LH 2026/2027;
  - HB26 §4.1, §4.3, §8.2.1–8.2.2, §11.2.7, §17.2.6, §29.12, §29.13, §29.23;
  - Wfsv art. 16 lid 2 a (BWBR0017745, 01-01-2026);
  - SZW, Kennisdocument inkomstenverhouding v2.01 (mei 2022), vraag 4.33;
  - secundair: Taxence 29-10-2019 (bron: Forum Salaris 8-10-2019), Salaris Vanmorgen 22-02-2020, 07-09-2020 en
    15-09-2026, 100% Werkgeverscoach 08-10-2019.
- **Instelling:** per 62-IKV de drie verzekeringsindicaties met de afgeleide standaard uit besluit 1. Overschrijven mag,
  met een waarschuwing "afwijkend van de verzekeringsstatus op de betaaldatum". Daarnaast een vlag "betaling in termijnen"
  voor de datums van de IKV.
- **Wijzigingen:**
  - `data/loon/situaties.csv` (SF-13), rij "ontslag-, transitie- of aanzegvergoeding":
    - SrtIV 62, tabel 020, Zvw K of M;
    - indicaties volgens de regel uit besluit 1, met status `te-valideren`;
    - Loon SV 0 en aanwassen 0;
    - aard, invloed, contractindicaties, cao, reden einde en incidentele inkomstenvermindering leeg;
    - verloonde uren 0.
  - Ontwerp §11.4: de zin "verzekeringsindicaties `ONBEKEND` met blokkade" vervangen door deze regel.
  - BESLUITEN-FISCAAL SF-17, besluit 3: verwijzen naar SF-17b.
  - Tests: (a) betaling samen met het laatste loon → 62-IKV J/J/J, Loon SV 0, aanwas 0; (b) betaling een maand na het
    einde → N/N/N; (c) werknemer boven de AOW-leeftijd → N/N/J en Zvw M; (d) niet verzekerde dga (17) met vergoeding →
    N/N/N; (e) negatieve test: Code invloed verzekeringsplicht gevuld bij 62 → geweigerd (1906); (f) Loon SV ≠ 0 bij 62 →
    geweigerd (2208).
  - Taak voor de operator, blijft open: de twee ODB-documenten lezen na inloggen en dit besluit daartegen bevestigen.
    Daarna kan MIDDEL HOOG worden.
- **Status:** BESLOTEN op onderzoek (20-10-2026, `CLAUDE.md` §6.1). De operator kan dit overrulen. De onderdelen met
  zekerheid MIDDEL blijven `TE VALIDEREN` tot het ODB-document is gelezen. Rapportstatus `REPORTED` tot het is gebouwd.

**Onderzoeksnotities SF-17b.**

Onderzoek 20-10-2026. Aanvulling op SF-17, besluitpunt 3 ("verzekeringsindicaties `ONBEKEND`"). Er is alleen gelezen;
in de repository is niets gewijzigd.

**Gecontroleerde lokale bronnen (SHA-256 gelijk aan `tools/loon/bronnen.json`):** `hb26.pdf` (7576eeaa…),
`LH2026v09.zip` (134cf146…), `LH2027v1.5.zip` (d85ae6d5…). Alle 37 pdf's uit beide ODB-pakketten zijn met
`pdftotext -layout` uitgepakt en doorzocht, plus de strings van `Controlelijst-LH.xlsx` (2026 en 2027), `Opmerkingen BD
01-2026.xlsx` en `Mutatielijst BD 01-2026.xlsx`.
Regelnummers "GS27" verwijzen naar de tekstversie van *Gegevensspecificatie aangifte loonheffingen 2027 v2.0 02-07-2026
zonder revisie* (pdftotext -layout); "GS26" naar *Gegevensspecificatie aangifte loonheffingen 2026 v3.0*; "HB26" naar
`hb26.txt` (Handboek Loonheffingen 2026, maart 2026). In de tekstversie die SF-17 gebruikte, staan andere regelnummers
(daar r. 458–462); daarom staan hieronder ook de paginanummers.

**Webbronnen**:
- SZW, *Kennisdocument inkomstenverhouding* v2.01, mei 2022,
  https://open.overheid.nl/documenten/ronl-9366f270ebf24b6f11787d7e0f567942d823ae51/pdf
  (SHA-256 6c4212eb…1073).
- GS 2020 v3.0, https://download.belastingdienst.nl/belastingdienst/docs/gegevens_aangifte_loonheffing_2020_lh9861t01fd.pdf
  (SHA-256 6caedf8d…341d). Alleen ter vergelijking.
- Wfsv art. 16, https://wetten.overheid.nl/BWBR0017745/2026-01-01. Gelezen via een samenvattende ophaaltool; het
  directe downloaden mislukte (curl: HTTP/2 PROTOCOL_ERROR, daarna "Empty reply from server"). De citaten zijn daarom kort.
- Secundair, alleen als aanwijzing: Taxence 29-10-2019 (R. Latour), met als bron "Forum Salaris 8 oktober 2019",
  https://www.taxence.nl/nieuws/verwerk-transitievergoeding-juist-in-aangifte-loonheffingen/ ; Salaris Vanmorgen
  22-02-2020 en 07-09-2020 ("Bron: Forum Salaris"),
  https://www.salarisvanmorgen.nl/2020/02/22/transitievergoeding-verwerken-in-loonaangifte/ en
  https://www.salarisvanmorgen.nl/2020/09/07/transitievergoeding-in-loonaangifte-hoe-doe-je-dat/ ; Salaris Vanmorgen
  15-09-2026 (partnerbijdrage 2Xplain), https://www.salarisvanmorgen.nl/2026/09/15/partner-2xplain-transitievergoeding-in-de-salarisadministratie-hoe-doe-je-dat ;
  100% Werkgeverscoach 08-10-2019, https://www.100-werkgeverscoach.nl/codes-bij-aangeven-transitievergoeding-vernieuwd/ .
  Forum Salaris is volgens de gevonden berichten een online platform van de Belastingdienst en UWV, met een redactie
  van medewerkers van beide organisaties. De oorspronkelijke Forum Salaris-tekst van 8-10-2019 is **niet** gevonden;
  wat er staat, is alleen bekend uit de navertellingen hierboven, die woordelijk met elkaar overeenkomen.

**Niet gevonden:** het ODB-document *Samenloop (gelijktijdig en opvolgend) van 'groen' en 'wit' loon, splitsing van de
inkomstenverhouding, coderingen* (GS27 r. 460–462, p. 9–10) en het ODB-document *Betaling na einde dienstbetrekking,
verzekerings- en premieplicht* (GS27 r. 5335–5337, p. 102). Voor beide moet je inloggen. Er is geen openbare kopie
gevonden. De testdocumenten (*VTS Loonheffingen 2026/2027*) bevatten geen enkel testgeval met SrtIV 62. Ook de
Codetabellen responsemessage noemen 62 alleen in de controles die hieronder staan.

<a id="sf-17c"></a>
#### SF-17c — Aanvullend bronnenonderzoek 62-IKV zonder ODB-inlog (20-10-2026)

- **Aanleiding:** de operator kan niet inloggen op ODB en vroeg andere bronnen te zoeken. Onderzocht door een
  onderzoeksagent (alleen lezen); de citaten hieronder zijn door de regisseur opnieuw tegen de gedownloade bestanden
  gecontroleerd (tekst van `pdftotext -layout`; HB26 heeft dezelfde SHA-256 als in `tools/loon/bronnen.json`).
- **Feit (letterlijk, officieel):**
  - **Geen verzekeringsplicht na het einde van de dienstbetrekking.**
    - GS26 v3.0 r. 7505, bij betalingen na het einde van de dienstbetrekking: "Er is geen sprake van
      verzekeringsplicht (want de dienstbetrekking is beëindigd)."
    - HB26 §7.7.2, "Betalingen na einde dienstbetrekking" (r. 8074–8087, p. 158): "Kies ‘Nee’ bij de vraag ‘Is de
      werknemer verzekerd voor 1 of meer werknemers­verzekeringen?’."
    - HB26 §9.6.2 (r. 10773, p. 210): "Omdat de dienstbetrekking is beëindigd is de ex-werknemer bij u niet meer
      verzekerd voor de werknemersverzekeringen."
  - **Genietingsmoment bepaalt de verzekering.** HB26 §7.7.2 (r. 8043, p. 157): "Is uw werknemer op het
    genietingsmoment verzekerd, dan is er een loontijdvak voor de werknemers­verzekeringen."
  - **Eigen IKV, ook bij betaling na het ontslag.** HB26 §3.4.1 (r. 2746–2747): "Dit geldt ook als u de
    ontslaguitkering (deels) na het ontslag betaalt." Over de datums van die IKV zegt de bron niets.
  - **Nieuwe IKV bij een andere verzekeringssituatie.** Regeling gegevensuitvraag loonaangifte (BWBR0031386, geldend
    vanaf 01-01-2026), art. 1a.3 lid 5: "In afwijking van het derde en vierde lid eindigt de bestaande
    inkomstenverhouding en begint een nieuwe inkomstenverhouding op het moment dat: a. de verzekeringssituatie van de
    werknemer voor de werknemersverzekeringen verandert;" — https://wetten.overheid.nl/BWBR0031386/
  - **Status van het Kennisdocument inkomstenverhouding.** Stcrt. 2023, 34571 (toelichting): de regels over begin en
    einde van de inkomstenverhouding staan in het Besluit SUWI-wijziging (Stb. 2021, 198), en "Inwerkingtreding van dit
    besluit is echter ten minste tot 2026 uitgesteld." — https://zoek.officielebekendmakingen.nl/stcrt-2023-34571.pdf
    (SHA-256 e813535c…112f5d). Het Kennisdocument v2.01 (vraag 4.33, gebruikt in SF-17b punt 7) beschrijft dat besluit;
    de geldende regel staat in art. 1a.3 van de Regeling.
- **Niet gebruikt als bewijs:** de Loon SV-toelichting in GS21, GS24, GS25 en GS27 ("… een betaling krijgt na einde
  dienstbetrekking, niet zijnde loon uit vroegere dienstbetrekking, bijvoorbeeld een ontslagvergoeding") is
  dubbelzinnig: "bijvoorbeeld een ontslagvergoeding" kan het voorbeeld van de betaling of van de uitzondering zijn.
  Loon SV € 0 bij SrtIV 62 rust op controle 2208 (al HOOG).
- **Niet gevonden of niet bereikbaar:** de ODB-documenten *Samenloop … coderingen* en *Betaling na einde
  dienstbetrekking, verzekerings- en premieplicht* (inlog; niet in het openbare pakket LH2027v1.5.zip), de ODB-FAQ
  "faq-17020740" waarnaar GS 2020 voor de codes 54–63 verwijst (404), Forum Salaris 8-10-2019 (fsa.pleio.nl, besloten),
  GS 2017–2019 (404), Nieuwsbrieven Loonheffingen 2017–2021. loonaangifteketen.nl en de kennisgroepen hebben geen tekst
  over SrtIV 62. Deze bronnen blijven `ONBEKEND`.
- **Besluit (aanvulling op SF-17b):**
  1. SF-17b punt 1, tak **na** de einddatum (N/N/N), heeft nu officiële steun voor het beginsel; de toepassing op SrtIV
     62 blijft afgeleid. Tak **vóór of op** de einddatum (waarden van de witte IKV) blijft alleen secundair (Forum
     Salaris via Taxence en 100% Werkgeverscoach) en volgt het beginsel van het genietingsmoment.
  2. **Wijziging van SF-17b punt 7 (termijnen).** Liggen termijnen zowel vóór of op als na de einddatum van de
     dienstbetrekking, dan verandert de verzekeringssituatie. Daarom krijgen de termijnen **na** de einddatum een
     **nieuwe** 62-IKV (nieuw nummer) met N/N/N (Regeling art. 1a.3 lid 5 onder a). Elke 62-IKV loopt van de eerste tot
     de laatste termijn in die IKV. Liggen alle termijnen aan dezelfde kant, dan blijft het één 62-IKV.
  3. De gebruiker kan indicaties en splitsing overschrijven, met een waarschuwing (ongewijzigd uit SF-17b punt 8).
- **Zekerheid:**
  - **HOOG** (letterlijk): geen verzekeringsplicht na het einde van de dienstbetrekking (algemeen); het genietingsmoment
    bepaalt de verzekering; een eigen IKV ook bij betaling na het ontslag; een nieuwe IKV bij een andere
    verzekeringssituatie.
  - **MIDDEL** (afgeleid): de toepassing van deze regels op SrtIV 62 (punt 1 van SF-17b); de splitsing bij termijnen
    aan twee kanten van de einddatum; termijnen van de eerste tot de laatste termijn binnen één IKV.
  - **LAAG/ONBEKEND:** wat de ODB-documenten en Forum Salaris letterlijk zeggen.
- **Benodigde wijzigingen:** ontwerp (IKV-indeling bij de verwerking van een ontslagvergoeding in termijnen) en een
  test met termijnen vóór en na de einddatum, zodra de IKV-opbouw wordt gebouwd. Geen data of code nu.
- **Status:** BESLOTEN op onderzoek (§6.1); zekerheid ongewijzigd MIDDEL voor de 62-specifieke regels.

<a id="sf-19b"></a>
#### SF-19b — Welke tabel voor het fictieve loon van een DGA (bevinding F2434, 21-10-2026)

- **Vraag:** met welke loonbelastingtabel wordt het fictieve loon (SF-19) belast, en geldt er een loontijdvak?
- **Feit (letterlijk):** HB26 §5.1 (r. 4361–4370, p. 85, SHA-256 als in `tools/loon/bronnen.json`): "Er is geen sprake van
  een loontijdvak als de werknemer uitsluitend bijzonder loon geniet waarop de tabel voor bijzondere beloningen moet
  worden toegepast. […] Het bovenstaande geldt niet wanneer een eenmalige beloning wordt verstrekt die via de tabel
  bijzondere beloningen wordt belast, maar waarbij het tijdvakkarakter voorop staat. Dit is bijvoorbeeld het geval bij
  het fictieve loon van een directeur-grootaandeelhouder dat in december wordt genoten."
- **Besluit:** het fictieve loon wordt belast met de **tabel bijzondere beloningen** (SAL-022), en er is **wel een
  loontijdvak** (het tijdvakkarakter staat voorop), zodat maximum premieloon en Zvw-maximum van dat tijdvak gelden
  (SAL-021). Het loontijdvak is het jaar bij genieten op 31 december (SF-19); bij een einddatum in de loop van het jaar
  blijft het loontijdvak `ONBEKEND` (F2435) en wordt het als aanname getoond.
- **Zekerheid:** HOOG voor de tabel en het bestaan van een loontijdvak (letterlijk); MIDDEL voor het jaar als loontijdvak
  (SF-19); LAAG voor een einddatum in de loop van het jaar.
- **Status:** BESLOTEN op onderzoek (§6.1).

#### Transitievergoeding: rekenwijze (aanvulling op SF-17)

- **Vraag:** hoe wordt het bedrag precies berekend, inclusief het maximum "€ 102.000 of het loon over twaalf maanden
  als dat hoger is"?
- **Feit (letterlijk):** BW 7:673 lid 2 (toestand 08-10-2026): "De transitievergoeding is voor elk jaar dat de
  arbeidsovereenkomst heeft geduurd gelijk aan een derde van het loon per maand en een evenredig deel daarvan voor een
  periode dat de arbeidsovereenkomst korter dan een jaar heeft geduurd. … De transitievergoeding bedraagt maximaal
  € 102.000,00 of een bedrag gelijk aan ten hoogste het loon over twaalf maanden indien dat loon hoger is dan dat
  bedrag." Lid 3: het bedrag wordt per 1 januari gewijzigd en geldt "indien de arbeidsovereenkomst op of na de datum
  van de wijziging eindigt". Lid 4 a/b (duur; samentellen bij tussenpozen van ten hoogste zes maanden). Besluit loonbegrip
  vergoeding aanzegtermijn en transitievergoeding art. 2–4 (BWBR0035998, versie 01-07-2020) en Regeling looncomponenten
  en arbeidsduur art. 2, 4 en 5 (BWBR0035984): opbouw van het loon per maand. Memorie van toelichting Wet arbeidsmarkt
  in balans (Kamerstukken 35074, nr. 3): rekenen over de feitelijke duur, met de formule "(bruto salaris/bruto
  maandsalaris) x (1/3 bruto maandsalaris / 12)" voor het resterende deel; dezelfde formule in de nota van toelichting
  (Stb. 2019, 298) en op rijksoverheid.nl.
- **Besluit:** gebouwd in `crates/boekhoud-loon/src/transitievergoeding.rs` volgens die bronnen; 18 officiële
  rekenvoorbeelden zijn tests. Keuzes zonder letterlijke bron (worden in de uitkomst als aanname gemeld):
  1. "loon over twaalf maanden" = 12 × het loon per maand volgens het Besluit loonbegrip (MIDDEL: het besluit geldt
     "voor de toepassing van artikel 673, tweede lid");
  2. elke regel HALF_UP op centen, geen tussentijdse afronding (MIDDEL: volgt uit de officiële voorbeelden, € 333,33);
  3. volgorde: **eerst het percentage urenvermindering, dan het maximum, dan de aftrek** (zekerheid **LAAG**: de
     volgorde van urenvermindering en maximum staat niet in de bron). Grondslag: BW 7:673 lid 2 geeft alleen het
     bedrag en het maximum ("De transitievergoeding bedraagt maximaal € 102.000,00 of een bedrag gelijk aan ten
     hoogste het loon over twaalf maanden indien dat loon hoger is dan dat bedrag"); de vergoeding bij gedeeltelijk
     ontslag (urenvermindering) staat niet in de wettekst. **Besluit van de operator D-F807 (21-10-2026,
     `docs/BESLUITEN.md` §18):** eerst de urenvermindering, dan het maximum, omdat dat behoudend is voor de werknemer
     (nooit minder dan de vergoeding over het vervallen deel; `min(bruto, max) × f ≤ min(bruto × f, max)`). Tot
     20-10-2026 rekende de kern andersom (eerst het maximum; F807). De aanname staat in de uitkomst
     (`AANNAME_UREN`), het tussenbedrag in `Uitkomst::na_urenvermindering`. De volgorde maximum en aftrek blijft die
     van de wettekst (lid 2 vóór lid 5 en 6; LAAG, `AANNAME_VOLGORDE`);
  4. overgangsrecht (HOOG, letterlijk Wet werk en zekerheid art. XXII lid 8, BWBR0035254): een eerdere overeenkomst
     telt niet mee na een tussenpoos van **meer dan** drie maanden (of langer dan de cao-tussenpoos) als zij vóór
     1-7-2012 eindigde, of vóór 1-7-2015 eindigde en binnen zes maanden een overeenkomst voor onbepaalde tijd volgde;
     de eerdere samenvatting van Rijksoverheid ("3 maanden of langer", voor alle contracten vóór 1-7-2015) is te ruim;
  5. het salaris over het resterende deel komt van de gebruiker (welke componenten meetellen is `ONBEKEND`);
  6. een tussenpoos telt vanaf de dag na het einde (een einde op 30 juni en een nieuw begin op 1 januari is precies
     zes maanden); een maand vanaf de 29e–31e loopt tot dezelfde dag of het maandeinde (niet geregeld, gemeld; sinds
     20-10-2026 ook gemeld als de tussenpoos op de 29e–31e begint, F805).
- **`ONBEKEND` (blokkeert of vraagt invoer, geen standaard):** het optellen van losse dagen over meerdere overeenkomsten
  met tussenpozen (de gebruiker vult de duur in); de definitie van "gemiddelde omvang" per maand voor lid 4a; de
  voorverlenging van de referteperiode bij opvolgende overeenkomsten (Regeling art. 2 lid 3 tegenover Besluit art. 2
  lid 2); het vaste maximum voor 2027 (verschijnt meestal half december). Sinds besluit D-F800 (21-10-2026) staan
  de bedragen 2020–2026 in een eigen tabel `data/loon/civiele-bedragen.csv` (zie hieronder); vóór 2020 gold een andere
  rekenregel (BW 7:673 lid 2 in de toestand van 15-11-2019: per periode van zes maanden), die niet is gebouwd.
- **Bevindingen (REPORTED):** rijksoverheid.nl noemt € 102.000 als maximum "in 2025"; de Staatscourant (2024, 42068)
  geeft € 98.000 (LOW; de data gebruiken de Staatscourant). Het Besluit loonbegrip art. 2 lid 4 verwijst na de
  vernummering van 2020 naar "het tweede lid", bedoeld is het derde (INFORMATIONAL).
- **Zekerheid:** HOOG voor de formules, het loonbegrip, de indeling van de looncomponenten, lid 4 en het maximum 2026;
  MIDDEL en LAAG zoals hierboven.
- **Sceptische review (20-10-2026, aparte agent, alleen lezen):** 2 HIGH (overgangsrecht te ruim; tussenpoosgrens een dag te
  vroeg bij een maandeinde), 4 MEDIUM (halve cent door twee afgekapte delingen; aannames van keten en duur niet in de
  uitkomst; rekenvoorschrift alleen in de scratchpad; ontbrekende randtests), 5 LOW. Opgelost: alle HIGH en MEDIUM,
  en R6 (maandeinde gemeld), R7 (bron en status van het maximum in de uitkomst), R9 (foutpaden en meldingen), R10
  (vakantiebijslag naar rato). Gemeld: F800 (op de tak R8/F8) — het vaste maximum hangt aan de loonheffingsversie van het jaar, zodat
  einddatums vóór 2026 nu blokkeren terwijl de bedragen bekend zijn (LOW, REPORTED; vraagt een eigen versiebeheer
  voor civiele bedragen).
- **Besluit van de operator D-F800 (21-10-2026, `docs/BESLUITEN.md` §18): civiele bedragen los van de
  loonheffingsversies.** Het vaste maximum hangt niet meer aan de versie van de loonheffingsparameters, maar staat in
  `data/loon/civiele-bedragen.csv` met `geldig_van`/`geldig_tot` over de einddatum (lid 3: "Het gewijzigde bedrag is
  uitsluitend van toepassing indien de arbeidsovereenkomst op of na de datum van de wijziging eindigt"). Bronnen
  (letterlijk gecontroleerd, zekerheid **HOOG**): per jaar de regeling in de Staatscourant die "In artikel 673,
  tweede lid, van Boek 7 van het Burgerlijk Wetboek" het bedrag vervangt, met in de toelichting "met ingang van
  1 januari <jaar> het bedrag van € … gewijzigd in € …": Stcrt. 2019, 69523 (2020: € 83.000), 2020, 66672 (2021:
  € 84.000), 2021, 49951 (2022: € 86.000), 2022, 35085 (2023: € 89.000), 2023, 35303 (2024: € 94.000), 2024, 42068
  (2025: € 98.000) en 2025, 43567 (2026: € 102.000), via `repository.overheid.nl` (officielebekendmakingen.nl). De
  geconsolideerde BWB-toestanden van Boek 7 per 1 januari (BWBR0005290, 2020–2026) noemen dezelfde bedragen en
  dezelfde Staatscouranten als bron van de wijziging. Een periode loopt tot de dag vóór de volgende; de laatste tot
  31-12-2026 (lid 3: "telkens met ingang van 1 januari"). Status `geverifieerd` via de onafhankelijke tweede controle
  (`tools/loon/tweede_controle_lezer.py`, besluit D-F801; uitgevoerd in dezelfde sessie als de generator, met andere
  lezers). `transitievergoeding.csv` blijft als bevroren deel van de uitgebrachte versie `2026-definitief`, zodat de
  versiehash niet verandert; de kern leest het niet meer. Voor een einddatum vóór 2026 meldt de uitkomst dat het
  overgangsrecht van de Wet arbeidsmarkt in balans en eerdere versies van het Besluit loonbegrip niet zijn
  beoordeeld (`AANNAME_EERDER_JAAR`, MIDDEL).
- **Status:** BESLOTEN op onderzoek; gebouwd, tests geslaagd (zie `VOORTGANG.md`); scherm en koppeling nog niet.

## 14. Verkoopkanalen — fiscaal onderzoek KV (`BESLOTEN` 20-10-2026)

**Aanleiding.** Op 20-10-2026 besliste de operator dat de fiscale punten uit
[`KOPPELINGEN-VERKOOPKANALEN-FO.md`](KOPPELINGEN-VERKOOPKANALEN-FO.md) §14 eerst fiscaal moeten worden onderzocht
(`docs/BESLUITEN.md` §12: KV-B4, KV-B5, KV-D1, KV-D2, KV-E2, KV-E3, KV-E4, KV-F1, KV-H4 en KV-H5). Het onderzoek is
dezelfde dag gedaan door twee onderzoeksagents, alleen in officiële bronnen. De regisseur heeft twee citaten
nagelezen in de officiële XML van de wetten (W-OB art. 8 lid 6 en art. 29 lid 2; W-UBOB art. 5a).

**Status.** Elk punt hieronder was eerst **VOORGESTELD** en is op 20-10-2026 door de operator **aanvaard**
(`docs/BESLUITEN.md` KV-FISC, opdracht "Implementeer alles"). Dat betekent:

- **KV-B4:** invariant I2 in `CLAUDE.md` §0.6 is aangepast. Afronden op het factuurtotaal per tarief is toegestaan als
  de administratie die methode kiest, één methode per administratie. De standaard blijft *per regel*: de bron geeft
  geen standaard.
- **KV-E4:** gedeeltelijk crediteren wordt gebouwd als nieuwe app-functie N4 (ontwerp verkoopkanalen §7.6), met het
  tarief van de oorspronkelijke regel. Het is een contractwijziging en vraagt een expert-review.
- **KV-D1:** de code `INKOOP-VRIJGESTELD` is toegevoegd aan `data/btw/btw-codes-2026.csv` (`te-valideren`).
  `INKOOP-EU-DIENST-21` (RA-02, rubriek 4b, aftrekbaar in 5b) is op 20-10-2026 toegevoegd (`te-valideren`). De
  inkoopkern en de aangifte weigeren deze code nog tot de verleggingsberekening van RA-11 is gebouwd. Rekening
  `7002` uit RA-02 volgt met werkpakket WP1.
- Seed-data blijft `te-valideren` (CLAUDE.md §0.7 D8). Een besluit maakt data niet vanzelf geverifieerd.
- Wat als ONBEKEND staat, blijft ONBEKEND en wordt in de app zo getoond.

**Beperkingen van het onderzoek:**

- EUR-Lex en Curia waren niet bereikbaar. Bij deel 1 is de oorspronkelijke tekst van de BTW-richtlijn uit 2006 gelezen
  via het Publicatiebureau, niet de geconsolideerde tekst.
- Het Besluit administratieve verplichtingen OB is voor ongeveer 73% gelezen.
- Wat elders in deze paragraaf als ONBEKEND staat, blijft ONBEKEND.

### 14.1 Bronnen deel 1 (KV-B4, KV-B5, KV-E2, KV-E3, KV-E4)

| Code | Bron | URL | Hoe gelezen |
|---|---|---|---|
| W-OB | Wet OB 1968, toestand 2026-01-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002629/2026-01-01_0/xml/BWBR0002629_2026-01-01_0.xml | XML, letterlijk geëxtraheerd (art. 8, 13, 26, 29, 34c, 34d, 34f, 34g, 35a, 37, tabel II a post 6) |
| W-UBOB | Uitvoeringsbesluit OB 1968, toestand 2026-01-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002633/2026-01-01_0/xml/BWBR0002633_2026-01-01_0.xml | XML, letterlijk (art. 3, 5a, 12) |
| W-UBESCH | Uitvoeringsbeschikking OB 1968, toestand 2026-04-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002634/2026-04-01_0/xml/BWBR0002634_2026-04-01_0.xml | XML, letterlijk (art. 26, 31, 33) |
| W-BAVO* | Besluit administratieve verplichtingen omzetbelasting (BWBR0051015), geldend vanaf 09-05-2025 | https://wetten.overheid.nl/BWBR0051015/ | Via WebFetch (citaten max. 125 tekens per stuk, door het hulpmiddel letterlijk teruggegeven; de laatste 27 % van de pagina is niet gelezen) |
| W-BMH* | Besluit maatstaf van heffing omzetbelasting (BWBR0051568), 29-09-2025, geldend vanaf 07-10-2025 | https://wetten.overheid.nl/BWBR0051568/ | Via WebFetch |
| EU-45BIS* | Uitvoeringsverordening (EU) 2018/1912, invoeging art. 45 bis in Uitv.vo. 282/2011 (PB L 311 van 7-12-2018) | https://publications.europa.eu/resource/celex/32018R1912.NLD.xhtml | Volledige tekst, letterlijk |
| W-RL06* | BTW-richtlijn 2006/112/EG, **oorspronkelijke** tekst PB L 347 (niet de geconsolideerde) | http://publications.europa.eu/resource/cellar/ded2ee9c-f30e-4ed1-ab74-b2b7d7a7a6b6.0015.03/DOC_1 | Volledige tekst, letterlijk (art. 78, 90, 93, 203, 219) |
| BD-AFR | Btw-bedrag afronden | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/btw-bedrag_afronden | WebFetch (samenvatting) |
| BD-GOED* | Btw berekenen over goederen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/waarover_btw_berekenen/goederen/btw_berekenen_over_goederen | WebFetch |
| BD-COMBI* | Voorbeelden combinaties van goederen en diensten | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/waarover_btw_berekenen/combinatie_goederen_en_diensten/voorbeelden_combinaties_van_goederen_en_diensten | WebFetch |
| BD-FACTEIS* | Factuureisen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/factuureisen/ | WebFetch |
| BD-WIEFACT* | Wie zijn verplicht te factureren? | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/wie_zijn_verplicht_te_factureren | WebFetch |
| BD-FACT | Factuurstelsel | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/bereken_het_bedrag/hoe_berekent_u_het_btw_bedrag/factuurstelsel | WebFetch |
| BD-KAS | Kasstelsel | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/bereken_het_bedrag/hoe_berekent_u_het_btw_bedrag/kasstelsel/kasstelsel | WebFetch |
| BD-ICPBEWIJS* | Aantonen dat u goederen levert aan afnemers die aangifte doen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_naar_andere_eu_landen/administratie_bijhouden_van_goederen_en_diensten_naar_andere_eu-landen/aantonen_dat_u_goederen_levert_aan_afnemers_die_aangifte_doen/ | WebFetch |
| BD-VERVVERKL* | Vervoersverklaring bij afhaaltransacties | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_naar_andere_eu_landen/administratie_bijhouden_van_goederen_en_diensten_naar_andere_eu-landen/aantonen_dat_u_goederen_levert_aan_afnemers_die_aangifte_doen/vervoersverklaring_bij_afhaaltransacties | WebFetch |

**Niet te openen of onvolledig gelezen:**
- `https://eur-lex.europa.eu/legal-content/NL/TXT/HTML/?uri=CELEX:32018R1912`, `…CELEX:02011R0282-20250101` en `https://eur-lex.europa.eu/eli/reg_impl/2018/1912/oj/nld/html`: HTTP 202 met een lege pagina (botcontrole). Omweg: dezelfde tekst via het Publicatiebureau (EU-45BIS, W-RL06).
- `https://wetten.overheid.nl/BWBR0002629/` (Wet OB): WebFetch kapt af na art. 8; curl gaf een protocolfout. Omweg: de officiële BWB-XML (W-OB).
- `https://wetten.overheid.nl/BWBR0035935/` (oud besluit facturering): gelezen, maar **vervallen per 09-05-2025**; vervangen door W-BAVO. Niet als bron gebruikt.
- `https://zoek.officielebekendmakingen.nl/stcrt-2019-4897.html` (Belastingplan 2019, RvS-advies): alleen de eerste 100.000 tekens gelezen; daarin niets over creditnota's bij een tariefwijziging.
- W-RL06 is de **oorspronkelijke** richtlijntekst (2006). Dat de geciteerde artikelen 78, 90, 93, 203 en 219 sindsdien niet zijn gewijzigd, is **niet** gecontroleerd tegen de geconsolideerde tekst (EUR-Lex niet bereikbaar).
- Kennisgroepen Belastingdienst en HvJ EU: gezocht naar afronding en creditnota, niets bruikbaars gevonden; niet verder geraadpleegd.


### 14.2 Bronnen deel 2 (KV-D1, KV-D2, KV-F1, KV-H4, KV-H5)

| Code | Bron | URL | Geopend |
|---|---|---|---|
| W-OB | Wet op de omzetbelasting 1968, geldend 01-01-2026 | https://wetten.overheid.nl/BWBR0002629/2026-01-01 | ja (volledige tekst) |
| W-UBOB | Uitvoeringsbesluit omzetbelasting 1968 | https://wetten.overheid.nl/BWBR0002633/2026-01-01 | ja |
| W-UBSOB | Uitvoeringsbeschikking omzetbelasting 1968 | https://wetten.overheid.nl/BWBR0002634/2026-01-01 | ja (alleen doorzocht op koers, valuta en oninbaar: geen treffers) |
| BD-TOEL26 | Toelichting bij de btw-aangifte 2026 (OB 073-1T63FD, "Oktober 2026") | https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf | ja |
| BD-ONINB | Btw-teruggaaf door oninbare vorderingen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/aangifte_corrigeren/btw_terugvragen/teruggaaf_door_oninbare_vorderingen | ja |
| BD-BETVERK | Vrijstelling voor betalingsverkeer | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/financiele_diensten_en_verzekeringen/vrijstelling_voor_betalingsverkeer | ja |
| BD-EUAANG | Aangifte doen van goederen en diensten uit een ander EU-land | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_afnemen_uit_andere_eu_landen/aangifte_doen/aangifte-doen-van-goederen-en-diensten-uit-andere-eu-landen | ja |
| BD-PLATFORM | Ik lever goederen via een platform | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-goederen-platform | ja |
| KG-PLAT | KG:210:2025:7 Platformfictie (25-04-2025) | https://kennisgroepen.belastingdienst.nl/publicaties/kg21020257-platformfictie/ | ja |
| BD-VOUCHER | Vouchers, zegels en waardebonnen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/bijzondere_regelingen/vouchers-zegels-waardebonnen/vouchers-zegels-waardebonnen | ja |
| BD-INVOER | Btw berekenen bij invoer van goederen uit landen buiten de EU | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/zakendoen_buiten_de_eu/btw_berekenen/btw_berekenen_bij_invoer_goederen_uit_niet_eu_landen | ja |

**Niet te openen of niet geopend:**

- EUR-Lex (BTW-richtlijn 2006/112/EG, geconsolideerd en origineel): `https://eur-lex.europa.eu/legal-content/NL/TXT/HTML/?uri=CELEX:02006L0112-20250414`
  en `...CELEX:32006L0112` gaven HTTP 202 zonder inhoud (botcontrole), ook via WebFetch. Art. 14bis, 30bis–30quater, 91
  en 135 BTW-richtlijn en Uitvoeringsverordening 282/2011 zijn daarom **niet letterlijk gelezen**. Er is gesteund op de
  Nederlandse omzetting.
- Curia/InfoCuria (HvJ EU): `https://curia.europa.eu/juris/document/document.jsf?docid=181642&doclang=NL` leidt naar
  `infocuria.curia.europa.eu` en geeft alleen "RPEX" (JavaScript-controle). Er is **geen** rechtspraak gebruikt.
- Niet geraadpleegd: het "Besluit heffing van omzetbelasting ter zake van vouchers, waardebonnen en zegels" (BD-VOUCHER
  verwijst ernaar) en het hulpmiddel "Wisselkoers checken" van de Douane.
- Geen Kennisgroep-standpunt gevonden over betaaldienstverleners, creditcardkosten of iDEAL (zoektocht op
  kennisgroepen.belastingdienst.nl en belastingdienst.nl). Dat de zoektocht niets vond, bewijst niet dat zo'n standpunt
  niet bestaat (G2).


### 14.3 Voorstellen

<a id="kv-b4"></a>
#### KV-B4 — Afronding van de btw: per regel of op het totaal, en welk bedrag de boekhouding volgt

- **Vraag:** Een webshop rondt de btw af op het ordertotaal; de rekenkern rondt per regel HALF_UP (I2). Mag dat, welk bedrag is verschuldigd, en welk bedrag volgt de boekhouding?
- **Besluit (voorstel):**
  1. **Beide methoden zijn wettelijk toegestaan**: per levering of dienst afronden, óf afronden op het totaal van een aantal prestaties samen. Afronding is rekenkundig op centen (≥ 0,005 omhoog). De ondernemer volgt **één consistente gedragslijn** en mag niet beide methoden gebruiken. Dit geldt ook bij prijzen inclusief btw.
  2. **Verschuldigd** is de btw over de vergoeding (art. 8 W-OB) volgens de gekozen methode. Vermeldt een factuur aan een **ondernemer** méér btw dan zo verschuldigd is, dan is dat meerdere óók verschuldigd (art. 37 W-OB). Bij een factuur aan een **particulier** is art. 37 niet van toepassing (W-BAVO 4.1).
  3. **De boekhouding volgt het bedrag op de factuur** als het verschil volledig wordt verklaard door de totaalmethode (de app rekent dat na: btw = HALF_UP(tarief × som van de vergoedingen per tarief)). Een verschil dat geen van beide methoden verklaart, blijft *Hulp nodig*.
  4. **Conflict met invariant I2** ("nooit afronden op totalen"): de wet staat de totaalmethode uitdrukkelijk toe. I2 is dus strenger dan de wet. Voor modus (b) "factuur van de webshop" moet de operator I2 verruimen tot "afronden per regel **of** op het factuurtotaal per tarief, één keuze per administratie". Zonder dat besluit blijft elk verschil *Hulp nodig*.
  5. "Niet beide methoden": er is geen bron voor de vraag of dat per ondernemer, per administratie of per facturatiesysteem geldt. Behoudend: één methode per administratie. Gebruikt de webshop een andere methode dan de eigen facturen, dan volgt een melding.
- **Zekerheid:** HOOG (1: beide methoden, rekenkundig, consistent; 2: art. 37, en niet bij particulieren); MIDDEL (3: het nareken-criterium; de groepering per tarief is afgeleid); LAAG/ONBEKEND (5: reikwijdte van "consistent").
- **Bronnen:**
  - W-UBOB art. 5a: "wordt het bedrag van de verschuldigde belasting rekenkundig afgerond op centen".
  - W-BAVO 3.3.5: "Het staat de leverancier vrij per levering van een goed of per verrichte dienst de belasting te berekenen" … "óf de afronding toe te passen op het totaalbedrag van een aantal prestaties samen." / "De ondernemer moet daarbij een consistente gedragslijn volgen." / "Het is niet toegestaan beide afrondingsmethoden te gebruiken." / "geldt ook als de verschuldigde btw wordt berekend uit een prijs inclusief btw."
  - W-OB art. 37: "Hij die op een factuur op enigerlei wijze melding maakt van omzetbelasting welke hij, anders dan op grond van dit artikel, niet verschuldigd is geworden, wordt die belasting verschuldigd op het tijdstip waarop hij die factuur heeft uitgereikt".
  - W-BAVO 4.1: "Als op een factuur aan een particulier ‘omzetbelasting’ of ‘btw’ is vermeld, is artikel 37 niet van toepassing."
  - W-RL06 art. 203: "De BTW is verschuldigd door eenieder die deze belasting op een factuur vermeldt."
  - BD-AFR: dezelfde twee methoden, niet combineren, vaste lijn (samenvatting, niet letterlijk).
- **Instelling:** S42 (§15.10), "Afrondingsmethode btw" per administratie: *per regel* / *per factuurtotaal per tarief*. **Geen standaard uit de bron**; behoudend blijft *per regel* (huidig gedrag) tot de operator kiest. Per verbinding: "webshop rondt af op totaal" ja/nee, met de melding uit punt 5.
- **Wijzigingen:** besluit van de operator over I2 (CLAUDE.md §0.6) en daarna `TECHNIEK-ONTWERP.md`; `crates/boekhoud-core` een functie die de btw volgens beide methoden narekent en het verschil verklaart; FO §5.4 punt 2 en §10.4; I8/ICP-totaal moet dezelfde methode volgen. **Gebouwd 21-10-2026 (WP-KV-B1):** de instelling staat op *Instellingen — Administratie* (migratie 055), elke factuur bewaart haar methode (I3), het tariefsubtotaal op de factuur toont de afronding per tarief en zowel **P01** als **P05** van de btw-aangifte rekenen de vastgelegde methode per post na (P05 groepeert daarvoor de nettobedragen per codeversie).
- **Status:** BESLOTEN (research 20-10-2026; aanvaard door de operator 20-10-2026, `docs/BESLUITEN.md` KV-FISC).

<a id="kv-b5"></a>
#### KV-B5 — Btw over doorberekende verzendkosten

- **Vraag:** Volgen doorberekende verzendkosten de hoofdprestatie, en hoe bij een order met goederen tegen 9 % én 21 %?
- **Besluit (voorstel):**
  1. Verzendkosten die de verkoper doorberekent, horen **bij de vergoeding** van de levering. Er is **geen** doorlopende post als de bezorging voor rekening en risico van de verkoper is.
  2. **Het tarief volgt de goederen.** Bij **gemengde tarieven** wordt de btw over de verzendkosten berekend **naar verhouding van de vergoedingen van de goederen**. Voorbeeld van de berekening (geen bronvoorbeeld): goederen € 60 tegen 9 % en € 40 tegen 21 %, verzending € 5 → € 3,00 tegen 9 % en € 2,00 tegen 21 %.
  3. "Vergoedingen" is exclusief btw (definitie art. 8 lid 2 W-OB). De verdeling gebeurt dus op de bedragen exclusief btw.
  4. Afronding van de verdeling (centen die overblijven): **geen bron**. Ontwerpvoorstel: deelbedragen HALF_UP, het restcent naar de grootste tariefgroep, en het detail zichtbaar maken.
  5. Een order met 0 %-goederen (ICP) of vrijgestelde goederen in de mix: de verhoudingsregel volgt uit dezelfde bron, maar wordt hier niet apart behandeld. Behoudend: *Hulp nodig*.
  6. Bezorging via een **afzonderlijke overeenkomst** (art. 78, tweede alinea RL: "mogen de lidstaten"): een Nederlandse invulling is niet gevonden. ONBEKEND; *Hulp nodig*.
- **Zekerheid:** HOOG (1, 2); MIDDEL (3); LAAG (4, ontwerpkeuze); ONBEKEND (5, 6).
- **Bronnen:**
  - W-OB art. 8 lid 2: "De vergoeding is het totale bedrag dat … ter zake van de levering of de dienst in rekening wordt gebracht, de omzetbelasting niet daaronder begrepen."
  - W-RL06 art. 78: "In de maatstaf van heffing moeten de volgende elementen worden opgenomen: … b) bijkomende kosten, zoals kosten van commissie, verpakking, vervoer en verzekering, die de leverancier de afnemer in rekening brengt."
  - W-BMH par. 3.1: geen doorlopende post bij "kosten van bezorging van goederen bij de klant, als de bezorging voor rekening en risico van de verkoper is." / "In dat geval maken die kosten deel uit van de vergoeding".
  - BD-GOED: "Het totaalbedrag is inclusief diverse kosten, zoals verzendkosten, bezorgkosten, reiskosten, telefoonkosten en verpakkingskosten (behalve statiegeld)."
  - BD-COMBI: "Dan geldt voor de bezorgkosten hetzelfde tarief als voor de goederen." / "Gelden voor de goederen verschillende tarieven?" "Dan berekent u de btw over de bezorgkosten naar verhouding van de vergoedingen van de goederen."
- **Instelling:** geen keuze nodig: de regel is een wettelijke uitkomst. De huidige instelling "één btw-code voor verzendkosten per verbinding" (FO §5.4 punt 4) vervalt voor gewone verzending. Alleen voor punt 6 kiest de gebruiker.
- **Wijzigingen:** FO §5.4 punt 4 en §5.7; rekenkern een verdeelfunctie (verzendregel → deelregels per tarief, naar verhouding van de vergoedingen exclusief btw) met property-tests (som van de delen = verzendbedrag); vergelijking met de btw van de webshop (een webshop die 21 % over alle verzendkosten rekent → btw-verschil, KV-B4 punt 2); `GENERATIE-CATALOGUS.md`.
- **Status:** BESLOTEN (research 20-10-2026; aanvaard door de operator 20-10-2026, `docs/BESLUITEN.md` KV-FISC).

<a id="kv-e2"></a>
#### KV-E2 — Factuurvereisten, factuur van de webshop en het verschuldigdheidsmoment

- **Vraag:** (a) Factuur aan een particulier: verplicht, met naam en adres? (b) Mag de factuur van het webshopsysteem met een eigen nummerreeks gelden? (c) Wanneer is de btw verschuldigd, en wat betekent dat voor het moment van overnemen?
- **Besluit (voorstel):**
  - **(a)** Er is **geen factuurplicht** bij leveringen aan particulieren in Nederland. De plicht geldt voor ondernemers en rechtspersonen. Uitzonderingen: (i) intracommunautaire afstandsverkopen **zonder** de Unieregeling (dan gelden de factuurregels van het land waar de btw verschuldigd is); (ii) nieuwe vervoermiddelen; (iii) vooruitbetalingen vóór zulke leveringen. Detailhandel (de webwinkel telt als winkelier) factureert alleen op verzoek, tenzij hij weet dat de afnemer ondernemer is. Een volledige factuur vermeldt "de volledige naam en het volledige adres van de ondernemer en zijn afnemer". Een vereenvoudigde factuur (≤ € 100) vraagt geen gegevens van de afnemer, maar is niet toegestaan bij afstandsverkopen zonder Unieregeling en bij ICP. Of een **vrijwillige** factuur aan een particulier aan alle eisen van art. 35a moet voldoen: geen bron gevonden. Behoudend: ja.
    → De verzameldebiteur zonder naam en adres is mogelijk zolang er **geen factuur** wordt uitgereikt. Reikt de app in modus (a) wél een factuur uit van meer dan € 100, dan staan naam en adres erop.
  - **(b)** Ja. Een factuur mag in naam en voor rekening van de ondernemer door een derde worden uitgereikt. De ondernemer blijft aansprakelijk voor de juistheid. Het nummer is "opeenvolgend … met één of meer reeksen" en elk nummer komt maar één keer voor. De webshopreeks is dus een eigen reeks. De app bewaart het nummer met een reeksaanduiding per verbinding, zodat het uniek is. Gaten of dubbele nummers in de webshopreeks → melding.
  - **(c)** Verschuldigdheid:
    - met factuurplicht (B2B): bij uitreiking van de factuur, uiterlijk op de 15e van de maand na de levering (art. 13 lid 1 a en art. 34g);
    - zonder factuurplicht (particulier): bij de levering (art. 13 lid 1 b);
    - in beide gevallen **uiterlijk bij ontvangst** van (een deel van) de vergoeding (art. 13 lid 2). Wordt vooraf betaald, dan is de btw over het betaalde deel verschuldigd op de betaaldatum;
    - **kasstelsel**: winkeliers (en dus webwinkels) die niet aan ondernemers plegen te leveren (≥ 80 % niet-ondernemers), zijn aangewezen. Zij zijn de btw verschuldigd bij ontvangst, tenzij hun administratie toont dat ze de aanwijzing niet gebruiken.
    → **Het moment van overnemen is een technische keuze en geen fiscaal moment.** Het btw-tijdvak volgt uit de gegevens van de order: kasstelsel → betaaldatum; factuurstelsel → de vroegste van betaaldatum en leverdatum (B2C), of factuurdatum (begrensd door de 15e) en betaaldatum (B2B). Overnemen bij "betaald" is fiscaal veilig voor vooruitbetaalde orders. Bij "verzonden" moet de betaaldatum het tijdvak bepalen als die eerder ligt. Wanneer een postorderlevering precies "verricht" is, is in dit onderzoek niet bepaald (ONBEKEND).
- **Zekerheid:** HOOG (a: geen plicht B2C, de uitzonderingen, art. 35a lid 1 e, art. 34d; b; c: art. 13, 34g, 26, kasstelsel-aanwijzing); MIDDEL (de afleiding voor het tijdvak per order; webwinkel = winkelier); ONBEKEND (vrijwillige B2C-factuur, leveringsmoment bij verzending).
- **Bronnen:**
  - W-OB art. 34c lid 1: een factuur voor "a. de goederenleveringen of diensten die hij heeft verricht voor een andere ondernemer of een rechtspersoon"; "b. de goederenleveringen, bedoeld in artikel 5a, eerste lid, onderdeel a, behalve wanneer een ondernemer gebruik maakt van de Unieregeling"; uitreiking "door hemzelf dan wel, in zijn naam en voor zijn rekening, door zijn afnemer of een derde".
  - W-OB art. 35a lid 1 b: "een opeenvolgend nummer, met één of meer reeksen, waardoor de factuur eenduidig wordt geïdentificeerd"; e: "de volledige naam en het volledige adres van de ondernemer en zijn afnemer".
  - W-OB art. 34d lid 1 a: vereenvoudigd "wanneer het bedrag van de factuur niet hoger is dan € 100"; lid 2: niet bij art. 34c lid 1 b en c.
  - W-OB art. 13 lid 1 a, lid 1 b en lid 2: "uiterlijk verschuldigd op het tijdstip waarop de vergoeding geheel of gedeeltelijk wordt ontvangen"; art. 34g: "uiterlijk op de vijftiende dag van de maand volgende op die waarin de goederenlevering of de dienst is verricht".
  - W-OB art. 26; W-UBESCH art. 26 lid 1 a 1° "winkeliers", lid 2.
  - W-BAVO 3.1.1: "aan hun afnemers pas een factuur uit te reiken als die afnemers (ondernemers) daar om vragen"; 3.2: "blijft in alle gevallen aansprakelijk voor de juistheid van de factuur"; 3.4.1: "Geautomatiseerde systemen maken voor de nummering gebruik van reeksen"; 5.1: "De exploitant van een webwinkel geldt in dit verband ook als een winkelier."
  - BD-WIEFACT: "Dan bent u niet verplicht een factuur uit te reiken"; zonder Unieregeling "gelden de regels voor facturering van het land waar u btw moet betalen."
  - BD-FACTEIS: "Elk factuurnummer mag maar 1 keer voorkomen."
  - BD-FACT: "De datum van de factuur bepaalt in welk tijdvak u de btw moet aangeven."
  - BD-KAS: "daadwerkelijk zijn bijgeboekt op uw bankrekening of ontvangen zijn in uw kas".
- **Instelling:** "Wie factureert" blijft een keuze van de gebruiker, zonder standaard. "Moment van overnemen" blijft een keuze; de app toont dat het tijdvak uit de betaal- en leverdatum volgt. Kasstelsel: de bestaande `btw_vlag.kasstelsel`.
- **Wijzigingen:** FO §5.6 punt 1 (verzameldebiteur toegestaan zonder factuur; met een factuur > € 100 naam en adres), §10.3 (tekst bij beide instellingen), §10.4; `boekhoud_core::peilmoment` met als invoer betaaldatum en leverdatum per order; een reeksaanduiding per verbinding bij N1; een controle op gaten en dubbele nummers.
- **Status:** BESLOTEN (research 20-10-2026; aanvaard door de operator 20-10-2026, `docs/BESLUITEN.md` KV-FISC).

<a id="kv-e3"></a>
#### KV-E3 — Bewijs van vervoer bij een intracommunautaire levering (0 %)

- **Vraag:** Is een vervoersbewijs nodig voor het 0 %-tarief bij ICP, en wat moet de administratie vastleggen?
- **Besluit (voorstel):**
  1. **Nederlandse eis:** het 0 %-tarief geldt alleen als de toepasselijkheid "uit boeken en bescheiden blijkt". Daarnaast moet de ondernemer (i) het btw-id van de afnemer uit een andere lidstaat hebben, (ii) de ICP-opgaaf indienen en (iii) de afnemer daarop correct vermelden. Het vervoer naar een andere lidstaat is een voorwaarde van tabel II a post 6 en moet dus aantoonbaar zijn.
  2. **EU-vermoeden (art. 45 bis):** dit is een **weerlegbaar vermoeden** dat het vervoer heeft plaatsgevonden. Het is geen exclusieve bewijsregel. Andere bewijsmiddelen blijven mogelijk, maar zonder vermoeden.
     - Vervoer door of voor de verkoper: twee niet-tegenstrijdige vervoersdocumenten (lid 3 a), of één vervoersdocument plus één document uit lid 3 b. Die documenten komen van twee partijen die onafhankelijk zijn van elkaar, van de verkoper en van de afnemer.
     - Vervoer door de afnemer: daarnaast een schriftelijke verklaring van de afnemer (met datum, naam en adres, hoeveelheid en aard, datum en plaats van aankomst, en wie de goederen aanvaardt), uiterlijk op de 10e van de maand na de levering.
  3. **Belastingdienst:** noemt als voorbeeld een vervoersverzekering, de CMR en een vervoersverklaring. Bij afhalen: een verklaring met naam, kenteken, factuurnummer, plaats van bestemming en een toezegging van nadere informatie.
  4. Of een track-and-tracebewijs van een pakketdienst een "document met betrekking tot het vervoer" is: niet in de bron. Lid 3 a noemt wel "een factuur van de vervoerder" (ONBEKEND).
  5. **Vastleggen per ICP-order:** het btw-id en de VIES-uitkomst (bestaat al); de vervoerswijze (verkoper of afnemer); de bijlagen met bewijs en een soort per bijlage (3 a / 3 b / verklaring afnemer); de datum van ontvangst van de verklaring; naam, adres en btw-id in de factuuraantekening (W-UBESCH art. 31 lid 2 b). Bij een ICP-factuur is geen vereenvoudigde factuur toegestaan.
- **Zekerheid:** HOOG (1, 2, 3); ONBEKEND (4); MIDDEL (5, afgeleid van 1–3). Of een ontbrekend bewijs het **boeken** moet blokkeren of alleen de **aangifte**: geen bron (ontwerpkeuze, LAAG).
- **Bronnen:**
  - W-UBOB art. 12 lid 1: "geldt slechts, indien de toepasselijkheid van dat tarief uit boeken en bescheiden blijkt"; lid 2 a 2°: "beschikt over het btw-identificatienummer van degene die de goederen afneemt …; voldoet aan de verplichting om een lijst in te dienen, bedoeld in artikel 37a van de wet; en op die lijst opgave doet van de gegevens".
  - W-OB tabel II a post 6: "goederen die worden vervoerd naar een andere lidstaat, wanneer deze goederen aldaar zijn onderworpen aan heffing van belasting ter zake van intracommunautaire verwerving".
  - EU-45BIS lid 1 a: "ten minste twee niet-tegenstrijdige bewijsstukken als bedoeld in lid 3, onder a), afgegeven door twee verschillende partijen die onafhankelijk zijn van elkaar, van de verkoper en van de afnemer"; lid 2: "Een belastingdienst kan een vermoeden uit hoofde van lid 1 weerleggen."; lid 3 a: "een ondertekend CMR-document of een ondertekende CMR-vrachtbrief, een cognossement, een factuur voor het luchtvrachtvervoer van de goederen of een factuur van de vervoerder"; lid 3 b: verzekeringsovereenkomst of bankdocumenten, officiële documenten (notaris), ontvangstbewijs van een entrepothouder; lid 1 b: verklaring "uiterlijk op de tiende dag van de maand volgende op de levering".
  - BD-ICPBEWIJS: "U moet ook kunnen aantonen dat de goederen Nederland hebben verlaten en zijn vervoerd naar een ander EU-land."
  - BD-VERVVERKL: "het kenteken van het voertuig waarmee de goederen worden vervoerd", "uw factuurnummer", "de plaats van bestemming".
  - W-UBESCH art. 33 lid 3 b; W-OB art. 34d lid 2.
- **Instelling:** geen; dit zijn wettelijke eisen. Voorstel voor de operator (geen bron): 0 % mag worden voorgesteld met een geldige VIES-status (FO §5.4 punt 7). Een ICP-order zonder bewijsbijlage wordt een **blokkerend controlepunt vóór de aangifte en de ICP-opgaaf**, niet vóór het boeken.
- **Wijzigingen:** FO §5.4 punt 7 (de `TE VALIDEREN`-zin vervangen); een bijlagesoort "vervoersbewijs" met classificatie; een controlepunt in `data/belasting/btw-controlepunten.csv` (nieuw nummer, `te-valideren`); de soort vervoer per order; een herinnering op de 10e voor de afnemersverklaring.
- **Status:** BESLOTEN (research 20-10-2026; aanvaard door de operator 20-10-2026, `docs/BESLUITEN.md` KV-FISC).

<a id="kv-e4"></a>
#### KV-E4 — Creditnota bij een gedeeltelijke retour of een prijsvermindering

- **Vraag:** Welk tarief geldt, welke eisen gelden voor een creditnota, mag gedeeltelijk worden gecrediteerd, en mag "volledig crediteren en opnieuw factureren"?
- **Besluit (voorstel):**
  1. **Gedeeltelijk crediteren is toegestaan.** De wet verlaagt de maatstaf "dienovereenkomstig" bij gehele of gedeeltelijke annulering, niet-betaling of prijsvermindering. Een document dat wijzigingen aanbrengt in de oorspronkelijke factuur en daar specifiek en ondubbelzinnig naar verwijst, geldt als factuur.
  2. **Tarief:** het tarief van de **oorspronkelijke levering** per gecrediteerde regel. Dit is afgeleid: het tarief is dat van het tijdstip van het belastbare feit (art. 93 RL), en de vermindering corrigeert de maatstaf van díe handeling. Een letterlijke Belastingdienst-bron is niet gevonden. Bij een korting over de hele order met gemengde tarieven wordt naar verhouding verdeeld, net als bij KV-B5 (afgeleid, LAAG).
  3. **Eisen aan de creditnota:** een eigen datum en een eigen nummer in een reeks; een specifieke en ondubbelzinnige verwijzing naar de oorspronkelijke factuur; vermelding van de wijzigingen; samen met de oorspronkelijke factuur alle verplichte gegevens. In de oorspronkelijke factuur moet "(alsnog)" een verwijzing naar de creditnota staan. In de praktijk legt de app die koppeling vast in de administratie; de uitgereikte factuur blijft onveranderd (I4). Of een aantekening in de administratie voldoet als die "verwijzing", is niet in de bron (ONBEKEND). Een vereenvoudigde vorm is toegestaan (art. 34d lid 1 b), behalve bij ICP en afstandsverkopen zonder Unieregeling.
  4. **Volledig crediteren en opnieuw factureren** is een toegestane werkwijze. "Leidt de aanpassing van de factuur tot terugname van de oorspronkelijke factuur dan treedt de aanvullende factuur daarvoor in de plaats." Of de nieuwe factuur het tijdvak of de leverdatum van de oorspronkelijke levering behoudt: niet onderzocht (ONBEKEND). Voorkeur: gedeeltelijke creditnota, omdat die het minst raakt.
  5. **Tijdvak van de correctie:** het tijdvak waarin de vermindering vaststaat (art. 29 lid 2 en 4), dus in de eerste open periode (sluit aan op FO §5.5).
  6. **Let op, terugbetaling door een derde:** betaalt een ander dan de ondernemer de klant terug (bijvoorbeeld een marktplaats uit eigen middelen), dan is er **geen** recht op teruggaaf (art. 29 lid 3). Bron van de terugbetaling vastleggen; bij twijfel *Hulp nodig*.
  7. **Hogere prijs of extra regel** na de boeking: een **aanvullende factuur** met een verwijzing (W-BAVO 3.3.2). Het tarief en het tijdstip van de extra vergoeding zijn niet onderzocht (ONBEKEND).
- **Zekerheid:** HOOG (1, 3 behalve het verwijsdeel, 5, 6); MIDDEL (2, afgeleid; 4, toegestaan); ONBEKEND (verwijzing in de oorspronkelijke factuur na uitreiking; tijdvak bij herfacturering; 7 tarief/tijdstip).
- **Bronnen:**
  - W-OB art. 29 lid 1: "In geval van annulering, verbreking, ontbinding of gehele of gedeeltelijke niet-betaling, of in geval van prijsvermindering nadat de goederenlevering of dienst is verricht, wordt de maatstaf van heffing dienovereenkomstig verlaagd"; lid 2 (ontstaat "op het tijdstip waarop … de prijsvermindering komen vast te staan"); lid 3 ("geen recht op teruggaaf … voor zover aan de afnemer … terugbetaling wordt verricht door een ander dan de ondernemer"); lid 4.
  - W-OB art. 34f: "Ieder document of bericht dat wijzigingen aanbrengt in, en specifiek en ondubbelzinnig verwijst naar de oorspronkelijke factuur, geldt als factuur."; art. 35a lid 2 e ("met specifieke vermelding van de aangebrachte wijzigingen"); art. 34d lid 1 b en lid 2.
  - W-BAVO 3.3.2: "Datzelfde doet zich voor als een factuur wordt gecorrigeerd door middel van een creditfactuur." / "moet (alsnog) een verwijzing naar de andere factuur zijn opgenomen." / "dan treedt de aanvullende factuur daarvoor in de plaats."
  - W-RL06 art. 90 lid 1 (verlaging "dienovereenkomstig"); art. 93: "het tarief dat van kracht is op het tijdstip waarop het belastbare feit zich voordoet"; art. 219.
  - W-UBOB art. 3 (korting voor contante betaling; zie RA-34).
- **Instelling:** "Werkwijze bij een gedeeltelijke retour": *gedeeltelijke creditnota* (voorstel als standaard, omdat die het minst raakt; geen bronstandaard) / *volledig crediteren en opnieuw factureren*.
- **Wijzigingen:** FO §2.3 en §5.5 (gedeeltelijk crediteren bouwen); `verkoop.rs`: gedeeltelijke creditfactuur per regel met het tarief van de oorspronkelijke regel en een verplichte verwijzing; veld "terugbetaald door" (ondernemer / derde); `GENERATIE-CATALOGUS.md`. **Contractwijziging → expert-review.**
- **Status:** BESLOTEN (research 20-10-2026; aanvaard door de operator 20-10-2026, `docs/BESLUITEN.md` KV-FISC).

<a id="kv-d1"></a>
#### KV-D1 — Btw over de kosten van buitenlandse betaalproviders (Stripe, PayPal)

- **Vraag:** zijn de transactiekosten van Stripe (Ierland) en PayPal (Luxemburg) vrijgesteld als betalingsverkeer, of
  belast en verlegd (4b)? Welke inkoopcode past?
- **Besluit (voorstel):**
  1. Plaats van de dienst is Nederland (B2B-hoofdregel, W-OB art. 6 lid 1). Of de dienst **vrijgesteld** of **belast**
     is, volgt uit Nederlands recht (W-OB art. 11 lid 1 onderdeel j onder 2°). De app beslist dat **niet** zelf.
  2. De app volgt de kostenfactuur en laat de gebruiker per provider kiezen tussen twee codes:
     - **belast en verlegd** → 21% over de kosten in rubriek **4b** (grondslag en btw) en dezelfde btw als voorbelasting
       in **5b**, voor zover aftrekbaar;
     - **vrijgesteld** → **niet aangeven**: geen rubriek, geen btw en geen voorbelasting.
  3. Zonder keuze blijft de factuur *Hulp nodig*, zoals nu (§9.2).
  4. De verleggingsgrondslag voor EU-diensten met de hoofdregel is **art. 12 lid 2** (de afnemer heeft een Nederlands
     btw-id), en anders art. 12 lid 3. Zie de bevinding hieronder.
- **Zekerheid:**
  - HOOG: plaats van dienst (art. 6 lid 1); verlegging en rubriek 4b/5b als de dienst belast is (art. 12 lid 2,
    BD-TOEL26 vraag 4b, BD-EUAANG); de tekst van de vrijstelling.
  - MIDDEL: een vrijgestelde dienst niet aangeven. Afgeleid: 4b noemt alleen diensten "die de btw naar u heeft verlegd",
    en BD-TOEL26 zegt bij 3b dat diensten "die in het land van uw afnemer zijn vrijgesteld" niet in de aangifte horen.
  - LAAG/ONBEKEND: of de kosten van Stripe en PayPal **in feite** onder de vrijstelling vallen. Er is geen standpunt
    van de Belastingdienst over betaaldienstverleners gevonden, en de HvJ-rechtspraak kon niet worden geopend. Wat er op
    de facturen van Stripe en PayPal staat, is ook ONBEKEND.
- **Bronnen:**
  - W-OB art. 11 lid 1 j 2°: "de handelingen, bemiddeling daaronder begrepen, betreffende giro- en
    rekeningcourantverkeer, deposito's, betalingen, overmakingen, schuldvorderingen, … met uitzondering van de
    invordering van schuldvorderingen";
  - W-OB art. 6 lid 1: "de plaats waar die ondernemer de zetel van zijn bedrijfsuitoefening heeft gevestigd";
  - W-OB art. 12 lid 2 (dienst als bedoeld in art. 6 lid 1, afnemer met een "btw-identificatienummer in Nederland");
  - W-OB art. 13 lid 1 a (verschuldigd "op het tijdstip waarop de dienst wordt verricht" bij art. 12 lid 2);
  - BD-BETVERK: vrijgesteld zijn onder meer "handelingen voor betaalrekeningen, … overmakingen" en "vergoedingen voor af-
    en bijschrijvingen";
  - BD-TOEL26 p. 14 (vraag 4b): "diensten afgenomen van een ondernemer uit een ander EU-land, die de btw naar u heeft
    verlegd";
  - BD-TOEL26 p. 13 (vraag 3b): "diensten die in het land van uw afnemer zijn vrijgesteld van btw" mag u niet opnemen.
- **Instelling:** per providerverbinding "btw-behandeling kostenfactuur": *verlegd 21% (4b/5b)* of *vrijgesteld (niet
  aangeven)*. **Gebruiker kiest**, zonder standaard. In de helptekst staat dat de factuur van de provider en de
  vrijstelling van art. 11 lid 1 j de keuze bepalen.
- **Wijzigingen:**
  - `data/btw/btw-codes-2026.csv`, nieuwe rij (status `te-valideren`):
    `INKOOP-VRIJGESTELD;Inkoop van een vrijgestelde prestatie (geen btw);vrijgesteld;inkoop;-;nee;n.v.t.;Wet OB 1968 art. 11 lid 1 (onderdeel per prestatie);2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Geen btw en niet in de aangifte. Bijvoorbeeld een vrijgestelde betaaldienst (art. 11 lid 1 onderdeel j onder 2).`
  - De code `INKOOP-EU-DIENST-21` uit besluit RA-02 (4b + 5b) staat **nog niet** in de CSV. Die rij is nodig voor de
    variant "verlegd".
  - Rijtelling in `data/README.md` en in de tests aanpassen.
  - `KOPPELINGEN-VERKOOPKANALEN-FO.md` §9.2: "ONBEKEND" vervangen door de instelling.
- **Bevinding (rapportformat §8.4):**
  - *Beschrijving:* RA-02 noemt art. 12 lid 3 voor EU-diensten met verlegging. Letterlijk valt een B2B-dienst volgens
    de hoofdregel (art. 6 lid 1) onder **art. 12 lid 2** als de afnemer een Nederlands btw-id heeft. Ook art. 13 lid 1 a
    verwijst naar lid 2.
  - *Impact:* alleen de bronvermelding, geen andere rubriek.
  - *Ernst:* LOW. *Status:* REPORTED.
  - *Actie:* bronvermelding van RA-02 en `INKOOP-VERLEGGING-EU` aanvullen met "art. 12 lid 2 (lid 3 als de afnemer geen
    Nederlands btw-id heeft)".
- **Status:** BESLOTEN (research 20-10-2026; aanvaard door de operator 20-10-2026, `docs/BESLUITEN.md` KV-FISC).


<a id="kv-d2"></a>
#### KV-D2 — Btw terugvragen bij oninbaarheid na een chargeback

- **Vraag:** wanneer is een vordering na een chargeback oninbaar, hoe vraag je de btw terug, en wat als het geld later
  toch binnenkomt?
- **Besluit (voorstel):**
  1. Een chargeback maakt de vordering **niet vanzelf** oninbaar. De debiteur staat weer open (§9.2 blijft).
  2. Het recht op teruggaaf ontstaat op het moment dat de niet-betaling **vaststaat**, en uiterlijk **1 jaar na de
     opeisbaarheid**. In de woorden van de Belastingdienst is dat 1 jaar na de afgesproken uiterste betaaldatum. Zonder
     betaaltermijn telt 30 dagen na ontvangst van de factuur.
  3. De app geeft een **signaal**: "vordering vaststaand oninbaar" (de gebruiker bevestigt de datum) of "1-jaarstermijn
     verstreken". Daarna doet de app een **voorstel** voor een negatieve regel in rubriek **1a/1b** (grondslag en btw
     omlaag) in het tijdvak waarin het recht ontstaat. Pas na akkoord wordt er geboekt (I6). Er is geen suppletie nodig:
     de teruggaaf gaat in de lopende aangifte (art. 29 lid 4).
  4. Komt de betaling later toch binnen, dan is de btw over het ontvangen deel verschuldigd **in het tijdvak van
     ontvangst** (art. 29 lid 5). De app stelt een positieve 1a/1b-regel voor.
  5. Is de chargeback een herroeping of retour (annulering of ontbinding), dan geldt de route van de creditnota (§5.5)
     en niet die van oninbaarheid.
  6. Bij het **kasstelsel** is er geen teruggaaf: de app biedt de functie dan niet aan.
- **Zekerheid:**
  - HOOG: termijn, tijdvak, rubriek 1a/1b, latere ontvangst en kasstelsel (W-OB art. 29 lid 1, 2, 4 en 5; BD-ONINB;
    BD-TOEL26 p. 7).
  - MIDDEL: een chargeback is op zichzelf nog geen vaststaande oninbaarheid (afgeleid).
  - LAAG: of art. 29 lid 3 (terugbetaling "door een ander dan de ondernemer") speelt als de kaartuitgever de consument
    terugbetaalt. Lid 3 noemt alleen annulering, verbreking, ontbinding en prijsvermindering, niet niet-betaling.
  - ONBEKEND: of de 1-jaarstermijn sinds 2017 geldt (inwerkingtreding niet gecontroleerd). Art. 29 Uitvoeringsbesluit OB
    **bestaat niet**: W-UBOB art. 3 gaat alleen over korting voor contante betaling.
- **Bronnen:**
  - W-OB art. 29 lid 1: "gehele of gedeeltelijke niet-betaling … ontstaat … recht op teruggaaf";
  - art. 29 lid 2: "uiterlijk één jaar na het tijdstip waarop de vergoeding opeisbaar is geworden";
  - art. 29 lid 4: "in mindering gebracht in de aangifte voor het tijdvak waarin het recht op teruggaaf is ontstaan";
  - art. 29 lid 5: "verschuldigd op het tijdstip waarop die vergoeding wordt ontvangen";
  - BD-ONINB: "trekt u het btw-bedrag … af van de verschuldigde btw die u bij rubriek 1a of 1b invult" en "Past u het
    kasstelsel toe? Dan kunt u geen teruggaaf vanwege oninbare vorderingen krijgen".
- **Instelling:** geen. De termijn is wettelijk. Het moment van "vaststaand oninbaar" vult de gebruiker in.
- **Wijzigingen:**
  - `FUNCTIONEEL-DESIGN.md` §5.5/§5.6: functie "oninbaarheid", met de termijnbewaking per open vordering (op de
    opeisbaarheidsdatum);
  - `GENERATIE-CATALOGUS.md`: nieuwe regel (⚙️ signaal plus 🤝 akkoord);
  - rekenkern: negatieve 1a/1b per oorspronkelijk tarief (HALF_UP per regel). De auditregel verwijst naar de
    oorspronkelijke factuur.
- **Status:** BESLOTEN (research 20-10-2026; aanvaard door de operator 20-10-2026, `docs/BESLUITEN.md` KV-FISC).


<a id="kv-f1"></a>
#### KV-F1 — Marktplaatsen en de fictieve leverancier (platformfictie)

- **Vraag:** wanneer is bol of Amazon voor de btw zelf de leverancier, wat betekent dat voor een Nederlandse verkoper
  aan Nederlandse consumenten, en hoe boek je de commissiefactuur?
- **Besluit (voorstel):**
  1. Platformfictie geldt **alleen** in twee gevallen (W-OB art. 3c):
     - (a) afstandsverkopen van ingevoerde goederen in zendingen van **ten hoogste € 150**;
     - (b) leveringen binnen de EU door een **niet in de EU gevestigde** ondernemer aan een niet-ondernemer.
  2. Een **in Nederland gevestigde** verkoper valt onder geen van beide. Hij blijft zelf de leverancier en boekt de
     omzet met Nederlandse btw (1a/1b), of via de OSS-stroom (RA-01) bij een ander EU-verzendland. Deel F kan op dit
     punt dus doorgaan, met de verkoop zoals in Deel E.
  3. **Voorbehoud commissionair:** verkoopt de marktplaats op eigen naam voor rekening van de verkoper, dan is er
     een dubbele levering (art. 3 lid 6). Of bol of Amazon in een bepaalde opzet (bijvoorbeeld het eigen
     verkoopprogramma van een platform) op eigen naam handelt, is ONBEKEND. De app vraagt het per verbinding
     ("de marktplaats verkoopt op mijn naam: ja/nee"). Bij "nee/weet niet" is de order *Hulp nodig*.
  4. **Commissiefactuur:** behandelen als inkoopfactuur volgens de btw op de factuur. Staat er Nederlandse btw 21%, dan
     `INKOOP-21` (5b). Is de btw verlegd door een EU-entiteit, dan 4b + 5b (zie KV-D1). In welk land de facturerende
     entiteit van bol en van Amazon gevestigd is, is in de officiële bronnen niet gecontroleerd (ONBEKEND). De code volgt
     daarom de factuur (§5.4 punt 8).
- **Zekerheid:**
  - HOOG: de twee gevallen van art. 3c; een Nederlandse verkoper valt erbuiten; een enkele betaaldienstverlener is geen
    platformfictie.
  - MIDDEL: commissiefactuur volgens de factuur (art. 15 lid 1 a).
  - ONBEKEND: of de marktplaats als commissionair optreedt; de vestiging van de factuurentiteit.
- **Bronnen:**
  - W-OB art. 3c lid 1: "afstandsverkopen van uit een derdelandsgebied of een derde-land ingevoerde goederen in
    zendingen met een intrinsieke waarde van niet meer dan € 150";
  - art. 3c lid 2: "de levering van goederen binnen de Unie door een niet in de Unie gevestigde ondernemer aan een andere
    dan ondernemer";
  - art. 3 lid 6 (commissionair "op eigen naam maar op order en voor rekening van een ander");
  - BD-PLATFORM: "Er is sprake van platformfictie in 2 situaties" en geen platformfictie "Wanneer er alleen sprake is van
    een betaaldienstverlener";
  - KG-PLAT: de drie voorwaarden van art. 3c lid 1, en de status van de afnemer telt.
- **Instelling:** per marktplaatsverbinding "Marktplaats verkoopt in eigen naam (commissionair)": **gebruiker kiest**,
  zonder standaard.
- **Wijzigingen:**
  - `KOPPELINGEN-VERKOOPKANALEN-FO.md` §11.2: KV-F1 beantwoord voor Nederlandse verkopers. Bouw van Deel F niet meer
    geblokkeerd door de platformfictie. Wel blijft het voorbehoud over de commissionair staan.
  - Verkopers buiten de EU zijn **buiten scope** (de app is voor Nederlandse ondernemers).
- **Status:** BESLOTEN (research 20-10-2026; aanvaard door de operator 20-10-2026, `docs/BESLUITEN.md` KV-FISC).


<a id="kv-h4"></a>
#### KV-H4 — Btw op cadeaubonnen en waardebonnen (vouchers)

- **Vraag:** wanneer is btw verschuldigd bij verkoop en bij inwisseling van een voucher voor enkelvoudig of meervoudig
  gebruik?
- **Besluit (voorstel):**
  1. **Enkelvoudig gebruik**: de plaats van levering en de verschuldigde btw zijn bekend bij uitgifte. Bijvoorbeeld: een
     bon die alleen in Nederland bruikbaar is voor goederen tegen één tarief.
     - Btw bij **verkoop** van de bon, over het betaalde bedrag (1a/1b).
     - Bij inwisseling is geen btw meer verschuldigd.
  2. **Meervoudig gebruik**: alle andere vouchers, zoals een webshopbon voor 9%- en 21%-artikelen of voor meerdere
     landen.
     - Bij verkoop: **geen btw**. De bon gaat naar een balansrekening "Uitstaande cadeaubonnen".
     - Bij **inwisseling**: btw per orderregel. De maatstaf is het voor de bon betaalde bedrag (zonder btw), of de waarde
       op de bon als dat bedrag onbekend is (art. 28zj).
  3. Een **waardebon** (korting, bijbetaling verplicht) is geen voucher. Hij gaat als korting in de orderregels.
  4. Of een bon enkelvoudig of meervoudig is, hangt af van de feiten. De gebruiker legt het **per bontype** vast. Tot
     dat is gebeurd, blijft een cadeaubonregel *Hulp nodig* (§13 H4).
- **Zekerheid:**
  - HOOG: definities, moment van heffing en maatstaf (W-OB art. 2a lid 1 t/u/v, art. 28zh–28zj, BD-VOUCHER).
  - ONBEKEND: btw bij **niet ingewisselde** meervoudige bonnen. Er is geen bron gelezen. BD-VOUCHER noemt alleen
    teruggaaf bij enkelvoudige bonnen als de vergoeding wordt terugbetaald.
  - ONBEKEND: art. 30bis–30quater BTW-richtlijn (EUR-Lex niet te openen).
  - De vermoede vindplaats "art. 2a lid 1 sub v/w en art. 4 lid 3" klopt niet: de definities staan in art. 2a lid 1
    onderdelen t, u en v, de regeling in Afdeling 11 (art. 28zh–28zj).
- **Bronnen:**
  - W-OB art. 2a lid 1 u: "voucher voor enkelvoudig gebruik: een voucher waarbij de plaats … alsmede het bedrag van de …
    verschuldigde belasting, bekend zijn op het tijdstip van uitgifte";
  - art. 28zh lid 1: "Iedere overdracht van een voucher voor enkelvoudig gebruik … wordt beschouwd als een levering van de
    goederen";
  - art. 28zi lid 1: de feitelijke levering tegen een voucher voor meervoudig gebruik "is aan de belasting onderworpen,
    terwijl iedere voorafgaande overdracht … niet aan belasting is onderworpen";
  - art. 28zj (maatstaf);
  - BD-VOUCHER: "De btw moet afgedragen worden bij de uitgifte van de voucher" (enkelvoudig) en "Bij de verkoop en
    doorverkoop van de voucher is nog geen btw verschuldigd" (meervoudig).
- **Instelling:** per bontype "Soort voucher": enkelvoudig (met de vaste btw-code) of meervoudig. **Gebruiker kiest**,
  zonder standaard.
- **Wijzigingen:**
  - balansrekening "Uitstaande cadeaubonnen" (nummer en RGS `te-valideren`);
  - orderregeltype "cadeaubon verkocht" en betaalwijze "cadeaubon ingewisseld";
  - `FUNCTIONEEL-DESIGN.md` en `GENERATIE-CATALOGUS.md` (H4);
  - een vervolgonderzoek naar niet ingewisselde bonnen en naar het Besluit vouchers.
- **Status:** BESLOTEN (research 20-10-2026; aanvaard door de operator 20-10-2026, `docs/BESLUITEN.md` KV-FISC).


<a id="kv-h5"></a>
#### KV-H5 — Omrekening van vreemde valuta voor de btw

- **Vraag:** welke koers en welke datum gelden voor de btw, en heeft de ondernemer een keuze?
- **Besluit (voorstel):**
  1. **Koers:** de ondernemer kiest tussen (a) de **laatst genoteerde verkoopkoers** en (b) de koers die de **ECB** het
     laatst heeft bekendgemaakt.
  2. **Datum:** de koers op het **tijdstip waarop de btw verschuldigd wordt** (art. 13). Bij verkoop is dat de
     factuurdatum, of uiterlijk de datum waarop de factuur uitgereikt had moeten zijn. Bij een vooruitbetaling is het
     uiterlijk de datum van ontvangst (art. 13 lid 2).
  3. De app kan alleen optie (b) objectief en herleidbaar ophalen. Die optie wordt aangeboden met datum en bron per
     koers. Optie (a) kan alleen met een handmatig ingevoerde koers plus bronvermelding.
  4. De Douanekoers geldt alleen voor de **douaneaangifte bij invoer**, niet voor de gewone omrekening.
  5. Voor OSS (Unieregeling): de ECB-koers van de **laatste dag van het tijdvak** (art. 28sf), in WP10.
- **Zekerheid:**
  - HOOG: keuze tussen verkoopkoers en ECB, en het tijdstip van verschuldigdheid (W-OB art. 8 lid 6; BD-EUAANG);
    Douane alleen bij invoer (BD-INVOER); OSS-regel (art. 28sf lid 2).
  - ONBEKEND: welke "verkoopkoers" telt (de bron is niet genoemd); of de keuze per transactie mag wisselen of vast moet
    zijn; de tekst van art. 91 BTW-richtlijn (EUR-Lex niet te openen).
- **Bronnen:**
  - W-OB art. 8 lid 6: "wordt de wisselkoers vastgesteld overeenkomstig de laatst genoteerde verkoopkoers op het tijdstip
    waarop de belasting verschuldigd wordt. In plaats van … mag ook gebruik gemaakt worden van de wisselkoers die … door de
    Europese Centrale Bank laatstelijk was bekendgemaakt";
  - BD-EUAANG: "Bij goederen gebruikt u hiervoor de laatst genoteerde verkoopkoers van de factuurdatum" en "mag u … ook
    de wisselkoers gebruiken die op de bovengenoemde tijdstippen door de Europese Centrale Bank als laatste bekend is
    gemaakt";
  - BD-INVOER: "voor een douaneaangifte omrekenen … het hulpmiddel 'Wisselkoers checken'";
  - W-OB art. 28sf lid 2: "de wisselkoers die gold op de laatste dag van het belastingtijdvak".
- **Instelling:** "Koersbron btw-omrekening": *ECB (laatst bekendgemaakt)* of *eigen verkoopkoers (handmatig met bron)*.
  **Gebruiker kiest**: de wet geeft geen standaard. Wel wordt aangeraden de gekozen bron vast te leggen en consequent te
  gebruiken. Dat is een advies, geen bronregel.
- **Wijzigingen:**
  - tabel met koersen (valuta, datum, koers, bron, opgehaald op) als `Decimal`;
  - H5 in `KOPPELINGEN-VERKOOPKANALEN-FO.md` §13 bijwerken ("ONBEKEND" wordt de instelling);
  - het koersverschil op een aparte rekening (nummer en RGS `te-valideren`);
  - het verschuldigdheidsmoment uit de bestaande kern hergebruiken.
- **Status:** BESLOTEN (research 20-10-2026; aanvaard door de operator 20-10-2026, `docs/BESLUITEN.md` KV-FISC).

### 14.4 Bevinding uit het onderzoek

| Veld | Inhoud |
|---|---|
| Beschrijving | RA-02 en de code `INKOOP-VERLEGGING-EU` noemen art. 12 lid 3 Wet OB als grond voor verlegging bij diensten uit de EU. Letterlijk valt een B2B-dienst volgens de hoofdregel (art. 6 lid 1) onder **art. 12 lid 2** als de afnemer een Nederlands btw-identificatienummer heeft; art. 13 lid 1 a verwijst ook naar lid 2. Lid 3 geldt alleen zonder Nederlands btw-id |
| Bewijs | W-OB art. 12 lid 2 en lid 3 en art. 13 lid 1 a (geldend 01-01-2026); RA-02 hierboven |
| Impact | Alleen de bronvermelding; rubriek 4b/5b blijft gelijk |
| Ernst | LOW |
| Status | RESOLVED (RA-02 aangepast op 20-10-2026; de csv-code `INKOOP-VERLEGGING-EU` noemt art. 15 lid 1 b voor goederen en hoefde niet te worden aangepast) |
| Voorgestelde actie | De bronvermelding van RA-02 en `INKOOP-VERLEGGING-EU` aanvullen met "art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft)" |

---

## 15. MVP-onderzoek en dubbele controle (20-10-2026)

**Status:** elk punt in deze paragraaf is **besloten door de operator** op de beslispagina van ronde 2
([`BESLUITEN.md`](BESLUITEN.md) §14, nummers `R2-…`) en **dubbel gecontroleerd** door een tweede, onafhankelijke agent in
officiële bronnen. Het onderzoek staat in [`onderzoek/MVP-44-BTW-RIJTEKSTEN.md`](onderzoek/MVP-44-BTW-RIJTEKSTEN.md),
[`onderzoek/MVP-46-SUPPLETIE.md`](onderzoek/MVP-46-SUPPLETIE.md),
[`onderzoek/MVP-48-BOEKJAAR-EN-OUDERE-AANGIFTE.md`](onderzoek/MVP-48-BOEKJAAR-EN-OUDERE-AANGIFTE.md),
[`onderzoek/MVP-49-JAARREKENING.md`](onderzoek/MVP-49-JAARREKENING.md),
[`onderzoek/MVP-50-FISCAAL-WINSTOVERZICHT.md`](onderzoek/MVP-50-FISCAAL-WINSTOVERZICHT.md),
[`onderzoek/MVP-V207-REKENINGEN-PER-RECHTSVORM.md`](onderzoek/MVP-V207-REKENINGEN-PER-RECHTSVORM.md) en
[`VOF-FUNCTIONEEL-ONTWERP.md`](VOF-FUNCTIONEEL-ONTWERP.md); de dubbele controle in
[`onderzoek/DUBBELCHECK-BTW-SUPPLETIE.md`](onderzoek/DUBBELCHECK-BTW-SUPPLETIE.md) (hierna DC-BTW),
[`onderzoek/DUBBELCHECK-BOEKJAAR-JAARREKENING.md`](onderzoek/DUBBELCHECK-BOEKJAAR-JAARREKENING.md) (DC-BJ),
[`onderzoek/DUBBELCHECK-WINSTOVERZICHT.md`](onderzoek/DUBBELCHECK-WINSTOVERZICHT.md) (DC-WO) en
[`onderzoek/DUBBELCHECK-REKENINGEN-VOF.md`](onderzoek/DUBBELCHECK-REKENINGEN-VOF.md) (DC-REK).

**Werkwijze bij het overnemen.**

- Waar de dubbele controle **AFWIJKEND** vond, staat hieronder de **gecorrigeerde** tekst, gemarkeerd met
  "**Correctie dubbele controle:**" en de id van de afwijking (bijvoorbeeld DC-BTW A1). De onderzoeksdocumenten zelf
  zijn niet herschreven; zij hebben een gemarkeerde correctienotitie gekregen.
- Waar de dubbele controle **NIET TE VERIFIËREN** zei, blijft de waarde `ONBEKEND` en geldt de behoudende variant.
- Een besluit maakt data niet vanzelf `geverifieerd` (CLAUDE.md §0.7 D8). Waar hieronder `geverifieerd` staat, is de
  waarde letterlijk tegen de bron gecontroleerd (in het onderzoek én in de dubbele controle).
- De dubbele controle is door een AI-agent gedaan. Alles wordt gerapporteerd als "beoordeeld op onderzoek", nooit als
  "goedgekeurd door een RA" (CLAUDE.md §6.1 punt 6). Het winstoverzicht moet volgens R2-WO-O2 bovendien altijd door
  een mens worden gecontroleerd.
- **Er is niets gebouwd** en geen bestand in `data/`, `crates/`, `apps/` of `migrations/` gewijzigd. De besluitstatus is
  BESLOTEN; de rapportstatus van de onderliggende bevindingen blijft `REPORTED` tot de bouw is geverifieerd.

**Notatie per punt:** Vraag · Besluit · Zekerheid · Bronnen · Instelling · Wijzigingen · Status. Zekerheid `HOOG` =
letterlijk in de bron, `MIDDEL` = afgeleid, `LAAG` = geen bron (productkeuze), `ONBEKEND` = niet gevonden.

### 15.1 Bronnen van deze paragraaf

Alle wetteksten zijn in het onderzoek en in de dubbele controle als XML gelezen uit de officiële BWB-repository, met de
toestand uit `manifest.xml` (niet uit `geldend.xml`, dat een oude toestand kan geven: DC-REK A7).

| ID | Bron | URL |
|---|---|---|
| W-OB-jjjj | Wet OB 1968 (BWBR0002629), toestanden 2020-01-01 t/m 2026-01-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002629/2026-01-01_0/xml/BWBR0002629_2026-01-01_0.xml (andere jaren: datum in het pad); manifest https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002629/manifest.xml |
| W-UBOB-jjjj | Uitvoeringsbesluit OB 1968 (BWBR0002633), toestanden 2020-01-01 t/m 2023-01-01, 2025-01-01, 2026-01-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002633/2026-01-01_0/xml/BWBR0002633_2026-01-01_0.xml |
| W-UBESCH | Uitvoeringsbeschikking OB 1968 (BWBR0002634), toestand 2026-04-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002634/2026-04-01_0/xml/BWBR0002634_2026-04-01_0.xml |
| W-AWR | Algemene wet inzake rijksbelastingen (BWBR0002320), toestand 2026-01-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002320/2026-01-01_0/xml/BWBR0002320_2026-01-01_0.xml |
| W-ATW | Algemene termijnenwet (BWBR0002448), toestand 2010-10-10 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002448/2010-10-10_0/xml/BWBR0002448_2010-10-10_0.xml |
| W-BW2 | BW Boek 2 (BWBR0003045), toestand 2026-07-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0003045/2026-07-01_0/xml/BWBR0003045_2026-07-01_0.xml |
| W-BW7A | BW Boek 7A (BWBR0006000), toestand 2025-07-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0006000/2025-07-01_0/xml/BWBR0006000_2025-07-01_0.xml |
| W-WVK | Wetboek van Koophandel (BWBR0001838), toestand 2025-07-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0001838/2025-07-01_0/xml/BWBR0001838_2025-07-01_0.xml |
| W-DB | Wet op de dividendbelasting 1965 (BWBR0002515), toestand 2025-01-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002515/2025-01-01_0/xml/BWBR0002515_2025-01-01_0.xml |
| W-IB25 / W-IB26 | Wet IB 2001 (BWBR0011353), toestanden 2025-01-01 (`_4`) en 2026-01-01 (`_1`) | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0011353/2026-01-01_1/xml/BWBR0011353_2026-01-01_1.xml |
| W-VPB25 / W-VPB26 | Wet Vpb 1969 (BWBR0002672), toestanden 2025-01-01 (`_1`) en 2026-01-01 (`_0`) | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002672/2026-01-01_0/xml/BWBR0002672_2026-01-01_0.xml |
| W-BMJ | Besluit modellen jaarrekening (BWBR0003648), toestand 2015-11-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0003648/2015-11-01_0/xml/BWBR0003648_2015-11-01_0.xml |
| W-HRW | Handelsregisterwet 2007 (BWBR0021777), toestand 2025-07-16 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0021777/2025-07-16_0/xml/BWBR0021777_2025-07-16_0.xml |
| W-STB2024 | Stb. 2024, 52 (verhoging grensbedragen) met nota van toelichting | https://zoek.officielebekendmakingen.nl/stb-2024-52.html |
| W-STB2016 | Stb. 2016, 149 (Besluit elektronische deponering handelsregister) | https://zoek.officielebekendmakingen.nl/stb-2016-149.html |
| W-STB2022 | Stb. 2022, 532 (Belastingplan 2023) | https://zoek.officielebekendmakingen.nl/stb-2022-532.html |
| AH-1282 | Aanhangsel Handelingen TK 2018-2019, nr. 1282 (ontvangen 24-01-2019) | https://zoek.officielebekendmakingen.nl/ah-tk-20182019-1282.html |
| HOF-5253 | Hof 's-Hertogenbosch 24-06-2011, 10/00119, ECLI:NL:GHSHE:2011:BS1092 | https://data.rechtspraak.nl/uitspraken/content?id=ECLI:NL:GHSHE:2011:BS1092 |
| BD-TOEL24/25/26 | Belastingdienst, Toelichting bij de btw-aangifte 2024 (OB 073-1T42FD), 2025 (OB 073-1T53FD), 2026 (OB 073-1T63FD, kopregel "Oktober 2026") | https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf · …/toelichting_bij_btw_aangifte_ob0731t53fd.pdf · …/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t42fd.pdf |
| BD-SUPPL | Belastingdienst, Toelichting bij de Suppletie btw, januari 2025 (OB 143-1T*21PL) | https://download.belastingdienst.nl/belastingdienst/docs/toelichting_suppletie_btw_ob1431t21pl.pdf |
| BD-CORR | Belastingdienst, Btw-aangifte corrigeren | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/aangifte_corrigeren/aangifte_corrigeren |
| BD-AUTO | Belastingdienst, Btw en privégebruik auto van de zaak | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aftrekken/btw_en_de_auto/privegebruik_auto_van_de_zaak/privegebruik_auto_van_de_zaak |
| BD-LAATSTE | Belastingdienst, Laatste btw-aangifte van het jaar | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/btw-aangifte-waar-moet-u-aan-denken/laatste-btw-aangifte-van-het-jaar |
| BD-VPB-BJ | Belastingdienst, Belastbaar bedrag en boekjaar (Vpb) | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/vennootschapsbelasting/belastbaar_bedrag |
| BD-PGA | Belastingdienst, privégebruik auto, bijzondere situaties (ondernemer) | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/inkomstenbelasting/inkomstenbelasting_voor_ondernemers/privegebruik_auto/bijzondere_situaties |
| KG-213 | Belastingdienst Kennisgroepen KG:213:2026:1 | https://kennisgroepen.belastingdienst.nl/publicaties/kg21320261-heretikettering-bij-wetswijziging-privegebruik-auto/ |
| OP-WIJZ | Ondernemersplein, Belastingaangifte wijzigen | https://ondernemersplein.overheid.nl/geldzaken-en-belastingen/alles-over-aangifte-doen/belastingaangifte-wijzigen/ |
| KVK-ZDJ / KVK-XBRL / KVK-TERMIJN | KVK, Zelf deponeren jaarrekening; Een XBRL-jaarrekening opstellen en deponeren; Uiterste termijn deponeren | https://www.kvk.nl/deponeren/zelf-deponeren-jaarrekening/ · https://www.kvk.nl/deponeren/een-xbrl-jaarrekening-opstellen-en-deponeren · https://www.kvk.nl/deponeren/uiterste-termijn-deponeren-jaarrekening/ |
| RGS37 | Referentiegrootboekschema, Definitief RGS 3.7 (SHA-256 `3dc2977b…d7d3`) | https://www.referentiegrootboekschema.nl/sites/default/files/kennisbank/Definitief%20RGS%203.7.xlsx |
| BP27-WV | Wetsvoorstel Belastingplan 2027 (ingediend 15-09-2026; `rijksfinancien.nl`, niet in de lijst van CLAUDE.md §6.1, dus hoogstens MIDDEL) | https://www.rijksfinancien.nl/sites/default/files/bestanden/belastingplan-2027/wetsvoorstel-belastingplan-2027/Wetsvoorstel-Belastingplan-2027.pdf |

### 15.2 Eerdere besluiten in dit document die worden vervangen of aangevuld

De eerdere tekst blijft staan (CLAUDE.md §0.7 D4); deze tabel zegt welk nieuw punt voorgaat.

| Eerder besluit | Wat vervalt of wijzigt | Vervangen of aangevuld door |
|---|---|---|
| RA-07 | "belaste keuzes: `HOOG-21`" geldt **niet** voor de **levering** van een onroerende zaak met keuze (art. 11 lid 1 a 2°): daar is de btw verlegd (`VERLEGD-NL`). Voor nieuwbouw tot twee jaar en bouwterrein (a 1°) blijft `HOOG-21`; voor verhuur met keuze (b 5°) ook | [BTWC-04](#btwc-04) (R2-BTW-P11) |
| RA-18 | Zekerheid van de toets bij twee balansdata met verschillende grenzen: MIDDEL → **HOOG** dat het mag; standaard aan | [JR-01](#jr-01-r2), [JR-03](#jr-03-r2) |
| RA-28 | Begindatum van de grens (`geldig_van`), het randgeval € 1.000 vóór 2025 en de termijn vóór 2025 | [SUP-02](#sup-02-r2), [SUP-03](#sup-03-r2), [SUP-04](#sup-04-r2) |
| RA-32 | "Vof: verdeling per vennoot valt buiten de scope" en open punt O14 (verdeling per vennoot) | [VOF-01](#vof-01) t/m [VOF-05](#vof-05) |
| RA-35 | "ONBEKEND (Vpb)" en FD-tekst "IB; Vpb niet onderzocht": de KIA geldt in de Vpb via art. 8 lid 1 Wet Vpb, met de beperkingen van lid 8 en 9; `kia-tabel.csv` is letterlijk nagelezen | [RA-41](#ra-41) |
| O11 (§9) | Meetmethode grens € 1.000 blijft `ONBEKEND`; standaard bevestigd | [SUP-04](#sup-04-r2) |
| O14 (§9) | Verdeling per vennoot | [VOF-01](#vof-01) |
| O16 (§9) | KIA bij de Vpb | [RA-41](#ra-41) |
| F6 (§7) | Ongewijzigd; genoemd omdat [BJ-04](#bj-04-r2) er naar verwijst | – |

### 15.3 Btw-codes (MVP-44, R2-BTW-P1 t/m P12, R2-BJ-O6)

<a id="btwc-01"></a>
#### BTWC-01 — Vervallen en gecorrigeerde codes in bestaande administraties (R2-BTW-P1, P2)

- **Vraag:** wat gebeurt met een vervallen code of een gecorrigeerde naam of basisregel in een bestaande administratie?
- **Besluit:** (P1) een vervallen code houdt haar opgeslagen versie, is **niet meer kiesbaar** en toont een melding;
  `geldig_tot` wordt niet ingekort. (P2) een gecorrigeerde naam of basisregel krijgt een **nieuwe versie vanaf de
  releasedatum** (D6); de oude tekst blijft bij de oude periode.
- **Zekerheid:** n.v.t. als fiscale claim (ontwerpkeuze rond I3 en D6); verenigbaar met de bewaarplicht (art. 52 AWR).
  DC-BTW: geen fiscale bewering, geen afwijking.
- **Bronnen:** CLAUDE.md §0.6 I3, §0.7 D6; W-AWR art. 52.
- **Instelling:** nee.
- **Wijzigingen:** V016 en V035 (app: niet kiesbaar plus melding; migratie die alleen toevoegt).
- **Status:** besloten door de operator (R2-BTW-P1, R2-BTW-P2), dubbel gecontroleerd (DC-BTW §2).

<a id="btwc-02"></a>
#### BTWC-02 — Rijen van de nieuwe btw-codes (R2-BTW-P3 t/m P7, P10, P12; MVP-11/BV51)

- **Vraag:** welke rijen komen in `data/btw/btw-codes-2026.csv` voor de nieuwe codes, met alle kolommen letterlijk?
- **Besluit:** de 19 rijen hieronder (17 codes uit RA-07, -08, -10, -11, -13, -14 plus de twee optionele, die de operator
  aannam: `LAAG-SCHOONMAAK-09` (P5) en `INKOOP-EU-ONROEREND-21` (P6)). Daarbij:
  - `VERLEGD-NL` heeft `btw_aangifte` = `n.v.t.` (P3): de verkoper geeft geen btw aan; `verlegd` blijft de soort van de
    inkoopkant.
  - `INKOOP-INVOER-21/-09` hebben `btw_aangifte` = `import` (P4): de kern moet ze apart behandelen (douanewaarde).
  - De basisregel van de **bestaande** rij `INKOOP-EU-DIENST-21` wordt gepreciseerd tot "aftrek art. 15 lid 1 onderdeel c
    onder 2" (P7; alleen tekst, nieuwe versie volgens BTWC-01).
  - De 9%-varianten met zekerheid MIDDEL (`INKOOP-VERLEGD-NL-09`, `INKOOP-EU-DIENST-09`, `INKOOP-NIETEU-DIENST-09`,
    `MARGE-09`) komen erin met `te-valideren` (P10).
  - **Volgorde (P12):** de rijen gaan pas in de CSV ná de kernwijzigingen (tarieftype `verlegd`, blokkade of eigen
    berekening bij `marge`, grondslag douanewaarde bij `import`); anders worden rijen geweigerd of tellen ze stil
    verkeerd (MVP-44 F-C, HIGH).
  - **Correctie dubbele controle (DC-BTW A1):** de basisregel van `VERLEGD-NL` en `INKOOP-VERLEGD-NL-21` noemt nu ook
    **art. 24bb Uitvoeringsbesluit OB 1968** (afval, oude materialen en schroot); de opmerking noemt de gevallen van
    art. 24ba lid 1 volledig (ook spelcomputers, tablets en laptops, telecommunicatiediensten, gas- en
    elektriciteitscertificaten en executieverkoop).
  - **Correctie dubbele controle (DC-BTW A2):** de opmerking van `MARGE-09` beperkt zich tot boeken (tabel I onderdeel a
    post 30) en sluit kunstvoorwerpen (post 29 b) uit; een wederverkoper rekent daarover 21%.
  - **Correctie dubbele controle (DC-BTW A6):** de opmerking van `INKOOP-INVOER-VERLEGD-21/-09` noemt de grondslag van de
    verplichte verlegging bij invoer: art. 17 Uitvoeringsbeschikking OB 1968; de goederenlijst van bijlage A blijft
    `ONBEKEND`.
  - **Aanvulling dubbele controle (DC-BTW §1):** `INKOOP-EU-ONROEREND-21` wordt verschuldigd op de gewone tijdstippen van
    art. 13 lid 1 a (factuur of uiterste uitreikingsdatum), niet op het moment van de dienst (die uitzondering geldt
    alleen voor art. 12 lid 2). Of een dienst aan een Nederlandse onroerende zaak van een **niet-EU**-ondernemer in 2a of
    4a hoort, was `ONBEKEND` (DC-BTW N5); op 20-11-2026 is O25 op **2a** besloten en verwijst de opmerking van
    `INKOOP-NIETEU-DIENST-*` daarnaar.
- **Rijen** (13 kolommen van de huidige kop; zonder BOM; status overal `te-valideren`):

```csv
VRIJ-LEVERING-ONROEREND;Levering van onroerende zaak - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;Wet OB 1968 art. 11 lid 1 onderdeel a;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Vrijgesteld en niet in de btw-aangifte. Niet voor een gebouw tot en met 2 jaar na eerste ingebruikneming of een bouwterrein (onderdeel a onder 1 - dan HOOG-21). Bij een keuze voor belaste levering (onderdeel a onder 2) is de btw verlegd (Uitvoeringsbesluit OB 1968 art. 24ba lid 1 onderdeel a - dan VERLEGD-NL). Vervangt VRIJ-WONING (besluit RA-07 en BTWC-04).
VRIJ-VERHUUR-ONROEREND;Verhuur van onroerende zaak - vrijgesteld;vrijgesteld;verkoop;-;nee;n.v.t.;Wet OB 1968 art. 11 lid 1 onderdeel b;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Vrijgesteld en niet in de btw-aangifte. De uitzonderingen in onderdeel b onder 1 tot en met 5 zijn belast tegen het tarief van de prestatie (onder meer werktuigen en machines, kort verblijf in hotel- pension- kamp- en vakantiebedrijf, parkeerruimte, lig- en bergplaatsen voor vaartuigen, safeloketten en verhuur met keuze van verhuurder en huurder). Een woning kan niet belast worden verhuurd (onderdeel b onder 5). Verhuur met keuze is niet verlegd. Besluit RA-07.
LAAG-SPORT-09;Sportbeoefening en toegang tot sportwedstrijden - verlaagd tarief;9%;verkoop;1b;nee;betaald;Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 3 en post 14 onderdeel f;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Gelegenheid geven tot sportbeoefening en baden (post 3) door een ondernemer die winst beoogt en toegang tot sportwedstrijden en sportdemonstraties (post 14 onderdeel f). Zonder winstoogmerk is gelegenheid geven tot sport vrijgesteld (VRIJ-SPORT - art. 11 lid 1 onderdeel e jo. lid 3 en 4 - instelling S07). Toegang tot wedstrijden valt niet onder de vrijstelling (art. 11 lid 1 onderdeel e onder 1). Niet voor de sportkantine met forfaitair tarief (rubriek 1c). Besluit RA-14.
VERLEGD-NL;Levering of dienst in Nederland - btw verlegd naar de afnemer;verlegd;verkoop;1e;nee;n.v.t.;Wet OB 1968 art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 en art. 24ba lid 1 en art. 24bb - factuur art. 35a lid 1 onderdeel d en m;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Omzet in rubriek 1e zonder btw bij de verkoper. De afnemer geeft de btw aan in 2a. Op de factuur de vermelding btw verlegd en het btw-identificatienummer van de afnemer (art. 35a lid 1 onderdeel d en m - Uitvoeringsbesluit OB 1968 art. 24b lid 6). Alleen in de aangewezen gevallen: onderaanneming in de bouw (art. 24b) - levering van onroerende zaak met keuze - goud - mobiele telefoons en geïntegreerde schakelingen en spelcomputers en tablets en laptops vanaf 10.000 euro per levering per soort - telecommunicatiediensten - gas- en elektriciteitscertificaten - emissierechten - executieverkoop (art. 24ba lid 1) - afval en oude materialen en schroot (art. 24bb). EU-diensten en EU-goederen gebruiken NUL-ICP-DIENST en NUL-ICP-GOED. Vervangt HOOG-VERLEGGING-21 (besluit RA-10 en C1).
MARGE-21;Margeregeling gebruikte goederen - btw over de winstmarge 21%;21%;verkoop;1a;nee;marge;Wet OB 1968 art. 28b lid 1 en lid 2 jo. art. 9 lid 1 - keuze art. 28f lid 1 - factuur art. 28h lid 2 en art. 35a lid 1 onderdeel p;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Btw over de winstmarge (vergoeding min inkoopprijs) in de rechterkolom van 1a. Alleen voor goederen die de wederverkoper kreeg van een leverancier uit art. 28b lid 2. Geen btw afzonderlijk op de factuur (art. 28h lid 2) en de vermelding bijzondere regeling - gebruikte goederen (art. 35a lid 1 onderdeel p). Negatieve marge geeft geen btw en geen aftrek. Keuze per levering (art. 28f lid 1 - instelling S05). Ook voor kunstvoorwerpen die een wederverkoper levert. De aangifte blokkeert deze code tot de margeberekening is gebouwd (formule ONBEKEND - O7). Vervangt VRIJ-TWEEDEHANDS (besluit RA-08).
MARGE-09;Margeregeling gebruikte goederen - btw over de winstmarge 9%;9%;verkoop;1b;nee;marge;Wet OB 1968 art. 28b lid 1 en lid 2 jo. art. 9 lid 2 onderdeel a jo. tabel I onderdeel a - keuze art. 28f lid 1 - factuur art. 28h lid 2 en art. 35a lid 1 onderdeel p;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Alleen voor goederen uit tabel I onderdeel a die ook bij levering door een wederverkoper 9% hebben (bijvoorbeeld boeken - post 30). Niet voor kunstvoorwerpen (post 29 onderdeel b geldt alleen voor de maker of een ondernemer die geen wederverkoper is - dan MARGE-21). Btw over de winstmarge (vergoeding min inkoopprijs) in de rechterkolom van 1b. Alleen voor goederen die de wederverkoper kreeg van een leverancier uit art. 28b lid 2. Geen btw afzonderlijk op de factuur (art. 28h lid 2) en de vermelding bijzondere regeling - gebruikte goederen (art. 35a lid 1 onderdeel p). Negatieve marge geeft geen btw en geen aftrek. Keuze per levering (art. 28f lid 1 - instelling S05). De aangifte blokkeert deze code tot de margeberekening is gebouwd (formule ONBEKEND - O7). Vervangt VRIJ-TWEEDEHANDS (besluit RA-08).
INKOOP-VERLEGD-NL-21;Inkoop in Nederland - btw naar u verlegd 21%;21%;inkoop;2a;ja;verlegd;Wet OB 1968 art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 en art. 24ba lid 1 en art. 24bb - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Omzet en verschuldigde btw in rubriek 2a en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 12 en 15). De factuur van de leverancier vermeldt btw verlegd en uw btw-id. Onder meer onderaanneming in de bouw - levering van onroerende zaak met keuze - afval en oude materialen en schroot (art. 24bb) en de andere gevallen van art. 24ba lid 1. Vervangt INKOOP-VERLEGGING-BOUW (besluit RA-11).
INKOOP-VERLEGD-NL-09;Inkoop in Nederland - btw naar u verlegd 9%;9%;inkoop;2a;ja;verlegd;Wet OB 1968 art. 12 lid 5 jo. Uitvoeringsbesluit OB 1968 art. 24b lid 5 - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Omzet en verschuldigde btw in rubriek 2a en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 12 en 15). Bijvoorbeeld schilderen of stukadoren van een woning ouder dan 2 jaar door een onderaannemer (tabel I onderdeel b post 8). De factuur vermeldt btw verlegd en uw btw-id. Besluit RA-11 (9%-variant).
INKOOP-EU-GOED-21;Intracommunautaire verwerving van goederen - btw verlegd 21%;21%;inkoop;4b;ja;verlegd;Wet OB 1968 art. 1 onderdeel b en art. 17b tot en met 17d (tarief art. 17d jo. art. 9 lid 1) - aftrek art. 15 lid 1 onderdeel b;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Goederen gekocht van een ondernemer in een andere EU-lidstaat en naar Nederland vervoerd. De leverancier rekent geen buitenlandse btw. Waarde en verschuldigde btw in rubriek 4b en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 15). Aftrek alleen met een factuur die aan de eisen voldoet (art. 15 lid 1 onderdeel b). Vervangt INKOOP-VERLEGGING-EU (besluit RA-11).
INKOOP-EU-GOED-09;Intracommunautaire verwerving van goederen - btw verlegd 9%;9%;inkoop;4b;ja;verlegd;Wet OB 1968 art. 1 onderdeel b en art. 17b tot en met 17d (tarief art. 17d jo. art. 9 lid 2 onderdeel a jo. tabel I) - aftrek art. 15 lid 1 onderdeel b;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Voor goederen uit tabel I onderdeel a (bijvoorbeeld voedingsmiddelen). Goederen gekocht van een ondernemer in een andere EU-lidstaat en naar Nederland vervoerd. De leverancier rekent geen buitenlandse btw. Waarde en verschuldigde btw in rubriek 4b en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 15). Aftrek alleen met een factuur die aan de eisen voldoet (art. 15 lid 1 onderdeel b). Besluit RA-11 (9%-variant).
INKOOP-EU-DIENST-09;Inkoop dienst uit andere EU-lidstaat - btw verlegd 9%;9%;inkoop;4b;ja;verlegd;Wet OB 1968 art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Dienst uit tabel I van een ondernemer uit een andere EU-lidstaat met plaats van dienst in Nederland (bijvoorbeeld het herstellen van fietsen). Waarde en verschuldigde btw in rubriek 4b in het tijdvak waarin de dienst wordt verricht en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 15). Diensten aan onroerende zaken gaan naar 2a (INKOOP-EU-ONROEREND-21). Besluit RA-11 (9%-variant).
INKOOP-NIETEU-DIENST-21;Inkoop dienst van ondernemer buiten de EU - btw verlegd 21%;21%;inkoop;4a;ja;verlegd;Wet OB 1968 art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Dienst van een ondernemer van buiten de EU die de btw naar u verlegt. Waarde en verschuldigde btw in rubriek 4a en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 14 en 15). Of een dienst aan een onroerende zaak in Nederland hier of in 2a hoort is niet vastgesteld (ONBEKEND). Besluit RA-11.
INKOOP-NIETEU-DIENST-09;Inkoop dienst van ondernemer buiten de EU - btw verlegd 9%;9%;inkoop;4a;ja;verlegd;Wet OB 1968 art. 6 lid 1 en art. 12 lid 2 (lid 3 als de afnemer geen Nederlands btw-id heeft) - tarief art. 9 lid 2 onderdeel a jo. tabel I - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Dienst uit tabel I van een ondernemer van buiten de EU die de btw naar u verlegt. Waarde en verschuldigde btw in rubriek 4a en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 14 en 15). Of een dienst aan een onroerende zaak in Nederland hier of in 2a hoort is niet vastgesteld (ONBEKEND). Besluit RA-11 (9%-variant).
INKOOP-INVOER-21;Invoer van goederen - btw betaald aan de Douane 21%;21%;inkoop;-;ja;import;Wet OB 1968 art. 1 onderdeel d en art. 20 lid 1 - grondslag art. 19 - heffing art. 22 - aftrek art. 15 lid 1 onderdeel c onder 1;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Btw bij invoer betaald aan de Douane. Niet in rubriek 1 tot en met 4. Aftrek als voorbelasting in 5b. Het btw-bedrag komt van het invoerdocument (grondslag douanewaarde - art. 19) en niet uit tarief maal factuurbedrag. Aftrekvoorwaarden in de ministeriële regeling ONBEKEND (O8). Vervangt INKOOP-BUITEN-EU (besluit RA-11).
INKOOP-INVOER-09;Invoer van goederen - btw betaald aan de Douane 9%;9%;inkoop;-;ja;import;Wet OB 1968 art. 1 onderdeel d en art. 20 lid 2 onderdeel a jo. tabel I onderdeel a - grondslag art. 19 - heffing art. 22 - aftrek art. 15 lid 1 onderdeel c onder 1;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Voor goederen uit tabel I onderdeel a. Btw bij invoer betaald aan de Douane. Niet in rubriek 1 tot en met 4. Aftrek als voorbelasting in 5b. Het btw-bedrag komt van het invoerdocument (grondslag douanewaarde - art. 19) en niet uit tarief maal factuurbedrag. Aftrekvoorwaarden in de ministeriële regeling ONBEKEND (O8). Besluit RA-11 (9%-variant).
INKOOP-INVOER-VERLEGD-21;Invoer van goederen - btw verlegd bij invoer 21%;21%;inkoop;4a;ja;verlegd;Wet OB 1968 art. 23 lid 1 en art. 20 lid 1 - Uitvoeringsbeschikking OB 1968 art. 17 en 18 - grondslag art. 19 - aftrek art. 15 lid 1 onderdeel c onder 1;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Invoer van buiten de EU zonder btw bij de Douane door een vergunning artikel 23 (instelling S06 - Uitvoeringsbeschikking art. 18) of door verplichte verlegging voor goederen uit bijlage A (Uitvoeringsbeschikking art. 17 - geen vergunning nodig - de goederenlijst is niet onderzocht en ONBEKEND). Waarde en verschuldigde btw in rubriek 4a en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 14). Grondslag is de douanewaarde (art. 19) en niet het factuurbedrag. Niet bij toepassing van de KOR (art. 23 lid 5). Besluit RA-11.
INKOOP-INVOER-VERLEGD-09;Invoer van goederen - btw verlegd bij invoer 9%;9%;inkoop;4a;ja;verlegd;Wet OB 1968 art. 23 lid 1 en art. 20 lid 2 onderdeel a jo. tabel I onderdeel a - Uitvoeringsbeschikking OB 1968 art. 17 en 18 - grondslag art. 19 - aftrek art. 15 lid 1 onderdeel c onder 1;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Voor goederen uit tabel I onderdeel a. Invoer van buiten de EU zonder btw bij de Douane door een vergunning artikel 23 (instelling S06 - Uitvoeringsbeschikking art. 18) of door verplichte verlegging voor goederen uit bijlage A (Uitvoeringsbeschikking art. 17 - de goederenlijst is niet onderzocht en ONBEKEND). Waarde en verschuldigde btw in rubriek 4a en dezelfde btw als voorbelasting in 5b (Toelichting btw-aangifte 2026 p. 14). Grondslag is de douanewaarde (art. 19) en niet het factuurbedrag. Niet bij toepassing van de KOR (art. 23 lid 5). Besluit RA-11 (9%-variant).
LAAG-SCHOONMAAK-09;Schoonmaakwerkzaamheden binnen woningen - verlaagd tarief;9%;verkoop;1b;nee;betaald;Wet OB 1968 art. 9 lid 2 onderdeel a jo. tabel I onderdeel b post 20;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Alleen schoonmaak binnen woningen. Geen leeftijdseis voor de woning (anders dan post 8 en 19 bij LAAG-BOUW-09). Besluit RA-13 en R2-BTW-P5.
INKOOP-EU-ONROEREND-21;Inkoop dienst aan onroerende zaak van ondernemer uit andere EU-lidstaat - btw verlegd 21%;21%;inkoop;2a;ja;verlegd;Wet OB 1968 art. 6b en art. 12 lid 3 - tijdstip art. 13 lid 1 onderdeel a - aftrek art. 15 lid 1 onderdeel c onder 2;2026-01-01;9999-12-31;verschuldigdheid;te-valideren;Dienst aan een onroerende zaak in Nederland (bijvoorbeeld onderhoud) van een ondernemer uit een andere EU-lidstaat die de btw naar u verlegt. Omzet en btw in rubriek 2a en niet in 4b (Toelichting btw-aangifte 2026 p. 15) en dezelfde btw als voorbelasting in 5b. Verschuldigd bij de factuur of uiterlijk op de dag waarop die had moeten worden uitgereikt (art. 13 lid 1 onderdeel a) en niet op het moment van de dienst. Besluit R2-BTW-P6 (BTWC-02).
```

- **Zekerheid:** HOOG voor de wettelijke grondslag, rubriek en tarief van elke code (DC-BTW §4, alle BEVESTIGD); MIDDEL
  voor de 9%-combinaties en voor 5b bij invoer (afgeleid); `ONBEKEND` voor de margeformule (O7), de aftrekvoorwaarden
  bij invoer (O8) en de lijst van bijlage A. O25 (niet-EU-dienst aan een Nederlandse onroerende zaak) is op 20-11-2026
  op 2a besloten.
- **Bronnen:** W-OB-2026 art. 1, 6, 6b, 9, 11, 12, 13, 15, 17b–17d, 19, 20, 22, 23, 28b, 28f, 28h, 35a, tabel I;
  W-UBOB-2026 art. 24b, 24ba, 24bb; W-UBESCH art. 17, 18; BD-TOEL26 p. 11–16.
- **Instelling:** bestaande S05, S06, S07; geen nieuwe.
- **Wijzigingen:** eerst de kernwijzigingen (MVP-44 §10 punten 1–3, F-C); daarna V035 (contract en rijen; expert-review)
  en een migratie die alleen toevoegt; tests volgens MVP-44 §10 punt 6. `is_verleggingscode` afleiden uit
  `btw_aangifte`/tarief (MVP-44 F-B).
- **Status:** besloten door de operator (R2-BTW-P3 t/m P7, P10, P12), dubbel gecontroleerd (DC-BTW A1, A2, A6
  verwerkt). Rijen `te-valideren`.

<a id="btwc-03"></a>
#### BTWC-03 — Rijen voor 2020–2025 (R2-BTW-P8, BV60)

- **Vraag:** krijgen de nieuwe codes ook een rij voor 2020–2025?
- **Besluit (afwijkend van het advies van MVP-44):** ja, na onderzoek per jaar. De dubbele controle deed dat onderzoek:
  de wetsbasis van alle 19 codes is in de toestanden 2020-01-01 t/m 2025-01-01 **ongewijzigd** (hashvergelijking per
  artikel). Daarom per code één extra rij met `geldig_van` 2020-01-01 en `geldig_tot` 2025-12-31 (zoals V209,
  migratie 031), status `te-valideren`, onder drie voorwaarden:
  1. **Correctie dubbele controle (DC-BTW A5):** een verwijzing naar de KOR is per jaar anders: **art. 25** tot en met
     2024, **art. 25a** vanaf 2025 (art. 25a bestaat niet vóór 2025). Noemt een rijtekst de KOR met artikelnummer, dan
     krijgt de periode 2020–2024 "art. 25" en 2025 "art. 25a" (twee rijen). In de rijen van BTWC-02 staat geen
     KOR-artikelnummer; de splitsing is dus alleen nodig als zo'n verwijzing wordt toegevoegd.
  2. Rubriek: 2024 en 2025 zijn bevestigd (BD-TOEL24, BD-TOEL25); 2020–2023 `ONBEKEND` (DC-BTW N1). De opmerking
     vermeldt: "Tarief en basisregel gecontroleerd tegen Wet OB 1968, toestanden 2020-01-01 t/m 2025-01-01; rubriek
     2024–2025 volgens Toelichting; 2020–2023 rubriek ONBEKEND."
  3. Geen rij 2020–2025 voor `MARGE-*` en `INKOOP-INVOER-*` vóór de kernwijzigingen (P12).
  Het overgangsrecht van Stb. 2022, 286, Stb. 2022, 532 en Stb. 2023, 278 raakt geen van de 19 codes; voor andere
  bestaande rijen is het niet onderzocht (DC-BTW N9).
- **Zekerheid:** HOOG (wetsbasis per jaar); `ONBEKEND` (rubriek 2020–2023).
- **Bronnen:** W-OB-2020 t/m W-OB-2025; W-UBOB-2020 t/m 2025; BD-TOEL24, BD-TOEL25.
- **Instelling:** nee.
- **Wijzigingen:** CSV-rijen en een migratie die alleen toevoegt (nooit 031 wijzigen); `seed_data.rs` lijst
  `zonder_oude_rij` bijwerken; ook `INKOOP-EU-DIENST-21` en `INKOOP-VRIJGESTELD` (F644).
- **Status:** besloten door de operator (R2-BTW-P8, afwijkend), dubbel gecontroleerd (DC-BTW §5, A5 verwerkt).

<a id="btwc-04"></a>
#### BTWC-04 — Correctie RA-07: levering van een onroerende zaak met keuze is verlegd (R2-BTW-P11)

- **Vraag:** klopt "belaste keuzes: `HOOG-21`" in RA-07?
- **Besluit:** nee voor de **levering**: bij een levering met toepassing van art. 11 lid 1 a 2° (keuze voor belaste
  levering) is de btw **verlegd** naar de afnemer → `VERLEGD-NL` (verkoper, 1e) en `INKOOP-VERLEGD-NL-21` (afnemer, 2a en
  5b). Bij nieuwbouw tot twee jaar na eerste ingebruikneming en bij een bouwterrein (a 1°) geldt geen verlegging →
  `HOOG-21`. Verhuur met keuze (b 5°) is niet verlegd → `HOOG-21`.
- **Zekerheid:** HOOG (verlegging bij keuze, verhuur niet verlegd); MIDDEL (a 1° niet verlegd, afgeleid uit de afbakening).
- **Bronnen:** W-UBOB-2026 art. 24ba lid 1 onderdeel a; W-OB-2026 art. 11 lid 1 a en b; BD-TOEL26 p. 12.
- **Instelling:** nee (vraag per regel blijft, RA-07).
- **Wijzigingen:** helptekst bij de vragen van RA-07 in de UI; prompt 70 en eval 70; FD §5.6.
- **Status:** besloten door de operator (R2-BTW-P11), dubbel gecontroleerd (DC-BTW §3.1, BEVESTIGD). Vervangt dit deel
  van RA-07 (§15.2).

<a id="btwc-05"></a>
#### BTWC-05 — `INKOOP-GEMOED` (R2-BTW-P9)

- **Vraag:** krijgt `INKOOP-GEMOED` een nieuwe code-id of een tariefversie op dezelfde code?
- **Besluit:** beslissen in V035 met een eigen rijtekst; niet in dit document uitgewerkt. De grondslag staat vast:
  art. 15 lid 1 slot ("voor zover … gebruikt voor belaste handelingen") en lid 6 (nadere regels bij ministeriële regeling
  voor gemengd gebruik). Niet verwarren met art. 15 lid 5 (horeca).
- **Zekerheid:** HOOG (grondslag); de code-id is een ontwerpkeuze.
- **Bronnen:** W-OB-2026 art. 15 lid 1, 5 en 6.
- **Instelling:** S08 (bestaat).
- **Wijzigingen:** geen nieuwe code-id of tariefversie; de splitsing gebeurt op regelniveau (naschrift
  27-11-2026).
- **Status:** besloten door de operator (R2-BTW-P9, afwijkend: uitstellen naar V035), dubbel gecontroleerd (DC-BTW §4.3).
- **Naschrift 27-11-2026:** de code-id blijft `INKOOP-GEMOED`; er komt geen nieuwe tariefversie. De splitsing gebeurt op
  regelniveau volgens het naschrift bij RA-12. Daarmee is de vraag uit BTWC-05 afgehandeld en kan de rij op
  `geverifieerd`.

<a id="btwc-06"></a>
#### BTWC-06 — Code `NUL-ZONNEPANELEN` (R2-BJ-O6)

- **Vraag:** komt er een code voor 0% op zonnepanelen bij woningen?
- **Besluit:** ja: `NUL-ZONNEPANELEN`, 0%, rubriek 1e, `geldig_van` 2023-01-01, `te-valideren`. De volledige rijtekst
  wordt op onderzoek geschreven en volgens MVP-11 door de operator gekeurd vóór V035 (nog niet geschreven: de dubbele
  controle heeft deze code niet onderzocht).
- **Zekerheid:** HOOG (0% vanaf 2023, tabel II onderdeel a post 10 en onderdeel b post 7, MVP-48 OA-05); MIDDEL (rubriek
  1e); DC-BJ: NIET TE VERIFIËREN (buiten de scope van de dubbele controle).
- **Bronnen:** W-OB-2023 tabel II; BD-TOEL26 rubriek 1e.
- **Instelling:** nee.
- **Wijzigingen:** rijtekst (taak), CSV-rij, migratie die alleen toevoegt, test.
- **Status:** besloten door de operator (R2-BJ-O6); rijtekst open.
- **Aanvulling 21-10-2026 (besluit R4-10, `BESLUITEN.md` §16):** de rijtekst is gekeurd zoals ZON-01 in
  [`onderzoek/MVP-57-NUL-ZONNEPANELEN.md`](onderzoek/MVP-57-NUL-ZONNEPANELEN.md) §3: twee rijen (vanaf 2026-01-01 en
  2023-01-01 t/m 2025-12-31), alle kolommen letterlijk, `te-valideren`; rubriek 2023 `ONBEKEND` in de opmerking. In
  `data/btw/btw-codes-2026.csv` opgenomen; een test vergelijkt de rijen letterlijk met het onderzoek. Geen migratie: een
  bestaande administratie krijgt de rijen via *Meegeleverde rekeningen bijwerken* (F741, alleen toevoegen). De bewijsvraag
  per factuurregel (woning) is nog niet gebouwd (`VOORTGANG.md` F2176). **R4-10b:** of de code in de keuzelijst staat, is een
  instelling per administratie (standaard aan); uit betekent alleen dat zij niet meer te kiezen is, de codeversies en
  bestaande boekingen blijven.

### 15.4 Suppletie (MVP-46, R2-SUP-*)

De besluiten SUP-01 t/m SUP-11 uit MVP-46 §3 zijn door de operator aangenomen (R2-SUP-BESLUITEN). Hieronder staan ze
met de uitkomst van de dubbele controle en met de afwijkende keuzes van de operator (OP-2, OP-3, OP-7, OP-8).

<a id="sup-01-r2"></a>
#### SUP-01 — Suppletieplicht en vijfjaarsgrens

- **Vraag:** wanneer is een suppletie verplicht en hoe ver terug?
- **Besluit:** verplicht zodra de gebruiker een onjuiste of onvolledige aangifte over een tijdvak in de afgelopen vijf
  kalenderjaren constateert, met te veel of te weinig betaalde belasting. De app biedt een suppletie aan voor het lopende
  jaar en de vijf kalenderjaren ervoor (in 2026: oudste jaar 2021); een ouder tijdvak geeft de melding "buiten de termijn
  van vijf jaar; de app maakt hiervoor geen suppletie".
- **Zekerheid:** HOOG (plicht en vijf jaar). **Correctie dubbele controle (DC-BTW §1):** de telling "lopend jaar plus vijf"
  gaat van MIDDEL naar HOOG (BD-CORR letterlijk: "tot en met 5 jaar na het jaar waarop de correctie betrekking heeft").
- **Bronnen:** W-UBOB-2026 art. 15 lid 1; BD-SUPPL p. 1; BD-CORR; OP-WIJZ.
- **Instelling:** nee.
- **Wijzigingen:** kern (`suppletie.rs`, jaargrens); test 2021-K1 toegestaan, 2020-K4 geweigerd.
- **Status:** besloten door de operator (R2-SUP-BESLUITEN), dubbel gecontroleerd.

<a id="sup-02-r2"></a>
#### SUP-02 — Grens € 1.000

- **Vraag:** welk bedrag, inclusief of exclusief, en vanaf wanneer?
- **Besluit:** € 1.000 **of minder** mag in de eerstvolgende aangifte; meer dan € 1.000: suppletie verplicht. De grens
  staat in `data/belasting/btw-parameters.csv` met `geldig_van` en status, niet in de code.
  **Correctie dubbele controle (DC-BTW A4):**
  - `geldig_van` is **2019-01-24** (vroegste bewijs: AH-1282, ontvangen op die datum), niet 2019-01-01 (dat was een
    aanname). Een eerdere begindatum is niet gevonden.
  - Rij 2019-01-24 t/m 2024-12-31: status `te-valideren`. AH-1282 zegt "per saldo **minder dan** € 1.000"; voor die
    periode geldt behoudend "minder dan": precies € 1.000 → suppletie (een suppletie is altijd toegestaan).
  - Rij vanaf 2025-01-01: `geverifieerd`, "€ 1.000 of minder" (BD-SUPPL, BD-TOEL26 letterlijk).
  - Correcties op de oude KOR: altijd suppletie, ongeacht de grens (OP-WIJZ).
- **Zekerheid:** HOOG (bedrag en richting vanaf 2025); LAAG (begindatum; wettelijke grondslag `ONBEKEND`, DC-BTW N6).
- **Bronnen:** BD-TOEL26; BD-SUPPL p. 1; BD-CORR; AH-1282; OP-WIJZ.
- **Instelling:** nee (de meetmethode is S11, SUP-04).
- **Wijzigingen:** nieuw databestand (nieuw bestand → expert-review, RA-28); P17 leest de grens per periode.
- **Status:** besloten door de operator (R2-SUP-BESLUITEN), dubbel gecontroleerd (A4 verwerkt). Vult RA-28 aan.

<a id="sup-03-r2"></a>
#### SUP-03 — Termijn van acht weken en ontdekkingsdatum

- **Vraag:** welke termijn, vanaf welk moment, voor welke richting, en welke standaard ontdekkingsdatum?
- **Besluit:** uiterste datum = **ontdekkingsdatum + 56 dagen**, voor te weinig én te veel aangegeven btw (behoudend),
  parameter `suppletietermijn_dagen` = 56, `geldig_van` 2025-01-01, `geverifieerd`. De app toont ook dat de termijn eerder
  vervalt als de gebruiker weet of moet vermoeden dat de inspecteur de fout kent. **Ontdekkingsdatum (R2-SUP-OP6):** de
  app stelt de vroegste vastlegdatum van de toegewezen correctieposten voor; de gebruiker **moet die bevestigen of
  wijzigen** voordat de termijn wordt getoond.
  **Correctie dubbele controle (DC-BTW A3):** voor een ontdekking **vóór 2025-01-01** is de termijn niet `ONBEKEND`: het
  Uitvoeringsbesluit kende toen **geen vaste termijn**; art. 15 lid 3 zei "geschiedt zo spoedig mogelijk" en art. 15a
  bestond niet. De app toont dan "geen vaste termijn: zo spoedig mogelijk (regels vóór 2025)", zonder datum.
  **Behoudend (DC-BTW N7):** geen verschuiving naar een werkdag; of de Algemene termijnenwet geldt voor deze termijn in
  een AMvB, is `ONBEKEND`.
- **Zekerheid:** HOOG (acht weken vanaf 2025; zo spoedig mogelijk vóór 2025); MIDDEL (toepassing op te veel aangegeven btw;
  56 dagen als telling); LAAG (de voorgestelde ontdekkingsdatum, productkeuze).
- **Bronnen:** W-UBOB-2023 en W-UBOB-2025 art. 15 lid 2 en 3, art. 15a; BD-SUPPL p. 5; W-ATW art. 1.
- **Instelling:** nee (veld `ontdekt_op` per suppletie, verplicht bevestigd).
- **Wijzigingen:** parameter; veld `ontdekt_op`; melding in het meldingscentrum (`docs/MELDINGSCENTRUM.md`).
- **Status:** besloten door de operator (R2-SUP-BESLUITEN, R2-SUP-OP6), dubbel gecontroleerd (A3 verwerkt).

<a id="sup-04-r2"></a>
#### SUP-04 — Meetmethode S11

- **Vraag:** hoe wordt de grens gemeten?
- **Besluit:** S11 blijft een instelling met standaard **"Alle correcties bij elkaar, zonder salderen"**: de som van de
  absolute btw-effecten van alle nog niet verwerkte correctieposten; boven de grens gaan alle betrokken tijdvakken via een
  suppletie. "Per aangiftetijdvak van de fout" en "Per fout" blijven kiesbaar met een waarschuwing dat ze niet uit een
  bron volgen. **Geen saldo-variant** (R2-SUP-OP1).
- **Zekerheid:** LAAG (meetmethode, geen bron zegt iets over meerdere fouten of tijdvakken; O11 blijft `ONBEKEND`); MIDDEL
  (de standaard leidt nooit tot een overtreding).
- **Bronnen:** BD-TOEL26; BD-SUPPL; AH-1282; W-UBOB-2026 art. 15 en 15a.
- **Instelling:** S11 (bestaat).
- **Wijzigingen:** P17 herschrijven zonder salderen (MVP-46 F-1, HIGH); helptekst.
- **Status:** besloten door de operator (R2-SUP-BESLUITEN, R2-SUP-OP1), dubbel gecontroleerd (BEVESTIGD).

<a id="sup-05-r2"></a>
#### SUP-05 — Inhoud en tijdvak van het formulier

- **Besluit:** per tijdvak (maand, kwartaal of jaar; begin op de 1e en einde op de laatste dag van een maand) **alle**
  rubrieken van het aangiftejaar van het tijdvak met de **juiste** bedragen, 5a, 5b, Eindtotaal, "Totaalbedrag eerdere
  btw-aangifte over dit tijdvak" en het verschil. Daarnaast als toelichting per rubriek "eerder aangegeven" en
  "correctie". Een jaarsuppletie in één formulier mag. Test met het voorbeeld van BD-SUPPL p. 3 (te betalen € 1.050).
- **Zekerheid:** HOOG; MIDDEL voor "eerder aangegeven" bij een jaarsuppletie (som van de aangiften van dat jaar).
- **Bronnen:** BD-SUPPL p. 1–3.
- **Instelling:** nee.
- **Wijzigingen:** kern, app, export, scherm.
- **Status:** besloten door de operator, dubbel gecontroleerd (BEVESTIGD, voorbeeld nagerekend).

<a id="sup-06-r2"></a>
#### SUP-06 — Afronding

- **Besluit:** dezelfde afronding als de oorspronkelijke aangifte van het tijdvak (S09), op hele euro's per rubriek over
  de exacte som; 5a volgens RA-22.
- **Zekerheid:** MIDDEL (BD-SUPPL zegt het niet uitdrukkelijk; BD-TOEL26 p. 10 voor de aangifte).
- **Bronnen:** BD-TOEL26 p. 10; BD-SUPPL p. 3.
- **Instelling:** S09 (bestaat).
- **Status:** besloten door de operator, dubbel gecontroleerd (BEVESTIGD voor de aangifte, afgeleid voor de suppletie).

<a id="sup-07-r2"></a>
#### SUP-07 — Uitzonderingen: ICV dubbel, margeregeling, alleen 3b, oude KOR

- **Besluit:** (1) ICV ook in een ander EU-land aangegeven, of marge met jaarglobalisatie: geen suppletie en niet in de
  volgende aangifte; melding "stuur een brief aan uw belastingkantoor" (blokkerend voor die posten). (2) Wijkt 3b af:
  verplichte melding met het adres van het Central Liaison Office (Postbus 378, 7600 AJ Almelo); alleen 3b gewijzigd:
  geen suppletie, alleen een overzicht voor de brief. **I8 bij een suppletie (R2-SUP-OP5): alleen melden** plus een taak
  in het meldingscentrum om de opgaaf ICP te corrigeren; blokkeren pas als de app een gecorrigeerde opgaaf ICP kan
  opstellen. (3) Oude KOR: altijd suppletie.
- **Zekerheid:** HOOG (regels); MIDDEL (herkennen van een oude-KOR-correctie via een markering). De wettelijke grondslag
  van I8 is in de dubbele controle niet gelezen (DC-BTW N8); de Belastingdienst koppelt 3b wel aan de opgaaf ICP (HOOG).
- **Bronnen:** BD-SUPPL p. 3–4; BD-TOEL26 p. 13; OP-WIJZ.
- **Instelling:** nee.
- **Status:** besloten door de operator (R2-SUP-BESLUITEN, R2-SUP-OP5), dubbel gecontroleerd.

<a id="sup-08-r2"></a>
#### SUP-08 — Basis van de suppletie: momentopname of handmatige invoer

- **Vraag:** waarmee vergelijkt de suppletie?
- **Besluit (afwijkend van het advies van MVP-46):** bij voorkeur de vastgelegde momentopname van de aangifte (migratie
  028) als de herberekening daarmee gelijk is. **Ontbreekt een momentopname** (aangifte buiten de app gedaan, of vóór het
  gebruik van de app), dan mag de gebruiker de eerder ingediende bedragen **nu al handmatig invoeren** (R2-SUP-OP3): per
  rubriek en het totaal, met een verplichte bevestiging en een auditregel (gebruiker, tijdstip, herkomst "handmatig").
  De suppletie toont dan dat de vergelijking op ingevoerde bedragen berust.
- **Zekerheid:** MIDDEL (het formulier vraagt het eerder aangegeven bedrag; geen juridisch bezwaar gevonden).
- **Bronnen:** BD-SUPPL p. 2 ("Totaalbedrag eerdere btw-aangifte over dit tijdvak").
- **Instelling:** nee.
- **Wijzigingen:** invoerscherm, opslag met auditregel (schemawijziging → expert-review, R2-SUP-OP4).
- **Status:** besloten door de operator (R2-SUP-OP3, afwijkend), dubbel gecontroleerd (DC-BTW §2).

<a id="sup-09-r2"></a>
#### SUP-09 t/m SUP-11 — Tweede correctie, verzenden, rente en boete

- **Besluit:** ongewijzigd uit MVP-46: (09) is voor het tijdvak al een suppletie als ingediend vastgelegd, dan "wacht op
  de beschikking of naheffingsaanslag en maak binnen 6 weken bezwaar", tenzij de eerdere suppletie tot geen bedrag
  leidde; (10) de app verstuurt nooit, maakt een concept en een export, en "zelf ingediend" vraagt een expliciete
  bevestiging met datum en een onveranderlijke momentopname met auditregel (I7); (11) de app berekent geen rente of
  boete en toont de regels van BD-SUPPL p. 5 als informatie (vergrijpboete ten hoogste 100%, art. 10a lid 3 AWR;
  vervalt na vijf jaar, art. 15a lid 2 UBOB).
- **Zekerheid:** HOOG.
- **Bronnen:** BD-SUPPL p. 1, 4, 5; W-AWR art. 10a; W-UBOB-2026 art. 15a.
- **Status:** besloten door de operator, dubbel gecontroleerd (BEVESTIGD).

<a id="sup-12"></a>
#### SUP-12 — P17 boven de grens zonder toegewezen suppletie: waarschuwing (R2-SUP-OP2)

- **Vraag:** blokkeert P17 het gereedmelden als een correctie boven de grens niet aan een suppletie is toegewezen?
- **Besluit (afwijkend van het advies):** **nee**, P17 blijft een **waarschuwing**. De waarschuwing zegt letterlijk dat
  het niet of niet tijdig doen van de suppletie een overtreding is (art. 15a lid 1 UBOB, sinds 2025-01-01) en dat de
  correctie dan niet in de gewone aangifte hoort.
- **Zekerheid:** HOOG (overtreding); de keuze waarschuwing of blokkade is productbeleid.
- **Bronnen:** W-UBOB-2025 art. 15a lid 1.
- **Instelling:** nee.
- **Wijzigingen:** tekst van P17 in `btw-controlepunten.csv` (blijft `waarschuwing`).
- **Status:** besloten door de operator (R2-SUP-OP2, afwijkend), dubbel gecontroleerd.

<a id="sup-13"></a>
#### SUP-13 — Boeking van de afrekening na beschikking of naheffingsaanslag (R2-SUP-OP7)

- **Vraag:** hoort de boeking van de afrekening in de MVP?
- **Besluit (afwijkend van het advies):** ja. Na de teruggaafbeschikking of naheffingsaanslag (meestal binnen 8 weken)
  stelt de app een memoriaalboeking voor van het verschil uit de suppletie, met akkoord van de gebruiker (I6); bedrag uit
  het document van de Belastingdienst, met waarschuwing als het afwijkt van het verschil in de suppletie. Rente en boete
  berekent de app niet (SUP-11); staan ze op de aanslag, dan voert de gebruiker ze apart in. De tegenrekening en de
  boekingsregel worden in het ontwerp vastgelegd (geen fiscale waarde).
- **Zekerheid:** HOOG (feit: beschikking of naheffingsaanslag); LAAG (boekingsregel, ontwerpkeuze).
- **Bronnen:** BD-SUPPL p. 3–4.
- **Instelling:** nee.
- **Wijzigingen:** ontwerp en bouw bij taak 27 (V095).
- **Status:** besloten door de operator (R2-SUP-OP7, afwijkend), dubbel gecontroleerd (feit BEVESTIGD).

<a id="sup-14"></a>
#### SUP-14 — Oninbare vorderingen en pro rata (R2-SUP-OP8)

- **Vraag:** hoe worden de rest van V095 (oninbare vorderingen, pro-rata-aftrek) besloten?
- **Besluit (afwijkend van het advies):** in de MVP.
  - **Oninbare vorderingen:** recht op teruggaaf bij gehele of gedeeltelijke niet-betaling; uiterlijk één jaar na het
    opeisbaar worden van de vergoeding geacht; in mindering in de aangifte van het tijdvak waarin het recht ontstaat.
    Route: tijdvak nog open → eerstvolgende aangifte (1a/1b negatief); tijdvak voorbij en ≤ € 1.000 → eerstvolgende
    aangifte; > € 1.000 → suppletie. De app stelt de correctie voor op basis van de vervaldatum; de gebruiker bevestigt.
  - **Pro rata:** de grondslag (art. 15 lid 6 Wet OB, nadere regels bij ministeriële regeling) is bevestigd; de
    **rekenregels zijn `ONBEKEND`** (de regeling is niet gelezen, DC-BTW §6). Tot dat onderzoek klaar is, berekent de app
    geen pro-rata-aftrek of -herziening; de gebruiker voert het bedrag in (met de melding dat de app het niet berekent).
- **Zekerheid:** HOOG (oninbaar, art. 29 ongewijzigd 2020–2026); `ONBEKEND` (pro-rata-rekenregels).
- **Bronnen:** W-OB-2026 art. 29 lid 1, 2 en 4, art. 15 lid 6; BD-SUPPL p. 4.
- **Instelling:** nee.
- **Wijzigingen:** V095; onderzoek pro rata als eigen taak.
- **Status:** besloten door de operator (R2-SUP-OP8, afwijkend), dubbel gecontroleerd (oninbaar BEVESTIGD; pro rata
  NIET TE VERIFIËREN → behoudend).

### 15.5 Boekjaar en btw-aangifte vóór 2026 (MVP-48, R2-BJ-*)

BJ-01, BJ-04 t/m BJ-07 en OA-01, OA-02, OA-04, OA-06 zijn door de operator aangenomen (R2-BJ-BESLUITEN); BJ-02, BJ-03,
BJ-06 (deels), OA-03, OA-05 en OA-07 volgen de punten O-1 t/m O-7.

<a id="bj-01-r2"></a>
#### BJ-01 — Wie een afwijkend boekjaar mag kiezen

- **Besluit:** elke rechtsvorm, als instelling per administratie met het **kalenderjaar als standaard**. Bv en andere
  rechtspersoon: bevestiging "het boekjaar staat zo in de statuten" (art. 2:10a BW). Eenmanszaak en vof: bevestiging "de
  aard van de onderneming rechtvaardigt een afwijkend boekjaar (art. 3.66 Wet IB 2001)", met de melding dat de app dat niet
  beoordeelt. Vof: één boekjaar per administratie. Bij een boekjaar langer dan twaalf maanden meldt de app bij een
  IB-ondernemer dat het fiscaal wordt gesplitst (art. 3.66 lid 3) en berekent die splitsing niet.
- **Zekerheid:** HOOG (dat het mag); `ONBEKEND` (wanneer de aard van de onderneming het rechtvaardigt). DC-BJ: de Vpb
  koppelt aan "boekjaar" mits regelmatig boekhouden met jaarlijkse afsluitingen (art. 7 lid 4); "statutair" staat in
  art. 2:10a BW. Grondslag is **art. 2:10a BW** (niet "2:10 lid 3", MVP-48 F-1).
- **Bronnen:** W-BW2 art. 2:10a; W-VPB26 art. 7 lid 4; BD-VPB-BJ; W-IB26 art. 3.66 lid 1–3.
- **Instelling:** boekjaarindeling per administratie (bestaand ontwerp MVP-48 §4).
- **Status:** besloten door de operator (R2-BJ-BESLUITEN), dubbel gecontroleerd (BEVESTIGD).

<a id="bj-02-r2"></a>
#### BJ-02 — Vorm van een boekjaar: hele maanden of 52/53 weken (R2-BJ-O1)

- **Vraag:** alleen boekjaren van hele kalendermaanden, of ook 4-weken- en 52/53-wekenboekjaren?
- **Besluit (afwijkend van het advies):** de operator wil 4- en 52-weken **als instelling** "als dat een mogelijke
  oplossing is". Na de dubbele controle:
  - **Hele kalendermaanden** blijft de standaard voor elke rechtsvorm.
  - **52/53 weken** (boekjaar eindigt steeds op dezelfde weekdag) wordt een instelling **alleen voor een rechtspersoon**
    (bv), met de bevestiging dat het zo in de statuten staat en de melding "gebaseerd op één uitspraak van een gerechtshof
    voor de vennootschapsbelasting; niet in de wet geregeld".
  - **Eenmanszaak en vof:** uitgeschakeld tot er een bron is (art. 3.66 Wet IB noemt het niet; geen bron gevonden).
  - **4-4-5 of 13 perioden van vier weken:** geen boekjaarvorm maar een rapportagepatroon binnen het boekjaar; geen bron.
    Niet als boekjaarvorm aangeboden.
  - Het btw-aangiftetijdvak blijft maand, kwartaal of kalenderjaar en loopt niet mee met weken (BJ-04).
  **Correctie dubbele controle (DC-BJ A3):** "volgt niet uit een bron" in MVP-48 is onvolledig: Hof 's-Hertogenbosch
  24-06-2011 (ECLI:NL:GHSHE:2011:BS1092) aanvaardde een 52/53-wekenstelsel als boekjaar op grond van art. 7 lid 4 Wet Vpb;
  in die zaak stond het boekjaar in de statuten en begon in elk kalenderjaar een boekjaar (of dat een voorwaarde is, zegt
  het arrest niet).
- **Zekerheid:** MIDDEL (52/53 weken voor een bv: één hofuitspraak, geen wet of beleid); LAAG / `ONBEKEND` (IB, 4-4-5).
- **Bronnen:** W-BW2 art. 2:10a; W-VPB26 art. 7 lid 4; HOF-5253 r.o. 2.1–2.9, 4.1–4.2; W-IB26 art. 3.66.
- **Instelling:** S33 (§15.10).
- **Wijzigingen:** periodemodel met weekperioden (schemawijziging → expert-review); FD r. 325 en r. 507 rechtzetten
  (MVP-48 F-3).
- **Status:** besloten door de operator (R2-BJ-O1, afwijkend), dubbel gecontroleerd (A3 verwerkt). **De beperking tot
  rechtspersonen gaat ter bevestiging terug naar de operator** (§15.12 punt 3).

<a id="bj-03-r2"></a>
#### BJ-03 — Lengte van een eerste of laatste boekjaar (R2-BJ-O2)

- **Besluit:** geen wettelijk maximum gevonden; invoergrens 1 t/m 24 maanden (technische grens, geen fiscale regel), met
  een waarschuwing boven 12 maanden. De termijnen voor opmaken en deponeren tellen vanaf het einde van het boekjaar,
  ongeacht de lengte.
- **Zekerheid:** HOOG (eerste boekjaar mag langer of korter, BD-VPB-BJ; splitsing IB); MIDDEL (geen maximum: niet
  gevonden, afwezigheid is geen bewijs).
- **Bronnen:** BD-VPB-BJ; W-IB26 art. 3.66 lid 3; W-BW2 art. 2:210, 2:394.
- **Status:** besloten door de operator (R2-BJ-O2), dubbel gecontroleerd (BEVESTIGD).

<a id="bj-04-r2"></a>
#### BJ-04 — Btw-tijdvakken blijven kalendertijdvakken

- **Besluit:** ongewijzigd: maand, kwartaal (januari–maart enz.) of kalenderjaar; de rubriekentabel volgt het
  kalenderjaar van het tijdvak. Test: een boekjaar 1-7 t/m 30-6 verschuift de kwartalen niet.
- **Zekerheid:** MIDDEL (Belastingdienst letterlijk; het wetsartikel van het tijdvak is niet gelezen; DC-BJ: in de Wet OB
  is geen boekjaargebonden tijdvak gevonden, negatief bewijs).
- **Bronnen:** BD-TOEL24, BD-TOEL26; MVP-48 BD-TIJDVAK.
- **Status:** besloten door de operator, dubbel gecontroleerd (NIET TE VERIFIËREN tegen het wetsartikel; behoudend gelaten).

<a id="bj-05-r2"></a>
#### BJ-05 — Btw-handelingen die het boekjaar volgen

- **Besluit:** herziening van de aftrek (pro rata, UBSOB art. 12 lid 3) en van investeringsgoederen (art. 13 lid 2 en 3)
  horen in de aangifte over het **laatste tijdvak van het boekjaar**; de app markeert dat tijdvak en meldt het, zonder te
  berekenen. Privégebruik van diensten (art. 4 lid 2 Wet OB) is verschuldigd op de laatste dag van het boekjaar.
  **Correctie dubbele controle (DC-BJ A1):** art. 13 lid 4 Wet OB heeft een uitzondering: **is het boekjaar langer dan een
  jaar**, dan is de btw verschuldigd op de laatste dag van het **kalenderjaar** waarin de diensten worden verricht. De
  markering "laatste tijdvak" volgt bij een boekjaar langer dan twaalf maanden voor deze post dus het kalenderjaar.
  Herziening blijft achterwege bij een verschil van ten hoogste 10 procent (UBSOB art. 13 lid 4). Valt het einde van het
  boekjaar midden in een kwartaal, dan is het kwartaal met de einddatum het laatste tijdvak (afgeleid).
- **Zekerheid:** HOOG (regels en uitzondering); MIDDEL (kwartaal met de einddatum).
- **Bronnen:** W-UBESCH art. 12 lid 3, art. 13 lid 2–4; W-OB-2026 art. 13 lid 4.
- **Status:** besloten door de operator (R2-BJ-BESLUITEN), dubbel gecontroleerd (A1 verwerkt).

<a id="bj-06-r2"></a>
#### BJ-06 — Jaarafsluiting per boekjaar en twee boekjaren in één kalenderjaar (R2-BJ-O3)

- **Besluit:** zelfde werking als RA-32, met de maanden (of weken, BJ-02) van het boekjaar; aanduiding met het kalenderjaar
  waarin het eindigt, getoond als "boekjaar 2025/2026 (1-7-2025 t/m 30-6-2026)". **Afwijkend van het advies (R2-BJ-O3):**
  twee boekjaren die in hetzelfde kalenderjaar eindigen (na een wijziging van het statutaire boekjaar) worden **wél
  ondersteund**. Daarom is de sleutel van een boekjaar de **einddatum** (of een volgnummer), niet het kalenderjaar.
  Voor de Vpb is het "tussenjaar" toegestaan (BD-VPB-BJ). Voor de IB is het gevolg van twee einden in één kalenderjaar
  `ONBEKEND` (art. 3.66 lid 2 en 3 regelen het niet); bij een IB-ondernemer meldt de app dat en berekent niets fiscaals.
- **Zekerheid:** HOOG (toerekening IB aan het jaar van het einde); MIDDEL (tussenjaar Vpb); `ONBEKEND` (IB bij twee
  einden in één jaar).
- **Bronnen:** W-IB26 art. 3.66 lid 2 en 3; BD-VPB-BJ; W-VPB26 art. 7 lid 4.
- **Instelling:** nee.
- **Wijzigingen:** sleutel `jaarafsluiting.boekjaar` (schemawijziging → expert-review).
- **Status:** besloten door de operator (R2-BJ-O3, afwijkend), dubbel gecontroleerd (IB NIET TE VERIFIËREN → melding).

<a id="bj-07-r2"></a>
#### BJ-07 — KIA en afschrijving bij een afwijkend boekjaar

- **Besluit:** ongewijzigd uit MVP-48: IB per boekjaar (art. 3.66 lid 1, 3.51); zolang de verdeling bij een investering in
  een boekjaar over de jaargrens niet is uitgewerkt, geen KIA-indicatie maar de melding "KIA bij een afwijkend boekjaar:
  niet berekend" (ook voor de Vpb, RA-41). Commerciële afschrijving per maand; degressief "per boekjaar".
- **Zekerheid:** MIDDEL; `ONBEKEND` (art. 3.51 bij een boekjaar over de jaargrens).
- **Status:** besloten door de operator, dubbel gecontroleerd (tekst BEVESTIGD; gevolg NIET TE VERIFIËREN).

<a id="bj-08"></a>
#### BJ-08 — Rubriek 1d "laatste aangifte van het jaar" bij een afwijkend boekjaar (R2-BJ-O4)

- **Vraag:** is "het jaar" in rubriek 1d het kalenderjaar of het boekjaar?
- **Besluit (afwijkend van het advies):** de operator koos "boekjaar aannemen". Na de dubbele controle:
  - boekjaar **ten hoogste twaalf maanden**: rubriek 1d in de laatste aangifte van het **boekjaar** (standaard, S34);
  - boekjaar **langer dan twaalf maanden**: de laatste aangifte van het **kalenderjaar** (wet en Belastingdienst; niet
    kiesbaar);
  - bij elk afwijkend boekjaar een melding dat de algemene Belastingdienstpagina over 1d het **kalenderjaar** noemt, met
    de mogelijkheid S34 op "kalenderjaar" te zetten.
  **Correctie dubbele controle (DC-BJ A2):** "boekjaar" is juist voor privégebruik auto bij een boekjaar van ten hoogste
  twaalf maanden (BD-AUTO) en voor diensten van art. 4 lid 2 (art. 13 lid 4); de algemene pagina BD-LAATSTE spreekt alleen
  over "het afgelopen kalenderjaar"; voor de overige 1d-posten is het jaarbegrip `ONBEKEND`.
- **Zekerheid:** HOOG (auto en art. 4 lid 2; uitzondering boven twaalf maanden); MIDDEL (de keuze als geheel);
  `ONBEKEND` (overige 1d-posten; waar de autoregel nu in de regelgeving staat na het vervallen van UBSOB art. 15).
- **Bronnen:** BD-TOEL26 rubriek 1d; BD-AUTO; BD-LAATSTE; W-OB-2026 art. 13 lid 4.
- **Instelling:** S34 (§15.10).
- **Wijzigingen:** markering laatste tijdvak in de aangifte; melding; 1d blijft door de gebruiker ingevuld.
- **Status:** besloten door de operator (R2-BJ-O4, afwijkend), dubbel gecontroleerd (A2 verwerkt). **Gaat ter
  bevestiging terug naar de operator** (§15.12 punt 2).

<a id="oa-01-r2"></a>
#### OA-01 t/m OA-07 — Btw-aangifte vóór 2026

- **OA-01 (aangenomen):** per kalenderjaar van het tijdvak een eigen set rijen in `btw-aangifte-rubrieken.csv`; ontbreekt
  het jaar, dan weigering met "Voor *jaar* is de rubriekenlijst van de btw-aangifte niet vastgesteld. De export van de
  cijfers kan wel." Geen overerving. HOOG (beleid).
- **OA-02 (aangenomen):** 2024 en 2025: dezelfde 13 rubrieken als 2026, namen uit de Toelichting van dat jaar (2024: 2a
  "Leveringen/diensten waarbij de heffing van omzetbelasting naar u is verlegd"); `geverifieerd` alleen na letterlijke
  controle tegen de PDF, anders `te-valideren`. De dubbele controle bevestigt de rubriekteksten 2024 en 2025 letterlijk
  (DC-BTW §5), met het voorbehoud dat het de huidige downloads zijn (kopregel "Mei 2026"). HOOG/MIDDEL.
- **OA-03 (R2-BJ-O5):** rubrieken 2020–2023 **`ONBEKEND`**; geen rijen. De **operator vraagt de Toelichtingen 2020–2023
  op** ("automatiseer wel zoveel mogelijk": zodra de PDF's er zijn, leest een script de rubriekkoppen en zet het
  verschil met 2024 klaar voor controle). Tot dan blijft een aangifte over 2020–2023 geweigerd; boeken en export kunnen.
  De dubbele controle vond ze ook niet (alleen een uitgave van vóór 2019). LAAG.
  **Vervallen per 05-11-2026 (BTW-HIST-1/OA-08):** de Toelichtingen 2020-2023 zijn via het
  Web Archive gevonden en gelezen (`docs/btw-verificatie/2020-2025/`); de rubriekentabel is aangevuld en de aangifte
  over 2020-2023 kan na bevestiging worden opgesteld. Op 07-11-2026 zijn 2024-2025 toegevoegd (JAAR-1). Sinds
  07-11-2026 (JAAR-2) volgt de suppletieroute de wettelijke vijfjaarstermijn
  (Uitvoeringsbesluit OB 1968 art. 15 lid 1; de meldingen volgen AWR art. 20 lid 3); het vastleggen van een
  eerdere aangifte is een historische registratie en blijft mogelijk. De vaste grens van 2024 is
  vervallen.
- **OA-04 (aangenomen):** tarief en wettekst van de acht 031-codes 2020–2025 ongewijzigd; rubriek 2024–2025 bevestigd,
  2020–2023 `ONBEKEND`; rijen blijven `te-valideren`; alleen de opmerking wordt aangevuld (geen migratie).
  **Aangevuld 05-11-2026 (BTW-HIST-1/OA-08) en 07-11-2026 (JAAR-1 voor 2024-2025):** de rubriek 2020-2023 is per jaar
  gestaafd tegen de Toelichting van die jaren, zodat "2020–2023 `ONBEKEND`" niet meer geldt. De status van een code
  verandert hierdoor niet; een code die zelf nog `te-valideren` is, blijft via R03 blokkeren.
- **OA-05:** `NUL-ZONNEPANELEN` (BTWC-06); `KOR-VRIJ` met twee perioden (2020-01-01 t/m 2024-12-31 art. 25, Stb. 2018,
  511; vanaf 2025-01-01 art. 25a, Stb. 2023, 278); de nieuwe codes 2020–2025 volgens BTWC-03.
- **OA-06 (aangenomen):** `LAAG-09` blijft generiek; de wijzigingen in tabel I van 2023, 2025 (agrarische posten) en 2026
  (logies vervallen) komen in `docs/BEKENDE-BEPERKINGEN.md`. HOOG.
- **OA-07 (R2-BJ-O7):** 2024–2025 bouwen voor "btw-aangifte vóór 2026" (MVP-8); 2020–2023 eerlijk als niet beschikbaar
  tonen. **2024-2025 zijn op 07-11-2026 toegevoegd (JAAR-1); 2020-2023 volgen OA-08.**
- **OA-08 (BTW-HIST-1, 05-11-2026): sluitend besluit bij OA-03 en OA-07.** Een aangifte over **2020–2023** is
  mogelijk na een uitdrukkelijke bevestiging van de gebruiker van de twee risico's van die jaren: (1) het
  éénloketsysteem (OSS) vanaf 1 juli 2021 — OSS-omzet hoort niet in 1a/1b (*Toelichting btw-aangifte 2021* p. 9) en de
  btw daarover hoort vanaf 1 juli 2021 wél in 5b (p. 13); (2) tabel I (9%) is per 2023-01-01, 2024-01-01 en
  2025-01-01 gewijzigd, dus `LAAG-09` is per jaar geldig maar dekt per jaar andere goederen. Zonder bevestiging
  blokkeert de kern met `R08`; met bevestiging gaat de aangifte door en wordt de bevestiging in het resultaat en in de
  momentopname bewaard. De rubriekentabel voor 2020–2023 komt uit `docs/btw-verificatie/2020-2025/` (per jaar gelezen
  Toelichting, met SHA-256). Het besluit zelf staat in [`BESLUITEN.md`](BESLUITEN.md) §88. O23 in §15.11 blijft
  ongemoeid; de rubriek zelf is met dit besluit niet langer de grond voor een weigering.
- **Bronnen:** BD-TOEL24, BD-TOEL25, BD-TOEL26; W-OB-2020 t/m 2025; MVP-48 §1.
- **Status:** besloten door de operator (R2-BJ-BESLUITEN, R2-BJ-O5, O6, O7), dubbel gecontroleerd voor 2024–2026;
  2020–2023 op 05-11-2026 gestaafd tegen de Toelichting van die jaren (BTW-HIST-1/OA-08); 2024-2025 op 07-11-2026
  toegevoegd (JAAR-1).

### 15.6 Jaarrekening micro en klein (MVP-49, R2-JR-*)

JR-01 t/m JR-14 uit MVP-49 §7 zijn door de operator aangenomen (R2-JR-BESLUITEN). Punten die de dubbele controle of een
afwijkende keuze veranderen, staan hieronder volledig; de andere kort, met verwijzing naar MVP-49.

<a id="jr-01-r2"></a>
#### JR-01 — Grensbedragen als data met geldigheid

- **Besluit:** boekjaren aangevangen op of na 2024-01-01: micro € 450.000 / € 900.000 / minder dan 10; klein
  € 7.500.000 / € 15.000.000 / minder dan 50; middelgroot € 25.000.000 / € 50.000.000 / minder dan 250. Vóór 2024-01-01:
  350.000 / 700.000; 6 / 12 mln; 20 / 40 mln. Boekjaar aangevangen in 2023: keuze (S13, standaard nee). "Niet meer dan" =
  inclusief, werknemers "minder dan" = exclusief. In `data/jaarrekening/grensbedragen.csv` met
  `geldig_vanaf_boekjaar_begin`, bron en status; sinds Stb. 2024, 52 geen nieuwe verhoging (toestand 2026-07-01).
- **Zekerheid:** HOOG (micro oud en nieuw letterlijk; nieuw klein/middelgroot letterlijk); MIDDEL (oude bedragen klein en
  middelgroot alleen via de nota, niet meer in BW 2).
- **Bronnen:** W-BW2 art. 2:395a, 2:396, 2:397, 2:398 lid 4; W-STB2024 art. 1–4 en nota §3.
- **Status:** besloten door de operator (R2-JR-BESLUITEN), dubbel gecontroleerd (BEVESTIGD). Vult RA-18 aan.

<a id="jr-02-r2"></a>
#### JR-02, JR-04, JR-06, JR-07, JR-09, JR-10, JR-13, JR-14 — ongewijzigd aangenomen

- **JR-02** regime met de tweejaarsregel (hysterese; art. 2:398 lid 1 voor boekjaar 1 en 2): HOOG tekst, MIDDEL lezing.
- **JR-04** criteriumwaarden: activa uit de modelbalans, netto-omzet uit de als netto-omzet ingedeelde rekeningen
  (art. 2:377 lid 6), werknemers door de gebruiker (leeg = `ONBEKEND`); groep: vragen, niet zelf rekenen.
- **JR-06** micro: inrichting als klein (model D + I); publicatiebalans volgens art. 2:395a lid 4; geen micro-verkorte W&V.
- **JR-07** expliciete indeling rekening → modelpost; voorstel alleen uit een `geverifieerde` RGS-code; rekening met saldo
  zonder indeling blokkeert de definitieve PDF. **R2-JR-B1:** het herstel van de RGS-codes in de grootboekschema's is een
  **aparte taak vóór** de standaardindeling wordt gevuld.
- **JR-09** niet salderen (art. 2:363 lid 2); saldo aan de verkeerde kant in een tegenpost na bevestiging, zonder boeking.
- **JR-10** "vóór" of "na resultaatbestemming" bovenaan de balans (BMJ art. 11; art. 2:362 lid 2); resultaat balans = W&V.
- **JR-13** geen bezoldigingsbijlage voor micro en klein (art. 2:396 lid 5; afdeling 5 vervalt voor micro); leningen en
  voorschotten aan bestuurders (art. 383 lid 2) wel bij klein.
- **JR-14** fiscale grondslagen als keuze, standaard nee, mits alle fiscale grondslagen (art. 2:395a lid 7, 2:396 lid 6).
- **R2-JR-SJABLOON:** de correctie van `data/sjablonen/jaarrekening-bijschriften.md` (JR-B2 t/m JR-B8) gebeurt in dezelfde
  PR als de bouw van V147.
- **Zekerheid:** zoals in MVP-49 §7; de dubbele controle bevestigde alle aangehaalde artikelen (DC-BJ §3).
- **Status:** besloten door de operator (R2-JR-BESLUITEN, R2-JR-B1, R2-JR-SJABLOON), dubbel gecontroleerd.

<a id="jr-03-r2"></a>
#### JR-03 — Nieuwe grensbedragen ook op de vorige balansdatum (R2-JR-03)

- **Besluit:** instelling S35 (§15.10), standaard **aan**: de bedragen van het boekjaar waarvoor wordt opgemaakt gelden ook
  voor de vergelijkende balansdatum.
- **Zekerheid:** HOOG dat het mag ("kunnen", nota §3); de standaard is een keuze (geen bron wijst een voorkeur aan; DC-BJ:
  NIET TE VERIFIËREN als wettelijke voorkeur).
- **Bronnen:** W-STB2024 nota van toelichting §3.
- **Status:** besloten door de operator (R2-JR-03), dubbel gecontroleerd. RA-18 MIDDEL → HOOG.

<a id="jr-05-r2"></a>
#### JR-05 — Modelkeuze klein (R2-JR-MODEL)

- **Besluit:** balans **model D** (scontro), in de PDF onder elkaar afgedrukt (actief, dan passief); keuze model C
  (staffel) via S38. W&V **model I** (categoriaal); model J niet in de MVP.
- **Zekerheid:** HOOG dat C/D en I/J mogen (BMJ art. 1 lid 2); MIDDEL dat C staffel en D scontro is (afgeleid uit de
  structuur en BMJ art. 12 lid 2; het plaatje van model D is in de dubbele controle niet bekeken, in het onderzoek wel).
- **Bronnen:** W-BMJ art. 1, 3, 4, 11, 12, 14; modellen C, D, I.
- **Status:** besloten door de operator (R2-JR-MODEL), dubbel gecontroleerd (MIDDEL).

<a id="jr-08-r2"></a>
#### JR-08 — Kasstroomoverzicht (R2-JR-08)

- **Besluit (afwijkend van het advies):** V148 **wel bouwen**. De wet eist voor geen enkel regime een kasstroomoverzicht
  (het woord komt in Titel 9 alleen voor in art. 2:391 lid 3, bestuursverslag, dat voor micro en klein niet geldt). De app
  biedt het daarom aan als **aanvullend overzicht, niet wettelijk verplicht**, en beschrijft het nergens als verplicht
  (CLAUDE.md §4.3). De regel "verplicht indien > € 1 mln omzet" in het sjabloon vervalt. De indeling van rekeningen naar
  kasstroomcategorieën heeft geen wettelijke bron: voorstel per rekening, door de gebruiker te bevestigen.
- **Zekerheid:** HOOG (geen wettelijke plicht); `ONBEKEND` (wat de RJ voor klein aanbeveelt; niet raadpleegbaar).
- **Bronnen:** W-BW2 Titel 9 (art. 2:391 lid 3, 2:395a lid 6, 2:396 lid 7); W-BMJ.
- **Status:** besloten door de operator (R2-JR-08, afwijkend), dubbel gecontroleerd (BEVESTIGD).

<a id="jr-11-r2"></a>
#### JR-11 — Termijnen tonen, niet afdwingen

- **Besluit:** ongewijzigd uit MVP-49 (opmaken einde + 5 maanden, met AVA-verlenging tot ten hoogste + 10; deponeren
  vaststelling + 8 dagen; zonder vaststelling binnen 2 maanden na het opmaakeinde onverwijld deponeren met "nog niet
  vastgesteld"; uiterlijk einde + 12 maanden; maandeinde naar maandeinde; tonen, niet blokkeren). Aanvulling dubbele
  controle (DC-BJ A5): de Algemene termijnenwet verlengt een in een wet gestelde termijn die op een zaterdag, zondag of
  erkende feestdag eindigt (alleen secundair gelezen, MIDDEL). Behoudend toont de app de **kalenderdatum** met de
  opmerking dat een termijn die in het weekend of op een feestdag eindigt, mogelijk naar de eerstvolgende werkdag schuift.
  KVK-TERMIJN bevestigt 8 november voor het geval dat alle aandeelhouders bestuurder zijn (MIDDEL).
- **Zekerheid:** HOOG (termijnen); MIDDEL (rekenregel, termijnenwet).
- **Bronnen:** W-BW2 art. 2:210 lid 1, 3, 5; 2:394 lid 1–3, 6; W-ATW art. 1; KVK-TERMIJN.
- **Status:** besloten door de operator, dubbel gecontroleerd.

<a id="jr-12-r2"></a>
#### JR-12 — PDF, publicatieoverzicht en deponeringsbestand (R2-JR-12)

- **Vraag:** is de PDF een deponeringsstuk, en komt er een publicatieoverzicht?
- **Besluit (afwijkend van het advies):** de PDF is de **inrichtingsjaarrekening** voor ondertekening, AVA en archief
  (statusregel "Opgemaakt op …" / "Vastgesteld op …" / "Nog niet vastgesteld") en **geen** deponeringsstuk. Een los
  publicatieoverzicht komt **niet** in de MVP. De operator wil wél dat er **een deponeringsbestand is of komt**. Na de
  dubbele controle:
  - Deponeren door een micro- of kleine rechtspersoon is wettelijk **langs elektronische weg via SBR** (Besluit
    elektronische deponering handelsregister, art. 2 lid 1, vanaf boekjaar 2016; grondslag art. 19a Handelsregisterwet
    2007). "XBRL" is de uitleg van KVK; de wet zegt "SBR".
  - De gebruiker kan ook zonder bestand deponeren via het KVK-portaal *Zelf Deponeren Jaarrekening*; een eigen bestand is
    alleen nodig bij deponeren via SBR-software.
  - **Welk bestand** KVK voor micro en klein aanneemt (XBRL-instantie volgens welk entrypoint en welke versie van de
    Nederlandse Taxonomie, iXBRL of niet, upload in het portaal of alleen via Digipoort) is **`ONBEKEND`**. Tot het
    onderzoek in de actuele NT-documentatie (sbr-nl.nl, Logius, KVK) dat vaststelt, maakt de app **geen**
    deponeringsbestand en zegt ze dat eerlijk ("Deponeren doet u zelf bij KVK, via Zelf Deponeren Jaarrekening of via
    software met SBR"). De app deponeert nooit zelf (I7).
  **Correctie dubbele controle (DC-BJ A4):** zekerheid van "elektronisch via SBR" MIDDEL → **HOOG**; de tekst "Deponeren
  gebeurt bij KVK in XBRL" wordt "Deponeren gebeurt bij KVK, langs elektronische weg (SBR)".
- **Zekerheid:** HOOG (SBR-plicht, inhoud van het publicatiestuk art. 2:395a lid 8 en 2:396 lid 8); MIDDEL (KVK-uitleg
  XBRL, portaal); `ONBEKEND` (bestandsformaat).
- **Bronnen:** W-STB2016 art. 2–4; W-HRW art. 19a lid 1; W-BW2 art. 2:394, 2:395a lid 8, 2:396 lid 8; KVK-ZDJ; KVK-XBRL.
- **Instelling:** nee.
- **Wijzigingen:** onderzoekstaak deponeringsbestand (MVP-takenlijst taak 52); V149 blijft de bouw van het bestand.
- **Status:** besloten door de operator (R2-JR-12, afwijkend), dubbel gecontroleerd (A4 verwerkt; formaat NIET TE
  VERIFIËREN). **Het formaat en de plaats in de MVP gaan terug naar de operator** (§15.12 punt 5).

<a id="jr-15"></a>
#### JR-15 — Afronding op hele euro's in de jaarrekening (R2-JR-ONB4)

- **Vraag:** hoe toont de app de jaarrekening in hele euro's als de som van afgeronde posten 1 euro afwijkt van het
  afgeronde totaal?
- **Besluit:** **nog geen besluit** (de operator vroeg om dubbele controle). Vastgesteld: de wet (Titel 9 en het Besluit
  modellen) heeft **geen** regel over presentatie in hele euro's; het inzichtvereiste (art. 2:362 lid 1) en de
  getrouwheid (lid 3) gelden. Tot het besluit van de operator rekent de app in centen en drukt zij af **in centen**
  (geen afronding = geen verschil; behoudend). Voorstel uit de dubbele controle, ter keuze voor de operator: hele euro's,
  totalen gelijk aan de som van de getoonde posten, de afrondingsgrondslag in de toelichting.
- **Zekerheid:** MIDDEL (wet zwijgt, afwezigheid); `ONBEKEND` (RJ).
- **Bronnen:** W-BW2 art. 2:362 lid 1 en 3, 2:363 lid 1; W-BMJ.
- **Status:** dubbel gecontroleerd (BEVESTIGD dat de wet zwijgt); **open voor de operator** (§15.12 punt 7).

<a id="jr-b11-r2"></a>
#### JR-B11 — Eerste verlengde boekjaar van een bv (R2-JR-B11)

- **Besluit (afwijkend van het advies):** de jaarrekening over een verlengd eerste boekjaar wacht op MVP-8 (V061); de
  jaarrekening wordt pas vrijgegeven als het afwijkend boekjaar bestaat, niet eerst voor alleen kalenderjaren.
- **Zekerheid:** HOOG (eerste boekjaar mag langer of korter, BD-VPB-BJ).
- **Status:** besloten door de operator (R2-JR-B11, afwijkend), dubbel gecontroleerd (BEVESTIGD).

### 15.7 Fiscaal winstoverzicht (MVP-50, R2-WO-*): RA-39 t/m RA-47

Op verzoek van de operator (R2-WO-O12) krijgen deze besluiten nieuwe RA-nummers. Het overzicht is een **indicatie** en
moet **altijd door een mens worden gecontroleerd** (R2-WO-O2); de app zegt dat bij elke uitkomst.

<a id="ra-39"></a>
#### RA-39 — Omvang van het winstoverzicht (R2-WO-O1)

- **Vraag:** wat rekent het overzicht uit en wat niet?
- **Besluit:** R1 t/m R11 uit MVP-50 §6.1 (commercieel resultaat; + niet-aftrekbare kosten; + gemengde kosten; +
  bijtelling auto; + Vpb-last en uitdelingen in de W&V; − KIA + desinvesteringsbijtelling; = fiscale winst; −
  zelfstandigenaftrek en startersaftrek; − MKB-winstvrijstelling; = belastbare winst uit onderneming; Vpb-indicatie vóór
  verliesverrekening). Al het andere op de lijst "zelf invullen in de aangifte" (MVP-50 §6.2). Het overzicht boekt niets
  (I5, I6) en is geen aangifte. Een parameter die voor het jaar ontbreekt, geeft "ONBEKEND voor {jaar}" en het totaal
  "onvolledig".
  **Correctie dubbele controle (DC-WO A3):** voor de bv gebruikt R3 **niet** de IB-formule: de drempel is 0,4% van de
  loonsom als dat meer is dan € 5.700, het keuzepercentage **73,5%** (niet 80%), en alleen als de bv werknemers heeft.
  **Aanvulling (DC-WO A4):** art. 10 lid 1 e Wet Vpb noemt naast de vennootschapsbelasting ook de minimumbelasting en de
  solidariteitsbijdrage als niet aftrekbaar; R5 telt ook die terug als ze in de W&V staan.
- **Zekerheid:** HOOG (grondslagen); de omvang is een productkeuze.
- **Bronnen:** W-IB25, W-IB26 art. 3.6, 3.14–3.17, 3.20, 3.41–3.47, 3.74, 3.76, 3.79a, 10.1, 10a.4; W-VPB25, W-VPB26
  art. 8 lid 1, 5, 8, 9, 14; art. 10 lid 1; art. 20; art. 22.
- **Instelling:** nee (keuzes per jaar in het overzicht: drempel of percentage).
- **Wijzigingen:** V140; `crates/boekhoud-core` winstoverzicht; scherm (Stitch eerst).
- **Status:** besloten door de operator (R2-WO-O1, O2), dubbel gecontroleerd (A3, A4 verwerkt).

<a id="ra-40"></a>
#### RA-40 — Parameterbestand `data/belasting/winst-parameters.csv` (R2-WO-O2, O3, O4)

- **Vraag:** welke waarden, met welke status?
- **Besluit:** de 31 rijen van MVP-50 §7.2, met deze regels:
  - Rijen die letterlijk uit het wets-XML komen: **`geverifieerd` met citaat** (R2-WO-O4). De dubbele controle las alle 31
    rijen opnieuw in het XML en vond **geen verkeerd getal** (DC-WO §2).
  - Rijen uit een wetsvoorstel (startersaftrek € 10 in 2027, € 0,25 per km in 2027): **`aangekondigd`**, tellen mee met het
    label "voorstel, nog geen wet" (R2-WO-O2); na het Staatsblad bijwerken (bronwachter).
  - Geïndexeerde bedragen 2027 (drempel gemengde kosten IB, KIA): **`ONBEKEND`** tot de ministeriële regeling (R2-WO-O3).
  - **Correctie dubbele controle (DC-WO A2):** de Vpb-drempel € 5.700 wordt via art. 8 lid 14 Wet Vpb van rechtswege
    vervangen door het geïndexeerde IB-bedrag van art. 3.15 lid 1; de Vpb-rij volgt dus de IB-rij en is voor 2027 ook
    `ONBEKEND` (HOOG).
  - **Correctie dubbele controle (DC-WO A1):** de rij `bijtelling_auto_oud_grens_jaren` 2027 = 17 (`aangekondigd`) is
    onvolledig: de **geldende wet** bevat voor 2027 al **25 jaar** (Belastingplan 2026, amendement Kamerstuk 36812 nr. 102;
    volgens BP27-WV, KG-213 en Rijksoverheid; het Staatsblad zelf is niet gelezen). Het wetsvoorstel Belastingplan 2027 wil
    17 jaar (2027) en 20 jaar (2028). Behoudend volgt de app de **geldende wet**: rij 2027 = **25** met status
    `te-valideren` (MIDDEL), en het overzicht toont daarbij "voorstel Belastingplan 2027: 17 jaar" als label. Komt het
    voorstel in het Staatsblad, dan wordt het een nieuwe rij (D6).
  - Uniek: (`regeling`, `parameter`, `geldig_van`); geen overlap; een ontbrekende rij is `ONBEKEND` (nooit een lege of
    verzonnen waarde).
- **Zekerheid:** HOOG (2025 en 2026, letterlijk); HOOG (zelfstandigenaftrek 2027 € 900, Stb. 2022, 532 art. V); MIDDEL
  (aangekondigd; youngtimergrens 2027).
- **Bronnen:** W-IB25, W-IB26, W-VPB25, W-VPB26; W-STB2022 art. IV en V; BP27-WV; KG-213.
- **Instelling:** nee.
- **Wijzigingen:** nieuw databestand (nieuw bestand → expert-review); integriteitstest (D5); de rijen van MVP-50 §7.2 met
  de correctie van de youngtimerrij.
- **Status:** besloten door de operator (R2-WO-O2, O3, O4), dubbel gecontroleerd (A1, A2 verwerkt).

<a id="ra-41"></a>
#### RA-41 — KIA in de Vpb en `kia-tabel.csv` (R2-WO-O10, O4)

- **Vraag:** geldt de KIA in de Vpb, en mag `kia-tabel.csv` op `geverifieerd`?
- **Besluit:** de KIA geldt in de Vpb via art. 8 lid 1 Wet Vpb (art. 3.31 tot en met 3.52 Wet IB van overeenkomstige
  toepassing). **Correctie dubbele controle (DC-WO A5):** niet zonder de beperkingen van **art. 8 lid 8 en 9 Wet Vpb**
  (verplichtingen tegenover aandeelhouders of verbonden lichamen; beleggingsinstellingen). Bij een bv vraagt de app of zo'n
  geval speelt; bij ja geen indicatie maar "zelf invullen". `data/belasting/kia-tabel.csv` (2025 en 2026, minimum € 450,
  desinvesteringsdrempel € 2.900, termijn 5 jaar) is in de dubbele controle **letterlijk** tegen art. 3.41 lid 2, 3.45
  lid 2 b en 3.47 nagelezen en mag naar **`geverifieerd`** (R2-WO-O4); 2027 heeft bewust geen rij (art. 10.1 lid 1).
- **Zekerheid:** HOOG.
- **Bronnen:** W-VPB26 art. 8 lid 1, 8 en 9; W-IB25, W-IB26 art. 3.41 lid 2, 3.45, 3.47, 10.1.
- **Instelling:** nee.
- **Wijzigingen:** `kia.rs` (Vpb toestaan met vraag lid 8/9); status in `kia-tabel.csv`; FD §5.8.1 "IB; Vpb niet
  onderzocht" → "IB en Vpb (art. 8 lid 1 Wet Vpb)".
- **Status:** besloten door de operator (R2-WO-O10, O4), dubbel gecontroleerd. **Vervangt** in RA-35 "ONBEKEND (Vpb)"
  (§15.2).

<a id="ra-42"></a>
#### RA-42 — Vof: gemengde kosten per vennoot (R2-WO-O5)

- **Besluit:** eerst extra onderzoek vóór de bouw van de vof-tab van het overzicht. Tot dan de behoudende variant: op
  vof-niveau het totaal van de gemarkeerde rekeningen zonder drempel, verdeeld via de verdeelsleutel; per vennoot de
  drempel- of 80%-keuze op zijn aandeel; overschrijfbaar per vennoot.
- **Zekerheid:** `ONBEKEND` (per vennoot of per vof; DC-WO: niet onderzocht).
- **Status:** besloten door de operator (R2-WO-O5); onderzoek open.

<a id="ra-43"></a>
#### RA-43 — Bv: DGA als werknemer voor art. 8 lid 5 Wet Vpb (R2-WO-O6)

- **Besluit:** onderzoeken (Wet LB 1964); tot dan stelt het overzicht de vraag "Heeft de bv in dit jaar werknemers in de
  zin van de Wet op de loonbelasting 1964 (ook de DGA als die loon krijgt)?" **zonder standaardantwoord**.
- **Zekerheid:** `ONBEKEND`.
- **Status:** besloten door de operator (R2-WO-O6); onderzoek open.

<a id="ra-44"></a>
#### RA-44 — Vpb-parameter bij een boekjaar over twee kalenderjaren (R2-WO-O7)

- **Besluit:** voorlopig de parameter op de begindatum van het boekjaar. Onderzoek vóór het eerste jaar met een
  tariefwijziging; voor 2025–2027 zonder gevolg (tarieven en schijfgrens ongewijzigd, DC-WO rij 26–28).
- **Zekerheid:** `ONBEKEND` (regel); HOOG (geen gevolg 2025–2026); MIDDEL (2027).
- **Status:** besloten door de operator (R2-WO-O7).

<a id="ra-45"></a>
#### RA-45 — "IB-forfait" (R2-WO-O8)

- **Vraag:** welke regeling bedoelen FD §3.6, FD r. 450 en `GENERATIE-CATALOGUS.md` 6.9 met "IB-forfait"?
- **Besluit:** de operator noemt de bedoelde regeling (R2-WO-O8). **Dubbele controle:** in de hele tekst van de Wet IB 2001
  en de Wet Vpb 1969 (2026) komt "forfait" alleen voor als eigenwoningforfait en forfaitair voordeel (box 2 en 3); er is
  **geen** forfaitaire winstbepaling voor ondernemers (HOOG voor die wetten). Gevonden andere forfaits (tonnageregeling
  zeescheepvaart, btw-forfaits) passen niet bij de beschrijving "omzet min kosten, een aparte fiscale winstberekening".
  Zolang de operator geen regeling noemt, rekent de app **geen** forfait en blijft het woord `ONBEKEND`. **Advies:** hernoemen
  naar **"fiscale winstberekening (indicatie)"** (wat RA-39 doet), zonder verzonnen forfaitair bedrag.
- **Zekerheid:** HOOG (geen winstforfait in de wetten); LAAG (bestaan van een bedoelde regeling).
- **Bronnen:** W-IB26; W-VPB26 (hele tekst doorzocht op "forfait").
- **Status:** **open voor de operator** (§15.12 punt 1).

<a id="ra-46"></a>
#### RA-46 — Memoriaalvoorstel "last Vpb" (R2-WO-O9)

- **Besluit (afwijkend van het advies):** **in de MVP.** Vanuit het overzicht stelt de app een memoriaalboeking voor:
  debet `8900` Vennootschapsbelasting boekjaar, credit `2230` Vennootschapsbelasting (rekeningen REK-01), met akkoord
  (I6), zonder automatische boeking. Het voorstel heet "schatting vóór verliesverrekening" (art. 22 rekent over het
  belastbaar bedrag ná verliesverrekening, die pas met een beschikking gebeurt, art. 20 lid 2), noemt de posten die niet
  zijn meegenomen (MVP-50 §6.2) en laat de grondslag door de gebruiker overschrijven. Latente belastingen en de verwerking
  volgens BW 2 Titel 9 en de RJ zijn **niet onderzocht**: de app stelt die niet voor.
- **Zekerheid:** HOOG (tarief 19% / 25,8%, schijf € 200.000; Vpb niet aftrekbaar); LAAG (boekingsregel); `ONBEKEND`
  (latente belastingen).
- **Bronnen:** W-VPB26 art. 10 lid 1 e, art. 20 lid 2, art. 22.
- **Wijzigingen:** V140 en de memoriaalkern (akkoordstroom).
- **Status:** besloten door de operator (R2-WO-O9, afwijkend), dubbel gecontroleerd (DC-WO §4.2).

<a id="ra-47"></a>
#### RA-47 — Bijtelling privégebruik auto in het overzicht (R2-WO-O11)

- **Vraag:** alleen het hele jaar, met de CO2-verlaging als invoer?
- **Besluit (afwijkend van het advies):** na de dubbele controle:
  - **Deel van het jaar:** de app rekent naar rato per **hele maand** ter beschikking (voorbeeld van de Belastingdienst:
    "5/12 x 22% x de waarde van de auto") en rekent de 500 km om naar jaarbasis (12 / aantal maanden × privé-km). Label:
    "Belastingdienst-beleid, geen wettekst" (de wet zegt "op jaarbasis"). Begint of eindigt de periode midden in een maand,
    dan vraagt de app de gebruiker het aantal maanden te bevestigen (afronding dagen of maanden `ONBEKEND`). Meerdere
    auto's na elkaar of tegelijk: per auto apart, de 500 km per auto.
  - **CO2-verlaging:** voor een auto met eerste toelating in 2025 stelt de app 5% / € 1.500 voor, in 2026 4% / € 1.200
    (afgeleid uit lid 2 en de 60-maandenregel van lid 11, HOOG-bronnen); voor een auto van vóór 2025 en voor 2027 en later
    **voert de gebruiker** percentage en maximum in (wijzigingsgeschiedenis van lid 2 niet onderzocht; 2027 `ONBEKEND`).
  - Oude auto (35% van de waarde in het economische verkeer): grens 15 jaar (2025), 16 jaar (2026); 2027 volgens RA-40.
    Eerste toelating tot en met 2016: ten minste 25% (art. 10a.4). Eigen bijdrage in mindering (lid 4).
  - Bestelauto met verklaring uitsluitend zakelijk gebruik: niet onderzocht, "zelf invullen".
- **Zekerheid:** HOOG (wettekst lid 1, 2, 3, 4, 11, art. 10a.4); MIDDEL (naar rato als beleid; voorstel CO2-verlaging
  2025/2026); `ONBEKEND` (afronding deel van een maand; verlaging vóór 2025 en vanaf 2027).
- **Bronnen:** W-IB25, W-IB26 art. 3.20 lid 1–5 en 11, art. 10a.4; BD-PGA.
- **Instelling:** nee (invoer per auto per jaar).
- **Status:** besloten door de operator (R2-WO-O11, afwijkend), dubbel gecontroleerd (DC-WO §4.3).

### 15.8 Rekeningen per rechtsvorm (V207, R2-REK-*)

De rijen zelf staan in [`onderzoek/MVP-V207-REKENINGEN-PER-RECHTSVORM.md`](onderzoek/MVP-V207-REKENINGEN-PER-RECHTSVORM.md)
§4–§7; de operator nam ze aan (R2-REK-RIJEN). Deze paragraaf legt de punten met een fiscale of wettelijke kant vast.

<a id="rek-01"></a>
#### REK-01 — Rijen en RGS-codes per rechtsvorm (R2-REK-RIJEN, O3, O4, O5, O6, O13)

- **Vraag:** welke rekeningen komen per rechtsvorm in `data/`, met welke RGS-code?
- **Besluit:** de rijen van V207: zzp +2 (`3010` `BEivKapPro`, `3020` `BEivKapPrs`), nieuw `grootboekschema-vof.csv` met
  12 rijen (vennoot 2–5: `BEivKa2Ond` … `BEivKa5Prs`), MKB +6 (`1240`, `2300`, `2310`, `2451`, `8900`, `8910`) en −3
  (`9500`, `9501`, `2440` uit de seed), plus de 26 RGS-rijen voor `data/rgs/` (`geverifieerd` voor code en omschrijving,
  niet voor de koppeling aan een rekening). Bv-rijen in het MKB-bestand (O13). Rekeningen die niet bij de rechtsvorm horen,
  blijven in de MVP staan en worden daarna bij de inrichting inactief gezet (O3). Saldi van `3010`/`3020`/`2451` blijven na
  de jaarafsluiting staan (O5).
  **Afwijkend van het advies:** (O4) extra privérekeningen op **niveau 5** worden toegevoegd. De codes bestaan in RGS 3.7
  onder `BEivKapPro` (onder meer `…Pmv` privégebruik materiële vaste activa, `…Ppr` privé-premies, `…Pri`
  privé-belastingen, `…Piz` privé-aandeel in zakelijke lasten, `…Ovp` overige privé-opnamen; alle D, niveau 5). Let op:
  `BEivKapPbe` "Privé-belastingen" bestaat óók op niveau 4. Nummers en namen van deze rekeningen worden in de PR
  voorgesteld en door de operator gekeurd (MVP-3). (O6) rekening `3000` gaat **nu** van `BEivKap` (niveau 3) naar
  **`BEivKapOnd`** (niveau 4, C, "Ondernemingsvermogen exclusief fiscale reserves fiscaal"), gelijk aan `3100`/`3200`/…;
  dat vraagt een datamigratie zoals 032 en het bijwerken van de pin-test van C13.
  **Correctie dubbele controle (DC-REK A1):** het eliminatiefilter `Uitbr5` staat bij **alle** codes `BEivKa3…` t/m
  `BEivKa5…` en bij `BSchOvsRcb`, niet alleen bij `BEivKa5Pro`; de codes zelf kloppen.
- **Zekerheid:** HOOG (alle 26 codes letterlijk in RGS 3.7, ook nagelopen in de dubbele controle); MIDDEL (lezing van de
  eliminatiefilters); LAAG (nummers en namen, productkeuze).
- **Bronnen:** RGS37 (tabs `Totaal-RGS3.7-def`, `MKB-RGS3.7-def`, `Recap`).
- **Instelling:** S41 (vennoten vastleggen, §15.10).
- **Wijzigingen:** `data/grootboekschema/*`, `data/rgs/rgs-taxonomie-structuur.csv`; migratie voor `3000` en voor
  `2230`/`2250` (REK-05); actie "meegeleverde rekeningen bijwerken" (V207 R2); tests V207 §9. Rijen `te-valideren`.
- **Status:** besloten door de operator (R2-REK-RIJEN, O3, O4, O5, O6, O13), dubbel gecontroleerd (A1 verwerkt).

<a id="rek-02"></a>
#### REK-02 — Rekening-courant DGA (R2-REK-O7, O8)

- **Besluit:** het **bestuurderspaar** `BVorOvrRcb` (vordering, `1240`) en `BSchOvsRcb` (schuld, `2300`), via de
  omslagcode aan elkaar gekoppeld; **twee rekeningen** in de MVP (de soort ligt per rekening vast; een automatische omslag
  is later). Is de DGA géén bestuurder (bijvoorbeeld bestuurd door een holding), dan hoort het aandeelhouderspaar
  `BVorOvrRca` en `BSchOvsSaa`; de inrichting vraagt dat. Echte leningen aan bestuurders kunnen op `BVorOvrLvb`.
  **Correctie dubbele controle:** BW 2:383 lid 2 is nu **gelezen** (HOOG voor de tekst): leningen, voorschotten en
  garanties aan bestuurders worden opgegeven met openstaand bedrag, rentevoet en aflossingen. Dat geldt voor klein (art.
  2:396 lid 5 sluit alleen lid 1 uit) en **niet** voor micro (afdeling 5 vervalt, art. 2:395a lid 6). Of een
  rekening-courant een "lening of voorschot" is, volgt niet uit de wettekst (MIDDEL).
- **Zekerheid:** HOOG (codes, art. 383 lid 2 tekst); MIDDEL (kwalificatie rekening-courant).
- **Bronnen:** RGS37; W-BW2 art. 2:383 lid 2, 2:395a lid 6, 2:396 lid 5.
- **Status:** besloten door de operator (R2-REK-O7, O8), dubbel gecontroleerd.
- **Aanvulling 01-12-2026 (D12, PR #1976, besluit HERSTEL-16):** het aandeelhouderspaar staat nu in de MKB-uitbreiding
  als `1241` *Vordering op aandeelhouder* (`BVorOvrRca`) en `2301` *Schuld aan aandeelhouder* (`BSchOvsSaa`).
  Beide codes zijn op 01-12-2026 met `python3 -I tools/rgs/genereer_rgs.py <cache> --controle` tegen de officiële
  `RGS 3.8-def.xlsx` van referentiegrootboekschema.nl (SHA-256 vastgepind in het script; versie RGS 3.8, het publicatiejaar is niet apart vastgesteld;
  definitief) gecontroleerd: actief, niet dubbel, passend bij de soort; `data/rgs/` is gelijk aan de bron.
  **Zekerheid:** HOOG (codes, letterlijk in RGS 3.8); LAAG (de nummers `1241`/`2301` en de namen zijn een productkeuze
  zonder externe bron). De rijen blijven `te-valideren` voor de btw-koppeling; `status_rgs` is `geverifieerd`.

<a id="rek-03"></a>
#### REK-03 — W&V met "resultaat vóór belastingen" (R2-REK-O9)

- **Besluit (afwijkend van het advies):** **nu**: de W&V toont de `WBel…`-rekeningen (`8900`, `8910`) apart na het
  resultaat vóór belastingen, met daarna het resultaat na belastingen. **Dubbele controle:** dit is **wettelijk verplicht**:
  art. 2:377 lid 1 BW eist afzonderlijk de belastingen over de gewone bedrijfsuitoefening en het resultaat na belastingen,
  ook voor micro (art. 2:395a lid 5 laat lid 1 onder a staan). De huidige stand (Vpb tussen de lasten) is niet conform.
- **Zekerheid:** HOOG.
- **Bronnen:** W-BW2 art. 2:377 lid 1, 2:395a lid 5; RGS37 (sortering `Z.03`).
- **Wijzigingen:** `crates/boekhoud-core/src/rapportage.rs` (groep belastingen op RGS-prefix `WBel`), web, tests.
- **Status:** besloten door de operator (R2-REK-O9, afwijkend), dubbel gecontroleerd (BEVESTIGD). Gebouwd 20-10-2026 op
  tak `mvp-vies-wv` (te beoordelen; `VOORTGANG.md` F724, §4.25).

<a id="rek-04"></a>
#### REK-04 — Dividend: rekeningen, netto en bruto, dividendbelasting (R2-REK-O10, O11, O14)

- **Besluit:** dividend op een aparte mutatierekening **`2451`** `BEivOreOvwDiv` onder de niet verdeelde winst `2450`
  (O10). `2310` Te betalen dividend staat **netto** (na dividendbelasting); de in te houden dividendbelasting staat op
  `2250` (O14). Bestaande `9500`/`9501` (dividend als kosten): **waarschuwing**, de gebruiker zet ze zelf inactief, geen
  migratie (O11).
  **Correctie dubbele controle (DC-REK A3):** het tarief van de dividendbelasting is niet `ONBEKEND` maar **15%** van de
  opbrengst (art. 5 Wet DB 1965). De app rekent het in de MVP niet uit; neemt zij het ooit op in `data/`, dan als
  `geverifieerd` met bron. Brutering (×100/85) alleen als de bv de belasting voor haar rekening neemt (art. 6 lid 1).
  **Correctie dubbele controle (DC-REK A2):** het boekingsvoorbeeld van V207 §6.3 (`2250` al bij **vaststelling** van het
  dividend) is **geen regel**: de inhouding gebeurt op het tijdstip waarop de opbrengst **ter beschikking is gesteld**
  (art. 7 lid 3 Wet DB); vaststelling en terbeschikkingstelling vallen niet altijd samen, en de wet definieert dat tijdstip
  niet. Tot dit is onderzocht, bouwt de app **geen** voorgestelde dividendboeking met dividendbelasting; de gebruiker boekt
  het memoriaal zelf. Afdracht op aangifte binnen één maand na het ontstaan van de belastingschuld (art. 19 lid 3 AWR;
  MIDDEL, een ministeriële regeling met een tijdvak is niet uitgesloten).
  **Informatief (DC-REK A6):** voor `2310` bestaat ook de specifiekere code `BSchDhaDha` "Uit te keren dividend aan houders
  van aandelen"; `BSchOvsTbd` blijft geldig. Welke de SBR-taxonomie gebruikt, is niet onderzocht.
- **Zekerheid:** HOOG (codes, tarief, art. 7 netto/bruto); `ONBEKEND` (tijdstip "ter beschikking gesteld"); MIDDEL
  (afdrachttermijn).
- **Bronnen:** W-DB art. 1, 3, 4, 5, 6, 7, 9; W-AWR art. 19 lid 3; RGS37.
- **Status:** besloten door de operator (R2-REK-O10, O11, O14), dubbel gecontroleerd (A2, A3 verwerkt). **Het tijdstip van
  inhouding gaat terug naar de operator** (§15.12 punt 4).

<a id="rek-05"></a>
#### REK-05 — Correctie RGS-code van `2230` en `2250` (R2-REK-O12)

- **Besluit:** **nu**, met een datamigratie: `2230` Vennootschapsbelasting → `BSchBepVpb`, `2250` Dividendbelasting →
  `BSchBepTdb` (beide C, niveau 4; omslag naar `BVorVbkTvv`/`BVorVbkTtv`). De oude codes `BLmdVbVBTvBeTa` en
  `BLmdLbIbDbTeBeTa` bestaan niet in RGS 3.7. Migratie zoals 032: alleen de exacte oude seedwaarde, alleen
  niet-gearchiveerde administraties, idempotent, SQLite en MySQL, met tests. **Het migratienummer** is het eerstvolgende
  vrije nummer bij de bouw: "034" wordt in vier onderzoeken voor verschillende wijzigingen genoemd (F690).
- **Zekerheid:** HOOG.
- **Bronnen:** RGS37.
- **Status:** besloten door de operator (R2-REK-O12), dubbel gecontroleerd (BEVESTIGD).

### 15.9 Vof (VOF-FO, R2-VOF-*)

<a id="vof-01"></a>
#### VOF-01 — Wettelijk kader van de verdeling

- **Vraag:** wat zegt de wet over winst- en verliesverdeling in een vof?
- **Besluit:** de vof is een maatschap onder een gemeenschappelijke naam (art. 16 WvK); de verdeling volgt de
  overeenkomst. **Dubbele controle (nieuw gevonden):** zonder afspraak is ieders aandeel evenredig aan de inbreng (art.
  7A:1670 lid 1; wie alleen arbeid inbracht, als de vennoot met de kleinste inbreng, lid 2). De app past die
  standaardverdeling **niet** toe: zonder verdeelsleutel geen verdeling (VOF-FO N4 blijft), maar de helptekst noemt nu de
  bron. Een beding dat **alle winst** aan één vennoot geeft, is **nietig** (art. 7A:1672 lid 1); een beding dat alle
  **verliezen** bij één of meer vennoten legt, mag (lid 2). Een beding dat de vaststelling van het aandeel aan een vennoot
  of derde overlaat, geldt als niet geschreven (art. 7A:1671). Extern blijft elke vennoot hoofdelijk verbonden (art. 18
  WvK). De app **waarschuwt** (blokkeert niet) bij een winstsleutel waarin één vennoot 100% heeft (DC-REK A5).
- **Zekerheid:** HOOG (wettekst toestand 2025-07-01); `ONBEKEND` of de Wet modernisering personenvennootschappen op
  20-10-2026 is aangenomen of in werking is (dan opnieuw bekijken).
- **Bronnen:** W-WVK art. 16, 18; W-BW7A art. 7A:1655, 1670, 1671, 1672.
- **Status:** dubbel gecontroleerd (bron nieuw gevonden). Vervangt het vof-deel van RA-32 en O14 (§15.2).

<a id="vof-02"></a>
#### VOF-02 — Aparte verliessleutel (R2-VOF-OP3)

- **Besluit (afwijkend van het advies):** een **aparte verliessleutel** is mogelijk, als instelling S39 (§15.10): standaard
  volgt het verlies de winstsleutel; aan = een eigen sleutel per boekjaar voor een negatief resultaat. Juridisch gedekt: de
  wet spreekt van het aandeel "in de winsten en de verliezen" en staat een afwijkende verliesverdeling uitdrukkelijk toe
  (art. 7A:1670, 1672 lid 2). Of de fiscus een afwijkende verdeling zakelijk vindt, is niet officieel onderzocht.
- **Zekerheid:** HOOG (civiel); `ONBEKEND` (fiscale zakelijkheid; alleen een uitspraak via zoekresultaat).
- **Bronnen:** W-BW7A art. 7A:1670, 1672.
- **Status:** besloten door de operator (R2-VOF-OP3, afwijkend), dubbel gecontroleerd.

<a id="vof-03"></a>
#### VOF-03 — Voorafverdeling in de MVP (R2-VOF-OP4)

- **Besluit (afwijkend van het advies):** **in de MVP**: per vennoot per boekjaar vaste bedragen vóór de procentuele
  verdeling (arbeidsvergoeding, rente over het kapitaal, vergoeding buitenvennootschappelijk vermogen), instelling S40. De
  boeking gebruikt de RGS-mutatiecodes per firmant onder `BEivKapOnd` en `BEivKa2Ond` … `BEivKa5Ond`: `…Arb`
  Arbeidsvergoeding, `…Rgv` Rente geïnvesteerd vermogen, `…Vbv` Vergoeding buitenvennootschappelijk vermogen, `…Aow`
  Aandeel in de overwinst (alle C, niveau 5). Is de voorafverdeling groter dan het resultaat, dan krijgt de rest een
  verlies; de app toont dat en vraagt bevestiging. Geen fiscale berekening (MVP-1).
- **Zekerheid:** HOOG (geen verbod, art. 7A:1670 is aanvullend recht; RGS-codes bestaan); `ONBEKEND` (fiscale behandeling).
- **Bronnen:** W-BW7A art. 7A:1670; RGS37.
- **Status:** besloten door de operator (R2-VOF-OP4, afwijkend), dubbel gecontroleerd.

<a id="vof-04"></a>
#### VOF-04 — Zesde vennoot en minimum van twee (R2-VOF-OP2, OP11)

- **Besluit:** (OP2) RGS 3.7 kent alleen firmant 1–5; de standaardinrichting weigert een zesde vennoot; de gebruiker maakt
  dan eigen rekeningen (RGS `ONBEKEND`) met waarschuwing V-K8. De wet noemt **geen maximum** (art. 7A:1655 "twee of
  meerdere personen"): de grens van vijf is een productkeuze, geen wettelijke eis. (OP11) **Correctie dubbele controle
  (DC-REK A4):** er **is** een bron voor het minimum: een maatschap (en dus een vof) is een overeenkomst tussen "twee of
  meerdere personen" (art. 7A:1655 met art. 16 WvK). Een **waarschuwing** bij minder dan twee vennoten mag dus met
  bronverwijzing; **niet blokkeren**, want een administratie kan tijdelijk één vennoot hebben (na uittreden; gevolg voor het
  voortbestaan niet onderzocht).
- **Zekerheid:** HOOG (twee of meer; geen maximum); `ONBEKEND` (gevolg bij één vennoot).
- **Bronnen:** W-BW7A art. 7A:1655; W-WVK art. 16; RGS37.
- **Status:** besloten door de operator (R2-VOF-OP2, OP11), dubbel gecontroleerd. **De waarschuwing (nu met bron) gaat
  ter bevestiging terug naar de operator** (§15.12 punt 9).

<a id="vof-05"></a>
#### VOF-05 — Overige vof-keuzes (R2-VOF-OP5, OP7, OP8)

- **Besluit:** (OP5) afrondingsrest naar de vennoot met het hoogste percentage, bij gelijkheid het laagste vennoot-id
  (rekenkundige ontwerpkeuze; I2 blijft: HALF_UP per regel). (OP7) de verdeling volgt het resultaat van de jaarafsluiting;
  een correctie in een later jaar wordt in dat jaar verdeeld (RA-32, I4). (OP8, afwijkend) rechtsvorm wijzigen (vof naar
  bv) **wel ondersteunen**: productkeuze, niet fiscaal onderzocht; ontwerp nodig (wat er met vennoten, sleutels en
  rekeningen gebeurt) vóór de bouw.
- **Zekerheid:** LAAG (ontwerpkeuzes; wet en RGS zeggen er niets over).
- **Status:** besloten door de operator, dubbel gecontroleerd (NIET TE VERIFIËREN: ontwerpkeuzes).

### 15.10 Nieuwe instellingen uit §5, §14 en §15

Vervolg op de tabel in §5 (S01 t/m S32), aangevuld met de instellingen uit §14 (S42) en §15 (S33–S41). "Zekerheid standaard" volgens de notatie van §15.

| # | Instelling (gebruikerstekst) | Scope | Waarden | Standaard | Geldigheidsdatum | Zekerheid standaard | Punt |
|---|---|---|---|---|---|---|---|
| S33 | Vorm van het boekjaar | per administratie | hele kalendermaanden / 52 of 53 weken (alleen bv en andere rechtspersoon) | hele kalendermaanden | ja (per boekjaar) | MIDDEL (52/53: één hofuitspraak) | BJ-02 |
| S34 | Rubriek 1d (privégebruik) bij een afwijkend boekjaar van ten hoogste 12 maanden | per administratie | laatste aangifte van het boekjaar / laatste aangifte van het kalenderjaar | boekjaar (besluit operator); boven 12 maanden altijd kalenderjaar | nee | MIDDEL | BJ-08 |
| S35 | Nieuwe grensbedragen ook voor de vorige balansdatum (voorgesteld als S13b) | per administratie | aan / uit | aan | nee | HOOG dat het mag; standaard keuze | JR-03 |
| S36 | Fiscale grondslagen toepassen in de jaarrekening | per jaarrekening | ja / nee | nee | nee | HOOG (keuze); behoudend | JR-14 |
| S37 | Balans opgesteld vóór of na resultaatbestemming | per jaarrekening | vóór / na | vóór (na alleen met ingevoerd voorstel of AVA-besluit) | nee | HOOG | JR-10 |
| S38 | Model van de balans (klein) | per administratie | model D (scontro) / model C (staffel) | model D | nee | MIDDEL | JR-05 |
| S39 | Aparte verliessleutel gebruiken (vof) | per administratie, per boekjaar | ja / nee | nee (verlies volgt de winstsleutel) | ja (per boekjaar) | LAAG (productkeuze; civiel HOOG) | VOF-02 |
| S40 | Voorafverdeling per vennoot (arbeidsvergoeding, rente over kapitaal, vergoeding buitenvennootschappelijk vermogen) | per vennoot, per boekjaar | bedragen | leeg (geen voorafverdeling) | ja (per boekjaar) | LAAG | VOF-03 |
| S41 | Vennoten bijhouden | per administratie (alleen vof) | alleen via rekeningnamen / met vennotenlijst | met vennotenlijst (nodig voor verdeelsleutel en voorafverdeling) | nee | LAAG (productkeuze, R2-REK-O2) | REK-01 |
| S42 | Afrondingsmethode btw op facturen | per administratie | per regel / per factuurtotaal per tarief | per regel (I2; de bron geeft geen standaard, behoudend) | ja (per maand, eerste dag; migratie 055) | LAAG (geen standaard in de bron; beide methoden HOOG, KV-B4) | KV-B4 |

### 15.11 Wat `ONBEKEND` blijft na de dubbele controle

| # | Punt | Punt hierboven | Gevolg in de app |
|---|---|---|---|
| O23 | Rubriekindeling btw-aangifte 2020–2023 — **gesloten 5-11-2026**, zie hieronder | OA-03, BTWC-03 | aangifte 2020–2023 alleen na bevestiging (BTW-HIST-1); 5a van 2020-2025 is op 7-11-2026 met de suppletie-toelichting geverifieerd; boeken en export kunnen |
| O24 | Goederenlijst bijlage A Uitvoeringsbeschikking OB; aftrekvoorwaarden bij invoer — **gesloten 22-11-2026**, zie `docs/btw-verificatie/INKOOP-INVOER-GROEP.md` | BTWC-02 | geen melding meer nodig; de lijst en art. 10 zijn gelezen |
| O25 | Rubriek (2a of 4a) van een dienst aan een Nederlandse onroerende zaak door een niet-EU-ondernemer — **gesloten 20-11-2026: 2a** (art. 6b lokaliseert de dienst bij de onroerende zaak; 2a is de algemene verleggingsrubriek) | BTWC-02 | opmerking: onroerende dienst gaat naar 2a; `INKOOP-NIETEU-DIENST-*` blijft 4a voor de overige diensten; 2a-codes zijn `INKOOP-NIETEU-ONROEREND-21` en `-09` |
| O26 | Begindatum en wettelijke grondslag van de grens € 1.000; verlenging van de achtweekstermijn naar een werkdag | SUP-02, SUP-03 | behoudend: "minder dan" vóór 2025; geen verlenging |
| O27 | Rekenregels pro-rata-aftrek (ministeriële regeling art. 15 lid 6) | SUP-14 | niet berekend; invoer door de gebruiker |
| O28 | 52/53 weken en 4-4-5 voor de IB; IB-gevolg van twee boekjaren in één kalenderjaar | BJ-02, BJ-06 | uit voor IB; melding |
| O29 | Jaarbegrip van de overige 1d-posten; plaats van de autoregel na het vervallen van UBSOB art. 15 | BJ-08 | S34 met melding |
| O30 | Exact deponeringsbestand voor micro en klein (entrypoint, NT-versie, iXBRL, upload) | JR-12 | geen bestand; eerlijke melding |
| O31 | Afronding op hele euro's in de jaarrekening; RJ-aanbevelingen (kasstroom, afronding) | JR-15, JR-08 | centen tot het besluit; kasstroom als aanvullend overzicht |
| O32 | Youngtimergrens 2027 in het Staatsblad; status Belastingplan 2027; CO2-verlaging vóór 2025 en vanaf 2027; afronding van een deel van een maand | RA-40, RA-47 | geldende wet met label; invoer door de gebruiker |
| O33 | Gemengde kosten per vennoot of per vof; DGA als werknemer; Vpb-parameter bij boekjaar over twee jaren; latente belastingen | RA-42 t/m RA-44, RA-46 | behoudend; vraag zonder standaard; niet voorgesteld |
| O34 | Tijdstip "ter beschikking gesteld" bij dividend; tijdvak van de dividendbelasting | REK-04 | geen voorgestelde dividendboeking met dividendbelasting |
| O35 | Fiscale zakelijkheid van een afwijkende verlies- of voorafverdeling; status Wet modernisering personenvennootschappen | VOF-01 t/m VOF-03 | geen fiscale berekening (MVP-1) |
| O36 | Of een rekening-courant met de DGA onder art. 2:383 lid 2 BW valt | REK-02 | gebruiker bevestigt bij de toelichting |

#### O23 — Rubriekindeling btw-aangifte 2020–2023: **gesloten 5 november 2026**

**Vraag.** Zijn de rubrieken **1a, 1b, 1e, 2a, 3a, 3b, 4a, 4b en 5b** van de btw-aangifte in 2020, 2021, 2022 en 2023
hetzelfde genummerd en hebben zij dezelfde betekenis als in 2026? Zo ja, dan is de rubriek van de historische rijen in
`data/btw/btw-codes-2026.csv` (de rijen met `geldig_van` 2020-01-01 en de `NUL-ZONNEPANELEN`-rij vanaf 2023-01-01) geen
open punt meer. De vraag kwam uit OA-03 en BTWC-03; de *Toelichting bij de aangifte omzetbelasting* van die vier jaren was
op de server van de Belastingdienst niet meer te vinden (HTTP 404) en de brochurepagina biedt alleen 2024–2026 aan.

**Besluit (5-11-2026).** **Ja, de rubriek is voor 2020-2023 gestaafd.** De vier originele edities van de *Toelichting bij
de aangifte omzetbelasting* zijn in het **Web Archive** bewaard en gelezen (originele PDF's van de Belastingdienst, geen
samenvattingen van derden). De rubrieken 1a, 1b, 1e, 2a, 3a, 3b, 4a, 4b en 5b hebben in alle vier de jaren hetzelfde
nummer, dezelfde kop en dezelfde betekenis als in 2026; het eindoordeel per jaar is **`stabiel`**. De onderbouwing per
jaar, met de letterlijke citaten en paginanummers, staat in
[`docs/btw-verificatie/2020-2025/CONCLUSIE.md`](btw-verificatie/2020-2025/CONCLUSIE.md) (`RUBRIEKEN-2020.md` … `RUBRIEKEN-2023.md`).
Daarmee vervalt de grond waarop O23 rustte: de rubriek is niet langer `ONBEKEND`.

| Jaar | Document | Gelezen kopie (Web Archive) | SHA-256 van de gelezen PDF |
|---|---|---|---|
| 2020 | Toelichting bij de aangifte omzetbelasting 2020 (`ob0731t01fd.pdf`) | `https://web.archive.org/web/20210401135314id_/https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t01fd.pdf` | `4c2b6670a30c73d6a8581289bb5c068bdd0a9c64701123eaf496a48d9f3fc6c9` |
| 2021 | Toelichting bij de aangifte omzetbelasting 2021 (`ob0731t11fd.pdf`) | `https://web.archive.org/web/20210919200139id_/https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t11fd.pdf` | `fe1484c6757f42b9c124871775c17f37375930bc2c50b2f730a8d506bd83df73` |
| 2022 | Toelichting bij de aangifte omzetbelasting 2022 (`ob0731t21fd.pdf`) | `https://web.archive.org/web/20230629084000id_/https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t21fd.pdf` | `ff4a9e33d77b18c5adf5f0698a3b1cb5bac59785688c9c609599013762b38cc5` |
| 2023 | Toelichting bij de aangifte omzetbelasting 2023 (`ob0731t31fd.pdf`) | `https://web.archive.org/web/20230629084100id_/https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_dig_aangifte_omzetbelasting_ob0731t31fd.pdf` | `fd1f20292f1bf8615c8f4b3e2740eb9fcb8593ae597657df6d2709f2f7427a2f` |
| 2026 (ijkpunt) | Toelichting bij de btw-aangifte 2026 (`ob0731t63fd.pdf`, nog online) | `https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf` | `c50ca3dfec4c0fdc0e268bf40b01a57bd616962fa61ca8f48f6779727b8f7562` (op 5-11-2026 opnieuw opgehaald: 399.431 bytes) |

De vier originele adressen op `download.belastingdienst.nl` geven op 1 november 2026 HTTP 404; de bestandsnaam volgt de
vaste reeks `ob0731t<jaartal><revisie>fd.pdf`. **2024 en 2025 zijn niet opnieuw gelezen**: die waren al bevestigd in OA-02
en BTWC-03 (BD-TOEL24 en BD-TOEL25) en blijven zoals ze zijn.

**Wat vaststaat en wat niet.** De *koppen* van 1a/1b, 1e, 2a, 3a, 3b, 4a, 4b en 5b zijn in 2020-2023 gelijk aan 2026; de
*koppeling* van 3b aan de opgaaf ICP en van 2a aan 5b is gelijk; en de regel dat een vrijgestelde prestatie niet in de
aangifte wordt opgenomen staat er in alle vier de jaren letterlijk. Het enige tekstuele verschil in de koppen is 2a:
in 2026 "waarbij de **btw** naar u is verlegd", in 2020-2023 "waarbij de **heffing van omzetbelasting** naar u is
verlegd" — dezelfde rubriek, kortere bewoording. De Toelichting noemt bij 1a/1b **geen percentage**; dat "hoog" in deze
jaren 21% en "laag" 9% was, volgt uit de Wet OB 1968 en is voor 2020-2025 al gecontroleerd in OA-04 en BTWC-03 (niet
herhaald en niet betwist). Het aangifteformulier zelf (Mijn Belastingdienst Zakelijk) is niet gezien; de toelichting is
de officiële uitleg bij precies dat formulier.

**Zekerheid.** **HOOG**: de rubriekkoppen en -teksten zijn letterlijk in de bron gelezen, per jaar en met paginanummer
vastgelegd in `RUBRIEKEN-<jaar>.md`, met het SHA-256 van elke gelezen PDF.

**Wat er in de data verandert (5-11-2026).** In `data/btw/btw-codes-2026.csv` is de kolom `opmerking` van **14 rijen**
bijgewerkt: de dertien rijen met `geldig_van` 2020-01-01 die nog "Rubriek 2020-2023 ONBEKEND (O23)" zeiden en de rij
`NUL-ZONNEPANELEN` vanaf 2023-01-01. Zij noemen nu de rubriekbron per jaar (Web Archive, met het pad naar
`docs/btw-verificatie/2020-2025/RUBRIEKEN-<jaar>.md`) en, waar die er is, hun eigen resterende open punt. **Geen status is
gewijzigd** (71 datarijen, 23 `geverifieerd`, 46 `te-valideren`, gelijk aan de stand van 2-11-2026), en ook tarief,
rubriek, basisregel, `geldig_van`, `geldig_tot`, `peilregel`, `grondslag` en `btw_aangifte` zijn niet gewijzigd. Van de
twee rijen waarvan het eigen rapport een ander open punt noemt, zegt de `opmerking` dat nu zelf: `VRIJ-FIN` (de
aftrekuitzondering voor financiële diensten aan afnemers buiten de EU, F-1) en `INKOOP-VERLEGD-NL-09` (de statuswissel
volgens de werkwijze; de bron zelf is op 5-11-2026 nageslagen). **Correctie 5-11-2026 (review van #650):** deze alinea
zei eerst dat die twee `opmerkingen` een nog niet nageslagen bron noemden. Dat was onjuist: dezelfde levering slaat die
twee bronnen juist na in `docs/btw-verificatie/2020-2025/WET-TABEL-I-B8-EN-ART11-J.md`, en bij `VRIJ-FIN` is de
aftrekuitzondering het open punt dat het eigen rapport al noemde. De twee cellen en deze alinea zijn rechtgezet; de status
van beide rijen blijft `te-valideren`. Het onderzoeksdocument `docs/onderzoek/MVP-57-NUL-ZONNEPANELEN.md` heeft een gedateerde
correctienoot en de bijbehorende rijtekst, zodat de onderzoeksnotitie en de tabel gelijk blijven.

**Statuswissel 5-11-2026 (tweede levering).** De bronnen uit
[`WET-TABEL-I-B8-EN-ART11-J.md`](btw-verificatie/2020-2025/WET-TABEL-I-B8-EN-ART11-J.md) zijn voldoende om de
historische rijen van `VRIJ-FIN` en `INKOOP-VERLEGD-NL-09` te sluiten: tarief, rubriek, basisregel, geldigheidsdatums
en aftrekbaarheid zijn voor beide rijen bevestigd, met het letterlijke citaat van art. 11 lid 1 onderdeel i-k, tabel I
onderdeel b post 8 en art. 15 lid 2 onderdeel c Wet OB 1968 (toestanden 2020-01-01 en 2025-01-01, plus 2021-07-01,
2022-01-01, 2023-01-01, 2024-01-01 en 2026-01-01 voor onderdeel c, art. 11 i-k en post 8 gelijk bevonden). Bij
`VRIJ-FIN` is `nee` (voorbelasting niet aftrekbaar) de hoofdregel; de uitzondering van art. 15 lid 2 onderdeel c
(ontvanger buiten de Unie gevestigd, of de handelingen hangen rechtstreeks samen met goederen die bestemd zijn om uit
de Unie te worden uitgevoerd) is in 2020-2026 gelijk gebleven en hoort bij de pro-rata (F-1), niet bij de velden van de
rij. Beide rijen staan sindsdien op `geverifieerd`, met een `opmerking` die de nageslagen bron noemt. De stand is
**25 `geverifieerd` en 46 `te-valideren`** op 71 datarijen.

**Wat er in de code verandert.** **Geen gedragswijziging.** De doc-comment bij `RUBRIEK_ONBEKEND`
(`crates/boekhoud-core/src/btw.rs`) en de toelichting bij de test `rijen_2020_2025_dragen_hun_bron_of_hun_open_punt`
beschrijven de nieuwe stand; die test eist nu van een `te-valideren`-historische rij dat zij de rubriekbron noemt in
plaats van "ONBEKEND (O23)". De aangifte over 2020-2023 wordt **nog steeds geweigerd**, maar niet meer omdat de rubriek
onbekend is: `data/belasting/btw-aangifte-rubrieken.csv` bevat alleen het aangiftejaar 2026, zodat de kern
`GeenRubriekenVoorJaar` meldt. Of de app die jaren gaat ondersteunen is een **productbeslissing** (OA-03, OA-07) die nog
niet is genomen; zie [`BEKENDE-BEPERKINGEN.md`](BEKENDE-BEPERKINGEN.md) en `VOORTGANG.md`.

**Wat open blijft.** De weigering van een aangifte over 2020-2023 is vanaf nu een productkeuze en geen ontbrekende bron;
zij moet apart worden herzien. Twee inhoudelijke punten horen bij die herziening: het **éénloketsysteem vanaf 1 juli
2021** (OSS-omzet hoort niet in 1a/1b maar in 3c, en de bijbehorende voorbelasting wél in 5b) en de **jaarlijkse wijziging
van tabel I** (de code `LAAG-09` verwijst naar tabel I als geheel en is per jaar geldig, maar welke goederen eronder
vallen verschilt per jaar). Geen van beide is een fout in een rij; het zijn aandachtspunten bij het gebruik.

**Status.** Dit punt is **gesloten**; de onderliggende gegevenswijziging is in deze levering uitgevoerd en met de
seed-tests gecontroleerd (`VOORTGANG.md`, leveringsregel 5-11-2026).

**Correctie 7-11-2026 (JAAR-1).** De alinea "de aangifte over 2020-2023 wordt nog steeds geweigerd" hierboven is
achterhaald: besluit BTW-HIST-1 (§88) heeft de productbeslissing genomen. De aangifte over 2020-2023 kan na een
uitdrukkelijke bevestiging worden opgesteld. Rubriek 5a van 2020-2025 is op 7-11-2026 met de officiële
*Toelichting bij de Suppletie btw* (januari 2025, p. 3) letterlijk vastgesteld en staat daarom op `geverifieerd`
(`docs/btw-verificatie/2020-2025/RUBRIEK-5A-2020-2025.md`); R04 blokkeert daar niet meer op. R03 kan nog blokkeren
als een gebruikt btw-code `te-valideren` is. Op 7-11-2026 zijn daarnaast **2024-2025** toegevoegd (13 rijen per
jaar, tegen de officiële PDF's, zie `docs/btw-verificatie/2020-2025/RUBRIEKEN-2024-2025.md`). De tabel heeft nu
91 datarijen, **alle 91 `geverifieerd`**.

<a id="r2-open"></a>
### 15.12 Nog open voor de operator na de dubbele controle

Deze punten staan ook in [`MVP-TAKENLIJST.md`](MVP-TAKENLIJST.md) §3a. De bouw van het betrokken onderdeel wacht erop;
de rest kan door.

| # | Punt | Wat de dubbele controle vond | Advies | Raakt |
|---|---|---|---|---|
| 1 | **"IB-forfait"** (R2-WO-O8): de operator zou de regeling noemen; dat is nog niet gebeurd | Geen forfaitaire winstbepaling voor ondernemers in de Wet IB of de Wet Vpb (HOOG); geen kandidaat gevonden die bij de beschrijving past | Hernoemen naar **"fiscale winstberekening (indicatie)"** in FD §3.6, FD r. 450 en `GENERATIE-CATALOGUS.md` 6.9, zonder forfaitair bedrag | RA-45, V140 |
| 2 | **Rubriek 1d** (R2-BJ-O4, "boekjaar aannemen") | Boekjaar klopt alleen tot en met twaalf maanden; daarboven wet en Belastingdienst: kalenderjaar; de algemene Belastingdienstpagina noemt het kalenderjaar | Bevestigen: S34 standaard boekjaar met melding; boven 12 maanden vast kalenderjaar | BJ-08, V061 |
| 3 | **52/53 weken** (R2-BJ-O1) | Alleen voor een bv verdedigbaar (één hofuitspraak, MIDDEL); voor de IB geen bron; 4-4-5 is geen boekjaarvorm | Bevestigen: S33 alleen voor rechtspersonen; IB uit; 4-4-5 niet als boekjaar | BJ-02, V061 |
| 4 | **Dividendbelasting: tijdstip van inhouding** | Inhouding bij "ter beschikking gesteld" (art. 7 lid 3 Wet DB), niet bij vaststelling; het tijdstip is in de wet niet gedefinieerd | Eerst onderzoek (Belastingdienst, beleid); tot dan geen voorgestelde dividendboeking | REK-04, taak 5 (c) |
| 5 | **Deponeringsbestand** (R2-JR-12) | Wettelijk: elektronisch via SBR (HOOG); exact formaat voor micro/klein `ONBEKEND`; zonder bestand kan het via het KVK-portaal | Onderzoek nu (taak 52); bouw pas als het formaat vaststaat; besluiten of de bouw (V149) in de MVP valt, want MVP-2 liet SBR buiten de MVP | JR-12, V149 |
| 6 | **Toelichtingen btw-aangifte 2020–2023** (R2-BJ-O5) | Ook de dubbele controle vond ze niet | **Afgehandeld op 5-11-2026:** de vier edities zijn in het Web Archive gevonden en gelezen; O23 is gesloten (`docs/btw-verificatie/2020-2025/`, §15.11). De operator hoeft ze niet meer op te vragen | OA-03, BTWC-03 |
| 7 | **Afronding hele euro's jaarrekening** (R2-JR-ONB4) | De wet zwijgt | Kiezen: (a) centen (huidige stand), of (b) hele euro's, totalen gelijk aan de som van de getoonde posten, grondslag in de toelichting | JR-15, V147 |
| 8 | **Youngtimergrens 2027** | Geldende wet 25 jaar (Belastingplan 2026); voorstel Belastingplan 2027: 17 jaar | Bevestigen dat de app de geldende wet volgt met het voorstel als label | RA-40 |
| 9 | **Vof: minimaal twee vennoten** (R2-VOF-OP11) en winstsleutel 100/0 | Bron gevonden: art. 7A:1655 en 1672 lid 1 | Waarschuwing met bron, geen blokkade, bij beide | VOF-01, VOF-04 |
| 10 | **Pro rata** (R2-SUP-OP8) | Alleen de delegatie in art. 15 lid 6 bevestigd; rekenregels niet gelezen | Onderzoek van de ministeriële regeling als eigen taak; tot dan invoer door de gebruiker | SUP-14, V095 |
| 11 | **Kasstroomoverzicht** (R2-JR-08) | Geen wettelijke plicht | Ter kennisname: het wordt aangeboden als aanvullend overzicht en zo beschreven | JR-08, V148 |
| 12 | **Code voor te betalen dividend** | `BSchDhaDha` is specifieker dan `BSchOvsTbd`; beide geldig | Keuze in de PR (MVP-3); standaard `BSchOvsTbd` zoals voorgesteld | REK-04 |

## 16. Peppol-vrijstellingscode bij uitvoer (F420, 20-10-2026)

**Vraag.** Welke vrijstellingsreden hoort bij UNCL5305-categorie `G` (uitvoer buiten de EU) in de
UBL-uitvoer, en mag de vrije tekst uit de codetabel daar staan?

**Besluit.** Bij categorie `G` stuurt de UBL-generator van `boekhoud-efactuur` (nog niet aangeroepen door de app)
de vrijstellingscode `VATEX-EU-G` (BT-121) en
laat hij de vrije tekst (BT-120) weg. BR-G-10 eist een code **of** een tekst met de betekenis
"Export outside the EU"; de code alleen is dus geldig.

**Bron.** Peppol BIS Billing 3.0, regel BR-G-10
(<https://docs.peppol.eu/poacc/billing/3.0/rules/ubl-tc434/BR-G-10/>) en de VATEX-codelijst
(<https://docs.peppol.eu/poacc/billing/3.0/codelist/vatex/>), geraadpleegd 20-10-2026 (PR #213) en opnieuw op
21-10-2026 bij de herstelronde: BR-G-10 luidt "shall have a VAT exemption reason code (BT-121), meaning 'Export outside
the EU' or the VAT exemption reason text (BT-120)"; de codelijst noemt `VATEX-EU-G` "Export outside the EU", "Only use
with VAT category code G".

**Bewijs.** `crates/boekhoud-efactuur/src/categorie.rs` (`vrijstellingscode`, `uitsplitsing`) en `ubl.rs` (BT-121);
test `een_uitvoerfactuur_draagt_de_vrijstellingscode_en_geen_tekst`; golden fixture
`crates/boekhoud-efactuur/tests/fixtures/uitvoer-buiten-eu.xml` met test `gouden_uitvoerfactuur_buiten_de_eu`; mutant
`zonder-vrijstellingscode.xml` (verwacht BR-G-10) in `tools/valideer.ps1`. De Rust-tests zijn op 21-10-2026 uitgevoerd
(`VOORTGANG.md` §4.29). **De Schematron-validatie met `tools/valideer.ps1` is in deze omgeving niet herhaald** (Linux
zonder `pwsh`, Java en de Schematron-artefacten). PR #213 meldt een geslaagde run op Windows (6 documenten geldig
volgens de UBL 2.1-XSD, 0 mislukte asserties in de EN 16931- en Peppol-Schematron, 7 mutanten afgekeurd); die uitvoer
is bij de review niet gezien en geldt daarom als `ONBEKEND`.

**Zekerheid.** HOOG voor de regel (letterlijk in de regel en de codelijst).

**Status.** `GEVERIFIEERD` voor de regel. F420 blijft `REPORTED` tot `tools/valideer.ps1` met de nieuwe fixture en de
nieuwe mutant op Windows is gedraaid en de uitvoer is vastgelegd (F2453).

## 17. Mobiel scannen: het bewaarstuk en de uitleg over het origineel (P1-S1 en P1-S7; besluit 22-10-2026)

**Vraag.** Wat moet de app bewaren om een gescande bon of factuur als bewaarstuk te laten gelden (art. 52 AWR), en
welke uitleg mag de app over het papieren origineel geven — in het bijzonder bij contante kassabonnen?

**Besluit (22-10-2026, D-MOB-SCAN in [`BESLUITEN.md`](BESLUITEN.md) §29).** De operator heeft optie A gekozen: het
voorstel hieronder wordt overgenomen. De operator kan dit besluit later met een nieuwe regel vervangen (D4). Het
bestaat uit vijf delen.

1. **Bewaarstuk.** De computer bewaart bij ontvangst het onbewerkte beeld of de PDF, ongewijzigd, met het SHA-256 van
   die bytes en het ontvangsttijdstip in UTC, gekoppeld aan de administratie en het apparaat. De rij is onwijzigbaar;
   verwijderen uit de inbox markeert alleen en laat de bytes staan. De bewaartermijn is die van het onderliggende
   document: zeven jaar, of tien jaar voor onroerende zaken en de eenloketsysteem-regelingen. Let op: de brochure AL 040
   laat de termijn van zeven jaar pas lopen als het gegeven zijn actuele waarde verliest, en noemt voor onroerende zaken
   negen jaar volgend op het jaar van ingebruikneming; een vaste einddatum per scan is daarom niet zonder meer te
   berekenen. De app verwijdert niets binnen die termijn, ook niet als de gebruiker "verwijderen" kiest.
2. **Controle vastleggen** (een organisatorische maatregel; de brochure laat de keuze van de maatregelen aan de
   ondernemer, zie de bronnen). De app legt bij het nakijken vast: wie de scan heeft gecontroleerd, wanneer, of alle
   pagina's (voor- en achterkant) en bijlagen aanwezig zijn, of de echtheidskenmerken (kleur, logo, watermerk, papier)
   zichtbaar zijn, en welke verschillen tussen de scan, het OCR-voorstel en de uiteindelijke boeking bestaan. Zonder
   die bevestiging is de controle niet "vastgelegd" in de zin van P1-S1.
3. **Tekst over het origineel (P1-S7).** De app zegt: "Het origineel mag weg als de scan juist en volledig is en de
   controle is vastgelegd. Bewaar bij contante kassabonnen het origineel, tenzij u afspraken heeft met de
   Belastingdienst." Daarbij zegt de app duidelijk: "De computer bewaart de scan, niet het papier." De huidige zin
   "de computer bewaart het origineel" was onjuist; bij de integratie (`int-y1`) is hij vervangen door "de computer
   bewaart de scan (niet het papier)". Met dit besluit geldt de volledige tekst uit dit punt.
4. **Contante kassabonnen.** De app adviseert het origineel te bewaren, tenzij de gebruiker afspraken met de
   Belastingdienst heeft. De app vraagt niet uit of die afspraken er zijn en controleert dat niet; de
   verantwoordelijkheid blijft bij de gebruiker. De app claimt nooit dat het origineel weg mag.
5. **Geen schijnzekerheid.** Het SHA-256 en het lokale tijdstip zijn interne controle op onwijzigbaarheid vanaf
   ontvangst. Het is geen gekwalificeerde tijdstempel en bewijst niet dat de scan het papier juist en volledig
   weergeeft. De app zegt dat ook zo.

**Bron.**

- Art. 52, vierde, vijfde en zesde lid, AWR (versie geldend van 01-10-2026, geraadpleegd 21-10-2026; bij de integratie
  opnieuw opgehaald via <https://wetten.overheid.nl/BWBR0002320/2026-10-01> en de citaten letterlijk gecontroleerd):
  <https://wetten.overheid.nl/BWBR0002320>. Letterlijk: "…gedurende zeven jaar te bewaren" (lid 4); "…mits de
  overbrenging geschiedt met juiste en volledige weergave der gegevens en deze gegevens gedurende de volledige
  bewaartijd beschikbaar zijn en binnen redelijke tijd leesbaar kunnen worden gemaakt" (lid 5); "…dat controle daarvan
  door de inspecteur binnen een redelijke termijn mogelijk is" (lid 6).
- Belastingdienst, "Uw facturen bewaren" (geraadpleegd 21-10-2026):
  <https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/uw_facturen_bewaren>.
  Letterlijk: "U mag facturen en bonnetjes ook scannen en digitaal bewaren. Er moet dan wel sprake zijn van een juiste
  en volledige weergave van het origineel. Belangrijk hierbij is dat de echtheidskenmerken ook worden opgeslagen." En:
  "Als u aan de voorwaarden voldoet, hoeft u de originele facturen en bonnetjes niet te bewaren." Ook: zeven jaar,
  tien jaar voor onroerende zaken en de eenloketsysteem-regelingen.
- Belastingdienst, "Hoe bewaart u uw administratie?" (geraadpleegd 21-10-2026):
  <https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/administratie_bewaren/hoe_bewaart_u_uw_administratie>.
  Letterlijk: "U bewaart de gegevens uit uw administratie in de originele vorm: digitaal of op papier." En: bij
  digitale bewaring moeten programma's en bestanden bij een controle bruikbaar zijn.
- Belastingdienst, Stichting en Vereniging Loket, "De bewaarplicht" (geraadpleegd 21-10-2026):
  <https://stichtingenvereniging.belastingdienst.nl/bijzondere-onderwerpen/administratie/de-bewaarplicht/>. Letterlijk:
  "Contant betaalde bonnen (zoals kassabonnen) die zijn ingescand, zijn lastig op echtheid te controleren. Zijn hierover
  geen afspraken gemaakt met de Belastingdienst? Dan moet je de originele bonnen bewaren." En de conversie-eisen: alle
  bladzijden (voor- en achterkant) en bijlagen, echtheidskenmerken (papiersoort, kleur, logo, watermerk), technische
  en/of organisatorische maatregelen, beschikbaar tijdens de hele bewaartermijn, binnen redelijke tijd leesbaar en
  controleerbaar.
- Belastingdienst, brochure "Uw geautomatiseerde administratie en de fiscale bewaarplicht" (verwezen op de
  facturenpagina):
  <https://download.belastingdienst.nl/belastingdienst/docs/geautomatiseerde_administratie_en_fiscale_bewaarplicht_al0401z14fd.pdf>
  (AL 040 - 1Z*14FD, zonder datum; bij de integratie op 21-10-2026 opgehaald en gelezen). Letterlijk, §2.2.2 Conversie:
  "Bij conversie is het belangrijk dat u de gegevens volledig overzet. Scant u een document? Dan moet u de informatie op
  alle bladzijden (voor- en achterzijde) en bijlagen van het document converteren. Besteed ook aandacht aan
  echtheidskenmerken (zoals papiersoort, kleur, logo en watermerk). [...] Kunt u de echtheidskenmerken niet converteren?
  Dan moet u dat met technische en/of organisatorische maatregelen compenseren." En: "U bepaalt zelf hoe u de
  authenticiteit, de integriteit en de leesbaarheid van de gegevens waarborgt." En: "Voldoet u aan de voorwaarden? Dan
  hoeft u de originele gegevens niet te bewaren na een conversie." Uitzonderingen in dezelfde paragraaf: een balans en
  staat van baten en lasten op papier mag niet worden geconverteerd, en van documenten die bepalend zijn voor de rechten
  bij invoer of uitvoer (zoals oorsprongscertificaten) moet altijd het origineel worden bewaard. §1.2: zeven jaar vanaf
  het vervallen van de actualiteitswaarde; onroerende zaken negen jaar volgend op het jaar van ingebruikneming; OSS tien
  jaar na afloop van het jaar van de prestaties. §4: afspraken over de bewaarplicht via een verzoek tot vooroverleg. Een
  passage over "de uitkomsten van de interne controle bewaren", die `FUNCTIONEEL-DESIGN.md` §5.20 aan deze brochure
  toeschrijft, staat niet in deze versie (F1179).

**Bewijs.**

- `migrations/sqlite/015_koppeling.sql`: `binnenkomende_scan` met `bytes`, `sha256`, `ontvangen_op`, `status` en de
  trigger `binnenkomende_scan_niet_wijzigen` (inhoud onwijzigbaar).
- `crates/boekhoud-app/src/koppeling.rs`: `open_binnenkomende_scan` en `verwijder_binnenkomende_scan`; de
  doc-commentaar zegt: "Markeert een scan als verwijderd door de gebruiker (bytes blijven voor de bewaarplicht)." De
  auditregel legt "geopend" en "verwijderd" vast. `crates/boekhoud-infra/src/koppeling.rs` (`verwijder_scan`) zet
  alleen `status = 'verwijderd'`; de bytes blijven.
- `apps/mobiel/src/Scannen.tsx`: de huidige tekst "de computer bewaart het origineel en u keurt de boeking daar goed"
  was in strijd met punt 3; bij de integratie is "het origineel" vervangen door "de scan (niet het papier)".
- `migrations/sqlite/015_koppeling.sql` heeft ook de trigger `binnenkomende_scan_geen_verwijderen` (een rij kan niet
  worden gewist). `crates/boekhoud-infra/src/tests_koppeling.rs` controleert dat een scan na `verwijder_scan` uit de
  lijst verdwijnt en met bytes nog te lezen is; `crates/boekhoud-infra/src/tests_exit.rs` controleert dat de tabel
  `binnenkomende_scan` in de volledige export zit (de tak meldde beide ten onrechte als ontbrekend, F1178). Of de bytes in
  de export byte-voor-byte gelijk zijn, is niet nagegaan: `ONBEKEND`.
- **Sinds 22-10-2026 gebouwd:** migratie 096 (`scan_controle`) legt per scan vast wie de scan nakeek, wanneer,
  of alle pagina's en bijlagen aanwezig zijn, of de echtheidskenmerken zichtbaar zijn en welke verschillen er waren.
  De desktop-inbox vraagt de controle voordat de scan wordt overgenomen; de mobiele tekst is bijgewerkt. Een
  bewaartermijn per scan is bewust niet berekend: de termijn volgt het onderliggende document en de app verwijdert
  niets automatisch. De onveranderlijkheid en de export van het verslag zijn getest in
  `crates/boekhoud-infra/src/tests_koppeling.rs`; de algemene export in `crates/boekhoud-infra/src/tests_exit.rs`.

**Zekerheid.**

- **HOOG** voor art. 52 lid 4–6 en voor de letterlijke uitspraken van de Belastingdienst (pagina's en brochure AL 040)
  dat scannen mag en dat de originelen mogen wegvallen als aan de voorwaarden is voldaan.
- **MIDDEL** voor de regel dat bij contante kassabonnen het origineel moet blijven: de meest expliciete pagina richt
  zich tot stichtingen en verenigingen; voor alle ondernemers is dit de behoudende lezing, niet een letterlijk voor
  iedereen uitgesproken verbod. De app adviseert daarom, en verbiedt niet.
- **MIDDEL** voor het gebruik van SHA-256 en een lokaal tijdstip als invulling van "onwijzigbaar" en "controle
  vastgelegd": de wet schrijft geen hash of tijdstempel voor; dit is een redelijke technische invulling.
- **ONBEKEND** of een concreet dossier in een individuele controle wordt aanvaard; dat kan de app niet vaststellen.
  **ONBEKEND** of een gekwalificeerde tijdstempel nodig is; de wet noemt die niet, en de app claimt die ook niet.

**Gevolgen voor data, code en tekst.**

- **Data:** een controleverslag per scan (gebruiker, tijdstip, bevestiging volledigheid, verschillen) en een koppeling
  met de uiteindelijke boeking; bewaartermijn per scan (7 of 10 jaar) of overerving van het onderliggende document.
  Migratie 096 (`scan_controle`, SQLite) voegt het verslag toe; een bestaande migratie is niet gewijzigd.
- **Code:** de desktop-inbox vraagt de bevestiging en legt haar vast; verwijderen wist niets; de volledige export neemt
  de scans en metadata mee; de mobiele app wist de lokale kopie pas na een bevestigde ontvangst (P1-S9).
- **Tekst:** de mobiele tekst uit punt 3 en de desktoptekst over het origineel; geen "volledig geverifieerd", geen
  "end-to-end-versleuteld", geen "AVG/GDPR"-claim.
- **Tests:** een test dat de export de bytes en de hash van een scan ongewijzigd bevat; een test op de tekst; een test
  dat de bewaartermijn niet kan worden verkort; een test op het controleverslag.

**Status.** `BESLOTEN` (22-10-2026, D-MOB-SCAN in [`BESLUITEN.md`](BESLUITEN.md) §29; beoordeeld op onderzoek, §6.1 van
`CLAUDE.md`). De technische invulling is `ONTWERP` tot de migratie, de code en de tests er zijn; tot dan blijft P1-S1 in
`VOORTGANG.md` open.

## 18. Uiterste aangifte- en betaaldatum btw en de maandplicht van de opgaaf ICP (integratie `int-parallel`, 22-10-2026)

**Vraag.** Welke uiterste datum toont de btw-aangifte, en wanneer moet de opgaaf ICP per maand? Gebouwd op de tak
`agent/parallel-werk-21-10` (PR #324); bij de integratie opnieuw tegen de bron gecontroleerd.

**Bronnen** (geraadpleegd 22-10-2026):

- Belastingdienst, *Uiterste aangifte- en betaaldatums btw*
  (<https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/uiterste-aangifte-en-betaaldatums>): tabel 2026,
  per maand de laatste dag van de volgende maand (januari 2026 → 28 februari 2026, …, december 2026 → 31 januari 2027),
  per kwartaal idem (1e kwartaal → 30 april 2026, 3e kwartaal → 31 oktober 2026, 4e kwartaal → 31 januari 2027),
  per jaar 31 maart van het volgende jaar (2026 → 31 maart 2027). De pagina zegt niets over weekenden of feestdagen.
- Belastingdienst, *Tijdvak opgaaf intracommunautaire prestaties (ICP)*
  (<https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_naar_andere_eu_landen/opgaaf_icp/tijdvak_opgaaf_icp/tijdvak_opgaaf_icp>):
  "u móét uw opgaaf ICP per maand doen, als u per kwartaal meer dan € 50.000 aan goederen levert"; per kwartaal mag
  alleen wie "in elk van de vorige 4 kwartalen het drempelbedrag niet hebt overschreden".

**Besluit.**

1. `Aangiftetijdvak::uiterste_aangifte` (`boekhoud-core`) geeft de laatste dag van de maand na het tijdvak, en bij
   een jaaraangifte 31 maart van het volgende jaar. De test controleert zeven rijen van de tabel 2026. Het scherm
   waarschuwt binnen zeven dagen en na de datum en **blokkeert niet** (D-BTW-2).
2. De opgaaf ICP signaleert de maandplicht als de goederen in **dit kwartaal** meer dan € 50.000 zijn (strikt
   groter dan). Dit is een **waarschuwing**, geen berekening van een bedrag en geen blokkade.

**Zekerheid.** **HOOG** voor de datums van 2026 en de drempel (letterlijk in de bron). **ONBEKEND** of de tabel van
latere jaren dezelfde regel volgt: de regel is uit de tabel 2026 afgeleid (**MIDDEL** voor andere jaren). De
vier-kwartalenregel, de splitsing van het overschrijdingskwartaal en de termijn van de opgaaf ICP zelf zijn **niet**
gebouwd; zonder die regel kan de app een maandplicht uit een eerder kwartaal missen. De app zegt dan niets, en
beweert ook niet dat per kwartaal mag.

**Uitvoering 19-11-2026.** De vier-kwartalenregel is als **waarschuwing** gebouwd op de uit de
facturen berekende historie: vijf kwartalen, alleen goederen. De splitsing van het
overschrijdingskwartaal, de terugkeer naar kwartaal en een opgeslagen of goedgekeurde historie
blijven open; zie `docs/OSS-KASSTELSEL-ICP-FO.md`.

**Gevolgen.** Code: `crates/boekhoud-core/src/btw_aangifte.rs`, `crates/boekhoud-app/src/btw.rs`
(`ICP_DREMPEL_GOEDEREN`); geen seed-data (de drempel staat als constante met bron in de code; een rij in
`data/belasting/` met geldigheidsdatum is een open taak, `TE VALIDEREN`). Status: **beoordeeld op onderzoek** (§6.1).

## 19. Incasso en oninbare verkoopfacturen: keuzes onder AUD-2 (WP4b, PR #320; vastgelegd bij de integratie 22-10-2026)

Grondslag: besluiten AUD-1 en AUD-2 van de operator (`BESLUITEN.md` §28). AUD-2 verwees voor de fiscale en juridische keuzes
naar "§16" van dit bestand, maar de PR-tak legde ze niet vast; bij de integratie (tak `int-pr320`) zijn ze hier opgenomen
(D4). Beoordeeld op onderzoek (`CLAUDE.md` §6.1), niet door een RA. Bronnen met *opgehaald 22-10-2026* zijn in de
integratiesessie opnieuw gelezen.

| Nr | Vraag | Keuze | Bron | Zekerheid |
|---|---|---|---|---|
| WP4b-1 | Vanaf wanneer loopt de termijn van de veertiendagenbrief (art. 6:96 lid 6 BW)? | Vanaf de dag ná ontvangst. Zonder bevestigde ontvangst: bezorgd op de tweede dag na verzending, waarbij zondag, maandag en erkende feestdagen (art. 3 lid 1 Algemene termijnenwet) niet meetellen. De brieftekst zegt "vanaf de dag nadat deze brief bij u is bezorgd", nooit "na dagtekening" | HR 25-11-2016, ECLI:NL:HR:2016:2704, rov. 3.4, 3.5.3, 3.6.1 (https://data.rechtspraak.nl/uitspraken/content?id=ECLI:NL:HR:2016:2704, opgehaald 22-10-2026) | HOOG |
| WP4b-2 | Meer vervallen facturen van één particulier | Eén aanmaning voor alle facturen; de WIK-staffel over de opgetelde hoofdsommen | Art. 6:96 lid 7 BW (https://wetten.overheid.nl/BWBR0005289/2026-07-16/0/Boek6/Titeldeel1/Afdeling10/Artikel96, opgehaald 22-10-2026): "dan dient dit in één aanmaning te geschieden" | HOOG |
| WP4b-3 | Termijn van de aanmaning aan een zakelijke afnemer | Instelling, 1 t/m 30 dagen, standaard 14 (RA-33 punt 3, S16; ongewijzigd) | RA-33 | LAAG (geen wettelijke termijn) |
| WP4b-4 | Handelsrente 1-7-2025 t/m 30-6-2026 (RA-33 punt 5: `ONBEKEND`) | **Vult RA-33 punt 5 aan**: 10,15 % voor de halfjaren vanaf 1-7-2025 en 1-1-2026, afgeleid als ECB-herfinancieringsrente op de eerste kalenderdag van het halfjaar (2,15 % sinds 11-06-2025) plus acht procentpunten; rijen `te-valideren`. 10,4 % vanaf 1-7-2026 blijft `geverifieerd` | Art. 6:120 lid 2 BW; ECB *Key ECB interest rates*; KCBR-informatieblad januari 2026 (niet opnieuw opgehaald); rijksoverheid.nl *Hoe hoog is de wettelijke rente* (opgehaald 22-10-2026: "sinds 1 juli 2026 10,4%") | MIDDEL (afgeleid) |
| WP4b-5 | Btw terugvragen bij een oninbare verkoopfactuur | Recht op teruggaaf zodra de gebruiker bevestigt dat vaststaat dat niet wordt betaald, uiterlijk één jaar na de vervaldatum; in het tijdvak van dat recht; omzet en btw in dezelfde rubriek omlaag met de oorspronkelijke codeversie (I3); latere ontvangst verschuldigd in het tijdvak van ontvangst; bij het kasstelsel geen teruggaaf. Eén route, bij Debiteuren, met registratie (`factuur_oninbaar`, migratie 087); de suppletieroute van SUP-14 vervalt omdat zij niets vastlegde en dezelfde factuur twee keer kon terugvragen (F2210) | Art. 29 lid 1, 2, 4 en 5 Wet OB 1968 (BWBR0002629); Belastingdienst *Btw-teruggaaf door oninbare vorderingen* (niet opnieuw opgehaald) | HOOG (wet), MIDDEL (vervaldatum als opeisbaarheid) |
| WP4b-6 | Oninbaar bij een factuur met een (gedeeltelijke) creditnota (KV-E4) | **Behoudend: geen voorstel**; de app meldt dat de verdeling per tarief niet zeker naar rato is en verwijst naar een memoriaalboeking of hulp. Gevonden bij de integratie (F2217) | Geen bron voor de verdeling; G4 | n.v.t. |

Afgetrokken voorbelasting bij een niet betaalde inkoopfactuur (art. 29 lid 7 Wet OB, F2209) valt hier niet onder en blijft
`REPORTED`.

## 20. Experthulp: is live advies door een expert een elektronische dienst? (EXP-B12, besloten 25-10-2026)

**Status.** **BESLOTEN op 25-10-2026** (was `VOORSTEL` van 23-10-2026). De operator bevestigde via het beslisartifact
*Experthulp decisions, round 2* (inzending van 24/25-10-2026): *"Confirm: not an electronic service; the expert is the
supplier"* ([`BESLUITEN.md`](BESLUITEN.md) §57, regel EXP-B12, zonder opmerking). Opdracht van het onderzoek: [`BESLUITEN.md`](BESLUITEN.md)
§32; `EXPERTHULP-FO.md` §23 B12. Het besluit is niet gewijzigd ten opzichte van het voorstel; alleen de status is veranderd.
Beoordeeld op onderzoek (`CLAUDE.md` §6.1), niet door een RA. Volledig onderzoek
met citaten: [`experthulp/ONDERZOEK-2026-10-23.md`](experthulp/ONDERZOEK-2026-10-23.md) §1. Alle bronnen zijn op
23-10-2026 opgehaald; de Europese teksten via de Cellar-dienst van het Publicatiebureau, omdat EUR-Lex geautomatiseerde
clients een tussenpagina gaf.

**Vraag.** Experthulp laat een expert tegen betaling live advies geven via chat, spraak of video; het geld gaat naar
de betaalrekening van de organisatie van de expert, het platform rekent in versie 1 niets en factureert niet
(`EXPERTHULP-FO.md` §1, §14.4, §23 B1 en B5). (A) Is dat advies een "langs elektronische weg verrichte dienst"? (B) Kan
het platform via art. 9 bis Uitvoeringsverordening (EU) nr. 282/2011 worden geacht die dienst zelf te verrichten?

**Besluit** (inhoud ongewijzigd ten opzichte van het voorstel van 23-10-2026; bevestigd op 25-10-2026).

1. **Geen elektronische dienst.** Live advies door een mens via chat, spraak of video in Experthulp is geen
   elektronische dienst en geen telecommunicatiedienst. Het volgt de algemene regels voor de plaats van dienst
   (art. 44, 45 en 59 onder c btw-richtlijn). Het btw-percentage op het advies blijft de verantwoordelijkheid van de
   expert (`EXPERTHULP-FO.md` §8).
2. **Art. 9 bis is niet van toepassing**, omdat het alleen geldt voor elektronische diensten (lid 1) en telefoondiensten
   via het internet (lid 2). Het platform wordt daardoor niet de verrichter.
3. **Art. 28 btw-richtlijn / art. 4 lid 4 Wet OB (commissionair) is niet van toepassing** zolang het platform niet op
   eigen naam handelt. Daarvoor blijven in het ontwerp gelden: betaling op de rekening van de expert, de factuur van de
   expert (*"Dit is geen factuur. \<organisatie\> stuurt je de factuur."*), de prijs en het btw-percentage van de
   expert, en voorwaarden (§23 B4) die de organisatie van de expert uitdrukkelijk als verrichter noemen.
4. **Geen btw bij het platform in versie 1**: het platform krijgt geen vergoeding.
5. **Opnieuw onderzoeken (blokkerend) vóór** een commissie of abonnement (B1), betaalde geautomatiseerde inhoud
   (AI-antwoorden, opgenomen video's, cursussen, sjablonen), innen op een eigen rekening van het platform of factureren
   op eigen naam (B5).

**Bronnen.**

- Uitvoeringsverordening (EU) nr. 282/2011, art. 7 lid 1 en lid 3 onder i, j en n, art. 6 bis, art. 9 bis en bijlage I
  punt 5 onder a; geconsolideerde tekst van 14-04-2025: <https://publications.europa.eu/resource/celex/02011R0282-20250414>;
  oorspronkelijke tekst: <https://publications.europa.eu/resource/celex/32011R0282>. Letterlijk: elektronische diensten
  zijn diensten die "wegens hun aard grotendeels geautomatiseerd zijn en slechts in geringe mate menselijk ingrijpen
  vergen"; uitgezonderd zijn "diensten van beroepsbeoefenaren, zoals advocaten en financiële raadgevers, die hun
  cliënten per e-mail raad geven" en "onderwijs waarbij een leraar de inhoud van de cursus over het internet [...]
  uiteenzet".
- Uitvoeringsverordening (EU) nr. 1042/2013 (voegt art. 9 bis in, van toepassing sinds 01-01-2015):
  <https://publications.europa.eu/resource/celex/32013R1042>. Art. 9 bis lid 1 begint met "Wanneer de langs
  elektronische weg verrichte diensten worden verricht via [...] een interface of een portaal"; lid 2 noemt
  "telefoondiensten die worden aangeboden via het internet, daaronder begrepen Voice over Internet Protocol (VoIP)".
  De consolidatie van 14-04-2025 toont art. 9 bis ongewijzigd sinds 1042/2013; Uitvoeringsverordening 2025/518
  (<https://publications.europa.eu/resource/celex/32025R0518>) wijzigt het niet.
- Richtlijn 2006/112/EG, geconsolideerde tekst van 14-04-2025, art. 28, 44, 45, 58 lid 1 en 59 onder c en bijlage II:
  <https://publications.europa.eu/resource/celex/02006L0112-20250414>. Art. 58 lid 1, slotzin: "Het feit dat de
  dienstverrichter en de afnemer langs elektronische weg berichten uitwisselen, betekent op zich niet dat de verrichte
  dienst een langs elektronische weg verrichte dienst is."
- Richtlijn (EU) 2025/516 (ViDA), nieuw art. 28 bis vanaf 01-07-2028, alleen voor kortetermijnverhuur van accommodatie
  en personenvervoer over de weg: <https://publications.europa.eu/resource/celex/32025L0516>.
- Europese Commissie, *Explanatory notes on the EU VAT changes to the place of supply of telecommunications,
  broadcasting and electronic services that enter into force in 2015* (03-04-2014; niet bindend), §2.3.3, §2.4.1.1,
  §3.4.3 en §3.4.4: <https://taxation-customs.ec.europa.eu/system/files/2016-09/explanatory_notes_2015_en.pdf>.
- HvJ EU 28-02-2023, C-695/20, *Fenix International* (art. 9 bis lid 1 geldig):
  <https://publications.europa.eu/resource/celex/62020CJ0695>.
- Wet OB 1968, art. 2a lid 1 onderdeel q en art. 4 lid 4: <https://wetten.overheid.nl/BWBR0002629/2026-01-01>.
- Gerechtshof Amsterdam 24-05-2012, ECLI:NL:GHAMS:2012:BW7937 (betaalde live gesprekken met beeld geen elektronische
  dienst: "Niet kan worden gezegd dat de diensten van belanghebbende in geringe mate menselijk ingrijpen vergen."):
  <https://data.rechtspraak.nl/uitspraken/content?id=ECLI:NL:GHAMS:2012:BW7937>.
- Kennisgroep Belastingdienst KG:210:2022:2 (ingetrokken; citeert bijlage I punt 5 onder a met de uitzondering voor
  internet "uitsluitend als een instrument voor de communicatie tussen de leraar en de leerling"):
  <https://kennisgroepen.belastingdienst.nl/publicaties/kg21020222-elektronisch-onderwijs-onderwijsvrijstelling/>.

**Zekerheid.** `HOOG` dat advies per e-mail door een beroepsbeoefenaar geen elektronische dienst is en dat art. 9 bis
alleen elektronische diensten en internettelefonie omvat (letterlijk). `MIDDEL` voor live chat, spraak en video
(afgeleid uit art. 7 lid 1, lid 3 onder i en j, bijlage I punt 5 onder a, art. 58 lid 1 richtlijn en de uitspraak van
het hof) en voor punt 3 (hangt af van de voorwaarden en de werkelijke gang van zaken). Een standpunt van de
Belastingdienst over live advies via chat of video is niet gevonden: `ONBEKEND`.

**Benodigde wijzigingen na bevestiging** (stand 27-10-2026: `EXPERTHULP-FO.md` §23 B12 is bijgewerkt; de overige tekstwijzigingen
hieronder zijn nog niet doorgevoerd).

- **Data:** geen. Er komt geen btw-code bij; `data/btw/btw-codes-2026.csv` blijft ongewijzigd.
- **Code:** geen wijziging nodig. Te bewaken (en bij de bouw met een test vast te leggen): het platform rekent geen
  commissie, int niet op een eigen rekening en maakt geen factuur; de specificatie houdt de zin *"Dit is geen
  factuur. \<organisatie\> stuurt je de factuur."* Een latere instelling voor een commissie blijft geblokkeerd tot
  nieuw onderzoek (punt 5).
- **Tekst:** `EXPERTHULP-FO.md` §3.5 (rij *Btw*: "vermoedelijk niet" vervangen door een verwijzing naar deze
  paragraaf) en §23 B12 (status); de voorwaarden (§23 B4) noemen de organisatie van de expert als verrichter van het
  advies en Experthulp als platform dat niet op eigen naam handelt.
- **DAC7** (`EXPERTHULP-FO.md` §23 B11) is een apart besluit en wordt hierdoor niet beslist.
## 20. Fiscale bewaarplicht en audit trail: de brochure van de Belastingdienst (D-AUDIT-10, 23-10-2026)

Grondslag: besluit D-AUDIT-10 van de operator (`BESLUITEN.md` §32a). Beoordeeld op onderzoek (`CLAUDE.md` §6.1), niet door
een RA. Bron: Belastingdienst, *Uw geautomatiseerde administratie en de fiscale bewaarplicht*, kenmerk AL 040 - 1Z\*14FD,
uitgave **juli 2026** (pdf, gemaakt 02-07-2026),
https://download.belastingdienst.nl/belastingdienst/docs/geautomatiseerde_administratie_en_fiscale_bewaarplicht_al0401z14fd.pdf,
opgehaald en gelezen op 23-10-2026.

**Actueel?** Ja. De brochure is van juli 2026; de vorige versie op dezelfde plek is vervangen. Er is geen nieuwere versie
gevonden.

| Nr | Vraag | Uitkomst | Bron (brochure) | Zekerheid |
|---|---|---|---|---|
| BWP-1 | Wat verstaat de Belastingdienst onder de *audit trail*? | Het **controlespoor**: vanuit een afgeleide vastlegging (bijv. een boeking) altijd terug kunnen naar het brongegeven, en omgekeerd: hoe een totaal is opgebouwd en hoe een transactie in het totaal zit. Dat is iets anders dan het auditlog (wie wijzigde wat); beide zijn nodig | §2.1.2 en woordenlijst *Audit trail* | HOOG |
| BWP-2 | Moet de vroegere stand van stamgegevens bewaard blijven? | **Ja**: de Belastingdienst controleert achteraf en moet de waarde op een bepaald moment kunnen zien. Toegestane manieren: ingangs- en einddatum, de stamgegevens per transactie vastleggen, of per wijzigingsdatum een **automatisch was/wordt-bestand** | §2.1.1 | HOOG |
| BWP-3 | Hoe lang bewaren? | **7 jaar**, maar de termijn **begint pas als de actualiteitswaarde vervalt** (voorbeeld: een huurcontract van 5 jaar, daarna 7 jaar). Langer waar de wet dat zegt: btw bij onroerende zaken **9 jaar** na het jaar van ingebruikname; OSS **10 jaar** na afloop van het jaar van de prestaties | §1.2 | HOOG |
| BWP-4 | Hoe moeten echtheid en ongeschondenheid worden gewaarborgd? | De ondernemer kiest zelf: organisatorische maatregelen (bijv. functiescheiding) en/of technische (bijv. een geavanceerde elektronische handtekening). Controle moet binnen een redelijke termijn mogelijk blijven | §2.2, §2.3 | HOOG |
| BWP-5 | Is een auditfile genoeg? | **Nee**: alleen de auditfile bewaren is nooit voldoende | §3 | HOOG |
| BWP-6 | Verdichten en converteren | Verdichten mag als de details bewaard blijven en binnen redelijke tijd in te zien zijn; converteren onder vijf voorwaarden (alles, inhoudelijk juist, drager de hele termijn beschikbaar, binnen redelijke tijd leesbaar, controle binnen redelijke termijn) | §2.2.1, §2.2.2 | HOOG |
| BWP-7 | Gevolg van niet voldoen | Informatiebeschikking mogelijk; als die vaststaat: omkering en verzwaring van de bewijslast | §5 | HOOG |

**Gevolgen voor het ontwerp** (`docs/AUDIT-TRAIL-FUNCTIONEEL-ONTWERP.md`): BWP-1 wordt §3 U9 en §8.4 (controlespoor naar de
bron); BWP-2 onderbouwt §4.5 (before/after verplicht voor stamgegevens) en de revisiehistorie; BWP-3 bepaalt de archiefgrens
van D-AUDIT-11 (§10.4): per regel vanaf het verval van de actualiteitswaarde van het onderliggende gegeven, nooit vast 7 jaar
na het tijdstip van de regel; BWP-4 onderbouwt de ondertekende checkpoints (D-AUDIT-1). Hoe de app het verval van de
actualiteitswaarde per gegeven bepaalt, is nog niet ontworpen en blijft `ONBEKEND`; de operator besloot dat te onderzoeken
(D-AUDIT-21), tot dan wordt niets gearchiveerd.


## 21. Experthulp: btw bij de terugbetaling naar rato van het laatste blok (FB-3, review R-3, VOORSTEL 27-10-2026)

**Status.** **VOORSTEL** aan de operator (27-10-2026). Gebouwd is de behoudende variant hieronder, zodat de app geen
btw-bedrag verzint en elke regel zelf HALF_UP afrondt (I2); de operator kan overrulen. Beoordeeld op onderzoek
(`CLAUDE.md` §6.1), niet door een RA. Aanleiding: de onafhankelijke review van commit 14068179 (bevinding R-3,
`EXPERTHULP-FO.md` bijlage A.5.1): de terugbetaling naar rato (besluit B13 · FB-3) stond alleen als incl.-bedrag op de
afrekening, terwijl de specificatie de btw over de volle blokken toonde.

**Vraag.** Bij *per blok* (EXP §12.4) betaalt de hulpvrager vooraf hele blokken; elk blok is een regel met eigen btw.
Beëindigt de expert de sessie of valt zijn verbinding weg, dan gaat het ongebruikte deel van het laatste blok terug.
(A) Hoe wordt de btw van die terugbetaling bepaald en afgerond? (B) Wat moet de expert, die de factuur uitreikt
(`EXPERTHULP-FO.md` §3.3, §14.5; het platform factureert niet, §20 van dit register), doen als hij de volle blokken al
had gefactureerd?

**Voorstel (behoudend; gebouwd 27-10-2026).**

1. **Eigen correctieregel.** De terugbetaling is een eigen regel met eigen excl. en btw, tegen het tarief van het blok:
   excl. = HALF_UP(excl(blok) × ongebruikte seconden / bloklengte); btw = HALF_UP(excl. × tarief); terug = excl. + btw.
   Elke regel wordt zelf afgerond, nooit een totaal (I2). Het eindbedrag is de som van de regels (blokken min de
   correctieregel), per kolom excl., btw en incl. De specificatie toont de correctieregel negatief.
2. **Factuur van de expert.** Is er nog geen factuur, dan zet de expert de correctieregel op de factuur (de vergoeding
   is dan het nettobedrag). Is voor de volle blokken al een factuur uitgereikt, dan reikt de expert voor het
   teruggestorte deel een **creditfactuur** uit die naar die factuur verwijst en de btw (of de gegevens om haar te
   berekenen) vermeldt. De app zegt dat op de specificatie (voor de expert) en in de herinnering om te factureren; zij
   maakt zelf geen factuur of creditfactuur.
3. **Aangifte van de expert** (ter informatie in de app, niet berekend): de vermindering hoort volgens de
   Belastingdienst in de aangifte over het tijdvak waarin de prijsvermindering plaatsvond, als negatieve omzet en
   negatieve btw in rubriek 1a of 1b.

**Verworpen alternatief.** De btw uit het teruggestorte incl.-bedrag terugrekenen (incl. × tarief / (100 + tarief)) en
dat bedrag één keer afronden (de bouw van vóór de review rondde alleen het incl.-bedrag af en splitste niet). Nadeel:
het excl.-bedrag van de correctie volgt dan uit een aftrekking in plaats van uit de prijsregel, en de btw van de
correctie wijkt per geval een cent af van tarief × excl. van dezelfde regel; de som van de regels klopt dan niet altijd
met de factuurregels van de expert. Voorbeeld (€ 30,00 excl. per kwartier, 21%, 5 seconden ongebruikt): voorstel
17 excl. + 4 btw = 21 cent; één afronding op het incl.-bedrag gaf 20 cent zonder splitsing.

**Bronnen** (geraadpleegd 27-10-2026).

- Belastingdienst, *Vereenvoudigde factuur*:
  <https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/factuureisen/aangepaste_regels_facturen/vereenvoudigde_factuur>.
  Letterlijk als voorwaarde: "uw factuur is een wijziging van de oorspronkelijke factuur"; als inhoud onder meer "de
  btw of de gegevens aan de hand waarvan de btw kan worden berekend" en "de verwijzing naar de oorspronkelijke factuur
  (bij wijziging van een factuur)".
- Belastingdienst, *U geeft korting voor betalingen die op tijd zijn*:
  <https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/factuureisen/aangepaste_regels_facturen/u_geeft_korting_voor_tijdige_betalingen>.
  Letterlijk: "Zolang u geen creditfactuur aan uw klanten geeft, moet u die btw aan ons betalen." en "Als u uw klant
  wel een creditfactuur geeft, dan kunt u de btw over de korting verrekenen in uw btw-aangifte." (Geschreven voor
  korting bij tijdige betaling; hier naar analogie toegepast.)
- Belastingdienst, *Btw-teruggaaf door prijsvermindering, volledige kwijtschelding of verbreking overeenkomst*:
  <https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/aangifte_corrigeren/btw_terugvragen/teruggaaf-door-prijsvermindering-volledige-kwijtschelding-of-verbreking-overeenkomst>.
  Letterlijk: "U verwerkt het teruggaafbedrag in rubriek 1a of 1b van de btw-aangifte" "als een negatief btw-bedrag
  met het daarbij behorende bedrag als negatieve omzet", in de aangifte over het tijdvak waarin de prijsvermindering
  plaatsvond.
- Ondernemersplein, *Facturen maken en versturen*: <https://ondernemersplein.overheid.nl/wetten-en-regels/facturen-maken-en-versturen/>
  ("Of stuurt u een factuur die de oorspronkelijke factuur wijzigt (creditfactuur)?" → vereenvoudigde factuur).
- Wet OB 1968, art. 8 lid 1 en 2 (de belasting wordt berekend over de vergoeding, "het totale bedrag dat ter zake van
  de levering of de dienst in rekening wordt gebracht"), art. 29 lid 1 (teruggaaf) en art. 35a (factuurvereisten):
  <https://wetten.overheid.nl/BWBR0002629/2026-01-01>. Art. 8 is gelezen; de tekst van art. 29 lid 1 en art. 35a kon
  op 27-10-2026 niet volledig worden opgehaald (de pagina werd afgekapt): de letterlijke tekst van die twee artikelen
  is in dit onderzoek **niet** gecontroleerd (`TE VALIDEREN`).
- Afronding per regel: `CLAUDE.md` §0.6 I2 en §14 KV-B4 van dit register (één methode per administratie; de app van de
  expert kiest die zelf; voor de specificatie van Experthulp geldt per regel).

**Zekerheid.** `HOOG` dat een factuur die een eerdere factuur wijzigt, ernaar verwijst en de btw of de gegevens om haar
te berekenen bevat (letterlijk). `MIDDEL` dat bij een prijsvermindering na een uitgereikte factuur een creditfactuur
nodig is om de btw te verrekenen (letterlijk voor korting bij tijdige betaling, naar analogie hier) en dat de
terugbetaling naar rato een prijsvermindering is. `MIDDEL` voor de rekenwijze van de btw op de correctieregel (afgeleid
uit art. 8 en I2; geen bron die de afronding van een creditregel voorschrijft). Of de expert de factuur bij een sessie
per blok vóór of na het einde uitreikt, is aan de expert (`ONBEKEND` per geval).

**Benodigde wijzigingen** (stand 27-10-2026, gebouwd op tak van de review).

- **Data:** geen.
- **Code:** `Billing::lastBlockProRataRefund` (excl., btw en incl. van de correctieregel), migratie
  `2026_10_27_000300_…` (`prorata_refund_excl_cents`, `prorata_refund_vat_cents`), `SupportSettlement::proRataLines`,
  presenter (`net_excl_cents`, `net_vat_cents`, `net_incl_cents`), herinnering `factuur.versturen` met de correctieregel
  en de creditfactuur (`ExperthulpTick::proRataInvoiceDetails`), web `Specificatie.tsx`; tests met vaste waarden in
  `ExperthulpBlokNaarRatoTest.php` en `experthulp.test.tsx`.
- **Tekst:** `EXPERTHULP-FO.md` §12.4, §14.4 en §14.5.
- **Operator:** bevestigen of overrulen; daarna de status in deze paragraaf en in `EXPERTHULP-FO.md` §12.4 bijwerken.

## 22. Achterstallige btw-aangiften: hoe ver terug en de nihilaangifte (BTW-ACH-1, BTW-NIH-1, BTW-KOR-1, BTW-WISSEL-1, 03-11-2026)

<a id="btw-ach-1"></a>
### BTW-ACH-1 — Hoe ver terug signaleert de app een niet vastgelegde btw-aangifte?

- **Vraag:** voor welke eerdere tijdvakken meldt de app dat er nog geen aangifte is vastgelegd?
- **Besluit:** elk tijdvak (volgens de ingestelde aangifteperiode) vanaf het eerste tijdvak waarin de administratie in de
  app begint, en niet ouder dan het lopende kalenderjaar plus de vijf kalenderjaren daarvoor. Vervangt het eerdere
  ontwerpvenster van 12 maanden (`ACHTERSTAND_MAANDEN`).
- **Bron:** AWR art. 20 lid 3 (`https://wetten.overheid.nl/BWBR0002320/2026-01-01`, versie 01-01-2026): de bevoegdheid
  tot naheffing *"vervalt door verloop van vijf jaren na het einde van het kalenderjaar waarin de belastingschuld is
  ontstaan"*. Een tijdvak van vóór de start in de app valt buiten wat de app weet (de aangifte is mogelijk elders gedaan).
- **Zekerheid:** HOOG voor de termijn (letterlijk in de bron); de begrenzing op de start in de app is een ontwerpkeuze.
- **Instelling:** nee. **Wijzigingen:** `meldingen/bronnen.rs`, `koppeling_rapportage.rs`, documentatie.
- **Status:** BESLOTEN (operator 03-11-2026).
- **Uitwerking na review (03-11-2026, review van commit `dfee257`).** Binnen het venster meldt de app alleen een tijdvak
  dat zij ook kan laten vastleggen, en niet als de KOR geldt (`Praktijk::aangifte_gevraagd`):
  1. **Vastlegroute.** Een melding die niet op te lossen is, helpt niemand. Een tijdvak krijgt alleen een melding als er
     een route is: de momentopname (`leg_btw_aangifte_vast`, `leg_btw_nihilaangifte_vast`) voor 2020-2026, of de
     handmatige vastlegging van eerder ingediende bedragen (SUP-08), die altijd beschikbaar is. Voor de melding tellen
     we alleen tijdvakken binnen de wettelijke vijfjaarstermijn (AWR art. 20 lid 3; in 2026: 2021). **2020 valt in 2026
     buiten het meldingsvenster**; 2021-2023 hebben de handmatige route en krijgen een melding. R03 kan het gewone
     concept nog blokkeren, maar de handmatige vastlegging is een route. De termijn schuift elk kalenderjaar een jaar
     op. **De handmatige vastlegging zelf is een historische registratie en niet aan de suppletietermijn gebonden;**
     de suppletie die erop voortbouwt wel. Een handmatige vastlegging telt als vastgelegd. Dit is een technische
     begrenzing van dit besluit, geen nieuwe fiscale regel: of over 2020 nog een aangifte nodig is, zegt de app niet.
  2. **KOR.** Geldt de KOR het **hele** tijdvak, dan geen melding. Bron: T4-KOR in dit document (zekerheid HOOG; W-OB
     art. 25a; BD-KOR, BD-KOR-BET: "in principe geen aangifte"), `FUNCTIONEEL-DESIGN.md` (rij KOR) en de bestaande
     blokkade K02 ("Onder de KOR doet u geen btw-aangifte"), waardoor zo'n tijdvak ook niet als nihilaangifte vast te
     leggen is. Geldt de KOR maar een deel van het tijdvak, dan blijft de melding. **Open (`ONBEKEND`):** de bronnen zeggen
     "in principe" en noemen EU-handel als uitzondering; die uitzondering is niet onderzocht en de app meldt zo'n tijdvak
     niet (zelfde gedrag als K02).
     **Bijgewerkt 03-11-2026:** onderzocht in [BTW-KOR-1](#btw-kor-1); met naar u verlegde btw in het tijdvak meldt de app
     het tijdvak nu wel (besloten door de operator 03-11-2026; de verlegging bij invoer telt niet, zie K03).
  3. **Gewijzigde aangifteperiode.** Wordt de periode midden in een tijdvak gewijzigd (bijvoorbeeld van kwartaal naar
     maand per 1 mei), dan overlapt het oude tijdvak de nieuwe. Dat tijdvak krijgt geen melding: de app weet niet welke
     aangifte geldt. De maanden vóór de wijziging binnen dat kwartaal (april) krijgen dan ook geen melding (`REPORTED`).
     **Bijgewerkt 03-11-2026:** onderzocht in [BTW-WISSEL-1](#btw-wissel-1); april krijgt nu een eigen melding
     (besloten door de operator 03-11-2026, behoudende variant: geen gat, met een extra bevestiging van de
     ingangsdatum).

<a id="btw-nih-1"></a>
### BTW-NIH-1 — Een nihilaangifte vastleggen

- **Vraag:** kan een tijdvak zonder posten als ingediende aangifte worden vastgelegd?
- **Besluit:** ja, als **nihilaangifte**, na een expliciete bevestiging van de gebruiker met de tekst uit de toelichting
  ("Hebt u in dit tijdvak iets aan te geven?" — Nee). Daarna krijgt ook een leeg tijdvak de deadlinemelding tot het is
  vastgelegd. Versturen blijft handwerk bij de Belastingdienst (I7); de app legt alleen vast.
- **Bron:** RA-31 in dit document (BD-TOEL26 p. 3 en 1e, zekerheid HOOG): de nihilaangifte bestaat en wordt gedaan door
  op die vraag met Nee te antwoorden.
- **Zekerheid:** HOOG. **Instelling:** nee.
- **Wijzigingen:** vastleggen in `crates/boekhoud-app/src/btw.rs` (geen weigering meer bij een tijdvak zonder posten, wel
  een eigen soort "nihil" met auditregel), het btw-scherm (bevestiging), de melding, tests.
- **Status:** BESLOTEN (operator 03-11-2026).
- **Uitwerking na review (03-11-2026, review van commit `dfee257`).** Het kenmerk "nihilaangifte" volgt de **route**, niet
  de bedragen: alleen een momentopname met de auditregel `btw_nihilaangifte_vastgelegd` (in dezelfde transactie
  geschreven) is een nihilaangifte. Een gewone vastlegging met alleen nullen (bijvoorbeeld kosten zonder btw, of omzet in
  een rubriek die de kern niet berekent) is dat niet. Geen migratie. De opslag telt de posten van het tijdvak opnieuw in
  de schrijftransactie en weigert de nihilaangifte als er intussen is geboekt. Het btw-scherm biedt de nihilaangifte
  niet aan zolang de controle blokkeert (bijvoorbeeld K02).


<a id="btw-kor-1"></a>
### BTW-KOR-1 — Onder de KOR toch een btw-aangifte bij naar u verlegde btw

- **Vraag:** wanneer moet een ondernemer die de KOR toepast tóch btw-aangifte doen, en wanneer meldt de app dan een niet
  vastgelegde aangifte? (Open punt 2 van de uitwerking van BTW-ACH-1: "behalve bij EU-handel" was `ONBEKEND`.)
- **Bronnen (geraadpleegd 03-11-2026):**
  - BD-KOR (`https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/kleineondernemersregeling/kleineondernemersregeling`):
    *"Koopt of verkoopt u goederen en/of diensten binnen de EU én maakt u gebruik van de KOR? Dan gelden er aangepaste
    regels en is het soms lastig om te bepalen wat u met de btw moet doen. Vaak moet u dan incidenteel btw-aangifte doen."*
    en *"Twijfelt u of u btw-aangifte moet doen? Met het hulpmiddel Incidentele btw-aangifte kunt u dit zelf nagaan."*
  - BD-KOR-BET (`https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/kleineondernemersregeling/wat-betekent-meedoen-met-de-kleineondernemersregeling/wat-betekent-meedoen-met-de-kleineondernemersregeling`):
    *"U doet geen btw-aangifte meer. Behalve in een aantal gevallen, dan moet u toch incidentele aangifte doen."* De pagina
    noemt die gevallen niet.
  - W-OB art. 25b lid 3 (`https://wetten.overheid.nl/BWBR0002629/2026-01-01`, versie geldend vanaf 01-01-2026): de
    ontheffing van lid 2 (*"De ondernemer die de vrijstelling toepast, is ontheven van de verplichtingen, bedoeld in de
    artikelen 34, …"*) *"is niet van toepassing met betrekking tot de aan de ondernemer verrichte leveringen van goederen
    en diensten, bedoeld in: a. artikel 12, tweede, derde en vijfde lid; en b. artikel 17f tenzij het een verworven goed
    betreft als bedoeld in artikel 1a, eerste lid, onderdeel a."* (art. 12 lid 2, 3 en 5: de verlegging naar de afnemer).
  - BD-NIET-EU-DIENST (`https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/zakendoen_buiten_de_eu/aangifte_doen_als_u_zakendoet_buiten_de_eu/aangifte_doen_als_u_diensten_afneemt_van_leveranciers_uit_niet_eu_landen`):
    *"Neemt u eenmalig een dienst af waarbij de btw naar u wordt verlegd? Dan moet u verzoeken om een eenmalige
    btw-aangifte."*
  - Niet bereikbaar (HTTP 403 via de proxy, dus niet gelezen): de Memorie van Toelichting `kst-35033-3` en de
    Staatscourant `stcrt-2025-15981`, die volgens een zoekresultaat de ICV, de invoer met verleggingsregeling en de
    verlegging bij de KOR noemen. Niet als bron gebruikt. `kst-35033-3` hoort bij de oude KOR; voor de huidige KOR is
    hij **vervangen** door de MvT KOR 2025 hieronder (aangevuld 03-11-2026).
  - MvT-KOR-2025: Memorie van Toelichting KOR 2025, Kamerstuk 36312 nr. 3
    (`https://zoek.officielebekendmakingen.nl/kst-36312-3.html`, gelezen 03-11-2026), §2.4: *"Deze ondernemer blijft
    ontheven van het doen van aangifte indien hij geen omzetbelasting is verschuldigd. Dit is het geval als de
    ondernemer prestaties verricht die zijn vrijgesteld onder de kleineondernemersregeling. In andere gevallen, zoals
    bij aan de ondernemer geleverde goederen en diensten waarvoor de btw is verlegd naar de ondernemer, geldt wel een
    aangifteverplichting."* Toelichting bij art. 25b lid 3: *"…geldt de ontheffing … niet voor een ondernemer naar wie
    de verschuldigdheid voor het afdragen van omzetbelasting is verlegd op grond van artikel 12, tweede, derde en vijfde
    lid, Wet OB 1968."* en *"De ontheffing geldt ook niet als de ondernemer intracommunautaire verwerving van goederen
    verricht waarvoor de ondernemer op basis van artikel 17f Wet OB 1968 de btw is verschuldigd."*
  - W-OB art. 1a lid 2 (`https://wetten.overheid.nl/BWBR0002629/2026-01-01`, gelezen 03-11-2026, nu letterlijk):
    *"Artikel 1, aanhef en onderdeel b, is voorts niet van toepassing op intracommunautaire verwervingen van goederen,
    andere dan nieuwe vervoermiddelen en accijnsgoederen, door: a. ondernemers die uitsluitend leveringen van goederen
    of diensten verrichten waarvoor geen recht op aftrek van belasting bestaat; en b. rechtspersonen, andere dan
    ondernemers; voor zover het totaal van de vergoedingen ter zake van deze verwervingen in het lopende kalenderjaar
    niet meer bedraagt dan € 10 000 , mits het totaal van de vergoedingen ter zake van dergelijke verwervingen in het
    voorafgaande kalenderjaar niet meer heeft bedragen dan € 10 000 ."* Lid 3: op verzoek geldt lid 2 niet, ten minste
    twee kalenderjaren. Art. 25a lid 4: *"De ondernemer die de vrijstelling toepast, heeft geen recht op aftrek van
    belasting"*.
  - BD-DREMPEL (`https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_afnemen_uit_andere_eu_landen/import_specifieke_goederensoorten/u_importeert_maar_doet_geen_btw_aangifte/u_koopt_goederen_uit_eu_landen_maar_doet_geen_btw_aangifte_drempelbedrag`,
    gelezen 03-11-2026): *"Dan mag u voor maximaal € 10.000 in andere EU-landen goederen kopen met het buitenlandse
    btw-tarief."*
  - W-OB art. 23 lid 5 (`https://wetten.overheid.nl/BWBR0002629/2026-01-01`, gelezen 03-11-2026): *"Dit artikel is
    niet van toepassing voor ondernemers die de vrijstelling van belasting bedoeld in artikel 25a, eerste lid,
    toepassen."* BD-KOR-BET (zelfde pagina als hierboven, gelezen 03-11-2026): *"Dan trekken wij deze vergunning in
    wanneer u zich aanmeldt voor de KOR."* (de vergunning voor de verleggingsregeling bij invoer).
- **Besluit:** geldt de KOR het hele tijdvak, dan meldt de app een niet vastgelegde aangifte **toch** als er in
  dat tijdvak een post staat met een btw-code waarbij de btw naar de ondernemer is verlegd (kolom `btw_aangifte` =
  `verlegd` in `data/btw/btw-codes-2026.csv`: rubriek 2a, 4a of 4b; dat zijn verlegging binnenland, diensten en invoer met
  verlegging van buiten de EU en de intracommunautaire verwerving). De melding heeft een eigen titel ("Onder de KOR toch
  btw-aangifte: in dit tijdvak staat naar u verlegde btw"); de blokkade K02 zegt dan niet meer "dien geen aangifte in"
  maar verwijst naar de incidentele aangifte en het hulpmiddel. K01 (Hulp nodig) blijft: hoe die aangifte eruitziet, is
  niet onderzocht. Vastleggen van de zelf ingediende aangifte (momentopname of handmatig) lost de melding op.
- **Zekerheid (oorspronkelijk voorstel; per rubriek bijgewerkt hieronder, 03-11-2026):** MIDDEL. Dat er "in een aantal gevallen" toch aangifte nodig is, staat letterlijk in de bron (HOOG); welke
  gevallen dat zijn, zegt de Belastingdienst alleen met "vaak" bij EU-handel en via een hulpmiddel. De wet sluit de
  verlegging en art. 17f uit van de ontheffing van lid 2, maar die ontheffing gaat over de artikelen 34 e.v. (administratie,
  factuur, opgaaf), niet letterlijk over de aangifte. Daarom de **behoudende variant** (§6.1 punt 2): een melding meer is
  veiliger dan een gemiste aangifte. Niet gebouwd: de leveringen waarvoor onder de KOR de normale regels gelden
  (onroerende zaak, nieuw vervoermiddel naar een ander EU-land; BD-KOR-BET) en de invoer zonder verlegging (btw betaald
  aan de Douane, code `INKOOP-INVOER-*` met soort `import`): voor die gevallen is geen bron gevonden die een aangifte eist
  of uitsluit (`ONBEKEND`).
- **Bron en zekerheid per rubriek (aangevuld 03-11-2026 na review fede3b91 M3).** Aanvullend geraadpleegd op
  `https://wetten.overheid.nl/BWBR0002629/2026-01-01` (Wet OB 1968, versie geldend vanaf 01-01-2026), letterlijk:
  art. 17f *"De belasting wordt geheven van degene die de intracommunautaire verwerving verricht."*; art. 1a lid 1
  *"Artikel 1, aanhef en onderdeel b, is niet van toepassing wanneer het verworven goed:"* met onderdeel a *"is geleverd
  door een ondernemer op wie de vrijstellingsregeling, bedoeld in artikel 284 van de BTW-richtlijn 2006,"* … *"van
  toepassing is;"*; art. 1a lid 2 *"Artikel 1, aanhef en onderdeel b, is voorts niet van toepassing op
  intracommunautaire verwervingen van goederen, andere dan nieuwe vervoermiddelen en accijnsgoederen"*. De rest van
  art. 1a lid 2 (welke ondernemers, en de grens van € 10.000 in het lopende en het vorige kalenderjaar) is alleen als
  samenvatting van het leesprogramma gezien, niet letterlijk gelezen.
  - **De "tenzij" in art. 25b lid 3 onder b.** Die zin sluit de gewone intracommunautaire verwerving (ICV) **niet** uit.
    Art. 1a lid 1 onderdeel a gaat over een goed dat is geleverd door een leverancier die in zijn eigen lidstaat de
    vrijstellingsregeling voor kleine ondernemers toepast; voor zo'n goed is er volgens de aanhef van lid 1 helemaal geen
    ICV (art. 1 onderdeel b geldt dan niet), en dus ook geen heffing bij de afnemer op grond van art. 17f. De "tenzij"
    maakt dat geval alleen expliciet. Voor een ICV van een gewone leverancier blijft art. 17f staan en geldt de
    ontheffing van lid 2 dus niet. De review las de "tenzij" als uitsluiting van de gewone ICV; de wettekst steunt die
    lezing niet.
  - **2a (`INKOOP-VERLEGD-NL-*`, `INKOOP-EU-ONROEREND-21`) en 4a/4b-diensten (`INKOOP-NIETEU-DIENST-*`,
    `INKOOP-EU-DIENST-*`).** Bron: art. 25b lid 3 onder a (art. 12 lid 2, 3 en 5), letterlijk. Dat de ontheffing van
    lid 2 dan niet geldt: HOOG. Dat er daardoor een aangifte nodig is: MIDDEL (zie hierboven; lid 2 noemt art. 34 e.v.,
    niet letterlijk de aangifte; BD-NIET-EU-DIENST noemt de eenmalige aangifte wel letterlijk voor 4a-diensten).
  - **4b-goederen, ICV (`INKOOP-EU-GOED-*`).** Bron: art. 25b lid 3 onder b met art. 17f, letterlijk. Zekerheid **LAAG**:
    of een KOR-ondernemer onder de uitzondering van art. 1a lid 2 valt (dan is er tot de grens geen ICV en dus geen
    aangifte), is niet onderzocht (`ONBEKEND`; de KOR-prestaties zijn vrijgesteld, maar of dat "uitsluitend prestaties
    zonder recht op aftrek" in de zin van lid 2 is, staat niet in een gelezen bron). De app meldt daarom **alleen
    behoudend**: een melding meer, nooit een weggelaten melding; de app past geen grens van € 10.000 toe.
  - **4a-invoer met verlegging (`INKOOP-INVOER-VERLEGD-*`, art. 23).** Art. 23 staat niet in art. 25b lid 3. Geen bron
    die bij de KOR een aangifte eist of uitsluit: zekerheid **LAAG** (`ONBEKEND`). Praktisch zonder gevolg, want de kern
    weigert die codes (douanewaarde, `reden_niet_boekbaar`); de melding zou behoudend zijn.
- **Bron en zekerheid per rubriek na het akkoord (03-11-2026).** Het nieuwe bronnenonderzoek (MvT-KOR-2025, art. 1a
  lid 2, art. 23 lid 5, BD-DREMPEL) vervangt de zekerheden hierboven waar het verschilt:

  | Rubriek en codes | Gedrag van de app | Bron | Zekerheid |
  |---|---|---|---|
  | 2a (`INKOOP-VERLEGD-NL-*`, `INKOOP-EU-ONROEREND-21`) en 4a/4b-diensten (`INKOOP-NIETEU-DIENST-*`, `INKOOP-EU-DIENST-*`) | Melding "Onder de KOR toch btw-aangifte"; K01 en K02 ("incidenteel") in het concept | MvT-KOR-2025 §2.4 ("geldt wel een aangifteverplichting") en de toelichting bij art. 25b lid 3 (art. 12 lid 2, 3 en 5) | **HOOG** (was MIDDEL) |
  | 4b-goederen, ICV (`INKOOP-EU-GOED-*`; zo'n code is een factuur met 0% op het eigen btw-id) | Behoudend: melding en K01/K02 blijven; K01 legt uit dat onder € 10.000 per kalenderjaar (ook in het vorige jaar) zonder opgegeven btw-id (buitenlandse btw op de factuur) geen verwerving in Nederland ontstaat. **Geen** automatische toepassing van de grens: de app weet niet of de ondernemer een verzoek op grond van art. 1a lid 3 deed | Toelichting bij art. 25b lid 3 (ICV met art. 17f: de ontheffing geldt niet), art. 1a lid 2 en 3, art. 25a lid 4, BD-DREMPEL | **MIDDEL** (was LAAG): afgeleid; geen bron noemt de KOR letterlijk bij de grens (dat een KOR-ondernemer onder lid 2 onder a valt, volgt uit art. 25a lid 4: geen recht op aftrek) |
  | 4a-invoer met verlegging (`INKOOP-INVOER-VERLEGD-*`, art. 23) | **Geen** "toch aangifte": de melding telt deze codes niet (ook niet in het behoudende criterium voor een jaar zonder rubriekenlijst) en K01 ook niet. Het concept blokkeert met een eigen bevinding **K03** "KOR en verlegging bij invoer" (Hulp nodig): de verlegging bij invoer geldt niet onder de KOR. De kern weigert deze codes al voor nieuwe boekingen (douanewaarde, `reden_niet_boekbaar`); K03 vangt een bestaande boeking (import, oude versie) | Art. 23 lid 5, letterlijk; BD-KOR-BET (vergunning ingetrokken bij aanmelding voor de KOR) | **HOOG** (was LAAG) |

  Wat eerder voor de ICV en de invoer als `ONBEKEND` stond, is daarmee onderzocht. Blijft `ONBEKEND`: de invoer
  zonder verlegging (btw aan de Douane, `INKOOP-INVOER-*` met soort `import`), de onroerende zaak en het nieuwe
  vervoermiddel naar een ander EU-land onder de KOR.
- **Gelijk criterium voor melding en concept (review fede3b91 L1).** De melding gebruikt hetzelfde criterium als K01 en
  K02 van het concept: zij vraagt het concept van het tijdvak op en kijkt of K01 erin staat (een regel met een
  verleggingscode in 2a, 4a, 4b of 5b, zonder afsluitboekingen en zonder posten die als suppletie of brief bij een eerder
  tijdvak horen). Alleen als dat concept niet kan worden opgesteld (een jaar zonder rubriekenlijst, alleen handmatig vast
  te leggen, waar ook geen K01/K02 bestaat) telt behoudend elke regel met zo'n code, zonder afsluitboekingen.
- **Instelling:** nee. **Wijzigingen:** `koppeling_rapportage.rs` (`aangiftevraag`, `Aangiftevraag::KorMetVerlegdeBtw`),
  `btw.rs` (`heeft_naar_u_verlegde_btw`, tekst K02), `meldingen/bronnen.rs` (titel en context `kor_verlegd`), tests (2a,
  en sinds review fede3b91 ook 4a-dienst en 4b-ICV). Na het akkoord (03-11-2026): `btw.rs` (`is_invoer_verlegd`, K01 en
  `heeft_naar_u_verlegde_btw` tellen de verlegging bij invoer niet, nieuwe blokkade K03, ICV-uitleg in K01), tests
  `tests_btw_achterstand::onder_de_kor_is_verlegging_bij_invoer_hulp_nodig_en_geen_reden_voor_aangifte` en
  `…::onder_de_kor_legt_k01_bij_een_verwerving_de_grens_van_10000_uit`.
- **Status:** BESLOTEN (operator 03-11-2026), met de correcties van het bronnenonderzoek van 03-11-2026: zekerheid per
  rubriek zoals in de tabel hierboven; de verlegging bij invoer onder de KOR is Hulp nodig (K03) en geen reden voor
  "toch aangifte"; de ICV blijft behoudend gemeld met uitleg over de grens van € 10.000. Eerder: VOORSTEL (03-11-2026).

<a id="btw-wissel-1"></a>
### BTW-WISSEL-1 — Een andere aangifteperiode midden in een tijdvak

- **Vraag:** per wanneer laat de Belastingdienst een ander aangiftetijdvak ingaan, en is dat altijd het begin van een
  (oud) tijdvak? (Open punt 3 van de uitwerking van BTW-ACH-1: bij kwartaal → maand per 1 mei kreeg april geen melding.)
- **Bronnen (geraadpleegd 03-11-2026):**
  - Uitvoeringsregeling AWR 1994 art. 25 lid 1 (`https://wetten.overheid.nl/BWBR0006736/2026-01-01`, versie geldend
    vanaf 01-01-2026): *"Het tijdvak waarover de omzetbelasting, … moeten worden betaald, is het kalenderkwartaal of,
    indien de inspecteur zulks vordert, dan wel de belastingplichtige over een kalendermaand aangifte doet, de
    kalendermaand."* Lid 3: *"In bijzondere gevallen kan de inspecteur een ander tijdvak dan een kwartaal of een maand
    aanwijzen …"*. Over de ingangsdatum van een wijziging zegt het artikel niets.
  - Aanvullend gelezen 03-11-2026: UR AWR art. 25 lid 4 kent een verkort tijdvak alleen bij het einde van de
    belastingplicht; een verkort tijdvak bij een wissel van aangifteperiode noemt het artikel niet.
  - BD-TIJDVAK (`https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/wijziging-aangiftetijdvak-btw`): *"U kunt
    ons verzoeken om maandaangifte of jaaraangifte te doen."*, ambtshalve *"Dan kunnen wij u verplichten om maandelijks
    btw-aangifte te doen."*, *"Als het tijdvak wijzigt, krijgt u een nieuwe brief."* en *"De wijziging gaat in bij de
    start van het nieuwe aangiftetijdvak."*
- **Besluit:** de bron zegt dat een wijziging ingaat bij de start van het **nieuwe** aangiftetijdvak, niet dat
  dat het begin van een tijdvak van de **oude** soort moet zijn; een maand kan dus midden in een kwartaal beginnen. De app
  blijft zo'n ingangsdatum daarom toestaan (geen extra weigering in de instellingen) en kiest de **behoudende variant:
  geen gat**. Het stuk van het oude tijdvak vóór de wijziging wordt verdeeld in tijdvakken van de nieuwe soort
  (deel-tijdvakken) en elk daarvan krijgt de melding en staat in `achterstallig` op de telefoon: bij kwartaal → maand per
  1 mei april, per 1 juni april en mei. Het overlapte oude tijdvak (het 2e kwartaal) krijgt zelf geen melding; een
  melding die er al voor openstond (bijvoorbeeld op 25 juli, vóór de wijziging), lost op zodra het tijdvak overlapt is
  (review fede3b91 M1), zodat er geen twee meldingen voor dezelfde maanden staan. Een vastlegging van het hele oude
  tijdvak (bijvoorbeeld het 2e kwartaal) dekt **alle** maanden ervan, ook die na de wijziging: bij kwartaal → maand per
  1 mei dekt een vastlegging van het 2e kwartaal april, mei en juni (review fede3b91 L2; eerder alleen april). De
  telefoon toont dan als vorig tijdvak de vastgelegde aangifte van het kwartaal, niet een concept van de maand (review
  fede3b91 M2). Hetzelfde geldt bij jaar → kwartaal of jaar → maand en bij twee wijzigingen na elkaar. Een wijziging naar een
  grovere soort (maand → kwartaal, kwartaal → jaar) kan alleen aan het begin van een tijdvak van die soort (bestaande
  regel van de kern) en overlapt dus niets.
- **Zekerheid:** LAAG voor de vraag hoe de Belastingdienst het deel vóór de wijziging behandelt (als losse maand of als
  verkort kwartaal): geen bron gevonden (`ONBEKEND`). De keuze voor deel-tijdvakken van de nieuwe soort is een
  behoudende ontwerpkeuze (§6.1 punt 2: geen gemiste melding), geen fiscale regel.
- **Extra bevestiging (akkoord operator 03-11-2026).** Valt de ingangsdatum van een nieuwe aangifteperiode niet samen
  met het begin van een tijdvak van de vorige instelling (bijvoorbeeld kwartaal → maand per 1 mei), dan legt de app
  haar alleen vast na een expliciete bevestiging: *"Klopt deze ingangsdatum met de brief van de Belastingdienst? De
  Belastingdienst laat een wijziging meestal ingaan bij de start van een nieuw aangiftetijdvak."* De backend weigert
  zo'n datum zonder bevestiging met de foutcode `bevestiging_nodig` (`AppFout::BevestigingNodig`, met de datum en de
  soort van het oude tijdvak in de melding); de webclient vraagt het in de bestaande bevestigingsdialoog
  (`Dialoog` uit `@boekhouder/ui`, hetzelfde patroon als het meldingsbeleid) en stuurt opnieuw met
  `wisselBevestigd: true`. De bevestiging staat in de auditregel van de instelling (toelichting met "BTW-WISSEL-1" en
  het veld `ingangsdatum_bevestigd` = `ja`). De gewone controles (begin van een tijdvak van de nieuwe soort, na de
  laatste versie) gaan vóór de vraag, zodat de gebruiker niets bevestigt dat daarna toch wordt geweigerd.
- **Instelling:** nee. **Wijzigingen:** `koppeling_rapportage.rs` (`eerdere_tijdvakken`, `dekkend_tijdvak`,
  `is_vastgelegd`, `is_overlapt`, `apparaat_btw_overzicht`), tests (wissel per 1 mei, per 1 juni en per 1 april; jaar →
  kwartaal, jaar → maand, twee wissels na elkaar, open melding vóór de wissel, telefoon bij een vastgelegd kwartaal).
  Na het akkoord: `aangifte_instelling.rs` (`wissel_bevestigd`, `WISSEL_VRAAG`), `boekhoud-infra` `betaling.rs`
  (`voeg_btw_aangifte_instelling_toe` met de bevestiging in de auditregel), `packages/contracts` (`wisselBevestigd`),
  `apps/web` `BtwInstellingenKaart.tsx`; tests `tests_btw_achterstand::een_wissel_midden_in_een_oud_tijdvak_vraagt_een_bevestiging`
  en Vitest "vraagt een bevestiging bij een ingangsdatum midden in een tijdvak van de vorige instelling".
- **Zekerheid:** wissel midden in een oud tijdvak blijft `ONBEKEND` (geen bron die het toestaat of uitsluit); de
  Belastingdienst noemt alleen "bij de start van het nieuwe aangiftetijdvak" (HOOG voor die zin).
- **Status:** BESLOTEN (operator 03-11-2026), zoals gebouwd plus de extra bevestiging hierboven. Vervangt het gedrag
  van punt 3 van de uitwerking van BTW-ACH-1 ("geen melding", `REPORTED`). Eerder: VOORSTEL (03-11-2026).

## 23. Factuurnummering bij de overstap naar de cloud: historische facturen en een doorlopende reeks (SA-8, onderzoek 03-11-2026)

> **Status: BESLOTEN (operator 03-11-2026, `docs/BESLUITEN.md` §76, SA-8 bevestiging (a)).** Grondslag: besluit SA-8 in
> `docs/BESLUITEN.md` §75 (advies (b), "na een fiscaal onderzoek of twee reeksen naast elkaar toelaatbaar zijn"). Beoordeeld
> op onderzoek (`CLAUDE.md` §6.1), niet door een RA. Nog niet gebouwd.

<a id="sa-8"></a>
### SA-8 — Mogen definitieve verkoopfacturen van vóór de koppeling met hun eigen lokaal nummer mee naar de cloud, terwijl nieuwe facturen een reeks uit de cloud-API krijgen?

- **Vraag.** Een bestaande lokale administratie wordt aan het cloudaccount gekoppeld (`docs/SYNC-ACCOUNT-ONTWERP.md`).
  Haar definitieve facturen van vóór de sync houden hun lokale nummer (`JJJJ-NNNN`) en gaan als *historische* factuur
  mee. Nieuwe facturen krijgen nummers van de cloud-API (ook `JJJJ-NNNN`), die door de eenmalige start boven het hoogste
  lokale nummer begint (`docs/SYNC-NUMMERBLOKKEN-ONTWERP.md` §6, hoogste plus één). Is dat verenigbaar met de eisen aan
  het factuurnummer (Wet OB 1968 art. 35a lid 1 onder b; BTW-richtlijn art. 226 punt 2) en met de bewaarplicht
  (AWR art. 52)? Deelvragen: (1) meerdere reeksen, onder welke voorwaarden; (2) is een reeks die doorloopt vanaf het
  hoogste lokale nummer één reeks of twee; (3) eis van gatenloosheid of van documentatie van een reekswissel; (4) levert het
  ongewijzigd overnemen van oude facturen in de clouddatabase een probleem op (I3); (5) mag een nummer in twee reeksen
  voorkomen, en moet het nummer uniek zijn per administratie?
- **Wat de repository al besloten had.** `KV-E2 (b)` (§14): het nummer is "opeenvolgend … met één of meer reeksen" en
  "elk nummer komt maar één keer voor"; een eigen reeks is toegestaan, de app bewaart een reeksaanduiding en meldt gaten
  en dubbele nummers (zekerheid HOOG, BESLOTEN 20-10-2026). NUMMER-1 t/m 5 (`BESLUITEN.md` §67): één nummerautoriteit,
  een ongebruikt nummer wordt nooit hergebruikt, gaten worden gemeld. NUMMER-3 / N-09: factuur en creditnota houden
  gescheiden reeksen en delen nooit een zichtbaar nummer. B4-13 (§72): oude facturen bleven buiten de sync; SA-8 herziet
  dat voor de cloudroute. Er is in `data/` geen aparte nummeringsregel; `data/sjablonen/factuur-offerte-sjablonen.md` en
  `data/koppelingen/migratie-veldmappings.csv` noemen alleen het veld `factuurnummer`.

#### Bronnen van dit onderzoek (zelf gelezen op 03-11-2026)

| Code | Bron | URL | Gelezen |
|---|---|---|---|
| W-OB-35a | Wet OB 1968 art. 35a, toestand 2026-01-01 | https://wetten.overheid.nl/BWBR0002629/2026-01-01 · XML: https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002629/2026-01-01_0/xml/BWBR0002629_2026-01-01_0.xml | XML, letterlijk |
| W-RL-226 | BTW-richtlijn 2006/112/EG, oorspronkelijke tekst PB L 347, art. 226 | http://publications.europa.eu/resource/cellar/ded2ee9c-f30e-4ed1-ab74-b2b7d7a7a6b6.0015.03/DOC_1 | volledige tekst, letterlijk (de geconsolideerde EUR-Lex-pagina gaf alleen HTTP 202 zonder inhoud) |
| W-BAVO | Besluit administratieve verplichtingen omzetbelasting (BWBR0051015), versie geldend vanaf 09-05-2025, § 3.4.1 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0051015/2025-05-09_0/xml/BWBR0051015_2025-05-09_0.xml (ook https://wetten.overheid.nl/BWBR0051015/) | XML, letterlijk; de versie van 2026-01-01 gaf een omleidingslus (zie "Niet geverifieerd") |
| BD-FACTEIS | Belastingdienst, Factuureisen | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/factuureisen/ | HTML, letterlijk |
| W-AWR-52 | AWR art. 52, toestand 2026-01-01 | https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002320/2026-01-01_0/xml/BWBR0002320_2026-01-01_0.xml | XML, letterlijk |

#### Bevindingen per deelvraag

**(1) Zijn meerdere reeksen toegestaan, en onder welke voorwaarden?**

- Ja. W-OB-35a lid 1: "Op de factuur zijn de volgende vermeldingen verplicht: … b. een opeenvolgend nummer, met één of meer reeksen,
  waardoor de factuur eenduidig wordt geïdentificeerd". Gelijkluidend W-RL-226: "2) een opeenvolgend nummer, met één of meer
  reeksen, waardoor de factuur eenduidig wordt geïdentificeerd".
- BD-FACTEIS: "Gebruik opeenvolgende nummers voor uw facturen, met 1 of meer reeksen. Elk factuurnummer mag maar 1 keer voorkomen."
- W-BAVO § 3.4.1: "Eén van deze vermeldingen is een opeenvolgend nummer, met één of meer reeksen, waardoor de factuur eenduidig wordt
  geïdentificeerd. Het factuurnummer vormt de sleutel tot het vinden van de gegevens van de factuur in de administratie van de
  ondernemer. Geautomatiseerde systemen maken voor de nummering gebruik van reeksen waarbij per vestiging bijvoorbeeld één reeks
  beschikbaar is. De doorlopende nummering wordt hierbij als vanzelfsprekend gehanteerd."
- Voorwaarden die uit de bronnen volgen: elke reeks is zelf opeenvolgend ("doorlopende nummering … als vanzelfsprekend"); het
  nummer identificeert de factuur eenduidig, dus het is de sleutel naar de administratie; geen nummer komt twee keer voor. Een
  beperking van het aantal reeksen of een lijst van toegestane redenen staat in geen van de vier bronnen.
- **Zekerheid: HOOG** dat meerdere reeksen mogen (letterlijk, vier bronnen). **MIDDEL** voor de afleiding dat de enige voorwaarden
  de drie hierboven zijn (de bronnen noemen er geen andere; een bron die er een zou noemen is niet gezocht buiten de lijst hierboven).

**(2) Is een reeks die doorloopt vanaf het hoogste lokale nummer één reeks of twee?**

- De bronnen definiëren "reeks" niet. Het criterium is functioneel: "opeenvolgend" en "eenduidig geïdentificeerd" (W-OB-35a lid 1 b).
  Een cloudreeks die begint bij hoogste lokale nummer plus één, in hetzelfde formaat `JJJJ-NNNN`, is voor de lezer van de factuur
  een voortzetting van dezelfde reeks: het volgende nummer is het opvolgende nummer. De bron van het nummer (lokale teller of
  cloud-API) is een interne eigenschap van de administratie en geen kenmerk dat de factuur toont.
- Gevolg: zolang het formaat gelijk is en het eerste cloudnummer direct op het hoogste lokale nummer van die reeks volgt,
  is het **één reeks**. "Historisch" is dan een markering van de herkomst in de administratie, geen tweede reeks. Zou de cloud
  een ander formaat of een andere prefix gebruiken, of een nummer boven een kloof beginnen, dan zijn het twee reeksen of één reeks
  met een gat; beide zijn onder (1) en (3) toegestaan, mits de voorwaarden gelden.
- **Zekerheid: MIDDEL** (afleiding uit "opeenvolgend … met één of meer reeksen"; geen bron beantwoordt de vraag voor een
  overgang tussen systemen).

**(3) Eis van gatenloosheid; documentatie van een reekswissel?**

- Gatenloos: de wettekst zegt "opeenvolgend", W-BAVO § 3.4.1 "De doorlopende nummering wordt hierbij als vanzelfsprekend gehanteerd".
  Een uitdrukkelijke tekst "zonder gaten" of een sanctie op een gat staat in de gelezen bronnen niet. De enige bepaling over een
  nummer dat niet tot een uitgereikte factuur leidt, is W-BAVO § 3.4.1: "Voor facturen die wel zijn voorbereid maar niet zijn
  uitgereikt, behoeven geen aparte nummeringen te worden gehanteerd om deze factuur buiten de reeks te kunnen houden. De beslissing
  om de factuur niet uit te reiken moet wel gevolgd kunnen worden. Dat betekent dat de zogenoemde 'audit trail' niet doorbroken mag
  worden." Dus: een gat is toegestaan als de reden te volgen is (de beslissing om niet uit te reiken is herleidbaar).
- Documentatie van een reekswissel: een uitdrukkelijke eis dat een wissel of start van een reeks wordt vastgelegd, is in de bronnen
  **niet gevonden** (ONBEKEND). Wel volgt uit het "eenduidig identificeren", de sleutelfunctie van het nummer en de audit trail
  (W-BAVO § 3.4.1) en uit AWR art. 52 lid 1 ("dat te allen tijde hun rechten en verplichtingen … duidelijk blijken") dat een
  controleur moet kunnen zien welke nummers bij welke reeks horen en waarom een kloof bestaat.
- **Zekerheid: MIDDEL** dat een gat geen verboden schending is zolang het verklaarbaar is; **HOOG** dat de tekst "opeenvolgend" en
  "doorlopende nummering" gebruikt; **ONBEKEND** of de Belastingdienst een verklaarde kloof bij een systeemwissel accepteert
  (geen publicatie gevonden).

**(4) Levert het ongewijzigd overnemen van de oude facturen in de clouddatabase een probleem op (I3)?**

- Nee, mits ze ongewijzigd blijven. W-AWR-52 lid 1: administratie en bescheiden zo bewaren "dat te allen tijde hun rechten en
  verplichtingen alsmede de voor de heffing van belasting overigens van belang zijnde gegevens hieruit duidelijk blijken". Lid 4:
  "gedurende zeven jaar te bewaren". Lid 5: "De op een gegevensdrager aangebrachte gegevens … kunnen op een andere gegevensdrager
  worden overgebracht en bewaard, mits de overbrenging geschiedt met juiste en volledige weergave der gegevens en deze gegevens
  gedurende de volledige bewaartijd beschikbaar zijn en binnen redelijke tijd leesbaar kunnen worden gemaakt." Lid 6: controle
  "binnen een redelijke termijn mogelijk".
- Een kopie naar de clouddatabase met hetzelfde nummer, dezelfde datum, regels, bedragen en btw is een overbrenging met juiste en
  volledige weergave. Hernummeren zou de sleutel naar de uitgereikte factuur (W-BAVO § 3.4.1) wijzigen en de factuur die de
  afnemer heeft ontvangen laten afwijken van de administratie. Dat is dus niet toegestaan, en het is ook in strijd met I3 en I4.
- Voorwaarde voor de bewaartermijn: de lokale gegevens blijven de hele bewaartijd leesbaar (de cloud is een tweede
  drager, geen vervanger) of de cloud neemt die taak volledig over en blijft 7 jaar bereikbaar; verwijderen door de eigenaar kan de
  bewaarplicht niet opheffen (`SYNC-ACCOUNT-ONTWERP.md` §7.3).
- **Zekerheid: HOOG** (AWR art. 52 letterlijk) voor "ongewijzigd, juist en volledig"; **MIDDEL** voor de toepassing op een
  cloudkopie naast de lokale database (de bron noemt geen cloud).

**(5) Nummers hergebruiken over reeksen; uniek per administratie?**

- BD-FACTEIS: "Elk factuurnummer mag maar 1 keer voorkomen." Het nummer is de sleutel tot de factuur in de administratie van de
  ondernemer (W-BAVO § 3.4.1) en identificeert "eenduidig" (W-OB-35a). Daarom mag hetzelfde zichtbare nummer niet bij twee facturen
  van dezelfde ondernemer horen, ook niet in twee reeksen. Twee reeksen onderscheiden zich dus door hun nummers (bijvoorbeeld
  een prefix of een jaar), niet doordat een nummer in elke reeks opnieuw mag.
- De bronnen zeggen "uw facturen", dus uniek per ondernemer (btw-identificatienummer). Een administratie van de app is één
  ondernemer. Eén zichtbare nummerruimte per administratie is dus de voorzichtige uitwerking (sluit aan op N-09/NUMMER-3).
- Een creditnota heeft een eigen nummer in een reeks (zie KV-E2 e: een eigen datum en een eigen nummer). Zij mag geen factuurnummer
  hergebruiken; de bestaande prefix `C-` blijft.
- **Zekerheid: HOOG** voor "één keer voorkomen" (letterlijk); **MIDDEL** voor "per administratie/ondernemer" (afgeleid van "uw
  facturen").

#### Voorstel (niet besloten)

**Toegestaan**, onder deze voorwaarden:

1. **Eén zichtbare nummerruimte per administratie.** De cloudreeks begint met het hoogste lokale zichtbare nummer van die reeks plus
   één, in hetzelfde formaat. De standaard van de eenmalige start is precies dat getal. Een hoger startgetal is mogelijk, maar vraagt
   een vastgelegde reden en geeft een zichtbaar, verklaard gat (zie 3).
2. **Uniek over alles.** De cloud-API weigert een nummer dat al bestaat in de administratie, ook als dat een historische factuur is
   (databasebeperking op administratie plus zichtbaar nummer, tellend over historische en nieuwe rijen). Creditnota's blijven
   gescheiden (`C-`).
3. **Historische facturen blijven ongewijzigd** (nummer, datum, regels, btw, PDF/weergave). Geen hernummering, geen herberekening.
   Wat in de cloud staat is gelijk aan de lokale bron (totalencontrole van SYNC-ACCOUNT, onderdeel 4).
4. **De reekswissel is gedocumenteerd.** Een onwijzigbare vastlegging (de bestaande `relay_nummerreeks_start` / het cloud-equivalent,
   append-only) met: datum, hoogste lokaal nummer, eerste cloudnummer, uitvoerder, reden. De administratie toont en exporteert die regel,
   zodat een controleur de overgang kan volgen (W-BAVO § 3.4.1 audit trail; AWR art. 52 lid 1).
5. **Herkomstmarkering "historisch"** op de factuur in de administratie (niet op het uitgereikte document: het nummer en de
   weergave blijven gelijk aan het origineel). De markering is een label, geen tweede reeks.
6. **Gatencontrole over de samengevoegde reeks.** De bestaande melding van gaten en dubbele nummers (KV-E2, NUMMER-4) loopt over
   historische en nieuwe facturen samen, met de overgang als bekend punt.
7. **Bewaarplicht.** De lokale database en de cloudkopie blijven samen minstens zeven jaar bewaard en leesbaar; de cloud mag de
   enige drager pas worden na een verificatie dat alles juist en volledig is overgenomen (AWR art. 52 lid 5), en verwijderen vóór het
   einde van de termijn blijft uitgesloten.

- **Zekerheid van het voorstel: MIDDEL.** De drie kernzinnen (meerdere reeksen toegestaan; nummer uniek; bewaren met juiste en volledige
  weergave) zijn HOOG; dat een overgang van lokale teller naar cloud-API in dezelfde reeks past, is een toepassing van die zinnen op een
  situatie die in geen bron wordt genoemd.

#### Niet geverifieerd en ONBEKEND

- Geen publicatie van de Belastingdienst, geen besluit, jurisprudentie (Hoge Raad, HvJ) of handboektekst gevonden over een overgang van
  het ene boekhoudsysteem naar het andere met een voortgezette of nieuwe reeks. Er is niet systematisch in de jurisprudentie gezocht
  (alleen de gezaghebbende teksten hierboven).
- Of een startkloof (hoger startgetal dan hoogste plus één) fiscaal onbezwaarlijk is, is niet in een bron gevonden (zie 3).
- De versie van W-BAVO van 2026-01-01 kon niet worden opgehaald (omleidingslus); gelezen is de versie die vanaf 09-05-2025 geldt.
  Of die op 03-11-2026 nog de actuele is, is niet vastgesteld.
- De geconsolideerde EUR-Lex-pagina leverde geen inhoud; art. 226 is uit de oorspronkelijke tekst van 2006 gelezen. Latere
  wijzigingen van art. 226 zijn niet nagelopen.
- Of de datum van de factuur een jaarwissel van het formaat `JJJJ-NNNN` (teller per jaar) raakt, is in de bronnen niet beantwoord; de
  uniekheid van het volledige nummer (inclusief jaar) is wat de bron eist.

#### Gevolgen voor data, code en UI (na besluit van de operator)

- **Data/cloudschema:** unieke sleutel (administratie, zichtbaar nummer) over historische en nieuwe facturen; kolom `herkomst`
  (`lokaal_historisch` / `cloud`); onwijzigbare vastlegging van de reekswissel. Migraties volgens `docs/ONTWIKKELING.md` §7.
- **Code:** de backfill (`zet_bestaande_administratie_in_outbox`) neemt definitieve facturen en hun betalingen mee zonder het nummer
  aan te raken; de cloud-API controleert uniekheid; `controleer_definitivering` en de gatenmelding tellen de samengevoegde reeks;
  B4-13/B4-14 vervallen voor de cloudroute voor definitieve facturen (niet voor beginposten, die vragen een eigen besluit).
- **UI:** in het overzicht en op de factuur een zichtbare markering "historisch" met uitleg, een regel "Reeks voortgezet op
  [datum] vanaf [nummer]" op de pagina met nummerreeksen, en dezelfde regel in de export; Nederlandse teksten (I10).
- **Documenten:** `BESLUITEN.md` §75 (status SA-8), `SYNC-ACCOUNT-ONTWERP.md` §7.1 en §10, `SYNC-NUMMERBLOKKEN-ONTWERP.md` §6,
  `VOORTGANG.md`.
- **Operator:** bevestigd op 03-11-2026 (`docs/BESLUITEN.md` §76).

## 24. Correctie van KOR en kasstelsel, en het begin van de bewaartermijn per gegeven (V019/D-OPEN-38 en D-AUDIT-21/OP-A11, onderzoek 05-11-2026)

Grondslag: de onderzoekstaken D-OPEN-38 (`BESLUITEN.md`, V019: "Eerst onderzoek (§6.1), daarna een voorstel") en
D-AUDIT-21 (`BESLUITEN.md` §32a, OP-A11: "Onderzoeken per soort gegeven ... tot dan wordt niets gearchiveerd").
Beoordeeld op onderzoek (`CLAUDE.md` §6.1), niet door een RA. **Status van beide delen: VOORSTEL, besluit operator
nodig.** Er is niets gebouwd en geen data gewijzigd.

**Gecontroleerd vóór het onderzoek** (05-11-2026, grep in `docs/BESLUITEN-FISCAAL.md`, `docs/BESLUITEN.md`, `VOORTGANG.md`,
`docs/ROUTE-1.0.md` en de code): geen van beide vragen was al beantwoord. Er bestonden wel aangrenzende besluiten waarop
dit onderzoek voortbouwt en die het niet wijzigt: [T4-KOR](#t4-kor), [T4-KASSTELSEL](#t4-kasstelsel), [F5](#f5),
[BTW-KOR-1](#btw-kor-1), SUP-01 t/m SUP-03 (suppletie), WP4b-5 (oninbaar bij kasstelsel) en §20 BWP-1 t/m BWP-7.

### 24.1 Bronnen (opgehaald en gelezen op 05-11-2026)

| ID | Bron | URL |
|---|---|---|
| W-OB | Wet op de omzetbelasting 1968, versie geldend vanaf 01-01-2026 (art. 15, 25a, 25b, 26, 28rl, 28sj, 28tn, 34, 34a) | https://wetten.overheid.nl/BWBR0002629/2026-01-01 |
| W-UBESCH | Uitvoeringsbeschikking omzetbelasting 1968, versie geldend vanaf 01-04-2026 (art. 11, 12, 13, 13a, 26, 31) | https://wetten.overheid.nl/BWBR0002634/2026-04-01 |
| W-AWR | Algemene wet inzake rijksbelastingen, versie geldend vanaf 01-01-2026 (art. 52, 52a) | https://wetten.overheid.nl/BWBR0002320/2026-01-01 |
| W-BW2 | Burgerlijk Wetboek Boek 2, geldend vanaf 01-07-2026 (art. 10, 24) | https://wetten.overheid.nl/BWBR0003045 |
| W-BW3 | Burgerlijk Wetboek Boek 3, geldend vanaf 01-07-2025 (art. 15i) | https://wetten.overheid.nl/BWBR0005291 |
| BD-KOR-BET | Wat betekent meedoen met de KOR? | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/kleineondernemersregeling/wat-betekent-meedoen-met-de-kleineondernemersregeling/wat-betekent-meedoen-met-de-kleineondernemersregeling |
| BD-KOR-HERZ | Moet ik mijn btw-aftrek herzien vanwege de KOR? | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/kleineondernemersregeling/wat-betekent-meedoen-met-de-kleineondernemersregeling/moet-ik-mijn-btw-aftrek-herzien-vanwege-de-kleineondernemersregeling |
| BD-KOR-AAN | Aanmelden KOR | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/aanmelden-kor |
| BD-KOR-AF | Afmelden KOR | https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/afmelden-kor |
| BD-KAS, BD-KAS-WIE | Kasstelsel; Voor wie geldt het kasstelsel? | zie §3.2 |
| BD-BEWAAR | Hoelang moet u gegevens bewaren? | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/ondernemen/administratie/hoelang-moet-u-gegevens-bewaren |
| BD-AL040 | Brochure *Uw geautomatiseerde administratie en de fiscale bewaarplicht*, juli 2026 (zie §20) | https://download.belastingdienst.nl/belastingdienst/docs/geautomatiseerde_administratie_en_fiscale_bewaarplicht_al0401z14fd.pdf |
| BD-HLH26 | Handboek Loonheffingen 2026, versie oktober 2026 (§2.3.4, §3.5.2) | https://download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t62fd.pdf |

<a id="v019"></a>
### 24.2 V019 — Correctiepad bij een ten onrechte vastgelegde of gewijzigde KOR- of kasstelselperiode

- **Vraag** (`ROUTE-1.0.md` V019, BV01, F151): mag een vastgelegde KOR- of kasstelselperiode met reden worden ingetrokken
  of verschoven, en wat gebeurt er met de tijdvakken die zij al raakt? Uitgebreid met: wat moet een administratie doen
  als de KOR of het kasstelsel met terugwerkende kracht of halverwege een tijdvak aan of uit gaat, of als de omzetgrens
  wordt overschreden?

**Wat de bronnen zeggen (letterlijk).**

1. **KOR: ingang.** W-OB art. 25a lid 5: *"De vrijstelling geldt voor de ondernemer die in Nederland is gevestigd, na een
   melding aan de inspecteur, vanaf het eerstvolgende belastingtijdvak dat minimaal vier weken na ontvangst van de
   melding aanvangt."* BD-KOR-AAN: *"Als uw aanmelding is verwerkt, ontvangt u binnen 8 weken een brief van ons met
   daarin de definitieve ingangsdatum van de KOR."* De wet kent geen ingang met terugwerkende kracht en geen ingang
   halverwege een belastingtijdvak.
2. **KOR: vrijwillig einde.** W-OB art. 25a lid 7: *"De beëindiging van de vrijstelling wordt van kracht op de eerste dag
   van het eerstvolgende kalenderkwartaal dat minimaal vier weken na ontvangst van de wederopzegging aanvangt. De
   ondernemer kan na de beëindiging door wederopzegging pas na het verstrijken van het kalenderjaar waarin de vrijstelling
   is beëindigd en het daaropvolgende kalenderjaar opnieuw de vrijstelling toepassen."* BD-KOR-AF zegt het anders:
   *"Deze vrijwillige afmelding kan alleen met ingang van de 1e dag van uw aangiftetijdvak."* en *"binnen 8 weken een brief
   van ons met daarin uw definitieve beëindigingsdatum"*. Voor een maandaangever verschillen wet en webtekst; de wet gaat
   voor (G8), de brief van de Belastingdienst legt de datum vast.
3. **KOR: overschrijding van de omzetgrens.** W-OB art. 25a lid 9: *"Een ondernemer komt niet in aanmerking voor de
   vrijstelling of mag deze niet langer toepassen indien de jaaromzet in Nederland het bedrag, genoemd in het eerste lid,
   overschrijdt. [...] In de hiervoor bedoelde gevallen komt de ondernemer ook niet in aanmerking voor de vrijstelling in
   het daaropvolgende kalenderjaar of is de vrijstelling niet langer van toepassing voor de levering van het goed of de
   dienst waardoor die overschrijding tot stand komt, gedurende het resterende kalenderjaar en het daaropvolgende
   kalenderjaar."* BD-KOR-AF: *"U moet zich op dat moment direct afmelden. Ook de omzetoverschrijdende handeling zelf valt
   niet meer onder de btw-vrijstelling."* met het voorbeeld van een voorschot van € 500 op 16 september (*"U past vanaf
   16 september dan ook de normale btw-regels toe"*). Dit einde valt dus **midden in een tijdvak**, op de dag van de
   overschrijdende handeling.
4. **KOR: herziening bij begin en einde.** W-UBESCH art. 13 lid 2 en 3 (onroerende zaken: elk van de negen boekjaren na
   het jaar van ingebruikname, telkens 1/10; roerende afschrijvingsgoederen en investeringsdiensten: vier boekjaren,
   telkens 1/5, *"bij de aangifte over het laatste belastingtijdvak van dat boekjaar"*). Lid 4: de herziening blijft
   achterwege bij een verschil van niet meer dan tien procent, *"met dien verstande dat wanneer de herziening het gevolg is
   van aanvang of beëindiging van de vrijstelling, bedoeld in artikel 25a, eerste of tweede lid, [...] deze in ieder geval
   achterwege blijft wanneer het bedrag van de herziening in dat boekjaar minder is dan € 500."* Voor het jaar van
   ingebruikname zelf gelden W-OB art. 15 lid 4 en W-UBESCH art. 12 lid 3 (herziening bij de aangifte over het laatste
   tijdvak van het boekjaar op de gegevens van het hele jaar). BD-KOR-HERZ noemt drie momenten (*"bij het aanmelden van uw
   deelname aan de KOR als u alleen nog vrijgestelde prestaties hebt"*, *"... als u een combinatie van vrijgestelde en
   belaste prestaties hebt"*, *"bij het afmelden van de KOR als u van vrijgestelde prestaties naar belaste prestaties
   gaat"*), geeft het voorbeeld van tussentijds aanmelden per 1 juli (in het jaar van ingebruikname 50 % belast en 50 %
   vrijgesteld; € 2.250 terugbetalen) en zegt: *"Moet u tijdens uw deelname aan de KOR uw btw herzien? Dan vraagt u
   daarvoor zelf schriftelijk een aangifte omzetbelasting aan bij uw belastingkantoor."* Bij het einde van de KOR werkt de
   herziening in het voordeel van de ondernemer (voorbeeld 2028 in BD-KOR-HERZ).
5. **Kasstelsel: aanwijzing.** W-OB art. 26: *"Bij ministeriële regeling kunnen regels worden gesteld volgens welke daarbij
   aangewezen ondernemers die niet aan ondernemers plegen te leveren of diensten plegen te bewijzen, de belasting ter zake
   van leveringen en diensten worden verschuldigd op het tijdstip waarop de vergoeding wordt voldaan"*. W-UBESCH art. 26
   lid 1 wijst de groepen onder a en b rechtstreeks aan (onder meer winkeliers, marktkooplieden, kappers, horeca, en wie
   *"uitsluitend of nagenoeg uitsluitend"* vanuit een inrichting voor niet-ondernemers werkt); onder c alleen *"op daartoe
   gedaan verzoek door de inspecteur [...] De inspecteur beslist op het verzoek bij voor bezwaar vatbare beschikking."*
   Lid 2: *"Indien de in het eerste lid in de onderdelen a en b bedoelde ondernemers van de aanwijzing geen gebruik maken,
   dienen zij dit uit hun administratie te laten blijken."* Hiermee is de wettelijke grondslag van het kasstelsel, die
   T4-KASSTELSEL en `peilmoment.rs` als `ONBEKEND` noemen, gevonden (HOOG).
6. **Kasstelsel: overgang.** Geen van de geraadpleegde bronnen (W-OB, W-UBESCH, BD-KAS, BD-KAS-WIE) regelt de overgang van
   factuur- naar kasstelsel of terug: wat er gebeurt met facturen die vóór de overgang zijn uitgereikt en daarna worden
   betaald (of omgekeerd). **`ONBEKEND`.** De regel van art. 26 ("verschuldigd op het tijdstip waarop de vergoeding wordt
   voldaan") beantwoordt niet of een vóór de overgang al aangegeven factuur bij betaling opnieuw meetelt.
7. **Correctie van een al ingediende aangifte.** Bestaand: SUP-01 t/m SUP-03 (suppletie binnen vijf jaar, grens € 1.000,
   acht weken na ontdekking). Bij de oude KOR geldt altijd suppletie (SUP-02). Onder de KOR is een herziening een
   **aangifte op verzoek** (BD-KOR-HERZ), geen gewone aangifte of suppletie in de app.

**Wat de app nu doet** (gelezen in de code, 05-11-2026; niet uitgevoerd):

- Desktop (`crates/boekhoud-infra/src/btw_vlag.rs`): een KOR- of kasstelselperiode opent bij het aanzetten van de vlag op
  het **tijdstip van de klik**, niet op een gekozen ingangsdatum (F149), en sluit bij uitzetten op het tijdstip van de
  klik. Oude perioden worden niet gewijzigd of verwijderd. `beeindig_kor_periode` beëindigt de open KOR-periode per een
  gekozen datum (*KOR intern beëindigen*, met bevestiging en auditregel); de datum wordt niet getoetst aan art. 25a lid 7
  (eerste dag van een kalenderkwartaal) of lid 9 (dag van de overschrijdende handeling). Een periode intrekken of haar
  begin verschuiven kan niet (F151).
- Kern (`crates/boekhoud-core/src/btw_concept.rs`): K02 blokkeert de aangifte als de KOR het hele tijdvak dekt; K01 en K03
  bij verlegde btw; V01 blokkeert het gereedmelden zolang een kasstelselperiode het tijdvak raakt (de kasberekening is
  niet gebouwd). `kor_grens_status` bepaalt de datum van overschrijding, en `kor_omzet` (`crates/boekhoud-app/src/btw.rs`)
  meldt dat de app vanaf die datum KOR-VRIJ blokkeert en dat de gebruiker zich zelf moet afmelden. De herziening bij
  begin of einde van de KOR (W-UBESCH art. 13 lid 4, € 500) is **niet** gebouwd: `vaste_activa.rs` kent de termijnen van
  art. 13 lid 2 en 3 en art. 13a (afstoten), maar geen herziening door een wijziging van de KOR-status.
- Browser en cloud-API: `bewaarBtwVlaggen` en `beeindigKor` staan in `apps/web/src/data/cloud-poort-niet.ts`; in de
  browser kan de gebruiker KOR en kasstelsel dus niet zetten of beëindigen. De cloud-API leest de perioden wel
  (`mysql_btw_bronnen.rs`, `vlagperioden`) en toont V01 (`kasstelsel_blokkeert` in `dto_btw_activa.rs`). Een correctiepad
  moet daarom in desktop én cloud dezelfde kernregel gebruiken, of in de cloud bewust ontbreken met dezelfde melding.

**Voorstel (niet besloten).**

1. **De Belastingdienst bepaalt de data, de app legt ze vast.** Begin en einde van de KOR volgen uit de brief met de
   definitieve datum (BD-KOR-AAN, BD-KOR-AF) of uit de overschrijding (art. 25a lid 9). Begin en einde van het kasstelsel
   volgen uit de aanwijzing (W-UBESCH art. 26 lid 1 a en b; het niet-gebruik blijkt uit de administratie, lid 2) of uit
   de beschikking (lid 1 c). Een periode in de app die daarvan afwijkt, is een **vastleggingsfout**, geen fiscaal feit.
2. **Correctie in plaats van intrekken.** De gebruiker kan een periode corrigeren (begin, einde, of "heeft nooit gegolden")
   met een verplichte reden en, waar die er is, de datum van de brief of beschikking. De oude stand blijft bestaan
   (was/wordt, BWP-2; alleen toevoegen): een correctieregel vervangt de periode voor de berekening en verwijdert haar niet.
   Auditregel met oude en nieuwe stand. Rechten: *Instellingen - BTW* schrijven, zoals nu.
3. **Datumregels bij invoer** (blokkade met Nederlandse uitleg, behalve waar de bron ruimte laat):
   - KOR-begin: de eerste dag van een belastingtijdvak (art. 25a lid 5); waarschuwing als de datum minder dan vier weken na
     een opgegeven meldingsdatum ligt.
   - KOR-einde, vrijwillig: de eerste dag van een kalenderkwartaal (art. 25a lid 7); de afwijkende webtekst (BD-KOR-AF)
     wordt in de uitleg genoemd. **Keuze operator:** blokkeren op het kwartaal (wet) of alleen waarschuwen (webtekst; de
     brief beslist). Advies: waarschuwen en de datum uit de brief laten invoeren, omdat de brief de datum vastlegt.
   - KOR-einde door overschrijding: de datum van `kor_grens_status.datum_overschrijding` als voorstel; de app biedt na de
     melding aan de periode per die datum te beëindigen (nu moet de gebruiker dat zelf doen). Daarna blokkeert de app een
     nieuwe KOR-periode in de rest van dat jaar en het jaar erna (lid 7 en 9).
   - Kasstelsel: geen datumregel in de bron; een begin of einde midden in een tijdvak krijgt een waarschuwing (hoe de
     overgang werkt is `ONBEKEND`, zie 6).
4. **Al geraakte tijdvakken.** Een correctie wijzigt nooit een vastgelegde momentopname (I4, V090). Voor elk tijdvak dat de
   oude of de nieuwe periode raakt en dat al als ingediend is vastgelegd, maakt de app een melding in het meldingscentrum:
   "De aangifte over [tijdvak] is mogelijk onjuist door de correctie van de KOR/het kasstelsel". De bestaande
   suppletieroute (SUP-01 t/m SUP-03; termijn acht weken na ontdekking, de correctiedatum geldt als ontdekkingsdatum)
   bepaalt de vervolgstap. Een tijdvak dat nog niet is vastgelegd, rekent gewoon opnieuw. Dit is de aanbeveling van BV01,
   nu met bron.
5. **Herziening bij begin of einde van de KOR.** Na een KOR-begin of -einde toont de app per vast activum binnen de
   herzieningstermijn (art. 13 lid 1 a, b en c) het herzieningsvoorstel van het boekjaar, met de grens van art. 13 lid 4
   (tien procent, en bij een KOR-wissel in ieder geval achterwege onder € 500 per boekjaar). Onder de KOR meldt de app:
   "vraag zelf schriftelijk een aangifte omzetbelasting aan bij uw belastingkantoor" (BD-KOR-HERZ). De bedragen rekent de
   kern (I5); er wordt niets automatisch geboekt (I6).
6. **Kasstelsel-overgang.** Zolang de overgang `ONBEKEND` is en de kasberekening niet bestaat, blijft V01 blokkeren (geen
   wijziging). Behoudende variant voor later: geen tijdvak waarin beide stelsels gelden zonder bevestiging van de
   gebruiker, en een factuur die al onder het factuurstelsel is aangegeven telt bij betaling niet opnieuw. Dat laatste is
   afgeleid (LAAG) en vraagt nader onderzoek (vooroverleg of Kennisgroep) vóór de kasberekening wordt gebouwd.

- **Zekerheid:** HOOG voor de wettekst (bronpunten 1–5: art. 25a lid 5, 7, 9; art. 26 W-OB en W-UBESCH; art. 13 lid 2–4 en
  12 lid 3 W-UBESCH; BD-KOR-HERZ); MIDDEL voor "een afwijkende periode is een vastleggingsfout" en voor de meldingen per
  geraakt tijdvak (afgeleid); LAAG/`ONBEKEND` voor de overgang van het kasstelsel.
- **Instelling:** geen nieuwe instelling; de correctie is een handeling met reden. Keuze operator bij voorstel 3
  (blokkeren of waarschuwen bij een KOR-einde dat niet op een kwartaalbegin valt).
- **Benodigde wijzigingen (na besluit, niet gebouwd):**
  - **Data/schema:** correctierijen bij `btw_vlag_periode` met reden, briefdatum, uitvoerder en verwijzing naar de
    vervangen periode, alleen toevoegen; migratie in SQLite en MySQL volgens `docs/ONTWIKKELING.md` §7. Geen wijziging van
    migratie 023.
  - **Kern:** één functie die uit perioden plus correcties de geldende perioden bepaalt, gebruikt door het concept (K01,
    K02, V01), `kor_grens_status` en de achterstandsmelding (BTW-ACH-1), zodat desktop en cloud gelijk rekenen; de
    datumregels van voorstel 3; een herzieningsvoorstel bij een KOR-wissel met de grens van € 500 in `vaste_activa.rs`
    (art. 13 lid 4).
  - **App/opslag:** een correctiehandeling voor een periode (desktop, Tauri-commando), een eigen ingangsdatum bij aanzetten
    (lost F149 op), meldingen per geraakt vastgelegd tijdvak; in de cloud dezelfde route of een expliciete melding "alleen
    in de Windows-app" (zoals nu `bewaarBtwVlaggen`).
  - **UI/tekst:** de tekst van V01 ("Een gecontroleerd correctiepad ... bestaat nog niet") en de uitleg bij *KOR intern
    beëindigen* bijwerken; Nederlands (I10).
  - **Documenten:** `VOORTGANG.md` F149 en F151 (blijven `REPORTED` tot gebouwd), `ROUTE-1.0.md` V019, T4-KASSTELSEL
    (grondslag gevonden), het commentaar in `crates/boekhoud-core/src/peilmoment.rs` ("grondslag ONBEKEND").
- **Status:** VOORSTEL, besluit operator nodig.

<a id="bwt-1"></a>
### 24.3 BWT-1 — Wanneer begint de bewaartermijn per soort gegeven (D-AUDIT-21, OP-A11)

- **Vraag:** voor welk gegeven begint de fiscale bewaartermijn wanneer, en hoe lang duurt zij? Nodig voor het archief van
  D-AUDIT-11 (`docs/AUDIT-TRAIL-FUNCTIONEEL-ONTWERP.md` §10.5).

**Wat de bronnen zeggen (letterlijk).**

- W-AWR art. 52 lid 4: *"Voorzover bij of krachtens de belastingwet niet anders is bepaald, zijn administratieplichtigen
  verplicht de in de voorgaande leden bedoelde gegevensdragers gedurende zeven jaar te bewaren."* Lid 3: *"Tot de
  administratie behoort hetgeen ingevolge andere belastingwetten wordt bijgehouden, aangetekend of opgemaakt."* De wet zegt
  niet wanneer de zeven jaar beginnen.
- W-BW2 art. 10 lid 3: *"Het bestuur is verplicht de in de leden 1 en 2 bedoelde boeken, bescheiden en andere
  gegevensdragers gedurende zeven jaren te bewaren."* W-BW3 art. 15i lid 2 verklaart dat van overeenkomstige toepassing op
  *"Een ieder die een bedrijf of zelfstandig een beroep uitoefent"*. W-BW2 art. 24 lid 1: *"De boeken, bescheiden en andere
  gegevensdragers van een ontbonden rechtspersoon moeten worden bewaard gedurende zeven jaren nadat de rechtspersoon heeft
  opgehouden te bestaan."*
- BD-BEWAAR (en in dezelfde woorden BD-AL040 §1.2): *"Voor het bepalen van de start van de bewaartermijn gebruikt u de
  actuele waarde van een gegeven. Zolang gegevens actueel blijven, horen zij bij de administratie. Vervalt de
  actualiteitswaarde? Dan begint de bewaartermijn."* Voorbeeld BD-BEWAAR: een leasecontract van 4 jaar, *"Pas na deze
  periode begint de bewaartermijn van 7 jaar."* (BD-AL040: een huurcontract van 5 jaar). BD-BEWAAR noemt als
  basisgegevens (7 jaar): het grootboek, de debiteuren- en crediteurenadministratie, de voorraadadministratie, de in- en
  verkoopadministratie, de loonadministratie en gegevens die van belang zijn voor de belastingheffing van derden;
  *"Andere gegevens: 7 jaar, of korter als u hierover met ons afspraken maakt"*.
- BD-AL040 §2.1.1 (stamgegevens): *"Wij controleren achteraf. En voor ons is ook de vroegere stand van zaken van belang.
  Deze moet u dus ook bewaren."*
- W-OB art. 34a (onroerende zaken): *"gedurende negen jaren, volgende op het jaar waarin hij het goed is gaan gebruiken, te
  bewaren"*. BD-BEWAAR noemt *"Gegevens onroerende zaken: 10 jaar"*; dat komt op hetzelfde neer (het jaar van
  ingebruikname plus de negen jaren erna). W-UBESCH art. 31 lid 6: de aantekeningen worden bewaard *"gedurende de termijn,
  bedoeld in artikel 52, vierde lid, van de Algemene wet inzake rijksbelastingen en in artikel 34a van de wet"*.
- OSS: W-OB art. 28sj lid 2 (Unieregeling) en art. 28rl lid 2 (niet-Unieregeling): *"De boekhouding wordt bewaard gedurende
  tien jaar na afloop van het jaar waarin de handeling is verricht."*; art. 28tn lid 2 (invoerregeling) en art. 34 lid 7
  (faciliterende elektronische interface) met dezelfde termijn ("tien jaren").
- Loon: BD-HLH26 §3.5.2: *"Iedere ondernemer moet de basisgegevens van de administratie 7 jaar bewaren (fiscale
  bewaarplicht). Dit geldt dus ook voor de loonadministratie."* en *"Ook als u stopt met ondernemen of geen werknemers meer
  hebt, moet u de gegevens de volledige bewaartermijn bewaren."* Afwijkend: *"De volgende gegevens moet u ten minste 5
  kalenderjaren na het einde van de dienstbetrekking bewaren"* (loonbelastingverklaringen en de modelopgaven, ook vervangen
  exemplaren; kopieën van het identiteitsbewijs; kopieën van beschikkingen of verklaringen van de werknemer). §2.3.4:
  *"ten minste 5 kalenderjaren na het kalenderjaar waarin de dienstbetrekking eindigt"*. De twee formuleringen in één
  handboek verschillen; de tweede is de langere en dus de behoudende.

**Voorstel per soort gegeven** (startmoment = het moment waarop de actualiteitswaarde vervalt; de termijn loopt behoudend
tot en met 31 december van het laatste jaar):

| Gegeven | Startmoment (verval actualiteitswaarde) | Termijn | Grondslag | Zekerheid |
|---|---|---|---|---|
| Journaalposten en grootboek (ook memoriaal, kas, bank) | Einde van het boekjaar van de boeking, niet vóór de afsluiting van dat boekjaar; een boeking die een nog openstaande post of een actief draagt, volgt dat gegeven (zie hieronder) | 7 jaar | W-AWR 52 lid 4; W-BW2 10 lid 3 en W-BW3 15i; BD-BEWAAR (basisgegevens) | Termijn HOOG; startmoment MIDDEL (afgeleid: de bronnen geven geen regel voor boekingen) |
| Verkoop- en inkoopfacturen, creditnota's, bonnen en hun scans (§17) | Einde van het boekjaar waarin de factuur volledig is afgewikkeld (betaald, verrekend of als oninbaar vastgelegd, WP4b-5) | 7 jaar; 10 jaar na afloop van het jaar van de handeling als de factuur onder OSS of de invoerregeling valt | W-AWR 52 lid 4; W-UBESCH 31 lid 6; W-OB 28sj, 28rl, 28tn | Termijn HOOG; startmoment MIDDEL |
| Btw-aangiften, momentopnamen, suppleties, opgaaf ICP | Einde van het kalenderjaar van het tijdvak, of later: einde van het jaar van de laatste suppletie of correctie op dat tijdvak | 7 jaar | W-AWR 52 lid 4 | Termijn HOOG; startmoment MIDDEL (de naheffingstermijn van vijf jaar na het einde van het kalenderjaar, AWR 20 lid 3 en BTW-ACH-1, valt daarbinnen) |
| OSS-administratie (meldingen en onderliggende handelingen) | Afloop van het jaar waarin de handeling is verricht (de wet legt het begin vast) | 10 jaar | W-OB 28sj lid 2, 28rl lid 2, 28tn lid 2 | HOOG |
| Stamgegevens: relaties, adressen, btw-id, IBAN, artikelen, prijzen, btw-codes | Per versie (was/wordt): het latere van (a) het einde van de geldigheid van die versie en (b) het startmoment van de laatste boeking of factuur die naar die versie verwijst | 7 jaar | BD-AL040 §2.1.1; W-AWR 52 lid 4 | Plicht om de vroegere stand te bewaren HOOG; startmoment MIDDEL |
| Contracten (huur, lease, leningen, abonnementen) | Einde van het contract (letterlijk het voorbeeld van BD-BEWAAR en BD-AL040) | 7 jaar | BD-BEWAAR; BD-AL040 §1.2 | HOOG |
| Vaste activa, roerend (met afschrijving en btw-herziening) | Het latere van: einde van het boekjaar van afstoten of volledig afschrijven, en einde van de herzieningstermijn (vier boekjaren na het jaar van ingebruikname, W-UBESCH 13 lid 3) | 7 jaar | W-AWR 52 lid 4; W-UBESCH 13 | Termijn HOOG; startmoment MIDDEL |
| Vaste activa, onroerend (met herziening) | Het latere van: (a) de termijn van W-OB 34a (negen jaren volgend op het jaar van ingebruikname) en (b) zeven jaar na het latere van het einde van het boekjaar van afstoten en het einde van de herzieningstermijn (negen boekjaren, W-UBESCH 13 lid 2) | Het maximum van (a) en (b) | W-OB 34a; W-AWR 52 lid 4; W-UBESCH 13 lid 2 | 34a HOOG; dat beide naast elkaar gelden MIDDEL (art. 52 lid 4 "voorzover ... niet anders is bepaald"; behoudend het maximum) |
| Loonadministratie: loonstroken, loonaangiften, loonjournaalposten | Einde van het kalenderjaar waarop de loongegevens betrekking hebben, of later: einde van het jaar van de laatste correctie | 7 jaar | BD-HLH26 §3.5.2; W-AWR 52 lid 4 | Termijn HOOG; startmoment MIDDEL |
| Loon: verklaringen en modelopgaven loonheffingen, kopie identiteitsbewijs, beschikkingen van de werknemer | Einde van het kalenderjaar waarin de dienstbetrekking eindigt | Ten minste 5 kalenderjaren daarna; de overige basisgegevens van die werknemer (contract, stamgegevens) 7 jaar na hetzelfde moment | BD-HLH26 §2.3.4 en §3.5.2 | HOOG voor de Belastingdienst; de grondslag in de loonbelastingregelgeving is niet nagelezen (`ONBEKEND`); andere wetten (AVG, pensioen, arbeidsrecht) zijn **niet** onderzocht |
| Auditlog (handelingen op gegevens) | Volgt het onderliggende gegeven: een auditregel heeft geen eigen actualiteitswaarde, zij is het controlespoor (BWP-1) van dat gegeven. Een regel die meerdere gegevens raakt, volgt het laatste | Die van het gegeven | BD-AL040 §2.1.2; besluit D-AUDIT-11 | MIDDEL (afgeleid) |
| Auditlog zonder fiscaal gegeven (aanmelden, beveiliging, rechten, export) | Niet fiscaal geregeld | `ONBEKEND` (fiscaal geen termijn gevonden; de AVG-termijn is niet onderzocht) | — | `ONBEKEND` |
| De administratie als geheel bij beëindiging | Ontbonden rechtspersoon: het moment waarop zij heeft opgehouden te bestaan; wie stopt met ondernemen: de termijnen hierboven lopen door (BD-HLH26) | 7 jaar (rechtspersoon) | W-BW2 24 lid 1; BD-HLH26 §3.5.2 | HOOG |

**Gevolgen.**

- Voor het archief (auditontwerp §10.5): een regel gaat pas naar het archief als **alle** gegevens waarnaar zij verwijst
  hun termijn hebben uitgediend; zolang een gegeven actueel is (open post, actief in gebruik, lopend contract, werknemer
  in dienst), begint de termijn niet. Niets wordt verwijderd (D-AUDIT-11).
- Afspraken met de inspecteur over een kortere termijn (BD-BEWAAR, BD-HLH26) bouwt de app niet; de app houdt de wettelijke
  termijn aan.
- **Code die afwijkt (`REPORTED`, MEDIUM, niet gebouwd):** `crates/boekhoud-infra/src/uitvoer.rs` `bewaren_tot` (gebruikt
  bij *Administratie archiveren*) rekent voor alles zeven jaar na het latere van de archiveringsdatum en het einde van het
  jaar van de laatste boeking. Voor OSS-handelingen (tien jaar na afloop van het jaar van de handeling) en onroerende zaken
  (art. 34a) kan dat te kort zijn: een OSS-handeling in 2026 moet tot en met 2036 bewaard worden; bij archiveren in 2026
  geeft `bewaren_tot` een datum in 2033. De app verwijdert zelf niets, maar de getoonde einddatum kan de gebruiker tot te
  vroeg vernietigen brengen.
- Inconsistentie in dit document (INFORMATIONAL, niet gewijzigd): §17 punt 1 noemt "tien jaar voor onroerende zaken"; dat
  volgt BD-BEWAAR, de wet zegt negen jaren volgend op het jaar van ingebruikname (art. 34a). Beide komen op hetzelfde neer.
- **Instelling:** geen. **Benodigde wijzigingen (na besluit):** een kernfunctie die per gegeven de einddatum bepaalt volgens
  de tabel hierboven (termijnen in `data/belasting/` met `geldig_van`, bron en status, niet in de code); `bewaren_tot` op
  die functie laten rusten; het archief van AU5 (auditontwerp §12) pas bouwen na dit besluit.
- **Status:** VOORSTEL, besluit operator nodig (startmomenten MIDDEL; termijnen HOOG).

### 24.4 Beslispunten voor de operator

| Nr | Vraag | Advies |
|---|---|---|
| V019-1 | Correctie van een KOR- of kasstelselperiode toestaan met verplichte reden, briefdatum en was/wordt, zonder vastgelegde aangiften te wijzigen, met een melding per geraakt vastgelegd tijdvak (suppletieroute)? | Ja (§24.2 voorstel 2 en 4) |
| V019-2 | Een KOR-einde dat niet op de eerste dag van een kalenderkwartaal valt: blokkeren (wet, art. 25a lid 7) of waarschuwen (webtekst BD-KOR-AF; de brief beslist)? | Waarschuwen en de datum uit de brief vragen |
| V019-3 | Na een gemelde grensoverschrijding de KOR-periode per die datum laten beëindigen met één bevestiging, en een nieuwe KOR in de rest van het jaar en het jaar erna blokkeren? | Ja |
| V019-4 | Een herzieningsvoorstel per vast activum bij KOR-begin of -einde (art. 13 lid 4, € 500) bouwen, met de melding "vraag zelf een aangifte aan" onder de KOR? | Ja, na V019-1 |
| V019-5 | Kasstelsel-overgang: V01 laten blokkeren tot de overgang is onderzocht (vooroverleg of Kennisgroep)? | Ja, geen wijziging |
| BWT-1 | De tabel van §24.3 vaststellen als regel voor het archief en voor `bewaren_tot` (startmoment = verval actualiteitswaarde, maximum bij samenloop)? | Ja |
| BWT-2 | `bewaren_tot` bij archiveren aanpassen voor OSS (10 jaar) en art. 34a? | Ja |
| BWT-3 | De bewaartermijn van niet-fiscale auditregels en van personeelsgegevens buiten de loonheffingen (AVG) apart laten onderzoeken? | Ja, als aparte taak |

## 25. Btw-aangifte over 2020–2023: bevestiging, weigering of alleen suppletie (BTW-HIST-1, onderzoek 05-11-2026)

<a id="btw-hist-1"></a>
### BTW-HIST-1 — Hoe gaat de app om met een btw-aangifte over 2020–2023?

**Opdracht.** De operator droeg op 05-11-2026 op: "Doe research wat hier het beste is om te doen en beslis dat". Het
besluit zelf staat in [`BESLUITEN.md`](BESLUITEN.md) §88 (BTW-HIST-1); deze paragraaf is het onderzoek erachter en
sluit F3891 (`VOORTGANG.md`: het besluit had geen herleidbare bron).

- **Vraag:** mag de app een btw-aangifte over een tijdvak in 2020–2023 opstellen, exporteren en als zelf ingediend
  vastleggen, en zo ja onder welke voorwaarde? Vergeleken zijn vier varianten: (A) geen aangifte voor die jaren (het
  eerdere besluit R3-6 en OA-03), (B) vrij, zonder bevestiging, (C) alleen een suppletie, (D) aangifte na een
  uitdrukkelijke bevestiging van de bekende risico's van die jaren (BTW-HIST-1 zoals in de pull request).
- **Bevindingen uit de bronnen.**
  1. *Termijn.* AWR art. 20 lid 3 (`https://wetten.overheid.nl/BWBR0002320/2026-01-01`, gelezen 05-11-2026): "De
     bevoegdheid tot naheffing vervalt door verloop van vijf jaren na het einde van het kalenderjaar waarin de
     belastingschuld is ontstaan of de teruggaaf is verleend." Op 05-11-2026 valt 2021 dus nog binnen de termijn (tot en
     met 31-12-2026), 2022 en 2023 ook; 2020 niet meer. Art. 16 lid 3 (navordering) geldt voor aanslagbelastingen, niet
     voor de btw als afdrachtbelasting; art. 10a AWR (mededelingsplicht eigener beweging) laat het uiterste tijdstip aan
     een AMvB over. HOOG.
  2. *Correctie.* BD-CORR (gelezen 05-11-2026): "U kunt correcties indienen tot en met 5 jaar na het jaar waarop de
     correctie betrekking heeft", en "Verzend het correctieformulier dan zo snel mogelijk, maar in elk geval binnen
     8 weken nadat u de fout ontdekte" (boven € 1.000). Dit sluit aan op SUP-01 en BTW-ACH-1. HOOG.
  3. *Rubrieken per jaar.* De *Toelichting bij de aangifte omzetbelasting* 2020–2023 is gelezen (Web Archive, met
     SHA-256 per jaar in `docs/btw-verificatie/2020-2025/RUBRIEKEN-2020.md` t/m `RUBRIEKEN-2023.md`): dezelfde 13
     rubrieken als 2026. Twee inhoudelijke verschillen blijven buiten wat de app kan nagaan: OSS vanaf 1 juli 2021
     (Toelichting 2021 p. 9 en p. 13) en tabel I per 2023, 2024 en 2025 (OA-06). HOOG voor de koppen; de regelnaam van
     5a is in die jaren niet letterlijk te lezen (de Toelichting licht 5a niet apart toe, `CONCLUSIE.md` §4). LAAG voor
     de naam van 5a.
  4. *Vergelijkbare software.* AFAS Profit: "Je kunt de suppletieaangiften btw van perioden vanaf 2014 handmatig of
     elektronisch verzenden" (`https://help.afas.nl/help/NL/SE/Fin_VatIct_VatSup_Period.htm`, gelezen 05-11-2026), en een
     suppletie hoort bij een eerder ingediende periodeaangifte. Een helptekst van Moneybird, e-Boekhouden of SnelStart
     over aangiften voor oude jaren is in dit onderzoek **niet** gevonden (`ONBEKEND`); daaruit volgt niets.
- **Afweging.**
  - (A) *Geen aangifte* laat de gebruiker binnen de wettelijke correctietermijn (2021–2023) zonder route om een zelf
    ingediende aangifte vast te leggen; zonder vastgelegde aangifte kan ook geen latere suppletie aansluiten (P15,
    SUP-08). Verworpen.
  - (B) *Vrij* zou de twee bekende risico's stil laten (G3): de app rekent met de 2026-indeling en kent OSS en de
    wijzigingen van tabel I niet. Verworpen.
  - (C) *Alleen suppletie* veronderstelt een vastgelegde oorspronkelijke aangifte; die kan in (C) niet ontstaan, en de
    suppletie zelf begon in de app bij `EERSTE_SUPPLETIEJAAR` = 2024 (R3-6); sinds 7-11-2026 (JAAR-2) geldt de
    wettelijke vijfjaarstermijn. Verworpen.
  - (D) *Na bevestiging* geeft een route binnen de termijn, maakt de twee risico's zichtbaar en legt de tekstversie vast
    in de momentopname en de auditregel. I7 en I9 blijven onverkort; de bevestiging vervangt geen controle. Gekozen.
- **Besluit.** BTW-HIST-1 blijft zoals vastgelegd (variant D). Twee uitwerkingen, geen nieuwe fiscale regel:
  1. De aangiftepagina biedt tijdvakken aan van het lopende jaar en de **vijf** kalenderjaren daarvoor
     (`BTW_NAHEFFINGSTERMIJN_JAREN` in `packages/contracts`, gelijk aan `NAHEFFINGSTERMIJN_JAREN` in de app; een test
     bewaakt dat). In 2026 is dat 2021–2026; 2020 valt erbuiten. De kern weigert 2020 niet (zij kent de datum van
     vandaag niet); de grens is een keuze van de pagina, net als bij BTW-ACH-1.
  2. Een tijdvak krijgt alleen een melding "aangifte niet vastgelegd" als de **handmatige vastlegging**
     beschikbaar is, dat wil zeggen vanaf het oudste jaar van de vijfjaarstermijn. De oude voorwaarde "elke
     rubriek van de rubriekenlijst is `geverifieerd`" is niet meer nodig: de handmatige route is een route, ook
     als het gewone concept door R03 of een rubriek wordt geblokkeerd. Sinds 7-11-2026 is de tabel van 2020-2026
     volledig geverifieerd; de meldingsroute volgt de vijfjaarstermijn (JAAR-2).
- **Rubriek 5a (besluit van de operator 05-11-2026: "Te-valideren + onderzoek").** **Tot 7-11-2026 gold:** de vier
  rijen 5a van 2020–2023 in `data/belasting/btw-aangifte-rubrieken.csv` stonden op `te-valideren` (D8). Onderzoek op
  05-11-2026: de Toelichting van die jaren licht 5a niet apart toe (`CONCLUSIE.md` §4); de archiefkopieën op
  `web.archive.org` waren vanuit deze omgeving niet bereikbaar (verbinding verbroken, `curl` fout 35 en een
  geweigerde fetch), dus de PDF's zijn niet opnieuw gelezen; een zoekopdracht vond geen officiële bron met de
  regelnaam van 5a voor 2021 (alleen een uitlegpagina van een bank over het huidige formulier, geen bron).
  Uitkomst toen: **niet letterlijk te verifiëren; de rijen bleven `te-valideren`**. Mogelijke bron voor later: het
  aangifteformulier zelf (Mijn Belastingdienst Zakelijk) of de Nederlandse Taxonomie van die jaren.
  **Correctie 7-11-2026 (JAAR-1 en JAAR-3):** de regelnaam is alsnog letterlijk gevonden in de officiële
  *Toelichting bij de Suppletie btw* (januari 2025, p. 2-3): **5a Verschuldigde btw (rubrieken 1 t/m 4)**. De
  voorbeelden staan op p. 3; de toelichting zegt op p. 2 dat het formulier dezelfde rubrieknamen als de
  btw-aangifte gebruikt. Zie `docs/btw-verificatie/2020-2025/RUBRIEK-5A-2020-2025.md`. De operator heeft dit op
  7-11-2026 als voldoende bron geaccepteerd (JAAR-3); de zes rijen 5a van 2020-2025 staan daarom op `geverifieerd`.
- **Gevolg voor de gebruiker (stand 5-11-2026).** Met bevestiging verdween R08, maar R04 ("Rubriek niet geverifieerd:
  5a (te-valideren)") bleef blokkeren. Een zelf ingediende aangifte met posten kon wel worden vastgelegd (het
  vastleggen houdt een blokkade bewust niet tegen); een nihilaangifte over 2020–2023 niet. Export kon.
  **Stand 7-11-2026:** 5a is geverifieerd, dus R04 blokkeert daar niet meer op. R03 kan nog blokkeren zolang een
  gebruikt btw-code `te-valideren` is. Een nihilaangifte over 2020-2023 kan nu ook worden vastgelegd.
- **Zekerheid:** HOOG (termijn en correctie, letterlijk); MIDDEL (de keuze voor D: afgeleid uit de termijn en de bekende
  risico's); **HOOG voor de letterlijke naam van 5a in de suppletie-toelichting, MIDDEL voor de jaaroverschrijdende
  gelijkheid met de btw-aangifte van 2020-2024** (JAAR-3).
- **Instelling:** nee.
- **Wijzigingen:** `apps/web/src/paginas/BtwAangiftePagina.tsx` (jarenbereik), `packages/contracts`
  (`BTW_EERSTE_JAAR_ZONDER_BEVESTIGING`, `BTW_NAHEFFINGSTERMIJN_JAREN`), `crates/boekhoud-app/src/koppeling_rapportage.rs`
  (`heeft_vastlegroute`), de auditregel `btw_aangifte_vastgelegd` (tekstversie in `reden`), de rubriekentabel (5a),
  tests in `boekhoud-core`, `boekhoud-app` en de webclient.
- **Status:** BESLOTEN door Claude op onderzoek, in opdracht van de operator (05-11-2026). De operator kan het
  overrulen (§6.1 punt 5 van `CLAUDE.md`).

**Aanvulling 07-11-2026 (hercontrole van PR #663, punt N7; geen wijziging van het besluit).** Randgeval bij de termijn
van bevinding 1: AWR art. 20 lid 3 rekent de vijf jaar vanaf het einde van het kalenderjaar *"waarin de
belastingschuld is ontstaan of de teruggaaf is verleend"* (`https://wetten.overheid.nl/BWBR0002320/2026-01-01`; de
wettekst is hier overgenomen zoals op 05-11-2026 gelezen, op 07-11-2026 niet opnieuw opgehaald: de verbinding met
wetten.overheid.nl gaf een protocolfout). Een teruggaaf die in 2021 is verleend over het 4e kwartaal van 2020 valt
daardoor tot en met 31-12-2026 nog binnen de naheffingstermijn, ook al ligt het tijdvak zelf in 2020. Dat is een
termijn voor de **bevoegdheid van de Belastingdienst**; de termijn waarbinnen de ondernemer zelf een correctie kan
indienen telt vanaf het jaar waarop de correctie betrekking heeft (BD-CORR, bevinding 2: voor 2020 tot en met
31-12-2025). Gevolg voor de app: **niets.** Het jarenbereik van de aangiftepagina blijft het lopende jaar plus vijf
jaar (in 2026: 2021–2026), gebaseerd op het ontstaan van de belastingschuld; de datum waarop een teruggaaf is verleend
kent de app niet. Een gebruiker die zo'n teruggaaf in 2020 heeft ontvangen, kan het tijdvak niet meer kiezen. Wie dit
wil ondervangen, kan een besluit nemen om het bereik per tijdvak te laten afhangen van de datum van de teruggaaf; dat
is nu niet gebouwd en niet nodig voor de gekozen route (`ONBEKEND` hoe vaak dit voorkomt). Zekerheid: HOOG voor de
wettekst, MIDDEL voor de afweging dat de app niets hoeft te doen.

## 29. Vpb-verliesverrekening en werkkostenregeling (VPB-WKR-1 t/m VPB-WKR-4, onderzoek 08-11-2026)

Onderzoek op verzoek van de operator (wachtrij 11 en de werkkostenregeling, `docs/BESLUITEN.md` §171). Alle
bedragen en percentages hieronder staan met bron en zekerheid in `data/belasting/winst-parameters.csv`
(regeling `vpb` en `wkr`) met status **`te-valideren`**: de bronnen zijn gelezen via wetten.overheid.nl
(samenvatting van de pagina, niet regel voor regel) en via secondaire bronnen; **geen enkele rij is letterlijk
tegen de geconsolideerde wettekst gecontroleerd**. Zie ook het ontwerp `docs/VPB-WKR-FUNCTIONEEL-ONTWERP.md`.

<a id="vpb-wkr-1"></a>
### VPB-WKR-1 — Verliesverrekening (art. 20 Wet Vpb 1969)

- **Vraag:** welke termijnen en grenzen gelden, en welke keuzes laat de wet open?
- **Besluit:** terugwaarts **één jaar**; voorwaarts **zonder tijdsgrens** (verliezen uit boekjaren die beginnen op of na
  1-1-2022, en oudere verliezen die op 31-12-2021 nog verrekenbaar waren; verliezen van vóór 1-1-2013 zijn vervallen);
  per jaar volledig verrekenbaar tot **€ 1.000.000** van de belastbare winst, daarboven tot **50%** van het meerdere. De
  beperking geldt ook voor terugwenteling en wordt gedeeld met wat dat jaar al voorwaarts verrekende.
  **Aannames (MIDDEL, niet in de wettekst gelezen):** oudste verlies eerst; terugwenteling is een keuze per verliesjaar;
  de kern toetst **niet** de bijzondere beperkingen (art. 20a, wijziging van het belang) en geen liquidatieverliezen. Een
  jaar zonder parameters (vóór 2022) is `ONBEKEND`, geen nul.
- **Zekerheid:** MIDDEL (Stb. 2021, 257 met nota van toelichting en vakbronnen); de volgorde LAAG.
- **Bronnen:** https://zoek.officielebekendmakingen.nl/stb-2021-257.html ; https://wetten.overheid.nl/BWBR0002672
  (Hoofdstuk IV, art. 20-21a; inhoud niet letterlijk gelezen); Kamerstukken 35572.
- **Instelling:** nee (keuze terugwenteling per jaar in de invoer).
- **Status:** besloten door de regisseur als voorlopige stand; `te-valideren` tot een letterlijke controle.

<a id="vpb-wkr-2"></a>
### VPB-WKR-2 — Aangifteopbouw en voorlopige aanslag

- **Besluit:** de opbouw bevat alleen wat de kern berekent (commercieel resultaat, fiscale winst R7, belastbaar bedrag
  vóór en na verliesverrekening, Vpb vóór en na, voorlopige aanslagen, saldo). De regels dragen **eigen sleutels
  `VB01`…`VB12`**; de officiële rubrieken en codes van de aangifte zijn **`ONBEKEND`** en bewust niet overgenomen. Alles
  wat de kern niet berekent staat als "zelf invullen". Een voorlopige aanslag wordt alleen **vastgelegd** (kenmerk,
  dagtekening, opgelegd, betaald) en afgezet tegen de berekende Vpb; de app betaalt niets en verzendt niets (I7).
  Indienen hoort bij de Digipoort-route.
- **Zekerheid:** HOOG voor de rekenregels uit RA-39/RA-46 (tarief 19% tot € 200.000, 25,8% daarboven); `ONBEKEND` voor de
  officiële rubriekcodes.
- **Status:** besloten door de regisseur.

<a id="vpb-wkr-3"></a>
### VPB-WKR-3 — Werkkostenregeling: vrije ruimte en eindheffing (art. 31a Wet LB 1964)

- **Besluit:** vrije ruimte per jaar over de fiscale loonsom: **2024: 1,92%**, **2025 en 2026: 2%**, **vanaf 2027: 2,16%**
  over de eerste **€ 400.000**, daarboven **1,18%**; over het meerdere (aanspraak op de vrije ruimte min de vrije
  ruimte) **80% eindheffing** (art. 31a lid 2) ten laste van de werkgever. Gerichte vrijstellingen, nihilwaarderingen en
  verloonde posten tellen niet mee voor de vrije ruimte. De **keuze** welke vergoeding onder welke vrijstelling valt is
  van de gebruiker; de kern bevat **geen catalogus** van vrijstellingen (die zou verzonnen zijn). Jaren vóór 2024 zijn
  `ONBEKEND` (geen rij). Het Belastingplan 2027 wil de aparte vrijstelling voor korting op eigen producten laten
  vervallen (voorstel, nog geen wet); de kern kent die vrijstelling niet.
  **Controle van de opdracht:** 80% is bevestigd (art. 31a lid 2); het percentage 1,92% geldt voor 2024, niet voor 2025/2026.
- **Zekerheid:** MIDDEL (samenvatting van wetten.overheid.nl toestand 2026-01-01; Jongbloed databank; MKB Servicedesk; 2027
  uit secondaire bronnen, het Staatsblad zelf is niet gelezen).
- **Bronnen:** https://wetten.overheid.nl/BWBR0002471 (art. 31, 31a, 32);
  https://www.jongbloed-fiscaaljuristen.nl/databank/loonbelasting/werkkostenregeling/ ;
  https://www.mkbservicedesk.nl/personeel/verzuim-reintegratie/zo-werkt-de-werkkostenregeling-wkr ;
  https://www.aaff.nl/node/8691 (Belastingplan 2027).
- **Status:** besloten door de regisseur als voorlopige stand; `te-valideren`.

<a id="vpb-wkr-4"></a>
### VPB-WKR-4 — Concernregeling en conceptboeking

- **Besluit:** de concernregeling (art. **32** Wet LB 1964, niet 31a) is een **optie**: de gebruiker vult de loonsom en de
  toegerekende posten van de andere leden in; de kern berekent de vrije ruimte over de **gezamenlijke** loonsom (de
  eerste schijf telt dus maar één keer) en toont de eindheffing met en zonder concern. De concernregeling is **niet
  altijd voordeliger**. De heffing is verschuldigd door de inhoudingsplichtige met de hoogste loonsom; daarom maakt de app
  bij een concern **geen** conceptboeking. De voorwaarden (onder meer 95% belang gedurende het hele jaar) toetst de kern
  niet. Zonder concern kan de eindheffing na een expliciete bevestiging een **memoriaalconcept** worden (debet een
  kostenrekening die de gebruiker kiest, credit 2200 Loonbelasting te betalen of een eigen keuze), nooit een boeking (I6).
- **Koppeling met de verloning:** de loonsom komt desgewenst uit een andere module via de trait
  `boekhoud_core::wkr::FiscaleLoonsomBron`; de WKR hangt niet van de code van de verloning af.
- **Zekerheid:** MIDDEL. **Status:** besloten door de regisseur.

<a id="vpb-wkr-1-correctie"></a>
### Correctie op VPB-WKR-1 (15-11-2026, onderzoek in de officiële wettekst)

VPB-WKR-1 hierboven blijft staan als vastgelegde stand van 08-11-2026; deze correctie vervangt drie onderdelen ervan
(CLAUDE.md §0.7 D4):

- **Terugwenteling is geen keuze.** Art. 20 lid 2 (BWBR0002672, toestand 2026-01-01, officiële BWB-XML van
  `repository.officiele-overheidspublicaties.nl`, gelezen 15-11-2026): *"Een verlies wordt verrekend met de belastbare
  winsten [...] van het voorafgaande jaar en de volgende jaren, mits het verlies door de inspecteur is vastgesteld bij
  voor bezwaar vatbare beschikking."* De zin "terugwenteling is een keuze per verliesjaar" vervalt; de kern wentelt
  altijd terug en de schakelaar in invoer en scherm is weg (de kolom `terugwaarts` van migratie 265 blijft staan en
  wordt altijd 1).
- **"Toetst niet art. 20a" vervalt:** zie VPB-20A hieronder. Ook de liquidatieverliezen worden nu verwerkt.
- **Bron.** Niet "Stb. 2021, 257" als bron van de regel: dat is het inwerkingtredingsbesluit. De regel staat in
  **BWBR0002672 art. 20 lid 2, toestand 2026-01-01** (artikelversie met `inwerking="2022-01-01"`, `bron="Stb.2020-540"`),
  ingevoerd door het **Belastingplan 2021 (Stb. 2020, 540), artikel XXVI, onderdeel Ab** ("In artikel 20, tweede lid,
  wordt «de zes volgende jaren» vervangen door «de volgende jaren». Voorts wordt aan dat lid een zin toegevoegd [...]
  € 1.000.000 vermeerderd met 50% [...]"), in werking per 1-1-2022 bij **Stb. 2021, 257** (dat besluit noemt
  "artikel XXVI, onderdelen Aa, Ab en Ba tot en met Bc, artikel XXVID en artikel XXXVII, onderdeel B"). De opdracht van
  15-11-2026 noemde "Belastingplan 2021 art. XXXVII onderdeel B": dat onderdeel wijzigt de tarieftabel van de Wet
  bedrijfsleven 2019 en **niet** art. 20 Wet Vpb (letterlijk gelezen in Stb. 2020, 540). De bron in
  `winst-parameters.csv` is daarom naar art. XXVI onderdeel Ab gezet.
- **Zekerheid:** HOOG (letterlijk in de officiële wettekst). De drie rijen `verlies_volledig_verrekenbaar_tot`,
  `verlies_verrekenbaar_percentage_boven_grens` en `verlies_terugwaarts_jaren` zijn nu `geverifieerd`.

<a id="vpb-v1"></a>
### VPB-V1 — Rechten van de Vpb-voorbereiding en de WKR

- **Vraag:** welke rechten vragen lezen, invoer en het WKR-eindheffingsconcept?
- **Besluit:** lezen en exporteren *Rapportage* L; invoer *Jaarrekening* S met een auditregel; het eindheffingsconcept
  *Rapportage* L en *Boekhouding — Boeken* S, **niet** *Jaarrekening* S. Reden: het concept is een memoriaalconcept,
  gelijk aan het voorstel *last Vpb* van RA-46 (dat vraagt dezelfde twee rechten), en wordt pas door een mens in het
  memoriaal geboekt (I6). Een rol met *Boeken* S maar zonder *Jaarrekening* S kan het concept zetten maar de WKR-invoer
  niet wijzigen; het bedrag moet gelijk zijn aan de opnieuw berekende eindheffing. Loonsom uit de verloning:
  *Salaris — Verloning* L en *Jaarrekening* S.
- **Zekerheid:** n.v.t. (productbesluit). **Status:** besloten door Claude; de operator kan het overrulen.

<a id="vpb-v2"></a>
### VPB-V2 — Vaststelling, eerste jaar, last Vpb en catalogus

- **Besluit:** (1) alleen een bij beschikking vastgesteld verlies wordt verrekend (art. 20 lid 2, letterlijk); (2) de
  berekening begint bij het eerste jaar met boekingen of invoer, niet vóór 2022 (andere verliesregels, ONBEKEND); een
  ouder verlies wordt als beginverlies ingevoerd; (3) het memoriaalvoorstel *last Vpb* rekent met de Vpb over het
  belastbaar bedrag **ná** voorwaartse verliesverrekening volgens de aangifte van dat jaar (art. 22 rekent over het
  belastbaar bedrag), zonder de latere terugwenteling uit het volgende jaar (die hoort bij dat volgende jaar); is de
  verliesverrekening onvolledig of ONBEKEND, dan is er geen voorstel; (4) de catalogus van gerichte vrijstellingen en
  nihilwaarderingen in `data/belasting/wkr-vrijstellingen.csv`.
- **Catalogus (onderzoek 15-11-2026):** alle 19 rijen staan letterlijk in de opsommingen *"Welke gerichte vrijstellingen
  zijn er?"* (par. 22.1) en *"Welke nihilwaarderingen zijn er?"* (par. 22.2) van het **Handboek Loonheffingen 2026,
  versie oktober 2026** (`download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t62fd.pdf`).
  Correctie: *Extraterritoriale kosten* staat daar onder par. 22.1.6 (de rij noemde 19.4). Status `geverifieerd`,
  zekerheid HOOG. De opmerking over het Belastingplan 2027 (eigen producten) blijft uit een secundaire bron.
- **Zekerheid:** HOOG (wettekst, Handboek 2026). **Status:** besloten door Claude.

<a id="vpb-20a"></a>
### VPB-20A — Toets van art. 20a en het liquidatieverlies (art. 13d)

- **Bronnen (gelezen 15-11-2026):** BWBR0002672 toestand 2026-01-01 art. 20a (artikelversie sinds 1-1-2024,
  Stb. 2023, 498) en art. 13d (versie sinds 1-1-2025, Stb. 2024, 434; lid 2 in deze vorm sinds 1-1-2021, Stb. 2020,
  539, gecontroleerd in toestand 2021-01-01); Belastingdienst, *Belangenwijziging*
  (`belastingdienst.nl/.../vennootschapsbelasting/verrekenen_van_verliezen/belangenwijziging`, pagina zonder jaartal).
- **Besluit, per lid:**
  - lid 1: "in belangrijke mate" staat niet als getal in de wet; de Belastingdienst noemt "30% of meer" → parameter
    `belangwijziging_drempel` = 30, zekerheid MIDDEL, `te-valideren` (pagina zonder jaartal). Zonder percentage of
    drempel telt de wijziging behoudend mee en is de uitkomst onvolledig. De splitsing van het jaar volgt de wet
    letterlijk: winst vóór en na het tijdstip afzonderlijk; een negatieve uitkomst gaat naar het voorafgaande
    respectievelijk het volgende jaar; vervalt als de belastingplicht in dat jaar begon of eindigde. Oude verliezen
    gaan alleen af van de winst vóór het tijdstip; de som van de twee delen moet gelijk zijn aan de winst van het jaar;
  - lid 2: de delen uit erfrecht of huwelijksvermogensrecht en de uitbreiding door een houder van ten minste een derde
    worden van het percentage afgetrokken ("voorzover");
  - lid 3: niet bekend én niet meer dan gebruikelijk → geen beperking (beide vragen nodig);
  - lid 4 en 6: verlies uit een jaar dat aan de beleggingstoets voldoet blijft verrekenbaar als lid 4 onderdeel a en b
    bevestigd zijn, en alleen met de winst van een jaar dat zelf aan de beleggingstoets voldoet; onbeantwoord = niet;
  - lid 9: een verlies na de wijziging gaat niet terug naar winst vóór de wijziging, **tenzij** de werkzaamheden niet
    (nagenoeg geheel) zijn gestaakt **en** beide jaren aan de beleggingstoets voldoen (wettekst: "tenzij: a. [...] en b.
    [...]"). De pagina van de Belastingdienst zegt: verrekening is niet mogelijk "als beide situaties van toepassing
    zijn" (90% gestaakt **en** te veel beleggingen) — dat is ruimer dan de wettekst. De kern volgt de **behoudende**
    wettekst en meldt het verschil. **Zekerheid LAAG** op dit punt; de operator beslist (§6.1 punt 5);
  - niet getoetst (melding of zelf invullen): lid 7, 8, 10, 11 en 12 (vervangen door VPB-20A-VERVOLG).
  - art. 13d: liquidatieverlies = opgeofferd bedrag min liquidatie-uitkeringen (lid 5); niet hoger dan € 5.000.000
    tenzij aan lid 2 onderdeel a en b is voldaan (parameter `liquidatieverlies_drempel`, `geverifieerd`, HOOG); alleen
    als de vereffening is voltooid en aan lid 14 is voldaan; de correcties van lid 3 en 6 tot en met 15 berekent de
    kern niet (zelf invullen). Het in aanmerking genomen bedrag gaat af van de winst van het jaar (rubriek 13d).
- **Besluit operator 25-11-2026 (VPB-20A-LID9, `docs/BESLUITEN.md` §387):** lid 9 volgt de wettekst (BWBR0002672,
  toestand 2026), niet de ongedateerde pagina van de Belastingdienst. De huidige behoudende implementatie blijft; de
  melding over het verschil met de pagina blijft. De zekerheid LAAG op dit punt is daarmee een besluit van de operator
  (§6.1 punt 5), geen open vraag meer.
- **Wijzigingen:** migratie 375; `boekhoud_core::vpb` (`toets_20a`, `verreken`, `liquidatieverlies`, `vpb_aangifte`);
  opbouw VB15 t/m VB18; twee rijen in `winst-parameters.csv`.
- **Status:** besloten door Claude op onderzoek; de operator kan elk punt overrulen.

### VPB-20A-VERVOLG — Art. 20a lid 7 tot en met 12 en art. 13d lid 3 en 6 tot en met 15 (onderzoek 17-11-2026)

- **Bronnen (gelezen 17-11-2026):** BWBR0002672 toestand **2026-01-01** (BWB-XML van
  `repository.officiele-overheidspublicaties.nl`, `inwerkingtreding="2026-01-01"`), art. 20a lid 1 tot en met 12 en
  art. 13d lid 1 tot en met 19, letterlijk gelezen; Belastingdienst, *Belangenwijziging*
  (`belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/vennootschapsbelasting/verrekenen_van_verliezen/belangenwijziging`,
  opnieuw opgehaald 17-11-2026, tekst gelijk aan 15-11-2026, pagina zonder jaartal). Een pagina van de
  Belastingdienst over het liquidatieverlies is niet gevonden; wel de kennisgroepstandpunten KG:023:2022:5,
  KG:023:2023:3, KG:023:2024:8, KG:023:2024:9 en KG:023:2025:9 (`kennisgroepen.belastingdienst.nl`), die de wettekst
  toepassen maar geen getal toevoegen.
- **Besluit, per lid (art. 20a):**
  - **lid 7** (rekenbaar, HOOG): "wordt voor de toepassing van het vierde lid voor het oudste jaar gelezen het jaar
    waarvan het verlies ten tijde van de wijziging nog niet volledig is verrekend en de omvang van de werkzaamheden het
    grootst was". Invoer: keuzevakje + jaar. De kern toetst dat het jaar niet na de wijziging ligt en dat er bij de
    wijziging een openstaand verlies uit dat jaar is; anders geldt lid 4 niet (behoudend). De omvang van de
    werkzaamheden zelf is een feit dat de gebruiker beoordeelt.
  - **lid 8** (begripsbepaling, geen rekenregel): wat een belegging is (mede liquide middelen en onroerende zaken voor
    niet-verbonden lichamen; onderdeel b voor toevertrouwde gelden). Niet uit de boekhouding af te leiden zonder een
    verzonnen indeling; de vraag van de beleggingstoets noemt lid 8 en de gebruiker beantwoordt haar. De
    Belastingdienst noemt "meer dan 3 maanden voor meer dan 50%" (MIDDEL, niet in de wet; alleen als uitleg).
  - **lid 10** (beschikking op verzoek, HOOG): invoer van de beschikking op vraag a, c en d per wijziging en op vraag b
    en e per jaar (de beleggingstoets), met kenmerk. Een beschikking gaat vóór het eigen antwoord: a bepaalt of de
    wijziging in belangrijke mate is; c of lid 4 onderdeel a en b gelden (de vraag luidt "a of b"; de kern leest het
    antwoord als het oordeel over de voorwaarden van lid 4 samen, MIDDEL); d of de werkzaamheden zijn gestaakt (lid 9).
    Het verzoek zelf indienen bouwt de app niet (I7).
  - **lid 11** (op verzoek, rekenbaar, HOOG): als de aanhef van lid 4 geldt (het verliesjaar haalt de beleggingstoets)
    maar onderdeel a of b niet, gaat een oud verlies op verzoek alleen af van "winsten [...] voorzover [...] toe te
    rekenen aan werkzaamheden die reeds aanwezig waren direct voorafgaande aan de wijziging". Invoer: verzoek per
    wijziging en dat deel van de winst per jaar; zonder bedrag geen verrekening (behoudend).
  - **lid 12** (keuze, rekenbaar, HOOG): de herinvesteringsreserve en de verhoging van de boekwaarde tot ten hoogste de
    waarde in het economische verkeer horen "op het onmiddellijk [...] voorafgaande tijdstip": de kern telt het
    ingevulde bedrag bij de winst vóór het tijdstip (daar mogen de oude verliezen af). Het bedrag zelf bepaalt de
    gebruiker; alleen met een geldige splitsing.
  - **lid 9: niet gewijzigd** (besluit van de operator open). Verschil, met citaten: wettekst "vinden het eerste,
    tweede en derde lid overeenkomstige toepassing, **tenzij: a.** in de tussenliggende periode de werkzaamheden [...]
    niet zijn gestaakt, noch nagenoeg geheel zijn gestaakt, **en b.** gedurende ten minste negen maanden [...] de
    bezittingen [...] niet grotendeels bestaan uit beleggingen"; Belastingdienst: "Dan is verliesverrekening niet
    mogelijk met de winst van vóór de belangenwijziging **als beide situaties van toepassing zijn**: De werkzaamheden
    van de vennootschap zijn voor 90% of meer gestaakt. De bezittingen [...] bestaan in het winst- en verliesjaar meer
    dan 3 maanden voor meer dan 50% uit beleggingen." De wet beperkt dus al als één van beide uitzonderingsvoorwaarden
    ontbreekt; de Belastingdienst alleen als beide ongunstige situaties samen bestaan. De kern blijft bij de wettekst.
- **Besluit, per lid (art. 13d):** de kern kent de deelnemingsstructuur niet; elk lid is als bedrag ingevoerd dat de
  gebruiker uit de feiten vaststelt, en de kern past de rekenregel toe (zekerheid HOOG voor de regel, MIDDEL voor de
  volgorde, die de wet niet expliciet geeft):
  - lid 11 stelt het opgeofferde bedrag bij het einde van de fiscale eenheid; lid 9 en 10: niet hoger dan wat het
    verbonden lichaam opofferde; lid 12 en 13: het opgeofferde bedrag telt alleen boven de negatieve winst van de
    fiscale eenheid;
  - lid 6: de vrijgestelde voordelen worden bij de liquidatie-uitkeringen geteld ("worden ten minste gerekend");
  - lid 5: verlies = opgeofferd min uitkeringen;
  - lid 7: alleen boven de waardedaling, na aftrek van de waardestijging (tweede volzin); lid 8 en 15: alleen boven het
    eerdere liquidatie- of stakingsverlies;
  - lid 14: pas na voltooide vereffening; lid 2: niet boven € 5.000.000 tenzij onderdeel a en b; **lid 3:** alleen als
    het verlies boven die grens komt en niet al door lid 2 is beperkt ("vinden geen toepassing indien [...] ten hoogste
    € 5.000.000 bedraagt of reeds is beperkt door de toepassing van het tweede lid");
  - lid 4 is een begripsbepaling (kwalificerend belang, beantwoord via lid 2); lid 16 en 17 zijn beschikkingen op
    verzoek; lid 18 en 19 gaan over fondsen voor gemene rekening: buiten deze indicatie, gemeld.
- **Wijzigingen:** migratie 635 (beide dialecten; op de tak 530 en daarna 623); `boekhoud_core::vpb`; infra en app (contracten,
  auditvelden; de belangwijziging krijgt een eigen auditregel op `vpb_belangwijziging`); scherm met inklapbare groepen
  (Stitch vpb-04).
- **Status:** besloten door Claude op onderzoek; de operator kan elk punt overrulen; lid 9 wacht op de operator.

<a id="vpb-xbrl"></a>
### VPB-XBRL — Conceptnamen van de Vpb-aangifte in de Nederlandse Taxonomie (onderzoek 15-11-2026)

- **Vraag:** zijn de XBRL-conceptnamen van de aangifte (`bd-rpt-vpb`) te vinden?
- **Uitkomst:** ja, voor 2025. Het entrypoint `bd-rpt-vpb-aangifte-2025.xsd` en het woordenboek `bd-data.xsd` met de
  Nederlandse labels (`bd-data-lab-nl.xml`) van NT20, map `nltaxonomie.nl/nt20/bd/20251210/`, zijn opgehaald (via
  http: het TLS-certificaat van `www.nltaxonomie.nl` kon in deze omgeving niet worden gecontroleerd; het is een
  openbare taxonomie, alleen gelezen). Gevonden in de presentatie `bd-vpb-aangifte-winst-berekening-pre.xml`:

  | Regel | Rubriek | Concept | Label (nl) |
  |---|---|---|---|
  | VB03 | 18h | `bd-i:TaxableProfit` | Belastbare winst |
  | VB04 | 18k | `bd-i:LossesToBeSetOffThisYearTotal` | In dit boekjaar totaal te verrekenen verliezen |
  | VB05 | 18l | `bd-i:CorporationTaxTaxableAmount` | Belastbaar bedrag |
  | VB06 | achterwaarts | `bd-i:LossThisYearInConnectionWithSetoff` | Verlies dit boekjaar voor verrekening |
  | VB07 | achterwaarts | `bd-i:SetoffLossThisTaxYear` | Verrekening verlies dit boekjaar |
  | VB08 | achterwaarts | `bd-i:RemainderLossThisTaxYear` | Restant verlies dit boekjaar |
  | VB09 | 20 | `bd-i:TaxAccordingToOrdinaryRate` | Belasting naar het normale tarief |
  | VB15 | 13d | `bd-i:LiquidationLossAtShareMergerOrSplitOfOrMergerTotal` | Liquidatieverlies volgens artikel 13d Vpb |
  | VB16 | 18c | `bd-i:TaxableProfitChangeInterestsCount` | Belastbare winst vóór splitsing bij belangenwijziging |
  | VB17 | 18d | `bd-i:ProfitBeforeMomentChangeInterests` | Belastbare winst voor tijdstip belangenwijziging |
  | VB18 | 18e | `bd-i:ProfitAfterMomentChangeInterests` | Belastbare winst na tijdstip belangenwijziging |
  | — | 18f / 18g | `bd-i:EliminationLoss` / `bd-i:SettlementLossPreviousFinancialYear` | Eliminatie verlies boekjaar / Imputatie verlies vorig boekjaar |

  De koppeling regel → concept is gemaakt op het **label**; dat het concept hetzelfde gegeven is als het element-id
  van de GSP in `vpb-aangifte-rubrieken.csv` is niet tegen één document vastgesteld (zekerheid MIDDEL). De app
  gebruikt de conceptnamen nog niet (geen XBRL-bericht; indienen hoort bij de Digipoort-route).
- **2026:** de rubrieken van 2026 blijven **bèta** (`VPB Aangifte 2026 (NT21_20261209) v05 (bèta)`) tot de
  Belastingdienst het definitieve pakket publiceert; de NT21-taxonomie is niet opgehaald.

## 26. Fiscale eenheid (btw en Vpb), DGA en vennootschapsbelasting (FE, DGA-L, VPB, onderzoek 09-11-2026)

**Aanleiding:** de operator vroeg om fiscale eenheid, DGA-functies en Vpb. Dit is onderzoek in officiële bronnen
(§6.1 van `CLAUDE.md`); er is **geen code** gebouwd. Het functioneel ontwerp staat in
[`FISCALE-EENHEID-EN-DGA-FO.md`](FISCALE-EENHEID-EN-DGA-FO.md); de parameters staan in
`data/belasting/winst-parameters.csv` (tien nieuwe rijen, 09-11-2026).

**Bronnen (gelezen 09-11-2026):**

- W-OB26: Wet OB 1968 art. 7 lid 4, `https://wetten.overheid.nl/BWBR0002629/2026-01-01`.
- W-VPB26: Wet Vpb 1969 art. 15 lid 1, `https://wetten.overheid.nl/BWBR0002672/2026-01-01`. Art. 13 en art. 20 zijn
  **niet** uit de wettekst gelezen: de pagina was te lang voor het hulpmiddel en een directe download werd geweigerd.
- BD-FE-BTW-V: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/voor_wie_geldt_de_btw/fiscale_eenheid/voorwaarden_fiscale_eenheid`
- BD-FE-BTW-G: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/hoe_werkt_de_btw/voor_wie_geldt_de_btw/fiscale_eenheid/gevolgen_fiscale_eenheid_voor_de_btw`
- BD-FE-VPB: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/vennootschapsbelasting/fiscale_eenheid_vennootschapsbelasting/fiscale_eenheid_vennootschapsbelasting`
- BD-VERL: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/vennootschapsbelasting/verrekenen_van_verliezen/verrekenen_van_verliezen`
- BD-DEELN: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/vennootschapsbelasting/deelnemingsvrijstelling/deelnemingen`
- BD-FISIN26-AB: `https://www.belastingdienst.nl/wps/wcm/connect/fisin/fisin2026/aanmerkelijk_belang`
- BD-EXCL: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/werk_en_inkomen/bijzondere_situaties/geld_lenen_van_uw_bv/excessief-lenen-van-bv-beperkt`
- BD-RC: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/werk_en_inkomen/bijzondere_situaties/geld_lenen_van_uw_bv/voorwaarden_bij_de_rekening_courant`
- BD-RENTE: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/werk_en_inkomen/bijzondere_situaties/geld_lenen_van_uw_bv/zakelijke__voorwaarden/een_zakelijke_rente_bepalen`
- BD-PEB: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/vennootschapsbelasting/uitfaseren-pensioen-in-eigen-beheer/uitfaseren-pensioen-in-eigen-beheer` (alleen via zoekresultaten, niet volledig gelezen)

<a id="fe-1"></a>
#### FE-1 — Fiscale eenheid btw: voorwaarden en ontstaan

- **Vraag:** wanneer is er een fiscale eenheid voor de btw en hoe ontstaat zij?
- **Besluit:** de app legt een fiscale eenheid btw vast als **gegeven van de gebruiker** (beschikking met datum en
  omzetbelastingnummer van de eenheid); zij toetst de voorwaarden niet zelf. De wet noemt verwevenheid *"in financieel,
  organisatorisch en economisch opzicht"* en aanmerking als één ondernemer *"bij voor bezwaar vatbare beschikking van de
  inspecteur"*, al dan niet op verzoek, met ingang van de eerste dag van de maand na de beschikking (W-OB26 art. 7 lid 4).
  De Belastingdienst noemt als beleid: *"meer dan 50% van de aandelen, inclusief de zeggenschap daarover"* (financieel),
  één overkoepelende leiding (organisatorisch), *"in hoofdzaak hetzelfde economische doel"* (economisch), ten minste één
  bv, cv, stichting of vereniging, en vestiging in Nederland (BD-FE-BTW-V). De app toont deze voorwaarden als
  informatieve controlelijst en vraagt de beschikkingsdatum.
- **Zekerheid:** HOOG (wettekst, beschikking); MIDDEL (50%-grens: beleid op een pagina zonder jaartal).
- **Wijzigingen:** rij `btw;fiscale_eenheid_financieel_belang_meer_dan` (`te-valideren`); FO §2.
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026); de operator kan het overrulen.

<a id="fe-2"></a>
#### FE-2 — Fiscale eenheid btw: aangifte, onderlinge prestaties, ICP, OSS en aansprakelijkheid

- **Besluit:**
  1. **Eén aangifte** op het omzetbelastingnummer van de eenheid (*"in 1 keer aangifte doen voor alle onderdelen van de
     eenheid"*, BD-FE-BTW-G). De rekenkern telt de rubrieken van de onderdelen per tijdvak op (I5). Aangifte per onderdeel
     is volgens dezelfde bron op verzoek mogelijk: instelling per eenheid, standaard één aangifte.
  2. **Onderlinge prestaties** buiten de heffing (*"U betaalt geen btw over leveringen van goederen en diensten tussen de
     onderdelen van de fiscale eenheid"*) en zonder factureringsplicht (BD-FE-BTW-G). Een relatie wordt gemarkeerd als
     onderdeel van dezelfde eenheid; zulke prestaties tellen **niet** mee in de geaggregeerde aangifte; een factuur met
     btw aan een ander onderdeel geeft een melding.
  3. **ICP:** elk onderdeel gebruikt zijn **eigen btw-identificatienummer** en de opgaaf ICP gaat *"met het eigen
     btw-identificatienummer"* (BD-FE-BTW-G): de opgaaf ICP per onderdeel. Hoe I8 (ICP = 3b) wordt getoetst bij meerdere
     opgaven onder één aangifte staat niet in de gelezen bron: `ONBEKEND`; de app toetst de som van de opgaven tegen 3b en
     meldt een verschil (blokkerend volgens I8 tot een besluit anders bepaalt).
  4. **OSS:** wie zich bij een eenheid voor de OSS registreert, staat niet in de gelezen bronnen: `ONBEKEND`; de app vraagt
     het zonder standaard.
  5. **Hoofdelijke aansprakelijkheid:** *"Alle onderdelen van de fiscale eenheid zijn hoofdelijk aansprakelijk voor de btw
     die de fiscale eenheid moet betalen"* (BD-FE-BTW-G; wettelijke grondslag art. 43 Invorderingswet 1990, wettekst
     niet opgehaald). Informatie bij inrichten en beëindigen; de beëindiging moet aan de Belastingdienst worden gemeld.
- **Zekerheid:** HOOG (1, 2, 3 eigen nummer, 5 tekst); `ONBEKEND` (I8-toets per opgaaf, OSS, tekst art. 43 IW).
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="fe-3"></a>
#### FE-3 — Fiscale eenheid Vpb

- **Besluit:** vastleggen als gegeven (beschikking, moeder, dochters, ingangsdatum). Voorwaarde: *"de gehele juridische en
  economische eigendom bezit van ten minste 95% van de aandelen"*, heffing *"op verzoek van beide belastingplichtigen …
  alsof er één belastingplichtige is"* (W-VPB26 art. 15 lid 1). Gevolg: de dochter *"is niet meer zelfstandig
  aangifteplichtig"* en *"u de verliezen van een maatschappij kunt verrekenen met winsten van een andere maatschappij"*
  (BD-FE-VPB). De app geeft een **geconsolideerde Vpb-indicatie**: som van de fiscale winsten, onderlinge transacties
  geëlimineerd op door de gebruiker gemarkeerde intercompanyrekeningen; het blijft een indicatie. **Voeging en
  ontvoeging** (art. 15ai e.v.) worden niet gebouwd; de app meldt dan dat advies nodig is. Terugwerkende kracht van het
  verzoek en de eis van gelijke boekjaren: niet letterlijk gelezen, `ONBEKEND`.
- **Zekerheid:** HOOG (95%, verzoek, aangifte, verliezen); `ONBEKEND` (termijnen, voeging/ontvoeging).
- **Wijzigingen:** rij `vpb;fiscale_eenheid_belang_minimum` (`geverifieerd`).
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="dga-l1"></a>
#### DGA-L1 — Excessief lenen bij eigen vennootschap (box 2)

- **Besluit:** bij een bv toetst de app **op 31 december** het saldo van de schulden van de aanmerkelijkbelanghouder aan de
  bv (en, als de gebruiker ze opgeeft, van fiscale partner, verbonden personen en schulden bij andere eigen bv's: *"Hebt u
  schulden bij meerdere bv's? Dan worden deze schulden bij elkaar opgeteld"*, BD-EXCL) tegen de drempel: 2026
  *"€ 500.000"*, 2023 € 700.000 (BD-FISIN26-AB, BD-EXCL), verhoogd met *"het bedrag van de fictief reguliere voordelen uit
  voorgaande jaren"*. Eigenwoningschulden tellen niet mee, mits recht van hypotheek ten gunste van de bv, behalve als de
  schuld *"al bestond op 31 december 2022"*. Gevolg: het meerdere is *"fictief regulier voordeel"* in box 2. De app
  berekent **geen** box 2-belasting (dat is de aangifte IB van de DGA) en geeft een signaal met het bedrag boven de drempel.
  2024 en 2025: niet gelezen, geen rij. **2027: `ONBEKEND`** (geen bron gevonden; zonder rij geen toets maar een melding).
- **Zekerheid:** HOOG (2023, 2026, peildatum, eigenwoningschuld, gevolg); `ONBEKEND` (2024, 2025, 2027).
- **Wijzigingen:** rijen `box2;excessief_lenen_drempel` (2023, 2026) en `box2;excessief_lenen_peildatum` (2026).
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="dga-l2"></a>
#### DGA-L2 — Rente rekening-courant DGA

- **Besluit:** er is **geen wettelijk rentepercentage** gevonden. De Belastingdienst vraagt een zakelijke rente op basis van
  *"de renteopbrengst die de bv normaal gesproken ook elders als particuliere belegger kan behalen"* plus een risico-opslag;
  *"Rentetarieven voor de zakelijke markt met als uitgangspunt de bank als uitlener mag u niet gebruiken"* (BD-RENTE).
  *"Bij bedragen tot € 17.500 hoeft geen rente te worden berekend"*; daarboven rente over het hele bedrag; niet bij een
  lening (BD-RC, beleid zonder jaartal). Bij onzakelijke voorwaarden kan de lening geheel of deels als uitkering worden
  behandeld (verkapt dividend; zekerheid MIDDEL). Software: **instelbaar rentepercentage per R/C-rekening zonder
  standaard**; zonder percentage geen renteberekening maar een melding; rente over het dagsaldo door de rekenkern als
  concept-memoriaal (I6); signaal bij een saldo boven € 17.500 zonder percentage.
- **Zekerheid:** HOOG (geen vast percentage, tekst € 17.500); MIDDEL (geldigheid 2026 van € 17.500, gevolgen).
- **Wijzigingen:** rij `dga;rekening_courant_renteloos_maximum` (`te-valideren`).
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="vpb-1"></a>
#### VPB-1 — Verliesverrekening Vpb

- **Besluit:** achterwaarts *"Met de belastbare winst uit het voorgaande boekjaar"*; *"Verliezen uit 2022 en later zijn
  onbeperkt voorwaarts verrekenbaar"*; per jaar *"in elk geval € 1.000.000"* en *"Van de resterende winst mag u 50%
  gebruiken"* (BD-VERL). **Let op:** het rekenvoorbeeld van de Belastingdienst geeft bij een winst van € 9.000.000
  *"€ 1.000.000 + € 4.000.000 (50% van € 8.000.000)"*: "resterende winst" is dus winst min € 1.000.000; de app volgt dat.
  Belangenwijziging van 30% of meer en verliezen van vóór 2022 worden niet gebouwd (signaal "advies nodig"). Volgorde
  van verrekening (oudste eerst): niet in de gelezen bron, `ONBEKEND`.
- **Zekerheid:** HOOG (regel en bedragen voor 2026); `ONBEKEND` (volgorde; wettekst art. 20 niet gelezen; jaren vóór 2026).
- **Wijzigingen:** rijen `vpb;verliesverrekening_*` (drie, `geverifieerd`, geldig vanaf 2026).
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="vpb-2"></a>
#### VPB-2 — Deelnemingsvrijstelling, innovatiebox, latente belastingen

- **Besluit:** deelnemingsvrijstelling alleen als **markering** door de gebruiker op een deelnemingsrekening (resultaat
  buiten de fiscale winst in de indicatie); de app wijst op *"Een aandelenbezit van minder dan 5% kan geen deelneming
  vormen"* en op de beleggingsdeelneming (BD-DEELN), maar beoordeelt die niet. **Innovatiebox: niet bouwen.** Latente
  belastingen (RJ 272): de Richtlijnen zijn niet vrij te lezen, dus `ONBEKEND`; alleen een invoerpost van de gebruiker,
  geen berekening.
- **Zekerheid:** MIDDEL (5%, pagina zonder jaartal); `ONBEKEND` (RJ 272).
- **Wijzigingen:** rij `vpb;deelneming_belang_minimum` (`te-valideren`).
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="vpb-3"></a>
#### VPB-3 — Vpb-invulhulp

- **Besluit:** een **invulhulp, geen aangifte** (I7): commerciële winst → fiscale correcties (gemengde kosten RA-39/RA-43,
  vennootschapsbelasting zelf, deelnemingsresultaat VPB-2) → fiscale winst → verliesverrekening (VPB-1) → belastbaar bedrag
  → tarief (bestaande rijen `vpb;tarief_laag`, `vpb;schijfgrens`, `vpb;tarief_hoog`) → indicatie; daarnaast de fiscale
  balans en de R/C DGA. De rubrieken van het Vpb-aangifteformulier 2026 zijn niet gelezen: `ONBEKEND`; geen rubrieknummers
  tot dat onderzoek er is.
- **Zekerheid:** MIDDEL (opbouw); `ONBEKEND` (formulier).
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="dga-l3"></a>
#### DGA-L3 — RA-43, RA-44 en pensioen in eigen beheer

- **RA-43:** het onderzoek staat al in `docs/onderzoek/MVP-58-WINSTOVERZICHT-VOF-BV.md` WVB-02 (DGA die arbeid verricht
  telt als werknemer, art. 2h UBLB); hier niet opnieuw gelezen. Voorstel: WVB-02 volgen. RA-43 is een operatorbesluit en
  vraagt bevestiging.
- **RA-44:** niet opnieuw onderzocht: de overgangsbepaling staat per tariefwet in het Staatsblad en is niet gelezen. De
  regel van RA-44 blijft; zekerheid `ONBEKEND` (regel).
- **Pensioen in eigen beheer:** opbouw sinds de Wet uitfasering pensioen in eigen beheer (2017) niet meer mogelijk; afkoop
  of omzetting in een oudedagsverplichting kon tot en met 31-12-2019 (BD-PEB, uit zoekresultaten). Besluit: geen
  pensioenberekening; alleen een balanspost "pensioenverplichting of ODV in eigen beheer" met de waarde van de gebruiker
  (bijvoorbeeld uit een actuariële opgave). Zekerheid MIDDEL.
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026); RA-43 en RA-44 blijven operatorbesluiten.

---

## 27. Aanvullend onderzoek fiscale eenheid, DGA en Vpb (extra onderzoeksronde, 09-11-2026; vult §26 aan)

**Aanleiding:** de operator koos op 09-11-2026 een extra onderzoeksronde (`docs/BESLUITEN.md` §114a, FE-ONDERZOEK-1) voor de
punten die in §26 `ONBEKEND` bleven. §26 blijft staan; waar dit hoofdstuk een `ONBEKEND` van §26 invult, noemt het dat.
**Geen code gebouwd; geen build of test uitgevoerd** (schijf vol).

**Bronnen (gelezen 09-11-2026).** De wetteksten komen uit de officiële BWB-XML van de overheid, per toestand
(`https://repository.officiele-overheidspublicaties.nl/bwb/<BWBR-id>/<toestand>_0/xml/<BWBR-id>_<toestand>_0.xml`); zo is de
beperking van §26 (pagina te lang) opgelost. De Belastingdienstpagina's zijn per URL gelezen.

- W-VPB26: Wet Vpb 1969, BWBR0002672, toestand 2026-01-01 (art. 13, 15, 15ai, 20).
- W-IW26: Invorderingswet 1990, BWBR0004770, toestand 2026-01-01 (art. 43).
- W-IB24, W-IB25, W-IB26: Wet IB 2001, BWBR0011353, toestanden 2024-01-01, 2025-01-01 en 2026-01-01 (art. 4.14a).
- BB-FE: Beleidsbesluit belastingplicht en fiscale eenheid omzetbelasting, BWBR0050685 (Stcrt. 2024, 38545; geldig vanaf
  2025-07-01), `https://wetten.overheid.nl/BWBR0050685/2025-07-01`.
- BD-ICP-FE: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_naar_andere_eu_landen/opgaaf_icp/opgaaf_icp_door_fiscale_eenheden`
- BD-OSS: `https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-melden-eenloketsysteem`
- BD-BTWNR-FE: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/btw_nummers_controleren/btw_nummers_voor_fiscale_eenheden`
- BD-RC: zie §26 (opnieuw gelezen).
- BD-VPB-AANG: `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/vennootschapsbelasting/aangifte-vennootschapsbelasting-doen`
- BP27: wetsvoorstel Belastingplan 2027 (Kamerstuk 37022), `https://www.rijksoverheid.nl/site/binaries/site-content/collections/documents/2026/09/15/wetsvoorstel-belastingplan-2027/wetsvoorstel-belastingplan-2027.pdf` (als ingediend op 15-09-2026).

<a id="fe-4"></a>
#### FE-4 — Drempel excessief lenen 2024, 2025 en 2027 (vult DGA-L1)

- **Besluit:** **2024 en 2025: € 500.000**, 2026 € 500.000 (al in §26). Wettekst W-IB24 en W-IB25 art. 4.14a lid 2: *"Het
  maximumbedrag, bedoeld in het eerste lid, bedraagt € 500.000, vermeerderd met de bedragen die eerder op grond van artikel
  4.13, eerste lid, onderdeel f, … in de heffing zijn betrokken."* Peildatum lid 4: *"het bedrag van de schulden bepaald aan
  het einde van het kalenderjaar op basis van de nominale waarde"*. Lid 3: schulden van de belastingplichtige en zijn
  partner worden samen eenmaal in aanmerking genomen en het maximumbedrag geldt voor hen **gezamenlijk** (de eerdere
  formulering van DGA-L1 "ook van de fiscale partner" is hiermee wettelijk bevestigd). Lid 6: een eigenwoningschuld
  blijft buiten aanmerking *"voor zover ter zake van die eigenwoningschuld een recht van hypotheek op de eigen woning is
  verstrekt aan de vennootschap"*. Lid 5: wie aan het einde van het jaar geen aanmerkelijk belang meer heeft, wordt
  behandeld alsof hij nog een belang heeft en de schuld nihil is.
- **2027: `ONBEKEND`.** Er is geen wettelijke toestand 2027 (de repository geeft voor 2027-01-01 een omleiding zonder
  bestand). Het ingediende wetsvoorstel BP27 bevat geen wijziging van art. 4.14a of 4.13 (tekst doorzocht op "4.14a",
  "4.13", "excessief": geen treffer). In **niet-officiële** bronnen (zoekresultaten van adviesbureaus, 09-11-2026)
  staat een voorstel om de grens vanaf peildatum 31-12-2027 in vijf stappen af te bouwen (€ 420.000, daarna € 340.000,
  € 260.000, € 180.000, € 100.000) als aanvulling van het kabinet van 29-09-2026; die berichten zeggen zelf dat het niet
  aangenomen is. Een officiële bron (nota van wijziging, Kamerstuk 37022, of belastingdienst.nl) is niet gevonden. Besluit:
  **geen rij voor 2027** en geen verzonnen drempel; de app meldt "drempel 2027 onbekend". Een voorstel is geen wet.
- **Zekerheid:** HOOG (2024, 2025, 2026 en peildatum; letterlijk uit de wettekst); `ONBEKEND` (2027).
- **Wijzigingen:** rijen `box2;excessief_lenen_drempel` en `box2;excessief_lenen_peildatum` voor 2024 en 2025 (`geverifieerd`).
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="vpb-4"></a>
#### VPB-4 — Wettekst art. 20 en 13 Wet Vpb (vult VPB-1 en VPB-2)

- **Art. 20 (W-VPB26), letterlijk:** lid 2: een verlies *"wordt verrekend met de belastbare winsten … van het voorafgaande
  jaar en de volgende jaren, mits het verlies door de inspecteur is vastgesteld bij voor bezwaar vatbare beschikking.
  Daarbij vindt verrekening in een jaar slechts plaats tot een bedrag van € 1.000.000 vermeerderd met 50% van de
  belastbare winst … van dat jaar nadat die winst … is verminderd met een bedrag van € 1.000.000."* Dit bevestigt de lezing
  van §26 VPB-1: de "resterende winst" is winst min € 1.000.000. Lid 4: *"De verrekening geschiedt in de volgorde waarin de
  verliezen zijn ontstaan en de belastbare winsten zijn gemaakt"*: het **oudste verlies eerst** (vult de `ONBEKEND` van
  VPB-1 in). Lid 3: beleggingsinstellingen en statusperiode (niet gebouwd, signaal advies nodig). Lid 5 en 6: drie jaar
  achterwaarts bij gemoedsbezwaren tegen volksverzekeringen voor verliezen uit niet-verzekerbare schade (niet gebouwd).
- **Let op, vaststelling door beschikking:** een verlies is alleen verrekenbaar *"mits het verlies door de inspecteur is
  vastgesteld bij voor bezwaar vatbare beschikking"*. Het verliezenregister van de app krijgt daarom per verlies
  "vastgesteld bij beschikking (ja/nee, datum)" als invoer van de gebruiker; zonder vaststelling toont de indicatie het
  verlies als voorlopig.
- **Overgangsrecht (art. 20, inwerkingtreding 2022-01-01), letterlijk:** de wijzigingen *"met betrekking tot de voorwaartse
  verliesverrekening, in afwijking van de tot en met 31 december 2021 geldende tekst …, toepassing vinden met betrekking tot
  verliezen die zijn geleden in boekjaren die zijn aangevangen op of na 1 januari 2013, voor zover deze verliezen worden
  verrekend met belastbare winsten … genoten in boekjaren die aanvangen op of na 1 januari 2022"*. Dus: verliezen uit
  boekjaren vanaf **2013** zijn voor winsten vanaf 2022 onbeperkt voorwaarts verrekenbaar (met de grens van lid 2);
  verliezen van vóór 2013 niet meer. Dit is ruimer dan de Belastingdienstpagina van §26 ("Verliezen uit 2022 en later");
  de pagina noemt de hoofdregel, de wet is bindend. De app neemt verliezen vanaf 2013 op in het register; een verlies van
  vóór 2013 en elke verrekening met een winst van vóór 2022 blijft "advies nodig" (de oude regels, onder meer de
  negenjaarstermijn, zijn niet onderzocht: `ONBEKEND`). Zekerheid: HOOG voor de tekst; MIDDEL voor de toepassing op een
  concreet verlies (interpretatie van de overgangsbepaling).
- **Art. 13 (W-VPB26), letterlijk:** lid 1: *"Bij het bepalen van de winst blijven buiten aanmerking de voordelen uit hoofde
  van een deelneming, alsmede de kosten ter zake van de verwerving of de vervreemding van die deelneming
  (deelnemingsvrijstelling)."* Lid 2 onderdeel a: een deelneming bestaat indien de belastingplichtige *"voor ten minste 5% van
  het nominaal gestorte kapitaal aandeelhouder is van een vennootschap waarvan het kapitaal geheel of ten dele in aandelen is
  verdeeld"*; lid 3: bij een EU-vennootschap met een verdrag dat de dividendheffing op stemrechten baseert is ook 5% van de
  stemrechten voldoende; lid 4 en 5: winstbewijzen, schuldvorderingen en bezit via verbonden lichamen. De 5%-grens is dus
  "ten minste 5%" (de Belastingdienstpagina zegt "minder dan 5% kan geen deelneming vormen": gelijkwaardig). **Voorbehoud:**
  de latere leden van art. 13 (onder meer de beleggingsdeelneming) en art. 13a e.v. zijn niet gelezen; de app beoordeelt de
  vrijstelling dus niet en houdt de markering van de gebruiker (VPB-2).
- **Zekerheid:** HOOG (tekst art. 20 en 13 lid 1 t/m 5); `ONBEKEND` (latere leden art. 13, oude verliesregels vóór 2022).
- **Wijzigingen:** de drie rijen `vpb;verliesverrekening_*` zijn nu tegen de wettekst gecontroleerd (bron en citaat
  bijgewerkt); rijen `vpb;verliesverrekening_volgorde` en `vpb;verliesverrekening_overgang_verlies_vanaf_boekjaar`; rij
  `vpb;deelneming_belang_minimum` van `te-valideren` naar `geverifieerd` (bron art. 13 lid 2 a).
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="fe-5"></a>
#### FE-5 — Hoofdelijke aansprakelijkheid, ICP, OSS en voeging bij een fiscale eenheid (vult FE-2 en FE-3)

1. **Art. 43 Invorderingswet 1990 (W-IW26), letterlijk:** lid 1: natuurlijke personen en lichamen die *"ingevolge artikel 7,
   vierde lid, van de Wet op de omzetbelasting 1968 zijn aangemerkt als één ondernemer, zijn hoofdelijk aansprakelijk voor
   de omzetbelasting welke verschuldigd is door deze ondernemer, dan wel - indien de inspecteur niet schriftelijk ervan in
   kennis is gesteld dat op grond van gewijzigde omstandigheden niet langer een eenheid bestaat … - door deze personen en
   lichamen"*. Lid 2: een vermindering of teruggaaf van omzetbelasting kan de ontvanger *"bevrijdend voldoen aan één van"*
   de personen of lichamen. **Gevolg voor de app:** (a) de aansprakelijkheid duurt voort tot de inspecteur *schriftelijk*
   is geïnformeerd over het einde van de eenheid: de app vraagt bij beëindigen de datum van die kennisgeving; (b) een
   teruggaaf aan één onderdeel bevrijdt de ontvanger: de app waarschuwt dat de teruggaaf bij een ander onderdeel kan
   terechtkomen. Zekerheid HOOG. (BD-FE-BTW-G in §26 noemde alleen het beginsel.)
2. **ICP (BD-ICP-FE):** *"De onderdelen van een fiscale eenheid behouden hun oorspronkelijke btw-identificatienummer."*
   Situatie 1 (de eenheid doet de aangifte): in de btw-aangifte het totaal van de intracommunautaire prestaties; de opgaaf
   ICP *onder het btw-identificatienummer van de fiscale eenheid*, en **in rubriek 1 van de opgaaf het btw-id van het
   onderdeel** (een opgaaf per onderdeel). Situatie 2 (een onderdeel doet op verzoek zelfstandig aangifte): het onderdeel
   gebruikt het omzetbelastingnummer van de eenheid met een subnummer (B02, B03; de eenheid zelf B01) en vermeldt op de
   opgaaf ICP *"ook het eigen btw-identificatienummer"*. **De toets ICP = rubriek 3b binnen een fiscale eenheid staat niet
   op deze pagina** (rubriek 3b wordt er niet genoemd) en de toelichting bij de opgaaf ICP is niet gelezen: de **toets
   blijft `ONBEKEND`**; de structuur (een opgaaf per onderdeel met eigen btw-id, onder het nummer van de eenheid) is nu
   `HOOG`. De operator besloot over de toets (`docs/BESLUITEN.md` §114a, FE-ICP-1): melding, niet blokkerend.
3. **OSS (BD-OSS):** *"Maakt u deel uit van een fiscale eenheid voor de btw? Alleen de ondernemingen die deel uitmaken van de
   fiscale eenheid kunnen zich registreren. Geef bij de registratie het btw-identificatienummer van de onderneming door en
   niet het omzetbelastingnummer van de fiscale eenheid."* (zelfde tekst voor Unieregeling en Invoerregeling). Dus: **het
   onderdeel registreert zich met zijn eigen btw-id**; de eenheid zelf niet. Zekerheid HOOG (pagina zonder jaartal, gelezen
   09-11-2026). Dit vervangt de `ONBEKEND` van FE-2.4.
4. **Voeging en ontvoeging Vpb (art. 15, W-VPB26), alleen hoofdlijn:** lid 9: de eenheid komt tot stand op een in het
   verzoek aangegeven tijdstip, *"doch niet eerder dan drie maanden voor het tijdstip waarop het verzoek is gedaan"*
   (terugwerkende kracht maximaal drie maanden; vult de `ONBEKEND` van FE-3). Lid 10: de eenheid eindigt onder meer *"indien niet
   langer aan de … vereisten wordt voldaan"* en *"op gezamenlijk verzoek … met ingang van het in het verzoek genoemde
   tijdstip doch niet eerder dan met ingang van de datum van indiening van het verzoek"* (geen terugwerkende kracht bij
   beëindiging op verzoek). Lid 4 onderdeel a: de tijdvakken waarover de belasting wordt geheven moeten voor beide
   belastingplichtigen **samenvallen** (gelijke boekjaren). Lid 3: ook middellijk bezit telt mee. Lid 1: 95% van de
   aandelen, 95% van de statutaire stemrechten en recht op 95% van de winst en van het vermogen (aanvulling op §26 FE-3, dat
   alleen de aandelen noemde). Art. 15ai: bij ontvoeging worden onderling overgedragen vermogensbestanddelen met een
   meerwaarde te boek gesteld op de waarde in het economische verkeer, tenzij normale bedrijfsuitoefening of ten minste
   drie (onderneming tegen aandelen) of zes kalenderjaren zijn verstreken: de app **berekent dit niet** en meldt "advies
   nodig". Zekerheid HOOG (tekst).
- **Wijzigingen:** rij `vpb;fiscale_eenheid_terugwerkende_kracht_maanden` (`geverifieerd`); FO §2, §3 en §10.
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="vpb-5"></a>
#### VPB-5 — Rubrieken van de Vpb-aangifte 2026 en RJ 272 (vult VPB-3 en VPB-2)

- **Aangifte 2026:** er is **geen publieke toelichting met rubrieken** voor de aangifte 2026 gevonden. De pagina *Aangifte
  vennootschapsbelasting doen* (BD-VPB-AANG) noemt alleen de wijze (Mijn Belastingdienst Zakelijk, fiscale software,
  dienstverlener; papier alleen voor buitenlandse belastingplichtigen tot en met 2024) en de termijnen, niet het formulier.
  Volgens planningsoverzichten (zoekresultaten, niet uit de bron gelezen) verschijnt de aangifte 2026 pas begin 2027.
  **Rubrieknummers en onderdelen: `ONBEKEND`.** Besluit: de invulhulp (VPB-3) blijft zonder formulierrubrieken; geen nummer
  wordt verzonnen. Termijn volgens BD-VPB-AANG: 1 juni na het boekjaar bij een boekjaar gelijk aan het kalenderjaar; vijf
  maanden bij een gebroken boekjaar (zekerheid HOOG, pagina zonder jaartal).
- **RJ 272 (latente belastingen):** de Richtlijn zelf is alleen via betaalde of afgeschermde uitgaven (RJ, SRA) beschikbaar; uit
  vrije bronnen is niet de tekst gehaald, alleen secundaire beschrijvingen. Besluit: **`ONBEKEND` blijft**; geen berekening
  van latenties, alleen een invoerpost van de gebruiker (VPB-2).
- **Zekerheid:** `ONBEKEND` (beide).
- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="par-1"></a>
#### PAR-1 — Controle van de drie `te-valideren` rijen uit §26

| Rij | Uitkomst | Bron | Zekerheid |
|---|---|---|---|
| `vpb;deelneming_belang_minimum` (5) | **`geverifieerd`**: letterlijk art. 13 lid 2 a Wet Vpb | W-VPB26 | HOOG |
| `btw;fiscale_eenheid_financieel_belang_meer_dan` (50) | **`geverifieerd`**: het Beleidsbesluit (BB-FE par. 3.3.1) eist een *"meerderheid van de (gewone) aandelen … inclusief de zeggenschapsrechten … in één en dezelfde handen"*, de Belastingdienstpagina zegt "meer dan 50%"; de wet (art. 7 lid 4 Wet OB) noemt geen percentage. Voor lichamen zonder aandelenkapitaal geldt een andere toets (par. 3.3.3), niet gebouwd | BB-FE | HOOG |
| `dga;rekening_courant_renteloos_maximum` (17500) | **`geverifieerd`** voor de waarde: letterlijk gelezen op 09-11-2026 (*"Bij bedragen tot € 17.500 hoeft geen rente te worden berekend"*, *"Er mag het hele jaar nooit meer dan € 17.500 op de rekening-courant staan"*, *"Zodra het saldo … hoger is dan € 17.500, moet er over het hele bedrag rente worden berekend"*). Het is **beleid zonder wettekst, jaartal of besluit**; daarom zekerheid MIDDEL: `geldig_van` 2026-01-01 is de leesdatum, geen bewezen ingangsdatum | BD-RC | MIDDEL |

**Gevolg voor het R/C-bedrag:** de pagina stelt dat het saldo *"het hele jaar"* niet boven € 17.500 mag komen; de signalering
van de app gebruikt dus het **maximum van het dagsaldo over het jaar**, niet het saldo op 31 december.

- **Status:** BESLOTEN door Claude op onderzoek (09-11-2026).

<a id="dga-l4"></a>
#### DGA-L4 — RA-43 (besluit operator 09-11-2026)

De operator besloot RA-43 te laten volgen WVB-02 (`docs/BESLUITEN.md` §114a, DGA-RA43-1): een DGA die arbeid verricht telt als
werknemer voor art. 8 lid 5 Wet Vpb. Het onderzoek staat in `docs/onderzoek/MVP-58-WINSTOVERZICHT-VOF-BV.md` WVB-02
(art. 2h UBLB).

### Samenvatting §27

| Punt | Uitkomst | Zekerheid |
|---|---|---|
| 1 Drempel excessief lenen 2024 en 2025 | € 500.000 (rijen) | HOOG |
| 1 Drempel 2027 | `ONBEKEND` (voorstel, niet in wet; niet-officiële bronnen noemen € 420.000 per 31-12-2027) | `ONBEKEND` |
| 2 Art. 20 Wet Vpb | volgorde oudste eerst; vaststelling bij beschikking; overgangsrecht vanaf boekjaren 2013 | HOOG |
| 2 Art. 13 Wet Vpb | ten minste 5% (lid 2 a; lid 3 stemrechten) | HOOG |
| 2 Art. 43 IW | wettekst gelezen; aansprakelijkheid tot schriftelijke kennisgeving | HOOG |
| 3 Vpb-aangifterubrieken 2026 | niet gepubliceerd of gevonden | `ONBEKEND` |
| 4 OSS binnen fiscale eenheid | het onderdeel met eigen btw-id | HOOG |
| 5 ICP = 3b binnen fiscale eenheid | toets niet in bron; opgaaf per onderdeel wel | `ONBEKEND` (toets), HOOG (structuur) |
| 6 Termijnen voeging en ontvoeging | 3 maanden terugwerkend; geen terugwerking bij einde op verzoek | HOOG |
| 7 RJ 272 | niet publiek | `ONBEKEND` |
| 8 Drie rijen | alle drie `geverifieerd` (R/C-bedrag met zekerheid MIDDEL) | zie PAR-1 |

## 28. Cluster K2: periodisering ICP, margeregeling, btw bij invoer en EU-tarieven (onderzoek 09-11-2026)

Besluiten van de regisseur op onderzoek (CLAUDE.md §6.1, dus geen RA); de operator kan elk besluit overrulen.

### K2-PERIODE-1 — P09 en P10 uitvoerbaar met factuurdatum en leverdatum

- **Vraag:** in welk tijdvak hoort een intracommunautaire prestatie, en kan de app dat toetsen?
- **Besluit:** een levering van goederen hoort in het tijdvak van de **vroegste** van de factuurdatum en de 15e dag
  van de maand na de levering (art. 13 lid 3 Wet OB 1968, al in `factuur.rs` toegepast); een dienst hoort in het tijdvak van de
  leverdatum (verrichtingsdatum), niet van de factuurdatum. De kern vergelijkt per eigen factuur dat verwachte tijdvak met het tijdvak van de
  journaalpost, in **beide richtingen** (te vroeg of te laat geboekt), en meldt een waarschuwing (ernst uit `btw-controlepunten.csv`).
  Dit is strenger dan de beschrijving van P09 in de CSV ("tijdvak van de factuurdatum"): de wet kent de uiterste dag,
  de CSV vereenvoudigt. Een creditfactuur boekt op eigen datum en telt niet mee; een externe factuur uit een verkoopkanaal
  heeft hier geen factuurdatum en wordt genoemd als niet getoetst.
- **Bron:** art. 13 lid 3 Wet OB 1968 (BWBR0002629); `data/belasting/btw-controlepunten.csv` P09/P10; Belastingdienst, rubriek 3b
  (`data/belasting/btw-aangifte-rubrieken.csv`: "Goederen naar factuurdatum, diensten naar het tijdvak waarin zij zijn verricht"). Zekerheid **HOOG**.
- **Gevolg:** `boekhoud-core::btw_concept::verwacht_icp_moment` en `pas_periodisering_toe`; `Factuurbron.factuurdatum` (optioneel).
  `stel_concept_op` zelf (zonder facturen) blijft `NietUitvoerbaar`.

### K2-P12-1 — P12 en rubriek 1d

- Rubriek 1d wordt al berekend voor het privégebruik van een auto (SF-5, `privegebruik.rs`) en P12 wordt daarmee gevuld
  (`stel_concept_op_met_privegebruik`, aangeroepen door `stel_samen`). Wat ontbreekt is privégebruik van **andere** goederen of diensten
  (art. 3 lid 2 Wet OB): daarvoor is geen invoer en geen bron-gecontroleerde regel; status `ONBEKEND`, geen gok.

### K2-MARGE-1 — margeregeling: formule bekend (sluit O7)

- **Besluit:** btw = (verkoopprijs − inkoopprijs) × 21/121 (9/109 voor `MARGE-09`), HALF_UP op de cent; negatieve marge geeft geen btw
  en geen aftrek en wordt niet met een andere levering verrekend; aangifte: marge exclusief btw links, btw rechts in 1a (21%) of 1b (9%).
- **Bron:** Belastingdienst, *Btw berekenen bij margegoederen* en *Aangifte doen bij handel in margegoederen*; Wet OB art. 28b, 28e, 28f, 28h, 35a lid 1 p;
  verificatierapport `docs/btw-verificatie/MARGE-21.md` (1 november 2026). Zekerheid **HOOG** voor formule en kolommen, **MIDDEL** voor 1a/1b-splitsing.
- **Gebouwd:** `boekhoud-core::margeregeling::bereken` met property-tests. **Nog niet gebouwd:** opslag van de inkoopprijs per goed, de koppeling aan de
  verkoopfactuur (factuurtekst "bijzondere regeling - gebruikte goederen", geen btw op de factuur), de boeking (omzet in een niet-btw-deel
  ter hoogte van de inkoopprijs en een deel met `MARGE-xx` als grondslag), het opheffen van de blokkade in `reden_niet_boekbaar`, en het scherm.
  De codes blijven daarom `niet_boekbaar` tot die keten er is. Kunstvoorwerpen en antiquiteiten vragen een beschikking (art. 28c): buiten deze versie.
  > **Bijgewerkt 19-11-2026 (MARGE-TEKST-1):** de opslag (`margegoed`, migratie 260), het scherm *Inkoop →
  > Margegoederen*, de boeking (`margeverkoop`) en de aangifte-indeling zijn gebouwd (K2-MARGE-2);
  > `reden_niet_boekbaar` blijft alleen voor de gewone paden. Open: de koppeling aan een verkoopfactuurregel en
  > de debiteur.

### K2-INVOER-1 — btw bij invoer met vergunning artikel 23

- **Besluit:** de grondslag is de **douanewaarde** (art. 19 lid 1 Wet OB: *"De belasting wordt berekend over de douanewaarde."*). De app bepaalt die niet:
  de gebruiker neemt de grondslag over van het douanedocument; de kern rekent tarief × grondslag, HALF_UP. Aangifte: grondslag en btw in 4a, dezelfde btw als
  voorbelasting in 5b (voor zover aftrekbaar); niet onder de KOR (art. 23 lid 5, al K03).
- **Bron:** Wet OB art. 19, 20, 23 (BWBR0002629, toestand 2026-01-01); Belastingdienst, *Vergunning artikel 23 aanvragen* (9 november 2026): met vergunning
  geen btw bij de Douane, aangeven in de eigen aangifte. De toevoegingen aan de douanewaarde (art. 19 lid 2 e.v.) zijn **niet** apart onderzocht: `ONBEKEND`.
  De boeking van een invoer **zonder** vergunning (btw betaald aan de Douane, `INKOOP-INVOER-21`) volgt hetzelfde bedrag maar komt als voorbelasting, niet in 4a.
- **Gebouwd:** `boekhoud-core::invoer::bereken`. **Nog niet gebouwd:** invoer van het douanedocument (opslag, scherm), de boeking, het opheffen van de blokkade.
  > **Bijgewerkt 19-11-2026 (MARGE-TEKST-1):** de opslag, het scherm *Inkoop → Invoer (artikel 23)* en de boeking
  > zijn gebouwd (K2-INVOER-2); alleen invoer **zonder** vergunning (btw betaald aan de Douane) blijft geweigerd.

### K2-EUTARIEF-1 — EU-btw-tarieven (`data/belasting/eu-btw-tarieven.csv`)

- **Onderzoek:** de Europese Commissie publiceert de tarieven in TEDB (JavaScript-toepassing, hier niet leesbaar) en als PDF waarvan de URL niet
  stabiel is; het briefing van het Europees Parlement (EPRS_BRI(2026)782613) citeert TEDB met stand **1 juli 2025** en is dus te oud voor 2026.
  Per lidstaat is de nationale autoriteit geraadpleegd waar bereikbaar: **Finland** (vero.fi, 9 november 2026) is letterlijk gecontroleerd en leidde tot een
  correctie: het verlaagde tarief is per 1 januari 2026 **13,5** (was 14); de rij is gesplitst in twee tijdvakken. Duitsland (503), Denemarken, Frankrijk (404)
  en België (bot-controle) waren niet bereikbaar.
- **Gevolg:** FI `geverifieerd` (2 rijen); alle andere rijen blijven `te-valideren`. Vermoedde afwijkingen om bij de bron na te lopen: DK
  heeft geen verlaagd tarief (de `0` is een plaatshouder), MT heeft 18/5/7 (de rij zegt 18/18/7), de overige rijen zijn niet tegen 2026 gelegd.
  Aangezien de OSS-berekening geen tarief uit deze CSV zonder `geverifieerd` mag gebruiken, is er geen functioneel gevolg.
  > **Bijgewerkt 24-11-2026 (RA-17-EC-RATES):** de tabel is naar de lange vorm omgezet. De 27 actuele
  > standaardtarieven zijn tegen de officiële EU-tarieventabel gecontroleerd, de historische Estse 22
  > tegen EMTA en de nationale startdatums van NL, FI en EE tegen de nationale bron; alle 28
  > standaardtariefrijen zijn `geverifieerd`. De verlaagde tarieven blijven `te-valideren`, behalve
  > NL en FI. Zie RA-17 en `docs/OSS-KASSTELSEL-ICP-FO.md` §1.4.

### K2-P13-1 en K2-RUBRIEK-1 — niet gebouwd

- **P13 (WKR-grens / personeelsvoorzieningen):** de grens van € 227 per werknemer per jaar staat in `btw-controlepunten.csv` met bron Toelichting 2026 p. 16, maar
  de app kent geen markering "personeelsvoorziening" op een inkoop en geen aantal werknemers per btw-jaar. Zonder die invoer is de controle niet uit te voeren;
  P13 blijft `Onbekend` (G3). Voorstel: kolom `personeelsvoorziening` op de inkoopregel (migratie) plus aantal werknemers uit de verloning; wacht op ontwerp en Stitch.
- **Rubriek 1c en 3c:** `Rubriek::berekenbaar()` blijft `Err`. 1c (forfait sportkantine) vraagt kantineontvangsten als invoer; 3c vraagt een btw-code voor installatie in een
  ander EU-land en afstandsverkopen buiten OSS, en de codetabel heeft die niet; een nieuwe code met geldigheidsdatum vraagt eerst de bronnen (Besluit 2013/2018 en
  Toelichting 2026 3c) letterlijk te citeren. Niet gedaan in deze ronde.

---

## 31. Boeken in vreemde valuta (K7, 09-11-2026)

**Status:** onderzoek van de agent (CLAUDE.md §6.1); nog niet bevestigd door de operator. Hoofdbron is de
Belastingdienst; de wetteksten zijn in deze sessie niet opnieuw geopend (`wetten.overheid.nl` gaf 404 op de
gebruikte permalinks en `rjnet.nl` toont RJ 122 niet: de Richtlijnen zijn betaald). Wat hieronder `HOOG` staat,
is overgenomen uit de eerder geciteerde bronnen van KV-H5 (20-10-2026, §14.3). Het jaartal van die bronnen is
2026.

### K7-F1 — Koers voor de btw op een factuur in vreemde valuta
- **Besluit:** de btw-grondslag in euro volgt uit KV-H5: de gebruiker kiest tussen de laatst genoteerde
  verkoopkoers (handmatig, met bronvermelding) en de laatst bekendgemaakte ECB-koers, op het tijdstip waarop de
  btw verschuldigd wordt. De app biedt de ECB-referentiekoers aan (herleidbaar, met datum en bron) en een
  handmatige koers met verplichte bronvermelding. **Gebruiker kiest**; er is geen standaard.
- **Zekerheid:** `HOOG` voor de keuze en het tijdstip (W-OB art. 8 lid 6, geciteerd in KV-H5);
  `ONBEKEND` welke "verkoopkoers" telt en of de keuze per document mag wisselen.
- **Gevolg in de app:** de koers van een document wordt bij het vastleggen onwijzigbaar bewaard met bron en datum;
  de btw-aangifte, de ICP-opgaaf en de 21-puntencontrole rekenen uitsluitend met de eurobedragen van de boeking.
  Een factuur in vreemde valuta die in Nederland wordt uitgereikt moet het btw-bedrag in euro vermelden: die
  vermeldingseis is **niet** in een bron gecontroleerd (`ONBEKEND`); het overzicht toont daarom altijd zowel het
  valutabedrag als het eurobedrag. De factuur-pdf toont de valutabedragen nog niet (`REPORTED`, K7-6).
  De aparte keuze van een btw-koers is **nog niet gebouwd** (`ONTWERP`): de btw volgt de eurobedragen van de
  boeking, zodat de keuze geen effect zou hebben. Zodra de app de btw uit valutabedragen berekent, hoort deze
  keuze bij die berekening en niet als losse instelling.

### K7-F2 — Koersverschil bij betaling
- **Besluit:** het verschil tussen het bedrag in euro waarvoor een vordering of schuld openstond en het bedrag
  in euro dat de bank boekte, is een koersresultaat in de winst-en-verliesrekening in het boekjaar van de
  betaling; het raakt de al aangegeven btw niet (de grondslag werd vastgesteld op het tijdstip van verschuldigdheid).
- **Zekerheid:** `MIDDEL`. De regel volgt de gangbare verslaggeving (BW 2:384 lid 2 en RJ 122: monetaire posten
  op balansdatum tegen de slotkoers, koersverschillen in het resultaat); de letterlijke tekst is hier niet
  geverifieerd, dus `TE VALIDEREN`. Voor een IB-ondernemer kan de fiscale behandeling afwijken: niet onderzocht.
- **Rekeningen:** de administratie kiest zelf de rekeningen voor koerswinst, koersverlies en herwaardering. Het
  zzp-schema bevat `4903` (koerswinst, RGS `WFbeWis`) en `8300` (koersverlies, RGS `WFbeWisWis`), het mkb-schema
  `7640` (RGS `WBedAdlVal`); die RGS-koppelingen staan in `data/` als `te-valideren`.

### K7-F3 — Herwaardering van openstaande posten op de balansdatum
- **Besluit:** de app berekent per openstaande post het verschil tussen de euro-waarde tegen de slotkoers en de
  boekwaarde en doet daarvan een **voorstel** (I6). De gebruiker kiest de peildatum; de rekenkern neemt de nieuwste
  koerswaarneming op of vóór die datum (ECB of handmatig) en de gebruiker bevestigt het getoonde resultaat en boekt
  zelf. Een herwaardering staat op een eigen balansrekening tot de post is betaald; de betaling geeft haar vrij,
  zodat het resultaat nooit dubbel wordt genomen.
- **Zekerheid:** `MIDDEL` (zie K7-F2). Of de IB- of Vpb-winst een herwaardering van vorderingen en schulden
  toelaat, is `ONBEKEND` en wordt niet beslist.
## 29. Financiële kengetallen en kasstroomoverzicht (KENGETAL-1 t/m KENGETAL-5, onderzoek 09-11-2026)

**Aanleiding.** Rapportage-opdracht (`docs/RAPPORTAGE-FO.md` §6): standaardrapporten voor liquiditeit, DSO/DPO,
kasstroom en MRR-verloop. Volgens CLAUDE.md §6.1 besloten op onderzoek; geen goedkeuring door een RA. Kern:
`crates/boekhoud-core/src/kengetallen.rs`; app: `crates/boekhoud-app/src/kengetallen.rs`; wasm:
`kengetallen_uit_json`.

| Nr | Vraag | Besluit | Bron | Zekerheid |
|---|---|---|---|---|
| KENGETAL-1 | Welke posten zijn vlottende activa, kortlopende schulden en liquide middelen? | Vlottende activa = RGS-hoofdgroepen `BVrd`, `BPro`, `BVor`, `BEff`, `BLim`; kortlopende schulden = `BSch`; liquide middelen = `BLim`. Een rekening zonder bekende hoofdgroep telt niet mee en wordt getoond als *niet ingedeeld* | BW 2:364 lid 3 (vlottende activa: voorraden, vorderingen, effecten, liquide middelen), art. 2:375 (schulden, onderscheid kort/lang lid 2), https://wetten.overheid.nl/BWBR0003045/ ; RGS-hoofdgroepen in `data/rgs/rgs-taxonomie-structuur.csv` (RGS 3.8, `geverifieerd`), https://www.referentiegrootboekschema.nl | HOOG (indeling); MIDDEL (`BPro` als vlottend: onderhanden projecten staan bij de vlottende activa volgens de RGS-structuur, de wet noemt ze bij voorraden, art. 2:369) |
| KENGETAL-2 | Formules current, quick en cash ratio | Current = vlottende activa / kortlopende schulden; quick = (vlottende activa − voorraden en onderhanden projecten) / kortlopende schulden; cash = liquide middelen / kortlopende schulden. HALF_UP op 2 decimalen; zonder kortlopende schulden geen ratio (`null`) | Gangbare bedrijfseconomische definities; er is geen wettelijke definitie | MIDDEL (geen officiële bron; standaard in de vakliteratuur) |
| KENGETAL-3 | DSO en DPO | DSO = handelsdebiteuren (`BVorDeb`) per einddatum / netto-omzet (`WOmz`) in de periode × dagen in de periode; DPO = handelscrediteuren (`BSchCre`) / kostprijs van de omzet (`WKpr`) × dagen. HALF_UP op 1 decimaal; zonder noemer `null`. Debiteuren zijn incl. btw en de omzet excl. btw; dat is de gangbare praktijk en wordt in het FO genoemd. De noemer voor DPO kan ook *inkopen* zijn; zolang inkopen niet apart in RGS staan, gebruikt de kern `WKpr` | Gangbare definities; RGS-codes uit `data/rgs/` | MIDDEL; noemer DPO: keuze (instelbaarheid volgt als de inkoop als aparte grootheid bestaat) |
| KENGETAL-4 | Kasstroomoverzicht | Indirecte methode: operationeel = resultaat + afschrijvingen (`WAfs`) − toename vorderingen/voorraden/onderhanden projecten + toename kortlopende schulden en voorzieningen; investeringen = −(toename vaste activa `BIva`, `BMva`, `BVas`, `BFva` + afschrijvingen) − toename effecten; financiering = toename langlopende schulden (`BLas`) + mutatie eigen vermogen buiten het resultaat. De som is per constructie de mutatie liquide middelen (property-test) | RJ 360 (kasstroomoverzicht; indirecte methode toegestaan) — de RJ-tekst is niet vrij publiek; de indeling in drie activiteiten volgt de openbare samenvattingen en BW 2:360 e.v. voor de posten | MIDDEL (indeling); `ONBEKEND`: de exacte RJ 360-alinea's (niet publiek). Rente, dividend en belasting worden niet apart geherrubriceerd (vereenvoudiging, in het FO vermeld) |
| KENGETAL-5 | MRR | De bestaande kernfunctie `boekhoud_bedrijfsvoering::abonnementen::mrr` (genormaliseerde maandwaarde van actieve abonnementen) per maandeinde | Bestaande kern (BEDRIJF-1, V120) | HOOG (zelfde functie als het abonnementenoverzicht) |

**Status:** BESLOTEN door Claude op onderzoek (09-11-2026). De operator kan elk punt overrulen.

## 30. Cluster K2b: margeregeling en invoer met vergunning artikel 23 gebouwd (09-11-2026)

Besluiten van de regisseur op onderzoek (CLAUDE.md §6.1, dus geen RA); de operator kan elk besluit overrulen.

### K2-MARGE-2 — de boeking van een margeverkoop

- **Besluit:** de verkoop van een margegoed wordt door de rekenkern (`boekhoud-core::margeverkoop`) in één journaalpost gezet: debet de ontvangstrekening voor de verkoopprijs; credit de inkoopprijs
  op een eigen rekening **zonder** btw-markering; credit de winstmarge **exclusief btw** op de omzetrekening als grondslag van `MARGE-21` of `MARGE-09`; credit de btw over de marge als btw van dezelfde
  codeversie. De aangifte deelt daarmee zonder uitzondering in: marge links en btw rechts in 1a of 1b, de inkoopprijs niet. Bij een negatieve of nulmarge staat de hele verkoopprijs zonder markering en zonder btw in de post
  (art. 28e). De herkomst van een goed is art. 28b lid 2 onderdelen a tot en met e (`docs/btw-verificatie/MARGE-21.md` §3).
- **Algemene boekingspaden blijven geweigerd:** `BtwCode::reden_niet_boekbaar` blijft voor de margecodes en de verlegde invoercodes gelden voor memoriaal, kas, bank, offerte, verkoopfactuur en inkoopdocument, want een
  gewone boeking zou 21% over het volle bedrag rekenen. De melding verwijst nu naar het eigen scherm. Nieuw is `BtwCode::reden_niet_in_aangifte`: de aangifte blokkeert alleen nog de vervallen code en de invoer die aan de
  Douane is betaald (`INKOOP-INVOER-21/09`, niet gebouwd).
- **Beperking (open):** de verkoop wordt direct op een ontvangstrekening geboekt (kas, bank of tussenrekening), niet via een debiteur, en is niet gekoppeld aan een verkoopfactuurregel: de factuur zonder afzonderlijke btw met de
  vermelding «bijzondere regeling - gebruikte goederen» (art. 28h lid 2, art. 35a lid 1 onderdeel p) maakt de gebruiker zelf; het scherm toont de vermelding. Een storno van de journaalpost zet het goed niet terug in voorraad.
- **Bron:** zie K2-MARGE-1. Zekerheid **HOOG** voor formule en kolommen, **MIDDEL** voor de splitsing 1a/1b.

### K2-INVOER-2 — de boeking van een douanedocument met vergunning artikel 23

- **Besluit:** de gebruiker legt MRN, datum en **douanewaarde** vast zoals op het douanedocument; de kern (`boekhoud-core::invoerboeking`) rekent tarief × douanewaarde, HALF_UP, en boekt: debet kosten (grondslag, 4a links),
  debet voorbelasting (5b), credit tegenrekening voor de douanewaarde (zonder markering), credit verlegde btw (4a rechts). Per saldo betaalt de ondernemer niets. De code is `INKOOP-INVOER-VERLEGD-21` of `-09`; niet-aftrekbare
  verlegde btw weigert de kern (Hulp nodig). De toevoegingen aan de douanewaarde (art. 19 lid 2 e.v.) blijven `ONBEKEND`: de app bepaalt ze niet. Onder de KOR weigert de app (art. 23 lid 5, K03). Een MRN wordt één keer geboekt.
- **Tegenrekening:** de douanewaarde wordt als kosten (of voorraad) geboekt tegen een door de gebruiker gekozen tegenrekening (bijvoorbeeld een tussenrekening invoer of crediteuren). De leveranciersfactuur boekt de gebruiker
  zonder btw tegen dezelfde tussenrekening; het verschil tussen factuur en douanewaarde (vracht, verzekering) blijft daar staan en wordt met de hand weggeboekt. Dat is een keuze van de regisseur, geen bron.
- **Bron:** zie K2-INVOER-1. Zekerheid **HOOG** voor de rubrieken 4a en 5b, **MIDDEL** voor de tegenrekeningkeuze.

### K2-PERIODE-2 — omschrijving P09

- `data/belasting/btw-controlepunten.csv` P09 volgt nu art. 13 lid 3 Wet OB 1968 (vroegste van de factuurdatum en de 15e dag van de maand na de levering), zoals de kern sinds K2-PERIODE-1 toetst.

## 32. Kassa: de btw in de dagboeking is de som van de btw per bonregel (KASSA-2, review 09-11-2026)

### KASSA-BTW-1 — methode van de btw in de dagboeking

- **Vraag:** welke btw boekt de kassa bij de dagafslag: de som van de btw per bonregel, of de btw opnieuw berekend over de
  omzetsom per tarief?
- **Besluit:** de **som van de btw per bonregel** (HALF_UP per regel, `CLAUDE.md` §0.6 I2). De boeking krijgt per omzetgroep één
  grondslagregel met het netto-bedrag en per btw-code **één btw-regel** met die som; de boekingskern berekent daar niets over opnieuw. De
  uitzondering "HALF_UP op het totaal per tarief" (I2, btw-uitzondering, besluit KV-B4) geldt **alleen** als de administratie die methode
  kiest; de kassa ondersteunt die keuze niet en gebruikt altijd de methode per regel. Eerdere aanpak (kern rekent 21% over de groepssom,
  verschil naar een afrondingsrekening) is vervallen: bij 1000 bonregels van € 1,99 incl. 21% gaf zij € 344,40 btw tegen € 350,00 op de bonnen en
  schoof € 5,60 naar de omzet.
- **Controle:** de kern toetst per groep dat de som van de btw binnen de afronding per regel ligt van grondslag × tarief (`controleer_btw_groep`:
  hoogstens € 0,01 per bonregel plus € 0,01); een groter verschil blokkeert de boeking.
- **Bron en zekerheid:** eigen policy I2 en het besluit van de operator KV-B4 (`docs/BESLUITEN-FISCAAL.md` §14); de onderliggende wetsbepalingen
  (Uitvoeringsbesluit OB 1968 art. 5a; Besluit administratieve verplichtingen OB 3.3.5) zijn hier **niet opnieuw** geraadpleegd: zekerheid `MIDDEL`.
  Of een kassa-dagomzet per tarief voldoet aan de eisen aan een kasadministratie is **niet onderzocht** (`ONBEKEND`).
- **Gebouwd:** `boekhoud_bedrijfsvoering::kassa::{boekingsregels, controleer_btw_groep}`, `Praktijk::boek_kassa_dag`.

## 33. Onderzoek OPEN-2, OPEN-3, OPEN-4 en OPEN-6 (FISC-OPEN-2 t/m FISC-OPEN-6, 12-11-2026)

Aanleiding: `docs/BESLUITEN.md` §132 (OPEN-2, OPEN-3, OPEN-4, OPEN-6). Onderzoek op 12-11-2026 in bronnen van de
Belastingdienst (rangorde CLAUDE.md §6.1, PART-9/PART-12). Gebruikte bronnen, met jaartal:

- **HB-LH-2026-10**: Handboek Loonheffingen 2026, versie oktober 2026 (LH 022-1T62FD),
  https://download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t62fd.pdf — jaar 2026.
- **BD-AUTO-2026**: belastingdienst.nl, *Bijtelling privégebruik auto 2026*,
  https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/winst/inkomstenbelasting/veranderingen-inkomstenbelasting-2026/bijtelling-privegebruik-auto-2026 — jaar 2026.
- **BD-TOEL26-10**: Toelichting bij de btw-aangifte (omzetbelasting) 2026, versie oktober 2026 (OB 073-1T63FD),
  https://download.belastingdienst.nl/belastingdienst/docs/toelichting_bij_btw_aangifte_ob0731t63fd.pdf — jaar 2026.
- **BUA**: Besluit uitsluiting aftrek omzetbelasting 1968, BWBR0002636, *geldend van 23-02-2019 t/m heden*
  (geraadpleegd 12-11-2026; geen nieuwere versie getoond), https://wetten.overheid.nl/BWBR0002636/2019-02-23 — geldt dus voor 2026.

### FISC-OPEN-2 — Bijtelling auto van de zaak per loontijdvak en voor een deel van een tijdvak

**Vraag.** Hoe wordt de bijtelling berekend bij een loontijdvak van 4 weken, een week of een kwartaal, en als de auto
in de loop van een tijdvak ter beschikking komt of vervalt?

**Citaten (HB-LH-2026-10 §23.3.3, p. 394–395).**
- "U berekent altijd eerst een bedrag op kalenderjaarbasis. Daarna telt u per loontijdvak een tijdsevenredig deel van
  dit jaarbedrag bij het loon van uw werknemer."
- "Mag u in de loop van het kalenderjaar het kortingspercentage niet langer gebruiken, dan past u tot dat moment het
  kortingspercentage toe en daarna het dan geldende percentage. U maakt dus 2 berekeningen [...]"
- "Voor de berekening van het tijdsevenredige deel rondt u rekenkundig af. In situaties waarin wijzigingen in de
  bijtelling in de loop van een loontijdvak optreden, moet u de omvang van de bijtelling in dat tijdvak
  tijdsevenredig berekenen. Dit doet u door een berekening te maken op basis van het aantal kalenderdagen in dat
  tijdvak."
- Voorbeeld 2: "Bij een loontijdvak van een maand is de bijtelling per loontijdvak € 1.033,33 (€ 12.400 : 12). Bij een
  loontijdvak van 4 weken is de waarde van het privégebruik per loontijdvak € 953,84 (€ 12.400 : 13)."
- Ter vergelijking, HB-LH-2026-10 §9.3.1 (jonggehandicaptenkorting): "Gebruikt u de maandtabel, de vierwekentabel, de
  weektabel, de dagtabel of de kwartaaltabel, dan is de korting 1/12, 1/13, 1/52, 1/260, respectievelijk 1/4 deel."

**Besluit.**
1. Jaarbedrag eerst; per tijdvak: maand = jaarbedrag / 12 (**HOOG**), 4 weken = jaarbedrag / 13 (**HOOG**, voorbeeld 2).
2. Week = jaarbedrag / 52 en kwartaal = jaarbedrag / 4 (**MIDDEL**: afgeleid uit "tijdsevenredig deel" en de
   tijdvakbreuken van §9.3.1; voor de auto staat geen letterlijk week- of kwartaalvoorbeeld in het handboek).
3. Wijziging in de loop van een tijdvak (begin of einde van de terbeschikkingstelling, einde 60-maandentermijn, wissel
   van auto): tijdvakbedrag × kalenderdagen met de betreffende situatie / kalenderdagen in dat tijdvak (**HOOG** voor de
   methode). Afronden "rekenkundig" = HALF_UP op centen (I2).
4. **ONBEKEND**: of bij een 4-wekentijdvak met 5 weken (13e periode) of een week die over de jaargrens loopt een andere
   deling geldt; de functie weigert die gevallen met *Onbekend* tot nader onderzoek.

**Benodigde wijzigingen.** `crates/boekhoud-loon` (`auto_bijtelling`): tijdvakdelers 12/13/52/4 en de
kalenderdagenregel; tests met voorbeeld 1 (€ 604,17 en € 837,50) en voorbeeld 2 (€ 1.033,33 en € 953,84) van
§23.3.3. Geen wijziging in `data/loon/auto-bijtelling.csv` (rekenregel, geen tariefwaarde).

### FISC-OPEN-3 — Begin van de 60-maandentermijn (nulemissie)

**Citaten.** BD-AUTO-2026: "Deze periode gaat in op de 1e dag van de maand die volgt op de maand van eerste
toelating." HB-LH-2026-10 §23.3.4 (p. 396, rij 2021): "Deze termijn startte op de 1e dag van de maand die volgt op de
maand waarin de 1e toelating viel". Datum 1e toelating (§23.3.3): "de datum waarop het voertuig (waar ook ter wereld)
voor het eerst op de weg is toegelaten."

**Besluit (HOOG).** De termijn loopt van de eerste dag van de maand ná de maand van de datum 1e toelating, 60 hele
maanden. Voorbeeld: 1e toelating 15-03-2021 → termijn 01-04-2021 t/m 31-03-2026; vanaf 01-04-2026 geldt het percentage
van het handboek "na afloop van de 60 maandentermijn" (voor elektrische auto's 2021: 18% tot € 30.000, 22% daarboven).
De gebruiker voert de datum 1e toelating in; de app rekent de termijn zelf (OPEN-3 staat dat toe nu de regel letterlijk
is bevestigd). Binnen het tijdvak van de overgang geldt FISC-OPEN-2 punt 3.

**Benodigde wijzigingen.** `boekhoud-loon::auto_bijtelling`: einddatum termijn berekenen; test met de overgang
midden in 2026.

### FISC-OPEN-4 — Rubriek 3c (installatie/afstandsverkopen binnen de EU)

**Citaat (BD-TOEL26-10 p. 14).** "3c Installatie/afstandsverkopen binnen de EU — Vul hier de omzet in van: – het
monteren of installeren van goederen in een ander EU-land. Bij installatie en montage van goederen moet u btw betalen in
het EU-land waar de installatie of montage plaatsvindt. – afstandsverkopen als u geen gebruikmaakt van het
eenloketsysteem (One Stop Shop, OSS)". Voorwaarden afstandsverkoop: klant is "een particulier of een ondernemer die
alleen vrijgestelde goederen en diensten levert of een rechtspersoon die geen ondernemer is"; "U zorgt direct of
indirect voor het vervoer van de goederen naar uw klant vanuit Nederland."; "U hebt vorig jaar en/of dit jaar de
omzetdrempel voor afstandsverkopen en digitale diensten aan particulieren van € 10.000 overschreden." En: "Bij
afstandsverkopen [...] moet u btw betalen in het EU-land waar het vervoer van uw goederen eindigt."

**Besluit (HOOG).** In 3c komt alleen de omzet (linkerkolom, geen Nederlandse btw) van (a) montage/installatie van
goederen in een ander EU-land en (b) afstandsverkopen boven de drempel van € 10.000 zonder OSS. Afstandsverkopen
**met** OSS horen niet in 3c (niet in de Nederlandse aangifte; toelichting verwijst naar het eenloketsysteem).

**Benodigde datawijziging (nog niet uitgevoerd; bouw na dit besluit, OPEN-4).** Twee rijen in
`data/btw/btw-codes-2026.csv` (kolommen `code;naam;tarief;categorie;rubriek_btw_aangifte;voorbelasting_aftrekbaar;
btw_aangifte;grondslag;basisregel;geldig_van;geldig_tot;peilregel;status;opmerking`), bijvoorbeeld `EU-INSTALL`
en `EU-AFSTAND-ZONDER-OSS`, met `rubriek_btw_aangifte` = 3c, tarief 0% in de Nederlandse aangifte, `geldig_van`
2026-01-01, de wettelijke basisregel en status `geverifieerd` alleen voor de rubriek. **ONBEKEND**: de exacte
wettelijke basisregel (plaats-van-leveringsartikel Wet OB 1968) is in dit onderzoek niet letterlijk gelezen; die moet
bij het toevoegen uit wetten.overheid.nl worden geciteerd, anders blijft de rij `te-valideren`. Ook de code-namen en
de rekenkernkoppeling (`Rubriek::R3c`) vragen bouwwerk.

**Naschrift 25-11-2026.** De plaats-van-leveringsartikelen zijn gelezen: art. 3 lid 1 onderdeel f en
art. 5 lid 1 onderdelen a en b voor installatie, en art. 5a lid 1 onderdeel a, art. 2a lid 1
onderdeel w en art. 6k lid 1 onderdeel c voor afstandsverkoop. Beide rijen staan nu op
`geverifieerd`; zie `docs/btw-verificatie/EU-OSS-GROEP.md`.

### FISC-OPEN-6 — P13-grens personeelsvoorzieningen en het kantineforfait 1c

**Citaten.** BD-TOEL26-10 p. 16: "inkopen die u gebruikt voor personeelsvoorzieningen als het voordeel voor de
werknemer meer is dan € 227 per jaar. Bij de berekening of dit drempelbedrag wordt overschreden, mag u de eigen
bijdrage van werknemers niet aftrekken van de uitgaven." BUA **art. 4 lid 1** (niet art. 1): "Indien het totaal van de
aanschaffings- of voortbrengingskosten dan wel de kostprijs [...]" en "niet meer bedraagt dan € 227, blijven die
prestaties en dat deel van bedoeld verschil" buiten toepassing (per begunstigde per boekjaar, exclusief btw).

**Besluit (HOOG).** De grens is € 227 per begunstigde per boekjaar voor 2026. De grondslag is BUA art. 4 lid 1; de
verwijzing "art. 1" in de opdracht is onjuist (art. 1 bevat geen € 227). `data/belasting/btw-parameters.csv` rij
`grens_personeelsvoorzieningen` is op `geverifieerd` gezet met beide citaten. Het eerder gemelde punt D-03.1 ("per
boekjaar per belanghebbende") blijft gelden voor de P13-tekst.

**Kantineforfait 1c (HOOG voor de rekenregel).** BD-TOEL26-10 p. 11: "Vul deze vraag in als u een sportkantine hebt en
u ervoor kiest om een forfaitair btw-tarief van 13% te betalen over uw totale kantineontvangsten inclusief btw." Het
commentaar in `crates/boekhoud-core/src/btw_aangifte.rs` (btw-kolom 1c: "13% van de totale kantineontvangsten inclusief
btw") stemt letterlijk overeen. De verwijzing naar het besluit (Besluit 2013/2018, 13/100) is **MIDDEL**: alleen via
zoekresultaten gezien (stcrt-2013-35894, stcrt-2018-68658, verhoging naar 13/100 per 01-01-2019), de tekst is in dit
onderzoek niet gelezen; de grens van de kantineontvangsten en de voorwaarden van dat besluit zijn **ONBEKEND** voor 2026.

## 34. Eén cent verschil in voorbeeld 2 van het Handboek Loonheffingen 2026 §23.3.3 (FISC-OPEN-2a, 12-11-2026)

**Vraag.** Voorbeeld 2 in §23.3.3 noemt € 12.400 : 13 = € 953,84 als bijtelling per vierwekentijdvak. Dezelfde paragraaf schrijft "rekenkundig afronden" voor; 12.400 / 13 = 953,846… geeft dan € 953,85.

**Besluit (regisseur, op onderzoek).** De app volgt de tekst van het voorschrift: HALF_UP op centen, dus € 953,85. € 953,84 is alleen te verklaren door afkappen na twee decimalen (953,84 × 13 = 12.399,92, dus een ander jaarbedrag verklaart het niet); dat is in strijd met de tekst. Volgens SB-2b geldt bij een keuze HALF_UP. Het verschil met het voorbeeld staat als aanname in het rekenpad.

**Zekerheid.** MIDDEL: de tekst is letterlijk (HOOG), maar dat het voorbeeld een fout is, is afgeleid.

**Bron.** Handboek Loonheffingen 2026, uitgave oktober 2026 (LH 022-1T62FD), §23.3.3: https://download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t62fd.pdf

**Bevestigd door twee onafhankelijke reviews** (bouwagent en loonheffingsreview, 12-11-2026). De operator kan dit besluit overrulen (§6.1 punt 5).

## 35. Onderzoek OPEN-15: bijtelling en minimumloon, kantineforfait 1c, RGS-code 1795 (FISC-OPEN-15a t/m 15c, 13-11-2026)

Opdracht: besluit operator OPEN-15 (`docs/BESLUITEN.md`, 13-11-2026). Onderzoek op 13-11-2026 in officiële bronnen
(§6.1). Citaten zijn letterlijk overgenomen van de genoemde pagina's.

### FISC-OPEN-15a — Telt de bijtelling auto van de zaak mee voor minimumloon, vakantiegeld en pensioen?

**Vraag.** Hoort de fiscale bijtelling privégebruik auto (loon in natura voor de loonheffingen) bij het loon voor
(1) het wettelijk minimumloon, (2) de minimumvakantiebijslag en (3) de pensioengrondslag?

**Bron.** Wet minimumloon en minimumvakantiebijslag (BWBR0002638), versie geldend van 01-07-2026 t/m heden,
geraadpleegd 13-11-2026: https://wetten.overheid.nl/BWBR0002638/2026-07-01

- Art. 6 lid 1: "Voor de toepassing van het bij of krachtens deze wet bepaalde worden onder loon verstaan de geldelijke
  inkomsten uit hoofde van de dienstbetrekking, met uitzondering van:" (gevolgd door onder meer a. vakantiebijslagen).
- Art. 15 lid 1: "De werknemer heeft jegens de werkgever recht op een vakantiebijslag ten minste tot een bedrag van 8%
  van zijn ten laste van de werkgever komende loon, [...]"
- Art. 15 lid 3 rekent alleen beloningen van derden die deel uitmaken van de arbeidsvoorwaarden tot dit loon.

**Besluit.**
1. **Minimumloon:** de bijtelling telt **niet** mee. Het loon voor de Wml is "geldelijke inkomsten"; de bijtelling is
   een fiscale waardering van privégebruik, geen geldelijke inkomst. Geen instelling: de app toetst het minimumloon op
   het brutoloon in geld zonder bijtelling.
2. **Minimumvakantiebijslag (8%):** de wettelijke grondslag is "loon" in de zin van art. 6, dus **zonder** bijtelling.
   Een cao of arbeidsovereenkomst kan een ruimere grondslag geven; daarom een **instelling per werkgever**
   "bijtelling telt mee voor vakantiegeld", standaard **nee**.
3. **Pensioen:** de grondslag volgt uit de pensioenregeling; er is geen wettelijke regel gevonden. **Instelling per
   werkgever** "bijtelling telt mee voor de pensioengrondslag", standaard **nee**.

**Zekerheid.** Minimumloon en minimumvakantiebijslag: MIDDEL (de wettekst is letterlijk, de toepassing op de bijtelling
is afgeleid uit "geldelijke inkomsten"; een Belastingdienst- of SZW-tekst die dit voor de bijtelling uitdrukkelijk zegt,
is niet gelezen). Pensioen: LAAG (afhankelijk van de regeling; daarom alleen een instelling met behoudende standaard).

**Benodigde wijzigingen.** `crates/boekhoud-loon` en de salarisadministratie: minimumloontoets zonder bijtelling;
twee werkgeverinstellingen (standaard nee) met auditregel. Geen `data/`-wijziging. Nog te bouwen (`ONTWERP`).

### FISC-OPEN-15b — Kantineforfait rubriek 1c: besluit, voorwaarden en grens

**Bronnen.**
- Besluit van 18-12-2013, BLKB 2013/2001M, "Omzetbelasting. Fondswerving en kantines", Stcrt. 2013, 35894:
  https://zoek.officielebekendmakingen.nl/stcrt-2013-35894.html — onderdeel 2.1.2.
- Wijzigingsbesluit Stcrt. 2018, 68658 (in werking 01-01-2019): https://zoek.officielebekendmakingen.nl/stcrt-2018-68658.html
- Wijzigingsbesluit Stcrt. 2021, 48149: https://zoek.officielebekendmakingen.nl/stcrt-2021-48149.pdf (niet volledig gelezen).
- Toelichting bij de btw-aangifte 2026 (OB 073-1T63FD) p. 11, al vastgelegd in FISC-OPEN-6 (BD-TOEL26-10).

**Citaten.**
- Stcrt. 2018, 68658: "Dit percentage bedraagt met ingang van 1 januari 2019: 13" en "Van 1 januari 2013 tot
  1 januari 2019 bedroeg het percentage 11,5". Ook: "In onderdeel 3. vervalt voorwaarde d." (dat onderdeel 3 gaat over
  evenementen, niet over de kantine).
- Toelichting 2026 p. 11: "Vul deze vraag in als u een sportkantine hebt en u ervoor kiest om een forfaitair btw-tarief
  van 13% te betalen over uw totale kantineontvangsten inclusief btw." Dit stemt overeen met het besluit (13%).
- Stcrt. 2013, 35894 onderdeel 2.1.2 (samengevat uit de gelezen tekst): de goedkeuring geldt voor sportverenigingen
  waarvan de primaire activiteiten zijn vrijgesteld, als de kantineontvangsten het grensbedrag van art. 11 lid 1
  onderdeel v Wet OB 1968 overschrijden, en op voorwaarde dat de kantine wordt "geëxploiteerd als een normale
  nevenactiviteit" (onderdeel 2.1.1). Grondslag zijn de totale kantineontvangsten, inclusief opbrengst van
  speelautomaten.

**Besluit.**
1. Het tarief van 13% over de totale kantineontvangsten inclusief btw is bevestigd (HOOG).
2. De voorwaarden (sportvereniging met vrijgestelde primaire activiteiten, kantine als normale nevenactiviteit,
   ontvangsten boven het grensbedrag van art. 11 lid 1 onderdeel v) zijn een **verklaring van de gebruiker**: het scherm
   van OPEN-5 vraagt bij het inschakelen per administratie een bevestiging van deze drie voorwaarden, met auditregel.
   De app toetst de voorwaarden niet zelf.
3. Het **bedrag van het grensbedrag** van art. 11 lid 1 onderdeel v voor 2026 is **ONBEKEND**: het staat in de wet of
   het Uitvoeringsbesluit OB 1968 en is niet letterlijk gelezen (secundaire bronnen noemen bedragen; die zijn geen
   bewijs, §6.1 PART-9). Daarom geen blokkade op een bedrag.
4. Administratieve eisen: in onderdeel 2.1.2 staan er geen. De gelezen wijziging van 2021 en de geconsolideerde tekst
   per 2026 zijn niet volledig gelezen: of er sindsdien voorwaarden zijn bijgekomen of vervallen is **ONBEKEND**.

**Zekerheid.** Tarief: HOOG. Voorwaarden: MIDDEL (letterlijk uit 2013, latere wijziging van 2021 niet volledig gelezen).
Grensbedrag 2026: LAAG/ONBEKEND.

**Benodigde wijzigingen.** Scherm OPEN-5: bevestiging van de voorwaarden. Geen `data/`-wijziging: rubriek 1c in
`data/belasting/btw-aangifte-rubrieken.csv` (2026, 13%) is al `geverifieerd`.

### FISC-OPEN-15c — RGS-code van rekening 1795

**Vraag.** Welke RGS 3.8-code hoort bij `1795` Herwaardering vreemde valuta (`data/grootboekschema/grootboekschema-zzp.csv`)?

**Onderzoek.** Rekening 1795 is een balansrekening voor de herwaardering van **openstaande posten** in vreemde valuta
(debiteuren én crediteuren; zie `crates/boekhoud-app/src/tests_valuta.rs`). `data/rgs/rgs-taxonomie-structuur.csv`
(RGS 3.8) kent valutacodes alleen in de winst-en-verliesrekening (`WFbeWis`, `WFbeWisWis`, `WBedAdlVal`) en voor de
herwaarderingsreserve (`BEivHer*`, eigen vermogen; past niet bij openstaande posten). Er is geen balanscode voor
koersherwaardering van vorderingen of schulden gevonden; een zoekopdracht op referentiegrootboekschema-bronnen leverde
geen code op.

**Besluit.** De RGS-code van 1795 blijft **ONBEKEND**. Een code verzinnen (bijvoorbeeld `BVorDebHad`) zou het saldo
verkeerd indelen zodra de herwaardering crediteuren betreft. De uitzondering in `crates/boekhoud-core/tests/seed_data.rs`
en `crates/boekhoud-core/src/tests_kvk_taxonomie.rs` blijft staan.

**Zekerheid.** LAAG (geen bron gevonden).

**Benodigde wijzigingen.** Geen. Mogelijke vervolgstap (besluit operator nodig): 1795 splitsen in een herwaardering
debiteuren en crediteuren, zodat elk deel de RGS-code van de onderliggende post kan krijgen.

**Aanvulling 13-11-2026 (besluit operator OPEN-18, `docs/BESLUITEN.md` §142).** Opgelost door de splitsing: 1795 is
vervangen door `1205` Herwaardering vreemde valuta debiteuren (`BVorDebHad`) en `2005` Herwaardering vreemde valuta
crediteuren (`BSchCreHac`); beide codes staan letterlijk in `data/rgs/rgs-taxonomie-structuur.csv` (RGS 3.8). De
indeling zelf is `te-valideren`. De uitzonderingen in de seed-test en de KvK-taxonomietest zijn vervallen. De tekst
hierboven blijft ongewijzigd als verslag van het onderzoek.

De operator kan deze besluiten overrulen (§6.1 punt 5).

## 42. Inkoop in vreemde valuta, kasstelsel en de afronding van de afdracht loonheffingen (K7-F4, SAL-AFR-1, onderzoek 15-11-2026)

**Status:** onderzoek van de agent (CLAUDE.md §6.1); operator kan overrulen.

### K7-F4 — Inkoop in vreemde valuta en het kasstelsel
- **Vraag:** tegen welke koers rekent de ondernemer de btw op een **inkoop**factuur in vreemde valuta om voor de
  aftrek (art. 15), en hoe werkt het kasstelsel (art. 26) bij een factuur in vreemde valuta?
- **Onderzoek:** art. 8 lid 6 Wet OB (wetten.overheid.nl, toestand 01-01-2026, gelezen 15-11-2026) regelt de
  omrekening van "gegevens voor het bepalen van de vergoeding" in een andere munteenheid: de laatst genoteerde
  verkoopkoers op het tijdstip waarop de belasting verschuldigd wordt, of de laatst bekendgemaakte ECB-koers. Dat is
  de kant van de leverancier. Art. 15 lid 1 onder a geeft aftrek van de belasting die andere ondernemers op een
  factuur in rekening brachten; een bepaling over de omrekening van een factuur in vreemde valuta voor de aftrek is in
  deze ronde **niet gevonden** (art. 15 en art. 26 waren via de ophaaltool niet volledig te lezen; een zoekronde op
  belastingdienst.nl gaf alleen secundaire bronnen).
- **Besluit:** de omrekeningskoers voor de aftrek en de werking van het kasstelsel bij vreemde valuta blijven
  `ONBEKEND`. Een inkoopfactuur krijgt daarom **geen** valutagegevens en er komt geen scherm voor inkoop in vreemde
  valuta (K7-6 blijft gelden). Een webscherm zou ook eerst een Stitch-ontwerp vragen (§4.12).
- **Afstemming bij de samenvoeging van PR #1130 (17-11-2026):** dit onderzoek kende het operatorbesluit K7-inkoop van
  12-11-2026 (§39 hieronder, toen nog op een andere tak) niet. Dat besluit gaat voor (`docs/BESLUITEN.md` §206,
  MERGE-1130-2, ter bevestiging door de operator); de tekst hierboven blijft als onderzoeksverslag staan.
- **Zekerheid:** `HOOG` voor art. 8 lid 6 (verkoopkant); `LAAG`/`ONBEKEND` voor de aftrek en het kasstelsel.
- **Bronnen:** https://wetten.overheid.nl/BWBR0002629/2026-01-01 (art. 8 lid 6, art. 15 lid 1 a).

### SAL-AFR-1 — Afronding van de afdracht loonheffingen
- **Vraag:** wordt de afdracht loonheffingen op hele euro's afgerond, en hoe?
- **Bron:** Handboek Loonheffingen 2026, versie maart 2026, §13.2.6 "Bedragen afronden in uw aangifte"
  (https://download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t61fd.pdf, gedownload
  15-11-2026; SHA-256 van dit bestand `ee0f0a99…f89e`, wijkt af van de hash in `tools/loon/bronnen.json`, dus een
  andere uitgave van hetzelfde jaar): "In het collectieve deel van uw aangifte mag u alleen bedragen in hele euro's
  invullen. … U telt bij deze rubrieken de bedragen van de werknemersgegevens op, inclusief centen. Het totaalbedrag
  rondt u af op hele euro's. … U mag in elke collectieve rubriek afronden in uw voordeel." en "Het bedrag dat u moet
  betalen, moet gelijk zijn aan de optelling van alle loonheffingen plus of min het saldo van alle correcties."
- **Besluit:** de afdracht is precies het te betalen bedrag van de aangifte (het saldo van het collectieve deel, in
  hele euro's). De app rondt de collectieve rubrieken rekenkundig af (SF-20 stap 21, SB-2b: het voorschrift laat een
  keuze, dan geldt HALF_UP) en het betaalbestand neemt dat saldo ongewijzigd over (`maak_betaalbestand_afdracht`).
  Het verschil tussen de loonheffingen in centen in het grootboek en de afdracht in hele euro's wordt **niet
  automatisch** geboekt: voor de boeking van dat afrondingsverschil is geen bron gevonden (`ONBEKEND`); het blijft
  zichtbaar op de rekening van de af te dragen loonheffingen en de gebruiker boekt het zelf.
- **Zekerheid:** `HOOG` voor de afronding van de aangifte en het te betalen bedrag; `ONBEKEND` voor de boeking van
  het afrondingsverschil.

## 36. Btw per tijdvak in de rapportbouwer (RAP-BTW-1, 15-11-2026)

**Vraag.** Welk bedrag toont het rapport *Btw per tijdvak door de tijd*, en welk tijdvak geldt als de instelling in de
loop van de periode verandert?

**Onderzoek.** Het formulier van de btw-aangifte kent het totaal te betalen of terug te vragen als 5a min 5b na
afronding op hele euro's; dat is in dit project al beoordeeld op onderzoek in RA-22 (A4) en wordt door de kern als
`BtwAangifte.totaal` berekend. Het aangiftetijdvak en de afronding zijn een instelling met geldigheidsdatum
(`BtwInstelling.geldigVan`, RA-19; I3).

**Besluit.** Per tijdvak dat in de rapportperiode begint, toont het rapport het totaal van de kern (RA-22) en de
rubrieken 5a en 5b in hele euro's, met tijdvak en afronding uit de instellingsversie die op de eerste dag van de
maand gold. Is het totaal `onbekend`, dan blijft de waarde leeg en de richting "Onbekend". Geldt voor een maand geen
versie, dan weigert het rapport met een melding; er wordt geen tijdvak aangenomen (G4). Het rapport rekent zelf geen
btw (I5); de bouwer telt alleen op.

**Zekerheid.** HOOG voor het bedrag (afgeleid van RA-22, dat letterlijk op de bron berust); MIDDEL voor de keuze dat
de versie op de eerste dag van de maand bepalend is (afgeleid van I3).

**Benodigde wijzigingen.** `apps/web/src/rapportbouwer/bronnen.ts` (bron `btw-tijdvakken`, `btwTijdvakkenIn`),
`sjablonen.ts`, `docs/RAPPORTAGE-FO.md`. Geen `data/`-wijziging.
## 37. Kassa: eisen van de Belastingdienst aan een afrekensysteem (KASSA-FISC-1 t/m KASSA-FISC-4, 15-11-2026)

**Vraag.** Welke eisen stelt de Belastingdienst aan een kasadministratie en een kassasysteem (kasstaat/dagstaat,
bewaarplicht, correcties, btw per tarief in de dagafslag, export) en wat geldt voor contante betalingen?

**Bronnen (geraadpleegd 15-11-2026; jaartal van elke bron vastgesteld).**
- Belastingdienst, *Het kassasysteem in uw bedrijf*, uitgave september 2013, ON 200-1Z*5FD,
  <https://download.belastingdienst.nl/belastingdienst/docs/uw_bedrijf_en_het_kassa_on2001z5fd.pdf>.
- Belastingdienst, *Handreiking voor een betrouwbaar afrekensysteem*, ON 201-1Z*1FD (september 2023, met de Stichting
  Betrouwbare Afrekensystemen), <https://download.belastingdienst.nl/belastingdienst/docs/handreik-betrouw-afrekensystm_on2011z1fd.pdf>.
- Belastingdienst, *Beroepsgroepen voor de Wwft* (aan- en verkopers van goederen), pagina geraadpleegd 15-11-2026,
  <https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/aangifte_betalen_en_toezicht/wwft-voorkomen-van-witwassen-en-terrorismefinanciering/beroepsgroepen>.

**Wat de bronnen letterlijk eisen of noemen (samengevat, met de plaats).**
1. Art. 52 lid 1 AWR is een open norm; de gegevens van het kassasysteem horen bij de administratie; bewaartermijn
   zeven jaar (brochure 2013 p. 4; handreiking §1.3 en §2.1 punt 3).
2. Transacties **doorlopend genummerd**; correcties blijven zichtbaar door **tegenboekingen** die naar de
   oorspronkelijke transactie verwijzen; verwijderen zonder vastlegging is niet toegestaan; transacties en
   tegenboekingen dragen het id van de medewerker, tijd, datum en een code voor het soort boeking (handreiking §2.2
   punt 1 en 6, §3.1).
3. Wijzigingen van **prijzen en btw-percentage** worden bewaard (brochure 2013 p. 4; handreiking §3.4
   "Systeeminstellingen en stambestanden … bevatten ook de historie").
4. Rapportages: dagafsluitingen, omzet per **(btw-)categorie** en per betaalmethode, kasverschillen,
   uitzonderingsrapportage (retouren, foutbonnen, dagen zonder omzet); elk rapport bevat de **parameters** waarmee
   het is opgebouwd (handreiking §3.4).
5. De gegevens in detail bewaren (niet verdichten) en binnen redelijke termijn in een leesbaar formaat aanleveren
   (brochure 2013 p. 4; handreiking §3.3, §3.4). De handreiking noemt de **Auditfile Afrekensystemen (XAA)**; de
   specificatie staat op de OBD-site van de Belastingdienst achter een registratie en is in deze sessie **niet**
   ingezien.
6. Hashing van transacties en off-site back-up worden als voorbeelden en waarborgen genoemd (handreiking §2.2,
   §3.2, §3.3), niet als voorschrift voor elk systeem.
7. Wwft: bij een **contante betaling van € 10.000 of meer** doet een aan- en verkoper van goederen
   cliëntenonderzoek en meldt hij een ongebruikelijke transactie bij een vermoeden van witwassen; onder € 10.000
   of niet contant hoeft niets (Belastingdienst, *Beroepsgroepen voor de Wwft*). Een **verbod** op contante
   betalingen vanaf € 3.000 noemt die pagina niet; een secundaire bron noemt het wel, maar dat is niet
   geverifieerd (`ONBEKEND`).

**Besluiten.**

| ID | Besluit | Zekerheid |
|---|---|---|
| KASSA-FISC-1 | De kassa toont bij een contante bon van € 10.000 of meer een melding over de Wwft-plicht; zij weigert de bon niet (geen bron voor een verbod). De grens staat met bron in `crates/boekhoud-app/src/kassa.rs` (`WWFT_CONTANT_GRENS`). | HOOG (grens letterlijk in de bron); verbod € 3.000: ONBEKEND |
| KASSA-FISC-2 | Correctie van een bon gebeurt alleen met een **tegenbon** in een eigen doorlopende reeks die naar bon en bonregel verwijst; de bon blijft onwijzigbaar (KASSA-8). Elke nieuwe bon en tegenbon draagt de medewerker en het tijdstip. | HOOG (letterlijk handreiking §2.2, §3.1) |
| KASSA-FISC-3 | Het **Z-rapport** toont omzet en btw **per btw-code** (verkopen min retouren, btw als som per regel; §32), per betaalwijze, de retouren, het kasverschil, de kostprijs en de **parameters** (administratie, tijdstip van afsluiten, bon- en retourbonnummers); dagen zonder omzet worden vastgelegd. | HOOG (handreiking §3.4) |
| KASSA-FISC-4 | De detailgegevens zijn te **exporteren als CSV** (UTF-8, `;`, elke bon- en retourregel met nummer, soort, datum, tijdstip, medewerker, betaalwijze, btw-code, tarief en bedragen, voorafgegaan door de parameters). Het auditlog van een artikelwijziging bevat de oude en nieuwe prijs en btw-code. De **XAA** is niet gebouwd: de specificatie is niet ingezien (`ONBEKEND`). Een hashketen over de bonnen is niet gebouwd (voorbeeld, geen eis); de onwijzigbaarheid volgt uit de triggers en de auditketen. | MIDDEL (CSV is "leesbaar formaat", de keuze voor CSV in plaats van XAA is afgeleid) |

**Aanvulling 17-11-2026 (KASSA-R3-5, geen wijziging van KASSA-FISC-4).** De specificatie is nu ingezien: het pakket
*Auditfile Afrekensystemen XAA v3.24* van de Belastingdienst (29-06-2023,
<https://odb.belastingdienst.nl/documentatie/auditfile-afrekensystemen-xaav3-24/>, zip
<https://odb.belastingdienst.nl/wp-content/uploads/2025/08/XAA3.24.zip>) met schema XAA 3.2 en specificatie 3.21
(22-08-2018). Zekerheid `HOOG` voor de structuur (letterlijk het XSD). Hoofdstuk 6 van de specificatie eist een
XAdES-handtekening met een PKIoverheid-certificaat van de leverancier van het afrekensysteem; dat certificaat is er
niet, dus de export is een onondertekende auditfile (`ONBEKEND` of de Belastingdienst die aanvaardt). De CSV blijft.

**Benodigde wijzigingen.** Migratie 374 (medewerker, tegenbon, retour- en kostprijstotalen op de dag); `kassa_z_rapport`,
`exporteer_kassa`, de Wwft-melding en de uitgebreide auditregel in `boekhoud-app`/`boekhoud-infra`. Geen `data/`-wijziging.

**Wat de app niet claimt.** De app is **geen** gecertificeerd afrekensysteem (keurmerk) en maakt daar geen claim over;
of de inrichting voor een bepaalde onderneming voldoet, hangt volgens de handreiking af van aard, omvang en
complexiteit van het bedrijf.

## 38. Beleggingen overnemen: koersleeftijd, vreemde valuta en peiljaar (BELEG-7, onderzoek 16-11-2026)

Vraag van de operator (opdracht 16-11-2026, vervolg op BELEG-6 in `docs/BESLUITEN.md`): (A) schrijft de Belastingdienst
of de wet een maximale ouderdom van een koers voor bij de waardering op 1 januari, of een andere waarderingsregel bij
een ontbrekende koers? (B) In welke box 3-categorie valt een bezit in vreemde valuta, en hoe wordt het naar euro
omgerekend? (C) Welke peildatum geldt voor welk jaar?

**Onderzoek.** Bronnen in deze sessie geraadpleegd op 16-11-2026; het jaartal staat bij elke bron (PART-9, PART-12).

1. **Belastingdienst, *Fiscale informatie 2026*, hoofdstuk 13 *Bezittingen en schulden (box 3)*** (jaar 2026),
   `https://www.belastingdienst.nl/wps/wcm/connect/fisin/fisin2026/bezittingen_en_schulden_box_3_`:
   - §13.3 (*Let op!*): "Hebt u op 1 januari bezittingen in een andere valuta dan euro's? Reken deze dan om naar euro's.
     Gebruik hiervoor de wisselkoers van 1 januari 2026. U kunt deze vinden op de website van de Europese Centrale Bank."
     Dezelfde regel staat in §13.4 voor schulden.
   - §13.3.3 *Bankrekeningen*: "Bij bankrekeningen gaat het om de waarde van uw bank- en spaartegoeden en premiedepots op
     1 januari 2026. Het gaat hier ook om rekeningen buiten Nederland." Een aparte regel voor rekeningen in vreemde
     valuta staat er niet.
   - §13.3.4.1: genoteerde effecten (Euronext Amsterdam) tegen "de slotwaarden uit de Officiële Prijscourant die is
     uitgegeven door Euronext Amsterdam N.V. op de peildatum. Op 1 januari 2026 is dat de slotwaarde over 2025." Niet
     genoteerde effecten tegen de waarde in het economisch verkeer op 1 januari 2026.
   - §13.3.8 *Contant geld*: "Hebt u buitenlands contant geld? Reken dan om naar de euro. Gebruik daarbij de koers op
     1 januari 2026." §13.3.10 noemt onder overige bezittingen "virtuele betaalmiddelen, zoals bitcoins".
   - Een **maximale ouderdom** van een koers noemt het hoofdstuk niet.
2. **Belastingdienst, *Fiscale informatie 2025*, hoofdstuk 13** (jaar 2025, ter vergelijking),
   `https://www.belastingdienst.nl/wps/wcm/connect/fisin/fisin2025/bezittingen_en_schulden_box_3_`: dezelfde regels met
   "de wisselkoers van 1 januari 2025" en "Op 1 januari 2025 is dat de slotwaarde over 2024".
3. **Wet inkomstenbelasting 2001**, wetten.overheid.nl BWBR0011353, versie *geldend van 01-01-2026 t/m 20-02-2026*
   (jaar 2026; de wijziging per 21-02-2026 met terugwerkende kracht tot 01-01-2025 raakt alleen de percentages van
   art. 5.2 lid 2):
   - art. 5.2 lid 1: de grondslag is de rendementsgrondslag "aan het begin van het kalenderjaar (peildatum)".
   - art. 5.2 lid 3: "onder banktegoeden verstaan: a. deposito's als bedoeld in artikel 1:1 van de Wet op het financieel
     toezicht en daarmee naar aard en strekking overeenkomende buitenlandse deposito's; […] c. contant geld; […]".
   - art. 5.19 lid 1: waarde in het economische verkeer; lid 3: "Indien de waarde van een bezitting of van een schuld op de
     peildatum niet kan worden bepaald, wordt die waarde bepaald op het naastbij gelegen tijdstip waarop dat wel mogelijk
     is."
   - art. 5.21: effecten in een aangewezen prijscourant: "de slotnotering die is vermeld in de prijscourant die betrekking
     heeft op de laatste beursdag van het voorafgaande kalenderjaar".
   - Een maximale ouderdom van een koers staat in de wet niet. De Uitvoeringsregeling IB 2001 is in deze sessie **niet**
     gelezen (`ONBEKEND` of daar iets over staat).
4. **ECB-referentiekoersen via Frankfurter** (de koersbron van BELEG-2; geraadpleegd 16-11-2026): een vraag naar
   2026-01-01 gaf de koers van **2025-12-31** terug, een vraag naar 2025-01-01 die van 2024-12-31. De ECB publiceert op
   1 januari dus geen referentiekoers; "de wisselkoers van 1 januari" is in de praktijk de laatste koers daarvoor.
   Dat is afgeleid uit het gedrag van de bron, niet uit een tekst van de Belastingdienst.
5. **Belastingdienst, *Hoeveel vermogen mag ik hebben om zorgtoeslag te krijgen?*** (jaar 2026; geraadpleegd 16-11-2026,
   geen datum van bijwerking op de pagina), `https://www.belastingdienst.nl/wps/wcm/connect/nl/zorgtoeslag/content/maximaal-vermogen-zorgtoeslag`:
   "Alleen het vermogen op 1 januari 2026 telt" en "U kunt in 2026 zorgtoeslag krijgen als uw vermogen op 1 januari 2026
   niet hoger is dan € 146.011." De zoekresultaten van belastingdienst.nl gaven dezelfde formulering voor kindgebonden budget en
   huurtoeslag 2026 ("op 1 januari 2026"); die pagina's zijn niet afzonderlijk geopend.
6. **Dienst Toeslagen, *Berekening zorgtoeslag 2025*** (PDF, jaar 2025, aangemaakt 10-02-2025),
   `https://download.belastingdienst.nl/toeslagen/docs/berekening_zorgtoeslag_tg0821z51fd.pdf`: "Als het (gezamenlijke)
   vermogen op 1 januari 2025 te hoog is, heeft uw klant het hele jaar geen recht op zorgtoeslag." en "Buitenlands vermogen
   telt ook mee." Ook: groene beleggingen tellen voor de toeslag wel mee.
7. **Belastingdienst, *Hoeveel vermogen mag ik hebben als ik toeslag krijg?*** (noemt 2026; geen datum van bijwerking),
   `https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/toeslagen/hoe_werken_toeslagen/kan_ik_toeslag_krijgen/vermogen/vermogen`:
   "Wat u wel en niet als vermogen moet meetellen, is hetzelfde als bij uw belastingaangifte." Een peildatum noemt deze pagina
   niet.

**Besluiten.**

| ID | Besluit | Zekerheid |
|---|---|---|
| BELEG-7-FISC-A | **Geen bron voor een maximale koersleeftijd.** De wet (art. 5.21) en de Belastingdienst (§13.3.4.1, 2026) schrijven voor genoteerde effecten de slotnotering van de **laatste beursdag van het voorafgaande jaar** voor; voor andere bezittingen de waarde in het economisch verkeer op de peildatum, en als die niet te bepalen is het **naastbij gelegen tijdstip** (art. 5.19 lid 3). Een getal in dagen staat nergens. De koersleeftijd wordt daarom een **instelling per administratie** met de behoudende standaard **7 dagen** (de waarde van BELEG-6a), toegestaan 1 t/m 31; het getal is `TE VALIDEREN`. | Regel: **HOOG** (letterlijk gelezen). Het getal 7: **LAAG** (geen bron) |
| BELEG-7-FISC-B | **Vreemde valuta is een banktegoed.** Contant geld en bankrekeningen (ook buitenlandse deposito's) zijn banktegoeden (art. 5.2 lid 3 onder a en c). De soort *Valuta* in de module Beleggingen is "contant of op een rekening"; de app stelt haar daarom voor als **banktegoed**. Staat het geld bij een partij die geen bank is (geen deposito in de zin van de Wft), dan is de indeling niet vastgesteld en kiest de gebruiker zelf; de dialoog zegt dat. Crypto blijft *overige bezittingen* (§13.3.10). | **HOOG** voor contant geld en bankrekeningen; **MIDDEL** voor de soort *Valuta* als geheel (de app weet niet bij welke partij het geld staat) |
| BELEG-7-FISC-C | **Omrekening naar euro met de ECB-koers van 1 januari**, en omdat de ECB op 1 januari niet publiceert, met de **laatste ECB-koers op of vóór de peildatum**, binnen de koersleeftijd. Zo werkte de kern al (BELEG-6e); dit besluit legt de grondslag vast. | Regel "wisselkoers 1 januari, ECB": **HOOG**. "Laatste koers ervoor": **MIDDEL** (afgeleid uit de bron) |
| BELEG-7-FISC-D | **Peildatum is 1 januari van het jaar van de rekenhulp**, voor box 3 (art. 5.2 lid 1) én voor de vermogenstoets van de toeslagen (bronnen 5 en 6: "het vermogen op 1 januari 2026" voor 2026, "op 1 januari 2025" voor 2025). Wat als vermogen meetelt is voor de toeslagen hetzelfde als bij de belastingaangifte (bron 7), met als bekende afwijking dat groene beleggingen wel meetellen. Alleen koersen en posities op of vóór die dag tellen. Art. 5.19 lid 3 staat een waarde op een **later** "naastbij gelegen tijdstip" toe; de app gebruikt die niet automatisch (opdracht operator: alleen koersen vóór of op de peildatum) en laat de gebruiker dan zelf een bedrag invullen. | Peildatum box 3: **HOOG**. Peildatum toeslagen: **HOOG** voor zorgtoeslag 2026 en 2025 (letterlijk gelezen), **MIDDEL** voor huurtoeslag en kindgebonden budget (alleen in zoekresultaten gezien). Waardering gelijk aan box 3: **MIDDEL** (algemene zin, geen regel per bezitting). Geen latere koers: keuze van de operator |

**Benodigde wijzigingen.** Kern `boekhoud_core::belegging_overname` (koersleeftijd als parameter, `koersleeftijd()`,
suggestie *banktegoeden* voor valuta), migratie `377_belegging_overname_instelling` (SQLite en MySQL), opslag en
use-cases in `boekhoud-infra` en `boekhoud-app`, de dialoog in `apps/web`. Geen `data/`-wijziging.

**Open (`ONBEKEND`).** (1) Of de Uitvoeringsregeling IB 2001 iets over koersen of wisselkoersen zegt (niet gelezen).
(2) De indeling van vreemde valuta bij een partij die geen bank is (bijvoorbeeld een betaal- of beleggingsinstelling).
(3) Of een slotnotering van een andere beurs dan Euronext Amsterdam gelijk wordt behandeld (art. 5.21 noemt een "bij
ministeriële regeling aangewezen prijscourant"; welke prijscouranten zijn aangewezen is niet onderzocht).
## 43. Loonparameters 2027: premies werknemersverzekeringen en minimumloon (onderzoek 17-11-2026)

### LOON27-PREMIES-1 — premies 2027 in `data/loon/premies.csv`

- **Vraag:** welke waarden voor 2027 (Aof, Awf, Ufo, Wko, Zvw werkgeversheffing en inhouding, gemiddeld premieloon, maximumpremieloon per tijdvak) kunnen nu in `data/loon/premies.csv`?
- **Besluit:** **geen rijen toegevoegd; alle waarden 2027 blijven `ONBEKEND`.** De Belastingdienst heeft ze nog niet gepubliceerd. De Nieuwsbrief Loonheffingen 2027 uitgave 2 (4-11-2026) zegt letterlijk: "Ook hebben we nog niet de bedragen en percentages die voor 2027 gaan gelden" en "De cijferbijlage voor 2027 publiceren we in december 2026." De cijferbijlage 2027 is op 17-11-2026 niet te downloaden (404 op `bijlage-nieuwsbrief-loonheffingen-2027-lh2091b71fd.pdf`, `b70fd` en `b73fd`).
- **Bronnen gezien:** (1) Belastingdienst, Nieuwsbrief Loonheffingen 2027, uitgave 2, 4-11-2026, `https://download.belastingdienst.nl/belastingdienst/docs/nieuwsbrief-loonheffingen-2027-lh2091t72fd.pdf` (SHA-256 `d26f2acce1b1449316a770b546938ce3581bf4dcd42ecddc8f63361b74380e15`; de in `tools/loon/bronnen.json` genoemde uitgave 1, `...t71fd.pdf`, geeft nu 404). (2) Belastingdienst ODB Loonheffingen Aangifte 2027v1.5 (bestaande bron ODB27, hash gelijk aan `bronnen.json`), `Rekenvoorschriften/4_tabellen eindh ed 2027_prinsjesdagversie_15sept2026.xlsx`, blad *Gegevens*: "Max. bijdrage-inkomen ZVW" 82547 en "Verlaagd ZVW percentage" 0,0502, Prinsjesdagversie, dus voorlopig. Deze twee zijn **niet** overgenomen: `premies.csv` kent geen soort voor een Zvw-grens los van `max_premieloon_*`, en of 82547 gelijk is aan het maximumpremieloon werknemersverzekeringen 2027 is niet vastgesteld (2026 gebruikt 79409). (3) Secundair, **niet gebruikt**: persberichten dat de Aof 2027 stijgt naar 6,67% (laag) en 8,03% (hoog); status `te-valideren`, geen bron van de Belastingdienst gezien.
- **Zekerheid:** HOOG dat de waarden nog niet zijn gepubliceerd (letterlijk in bron 1); voor de waarden zelf geen zekerheid (`ONBEKEND`).
- **Gevolg:** de test `premies_2027_ontbreken_nette_weigering` blijft gelden. Nieuwe rijen volgen na de cijferbijlage 2027 (december 2026), met de tweede controle uit `tools/loon/tweede-controle.csv`.

### LOON27-WML-1 — minimumloon 2027 in `data/loon/minimumloon.csv`

- **Vraag:** welke bedragen per 1-1-2027 en 1-7-2027 kunnen in `data/loon/minimumloon.csv`?
- **Gezien (niet in het bestand gezet):** Rijksoverheid, *Bedragen minimumloon 2027*, `https://www.rijksoverheid.nl/themas/werk/minimumloon/bedragen-minimumloon/bedragen-minimumloon-2027` (opgehaald 17-11-2026), "brutobedragen per 1 januari 2027": 21 jaar en ouder € 15,29; 20 jaar € 13,38; 19 jaar € 11,47; 18 jaar € 9,56; 17 jaar € 7,65; 16 jaar € 6,12; 15 jaar € 4,59. Per 1-7-2027: **niet gepubliceerd** (`ONBEKEND`). De Staatscourant-regeling voor 2027 is niet gevonden.
- **Besluit:** **nog niet in `minimumloon.csv`.** Reden: de rijen horen bij een parameterversie en gaan mee in de versiehash. De enige 2027-versie, `2027-prinsjesdag`, is uitgebracht en onveranderlijk (`crates/boekhoud-loon/tests/uitgebrachte_versies.rs`, SC-02); een rij erbij laat die test falen, en een rij onder een andere versie vraagt een nieuwe versie met volledige parameterset. Dat is een versiebesluit (`2027-definitief` na de cijferbijlage van december 2026), geen datatoevoeging. De 2026-rijen blijven onaangetast.
- **Zekerheid:** MIDDEL voor de zeven bedragen (één primaire regeringspagina, nog geen Staatscourant); de Rijksoverheid-pagina geldt ook voor de 2026-rijen als bron. Het bijbehorende generatorcommentaar in `tools/loon/genereer_parameters.py` ("op 20-10-2026 niet gepubliceerd") is hiermee achterhaald: de bedragen zijn sinds 17-11-2026 gepubliceerd.
- **Aanbeveling:** bij `2027-definitief` (december 2026) `WML27` aan `bronnen.json` toevoegen, 2027-rijen laten genereren en de tweede controle laten bevestigen. Opvallend: de jeugdpercentages 2027 (20 jaar 87,5%, 19 jaar 75%, 18 jaar 62,5%, 17 jaar 50%, 16 jaar 40%, 15 jaar 30%) wijken af van 2026; controleer dat tegen de Staatscourant voordat dit geverifieerd wordt.

## 44. Crypto: box 3, onderneming en btw (CRYPTO-FISC-1 t/m CRYPTO-FISC-5, onderzoek 17-11-2026)

Aanleiding: CRYPTO-1 (`docs/BESLUITEN.md`), ontwerp `docs/CRYPTO-FO.md`. Alle bronnen opgehaald op 17-11-2026.

### CRYPTO-FISC-1 — crypto van een particulier in box 3

- **Vraag:** in welke box, op welke peildatum en met welke koers?
- **Besluit:** box 3, categorie *beleggingen en andere bezittingen*; waarde in het economisch verkeer op **1 januari
  0.00 uur** met de koers van het **gebruikte omwisselplatform**. Het bestaande overnamevoorstel (BELEG-6/7) geldt;
  een op het platform geïmporteerde koers gaat vóór een algemene bron (CoinGecko/Kraken), die als terugval met
  vermelding blijft.
- **Bronnen:** Belastingdienst, *Moet ik aangifte doen en belasting betalen over mijn crypto's?* (pagina met
  bedragen 2026), https://www.belastingdienst.nl/wps/wcm/connect/nl/werk-en-inkomen/content/aangifte-doen-en-belasting-betalen-met-cryptos
  ("Crypto's horen in uw aangifte bij box 3", "Bereken de waarde op 1 januari 0.00 uur", "de koers op het gebruikte
  omwisselplatform"); *Fiscale informatie 2026* §13, https://www.belastingdienst.nl/wps/wcm/connect/fisin/fisin2026/bezittingen_en_schulden_box_3_ .
  Niet-toegankelijke crypto: KG:202:2026:5, https://kennisgroepen.belastingdienst.nl/publicaties/kg20220265-niet-toegankelijke-cryptovaluta-en-box-3/
  (waarde kan nihil zijn als niemand wil overnemen; niet in het ontwerp verwerkt, de gebruiker vult zelf in).
- **Zekerheid:** HOOG (letterlijk, jaar 2026).
- **Gevolg:** `docs/CRYPTO-FO.md` C6; geen nieuwe data.

### CRYPTO-FISC-2 — opbrengsten uit minen, staking, airdrops en trading (IB)

- **Besluit:** de app stelt **geen** inkomen voor. Minen: volgens de Belastingdienst niet aangeven tenzij de opbrengst
  hoger is dan de kosten; dan *resultaat uit overig werk* of *winst uit onderneming*. Trading met een tradingbot:
  resultaat uit overige werkzaamheden (KG:213:2024:3). Staking en airdrops: **`ONBEKEND`** (geen bron gevonden).
  De app geeft alleen een signaal (CRYPTO-FO C8).
- **Bronnen:** https://www.belastingdienst.nl/wps/wcm/connect/nl/werk-en-inkomen/content/cryptovaluta ;
  https://kennisgroepen.belastingdienst.nl/publicaties/kg21320243-toepassing-ruilarresten-bij-gebruik-cryptotradingbot/
- **Zekerheid:** MIDDEL (minen, tradingbot; jaartal van de cryptopagina niet vastgesteld), LAAG voor staking en airdrops.

### CRYPTO-FISC-3 — crypto in de onderneming (IB-ondernemer, bv)

- **Vraag:** waardering en verwerking in winst en jaarrekening.
- **Besluit:** resultaten van minen en handel binnen de onderneming lopen via de winst-en-verliesrekening (cryptopagina
  Belastingdienst). De **waarderingsgrondslag** (fiscaal: goed koopmansgebruik; commercieel: rubricering en waardering
  volgens BW 2 Titel 9) is **`ONBEKEND`**: geen officiële bron gevonden. Daarom geen boekingsvoorstel; elk record
  *Hulp nodig* (bevestigt `docs/UITBREIDINGEN-FO.md` §11.5).
- **Zekerheid:** MIDDEL dat het via de winst loopt; LAAG (geen bron) voor de waardering.

### CRYPTO-FISC-4 — btw bij omwisselen

- **Besluit:** aan- en verkoop van cryptovaluta (en bemiddeling daarbij) tegen valuta is **vrijgesteld** van btw. De
  Belastingdienst noemt dit onder *Vrijstelling voor betalingsverkeer*; het HvJ EU oordeelde zo in *Hedqvist*
  (C-264/14, 22-10-2015) op grond van art. 135 lid 1 onder e Btw-richtlijn. Het **Nederlandse wetsartikel** noemt de
  Belastingdienstpagina niet en is niet in deze sessie geverifieerd: `ONBEKEND`. Andere handelingen (minen, staking,
  NFT's, betalen met crypto voor goederen) zijn niet onderzocht: `ONBEKEND`.
- **Bronnen:** https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/tarieven_en_vrijstellingen/vrijstellingen/financiele_diensten_en_verzekeringen/vrijstelling_voor_betalingsverkeer
  (zonder jaartal); https://eur-lex.europa.eu/legal-content/NL/ALL/?uri=CELEX:62014CJ0264
- **Zekerheid:** MIDDEL (letterlijk bij de Belastingdienst; jaartal en wetsartikel niet vastgesteld).
- **Gevolg:** geen btw-code toegevoegd; geen wijziging in `data/btw/`.

### CRYPTO-FISC-5 — DAC8/CARF voor de gebruiker

- **Besluit:** de rapportageplicht ligt bij de aanbieder; voor burgers verandert fiscaal niets; de bron verplicht de
  aanbieder niet om de gebruiker een overzicht te geven. De app rapporteert niet.
- **Bronnen:** ODB-pakket CARF-DAC8 v06 (HL CARF 1.3 Deel 1, 12-08-2026, §1.2, §2.3, §4.5, §5);
  https://over-ons.belastingdienst.nl/meer-zicht-op-cryptotransacties/ (07-07-2025).
- **Zekerheid:** HOOG.

## 45. Crypto in de onderneming: waardering, jaarrekening, btw en ontvangen crypto (CRYPTO-FISC-6 t/m CRYPTO-FISC-9, onderzoek 18-11-2026)

Aanleiding: CRYPTO-2 (`docs/BESLUITEN.md`); vervolg op CRYPTO-FISC-3 en CRYPTO-FISC-4. Alle bronnen opgehaald op
18-11-2026. Rangorde volgens CLAUDE.md §6.1: de Belastingdienst gaat voor; secundaire bronnen zijn alleen gemeld.

### CRYPTO-FISC-6 — fiscale waardering in de IB-onderneming en de bv

- **Vraag:** hoe waardeert een IB-ondernemer of bv crypto op de balansdatum, en is omwisselen crypto-crypto realisatie?
- **Besluit:** (a) crypto die op balansdatum in de onderneming aanwezig is, wordt gewaardeerd op **kostprijs of lagere
  marktwaarde**; (b) winst of verlies bij omwisselen gaat via de winst-en-verliesrekening; (c) een betaling in crypto
  wordt omgerekend naar euro's en is omzet; (d) aangekochte crypto hoort alleen tot het ondernemingsvermogen als de
  aankoop *binnen de normale bedrijfsuitoefening* valt, anders privé/box 3 — dat is een **keuze en beoordeling van
  de gebruiker**, de app beslist niet; (e) omwisselen crypto-crypto is **realisatie**: bitcoins zijn geen geld maar een
  vermogensbestanddeel, en de ruilarresten zijn niet van toepassing (standpunt voor arbitragehandel met een
  tradingbot als resultaat uit overige werkzaamheden; voor een onderneming in enge zin niet letterlijk uitgesproken).
  Of crypto als **voorraad** of als **belegging** wordt gerubriceerd, staat niet in een bron van de Belastingdienst:
  `ONBEKEND`; de waardering is in beide gevallen kostprijs of lagere marktwaarde. Welke kostprijsmethode (FIFO,
  gemiddelde, specifieke identificatie) fiscaal geldt, is niet gevonden: `ONBEKEND`; dat sluit aan op CRYPTO-5
  (gebruiker wijst toe).
- **Bronnen:** Belastingdienst, *Cryptobezittingen (zoals bitcoins)*,
  https://www.belastingdienst.nl/wps/wcm/connect/nl/werk-en-inkomen/content/cryptovaluta (geen publicatiedatum op de
  pagina; noemt DAC8 per 1-1-2026, dus actueel in 2026; teksten "waardeert u deze dan op kostprijs of lagere
  marktwaarde", "binnen de normale bedrijfsuitoefening"); Kennisgroep winstbepaling, KG:213:2024:3 (09-01-2024),
  https://kennisgroepen.belastingdienst.nl/publicaties/kg21320243-toepassing-ruilarresten-bij-gebruik-cryptotradingbot/
  (art. 3.8 en 3.95 Wet IB 2001). Secundair, niet gebruikt als bewijs: SRA-signalering cryptovaluta, BFT-notitie
  cryptovaluta (april 2025).
- **Zekerheid:** HOOG voor (a)–(d) (letterlijk bij de Belastingdienst; jaartal van de pagina alleen afgeleid: 2026);
  MIDDEL voor (e) (kennisgroepstandpunt over overige werkzaamheden, toegepast op de onderneming); LAAG/`ONBEKEND` voor
  rubricering en kostprijsmethode.
- **Gevolg voor C7:** de rekenkern mag voorstellen: aankoop tegen euro (activum tegen kostprijs = betaald bedrag,
  inclusief kosten volgens de gebruiker), verkoop tegen euro en omwisselen crypto-crypto als realisatie (resultaat =
  opbrengst in euro min de door de gebruiker toegewezen kostprijs, CRYPTO-5), ontvangst als betaling (omzet in euro),
  en per balansdatum een afwaardering naar lagere marktwaarde als de koers onder de kostprijs ligt (geen opwaardering
  boven kostprijs). Blijven *Hulp nodig*: de keuze ondernemings- of privévermogen, de rubricering (voorraad of
  belegging; de gebruiker kiest de grootboekrekening), en elke verkoop zonder toewijzing aan aankopen.

### CRYPTO-FISC-7 — waardering in de jaarrekening (BW 2 Titel 9, RJ)

- **Vraag:** hoe wordt crypto commercieel gerubriceerd en gewaardeerd (kleine rechtspersonen)?
- **Besluit:** **`ONBEKEND`**. Er is geen Richtlijn of RJk-paragraaf over crypto gevonden. Secundaire bronnen
  (accountancyvanmorgen.nl, 08-10-2018) noemen de *RJ-Uiting 2018-7*, die crypto niet als liquide middelen ziet,
  rubricering laat afhangen van het doel van het aanhouden en uitdrukkelijk geen (ontwerp-)richtlijn is; de tekst zelf is
  niet openbaar ingezien. De app kiest daarom geen commerciële rubricering of waarderingsgrondslag: de gebruiker kiest
  de grootboekrekening en grondslag; de app gebruikt nooit *Liquide middelen* als standaard.
- **Bronnen:** https://www.accountancyvanmorgen.nl/2018/10/08/rj-ziet-cryptovaluta-niet-als-liquide-middelen/
  (secundair, 2018, `te-valideren`).
- **Zekerheid:** LAAG.
- **Gevolg voor C7:** commerciële jaarrekeningposten en toelichting: *Hulp nodig*; het fiscale voorstel van
  CRYPTO-FISC-6 wordt niet als commerciële grondslag gepresenteerd.

### CRYPTO-FISC-8 — btw: wetsartikel bij omwisseling, minen, staking, NFT's en betalen met crypto

- **Vraag:** welk Nederlands artikel draagt de vrijstelling, en wat geldt bij andere handelingen?
- **Besluit:** art. 11 lid 1 onderdeel i, 1° Wet OB 1968 (versie geldend vanaf 01-01-2026) spreekt over "deviezen,
  bankbiljetten en munten, welke in enig land de hoedanigheid van wettig betaalmiddel bezitten" en noemt crypto
  **niet**; geen bron van de Belastingdienst koppelt de crypto-vrijstelling aan dit of een ander Nederlands onderdeel.
  Het Nederlandse wetsartikel blijft daarom **`ONBEKEND`** (CRYPTO-FISC-4 blijft gelden: vrijgesteld volgens de
  Belastingdienst en *Hedqvist*). Betalen met crypto: de ondernemer rekent om naar euro's en vermeldt het eurobedrag
  in de btw-aangifte (Belastingdienst, HOOG); de levering of dienst zelf volgt haar eigen btw-code. Minen, staking en
  NFT's: geen bron gevonden, **`ONBEKEND`**.
- **Bronnen:** https://wetten.overheid.nl/BWBR0002629/2026-01-01 (art. 11; geraadpleegd 18-11-2026);
  https://www.belastingdienst.nl/wps/wcm/connect/nl/werk-en-inkomen/content/cryptovaluta .
- **Zekerheid:** HOOG voor de omrekening bij betaling in crypto; LAAG voor het wetsartikel, minen, staking en NFT's.
- **Gevolg voor C7:** geen nieuwe btw-code in `data/btw/`. Een verkoopfactuur die in crypto wordt betaald, volgt de
  normale btw van de factuur met het eurobedrag. Omwisselen krijgt geen btw-regel (vrijgesteld, buiten de aangifte
  zonder rubriekkeuze van de app: *Hulp nodig* als de gebruiker rubriek 1e wil vullen, want die keuze is niet in een
  bron gevonden). Minen, staking en NFT's: *Hulp nodig*.

### CRYPTO-FISC-9 — staking- en airdropopbrengsten in de onderneming

- **Vraag:** wanneer en tegen welke waarde zijn staking- en airdropopbrengsten winst?
- **Besluit:** **`ONBEKEND`**. De Belastingdienst noemt staking en airdrops niet; wel valt alles wat in het
  ondernemingsvermogen binnenkomt onder het ruime winstbegrip (art. 3.8 Wet IB 2001) en worden resultaten van minen en
  handel in de bv via de winst-en-verliesrekening verantwoord. Tijdstip en waarde van verantwoording zijn niet in een
  bron gevonden. Een fork in box 3 heeft een eigen standpunt (KG:202:2023:12), dat niet over de onderneming gaat.
- **Bronnen:** https://www.belastingdienst.nl/wps/wcm/connect/nl/werk-en-inkomen/content/cryptovaluta ;
  https://kennisgroepen.belastingdienst.nl/publicaties/kg202202312-cryptomunten-ontstaan-uit-een-fork-en-box-3/ (2023,
  alleen box 3).
- **Zekerheid:** LAAG.
- **Gevolg voor C7:** ontvangen crypto uit staking, airdrops of forks: *Hulp nodig*; de gebruiker legt bedrag en
  rekening vast, de rekenkern controleert alleen de sluiting.
## 39. Inkoopfactuur in vreemde valuta: koers voor de voorbelasting (K7-inkoop, besloten 12-11-2026)

**Status:** besloten door de operator 12-11-2026 (akkoord op het voorstel van 11-11-2026, de vier punten hieronder). Onderzoek van de
agent volgens CLAUDE.md §6.1, bijgewerkt op 12-11-2026. Geen bron spreekt het voorstel tegen (zie *Tegenstrijdigheden*).

**Aanleiding.** De app legt sinds deze levering ook de valutagegevens van een **inkoopfactuur** vast en boekt de
betaling in vreemde valuta met het gerealiseerde koersverschil, symmetrisch aan de verkoopkant (K7-F2). De
inkoopfactuur zelf wordt, net als nu, in euro geboekt: de gebruiker voert de eurobedragen in, en de rekenkern
controleert bij het vastleggen van de valutagegevens alleen dat `bedrag in valuta / koers` (HALF_UP per regel) het
geboekte eurototaal verklaart. Rubriek 5b rekent met de btw van die eurobooking.

- **Vraag 1:** welke koers en welk tijdstip gelden voor het bedrag van de **aftrekbare voorbelasting** op een
  inkoopfactuur in vreemde valuta? Volgt de afnemer het btw-bedrag in euro dat de leverancier op de factuur
  vermeldt, of rekent de afnemer zelf om (en dan met welke koers)?
- **Vraag 2:** moet een Nederlandse inkoopfactuur in vreemde valuta het btw-bedrag in euro vermelden
  (factuurvereiste), en wat doet de app als dat ontbreekt (*Hulp nodig*)?
- **Vraag 3:** bij verlegde btw (rubriek 4a/4b, 2a) bepaalt de afnemer zelf de maatstaf in euro: geldt dan W-OB
  art. 8 lid 6 (laatst genoteerde verkoopkoers of ECB-koers op het tijdstip van verschuldigdheid, art. 13) op
  dezelfde manier als bij verkoop (K7-F1)?

### Bronnen (opgehaald 12-11-2026; jaartal per bron vermeld)

1. **W-OB art. 8 lid 6**, geldend 01-01-2026 (https://wetten.overheid.nl/BWBR0002629/2026-01-01): de tekst begint
   "Indien gegevens voor het bepalen van de vergoeding zijn uitgedrukt in een andere munteenheid dan de euro"; de
   volledige regel (laatst genoteerde verkoopkoers op het tijdstip van verschuldigdheid, ECB-koers als alternatief)
   is letterlijk geciteerd in KV-H5 (§14.3). Voor de btw-melding in euro en de koers op de laatste dag van het tijdvak:
   art. 28rh lid 1 en 2 en art. 28sf lid 2 (zelfde pagina, 2026).
2. **W-OB art. 15 lid 1**, geldend 01-01-2026 (zelfde pagina): "De in artikel 2 bedoelde belasting welke de ondernemer
   in aftrek brengt, is:". De aanhef en de opsomming bevatten **geen** regel over wisselkoersen: voor de aftrek
   bestaat geen eigen koersregel in art. 15 (art. 15 verder niet integraal gelezen: alleen de aanhef is geverifieerd).
3. **W-OB art. 35a (factuurvereisten).** De artikelpagina van wetten.overheid.nl is in deze sessie niet integraal op te
   halen (de pagina wordt afgekapt vóór hoofdstuk VI; ook de artikel-URL's gaven alleen de eerste 100.000 tekens).
   De tekst is wel gevonden in het wetsvoorstel dat art. 35a in zijn huidige vorm invoerde: Kamerstukken II
   2011/12, 32877, nr. 2 (https://zoek.officielebekendmakingen.nl/kst-32877-2.html; **tekst van het voorstel, 2011/12,
   niet de geldende tekst van 2026**):
   - lid 1 onderdeel j: "het te betalen bedrag van de belasting", "tenzij er een bijzondere regeling van toepassing is
     waarvoor deze wet die vermelding uitsluit";
   - de bepaling over andere munteenheden: "Op een factuur kunnen bedragen in willekeurig welke munteenheid voorkomen",
     mits het te betalen btw-bedrag in euro is uitgedrukt met het "artikel 91 van de BTW-richtlijn 2006 bedoelde
     wisselkoersmechanisme". Het **lidnummer** in de geldende tekst is niet vastgesteld (het voorstel en een
     zoekresultaat geven verschillende nummers; niet aannemen).
4. **BTW-richtlijn 2006/112/EG** (oorspronkelijke tekst; EUR-Lex was niet te openen, de tekst is gelezen op
   https://www.legislation.gov.uk/eudr/2006/112/article/230/adopted en .../article/91/adopted, Engelse tekst; de
   Nederlandse tekst is niet gelezen):
   - art. 91 lid 2: "the exchange rate applicable shall be the latest selling rate recorded" "at the time VAT becomes
     chargeable" "on the most representative exchange market or markets of the Member State concerned";
   - art. 230: "The amounts which appear on the invoice may be expressed in any currency" mits het te betalen btw-bedrag
     in de nationale munteenheid van de lidstaat is uitgedrukt, met de omrekening van art. 91;
   - art. 226 punt 10: "the VAT amount payable, except where a special arrangement is applied".
5. **Belastingdienst, "Aan welke eisen moeten facturen voldoen voor uw btw-administratie?"**
   (https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/administratie_bijhouden/facturen_maken/factuureisen/;
   de pagina toont geen jaartal): "het btw-bedrag" is een verplichte vermelding. De pagina noemt **geen** vreemde valuta
   en geen eurobedrag voor de btw.
6. **Belastingdienst, "Btw berekenen als u goederen of diensten afneemt uit andere EU-landen"** (geen jaartal op de
   pagina): "Krijgt u een factuur in een vreemde valuta? Bij uw btw-aangifte moet u het bedrag dan omrekenen naar euro's."
   De pagina verwijst voor de koers naar "Aangifte doen van goederen en diensten uit andere EU-landen", die (zoals
   in KV-H5 geciteerd) de laatst genoteerde verkoopkoers van de factuurdatum of de laatst bekendgemaakte ECB-koers noemt.
   Dit gaat over inkoop uit andere EU-landen, dus over verlegde btw.
7. **Niet gevonden:** een standpunt van de Belastingdienst of kennisgroep (of rechtspraak) dat zegt welke koers een afnemer
   gebruikt voor de **aftrek** van btw uit een Nederlandse factuur in vreemde valuta. Zoekopdrachten op belastingdienst.nl
   en kennisgroepen leverden niets op (12-11-2026).

### Besluit (operator, 12-11-2026)

1. **Voorbelasting.** De aftrekbare voorbelasting volgt het btw-bedrag **in euro zoals het op de factuur staat**. Ontbreekt dat,
   dan rekent de gebruiker om met de ECB-koers of een handmatige koers met bronvermelding, op de **factuurdatum**; de app legt
   de gebruikte koers **onwijzigbaar** vast met bron en datum (dat doet `valuta_document` al).
2. **Eurobedrag ontbreekt.** Ontbreekt het eurobedrag van de btw op de factuur, dan volgt een melding *Hulp nodig*,
   **niet blokkerend**.
3. **Verlegde btw** volgt K7-F1 (W-OB art. 8 lid 6).
4. **Koersverschil bij betaling** raakt de voorbelasting niet (zoals K7-F2 voor verkoop).

### Zekerheid per vraag

| Vraag | Zekerheid | Grond |
|---|---|---|
| 3 Verlegde btw volgt art. 8 lid 6 | `HOOG` | art. 8 lid 6 (KV-H5, 2026); Belastingdienst-pagina's over afnemen uit EU-landen (bron 6) |
| 1 Voorbelasting volgt het eurobedrag op de factuur | `MIDDEL` (was `LAAG`) | art. 35a (bron 3) en art. 230 BTW-richtlijn (bron 4) eisen het btw-bedrag in euro op de factuur met de koers van art. 91 (koers op het tijdstip van verschuldigdheid, bij de leverancier); art. 15 lid 1 kent geen eigen koersregel voor de aftrek (bron 2). Geen bron zegt uitdrukkelijk dat de afnemer dat eurobedrag moet volgen; art. 35a is niet in de geldende tekst van 2026 gelezen |
| 1 Omrekening door de gebruiker op de factuurdatum met ECB of handmatige koers als het eurobedrag ontbreekt | `LAAG` | geen bron voor de aftrek; de keuze is overgenomen uit K7-F1 als behoudende, herleidbare variant (G4) |
| 2 Eurobedrag btw is een factuurvereiste | `MIDDEL` | art. 35a lid 1 j en de bepaling over andere munteenheden (voorstel 2011/12, bron 3) en art. 226 en 230 richtlijn (bron 4); niet in de geldende tekst van 2026 gelezen; de Belastingdienst-pagina over factuureisen noemt het eurobedrag niet (bron 5) |
| 2 Melding *Hulp nodig*, niet blokkerend | `ONBEKEND` als wetsregel | keuze van de operator; of een aftrek zonder eurobedrag op de factuur wordt geweigerd is niet onderzocht |
| 4 Koersverschil raakt de voorbelasting niet | `MIDDEL` | zie K7-F2 (de grondslag is vastgesteld op het tijdstip van verschuldigdheid) |

### Tegenstrijdigheden

Geen. Geen gevonden bron zegt dat de afnemer bij een factuur in vreemde valuta altijd zelf moet omrekenen voor de aftrek, en geen
bron zegt het tegendeel: bron 6 (omrekenen "bij uw btw-aangifte") staat in de context van verlegde btw bij inkoop uit andere
EU-landen en past bij punt 3. Twee kanttekeningen: (a) art. 35a en art. 230 gelden voor de factuur van een leverancier in Nederland (plaats
van de levering); bij een buitenlandse leverancier zonder Nederlandse btw (verlegd of buitenlandse btw) is er geen Nederlandse
voorbelasting op de factuur en geldt punt 3 of niets; (b) het tweede deel van punt 1 (omrekenen door de gebruiker) is niet
door een bron gedekt en blijft een keuze van de operator met zekerheid `LAAG`.

- **Gevolg in de app:** besluit vastgelegd; de btw-aangifte rekent met de eurobedragen van de boeking en de app rekent geen btw
  uit valutabedragen. De bouw van de melding *Hulp nodig* (punt 2) en de omrekening (punt 1) is `ONTWERP` tot zij is gebouwd.
  Geen standaardkoers verzonnen (G4).

## 40. Gebroken boekjaar: open punten bij de bouw (punt 47, 12-11-2026)

De bouw volgt BJ-01 t/m BJ-07 (§15.5). Drie punten wijken behoudend af of zijn niet uit een bron te beantwoorden; zij
vragen een besluit van de operator.

- **Vraag 1 (BJ-06, twee boekjaren die in hetzelfde kalenderjaar eindigen):** BJ-06 besluit dat dit wél wordt
  ondersteund en dat de sleutel van een boekjaar daarom de einddatum (of een volgnummer) wordt. In deze bouw is
  `jaarafsluiting.boekjaar` nog het kalenderjaar van het einde (migratie 012, ongewijzigd). Een herbouw van die tabel is
  een schemawijziging die een sceptische review vraagt (`CLAUDE.md` §0.9 punt 7).
  **Gevolg in de app tot een besluit:** behoudend. De kern weigert een indeling waarin twee boekjaren (ook een afgeleid
  boekjaar vóór het eerste of na het laatste vastgelegde) in hetzelfde kalenderjaar eindigen, met de melding "Twee
  boekjaren kunnen in deze versie niet in hetzelfde kalenderjaar eindigen. Maak het eerste of het tweede boekjaar
  langer." (`crates/boekhoud-core/src/boekjaar.rs`, `BoekjaarFout::ZelfdeEindjaar`). Een verlengd boekjaar is altijd
  mogelijk.
  **Voorstel:** een eigen bouwtaak "sleutel jaarafsluiting op einddatum" met migratie en review.
  **Afgehandeld (12-11-2026, besluit operator *Twee boekjaren met hetzelfde eindjaar*, `docs/BESLUITEN.md`):** gebouwd
  met migratie 390 `boekjaar_einddatum` (plaatshouder voor de regisseur, SQLite en MySQL). De sleutel van `boekjaar` en
  `jaarafsluiting` is nu (administratie, einddatum); `boekjaar` blijft het eindjaar en is niet meer uniek. Bestaande
  afsluitingen krijgen het einde van hun boekjaarrij of 31 december; bestaande administraties werken ongewijzigd. De
  weigering `BoekjaarFout::ZelfdeEindjaar` is vervallen. Naamgeving uit de bron: twee boekjaren met hetzelfde eindjaar
  zijn nooit allebei een kalenderjaar, dus de omschrijving noemt bij beide begin en einde; geen volgnummer. Kern:
  `Boekjaarindeling::boekjaar_met_einde`, `boekjaren_met_nummer`, `Grootboek::jaarafsluiting_op`,
  `Grootboek::sluit_boekjaar_op`, `stel_voor_op`, `controleer_boekjaar_op`; een opgeslagen afsluiting wordt bij herstel op
  haar einddatum gecontroleerd. App en scherm kiezen het boekjaar op einddatum (`Boekjaarkeuze`, contract `einde`). Een
  nieuwe trigger weigert een afsluiting van een einde dat niet in de boekjaarindeling staat. **Review 12-11-2026:** de vof-verdeling, het
  kapitaalverloop en de winstberekening weigeren een jaar met twee boekjaren (`weiger_dubbel_boekjaar`); de trigger van
  `vof_jaarboeking` eist in 390 de afsluiting met de einddatum van het laatste boekjaar met dat nummer. In MySQL is
  `jaarafsluiting.einde_datum` NOT NULL met de schildwacht DEFAULT '1000-01-01' en primaire sleutel (administratie,
  einde); de BEFORE INSERT-trigger vervangt de schildwacht en weigert als hij blijft, de CHECK weigert hem ook. **Nog op nummer (het laatste boekjaar van dat jaar), `REPORTED`:**
  de winstbestemming, de jaarrekening en de browserkern (die geen boekjaarindeling kent en elk boekjaar op 31 december laat eindigen); het
  eerdere van twee boekjaren is daar nog niet te kiezen. Niet uitgevoerd: de migratie op een echte MySQL-server
  (`NOT EXECUTED`) en de sceptische review van §0.9 punt 7.
- **Vraag 2 (grondslag bij een stichting of vereniging):** BJ-01 noemt "bv en andere rechtspersoon" met de bevestiging
  "statuten" (art. 2:10a BW). De app vraagt die bevestiging bij elke rechtsvorm behalve eenmanszaak en vof. Of art.
  2:10a BW voor een stichting of vereniging zonder onderneming ook fiscaal (Vpb) een afwijkend boekjaar geeft, is niet
  onderzocht (`ONBEKEND`). Een particuliere administratie krijgt geen afwijkend boekjaar.
- **Vraag 3 (boekjaren buiten de vastgelegde):** voor datums vóór het eerste of na het laatste vastgelegde boekjaar
  rekent de app met aansluitende boekjaren van twaalf maanden. Dat is een rekenkundige terugval, geen fiscale regel; de
  gebruiker kan elk boekjaar vastleggen. Zekerheid `MIDDEL` (art. 2:10a BW: het boekjaar is het in de statuten
  aangewezen boekjaar; een eenmalig verlengd of verkort boekjaar staat in BD-VPB-BJ).
- **Wat vaststaat (bron, uit §15.5):** de grondslag is **art. 2:10a BW** (niet art. 2:10 lid 3 BW: dat lid gaat over de
  bewaarplicht; MVP-48 F-1); art. 3.66 Wet IB 2001 voor de IB-ondernemer; btw-tijdvakken blijven kalendertijdvakken
  volgens de Toelichting bij de btw-aangifte (BJ-04, zekerheid `MIDDEL`).
- **Niet gebouwd in deze levering (gemeld, geen besluit nodig):** de markering "laatste tijdvak van het boekjaar" in de
  btw-aangifte (BJ-05, BJ-08), de KIA-weigering bij een afwijkend boekjaar in `kia.rs` (BJ-07; de app toont nu alleen
  de melding bij de boekjaarindeling), 52/53-wekenboekjaren (BJ-02) en het scherm voor de boekjaarindeling (vraagt een
  Stitch-ontwerp, `CLAUDE.md` §4.12).

## 41. Inkoopfactuur in vreemde valuta: onderzoek naar de koers voor de voorbelasting (MERGE-1130-OP-1, onderzoek 18-11-2026, ter bevestiging door de operator)

**Vraag.** §39 (K7-inkoop, operator 12-11-2026) en de onderzoeksnotitie K7-F4 (15-11-2026) spreken elkaar tegen over de btw op een inkoopfactuur in vreemde valuta. De operator besliste op 18-11-2026 (`docs/BESLUITEN.md` §207, MERGE-1130-OP-1) tot nieuw onderzoek in officiële bronnen. Dit is een besluit *beoordeeld op onderzoek* (`CLAUDE.md` §6.1), geen goedkeuring door een RA. Het onderzoeksverslag met citaten ligt buiten de repository; de bronnen staan hieronder.

**Bronnen (opgehaald 18-11-2026).**
- Wet OB 1968, geldende tekst per 01-01-2026 (BWBR0002629, via de officiële BWB-XML omdat de html-pagina van wetten.overheid.nl vóór hoofdstuk VI afbreekt): art. 35a lid 1 onder j ("het te betalen bedrag van de belasting") en lid 4 (op een factuur mogen bedragen in willekeurig welke munteenheid voorkomen, mits het te betalen of te herziene bedrag van de belasting in euro's is uitgedrukt en het wisselkoersmechanisme van art. 91 van de BTW-richtlijn wordt gebruikt); art. 8 lid 6 (omrekening: de laatst genoteerde verkoopkoers of de laatst bekendgemaakte ECB-koers op het tijdstip waarop de belasting verschuldigd wordt); art. 13 lid 1 onder a; art. 15 lid 1 onder a (aftrek van de belasting die "in rekening is gebracht op een op de voorgeschreven wijze opgemaakte factuur").
- BTW-richtlijn 2006/112/EG, geconsolideerde tekst NL van 14-04-2025: art. 91, art. 226 punt 10 en art. 230.
- belastingdienst.nl: alleen waar de afnemer zelf de btw berekent (verlegde btw bij inkoop uit de EU; invoer door de Douane). De pagina's tonen geen jaartal.

**Uitkomst.**

| Stelling | Zekerheid |
|---|---|
| De leverancier vermeldt het btw-bedrag in euro op de factuur (art. 35a lid 1 j en lid 4 Wet OB; art. 226 punt 10 en 230 richtlijn). | HOOG |
| Een koersregel voor de afnemer bij de aftrek is in de gelezen bronnen niet gevonden; de afnemer volgt het eurobedrag van de factuur (afgeleid uit art. 35a lid 4 en art. 15 lid 1 a). | MIDDEL |
| K7-F4 had gelijk dat er geen koersregel voor de aftrek is, maar zijn gevolg ("geen valutagegevens bij inkoop") volgt daar niet uit; K7-F4 kende art. 35a lid 4 niet. | MIDDEL |

**Besluit (regisseur, ter bevestiging door de operator).** §39 en MERGE-1130-2 blijven gelden: op een inkoopfactuur in vreemde valuta geldt het btw-bedrag in euro van de factuur voor de aftrek. In §39 is het lidnummer dat daar "niet vastgesteld" heet: **lid 4 van art. 35a**; de zekerheid dat het eurobedrag van de btw een factuureis is, is HOOG. §39 zelf blijft ongewijzigd (`CLAUDE.md` §0.7 D4).

**ONBEKEND** (niet gevonden, dus geen waarde ingevuld): (1) welke koers de afnemer gebruikt als het eurobedrag ontbreekt (de keuze in §39, ECB of handmatig op de factuurdatum, blijft zekerheid LAAG); (2) of de aftrek bij een ontbrekend eurobedrag mag worden geweigerd en "niet blokkerend" dus is toegestaan; (3) wat te doen als het eurobedrag afwijkt van een herberekening met de koers van art. 8 lid 6; (4) de letterlijke tekst van art. 91 lid 2 van de richtlijn (alleen een parafrase gezien); (5) niet gelezen: art. 26 Wet OB (kasstelsel), art. 167 t/m 172 van de richtlijn en het Handboek Btw; (6) een standpunt van de Belastingdienst over de koers voor de aftrek.

**Bevestiging door de operator (20-11-2026, `docs/BESLUITEN.md` §206, K7-INKOOP-BEV).** De operator bevestigt het besluit hierboven, §206 en MERGE-1130-2. De zes `ONBEKEND`-punten blijven `ONBEKEND`; er is geen waarde voor ingevuld. Status: *beoordeeld op onderzoek*, niet goedgekeurd door een RA (`CLAUDE.md` §6.1).

## 46. Fiscale waarden voor de accountantsfuncties: onderzoek (ACC-60-FISC, 20-11-2026, voorstel ter bevestiging door de operator)

**Vraag.** Welke fiscale waarden hebben de functies van `docs/ACCOUNTANT-FUNCTIES-FO.md` §11 nodig, wat staat al in
`data/`, en wat zeggen de officiële bronnen voor 2025 en 2026?

**Werkwijze.** Onderzoek door een aparte agent op 20-11-2026 (opdracht operator, besluit ACC-60-9). Wetteksten zijn
gelezen uit de officiële BWB-XML (`repository.officiele-overheidspublicaties.nl/bwb/<id>/<toestand>/xml/…`), omdat
`wetten.overheid.nl` in die sessie niet te lezen was; daarnaast pagina's en pdf's van de Belastingdienst en RVO.
**De regisseur heeft de bronnen niet zelf opnieuw gelezen.** Daarom wordt hiermee geen rij `geverifieerd` en is er
geen rij in `data/` toegevoegd of gewijzigd (§6.1 punt 3).

**Al aanwezig in `data/` (geen nieuw besluit nodig).** Vpb-tarieven en schijfgrens (`belasting/winst-parameters.csv`);
gebruikelijk loon en excessief lenen (`loon/loonheffing-overig.csv`, `historie-2020-2025/loon.csv`,
`winst-parameters.csv`); bijtelling (`loon/auto-bijtelling.csv`, `historie-2020-2025/loon.csv`); KIA
(`belasting/kia-tabel.csv`); verliesverrekening Vpb; btw-herziening (`belasting/btw-herzieningstermijnen.csv`); WKR
(`loon/wkr.csv`); grensbedragen jaarrekening (`jaarrekening/grensbedragen.csv`); bezitseis fiscale eenheid 2026.

**Gevonden en nog niet in `data/` (voorstel: opnemen als `te-valideren`, na besluit).**

| Onderwerp | Waarde volgens het onderzoek | Bron | Zekerheid |
|---|---|---|---|
| Aangifte Vpb | Kalenderjaar: vóór 1 juni van het volgende jaar; gebroken boekjaar: binnen 5 maanden na het einde | Belastingdienst, pagina *Aangifte vennootschapsbelasting doen* (zonder jaartal, gelezen 20-11-2026) | HOOG voor de tekst; jaartal niet vast te stellen |
| Aangifte IB 2025 | Zonder aangiftebrief in ieder geval vóór 14 juli 2026; standaarddatum vóór 1 mei | Belastingdienst, pagina *Aangifte doen*; handleiding becon-uitstel belastingjaar 2025 | HOOG |
| Becon-uitstel belastingjaar 2025 | Aanvragen vanaf 1 maart 2026; uitstel tot en met 30 april van het volgende jaar; Vpb met gebroken boekjaar tot en met de 16e maand na afloop | `download.belastingdienst.nl/…/uitstel_belastingconsulent_vpb1061z51fd.pdf` §2.1 | HOOG |
| Becon-inleverschema 2025 | Percentages per maand | zelfde pdf §3.1 | **MIDDEL**: de koppeling van percentage aan maand is uit een figuur afgeleid; eerst visueel nalopen, daarom hier niet overgenomen |
| Bezwaartermijn | Zes weken; ingang de dag na de dagtekening van het aanslagbiljet | Belastingdienst *Eisen bezwaar*; Awb 6:7 en 6:9; AWR art. 22j (toestand 2026-01-01) | HOOG |
| EIA | 40 %; minimum € 2.500 per melding | Wet IB art. 3.42 en 3.45 (2025 en 2026); RVO | HOOG |
| EIA-maximum 2026 | Wet: € 153.000.000; RVO: € 155 miljoen | idem | **`ONBEKEND`: tegenstrijdig, niet opgelost** |
| MIA | 45 %, 36 % en 27 % (categorie I, II, III) | Wet IB art. 3.42a lid 3 | HOOG |
| Vamil | 75 % willekeurig afschrijven | Wet IB art. 3.31 lid 1 | 2026 HOOG; 2025 MIDDEL |
| Meldtermijn EIA en MIA/Vamil | Binnen 3 maanden na het aangaan van de verplichting | Belastingdienst *Melden bij RVO*; RVO | HOOG voor de tekst; de uitvoeringsregelingen zijn niet gelezen |
| Herinvesteringsreserve | Het jaar van vervreemding en de drie volgende jaren | Wet IB art. 3.54 | HOOG |
| Verlies IB box 1 | Drie jaren terug, negen jaren vooruit | Wet IB art. 3.150 lid 1 | HOOG |
| Verlies IB box 2 | Eén jaar terug, zes jaren vooruit | Wet IB art. 4.49 lid 1 | HOOG |
| Bezitseis fiscale eenheid 2025 | 95 % | Wet Vpb art. 15 lid 1 (toestand 2025) | HOOG |
| Wwft-bewaartermijn | Vijf jaar na het einde van de zakelijke relatie of na de transactie | Wwft art. 33 lid 3 (toestand 2026-01-01) | HOOG voor 2026; 2025 niet gelezen |

**Bevestigd.** De twee rijen `te-valideren` in `data/belasting/btw-herzieningstermijnen.csv` (roerend vier boekjaren,
onroerend negen boekjaren) komen overeen met art. 13 Uitvoeringsbeschikking OB 1968 voor 2025 en 2026. Zij blijven
`te-valideren` tot de regisseur de bron zelf heeft gelezen.

**`ONBEKEND`.** Het EIA-maximum 2026; het becon-inleverschema; de becon-handleiding belastingjaar 2024; het jaartal van
drie Belastingdienstpagina's zonder datum; het MIA/Vamil-maximum 2025; de uitvoeringsregelingen EIA, MIA en Vamil; de
versie en gebruiksvoorwaarden van de NBA-voorbeeldtekst voor de samenstellingsverklaring; de Algemene termijnenwet
(weekend en feestdag); de egalisatiereserve (de wet noemt geen termijn of bedrag).

**Besluit (operator, 20-11-2026; ACC-60-12 en ACC-60-13).** De gevonden waarden staan als 24 rijen in
`data/belasting/accountant-termijnen.csv`, alle `te-valideren`; het EIA-maximum 2026 en het becon-inleverschema zijn
niet opgenomen en blijven `ONBEKEND` tot zij zijn nagelopen. De app bewaart een dossier met een Wwft-vastlegging
**zeven jaar** na het archiveren; dat is een keuze van de operator en langer dan de wettelijke vijf jaar.

## 47. Stichting en vereniging: wettelijke en fiscale waarden 2026 (SV-FISC, onderzoek 20-11-2026, ter bevestiging door de operator)

**Vraag.** Welke wettelijke en fiscale regels en waarden gelden in 2026 voor de administratie van een stichting of
vereniging, voor zover de app ze gebruikt of gaat gebruiken (`docs/STICHTING-VERENIGING-FO.md`)?

**Bronnen (opgehaald 20-11-2026).** Het volledige onderzoek met de letterlijke citaten, de URL per punt en het jaartal
van elke bron staat in `docs/onderzoek/STICHTING-VERENIGING-2026-11-20.md`. Wetteksten: de geldende versie op
20-11-2026 uit het Basiswettenbestand (BW Boek 2 versie 01-07-2026; Wet Vpb 1969, Wet OB 1968, Uitvoeringsregeling AWR
1994 en Successiewet 1956 versie 01-01-2026; Wet LB 1964 versie 08-10-2026). Belastingdienst:
`stichtingenvereniging.belastingdienst.nl` (pagina's met datum 2026), `anbi.belastingdienst.nl` en
`www.belastingdienst.nl` (pagina's zonder datum; het bedrag is dan met de wettekst van 2026 bevestigd).
Referentiegrootboekschema: RGS 3.8 definitief. Raad voor de Jaarverslaggeving: alleen de vrij leesbare RJ-Uitingen.

**Uitkomst.**

| # | Stelling | Bron (punt in het onderzoek) | Zekerheid |
|---|---|---|---|
| 1 | Het bestuur van elke rechtspersoon maakt binnen zes maanden na het boekjaar een balans en een staat van baten en lasten en bewaart de administratie zeven jaar | art. 2:10 BW (A1) | HOOG |
| 2 | Het bestuur van een vereniging brengt binnen zes maanden een bestuursverslag uit aan de algemene vergadering en legt de balans en de staat met toelichting ter goedkeuring voor; zonder raad van commissarissen of accountantsverklaring benoemt de vergadering een commissie van ten minste twee leden die geen bestuurder zijn | art. 2:48 BW (A3) | HOOG |
| 3 | Titel 9 BW geldt voor een stichting of vereniging met een onderneming waarvan de netto-omzet twee boekjaren achtereen de helft of meer is van het bedrag van art. 2:396 lid 1 onder b (€ 15.000.000) | art. 2:360 lid 3 en 2:396 BW (A6) | HOOG voor de tekst en € 15.000.000; MIDDEL voor de uitkomst € 7.500.000 (rekensom) |
| 4 | Er is in 2026 geen deponeringsplicht voor stichtingen; het wetsvoorstel 35.646 is op 24-03-2026 verworpen | Eerste Kamer (A7) | HOOG |
| 5 | Een stichting of vereniging is alleen vennootschapsbelastingplichtig voor zover zij een onderneming drijft | art. 2 lid 1 onder e en lid 8 Wet Vpb (B1) | HOOG |
| 6 | Vrijstelling: winst van het jaar niet meer dan € 15.000, of van het jaar en de vier voorafgaande jaren samen niet meer dan € 75.000; een verliesjaar telt als nihil | art. 6 Wet Vpb (B3) | HOOG |
| 7 | Fondswervende activiteiten zijn vrijgesteld tot € 68.067 (leveringen), € 22.689 (diensten) en € 50.000 (diensten van sportorganisaties) per jaar; daarboven is het hele bedrag belast | art. 11 lid 1 onder v Wet OB en Belastingdienst (C3) | HOOG |
| 8 | Giften, donaties en contributies zonder specifieke tegenprestatie zijn onbelast voor de btw | Belastingdienst (C5) | HOOG voor de tekst; MIDDEL voor het jaar (pagina zonder datum) |
| 9 | Standaardformulier publicatieplicht ANBI: de regeling zegt "ten minste" € 50.000 baten (wervend) of € 100.000 lasten (niet wervend); de Belastingdienst zegt "meer bedragen dan" | art. 1a lid 8 Uitvoeringsregeling AWR en Belastingdienst (D3) | HOOG voor beide teksten; de bronnen verschillen |
| 10 | Periodieke gift: de akte noemt het nummer van de instelling en een uniek transactienummer van ten hoogste vijftien cijfers; looptijd vijf jaar of meer | art. 41 Uitvoeringsregeling IB 2001 (D5) | HOOG |
| 11 | Vrijwilligersregeling 2026: ten hoogste € 220 per maand en € 2.200 per kalenderjaar; uurvergoeding € 5,75 (21 jaar of ouder) en € 3,40 (jonger dan 21) | art. 2 lid 6 Wet LB en Belastingdienst (E1) | HOOG |
| 12 | Een stichting houdt een register bij van uitkeringen tot 25 procent van het voor uitkering vatbare bedrag | art. 2:290 BW (H1) | HOOG |
| 13 | RGS 3.8 definitief bevat de codes `BEivSevSti`, `BEivSevVnk`, `BEivOvrCor`, `BEivBerBer`, `BEivBefBef`, `BEivOvrOrs`, `WOvbBueCtb`, `WOvbBueDeg`, `WOvbBueCol`, `WOvbBueSpo`, `WOvbBueNal`, `WOvbOrsOel`, `WOvbOrsOsu` en `WKprTvlVsg` | RGS 3.8-def.xlsx (I2) | HOOG |

**Besluit (regisseur; bevestigd door de operator op 20-11-2026, `docs/BESLUITEN.md` SV-BEVESTIGD).**

1. **SV-1 gebruikt van deze waarden alleen de RGS-codes (stelling 13) en de teksten van de stellingen 1, 2, 5 en 8**, in
   het rekeningschema en in de aandachtspunten bij de inrichting. SV-1 toont en toetst geen grensbedrag.
2. **Stelling 9 (verschil tussen de bronnen):** in fase SV-6 waarschuwt de app bij de strengere lezing (vanaf precies
   € 50.000 baten of € 100.000 lasten) en zegt zij erbij dat de Belastingdienst "meer dan" schrijft. Reden: een
   waarschuwing die één euro te vroeg komt, schaadt niet; een die ontbreekt wel. De rangorde van `CLAUDE.md` §6.1
   (Belastingdienst boven de wettekst) blijft gelden voor de waarde zelf; de app noemt beide.
3. **De bedragen van de stellingen 6, 7 en 11** worden bij de bouw van SV-7, SV-8 en SV-9 rijen in `data/belasting/`
   met `geldig_van` 01-01-2026 en status `geverifieerd` alleen na een letterlijke controle tegen de bron op dat moment.
   **Uitvoering stelling 11 (21-11-2026, SV-7, `docs/BESLUITEN.md` SV7-3):** vier rijen in
   `data/belasting/vrijwilligersregeling.csv` (`geldig_van` 2026-01-01, `geldig_tot` 2026-12-31), `geverifieerd` met
   citaat na een letterlijke controle op twee pagina's van de Belastingdienst (jaartal 2026); de bedragen van 2025 en
   eerder en van 2027 blijven `ONBEKEND`. De stellingen 6 en 7 zijn nog niet uitgevoerd.
4. **De begrippen bestemmingsreserve en bestemmingsfonds** (beperking door het bestuur tegenover beperking door een
   derde) komen uit RJ-Uiting 2016-13. Dat is een bron uit 2016; de app gebruikt de begrippen als uitleg en claimt geen
   RJ-model voor 2026.

**ONBEKEND** (niet gevonden, dus geen waarde ingevuld): (1) alle waarden voor 2027; (2) de modelindelingen van RJ 640,
RJk C1, RJ 650 en RJk C2 in de jaareditie 2026 (betaalmuur); (3) een voorgeschreven model voor een giftkwitantie of
jaaropgave van giften; (4) de veldindeling van het formulier voor de periodieke gift en van de standaardformulieren
publicatieplicht; (5) wie uiteindelijk belanghebbende is bij een stichting of vereniging; (6) de codes van RGS 3.9
(bèta) voor resultaatbestemming; (7) een RGS-code voor vrijwilligersvergoedingen; (8) het maximum van de verlenging van
de termijn van art. 2:48 lid 1 BW; (9) de inhoud van de wijziging van BW Boek 2 per 01-01-2027.

## 48. WKR-loonsom per aangiftejaar of per verloningsjaar: onderzoek naar de grondslag van MP-F9 (MP-F9-FISC, onderzoek 20-11-2026, advies ter bevestiging door de operator)

**Vraag.** Besluit MP-F9 (`docs/BESLUITEN.md`, regel "21-11-2026 | MP-F9"; ingevoerd met PR #1313) laat de knop
*Overnemen uit de verloning* van de werkkostenregeling de fiscale loonsom tellen per **aangiftejaar** in plaats van per
**verloningsjaar**. MP-F9 komt uit een review (F9), niet van de operator, en zijn fiscale grondslag staat op
`TE VALIDEREN`. Te onderzoeken: (1) over welk loon en welke periode de vrije ruimte wordt berekend; (2) hoe correcties
over eerdere tijdvakken en nabetalingen meetellen; (3) of "per aangiftejaar" of "per verloningsjaar" juist is. Dit is
een advies *beoordeeld op onderzoek* (`CLAUDE.md` §6.1), geen goedkeuring door een RA. MP-F9 is hiermee **niet**
bevestigd.

**Wat MP-F9 in de code doet (stand `origin/main` 13e21ac8).**
- `crates/boekhoud-app/src/vpb_wkr.rs` r. 2097–2172 (`wkr_loonsom_uit_verloning`): telt kolom 14 (resultaat
  `loonkolom`/`K14`) van de geldende verloningen met `Peil { aangifte_jaar: boekjaar, tot: None, … }`.
- `crates/boekhoud-app/src/salaris_geldend.rs` r. 65–92 (`geldende_verloningen`): vastgesteld (`definitief`/`betaald`),
  geen proef, `aangifte_jaar == boekjaar` (r. 88), niet vervangen door een vastgestelde correctie.
- Het opgeslagen `aangifte_jaar` is het jaar van het aangiftetijdvak waarin het **genietingsmoment** valt:
  `crates/boekhoud-app/src/salaris_verloning.rs` r. 2094–2097 neemt `peildata.aangiftetijdvak.jaar`;
  `crates/boekhoud-loon/src/verloning.rs` r. 760–800 (`bepaal_peildata`): genietingsmoment = betaaldatum (bij fictief
  loon van een dga 31 december of de einddatum), tijdvak uit `tijdvakken-<jaar>.csv` waarin dat moment valt.
- Een correctie neemt periode, betaaldatum, tijdvak en dus aangiftejaar van haar origineel over
  (`salaris_verloning.rs` r. 2698–2740, `bereken_correctie`; weigert een ander aangiftetijdvak); het vervangen
  origineel telt niet meer mee.
- De optie "loon over december betaald in januari aangeven in december" (HB 2026 §9.2.1) wordt geweigerd
  (`verloning.rs` r. 764, P1 volgens `docs/SALARIS-FUNCTIONEEL-ONTWERP.md` §6.2); loon-over wordt niet ondersteund;
  vierwekenverloning wordt geweigerd (`salaris_verloning.rs` r. 777–780).
- Vóór MP-F9 filterde de knop op het verloningsjaar (`jaar`, het jaar van de loonperiode).

**Bronnen (opgehaald 20-11-2026; jaartal per bron).**
- **Handboek Loonheffingen 2026, versie oktober 2026** (Belastingdienst),
  `https://download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t63fd.pdf`:
  - §10.1.4: "U berekent uw vrije ruimte over 2026 op basis van het totale fiscale loon van 2026. Dat is het
    gezamenlijke bedrag van kolom 14 van de loonstaat." Met "Let op 1" (gage van een artiest of beroepssporter telt
    niet mee) en "Let op 2" (loon uit vroegere dienstbetrekking telt alleen mee als het 10% of minder van het totale
    fiscale loon is), en: "Als u in de loop van het jaar werkgever wordt, mag u het totale fiscale loon niet herrekenen
    naar een volledig jaar."
  - §10.1 (alle subnummers samen) en §10.1.6 (eindheffing over het kalenderjaar 2026 uiterlijk met de aangifte over het
    2e tijdvak van 2027).
  - §11.2.9: kolom 14 = kolom 3 + 4 + 5 − 7; "De waarde van kolom 14 is normaal gesproken de waarde die u invult als
    'Loon LB/PH' in de aangifte loonheffingen en op de jaaropgaaf."
  - §9.2 (hoofdregel, loon-insystematiek): genietingsmoment is het moment van betalen, verrekenen, ter beschikking
    stellen, rentedragend of vorderbaar en inbaar worden; "U verwerkt het loon en de loonheffingen in de aangifte over
    het tijdvak waarin het genietingsmoment valt." Nabetalingen: "Als u nabetalingen doet moet u dat loon volgens de
    hoofdregel aangeven in het tijdvak waarin uw werknemer het loon geniet."
  - §9.2.1 (uitzonderingen): fictief loon dga (eind kalenderjaar of einde dienstbetrekking); "Als het in uw bedrijf
    gebruikelijk is dat u in januari loon uitbetaalt over loontijdvakken van het vorige jaar, dan mag u afwijken van de
    hoofdregel en dat loon nog in de laatste aangifte van het vorige jaar aangeven"; loon op een ongebruikelijk
    tijdstip; loon-oversystematiek alleen binnen hetzelfde kalenderjaar ("'Loon-over' geldt dus niet over de jaargrens
    heen"); een nabetaling over 2025 of eerder volgt altijd de hoofdregel.
  - Hoofdstuk 14 (§14.1, §14.2): een fout of onvolledige aangifte wordt gecorrigeerd in (een correctie op) de aangifte
    over het betrokken tijdvak; een correctie kan gevolgen hebben voor later cumulatief berekende aangiften.
- **Wet op de loonbelasting 1964**, toestand 01-01-2026 (BWBR0002471, wetten.overheid.nl; gelezen via een
  samenvattend hulpmiddel, dus niet woordelijk gecontroleerd): art. 13a lid 1 (loon genoten bij betalen, verrekenen,
  ter beschikking stellen, rentedragend of vorderbaar en inbaar worden); art. 31a lid 3 (vrije ruimte 2% tot
  € 400.000 en 1,18% daarboven van "het loon waarover met toepassing van de artikelen 20a, 20b, 26 en 26b belasting
  wordt geheven"); art. 31a lid 16 (aangifte over het tweede tijdvak van het volgende kalenderjaar). Het woord
  "kalenderjaar" staat niet in lid 3 zelf.
- belastingdienst.nl, pagina *Wat is de werkkostenregeling (WKR)?* (gelezen 20-11-2026, tabel voor 2025 en 2026): "De
  vrije ruimte wordt ieder jaar opnieuw vastgesteld en geldt per jaar."

**Uitkomst per vraag.**

| # | Stelling | Zekerheid |
|---|---|---|
| 1a | De vrije ruimte van jaar X is 2% / 1,18% van het **totale fiscale loon van jaar X** = het gezamenlijke bedrag van **kolom 14 van de loonstaat** (loon LB/PH) van alle werknemers en subnummers, zonder herrekening naar een vol jaar, met twee uitzonderingen: gage van artiest/beroepssporter niet; loon uit vroegere dienstbetrekking alleen bij ≤ 10%. | HOOG (HB 2026 §10.1, §10.1.4) |
| 1b | Loon hoort bij het jaar waarin het wordt **aangegeven**, en dat is het tijdvak waarin het **genietingsmoment** valt (hoofdregel: betaaldatum), niet het jaar van de loonperiode; dus kolom 14 van jaar X = het loon LB/PH dat in de aangiften over de tijdvakken van jaar X staat. | MIDDEL: afgeleid uit HB 2026 §9.2, §11.2.9 en §10.1.4 samen; geen bron zegt het letterlijk voor de WKR |
| 1c | Uitzondering: met een bestendig gebruik mag loon dat in januari wordt betaald over tijdvakken van het vorige jaar, in de laatste aangifte van het vorige jaar worden aangegeven; dan hoort het bij het vorige jaar (aangiftejaar ≠ jaar van de betaaldatum, wel = verloningsjaar). | HOOG voor de aangifteregel (HB 2026 §9.2.1); MIDDEL voor het gevolg voor de WKR |
| 2a | Een **correctie** van een fout in een eerdere aangifte (ook in 2027 over 2026) verandert de aangifte en de loonstaat van dat eerdere tijdvak, en dus de WKR-loonsom van het oorspronkelijke jaar (2026). | MIDDEL: afgeleid uit HB 2026 hoofdstuk 14 en §10.1.4 |
| 2b | Een **nabetaling** over een vorig jaar (bijvoorbeeld in 2027 over 2026) is altijd loon-in: zij telt in het jaar van uitbetaling (2027). Loon-over verschuift alleen binnen hetzelfde kalenderjaar en raakt de jaartelling dus niet. | HOOG voor de aangifteregel (HB 2026 §9.2, §9.2.1); MIDDEL voor het gevolg voor de WKR |
| 3 | "Per aangiftejaar" is de juiste maatstaf; "per verloningsjaar" is onjuist bij loon dat na de jaargrens wordt genoten (december-verloning betaald in januari zonder de §9.2.1-keuze; nabetalingen over het vorige jaar). Beide vallen samen voor een verloning die in het jaar van de eigen loonperiode wordt betaald, en bij de §9.2.1-keuze. "Per jaar van de betaaldatum" is alleen juist zolang de §9.2.1-keuze niet bestaat; fictief loon van een dga ligt op 31 december of de einddatum. | MIDDEL (volgt uit 1b, 1c, 2a, 2b) |

**Toets van de huidige code.** De code telt op `aangifte_jaar`, en dat is het jaar van het aangiftetijdvak van het
genietingsmoment; een correctie houdt het aangiftejaar van haar origineel; een nabetaling (component `NABETALING`) heeft
haar eigen betaaldatum en dus haar eigen aangiftejaar. Dat stemt overeen met de stellingen 1b, 2a, 2b en 3. Omdat de
§9.2.1-keuze wordt geweigerd, ontstaat er nu geen verschil tussen "aangiftejaar" en "jaar van de betaaldatum"; komt die
keuze er (P1), dan volgt de WKR-loonsom het aangiftejaar vanzelf, en dat is dan juist.

**Advies (regisseur, ter bevestiging door de operator).** MP-F9 **bevestigen, met een tekstcorrectie**; geen wijziging
van de rekencode.
1. De regel (tellen op `aangifte_jaar`) blijft. Zekerheid MIDDEL: MP-F9 blijft `TE VALIDEREN` (beoordeeld op onderzoek),
   want geen Belastingdienstbron zegt letterlijk dat de WKR-loonsom het loon van de aangiften van het jaar is.
2. Tekst corrigeren (de operator beslist): in `crates/boekhoud-app/src/vpb_wkr.rs` r. 2097–2101 (doc van
   `wkr_loonsom_uit_verloning`) en in `docs/VPB-WKR-FUNCTIONEEL-ONTWERP.md` §3 (r. 42–45) staat "telt in het jaar van
   de betaling". Voorstel: "telt in het **aangiftejaar**: het jaar van het aangiftetijdvak waarin het loon is
   aangegeven, volgens de hoofdregel het jaar van de betaaldatum (HB 2026 §9.2); bij de keuze van HB 2026 §9.2.1 het
   vorige jaar; bij fictief loon van een dga het jaar van 31 december of de einddatum". Zonder die correctie wordt de
   tekst onjuist zodra de §9.2.1-keuze wordt gebouwd.
3. Test: `wkr_loonsom_telt_december_betaald_in_januari_in_het_jaar_van_genieten`
   (`crates/boekhoud-app/src/tests_salaris_verloning.rs` r. 1559) bouwt geen echte december-verloning die in januari
   wordt betaald, maar zet het aangiftejaar van een januari-verloning met SQL op 2027 (de parameters voor 2027
   ontbreken). De test bewijst het filter op `aangifte_jaar`, niet de afleiding van het aangiftejaar uit de betaaldatum.
   Voorstel: zodra de loonparameters voor 2027 er zijn, een test met periode december 2026 en betaaldatum januari 2027
   zonder SQL-ingreep.

**Buiten MP-F9, gemeld (niet opgelost).** De knop telt kolom 14 van alle geldende verloningen zonder de twee
uitzonderingen van stelling 1a (artiestengage; loon uit vroegere dienstbetrekking boven 10%). In de code van
`wkr_loonsom_uit_verloning` is geen van beide uitzonderingen gevonden. Of de salarisadministratie zulk loon kan bevatten,
is in dit onderzoek niet vastgesteld (`ONBEKEND`); de gebruiker kan de loonsom handmatig aanpassen.

**ONBEKEND** (niet gevonden, dus geen waarde ingevuld): (1) een letterlijke tekst van de Belastingdienst (Handboek,
kennisgroep of website) dat de WKR-loonsom van een jaar het loon van de aangiften over dat jaar is, of hoe een correctie
na afloop van het jaar de vrije ruimte en de al aangegeven eindheffing WKR van dat jaar raakt; (2) de woordelijke tekst
van art. 31a lid 3 Wet LB 1964 (alleen via een samenvattend hulpmiddel gelezen); (3) een standpunt van een kennisgroep
over de jaargrens bij de WKR (niet gevonden).

## NIEUW. Btw voor stichting en vereniging: codes voor art. 11 lid 1 onderdelen f, t en v en de fondswervingsgrenzen (FISC-SV8, onderzoek 20 en 21-11-2026, ter bevestiging door de operator)

**Vraag.** Welke btw-codes krijgen stichtingen en verenigingen voor de vrijstellingen van art. 11 lid 1 onderdelen f
(sociaal-cultureel), t (ledenorganisaties) en v (fondswerving), en welke grensbedragen bewaakt de app voor onderdeel v?

**Bronnen.**
- Wet OB 1968 art. 11 lid 1 onderdelen f, t, v en lid 3 (BWBR0002629, versie geldend van 01-01-2026, letterlijk gelezen
  20-11-2026; zie `docs/onderzoek/STICHTING-VERENIGING-2026-11-20.md` C2). Op 21-11-2026 bevestigd dat de versie
  01-01-2026 nog geldt en dat wijzigingen per 01-01-2027 zijn aangekondigd.
- Belastingdienst, *Maximumbedragen fondsenwervende activiteiten* (pagina zonder datum, geraadpleegd 21-11-2026):
  "goederenleveringen € 68.067 per jaar", "diensten € 22.689 per jaar", "diensten door sportclubs € 50.000 per jaar";
  bij overschrijding is het hele bedrag belast; de grenzen staan los van elkaar.
- Uitvoeringsbesluit OB 1968 art. 7 en bijlage B (onderdeel f; onderzoek C6).

**Besluit (advies).**
1. Vier codes vanaf 2026-01-01, zonder historische rij: `VRIJ-FONDSWERVING-LEVERING` en `VRIJ-FONDSWERVING-DIENST`
   (onderdeel v, gesplitst omdat de grenzen per soort gelden), `VRIJ-LEDEN` (onderdeel t jo. lid 3) en
   `VRIJ-SOCIAAL-CULTUREEL` (onderdeel f jo. bijlage B). Tarief vrijgesteld, rubriek `-` (niet in de aangifte), geen
   aftrek van voorbelasting. Status `te-valideren` tot er per code een verificatierapport in `docs/btw-verificatie/` is.
2. De grenzen staan in `data/belasting/btw-parameters.csv` als `fondswerving_grens_leveringen` (68067),
   `fondswerving_grens_diensten` (22689) en `fondswerving_grens_diensten_sport` (50000), geldig 2026-01-01 t/m
   2026-12-31, status `geverifieerd` (letterlijk in wet en Belastingdienst). 2027 is `ONBEKEND` en wordt niet getoetst.
3. De app geeft een **signaal** bij meer dan de grens ("niet meer bedragen dan"); zij herboekt niets. De uitzondering
   voor bijzondere eenmalige omstandigheden (BWBR0034569) beoordeelt een mens.
4. De vier codes tellen **niet** mee voor de KOR-jaaromzet (`kor_code_telt` geeft `false`). Bron: art. 25 lid 1
   onderdeel a onder 2° Wet OB 1968 (BWBR0002629, versie 01-01-2026, gelezen 21-11-2026) noemt alleen de vrijstellingen
   van art. 11 lid 1 onderdelen a, b, i en j en (her)verzekeringsdiensten; f, t en v staan er niet in. De
   Belastingdienst (stichtingenvereniging.belastingdienst.nl, KOR, update 27-07-2026) zegt "Niet alle omzet telt mee".
   Zekerheid HOOG (letterlijk: niet genoemd), gelijk aan de bestaande behandeling van `VRIJ-SPORT` (onderdeel e).

**Zekerheid.** HOOG voor wettekst en bedragen 2026; MIDDEL voor de indeling in vier codes (afgeleid).
## NIEUW. ANBI, standaardformulier en vrijstelling Vpb: letterlijke controle op 21-11-2026 (SV-6-9-FISC)

**Vraag.** Zijn de waarden van `docs/BESLUITEN-FISCAAL.md` §47 (stellingen 6 en 9) die SV-6 en SV-9 gebruiken, op de dag van de bouw nog juist, voor welke jaren, en wat is de rangorde van de bronnen?

**Bronnen en jaartal** (gelezen op 21-11-2026; rangorde van `CLAUDE.md` §6.1: Belastingdienst boven de wettekst bij verschil):

| Waarde | Bron | Jaartal van de bron |
|---|---|---|
| Vrijstelling Vpb: winst van het jaar niet meer dan € 15.000, of met de vier voorafgaande jaren niet meer dan € 75.000; verlies telt als nihil | wetten.overheid.nl, Wet Vpb 1969 art. 6 lid 1 (BWBR0002672): versie "geldend van 01-01-2026 t/m heden" en versie "geldend van 01-01-2025 t/m 31-12-2025", beide letterlijk gelezen | 2025 en 2026 |
| Idem | Belastingdienst, "Vrijstelling voor stichting of vereniging" (belastingdienst.nl, pagina zonder datum): "De fiscale winst is in een jaar niet hoger dan € 15.000." en "...samen met de fiscale winsten in de daaraan voorafgaande 4 jaren niet hoger dan € 75.000." | zonder datum, bevestigd met de wettekst |
| Standaardformulier: € 50.000 baten (actief geld of goederen werven onder derden) of € 100.000 lasten (niet actief), "ten minste" | wetten.overheid.nl, Uitvoeringsregeling AWR 1994 art. 1a lid 8 (BWBR0006736): versies 01-01-2025 en 01-01-2026, letterlijk gelezen | 2025 en 2026 |
| Idem, "meer bedragen dan" | anbi.belastingdienst.nl/eisen-aan-een-anbi/publicatieplicht/ ("Publicatiedatum 15-07-2026 \| Laatste update 22-07-2026") | 2026 |
| Termijn: binnen zes maanden na afloop van het boekjaar | Uitvoeringsregeling AWR 1994 art. 1a lid 9 (zelfde versies); Belastingdienst, zelfde pagina: "binnen 6 maanden na afloop van het boekjaar publiceren" | 2025 en 2026 |
| Register van uitkeringen van een stichting | BW Boek 2 art. 2:290 lid 1 en 2, uit het Basiswettenbestand (BWBR0003045, versie 2026-07-01_0): "Het bestuur van de stichting houdt een register bij waarin de namen en adressen van alle personen worden opgenomen aan wie een uitkering is gedaan die niet meer bedraagt dan 25 procent van het voor uitkering vatbare bedrag in een bepaald boekjaar, alsmede het bedrag van de uitkering en de datum waarop deze uitkering is gedaan." en "Het register wordt regelmatig bijgehouden." | 2026 (in werking 08-07-2020) |

**Uitkomst.** Alle bedragen en de termijn zijn **letterlijk bevestigd, zekerheid HOOG**, en staan als vijf rijen met status `geverifieerd` in
`data/belasting/stichting-vereniging-parameters.csv`, geldig van 01-01-2025 tot en met 31-12-2026. Het verschil tussen de regeling ("ten minste") en de
Belastingdienst ("meer dan") bestaat nog; de app waarschuwt bij de strengere lezing (besluit SV6-5, bevestigt §47 besluit 2). De Belastingdienst-pagina over de
vrijstelling Vpb draagt geen datum: het jaartal volgt uit de wettekst.

**ONBEKEND gebleven.** (1) De waarden voor 2027 en voor jaren vóór 2025: de pagina's van wetten.overheid.nl tonen aangekondigde wijzigingen per 01-01-2027 voor
beide regelingen, waarvan de inhoud voor deze artikelen niet is gelezen. (2) De elfproef op een RSIN (bron niet gelezen). (3) Of rente en buitengewone baten onder "totale
baten" van art. 1a lid 8 vallen. (4) De veldindeling van de standaardformulieren. (5) Of het voor uitkering vatbare bedrag van art. 2:290 BW uit de boeken volgt.

**Besluit (regisseur, ter bevestiging door de operator).** De app gebruikt deze waarden alleen voor een signaal; zij berekent de winst niet, dient niets in en
publiceert niets. Voor een jaar waarvoor geen geverifieerde rij bestaat, toetst de kern niet en zegt de pagina dat.

## NIEUW. Fiscale oudedagsreserve (FOR-1, onderzoek 23-11-2026)

**Aanleiding.** Het IB-ontwerp noemde de FOR nog als te bouwen rekenkernpost en als parameter. De FOR is vervallen
voor boekjaren die aanvangen op of na 1-1-2023. Zonder besluit zou de bouw een niet-bestaande faciliteit of een
verkeerde parameterinventaris opleveren. De code (`crates/boekhoud-core/src/winstoverzicht.rs`, `ZELF_IB`) noemt al
alleen de afwikkeling van een bestaande oudedagsreserve; de documentatie liep achter.

<a id="for-1"></a>
#### FOR-1 — Geen nieuwe FOR; alleen afwikkeling van een bestaande reserve

- **Vraag:** bouwt de app de fiscale oudedagsreserve (FOR) als rekenkernpost, en welke parameters en schermen horen
  daarbij?
- **Besluit:** **Nee.** De FOR is vervallen voor boekjaren die aanvangen op of na 1-1-2023 (art. 3.67 en 3.68 Wet IB
  2001, "Vervallen"; Stb. 2022, 532, art. I onderdeel L en art. LIX lid 1 onder a). De app:
  - berekent **geen** jaarlijkse toevoeging, geen FOR-percentage en geen FOR-maximum;
  - heeft **geen** FOR-parameters in `data/belasting/` en geen FOR-scherm;
  - laat de **afwikkeling van een bestaande FOR** als **zelf-invulpost** in de IB-aangifte: afnemingen (art. 3.70 oud),
    omzetting in een lijfrente (art. 3.70 lid 1 onder a oud; art. 10a.29 lid 12), overdracht aan de partner of bij
    overlijden (art. 10a.29 lid 3–5); de app berekent haar niet en controleert haar niet. De ODV is het instrument voor
    pensioen in eigen beheer (DGA-L3), niet voor de FOR;
  - legt **geen FOR-specifieke seedrekening** aan: `BEivFir` is de generieke RGS-rekening voor fiscale reserves en
    `WMfo` de mutatierekening. Een administratie die de fiscale balans zelf bijhoudt, kan die RGS-rekeningen zelf
    toevoegen; de commerciële jaarrekening blijft ongewijzigd;
  - **overgangsrecht (art. 10a.29):** het kader is bekend (de oude afwikkelingsregels van art. 3.70–3.73 oud blijven voor
    bestaande reserves gelden), maar de details zijn niet onderzocht en blijven `ONBEKEND`; de gebruiker vult de
    afwikkeling in en de app berekent niets;
  - een boekjaar dat vóór 1-1-2023 begon, volgt voor dat boekjaar nog het oude recht; de app berekent dat niet en laat
    het zelf invullen.
- **Zekerheid:** HOOG voor de vervallen artikelen en de inwerkingtreding (letterlijk in W-IB25/W-IB26 en Stb. 2022, 532);
  MIDDEL voor het kader van het overgangsrecht (art. 10a.29; de oude artikelen zijn niet in deze repository gelezen);
  `ONBEKEND` voor de details van het overgangsrecht.
- **Bronnen:** W-IB25, W-IB26 art. 3.67 en 3.68; W-STB2022 art. I onderdeel L, art. LIX lid 1 onder a en art. I onderdeel
  KK (art. 10a.29); oude art. 3.70–3.73; `docs/onderzoek/MVP-50-FISCAAL-WINSTOVERZICHT.md` §3.7;
  `docs/onderzoek/DUBBELCHECK-WINSTOVERZICHT.md` rij "FOR vervallen per 1-1-2023".
- **Instelling:** nee.
- **Wijzigingen:** `docs/IB-AANGIFTE-FUNCTIONEEL-ONTWERP.md` §3, §5, §7 en §8 (FOR uit de rekenkern, de
  parameterinventaris en `ib_onderneming`); `docs/onderzoek/MVP-50-FISCAAL-WINSTOVERZICHT.md` §3.7 en
  `docs/onderzoek/DUBBELCHECK-WINSTOVERZICHT.md` verwijzen naar dit besluit. Geen code, data of migratie.
- **Status:** BESLOTEN door Claude op onderzoek (23-11-2026); de operator kan dit overrulen. De rapportstatus van de
  onderliggende onderzoeksbevinding blijft `REPORTED` tot de documentatie is geverifieerd.

## NIEUW. Lijfrente: jaarruimte blijft invoer (LIJF-1, onderzoek 24-11-2026)

**Aanleiding.** De documentatie sprak elkaar tegen: N18 in `AI-FUNCTIES-75-VOORSTEL.md` zei dat de kern de
jaarruimte berekent, terwijl N111 in `AI-PARTICULIER-50-VOORSTEL.md` en `crates/boekhoud-core/src/ib_aftrek.rs`
zeggen dat de app haar niet berekent. De app heeft wel de velden jaarruimte en reserveringsruimte en berekent de
aftrek, maar toonde de niet-aftrekbare premie niet.

<a id="lijf-1"></a>
#### LIJF-1 — De officiële jaarruimte is invoer, geen berekening

- **Vraag:** berekent de app de wettelijke jaarruimte en reserveringsruimte, of neemt de gebruiker de officiële
  uitkomst over?
- **Besluit:** de app **berekent de jaarruimte en reserveringsruimte niet**. De gebruiker neemt beide over van het
  officiële hulpmiddel van de Belastingdienst. De app:
  - begrenst de aftrek tot `min(premie, jaarruimte + reserveringsruimte)`;
  - gaat ervan uit dat de premie voor een **kwalificerende lijfrente** is betaald; de app controleert de
    productvoorwaarden niet;
  - toont de aftrekbare en de niet-aftrekbare lijfrentepremie in de bestaande aftrekstap (stap 8 in het
    ontwerp; in de UI stap 9 van 13);
  - heeft **geen** jaarruimte- of reserveringsruimteparameter in `data/belasting/` en **geen** AI-berekening ervoor;
  - vult niets in als de officiële uitkomst ontbreekt en schat niets (G4). Zolang de gebruiker de jaarruimte en
    reserveringsruimte niet heeft ingevuld, toont de app **geen aftrekconclusie** en is het totaal **voorlopig**;
    indienen is dan geblokkeerd. De berekening gebruikt 0 alleen als tussenstand. De niet-aftrekbare premie is geen
    fout; de app noemt haar expliciet als de ruimte bekend is.
- **Zekerheid:** MIDDEL voor de productregel: de officiële pagina (geraadpleegd 24-11-2026) noemt het hulpmiddel
  en de code past de opgegeven ruimte toe; de wettelijke formule is afgeleid en niet letterlijk gelezen
  (`ONBEKEND`). De **jaarruimteberekening** wordt niet gebouwd en is daarom niet nodig; de bestaande
  aftrekbegrenzing `min(premie, jaarruimte + reserveringsruimte)` blijft staan.
- **Bronnen:** Belastingdienst, *Hoe bereken ik mijn jaarruimte?*
  (https://www.belastingdienst.nl/wps/wcm/connect/nl/aftrek-en-kortingen/content/hoe-bereken-ik-mijn-jaarruimte,
  geraadpleegd 24-11-2026; de pagina noemt het hulpmiddel vanaf 2016);
  `docs/IB-AANGIFTE-FUNCTIONEEL-ONTWERP.md` §7; `crates/boekhoud-core/src/ib_aftrek.rs`;
  `docs/AI-PARTICULIER-50-VOORSTEL.md` N111.
- **Instelling:** nee.
- **Wijzigingen:** `docs/IB-AANGIFTE-FUNCTIONEEL-ONTWERP.md` §7 (niet-aftrekbare deel),
  `docs/AI-FUNCTIES-75-VOORSTEL.md` N18 (geen kernberekening), de bestaande stap 8 van de IB-wizard (uitkomstkaart
  met onbekend-toestand en alleen-lezen samenvatting) en de bijbehorende tests. Geen data of migratie.
- **Status:** BESLOTEN door Claude op onderzoek (24-11-2026); op 27-11-2026 vervangen door LIJF-2 voor de
  automatische berekening. De handmatige route blijft als fallback bestaan.

**Heronderzoek 27-11-2026.** De officiële 2026-parameters zijn beschikbaar (30,0%; franchise € 19.172;
inkomensgrens € 137.800; maximale jaarruimte € 35.589; maximale reserveringsruimte € 42.753), maar de
toepassing van de formule (de vermindering wegens pensioenaangroei) is regime- en UPO-afhankelijk en de
reserveringsruimte vraagt tien jaar historie. De operator heeft op 27-11-2026 besloten de berekening toch te
bouwen; zie LIJF-2. Zie [LIJFRENTE-JAARRUIMTE-2026.md](onderzoek/LIJFRENTE-JAARRUIMTE-2026.md) voor de bronnen
en de invoer die daarvoor nodig is.

## NIEUW. Lijfrente: automatische berekening 2026 (LIJF-2, 27-11-2026)

**Aanleiding.** De operator heeft op 27-11-2026 besloten dat de app de jaarruimte en reserveringsruimte
automatisch berekent, in plaats van de gebruiker alleen de officiële uitkomst te laten overnemen. De
handmatige route blijft als fallback bestaan.

<a id="lijf-2"></a>
#### LIJF-2 — Automatische berekening met UPO, regime en tienjaarshistorie

- **Besluit:** de app berekent de jaarruimte en reserveringsruimte voor 2026 uit:
  - het inkomen van het voorafgaande jaar (box 1);
  - het pensioenregime: geen, oud (30 juni 2023), WTP-leeftijdsafhankelijk of WTP-vlak;
  - factor A bij het oude regime, of het bedrag onder *Jaarruimte* op het UPO bij een WTP-regime;
  - de nettopensioenpremie (gedeeld door de nettofactor 0,505);
  - de onbenutte jaarruimte per jaar voor de tienjaarshistorie.
- **Formule:** `30% × (min(inkomen, € 137.800) − € 19.172)`, begrensd door de gepubliceerde maximumjaarruimte
  van € 35.589, verminderd met de pensioenaangroei en het nettopensioen. De reserveringsruimte is de som van de
  opgegeven onbenutte jaarruimtes, begrensd door € 42.753. Een negatieve uitkomst wordt nul. De bedragen
  worden op centen afgerond; de gepubliceerde cap wordt apart toegepast en niet uit de formule afgeleid.
- **Grenzen:** de app importeert geen UPO en doet geen AI-berekening; de gebruiker neemt de UPO-gegevens over.
  Ontbreken of zijn de invoer ongeldig, dan toont de app geen aftrekconclusie, is het totaal voorlopig en is
  indienen geblokkeerd. De bestaande `min(premie, ruimte)`-begrenzing blijft de aftrek bepalen.
- **Zekerheid:** HOOG voor de parameters (officiële PDF 2026, FISIN 2026 en Kennisgroep KG:070:2024:3);
  MIDDEL voor de toepassing per gebruiker, omdat het regime en de UPO-bedragen door de gebruiker worden
  overgenomen en niet automatisch worden gecontroleerd.
- **Bronnen:** *Belangrijkste wijzigingen belastingen 2026* (PDF versie 1.1, tabel 38, p. 26);
  Belastingdienst FISIN 2026 §15.2.2; Kennisgroep KG:070:2024:3 (bijgewerkt 07-04-2026);
  [LIJFRENTE-JAARRUIMTE-2026.md](onderzoek/LIJFRENTE-JAARRUIMTE-2026.md).
- **Instelling:** nee.
- **Wijzigingen:** `data/belasting/ib-parameters-2026.csv` (jaarruimteparameters), de rekenkern
  (`bereken_lijfrente_ruimte`), de IB-app/contracten, de webstap 8 en de tests. Geen migratie.
- **Open:** WTP-leeftijdsafhankelijk (A2) en de herleide-premieformule `A = Y/X × B + Z`; de peildatum
  30 juni 2023 wordt als gebruikerskeuze gevraagd, niet automatisch gevalideerd. De premiegrondslag is een
  gebruikersinvoer; de app controleert de productvoorwaarden en de AOW-leeftijdsgrens alleen via de
  bevestiging.
- **Uitvoeringscorrectie 27-11-2026 (geen nieuwe operatorbeslissing):** de eerste implementatie berekent A2
  niet automatisch; die gebruiker gebruikt de handmatige route. De oorspronkelijke LIJF-2-belofte blijft
  staan en A2 blijft open. De invoer voor de formule is de **premiegrondslag** (loon, winst vóór
  ondernemersaftrek, resultaat uit overige werkzaamheden en periodieke uitkeringen), niet het hele box
  1-inkomen.
- **Status:** BESLOTEN door de operator op 27-11-2026; aangevuld door LIJF-3.

## NIEUW. Lijfrentedossier: A2, UPO-import, premiegrondslag en tienjaarshistorie (LIJF-3, 27-11-2026)

<a id="lijf-3"></a>
#### LIJF-3 — Uitbreiding van de automatische berekening

- **Aanleiding:** de operator heeft op 27-11-2026 gevraagd de resterende LIJF-2-scope en de
  afbakeningspunten te implementeren: A2, UPO-import, historische herberekening en verval,
  premiegrondslag uit de wettelijke bestanddelen, de 1953-grens en een expliciete bevestiging dat de
  premie voor een kwalificerende lijfrente is betaald.
- **A2:** voor WTP-leeftijdsafhankelijk wordt `A = Y/X × B + Z` gebruikt. `Y` is de in het vorige jaar
  ingelegde premie voor ouderdom en partnerpensioen, `X` is het 38r-maximum maal de pensioengrondslag,
  `B` is het 18a-percentage maal de pensioengrondslag en `Z` is de nettopensioenpremie gedeeld door de
  nettofactor. De drie bedragen Y, X en B worden door de gebruiker uit de berekening van de
  pensioenuitvoerder overgenomen; de app controleert ze niet bij de uitvoerder.
- **UPO-import:** de app leest geplakte UPO-tekst of een tekstbestand. Zij herkent Factor A,
  Jaarruimte, pensioengrondslag, nettopensioenpremie en het jaartal. Een binaire PDF wordt niet
  geparseerd; de gebruiker kopieert de tekst uit de PDF. De tekst wordt niet opgeslagen of verstuurd.
- **Premiegrondslag:** de app vraagt loon, winst vóór ondernemersaftrek, resultaat uit overige
  werkzaamheden en periodieke uitkeringen. Box 2 en het eigen-woningsaldo horen niet in de
  premiegrondslag en worden niet toegevoegd. De som wordt op de wettelijke grens van € 137.800
  begrensd.
- **Leeftijd:** is de gebruiker geboren vóór 1 september 1953, dan is de jaarruimte 2026 nul; de
  reserveringsruimte uit eerdere jaren kan wel worden gebruikt. De app vraagt de geboortedatum en past
  deze grens toe.
- **Historie en verval:** de app vraagt per jaar 2016–2025 de premiegrondslag en pensioenaangroei van
  het **jaar ervoor**, het regime, een handmatige jaarruimte voor A2, de FOR-dotatie (2016–2022) en de
  al benutte premie. Zij berekent de jaarruimte per jaar opnieuw met de historische parameters, trekt de
  benutting af en telt alleen de onbenutte bedragen van 2016–2025 op tot € 42.753. Een jaar buiten dat
  venster of een dubbel jaar is ongeldig. Hiermee is de reserveringsruimte geen optelling van losse
  invoerbedragen meer. Na een geldige automatische berekening toont de app de herberekende jaarruimte,
  de al benutte premie en het onbenutte deel per jaar in een tabel, zodat de gebruiker de optelling kan
  controleren.
- **Kwalificatie:** de gebruiker bevestigt dat de premie voor een kwalificerende lijfrente is betaald.
  De app controleert de productvoorwaarden niet.
- **Parameters:** `data/belasting/lijfrente-jaarruimte-historie.csv` bevat per jaar het percentage, de
  franchise, de maximale premiegrondslag na franchise, de maximale jaarruimte, de factor A en de
  nettofactor. De maximale inkomensgrens wordt in de kern uit `max_premiegrondslag + franchise`
  afgeleid; de franchise wordt dus één keer afgetrokken. De percentages, franchise, maximale
  premiegrondslag en maximale jaarruimte zijn per jaar gecontroleerd tegen tabel 38 van
  *Belangrijkste wijzigingen belastingen* (Ministerie van Financiën) voor dat jaar; de factor A volgt
  uit Wet IB 2001 art. 3.127 lid 4 en de nettofactor uit 1 minus het hoogste box 1-tarief. Alle rijen
  2016–2025 staan daarom op `geverifieerd`. De 2026-waarden staan in `ib-parameters-2026.csv`.
- **Bronnen historie:** *Belangrijkste wijzigingen belastingen 2016* (open.overheid.nl, document
  `ronl-00e3397935b3e5d5ff923a2c8dd7d29f8ad00a68`, tabel 38), *2017* (Ministerie van Financiën,
  tabel 38, kopie bij Koeleman Accountants), *2018* (`ronl-94e74b38-0242-4704-b462-678f68b484e7`),
  *2019* (`ronl-a3e2ef7d-a03b-47d9-82ed-d0c16e67a89f`), *2020* (Ministerie van Financiën, tabel 38,
  kopie bij Koeleman Accountants), *2021* (`ronl-04947996-d528-4eac-afb0-6aa936dc577e`) en *2022*
  (`ronl-acc574eb-1c51-43d6-a2ac-69b39bcb6d35`). Voor de factor A: Wet IB 2001 art. 3.127 lid 4 en
  KG:070:2024:3. Voor de nettofactor: Wet IB 2001 art. 5.16 lid 4, KG:070:2023:6 en het hoogste
  box 1-tarief van hetzelfde jaar.
- **Jaargang:** een rij `2016` bevat het inkomen en de pensioenaangroei van 2015; de app gebruikt de
  parameters van 2016. Een UPO met peildatum 2024 wordt aan de rij 2025 gekoppeld; een UPO met peildatum
  2025 aan de berekening 2026. Voor 2016–2022 wordt de FOR-dotatie afgetrokken. De historische
  nettofactor is 0,48 voor 2016–2017, 0,4805 voor 2018, 0,4825 voor 2019 en 0,505 vanaf 2020.
- **Grenzen:** de A2-historie gebruikt een handmatige jaarruimte per jaar, omdat de app de historische
  X- en B-bedragen niet uit een UPO kan afleiden. De UPO-import is tekst, geen PDF-extractie. De
  productvoorwaarden en de pensioenuitvoerder worden niet gecontroleerd. De handmatige fallback vraagt
  geen geboortedatum of kwalificatiebevestiging; de gebruiker is daar zelf verantwoordelijk voor de
  officiële uitkomst en de voorwaarden.
- **Zekerheid:** HOOG voor de 2026-parameters, de historische parameters 2016–2025 en de wettelijke
  formules; MIDDEL voor de gebruikersinvoer; ONBEKEND per gebruiker zonder volledige invoer.
- **Status:** BESLOTEN door de operator op 27-11-2026.

#### Uitvoeringscorrectie 28-11-2026 — A2-historie, UPO-PDF en productgegevens

Deze correctie bouwt de drie open afbakeningspunten van LIJF-3 af; zij is een uitvoering van het
bestaande besluit en geen nieuwe operatorbeslissing.

- **A2-historie:** de app vraagt per A2-jaar de **pensioengrondslag** en **Y** (de in het jaar ervoor
  ingelegde premie voor ouderdom en partnerpensioen). De app leidt **X** af uit de wettelijke 38r-staffel
  en **B** uit het vlakke 18a-percentage van 30%, beide maal de pensioengrondslag, met de leeftijd op
  31 december van het jaar ervoor. Daarna geldt `A = Y/X × B + Z`; Z is de nettopensioenpremie gedeeld
  door de historische nettofactor. De staffel staat in
  `data/belasting/lijfrente-a2-percentages.csv` (11 leeftijdsrijen, vanaf 1 juli 2023, `geverifieerd`).
  A2 is daarom alleen voor het jaarruimtejaar **2025** automatisch; 2024 en eerder niet, omdat 2023
  een overgangsjaar is met een deel oud regime. Een oude opgeslagen handmatige A2-jaarruimte blijft
  voor die jaren als terugval werken.
- **UPO-PDF:** de desktop leest een UPO-PDF lokaal met de bestaande `pdf-extract`/`lopdf`-lezer uit
  `apps/desktop/src-tauri/src/via.rs`. De tekst wordt niet opgeslagen en niet verstuurd; de webclient
  blijft bij tekst of een tekstbestand. De leesactie krijgt een eigen auditregel
  (`upo_pdf_gelezen`).
- **Product en aanbieder:** de gebruiker vult de pensioenuitvoerder of financiële instelling en de soort
  lijfrente (verzekering, rekening of beleggingsrecht) in en bevestigt dat het product aan de wettelijke
  voorwaarden voldoet. De app **controleert de aanbieder en de productvoorwaarden niet bij een derde**;
  zonder die bevestiging blokkeert de app de aftrek. De voorwaarden komen uit de Belastingdienst-pagina
  *Lijfrente* (geraadpleegd 28-11-2026): een toegelaten financiële instelling, een vaste en gelijkmatige
  periodieke uitkering, uitkering op een vooraf bepaald moment en tijdig vastgestelde termijnen; een
  nettolijfrente is niet aftrekbaar.
- **Bronnen:** Wet LB 1964 art. 18a lid 1 (30%) en art. 38r lid 1 (staffel), zoals gepubliceerd op
  wetten.overheid.nl; KG:070:2024:3 voor de formule en de UPO-iconen; Belastingdienst *Lijfrente* voor
  de productvoorwaarden.
- **Status:** uitgevoerd op 28-11-2026; de zekerheid is HOOG voor de wettelijke percentages en MIDDEL
  voor de gebruikersinvoer. De app blijft zonder volledige invoer geen aftrekconclusie geven.

#### Aanvulling 28-11-2026 — historische parameters en resultaat per jaar

De historische parameters 2016–2022 zijn gecontroleerd tegen tabel 38 van de jaarlijkse publicatie
*Belangrijkste wijzigingen belastingen* en staan nu op `geverifieerd`. Daarbij is de nettofactor
gecorrigeerd naar 0,4805 (2018), 0,4825 (2019) en 0,505 (2020); de oude waarde 0,48 was voor die
jaren te laag. De factor A blijft 6,50 voor 2016–2017 en 6,27 vanaf 2018. De berekende
jaarruimte, de benutting en het onbenutte deel per jaar worden na de automatische berekening in de
wizard getoond, zodat de opgetelde reserveringsruimte controleerbaar is. De waarden zijn geen nieuwe
operatorbeslissing; zij herstellen de bron en de zichtbaarheid van het bestaande LIJF-3-besluit.
De bron-URL's staan in [LIJFRENTE-JAARRUIMTE-2026.md](onderzoek/LIJFRENTE-JAARRUIMTE-2026.md).

## NIEUW. Contributie zonder tegenprestatie buiten de btw (SV-8c-FISC, onderzoek 25-11-2026)

**Aanleiding.** SV-42 en SV-49 (`docs/BESLUITEN.md`) vragen een regelsoort *buiten de btw* op een verkoopfactuur,
bijvoorbeeld voor contributie zonder tegenprestatie. Voor de bouw is vastgesteld op welke grondslag zo'n regel buiten
de heffing valt en wie dat beoordeelt.

<a id="sv-8c-fisc-1"></a>
#### SV-8c-FISC-1 — Buiten de btw alleen zonder rechtstreeks verband; de gebruiker beoordeelt, de app beslist niet

- **Vraag:** valt contributie van een vereniging of stichting buiten de btw, en mag de app dat als standaard nemen?
- **Bevinding:**
  - Een dienst is alleen belast als er een **rechtstreeks verband** is tussen de dienst en de ontvangen vergoeding
    (HvJ EG 3 maart 1994, C-16/93, *Tolsma*, aangehaald in HvJ EG 21 maart 2002, C-174/00, *Kennemer Golf*, r.o. 39;
    Wet OB 1968 art. 1 onderdeel a en art. 7 lid 1). Geen rechtstreeks verband betekent geen prestatie onder
    bezwarende titel en dus geen heffing.
  - **Maar:** volgens *Kennemer Golf* (dictum punt 3, r.o. 40-41) **kan** een vaste jaarlijkse contributie wel de
    tegenprestatie zijn voor de diensten van een (sport)vereniging, ook als een lid de voorzieningen niet of niet
    regelmatig gebruikt. Contributie is dus **niet** vanzelf buiten de btw; bij een sportvereniging is zij vaak
    vergoeding voor een (eventueel vrijgestelde, art. 11 lid 1 onderdeel e) dienst.
  - Lagere rechtspraak oordeelt per geval (onder meer contributie gelijk voor alle leden ongeacht deelname, geen
    verband met de activiteiten: niet belast; de inspecteur draagt de bewijslast). Dat is secundair en hier alleen
    als illustratie genoemd, niet als bron.
  - De pagina van de Belastingdienst *Stichtingen en verenigingen: omzet en btw* (geraadpleegd 25-11-2026, zonder
    jaartal op de pagina) noemt contributie alleen als voorbeeld van omzet van een sportvereniging en zegt **niets**
    over contributie buiten de btw. Een uitdrukkelijke tekst van de Belastingdienst is **niet gevonden** (`ONBEKEND`).
- **Besluit:** de regelsoort *buiten de btw* wordt gebouwd als **keuze van de gebruiker per regel met een verplichte
  reden**, nooit als standaard voor contributie en nooit door AI of de app gekozen. De lidsoort heeft geen standaard
  *buiten de btw*; de gebruiker kiest die uitdrukkelijk. De hulptekst noemt het criterium (geen rechtstreeks verband
  tussen betaling en een prestatie aan het lid) en dat een vaste contributie voor het gebruik van voorzieningen wél
  een vergoeding kan zijn (*Kennemer Golf*). De reden staat op de factuur ("Buiten de btw: {reden}.") en in
  `journaalregel.btw_buiten_reden` (migratie 042), zodat de keuze controleerbaar blijft.
- **Gevolg voor de aftrek (aangevuld 25-11-2026 na de review).** Wie naast economische activiteiten ook
  activiteiten buiten de werkingssfeer verricht, mag de btw op gemengde kosten alleen aftrekken voor zover die aan de
  economische activiteit zijn toe te rekenen (HvJ EG 13 maart 2008, C-437/06, *Securenta*, dictum punt 1,
  https://eur-lex.europa.eu/legal-content/NL/TXT/?uri=CELEX:62006CJ0437); de btw op aanschaf voor andere dan
  belaste handelingen is in zoverre niet aftrekbaar (HvJ EG 12 februari 2009, C-515/07, *VNLTO*, dictum,
  https://eur-lex.europa.eu/legal-content/NL/TXT/?uri=CELEX:62007CJ0515). Beide letterlijk gecontroleerd op
  25-11-2026 (zekerheid HOOG voor de regel). De toerekeningsmethode is **niet** vastgesteld (`ONBEKEND`); de app
  rekent daarom niets uit maar geeft een melding en een controlepunt: "Er is omzet buiten de btw; beoordeel de aftrek
  van gemengde kosten." De hulptekst raadt eerst aan te beoordelen of een vrijstelling (VRIJ-LEDEN, VRIJ-SPORT) past.
- **Zekerheid:** HOOG voor het criterium (letterlijk in het arrest); MIDDEL voor de toepassing op contributie
  (afhankelijk van de feiten); LAAG/`ONBEKEND` voor een standpunt van de Belastingdienst.
- **Bronnen:** HvJ EG C-174/00 *Kennemer Golf*, https://eur-lex.europa.eu/legal-content/NL/TXT/?uri=CELEX:62000CJ0174
  (2002); HvJ EG C-16/93 *Tolsma* (1994, via r.o. 39 van C-174/00; de uitspraak zelf is in deze ronde niet geopend);
  Wet OB 1968 art. 1 en 7 (https://wetten.overheid.nl/BWBR0002629, versie 2026 niet letterlijk geciteerd);
  Belastingdienst, https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/bijzondere_regelingen/stichtingen_en_verenigingen/omzet-en-btw.
- **Instelling:** nee (keuze per regel).
- **Wijzigingen:** `docs/STICHTING-VERENIGING-FO.md` §8 (SV-8c, plan voor de bouw); geen data.
## NIEUW. Productie en magazijn: rekeningen, vervaardigingsprijs en telverschillen (PROD-3, PROD-15, MAG-4; onderzoek 25-11-2026, behoudende variant, ter bevestiging door de operator)

> **Verwijzing, toegevoegd 28-11-2026:** PROD-3, PROD-15 en MAG-4 hieronder zijn **vervangen** door PROD-3-V2, PROD-15-V2 en MAG-4-V2 in de sectie *Vervolgonderzoek kasstelsel, productie en magazijn* (28-11-2026), waar de wettekst en RGS 3.8 wel zijn gelezen. De tekst hieronder blijft staan als herkomst en is niet gewijzigd.

**Onderzoek en zijn grens.** Gezocht op 25-11-2026 in de bronnen van `CLAUDE.md` §6.1. **Geen officiële brontekst is bereikt:**
`wetten.overheid.nl` (Boek 2 BW, art. 388 en art. 369) gaf op twee adressen (de artikelpagina en de `jci1.3`-verwijzing) alleen de melding *Veiligheidscontrole niet gelukt*; `referentiegrootboekschema.nl` toonde alleen de nieuwsberichten (*Bètaversie* en *Alfaversie RGS 3.9 gepubliceerd*, zonder datum in de pagina) en geen codelijst;
de Richtlijnen voor de jaarverslaggeving (RJ 220 *Voorraden*, RJ 221 *Onderhanden projecten*) zijn niet openbaar bereikt; `belastingdienst.nl` is voor dit onderwerp niet geraadpleegd (de vraag gaat over de jaarrekening, niet over een fiscale waarde).
Wat wel bereikt is: een secundaire uitleg (Lawyrup, *Voorschriften omtrent de grondslagen van de waardering en van bepaling van het resultaat*, laatste bewerking 2022/2023, geen wettekst en niet de toestand van 2026), een zoekresultaat over art. 2:369 BW (de indeling van de voorraden), en `data/rgs/rgs-taxonomie-structuur.csv` (RGS 3.8, `geverifieerd`).
De secundaire bron is **intern tegenstrijdig** over de vraag of een redelijk deel van de indirecte kosten in de vervaardigingsprijs *wordt* of *kan worden* opgenomen en is daarom niet bruikbaar als bewijs. Geen enkele inhoudelijke regel hieronder is dus `HOOG`.

### PROD-3. Rekeningen voor toegerekende productiekosten en onderhanden productie
- **Vraag:** welke grootboekrekening of RGS-code krijgt de credit voor arbeid, machine en overhead die in de voorraad worden opgenomen, en welke rekening de onderhanden productie bij een periodegrens (`docs/PRODUCTIE-FO.md` §9)?
- **Gevonden:** in `data/rgs/rgs-taxonomie-structuur.csv` (RGS 3.8, `geverifieerd`) bestaan `BVrdGeh` (grond- en hulpstoffen), `BVrdHal` (halffabrikaten), `BVrdGep` (gereed product) en `BVrdHan` (handelsgoederen), plus `BProOnp` (*Onderhanden projecten in opdracht van derden*, een vordering op opdrachtgevers: een ander begrip dan onderhanden productie).
  Een code voor *toegerekende productiekosten* of *onderhanden productie* **staat er niet in**. Art. 2:369 BW noemt blijkens een zoekresultaat *onderhanden werk* als aparte voorraadpost; de RGS-code daarvan is niet vastgesteld. RGS 3.9 bestaat in alfa en bèta en is niet onderzocht.
- **Besluit (behoudend, G4):** de app **stelt geen rekening voor**. De gebruiker kiest beide rekeningen in *Instellingen → Productie*; de vijf rekeningen gelden samen of geen (KASSA-9); *Onderhanden productie boeken* staat **uit** en wordt pas gebouwd na een onderzoek dat een code oplevert. Tot dan meldt het afsluiten van een periode de open orders met hun netto verbruik, zonder boeking.
- **Zekerheid:** `LAAG` voor de afwezigheid van een code (alleen de repository-CSV en een niet-ladende site zijn nagelopen); `HOOG` voor de aanwezigheid van `BVrdGeh`, `BVrdHal` en `BVrdGep` (CSV, RGS 3.8). Jaartal: RGS 3.8; 3.9 niet onderzocht.
- **Instelling:** ja (rekeningen en schakelaar, standaard leeg en uit).
- **Wijzigingen:** geen; zo staat het al in `docs/PRODUCTIE-FO.md` §9. Open punt PROD-3 verandert van *open* in *beslist, behoudend*.
- **Status:** BESLOTEN door Claude op onderzoek (25-11-2026), met een zekerheid die de operator kan overrulen; het onderzoek in de RGS-taxonomie 3.8 en 3.9 zelf blijft **open**.

### PROD-15. Vervaardigingsprijs: welke kosten mogen in de voorraadwaarde (BW 2:388, RJ 220)
- **Vraag:** mag of moet een deel van de indirecte kosten en de rente in de vervaardigingsprijs van een eigen product, en geldt dat anders voor de jaarrekening dan voor de fiscale winst?
- **Gevonden:** alleen de secundaire uitleg hierboven: de vervaardigingsprijs omvat de inkoopkosten van gebruikte grond- en hulpstoffen en de rechtstreeks toe te rekenen kosten, en een *redelijk deel* van de indirecte kosten (en de rente op schulden) kan, of moet, worden opgenomen; de bron is hierover niet eenduidig. De wettekst zelf, RJ 220 en de fiscale regel (goed koopmansgebruik) zijn **niet gelezen**.
- **Besluit (behoudend):** het **overheadpercentage is standaard 0** en de app brengt geen kostensoort uit zichzelf in rekening. De gebruiker neemt bewust arbeid, machine en overhead op door tarieven en een percentage in te vullen. De afrondingsdialoog en het boekingsvoorstel noemen: *De toerekening van kosten aan de voorraad is uw keuze; laat haar door uw boekhouder of accountant beoordelen.* De app beweert niet dat het voorstel voldoet aan BW 2:388, RJ 220 of de fiscale waardering.
- **Zekerheid:** `LAAG`.
- **Instelling:** ja (overheadpercentage, standaard 0; per order vastgelegd).
- **Wijzigingen:** `docs/PRODUCTIE-FO.md` §9 noemt de standaard al; de tekst in de dialoog komt bij de bouw (acceptatiecriterium 7 uitgebreid).
- **Status:** BESLOTEN door Claude op onderzoek zonder bereikbare bron (25-11-2026); **het onderzoek in de wettekst en RJ 220 blijft open en is een voorwaarde voor een release van het boekingsvoorstel zonder deze waarschuwing** (`CLAUDE.md` §6.1 punt 6).

### MAG-4. Telverschillen van het magazijn in het grootboek
- **Vraag:** krijgt een telverschil een boekingsvoorstel (rekening *voorraadverschillen*), zoals de kostprijs van de omzet van de kassa (KASSA-9)?
- **Gevonden:** `data/rgs/rgs-taxonomie-structuur.csv` heeft `WKprInhVrv` (*Voorraadverschillen handelsgoederen*, RGS 3.8, `geverifieerd`) en het mkb-schema heeft `7250` *Afschrijving voorraadverliezen* (`te-valideren`); de zzp-voorraadrekeningen zijn `te-valideren`. Voor halffabricaten, gereed product en grondstoffen is geen verschilcode vastgesteld; of een telverschil bij eigen productie anders boekt, is niet onderzocht.
- **Besluit (behoudend):** **geen boekingsvoorstel voor telverschillen.** Besluit VOORRAAD-2 blijft gelden. Een verwerkte telling past de voorraad aan (via de bestaande telling, VOORRAAD-5) en toont de waarde van het verschil met de melding *Niet in het grootboek geboekt; boek het verschil zelf in het memoriaal*. Een voorstel komt pas na een besluit op onderzoek, met rekeningen die de gebruiker kiest.
- **Zekerheid:** `LAAG` voor de boekingsregel; `HOOG` voor de aanwezigheid van `WKprInhVrv` (CSV, RGS 3.8).
- **Instelling:** nee.
- **Wijzigingen:** `docs/MAGAZIJN-FO.md` §9 en §18 (MAG-4 beslist, behoudend).
- **Status:** BESLOTEN door Claude op onderzoek (25-11-2026); de operator kan dit overrulen.

## NIEUW. OSS-boekingsstroom en kasstelsel: de vier open punten van `docs/OSS-KASSTELSEL-ICP-FO.md` §3 (OSS-B1 t/m OSS-B4, onderzoek 25-11-2026, SCOPE-OSS-1)

**Aanleiding.** Besluit SCOPE-OSS-1 (`docs/BESLUITEN.md`, 25-11-2026) laat de OSS-boekingsstroom bouwen en de vier open
punten per punt beslissen op onderzoek volgens `CLAUDE.md` §6.1. Bronnen in volgorde van rang: Belastingdienst, de wet
(Wet OB 1968, geldend op 01-01-2026, opgehaald uit het officiële BWB-bestand `BWBR0002629_2026-01-01_0.xml` van
repository.officiele-overheidspublicaties.nl), de btw-richtlijn. Waar geen bron iets zegt, geldt de behoudende variant of
kiest de gebruiker (G4).

**Jaartal van de bronnen.** De Belastingdienstpagina's tonen geen jaartal of wijzigingsdatum; zij zijn op 25-11-2026
geraadpleegd en geven de regel die op die datum geldt. Dat is als jaar 2026 genoteerd, met die beperking. De Wet OB is de
versie geldig vanaf 01-01-2026.

**Bronnen.**

| Code | Bron | Jaar |
|---|---|---|
| BD-EUPART | Belastingdienst, *Btw bij goederen aan EU-particulieren*, https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-goederen-eu-particulieren | geraadpleegd 25-11-2026, geen datum op de pagina |
| BD-OSS | Belastingdienst, *Btw melden via het eenloketsysteem (OSS)*, https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-melden-eenloketsysteem | geraadpleegd 25-11-2026, geen datum op de pagina |
| BD-KAS | Belastingdienst, *Kasstelsel*, https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aangifte_doen_en_betalen/bereken_het_bedrag/hoe_berekent_u_het_btw_bedrag/kasstelsel/kasstelsel | geraadpleegd 25-11-2026, geen datum op de pagina |
| WOB-2026 | Wet op de omzetbelasting 1968, geldend vanaf 01-01-2026: art. 6k (drempel € 10.000), art. 26 (kasstelsel), art. 29 (vermindering van de maatstaf), https://wetten.overheid.nl/BWBR0002629/2026-01-01 | 2026 |
| BTWRL | Richtlijn 2006/112/EG (btw-richtlijn), art. 59 quater en art. 369 bis t/m 369 duodecies (Unieregeling), https://eur-lex.europa.eu/legal-content/NL/TXT/?uri=CELEX:32006L0112 | basistekst 2006 met latere wijzigingen; de geconsolideerde versie is niet letterlijk gecontroleerd |
| RGS-LOK | `data/rgs/rgs-taxonomie-structuur.csv` (RGS 3.8, `BSchBepBtw` niveau 4 `geverifieerd`) | RGS 3.8 |

<a id="oss-b1"></a>
#### OSS-B1 — Rekening voor te betalen OSS-btw: nummer en RGS-code

- **Vraag:** welk nummer en welke RGS-code krijgt "Te betalen btw eenloketsysteem (OSS)" (RA-01 noemt beide `TE VALIDEREN`)?
- **Besluit:** nieuwe balansrekening **`2102` "Te betalen btw eenloketsysteem (OSS)"**, type passief, in de
  MKB-uitbreiding direct na `2100` en `2101`. RGS-code **`BSchBepBtw`** (niveau 4, *Te betalen Omzetbelasting*). Het nummer is
  een eigen keuze binnen de btw-reeks van het rekeningschema (vrij in alle vijf schema's in `data/grootboekschema/`, gecontroleerd
  25-11-2026); het is geen fiscale waarde. Een aparte RGS-code op niveau 5 voor OSS is **niet gevonden**; de rij krijgt daarom
  `status_rgs = te-valideren` met de toelichting "geen eigen RGS-code voor OSS gevonden; niveau 4 aangenomen". De OSS-btw komt
  **niet** op `2100`, omdat zij niet in de Nederlandse aangifte hoort (BD-TOEL26 1a, al geciteerd in RA-01) en de
  aansluiting van `2100` met de aangifte anders breekt.
- **Zekerheid:** HOOG voor "apart van de Nederlandse btw" (BD-OSS: de melding staat los van de aangifte); MIDDEL voor
  `BSchBepBtw` (afgeleid: OSS-btw is te betalen omzetbelasting); LAAG voor een eventuele specifiekere RGS-code (niet gevonden).
- **Bronnen:** BD-OSS, RGS-LOK, RA-01.
- **Instelling:** nee. De gebruiker mag de rekening hernoemen of hernummeren zoals elke rekening.
- **Wijzigingen (bouwtaak, niet in deze ontwerplevering):** rij `2102` in `data/grootboekschema/grootboekschema-mkb-uitbreiding.csv` (`status_rgs = te-valideren`);
  `docs/OSS-KASSTELSEL-ICP-FO.md` §5; migratieontwerp `docs/f20/migratie-ontwerp/*/NNN_oss.sql`.
- **Status:** BESLOTEN door Claude op onderzoek (25-11-2026); de operator kan dit overrulen.

<a id="oss-b2"></a>
#### OSS-B2 — OSS-drempel: wat telt, vanaf welke levering, en terugkeer

- **Vraag:** hoe bewaakt de app de drempel van € 10.000, welke levering valt als eerste onder het tarief van het land van de
  klant, en wanneer mag weer Nederlandse btw?
- **Besluit:**
  1. De teller telt per **kalenderjaar** de vergoedingen **exclusief btw** van afstandsverkopen van goederen binnen de EU én van
     de diensten van art. 6h Wet OB (telecommunicatie, omroep, elektronische diensten) aan niet-ondernemers in **alle andere
     EU-landen samen** (BD-EUPART: "Tel de omzetbedragen exclusief btw", digitale diensten "tel die omzet dan mee"; WOB-2026 art.
     6k lid 1 onderdeel c).
  2. De drempel geldt alleen als hij **ook in het voorafgaande kalenderjaar** niet is overschreden (WOB-2026 art. 6k lid 1
     onderdeel c, "en heeft dit bedrag ook niet overschreden in de loop van het voorafgaande kalenderjaar"). Is het vorige jaar
     overschreden, dan geldt OSS het hele jaar.
  3. Wordt de drempel in de loop van het jaar overschreden, dan geldt het tarief van het land van de klant **vanaf die datum**
     (art. 6k lid 2). **Behoudende uitleg:** de levering waardoor het totaal boven € 10.000 komt, valt **zelf al** onder het land
     van de klant. De app splitst die levering niet.
  4. **Terugkeer:** pas na een volledig kalenderjaar onder of op de drempel mag vanaf **1 januari** van het jaar daarna weer
     Nederlandse btw (BD-EUPART). De app stelt dat voor; de gebruiker bevestigt.
  5. **Vrijwillige keuze** voor buitenlandse btw onder de drempel: een instelling met ingangsdatum; zij geldt minimaal twee jaar
     (BD-EUPART: "minimaal 2 jaar"; art. 6k lid 3). De app weigert uitzetten binnen die twee jaar met een Nederlandse melding.
  6. De teller rekent uit de `oss_regel`-rijen en de facturen onder de drempel met een EU-land van levering; zonder die
     gegevens toont zij `ONBEKEND`, geen nul.
- **Zekerheid:** HOOG voor punten 1, 2, 4 en 5 (letterlijk in BD-EUPART en art. 6k); MIDDEL voor punt 3 (art. 6k lid 2 zegt
  "vanaf die datum"; dat de overschrijdende levering zelf meetelt, staat er niet letterlijk; de behoudende uitleg voorkomt te
  weinig buitenlandse btw); HOOG voor punt 6 (G3).
- **Bronnen:** BD-EUPART, WOB-2026 art. 6k, BTWRL art. 59 quater.
- **Instelling:** S01 (OSS aan, ingangsdatum), S02 (drempel bewaken) bestaan; nieuw **S02a** "Vrijwillig buitenlandse btw onder
  de drempel" met ingangsdatum (standaard uit).
- **Wijzigingen:** drempel als datarij `oss-drempel;10000;EUR;2021-07-01;;BD-EUPART;geverifieerd` in een nieuw bestand
  `data/btw/oss-parameters.csv` (bouwtaak); FO §5.3.
- **Status:** BESLOTEN door Claude op onderzoek (25-11-2026); de operator kan dit overrulen.

<a id="oss-b3"></a>
#### OSS-B3 — Kasstelsel: overgang en creditnota

> **Verwijzing, toegevoegd 28-11-2026:** aangevuld door OSS-B3-V2 in de sectie *Vervolgonderzoek kasstelsel, productie en magazijn* (28-11-2026): punt 3 is aangescherpt en de vraag over een fiscalist is vervallen. De tekst hieronder is niet gewijzigd.

- **Vraag:** wat gebeurt met een factuur van vóór de overgang naar het kasstelsel die daarna wordt betaald, en omgekeerd, en
  met een creditnota in een kasstelselperiode?
- **Gevonden:** onder het kasstelsel is de btw verschuldigd "op het tijdstip waarop de vergoeding wordt voldaan" en "berekend
  over de voldane vergoeding" (WOB-2026 art. 26); de Belastingdienst noemt de btw over de inkomsten die in het tijdvak
  "daadwerkelijk zijn bijgeboekt" (BD-KAS). Bij prijsvermindering of niet-betaling wordt de maatstaf verlaagd (art. 29 lid 1).
  Een regel voor de **overgang** tussen factuur- en kasstelsel is in de geraadpleegde officiële bronnen **niet gevonden**.
- **Besluit (behoudend, één beginsel: elke vergoeding precies één keer):**
  1. **Factuur → kas.** Een verkoopfactuur met een factuurdatum vóór de ingangsdatum van het kasstelsel is al onder het
     factuurstelsel aangegeven; een betaling daarna telt **niet** opnieuw. De app markeert zulke facturen als "aangegeven onder
     het factuurstelsel".
  2. **Kas → factuur.** De btw over vergoedingen die op de laatste dag van het kasstelsel nog openstaan, is nog niet aangegeven.
     De app neemt haar op in de **eerste aangifte na de overgang** en toont die post apart met een blokkerende bevinding tot de
     gebruiker het bevestigt. Er is geen bron voor het tijdvak; dit is de behoudende keuze (niet te laat).
  3. **Creditnota onder het kasstelsel.** Een creditnota op een **nog niet betaalde** factuur verlaagt alleen wat nog ontvangen
     wordt; er is niets terug te vragen. Een **terugbetaling** van een al ontvangen bedrag verlaagt de verschuldigde btw in het
     tijdvak van de terugbetaling (afgeleid uit art. 26 en art. 29 lid 1).
  4. **Inkoop** blijft op factuurbasis (BD-KAS: voorbelasting op basis van ontvangen facturen); de overgang raakt de inkoop niet.
  5. Bevinding V01 blijft blokkeren totdat de kasberekening met deze regels is gebouwd en getest.
- **Zekerheid:** HOOG voor de verschuldigdheid bij ontvangst en de voorbelasting op factuurbasis (art. 26, BD-KAS); MIDDEL voor
  punt 3 (afgeleid uit art. 26 en 29); LAAG voor punten 1 en 2 (geen bron gevonden voor de overgang; de keuze volgt alleen uit
  het beginsel dat een vergoeding precies één keer wordt belast).
- **Bronnen:** BD-KAS, WOB-2026 art. 26 en art. 29.
- **Instelling:** de bestaande kasstelselvlag (S31, `geldig_van`/`geldig_tot`); geen nieuwe instelling.
- **Wijzigingen:** FO §6.1; de overgangspost en de markering als bouwtaak in de kern; test met een factuur rond de
  overgangsdatum in beide richtingen.
- **Status:** BESLOTEN door Claude op onderzoek (25-11-2026); de operator kan dit overrulen. **Vraag aan de operator:** laten
  bevestigen door een fiscalist of de Belastingdienst (BelastingTelefoon) of punt 2 klopt.

<a id="oss-b4"></a>
#### OSS-B4 — Kasstelsel: deelbetaling over meerdere tarieven

- **Vraag:** hoe verdeelt de app een deelbetaling van een factuur met regels tegen verschillende tarieven?
- **Gevonden:** "Als uw omzet belast is met verschillende btw-tarieven, moet u deze per btw-tarief administreren" (BD-KAS). De
  drie forfaitaire methoden voor goederen (BD-KAS; Besluit administratieve verplichtingen OB) vragen inkoop- en
  winkelwaardegegevens die de app niet heeft en mogen pas vanaf het boekjaar na de keuze. Een regel voor het toerekenen van één
  deelbetaling aan tarieven is **niet gevonden**.
- **Besluit:** de gebruiker kiest, met een behoudende standaard:
  1. **Standaard: hoogste tarief eerst.** De deelbetaling wordt eerst toegerekend aan de regels met het hoogste tarief, tot die
     volledig betaald zijn. Zo valt nooit te weinig btw in een tijdvak.
  2. **Keuze: evenredig.** De gebruiker kan per administratie kiezen voor evenredige toerekening naar het aandeel van elk tarief in
     het factuurtotaal, met de bestaande verdeelfunctie (`oninbaar::verdeel`, HALF_UP per deel, het verschil op het grootste
     deel; I2).
  3. **Per betaling** mag de gebruiker de toerekening handmatig vastleggen als de betaling zelf aangeeft welke regels zij dekt
     (bijvoorbeeld een kenmerk per regel); de som moet gelijk zijn aan het betaalde bedrag, anders weigert de kern.
  4. De forfaitaire methoden worden **niet** gebouwd; de app noemt ze en verwijst naar de Belastingdienst.
- **Zekerheid:** HOOG voor "per tarief administreren" (BD-KAS); LAAG voor de toerekening zelf (geen bron); de standaard is de
  behoudende variant.
- **Bronnen:** BD-KAS, WOB-2026 art. 26.
- **Instelling:** nieuw **S31a** "Toerekening deelbetaling bij kasstelsel": *hoogste tarief eerst* (standaard) of *evenredig*,
  per administratie met `geldig_van`.
- **Wijzigingen:** FO §6.2; kernfunctie voor de toerekening met property-test (som van de delen = betaling; btw ≤ volledige btw).
- **Status:** BESLOTEN door Claude op onderzoek (25-11-2026); de operator kan dit overrulen.

**Aanvullend vastgesteld voor de OSS-melding (BD-OSS, HOOG):** één melding per kwartaal, uiterlijk de laatste dag van de maand
na het kwartaal, ook als er niets is geleverd; in euro tegen de ECB-koers van de laatste dag van het kwartaal; een fout wordt
gecorrigeerd in een latere melding, uiterlijk drie jaar na de datum waarop de oorspronkelijke melding moest worden gedaan; de
administratie wordt tien jaar bewaard vanaf het einde van het jaar van de levering. Indienen gebeurt door de gebruiker in Mijn
Belastingdienst Zakelijk; de app maakt alleen het overzicht (I7).

## 49. Rekenhulp box 3: jaarkeuze 2023-2026 en de open punten van BELEG-7 (BELEG-8, besluit operator en onderzoek 25-11-2026)

**Besluit van de operator (16-11-2026, beslispagina: jaar koppelen aan de jaarkeuze van de rekenhulp).** De rekenhulp box 3 krijgt een jaarkeuze voor **2023, 2024, 2025 en 2026**
(standaard 2026). Het gekozen jaar gaat naar de kern (`boekhoud_core::ib_box3::bereken_voor_jaar`, via
`boekhoud_app::ib_box3::bereken_box3_rekenhulp`) en naar de dialoog *Beleggingen overnemen* (peildatum 1 januari van
dat jaar, BELEG-7-FISC-D). 2020-2022 blijft het bestaande voorstel van het oude stelsel (`ib_box3_oud`, veld
`historisch`), maar staat niet in de jaarkeuze; 2017-2019 en jaren na 2026 weigert de desktop met een Nederlandse
melding. De toeslagenrekenhulp blijft alleen 2026 (toeslagendata en -rekenregels per jaar ontbreken; open vraag in
`VOORTGANG.md`).

| Nr. | Besluit of vaststelling | Bron (jaartal) | Zekerheid |
|---|---|---|---|
| BELEG-8a | **Parameters per jaar.** Heffingsvrij vermogen p.p. 2023 € 57.000, 2024 € 57.000, 2025 € 57.684, 2026 € 59.357; percentages bank/overig/schuld 2023 0,92/6,17/2,46%, 2024 1,44/6,04/2,61%, 2025 1,37/5,88/2,70% (definitief), 2026 1,28/6,00/2,70% (bank en schuld voorlopig); drempel schulden p.p. 3.400 / 3.700 / 3.800 / 3.800; tarief 32 / 36 / 36 / 36%. De waarden staan al in `data/historie-2020-2025/prive-box2-3-woning-aftrek.csv` en `data/belasting/ib-parameters-2026.csv`; dit besluit wijzigt geen data. | Belastingdienst, *Heffingsvrij vermogen* (tabel 2017-2026); *Berekening met het fictief rendement* (2017-2025); *Fiscale informatie 2023/2024/2025/2026*, Belastingberekening; *Hoe wordt mijn box 3-inkomen over 2023/2024/2025 berekend?* (geraadpleegd 25-11-2026) | **HOOG** (drempel 2023/2024 alleen uit de rekenvoorbeelden: **MIDDEL**) |
| BELEG-8b | **Rekenvoorbeelden als tests.** Alle tussenstappen van de voorbeelden 1-3 (2023), 1-2 (2024) en 1, 2, 4 (2025) komen letterlijk uit de kern (`crates/boekhoud-core/src/ib_box3.rs`). **Afwijking:** in voorbeeld 3 en 4 van 2024 en voorbeeld 3 van 2025 rondt de Belastingdienst het rendement op schulden niet naar boven af (2.513,43 → 2.513; 2.597,4 → 2.597) en heeft het aandeel in 2024 drie decimalen (82,658% en 32,851%); de pagina van 2026 rondt naar boven af (2.597,4 → 2.598). De kern volgt de 2026-pagina; het voordeel scheelt daardoor 1 of 2 euro (2024 voorbeeld 3: 13.435 tegen 13.437) en de belasting alleen in 2024 voorbeeld 3 1 euro (4.836 tegen 4.837). Niet aangepast: dat is de open afronding HB-07. De afwijkende waarden staan als genegeerde tests in de kern. | Belastingdienst, *Hoe wordt mijn box 3-inkomen over 2024 berekend?* en *… 2025 …* (geraadpleegd 25-11-2026); *voorlopige aanslag 2026* (moduledoc `ib_box3.rs`) | Waarden: **HOOG**. Regel per jaar: **ONBEKEND** (besluit operator nodig) |
| BELEG-8c | **Prijscourant.** Uitvoeringsregeling IB 2001 art. 33b wijst als prijscourant van art. 5.21 Wet IB 2001 de **Officiële Prijscourant van Euronext Amsterdam N.V.** aan; er is één aangewezen prijscourant. Een koers van een andere beurs valt onder de hoofdregel van art. 5.19 (waarde in het economisch verkeer, zo nodig op het naastbij gelegen tijdstip). | Uitvoeringsregeling IB 2001 (BWBR0012031), toestand 01-01-2026, art. 33b (ingevoegd Stcrt. 2002, 248; laatst gewijzigd Stcrt. 2007, 251); Wet IB 2001 art. 5.19 en 5.21, toestand 21-02-2026 | Art. 33b: **HOOG** (toestand 2026; andere jaren niet doorzocht: **ONBEKEND**). Andere beurs via 5.19: **MIDDEL** |
| BELEG-8d | **Geen bron voor een maximale koersleeftijd.** Wet IB 2001 (art. 5.19, 5.21, 5.31), de Uitvoeringsregeling IB 2001 (het woord "koers" komt er niet in voor) en *Fiscale informatie 2026* hoofdstuk 13 noemen geen getal. De standaard van 7 dagen (BELEG-7-FISC-A) blijft `TE VALIDEREN`. Of het Uitvoeringsbesluit IB 2001, een kennisgroepstandpunt of jurisprudentie een getal geeft: niet onderzocht. | Idem, toestand 2026; *Fiscale informatie 2026* §13.3.4.1 | Geen getal in deze drie bronnen: **HOOG**. Het getal 7: **LAAG** |
| BELEG-8e | **Tegoed bij een partij die geen bank is.** Banktegoeden zijn deposito's in de zin van art. 1:1 Wft (een tegoed dat **een bank** moet terugbetalen) en contant geld (art. 5.2 lid 3 a en c); al het andere is *overige bezittingen* (MvT Overbruggingswet). Een tegoed bij een betaal-, elektronischgeld- of beleggingsinstelling hoort daarom bij **overige bezittingen**; contant geld (ook buitenlands) en een chipkaartsaldo blijven banktegoed. De dialoog *Beleggingen overnemen* noemt dat voor een post in vreemde valuta als voorstel in de hulptekst; de gebruiker kiest (de app weet niet bij welke partij het geld staat). Open: een buitenlandse partij met een onbekende vergunning en derdengeld bij een broker. | Wet IB 2001 art. 5.2 lid 3 (2026); Wft art. 1:1 (toestand 19-11-2025); Kamerstukken II 2022/23, 36 204, nr. 3; *Fiscale informatie 2026* §13.3.8 | Overige bezittingen: **MIDDEL** (afgeleid; geen tekst van de Belastingdienst per soort instelling). Contant geld en chipkaart: **HOOG** |
| BELEG-8f | **Conflict 2020, oud stelsel: geen besluit.** De wet (Bijstellingsregeling directe belastingen 2020, Stcrt. 2019, 66707; Wet IB 2001 toestand 01-01-2020 art. 5.2 lid 1) noemt rendementsklasse I 0,06% en II 5,33%; de Belastingdienst-pagina *Oude methode* noemt 0,07% en 5,28%. De repository volgt de wet. PART-9 zegt dat de Belastingdienst voorgaat; de operator moet beslissen. Er is hiervoor niets gebouwd of gewijzigd; open vraag in `VOORTGANG.md`. | Idem (2019, 2020); Belastingdienst, *Oude methode box 3-inkomen* (geraadpleegd 25-11-2026, pagina bevat aantoonbaar een fout bij 2017) | **ONBEKEND** welke waarde geldt |

## NIEUW. Rubriek 1c en 1d in de suppletie btw (SUP-1C1D, onderzoek 25-11-2026)

- **Vraag:** moet een suppletie ook rubriek 1c (kantine) en 1d (privégebruik) bevatten, en met welk bedrag?
- **Bron:** Belastingdienst, *Toelichting bij de suppletie btw (omzetbelasting)*, formuliercode OB 143 - 1T*21PL,
  versie **januari 2025** (op het document zelf: "Belastingdienst | Toelichting bij de Suppletie btw | Januari 2025"),
  https://download.belastingdienst.nl/belastingdienst/docs/toelichting_suppletie_btw_ob1431t21pl.pdf, gelezen
  25-11-2026. Een versie 2026 is niet gevonden; dit is de versie die de Belastingdienst op die datum aanbiedt.
- **Letterlijk:** "In het formulier staan dezelfde rubrieknamen als in de btw-aangifte. Vul alle rubrieken in het
  formulier in. Dus ook de rubrieken die in uw btw-aangifte al goed waren ingevuld. In het formulier vult u dus niet de
  verschillen in, maar de bedragen zoals ze in de btw-aangifte hadden moeten staan." Het voorbeeld in dezelfde
  toelichting bevat rubriek 1d (privégebruik).
- **Besluit:** de suppletie vult 1c en 1d met het bedrag uit dezelfde invoer als de aangifte (kantineontvangsten,
  privégebruik auto) als die invoer de rubriek vult; anders met het eerder aangegeven bedrag (plus een correctiepost).
- **Zekerheid:** `HOOG` voor de regel (letterlijk in de bron); `MIDDEL` voor het gebruik van de vergrendelde invoer als
  "juist bedrag" (afgeleid: de invoer is na indienen vergrendeld, dus zij is gelijk aan wat is ingediend, tenzij een
  correctie via een post of de handmatige basis loopt).
- **Niet vastgesteld (`ONBEKEND`):** hoe een gebruiker een **gewijzigde** kantine- of privégebruikinvoer ná indienen
  voor de suppletie invoert (ontsluiten van de vergrendeling per suppletie). Dat is een ontwerpvraag voor de operator,
  geen fiscale waarde.
- **Gevolg in code:** `crates/boekhoud-core/src/btw_suppletie.rs` (`uit_herberekening`, geen ONBEKEND-opmerking meer
  voor 1c uit de invoer), `crates/boekhoud-app/src/btw_suppletie.rs` (`suppletie_kernconcept` past privégebruik en
  kantine toe). Test `suppletie_neemt_1c_uit_de_kantine_invoer` (positief en negatief: SC1 faalt als de momentopname
  afwijkt).

## NIEUW. Bronnenregister van de besluiten van 20 t/m 25-11-2026 en de onderhoudsregel van dit document (BRON-REG-1, 25-11-2026)

**Aanleiding.** De operator vroeg op 25-11-2026 dit document, waarin de bronnen van alle besluiten over belastingen, rekenmethoden en
wetten staan, **regelmatig bij te werken** en daar direct mee te beginnen. Dit is de eerste bijwerkronde. Zij is een controle van de
besluiten van 20 t/m 25-11-2026 in `docs/BESLUITEN.md` tegen dit document; zij heeft **geen nieuw fiscaal onderzoek** gedaan en
**geen waarde in `data/` of code gewijzigd**. Waar een besluit geen externe bron noemt, staat dat hieronder; er is niets ingevuld (G4).

### Onderhoudsregel (besloten door de operator op 30-11-2026, BRON-REG-1; `CLAUDE.md` §0.7 D12)

1. **Wanneer.** Elk besluit dat een belasting, een wettelijke of fiscale waarde, een rekenmethode, een afronding of een rekening met
   fiscale betekenis raakt, krijgt in dezelfde levering een sectie of een regel in dit document, met bron-URL, **jaartal van de bron**
   en zekerheid (`HOOG`, `MIDDEL`, `LAAG`, `ONBEKEND`; §1). Een besluit zonder externe bron krijgt de zekerheid `LAAG` met de reden.
2. **Hoe vaak.** Bij elke sprintafsluiting en bij elke levering die een fiscaal besluit bevat (CLAUDE.md §0.7 D3 en D4) loopt de agent de
   nieuwe paragrafen van `docs/BESLUITEN.md` sinds de vorige ronde na op fiscale en rekenkundige inhoud, en werkt de inhoudsopgave bij.
3. **Rangorde van bronnen** blijft die van CLAUDE.md §6.1 (Belastingdienst boven andere bronnen; jaartal vaststellen).
4. **Beperking.** Dit document legt besluiten en hun bronnen vast; het bevat geen losse compliancedocumenten (§0.7 D11).

De operator heeft de regel op 30-11-2026 goedgekeurd; hij staat als D12 in `CLAUDE.md` §0.7 en als BRON-REG-1 in `docs/BESLUITEN.md`.

### Register van de nagelopen besluiten

| Besluit (`docs/BESLUITEN.md`) | Fiscale of rekenkundige inhoud | Bron in dit document of elders | Zekerheid | Opmerking |
|---|---|---|---|---|
| VALUTA-V3 (§387, 25-11-2026) | Rekening koersverschil mkb is `7640`, niet `8996` | `data/grootboekschema/grootboekschema-mkb-uitbreiding.csv` regel 77 en 90; `docs/VALUTA-FO.md` §496 | `MIDDEL` (projectdata, geen externe bron gelezen) | Zie *Afwijking 1*. |
| VPB-20A-LID9 (§387) | Art. 20a lid 9 Wet Vpb volgt de wettekst (BWBR0002672, toestand 2026) | Dit document, VPB-20A (sectie *Vpb-verliesverrekening en werkkostenregeling*) | `HOOG` voor de wettekst; de implementatie blijft behoudend | Reeds verwerkt op 25-11-2026. |
| XAA-SIGN (§387) | XAdES-handtekening van de XAA 3.2-export pas bij productie | `docs/KASSA-FO.md` §9; §37 van dit document voor de kassa-eisen | `LAAG`: technisch besluit, geen fiscale waarde | Geen bron nodig; UI-melding nog niet gebouwd (gemeld in §387). |
| TRANS-1 t/m TRANS-9 (§331, 20-11-2026) | Spreiding van vooruitbetaalde kosten: lineair per maand of pro rata per dag, HALF_UP per termijn, laatste termijn krijgt de rest | `docs/TRANSITORIA-FO.md`; CLAUDE.md §0.6 I2; art. 52 AWR (bewaarplicht) is daar genoemd | `LAAG`: geen externe bron over de verdeelmethode genoemd | Zie *Open punt 2*. Het bedrag is exclusief btw. |
| PROD-3, PROD-15, MAG-4 (productie en magazijn) | Vervaardigingsprijs, telverschillen | Dit document, sectie *Productie en magazijn* (25-11-2026) | Zoals daar vermeld (behoudende variant) | Reeds verwerkt. |
| PROD-4, PROD-8, PROD-14, MAG-3 (25-11-2026) | Een opbrengst per order met alle kosten over de goede stuks; tabel naast `inkooporder_regel`; rechtenfilter op kostprijs; geen weigering bij afwijking | `docs/PRODUCTIE-FO.md`, `docs/MAGAZIJN-FO.md` | `LAAG`: ontwerp van de regisseur, geen fiscale bron | PROD-4 sluit nevenproducten uit omdat een verdelingssleutel met bron ontbreekt; dat is de behoudende variant. |
| SCOPE-OSS-1 en OSS-B1 t/m OSS-B4 (§386) | OSS-boekingsstroom en kasstelsel | Dit document, sectie *OSS-boekingsstroom en kasstelsel* | Zoals daar vermeld | Reeds verwerkt. |
| FOR-1, LIJF-1, BELEG-8 | Fiscale oudedagsreserve, lijfrente, box 3-jaarkeuze | Dit document, de drie gelijknamige secties | Zoals daar vermeld | Reeds verwerkt. |
| GIFT-AVG-1, GIFT-VERVAL-1 (25-11-2026) | Art. 9 AVG-vlag bij het giftenregister; een gift vervalt, wordt niet verwijderd | `docs/STICHTING-VERENIGING-FO.md` §5.5 en §5.10; art. 52 AWR | `LAAG` voor het ontwerp; het jaaroverzicht van periodieke giften hoort bij de ANBI-sectie van dit document | Geen fiscale waarde gewijzigd. Een vervallen gift telt niet mee in het jaaroverzicht: **de wettelijke grondslag voor dat jaaroverzicht staat hier niet apart**, zie *Open punt 3*. |
| DAGBOEK-1 t/m DAGBOEK-5 (§363), SCOPE-MRP-1, SCOPE-IC-1, SCOPE-PORTAAL-1, SCOPE-MAG-1, WERKBON-* (§386) | Geen fiscale of rekenkundige waarde | n.v.t. | n.v.t. | Bewust niet opgenomen. SCOPE-IC-1: de kern bepaalt **geen** fiscale verrekenprijs, dus geen bron nodig. |

### Afwijkingen en open punten (CLAUDE.md §8.4)

**Afwijking 1 — status RGS van rekening 7640.** *Beschrijving:* `docs/BESLUITEN.md` §387 (VALUTA-V3) zegt dat de status van `7640` `te-valideren` blijft
tot de RGS-controle; in `data/grootboekschema/grootboekschema-mkb-uitbreiding.csv` regel 77 staat `status_rgs` op `geverifieerd` (RGS-code
`WBedAdlVal`) en `status_btw_koppeling` op `te-valideren`. *Bewijs:* de twee genoemde bestanden. *Impact:* de documentatie en de data spreken elkaar
tegen over wat gecontroleerd is. *Ernst:* `LOW`. *Status:* `REPORTED`: deze ronde las de RGS-bron niet opnieuw en wijzigt geen data of besluit
(G3, G5). *Actie:* de operator of de volgende onderzoeksronde leest de rekening in het Referentiegrootboekschema (referentiegrootboekschema.nl) en legt vast welke status geldt; D4 verbiedt
het stil wijzigen van het besluit.

**Open punt 2 — verdeelmethode van transitoria.** *Bewijs:* `docs/TRANSITORIA-FO.md` en `docs/BESLUITEN.md` §331 noemen geen externe bron voor lineair per maand of pro rata per dag. *Ernst:* `LOW`
(een boekhoudkundige keuze, geen vaste fiscale waarde). *Status:* `REPORTED`. *Actie:* bij een volgende onderzoeksronde nagaan of BW 2 Titel 9 of de Belastingdienst een voorkeur noemt; tot dan blijft de zekerheid `LAAG`.

**Open punt 3 — grondslag jaaroverzicht giften.** *Bewijs:* `docs/BESLUITEN.md` GIFT-VERVAL-1 laat een vervallen gift uit het jaaroverzicht vallen. *Ernst:* `LOW`. *Status:* `REPORTED`.
*Actie:* in de ANBI-sectie (*ANBI, standaardformulier en vrijstelling Vpb*) vastleggen welke bron de inhoud van het jaaroverzicht voorschrijft, of dat deze er niet is.

**Wat niet is gedaan.** Geen externe bron is deze ronde opnieuw geraadpleegd; de zekerheden hierboven volgen de bestaande secties en
besluiten. Een volgende ronde hoort bij de eerstvolgende levering met een fiscaal besluit (onderhoudsregel punt 2).

## 52. Toeslagen 2025 en alimentatie (TOESLAG-JAAR-1-FISC, ALIMENTATIE-1-FISC, onderzoek 25-11-2026)

**Besluit van de operator (25-11-2026, TOESLAG-JAAR-1 en ALIMENTATIE-1 in `docs/BESLUITEN.md`).** Hoofdbron: de Belastingdienst (PART-9/PART-12). Alle drie publicaties zijn van het jaar **2025** en zijn op 25-11-2026 gedownload en gelezen:

- BD-ZT25: *Berekening zorgtoeslag 2025*, https://download.belastingdienst.nl/toeslagen/docs/berekening_zorgtoeslag_tg0821z51fd.pdf
- BD-KGB25: *Berekening kindgebonden budget 2025*, https://download.belastingdienst.nl/toeslagen/docs/berekening_kindgebonden_budget_tg0811z51fd.pdf
- BD-HT25: *Berekening huurtoeslag 2025*, https://download.belastingdienst.nl/toeslagen/docs/berekening_huurtoeslag_tg0831z52fd.pdf
- BD-KOT25: *Berekening kinderopvangtoeslag 2025*, https://download.belastingdienst.nl/toeslagen/docs/berekening_kinderopvangtoeslag_tg0801z51fd.pdf
- BD-ALI: *Wat betekent partneralimentatie voor mijn belastingaangifte en toeslagen?*, https://www.belastingdienst.nl/wps/wcm/connect/nl/scheiden/content/partneralimentatie (pagina zonder jaartal; geraadpleegd 25-11-2026)
- RS-AN: Expertgroep Alimentatienormen, *Rapport alimentatienormen* versie januari 2026, https://www.rechtspraak.nl/voor-advocaten-en-juristen/reglementen-procedures-en-formulieren/civiel/familie-en-jeugdrecht/expertgroep-alimentatienormen (aanbevelingen, geen wet)

| Nr. | Besluit of vaststelling | Bron (jaartal) | Zekerheid |
|---|---|---|---|
| TOESLAG-JAAR-1a | **Zorgtoeslag 2025:** standaardpremie € 2.112 (met partner € 4.224); drempelinkomen € 28.406; normpremie 1,896% (zonder) of 4,273% (met partner) van het drempelinkomen plus 13,70% van het inkomen erboven; geen recht boven € 39.719 / € 50.206; vermogen hoogstens € 141.896 / € 179.429; partner geen verzekerde: 50%. Het afbouwpercentage 13,70% stond in `data/historie-2020-2025/toeslagen.csv` als `te-valideren` en is nu letterlijk bevestigd. | BD-ZT25 (2025) | HOOG |
| TOESLAG-JAAR-1b | **Kindgebonden budget 2025:** € 2.511 per kind; alleenstaande ouder met 1 kind € 5.900 (kop € 3.389); verhoging € 703 (12 t/m 15) en € 936 (16 en 17); afbouw 7,10% boven € 28.406 (alleenstaand) of € 37.545 (met partner); vermogen als de zorgtoeslag. De 7,10% stond in de historie als `te-valideren` en is nu bevestigd. | BD-KGB25 (2025) | HOOG |
| TOESLAG-JAAR-1c | **Huurtoeslag 2025 heeft een ander rekenmodel dan 2026.** Rekenhuur = kale huur plus servicekosten (energie, huismeester, schoonmaak, dienst- en recreatieruimten, elk hoogstens € 12); boven de maximale huurgrens € 900,07 (jongeren **jonger dan 23** € 477,20) **geen recht**, behalve vier uitzonderingen die de rekenhulp niet rekent; basishuur = factor a × Y² + factor b × Y + taakstellingsbedrag (EP a 0,000000438698, b 0,000446392665; MP a 0,000000298184, b −0,001382497146; taakstelling −€ 37,14), bij een inkomen tot de minimuminkomensgrens (€ 22.700 EP, € 30.450 MP) de minimumbasishuur (€ 199,05 EP, € 197,24 MP); kwaliteitskortingsgrens € 477,20; aftoppingsgrens € 682,96 / € 731,93; 100%, 65% en 40%; vrijstelling kindinkomen € 6.042; vermogen € 37.395 / € 74.790, medebewoner € 37.395; geen aparte ouderenhuishoudens meer. | BD-HT25 (2025) | HOOG |
| TOESLAG-JAAR-1d | **Afronding basishuur 2025 op centen.** De publicatie noemt geen afrondingsregel, maar rekenvoorbeeld 2 rondt de basishuur af op € 223,96 (onafgerond 223,9605); de kern rondt de basishuur HALF_UP op centen en het maandbedrag naar beneden op hele euro's, zoals de voorbeelden. Alle vier rekenvoorbeelden (€ 275, € 391, € 438, € 392) zijn tests. | BD-HT25 (2025) | MIDDEL (afgeleid uit het voorbeeld) |
| TOESLAG-JAAR-1e | **Kinderopvangtoeslag 2025:** maximumuurtarief € 10,71 (dagopvang), € 9,52 (bso), € 8,10 (gastouder); 230 uur per maand; tabel van 69 rijen in `data/belasting/kinderopvangtoeslag-tabel-2025.csv`. **Afwijking in de bron:** bij 129.304-133.045 is het percentage voor het 2e kind 85,90%, hoger dan de rij ervoor (85,60%); overgenomen zoals gepubliceerd. Vier rekenvoorbeelden zijn tests. | BD-KOT25 (2025) | HOOG (tabel letterlijk); de afwijkende rij blijft letterlijk |
| ALIMENTATIE-1a | **Partneralimentatie in de toetsing.** Ontvangen partneralimentatie, ook een afkoopsom, telt mee als inkomen voor de toeslagen; betaalde partneralimentatie verlaagt het inkomen alleen als zij in de aangifte als aftrekpost wordt opgegeven. Kinderalimentatie is niet aftrekbaar en telt niet als inkomen. De rekenhulp krijgt twee velden die bij het toetsingsinkomen van de aanvrager worden opgeteld of ervan afgetrokken. | BD-ALI (geen jaartal; geraadpleegd 2026) | HOOG voor de regel; het jaar is niet op de pagina vermeld |
| ALIMENTATIE-1b | **Geen rekenmodel voor de hoogte van alimentatie gebouwd.** De officiële aanbevelingen (RS-AN, met behoefte- en draagkrachttabellen per jaar) bestaan, maar vragen het netto besteedbaar inkomen van beide ouders en jaarafhankelijke tabellen; dat is een eigen ontwerp. Open vraag in `VOORTGANG.md`. | RS-AN (januari 2026) | — |

**Status:** BESLOTEN op onderzoek (25-11-2026); de operator kan dit overrulen. `data/historie-2020-2025/toeslagen.csv` is niet gewijzigd; de nieuwe rijen staan in `data/belasting/`.

## 51. Afronding van box 3 per jaar: wet tegen rekenvoorbeelden (HB07-BOX3-1-FISC, onderzoek 25-11-2026)

**Vraag.** Schrijft een bron per jaar een andere afronding van de tussenstappen van box 3 voor (rendement per categorie,
aandeel in de rendementsgrondslag), zodat de kern die als parameter per jaar moet volgen?

| Bron (geraadpleegd 25-11-2026) | Jaar | Wat er staat | Zekerheid |
|---|---|---|---|
| Wet IB 2001 art. 5.2 (tekst geldend op 18-03-2025, via <https://omgevingsweb.nl/bwb/bwbr0011353/>; wetten.overheid.nl gaf een beveiligingsfout) | 2024 | Voordeel = effectief rendementspercentage × grondslag; percentage = rendement / rendementsgrondslag. **Geen afronding** van rendement of percentage; alleen een negatief rendement wordt nihil | HOOG (letterlijk), MIDDEL voor andere jaren (zelfde structuur, jaartekst niet apart gelezen) |
| <https://www.belastingdienst.nl/wps/wcm/connect/nl/box-3/content/berekening-box-3-inkomen-2023> | 2023 | "Rond af op 2 decimalen"; de voorbeelden komen letterlijk overeen met de kern | HOOG |
| <https://www.belastingdienst.nl/wps/wcm/connect/nl/box-3/content/berekening-box-3-inkomen-2024> | 2024 | "Rond af op 3 decimalen"; 96.300 × 2,61% = 2.513 (2.513,43); 271.700 / 328.700 × 100 = 82,658% (afgekapt) | HOOG |
| <https://www.belastingdienst.nl/wps/wcm/connect/nl/box-3/content/berekening-box-3-inkomen-2025> | 2025 | "Rond af op 2 decimalen"; 96.200 × 2,70% = 2.597 (2.597,4) | HOOG |
| <https://www.belastingdienst.nl/wps/wcm/connect/nl/box-3/content/berekening-box-3-inkomen-2026> | 2026 | Methode: "Rond af op 3 decimalen"; voorbeelden: "Rond af op 2 decimalen"; 96.200 × 2,70% = 2.598 (naar boven) | HOOG (tegenstrijdig binnen de pagina) |

**Analyse.** De rendementen in 2023-2025 volgen gewone afronding op hele euro's (2.513,43 → 2.513; 2.597,4 → 2.597;
2.416,86 → 2.417); de 2026-pagina rondt 2.597,4 naar boven af. Het aandeel heeft per jaar twee of drie decimalen en de
2026-pagina noemt beide. De wet kent geen van deze tussenafrondingen. Rekenvoorschriften of een handboek voor de
aanslagberekening box 3 zijn niet gevonden: hoe de aanslag zelf rondt is **ONBEKEND**.

**Besluit (ter bevestiging door de operator).** Geen voorschrift per jaar: de verschillen zijn presentatie van de
rekenvoorbeelden. De kern blijft de 2026-pagina volgen (geen parameter per jaar; dat zou een tegenstrijdige pagina tot
voorschrift maken). Verschil met de voorbeelden: 1-2 euro voordeel, hoogstens 1 euro belasting (2024 en 2025). De
rekenhulp waarschuwt daarvoor in 2024 en 2025. Zekerheid van de conclusie: MIDDEL (afgeleid uit wet en pagina's).

## 50. Box 3 2020, oud stelsel: forfaitaire rendementen 0,07% en 5,28% (BOX3-2020, 25-11-2026)

**Vraag.** BELEG-8f (§49) liet open of voor 2020 rendementsklasse I 0,06% en II 5,33% (wet, toestand 1-1-2020) of 0,07% en 5,28% (Belastingdienst) geldt.

**Onderzoek (jaartal en zekerheid per bron, PART-9/PART-12).**

| Bron | Jaar | Inhoud | Zekerheid |
|---|---|---|---|
| Regeling van de Staatssecretaris van Financiën van 1 april 2020 tot wijziging van de forfaitaire rendementen van de vermogensrendementsheffing 2019 en 2020, Stcrt. 2020, 20572 (7-4-2020), https://zoek.officielebekendmakingen.nl/stcrt-2020-20572.html | 2020 | Art. II: art. 5.2 lid 1 voor 2020 wordt 0,07% (was 0,06%) en 5,28% (was 5,33%), terugwerkende kracht tot en met 1-1-2020. Art. I: 2019 klasse II 5,59% (was 5,60%), klasse I 0,13% ongewijzigd, terugwerkende kracht tot 1-1-2019. Toelichting: de eerdere percentages waren onjuist vastgesteld | HOOG (primair) |
| Wet IB 2001 art. 5.2 lid 1, toestand 8-4-2020 (BWBR0011353_2020-04-08_0), https://wetten.overheid.nl/BWBR0011353/2020-04-08 | 2020 | Letterlijk "0,07% … rendementsklasse I, vermeerderd met 5,28% … rendementsklasse II" (XML gelezen 25-11-2026) | HOOG (primair) |
| Kamerstukken II 35 302, nr. 75 (bijlage), https://zoek.officielebekendmakingen.nl/kst-35302-75.pdf | 2020 | Herijkingstabel "2020 (verbeterd)": sparen 0,07%, beleggen 5,28% | MIDDEL (via zoekresultaat, niet volledig gelezen) |
| Belastingdienst, *Oude methode box 3-inkomen* (geraadpleegd 25-11-2026) | 2020 | 0,07% en 5,28% | HOOG voor dit jaar (in overeenstemming met de regeling) |
| Taxence/Accountancy van Morgen (3-3-2020), Taxlive (*forfaitaire rendementen box 3 onjuist vastgesteld*) | 2020 | Fout in de percentages van aanslag 2019 en voorlopige aanslag 2020; herstel aangekondigd | secundair |

**Welke cijfers wat zijn.** 0,06% en 5,33% zijn de oorspronkelijke, foutief berekende percentages 2020 (Bijstellingsregeling 2020, Stcrt. 2019, 66707; wettekst 1-1-2020). 0,07% en 5,28% zijn de gecorrigeerde, met terugwerkende kracht tot 1-1-2020 geldende percentages. Het is dus geen conflict wet tegen Belastingdienst: de wet is zelf gecorrigeerd, en de rij las alleen de toestand van 1 januari.

**Besluit (HOOG).** Voor 2020 gelden 0,07% en 5,28%. De oude rijen in `data/historie-2020-2025/prive-box2-3-woning-aftrek.csv` blijven bewaard met status `vervangen` (HIST-11, I3); nieuwe rijen met de gecorrigeerde waarde, status `bron-gecontroleerd`. Test `de_parameters_van_2020_komen_uit_de_historie` in `crates/boekhoud-core/src/ib_box3_oud.rs` eist de nieuwe waarden. Dit vervangt het open punt van BELEG-8f; PART-9 hoeft niet te worden uitgezonderd.

**Niet in dit besluit.** (a) 2019 (5,59% in plaats van 5,60%) valt buiten de historie (die begint bij 2020); niets gewijzigd. (b) De rechtsherstelpercentages 2020 (Besluit rechtsherstel box 3, Stcrt. 2022, 17063) zijn niet opnieuw onderzocht; de bestaande rijen `box3_rechtsherstel_*` blijven zoals ze zijn. (c) Of de regel "toestand 1 januari" bij andere parameters ook latere wijzigingen met terugwerkende kracht mist, is niet onderzocht (aanbeveling: in `tools/expertdocumenten/verifieer.py` ook latere toestanden van hetzelfde jaar vergelijken).

## NIEUW. Korting aan de kassa verlaagt de maatstaf per bonregel (KASSA-UITBR-2-FISC, onderzoek 25-11-2026)

**Vraag.** Hoe telt een korting op een kassabon mee in de btw: over welk bedrag wordt de btw berekend, en mag een vast
kortingsbedrag over de hele bon over regels met verschillende tarieven worden verdeeld?

**Bron.** Wet op de omzetbelasting 1968, geldend vanaf 01-01-2026, art. 8 leden 1 en 2, opgehaald op 25-11-2026 uit het
officiële BWB-bestand `BWBR0002629_2026-01-01_0.xml` van repository.officiele-overheidspublicaties.nl
(https://wetten.overheid.nl/BWBR0002629/2026-01-01). Letterlijk: *"De belasting wordt berekend over de vergoeding."* (lid
1) en *"De vergoeding is het totale bedrag dat […] ter zake van de levering of de dienst in rekening wordt gebracht, de
omzetbelasting niet daaronder begrepen."* (lid 2).

| Punt | Besluit | Zekerheid | Gevolg |
|---|---|---|---|
| Maatstaf | De btw over een bonregel wordt berekend over het bedrag dat na de korting in rekening wordt gebracht; de korting gaat dus vóór de btw-berekening van de regel af | **HOOG** voor de regel van art. 8 (letterlijk); **MIDDEL** voor de toepassing op een korting die op de bon zelf staat (afgeleid: dat bedrag is het bedrag dat in rekening wordt gebracht) | `boekhoud_bedrijfsvoering::kassa::regelbedrag`, KASSA-UITBR-2 |
| Afronding | Per regel HALF_UP, zoals elke bonregel (I2) | **HOOG** (vastgelegd in I2 en `docs/KASSA-FO.md` §3) | Geen nieuwe afrondingsregel |
| Vast bedrag over de hele bon | **Niet gebouwd.** De verdeling van een vast bedrag over regels met verschillende tarieven is niet in een bron gevonden; er wordt geen verdeelsleutel verzonnen (G4) | **LAAG** (geen bron) | Alleen een korting per regel en een percentage op alle regels |

De operator kan dit besluit overrulen; dan wordt dat hier vastgelegd. Dit is beoordeeld op onderzoek, niet door een
registeraccountant (`CLAUDE.md` §6.1).

## 53. Negatief toetsingsinkomen door betaalde partneralimentatie telt mee (TOESLAG-M1-1-FISC, onderzoek 25-11-2026)

**Vraag.** Betaalde partneralimentatie is hoger dan het inkomen (bijvoorbeeld inkomen € 1.000, alimentatie € 5.000). De
rekenhulp gaf daar een harde fout op. Hoe telt een negatief inkomen bij de toeslagen?

**Bron.** Dienst Toeslagen, *Handboek Dienst Toeslagen*, hoofdstuk 12 *Inkomen*, paragraaf 1.2.1.1.4 *Verliesverrekening*
(https://handboek.toeslagen.nl/htsn/12-inkomen-inkomen/, geraadpleegd 25-11-2026; de pagina vermeldt zelf geen
publicatiedatum, het hoogste jaartal in de tekst is 2026). Letterlijk: *"Het negatief inkomen telt daarbij gewoon mee in
het jaar waarin daarvan sprake was."* Box 3 kan niet negatief zijn, hooguit nul. De bron noemt niet uitdrukkelijk een
"toetsingsinkomen onder nul" bij alimentatie.

| Punt | Besluit | Zekerheid | Gevolg |
|---|---|---|---|
| Negatief inkomen | Een negatief inkomen wordt niet op nul gezet maar telt mee in het jaar waarin het ontstaat; de rekenhulp weigert het niet meer | **MIDDEL** (regel letterlijk in het handboek; toepassing op alimentatie afgeleid) | `bereken_toeslagen` geeft geen fout meer; een som van inkomens onder nul rekent als nul |
| Effect op de uitkomst | Zorgtoeslag, kindgebonden budget en kinderopvangtoeslag zijn onder hun eerste inkomensgrens constant, en de huurtoeslag begrenst het rekeninkomen op nul; een negatieve som geeft dus dezelfde uitkomst als nul | **HOOG** (rekenkundig, bewezen door test `toeslagen_partneralimentatie_telt_mee_in_het_toetsingsinkomen`) | Geen afwijkende rekenstap nodig |
| Ingevoerd toetsingsinkomen < 0 | Blijft geweigerd (het invoerveld is het toetsingsinkomen volgens de Belastingdienst, niet de alimentatie) | **ONBEKEND**: of de Belastingdienst een negatief toetsingsinkomen als zodanig vaststelt is niet in een bron gevonden | Geen wijziging; open punt |

De operator kan dit besluit overrulen; dan wordt dat hier vastgelegd. Dit is beoordeeld op onderzoek, niet door een
registeraccountant (`CLAUDE.md` §6.1).
## NIEUW. Voorcontrole van btw-id, omzetbelastingnummer, KvK-nummer en BSN voor het nummerveld (KEUZE-1-C6, onderzoek 25-11-2026)

Aanleiding: besluit KEUZE-1-C6 (`docs/BESLUITEN.md`): het nummerveld (`maskerveld`) controleert alleen de notatie tot de
controleregels uit een officiële bron komen. Een voorcontrole in het veld vervangt nooit de echte controle (VIES voor een
btw-id, `crates/boekhoud-vies`; het handelsregister voor een KvK-nummer).

**Bronnen (geraadpleegd 25-11-2026):**

| Code | Bron | Jaartal |
|---|---|---|
| BD-BTWID | Belastingdienst, *Alles over uw btw-identificatienummer (btw-id) en omzetbelastingnummer (ob-nummer)*, https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-identificatienummer-en-omzetbelastingnummer | geen datum op de pagina; geraadpleegd 2026 |
| LO-BSN | RvIG, *Logisch Ontwerp BSN 2025.Q4*, 11 november 2025, §II.2.3 element *Burgerservicenummer*, voetnoot 22, https://rvig.nl/sites/default/files/2025-11/Logisch%20Ontwerp%20BSN%202025.Q4.pdf | 2025 (geldende versie) |
| KVK-NR | KVK, *KVK-nummer: goed om te weten*, https://www.kvk.nl/over-het-handelsregister/kvk-nummer-alles-wat-je-moet-weten/ | `dateModified` 26-10-2026 |
| VIES-FAQ | Europese Commissie, *VIES FAQ*, https://ec.europa.eu/taxation_customs/vies/faq.html | inhoud niet opgehaald (pagina wordt met script opgebouwd) |

#### C6-1 — Nederlands btw-id en omzetbelastingnummer

- **Vraag:** welke notatie en welk controlegetal gelden voor het btw-id en het omzetbelastingnummer (ob-nummer)?
- **Gevonden:** btw-id = "landcode NL, 9 cijfers, letter B, 2 cijfers, ook wel 'subnummer' genoemd", voorbeeld
  NL123456789B01; ob-nummer = "9 cijfers. Bent u zzp'er, dan zijn dit de 9 cijfers van uw burgerservicenummer (bsn)", letter
  B, 2 cijfers subnummer, voorbeeld 111234567B01 (BD-BTWID). In het btw-id zit het bsn niet. De pagina noemt **geen**
  controlegetal en geen elfproef. Een rekenregel voor de 9 cijfers van het btw-id (sinds 2020 los van het bsn) is in een
  officiële bron **niet gevonden**; wat secundaire bronnen daarover zeggen geldt niet als bewijs (PART-9).
- **Besluit:**
  1. Btw-id: normaliseren (spaties, punten, streepjes weg; hoofdletters), dan `NL` + 9 cijfers + `B` + 2 cijfers. **Geen**
     controlegetal op de 9 cijfers. Dat is precies wat `controleer_btw_id` in `crates/boekhoud-core/src/relatie.rs` al doet.
  2. Ob-nummer: 9 cijfers + `B` + 2 cijfers, zonder landcode. De strengere regels in `controleer_omzetbelastingnummer`
     (`crates/boekhoud-core/src/btw_xbrl.rs`: niet `000` aan het begin, subnummer niet `00`, elfproef op de 9 cijfers) zijn
     ontleend aan de Reporting Rules §2.0 van de NT (kenmerk BD/NT20/RR/1.0) en gelden **alleen voor het XBRL-bericht**; in
     deze sessie niet opnieuw tegen die bron gelezen. Het nummerveld past ze niet toe: een ob-nummer van een rechtspersoon
     hoeft volgens BD-BTWID geen bsn te zijn, dus een elfproef in het veld is niet gedekt.
- **Zekerheid:** HOOG voor de notatie van beide nummers (BD-BTWID, letterlijk); ONBEKEND voor een controlegetal van het btw-id
  (LAAG: geen bron, dus niet gebouwd); MIDDEL voor de XBRL-regels van het ob-nummer (bron in de code genoemd, niet herlezen).
- **Wijzigingen:** geen in data of code. Tekst: het nummerveld meldt bij een btw-id alleen de notatie en verwijst voor de
  echte controle naar VIES. **Open punt:** de Reporting Rules §2.0 opnieuw lezen en vaststellen of de elfproef daar voor elk
  ob-nummer geldt.

#### C6-2 — Btw-id's van andere EU-lidstaten

- **Vraag:** welke notatie per lidstaat?
- **Gevonden:** de Commissie publiceert in de VIES-FAQ een tabel met de opbouw per lidstaat en zegt volgens de zoekresultaten
  dat zij de algoritmes van de controlegetallen niet bekendmaakt; Griekenland gebruikt `EL`. De tabel zelf is in deze sessie
  **niet opgehaald** (VIES-FAQ wordt met script opgebouwd).
- **Besluit:** voorlopig blijft de bestaande controle: landvoorvoegsel (`vies_voorvoegsel`, met `EL`), daarna 2 tot 12 letters
  of cijfers; `XI` geweigerd. Geen controlegetallen. Een notatie per lidstaat wordt pas gebouwd nadat de VIES-tabel
  letterlijk in `data/` is overgenomen met bron en jaartal.
- **Zekerheid:** MIDDEL voor "geen controlegetal" (Commissie, via zoekresultaat); ONBEKEND voor de notatie per lidstaat.
- **Wijzigingen:** bouwtaak: de VIES-tabel als CSV in `data/btw/` (status `te-valideren` tot letterlijk vergeleken).

#### C6-3 — KvK-nummer

- **Vraag:** lengte en controlegetal?
- **Gevonden:** "Je bedrijf of organisatie heeft een KVK-nummer van acht cijfers" (KVK-NR). Een controlegetal of elfproef wordt
  in de officiële bron **niet genoemd**. Het vestigingsnummer is een ander nummer (twaalf cijfers volgens de zoekresultaten van
  kvk.nl; niet letterlijk herlezen).
- **Besluit:** precies 8 cijfers na het weghalen van spaties; geen controlegetal. Gelijk aan `controleer_kvk`
  (`crates/boekhoud-core/src/relatie.rs`).
- **Zekerheid:** HOOG voor 8 cijfers; ONBEKEND voor een controlegetal (niet bouwen).
- **Wijzigingen:** geen. De velden in `apps/web` (`maxLength={8}`, `inputMode="numeric"`) passen hierbij.

#### C6-4 — BSN

- **Vraag:** lengte en elfproef?
- **Gevonden:** "(9*s0) + (8*s1) + (7*s2) + (6*s3) + (5*s4) + (4*s5) + (3*s6) + (2*s7) + (-1*s8) is deelbaar door 11. Indien
  het nummer 8-cijferig is, dan moet in de elfproef een voorloopnul toegevoegd worden"; lengte 8..9, numeriek; ieder nieuw
  gegenereerd nummer is 9-cijferig (LO-BSN). De Wet algemene bepalingen burgerservicenummer zelf is in deze sessie niet
  opgehaald (wetten.overheid.nl weigerde de geautomatiseerde aanvraag); het LO BSN is de technische specificatie van RvIG.
- **Besluit:** het veld aanvaardt 8 of 9 cijfers, vult een 8-cijferig nummer aan met een voorloopnul en past de elfproef met
  de gewichten 9..2 en −1 toe. Een nummer van alleen nullen wordt geweigerd (bestaande regel in de code; voldoet formeel aan
  de elfproef maar is geen uitgegeven nummer; geen bron, behoudende keuze).
- **Zekerheid:** HOOG (LO-BSN, letterlijk).
- **Wijzigingen:** code (gebouwd 25-11-2026): één regel in de kern, `normaliseer_bsn` in
  `crates/boekhoud-core/src/salaris_toegang.rs` (8 of 9 cijfers, voorloopnul bij 8, niet alleen nullen, elfproef). De app
  gebruikt haar via `bsn_voldoet_aan_elfproef` en `normaliseer_bsn_invoer` (`crates/boekhoud-app/src/salaris_bsn.rs`);
  `leg_medewerker_bsn_vast`, `zet_medewerker_bsn` (`personeel.rs`) en de IB-aangifte (`ib_aangifte.rs`) slaan een
  8-cijferig BSN op als 9 cijfers met voorloopnul, zodat opslag, masker en loonaangifte altijd de negencijferige vorm zien.
  Web: `MedewerkersPagina.tsx` laat 8 of 9 cijfers door (tekst in `nl-personeel.ts` aangepast); de desktop doet de elfproef.
  Tests: kern (`normaliseer_bsn_regels_c6_4`), app (`salaris_bsn::tests`) en web (`medewerkers.test.tsx`).
  Open: (1) `elfproef_bsn` blijft in de kern als `pub(crate)` hulpfunctie voor het 9-cijferige btw-id-gedeelte
  (`btw_xbrl.rs`) en `bevat_bsn`; de duplicatie in de app is opgeheven. (2) **Opgelost (besluit operator C6-5,
  25-11-2026, `docs/BESLUITEN.md`):** de tekstscans blijven een BSN herkennen als negen cijfers met elfproef; een getal
  van **acht cijfers** telt alleen als BSN direct na een BSN-aanduiding (`BSN`, `burgerservicenummer`, `sofinummer`,
  `sofi-nummer`, ook met `nummer`/`nr`, dubbele punt, punten of spaties) en als `normaliseer_bsn` het goedkeurt
  (voorloopnul en elfproef). Aangescherpt door C6-6 (25-11-2026): Unicode-witruimte en tekens van nul breedte als
  scheiding, haakjes en aanhalingstekens na de aanduiding, `bsn-no`/`bsn no`/`sofi nummer` (ter bevestiging), geen
  8-cijferig BSN als er nog een cijfergroep volgt. `KvK`, `KVK-nummer` of geen aanduiding: geen BSN. Eén gedeelde scan in de kern
  (`bsn_acht_cijfers_met_aanduiding` in `salaris_toegang.rs`), gebruikt door `bevat_bsn` (kern), `boekhoud-ai`
  (`beleid::bevat_bsn`), `boekhoud-mcp-client` (`poort.rs`) en de maskering `ai_redactie::redigeer` (`[BSN]`).
  Eerlijke grens: een 8-cijferig BSN zonder aanduiding in vrije tekst wordt niet herkend (bewust, KvK-nummers).
- **Status:** BESLOTEN door Claude op onderzoek (25-11-2026); de operator kan dit overrulen.

## NIEUW. Voorschot- en termijnfacturen: btw per termijnfactuur op de factuurdatum (TERMIJN-FISC-1, onderzoek 28-11-2026)

- **Vraag:** in welk tijdvak hoort de btw van een voorschot- of termijnfactuur, en wat komt er op zo'n factuur als
  datum van levering?
- **Gevonden (Belastingdienst, pagina *Factuurstelsel: btw berekenen op basis van facturen die u verstuurt*, opgehaald
  28-11-2026; de pagina noemt geen jaartal):** "De datum van de factuur bepaalt in welk tijdvak u de btw moet
  aangeven." "Is uw klant verplicht een vooruitbetaling te doen? Reik daarvoor dan een factuur uit vóór het tijdstip
  waarop het bedrag opeisbaar wordt. De btw geeft u aan in het aangiftetijdvak waarin de datum van de factuur valt."
  "Doet uw klant een vrijwillige vooruitbetaling? Dan bent u btw verschuldigd zodra u de vooruitbetaling ontvangt."
- **Gevonden (Belastingdienst, pagina *Facturen maken* en *Factuureisen*, opgehaald 28-11-2026, geen jaartal):** "U
  stuurt een factuur als u een vooruitbetaling hebt gekregen voor leveringen van goederen en diensten." "Bij
  vooruitbetalingen voor intracommunautaire leveringen van goederen hoeft u geen factuur te sturen." Factuureis: "de
  datum waarop de goederen of diensten zijn geleverd, of de datum van een vooruitbetaling".
- **Niet opgehaald:** de wettekst van art. 13 en art. 35a Wet OB 1968 (wetten.overheid.nl weigerde de geautomatiseerde
  aanvraag op 28-11-2026). De opdracht noemde art. 6 Wet OB; het tijdstip van verschuldigdheid staat volgens de
  gevonden secundaire bronnen in art. 13. Dat artikelnummer is **niet letterlijk bevestigd** en wordt daarom nergens in
  het product getoond.
- **Besluit:** (1) elke termijn is een gewone verkoopfactuur; de btw wordt per regel berekend met de btw-code op de
  factuurdatum van die termijn en valt in het tijdvak van die factuurdatum (bestaand gedrag van het factuurstelsel).
  (2) De app vult de datum van levering of vooruitbetaling niet zelf in; de gebruiker doet dat in het concept. (3) De
  app beoordeelt geen vrijwillige vooruitbetaling zonder factuur, geen kasstelsel bij termijnen, geen tariefwijziging
  tussen voorschot en levering en geen intracommunautaire vooruitbetaling: dat blijft `ONBEKEND` en staat als grens in
  `docs/TERMIJNFACTUREN-FO.md` §5.
- **Zekerheid:** HOOG voor (1) bij een verplichte vooruitbetaling met factuur (letterlijk Belastingdienst); MIDDEL
  voor de opmaak van de verrekening op de slotfactuur als restbedrag (afgeleid: de som van de facturen is de
  overeengekomen vergoeding; geen bron die een opmaak voorschrijft); LAAG / `ONBEKEND` voor de punten onder (3).
- **Jaartal:** de pagina's dragen geen jaartal; opgehaald op 28-11-2026. Seed-data is niet gewijzigd.
- **Wijzigingen:** code `crates/boekhoud-core/src/termijnschema.rs` (geen btw in het schema),
  `crates/boekhoud-app/src/termijnschema.rs` (lege leverdatum in het concept); tekst `termijn.btwUitleg` en
  `termijn.klaarzettenTekst` in `apps/web/src/i18n/nl-termijnfacturen.ts`; geen wijziging in `data/`.
- **Status:** BESLOTEN door Claude op onderzoek (28-11-2026), beoordeeld op onderzoek; de operator kan dit overrulen.


## NIEUW. Q-ZES-3 en Q-ZES-4: bewaartermijn privé-IB, BSN-grondslag en machtiging btw via SBR (onderzoek 30-11-2026)

Onderzoek in opdracht van besluit Q-ZES-3/Q-ZES-4 (`docs/BESLUITEN.md`). Wetteksten gelezen in het BWB-repository
(AWR BWBR0002320 versie 01-10-2026, Wabb BWBR0022428 versie 11-11-2025, UAVG BWBR0040940 versie 01-09-2026). **Niet in
deze sessie gelezen:** de AVG-tekst zelf (EUR-Lex) en de pagina's van de Autoriteit Persoonsgegevens (403); wat
daarop steunt is gemarkeerd. De operator heeft op 30-11-2026 opgedragen de aanbevelingen te volgen; de besluiten
hieronder zijn daarom vastgesteld, met de vermelde zekerheid. Ze zijn **beoordeeld op onderzoek**, niet door een RA.

| Vraag | Onderzoek (bron, jaar) | Besluit | Zekerheid | Gevolgen |
|---|---|---|---|---|
| Q-ZES-3.1 Bewaarplicht privé-IB | Art. 52 lid 2 AWR: administratieplichtig zijn lichamen, ondernemers/zelfstandigen, inhoudingsplichtigen en resultaatgenieters (art. 3.91, 3.92, 3.92b Wet IB 2001); lid 4: zeven jaar. Belastingdienst, *Informatieplicht* (geraadpleegd 30-11-2026): "Bent u een particulier? Dan hoeft u geen boekhouding of administratie bij te houden. Ook hebt u geen bewaarplicht." Art. 16 lid 3 en 4 AWR: navordering 5 jaar, 12 jaar bij buitenlandse bestanddelen | (a) Administratieplichtige (winst of resultaat uit overige werkzaamheden): de hele IB-aangifte valt onder de 7 jaar (behoudend). (b) Particulier zonder administratieplicht: **geen wettelijke bewaarplicht**; de app adviseert bewaren tot het einde van de navorderingstermijn (5 jaar na het belastingjaar, 12 jaar bij een buitenlands bestanddeel) en stelt daarna wissen voor; eerder wissen mag na een waarschuwing | (a) HOOG voor de 7 jaar, MIDDEL voor de privé-onderdelen; (b) HOOG (geen plicht), MIDDEL (5/12 jaar als advies) | Bouwtaak IB-17: bewaarprofiel `administratieplichtig`/`particulier` afgeleid uit de aangifte; onwijzigbaarheid van momentopname en auditlog alleen bij `administratieplichtig`; bij `particulier` wissen met een auditregel zonder inhoud |
| Q-ZES-3.2 Wissen en de huishoudelijke exceptie | AVG art. 2 lid 2 sub c, art. 5 lid 1 sub e, art. 17 lid 3 sub b (tekst **niet** in deze sessie gelezen); zoekresultaat AP *Handleiding AVG* | Een particulier die zijn eigen aangifte doet valt naar verwachting onder de huishoudelijke exceptie. Bij een ondernemer en een boekhouder voor een klant geldt de AVG: wissen binnen de 7 jaar wordt geweigerd met reden *bewaarplicht*; daarna stelt de app wissen voor. De software verwerkt lokaal niets voor de leverancier | MIDDEL | Zelfde taak IB-17; geen los AVG-document (D11) |
| Q-ZES-3.3 BSN | Wabb art. 1 sub d: de betrokkene zelf is geen *gebruiker*; UAVG art. 46: een wettelijk identificatienummer alleen ter uitvoering van de wet; AWR art. 53 lid 3; zoekresultaat AP *BSN bij financiële instellingen* (adviseurs gebruiken het BSN op grond van de AWR) | Eigen BSN: toegestaan, alleen voor de aangifte. Boekhouder of adviseur voor een klant: toegestaan, uitsluitend voor de aangifte en het verkeer met de Belastingdienst; nooit als sleutel, niet in zoek- of exportvelden buiten de aangifte, niet in telemetrie, logs of AI-prompts. BSN van partner en kinderen alleen in de aangifte | (a) HOOG; (b) MIDDEL (het precieze AWR-artikel voor de adviseur niet vastgesteld) | Bestaand: versleuteld, gemaskeerd, elfproef. Bouwtaak IB-18: test dat het BSN niet in logs, fouttelemetrie en AI-context komt |
| Q-ZES-3.4 Gezondheidsgegevens (zorgkosten) | UAVG art. 22 lid 1 (verbod) en lid 2 sub a (uitdrukkelijke toestemming); art. 30 UAVG geldt niet voor boekhouders of adviseurs | Particulier voor zichzelf en zijn gezin: huishoudelijke exceptie. Boekhouder of adviseur: alleen na **uitdrukkelijke toestemming** van de klant, per klant vastgelegd en intrekbaar; zonder toestemming blijft de rubriek zorgkosten leeg en geblokkeerd; zorgkosten nooit naar AI | HOOG (art. 30 niet van toepassing), MIDDEL (toestemming als enige grondslag) | Bouwtaak IB-19: toestemmingsregel per klant in de werkomgevingsmodus |
| Q-ZES-4 Machtiging btw via SBR | Belastingdienst *Aansluiten op SBR: wat moet u doen?*: een PKIoverheid-servicescertificaat; machtigingen alleen genoemd voor Serviceberichten Aanslag, VIA en toeslagen. Logius *Machtigingenregister – Belastingdienst voor intermediairs* (2026): over **ophalen**, niet over indienen. ODB *Financieel* (OB, OBSUP, ICP) noemt geen machtiging; OSWO-abonnement en testcertificaat met CN `<relatienummer>.test.oswo.nl` (ODB, pdf 2020/2021) | Voor **indienen** is in officiële bronnen geen machtigingsregistratie gevonden; of indienen namens een klant zonder machtiging mag is **ONBEKEND**. Voor **ophalen** van Serviceberichten Aanslag btw is een machtiging nodig. De app is geen intermediair; het certificaat hoort bij de gebruiker of zijn kantoor. Route B blijft `ONTWERP` tot de OSWO-servicedesk antwoordt | MIDDEL / LAAG voor indienen namens een klant | Open vraag aan de OSWO-servicedesk (door de operator); de UI zegt nergens "geen machtiging nodig" |


## NIEUW. ZES-B12: termijn aangifte IB zonder aangiftebrief (onderzoek 30-11-2026)

| Vraag | Besluit | Bron | Zekerheid | Gevolg |
|---|---|---|---|---|
| Tot wanneer moet iemand zonder aangiftebrief die boven de aanslaggrens moet betalen aangifte doen? | **14 juli** van het jaar na het belastingjaar (aangifte 2025: 14 juli 2026) | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/prive/inkomstenbelasting/hoe_werkt_inkomstenbelasting/aangifte_doen ("Bijvoorbeeld uw aangifte 2025 moet voor 14 juli 2026 bij ons binnen zijn"); https://www.belastingdienst.nl/wps/wcm/connect/nl/belastingaangifte/content/moet_ik_aangifte_doen ("Moet u € 58 of meer betalen? Doe dan zo snel mogelijk aangifte. Doe dit vóór 14 juli, anders kunt u een boete krijgen.") | HOOG (letterlijk, Belastingdienst, aangiftejaar 2025) | `data/belasting/ib-parameters-2026.csv` rijen `ib_deadline_zonder_brief_*` naar `geverifieerd`. De bron zegt "vóór 14 juli"; de app behandelt de dag, net als bij 1 mei, als laatste dag (open punt: of 14 juli zelf nog op tijd is, is in de bron niet letterlijk geregeld). AWR art. 6 en 9 op wetten.overheid.nl konden niet worden gelezen (veiligheidscontrole) |

## NIEUW. Vakantiebijslag 8% en grens 3× WML

**Status:** besloten door de operator 25-11-2026 (akkoord op het voorstel hieronder); gebouwd op de tak `ccr-a4ae8838-lfm7fp` (besluit VAKBIJ-1 in `docs/BESLUITEN.md`). De rijen staan in `data/loon/civiele-bedragen.csv` (niet in `loonheffing-parameters.csv`: de WML is civiel recht met eigen geldigheidsdata, en `minimumloon.csv` bevat alleen uurlonen, niet het maandbedrag van art. 8 lid 1 onder b); 4 1/3 is opgeslagen als teller 13 en noemer 3.

**Vraag.** Wat is de wettelijke minimumvakantiebijslag, hoe werkt de grens van driemaal het minimumloon, over welke
loonbestanddelen wordt hij berekend, geldt hij per dienstbetrekking, en welke uitzonderingen bestaan (cao, hoge lonen,
DGA, leeftijd, deeltijd)?

**Onderzoek (25-11-2026).** Wet minimumloon en minimumvakantiebijslag (WML, BWBR0002638), geconsolideerde XML van het
officiële repository, versies 2026-01-01_0 en 2026-07-01_0, gelezen op 25-11-2026:
`https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002638/2026-07-01_0/xml/BWBR0002638_2026-07-01_0.xml`
(zelfde tekst als `https://wetten.overheid.nl/BWBR0002638/2026-07-01`; de webpagina gaf een beveiligingscontrole).
Een pagina van de Belastingdienst die het *recht* op vakantiebijslag regelt bestaat niet: dat is arbeidsrecht (SZW);
de Belastingdienst regelt alleen de heffing (tabel bijzondere beloningen, al in `data/loon/bijzondere-beloningen.csv`).
De bronrangorde PART-9 geeft daarom hier de wettekst als hoogste bron. Secundaire bronnen (rendement.nl,
mkbservicedesk.nl, 2026) zijn alleen ter vergelijking gelezen en wijken op één punt af (zie V2).

Letterlijke citaten (WML, versie 01-07-2026):

- Art. 15 lid 1: "De werknemer heeft jegens de werkgever recht op een vakantiebijslag ten minste tot een bedrag van 8%
  van zijn ten laste van de werkgever komende loon, alsmede van de uitkeringen waarop hij tijdens de dienstbetrekking
  krachtens de Ziektewet, hoofdstuk 3, afdeling 2, paragraaf 1 of de artikelen 4:2b of 6:3 van de Wet arbeid en zorg
  en de Werkloosheidswet aanspraak heeft, met dien verstande, dat het bedrag waarmede de som van dit loon en deze
  uitkeringen het drievoud van het minimumloon overschrijdt buiten beschouwing blijft."
- Art. 15 lid 2: "De in het eerste lid bedoelde som wordt geacht het drievoud van het minimumloon te overschrijden
  indien deze over de uitbetalingstermijn van een maand, liggende in het tijdvak waarover recht op vakantiebijslag
  bestaat, gemiddeld meer bedraagt dan het drievoud van het in artikel 8, eerste lid, onder b, genoemde bedrag van het
  minimumloon. Indien de uitbetalingstermijn betrekking heeft op een andere periode dan een maand, wordt het
  minimumloon naar evenredigheid berekend. Hierbij wordt voor een uitbetalingstermijn van een week uitgegaan van 4 1/3
  weken in een maand. [...] waarbij een maand wordt gesteld op 21,67 werkdagen."
- Art. 15 lid 3: beloningen van derden die deel uitmaken van de arbeidsvoorwaarden "worden [...] geacht ten laste van
  de werkgever komend loon te zijn."
- Art. 16 lid 1: bij publiekrechtelijke regeling of cao kan worden bepaald "dat de werknemer geen recht heeft op
  vakantiebijslag dan wel recht heeft op een lager bedrag", behoudens lid 2 t/m 4.
- Art. 16 lid 2: is loon + vakantiebijslag over het tijdvak van art. 17 minder dan "108% van het bedrag, waarop de
  werknemer over dat tijdvak als minimumloon recht heeft verworven", dan bestaat recht op het verschil.
- Art. 16 lid 5: "Ingeval het door de werkgever en werknemer overeengekomen loon het drievoud van het minimumloon
  overschrijdt, kan ook bij schriftelijke overeenkomst worden bepaald, dat de werknemer geen recht heeft op
  vakantiebijslag dan wel recht heeft op een lager bedrag aan vakantiebijslag. Artikel 15, tweede lid, is van
  overeenkomstige toepassing."
- Art. 16 lid 7: ZW/WAZO/WW-uitkeringen waarmee doorbetaald loon wordt verminderd, gelden als loon.
- Art. 17 lid 1: opbouw over het tijdvak tot en met 31 mei, uitbetaling "in de maand juni"; lid 2: afwijking bij
  regeling of schriftelijke overeenkomst, "ten minste eenmaal per kalenderjaar"; lid 3: uitbetaling bij einde
  dienstbetrekking.
- Art. 2 lid 1: dienstbetrekking is "de dienstbetrekking krachtens arbeidsovereenkomst naar burgerlijk recht", lid 2
  breidt uit tot bepaalde opdrachtrelaties.
- Art. 8 lid 1 onder b (maandbedrag): versie 01-01-2026 "per 1 januari 2026: € 2.294,40"; versie 01-07-2026
  "per 1 juli 2026: € 2.337,00". Lid 1 onder c: voor art. 15 en 16 wordt gerekend met een werkweek van 36 uur.

**Besluit-voorstel.**

1. Percentage: minimum 8% (art. 15 lid 1). Zekerheid **HOOG**.
2. Grondslag: het loon ten laste van de werkgever plus ZW-, WAZO- (4:2b, 6:3) en WW-uitkeringen tijdens de
   dienstbetrekking, plus loon van derden dat tot de arbeidsvoorwaarden hoort (lid 1, lid 3, art. 16 lid 7). Welke
   looncomponenten in de app tot "loon" horen (overwerk, provisie, bonussen, bijtellingen) zegt de wet niet per
   component: de app laat dat per looncomponent instellen (vlag in `looncomponenten.csv`), standaard behoudend aan voor
   geldloon en uit voor bijtellingen/vergoedingen. Zekerheid voor de componentindeling **MIDDEL** (afgeleid).
3. Grens 3× WML: het **wettelijk** minimum rekent alleen over de som tot driemaal het maandbedrag van art. 8 lid 1
   onder b (2026: 3 × € 2.294,40 = € 6.883,20 per maand tot 30-06; 3 × € 2.337,00 = € 7.011,00 per maand vanaf 01-07),
   naar evenredigheid bij week (4 1/3) of dag (21,67) en gemiddeld over de maanden van het opbouwtijdvak. Dit is
   automatisch en vraagt geen afspraak (lid 1: "buiten beschouwing blijft"). Zekerheid **HOOG**. De bedragen zijn
   rekenkundig afgeleid uit HOOG-bronnen. De grens is niet deeltijd-gecorrigeerd: het is een vast maandbedrag.
4. Boven 3× WML kan bij schriftelijke overeenkomst helemaal geen of minder vakantiebijslag worden afgesproken
   (art. 16 lid 5). De app vraagt daarvoor een instelling per dienstbetrekking (geen, lager percentage), standaard
   "wettelijk 8% tot de grens". Zekerheid **HOOG**.
5. Cao/publiekrechtelijke afwijking naar beneden (art. 16 lid 1) blijft begrensd door de 108%-WML-bodem van art. 16
   lid 2 en 3: de rekenkern controleert die bodem en geeft anders een melding. Zekerheid **HOOG**.
6. Per dienstbetrekking: het recht bestaat "jegens de werkgever" over "zijn" loon; de grens wordt dus per
   dienstbetrekking (werkgever) bepaald, niet over alle banen samen. Zekerheid **MIDDEL** (afgeleid uit de formulering).
7. DGA: de WML geldt alleen bij een dienstbetrekking van art. 2. Of een DGA een arbeidsovereenkomst naar burgerlijk
   recht heeft hangt af van de gezagsverhouding; een algemene uitzondering staat niet in de wet. Voorstel: instelling
   per DGA-dienstbetrekking, standaard **gebruiker kiest** (G4). Zekerheid **LAAG** (geen bron voor een standaard).
8. Leeftijd en deeltijd: art. 15 kent geen leeftijds- of deeltijdregel; het 8% geldt over het werkelijke loon, en de
   bodem van art. 16 lid 2 volgt het minimumloon dat voor de werknemer geldt (leeftijdsafhankelijk via art. 8 lid 3).
   Zekerheid **HOOG** voor het ontbreken in art. 15–17.
9. Uitbetaling: in juni over het tijdvak t/m 31 mei, of anders volgens afspraak ten minste jaarlijks, en altijd bij
   einde dienstbetrekking (art. 17). Zekerheid **HOOG**.

**Afwijkende secundaire bron (V2).** rendement.nl/mkbservicedesk.nl (2026) stellen dat de werknemer boven 3× WML
"wel ten minste 8% van drie keer het minimumloon" krijgt zonder schriftelijke afspraak niet minder. Dat strookt met
lid 1 zolang er géén afspraak volgens art. 16 lid 5 is; met zo'n afspraak kan het recht volgens de wettekst ook nul
zijn. De wettekst wint.

**Voorgestelde rijen voor `data/loon/` (ingevoerd 25-11-2026 in `civiele-bedragen.csv`, zie Status; kolommen naar `loonheffing-parameters.csv` of een nieuw
`vakantiebijslag.csv`, ter beslissing van de regisseur):**

```
jaar;geldig_van;geldig_tot;parameter;waarde;bron;status
2026;2026-01-01;2026-06-30;vakantiebijslag_minimum_percentage;8;WML art. 15 lid 1 (BWBR0002638, versie 2026-01-01);geverifieerd
2026;2026-07-01;2026-12-31;vakantiebijslag_minimum_percentage;8;WML art. 15 lid 1 (BWBR0002638, versie 2026-07-01);geverifieerd
2026;2026-01-01;2026-06-30;wml_maandbedrag_art8_1b;2294.40;WML art. 8 lid 1 onder b (versie 2026-01-01);geverifieerd
2026;2026-07-01;2026-12-31;wml_maandbedrag_art8_1b;2337.00;WML art. 8 lid 1 onder b (versie 2026-07-01);geverifieerd
2026;2026-01-01;2026-12-31;vakantiebijslag_grens_factor_wml;3;WML art. 15 lid 1 en 2;geverifieerd
2026;2026-01-01;2026-12-31;vakantiebijslag_weken_per_maand;4 1/3;WML art. 15 lid 2;geverifieerd
2026;2026-01-01;2026-12-31;vakantiebijslag_werkdagen_per_maand;21.67;WML art. 15 lid 2;geverifieerd
2026;2026-01-01;2026-12-31;vakantiebijslag_bodem_percentage_wml;108;WML art. 16 lid 2;geverifieerd
```

De grens zelf (€ 6.883,20 / € 7.011,00) wordt niet als rij opgeslagen maar door de rekenkern afgeleid (factor ×
maandbedrag), zodat er één bron blijft.

**Benodigde wijzigingen.** Data: bovenstaande rijen; vlag "telt voor vakantiebijslag" per looncomponent in
`looncomponenten.csv`. Code (`crates/boekhoud-loon`): grondslag inclusief ZW/WAZO/WW-aanvulling; grens als gemiddelde
per maand over het opbouwtijdvak (niet per periode afkappen); instelling per dienstbetrekking (wettelijk / lager /
geen boven 3× WML met schriftelijke overeenkomst / cao-percentage) met controle op de 108%-bodem; DGA-keuze zonder
standaard; uitbetaling in juni of volgens afspraak en bij uitdienst. Tests: property-test dat de reservering nooit
lager is dan 8% van min(som, 3× WML-gemiddeld) zonder afwijkingsafspraak.

## NIEUW. Onbelaste kilometervergoeding 2026: € 0,25 per kilometer vanaf 1 januari 2026 (onderzoek 30-11-2026)

- **Vraag:** welk bedrag per kilometer is in 2026 onbelast (gerichte vrijstelling) voor zakelijke reizen en
  woon-werkverkeer, en vanaf welke datum? `data/loon/wkr.csv` heeft € 0,25 (CB26 uitgave 4); het Handboek
  Loonheffingen 2026 (maart 2026) en de Gegevensspecificaties 2026 noemen € 0,23.
- **Bronnen (jaartal 2026 vastgesteld, Belastingdienst gaat voor, PART-9/PART-12):**
  1. Cijferbijlage *Tarieven, bedragen en percentages loonheffingen vanaf 1 januari 2026*, uitgave 4 (25-06-2026),
     Bijlage bij de Nieuwsbrief Loonheffingen 2026 (https://download.belastingdienst.nl/belastingdienst/docs/bijlage-nieuwsbrief-loonheffingen-2026-lh2091b64fd.pdf;
     gelezen via pdftotext). Wijzigingenlijst, 4e uitgave: *"Het bedrag van de gericht vrijgestelde vergoeding per
     kilometer hebben we gewijzigd naar € 0,25. Dit bedrag geldt met terugwerkende kracht vanaf 1 januari 2026. Dit op
     grond van het besluit van de staatssecretaris van Financiën van 17 mei 2026."* Tabel 13: *"Vergoeding per
     kilometer Gerichte vrijstelling, zie paragraaf 23.1.1 € 0,25"*.
  2. Nieuwsbericht Belastingdienst van 25-06-2026, *Verhoging onbelaste kilometervergoeding: hoe verwerkt u dit in de
     loonaangifte?* (https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/berichten/nieuws/verhoging-onbelaste-kilometervergoeding-hoe-verwerkt-u-dit-in-de-loonaangifte):
     *"Het kabinet verhoogt de onbelaste vergoeding van € 0,23 naar € 0,25 per kilometer."* en *"Deze maatregel gaat in met
     terugwerkende kracht vanaf 1 januari 2026."*; de staatssecretaris heeft de verhoging van de gerichte vrijstelling
     *"alvast goedgekeurd in een beleidsbesluit"* (de verhoging zit in het Belastingplan 2027). De pagina noemt geen
     datum of kenmerk van het besluit; de link verwijst naar Staatscourant 2026-18302.
  3. Handboek Loonheffingen 2026 (maart 2026) en Gegevensspecificaties 2026: € 0,23. Voorafgaand aan het besluit van
     17-05-2026 uitgegeven, dus op dit punt achterhaald.
- **Besluit:** 2026 = **€ 0,25 per kilometer, geldig vanaf 1 januari 2026** (één bedrag over het hele jaar; geen
  tweede periode binnen 2026). Het geldt voor de gerichte vrijstelling van §23.1.1 (zakelijke ritten en
  woon-werkverkeer). € 0,23 geldt voor 2025 en eerder en blijft historie in `data/historie-2020-2025/loon.csv`
  (I3). Vergoedingen in 2026 die al tegen € 0,23 zijn betaald, mogen achteraf met € 0,02 per km worden aangevuld
  (terugwerkende kracht); dat is een mutatie, geen herschrijving.
- **Zekerheid:** **HOOG** voor het bedrag en de ingangsdatum (letterlijk in de cijferbijlage en het nieuwsbericht).
  **MIDDEL** voor de grondslag: het beleidsbesluit zelf (datum 17-05-2026 volgens de bijlage; kenmerk niet gelezen,
  Stcrt. 2026-18302 niet geopend) en de wettelijke verankering via het Belastingplan 2027 (nog geen wet).
- **Wijzigingen:**
  - `data/loon/wkr.csv`: **geen** (rij 2026 `vrijstelling_per_km` = 0,25, geverifieerd, klopt letterlijk). Geen D5/D6-actie.
  - Code: de rekenkern leest het bedrag uit `wkr.csv` (`crates/boekhoud-loon/src/regels.rs`), geen hardcoded km-bedrag.
    Het commentaar bij `uit_verloning.rs` regel 39 citeert de Gegevensspecificaties letterlijk met € 0,23; dat is een
    citaat van GS 2026 v3.0 en wijkt af van de cijferbijlage (REPORTED, LOW). In de test
    `reiskosten_tot_de_vrijstelling_zijn_vrij_het_meerdere_is_loon` is € 0,23 de uitbetaalde vergoeding (niet de
    grens); de test asserteert terecht grens € 0,25.
  - Open (niet gecontroleerd): of de wet later (Belastingplan 2027) een andere ingangsdatum of bedrag vastlegt;
    herijken bij publicatie van Staatsblad.

## NIEUW. Pro-rata-aftrek: afronding volgens de BTW-richtlijn, werkelijk gebruik en invoer van de omzet (PRO-08 t/m PRO-10, onderzoek 28-11-2026)

Aanvulling op R4-9, R4-12, RA-12 en RA-37 en op het onderzoek `docs/onderzoek/MVP-55-PRO-RATA.md` (20-10-2026). Beoordeeld
op onderzoek volgens `CLAUDE.md` §6.1; niet goedgekeurd door een registeraccountant. De operator kan elk besluit
overrulen.

**Bronnen (opgehaald 28-11-2026).**

| ID | Bron | Jaartal | URL |
|---|---|---|---|
| RL-2006 | Richtlijn 2006/112/EG, art. 173 t/m 175, Nederlandse tekst zoals bekendgemaakt in PB L 347 van 11-12-2006 (de **oorspronkelijke** tekst; de geconsolideerde versie van 2026 is niet gelezen: EUR-Lex gaf een lege pagina) | 2006 | http://publications.europa.eu/resource/celex/32006L0112 |
| BD-INSCH | Belastingdienst, *Bepalen van btw-aftrek bij belaste en vrijgestelde omzet* (opnieuw opgehaald; de pagina draagt geen datum of jaartal) | geen jaartal op de pagina | https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_aftrekken/belaste_en_vrijgestelde_omzet/inschatting_van_het_gebruik2/ |
| W-UBSOB-2026 | Uitvoeringsbeschikking OB 1968, art. 11 en 12, toestand 2026-04-01 (gelezen op 20-10-2026, zie MVP-55 §1; op 28-11-2026 niet opnieuw opgehaald) | 2026 | zie MVP-55 §1 |

<a id="pro-08"></a>
### PRO-08 — Afronding van het aftrekbare gedeelte (sluit O-PRO-1 voor de richtlijntekst)

- **Vraag:** schrijft de BTW-richtlijn een afronding van de pro rata voor, en past de app die toe?
- **Bevinding:** art. 175 lid 1 van de richtlijn luidt letterlijk: "Het aftrekbare gedeelte wordt op jaarbasis
  vastgesteld, uitgedrukt in een percentage en op de hogere eenheid afgerond." (RL-2006). Art. 174 lid 2 onder a laat
  "de omzet met betrekking tot de levering van investeringsgoederen die door de belastingplichtige in het kader van zijn
  onderneming worden gebruikt" buiten beschouwing; dat stemt overeen met de aanwijzing van de Belastingdienst over
  verkochte bedrijfsmiddelen (BD-INSCH). De Uitvoeringsbeschikking OB 1968 bevat geen afrondingsregel en de
  Belastingdienst rekent in zijn voorbeelden met exacte breuken (2/3 van € 2.100 = € 1.400; MVP-55 §2.2).
- **Besluit:** de app blijft de verhouding **exact** toepassen (R4-9 ongewijzigd) en rondt het percentage **niet** naar
  boven af. Dat is de behoudende variant: een afronding naar boven geeft nooit minder aftrek dan de exacte breuk, dus de
  app trekt met de exacte breuk nooit te veel af. Of een ondernemer zich in Nederland op de afronding van art. 175 lid 1
  kan beroepen, is niet in een Nederlandse bron gevonden: `ONBEKEND`. De app biedt die afronding daarom niet als keuze
  aan; wie haar wil toepassen, overlegt met zijn belastingkantoor of adviseur.
- **Zekerheid:** HOOG voor de tekst van art. 175 lid 1 in de versie van 2006 (letterlijk); `ONBEKEND` of die tekst in
  2026 ongewijzigd geldt (geconsolideerde versie niet gelezen) en of de afronding in Nederland mag worden toegepast;
  HOOG dat de UBSOB geen afrondingsregel bevat (MVP-55).
- **Instelling:** nee. Een instelling "percentage naar boven afronden" vraagt eerst een besluit van de operator op een
  Nederlandse bron.
- **Wijzigingen:** geen in de rekenregel; tekst: `docs/PRO-RATA-FO.md` §3; naschrift in MVP-55.
- **Status:** BESLOTEN door Claude op onderzoek (28-11-2026); open voor de operator: de geconsolideerde richtlijntekst en
  de Nederlandse toepassing.

<a id="pro-09"></a>
### PRO-09 — Werkelijk gebruik als verdeelsleutel (bouwt PRO-02)

- **Vraag:** hoe legt de app het werkelijke gebruik vast?
- **Besluit:** "gebruiker kiest". Het werkelijke gebruik is een percentage van 0 tot en met 100 met hoogstens twee
  decimalen en een **verplichte motivering**, voor alle gemengde posten van het boekjaar samen ("als geheel genomen",
  art. 11 lid 2 UBSOB). Er is geen standaardwaarde en geen voorinvulling. Het scherm noemt de aanwijzing van de
  Belastingdienst om bij twijfel contact op te nemen met het belastingkantoor (BD-INSCH). De kern rekent met de verhouding
  `p : 100 − p` en dezelfde afronding per post.
- **Zekerheid:** HOOG voor de regel (art. 11 lid 2, letterlijk gelezen op 20-10-2026); de toepassing is een feitelijke
  beoordeling van de gebruiker.
- **Wijzigingen:** code `boekhoud_core::pro_rata::Verhouding::werkelijk_gebruik`; opslag `pro_rata_herziening.methode`
  en `motivering` (CHECK: motivering verplicht bij werkelijk gebruik).
- **Status:** BESLOTEN door Claude op onderzoek (28-11-2026).

<a id="pro-10"></a>
### PRO-10 — V(a) en V(b) worden ingevoerd, niet afgeleid (O-PRO-3 blijft open)

- **Vraag:** leidt de app de omzet met en zonder recht op aftrek af uit de geboekte verkoopregels per btw-code?
- **Besluit:** nee, nog niet. De indeling van de btw-codes in V(a) en V(b) uit PRO-01 is afgeleid (MIDDEL) en niet door
  de operator vastgesteld (O-PRO-3); de uitzonderingen (handelingen van art. 15 lid 2 Wet OB, verkochte bedrijfsmiddelen,
  bijkomstige financiële en onroerendgoedhandelingen van art. 174 lid 2 van de richtlijn) zijn uit de boekhouding niet
  betrouwbaar af te lezen. De gebruiker voert V(a) en V(b) van het hele boekjaar in; de hulptekst noemt de verkochte
  bedrijfsmiddelen. De app vult niets voor.
- **Zekerheid:** HOOG voor de formule; MIDDEL voor de indeling per code (daarom niet gebouwd).
- **Wijzigingen:** geen afleiding in de code; een voorstel uit de boekhouding kan later als voorinvulling komen, na een
  besluit over O-PRO-3.
- **Status:** BESLOTEN door Claude op onderzoek (28-11-2026); O-PRO-3 ligt bij de operator.

## NIEUW. Gift of sponsoring bij een bijdrage van een bedrijf (GIFT-TEGENPRESTATIE-1-FISC, onderzoek 28-11-2026)

**Vraag.** Wanneer is een bijdrage van een bedrijf aan een stichting of vereniging geen gift maar sponsoring, en wat
betekent dat voor de btw?

**Bron.** Belastingdienst, *Stichtingen en verenigingen: subsidies en giften*
(https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/bijzondere_regelingen/stichtingen_en_verenigingen/omzet-en-btw/subsidies-en-giften),
opgehaald op 28-11-2026; de pagina noemt geen jaartal of datum (jaartal **ONBEKEND**, actuele pagina op de ophaaldatum).
Letterlijk, voor zover de opgehaalde tekst toont: *"Een gift is een bijdrage uit vrijgevigheid."* · *"Er staat geen
rechtstreekse tegenprestatie van uw stichting of vereniging tegenover."* · *"Daarom hoeft u over giften geen btw te
betalen."* · *"Krijgt uw stichting of vereniging een bijdrage van een bedrijf en levert u in ruil daarvoor diensten of
goederen?"* · *"Dan is er geen sprake van een gift, maar van sponsoring."* · *"Uw tegenprestatie voor de sponsoring is
een fondsenwervende activiteit."* De pagina is opgehaald via een hulpmiddel dat de tekst omzet; de citaten zijn als
letterlijk teruggegeven, maar niet met een tweede ophaalmethode tegengelezen.

| Punt | Besluit | Zekerheid | Gevolg |
|---|---|---|---|
| Gift zonder tegenprestatie: geen btw | Overgenomen | **HOOG** (letterlijk) | Geen btw-code op het giftenregister; ongewijzigd |
| Bijdrage van een bedrijf met tegenprestatie is sponsoring | Overgenomen; de app beoordeelt niet, de gebruiker legt per gift vast | **HOOG** (letterlijk) | Melding en beoordeling (GIFT-TEGENPRESTATIE-1) |
| Voorbeelden *naamsvermelding, reclame of toegangskaarten* | Staan in de tekst van het besluit van de operator, **niet** op deze pagina (geen zin over naamsvermelding of reclame gevonden) | **LAAG** voor de pagina als bron van de voorbeelden | De tekst van de operator blijft (besluit 28-11-2026); gemeld aan de operator. De voorbeelden zijn illustratief en bepalen geen uitkomst |
| "Over sponsoring kan btw verschuldigd zijn, of er geldt een vrijstelling" | Afgeleid: de pagina noemt de tegenprestatie een *fondsenwervende activiteit* (vrijstelling art. 11 lid 1 onderdeel v Wet OB binnen de grenzen, SV-8) | **MIDDEL** (afgeleid) | Geen automatische btw-code; de gebruiker boekt zelf met de juiste code |

De operator kan dit besluit overrulen; dan wordt dat hier vastgelegd. Dit is beoordeeld op onderzoek, niet door een
registeraccountant (`CLAUDE.md` §6.1).

## NIEUW. Herstel na de Android Harness: rubriek 1d, RGS-code 2300 en het einde van een KOR-/kasstelselcorrectie (HERSTEL-4, HERSTEL-9, HERSTEL-17, onderzoek 01-12-2026)

### HERSTEL-4 — Rubriek 1d zonder vastgelegd privégebruik auto

- **Vraag:** welke toelichting toont de aangifte bij rubriek 1d in de laatste aangifte van het jaar als er geen
  privégebruik van een auto is vastgelegd?
- **Besluit:** de wording van A-03.1 geldt weer: de app berekent ander privégebruik niet en de gebruiker vult 1d zelf
  in (tekst gelijk aan de vastgelegde uitvoer in `crates/boekhoud-wasm/tests/golden.json`). "Niet van toepassing"
  vervalt, omdat de app ander privégebruik niet kent en dus niet kan vaststellen dat 1d nul is.
- **Bron:** geen nieuwe externe bron; volgt besluit A-03.1 en HERSTEL-4 (`docs/BESLUITEN.md`). **Zekerheid:** `LAAG`
  (tekstkeuze, geen fiscale waarde).

### HERSTEL-9 — RGS-code van rekening 2300 Rekening-courant DGA (schuld)

- **Besluit:** `BSchOvsRcb` (*Rekening-courant bestuurders (Kortlopend)*, onder overige schulden).
- **Bron:** `data/rgs/rgs-taxonomie-structuur.csv` regel `BSchOvsRcb`, daar gemarkeerd als RGS 3.8 (definitief),
  `geverifieerd`; dezelfde code staat al bij 2300 in `data/grootboekschema/grootboekschema-mkb-uitbreiding.csv`. De
  website referentiegrootboekschema.nl is in deze sessie **niet** gelezen (download niet gevonden; een zoekopdracht gaf
  geen officiële pagina met de code). **Zekerheid:** `MIDDEL` (afgeleid uit de als geverifieerd gemarkeerde taxonomie in
  `data/`; jaar van de bron: RGS 3.8). De rij in het salarisschema blijft `te-valideren`.

### HERSTEL-17 — Een gecorrigeerd KOR- of kasstelseleinde mag niet na vandaag liggen

- **Regel in de code:** `crates/boekhoud-app/src/btw_vlag_correctie.rs` weigert een einddatum na de dag van vastleggen,
  omdat een vastgelegd einde de vlag meteen uitzet en het systeem geen einde in de toekomst kent.
- **Onderzochte bron:** Belastingdienst, *Afmelden voor de kleineondernemersregeling (KOR)*,
  https://belastingdienst.nl/wps/wcm/connect/nl/btw/content/afmelden-kor (gelezen 01-12-2026; de pagina noemt geen
  geldigheidsjaar, alleen een voorbeeld uit 2024). Letterlijk: "Deze vrijwillige afmelding kan alleen met ingang van de
  1e dag van uw aangiftetijdvak." en "Doe uw afmelding daarom op tijd: uiterlijk 4 weken voor u de afmelding in wilt
  laten gaan." Bij overschrijding van de omzetgrens: "U moet zich op dat moment direct afmelden."
- **Uitkomst:** geen bron steunt de regel. De wet en de Belastingdienst laten juist een **toekomstig** einde toe (een
  vrijwillige afmelding wordt minstens 4 weken vooraf gedaan). De regel is een **ontwerpkeuze** van de app (de vlag
  gaat bij het vastleggen uit); de gebruiker legt het einde vast op of na de ingangsdatum. Art. 25/25a Wet OB 1968, het
  Uitvoeringsbesluit OB 1968 en een Belastingdienstpagina over het kasstelsel zijn in deze sessie **niet** gelezen.
- **Zekerheid:** `LAAG` (ontwerpkeuze zonder fiscale bron).
- **Open punt:** of de app een toekomstig KOR-einde moet kunnen vastleggen (aansluitend op de afmeldtermijn van 4
  weken) is een vraag voor de operator.

## NIEUW. Subsidieverantwoording en btw (SUBSIDIE-BTW-1 en SUBSIDIE-BTW-2, F20-20, onderzoek 02-12-2026)

Beoordeeld op onderzoek door de bouwagent (geen registeraccountant). De operator kan elk besluit overrulen.

### SUBSIDIE-BTW-1 — Rekent de app btw over een ontvangen subsidie of voorschot?

- **Vraag:** moet de subsidieverantwoording btw berekenen over een subsidie of een voorschot dat de gebruiker vastlegt?
- **Besluit:** nee. De module berekent en boekt geen btw; een voorschot is een vastlegging zonder btw (SUBSIDIE-8,
  SUBSIDIE-15). Of een bepaalde subsidie de vergoeding voor een prestatie is en dus wel belast, beoordeelt de app niet;
  de gebruiker boekt de ontvangst zelf in de boekhouding met de btw-behandeling die daar hoort.
- **Bron:** Belastingdienst, *Btw over subsidies, schadevergoedingen en vrijwillige bijdragen*,
  https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/btw_berekenen_aan_uw_klanten/waarover_btw_berekenen/bijzondere_omzet/subsidies_schadevergoedingen_en_vrijwillige_bijdragen
  (gelezen 02-12-2026; de pagina noemt geen jaartal of datum, het jaar van de bron is dus **ONBEKEND**). Letterlijk:
  "Meestal berekent u geen btw over subsidies.", "U berekent wel btw over subsidies als u daarvoor aanwijsbare diensten
  of goederen levert." en "U berekent geen btw over subsidies die u ontvangt om bepaalde voorzieningen mogelijk te
  maken."
- **Zekerheid:** `HOOG` voor de algemene regel (letterlijk in de bron); voor een concrete subsidie `ONBEKEND` (hangt af
  van de vraag of er een aanwijsbare prestatie tegenover staat). Wet OB 1968 en de BTW-richtlijn zijn in deze sessie
  **niet** gelezen.
- **Wijzigingen:** geen btw-kolom en geen btw-berekening in de module; de tekst *de app … rekent geen btw over een
  subsidie* op het scherm (`subsidie.btwUitleg`). Geen wijziging in `data/`.

### SUBSIDIE-BTW-2 — Is de btw op kosten subsidiabel?

- **Vraag:** moet een toegerekende kostenregel inclusief of exclusief btw zijn?
- **Besluit (behoudende variant, G4):** de app rekent het bedrag van de boekingsregel op de kostenrekening toe en
  voegt geen btw toe. Btw die de gebruiker als voorbelasting heeft geboekt, staat op een eigen regel en is geen
  kostenregel. Btw die niet aftrekbaar is en daarom op een kostenrekening is geboekt, is een eigen kostenregel die de
  gebruiker zelf kan toerekenen. Of btw subsidiabel is, hangt van de regeling af en wordt niet getoetst (SUBSIDIE-9).
- **Bron:** geen letterlijke bron gelezen. RVO, *BTW bij subsidies*,
  https://www.rvo.nl/onderwerpen/subsidiespelregels/ez/btw kwam alleen als zoekresultaat met samenvatting in beeld (niet
  zelf gelezen; volgens het zoekresultaat een oudere pagina). Het Kaderbesluit nationale EZK- en LNV-subsidies
  (wetten.overheid.nl, BWBR0024796) kon niet worden gelezen: de Wettenbank weigerde de pagina (veiligheidscontrole).
- **Zekerheid:** `LAAG` (geen bron; regelingafhankelijk). De behandeling van btw per regeling is `ONBEKEND` en staat
  als zodanig op het scherm (*Of btw subsidiabel is, hangt van de regeling af; de app toetst dat niet*).
- **Wijzigingen:** de tekst `subsidie.btwUitleg` op het scherm en `docs/SUBSIDIE-FO.md` §15. Geen wijziging in `data/`.
- **Open punt voor de operator:** een instelling per dossier "kosten inclusief niet-verrekenbare btw" is niet gebouwd;
  aanbeveling: niet bouwen zonder een concrete regeling als bron.

### SAL-CORR-FICTIEF-1 — Fictief loon van de DGA in een salariscorrectiereeks (02-12-2026)

- **Vraag:** hoe wordt de verloning met fictief loon (soort `extra`, gebruikelijkloonregeling art. 12a en 13a lid 3 Wet
  LB 1964) herberekend als een correctie op een eerdere verloning van hetzelfde jaar het genoten loon verandert?
  Vervolg op SAL-CORR-KEUZE-4 (`docs/BESLUITEN.md`) en het onderzoek in `VOORTGANG.md` (*Onderzoek fictief loon van de
  DGA in een correctiereeks*).
- **Bronnen (in deze sessie gelezen, jaartal genoteerd):**
  - Handboek Loonheffingen **2026**, versie oktober 2026,
    `https://download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t63fd.pdf`:
    - §18.1.3 (p. 266–267): *"Als de aanmerkelijkbelanghouder wel loon geniet, maar minder dan wat gebruikelijk is, moet
      u (de inhoudingsplichtige) het verschil als loon in uw administratie verwerken en daarover loonheffingen
      berekenen. Dat verschil is het zogenoemde fictieve loon: u betaalt het niet werkelijk uit. Het genietingsmoment
      van dit fictieve loon is het eind van het kalenderjaar of het moment waarop de dienstbetrekking eindigt indien
      dit in de loop van het kalenderjaar is."*; *"Krijgt een aanmerkelijkbelanghouder geen loon voor de werkzaamheden
      en is het gebruikelijk loon van deze aanmerkelijkbelanghouder niet hoger dan € 5.000? Dan hoeft u aan het eind
      van het jaar geen fictief loon in aanmerking te nemen."*; Let op!: *"Het gebruikelijk loon is het ‘loon voor de
      loonbelasting/premie volksverzekeringen’ (kolom 14 van de loonstaat), vermeerderd met individualiseerbaar
      eindheffingsloon."*
    - §9.2.1 (p. 173): *"Het genietingsmoment van fictief loon van een aandeelhouder met een aanmerkelijk belang (zie
      18.1) is het eind van het kalenderjaar of het moment waarop de dienstbetrekking eindigt indien dit in de loop van
      het kalenderjaar is."*
    - §14.1.1 (p. 244): *"U hebt onjuiste gegevens ingevuld. U vult voor de betreffende inkomstenverhouding alle
      gegevens in: de verbeterde gegevens en ook de gegevens die al juist waren."*
    - §14.1.2 (p. 245), Let op!: *"Als u loongegevens corrigeert, kan dat gevolgen hebben voor bedragen van latere
      aangiften die u cumulatief hebt berekend. Dan moet u ook die aangiften corrigeren."*
    - §14.3.2 (p. 250): *"Als de aangiftetermijn van de aangifte die u wilt corrigeren, al voorbij is, moet u een
      correctie verzenden bij een aangifte waarvan de aangiftetermijn nog niet voorbij is."*
  - Niet gelezen in deze sessie (geprobeerd of niet bereikt): de Belastingdienstpagina over corrigeren (de geprobeerde
    URL gaf 404), de Gegevensspecificaties aangifte loonheffingen **2026** (alleen 2020–2025 in de zoekresultaten),
    kennisgroepstandpunten anders dan de verwijzing KG:204:2026:6 in HB26 §18.1.3, en de Uitvoeringsregeling LB 2011.
- **Besluit per element:**
  1. Fictief loon in de correctie = gebruikelijk loon − herberekend genoten loon, nooit negatief. **HOOG** (HB26
     §18.1.3, art. 13a lid 3).
  2. Het genoten loon is kolom 14 uit de geldende reguliere verloningen en correcties van het jaar, met de correcties
     van de reeks, plus de beginstand van een vorig pakket; de keten van het fictieve loon zelf telt niet mee.
     **HOOG** voor kolom 14 (HB26 §18.1.3). Het individualiseerbaar eindheffingsloon telt volgens dezelfde bron mee,
     maar de app legt het niet per werknemer vast (eindheffingsloon staat collectief in de administratie, HB26 §4.6):
     het blijft nul en is een **open punt** (zie *Open punten*), ook voor de oorspronkelijke verloning `extra`.
  3. De correctie volgt het fictieve loon in hetzelfde aangiftetijdvak (genietingsmoment 31 december, loontijdvak
     jaar) en is de laatste schakel van de reeks. **HOOG** voor genietingsmoment en tijdvak (HB26 §9.2.1, §18.1.3);
     de doorwerking in latere aangiften **HOOG** (HB26 §14.1.2); de plaats als laatste schakel volgt uit "gebruikelijk
     min genoten over het kalenderjaar" (**MIDDEL**, afgeleid).
  4. Wordt het verschil nul of minder, dan is de correctie een **nihilcorrectie** (alle bedragen nul) in plaats van een
     intrekking: een correctie vult alle gegevens van de inkomstenverhouding opnieuw in (HB26 §14.1.1). **MIDDEL**
     (afgeleid; de bron noemt dit geval niet letterlijk).
  5. Het gebruikelijk loon stelt de inhoudingsplichtige vast; de app wijzigt het nooit stil. De gebruiker bevestigt het
     opnieuw of vult een nieuw bedrag in; wordt het gecorrigeerde jaarloon van een andere werknemer hoger, dan vraagt
     de app een uitdrukkelijke bevestiging (maatstaf b, art. 12a lid 1 onder b). Het bevestigde bedrag wordt bij de
     correctie vastgelegd. **HOOG** dat de inhoudingsplichtige vaststelt (HB26 §18.1.3 "u (de inhoudingsplichtige)");
     de waarborg zelf is een ontwerpkeuze (**LAAG**).
  6. De gebruiker bevestigt dat de correctie loon van dat kalenderjaar betreft (herstel van een fout), omdat de app een
     nabetaling met een later genietingsmoment niet van een herstel kan onderscheiden. **HOOG** voor de regel (HB26
     §9.2.1), de waarborg is een ontwerpkeuze (**LAAG**).
  7. Geweigerd blijft: een dienstbetrekking die in de loop van het jaar begint of eindigt (het bedrag vult de gebruiker
     in; niet af te leiden), een genoten loon dat nul wordt (grens zonder loon, art. 12a lid 4, met verklaring), meer
     dan één verloning met fictief loon in één reeks, een reguliere verloning ná het fictieve loon in de volgorde van de
     reeks, en het rechtstreeks corrigeren van de verloning met fictief loon. Geen bron geeft hiervoor een rekenregel.
- **Wijzigingen:** `boekhoud-loon` `dga::bereken_fictief_loon_correctie`; `boekhoud-app` `is_fictief_keten`, de reeks
  in `bereken_correctie`, `herbereken_bouw`, `genoten_loon_voorlopig`, de boeking op R/C DGA; contract
  `FictiefCorrectieInvoer`; de correctiekaart in `SalarisPaginas.tsx`. Status: gebouwd, tests **niet uitgevoerd**.
- **Open punten:** (a) het individualiseerbaar eindheffingsloon per werknemer vastleggen of laten invullen (raakt ook de
  oorspronkelijke verloning `extra`); (b) de rapportage van een nihilcorrectie in het correctieblok van de aangifte
  tegen de Gegevensspecificaties **2026** controleren; (c) de nihilcorrectie versus intrekken van de
  inkomstenverhouding (HB26 §14.1.1 noemt intrekken alleen voor een ten onrechte aangegeven inkomstenverhouding).

### SAL-EINDHEFFINGSLOON-1 — Individualiseerbaar eindheffingsloon in de gebruikelijkloonregeling (02-12-2026)

- **Vraag:** wat is het individualiseerbaar eindheffingsloon waarmee de gebruikelijkloonregeling rekent, hoe legt de app
  het vast en waar telt het mee?
- **Bron 1 (HOOG):** Handboek Loonheffingen 2026, versie oktober 2026, §18.1 *Let op 2*
  (https://download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t63fd.pdf, jaar 2026): "Het
  gebruikelijk loon is het ‘loon voor de loonbelasting/premie volksverzekeringen’ (kolom 14 van de loonstaat),
  vermeerderd met individualiseerbaar eindheffingsloon. Dit loon is dus inclusief de bijtelling van het voordeel van
  een ter beschikking gestelde auto [...] en ná toepassing van de wettelijke vrijstellingen".
- **Bron 2 (HOOG):** dezelfde uitgave, §4.6 (administratieve verplichtingen eindheffing): "U houdt alle
  loonbestanddelen die u aanwijst als eindheffingsloon dus op collectief niveau bij in uw administratie [...] U boekt het
  eindheffingsloon niet per werknemer in de loonstaat." Het bedrag is dus niet uit de verloningen af te leiden.
- **Bron 3 (MIDDEL, niet opgehaald):** Staatscourant 2014, 36871 (https://zoek.officielebekendmakingen.nl/stcrt-2014-36871.html,
  jaar 2014): volgens het zoekresultaat sluit art. 12a Wet LB 1964 aan bij het loonbegrip, dat ook
  eindheffingsbestanddelen omvat, maar die "tellen alleen mee voor de gebruikelijkloonregeling als zij
  individualiseerbaar zijn". De pagina gaf HTTP 403; de letterlijke tekst is niet gecontroleerd.
- **Besluit:** de gebruiker legt per DGA-dienstverband per kalenderjaar het eindheffingsloon vast dat aan deze DGA is
  toe te rekenen (bedrag ≥ 0, hele centen, zonder vastlegging nul, met een waarschuwing op het scherm bij nul). Het telt
  op bij kolom 14 in de toets gebruikelijk loon, het fictieve loon en de correctie van het fictieve loon. Het telt
  **niet** mee in maatstaf (b) (het loon van de andere werknemers): de bron noemt het alleen voor het loon van de
  aanmerkelijkbelanghouder zelf. De hulptekst zegt dat vrijgestelde vergoedingen niet meetellen; dat is **afgeleid**
  (MIDDEL) uit "ná toepassing van de wettelijke vrijstellingen" en uit HB26 §4.12 (gerichte vrijstellingen zijn geen
  belast loon); welk aangewezen eindheffingsloon precies "individualiseerbaar" is (bijvoorbeeld een kerstpakket voor
  iedereen), staat niet in het handboek: de gebruiker beoordeelt dat (`ONBEKEND` als regel in de app).
- **Zekerheid:** HOOG voor de optelling bij kolom 14; MIDDEL voor de uitsluiting van vrijgestelde vergoedingen; LAAG
  voor het niet meetellen in maatstaf (b) (geen bron die het uitsluit of voorschrijft; de behoudende lezing van de bron).
- **Gevolg:** migratie `761_dga_eindheffingsloon` (op de tak plaatshouder 970), `Opslag::bewaar_dga_eindheffingsloon`,
  `Praktijk::zet_dga_eindheffingsloon` en `dga_eindheffingsloon`, invoerregel `EINDHEFFINGSLOON_INVOER`, veld op de kaart
  *Gebruikelijk loon en DGA*. Vervangt open punt (a) van SAL-CORR-FICTIEF-1. Tests geschreven, **niet uitgevoerd**.

### SAL-NIHIL-AANGIFTE-1 — Nihilcorrectie van fictief loon in de loonaangifte (02-12-2026)

- **Vraag:** hoe gaat een correctie die het fictieve loon op nul brengt de loonaangifte in: correctieblok of nieuwe
  volledige aangifte, welke bedragen, en blijft de inkomstenverhouding staan?
- **Bron (HOOG):** Handboek Loonheffingen 2026, versie oktober 2026, hoofdstuk 14 (zelfde URL, jaar 2026):
  - §14.1.1: "U hebt onjuiste gegevens ingevuld. U vult voor de betreffende inkomstenverhouding alle gegevens in: de
    verbeterde gegevens en ook de gegevens die al juist waren." Intrekken alleen als "U hebt ten onrechte aangifte
    gedaan voor een inkomstenverhouding."
  - §14.2.1: binnen de aangiftetermijn "de volledige aangifte (alle werknemersgegevens en het collectieve deel) opnieuw
    verzenden. Deze nieuwe aangifte overschrijft volledig de aangifte die u eerder over dat tijdvak deed."
  - §14.2.3: na de termijn "een correctie bij een aangifte over een tijdvak van hetzelfde kalenderjaar waarvan de
    aangiftetermijn nog niet voorbij is."
  - §14.2.4: een losse correctie als "U moet een correctie indienen over een tijdvak van een vorig kalenderjaar en de
    aangiftetermijn van het laatste tijdvak van dat jaar is voorbij"; "In een losse correctie moeten in het collectieve
    deel altijd de collectieve gegevens van alle inkomstenverhoudingen staan. Bij de werknemersgegevens hoeven alleen de
    gewijzigde inkomstenverhoudingen te staan."
- **Besluit:** de inkomstenverhouding van de DGA blijft staan (geen intrekking: zij is niet ten onrechte aangegeven).
  Zij gaat met al haar gegevens van het tijdvak in de correctie; het fictieve deel is nul. Voor het decembertijdvak:
  binnen de termijn een nieuwe volledige aangifte, daarna een losse correctie (er is geen later tijdvak in hetzelfde
  jaar). De bestaande aangifteroute van de app doet dit al (`aangifte_ikvs` telt de geldende nihilcorrectie mee, de
  app trekt nooit een inkomstenverhouding in, `controleer_aangifte_voor_correctie` en `stel_losse_correctie_op` kiezen
  de route); er is geen codewijziging nodig gevonden.
- **Zekerheid:** HOOG voor de route en het behoud van de inkomstenverhouding; `ONBEKEND` voor de veldregels per rubriek:
  de Gegevensspecificaties aangifte loonheffingen **2026** zijn niet gevonden (alleen de uitgave 2025,
  https://download.belastingdienst.nl/belastingdienst/docs/gegevens_aangifte_loonheffingen_2025_lh9861t51fd.pdf, niet
  gelezen). Het huidige gedrag blijft; de controle tegen de specificaties 2026 is een open punt.

### SAL-EINDHEFFINGSLOON-2 (c) — Losse correctie van het fictieve loon na een gewijzigd eindheffingsloon (02-12-2026)

- **Vraag:** mag de verloning met fictief loon los worden gecorrigeerd als het individualiseerbaar eindheffingsloon
  (of het genoten loon) van het jaar na het vaststellen wijzigt, en hoe?
- **Bron 1 (HOOG):** art. 12a en art. 13a lid 3 Wet LB 1964 (https://wetten.overheid.nl/BWBR0002471, geldend 2026): het
  fictieve loon is het verschil tussen het gebruikelijk loon en het genoten loon; een hoger genoten loon geeft dus een
  lager fictief loon, nooit een negatief.
- **Bron 2 (HOOG):** Handboek Loonheffingen 2026, versie oktober 2026, §18.1 *Let op 2*
  (https://download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t63fd.pdf, jaar 2026): het
  genoten loon is kolom 14 vermeerderd met het individualiseerbaar eindheffingsloon (zie SAL-EINDHEFFINGSLOON-1).
- **Bron 3 (HOOG):** dezelfde uitgave, hoofdstuk 14 (§14.1.1, §14.2.1 en §14.2.4): onjuiste gegevens worden met een
  correctie hersteld (zie SAL-NIHIL-AANGIFTE-1).
- **Besluit (operator, 02-12-2026):** de verloning met fictief loon wordt los gecorrigeerd met de rekenregels van
  SAL-CORR-FICTIEF-1 (zelfde bevestigingen, zelfde aangiftetijdvak, nihilcorrectie bij genoten loon ≥ gebruikelijk loon,
  verschilboeking op de R/C DGA), alleen als het eindheffingsloon of het genoten loon sinds de vastgelegde invoerregels
  is gewijzigd; een deeljaar en een genoten loon van nul blijven geweigerd.
- **Zekerheid:** HOOG voor de rekenregel (letterlijk in de bronnen); `LAAG` voor de keuze om alleen bij gewijzigde invoer
  los te corrigeren: dat is een productkeuze van de operator zonder externe bron.
- **Gevolg:** `Praktijk::bereken_correctie` neemt voor een verloning in de keten van fictief loon de route
  `bereken_losse_fictief_correctie`; *Correctie maken* staat ook bij een verloning met fictief loon. Tests in
  `crates/boekhoud-app/src/tests_salaris_fictief_reeks.rs`, **niet uitgevoerd**.

## NIEUW. Controle tegen de Gegevensspecificaties aangifte loonheffingen 2026 versie 3.1 (02-12-2026)

- **Vraag:** klopt de losse correctie, de correctie met saldo en de aangifte van de niet-verzekerde DGA met de
  Gegevensspecificaties? Het besluit *SAL-NIHIL-AANGIFTE-1* hield de veldregels 2026 `ONBEKEND`
  omdat die uitgave toen niet was gevonden.
- **Bron (HOOG, jaar 2026):** Belastingdienst, *Gegevensspecificaties aangifte loonheffingen 2026*, versie 3.1 (1 juli
  2026), https://download.belastingdienst.nl/belastingdienst/docs/gegevens_aangifte_loonheffingen_2026_lh9861t62fd.pdf.
  Als tekst gelezen; paragrafen genoemd per regel hieronder.
- **Regels en uitkomst:**
  1. §2.4.1 (voorbeeld januari 12.000, 11.400, 11.600): het saldo van een nieuwe correctie over een tijdvak is het
     nieuwe totaal min het **laatst gemelde** totaal, inclusief een eerdere correctie (+ 200). Zekerheid: `HOOG`
     (letterlijk in de bron). De app rekent zo (`correctieblokken` in `crates/boekhoud-app/src/salaris_verloning.rs`
     neemt het nieuwste ingediende correctieblok); getest in `tests_salaris_k5.rs` (F3). Geen codewijziging nodig.
  2. §2.2 (afwijkende regels voor de dga zonder werknemersverzekeringen, inkomenscode 17): de rubrieken *Verstrekte
     aanvulling op uitkering werknemersverzekering*, *Opgebouwde recht vakantiebijslag*, *Vakantiebijslag*, *Opbouw
     arbeidsvoorwaardenbedrag* en *Opname arbeidsvoorwaardenbedrag* mogen met 0 worden aangeleverd; *Code incidentele
     inkomstenvermindering* hoeft niet. Zekerheid: `HOOG`. De validatie geeft daarvoor geen bevinding; getest in
     `crates/boekhoud-loon/tests/aangifte_regels.rs` (F7). Geen codewijziging nodig.
  3. §2.4.2 (losse correctie): ook bij een incidentele aangifte op grond van de artiesten- en beroepssportersregeling en
     bij een halfjaar- of jaaraangever. Zekerheid: `HOOG` dat de bron die gevallen noemt. De app modelleert ze niet
     (F4, `REPORTED`, LAAG): zie `VOORTGANG.md`.
  4. F6: de weigertekst van de opslaglaag voor een ingediend tijdvak beweerde dat de termijn voorbij is, terwijl die laag
     de termijn niet toetst (de applicatielaag beslist). De tekst is aangepast; geen fiscale uitkomst veranderd.
  5. De bevindingen F1, F2, F5, F8 en F9 van deze controle staan niet in de opdracht waaruit dit besluit is geschreven en
     zijn hier niet ingevuld (G4). De regisseur vult ze aan met bron en zekerheid.
- **Zekerheid van het geheel:** `HOOG` voor de aangehaalde bronregels; de overige veldregels van de specificaties zijn
  hier niet doorgelopen en blijven `ONBEKEND` tot een volledige vergelijking.
- **Gevolg:** twee testuitbreidingen en een tekstwijziging; geen wijziging van een bedrag of rekenregel. Tests
  **niet uitgevoerd** (alleen `cargo check`).

### Aanvulling: overige bevindingen Gegevensspecificaties aangifte loonheffingen 2026 (02-12-2026)

Bron: Gegevensspecificaties aangifte loonheffingen 2026, versie 3.1, 1 juli 2026
(<https://download.belastingdienst.nl/belastingdienst/docs/gegevens_aangifte_loonheffingen_2026_lh9861t62fd.pdf>).
Aanvulling op de sectie hierboven (F3, F4, F6, F7):

| # | Regel in de bron | App | Zekerheid |
|---|---|---|---|
| F1 | Regel 2303: aanlevering blijft achterwege als het einde ten minste 4 maanden vóór de aanvang van het tijdvak ligt, al is gemeld en alle bedragen € 0 zijn | Zo gebouwd (`crates/boekhoud-loon/src/aangifte/validatie.rs`, rond 883–897) | HOOG |
| F2 | §5.8: een intrekking wordt niet verwerkt als één bericht voor dezelfde inkomstenverhouding ook een initiële regel heeft | Zo'n bericht wordt geweigerd (`aangifte/bericht.rs`, rond 490–497) | HOOG |
| F5 | §2.3: een aanvulling binnen de termijn is optioneel ("kan alleen als het aangiftesoftwarepakket het mogelijk maakt") | Niet gebouwd; alleen een nieuwe volledige aangifte. Toegestaan | HOOG |
| F8 | Geen code of indicator voor gebruikelijk of fictief loon; de DGA alleen via inkomenscode 17 | Gelijk (`crates/boekhoud-loon/src/dga.rs`) | MIDDEL (volledige tekst doorzocht) |
| F9 | LnTabBB, Bedrag(10,2), regel 0388 verplicht | Aanwezig in het bericht (`aangifte/bericht.rs`, rond 250 en 297) | HOOG |

### 0 verloonde uren bij fictief loon van de DGA (02-12-2026, SAL-EINDHEFFINGSLOON-2)

- **Vraag:** hoeveel verloonde uren meldt een verloning met alleen fictief loon (soort extra), ook in een correctie?
- **Bronnen:**
  - Belastingdienst, *Gegevensspecificaties aangifte loonheffingen 2026*, versie 3.1, p. 134–135
    (<https://download.belastingdienst.nl/belastingdienst/docs/gegevens_aangifte_loonheffingen_2026_lh9861t62fd.pdf>):
    het gegeven AantVerlU is verplicht (regel 0414); controle 1713: bij SrtIV 17 mogen uren worden aangeleverd en is
    0 toegestaan. Zekerheid: `HOOG` (letterlijk in de bron).
  - Belastingdienst, *Handboek Loonheffingen 2026*, uitgave oktober
    (<https://download.belastingdienst.nl/belastingdienst/docs/handboek-loonheffingen-lh0221t63fd.pdf>): §29.9 (verloonde
    uren: "elk uur waarvoor u loon betaalt"), §18.1.3 (fictief loon wordt niet werkelijk uitbetaald) en §5.1.7
    (loontijdvak jaar). Zekerheid: `HOOG`.
- **Besluit:** een verloning met fictief loon meldt 0 verloonde uren; in de correctiekaart is het urenveld dan een
  alleen-lezen regel "Verloonde uren: 0" met uitleg, en het vak fictief loon staat vooraf aan (de drie bevestigingen
  niet). Zekerheid van de conclusie: `MIDDEL` (afgeleid uit de combinatie van de regels hierboven; geen letterlijke zin).
- **App:** de rekenkern zette dit al op 0 (`maak_fictief_loon` in `crates/boekhoud-app/src/salaris_verloning.rs`); de
  webclient stuurt bij de correctie van zo'n verloning nu ook 0 uren mee (`apps/web/src/paginas/SalarisPaginas.tsx`,
  `CorrectieKaart`). Geen wijziging van een bedrag of rekenregel.

## NIEUW. Retouren en garantie: de retour neemt zelf geen fiscale beslissing (F20-07-FISC, onderzoek 28-11-2026)

**Vraag.** Raakt het retourregister (F20-07) of de pakbon (F20-05) een fiscale uitkomst: de btw-correctie bij een
teruggestuurde levering, de creditnota, of een voorziening voor garantieverplichtingen?

**Bronnen** (opgehaald op 28-11-2026).

- Belastingdienst, pagina *Uw klant accepteert de goederen niet* (zakelijk, btw, goederen naar andere EU-landen):
  https://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/btw/zakendoen_met_het_buitenland/goederen_en_diensten_naar_andere_eu_landen/export_van_specifieke_goederen_en_in_bijzondere_situaties/eigen_goederen_over_de_grens/klant_accepteert_de_goederen_niet/uw_klant_accepteert_de_goederen_niet
  Gelezen via de zoekresultaten, niet de volledige pagina; het **jaartal van de pagina is niet vastgesteld**.
  Strekking volgens het zoekresultaat: is de aangifte al gedaan en is er een creditfactuur uitgereikt, dan komt het
  negatieve bedrag in de opgaaf ICP en in rubriek 3b van de btw-aangifte van het tijdvak waarin de creditfactuur is
  uitgereikt.
- Wet op de omzetbelasting 1968, art. 29 (teruggaaf bij onder meer annulering, verbreking, ontbinding en
  prijsvermindering) op https://wetten.overheid.nl/BWBR0002629: **niet opgehaald** (de Wettenbank gaf een foutpagina).
  De tekst is in deze sessie dus niet gecontroleerd.

| Punt | Besluit | Zekerheid | Gevolg |
|---|---|---|---|
| Btw bij een retour | De retour rekent geen btw en boekt niets. De btw-correctie loopt uitsluitend via de bestaande creditnotaroute (KV-E4, `leg_creditnota_vast`), die het tarief van de oorspronkelijke factuurregel gebruikt en haar eigen controles heeft. F20-07 voegt geen rekenregel toe | **HOOG** dat de feature geen fiscale waarde bevat (code: `boekhoud_core::retour` kent geen bedrag); de btw-regels zelf zijn hier **niet opnieuw beoordeeld** | Geen wijziging in data of rekenkern |
| ICP en rubriek 3b bij een EU-retour | Niet gebouwd in deze feature; de creditnota valt in het tijdvak waarin zij wordt uitgereikt volgens de bestaande aangifteroute. De pagina van de Belastingdienst is alleen via een zoekresultaat gelezen | **MIDDEL** (afgeleid, jaartal onbekend) | Geen wijziging; bij een wijziging van de aangifteroute eerst de volledige pagina en het jaartal vaststellen |
| Garantievoorziening | **Niet gebouwd.** De app vormt geen voorziening voor garantieverplichtingen en stelt er geen voor. Of en wanneer een fiscale of commerciële voorziening mag worden gevormd, is niet onderzocht | **LAAG** (geen bron geraadpleegd): status `ONBEKEND` | Geen functie; een voorziening vraagt eerst eigen onderzoek en een besluit |
| Wettelijke garantie en herroeping | De app noemt en rekent geen wettelijke termijn (RETOUR-6). De schermtekst zegt alleen dat de wettelijke rechten van een koper eigen regels hebben; er staat geen artikel of termijn in de app. De twee vindplaatsen in `docs/RETOUREN-FO.md` §9 (BW Boek 7 Titel 1; BW Boek 6 Titel 5 afdeling 2B) zijn **niet** tegen wetten.overheid.nl gecontroleerd | **LAAG** voor de vindplaatsen (niet gecontroleerd) | Geen wettelijke waarde in code, data of UI |
| Pakbon als vervoersbewijs bij een intracommunautaire levering | Niet onderzocht (LEVER-OP3 blijft open); de pakbon doet er geen uitspraak over | **LAAG**: `ONBEKEND` | Geen functie |

De operator kan dit besluit overrulen; dan wordt dat hier vastgelegd. Dit is beoordeeld op onderzoek, niet door een
registeraccountant (`CLAUDE.md` §6.1).

## NIEUW. Peppol-categorie `O` (buiten de btw-heffing) in de sjabloonvalidatie (SJ-PEPPOL-O, 02-12-2026)

- **Vraag:** mag een documentsjabloon de UBL-btw-categorie `O` dragen, en met welke vrijstellingsreden?
- **Besluit:** `valideerSjabloon` (`packages/contracts/src/sjablonen.ts`, overname van PR #2101) aanvaardt categorie
  `O` alleen met vrijstellingsreden `VATEX-EU-O` of een redentekst, zonder btw-schema-id van de verkoper en zonder
  VIES-vermelding; elke andere VATEX-code wordt geweigerd. Geen sjabloon in `data/sjablonen/catalogus.json` gebruikt
  `O` op dit moment; de regel is alleen een controle, geen tarief of rubriek.
- **Bronnen:** Peppol BIS Billing 3.0, regels BR-O-02, BR-O-10 en BR-O-11
  (<https://docs.peppol.eu/poacc/billing/3.0/rules/ubl-tc434/BR-O-10/>, versie 3.0, geraadpleegd als regelnaam, niet in
  deze sessie opgehaald) en de CEF VATEX-codelijst (code `VATEX-EU-O`, "Not subject to VAT").
- **Zekerheid:** `MIDDEL` (regelnamen en code komen overeen met de bekende BIS-regels; de tekst is in deze sessie niet
  letterlijk nagelezen). Te bevestigen bij de volgende fiscale ronde.
