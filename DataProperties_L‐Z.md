> [Tilbake til oversikten](liste_properties)

### [[landsdekkende-linje|http://psi.udir.no/ontologi/kl06/landsdekkende-linje]]
* **@no:** landsdekkende linje
* **@en:** nationwide programme
* **Defininsjon@no:**<br>angivelse av om et programområde representerer en landsdekkende linje eller et tilbud finansiert av fylket
* **Definition@en:**<br>indication of whether a programme area represents a nationwide line or offering funded by the county
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:boolean
* **Se også:** https://www.vilbli.no/nb/nb/no/landslinjer-og-landsdekkende-tilbud/a/034930
* **See also:** https://www.vilbli.no/en/en/no/landslinjer-og-landsdekkende-tilbud/a/034930

### [[landslinje|http://psi.udir.no/ontologi/kl06/landslinje]]
* **@no:** landslinje
* **@en:** national course
* **Defininsjon@no:**<br>angivelse av om et programområde representerer et statsfinansiert utdanningstilbud for søkere fra hele landet
* **Definition@en:**<br>indication of whether a programme area represents a state-funded education offering for applicants from the whole country
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:boolean
* **Se også:** https://www.vilbli.no/nb/nb/no/landslinjer-og-landsdekkende-tilbud/a/034930
* **See also:** https://www.vilbli.no/en/en/no/landslinjer-og-landsdekkende-tilbud/a/034930

### [[merknad-bruksomraade|http://psi.udir.no/ontologi/kl06/merknad-bruksomraade]]
* **@no:** merknad bruksomraade
* **@en:** note usage
* **Defininsjon@no:**<br>beskrivelse av når en fagmerknad skal brukes
* **Definition@en:**<br>description of when a subject note is to be used
* **Domain:** [[merknad|type_merknad]]
* **Range:** xsd:string

### [[numerisk-verdi|http://psi.udir.no/ontologi/kl06/numerisk-verdi]]
* **@no:** numerisk verdi
* **@en:** numerical value
* **Defininsjon@no:**<br>tall som angir et årstrinns plass i en rekkefølge etter nivå
* **Definition@en:**<br>number that indicates the position of a year level in an order by level
* **Merknad@no:**<br>Skiller seg fra rekkefoelge, som gjelder rekkefølgen ved opplisting av årstrinn. Eksempel: aarstrinn1 = 1, aarstrinn10 = 10, vg1 = 11, vg2 = 12, vg3 = 13. Flere årstrinn kan ha samme verdi.
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:integer

### [[omfang-til-naa|http://psi.udir.no/ontologi/kl06/omfang-til-naa]]
* **@no:** omfang til nå
* **@en:** extent so far
* **Defininsjon@no:**<br>antall timer (60 min.-enheter) en elev hittil har oppnådd ved et avbrutt flerårig fag
* **Definition@en:**<br>number of hours (60-minute units) that a pupil has so far achieved in an interrupted multi-year subject
* **Merknad@no:**<br>Egenskapen er ikke lenger i bruk, men finnes for noen tidligere fagkoder.
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:integer

### [[omfang-totalt|http://psi.udir.no/ontologi/kl06/omfang-totalt]]
* **@no:** omfang totalt
* **@en:** extent total
* **Defininsjon@no:**<br>antall årstimer (60 min.-enheter) som er tildelt en fagkode for et helt undervisningsår
* **Definition@en:**<br>number of annual hours (60-minute units) allocated to a subject code for a whole school year
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:integer

### [[omfang-vitnemaal|http://psi.udir.no/ontologi/kl06/omfang-vitnemaal]]
* **@no:** omfang vitnemål
* **@en:** extent diploma
* **Defininsjon@no:**<br>antall timer (60 min.-enheter) som skal føres på vitnemålet for en fagkode
* **Definition@en:**<br>number of hours (60-minute units) that are to be entered on the diploma for a subject code
* **Merknad@no:**<br>Tilsvarer timer for ett år for ettårige fag, og akkumulert for flerårige fag.
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:integer

### [[opplaeringstid|http://psi.udir.no/ontologi/kl06/opplaeringstid]]
* **@no:** opplæringstid
* **@en:** training period
* **Defininsjon@no:**<br>antall år av læretiden lærlingen er under opplæring, eller antall år en opplæring i skole varer for en elev, i et programområde
* **Definition@en:**<br>number of years of the apprenticeship that the apprentice is in training, or number of years that training in school lasts for a pupil, in a programme area
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:float

### [[rekkefoelge|http://psi.udir.no/ontologi/kl06/rekkefoelge]]
* **@no:** rekkefølge
* **@en:** order
* **Defininsjon@no:**<br>plass i rekkefølgen når et element listes sammen med andre av samme type
* **Definition@en:**<br>position in the order when an element is listed together with others of the same type
* **Merknad@no:**<br>Brukes av flere typer objekter.
* **Domain:** [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[spraaknivaa|type_spraaknivaa]], [[verb_lk20|type_verb_lk20]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[spraak|type_spraak]], [[ordforklaring_lk20|type_ordforklaring_lk20]], [[semester|type_semester]], [[fagtype|type_fagtype]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[aarstrinn|type_aarstrinn]] 
* **Range:** xsd:integer

### [[sist-endret|http://psi.udir.no/ontologi/kl06/sist-endret]]
* **@no:** sist endret
* **@en:** last modified
* **Defininsjon@no:**<br>tidspunktet et element sist ble endret
* **Definition@en:**<br>time at which an element was last changed
* **Merknad@no:**<br>Brukes av flere typer elementer. Tidspunktet er angitt i norsk tid.
* **Domain:** [[verb_lk20|type_verb_lk20]], [[tidligere_navn|type_tidligere_navn]], [[fagkode|type_fagkode]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[fagomraade|type_fagomraade]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[utdanningsprogram|type_utdanningsprogram]], [[programomraade|type_programomraade]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]], [[opplaeringsfag|type_opplaeringsfag]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[merkelapp|type_merkelapp]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** xsd:dateTime

### [[siste-eksamen|http://psi.udir.no/ontologi/kl06/siste-eksamen]]
* **@no:** siste eksamen
* **@en:** last examination
* **Defininsjon@no:**<br>siste mulige dato det kan tas eksamen i en læreplan
* **Definition@en:**<br>last possible date on which an examination can be taken in a curriculum
* **Domain:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** xsd:dateTime

### [[soekehjelp-navn-motsatt-maalform|http://psi.udir.no/ontologi/kl06/soekehjelp-navn-motsatt-maalform]]
* **@no:** søkehjelp, navn på motsatt målform
* **@en:** search-aid, name in opposite language-variant
* **Defininsjon@no:**<br>tittel på en læreplan på motsatt målform av den som er fastsatt
* **Definition@en:**<br>title of a curriculum in the opposite written standard to the one adopted
* **Merknad@no:**<br>Gjør læreplanen lettere å finne ved søk.
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[standpunktvurdering|http://psi.udir.no/ontologi/kl06/standpunktvurdering]]
* **@no:** standpunktvurdering
* **@en:** overall achievement assessment
* **Defininsjon@no:**<br>underkapittel om standpunktvurdering i et kompetansemålsett (LK20)
* **Definition@en:**<br>sub-chapter on overall achievement assessment in a set of competence aims (LK20)
* **Domain:** [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]
* **Range:** xsd:langString



### [[struktur|http://psi.udir.no/ontologi/kl06/struktur]]
* **@no:** struktur-kapittel
* **@en:** structure-chapter
* **Defininsjon@no:**<br>strukturkapittel i en læreplan for et programfag
* **Definition@en:**<br>structure chapter in a curriculum for a programme subject
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[tilleggsopplysninger|http://psi.udir.no/ontologi/kl06/tilleggsopplysninger]]
* **@no:** tilleggsopplysninger
* **@en:** comments and annotations
* **Defininsjon@no:**<br>administrativ tilleggsinformasjon om et element
* **Definition@en:**<br>additional administrative information about an element
* **Merknad@no:**<br>Brukes av flere typer elementer.
* **Domain:** [[opplaeringsfag|type_opplaeringsfag]], [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[utdanningsprogram|type_utdanningsprogram]], [[programomraade|type_programomraade]], [[fagkode|type_fagkode]]
* **Range:** rdf:langString

### [[timetall|http://psi.udir.no/ontologi/kl06/timetall]]
* **@no:** timetall-kapittel
* **@en:** teaching-hours-chapter
* **Defininsjon@no:**<br>timetallskapittel i en læreplan (LK06)
* **Definition@en:**<br>hours chapter in a curriculum (LK06)
* **Merknad@no:**<br>Verdien er HTML.
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[tittel|http://psi.udir.no/ontologi/kl06/tittel]]
* **@no:** tittel
* **@en:** 
* **Defininsjon@no:**<br>benevnelse, navn eller etikett for et element
* **Definition@en:**<br>designation, name or label for an element
* **Merknad@no:**<br>Brukes av flere typer elementer.
* **Domain:** [[kompetansemaalsett|type_kompetansemaalsett]], [[programomraade|type_programomraade]], [[laereplan|type_laereplan]], [[fagkategori|type_fagkategori]], [[fagtype|type_fagtype]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[spraaknivaa|type_spraaknivaa]], [[opplaeringsfag|type_opplaeringsfag]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[merkelapp|type_merkelapp]], [[aarstrinn|type_aarstrinn]], [[tdiligere_navn|type_tidligere_navn]], [[hovedomraade|type_hovedomraade]], [[verb_lk20|type_verb_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]], [[fagomraade|type_fagomraade]], [[merknad|type_merknad]], [[spraak|type_spraak]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[utdanningsprogram|type_utdanningsprogram]], [[semester|type_semester]], [[laereplan_lk20|type_laereplan_lk20]], [[status|type_status]], [[fagkode|type_fagkode]], [[programfag|type_programfag]]
* **Range:** rdf:langString

### [[tverrfaglige-temaer-baerekraftig-utvikling|http://psi.udir.no/ontologi/kl06/tverrfaglige-temaer-baerekraftig-utvikling]]
* **@no:** tverrfaglige temaer, bærekraftig utvikling
* **@en:** interdisciplinary topics, sustainable development
* **Defininsjon@no:**<br>avsnitt om det tverrfaglige temaet bærekraftig utvikling i faget i en læreplan (LK20)
* **Definition@en:**<br>section on the interdisciplinary topic sustainable development in the subject in a curriculum (LK20)
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString

### [[tverrfaglige-temaer-demokrati-og-medborgerskap|http://psi.udir.no/ontologi/kl06/tverrfaglige-temaer-demokrati-og-medborgerskap]]
* **@no:** tverrfaglige temaer, demokrati og medborgerskap
* **@en:** interdisciplinary topics, democracy and citizenship
* **Defininsjon@no:**<br>avsnitt om det tverrfaglige temaet demokrati og medborgerskap i faget i en læreplan (LK20)
* **Definition@en:**<br>section on the interdisciplinary topic democracy and citizenship in the subject in a curriculum (LK20)
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString

### [[tverrfaglige-temaer-folkehelse-og-livsmestring|http://psi.udir.no/ontologi/kl06/tverrfaglige-temaer-folkehelse-og-livsmestring]]
* **@no:** tverrfaglige temaer, folkehelse og livsmestring
* **@en:** interdisciplinary topics, health and life skills
* **Defininsjon@no:**<br>avsnitt om det tverrfaglige temaet folkehelse og livsmestring i faget i en læreplan (LK20)
* **Definition@en:**<br>section on the interdisciplinary topic public health and life skills in the subject in a curriculum (LK20)
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString

### [[underveisvurdering|http://psi.udir.no/ontologi/kl06/underveisvurdering]]
* **@no:** underveisvurdering
* **@en:** formative assessment
* **Defininsjon@no:**<br>underkapittel om underveisvurdering i et kompetansemålsett (LK20)
* **Definition@en:**<br>sub-chapter on periodic assessment in a set of competence aims (LK20)
* **Domain:** [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]
* **Range:** rdf:langString

### [[uri|http://psi.udir.no/ontologi/kl06/uri]]
* **@no:** URI
* **@en:** URI
* **Defininsjon@no:**<br>unik URL-basert identifikator for et element
* **Definition@en:**<br>unique URL-based identifier for an element
* **Merknad@no:**<br>Brukes av alle typer elementer.
* **Domain:** [[ALLE TYPER|liste-over-alle-typene-i-Grep]]
* **Range:** xsd:anyURI

### [[url-data|http://psi.udir.no/ontologi/kl06/url-data]]
* **@no:** url-data
* **@en:** url-data
* **Defininsjon@no:**<br>unik URL-basert lenke til detaljert informasjon om et element
* **Definition@en:**<br>unique URL-based link to detailed information about an element
* **Merknad@no:**<br>Brukes av flere typer elementer.
* **Domain:** [[ALLE TYPER|liste-over-alle-typene-i-Grep]]
* **Range:** xsd:anyURI

### [[verdier-og-prinsipper|http://psi.udir.no/ontologi/kl06/verdier-og-prinsipper]]
* **@no:** verdier og prinsipper
* **@en:** values and principles
* **Defininsjon@no:**<br>avsnitt om verdier og prinsipper i kapittelet «Fagets relevans og sentrale verdier» i en læreplan (LK20)
* **Definition@en:**<br>section on values and principles in the chapter "Fagets relevans og sentrale verdier" in a curriculum (LK20)
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString

### [[verdiskapingstid|http://psi.udir.no/ontologi/kl06/verdiskapingstid]]
* **@no:** verdiskapingstid
* **@en:** productive-work-period
* **Defininsjon@no:**<br>antall år av læretiden lærlingen skaper produkter eller tjenester som bedriften kan selge eller tilby sine kunder eller brukere, i et programområde
* **Definition@en:**<br>number of years of the apprenticeship in which the apprentice creates products or services that the company can sell or offer to its customers or users, in a programme area
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:decimal

### [[vurdering|http://psi.udir.no/ontologi/kl06/vurdering]]
* **@no:** vurdering
* **@en:** assessment-chapter
* **Defininsjon@no:**<br>vurderingskapittel i en læreplan (LK06)
* **Definition@en:**<br>assessment chapter in a curriculum (LK06)
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[vurderingsordning|http://psi.udir.no/ontologi/kl06/vurderingsordning]]
> **Ikke i bruk.** Egenskapen var ment som RDF/SPARQL-utgaven av det gamle kapittelet `vurderingsordning-kapittel` i REST. REST-feltet finnes fortsatt på LK20-læreplaner (av hensyn til API-kontrakten for v201906), men er alltid `null`. I RDF/SPARQL finnes `u:vurderingsordning` verken i ontologien eller i dataene.
>
> Bruk heller `vurderingsordninger-kapittel` i REST. I RDF/SPARQL er det kapittelet flatet ut til egne egenskaper direkte på læreplanen: [vurderingsordning-standpunkt](#vurderingsordning-standpunkt), [-eksamen-elev](#vurderingsordning-eksamen-elev), [-eksamen-privatist](#vurderingsordning-eksamen-privatist), [-eksamen-deltaker](#vurderingsordning-eksamen-deltaker), [-sluttvurdering](#vurderingsordning-sluttvurdering) og [-modulvurdering](#vurderingsordning-modulvurdering). Se også [[vurderingsordninger-kapittel]].

* **@no:** vurderingsordning
* **@en:** assessment-chapter
* **Defininsjon@no:**<br>Egenskap for læreplan (LK20) for å holde på vurderingskapittelet i læreplanen
* **Definition@en:**<br>Property for curriculum (LK20) to hold the assessment-chapter
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### vurderingsordning/halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO
Denne egenskapen gjelder json. For json-ld/RDF-SPARQL, se [vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev](DataProperties_L‐Z#vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-vigo-elev) og [vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist](DataProperties_L‐Z#vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-vigo-privatist)
* **@no:** halvaarsvurdering 2, benyttes ved inntak til høyere trinn, VIGO
* **@en:** half year-assessment 2, used for admission to higher level in upper scondary school, VIGO
* **Defininsjon@no:**<br>Egenskap for vurderingsordning uten standpunktvurdering for å angi om halvårsvurdering benyttes ved inntak til høyere trinn i videregående skole (http://vigo.no)
* **Definition@en:**<br>Property for "fagkode" (subject code) without "standpunktvurdering" (overall-achievement-assessment) to indicate whether half-year assessment is used for admission to higher level in upper secondary school (http://vigo.no)
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean


### [[vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO](#vurderingsordninghalvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO)
* **@no:** vurderingsordning - halvaarsvurdering 2, benyttes ved inntak til høyere trinn, VIGO, for elever
* **@en:** examination-and-assessment - half year-assessment 2, used for admission to higher level in upper scondary school, VIGO, for pupils/students
* **Defininsjon@no:**<br>angivelse av om halvårsvurdering benyttes ved inntak til høyere trinn i videregående skole (vigo.no) for elever, i en vurderingsordning uten standpunktvurdering
* **Definition@en:**<br>indication of whether mid-year assessment is used for admission to a higher level in upper secondary school (vigo.no) for pupils, in an examination and assessment scheme without overall achievement assessment
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### [[vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO](#vurderingsordninghalvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO)
* **@no:** vurderingsordning - halvaarsvurdering 2, benyttes ved inntak til høyere trinn, VIGO, for privatister
* **@en:** examination-and-assessment - half year-assessment 2, used for admission to higher level in upper scondary school, VIGO, for pupils/students
* **Defininsjon@no:**<br>angivelse av om halvårsvurdering benyttes ved inntak til høyere trinn i videregående skole (vigo.no) for privatister, i en vurderingsordning uten standpunktvurdering
* **Definition@en:**<br>indication of whether mid-year assessment is used for admission to a higher level in upper secondary school (vigo.no) for external candidates, in an examination and assessment scheme without overall achievement assessment
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean



### [[vurderingsordning-hoeyeste-nivaa-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-hoeyeste-nivaa-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [hoeyeste-nivaa](DataProperties_A‐K#hoeyeste-nivaa)
* **@no:** vurderingsordning, høeyeste nivå, elev
* **@en:** examination and assessments, highest level, pupil
* **Defininsjon@no:**<br>angivelse av om vurderingsordningen i en fagkode er høyeste nivå for eleven
* **Definition@en:**<br>indication of whether the examination and assessment scheme in a subject code is the highest level for the pupil
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### [[vurderingsordning-hoeyeste-nivaa-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-hoeyeste-nivaa-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [hoeyeste-nivaa](DataProperties_A‐K#hoeyeste-nivaa)
* **@no:** vurderingsordning, høeyeste nivå, privatist
* **@en:** examination and assessments, highest level, external candidate
* **Defininsjon@no:**<br>angivelse av om vurderingsordningen i en fagkode er høyeste nivå for privatisten
* **Definition@en:**<br>indication of whether the examination and assessment scheme in a subject code is the highest level for the external candidate
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### vurderingsordning/standpunktvurdering
Denne egenskapen gjelder egenskapen standpunktvurdering i json-objektet vurderingsordning for fagkoder. For json-ld/RDF-SPARQL. For json, se [vurderingsordning-standpunktvurdering-elev](DataProperties_L‐Z#vurderingsordning-standpunktvurdering-elev) og [vurderingsordning-standpunktvurdering-privatist](DataProperties_L‐Z#vurderingsordning-standpunktvurdering-privatist)
* **@no:** standpunktvurdering
* **@en:** overall achievement assessment
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi om det gis standpunktvurdering
* **Definition@en:**<br>Attribute for "fagkode" (subject code) to specify whether overall achievement assessment is given
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean




### [[vurderingsordning-standpunkt|http://psi.udir.no/ontologi/kl06/vurderingsordning-standpunkt]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordninger-kapittel](#vurderingsordninger-kapittel)
* **@no:** vurderingsordning, standpunkt
* **@en:** examination and assessments, overall achievement assessment
* **Defininsjon@no:**<br>del av vurderingsordningen i en læreplan (LK20) som gjelder standpunktvurdering
* **Definition@en:**<br>part of the examination and assessment scheme in a curriculum (LK20) that concerns overall achievement assessment
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### [[vurderingsordning-eksamen-deltaker|http://psi.udir.no/ontologi/kl06/vurderingsordning-eksamen-deltaker]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordninger-kapittel](#vurderingsordninger-kapittel)
* **@no:** vurderingsordning, eksamen, deltaker
* **@en:** examination and assessments, examination, participant
* **Defininsjon@no:**<br>del av vurderingsordningen i en læreplan (LK20) som gjelder eksamen for deltakere i opplæring for voksne
* **Definition@en:**<br>part of the examination and assessment scheme in a curriculum (LK20) that concerns examinations for participants in adult education
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### [[vurderingsordning-eksamen-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-eksamen-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordninger-kapittel](#vurderingsordninger-kapittel)
* **@no:** vurderingsordning, eksamen, elev
* **@en:** examination and assessments, examination, pupil
* **Defininsjon@no:**<br>del av vurderingsordningen i en læreplan (LK20) som gjelder eksamen for elever
* **Definition@en:**<br>part of the examination and assessment scheme in a curriculum (LK20) that concerns examinations for pupils
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### [[vurderingsordning-eksamen-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-eksamen-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordninger-kapittel](#vurderingsordninger-kapittel)
* **@no:** vurderingsordning, eksamen, privatist
* **@en:** examination and assessments, examination, external candidate
* **Defininsjon@no:**<br>del av vurderingsordningen i en læreplan (LK20) som gjelder eksamen for privatister
* **Definition@en:**<br>part of the examination and assessment scheme in a curriculum (LK20) that concerns examinations for external candidates
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### [[vurderingsordning-modulvurdering|http://psi.udir.no/ontologi/kl06/vurderingsordning-modulvurdering]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordninger-kapittel](#vurderingsordninger-kapittel)
* **@no:** vurderingsordning, modulvurdering
* **@en:** examination and assessments, module assessment
* **Defininsjon@no:**<br>del av vurderingsordningen i en læreplan (LK20) som gjelder modulvurdering
* **Definition@en:**<br>part of the examination and assessment scheme in a curriculum (LK20) that concerns module assessment
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### [[vurderingsordning-modulvurdering-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-modulvurdering-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se egenskapen `modulvurdering` i json-objektet `vurderingsordning` for fagkoder ([[GREPF‐1983]])
* **@no:** vurderingsordning, modulvurdering, elev
* **@en:** examination and assessments, module assessment, pupil
* **Defininsjon@no:**<br>angivelse av om eleven vurderes etter hver modul i en fagkode
* **Definition@en:**<br>indication of whether the pupil is assessed after each module in a subject code
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### [[vurderingsordning-modulvurdering-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-modulvurdering-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se egenskapen `modulvurdering` i json-objektet `vurderingsordning` for fagkoder ([[GREPF‐1983]])
* **@no:** vurderingsordning, modulvurdering, privatist
* **@en:** examination and assessments, module assessment, external candidate
* **Defininsjon@no:**<br>angivelse av om privatisten vurderes etter hver modul i en fagkode
* **Definition@en:**<br>indication of whether the external candidate is assessed after each module in a subject code
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean


### [[vurderingsordning-sluttvurdering|http://psi.udir.no/ontologi/kl06/vurderingsordning-sluttvurdering]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordninger-kapittel](#vurderingsordninger-kapittel)
* **@no:** vurderingsordning, sluttvurdering
* **@en:** examination and assessments, final assessment
* **Defininsjon@no:**<br>del av vurderingsordningen i en læreplan (LK20) som gjelder sluttvurdering
* **Definition@en:**<br>part of the examination and assessment scheme in a curriculum (LK20) that concerns final assessment
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### [[vurderingsordning-standpunktvurdering-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-standpunktvurdering-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/standpunktvurdering](#vurderingsordning/standpunktvurdering)
* **@no:** vurderingsordning, standpunktvurdering elev
* **@en:** overall achievement assessment, pupil
* **Defininsjon@no:**<br>angivelse av om det gis standpunktvurdering for elever i en fagkode
* **Definition@en:**<br>indication of whether overall achievement assessment is given for pupils in a subject code
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### [[vurderingsordning-standpunktvurdering-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-standpunktvurdering-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/standpunktvurdering](#vurderingsordningstandpunktvurdering)
* **@no:** vurderingsordning, standpunktvurdering privatist
* **@en:** overall achievement assessment, external candidate
* **Defininsjon@no:**<br>angivelse av om det gis standpunktvurdering for privatister i en fagkode
* **Definition@en:**<br>indication of whether overall achievement assessment is given for external candidates in a subject code
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### vurderingsordning/trekkordning
Denne egenskapen gjelder egenskapen trekkordning i json-objektet vurderingsordning. For json-ld/RDF/SPARQL, se [vurderingsordning-trekkordning-elev](DataProperties_L‐Z#vurderingsordning-trekkordning-elev) og [vurderingsordning-trekkordning-privatist](DataProperties_L‐Z#vurderingsordning-trekkordning-privatist)
* **@no:** vurderingsordning - trekkordning, elev
* **@en:** examination-and-assessment - draw-system, pupil
* **Defininsjon@no:**<br>Egenskap for fagkode, for å angi om faget er trekkfag eller om det er obligatorisk eksamen for elever
* **Definition@en:**<br>Property for "fagkode" (subject code) to determine whether the subject is "trekkfag" (subject which examination you were drawn out in) or whether it is "obligatorsik" (mandatory) exam for pupils
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:anyURI

### [[vurderingsordning-trekkordning-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-trekkordning-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/trekkordning](#vurderingsordningtrekkordning)
* **@no:** vurderingsordning - trekkordning, elev
* **@en:** examination-and-assessment - draw-system, pupil
* **Defininsjon@no:**<br>trekkordning som gjelder for elever i en fagkode
* **Definition@en:**<br>draw arrangement that applies to pupils in a subject code
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:anyURI

### [[vurderingsordning-trekkordning-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-trekkordning-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/trekkordning](#vurderingsordningtrekkordning)
* **@no:** vurderingsordning - trekkordning, privatist
* **@en:** examination-and-assessment - draw-system, external candidate
* **Defininsjon@no:**<br>trekkordning som gjelder for privatister i en fagkode
* **Definition@en:**<br>draw arrangement that applies to external candidates in a subject code
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:anyURI

### [[vurderingsordninger-kapittel|http://psi.udir.no/ontologi/kl06/vurderingsordninger-kapittel]]
Gjelder kun REST. For RDF/SPARQL, se hhv
- [vurderingsordning-standpunkt](#vurderingsordning-standpunkt)
- [vurderingsordning-eksamen-elev](#vurderingsordning-eksamen-elev)
- [vurderingsordning-eksamen-privatist](#vurderingsordning-eksamen-privatist)
- [vurderingsordning-eksamen-deltaker](#vurderingsordning-eksamen-deltaker)
- [vurderingsordning-sluttvurdering](#vurderingsordning-sluttvurdering)
- [vurderingsordning-modulvurdering](#vurderingsordning-modulvurdering)

Vi har valgt å bruke singularis-form av termen i REST-objektet "vurderingsordninger" i RDF-SPARQL. REST-objektet "vurderingsordning" (singularis) og RDF/SPARQL-egenskapen "vurderingsordning" inneholder et stort tekstfelt for alle aktuelle vurderingsordninger for en gitt læreplan, og dette feltet vil utgå ved et senere kontraktbrudd av APIet. I dag er dette feltet nedbrutt til de egenskapene som er gjengitt i listen over, og vi har som nevnt valgt å bruke singularis-formen i SPARQL. For REST finner vi de ulike objektene i listen over som underobjekter under objektet "vurderingsordninger" (da uten prefikset "vurderingsordninger-", og uten eventuelle postfikser som "-elever", "-privatister").
* **@no:** vurderingsordninger-kapittel
* **@en:** examination and assessment chapter
* **Defininsjon@no:**<br>Egenskap for læreplan (LK20) for vurderingsordnings-kapittelet (objekt med flere egenskaper)
* **Definition@en:**<br>Property for curriculum (LK20) to hold the examination-and-assessment chapter (object with more properties)
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** xsd:anyURI
* **Se også** egen artikkel om [vurderingsordninger-kapittel](DataProperties_L‐Z#vurderingsordninger-kapittel)

### [[yrkestittel|http://psi.udir.no/ontologi/kl06/yrkestittel]]
* **@no:** yrkestittel
* **@en:** professional title
* **Defininsjon@no:**<br>yrkestittel et programområde fører til
* **Definition@en:**<br>occupational title that a programme area leads to
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** rdf:langString
* **Se også** egen side om [[yrkestittel|property_yrkestittel]]
---
<br><br>
## ObjectProperties

> Noen av lenkene i "Range" eller "Se også/See also" er [[røde|denne artikkelen er ikke laget ennå]]. Det handler da om artikler om typer som er under produksjon. Se artikkelen _[Typing av en rekke objekter som ikke er typer i dag](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Typing-av-en-rekke-objekter-som-ikke-er-typer-i-dag)_ for å lese mer om disse. Vi oppdaterer disse utover våren 2023.


