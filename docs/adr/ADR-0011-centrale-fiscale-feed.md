# ADR-0011 — Centrale fiscale feed: een PHP-script op de webhosting, ondertekend bestand voor de app

**Vervallen als ADR (besluit operator 18-10-2026, F169).** Geldende keuzes: CLAUDE.md §0.4 en TECHNIEK-ONTWERP.md; open punten: docs/BACKEND-TAKEN.md. Dit bestand is achtergrond.

**Status:** Geaccepteerd
**Datum:** 16-10-2026
**Betrokken:** kernteam, operator

## Context

De bronwachter (`crates/boekhoud-bronwacht`) raadpleegt officiële bronnen (BWB, OEP/KOOP, de
Belastingdienst-RSS, TEDB) en levert signalen die een mens tot een tariefvoorstel maakt
(`wijziging.rs`). Draait die controle in **elke installatie**, dan:

- belast elke installatie de overheidsbronnen;
- ziet elke bron het IP-adres van elke gebruiker;
- doet elke installatie hetzelfde werk, met dezelfde valkuilen (`docs/BRONNEN-FISCALE-WIJZIGINGEN.md` §A).

De operator stelt voor (16-10-2026): **één webscript** dat alle bronnen controleert op nieuwe
tarieven, wetten, richtlijnen en dergelijke, het resultaat opslaat in een bestand dat **niet te
manipuleren** is, en de software laat alleen dat bestand controleren. Voorkeur: **PHP**, omdat dat
op vrijwel elke webhosting beschikbaar is. Laravel is daarvoor te zwaar. Hosting: mijn.host
(DirectAdmin, CloudLinux PHP Selector; PHP-versie en extensies per domein te kiezen, cron
beschikbaar — bron: <https://mijn.host/kb/webhosting/hoe-kies-ik-de-juiste-php-versie>,
geraadpleegd 16-10-2026).

## Besluit

### 1. Een PHP-script zonder framework

Een los PHP-script (PHP 8.1 of hoger) dat via **cron** draait, de bronnen uit
`docs/BRONNEN-FISCALE-WIJZIGINGEN.md` §D raadpleegt met dezelfde regels als de bronwachter
(BWB-manifest-hash, OEP-SRU, RSS, optioneel TEDB) en één feedbestand publiceert. Geen database,
geen runtime-afhankelijkheden van Composer. Testen met PHPUnit is toegestaan, **alleen voor dit
onderdeel**.

### 2. Ondertekenen, niet versleutelen

De gegevens zijn openbaar; versleuteling verbergt niets wezenlijks, en een sleutel om te
ontsleutelen zou in elke installatie staan en daaruit te halen zijn. Wat de app moet weten is
**dat het bestand van ons komt en niet is gewijzigd**. Daarom:

- het feedbestand wordt ondertekend met **Ed25519** (`sodium_crypto_sign_detached`; ontbreekt de
  extensie `sodium`, dan de pure-PHP-implementatie `paragonie/sodium_compat`, meegeleverd);
- de app bevat alleen de **publieke sleutel** en weigert een bestand met een ongeldige handtekening;
- de feed draagt een **oplopend volgnummer** en een aanmaakdatum; de app weigert een bestand dat
  ouder is dan het laatst geaccepteerde (geen terugrol naar oude gegevens) en meldt een feed die
  te lang niet is vernieuwd.

### 3. Eén sleutel op de hosting (besluit operator)

De operator koos voor **één ondertekeningssleutel op de webhosting**, in plaats van een tweede,
offline sleutel voor tariefgegevens. Gevolg en maatregel:

| Risico | Maatregel |
|---|---|
| Wie de hosting overneemt, kan een vals bestand ondertekenen | De app voert **nooit** iets automatisch door: elk signaal is een concept dat een mens aanvult en goedkeurt (ADR-0010 §6, `wijziging.rs`). De bron (vindplaats) staat bij elk signaal, zodat de gebruiker het kan nagaan |
| Sleutel uitgelekt | De privésleutel staat buiten de webroot met minimale rechten; sleutelrotatie via een nieuwe publieke sleutel in een app-update (ADR-0010) |

### 4. De app

De app haalt de feed op (bijv. dagelijks, en bij het opstarten), controleert de handtekening, het
volgnummer en de leeftijd, en verwerkt de signalen zoals de bronwachter ze nu levert. De
bronwachter blijft bestaan als **terugval** voor wie de feed niet wil of kan gebruiken, en als
referentie-implementatie om de PHP-versie tegen te testen.

## Gevolgen

**Positief**
- Eén plek raadpleegt de bronnen; minder belasting en geen gebruikers-IP's bij de overheid.
- Draait op gewone webhosting zonder extra dienst.
- Manipulatie van het bestand is aantoonbaar.

**Negatief**
- Tweede implementatie van de bronlogica (PHP naast Rust); de tests moeten beide gelijk houden.
- Een overgenomen hosting kan valse signalen ondertekenen (zie §3).
- PHP komt in de repository; alleen voor dit onderdeel.

## Alternatieven

| Alternatief | Waarom niet |
|---|---|
| Bestand versleutelen | Beschermt niet tegen manipulatie en de sleutel staat in elke installatie |
| Twee sleutels (host + offline) | Veiliger, maar de operator koos voor eenvoud (§3) |
| Laravel | Te zwaar voor één cron-script |
| De Rust-bronwachter op een server | Vraagt een eigen server of VPS; gewone webhosting draait doorgaans geen eigen binaries |

## Gerelateerd

ADR-0010 · `crates/boekhoud-bronwacht` · `docs/BRONNEN-FISCALE-WIJZIGINGEN.md` · `crates/boekhoud-core/src/wijziging.rs`
