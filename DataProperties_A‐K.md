> [Tilbake til oversikten](liste_properties)

### [[aarstimer|http://psi.udir.no/ontologi/kl06/aarstimer]]
* **@no:** årstimer
* **@en:** school year hours
* **Definisjon@no:**<br>Egenskap for programområde for å angi hvor mange timer (60 min.-enheter) det er tildelt for et undervisningsår
* **Definition@en:**<br>Attribute for "programomraade" (program area) to specify how many hours (60 min-units) allocated for one school year
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:integer

### [[aarstimer-doeve-og-tunghoerte|http://psi.udir.no/ontologi/kl06/aarstimer-doeve-og-tunghoerte]]
* **@no:** årstimer døve og tunghørte
* **@en:** school year hours deaf and hard of hearing
* **Defininsjon@no:**<br>Egenskap for programområde for å angi hvor mange timer (60 min.-enheter) det er tildelt for et undervisningsår for døve og tunghørte.
* **Definition@en:**<br>Attribute for "programomraade" (program area) to specify how many hours (60 min-units) allocated for one school year for the deaf and hard-of-hearing
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:integer

### [[aarstimer-samisk|http://psi.udir.no/ontologi/kl06/aarstimer-samisk]]
* **@no:** årstimer samisk
* **@en:** school year hours sami
* **Defininsjon@no:**<br>Egenskap for programområde for å angi hvor mange timer (60 min.-enheter) det er tildelt for et undervisningsår for elever som følger Kunnskapsløftet samisk
* **Definition@en:**<br>Attribute for "programomraade" (program area) to specify how many hours (60 min-units) allocated for one school year for students who follow the Knowledge Promotion - Sami
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:integer

### [[aarstimer-formgivningsfag|http://psi.udir.no/ontologi/kl06/aarstimer-formgivningsfag]]
* **@no:** årstimer-formgivningsfag
* **@en:** school year hours - art, craft and design
* **Defininsjon@no:**<br>Egenskap for programområde for å angi hvor mange timer (60 min.-enheter) det er tildelt for et undervisningsår for forgivingsfag
* **Definition@en:**<br>Attribute for "programomraade" (program area) to specify how many hours (60 min-units) allocated for one school year for Art, Craft and Design Studies
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:integer

### [[cefr|http://psi.udir.no/ontologi/kl06/cefr]]
* **@no:** CEFR
* **@en:** CEFR
* **Defininsjon@no:**<br>Egenskap for "spraakninaa" som angir et nivå etter CEFR-rammeverket, (f.eks "A1")
* **Definition@en:**<br>Property for "spraakninaa" (language level) indicating a level according to the CEFR framework, (e.g. "A1")
* **Domain:** [[spraaknivaa|type_spraaknivaa]]
* **Range:** xsd:string

### [[fagets-relevans|http://psi.udir.no/ontologi/kl06/fagets-relevans]]
* **@no:** fagets relevans
* **@en:** the subject's relevance
* **Defininsjon@no:**<br>Fritekstfelt for objektet "fagets-relevans-og-verdier" i (LK20) læreplanens "om-faget-kapittel"
* **Definition@en:**<br>Free text field for the object "subject-relevance-and-values" in the (LK20) curriculum's "about-the-subject-chapter"
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString

### [[fastsatt-dato|http://psi.udir.no/ontologi/kl06/fastsatt-dato]]
* **@no:** fastsatt dato
* **@en:** determination date
* **Defininsjon@no:**<br>Egenskap for læreplan for å angi dato for når læreplanen er fastsatt som forskrift
* **Definition@en:**<br>Attribute for "laereplan" and "laereplan_lk20" (curriculum) to specify the date the curriculum is established as a regulation
* **Domain:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** xsd:dateTime

### [[fastsettelsestekst|http://psi.udir.no/ontologi/kl06/fastsettelsestekst]]
* **@no:** fastsettelsestekst
* **@en:** determination-text
* **Defininsjon@no:**<br>Fritekstfelt for læreplan for informasjon om hvem som har fastsatt læreplanen og om det finnes spesielle begrensninger for hvem som kan benytte læreplanen
* **Definition@en:**<br>Free text field for "laereplan" and "laereplan_lk20" (curriculum) to hold information about who has established the curriculum and there are special restrictions on who can use use it
* **Domain:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString

### [[forklaring|http://psi.udir.no/ontologi/kl06/forklaring]]
* **@no:** forklaring
* **@en:** explanation
* **Defininsjon@no:**<br>Egenskap for kjerneelement_lk20 og kompetansemaal_lk20 for å holde en pedagogisk tekst som ikke er en del av forskrifsteksten, men skrevet av læreplanforfatterne eller de som forvalter læreplanen
* **Definition@en:**<br>Attribute for kjerneelement_lk20 (core-element_lk20) and kompetansemaal_lk20 (competence-aim-lk20) for keeping a pedagogical text that is not part of the regulatory text, but written by the curriculum authors or those who manage the curriculum
* **Domain:** [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]]
* **Range:** rdf:langString

### [[formaal|http://psi.udir.no/ontologi/kl06/formaal]]
* **@no:** formål
* **@en:** purpose-chapter
* **Defininsjon@no:**<br>Egenskap for "laereplan" for formålskapittelet i læreplanen
* **Definition@en:**<br>Property for "laereplan" (curriculum) to hold the "formaal" (purpose) chapter of the curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[globalt-verb|http://psi.udir.no/ontologi/kl06/globalt-verb]]
* **@no:** globalt verb
* **@en:** global verb
* **Defininsjon@no:**<br>Egenskap for "verb_lk20" for å angi om verbet kan være assosiert til alle verb i kompetansemål (LK20) – hvis ikke, at det kun gjelder tilhørende kompetansemål
* **Definition@en:**<br>Property for "verb_lk20" to indicate whether the verb can be associated with all verbs in competence aim (LK20) - if not, that it only applies to associated competence aim
* **Domain:** [[verb_lk20|type_verb_lk20]]
* **Range:** xsd:boolean

<!-- Egentlig ObjectProperty??? -->
### [[grep-type|http://psi.udir.no/ontologi/kl06/grep-type]]
* **@no:** grep-type
* **@en:** grep-type
* **Defininsjon@no:**<br>Egenskap for alle elementer for å angi hvilken type element det er i datamodellen til Grep (ontologi), der verdien er en lenke til detaljert informasjon om typen
* **Definition@en:**<br>Attribute for all elements to specify what type the element is in Greps's data model (ontology), whose value is a link to detailed information about the type
* **Domain:** [[ALLE TYPER|liste-over-alle-typene-i-Grep]]
* **Range:** xsd:anyURI

### [[grunnleggende-ferdigheter-digitale|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-digitale]]
* **@no:** grunnleggende ferdigheter, digitale
* **@en:** basic skills, digital
* **Defininsjon@no:**<br>Fritekstfelt for "laereplan" for avsnittet om digitale ferdigheter i faget
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum) to hold the section on "grunnleggende-ferdigheter-digitale" (digital skills) in the subject
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-fritekst|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-fritekst]]
* **@no:** grunnleggende ferdigheter, fritekst
* **@en:** basic skills, freetext
* **Defininsjon@no:**<br>Fritekstfelt for læreplan for å gjengi hele kapittelet om grunnleggende ferdigheter der beskrivelsen av de enkelte ferdighetene avviker fra malen ved at noen av dem er slått sammen; ved tekstgjengivelse av læreplanen som fastsatt tekst, skal denne (når den er brukt) erstatte de fem spesifikke beskrivelsene.
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum) to store the entire chapter on basic skills where the description of the individual skills deviate from the template by any of them have been merged; the text representation of the curriculum as determined text, this (when used) will replace the five specific descriptions.
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-innledning|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-innledning]]
* **@no:** grunnleggende ferdigheter, innledning
* **@en:** basic-skills-introduction
* **Defininsjon@no:**<br>Fritekstfelt for "laereplan" for innledningen til kapittelet om grunnleggende ferdigeter i læreplanen
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum) to hold "grunnleggende-ferdigheter-innledning" (the introduction of basic skills) in the curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-lese|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-lese]]
* **@no:** grunnleggende ferdigheter, lese
* **@en:** basic skills, reading skills
* **Defininsjon@no:**<br>Fritekstfelt for "laereplan" for avsnittet om å kunne lese i faget
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum) to hold the section on "grunnleggende-ferdigheter-lese" (reading skills) in the subject
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-muntlig|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-muntlig]]
* **@no:** grunnleggende ferdigheter, muntlig
* **@en:** basic skills, oral skills
* **Defininsjon@no:**<br>Fritekstfelt for læreplan for avsnittet om muntlige ferdigheter i faget
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum) to hold the section on "grunnleggende-ferdigheter-muntlig" (oral skills) in the subject
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-regne|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-regne]]
* **@no:** grunnleggende ferdigheter, regne
* **@en:** basic skills, numeracy
* **Defininsjon@no:**<br>Fritekstfelt for læreplan for avsnittet om å kunne regne i faget
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum) to hold the section on "grunnleggende-ferdigheter-regne" (numeracy) in the subject
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[grunnleggende-ferdigheter-skriftlig|http://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-skriftlig]]
* **@no:** grunnleggende ferdigheter, skriftlig
* **@en:** basic skills, writing skills
* **Defininsjon@no:**<br>Fritekstfelt for læreplan for avsnittet om å kunne skrive i faget
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum) to hold the section on "grunnleggende-ferdigheter-skriftlig" (writing skills) in the subject
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[gyldig-fra|http://psi.udir.no/ontologi/kl06/gyldig-fra]]
* **@no:** gyldig fra
* **@en:** valid from
* **Defininsjon@no:**<br>Egenskap for flere typer elementer for å angi fra når elementet er gyldig
* **Definition@en:**<br>Attribute for several types of elements to specify from the date the element is valid
* **Domain:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[fagkode|type_fagkode]], [[mernad|type_merknad]]
* **Range:** xsd:dateTime

### [[gyldig-til|http://psi.udir.no/ontologi/kl06/gyldig-til]]
* **@no:** gyldig-til
* **@en:** valid until
* **Defininsjon@no:**<br>Egenskap for flere typer elementer for å angi siste dato elementet er gyldig
* **Definition@en:**<br>Attribute for several types of elements to specify the last date the element is valid
* **Domain:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[fagkode|type_fagkode]], [[mernad|type_merknad]]
* **Range:** xsd:dateTime

### [[hoeyeste-nivaa|http://psi.udir.no/ontologi/kl06/hoeyeste-nivaa]]
Denne forekommer kun i REST. For RDF/SPARQL, se [vurderingsordning-hoeyeste-nivaa-elev](DataProperties_L‐Z#vurderingsordning-hoeyeste-nivaa-elev) og [vurderingsordning-hoeyeste-nivaa-privatist](DataProperties_L‐Z#vurderingsordning-hoeyeste-nivaa-privatist)
* **@no:** høyeste nivå
* **@en:** highest-level
* **Defininsjon@no:**<br>Egenskap for fagkode, og objektet vurderingsordning for å angi om den representerer høyeste nivå
* **Definition@en:**<br>Attribute for "fagkode" (subject code) and its object 'vurderingsordning' (examination-and-assesment) to specify whether it represents the highest level for pupils and apprentices
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### [[hovedomraade-fritekst|http://psi.udir.no/ontologi/kl06/hovedomraade-fritekst]]
* **@no:** hovedområde fritekst
* **@en:** main area, freetext
* **Defininsjon@no:**<br>Fritekstfelt for læreplan for å gjenskape hovedområdekapittelet slik den er fastsatt i de tilfellene denne avviker fra malen/ikke lar seg beskrive ved hjelp av Greps datamodell (skal når den er brukt, erstatte hovedomraade-tittel og hovedomraade-beskrivelse)
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum) to recreate main area chapter as established in those cases this deviate from the template / can not be describe using Grep's data model (if used, please replace the "hovedomraade-tittel" (main area title) and the "hovedomraade-beskrivelse" (main area-description))
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[hovedomraade-innledning|http://psi.udir.no/ontologi/kl06/hovedomraade-innledning]]
* **@no:** hovedomraade innledning
* **@en:** main area introduction
* **Defininsjon@no:**<br>Fritekstfelt for læreplan for innledningen til hovedområdekapittelet i læreplanen
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum) to hold the introduction on main areas of the curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[id|http://psi.udir.no/ontologi/kl06/id]]
* **@no:** id
* **@en:** id
* **Defininsjon@no:**<br>Egenskap for alle elementer for å angi en unik identifikator, enten som uuid, eller likt som en uri eller psi (vi anbefaler bruk av uri som identifikator)
* **Definition@en:**<br>Attribute for all elements to provide a unique identifier, either as UUID, or equally as a "uri" or "psi" (we recomand uri as a identifier)
* **Domain:** [[ALLE TYPER|liste-over-alle-typene-i-Grep]]
* **Range:** xsd:string

### [[iso-639-2-kode|http://psi.udir.no/ontologi/kl06/iso-639-2-kode]]
* **@no:** iso-639-2-kode
* **@en:** iso-639-2-code
* **Defininsjon@no:**<br>Egenskap for fagkoder for språkfag for å angi hvilket språk det handler om. Verdier fra navnerommet http://psi.oasis-open.org/iso/639#
* **Definition@en:**<br>Property for subject codes for language subjects to indicate which language it is about. Values from the namespace http://psi.oasis-open.org/iso/639#
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:anyURI

### [[kan-knyttes-til-fag|http://psi.udir.no/ontologi/kl06/kan-knyttes-til-fag]]
* **@no:** kan knyttes til fag
* **@en:** can be connected to subject code
* **Defininsjon@no:**<br>Egenskap for merkelapp for å angi at den kan benyttes for fagkoder
* **Definition@en:**<br>Attribute for "merkelapp" (tag) to specify that it can be used for "fagkode" (subject codes)
* **Domain:** [[merkelapp|type_merkelapp]]
* **Range:** xsd:boolean

### [[kan-knyttes-til-laereplan|http://psi.udir.no/ontologi/kl06/kan-knyttes-til-laereplan]]
* **@no:** kan knyttes til læreplan
* **@en:** tag can be connected to curriculum
* **Defininsjon@no:**<br>Egenskap for merkelapp for å angi at den kan benyttes for læreplaner
* **Definition@en:**<br>Attribute for "merkelapp" (tag) to specify that it can be used for "laereplan" (curricula)
* **Domain:** [[merkelapp|type_merkelapp]]
* **Range:** xsd:boolean

### [[kan-knyttes-til-programomraade|http://psi.udir.no/ontologi/kl06/kan-knyttes-til-programomraade]]
* **@no:** kan knyttes til programområde
* **@en:** tag can be connected to programme areas
* **Defininsjon@no:**<br>Egenskap for merkelapp for å angi at den kan benyttes for programområder
* **Definition@en:**<br>Attribute for "merkelapp" (tag) to specify that it can be used for "programomraade" (programme areas)
* **Domain:** [[merkelapp|type_merkelapp]]
* **Range:** xsd:boolean

### [[kode|http://psi.udir.no/ontologi/kl06/kode]]
* **@no:** kode
* **@en:** code
* **Defininsjon@no:**<br>Egenskap for alle typer i Greps datamodell for å angi en unik identifikator i dette navnerommet
* **Definition@en:**<br>Attribute for all types in Grep's data model to provide a unique identifier in this namespace
* **Domain:** [[ALLE TYPER|liste-over-alle-typene-i-Grep]]
* **Range:** xsd:string

### [[kompetansemaal-innledning|http://psi.udir.no/ontologi/kl06/kompetansemaal-innledning]]
* **@no:** kompetansemål innledning
* **@en:** competence aim, introduction
* **Defininsjon@no:**<br>Fritekstfelt for "laereplan" for å lagre innledningen til kompetansemålkapittelet i læreplanen
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum) to hold the introduction on the competence aim chapter
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[kortform|http://psi.udir.no/ontologi/kl06/kortform]]
* **@no:** kortform
* **@en:** abbreviation
* **Defininsjon@no:**<br>Egenskap for flere typer elementer for å gi en tittel som ikke overstiger 30 tegn, av hensyn til utskrift på formular som f.eks. vitnemål
* **Definition@en:**<br>Attribute for several types of elements to give a title not exceeding 30 characters, for reasons of printing on form, like diploma
* **Domain:** [[fagkategori|type_fagkategori]], [[merknad|type_merknad]], [[fagtype|type_fagtype]], [[aarstrinn|type_aarstrinn]], [[spraaknivaa|type_spraaknivaa]], [[utdanningsprogram|type_utdanningsprogram]], [[semester|type_semester]], [[fagkode|type_fagkode]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[laereplan_lk20|type_laereplan_lk20]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]]
* **Range:** rdf:langString

### [[krav-om-vedlegg|http://psi.udir.no/ontologi/kl06/krav-om-vedlegg]]
* **@no:** krav om vedlegg
* **@en:** requirement for attachment
* **Defininsjon@no:**<br>Egenskap for Merknad (fag- og vitnemålsmerknader) for å angi om det er krav til vedlegg til vitnemålet knyttet til informasjonen i merknaden
* **Definition@en:**<br>Property for Merknad (Note) (subject and diploma notes) to indicate whether there is a requirement for an attachment to the diploma related to the information in the note
* **Domain:** [[merknad|type_merknad]]
* **Range:** xsd:boolean

