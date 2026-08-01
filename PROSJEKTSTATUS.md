# Prosjektstatus – MaNiAn Productions Website

**Sist kartlagt:** 29. juli 2026  
**Gren:** `main`

## Kort status

MaNiAn Productions Website er et statisk portefølje- og presentasjonsnettsted under aktiv
utvikling. Den nye retningen er tydelig etablert: et tospråklig norsk/engelsk nettsted med
svart-og-gull-identitet, filmatisk uttrykk og seks kreative innganger – bøker, film og TV,
musikk, spill, kunst og universer.

Arbeidskopien inneholder omfattende ucommittede endringer og nye filer. Den engelske strukturen
og flere nyere norske sider er ennå ikke sporet i siste commit. Statusen nedenfor beskriver
arbeidskopien, ikke bare siste Git-commit.

## Teknisk status

- Ren HTML og CSS uten rammeverk eller byggetrinn.
- Felles stilark: `css/style.css`.
- `js/script.js` finnes, men er tom; nettstedet er i praksis uten JavaScript.
- Bilder og omslag ligger lokalt i `images/`.
- Ingen automatiserte tester, HTML-validering eller lenkekontroll er konfigurert.
- Ingen dokumentert CI/CD, hostingkonfigurasjon, `CNAME` eller produksjons-URL finnes i
  repositoriet.
- Git har et GitHub-fjernlager (`origin`), men dette dokumenterer ikke i seg selv at siste
  arbeidskopi er publisert.

## Sideoversikt

| Område | Norsk | Engelsk | Status |
|---|---:|---:|---|
| Forside | Ja | Ja | Ny portal-/dørretning etablert |
| Om | Ja | Ja | Inkluderer MaNiAn- og skaperprofil |
| Kontakt | Ja | Ja | Presentasjon klar; kanal ikke aktivert |
| Bøker | Ja | Ja | Oversikt finnes; innhold og omslag er delvis under utvikling |
| Bokdetaljer | 8 | 0 | Kun norsk; engelsk er tydelig markert som kommende |
| Kunst | Ja | Ja | Oversikt og to undersider finnes på begge språk |
| Musikk | Ja | Ja | Prosjekter finnes; flere spornavn er plassholdere |
| Spill | Ja | Ja | Introduksjon/utviklingsside |
| Film & TV | Ja | Ja | Prosjekter er merket «under utvikling» |
| Universer | Ja | Ja | To universinnganger; selvstendige nettsteder er under utvikling |
| «In My Head» | Ja | Nei | Eldre, enkel norsk side uten språkpar |

## Innhold og design

- Profilen bruker svart/nesten svart bakgrunn, gull som hovedaksent og varme lyse teksttoner.
- Forsiden presenterer nettstedet som offisiell hjemmeside, profesjonell presentasjon og
  skaperportefølje.
- Dør-/portaldesignet binder de seks fagområdene sammen.
- Felles header, språkvelger og footer er etablert på de nyere sidene.
- CSS-filen inneholder både eldre og nyere stilgenerasjoner. Den fungerer som ett samlet
  stilark, men har teknisk gjeld i form av stort omfang og overlappende regler.
- Flere store PNG-filer øker sidevekten; bildeoptimalisering er et naturlig arbeid før
  produksjonslansering.

## Publiseringsstatus

Publisering kan ikke bekreftes ut fra prosjektfilene. Det finnes et GitHub-fjernlager, men ingen
lokal workflow eller hostingfil som viser hva som blir deployet, til hvilket domene eller fra
hvilken gren. I tillegg ligger vesentlige endringer kun i arbeidskopien.

Nåværende status bør derfor omtales som **under utvikling / ikke produksjonsverifisert**.
Før en lansering må faktisk hosting, produksjonsadresse, deploykilde og innholdet som ligger live
bekreftes eksplisitt.

## Kjente åpne punkter

1. Avklare og dokumentere hosting, domene og deployprosess.
2. Ferdigstille eller bevisst avgrense engelsk dekning for bokdetaljer og «In My Head».
3. Erstatte plassholdere og kontrollere alle prosjektstatuser, titler, omslag og
   tilgjengelighetsopplysninger før lansering.
4. Velge en sikker og personvernmessig forsvarlig kontaktkanal; dagens side lover ingen aktiv
   innsending.
5. Kontrollere alle interne lenker og språkbytter etter at sidestrukturen er låst.
6. Validere HTML, teste tastatur og skjermleser, og kontrollere mobilvisning i vanlige
   nettlesere.
7. Optimalisere store bilder og velge moderne formater der kvaliteten kan bevares.
8. Rydde CSS gradvis uten å endre uttrykket eller introdusere regresjoner.
9. Legge inn nødvendige sikkerhetsoverskrifter hos valgt vert og vurdere en streng Content
   Security Policy.
10. Avklare personvern, eventuell analyse og samtykkebehov før tredjepartstjenester tas i bruk.

## Lanseringskriterier

Nettstedet kan regnes som lanseringsklart når:

- produksjons-URL og deploy fra riktig gren er verifisert;
- norsk og engelsk navigasjon er gjennomgått side for side;
- manglende oversettelser har enten fått innhold eller en bevisst, tydelig deaktivert løsning;
- alle offentlige påstander om verk og publiseringsstatus er godkjent;
- kontaktløsningen er sikker, testet og ledsaget av nødvendig personverninformasjon;
- bilder er optimalisert og rettigheter/kreditering er avklart;
- tilgjengelighet, responsivitet, lenker og HTML er kontrollert;
- HTTPS og anbefalte sikkerhetsoverskrifter er aktive;
- arbeidskopien er ryddig, gjennomgått og versjonert før deploy.

