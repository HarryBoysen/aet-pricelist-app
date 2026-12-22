# Status: AET prisliste

Fælles for AET (Brian) og Unique Travel (Ricko). Opdateres af den, der ændrer noget.

## Nu

- Preview med de nye skærme: https://harryboysen.github.io/aet-pricelist-app/preview/ (Brians egen index.html er urørt).
- Go live ligger klar som pull request 9 (preview bliver appen, den gamle flytter til /old/). Brian gennemgår alle hoteller og tester preview i juledagene. Derefter går vi live. Ændres preview inden, opdaterer Unique Travel pull request 9, før den merges.
- Alle 518 hoteller har en kort faktabeskrivelse i vurderingsfeltet (22. dec), som Unique Travel retter til løbende. "Gem" på redigeringssiden virker.
- Efter go-live: kontraktlæser hos AET (kontrakt ind, Claude laver udkast, automatisk tjek, Brian godkender). Unique Travel må se netpriserne og stikprøvetjekker de første kontrakter.
- Sikkerhedstjek: prompt sendt til Brian 22. dec. Afventer rapport.

## Sådan arbejder vi

- Preview er testmiljøet. Både Unique Travel og AET sender ændringer til preview som pull requests, tjekket mod designet.
- AET's Claude henter altid den nyeste version, før der rettes.
- Brians egen app (index.html i roden) er produktion. Den ændres kun, når Ricko og Brian har godkendt det.
- Designet ligger i Claude Design: "AET prisliste med hotelprofil (forslag)". Tegningen "Hotel list" er grundlaget for hotellisten og hotelkortet.

## Arbejdsdeling

- AET: database, import, priser, tilbud, regler og kontrakter.
- Unique Travel: skærmene (forside, hotelliste, hotelkort, prisberegner, redigeringsside) og hotelprofilerne (status, rækkefølge, vurdering, "Suitable for", inspektion).

## Venter på AET

1. Brian gennemgår alle hoteller og retter fejl. Antal personer og breakfast er delvist sat ud fra standardregler.
2. Flytte børnepriser, der kun står som tekst, ind som rigtige børnepriser.

## Venter på Unique Travel

1. Test "Gem" på redigeringssiden. Skriveadgang til profilfelter og scores er sat op.

## Færdigt

- 22. dec (Unique Travel): forsiden har fået en globus med AET's lande, flag og stjernehimmel. Klik på et land eller flag åbner landet. Kort fra Natural Earth (world-atlas), flag fra flag-icons.

- 22. dec (AET): Unique Travel har skriveadgang til profilfelter og scores (priser, kontrakter og regler er stadig kun AET). "Do not use" = `do_not_use`.
- 22. dec (AET): vurderingsfeltet er tømt. Teksten fra prisarkene ligger nu i Child Policy, Good to know og værelser.
- 22. dec (AET): 2027-priser for 12 hoteller i Vietnam, VND rettet til USD, max occupancy og breakfast udfyldt, familie- og større værelser med ens pris vises "Per room".
- 22. dec (AET): preview viser noter, tillæg og gala dinners i Good to know, opredningspris pr. periode, værelsesnoter og børnepris = voksen opredning, når børnepris mangler.
- 21. dec (Unique Travel): redigeringsside, hotelkort efter tegningen "Hotel list" og ny forside med lande lagt i preview. Søgning viser "AET search" og antal hits på tværs af lande.
- 20. dec (AET): preview online, rækkefølge udfyldt for alle 86 destinationer, Claude-appen installeret, Rickos adgangskode nulstillet.
- 17. dec: første version af hotelliste og hotelkort, forside med lande, prisberegner, kun godkendte kontrakter vises.
