## 2026-12-15

2027-01_Fra_pilot_til_full_produksjon.md
- Lagt til patch note

behandlerkravmelding_json.md
- La til datoformat for utstedelsedato for EEA dokumentasjon

endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Nytt felt for merknader.type for å skille mellom feilmelding og notis
- Oppdatert eksempler


## 2026-10-07

README.md
- Fjernet varsel om at APIet ikke er klart for allmenn bruk

tesdata.md
- Endret URLen til SyntPop

## 2026-09-23
readme.md
- Endret beskrivelse av bruken av HelseID og Maskinporten for virsomheter. Understøtter nå både HelseID og Maskinporten med delegering for virksomheter, men HelseID er anbefalt.

testdata.md
- Eksempel på full request for test token tjenesten

endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Lagt til meldingsstatus ferdig_behandlet i statusoversikten, erstatter sendt_til_behandling. Dette er kun en dokumentasjonsendring, det er ingen endring i APIet. Status var alltid ferdig_behandlet for alle meldinger i systemet.
- Oppdatert eksempler med riktig status ferdig_behandlet


## 2026-06-02
behandlerkravmelding_json.md
- Oppdatert beskrivelsen av felter for EEA dokumentasjon


## 2026-05-28
testdata.md
- Lagt krav om registrering av organisasjon i testdatasettet til Tenor eller det 'ekte' Enhetsregisteret for å kunne bruke den i testmiljøet

endepunkt_send_inn_behandlerkravmelding.md
- Lagt til at det gis HTTP 200 på duplikate meldinger
- Rettet feil navn i dokumentasjonen på felt for tilbakemeldinger i responsen, fra feilmeldinger til tilbakemelding
- Lagt til ekempel på duplikat melding

endpunkt_hent_registrerte_praksiser.md
- Lagt til forklaring av at det må gjøres et valg av praksis fra en liste



## 2026-04-24
Fjernet endepunkt_hent_pasientensoppmoter.md, det er ikke relevant for andre enn Pasientreiser og det er ikke en del av krav-APIet

## 2026-04-23
behandlerkravmelding_json.md
- Lagt til flere felter fra NPR meldingen

testdata.md
- Lagt til informasjon om autentisering i testmiljøet

## 2026-03-18
README.md
- Lagt til base URL for produksjon

## 2026-03-12
behandlerkravmelding_json.md
- Lag til felt eea.utstedelsesdato
- Endret stor bokstav på felter først for eea
- Fjernet eea fra felt navn

README.md
- Lagt til at det støttes bruk av HelseID for virksomheter også


## 2026-02-24
endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Tydeliggjort at det kan være flere innslag for kontroll og utbetaling når det er en rebehandling

behandlerkravmelding_json.md
- Endret oppsett av dokumentasjonen
- Lagt inn NPR meldingen i BKM

## 2026-02-11
endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Lagt til beskrivelse av rebehandlingsprosessen i KUHR
- Nytt felt rebehandling, brukes når en melding har blitt behandlet flere ganger i KUHR
- Hente detaljer for ett krav nå returner et objekt med en liste av meldinger

normal_arbeidsflyt_eksempel.md
- Oppdatert eksempler med lister for behandlerkravmeldinger


## 2026-02-09
endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Query parametere fomMottattdato og tomMottattdato på henting av oversikt

normal_arbeidsflyt_eksempel.md
- Rettet opp i path feil
- Lagt til query parameter bruk

## 2026-02-06
README.md
- Lagt til at krav fra andre kanaler er tilgjengelig i APIet

endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Ny kontrollstatus=kontrolleres_manuelt
- Bedre beskrivelse av stegene i prosessen
- behandles, godkjent eller avvist som status på en regning
- Oppdatert JSON eksempel

normal_arbeidsflyt_eksempel.md
- Nytt eksempel på bruk av APIet


## 2026-02-02
README.md
- Ny path /kuhr/krav/v1/jwk til JWK endekpunktet

jwe_ende_til_ende_kryptering.md
- Ny path /kuhr/krav/v1/jwk til JWK endekpunktet

## 2026-01-27
README.md
- Lagt til bruk av delegering for Maskinporten


## 2026-01-08
behandlerkravmelding_json.md
- Fjernet mapping til felt Behandling.RelatertBehandler.TypeId i BKM XML

jwe_ende_til_ende_kryptering.md
- Fjernet ekstra /jwk på URL

## 2025-12-01
README.md
- Tydeligjort at det kreves sluttbrukerpålogging med HelseID

behandlerkravmelding_json
- Endret format på behandlerkrav.regninger.tidspunkt til YYYY-MM-DDTHH:mm:ss±hh:mm



## 2025-11-25
Lagt til testdata.md

## 2025-11-24
endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Fjernet innsendingId fra innsendingen i JSON eksempel
- Lagt til vedtakId og innsendinId i JSON eksempel

README.md
- Lagt til HelseID miljø for DEV

## 2025-11-13
endepunkt_send_inn_behandlerkravmelding.md
- Lagt til at det gis HTTP 400 på feil i melding

endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Ny meldingsstatus klar_til_behandling


## 2025-10-31
endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Fjernet listen over innsendinger på vedtak
- Fjernet felt utbetalingId


## 2025-10-29
README.md
- Endret scope for JWK endepunktet fra nav:kuhr/jwk til nav:kuhr/krav


## 2025-10-28
endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Fjernet felt oppdaterttidspunkt
- Oppdatert responsen for detaljer om et krav til å ha feltene fra innsending på samme sted som i oversikten
- Lagt til HelseID scope hdir:kuhr-krav-api/krav

README.md
- Lagt til HelseID scope hdir:kuhr-krav-api/krav i oversikten

endepunkt_hent_registrerte_praksiser.md
- Lagt til HelseID scope hdir:kuhr-krav-api/krav 

endepunkt_send_inn_behandlerkravmelding.md
- Lagt til HelseID scope hdir:kuhr-krav-api/krav


## 2025-10-23
endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Endret fra HTTP 200 til 400 Bad Request på feilmeldingrespons

## 2025-10-21 
endepunkt_hent_status_innsendte_behandlerkravmeldinger.md
- Endret path /kuhr/krav/v1/data/behandlerkrav til /kuhr/krav/v1/data/behandlerkravmelding

endepunkt_send_inn_behandlerkravmelding.md
- Endret feilkode fra MANGLER_BEHANDLERKRAVMELDING til MANGLER_BEHANDLERKRAV
- Oppdatert eksempel på feil_i_melding

README.md
- Endret path /kuhr/krav/v1/data/behandlerkrav til /kuhr/krav/v1/data/behandlerkravmelding
- Endret path /kuhr/jwk/jwk til /kuhr/jwk  
- Lagt til scope for HelseID hdir:kuhr-krav-api/krav