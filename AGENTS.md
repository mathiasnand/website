# AGENTS.md

Dette dokumentet gjelder hele MaNiAn Productions Website-repositoriet.

## Prosjekt og teknisk ramme

- Nettstedet er statisk og består av HTML, én felles CSS-fil (`css/style.css`), bilder i
  `images/` og en foreløpig tom `js/script.js`.
- Det finnes ingen byggepipeline, pakkebehandler, rammeverk eller testpakke. Sidene skal kunne
  åpnes direkte som statiske filer, så relative lenker og ressursstier må fungere fra hvert
  mappenivå.
- Norsk er hovedspråket: forsiden ligger i `0_main.html`, og undersidene ligger i `pages/`.
  Den engelske speilstrukturen ligger i `en/0_main.html` og `en/pages/`.
- Bevar filnavn og nummerering. Eksisterende interne lenker avhenger av dem.

## Visuell identitet

- Bevar den etablerte svarte og gylne profilen. Primær bakgrunn er svart/nesten svart, med gull
  rundt `#d4af37` og lysere gulltoner til aksenter. Bruk varme off-white-toner til lengre tekst
  når lesbarheten krever det.
- Uttrykket er filmatisk, elegant og arkitektonisk: mørke flater, diskrete gullinjer, romslig
  typografi og dør-/portalmetaforen på forsiden.
- Gjenbruk eksisterende CSS-klasser og mønstre før nye varianter lages. Ikke innfør en ny
  designretning eller et rammeverk uten uttrykkelig bestilling.
- Nye løsninger skal fungere på mobil og desktop, med synlig tastaturfokus, tilstrekkelig
  kontrast og støtte for redusert bevegelse når animasjon brukes.

## Tospråklig arbeid

- Behandle norsk og engelsk som ett innholdssett. Ved endringer på en side som har et språkpar,
  oppdater begge versjoner i samme oppgave.
- Oversett meningen naturlig; ikke endre prosjektnavn, verkstitler eller egennavn uten at en
  godkjent engelsk tittel finnes.
- Oppretthold korrekt `lang`-attributt, oversatt sidetittel, metabeskrivelse, overskrifter,
  navigasjon, lenketekst, `aria-label` og alternativ tekst.
- Språkvelgeren skal peke til tilsvarende side på det andre språket. Hvis oversettelsen ikke
  finnes, behold den eksisterende, tydelig deaktiverte løsningen; ikke lag en lenke til en side
  som mangler.
- Norsk har åtte bokdetaljsider (`pages/211_...` til `pages/218_...`) som foreløpig ikke har
  engelske speilsider. Dette er en kjent asymmetri, ikke en feil som skal skjules.

## Eksisterende sider

- Hovednivå på begge språk: forside, Om, Kontakt, Bøker, Kunst, Musikk, Spill, Film & TV og
  Universer.
- Om-seksjonen har egne sider for MaNiAn Productions og Mathias Andersen.
- Kunst har undersider for fotokunst og kunst/håndverk på begge språk. Den norske siden
  `pages/231_inmyhead.html` er eldre og har ikke engelsk speilside.
- Norsk bokseksjon har detaljsider for «Alt vann finner veien hjem», «Tidsvokteren», «Chimera»,
  «Skyggearv», «Haltepinken og Hinkepalten», «Uten avsender», «Kommunehuset» og «Skap».
- Flere verk, samlinger, universer, filmer og kontaktkanalen er uttrykkelig merket som under
  utvikling. Ikke presenter dem som lansert, utgitt eller tilgjengelige uten bekreftet grunnlag.

## Arbeidsmåte og kvalitetssikring

- Les berørte sider og `css/style.css` før endringer. Bevar brukerens ucommittede arbeid og
  unngå bred formatering eller omskriving utenfor oppgaven.
- Hold HTML semantisk: én tydelig hovedoverskrift, logisk overskriftshierarki, meningsfulle
  landemerker og beskrivende lenker.
- Dekorative bilder skal ha tom `alt`; innholdsbærende bilder skal ha kort, relevant
  alternativ tekst på riktig språk.
- Kontroller etter endring:
  1. interne lenker og relative bilde-/CSS-stier,
  2. norsk/engelsk språkpar og språkvelger,
  3. HTML-syntaks og konsollfeil,
  4. mobilvisning, tastaturnavigasjon og fokus,
  5. at ingen utilsiktede filer er endret.
- Ikke anta at tom `js/script.js` må brukes. Foretrekk HTML og CSS når funksjonen ikke krever
  JavaScript.

## Publisering

- Git-fjernlageret heter `origin`, men repositoriet inneholder per nå ingen dokumentert
  deploy-konfigurasjon, eget domene, CI-workflow eller verifisert produksjonsadresse.
- En commit eller push er derfor ikke det samme som en bekreftet publisering. Ikke hev at
  nettstedet er live uten å kontrollere den faktiske publiseringskanalen.
- Ikke push, opprett deploy eller endre publiseringsoppsett uten uttrykkelig beskjed.

## Sikkerhet og personvern

- Legg aldri API-nøkler, passord, tokens, private adresser eller andre hemmeligheter i HTML,
  JavaScript, Git eller bildemetadata. Alt klientinnhold må regnes som offentlig.
- Kontaktseksjonen har ingen aktiv kontaktkanal eller innsendingstjeneste. Ikke aktiver et
  skjema uten eksplisitt valg av mottaker/tjeneste, personverntekst, spamvern, validering på
  serversiden og sikker transport.
- Ikke stol på validering i nettleseren alene. Hvis en backend senere kobles til, skal den
  validere og begrense alle felt, beskytte mot spam/misbruk og ikke logge mer persondata enn
  nødvendig.
- Unngå tredjepartsskript, sporingspiksler, eksterne fonter og innebygd medieinnhold som
  standard. Slike avhengigheter krever vurdering av samtykke, personvern, integritet og
  innholdssikkerhet.
- Nye eksterne lenker som åpnes i ny fane skal bruke `rel="noopener noreferrer"`.
- Sett ikke inn uklarert tredjeparts-HTML eller dynamisk innhold med `innerHTML`. Bruk sikre
  DOM-metoder og tekstnoder dersom JavaScript blir nødvendig.
- Ved publisering bør verten konfigureres med HTTPS, Content Security Policy,
  `X-Content-Type-Options: nosniff`, en passende `Referrer-Policy` og restriktiv
  `Permissions-Policy`.
