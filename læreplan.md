> Denne siden er en del av [[Ordliste]]
## Definisjon | Definition (LK06-variant)
-  @nob: "laereplan": _Element som uttrykker den samlede kompetansen en elev, lærling eller lærekandidat skal ha etter endt opplæring på et gitt nivå/trinn i ett eller flere fag (etter Kunnskapsløftet LK06)_
- @eng: "curriculum": _The overall competence a student, apprentice or training candidate should have after completing their training at a given level/step in one or more subjects (by model of the Knowledge Promotion Reform LK06)_

## Definisjon | Definition (LK20-variant)
-  @nob: "laereplan_lk20": _Element som uttrykker den samlede kompetansen en elev, lærling eller lærekandidat skal ha etter endt opplæring på et gitt nivå/trinn i ett eller flere fag (etter Kunnskapsløftet LK20)_
- @eng: "curriculum_lk20": _The overall competence a student, apprentice or training candidate should have after completing their training at a given level/step in one or more subjects (by model of the Knowledge Promotion Reform LK20)_

## Koder for læreplaner
- Mønster for LK06: ABCn-nn, der ABC er en trebokstavskombinasjon som representerer et fag, n (i posisjon 4) er et tall mellom 1 og 9, og nn (i posisjon 6 og 7) er et tall mellom 01 og 99, f.eks. NOR1-01
- Mønster for LK20: ABCnn-nn, der ABC er en trebokstavskombinasjon som representerer et fag, nn (i posisjon 4-5) er et tall mellom 01 og 99, og nn (i posisjon 6 og 7) er et tall mellom 01 og 99, f.eks. NOR01-06
- Felles for begge mønstre: 
  - tallet før bindestreken representerer variant av det gitte faget som de tre første bokstavene representerer
    - F.eks. NOR1 i LK06 eller NOR01 i LK20 representerer Norsk (fellesfag), mens NOR5 eller NOR05 representerer Norsk for elever med tegnspråk (i LK06 var navnet på faget "Norsk for døve og sterk tunghørete", men tilhører i prinsippet samme "serie")
  - tallet etter bindestreken er et løpenummer fra 01 til 99 som representerer revisjoner av læreplan for det angitte faget.
    - F.eks er NOR01-06 den 6. revisjonen av norskfaget (fellesfag)
    - Du kan traversere mellom de ulike revisjonene ved å følge referansen til egenskapen "erstatter" eller "erstattet-av" i en gitt læreplan


### "laereplan" eller "laereplan_lk20" i Grep
- "laereplan" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/laereplan" (i LK06-læreplaner)
- "laereplan_lk20" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/laereplan_lk20" (i LK20-læreplaner)
- liste over  (hhv LK06 og LK20): https://data.udir.no/kl06/v201906/laereplaner og https://data.udir.no/kl06/v201906/laereplaner-lk20
- forekomster av grep-typen (hhv) "laereplan" og "laereplan_lk20" finner du som 
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/laereplaner/\<en gitt "kode"\>" og "https:\/\/data.udir.no/kl06/v201906/laereplaner-lk20/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\> (uavhengig av revisjon) 

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg for læreplan:
> Teksten nedenfor er under utvikling

#### Moddellendring fra LK06 til LK20
**Forenklet modell for LK06-planer:**<br>
![Modell LK06](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/laereplangraf_lk06.png)<br>

Forenklet modell for LK20-planer:<br>
![Modell LK20](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/laereplangraf_lk20.png)<br>

### Artikler som omtaler læreplan:
-  [[type_laereplan_lk20]] (fra [[Mer i dybden]])