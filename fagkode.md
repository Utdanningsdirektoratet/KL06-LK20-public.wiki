> Denne siden er en del av [[Ordliste]]
## Definisjon | Definition (LK06-variant)
-  @nob: "fagkode": _Element som fungerer som identifikator for et fag eller del av et fag, for presist å kunne angi opplæring, eksamensgjennomføring, vurdering og dokumentasjon, for eksempel MAT0011 "Matematikk 10.årstrinn, muntlig"_
- @eng: "subject-code": _Element that acts as an identifier for a subject or single part of a subject, for precisely to enter training, examination implementation, evaluation and documentation, such as MAT0011 "Mathematics 10. year level, orally exam"_



## Koder for fagkoder
- Mønster: ABCnnnn, der ABC er en trebokstavskombinasjon som representerer et fag, n (i posisjonene 4 til 7) er tall mellom 1 og 9, f.eks. MAT0011


### "fagkode" i Grep
- "fagkode" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/fagkode"
- liste over fagkoder: https://data.udir.no/kl06/v201906/fagkoder
- forekomster av grep-typen "fagkode" finner du som 
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/fagkoder/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\>

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg for fagkoder:

#### Forholdet mellom fagkode og læreplan-sfæren
Fagkoder hører til i den delen av Grep vi kan kalle administrativt kodeverk sammen med tilbudsstrukturen (Utdanningsprogrammer med sine tilhørende programområder). I modellene nedenfor ser du forenklet hvor fagkoder ligger i forhold til læreplan-sfæren som handler om innholdet i opplæringen. Modellen gir også en idé om hvordan du kan traversere mellom f.eks fagkode og kompetansemål (se [[egen artikkel om nettopp det|Hvordan traversere fra fagkode til kompetansemål, og omvendt i REST?]]).

**Forenklet modell for LK06-planer:**<br>
![Modell LK06](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/grep_som_graf_lk06-variant_fagkode-ring.png)<br>

**Forenklet modell for LK20-planer:**<br>
![Modell LK20](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/grep_som_graf_lk20-variant_fagkode-ring.png)<br>
> **NB:** Husk at selv om modellene over handler om hhv KL06- og LK20-planer, er alle involverte koder å finne på ```data.udir.no/kl06/``` (se artikkelen [[KL06, LK06 og LK20 – hva er greia???]])

### Artikler som omtaler fagkoder:
-  [[type_fagkode]] (fra [[Liste over alle typene i Grep]])
- [[Hvordan traversere fra fagkode til kompetansemål, og omvendt i REST?]]