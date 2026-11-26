> Denne siden er en del av [[Ordliste]]
> Overbegrep (Greps forslag, ikke implementert teknisk): [[udir:Kompetansemaalsett|udir_Kompetansemaalsett]]
## Definisjon | Definition (LK06-variant)
-  @nob: "kompetansemaalsett": _digital representasjon i Grep av et kompetansemålsett i en læreplan etter Kunnskapsløftet (LK06)_
- @eng: "competence_aim_set": _digital representation in Grep of a set of competence aims in a curriculum according to the Knowledge Promotion (LK06)_

## Definisjon | Definition (LK20-variant)
-  @nob: "kompetansemaalsett_lk20": _digital representasjon i Grep av et kompetansemålsett i en læreplan etter Kunnskapsløftet (LK20)_
- @eng: "competence_aim_set_lk20": _digital representation in Grep of a set of competence aims in a curriculum according to the Knowledge Promotion (LK20)_


**Merknad:** Begge klassene er tekniske utgaver i Grep av overbegrepet [[udir:Kompetansemaalsett|udir_Kompetansemaalsett]] (Greps forslag). I LK06 er kompetansemålene i et sett gruppert under hovedområder.
## Koder for kompetansemålsett
- Mønster for LK06: KMS<løpenummer>, f.eks. KMS123 (KMS er her forkortelse for kompetansemålsett)
- Mønster for LK20: KV<løpenummer>, f.eks. KV1 (KV er her forkortelse for kapittelet "Kompetansemål og vurdering" i læreplanen)

### "kompetansemaalsett" eller "kompetansemaalsett_lk20 i Grep
- "kompetansemaalsett" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/kompetansemaalsett" (i LK06-læreplaner)
- "kompetansemaalsett_lk20" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/kompetansemaalsett_lk20" (i LK20-læreplaner)
- liste over kompetansemålsett (hhv LK06 og LK20): https://data.udir.no/kl06/v201906/kompetansemaalsett og https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20
- forekomster av grep-typen (hhv) "kompetansemaalsett" og kompetansemaalsett_lk20 finner du som 
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/kompetansemaalsett/\<en gitt "kode"\>" og "https:\/\/data.udir.no/kl06/v201906/kompetansemaalsett-lk20/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\> (uavhengig av revisjon) 

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg:
Legg spesielt merke til forskjellen i definisjonen til henholdsvis LK06- og LK20-varianten av konseptet kompetansemålsett. Det avslører litt av forskjellen på modelleringen av læreplanstrukturen i de to revisjonene. I LK06 lå ikke kompetansemålene direkte under kompetansemålsett, men under ulike [[hovedområder|hovedområde]]. I LK20 er kompetansemaalsett_lk20 plassert rett under en [[læreplan_lk20|læreplan]], og hovedområde er i LK20 fjernet fra modellen totalt.

I praktiske anvendelser er det likevel mange av våre datakonsumenter som strukturerer [[kompetansemaal_lk20|kompetansemål]] under de nye elementene som laereplan_lk20 har; [[kjerneelement_lk20|kjerneelement]], [[tverrfaglig_tema_lk20|tverrfaglig tema]] og [[grunnleggende_ferdighet_lk20|grunnleggende ferdighet]]. Kjerneelement er nok det elementet som ligner mest på hovedområdene i LK06, og flere bruker disse som et strukturerende element. Vær da obs på at det ikke er et en-til-en-forhold mellom kompetansemål og kjerneelement. Ett kompetansemål kan være tilknyttet flere kjerneelementer i samme læreplan.

Kompetansemålsett er ikke et offisielt begrep i Kunnskapsløftet, men et konsept vi i Grep-teamet har oppfunnet/konstruert for å kunne bruke det som et strukturelt "lim" i datamodellen. Kort sagt limer det sammen læreplan-sfæren med det administrative kodeverket, slikt som [[tilbudsstrukturen|tilbudsstruktur]] (med [[utdanningsprogram]] og [[programområder|programområde]]), [[fagkoder|fagkode]] og [[vitnemålsmerknader|merknad]]. Denne limefunksjonen har kompetansemålsett sammen med [[opplaeringsfag|opplæringsfag]].

#### 


### Artikler som omtaler kompetansemålsett:
- [[Hvordan traversere fra fagkode til kompetansemål, og omvendt i REST?]] (fra [[Ofte stilte spørsmål]])
- [[type_kompetansemaalsett_lk20]] (fra [[Mer i dybden]])