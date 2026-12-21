# Status: AET prisliste

Fælles for AET (Brian) og Unique Travel (Ricko). Opdateres af den, der ændrer noget.

## Nu

- Preview med de nye skærme: https://harryboysen.github.io/aet-pricelist-app/preview/ (Brians egen index.html er urørt).
- Unique Travel: forside, hotelliste, hotelkort, prisberegner og redigeringsside er bygget og ligger i preview. Næste skridt er at teste "Gem" på redigeringssiden, når AET har givet skriveadgang.
- AET: import af de sidste ca. 508 hoteller med reglerne fra piloten.

## Sådan arbejder vi

- Preview er testmiljøet. Unique Travel sender ændringer til preview som pull requests, tjekket mod designet.
- Brians egen app (index.html i roden) er produktion. Den ændres kun, når Ricko og Brian har godkendt det.
- Designet ligger i Claude Design: "AET prisliste med hotelprofil (forslag)". Tegningen "Hotel list" er grundlaget for hotellisten og hotelkortet.

## Arbejdsdeling

- AET: database, import, priser, tilbud, regler og kontrakter.
- Unique Travel: skærmene (forside, hotelliste, hotelkort, prisberegner, redigeringsside) og hotelprofilerne (status, rækkefølge, vurdering, "Suitable for", inspektion).

## Venter på AET

1. Skriveadgang for Unique Travel til profilfelterne i `hotels` (status, sort_order, area, suitable_for, assessment, not_suitable_for, check_before_quote, guide_url, website, booking_url, tripadvisor_url, last_inspected_by, last_inspected_on, inspection_basis, stars_ours) og til `score` og `checked_on` i `hotel_scores`. Priser, kontrakter og regler forbliver AET's.
2. Bekræft værdien for "Do not use" i `hotels.status` (redigeringssiden gemmer `do_not_use`).
3. 143 af de 191 udfyldte `assessment`-felter indeholder tekst importeret fra prisarkene (børnepolitik, belægning osv.). Den hører hjemme i regler eller værelser. Når den er flyttet, skriver Unique Travel sine egne korte vurderinger.

## Færdigt

- 21. dec (Unique Travel): redigeringsside, hotelkort efter tegningen "Hotel list" og ny forside med lande lagt i preview. Søgning viser "AET search" og antal hits på tværs af lande.
- 20. dec (AET): preview online, rækkefølge udfyldt for alle 86 destinationer, Claude-appen installeret, Rickos adgangskode nulstillet.
- 17. dec: første version af hotelliste og hotelkort, forside med lande, prisberegner, kun godkendte kontrakter vises.
