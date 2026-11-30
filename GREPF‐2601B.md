> ⚠️⚠️⚠️ <b>Denne siden erstatter [[GREPF‐2601]]</b>⚠️⚠️⚠️<br>
> For English, see [the English version below](#english)<br>
> Høringen er avluttet, og her gjør vi rede for hva vi landet på for å kunne identifisere forberedende opplæring for voksne.<br><br>
> Denne siden er en del av [[videreutvikling]]<br>

---
Vår referanse: GREPF-2601, release-dato, utvikling: 2025.06.12 (data publiseres kvelden den 24. juni))

# GREPF-2601: Utvide opplæringsnivå og fagtype med nye verdier for forberedende opplæring for voksne (FOV)

## Bakgrunn og løsningsbeskrivelse
Vi ønsker å legge til opplæringsnivå for FOV for å bedre kunne skille ut FOV fra de øvrige kodeverket. I dag gjøres dette ved å kombinere fagtypen "fagtype_grunnskolefag" med merkelappen "for_voksenopplaering". 

Løsningen gjør at vi skal kunne identifisere FOV ved hjelp av:
- den nye fagtypen "fagtype_fov" med kortform: "FV" og
- det nye opplæringsnivået "opplaeringsnivaa_fov"

Merkelapper beholdes som i dag.

Disse innføres etter eksamensrushet, og vi starter arbeidet mot innholdet 23. juni 2025.

Typen "opplaeringsnivaa" brukes av følgende typer elementer, og disse blir dermed berørt av denne endringen:
- "merknad" (fag- og vitnemålsmerknader)
- "laereplan_lk20"
- "opplaeringsfag"
- "fagkode"
- "fagtype" (den nye fagtypen)

Alle disse vi da ha et referanseobjekt "opplaeringsnivaa" der verdien for de berørte vil være "opplaeringsnivaa_fov" der de i dag har verdien "opplaeringsnivaa_grunnskole". Merknader og læreplaner som blir berørt av dette arbeidet vil få begge de nevnte opplæringsnivåene (grunnskole og FOV).

## Elementer som blir berørt:
Lenke til full liste over koder nederst på siden.

### Læreplan (LK20) og tilhørende koder
- Gjelder læreplaner i LK20 for forberedende opplæring for voksne (FOV) som ble innført 1.8.2024
- Gjelder fagkoder knyttet til læreplaner for forberedende opplæring for voksne (FOV) som ble innført 1.8.2024 (ikke de "gamle" forsøkskodene)
- Gjelder opplæringsfag som er knyttet til læreplaner for forberedende opplæring for voksne (FOV) som ble innført 1.8.2024

#### Fag- og vitnemålsmerknader (merknad)
Berørte fag- og vitnemålsmerknader er ikke med i uttrekket i Excel-fila nedenfor, men er listet opp her:
- FAM18:Fagmerknad med tittel, "Realkompetansevurdert". Denne har i tillegg "merknad-bruksomraade: "Brukes for de som er blitt realkompetansevurdert i faget"
- FAM60: Fagmerknad med tittel, "Karakter gitt som modulvurdering". Denne har i tillegg "merknad-bruksomraade" med verdien "Brukes på kompetansebevis for forberedende opplæring for voksne, der læreplanen ikke angir standpunktkarakter på modulen.".
<!-- - FAM61: Fagmerknad med tittel, "Karakter gitt som midtveisvurdering". Denne har i tillegg "merknad-bruksomraade", "Brukes på kompetansebevis for moduler i videregående opplæring for voksne, der det ikke skal settes standpunktkarakter". -->
- VMM44: Vitnemålsmerknad med tittelen, "Forberedende opplæring for voksne etter opplæringsloven § 18-2". Denne har i tillegg "merknad-bruksomraade", "Brukes på vitnemål i forberedende opplæring for voksne".

#### Liste over berørte koder
Her er en [full liste over elementer som blir berørt](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/raw/refs/heads/master/dokumentasjon/Koder_for_forberedende_oppl%C3%A6ring_for_voksne.xlsx) (Excel)

Merk at url-data-lenke for de ulike kodene i excel-arket kan skapes etter følgende mønster:
- laereplan_lk20: https://data.udir.no/kl06/v201906/laereplaner-lk20/[kode]
- opplaeringsfag: https://data.udir.no/kl06/v201906/opplaeringsfag/[kode]
- fagkode: https://data.udir.no/kl06/v201906/fagkoder/[kode]

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> ⚠️⚠️⚠️ <b>This page replaces [GREPF-2601](GREPF‐2601#english)</b>⚠️⚠️⚠️<br>
> The consultation is closed, and here we describe what we landed on to be able to identify preparatory education for adults.

Our reference: GREPF-2601, release date, development: 2025.06.12 (data published on the evening of 24 June)

# GREPF-2601: Extend teaching level and subject type with new values for preparatory education for adults (FOV)

## Background and solution description
We want to add a teaching level for FOV to better distinguish FOV from the rest of the code set. Today this is done by combining the subject type "fagtype_grunnskolefag" with the tag "for_voksenopplaering".

The solution lets us identify FOV using:
- the new subject type "fagtype_fov" with the short form "FV" and
- the new teaching level "opplaeringsnivaa_fov"

Tags are kept as today.

These are introduced after the exam rush, and we start work on the content on 23 June 2025.

The type "opplaeringsnivaa" is used by the following types of elements, which are therefore affected by this change:
- "merknad" (subject and diploma notes)
- "laereplan_lk20"
- "opplaeringsfag"
- "fagkode"
- "fagtype" (the new subject type)

All of these will then have a reference object "opplaeringsnivaa", where the value for those affected will be "opplaeringsnivaa_fov" where they today have the value "opplaeringsnivaa_grunnskole". Notes and curricula affected by this work will get both of the teaching levels mentioned (grunnskole and FOV).

## Elements affected:
Link to the full list of codes at the bottom of the page.

### Curriculum (LK20) and associated codes
- Applies to LK20 curricula for preparatory education for adults (FOV) introduced on 1.8.2024
- Applies to subject codes linked to curricula for preparatory education for adults (FOV) introduced on 1.8.2024 (not the "old" trial codes)
- Applies to training subjects linked to curricula for preparatory education for adults (FOV) introduced on 1.8.2024

#### Subject and diploma notes (merknad)
The subject and diploma notes affected are not included in the extract in the Excel file below, but are listed here:
- FAM18: Subject note with the title "Realkompetansevurdert" (prior learning assessed). It also has "merknad-bruksomraade": "Brukes for de som er blitt realkompetansevurdert i faget" (used for those whose prior learning in the subject has been assessed)
- FAM60: Subject note with the title "Karakter gitt som modulvurdering" (grade given as module assessment). It also has "merknad-bruksomraade" with the value "Brukes på kompetansebevis for forberedende opplæring for voksne, der læreplanen ikke angir standpunktkarakter på modulen." (used on certificates of competence in preparatory education for adults, where the curriculum does not specify an overall achievement grade for the module).
- VMM44: Diploma note with the title "Forberedende opplæring for voksne etter opplæringsloven § 18-2" (preparatory education for adults under section 18-2 of the Education Act). It also has "merknad-bruksomraade": "Brukes på vitnemål i forberedende opplæring for voksne" (used on diplomas in preparatory education for adults).

#### List of affected codes
Here is a [full list of the elements affected](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/raw/refs/heads/master/dokumentasjon/Koder_for_forberedende_oppl%C3%A6ring_for_voksne.xlsx) (Excel)

Note that the url-data link for the various codes in the Excel sheet can be built using the following pattern:
- laereplan_lk20: https://data.udir.no/kl06/v201906/laereplaner-lk20/[kode]
- opplaeringsfag: https://data.udir.no/kl06/v201906/opplaeringsfag/[kode]
- fagkode: https://data.udir.no/kl06/v201906/fagkoder/[kode]
