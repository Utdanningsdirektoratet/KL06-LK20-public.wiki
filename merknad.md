> Denne siden er en del av [[Ordliste]]

## Definisjon | Definition
- @nob: "merknad": _merknad gitt av Utdanningsdirektoratet som føres på vitnemål eller kompetansebevis, enten som fagmerknad om et fag eller som vitnemålsmerknad om opplæringen eller hele dokumentet_
- @eng: "note": _note issued by the Norwegian Directorate for Education and Training that is entered on a diploma or certificate of competence, either as a subject note about one subject or as a diploma note about the education or the whole document_


**Merknad:** Kilde: Udirs føring av vitnemål og kompetansebevis for videregående opplæring 2026, kap. 3. Fagmerknad: gir opplysninger om faget som ikke går fram av karakterer eller eksamensform, utdyper karakterer eller eksamensform, eller henviser til vedlegg. Vitnemålsmerknad: gir opplysninger om opplæringen generelt eller hele vitnemålet/kompetansebeviset, henviser til vedlegg, eller utdyper en fagmerknad. Det er plass til én fagmerknad per fag.
## Koder for merknader
- Mønster: FAM[løpenummer] for fagmerknader og VMM[løpenummer] for vitnemålsmerknader, f.eks. FAM47

### "merknad" i Grep
- "merknad" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/merknad"
- liste over merknader: https://data.udir.no/kl06/v201906/merknader
- forekomster av grep-typen "merknad" finner du som
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/merknader/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\>"
  - Se [[REST-dokumentasjon av merknad (json)|type_merknad]] for beskrivelse av denne grep-typens egenskaper/properties

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg:
- "Merknad" er samlebegrepet for både **fagmerknader** (kode FAM...) og **vitnemålsmerknader** (kode VMM...). Hva slags merknad det er, ser du av koden og av egenskapen "merknads-type" (et objekt med f.eks. uri "http://psi.udir.no/kl06/merknadstype_fagmerknad"; se [[merknadstype|type_merknadstype]]).
- Noen merknader har status "utgått", men står igjen i Grep fordi de kan være brukt i eldre dokumentasjon.
- Merknader kan ha tidligere navn (egenskapen "tidligere-navn"). Det er lagt til rette for dette redaksjonelt, men ingen merknader har verdi i dag.

### Artikler som omtaler merknader:
- [[Tidligere navn på utdanningsprogram, programområder og merknader (og evt. senere utvidelser)|Tidligere-navn-på-utdanningsprogram,-programområder-og-merknader-(og-evt.-senere-utvidelser]]
