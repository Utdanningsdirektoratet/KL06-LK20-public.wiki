> ⚠️⚠️⚠️ <b>Denne siden erstattes av [[GREPF‐2601B]]</b><br>
> For English, see [the English version below](#english)<br>
> Denne siden er en del av [[videreutvikling]]<br>

---
Vår referanse: GREPF-2601, release-dato: Ikke satt (kommer tilbake til dato når det er klart)

# GREPF-2601: Utvide opplæringsnivå med ny verdi for forberedende opplæring for voksne (FOV)

## Bakgrunn og løsningsbeskrivelse
Vi ønsker å legge til opplæringsnivå for FOV for å bedre kunne skille ut FOV fra de øvrige kodeverket. I dag gjøres dette ved å kombinere fagtypen "fagtype_grunnskolefag" med merkelappen "for_voksenopplaering". Det vi ønsker, er å kunne identifisere FOV ved hjelp av det nye opplæringsnivået "opplaeringsnivaa_fov" som vi ønsker å innføre til sommeren (etter eksamensrushet).

Typen "opplaeringsnivaa" brukes av følgende typer elementer, og disse blir dermed berørt av denne endringen:
- "merknad" (fag- og vitnemålsmerknader)
- "laereplan_lk20"
- "opplaeringsfag"
- "fagtype"

Alle disse vi da ha et referanseobjekt "opplaeringsnivaa" der verdien for de berørte vil være "opplaeringsnivaa_fov" der de i dag har verdien "opplaeringsnivaa_grunnskole"

Noen eksempler pr type element:

### Merknad
Fagmerknad med koden FAM60 "Karakter gitt som modulvurdering". Denne har i tillegg "merknad-bruksomraade" "Brukes på kompetansebevis for forberedende opplæring for voksne, der læreplanen ikke angir standpunktkarakter på modulen."

### Læreplan (LK20)
Gjelder læreplaner i LK20 som i dag har kombinasjonen 
- "opplaeringsnivaa": "opplaeringsnivaa_grunnskole"
- "merkelapper": "for_voksenopplaering"

### Fagkode
Gjelder fagkoder som i dag har kombinasjonen 
- "opplaeringsnivaa": "opplaeringsnivaa_grunnskole"
- "merkelapper": "for_voksenopplaering"

### Opplæringsfag
Gjelder opplæringsfag som i dag har kombinasjonen 
- "opplaeringsnivaa": "opplaeringsnivaa_grunnskole"
- "merkelapper": "for_voksenopplaering"

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> ⚠️⚠️⚠️ <b>This page is replaced by [GREPF-2601B](GREPF‐2601B#english)</b><br>

Our reference: GREPF-2601, release date: Not set (we will come back to the date when it is ready)

# GREPF-2601: Extend teaching level with a new value for preparatory education for adults (FOV)

## Background and solution description
We want to add a teaching level for FOV to better distinguish FOV from the rest of the code set. Today this is done by combining the subject type "fagtype_grunnskolefag" with the tag "for_voksenopplaering". What we want is to be able to identify FOV using the new teaching level "opplaeringsnivaa_fov", which we want to introduce this summer (after the exam rush).

The type "opplaeringsnivaa" is used by the following types of elements, which are therefore affected by this change:
- "merknad" (subject and diploma notes)
- "laereplan_lk20"
- "opplaeringsfag"
- "fagtype"

All of these will then have a reference object "opplaeringsnivaa", where the value for those affected will be "opplaeringsnivaa_fov" where they today have the value "opplaeringsnivaa_grunnskole"

Some examples per element type:

### Merknad (note)
Subject note with the code FAM60 "Karakter gitt som modulvurdering" (grade given as module assessment). It also has "merknad-bruksomraade": "Brukes på kompetansebevis for forberedende opplæring for voksne, der læreplanen ikke angir standpunktkarakter på modulen." (used on certificates of competence in preparatory education for adults, where the curriculum does not specify an overall achievement grade for the module).

### Curriculum (LK20)
Applies to LK20 curricula that today have the combination
- "opplaeringsnivaa": "opplaeringsnivaa_grunnskole"
- "merkelapper": "for_voksenopplaering"

### Subject code
Applies to subject codes that today have the combination
- "opplaeringsnivaa": "opplaeringsnivaa_grunnskole"
- "merkelapper": "for_voksenopplaering"

### Training subject
Applies to training subjects that today have the combination
- "opplaeringsnivaa": "opplaeringsnivaa_grunnskole"
- "merkelapper": "for_voksenopplaering"
