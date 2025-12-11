> Tilbake til [[Liste over egenskaper|liste_properties]]

# Liste over alle properties/egenskaper i Grep

For å sikre at denne oversikten er rask og lesbar, har vi delt opp egenskapene i to lister basert på typen data de håndterer. Dette skillet er basert på en OWL-ontologi som er laget for Grep:

### 1. [DataProperties](#gårretttil) (denne siden)
**DataProperties** er egenskaper som peker på en konkret verdi (bokstav, tall, dato eller boolske verdier).
* *Eksempler: Antall årstimer, om fag har eksamen (ja/nei), dato for fastsettelse.

### 2. [[Grep ObjectProperties]]
**ObjectProperties** er egenskaper som peker på (kobler seg til) andre objekter/typer i Grep-strukturen.
* *Eksempler: Hvilket årstrinn et kompetansemål tilhører, hvilken fagkode som erstatter en annen.*
* **[[Gå til listen over ObjectProperties|ObjectProperties]]**

Hver egenskap er beskrevet slik:
* Egenskap (med uri)
* Label@no: _Etikett for egenskapen på norsk_
* Label@en: _Etikett for egenskapen på engelsk_
* Definisjon@no: _Definisjon for egenskapen på norsk_
* Definition@en: _English definition of the property_
* Domain: _Domene_
* Range*: _Dataområde_
* Se også/See also: _Lenke til mer informasjon eller til motsvarende type/klasse i noen tilfeller_

### Gå rett til
[aarstimer](#aarstimer) | [aarstimer-doeve-og-tunghoerte](#aarstimer-doeve-og-tunghoerte) | [aarstimer-samisk](#aarstimer-samisk) | [aarstimer-formgivningsfag](#aarstimer-formgivningsfag) | [cefr](#cefr) | [fagets-relevans](#fagets-relevans) | [fastsatt-dato](#fastsatt-dato) | [fastsettelsestekst](#fastsettelsestekst) | [forklaring](#forklaring) | [formaal](#formaal) | [globalt-verb](#globalt-verb) | [grep-type](#grep-type) | [grunnleggende-ferdigheter-digitale](#grunnleggende-ferdigheter-digitale) | [grunnleggende-ferdigheter-fritekst](#grunnleggende-ferdigheter-fritekst) | [grunnleggende-ferdigheter-innledning](#grunnleggende-ferdigheter-innledning) | [grunnleggende-ferdigheter-lese](#grunnleggende-ferdigheter-lese) | [grunnleggende-ferdigheter-muntlig](#grunnleggende-ferdigheter-muntlig) | [grunnleggende-ferdigheter-regne](#grunnleggende-ferdigheter-regne) | [runnleggende-ferdigheter-skriftlig](#runnleggende-ferdigheter-skriftlig) | [gyldig-fra](#gyldig-fra) | [gyldig-til](#gyldig-til) | [hoeyeste-nivaa](#hoeyeste-nivaa) | [hovedomraade-fritekst](#hovedomraade-fritekst) | [hovedomraade-innledning](#hovedomraade-innledning) | [id](#id) | [iso-639-2-kode](#iso-639-2-kode) | [kan-knyttes-til-fag](#kan-knyttes-til-fag) | [kan-knyttes-til-laereplan](#kan-knyttes-til-laereplan) | [kan-knyttes-til-programomraade](#kan-knyttes-til-programomraade) | [kode](#kode) | [kompetansemaal-innledning](#kompetansemaal-innledning) | [kortform](#kortform) | [krav-om-vedlegg](#krav-om-vedlegg) | [landsdekkende-linje](#landsdekkende-linje) | [landslinje](#landslinje) | [merknad-bruksomraade](#merknad-bruksomraade) | [numerisk-verdi](#numerisk-verdi) | [omfang-til-naa](#omfang-til-naa) | [omfang-totalt](#omfang-totalt) | [omfang-vitnemål](#omfang-vitnemål) | [opplaeringstid](#opplaeringstid) | [rekkefoelge](#rekkefoelge) | [sist-endret](#sist-endret) | [siste-eksamen](#siste-eksamen) | [soekehjelp-navn-motsatt-maalform](#soekehjelp-navn-motsatt-maalform) | [standpunktvurdering](#standpunktvurdering) | [struktur](#struktur) | [tilleggsopplysninger](#tilleggsopplysninger) | [timetall](#timetall) | [tittel](#tittel) | [underveisvurdering](#underveisvurdering) | [uri](#uri) | [url-data](#url-data) | [verdier-og-prinsipper](#verdier-og-prinsipper) | [verdiskapingstid](#verdiskapingstid) | [vurdering](#vurdering) | [vurderingsordning](#vurderingsordning) | [vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev](#vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev) | [vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist](#vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist) | [vurderingsordning-standpunktvurdering-elev](#vurderingsordning-standpunktvurdering-elev) | [vurderingsordning-standpunktvurdering](#vurderingsordning-standpunktvurdering) | [vurderingsordning-eksamen-for-elever](#vurderingsordning-eksamen-for-elever) | [vurderingsordning-eksamen-for-deltakere](#vurderingsordning-eksamen-for-deltakere) | [vurderingsordning-eksamen-for-privatister](#vurderingsordning-eksamen-for-privatister) |  [vurderingsordning-modulvurdering](#vurderingsordning-modulvurdering) | [vurderingsordning-sluttvurdering](#vurderingsordning-sluttvurdering) | [vurderingsordning-hoeyeste-nivaa-elev](#vurderingsordning-hoeyeste-nivaa-elev) | [vurderingsordning-hoeyeste-nivaa-privatist](#vurderingsordning-hoeyeste-nivaa-privatist) | [vurderingsordning-standpunktvurdering-privatist](#vurderingsordning-standpunktvurdering-privatist) | [vurderingsordning-trekkordning-elev](#vurderingsordning-trekkordning-elev) | [vurderingsordning-trekkordning-privatist](#vurderingsordning-trekkordning-privatist) | [vurderingsordning-kapittel](#vurderingsordning-kapittel-rest-vurderingsordning-sparql) | [vurderingsordninger-kapittel](#vurderingsordninger-kapittel) | [yrkestittel](#yrkestittel)


## DataProperties

> * **Prefikser brukt for "Range" for DataProperties:**
> * xsd: www.w3.org/2001/XMLShema#
> * rdf: www.w3.org/1999/02/22-rdf-schema#<br>
>   * _rdf:langString er pr.def. definert som subProperty av xsd:string_
>   * _Vi skiller på xsd:string og og rdf:langString i lista under for å gjøre det tydelig når en streng er språkversjonert eller ikke_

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
Denne forekommer kun i REST. For RDF/SPARQL, se [vurderingsordning-hoeyeste-nivaa-elev](#vurderingsordning-hoeyeste-nivaa-elev) og [vurderingsordning-hoeyeste-nivaa-privatist](#vurderingsordning-hoeyeste-nivaa-privatist)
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

### [[landsdekkende-linje|http://psi.udir.no/ontologi/kl06/landsdekkende-linje]]
* **@no:** landsdekkende linje
* **@en:** nationwide programme
* **Defininsjon@no:**<br>Om programområdet representerer en landsdekkende linje/tilbud, finansiert av fylket
* **Definition@en:**<br>If the program area represents a nationwide programme/offer, financed by the county authorities
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:boolean
* **Se også:** https://www.vilbli.no/nb/nb/no/landslinjer-og-landsdekkende-tilbud/a/034930
* **See also:** https://www.vilbli.no/en/en/no/landslinjer-og-landsdekkende-tilbud/a/034930

### [[landslinje|http://psi.udir.no/ontologi/kl06/landslinje]]
* **@no:** landslinje
* **@en:** national course
* **Defininsjon@no:**<br>Om programområdet representerer et statsfinansiert utdanningstilbud for søkere fra hele landet
* **Definition@en:**<br>If the programme-area represents a state-financed educational offer for applicants from all over the country
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:boolean
* **Se også:** https://www.vilbli.no/nb/nb/no/landslinjer-og-landsdekkende-tilbud/a/034930
* **See also:** https://www.vilbli.no/en/en/no/landslinjer-og-landsdekkende-tilbud/a/034930

### [[merknad-bruksomraade|http://psi.udir.no/ontologi/kl06/merknad-bruksomraade]]
* **@no:** merknad bruksomraade
* **@en:** note usage
* **Defininsjon@no:**<br>Egenskap for fagmerknad (se merknad) for å beskrive når den skal benyttes
* **Definition@en:**<br>Property for subject note (see "merknad" (note)) which describes when to apply the note on documentation
* **Domain:** [[merknad|type_merknad]]
* **Range:** rdf:langString

### [[numerisk-verdi|http://psi.udir.no/ontologi/kl06/numerisk-verdi]]
* **@no:** numerisk verdi
* **@en:** numerical value
* **Defininsjon@no:**<br>Denne egenskapen er foreløpig ikke i bruk (elle forekomster er satt til "0")
* **Definition@en:**<br>This property is currently not in use (all occurrences are set to "0")
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:integer

### [[omfang-til-naa|http://psi.udir.no/ontologi/kl06/omfang-til-naa]]
* **@no:** omfang til nå
* **@en:** extent so far
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi hvor mange timer (60 min.-enheter) som eleven hittil har oppnådd ved avbrutt flerårig fag.
* **Definition@en:**<br>Attribute for "fagkode" (subject code) to specify how many hours (units of 60 minutes) which the student has so far obtained by interrupted multiannual subjects
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:integer

### [[omfang-totalt|http://psi.udir.no/ontologi/kl06/omfang-totalt]]
* **@no:** omfang totalt
* **@en:** extent total
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi hvor mange årstimer (60 min.-enheter) den er tildelt for et helt undervisningsår
* **Definition@en:**<br>Attribute for "fagkode" (subject code) to specify how many hours (units of 60 minutes) it is allocated for an entire school year
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:integer

### [[omfang-vitnemål|http://psi.udir.no/ontologi/kl06/omfang-vitnemål]]
* **@no:** omfang vitnemål
* **@en:** extent diploma
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi hvor mange timer (60 min.-enheter) som skal benyttes på dokumentasjon, og tilsvarer timer for ett år for ettårige fag, og akkumulert for flerårige fag
* **Definition@en:**<br>Attribute for "fagkode" (subject code) to specify how many hours (units of 60 minutes) which is applied to the documentation, and corresponds to one-year hours for one-year subjects, and accumulated for multi-year subjects
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:integer

### [[opplaeringstid|http://psi.udir.no/ontologi/kl06/opplaeringstid]]
* **@no:** opplæringstid
* **@en:** training period
* **Defininsjon@no:**<br>Egenskap for programområde for å angi hvor mange år av læretiden lærlingen er under opplæring, evt. hvor mange år en opplæring i skole er for en elev
* **Definition@en:**<br>Attribute for "programomraade" (programme area) to specify how many years of apprenticeship the apprentice is being trained, or how many years an education in school is for a pupil
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:float

### [[rekkefoelge|http://psi.udir.no/ontologi/kl06/rekkefoelge]]
* **@no:** rekkefølge
* **@en:** order
* **Defininsjon@no:**<br>Egenskap for flere typer objekter for å angi hvilken rekkefølge det opprer i, sammen med andre av samme type objekt
* **Definition@en:**<br>Property for multiple types of objects to specify the order it appears, along with others of the same type of object
* **Domain:** [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[spraaknivaa|type_spraaknivaa]], [[verb_lk20|type_verb_lk20]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[spraak|type_spraak]], [[ordforklaring_lk20|type_ordforklaring_lk20]], [[semester|type_semester]], [[fagtype|type_fagtype]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[aarstrinn|type_aarstrinn]] 
* **Range:** xsd:integer

### [[sist-endret|http://psi.udir.no/ontologi/kl06/sist-endret]]
* **@no:** sist endret
* **@en:** last modified
* **Defininsjon@no:**<br>Egenskap for flere typer elementer for å angi når det sist er endret
* **Definition@en:**<br>Property for multiple types of element to specify when it was last modified
* **Domain:** [[verb_lk20|type_verb_lk20]], [[tidligere_navn|type_tidligere_navn]], [[fagkode|type_fagkode]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[fagomraade|type_fagomraade]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[utdanningsprogram|type_utdanningsprogram]], [[programomraade|type_programomraade]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]], [[opplaeringsfag|type_opplaeringsfag]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[merkelapp|type_merkelapp]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** xsd:dateTime

### [[siste-eksamen|http://psi.udir.no/ontologi/kl06/siste-eksamen]]
* **@no:** siste eksamen
* **@en:** last examination
* **Defininsjon@no:**<br>Egenskap for læreplan for å angi siste mulige dato det kan tas eksamen
* **Definition@en:**<br>Attribute for "laereplan" (curriculum) to enter the latest possible date that can be taken exam
* **Domain:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** xsd:dateTime

### [[soekehjelp-navn-motsatt-maalform|http://psi.udir.no/ontologi/kl06/soekehjelp-navn-motsatt-maalform]]
* **@no:** søkehjelp, navn på motsatt målform
* **@en:** search-aid, name in opposite language-variant
* **Defininsjon@no:**<br>Egenskap for læreplan for å angi læreplanens tittel på motsatt målform enn den som er fastsatt - dette for å gjøre den lettere tilgjengelig for søk
* **Definition@en:**<br>Attribute for "laereplan" (curriculum) to specify the curriculum title on the opposite language variant (@nob or @nno) than the one established - this to make it more accessible to search
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[standpunktvurdering|http://psi.udir.no/ontologi/kl06/standpunktvurdering]]
* **@no:** standpunktvurdering
* **@en:** overall achievement-grades
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi om det gis standpunktvurdering
* **Definition@en:**<br>Attribute for "fagkode" (subject code) to specify whether pupil or the apprentice will be given overall achievement grades
* **Domain:** [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]
* **Range:** xsd:langString



### [[struktur|http://psi.udir.no/ontologi/kl06/struktur]]
* **@no:** struktur-kapittel
* **@en:** structure-chapter
* **Defininsjon@no:**<br>Fritekstfelt for læreplan for strukturkapittelet i læreplanen (i de tilfellene læreplanen er for et programfag)
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum) to hold the "struktur" (structure) chapter of the curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[tilleggsopplysninger|http://psi.udir.no/ontologi/kl06/tilleggsopplysninger]]
* **@no:** tilleggsopplysninger
* **@en:** comments and annotations
* **Defininsjon@no:**<br>Egenskap for flere elementer for å angi administrativ tilleggsinformasjon
* **Definition@en:**<br>Attribute for sveral elements to set administrative additional information
* **Domain:** [[opplaeringsfag|type_opplaeringsfag]], [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[utdanningsprogram|type_utdanningsprogram]], [[programomraade|type_programomraade]], [[fagkode|type_fagkode]]
* **Range:** rdf:langString

### [[timetall|http://psi.udir.no/ontologi/kl06/timetall]]
* **@no:** timetall-kapittel
* **@en:** teaching-hours-chapter
* **Defininsjon@no:**<br>Fritekstfelt(HTML) for læreplan (LK06) for å lagre timetallskapittelet i læreplanen
* **Definition@en:**<br>Freetext field for "laereplan" (curriculum, LK06) to hold the chapter on number of teaching hours in the curriculum
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[tittel|http://psi.udir.no/ontologi/kl06/tittel]]
* **@no:** tittel
* **@en:** 
* **Defininsjon@no:**<br>Egenskap for flere typer elementer for å gi det en benevnelse eller et navn/etikett
* **Definition@en:**<br>Attribute for several types of elements to give it a term or a name/label
* **Domain:** [[kompetansemaalsett|type_kompetansemaalsett]], [[programomraade|type_programomraade]], [[laereplan|type_laereplan]], [[fagkategori|type_fagkategori]], [[fagtype|type_fagtype]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[spraaknivaa|type_spraaknivaa]], [[opplaeringsfag|type_opplaeringsfag]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[merkelapp|type_merkelapp]], [[aarstrinn|type_aarstrinn]], [[tdiligere_navn|type_tidligere_navn]], [[hovedomraade|type_hovedomraade]], [[verb_lk20|type_verb_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]], [[fagomraade|type_fagomraade]], [[merknad|type_merknad]], [[spraak|type_spraak]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[utdanningsprogram|type_utdanningsprogram]], [[semester|type_semester]], [[laereplan_lk20|type_laereplan_lk20]], [[status|type_status]], [[fagkode|type_fagkode]], [[programfag|type_programfag]]
* **Range:** rdf:langString

### [[underveisvurdering|http://psi.udir.no/ontologi/kl06/underveisvurdering]]
* **@no:** underveisvurdering
* **@en:** formative assessment
* **Defininsjon@no:**<br>Egenskap for kompetansemålsett (LK20) for å holde på underkapittelet om underveisvurdering
* **Definition@en:**<br>Property for competence aim set (LK20) to hold the sub-chapter on mid-term assessment
* **Domain:** [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]
* **Range:** rdf:langString

### [[uri|http://psi.udir.no/ontologi/kl06/uri]]
* **@no:** URI
* **@en:** URI
* **Defininsjon@no:**<br>Egenskap for alle typer elementer for å angi en unik URL-basert identifikator
* **Definition@en:**<br>Attribute for all types of elements to provide a unique identifier
* **Domain:** [[ALLE TYPER|liste-over-alle-typene-i-Grep]]
* **Range:** xsd:anyURI

### [[url-data|http://psi.udir.no/ontologi/kl06/url-data]]
* **@no:** url-data
* **@en:** url-data
* **Defininsjon@no:**<br>Egenskap for alle typer elementer for å angi en unik, URL-basert lenke til detaljert informasjon om elementet
* **Definition@en:**<br>Attribute for all types of elements to set a unique URL based link for detailed information about the element
* **Domain:** [[ALLE TYPER|liste-over-alle-typene-i-Grep]]
* **Range:** xsd:anyURI

### [[verdier-og-prinsipper|http://psi.udir.no/ontologi/kl06/verdier-og-prinsipper]]
* **@no:** verdier og prinsipper
* **@en:** values and principles
* **Defininsjon@no:**<br>Egenskap for læreplan (LK20) for å holde på avsnittet om verdier og prinsipper i kapittelet "Fagets relevans og sentrale verdier"
* **Definition@en:**<br>Property for curriculum (LK20) to hold the section on central values ​​and principles in the chapter "Relevance and central values"
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString

### [[verdiskapingstid|http://psi.udir.no/ontologi/kl06/verdiskapingstid]]
* **@no:** verdiskapingstid
* **@en:** productive-work-period
* **Defininsjon@no:**<br>Egenskap for programområde for å angi hvor mange år av læretiden lærlingen skaper produkter eller tjenester som bedriften kan selge eller tilby sine kunder eller brukere
* **Definition@en:**<br>Attribute for "programomraade" (programme area) to specify how many years of the apprenticeship apprentice creates products or services the company/enterprise may sell or offer their customers or users
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** xsd:decimal

### [[vurdering|http://psi.udir.no/ontologi/kl06/vurdering]]
* **@no:** vurdering
* **@en:** assesment-chapter
* **Defininsjon@no:**<br>Egenskap for læreplan (LK06) for å holde på vurderingskapittelet i læreplanen
* **Definition@en:**<br>Property for curriculum (LK06) to hold the assessment-chapter
* **Domain:** [[laereplan|type_laereplan]]
* **Range:** rdf:langString

### [[vurderingsordning|http://psi.udir.no/ontologi/kl06/vurderingsordning]]
Gjelder RDF/SPARQL og viser "vurderingsordning-kapittel/beskrivelse/tekst" i REST.
* **@no:** vurderingsordning
* **@en:** assesment-chapter
* **Defininsjon@no:**<br>Egenskap for læreplan (LK20) for å holde på vurderingskapittelet i læreplanen
* **Definition@en:**<br>Property for curriculum (LK20) to hold the assessment-chapter
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### vurderingsordning/halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO
Denne egenskapen gjelder json. For json-ld/RDF-SPARQL, se [vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev](#vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev) og [vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist](#vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist)
* **@no:** halvaarsvurdering 2, benyttes ved inntak til høyere trinn, VIGO
* **@en:** half year-assessment 2, used for admission to higher level in upper scondary school, VIGO
* **Defininsjon@no:**<br>Egenskap for vurderingsordning uten standpunktvurdering for å angi om halvårsvurdering benyttes ved inntak til høyere trinn i videregående skole (http://vigo.no)
* **Definition@en:**<br>Property for "fagkode" (subject code) without "standpunktvurdering" (overall-achievement-grades) to indicate whether half-year assessment is used for admission to higher level in upper secondary school (http://vigo.no)
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean


### [[vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO](#vurderingsordninghalvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO)
* **@no:** vurderingsordning - halvaarsvurdering 2, benyttes ved inntak til høyere trinn, VIGO, for elever
* **@en:** examination-and-assesment - half year-assessment 2, used for admission to higher level in upper scondary school, VIGO, for pupils/students
* **Defininsjon@no:**<br>Egenskap for vurderingsordning uten standpunktvurdering for å angi om halvårsvurdering benyttes ved inntak til høyere trinn i videregående skole (http://vigo.no)
* **Definition@en:**<br>Property for "fagkode" (subject code) without "standpunktvurdering" (overall-achievement-grades) to indicate whether half-year assessment is used for admission to higher level in upper secondary school (http://vigo.no), for pupils/studens
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### [[vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO](#vurderingsordninghalvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO)
* **@no:** vurderingsordning - halvaarsvurdering 2, benyttes ved inntak til høyere trinn, VIGO, for privatister
* **@en:** examination-and-assesment - half year-assessment 2, used for admission to higher level in upper scondary school, VIGO, for pupils/students
* **Defininsjon@no:**<br>Egenskap for vurderingsordning uten standpunktvurdering for å angi om halvårsvurdering benyttes ved inntak til høyere trinn i videregående skole (http://vigo.no), for elever
* **Definition@en:**<br>Property for "fagkode" (subject code) without "standpunktvurdering" (overall-achievement-grades) to indicate whether half-year assessment is used for admission to higher level in upper secondary school (http://vigo.no), for for external candidates
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean



### [[vurderingsordning-hoeyeste-nivaa-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-hoeyeste-nivaa-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [hoeyeste-nivaa](#hoeyeste-nivaa)
* **@no:** vurderingsordning, høeyeste nivå, elev
* **@en:** examination and assessments, highest level, pupil
* **Defininsjon@no:**<br>Boolsk egenskap for fagkode for å angi om vurderingsordningen er høyeste nivå for eleven
* **Definition@en:**<br>Boolean property for subject code to indicate if the examination and assessments is the highest level for the pupil
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### [[vurderingsordning-hoeyeste-nivaa-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-hoeyeste-nivaa-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [hoeyeste-nivaa](#hoeyeste-nivaa)
* **@no:** vurderingsordning, høeyeste nivå, privatist
* **@en:** examination and assessments, highest level, external candidate
* **Defininsjon@no:**<br>Boolsk egenskap for fagkode for å angi om vurderingsordningen er høyeste nivå for privatisten
* **Definition@en:**<br>Boolean property for subject code to indicate if the examination and assessments is the highest level for the external candidate
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### vurderingsordning/standpunktvurdering
Denne egenskapen gjelder egenskapen standpunktvurdering i json-objektet vurderingsordning for fagkoder. For json-ld/RDF-SPARQL. For json, se [vurderingsordning-standpunktvurdering-elev](#vurderingsordning-standpunktvurdering-elev) og [vurderingsordning-standpunktvurdering-privatist](#vurderingsordning-standpunktvurdering-privatist)
* **@no:** standpunktvurdering
* **@en:** overall achievement grade
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi om det gis standpunktvurdering
* **Definition@en:**<br>Attribute for "fagkode" (subject code) to specify whether it will be given overall achievement grades
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean




### vurderingsordning-standpunktvurdering
* **@no:** vurderingsordning, standpunktvurdering
* **@en:** examination and assessments, overall achievement grade
* **Defininsjon@no:**<br>Egenskap for laereplan_lk20 for å angi den delen av vurderingsordningen som gjelder standpunktvurdering
* **Definition@en:**<br>Attribute for "laereplan_lk20" (curriculum LK20) to specify the part of the examination and assessments that applies to the overall achievement grade
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### vurderingsordning-eksemen-for-elever
* **@no:** vurderingsordning, eksamen for elever
* **@en:** examination and assessments, examination for pupils
* **Defininsjon@no:**<br>Egenskap for laereplan_lk20 for å angi den delen av vurderingsordningen som handler om eksamen som gjelder for elever
* **Definition@en:**<br>Property for laereplan_lk20 to specify the part of the examination and assessments that deals with the examination that applies to pupils
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### vurderingsordning-eksemen-for-privatister
* **@no:** vurderingsordning, eksamens for privatister
* **@en:** examination and assessments, examination, external candidates
* **Defininsjon@no:**<br>Egenskap for laereplan_lk20 for å angi den delen av vurderingsordningen som handler om eksamen som gjelder for elever
* **Definition@en:**<br>Property for laereplan_lk20 to specify the part of the examination and assessments that deals with the examination that applies to external candidates
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString



### vurderingsordning-modulvurdering
* **@no:** vurderingsordning, modulvurdering
* **@en:** examination and assessments, module assessment
* **Defininsjon@no:**<br>Egenskap for laereplan_lk20 for å angi den delen av vurderingsordningen som handler om modulvurdering
* **Definition@en:**<br>Property for laereplan_lk20 to specify the part of the examination and assessments that deals with module assesment
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### vurderingsordning-sluttvurdering
* **@no:** vurderingsordning, sluttvurdering
* **@en:** examination and assessments, final assessment
* **Defininsjon@no:**<br>Egenskap for laereplan_lk20 for å angi den delen av vurderingsordningen som handler om sluttvurdering
* **Definition@en:**<br>Property for laereplan_lk20 to specify the part of the examination and assessments that deals with final assesment
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** rdf:langString


### [[vurderingsordning-standpunktvurdering-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-standpunktvurdering-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/standpunktvurdering](#vurderingsordning/standpunktvurdering)
* **@no:** vurderingsordning, standpunktvurdering elev
* **@en:** overall achievement grade, pupil
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi om det gis standpunktvurdering for elever
* **Definition@en:**<br>Attribute for "fagkode" (subject code) to specify whether pupil will be given overall achievement grades
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### [[vurderingsordning-standpunktvurdering-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-standpunktvurdering-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/standpunktvurdering](#vurderingsordningstandpunktvurdering)
* **@no:** vurderingsordning, standpunktvurdering privatist
* **@en:** overall achievement grade, apprentices
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi om det gis standpunktvurdering for privatister
* **Definition@en:**<br>Attribute for "fagkode" (subject code) to specify whether the apprentices will be given overall achievement grade
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:boolean

### vurderingsordning/trekkordning
Denne egenskapen gjelder egenskapen trekkordning i json-objektet vurderingsordning. For json-ld/RDF/SPARQL, se [vurderingsordning-trekkordning-elev](#vurderingsordning-trekkordning-elev) og [vurderingsordning-trekkordning-privatist](#vurderingsordning-trekkordning-privatist)
* **@no:** vurderingsordning - trekkordning, elev
* **@en:** examination-and-assesment - draw-system, pupil
* **Defininsjon@no:**<br>Egenskap for fagkode, for å angi om faget er trekkfag eller om det er obligatorisk eksamen for elever
* **Definition@en:**<br>Property for "fagkode" (subject code) to determine whether the subject is "trekkfag" (subject which examination you were drawn out in) or whether it is "obligatorsik" (mandatory) exam for pupils
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:anyURI

### [[vurderingsordning-trekkordning-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-trekkordning-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/trekkordning](#vurderingsordningtrekkordning)
* **@no:** vurderingsordning - trekkordning, elev
* **@en:** examination-and-assesment - draw-system, pupil
* **Defininsjon@no:**<br>Egenskap for fagkode, for å angi om faget er trekkfag eller om det er obligatorisk eksamen for elever
* **Definition@en:**<br>Property for "fagkode" (subject code) to determine whether the subject is "trekkfag" (subject which examination you were drawn out in) or whether it is "obligatorsik" (mandatory) exam for pupils
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:anyURI

### [[vurderingsordning-trekkordning-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-trekkordning-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/trekkordning](#vurderingsordningtrekkordning)
* **@no:** vurderingsordning - trekkordning, privatist
* **@en:** examination-and-assesment - draw-system, external candidate
* **Defininsjon@no:**<br>Egenskap for fagkode, for å angi om faget er trekkfag eller om det er obligatorisk eksamen for privatister
* **Definition@en:**<br>Property for "fagkode" (subject code) to determine whether the subject is "trekkfag" (subject which examination you were drawn out in) or whether it is "obligatorsik" (mandatory) exam for external candidates
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** xsd:anyURI

### [[vurderingsordninger-kapittel|http://psi.udir.no/ontologi/kl06/vurderingsordninger-kapittel]]
Gjelder kun REST. For RDF/SPARQL, se hhv
- [vurderingsordning-standpunktvurdering](#vurderingsordning-standpunktvurdering)
- [vurderingsordning-eksmanesform-for-elever](#vurderingsordning-eksmanesform-for-elever)
- [vurderingsordning-eksamensform-for-privatister](#vurderingsordning-eksamensform-for-privatister)
- [vurderingsordning-eksamen-for-deltakere](#vurderingsordning-eksamen-for-deltakere)
- [vurderingsordning-sluttvurdering](#vurderingsordning-sluttvurdering)
- [vurderingsordning-modulvurdering](#vurderingsordning-modulvurdering)

Vi har valgt å bruke singularis-form av termen i REST-objektet "vurderingsordninger" i RDF-SPARQL. REST-objektet "vurderingsordning" (singularis) og RDF/SPARQL-egenskapen "vurderingsordning" inneholder et stort tekstfelt for alle aktuelle vurderingsordninger for en gitt læreplan, og dette feltet vil utgå ved et senere kontraktbrudd av APIet. I dag er dette feltet nedbrutt til de egenskapene som er gjengitt i listen over, og vi har som nevnt valgt å bruke singularis-formen i SPARQL. For REST finner vi de ulike objektene i listen over som underobjekter under objektet "vurderingsordninger" (da uten prefikset "vurderingsordninger-", og uten eventuelle postfikser som "-elever", "-privatister").
* **@no:** vurderingsordninger-kapittel
* **@en:** examination and assesment chapter
* **Defininsjon@no:**<br>Egenskap for læreplan (LK20) for vurderingsordnings-kapittelet (objekt med flere egenskaper)
* **Definition@en:**<br>Property for curriculum (LK20) to hold the examination-and-assesment chapter (object with more properties)
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** xsd:anyURI
* **Se også** egen artikkel om [[vurderingsordninger-kapittel]]

### [[yrkestittel|http://psi.udir.no/ontologi/kl06/yrkestittel]]
* **@no:** yrkestittel
* **@en:** professional title
* **Defininsjon@no:**<br>Egenskap for programområde for å angi hvilken yrkestittel dette fører til
* **Definition@en:**<br>Attribute for "programomraade" (program area) to specify which "yrkestittel" (professional title) this causes
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** rdf:langString
---
<br><br>
