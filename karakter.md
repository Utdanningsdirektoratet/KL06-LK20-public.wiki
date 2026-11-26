> Denne siden er en del av [[Ordliste]]

## Definisjon | Definition
- @nob: "karakter": _enkeltuttrykk innenfor et vurderingsuttrykk som kan føres i dokumentasjon av opplæringen_
- @eng: "grade": _individual expression within an expression of assessment that can be entered in the documentation of education_


**Merknad:** Kilde: opplæringsforskrifta § 9-3 («Det skal brukast heile talkarakterar på ein skala frå 1 til 6», der 6 er «framifrå kompetanse» og 1 «svært låg kompetanse»; læreplanen kan i stedet fastsette «bestått»/«ikkje bestått» eller «deltatt»/«ikkje deltatt»). Eksempler på instanser: tallkarakterene 1–6, bestått, bestått meget godt, godkjent, fritatt, ikke vurderingsgrunnlag. Typen brukes av andre systemer, som autoritetsregisteret, og ikke av Grep selv. Vurderingsuttrykk angir hvilken type uttrykk som brukes i et fag (egenskapen «tillatte-uttrykk» peker på karakterene).
## Koder for karakterer
- Mønster: karakter_[verdi], f.eks. karakter_5, karakter_b (BESTÅTT) og karakter_vo (Vurdert etter individuell opplæringsplan)

### "karakter" i Grep
- "karakter" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/karakter"
- liste over karakterer: https://data.udir.no/kl06/v201906/karakterer
- forekomster av grep-typen "karakter" finner du som
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/karakterer/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\>"
  - Se [[REST-dokumentasjon av karakter (json)|type_karakter]] for beskrivelse av denne grep-typens egenskaper/properties

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg:
- Typen brukes av andre systemer, som autoritetsregisteret, til å angi lovlige karakteruttrykk. Grep bruker den ikke selv.
- Typen inneholder også uttrykk som ikke er tallkarakterer, f.eks. "FRITATT" og "IKKE VURDERINGSGRUNNLAG". Bruk "rekkefoelge" til å sortere dem.
- Skal du vite om et uttrykk er gjeldende, bruk "status" og "gyldig-fra"/"gyldig-til".
- Karakteruttrykk i læreplanenes vurderingsordning (f.eks. "Høy måloppnåelse") er knyttet til [[vurderingsuttrykk|type_vurderingsuttrykk]].
