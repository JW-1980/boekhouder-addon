# Functioneel ontwerp — erfbelasting en schenkbelasting (indicatie)

**Status:** `ONTWERP`; rekenkern 2026 gebouwd (`crates/boekhoud-core/src/erf_schenk.rs`, 11 tests); niet aangesloten op app of scherm
**Datum:** 09-11-2026 · **Besluit:** PART-13 · **Hoofdbron:** Belastingdienst (PART-9)

## 1. Doel

Een particulier ziet vooraf hoeveel erf- of schenkbelasting een erfenis of schenking kost, en hoeveel
belastingvrij kan worden geschonken. De app doet geen aangifte (I7); de aangifte gaat via Mijn
Belastingdienst (route later via ODB, zie Q-P6).

## 2. Rekenregels 2026 (bron: belastingdienst.nl, gelezen 09-11-2026)

1. **Vrijstelling eerst.** Partner € 828.035; kind, pleegkind, stiefkind en kleinkind € 26.230; kind met
   een beperking € 78.671; ouder € 62.110 (**beide ouders samen één keer**, als één persoon gerekend);
   achterkleinkind en andere erfgenaam € 2.769.
2. **Dan het tarief per tariefgroep** over het restant: tot € 158.669 laag, daarboven hoog. Groep 1
   (partner, kinderen) 10%/20%; groep 1a (kleinkinderen en verder) 18%/36%; groep 2 (overige, zoals
   broer, zus en **ouders**) 30%/40%.
3. **Afronding:** het eindbedrag naar beneden op hele euro's (rekenvoorbeeld nicht: € 63.025,60 → € 63.025).
4. **Schenken (per schenker, per ontvanger, per kalenderjaar):** ouder → kind € 6.908; eenmalig verhoogd
   (kind 18–40) € 33.129 vrij of € 69.009 voor een dure studie (≥ € 20.000 per jaar, notariële akte,
   besteding vóór 2029); ieder ander € 2.769. Zelfde tarieven als de erfbelasting.

Bewijs: de rekenvoorbeelden uit de *Toelichting erfbelasting 2026* (kind € 40.000 → € 1.377; nicht
€ 200.000 → € 63.025) zijn tests.

## 3. 2027

De Belastingdienst heeft de bedragen voor 2027 op 09-11-2026 nog **niet** gepubliceerd. Secundaire bronnen
noemen schijfgrens € 162.795, partner € 849.564, kind € 26.912, ouders € 63.725, schenking kind € 7.088,
eenmalig € 33.991. Die staan in `data/belasting/erf-schenk-parameters.csv` als `te-valideren` en worden
**niet** gebruikt voor een berekening tot de Belastingdienst ze publiceert.

## 4. Niet in deze indicatie

Verlaging van de partnervrijstelling door nabestaandenpensioen (min. € 213.915), vruchtgebruik en blote
eigendom, bedrijfsopvolgingsregeling (max. € 1.543.500), samentelling van schenkingen binnen 180 dagen,
schenkingen tussen partners, de beoordeling van de voorwaarden voor de eenmalige vrijstelling.

## 5. Uitleg in gewone taal

Elk resultaat toont de stappen: "Uw vrijstelling is …", "Over … betaalt u … %", "Te betalen …", met een
link naar de Belastingdienst-pagina van het jaar.
