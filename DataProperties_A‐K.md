> [Tilbake til oversikten](liste_properties)

### [[aarstimer|http://psi.udir.no/ontologi/kl06/aarstimer]]
* **@no:** årstimer
* **@en:** school year hours
* **Definisjon@no:**<br>antall timer (60 min.-enheter) som er tildelt et programområde for et undervisningsår
* **Definition@en:**<br>number of hours (60-minute units) allocated to a programme area for one school year
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:integer

### [[aarstimer-doeve-og-tunghoerte|http://psi.udir.no/ontologi/kl06/aarstimer-doeve-og-tunghoerte]]
* **@no:** årstimer døve og tunghørte
* **@en:** school year hours deaf and hard of hearing
* **Defininsjon@no:**<br>antall timer (60 min.-enheter) som er tildelt et programområde for et undervisningsår for døve og tunghørte
* **Definition@en:**<br>number of hours (60-minute units) allocated to a programme area for one school year for the deaf and hard of hearing
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:integer

### [[aarstimer-samisk|http://psi.udir.no/ontologi/kl06/aarstimer-samisk]]
* **@no:** årstimer samisk
* **@en:** school year hours sami
* **Defininsjon@no:**<br>antall timer (60 min.-enheter) som er tildelt et programområde for et undervisningsår for elever som følger Kunnskapsløftet samisk
* **Definition@en:**<br>number of hours (60-minute units) allocated to a programme area for one school year for pupils who follow the Knowledge Promotion Sami
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:integer

### [[aarstimer-formgivningsfag|http://psi.udir.no/ontologi/kl06/aarstimer-formgivningsfag]]
* **@no:** årstimer-formgivningsfag
* **@en:** school year hours - art, craft and design
* **Defininsjon@no:**<br>antall timer (60 min.-enheter) som er tildelt et programområde for et undervisningsår for formgivningsfag
* **Definition@en:**<br>number of hours (60-minute units) allocated to a programme area for one school year for design subjects
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:integer

### [[beskrivelse|http://psi.udir.no/ontologi/kl06/beskrivelse]]
For hovedområder, programfag og kjerneelementer er det teksten i læreplanen, for verb og ordforklaringer forklaringen, og for kodeverdier som sensur og oppgave navnet.
* **@no:** beskrivelse
* **@en:** description
* **Defininsjon@no:**<br>beskrivelse av en ressurs, ofte som enkel HTML-streng
* **Definition@en:**<br>description of a resource, often as a simple HTML string
* **Domain:** flere typer (se definisjonen)
* **Range:** rdf:langString

### [[cefr|http://psi.udir.no/ontologi/kl06/cefr]]
* **@no:** CEFR
* **@en:** CEFR
* **Defininsjon@no:**<br>nivå etter CEFR-rammeverket som et språknivå svarer til
* **Definition@en:**<br>level according to the CEFR framework that a language level corresponds to
* **Merknad@no:**<br>Eksempel: A1.
* **Domain:** [[spraaknivaa|type_spraaknivaa]]
* **Range:** xsd:string

### [[fagets-relevans|http://psi.udir.no/ontologi/kl06/fagets-relevans]]
* **@no:** fagets relevans
* **@en:** the subject's relevance
* **Defininsjon@no:**<br>avsnitt om fagets relevans i kapittelet om faget i en læreplan (LK20)
* **Definition@en:**<br>section on the relevance of the subject in the chapter on the subject in a curriculum (LK20)
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString

### [[fastsatt-dato|http://psi.udir.no/ontologi/kl06/fastsatt-dato]]
* **@no:** fastsatt dato
* **@en:** determination date
* **Defininsjon@no:**<br>dato en læreplan er fastsatt som forskrift
* **Definition@en:**<br>date a curriculum was adopted as a regulation
* **Domain:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** xsd:dateTime

### [[fastsettelsestekst|http://psi.udir.no/ontologi/kl06/fastsettelsestekst]]
* **@no:** fastsettelsestekst
* **@en:** determination-text
* **Defininsjon@no:**<br>informasjon om hvem som har fastsatt en læreplan og om det finnes spesielle begrensninger for hvem som kan bruke den
* **Definition@en:**<br>information about who adopted a curriculum and whether there are special restrictions on who can use it
* **Domain:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString

### [[forklaring|http://psi.udir.no/ontologi/kl06/forklaring]]
* **@no:** forklaring
* **@en:** explanation
* **Defininsjon@no:**<br>pedagogisk tekst skrevet av læreplanforfatterne eller de som forvalter læreplanen, som ikke er en del av forskriftsteksten
* **Definition@en:**<br>educational text written by the curriculum authors or those who manage the curriculum, which is not part of the regulation text
* **Merknad@no:**<br>Brukes av kjerneelement (LK20) og kompetansemål (LK20).
* **Domain:** [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]]
* **Range:** rdf:langString

### [[formaal|http://psi.udir.no/ontologi/kl06/formaal]]
* **@no:** formål
* **@en:** purpose-chapter
* **Defininsjon@no:**<br>formålskapittel i en læreplan (LK06)
* **Definition@en:**<br>purpose chapter in a curriculum (LK06)
* **Merknad@no:**<br>Finnes på alle læreplaner i LK06.
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[globalt-verb|http://psi.udir.no/ontologi/kl06/globalt-verb]]
* **@no:** globalt verb
* **@en:** global verb
* **Defininsjon@no:**<br>angivelse av om et verb kan knyttes til alle verb i kompetansemål (LK20) eller bare gjelder tilhørende kompetansemål
* **Definition@en:**<br>indication of whether a verb can be associated with all verbs in competence aims (LK20) or only applies to the associated competence aims
* **Domain:** [[verb_lk20|type_verb_lk20]]
* **Range:** xsd:boolean

<!-- Egentlig ObjectProperty??? -->
### [[grep-type|http://psi.udir.no/ontologi/kl06/grep-type]]
* **@no:** grep-type
* **@en:** grep-type
* **Defininsjon@no:**<br>type i Greps datamodell et element har
* **Definition@en:**<br>type in Grep's data model that an element has
* **Merknad@no:**<br>Verdien er en lenke til detaljert informasjon om typen.
* **Domain:** [[ALLE TYPER|liste-over-alle-typene-i-Grep]]
* **Range:** xsd:anyURI

### [[grunnleggende-ferdigheter-digitale|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-digitale]]
* **@no:** grunnleggende ferdigheter, digitale
* **@en:** basic skills, digital
* **Defininsjon@no:**<br>avsnitt om digitale ferdigheter i faget i en læreplan
* **Definition@en:**<br>section on digital skills in the subject in a curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-fritekst|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-fritekst]]
* **@no:** grunnleggende ferdigheter, fritekst
* **@en:** basic skills, freetext
* **Defininsjon@no:**<br>hele kapittelet om grunnleggende ferdigheter i en læreplan (LK06) der beskrivelsen av de enkelte ferdighetene avviker fra malen
* **Definition@en:**<br>the whole chapter on basic skills in a curriculum (LK06) where the description of the individual skills deviates from the template
* **Merknad@no:**<br>Brukes når noen av ferdighetene er slått sammen, og ved tekstgjengivelse av læreplanen som fastsatt tekst.
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-innledning|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-innledning]]
* **@no:** grunnleggende ferdigheter, innledning
* **@en:** basic-skills-introduction
* **Defininsjon@no:**<br>innledning til kapittelet om grunnleggende ferdigheter i en læreplan
* **Definition@en:**<br>introduction to the chapter on basic skills in a curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-lese|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-lese]]
* **@no:** grunnleggende ferdigheter, lese
* **@en:** basic skills, reading skills
* **Defininsjon@no:**<br>avsnitt om å kunne lese i faget i en læreplan
* **Definition@en:**<br>section on reading in the subject in a curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-muntlig|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-muntlig]]
* **@no:** grunnleggende ferdigheter, muntlig
* **@en:** basic skills, oral skills
* **Defininsjon@no:**<br>avsnitt om muntlige ferdigheter i faget i en læreplan
* **Definition@en:**<br>section on oral skills in the subject in a curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-regne|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-regne]]
* **@no:** grunnleggende ferdigheter, regne
* **@en:** basic skills, numeracy
* **Defininsjon@no:**<br>avsnitt om å kunne regne i faget i en læreplan
* **Definition@en:**<br>section on numeracy in the subject in a curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-skriftlig|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-skriftlig]]
* **@no:** grunnleggende ferdigheter, skriftlig
* **@en:** basic skills, writing skills
* **Defininsjon@no:**<br>avsnitt om å kunne skrive i faget i en læreplan
* **Definition@en:**<br>section on writing in the subject in a curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-skrive|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-skrive]]
* **@no:** grunnleggende ferdigheter, skrive
* **@en:** basic skills, writing skills
* **Defininsjon@no:**<br>avsnitt om å kunne skrive i faget i en læreplan (LK20)
* **Definition@en:**<br>section on writing in the subject in a curriculum (LK20)
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString

### [[gyldig-fra|http://psi.udir.no/ontologi/kl06/gyldig-fra]]
* **@no:** gyldig fra
* **@en:** valid from
* **Defininsjon@no:**<br>første gyldige dato for et element
* **Definition@en:**<br>first date on which an element is valid
* **Merknad@no:**<br>Brukes av flere typer elementer.
* **Domain:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[fagkode|type_fagkode]], [[mernad|type_merknad]]
* **Range:** xsd:dateTime

### [[gyldig-til|http://psi.udir.no/ontologi/kl06/gyldig-til]]
* **@no:** gyldig-til
* **@en:** valid until
* **Defininsjon@no:**<br>siste gyldige dato for et element
* **Definition@en:**<br>last date on which an element is valid
* **Merknad@no:**<br>Brukes av flere typer elementer.
* **Domain:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[fagkode|type_fagkode]], [[mernad|type_merknad]]
* **Range:** xsd:dateTime

### [[hoeyeste-nivaa|http://psi.udir.no/ontologi/kl06/hoeyeste-nivaa]]
Denne forekommer kun i REST. For RDF/SPARQL, se [vurderingsordning-hoeyeste-nivaa-elev](DataProperties_L‐Z#vurderingsordning-hoeyeste-nivaa-elev) og [vurderingsordning-hoeyeste-nivaa-privatist](DataProperties_L‐Z#vurderingsordning-hoeyeste-nivaa-privatist)
* **@no:** høyeste nivå
* **@en:** highest-level
* **Defininsjon@no:**<br>Egenskap for fagkode, og objektet vurderingsordning for å angi om den representerer høyeste nivå
* **Definition@en:**<br>Attribute for "fagkode" (subject code) and its object 'vurderingsordning' (examination-and-assessment) to specify whether it represents the highest level for pupils and apprentices
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### [[hovedomraade-fritekst|http://psi.udir.no/ontologi/kl06/hovedomraade-fritekst]]
* **@no:** hovedområde fritekst
* **@en:** main area, freetext
* **Defininsjon@no:**<br>hovedområdekapittel i en læreplan (LK06) slik det er fastsatt der kapittelet avviker fra malen eller ikke lar seg beskrive i Greps datamodell
* **Definition@en:**<br>main area chapter in a curriculum (LK06) as it was adopted, where the chapter deviates from the template or cannot be described in Grep's data model
* **Merknad@no:**<br>Når den er brukt, erstatter den hovedomraade-tittel og hovedomraade-beskrivelse.
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[hovedomraade-innledning|http://psi.udir.no/ontologi/kl06/hovedomraade-innledning]]
* **@no:** hovedomraade innledning
* **@en:** main area introduction
* **Defininsjon@no:**<br>innledning til hovedområdekapittelet i en læreplan
* **Definition@en:**<br>introduction to the main area chapter in a curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[id|http://psi.udir.no/ontologi/kl06/id]]
* **@no:** id
* **@en:** id
* **Defininsjon@no:**<br>unik identifikator for et element, enten som uuid eller lik en uri eller psi
* **Definition@en:**<br>unique identifier for an element, either as a uuid or equal to a uri or psi
* **Merknad@no:**<br>Vi anbefaler å bruke uri som identifikator. Brukes av alle elementer.
* **Domain:** [[ALLE TYPER|liste-over-alle-typene-i-Grep]]
* **Range:** xsd:string

### [[iso-639-2-kode|http://psi.udir.no/ontologi/kl06/iso-639-2-kode]]
* **@no:** iso-639-2-kode
* **@en:** iso-639-2-code
* **Defininsjon@no:**<br>språk en fagkode for et språkfag handler om, angitt med en verdi fra navnerommet http://psi.oasis-open.org/iso/639#
* **Definition@en:**<br>language that a subject code for a language subject is about, given as a value from the namespace http://psi.oasis-open.org/iso/639#
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:anyURI

### [[kan-knyttes-til-fag|http://psi.udir.no/ontologi/kl06/kan-knyttes-til-fag]]
* **@no:** kan knyttes til fag
* **@en:** can be connected to subject code
* **Defininsjon@no:**<br>angivelse av at en merkelapp kan brukes på fagkoder
* **Definition@en:**<br>indication that a tag can be used for subject codes
* **Domain:** [[merkelapp|type_merkelapp]]
* **Range:** xsd:boolean

### [[kan-knyttes-til-laereplan|http://psi.udir.no/ontologi/kl06/kan-knyttes-til-laereplan]]
* **@no:** kan knyttes til læreplan
* **@en:** tag can be connected to curriculum
* **Defininsjon@no:**<br>angivelse av at en merkelapp kan brukes på læreplaner
* **Definition@en:**<br>indication that a tag can be used for curricula
* **Domain:** [[merkelapp|type_merkelapp]]
* **Range:** xsd:boolean

### [[kan-knyttes-til-programomraade|http://psi.udir.no/ontologi/kl06/kan-knyttes-til-programomraade]]
* **@no:** kan knyttes til programområde
* **@en:** tag can be connected to programme areas
* **Defininsjon@no:**<br>angivelse av at en merkelapp kan brukes på programområder
* **Definition@en:**<br>indication that a tag can be used for programme areas
* **Domain:** [[merkelapp|type_merkelapp]]
* **Range:** xsd:boolean

### [[kode|http://psi.udir.no/ontologi/kl06/kode]]
* **@no:** kode
* **@en:** code
* **Defininsjon@no:**<br>unik identifikator for et element i navnerommet
* **Definition@en:**<br>unique identifier for an element in the namespace
* **Merknad@no:**<br>Brukes av alle typer i Greps datamodell.
* **Domain:** [[ALLE TYPER|liste-over-alle-typene-i-Grep]]
* **Range:** xsd:string

### [[kompetansemaal-innledning|http://psi.udir.no/ontologi/kl06/kompetansemaal-innledning]]
* **@no:** kompetansemål innledning
* **@en:** competence aim, introduction
* **Defininsjon@no:**<br>innledning til kompetansemålkapittelet i en læreplan
* **Definition@en:**<br>introduction to the competence aim chapter in a curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[kortform|http://psi.udir.no/ontologi/kl06/kortform]]
* **@no:** kortform
* **@en:** abbreviation
* **Defininsjon@no:**<br>tittel på høyst 30 tegn for et element
* **Definition@en:**<br>title of at most 30 characters for an element
* **Merknad@no:**<br>Er ment for utskrift på skjemaer som vitnemål. Brukes av flere typer elementer.
* **Domain:** [[fagkategori|type_fagkategori]], [[merknad|type_merknad]], [[fagtype|type_fagtype]], [[aarstrinn|type_aarstrinn]], [[spraaknivaa|type_spraaknivaa]], [[utdanningsprogram|type_utdanningsprogram]], [[semester|type_semester]], [[fagkode|type_fagkode]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[laereplan_lk20|type_laereplan_lk20]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]]
* **Range:** rdf:langString

### [[krav-om-vedlegg|http://psi.udir.no/ontologi/kl06/krav-om-vedlegg]]
* **@no:** krav om vedlegg
* **@en:** requirement for attachment
* **Defininsjon@no:**<br>angivelse av om det er krav til vedlegg til vitnemålet knyttet til informasjonen i en merknad
* **Definition@en:**<br>indication of whether there is a requirement for an attachment to the diploma linked to the information in a note
* **Domain:** [[merknad|type_merknad]]
* **Range:** xsd:boolean

