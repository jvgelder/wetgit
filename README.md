# Nederlandse wetgeving als git-historie

> **Hobbyproject.** Deze repository is voorlopig een hobbyproject. Het laat zien hoe handig het is om
> wetten in git te hebben. Je ziet met één `git diff` wat er veranderd is. Met `git log` en `git blame`
> zoek je terug waarom een bepaling er staat, wie haar heeft ingediend en ondertekend, en hoe ze tot
> stand is gekomen. Dit is **geen officiële bron**: de authentieke teksten staan in het Staatsblad en op
> [wetten.overheid.nl](https://wetten.overheid.nl).

## Opbouw

- Eén map per wetboek, met één Markdown-bestand per artikel. De wettekst is letterlijk overgenomen
  (ook de oude spelling); alleen de Markdown-opmaak is toegevoegd.
- Elke wijzigingswet heeft een eigen branch, bijvoorbeeld `wet/stb-2017-82`. Op die branch staat het
  wetgevingstraject, met per stap een commit op de datum van dat stuk:
  1. **advies van de Raad van State en nader rapport** en **memorie van toelichting**: lege commits
     met een link naar het Kamerstuk (geen tekstwijziging);
  2. **wetsvoorstel ingediend** (Kamerstuk nr. 2), met de toelichting uit de memorie van toelichting;
  3. **nota's van wijziging** en **aangenomen amendementen**, met de uitslag per fractie;
  4. **aangenomen door de Tweede Kamer**, met de stemming per fractie;
  5. **aangenomen door de Eerste Kamer**, letterlijk uit de Handelingen en van eerstekamer.nl;
  6. **bekrachtigd**: lege commit op de datum van ondertekening, met de afkondiging ("Wij … Koning
     der Nederlanden …") en de ondertekenaars;
  7. **gepubliceerd in het Staatsblad**: lege commit op de datum van uitgifte, met het
     inwerkingtredingsbesluit.

  De branch wordt op de datum van inwerkingtreding in `main` gemerged. Het mergebericht noemt het
  inwerkingtredingsbesluit (volgens de wijzigingsadministratie van het BWB).
- Een tussenstap (voorstel, nota, amendement) wordt alleen per artikel vastgelegd als de keten van
  letterlijk geciteerde tekst uit de Kamerstukken precies uitkomt op de tekst in het Staatsblad.
  Lukt dat niet, dan staat het artikel in de commit van de stemming in de Tweede Kamer, met die
  vermelding.
- Voor wetten van vóór 1995 staan de Kamerstukken uit Staten-Generaal Digitaal als gedateerde, lege
  commits met link op de branch (advies Raad van State, koninklijke boodschap, voorstel, memorie van
  toelichting, verslagen, nota's, het gewijzigd voorstel in de Eerste Kamer). De tekst van die scans
  wordt niet overgenomen. De wettekst zelf staat in de commit van de bekrachtiging (of vaststelling),
  gevolgd door een lege publicatiecommit.
- **Author** is de indiener van het stuk: de bewindspersoon, of bij een initiatiefwet of amendement
  de Kamerleden. **Committer** is de bewindspersoon die de wet heeft ondertekend, of de Kamer bij
  stemmingen.
- Tags `BWBR…/JJJJ-MM-DD` zijn de officiële geconsolideerde versies.
- Branches `toekomstig/…` zijn aangenomen wetten die nog niet in werking zijn getreden.

```sh
git log --date=short --format='%ad %an / %cn: %s' -- burgerlijk-wetboek/boek-1/titel-14/afdeling-1/artikel-247.md
git log -p --word-diff -- grondwet/hoofdstuk-1/artikel-23.md
git checkout BWBR0001854/2012-01-01       # het Wetboek van Strafrecht zoals het gold op 1 januari 2012
git shortlog -sn main                     # wie heeft de meeste wijzigingen ingediend
```

## Wetboeken

Grondwet · Burgerlijk Wetboek Boek 1 t/m 8 en 10 (incl. 7A) · Wetboek van Strafrecht · Wetboek van
Strafvordering · Wetboek van Burgerlijke Rechtsvordering · Wetboek van Koophandel · Algemene wet
bestuursrecht.

## Gebruikte bronnen

| Bron | Gebruikt voor | Link |
|---|---|---|
| Basiswettenbestand (BWB), KOOP | geconsolideerde teksten per versie (vanaf 2002), wijzigingsadministratie per artikel (WTI) | [repository.officiele-overheidspublicaties.nl/bwb](https://repository.officiele-overheidspublicaties.nl/bwb/), [wetten.overheid.nl](https://wetten.overheid.nl) |
| SRU-zoekservice overheid.nl | catalogus van regelingen | [zoekservice.overheid.nl](https://zoekservice.overheid.nl/sru/Search) |
| Staatsblad (officiële bekendmakingen) | afkondiging, ondertekening, wijzigingsopdrachten (XML vanaf 1995, gescande PDF ca. 1958–1995) | [zoek.officielebekendmakingen.nl](https://zoek.officielebekendmakingen.nl) |
| Kamerstukken (officiële bekendmakingen) | voorstel van wet, nota's van wijziging, amendementen, memorie van toelichting | [zoek.officielebekendmakingen.nl](https://zoek.officielebekendmakingen.nl) |
| Tweede Kamer open data | indieners en stemmingen per fractie | [opendata.tweedekamer.nl](https://opendata.tweedekamer.nl) |
| Handelingen Tweede en Eerste Kamer (officiële bekendmakingen) | besluit van de Eerste Kamer, letterlijk | [zoek.officielebekendmakingen.nl](https://zoek.officielebekendmakingen.nl) |
| Eerste Kamer | stand van zaken en stemming per fractie in de Eerste Kamer | [eerstekamer.nl](https://www.eerstekamer.nl) |
| OpenTK (Bert Hubert) | links naar de parlementaire behandeling | [berthub.eu/tkconv](https://berthub.eu/tkconv/) |
| Staten-Generaal Digitaal (via repository.overheid.nl) | Kamerstukken vóór 1995: datum, soort en link | [zoek.officielebekendmakingen.nl/uitgebreidzoeken/historisch](https://zoek.officielebekendmakingen.nl/uitgebreidzoeken/historisch) |
| Staatsblad 1969, 257 en wijzigingen 1970–1994 (scans) | oudere versies van Boek 1, alleen als twee onafhankelijke OCR-lezingen (tekstlaag van KOOP en Tesseract) letterlijk gelijk zijn én de keten exact uitkomt op de officiële digitale tekst | [stb-1969-257](https://zoek.officielebekendmakingen.nl/stb-1969-257.pdf) |
| Staatsblad 1983, 70 (scan) | controle van de Grondwet van 1983 (OCR alleen ter bevestiging, nooit als wettekst) | [stb-1983-70](https://zoek.officielebekendmakingen.nl/stb-1983-70.pdf) |

De teksten zijn open data (CC0). De code van de pipeline is apart beschikbaar.

## Bekende beperkingen

- Versies die vóór 2002 al vervangen waren, zijn alleen opgenomen waar ze uit het Staatsblad te
  reconstrueren waren (vanaf 1995). Gescande teksten (OCR) worden alleen gebruikt als ze exact te
  controleren zijn: twee onafhankelijke OCR-lezingen zijn letterlijk gelijk, en de latere wijzigingen
  komen daarmee letter voor letter uit op de officiële digitale tekst. Dat geldt nu voor zes artikelen
  van Boek 1 (versie 1970). Tekst die later in zijn geheel is vervangen, is daarbij alleen door de
  twee OCR-lezingen bevestigd; dat staat in het commitbericht.
- De Handelingen vóór 1995 en de stemmingen in die tijd zijn nog niet opgenomen.
- Bij oude artikelen is de datum de inwerkingtreding die het Basiswettenbestand opgeeft. Dat de
  tekst sindsdien ongewijzigd is, volgt uit die metadata. Het BWB gebruikt soms een plaatshouder als
  bron (bijv. `Stb.1753-XXX` in het Wetboek van Koophandel); die wordt niet als Staatsblad getoond.
- git kan geen datums vóór 1970 opslaan. Oudere datums staan in het commitbericht.
- Bij een deel van de oude commits is de minister nog onbekend.

## ⚠️ Waarschuwing

Deze repository wordt nog regelmatig volledig opnieuw opgebouwd en **met force push overschreven**.
Commit-id's zijn daarom **nog niet stabiel**. Verwijs voorlopig naar tags of bestandsnamen, niet naar
commit-id's.
