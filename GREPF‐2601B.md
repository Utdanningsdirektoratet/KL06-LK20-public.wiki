> ⚠️⚠️⚠️ <b>Denne siden erstatter [[GREPF‐2601]]</b>⚠️⚠️⚠️<br>
> Høringen er avluttet, og her gjør vi rede for hva vi landet på for å kunne identifisere forberedende opplæring for voksne.<br><br>
> Denne siden er en del av [[videreutvikling]]<br>

---
Vår referanse: GREPF-2601, release-dato: 2025.06.12 (data kommer i uke 26 (fra 23. juni))

# GREPF-2601: Utvide opplæringsnivå med ny verdi for forberedende opplæring for voksne (FOV)

## Bakgrunn og løsningsbeskrivelse
Vi ønsker å legge til opplæringsnivå for FOV for å bedre kunne skille ut FOV fra de øvrige kodeverket. I dag gjøres dette ved å kombinere fagtypen "fagtype_grunnskolefag" med merkelappen "for_voksenopplaering". 

Løsningen gjør at vi skal kunne identifisere FOV ved hjelp av:
- den nye fagtypen "fagtype_fov" med kortform: "FV" og
- det nye opplæringsnivået "opplaeringsnivaa_fov"

Merkelapper beholdes som i dag.

Disse innføres etter eksamensrushet, og vi starter arbeidet mot innholdet 16. juni 2025.

Typen "opplaeringsnivaa" brukes av følgende typer elementer, og disse blir dermed berørt av denne endringen:
- "merknad" (fag- og vitnemålsmerknader)
- "laereplan_lk20"
- "opplaeringsfag"
- "fagkode"
- "fagtype" (den nye fagtypen)

Alle disse vi da ha et referanseobjekt "opplaeringsnivaa" der verdien for de berørte vil være "opplaeringsnivaa_fov" der de i dag har verdien "opplaeringsnivaa_grunnskole". Merknader og læreplaner som blir berørt av dette arbeidet vil få begge de nevnte opplæringsnivåene (grunnskole og FOV).

## Elementer som blir berørt:
Lenke til full liste over koder nederst på siden.

### Merknad
Fagmerknad med koden FAM60 "Karakter gitt som modulvurdering". Denne har i tillegg "merknad-bruksomraade" med verdien "Brukes på kompetansebevis for forberedende opplæring for voksne, der læreplanen ikke angir standpunktkarakter på modulen.". Se også lenke til Excel-ark nederst med full liste over berørte koder.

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

#### Liste over berørte koder
Her er en [full liste over elementer som blir berørt](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/raw/refs/heads/master/dokumentasjon/Koder_for_forberedende_oppl%C3%A6ring_for_voksne.xlsx) (Excel)

Merk at url-data-lenke for de ulike kodene i excel-arket kan skapes etter følgende mønster:
- laereplan_lk20: https://data.udir.no/kl06/v201906/laereplaner-lk20/[kode]
- opplaeringsfag: https://data.udir.no/kl06/v201906/opplaeringsfag/[kode]
- fagkode: https://data.udir.no/kl06/v201906/fagkoder/[kode]