> Se også [[liste-over-alle-typene-i-Grep]] (side under arbeid)
# Liste over alle egenskaper (properties) i Grep
Nedenfor har vi listet opp alle egenskapene som brukes av typene/klassene i Greps datamodell. Vær oppmerksom på at vi i tabellen nedenfor har skilt mellom "object properties" og "data properties", slik de vil sorteres når vi implementerer en ontologi for Grep. Dette skillet kan forklares slik:
* DataProperty:<br>Egenskap som har en datatype som "range"
* ObjectProperty:<br>Egenskap som har ett eller flere objekter i datamodellen som "range"

Tabellen er ordnet slik (fra venstre kolonne):
* Egenskap (med uri)
* Label@no<br>Etikett for egenskapen på norsk
* Label@en<br>Etikett for egenskapen på engelsk
* Domain
* Range
* See also<br>Lenke til mer informasjon (for noen egenskaper)

## Et alternativ til denne oversikten - prøv SPARQL
I SPARQL-endepunktet vårt, har vi nå laget et repo i Beta-miljøet vårt med et utkast til ontologi for Grep. Her finner du blant annet oversikt over alle klasser og egenskaper, samt beskrivelse/definisjon av disse. Gå til https://sparql-beta-data.udir.no/sparql og velg repositoriet "Ontologi", etter at du har lest Greps SPARQL-wiki-artikkel [Ontologi for Grep](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Ontologi-for-Grep).



## DataProperties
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
* **Range:** xsd:intieger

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
* **Domain:** [[kjerneelement_lk20|type_lkerneelement_lk20]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]]
* **Range:** rdf:langString

### [[formaal|http://psi.udir.no/ontologi/kl06/formaal]]
* **@no:** formål
* **@en:** purpose-chapter
* **Defininsjon@no:**<br>Egenskap for "laereplan" for formålskapittelet i læreplanen
* **Definition@en:**<br>Property for "laereplan" (curriculum) to hold the "formaal" (purpose) chapter of the curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** 

### [[globalt-verb|http://psi.udir.no/ontologi/kl06/globalt-verb]]
* **@no:** globalt verb
* **@en:** global verb
* **Defininsjon@no:**<br>Egenskap for "verb_lk20" for å angi om verbet kan være assosiert til alle verb i kompetansemål (LK20) – hvis ikke, at det kun er gjelder for til tilhørende kompetansemål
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

### [[|http://psi.udir.no/ontologi/kl06/]]
* **@no:** 
* **@en:** 
* **Defininsjon@no:**<br>
* **Definition@en:**<br>
* **Domain:** [[|type_]]
* **Range:** 

### [[|http://psi.udir.no/ontologi/kl06/]]
* **@no:** 
* **@en:** 
* **Defininsjon@no:**<br>
* **Definition@en:**<br>
* **Domain:** [[|type_]]
* **Range:** 

### [[|http://psi.udir.no/ontologi/kl06/]]
* **@no:** 
* **@en:** 
* **Defininsjon@no:**<br>
* **Definition@en:**<br>
* **Domain:** [[|type_]]
* **Range:** 

### [[|http://psi.udir.no/ontologi/kl06/]]
* **@no:** 
* **@en:** 
* **Defininsjon@no:**<br>
* **Definition@en:**<br>
* **Domain:** [[|type_]]
* **Range:** 

### [[|http://psi.udir.no/ontologi/kl06/]]
* **@no:** 
* **@en:** 
* **Defininsjon@no:**<br>
* **Definition@en:**<br>
* **Domain:** [[|type_]]
* **Range:** 

### [[|http://psi.udir.no/ontologi/kl06/]]
* **@no:** 
* **@en:** 
* **Defininsjon@no:**<br>
* **Definition@en:**<br>
* **Domain:** [[|type_]]
* **Range:** 

### [[|http://psi.udir.no/ontologi/kl06/]]
* **@no:** 
* **@en:** 
* **Defininsjon@no:**<br>
* **Definition@en:**<br>
* **Domain:** [[|type_]]
* **Range:** 

### [[|http://psi.udir.no/ontologi/kl06/]]
* **@no:** 
* **@en:** 
* **Defininsjon@no:**<br>
* **Definition@en:**<br>
* **Domain:** [[|type_]]
* **Range:** 

