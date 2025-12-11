> [Tilbake til oversikten](liste_properties)

### [[sensur|http://psi.udir.no/ontologi/kl06/sensur]]
* **@no:** Sensur
* **@en:** Censorship-arrangement
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi om sensuren er administrert sentralt eller lokalt
* **Definition@en:**<br>Property for "fagkode" (subject code) to specify whether the censorship is managed centrally or locally
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[sensur|type_sensur]]
* **Se også/See also:** [[sensur|type_sensur]] som type / as a Class

### [[siste-semester|http://psi.udir.no/ontologi/kl06/siste-semester]]
* **@no:** siste semester
* **@en:** last semester
* **Defininsjon@no:**<br>Egenskap som brukes av flere grep-typer for å angi siste mulige semester elementet gjelder for
* **Definition@en:**<br>Property used by several Grep-types to enter the last possible "semester" the element applies
* **Domain:** [[programomraade|type_programomraade]], [[utdanningsprogram|type_utdanningsprogram]]
* **Range:** [[semester|type_semester]]

### [[sluttkompetanse|http://psi.udir.no/ontologi/kl06/sluttkompetanse]]
* **@no:** Sluttkompetanse
* **@en:** Final-competence
* **Defininsjon@no:**<br>Egenskap for programområde for å angi om eleven/lærlingen eller praksiskandidaten oppnår studiekompetanse, yrkeskompetanse eller et fag- eller svennebrev etter endt utdanning
* **Definition@en:**<br>Egenskap for programområde for å angi om eleven/lærlingen eller praksiskandidaten oppnår studiekompetanse, yrkeskompetanse eller et fag- eller svennebrev etter endt utdanning
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** [[sluttkompetanse|type_sluttkompetanse]]
* **Se også/See also:** [[sluttkompetanse|type_sluttkompetanse]] som type / as a Class

### [[spraaknivaa|http://psi.udir.no/ontologi/kl06/spraaknivaa]]
* **@no:** Språknivå
* **@en:** Language level
* **Defininsjon@no:**<br>Element for fagkoder som er språkfag, og som angir nivåer etter CEFR-rammeverket
* **Definition@en:**<br>Element for fagkode (Subject-code) that are language subjects, and which indicate levels according to the CEFR framework
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[spraaknivaa|type_spraaknivaa]]
* **Se også/See also:** [[spraaknivaa|type_spraaknivaa]] som type / as a Class

### [[status|http://psi.udir.no/ontologi/kl06/status]]
* **@no:** status
* **@en:** status
* **Defininsjon@no:**<br>Flagg som angir om elementet det opptrer i er “Publisert” (del av gjeldende tilbud), eller “Utgått” (ikke lenger tilbudt)
* **Definition@en:**<br>Flag indicating whether the item is "Publisert" ("Published" i.e. part of current offers), or "Utgått" ("Expired" i.e. no longer offered)
* **Domain:** [[kjerneelement_lk20|type_kjerneelement_lk20]], [[fagtype|type_fagtype]], [[fagomraade|type_fagomraade]], [[semester|type_semester]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[tidligere_navn|type_tidligere_navn]], [[verb_lk20|type_verb_lk20]], [[merknad|type_merknad]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[kompetansemaal|type_kompetansemaal]], [[ordforklaring_lk20|type_ordforklaring_lk20]], [[laereplan_lk20|type_laereplan_lk20]], [[utdanningsprogram|type_utdanningsprogram]], [[spraak|type_spraak]], [[laereplan|type_laereplan]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagkategori|type_fagkategori]], [[opplaeringsfag|type_opplaeringsfag]], [[aarstrinn|type_aarstrinn]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[programomraade|type_programomraade]], [[spraaknivaa|type_spraaknivaa]], [[fagkode|type_fagkode]]
* **Range:** [[status|type_status]]

### [[tidligere-navn|http://psi.udir.no/ontologi/kl06/tidligere-navn]]
* **@no:** tidligere navn
* **@en:** previous name
* **Defininsjon@no:**<br>Egenskap for for flere typer elementer for å angi tidligere tittel for elementet
* **Definition@en:**<br>Property for for multiple types of elements to specify the previous title of the element
* **Domain:** [[programomraade|type_programomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]]
* **Range:** [[tidligere_navn|type_tidligere_navn]]

### [[tidligere-navn-for|http://psi.udir.no/ontologi/kl06/tidligere-navn-for]]
* **@no:** tidligere navn for
* **@en:** previous name for
* **Defininsjon@no:**<br>Egenskap for "tidligere_navn" for å angi hvilket element det er tidligere navn for
* **Definition@en:**<br>Property for "tidligere_navn" (previous_name) to indicate which element it is a previous name for
* **Domain:** [[tidligere_navn|type_tidligere_navn]]
* **Range:** [[programomraade|type_programomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]]

### [[tilgjengelige-spraak|http://psi.udir.no/ontologi/kl06/tilgjengelige-spraak]]
* **@no:** tilgjengelige språk
* **@en:** available-languages
* **Defininsjon@no:**<br>Egenskap for læreplan for å angi liste over språk som læreplanen foreligger på
* **Definition@en:**<br>Attribute for "laereplan" and "laereplan_lk20" (curriculum) to list the languages the curriculum exists on
* **Domain:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** [[spraak|type_spraak]]

### [[tilhoerende-kompetansemaalsett|http://psi.udir.no/ontologi/kl06/tilhoerende-kompetansemaalsett]]
* **@no:** tilhørende kompetansemålsett
* **@en:** associated competence aim set
* **Defininsjon@no:**<br>Egenskap for opplæringsfag for å angi hvilke kompetansemålsett som hører til dette opplæringsfaget
* **Definition@en:**<br>Property for education subject to indicate which competence aim sets belong to this education subject
* **Domain:** [[opplaeringsfag|type_opplaeringsfag]]
* **Range:** [[kompetansemaalsett|type_kompetansemaalsett]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]

### [[tilhoerer-kompetansemaalsett|http://psi.udir.no/ontologi/kl06/tilhoerer-kompetansemaalsett]]
* **@no:** tilhører kompetansemålsett
* **@en:** belongs to competence aim set
* **Defininsjon@no:**<br>Egenskap for kompetansemål for å angi hvilket kompetansemålsett det tilhører
* **Definition@en:**<br>Property for competence aim to indicate which competence aim set it belongs to
* **Domain:**  [[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]]
* **Range:**  [[kompetansemaalsett|type_kompetansemaalsett]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]

### [[tilhoerer-laereplan|http://psi.udir.no/ontologi/kl06/tilhoerer-laereplan]]
* **@no:** tilhører læreplan
* **@en:** belongs to curriculum
* **Defininsjon@no:**<br>Egenskap for flere typer elementer for å angi hvilken læreplan den tilhører
* **Definition@en:**<br>Property for several types of items to indicate which curriculum it belongs to
* **Domain:** [[ordforklaring_lk20|type_ordforklaring_lk20]], [[kompetansemaalsett|type_kompetansemaalsett]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]]
* **Range:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]

### [[tilknyttede-fag|http://psi.udir.no/ontologi/kl06/tilknyttede-fag]]
* **@no:** tilknyttede fag
* **@en:** affiliated subjects
* **Defininsjon@no:**<br>Egenskap for Merkelapp for å angi hvilke fagkoder som er knyttet til denne merkelappen
* **Definition@en:**<br>Property for Tag to indicate which subject codes are associated with this tag
* **Domain:** [[merkelapp|type_merkelapp]]
* **Range:** [[fagkode|type_fagkode]]

### [[tilknyttede-grunnleggende-ferdigheter|http://psi.udir.no/ontologi/kl06/tilknyttede-grunnleggende-ferdigheter]]
* **@no:** tilknyttede grunnleggende ferdigheter
* **@en:** associated basic skills
* **Defininsjon@no:**<br>Egenskap for kompetansemål for å angi en relasjon til grunnleggende ferdigheter
* **Definition@en:**<br>Property for competence aim to specify a relationship to basic skills
* **Domain:** [[kompetansemaal_lk20|type_kompetansemaal_lk20]]
* **Range:** [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]]

### [[tilknyttede-kjerneelementer|http://psi.udir.no/ontologi/kl06/tilknyttede-kjerneelementer]]
* **@no:** tilknyttede kjerneelementer
* **@en:** associated core elements
* **Defininsjon@no:**<br>Egenskap for kompetansemål for å angi en relasjon tilkjerneelementer
* **Definition@en:**<br>Property for competence aim to specify a relationship to basic skills
* **Domain:** [[kompetansemaal_lk20|type_kompetansemaal_lk20]]
* **Range:** [[kjerneelement_lk20|type_kjerneelement_lk20]]

### [[tilknyttede-laereplaner|http://psi.udir.no/ontologi/kl06/tilknyttede-laereplaner]]
* **@no:** tilknyttede læreplaner
* **@en:** associated curricula
* **Defininsjon@no:**<br>Egenskap for Merkelapp for å angi hvilke læreplaner som er knyttet til denne merkelappen
* **Definition@en:**<br>Property for Tag to indicate which curricula are associated with this tag
* **Domain:** [[merkelapp|type_merkelapp]]
* **Range:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]

### [[tilknyttede-programomraader|http://psi.udir.no/ontologi/kl06/tilknyttede-programomraader]]
* **@no:** tilknyttede programområder
* **@en:** associated programme areas
* **Defininsjon@no:**<br>Egenskap for Merkelapp for å angi hvilke programområder som er knyttet til denne merkelappen
* **Definition@en:**<br>Property for Tag to indicate which programme areas are associated with this tag
* **Domain:** [[merkelapp|type_merkelapp]]
* **Range:** [[programomraade|type_programomraade]]

### [[tilknyttede-tverrfaglige-temaer|http://psi.udir.no/ontologi/kl06/tilknyttede-tverrfaglige-temaer]]
* **@no:** tilknyttede tverrfaglige temaer
* **@en:** associated interdisciplinary-topics
* **Defininsjon@no:**<br>Egenskap for kompetansemål for å angi en relasjon til tverrfaglige temaer
* **Definition@en:**<br>Property for competence aim to specify a relationship to interdisciplinary-topics
* **Domain:** [[kompetansemaal_lk20|type_kompetansemaal_lk20]]
* **Range:** [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]]

### [[tilknyttede-verb|http://psi.udir.no/ontologi/kl06/tilknyttede-verb]]
* **@no:** tilknyttede verb
* **@en:** associated verbs
* **Defininsjon@no:**<br>Egenskap for kompetansemål for å angi en relasjon til verb som har en forklaring
* **Definition@en:**<br>Property for competence aim to to indicate a relation to verbs that have an explanation
* **Domain:** [[kompetansemaal_lk20|type_kompetansemaal_lk20]]
* **Range:** [[verb_lk20|type_verb_lk20]]

### [[tverrfaglige-temaer|http://psi.udir.no/ontologi/kl06/tverrfaglige-temaer]]
* **@no:** tverrfaglige temaer
* **@en:** interdisciplinary topics
* **Defininsjon@no:**<br>Egenskap for læreplan (LK20) for å angi hvilke tverrfaglige temaer det inneholder
* **Definition@en:**<br>Property for curriculum (LK20) to indicate which interdisciplinary topics it contains
* **Domain:** [[kompetansemaal_lk20|type_kompetansemaal_lk20]]
* **Range:** [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]]

### [[type-utdanningsprogram|http://psi.udir.no/ontologi/kl06/type-utdanningsprogram]]
* **@no:** type utdanningsprogram
* **@en:** type education programme
* **Defininsjon@no:**<br>Egenskap for utdanningsprogram for å angi om utdanningsprogrammet enten er Studieforberedende utdanningsprogram eller Yrkesfaglig utdanningsprogram
* **Definition@en:**<br>Property of "utdanningsprogram" (education programme) to determine whether the education program is either "Studieforberedende utdanningsprogram" (Programme for General Studies) or "Studieforberedende utdanningsprogram" (Vocational Education Programme)
* **Domain:** [[utdanningsprogram|type_utdanningsprogram]]
* **Range:** [[utdanningsprogramtype|type_utdanningsprogramtype]]

### [[underliggende-hovedomraader|http://psi.udir.no/ontologi/kl06/underliggende-hovedomraader]]
* **@no:** underliggende hovedområder
* **@en:** underlying-main-areas
* **Defininsjon@no:**<br>Egenskap for programfag for å angi hierarkisk underliggende hovedområde og/eller programfag
* **Definition@en:**<br>Property for "programfag" (programme subject) for specifying hierarchical underlying "hovedomraade" (main area) and/or "programfag" (programme subject)
* **Domain:** [[programfag|type_programfag]]
* **Range:** [[hovedomraade|type_hovedomraade]]

### [[utdanningsprogram-referanse|http://psi.udir.no/ontologi/kl06/utdanningsprogram-referanse]]
* **@no:** utdanningsprogram-referanse
* **@en:** education programme-reference
* **Defininsjon@no:**<br>Egenskap for programområde som angir hvilke utdanningsprogram det hører til
* **Definition@en:**<br>Property for "programomraade" (programme area) specifies the "utdanningsprogram" (education programme) it belongs
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** [[utdanningsprogram|type_utdanningsprogram]]


### vurderingsordning/eksamensform-paa-vitnemaalet
Dette er en egenskap for json-objektet vurderingsordning for fagkoder. For json-ld/RDF-SPARQL, se [vurderingsordning-eksamensform-paa-vitnemaalet-elev](ObjectProperties_S‐Z#vurderingsordning-eksamensform-paa-vitnemaalet-elev) og [vurderingsordning-eksamensform-paa-vitnemaalet-privatist](ObjectProperties_S‐Z#vurderingsordning-eksamensform-paa-vitnemaalet-privatist)
* **@no:** Vurderingsordning - eksamensform på vitnemålet
* **@en:** examination-and-assesment - examination-form-to-certificate
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi hvilken eksamensform som skal påføres vitnemålet
* **Definition@en:**<br>Property for "fagkode" (subject code) to specify the examination form to be applied the certificate/testimony
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[eksamensform|type_eksamensform]]

### [[vurderingsordning-eksamensform-paa-vitnemaalet-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-eksamensform-paa-vitnemaalet-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/eksamensform-paa-vitnemaalet](#vurderingsordningeksamensform-paa-vitnemaalet)
* **@no:** Vurderingsordning - eksamensform på vitnemålet, elev
* **@en:** examination-and-assesment - examination-form-to-certificate, pupil
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi hvilken eksamensform som skal påføres vitnemålet for elever
* **Definition@en:**<br>Property for "fagkode" (subject code) to specify the examination form to be applied the certificate/testimony for pupils
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[eksamensform|type_eksamensform]]

### [[vurderingsordning-eksamensform-paa-vitnemaalet-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-eksamensform-paa-vitnemaalet-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/eksamensform-paa-vitnemaalet](#vurderingsordningeksamensform-paa-vitnemaalet)
* **@no:** vurderingsordning - eksamensform på vitnemålet, privatist
* **@en:** examination-and-assesment - examination-form-to-certificate, external candidates
* **Defininsjon@no:**<br>Egenskap for fagkode (i vurderingsordning-objektet i REST) for å angi hvilken eksamensform som skal påføres vitnemålet for privatister
* **Definition@en:**<br>Property for "fagkode" (subject code) and it's "vurderingsordning" (examination-and-assesment object in REST) to specify the examination form to be applied the certificate/testimony for external candidates
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[eksamensform|type_eksamensform]]

### vurderingsordning/type-eksamensordning
Dette er en egenskap i json-objektet "vurderingsordning" for fagkoder. For json-ld/RDF-SPARQL, se [vurderingsordning-type-eksamensordning-elev](ObjectProperties_S‐Z#vurderingsordning-type-eksamensordning-elev) og [vurderingsordning-type-eksamensordning-privatist](ObjectProperties_S‐Z#vurderingsordning-type-eksamensordning-privatist)
* **@no:** vurderingsordning - type eksamensordning
* **@en:** examination-and-assesment - type-of-examination-arrangement
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi hvilken eksamensordning som gjelder
* **Definition@en:**<br>Property for "fagkode" (subject code) to specify what type of "ekamensordning" (examination arrangement) applicable to the learners
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[eksamensordning|type_eksamensordning]]

### [[vurderingsordning-type-eksamensordning-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-type-eksamensordning-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning-type-eksamensordning-elev](#vurderingsordningtype-eksamensordning)
* **@no:** vurderingsordning - type eksamensordning, elev
* **@en:** examination-and-assesment - type-of-examination-arrangement, pupil
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi hvilken eksamensordning som gjelder for elever
* **Definition@en:**<br>Property for "fagkode" (subject code) to specify what type of "ekamensordning" (examination arrangement) applicable to pupils/students
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[eksamensordning|type_eksamensordning]]

### [[vurderingsordning-type-eksamensordning-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-type-eksamensordning-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL. For json, se [vurderingsordning/type-eksamensordning)(#vurderingsordningtype-eksamensordning)
* **@no:** vurderingsordning - type eksamensordning, privatist
* **@en:** examination-and-assesment - type-of-examination-arrangement, external candidate
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi hvilken eksamensordning som gjelder for elever
* **Definition@en:**<br>Property for "fagkode" (subject code) to specify what type of "ekamensordning" (examination arrangement) applicable to external candidates
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[eksamensordning|type_eksamensordning]]

### vurderingsordning/vurderingsuttrykk
Dette er en egenskap for json-objektet vurderingsordning for fagkoder. For json-ld/RDF-SPARQL, se [vurderingsordning-vurderingsuttrykk-elev](ObjectProperties_S‐Z#vurderingsordning-vurderingsuttrykk-elev) og [vurderingsordning-vurderingsuttrykk-privatist](ObjectProperties_S‐Z#vurderingsordning-vurderingsuttrykk-privatist)
* **@no:** vurderingsordning - vurderingsuttrykk
* **@en:** examination-and-assesment - expression-of-assessment
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi om det skal gis tallkarakterer eller om det skal benyttes andre uttrykk for vurderingen
* **Definition@en:**<br>Property for "fagkode" (subject code) to specify whether it should be given numerical grades or whether to use other expressions of assessment
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[vurderingsuttrykk|type_vurderingsuttrykk]]

### [[vurderingsordning-vurderingsuttrykk-elev|http://psi.udir.no/ontologi/kl06/vurderingsordning-vurderingsuttrykk-elev]]
Denne egenskapen gjelder json-ld/RDF-SPARQL, for json, se [vurderingsordningvurderingsuttrykk](#vurderingsordning-vurderingsuttrykk)
* **@no:** vurderingsordning - vurderingsuttrykk, elev
* **@en:** examination-and-assesment - expression-of-assessment, pupil
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi om det skal gis tallkarakterer eller om det skal benyttes andre uttrykk for vurderingen for elever
* **Definition@en:**<br>Property for "fagkode" (subject code) to specify whether it should be given numerical grades or whether to use other expressions of assessment for pupils/students
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[vurderingsuttrykk|type_vurderingsuttrykk]]

### [[vurderingsordning-vurderingsuttrykk-privatist|http://psi.udir.no/ontologi/kl06/vurderingsordning-vurderingsuttrykk-privatist]]
Denne egenskapen gjelder json-ld/RDF-SPARQL, for json, se [vurderingsordning/vurderingsuttrykk](#vurderingsordningvurderingsuttrykk)
* **@no:** vurderingsordning – vurderingsuttrykk, privatist
* **@en:** examination-and-assesment - expression-of-assessment, external candidate
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi om det skal gis tallkarakterer eller om det skal benyttes andre uttrykk for vurderingen for privatister
* **Definition@en:**<br>Property for "fagkode" (subject code) to specify whether it should be given numerical grades or whether to use other expressions of assessment for external candidates
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[vurderingsuttrykk|type_vurderingsuttrykk]]




