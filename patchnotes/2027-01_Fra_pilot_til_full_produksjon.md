# Patch Notes 2027-01-xx: Fra pilot til full produksjon

Vi avslutter pilotperioden og går over i full produksjon. I den forbindelse gjør vi noen endringer i KUHR Krav API-et som kan påvirke konsumentene av API-et.

Endringene vil ikke være bakoverkompatible. Berørte konsumenter må derfor oppdatere sine løsninger slik at de i en overgangsperiode håndterer:

- Både `Number` og `String` for `praksisId`.
- Både `kontrollNr` og `kode` som feltnavn for tilbakemeldinger.

For å sikre en kontrollert overgang gjennomføres utrullingen i følgende rekkefølge:

1. KUHR Krav API-et oppdateres med endringene i testmiljøet.
2. Berørte konsumenter tilpasser, tester og produksjonssetter nødvendige endringer i sine løsninger.
3. Når alle konsumenter har bekreftet at de er klare, oppdateres KUHR Krav API-et i produksjonsmiljøet.

Endringene planlegges innført i testmiljøet i desember og i produksjonsmiljøet i januar.

Med denne fremgangsmåten forventer vi at endringene kan gjennomføres uten behov for synkronisert produksjonssetting eller API-versjonering.

## Endepunkt: Hent status innsendte behandlerkravmeldinger

Det innføres et nytt felt, `type`, på merknader for å skille mellom to typer merknader:

- `F` – Feilmelding, årsaken til en avvisning
- `N` – Notis, som er informasjon som ikke direkte påvirker kontrollen eller utbetalingen, men som kan være nyttig å vite om.

Feltet legges til på følgende steder:

- `innsending.regninger.merknader.type`
- `innsending.merknader.type`
- `vedtak.merknader.type`

## Endepunkt: Hent registrerte praksiser

Feltet `praksisId` er dokumentert som `String`, men er i dagens implementasjon representert som `Number`.

Implementasjonen endres til `String` slik at den samsvarer med dokumentasjonen.

## Endepunkt: Send inn behandlerkrav

I dokumentasjonen heter feltet for tilbakemelding `kode`, mens det i dagens implementasjon heter `kontrollNr`.

Implementasjonen endres slik at feltet heter `kode`, i samsvar med dokumentasjonen.